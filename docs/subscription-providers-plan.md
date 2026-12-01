# Using Anthropic, Google and OpenAI subscriptions

Status: research and plan (2026-12-01). Nothing here is implemented yet.

Question: a user pays for Claude (Pro/Max), Google AI (Pro/Ultra) and
ChatGPT (Plus/Pro). Can code-assistant run on those plans instead of API
keys, and what would it take?

## Short answer

| Plan | Inside code-assistant's own agent loop | By driving the vendor's own agent | Sanctioned fallback |
| --- | --- | --- | --- |
| ChatGPT Plus/Pro | **Yes, officially.** *Sign in with ChatGPT* plan usage gives a bearer token for the public Responses API (`api.openai.com/v1`). | Codex (`codex app-server`, or `codex-acp`) | API key (already supported) |
| Claude Pro/Max | **No.** Anthropic's terms forbid third-party apps from using claude.ai login or routing requests through plan credentials. | The user's own Claude Code install, with their own login (`claude` stream-json, or the `claude-agent-acp` adapter). Grey zone, see below. | API key (already supported) |
| Google AI Pro/Ultra | **No.** Using Antigravity/Gemini OAuth tokens in other software is a terms violation; Gemini CLI's *Login with Google* is gone for individuals. | The unmodified Antigravity CLI over ACP (`agy acp`). Reported to be allowed by Google's terms revision of 2026-12-01; verify before shipping. | Gemini API key paid from the plan's monthly Google Cloud credits (existing Gemini provider) |

So there are two kinds of integration, and the plan has one track for each:

- **Track A, plan as model provider.** The subscription funds requests made
  by code-assistant's own agent loop, tools, dialects, sub-agents and
  sessions. Only OpenAI allows this.
- **Track B, external agents.** A session is run by the vendor's agent
  (Claude Code, Codex, Antigravity) as a child process. That agent brings its
  own loop, tools and login, and code-assistant is the UI and control plane
  around it. This is the only way to use the Claude and Google plans.

## What code-assistant has today

- `llm::codex_auth` plus the *ChatGPT subscription* provider form log in with
  **Codex CLI's OAuth client ID** (`app_EMoamEEZ73f0CkXaXp7hrann`,
  `originator=codex_cli`). Requests then go to
  `https://chatgpt.com/backend-api/codex` with a `ChatGPT-Account-ID` header.
  That impersonates Codex CLI against a private backend. It works, but it is
  not the sanctioned path. OpenAI's plan-usage docs say to call the public
  endpoint and not ChatGPT's backend. Track A replaces it.
- Anthropic and Gemini providers take API keys only.
- `ui_acp` makes code-assistant an ACP **agent** (for Zed and others). There
  is no ACP **client** yet, and no way for a session to be run by anything
  other than `agent_core`.

## How an existing multi-agent control plane does it

We studied an open-source desktop/web control plane that runs coding agents
on the user's own subscriptions. It never sells tokens. It drives the agents
the user is already signed in to:

- **One adapter per agent.** It sits behind a provider-adapter boundary with
  declared capabilities (fork, rollback, steering, sub-agents, plan mode,
  permission modes). Orchestration reads capabilities, never provider names.
  A capability the agent lacks is turned off, so the UI degrades cleanly.
