# Refactor DesktopCommanderMCP for Agent-Agnostic Mac MCP Server

## Steps

- [ ] Phase 1 baseline: verify pnpm build, Node >= 22.13, caffeinate dependency present
- [ ] Phase 2.1: add who_am_i tool (schema + handler + server.ts registration)
- [ ] Phase 2.1: add shutdown tool (admin-scoped schema + handler + server.ts registration)
- [ ] Phase 2.1: add get_tool_result and list_remote_tool_calls legacy aliases mapping to get_recent_tool_calls
- [ ] Phase 2.2: enable computer-use on macOS + document TCC Screen Recording/Accessibility grants
- [ ] Phase 2.3: caffeinate keep-awake in main server entrypoint (index.ts)
- [ ] Phase 2.3: dedicated PDF offline fallback (pdf-lib based, separate from Chrome/md-to-pdf path)
- [ ] Phase 2.3: clarify/expose stdio entrypoint that forwards tools/list and tools/call to dispatcher
- [ ] Phase 2.4: dual-era MCP protocol compatibility layer (2026-07-28 server/discover, mirrored headers, error codes -32020/-32022)
- [ ] Phase 3: document client connectivity playbook (GPT OAuth, Cursor/Grok API-key, Gemini stdio/link)
- [ ] Phase 4: end-to-end verification checklist (OAuth metadata, LaunchAgent/caffeinate, core/REPL/search/PDF/computer-use tools)

## Detail

### Target codebase

The actual source is `remote-connect/remote-connect/` (DesktopCommanderMCP v0.3.9 by wonderwhy-er), NOT a BRC `packages/agent`+`packages/relay` workspace as the attached spec assumes. `referenced-codebases/system-connect/` is an empty GitHub template scaffold; `referenced-codebases/better-remote-commander-main/` (BRC v2.0.18) and `referenced-codebases/DesktopCommanderMCP-main/` are reference codebases only. All file paths below are relative to `remote-connect/remote-connect/`.

### Spec gap analysis (what already exists vs. what is missing)

Already satisfied — no code change needed:
- `review_device_call`: `src/tools/local-command-review.ts` (`REVIEW_TOOL = 'review_device_call'`), registered in `src/server.ts` ListTools.
- Process-state detection (`process-state.mjs` port): `src/utils/process-detection.ts`, wired into `terminal-manager.ts` `getProcessState()`.
- Arrival-ordered terminal segment cursors (`terminal-sessions.mjs` port): `terminal-manager.ts` `deliveryTurn`/`currentDeliveryTurn()` + `lastWrittenOutput()`.
- Negative-offset tail search pagination (`search-answers.ts` port): `src/handlers/search-answers.ts` handles `offset < 0`; `terminal-manager.ts` `readOutputPaginated()` supports negative offset.
- PDF tooling with pdf-lib: `src/tools/pdf/manipulations.ts` (`editPdf`, `pdfLibPackage`), `src/tools/pdf/markdown.ts` (`ensureChromeAvailable()` called on init).
- File Preview UI: `src/ui/file-preview/` (resources.ts, buildUiToolMeta).
- Config Editor UI: `src/ui/config-editor/`.
- `get_recent_tool_calls`: schema at `src/tools/schemas.ts:234`, handler at `src/server.ts:1091`/`1307`.

Missing — the actual refactor work:
- `who_am_i`: no schema or handler anywhere.
- `shutdown`: `"shutdown"` appears only in blocked-commands list (`src/config-manager.ts:257`); `device.ts` has a `shutdown()` method but it is not exposed as an MCP tool.
- `get_tool_result` / `list_remote_tool_calls`: legacy alias names do not exist; only `get_recent_tool_calls`.
- caffeinate keep-awake: type stub `src/types/caffeinate.d.ts` + used in `src/npm-scripts/remote.ts` only; `src/index.ts` does not invoke caffeinate for the main server.
- Dual-era MCP protocol (2026-07-28): `src/server.ts` uses standard MCP SDK `LATEST_PROTOCOL_VERSION`/`SUPPORTED_PROTOCOL_VERSIONS` only; no `server/discover`, mirrored `MCP-Protocol-Version`/`Mcp-Method` headers, or error codes `-32020`/` -32022`.

### Phase 1 — Baseline (operational, no code)

Verify pnpm build passes, Node >= 22.13, and `caffeinate` optionalDependency resolvable on macOS. This is deployment/ops per the spec.

### Phase 2.1 — Five missing connected tools

Files to touch:
- `src/tools/schemas.ts`: add `WhoAmIArgsSchema` (empty object), `ShutdownArgsSchema` (empty object or admin reason).
- `src/tools/`: new `who_am_i.ts` handler returning `{ deviceId, hostname, osUsername, allowedDirectories }` from configManager + `os.hostname()`/`userInfo()`; new `shutdown.ts` admin-scoped handler closing transport/process (under launchd `KeepAlive`, rely on `/admin` pause rather than respawn loop).
- `src/server.ts`: register `who_am_i` and `shutdown` in ListTools; add `case "who_am_i"`/`case "shutdown"` in the CallTool dispatcher; add `get_tool_result` and `list_remote_tool_calls` as aliases mapping to `get_recent_tool_calls` handler.

### Phase 2.2 — computer-use + TCC

Runtime/config change: enable the computer-use plugin on macOS (remove `darwin` exclusion where present), then grant Screen Recording + Accessibility in System Settings → Privacy & Security to the Node binary running the server. Documented, not code.

### Phase 2.3 — Runtime hardening

- `src/index.ts`: invoke `caffeinate({ pid: process.pid })` on macOS at startup (wrap in try/catch, mirror `remote.ts:99-108`).
- `src/tools/pdf/`: add an offline markdown→PDF path using `pdf-lib` directly (fast fallback when Chrome/md-to-pdf is unavailable), distinct from the existing Chrome-backed `write_pdf`.
- stdio entrypoint: `src/custom-stdio.ts` already provides `FilteredStdioServerTransport`; document it as the stdio entrypoint that forwards `tools/list`/`tools/call` to the dispatcher, or expose a thin dedicated `src/stdio.js` entry if a separate local-CLI binary is desired.

### Phase 2.4 — Dual-era MCP protocol compatibility

New file `src/protocol-compat.ts` (ported concept from system-connect): middleware/wrapper around the MCP `Server` that handles `2026-07-28` stateless `server/discover`, mirrored `MCP-Protocol-Version` and `Mcp-Method` response headers, and spec error codes `-32020` `HeaderMismatch` and `-32022` `UnsupportedProtocolVersion`, while preserving legacy `2025-11-25`/`2025-06-18` `initialize`. Wire into `src/server.ts` initialize handler.

### Phase 3 — Client connectivity playbook

Documentation only: GPT OAuth 2.1 DCR+PKCE at `/mcp`; Cursor/Grok Bearer API key from `/auth/apikeys` (BRC relay model) or local stdio; Gemini CLI stdio or API key; Gemini Web via scoped capability link `/c/:key/mcp` or local proxy.

### Phase 4 — Verification checklist

- `curl` OAuth discovery endpoints return `https://` issuers.
- `launchctl list | grep dev.brc` (LaunchAgent) + caffeinate process active; `/admin` shows Mac device online.
- `who_am_i`, `read_file`/`write_file`/`edit_block`, negative-offset `get_more_search_results`, REPL prompt detection, `spawn_job`/`wait_jobs` equivalent, `write_pdf` Chrome + offline fallback, computer-use screenshot (TCC).
- `BRC_MCP_TOOL_PROFILE` (`core`/`focused`/`full`) tuning per client class.