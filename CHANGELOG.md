# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.2.9] - 2026-12-26

Tracks pi 1.12.0 (skipping 1.11.0, whose pin PR #48 was not merged). No gem
API change: `src/modes/rpc/` (`rpc-types.ts`, `rpc-client.ts`, `rpc-mode.ts`,
`jsonl.ts`) and `docs/rpc.md` are byte-identical between pi 1.10.0 and 1.12.0,
so the JSONL RPC command/response/event shapes this gem drives are the same.
Verified against a real `pi --mode rpc` 1.12.0 (live specs green).

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `1.12.0` (from `1.10.0`).
  - `1.11.0` — decision and image models in `models.json` (`"type":
    "classifier"` / `"type": "image"`, `classifierModelOverrides` /
    `imageModelOverrides`); Claude Opus 5.6 / Sonnet 5.6 on `anthropic`;
    Gemini Helium as the Google AI Ultra default; Radius recommends the default
    model and shows `(sub)` / `(payg)` billing; `@` file completion inserts
    plain paths and file tools keep a leading `@` and Unicode spaces in paths;
    `ModelRuntime.dispose()` and `ToolDefinition.directCallError()` (SDK /
    extension API); faster long transcripts and long prompts; clickable
    Markdown file links (`markdown.showLinkUrls`). Fixes include an OAuth login
    being lost when pi exits during a token refresh after an RPC
    `new_session` (behavioral only, no wire change).
    Release notes: https://github.com/earendil-works/pi/releases/tag/v1.11.0
  - `1.12.0` — `semver` bumped to 7.8.6 (ReDoS fix, GHSA-rfgr-cjwv-66j6);
    `bash` tool timeout message now measures shell run time from when
    `spawn()` returned (#11613); Radius MCP install description and Google AI
    Ultra "Please sign in again" wording.
    Release notes: https://github.com/earendil-works/pi/releases/tag/v1.12.0
  - None of these change the RPC wire protocol used by this gem.

## [1.2.8] - 2026-12-14

Tracks pi 1.10.0. No gem API change: `src/modes/rpc/` (`rpc-types.ts`,
`rpc-client.ts`, `rpc-mode.ts`, `jsonl.ts`) and `docs/rpc.md` are
byte-identical between pi 1.9.1 and 1.10.0, so the JSONL RPC
command/response/event shapes this gem drives are the same. Verified against a
real `pi --mode rpc` 1.10.0 (live specs green).

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `1.10.0` (from `1.9.1`).
  - `1.10.0` — GPT-6.3 Astra (`gpt-6.3-astra`) on `openai` / `openai-codex`
    (no thinking level `off`); llama.cpp thinking levels taken from the chat
    template; faster rendering of long transcripts and non-ASCII text;
    `pi.registerPendingNamespace()` / `pi.getPendingNamespaces()` for tool
    namespaces that register late, and codemode scripts no longer wait for
    every MCP server before starting. Breaking (extension API only): the
    `codemode` tool's `reachesTools` now returns no tools; extensions that
    register tools late from `tool_call` must declare a pending namespace.
    Fixes: system prompt `model` section after a model switch for extensions,
    duplicate `AGENTS.md` via symlink/casing, Qwen Token Plan thinking toggle,
    spurious cache-miss notice. None of these touch the RPC wire protocol used
    by this gem.
    Release notes: https://github.com/earendil-works/pi/releases/tag/v1.10.0

## [1.2.7] - 2026-12-11

Tracks pi 1.9.1 (rolls up `1.9.0` and `1.9.1`). No gem API change:
`src/modes/rpc/rpc-types.ts`, `rpc-client.ts`, `rpc-mode.ts`, `jsonl.ts`, and
`docs/rpc.md` are byte-identical between pi 1.8.0 and 1.9.1, so the JSONL RPC
command/response/event shapes this gem drives are the same.

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `1.9.1` (from `1.8.0`).
  - `1.9.0` — Google AI Ultra plan sign-in (`/login google-ai-ultra`);
    codemode `api()` lookup for namespaces/tools, a shorter fixed `codemode`
    description, and a new `codemode` system-prompt section listing callable
    tools and MCP servers (`codemode.inlineBudget` now defaults to 0);
    case/punctuation-insensitive codemode tool names; `pi.getAllTools()`
    reports `outputSchema`; model `label` / `rank` in `/model`,
    `--list-models`, and fuzzy `--model` matching; llama.cpp model labelling
    and ordering. No breaking changes listed.
    Release notes: https://github.com/earendil-works/pi/releases/tag/v1.9.0
  - `1.9.1` — Radius memberships; the system prompt gains a `model` section
    naming the current model (follows model switches); Radius defaults to
    `deepseek-v4.1-flash` (`balanced` virtual model retired). Fixes: exported
    session header usage/cost now matches `/session`; faster resize/redraw of
    long transcripts with non-ASCII text; `pi update` keeps a Bun shebang; pi
    no longer hangs on exit / `/reload` / MCP disable when a stdio MCP
    launcher leaves a process holding its output (gives up after ~2.5s);
    wrapped MCP servers no longer leak on Windows. None of these touch the RPC
    wire protocol used by this gem.
    Release notes: https://github.com/earendil-works/pi/releases/tag/v1.9.1

## [1.2.6] - 2026-12-06

Tracks pi 1.8.0. No gem API change: `src/modes/rpc/rpc-types.ts`,
`rpc-client.ts`, `rpc-mode.ts`, `jsonl.ts`, and `docs/rpc.md` are
byte-identical between pi 1.7.0 and 1.8.0, so the JSONL RPC
command/response/event shapes this gem drives are the same. Verified against
a real `pi --mode rpc` 1.8.0 (live specs green).

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `1.8.0` (from `1.7.0`).
  - `1.8.0` — MCP `2026-07-28` (stateless revision; pi still tries
    `initialize` first, `"protocol": "2026-07-28"` in `mcp.json` forces it);
    published `mcp.json` JSON schema; `pi.appendUsage()` for extensions;
    OpenRouter `POST /images` models for codemode image generation; new
    OpenCode Go/Zen and Baseten decision models for `models.classify()`;
    `/model` lists unloaded llama.cpp models; `opencode` default model is now
    `kimi-k3.1-pro`. Two `prompt()` calls reaching an idle session in the same
    tick no longer fail with `Agent is already processing a prompt`; the second
    queues by its `streamingBehavior` (benefits RPC clients, no wire change).
    Breaking for extension / SDK authors and config only: `getShellConfig()`
    `commandTransport: "env"` for Git Bash on Windows; `SessionManager.open()`
    without `sessionDir` now creates `/new` / `/fork` / `/clone` sessions in
    the cwd's default session directory; `models.json` `"api":
    "openrouter-images"` for chat-completions image models must become
    `openrouter-chat-images`; on Windows an MCP `command` with embedded
    arguments must move them to `args`. None are used by this gem.
    Release notes: https://github.com/earendil-works/pi/releases/tag/v1.8.0

## [1.2.5] - 2026-11-29

Tracks pi 1.7.0 (rolls up `1.6.1` and `1.7.0`). No gem API change:
`src/modes/rpc/rpc-types.ts`, `rpc-client.ts`, and `docs/rpc.md` are
unchanged between pi 1.6.0 and 1.7.0, so the JSONL RPC
command/response/event shapes this gem drives are the same. The only
RPC-mode source changes landed in 1.6.1 and are internal: `jsonl.ts` no
longer rescans an incomplete line on every chunk (large lines, e.g. messages
with images, are no longer quadratic), and `rpc-mode.ts` handles SIGHUP on
Windows too and kills tracked detached `bash` children on exit. Both are
compatible with `Transport::Subprocess`. `src/modes/rpc/*` is untouched in
1.7.0. Verified against a real `pi --mode rpc` 1.7.0 (live specs green).

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `1.7.0` (from `1.6.0`).
  - `1.6.1` — codemode decision models (GitHub Copilot `gpt-6-luna-decisions`,
    Radius) and `responseId` in `models.classify()` results; per-notice
    settings (`notices.cacheMisses` / `cacheWarming` / `compactionCosts` /
    `reasoningDrops`) replace `showCacheMissNotices` (auto-migrated);
    `blockedKind` for extension dialogs; bash tool `full_output_error` /
    `fullOutputError` when truncated output can't be saved (an extra optional
    field on the `bash` RPC response, passed through untouched); default
    Mistral model is now `mistral-medium-latest`; `after_provider_response`
    fires for HTTP errors and retries on more providers; many provider retry /
    HTTP 400 fixes. Breaking for extension authors / settings only
    (`SettingsManager.getShowCacheMissNotices()` / `setShowCacheMissNotices()`
    removed in favor of `getNotices()` / `setNotice()`); not for RPC clients.
    Release notes: https://github.com/earendil-works/pi/releases/tag/v1.6.1
  - `1.7.0` — terminal session resume via the Program Resume Protocol
    (OSC 7577, interactive mode only); `--agent-dir <dir>` CLI flag (the
    command-line form of `PI_CODING_AGENT_DIR`; callers can already pass it
    through `args:`); Radius image generation and `{ aspectRatio, size }` for
    codemode `models.generateImages()`; GitHub Copilot prompt-cache
    preservation across thinking-level / tool changes; new Cloudflare,
    ant-ling, and Qwen default models. RPC mode now reports an invalid
    `models.json` as a startup diagnostic instead of only failing later with
    `Model "..." not found` / `No API key found` (surfaced via `on_stderr`).
    Breaking: install telemetry removed (`/api/report-install`,
    `enableInstallTelemetry` setting, `PI_TELEMETRY`); none are used by this
    gem.
    Release notes: https://github.com/earendil-works/pi/releases/tag/v1.7.0

## [1.2.4] - 2026-11-21

Tracks pi 1.6.0 (rolls up `1.5.1`, `1.5.2`, and `1.6.0`). No gem API change:
the JSONL RPC command/response/event shapes this gem drives are unchanged
between pi 1.5.0 and 1.6.0. The RPC-mode changes (`src/modes/rpc/rpc-mode.ts`,
`docs/rpc.md`) are shutdown behavior (1.5.1) and session-replacement event
ordering / stderr diagnostics (1.6.0); both are compatible with this gem.

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `1.6.0` (from `1.5.0`).
  - `1.5.1` — `pi auth login/logout` shell commands; idle prompt cache warming
    (`cacheWarming` now defaults to `"idle"`); Anthropic message threads;
    richer Mermaid rendering; GitHub Copilot classifiers; `pi update` package
    summaries; new default models (e.g. `anthropic` now defaults to Claude
    Opus 5.5). RPC mode: an extension's `ctx.shutdown()` while idle now exits
    immediately; after stdin EOF pi waits for pending work (e.g. MCP token
    refresh) before exiting, and a single SIGTERM/SIGHUP during shutdown no
    longer interrupts cleanup (a second signal still exits at once). This is
    compatible with `Transport::Subprocess#close` (stdin EOF, then bounded
    SIGTERM/SIGKILL escalation). Breaking for extension authors / model config
    only (`GrepOperations.readFile` no longer used for context lines;
    OpenAI-compatible requests omit empty `tools`). Not used by this gem.
    Release notes: https://github.com/earendil-works/pi/releases/tag/v1.5.1
  - `1.5.2` — interactive `Continue`/`Fork`/`Cancel` when a session's working
    directory no longer exists; `/import` cleanup fix; Anthropic OAuth client
    version fix. No RPC change.
    Release notes: https://github.com/earendil-works/pi/releases/tag/v1.5.2
  - `1.6.0` — GPT-6.2 Astra / Sol (Sol is the new default for `openai`,
    `azure`, `openai-codex`); find tool path patterns are now relative to the
    search directory; more provider errors (`Connection closed.`, socket
    error codes) trigger automatic retries; `undici` security update. RPC
    mode: after `new_session` / `switch_session` / `fork` / `clone`, extension
    `session_start` handlers run once (not twice) and events they emit (e.g.
    `entry_appended`) now reach the client, possibly before the command's
    response; session-replacement diagnostics go to stderr (surfaced via
    `on_stderr`); `pi.events` handler errors arrive as `extension_error`;
    `get_last_assistant_text` skips aborted/errored assistant messages.
    Response shapes are unchanged and the client already fans out
    unsolicited events independently of pending requests. Breaking for
    extension authors only (component `render()` returns `readonly
    string[]`). Not used by this gem.
    Release notes: https://github.com/earendil-works/pi/releases/tag/v1.6.0

## [1.2.3] - 2026-11-05

Tracks pi 1.5.0. No gem API change: the RPC mode sources (`src/modes/rpc/*`)
and `docs/rpc.md` are unchanged between pi 1.4.0 and 1.5.0, so the JSONL RPC
command/response shapes this gem drives are the same. The only wire-visible
addition is the optional `usage.cost.totalFromProvider` flag on assistant
messages, which passes through untouched.

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `1.5.0` (from `1.4.0`).
  - `1.5.0` — extension update changelogs (`pi.changelogPath`,
    `collapseChangelog`); faster incremental streaming/rendering of large tool
    calls; custom self-update commands (`PI_SELF_UPDATE_COMMAND` /
    `selfUpdateCommand`); GPT-6.1 Terra models; `pi.exec()` `maxBuffer` with a
    `truncated` result flag; provider-reported billed cost
    (`usage.cost.totalFromProvider`). Breaking for extension authors only: tool
    argument validation now runs on `@earendil-works/pi-schema` (TypeBox-only
    features such as `Type.Refine()`/codecs no longer apply; plain JSON Schema
    and MCP tools get the same coercion; validation error wording changed).
    Not used by this gem.
    Release notes: https://github.com/earendil-works/pi/releases/tag/v1.5.0

## [1.2.2] - 2026-10-30

Tracks pi 1.4.0. No gem API change: the RPC mode sources (`src/modes/rpc/*`)
and `docs/rpc.md` are unchanged between pi 1.3.0 and 1.4.0, so the JSONL RPC
command/response shapes this gem drives are the same. Verified against a real
`pi --mode rpc` 1.4.0 (live specs green).

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `1.4.0` (from `1.3.0`).
  - `1.4.0` — codemode `models.classify()` accepts `images`; generated
    `models.json` Models Configuration reference; compaction/branch summaries
    use the model's output limit (`reserveTokens` only controls when
    compaction starts); codemode queues for a free worker
    (`PI_CODEMODE_MAX_WORKERS`); provider attribution headers come from
    pi-ai's client identity; new default Copilot/NVIDIA/Xiaomi models; fixes
    for truncated-tool-call recovery, resumed-session extension tools,
    `grep` ignoring `RIPGREP_CONFIG_PATH`, and BOM-prefixed `mcp.json`.
    Release notes: https://github.com/earendil-works/pi/releases/tag/v1.4.0

## [1.2.1] - 2026-10-16

Tracks pi 1.3.0 (rolls up `1.2.0` and `1.3.0`). No gem API change: the RPC
mode sources (`src/modes/rpc/*`, `rpc-entry.ts`) and `docs/rpc.md` are
unchanged between pi 1.1.0 and 1.3.0, so the JSONL RPC command/response
shapes this gem drives are the same.

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `1.3.0` (from `1.1.0`).
  - `1.2.0` — CLI/TUI, extension API (`before_agent_start` becomes a
    `messageType` union; session counts as busy while a run starts), MCP
    (`pi mcp list --json` reports `resources: true`; non-object structured
    content), codemode, per-key OpenRouter model lists, and published
    `$schema` config schemas.
    Release notes: https://github.com/earendil-works/pi/releases/tag/v1.2.0
  - `1.3.0` — `sessionShareDestination` setting for `/share`; `kimi-coding`
    moves to Chat Completions (`models.json` base URL overrides must include
    `/v1`); model switching drops prior-model thinking; resumed sessions keep
    their active tools (`--tools +name`/`-name` applies on top); `--model`
    prefers the provider with credentials; retry/provider fixes.
    Release notes: https://github.com/earendil-works/pi/releases/tag/v1.3.0

## [1.2.0] - 2026-10-10

Tracks pi 1.1.0 (rolls up `1.0.1`, `1.0.2`, `1.0.3`, `1.0.4`, and `1.1.0`).
Verified against a real `pi --mode rpc` 1.1.0 (live specs green).

### Added
- `Event#aborted?` — true for an `agent_settled` event whose run was aborted
  (pi >= 1.1.0), so callers can tell a cancelled run from a finished one.

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `1.1.0` (from `1.0.0`).
  None of the intermediate releases alter the JSONL RPC command/response
  shapes this gem drives, so no gem API change is required.
  - `1.0.1` — CLI/TUI/MCP/provider/packaging batch: Nix flake install path;
    project-level overrides for user MCP servers; MCP Client ID Metadata
    Documents (`oauth.clientRegistration: "cimd"`); `pi.registerToolRenderer()`;
    Cloudflare Clef classifier models. Packaging: `brace-expansion` pinned to
    5.0.12 (security advisory) and `npm-shrinkwrap.json` removed from the
    published package. All CLI/TUI, MCP, codemode, or provider concerns.
  - `1.0.2` — adds `samplingParamsByThinkingLevel` to `models.json` for
    per-thinking-level sampling overrides on OpenAI-compatible APIs.
    Provider/config concern only.
  - `1.0.3` — renames the Azure provider `azure-openai-responses` → `azure`
    (breaking for `auth.json`/`models.json`/`settings.json` provider keys) and
    adds Azure Foundry Chat Completions deployments; codemode `image()`
    temp-file behavior; editor `Home`/`End` key changes. Provider/config,
    CLI/TUI, and codemode-local concerns, outside the RPC surface.
  - `1.0.4` — `--tools`/`--exclude-tools` accept `*` patterns and keep MCP
    tools unless an entry starts with `mcp__`; `--no-mcp` flag; codemode
    `tools.read()` returns an image block for image files. All CLI/TUI,
    codemode, MCP, or provider concerns.
  - `1.1.0` — adds program status reporting over OSC 7501, Claude Haiku 5.5
    (`anthropic/claude-haiku-5-5`), `+name`/`-name` entries for `--tools`,
    GPT-6 Luna image classification, and native llama.cpp decision models.
    The one RPC-adjacent change is additive: `aborted` is added to
    `agent_settled` session, extension, and JSON events so integrations can
    tell a cancelled run from a finished one; surfaced as `Event#aborted?`.
    `tool_execution_end` also gains `durationMs` (reachable via
    `event[:durationMs]`). All other changes are CLI/TUI, codemode, or
    provider concerns.

## [1.1.0] - 2026-10-01

Tracks pi 1.0.0. No gem API change; verified against a real `pi --mode rpc`
1.0.0 (live specs).

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `1.0.0` (from
  `0.87.1`). Upstream jumped its numbering from the `0.87.x` line straight
  to the `0.99.x` line and then to the `1.0.0` milestone; there are no
  intermediate `0.88`–`0.98` releases.
  None of the changes alter the JSONL RPC command/response shapes this gem
  drives, so no gem API change is required.
  - `0.99.0` is a large feature batch centered on the CLI/TUI and the
    TypeScript SDK/extension layer: built-in codemode, tool-search, and MCP
    extensions (QuickJS sandbox, `mcp.json`, `/mcp`, `pi mcp ...`); a new
    `system` theme that derives colors from the terminal palette (now the
    default); Sign in with ChatGPT for the OpenAI provider; experimental
    virtual models and llama.cpp/Jev classifier models; and image
    generation on `ModelRuntime`. These are CLI/TUI or TypeScript
    SDK/provider concerns, outside the JSONL RPC surface this gem speaks.
  - The one RPC-adjacent change is additive: successful `prompt`, `steer`,
    and `follow_up` responses now carry a per-input disposition, and
    `RpcClient.prompt()` also accepts `streamingBehavior`. This gem treats
    those responses as acks and does not read the new fields, and it does
    not send `streamingBehavior`, so the existing behavior is unchanged.
  - Built-in extensions/tools are now named `builtin:<name>` in RPC source
    info, diagnostics, and bug reports (was `<inline:name>`/`<builtin:name>`).
    This gem does not parse those identifier strings, so it is unaffected.
  - `0.99.1` is a provider maintenance patch: adds GPT-6.1 Sol
    (`gpt-6.1-sol`) to the OpenAI, Azure OpenAI, and OpenAI Codex providers
    (now the default OpenAI Codex model) and fixes `/login` with OpenAI in
    the bundled release. No RPC surface change.
  - `0.99.2` is an MCP/codemode and provider batch: MCP servers with the
    default codemode exposure stay out of the codemode description and no
    longer block the first prompt; adds `oauth.clientName` and an
    `auth: { provider }` option for HTTP MCP servers, a `describeNamespace()`
    codemode helper, Anthropic workload identity federation, and `/reload`
    enabling newly added `defaultTools`. All changes are CLI/TUI, codemode,
    or TypeScript SDK/provider concerns, outside the JSONL RPC surface this
    gem speaks, so no gem API change is required.
  - `1.0.0` is the stable milestone release and, despite the major version
    bump, carries no breaking change to the JSONL RPC command/response
    shapes this gem drives. It makes the TUI fullscreen by default
    (`tuiMode: "regular"` restores scrollback), shrinks codemode prompt
    tokens (~40%) with recovery-oriented errors, adds image generation in
    codemode (`models.generateImages()`), Radius `/login` + MCP setup,
    Anthropic copy-code login for headless setups, MCP OAuth hardening
    (`oauth.authServerMetadataUrl`, RFC 9207 `iss` checks, per-server
    credentials, scope-preserving step-up), and `quietStartup: "header"`.
    All are CLI/TUI, codemode, MCP, or provider concerns outside the RPC
    surface this gem speaks.

## [1.0.0] - 2026-09-23

First stable release. The public API (`PiAgent.session` / `PiAgent.open`,
`Session`, `Client`, `Event`, `Image`, the `Transport` contract, and the
error classes) has been unchanged since 0.3.0 across pi 0.83 through 0.87,
so this release marks it stable: from here on, breaking changes bump the
major version per SemVer.

No functional changes versus 0.3.2 beyond the pi pin bump below.

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `0.87.1` (from
  `0.84.4`). This skips the intermediate `0.85.0`, `0.85.1`, `0.86.0`,
  `0.86.1`, and `0.87.0` releases. Across all six releases, none of the
  changes alter the JSONL RPC command/response shapes this gem drives, so
  no gem API change is required.
  - `0.85.0`/`0.85.1` are CLI/TUI/provider/SDK feature-and-fix batches:
    persistent Claude thinking effort, fullscreen transcript controls,
    restorable in-memory sessions (`SessionManager.inMemory()`), GPT-6
    Astra, and a large batch of provider/streaming fixes. These are
    CLI/TUI or TypeScript SDK/provider concerns, outside the JSONL RPC
    surface this Ruby client speaks.
  - `0.86.0`/`0.86.1` list breaking changes confined to the TypeScript
    SDK/extension surface, not the JSONL RPC protocol: custom providers
    now read normalized `TranscriptContext` values; `ToolCall.arguments`
    and `ToolResultMessage.details` are restricted to JSON-compatible
    values; and the `user_bash` extension hook now fails closed. They also
    add prompt cache warming, `/bug` reporting, transcript-aware prompt/tool
    updates, an offline Radius model catalog, per-model compaction budgets,
    and the Meta Muse provider login. This gem implements neither pi
    providers nor extensions, so none of this affects it.
  - `0.87.0` adds canonical session context and extension boundaries,
    full-transcript context extensions (`context_with_system`), and
    per-model image input limits. Its breaking changes are all in the
    TypeScript agent-core/extension API (`shouldStopAfterTurn` removed in
    favor of `finishTurn`; a new `ContextEditEntry` in the `SessionEntry`
    union; `SessionManager` made canonical for provider context; expanded
    `TurnEndEvent`/`ExtensionEvent`). These are SDK/extension concerns and
    do not change the JSONL RPC command/response shapes this gem drives.
  - `0.87.1` is a provider/model maintenance patch: Claude Opus 5.5, GPT-6
    Sol, and GPT-6 Luna support (including GitHub Copilot), Grok 4.7 as the
    new xAI default, and fixes for compaction summaries, `--mode`
    validation, image-only messages, and Anthropic OAuth version reporting.
    All of these are CLI/provider concerns outside the JSONL RPC surface.
  - As with prior bumps, the additive `clear_queue` RPC command remains
    unwrapped by this gem; exposing a `clear_queue` helper is a possible
    future enhancement, not required for this bump.

## [0.3.2] - 2026-09-03

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `0.84.4` (from
  `0.84.3`). This is a CLI/TUI/provider/extension feature-and-fix batch;
  none of the changes alter the JSONL RPC command/response shapes this gem
  drives, so no gem API change is required.
  - v0.84.4 adds terminal capability overrides, `ui_prompt_start` /
    `ui_prompt_end` extension events, fullscreen selection-copy controls,
    and the experimental DeepSeek V4 Flash Vision model. These are
    CLI/TUI/provider or TypeScript extension-API concerns, outside the
    JSONL RPC surface this Ruby client speaks.
  - v0.84.4 adds a new `clear_queue` RPC command to retrieve and remove
    queued steering and follow-up messages (upstream #8432). This gem
    drives the queue via `Session#steer` / `Session#follow_up` but does not
    yet wrap `clear_queue`; the addition is purely additive and optional,
    so existing behavior is unaffected. Exposing a `clear_queue` helper is
    a possible future enhancement, not required for this bump.
  - v0.84.4 fixes resumed sessions corrupting the next appended entry when
    their JSONL file lacks a trailing newline (upstream #8345). This is a
    pi-side session-file persistence fix, not part of the RPC stream this
    gem's `Framer` parses, so it does not affect the gem.
- Bumped pinned upstream `pi-coding-agent` version to `0.84.3` (from
  `0.84.2`). This is a CLI/TUI/provider/extension fix batch; none of the
  changes alter the JSONL RPC command/response shapes this gem drives, so
  no gem API change is required.
  - v0.84.3 adds an optional Windows `powershell` tool, safer
    stage-verify-activate managed updates, and `/thinking` model/thinking
    controls (session-scoped selections persisted with `Ctrl+S`), plus a
    large batch of fixes. These are CLI/TUI/provider or TypeScript
    extension-API concerns, outside the JSONL RPC surface this Ruby client
    speaks.
  - v0.84.3 fixes JSON and RPC `toolcall_start` events omitting the tool
    call id and name (upstream #7953). This gem does not consume
    `toolcall_start` events, so it is unaffected and compatible as-is.
  - The v0.84.3 breaking change (renaming the `GoogleThinkingLevel` type to
    `GoogleApiThinkingLevel`) is a TypeScript SDK type, not part of the RPC
    protocol, so it does not affect this gem.
- Bumped pinned upstream `pi-coding-agent` version to `0.84.2` (from
  `0.84.1`). This is a CLI/TUI/provider/extension fix batch; none of the
  changes alter the JSONL RPC command/response shapes this gem drives, so
  no gem API change is required.
  - v0.84.2 adds fullscreen transcript search, a configurable
    `defaultTools` setting, and configurable fullscreen exit output, plus
    a large batch of fixes (managed-tool downloads delaying TUI startup,
    fullscreen search/scroll/selection, and many inherited provider fixes
    across OpenAI Responses, Google/Vertex, Bedrock, DeepSeek, and Mistral).
    All are CLI/TUI/provider or TypeScript extension-API concerns, outside
    the JSONL RPC surface this Ruby client speaks.
  - v0.84.2 fixes JSON and RPC `message_update` events dropping cumulative
    usage during streaming (upstream #7982). This gem does not read usage
    from streaming `message_update` deltas — it queries token usage via the
    `get_session_stats` RPC (`Session#session_stats`) — so it is unaffected
    and compatible as-is.

## [0.3.1] - 2026-08-07

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `0.84.1` (from
  `0.83.0`). This is a CLI/TUI/auth/provider/extension batch; none of the
  changes alter the JSONL RPC command/response shapes this gem drives, so
  no gem API change is required.
  - v0.84.1 adds the Qwen Token Plan Individual built-in provider, a
    `pi auth check` credential preflight command, fullscreen selection /
    scrolling improvements, and `terminate` support on blocked extension
    `tool_call` events, plus assorted fixes (Bun standalone startup, LaTeX
    spacing, fullscreen mouse volume, `Agent.reset()` during active runs).
    All are CLI/TUI/auth/provider or TypeScript extension-API concerns,
    outside the JSONL RPC surface this Ruby client speaks.
  - v0.84.0 (folded into this bump) is a CLI/TUI/provider/extension batch;
    none of the changes alter the JSONL RPC command/response shapes this
    gem drives, so no gem API change is required.
  - v0.84.0 changes the JSON/RPC `message_update` events to emit only
    `assistantMessageEvent` deltas, removing the cumulative `message` and
    `assistantMessageEvent.partial` fields (upstream #7290). This gem
    already assembles output from `text_delta` deltas
    (`Event#delta` reads `assistantMessageEvent["delta"]`) and never relied
    on the removed cumulative/partial fields, so it is compatible as-is.
  - Other headline changes — fullscreen TUI mode, Mermaid/LaTeX rendering,
    per-directory `AGENTS.override.md` context overrides, advanced custom
    model sampling, and the Baseten provider — are TUI/context/provider
    concerns outside the RPC surface this gem speaks.
  - The remaining breaking changes (renamed `ModelsRequestTransforms`, the
    v4 lane-based `Session`/`SessionRepo` harness APIs, remote-session
    client APIs, `ModelRegistry`/`ModelRuntime` signatures) are TypeScript
    library APIs consumed by native pi extensions, not the RPC protocol
    this Ruby client drives.

## [0.3.0] - 2026-07-31

### Added
- Transport death notification. When pi dies unexpectedly (OOM kill,
  missing binary after spawn, sandbox teardown), the client now learns
  immediately instead of waiting out the 30s ack / 300s event timeouts
  with a generic `TimeoutError`:
  - Transports may accept an `on_close:` callable alongside
    `on_message:`/`on_stderr:` and invoke it exactly once, with a short
    human-readable reason, when they reach a terminal state on their
    own — never for a caller-initiated `#close`. `Transport::Subprocess`
    implements this (reporting exit status or signal, and watching the
    child process itself so a descendant holding the stdout pipe open
    can't defer the notification). The contract is documented in
    `Transport` and the README's "Custom transports" section.
  - On notification, `Client` rejects in-flight request futures with the
    new `PiAgent::TransportClosedError` (a `ProtocolError` subclass with
    the reason on `#reason`) and wakes subscribers with a synthetic
    `Client::TRANSPORT_CLOSED_TYPE` message, which `Session` event
    streams re-raise as `TransportClosedError`. Later `request`/`notify`
    calls fail fast with the same error, and subscribers registered
    after the death get the notification replayed once.
  - Backward compatible: `Client#start` passes `on_close:` only when the
    factory accepts the keyword (or `**kwargs`); existing
    `(on_message:, on_stderr:)` factories keep their previous
    timeout-backstop behavior unchanged.
  - Subscriber callbacks are isolated during fanout: one raising
    subscriber no longer prevents the rest from receiving a message.

## [0.2.2] - 2026-07-30

### Added
- Added the optional `on_extension_ui_error` callback to `PiAgent.open`,
  `PiAgent.session`, and `PiAgent::Client`. Applications can now observe an
  Extension UI handler exception together with its request while the dialog
  still fails closed as cancelled. Exceptions raised by the observer are also
  isolated so they cannot prevent the cancellation response.

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `0.83.0` (from
  `0.82.1`). This is a CLI/provider/extension batch; none of the changes
  alter the JSONL RPC command/response shapes this gem drives, so no gem
  API change is required.
  - Adds `pi auth print-api-key` and `pi auth print-bearer-token` for
    exporting configured credentials to external clients, with automatic
    OAuth refresh and configurable minimum token validity. These are CLI
    subcommands, outside the RPC surface this gem speaks.
  - Adds headless OpenRouter sign-in (paste the redirect URL or
    authorization code when the loopback callback is unavailable) and
    Claude Opus 5 on GitHub Copilot with adaptive thinking and a 1M
    context window. Both are provider/`/login` concerns.
  - Exposes the session's resolved model scope as `ctx.scopedModels` to
    extensions, adds a `"pending"` stop reason for partial streaming
    messages, and surfaces raw provider stop reasons across Google,
    Anthropic, Bedrock, Mistral, and OpenAI (unmapped terminal reasons now
    surface as provider errors). These are SDK/extension and
    provider-stream concerns; RPC event payloads still flow through
    `PiAgent::Event` transparently.
  - **Breaking for TypeScript extensions only:** upstream upgraded bundled
    TypeBox aliases to 1.3.7, removing deprecated APIs (`Type.Base`,
    `Type.Awaited`, `Type.Promise`, `Type.AsyncIterator`, `Type.Iterator`,
    `Type.Options`, `Value.Mutate`) and fixing nullable-array tool-argument
    validation. This does not affect this Ruby gem, which does not author
    TypeBox schemas.
  - The remainder are inherited fixes (tool-output expansion status line,
    file-backed `SYSTEM.md`/`APPEND_SYSTEM.md` startup listing, worktree
    context double-load, llama.cpp usage accounting, session replacement
    during active responses, Git package install retries, `/model`
    selector, direct RPC bash bypassing `user_bash` handlers, resource
    metadata, and assorted provider fixes) that leave the RPC contract
    unchanged.

## [0.2.1] - 2026-07-25

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `0.82.1` (from
  `0.81.1`, rolling up `0.82.0` and `0.82.1`). This is a provider/tooling
  and reliability batch; none of the changes alter the JSONL RPC
  command/response shapes this gem drives, so no gem API change is required.
  - `0.82.1` adds Claude Opus 5 (Anthropic and Amazon Bedrock, with
    adaptive thinking), `ANTHROPIC_AUTH_TOKEN` bearer auth for
    Anthropic-compatible gateways, and faster/more resilient model
    catalogs (pi.dev revalidates with `If-None-Match`). It exposes the
    `outputPad` setting to custom message renderers and fixes
    compaction/branch summaries for header-only auth providers, `/models`
    hiding of unavailable scoped models, startup context-file `EISDIR`
    warnings, and llama.cpp catalog persistence. All provider/SDK/TUI
    concerns, leaving the RPC contract unchanged.
  - `0.82.0` details follow.
  - Adds constrained tool sampling (`Tool.constrainedSampling` with strict
    JSON Schema and OpenAI Lark/regex grammars) plus `supportsGrammarTools`
    / `supportsStrictTools` model capability metadata. This is an
    SDK/extension tool-configuration concern, not part of the RPC surface.
  - Adds OpenRouter OAuth PKCE and Kimi Code subscription sign-in via
    `/login`, and exposes `PI_SESSION_ID`, `PI_SESSION_FILE`, `PI_PROVIDER`,
    `PI_MODEL`, and `PI_REASONING_LEVEL` to commands run by built-in and
    factory-created bash tools.
  - Adds streaming `bash_execution_update` events for direct RPC bash
    commands, correlated with request IDs. These flow through
    `PiAgent::Event` transparently — it preserves the native payload on
    `#raw` and exposes `#type` as a symbol — so no gem change is needed to
    consume them.
  - The remainder are inherited provider/retry/model-catalog fixes (DNS
    lookup retries, OpenRouter cache breakpoints, protobufjs 7.6.5 security
    bump, catalog mtime and llama.cpp context fixes) that leave the RPC
    contract unchanged.

## [0.2.0] - 2026-07-23

Minor (not patch) release: besides the stream-truncation fix, the block form
of `Session#follow_up` and stream concurrency behave differently (see
Changed).

### Fixed
- `Session#prompt`, `#follow_up`, `#events`, and `#run` now drain through
  `agent_settled` instead of stopping at the first `agent_end`. Since pi
  0.80.4, `agent_end` marks only one low-level run and may be followed by an
  automatic retry, compaction retry, or queued continuation; stopping there
  could unsubscribe early and silently drop the final response events.

### Changed
- The block form of `Session#follow_up` now uses pi's streaming-aware `prompt`
  command, so sequential follow-ups start when the session is idle while
  the blockless form remains a direct, queue-only `follow_up` RPC command for
  active runs. High-level streams are now single-flight per session because
  pi events have no run IDs; overlapping streams raise `SessionError` instead
  of potentially consuming another run's `agent_settled` event.

## [0.1.18] - 2026-07-21

### Added
- `Session#available_thinking_levels`, wrapping the upstream
  `get_available_thinking_levels` RPC command (added in pi `0.81.0`).
  Returns the thinking levels supported by the current model as an array of
  strings (e.g. `["off", "low", "medium", "high"]`), or `["off"]` for a
  model without reasoning support. Complements the existing `set_thinking`.

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `0.81.1` (from
  `0.80.10`), covering both `0.81.0` and `0.81.1`.
  - `0.81.0` adds local llama.cpp model management, full provider
    extensions (extensions can register complete pi-ai providers), Qwen
    Token Plan built-in providers, and expanded usage accounting for
    tools, compaction, and branch summaries. The one change touching the
    JSONL RPC surface this gem drives is the new
    `get_available_thinking_levels` command, now exposed as
    `Session#available_thinking_levels`.
  - `0.81.1` adds resilient compaction/branch summaries that retry
    transient provider failures, emitting new `summarization_retry_*`
    lifecycle events (`summarization_retry_scheduled`,
    `summarization_retry_attempt_start`, `summarization_retry_finished`) to
    RPC consumers, plus checksummed release source archives. The retry
    events flow through `PiAgent::Event` transparently — it preserves the
    native payload on `#raw` and exposes `#type` as a symbol — so no gem
    change is needed to consume them.
  - No RPC commands or responses changed shape across either release, so
    the rest is provider/model/accounting concerns that leave the existing
    contract unchanged.

## [0.1.17] - 2026-07-17

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `0.80.10` (from
  `0.80.9`). Upstream is a Kimi Coding maintenance patch: K3 now uses
  adaptive thinking correctly (exposing its supported max level and
  replaying empty-signature thinking blocks), inherited Kimi Coding
  requests use Anthropic adaptive thinking effort without token budgets,
  and inherited Kimi K3 pricing/thinking-level metadata plus catalog
  generation for xAI models are fixed. All of these are provider/model
  metadata concerns; no new RPC commands were added and the JSONL RPC
  surface this gem drives is unchanged — this is a pin bump only.

## [0.1.16] - 2026-07-16

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `0.80.9` (from
  `0.80.8`). Upstream adds Kimi K3 support across built-in providers (Kimi
  Coding, Moonshot AI, Moonshot AI China, OpenRouter, Vercel AI Gateway)
  with deferred tool loading for extension-driven tool activation, switches
  xAI login to a prefilled device-authorization flow with Grok 4.5 as the
  default model, and removes older Grok variants from the built-in xAI
  catalog. All of these are provider/extension concerns; no new RPC
  commands were added and the JSONL RPC surface this gem drives is
  unchanged — this is a pin bump only.

## [0.1.15] - 2026-07-16

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `0.80.8` (from
  `0.80.7`). This release unifies model runtime and provider authentication:
  a new `ModelRuntime` centralizes model configuration, provider-owned
  `/login`, and dynamic provider catalogs; `/model` now refreshes configured
  providers in the background (with `pi update --models` to force an
  immediate catalog refresh); and xAI gains device-code OAuth login with
  Grok 4.5 Responses support (low/medium/high thinking). Several SDK/
  extension-facing breaking changes ship with it — the SDK's
  `CreateAgentSessionOptions.authStorage`/`modelRegistry` options are
  replaced by the async `modelRuntime` option, `AuthStorage` is no longer
  exported, redundant `ModelRuntime` projections and
  `ModelRegistry.getApiKeyAndHeaders()` are removed in favor of pi-ai
  `Models` methods and `ModelRuntime.getAuth()`, and extension-facing
  `ModelRegistry.refresh()` is now async. These are all SDK/extension
  concerns and do not affect the RPC command surface this gem drives. No
  new RPC commands were added, so the client API is unchanged — this is a
  pin bump only.

## [0.1.14] - 2026-07-15

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `0.80.7` (from
  `0.80.6`). This is a CLI/SDK/library maintenance batch: cache-friendly
  dynamic tool loading for extension tools (preserving prompt-cache
  prefixes on supported Anthropic and OpenAI Responses models), a `Ctrl+X`
  shortcut to copy the last/selected assistant message, native `xhigh` and
  `max` thinking levels for Claude Fable 5 across generated provider
  catalogs, inherited `toolChoice` support for OpenAI/Codex Responses, plus
  numerous provider/streaming fixes (OpenRouter context windows and session
  IDs, Bedrock auth, Cloudflare Workers AI credentials, Azure OpenAI
  reasoning replay) and removal of the system prompt's current date to fix
  cross-date cache invalidation. One SDK-level breaking change: the
  `openai-responses` `compat.sendSessionIdHeader` flag in `models.json` was
  removed in favor of `compat.sessionAffinityFormat`; this does not affect
  the RPC command surface this gem drives. No new RPC commands were added,
  so the client API is unchanged — this is a pin bump only.

## [0.1.13] - 2026-07-10

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `0.80.6` (from
  `0.80.5`). This is a CLI/SDK/library maintenance batch: an opt-in `max`
  thinking level (above `xhigh`, exposed across CLI, SDK, RPC model
  selection, and themes), request-wide input-token pricing tiers for
  long-context cost accounting, `~` home-directory expansion for the
  `shellPath` setting, plus fixes to post-compaction output-token
  budgeting, GPT-5.4/5.5/5.6 long-context cost/metadata, and Anthropic
  thinking-block preservation. No new RPC commands were added to the
  protocol surface this gem drives, so the client API is unchanged — this
  is a pin bump only.

## [0.1.12] - 2026-07-09

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `0.80.5` (from
  `0.80.3`). This range is a library/SDK and provider maintenance batch:
  Claude Sonnet 5 on Copilot and Bedrock prompt caching, GPT-5.6 metadata,
  refreshed model catalogs, bash-timeout validation, extension hooks
  (`before_provider_headers`, `InlineExtension`), session storage exports
  (`InMemorySessionStorage`, `JsonlSessionStorage`), custom jsonl session
  header metadata, and numerous provider/streaming fixes. No new RPC
  commands were added to the protocol surface this gem drives, so the
  client API is unchanged — this is a pin bump only.

## [0.1.11] - 2026-06-30

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `0.80.3`. This release
  adds two RPC commands to the protocol surface (`get_entries`, `get_tree`),
  a package `./rpc-entry` export for launching pi directly in RPC mode, and
  a raft of SDK/library-level changes (Claude Sonnet 5 support, `gpt-5.5` as
  the default OpenAI model, provider/streaming fixes). The existing RPC
  commands this gem drives are unchanged.

### Added
- `Session#entries(since:)` wraps the new `get_entries` RPC command: session
  entries in append order, including pre-compaction history and abandoned
  branches. Pass `since:` (a stable entry id) as a durable cursor to fetch
  only entries after it. Returns `{ "entries" => [...], "leafId" => ... }`.
- `Session#tree` wraps the new `get_tree` RPC command: the session as a tree
  of entries. Returns `{ "tree" => [...], "leafId" => ... }`.

## [0.1.10] - 2026-06-25

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `0.80.2` (rolls up
  0.80.0–0.80.2: the old global `@earendil-works/pi-ai` API moved to the
  `@earendil-works/pi-ai/compat` entrypoint and the selective `/base`
  provider entrypoints were removed; plus provider/auth resolution fixes
  (Bedrock, Cloudflare, Fireworks, OpenAI Responses/Codex), session-name
  newline normalization, and a `Ctrl+J` newline keybinding). These are
  SDK/library-level changes; no changes to the RPC protocol surface or the
  `--approve`/`--no-approve` flags this gem drives.

### Added
- `Session#follow_up` now accepts a block to drain the agent cycle the queued
  message triggers, mirroring `prompt`'s block contract. It is race-free —
  the event subscription is established before the message is sent, so none
  of the cycle's events are missed.
- `Session#events`: a lower-level, prompt-less drain of the agent event
  stream, for callers that subscribe before the cycle starts (e.g. from a
  thread). Mirrors `prompt`'s block/Enumerator contract. (The class docstring
  already referenced this method; it now exists.)

## [0.1.9] - 2026-06-22

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `0.79.10` (extension
  compaction events now carry `reason`/`willRetry` metadata, a safer
  `pi update` flow that installs the exact checked version, a `find` tool
  fix for nested git repository boundaries, and assorted streaming/docs
  fixes). Features/fixes only; no changes to the RPC protocol surface or the
  `--approve`/`--no-approve` flags this gem drives.

## [0.1.8] - 2026-06-20

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `0.79.9` (rolls up
  0.79.7–0.79.9: automatic light/dark theme mode, selective provider base
  entry points, Mistral prompt caching, chat-template thinking for
  OpenAI-compatible providers, and assorted provider/streaming/edit fixes).
  RPC-adjacent changes are additive only: compact results and compaction
  events now carry estimated post-compaction token counts, and RPC
  unknown-command errors now include the request id. No changes to the RPC
  protocol surface or the `--approve`/`--no-approve` flags this gem drives.

## [0.1.7] - 2026-06-16

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `0.79.6` (rolls up
  0.79.5–0.79.6: provider-scoped API key `env` overrides in `auth.json`, a
  global `httpProxy` setting, HTTP dispatcher respecting caller-provided
  `fetch` overrides, and assorted provider/streaming fixes; no changes to the
  RPC protocol surface or the `--approve`/`--no-approve` flags this gem
  drives).

## [0.1.6] - 2026-06-15

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `0.79.4` (rolls up
  0.79.2–0.79.4: automatic light/dark theme detection, Bash tool output
  truncation fixes, corrected OpenAI/Codex context-window metadata, project
  trust detection no longer reading global state from `$HOME`, and assorted
  fixes; no changes to the RPC protocol surface or the `--approve`/`--no-approve`
  flags this gem drives).

## [0.1.5] - 2026-06-09

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `0.79.1` (adds Claude
  Fable 5 model support, a global `defaultProjectTrust` setting to configure
  unresolved-trust behavior, prompt template argument defaults, extension
  autocomplete trigger characters, and assorted fixes; no changes to the RPC
  protocol surface or the `--approve`/`--no-approve` flags this gem drives).

## [0.1.4] - 2026-06-09

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `0.79.0` (cache-hit
  visibility in footer, richer SDK exports, and assorted fixes; the RPC wire
  protocol this gem drives is unchanged).
- **Behavior change in pi 0.79.0:** project-local inputs (`.pi/settings.json`,
  project extensions, resources, packages) are now trust-gated. In RPC mode pi
  does not prompt — without a saved trust decision it silently ignores them.
  Pass the new `approve: true` option to keep loading them (see Added).

### Added
- `approve:` option on `Client.new` / `PiAgent.session` / `PiAgent.open`:
  `true` appends `--approve` to the pi spawn args (trust the project),
  `false` appends `--no-approve` (explicitly ignore project inputs); the
  default `nil` leaves pi's own behavior untouched.

## [0.1.3] - 2026-05-29

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `0.77.0` (adds Claude
  Opus 4.8 metadata, `--exclude-tools`, and Codex subscription device login;
  no changes to the RPC protocol surface this gem drives).

## [0.1.2] - 2026-05-27

### Changed
- Minimum Ruby raised to `3.3.0` (Ruby 3.2 reached EOL 2026-04-01).

### Added
- GitHub Actions CI: rspec across Ruby 3.3, 3.4, 4.0, head; rubocop on 4.0.
- README badges (CI status, Gem version, License) and installation section.

## [0.1.1] - 2026-05-27

### Changed
- Bumped pinned upstream `pi-coding-agent` version to `0.76.0`.

## [0.1.0] - 2026-05-27

### Added
- Initial project scaffold.
- `Session#run` single-shot helper (pi print-mode equivalent).
- `Session` commands: `cycle_model`, `available_models`, `messages`,
  `last_assistant_text`, `compact`, `new_session`, `switch_session`.

### Fixed
- `Session#set_model` now sends `provider`/`modelId` (pi rejected the
  previous single `model` field).
- `Session#set_thinking` now sends the `set_thinking_level` command (pi
  has no `set_thinking` command).