- **Claude.** It uses the Claude Agent SDK, which spawns the user's `claude`
  binary and their login. Options: the `claude_code` system-prompt preset with
  appended instructions, `permissionMode`, `canUseTool` for approvals and
  questions, `mcpServers` (it injects its own MCP server so the agent can use
  the app's tools), `settingSources`, effort, and `resume`. Multiple accounts
  get separate `CLAUDE_CONFIG_DIR`s, never a different `HOME`, so keychain
  paths stay intact.
- **Codex.** It uses `codex app-server`, a JSON-RPC protocol over stdio
  (`thread/start|resume|fork`, `turn/start|steer|interrupt`, `model/list`,
  `account/read`, `account/rateLimits/read`, `thread/revert`, ...). There are
  two auth modes:
  1. The user's existing `codex login`, with a separate `CODEX_HOME` per
     account.
  2. A **managed** mode. The app runs *Sign in with ChatGPT* itself (dynamic
     client registration, scope `chatgpt.tokens.use.direct`, resource
     `https://api.openai.com/v1`). It then launches Codex with a custom model
     provider:
     `-c model_provider=... base_url="https://api.openai.com/v1" wire_api="responses" requires_openai_auth=false supports_websockets=false auth={command=<helper>, args=[...]}`.
     The helper is a small subcommand that gets a fresh token from the app
     over a private Unix socket or named pipe. One sign-in serves every Codex
     process, and Codex never sees the refresh token.
- **Google.** It runs the Antigravity CLI as an ACP agent. The app can install
  a managed runtime, signs in through ACP `authenticate` (Google account,
  Gemini Enterprise, Gemini API key, or Vertex), and reads models and thinking
  levels from the agent.
- **Generic ACP.** Any agent in the ACP registry, or any local command, works
  through a strictly spec-compliant ACP client with no per-agent hacks.
- Rules worth adopting:
  - Health checks stay passive: a version probe and an auth-status probe,
    never a session that would start MCP servers or hooks.
  - Never emulate a permission mode the agent does not enforce.
  - Classify quota errors as `usage_limit`, with the reset time when known.
  - Settle open tool calls and pending requests on every terminal path.
  - Gate *Stop* on the agent's turn-started signal.
  - Treat `"Default"` as a sentinel, never as a model ID.

## Track A: ChatGPT plan as a model provider

Goal: replace the Codex-impersonating login with *Sign in with ChatGPT* plan
usage, keeping the same provider type in the picker.

### A1. OAuth client (`llm::chatgpt_plan`, replacing `codex_auth`)

- Discovery: `https://auth.openai.com/.well-known/openid-configuration`.
  Check that the issuer and all endpoints share the `https://auth.openai.com`
  origin.
- Persist an install-wide `ext_agent_host_id` (`urn:uuid:<v4>`) in the config
  dir before the first sign-in. Send it on every authorize request.
- First sign-in uses `client_id=dynamic_agent_client` and
  `agent_name_hint=code-assistant`. Later sign-ins use the issued
  `oaiapp_...` client ID with `login_hint` / `id_token_hint`, and add
  `prompt=consent` only when the user re-enables plan usage.
- Authorize parameters: `response_type=code`,
  `scope=openid profile email offline_access resource.invoke chatgpt.tokens.use.direct`,
  `resource=https://api.openai.com/v1`, `state`, `nonce`, and PKCE S256.
- Redirect: `http://127.0.0.1:<ephemeral>/auth/callback`. It must be
  `127.0.0.1`, not `localhost`, and only the port may change. The current
  fixed port 1455 is not needed any more.
- Save the issued client ID **before** exchanging the code, so an expired code
  does not register a second client.
- Token exchange sends the same `redirect_uri` and `resource`. Verify the ID
  token against JWKS (cache it for 10 minutes and refetch on an unknown
  `kid`), checking issuer, audience (the client ID) and nonce.
- Refresh rules:
  - Respect `earliest_refresh_at`.
  - Replace the access token, expiry, scopes and the **rotating** refresh
    token together.
  - Treat `invalid_grant`, `invalid_refresh_token`, `token_expired`,
    `refresh_token_expired`, `refresh_token_invalidated` and
    `refresh_token_reused` as terminal: re-run OAuth with the saved client ID.
  - Never erase credentials on network errors.
  - Serialize refreshes across processes with a lock file. Rotation means two
    concurrent refreshes would revoke each other.
- **Sharing flag**: plan usage is on only if the granted scopes contain
  `chatgpt.tokens.use.direct`. A signed-in identity alone is not enough.
- Storage: keep using the provider entry in `providers.json` with 0600
  permissions (`ProvidersJsonTokenStorage`), under a new
  `chatgpt_plan` block. Keep the `CodexTokenStorage` trait shape.
- For headless or remote use, offer pasting the final redirect URL when the
  loopback callback cannot be reached.

### A2. Requests

- Reuse the HTTP/SSE `openai-responses` client, not the WebSocket one
  (plan usage does not support WebSockets):
  - Base URL `https://api.openai.com/v1`, `Authorization: Bearer <token>`.
  - No `ChatGPT-Account-ID` and no `originator` header.
  - Always send `store: false` and `stream: true`.
  - Never send a `service_tier` override. Fast/priority tiers are rejected
    with `subscription_sharing_unsupported_capability`.
- Count a turn as successful only after `response.completed`. A
  `response.failed` event can arrive mid-stream.
- Map errors to typed `llm` errors so the agent loop and UI can react:
  - `subscription_sharing_usage_limit_exceeded` (429): usage limit. Do not
    guess a reset time; show *Manage usage*.
  - `subscription_sharing_usage_unavailable` and
    `subscription_sharing_user_unavailable` (503): retryable with bounded
    backoff.
  - `subscription_sharing_user_not_eligible` (403): terminal. Do not loop
    through OAuth.
  - `subscription_sharing_invalid_user` (401): re-login, but only after a
    confirmed terminal refresh error.
  - `subscription_sharing_unsupported_capability` (400): report
    `error.param` and do not retry.
  - Errors before the stream opens can be `{"detail": ...}` bodies. Keep the
    status, code and request ID.

### A3. Models

- `llm::discovery`: `GET /v1/models` with the plan token, keep entries with
  `visibility == "list"`, and use `slug` / `display_name`. Re-run discovery
  when the account changes.
- Capabilities come from `catalog.json` and the family fallback, as today.

### A4. UI and CLI

- Rework `settings_screen/provider_forms/chatgpt_subscription_form.rs`:
  - A *Continue with ChatGPT* button.
  - Account email, a *plan usage on/off* state, and a re-consent action.
  - A one-time *You're using your ChatGPT plan* modal.
- Next to the model picker, show a *Using ChatGPT plan* hint with a
  *Manage usage* link to `https://chatgpt.com/settings/usage`.
- A usage-limit banner whose primary action is *Manage usage*.
- CLI: add `code-assistant chatgpt-login`, and keep `codex-login` as an
  alias for one release.

### A5. Migration and side effects

- On first start, mark existing `codex_auth: true` providers as *legacy
  login*. They keep working until the user signs in again, with a one-click
  *Switch to ChatGPT plan sign-in* button. The old path goes away after one
  release.
- Voice mode: realtime stays unavailable for plan logins, as today. Plan usage
  covers only `POST /v1/responses`.
- Tests:
  - Fake HTTP for discovery, register, exchange, refresh rotation and every
    error code.
  - A recording-based test of one streamed turn.

## Track B: external agents (Claude Code, Codex, Antigravity, any ACP agent)

Goal: a session can be run by a vendor agent instead of `agent_core`, and the
GPUI sidebar, transcript, permissions, questions, PR view and voice mode work
the same for it.

### B1. Session backend seam (core)

- Add `SessionBackend` to `SessionModelConfig`:
  - `Native { model_name, effort }`, the current behaviour.
  - `External { instance_id, model: Option<String>, mode: Option<String>, native_session_id: Option<String> }`.
- `SessionManager::start_agent_for_session` branches on the backend. External
  runs go through a new `code_assistant_core::external_agents` module that
  owns one child process per active session. That process is started with
  `process_env::command`, so `claude`, `codex` and `agy` are found when the
  app is launched from the Dock.
- Every frontend keeps talking to `SessionService`, and every event still
  flows through `EventStream`. The external runner publishes through
  `SessionEventPublisher`:
  - Text and thinking deltas become streaming events.
  - Tool calls become tool blocks, with `ToolResultData` carrying the
    agent's rendered output.
  - Agent plans become the plan UI.
  - Usage becomes the token and usage display.
- Persistence: append external items to `journal.jsonl` as display-only
  records, plus `native_session_id` for resume. Large outputs go to `blobs/`
  as today.
- Capabilities per instance (fork, rollback, steering, sub-agents, plan,
  permission modes, model switch) decide what the UI offers:
  - Session branching and checkpoint rollback restore files, but cannot
    rewind the agent's conversation. They start a fresh agent session seeded
    with a `/handoff` summary (`docs/handoff.md`).
  - Switching between native and external within a session goes through the
    same handoff.
- Permission tiers map onto **native** agent modes only:
  - `bypass-all` → the agent's bypass/full-access mode.
  - `write-tools` → accept-edits.
  - `all-tools` → default (ask).
  - `auto` → the agent's own auto mode where it has one, otherwise hidden.
  - Approval requests go through `PermissionMediator`, with the agent's option
    IDs passed through unchanged and decline always possible.
  - Agent questions (Claude's `AskUserQuestion`, ACP elicitation) go through
    `UserInterface::ask_questions`.
- Give agents code-assistant's tools: pass the configured MCP servers
  (`mcp-servers.json` and `.mcp.json`) in each agent's session setup. Later,
  optionally expose selected built-ins (browser, PR, wakeups) through the
  existing `mcp_server` frontend.
- Terminal paths (completion, *Stop*, agent error, process exit) settle open
  tool blocks and pending permission and question requests. *Stop* waits for
  the agent's turn-started signal.

### B2. ACP client first (covers all three vendors in one protocol)

- A new Layer-0 crate, `acp_client`, on the `agent-client-protocol` crate the
  workspace already uses for `ui_acp`. Check that 0.14's client side covers
  what we need, or bump the version.
- Implement the client side of the protocol:
  - `initialize` and `authenticate`, with auth methods shown as *Log in*
    buttons. Browser sign-in opens the URL; terminal sign-in runs in a
    `pty_session` terminal card.
  - `session/new|load|prompt|cancel`, `session/set_mode`, config options
    (model and effort).
  - `session/request_permission`.
  - `fs/read_text_file` / `fs/write_text_file`.
  - `terminal/*`, backed by `pty_session` so agent commands show as terminal
    cards.
  - Map `session/update` notifications onto the events from B1.
- Agents to offer first:
  - Claude: `claude-agent-acp`, which uses the user's Claude Code login.
  - Codex: `codex-acp`.
  - Antigravity: `agy acp`.
  - Any command the user enters.
- Optionally, later: install agents from the ACP registry, SHA-256 checked,
  into `<config_dir>/tools/<agent>/<version>/`.
- Strict spec compliance: no per-agent branches in the shared client. Missing
  features degrade through capabilities.

### B3. Native drivers where ACP is too thin (phase 2)

- **Codex app-server driver.**
  - JSON-RPC over stdio. Generate types from
    `codex app-server generate-json-schema` into a Rust module.
  - Adds fork, `thread/revert`, `turn/steer`, `model/list` and
    `account/rateLimits/read` (shown in the usage UI).
  - Shared sign-in: launch Codex with the custom `model_provider` /
    `auth.command` override above. The command is a new hidden subcommand,
    `code-assistant token-helper`, that asks the running app for a token over
    a private socket (0700 directory, peer-UID check) or a named pipe. Track
    A's ChatGPT sign-in then funds Codex sessions as well. Fast tiers stay
    unavailable through plan usage.
- **Claude Code driver.**
  - Run `claude` with stream-json input and output, verbose output and the
    stdio permission-prompt tool. This is the control protocol the Agent SDK
    speaks, and there is no Rust SDK, so pin and test against a minimum
    Claude Code version.
  - Adds native `can_use_tool` approvals, interrupt, model and effort
    switching, `--resume`, `--mcp-config`, and `--append-system-prompt` for
    project instructions.
  - Separate accounts use separate `CLAUDE_CONFIG_DIR`s.

### B4. Configuration and health

- `<config_dir>/external-agents.json` lists instances. Each has `id`,
  `display_name`, `kind` (`acp` | `codex` | `claude`), `command` / `args`,
  `env` (with secrets kept in the keychain), and a per-instance home
  (`CLAUDE_CONFIG_DIR`, `CODEX_HOME`). Projects can add instances in
  `.code-assistant/agents.json`, with the same trust prompt as `.mcp.json`.
- *Settings → Agents* lists instances with a passive health check:
  - Binary found, plus its version and minimum-version policy.
  - Login status from `claude auth status`, `codex login status`, or ACP
    `initialize`'s auth methods.
  - *Log in*, *Update* (only through an installer that provably owns the
    binary) and *Refresh models*.
  - Never open a session to probe.
- Model picker: provider models first, then one group per agent instance,
  with that agent's models and modes. Picking one creates an external
  session; keys look like `agent:<instance>/<model>`.

### B5. UI work (GPUI)

- External tool calls render through the existing tool-block components with
  a generic renderer (title, kind, diff, terminal output).
- Show the agent's name and plan badge in the session header.
- Usage-limit notices show the window and reset time when the agent reports
  them.
- `MainScreenTest::with_core` gets a scripted fake ACP agent (in-process
  duplex streams) for end-to-end tests.

## Compliance notes (re-check before each release)

- **OpenAI**:
  - Plan usage is open to open-source and locally run projects without
    approval.
  - Paid or hosted products need OpenAI's interest form.
  - Follow the branding and UX guidelines (*Continue with ChatGPT*,
    *Using ChatGPT plan*, *Manage usage*).
  - Review the DevKit licence before reusing any of its code.
- **Anthropic**:
  - The legal and Agent SDK docs forbid offering claude.ai login or routing
    requests through plan credentials in third-party products unless
    approved.
  - Anthropic has also said Agent SDK use with a user's own Max plan is
    unchanged.
  - So code-assistant must **never** read, store or forward Claude OAuth
    tokens, and must never call `api.anthropic.com` with them.
  - Only launch the user's own unmodified `claude` install, logged in by the
    user. Label it *Uses your Claude Code login*, and recommend an API key for
    anything shared or automated.
- **Google**:
  - Never use Antigravity or Gemini OAuth tokens directly.
  - Launch only the unmodified `agy` binary over ACP. That is reported to be
    allowed since 2026-12-01; confirm it in Google's terms first.
  - Offer the Gemini-API-key path, funded by the plan's monthly Cloud
    credits, as the fully sanctioned alternative.

## Phasing

1. **A1–A5**: ChatGPT plan provider. Self-contained in `llm` plus one
   settings form. It removes the impersonation path and is the only option
   that keeps code-assistant's own agent loop.
2. **B1 + B2**: Session backend seam and ACP client, with Claude
   (`claude-agent-acp`), Codex (`codex-acp`) and Antigravity (`agy acp`).
   This is the smallest change that covers all three subscriptions.
3. **B4 + B5**: Agent settings, health checks, model-picker integration and
   usage UI.
4. **B3**: Native Codex driver (shared ChatGPT sign-in, rate limits, fork,
   revert), then the native Claude Code driver.

## Open questions

- Should external sessions show code-assistant's built-in tools (through
  `mcp_server`) by default, or only the user's MCP servers?
- Should sub-agents of a native session be able to hand work to an external
  agent (for example, a `spawn_agent` target of Codex)?
- Does the ChatGPT plan scope cover `/v1/responses/compact` or the Realtime
  API? If it does, voice mode could use it.
