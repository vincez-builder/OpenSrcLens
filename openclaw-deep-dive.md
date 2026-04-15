# openclaw Deep Dive

> Published: 2026-04-15
> Version coverage: `2026.3.2` (commit `85377a2817`, 2026-03-02) → **`2026.4.15-beta.1` (commit `7694a926c4`)**
> Repo root: `/Users/vincez/Documents/Workspace/Github/openclaw` (outside the VSCode workspace, so references use full paths)
> Companion docs: [hermes-deep-dive.md](hermes-deep-dive.md) · [hermes-vs-openclaw.md](hermes-vs-openclaw.md)
>
> §2.1–2.18 describe the structural design as of `2026.3.2`; §2.19 covers the 6-week delta from 2026.3.2 to 2026.4.15-beta.1 (14,870+ commits). **The biggest change is the Dreaming subsystem — openclaw grew its first real self-improvement loop**.

---

## 2.1 Project Positioning & Target Users
- `package.json` description: "Multi-channel AI gateway with extensible messaging integrations" — `openclaw/package.json:2-4`
- Repo-root `VISION.md` exists — `openclaw/VISION.md`
- README 122 KB, CHANGELOG 528 KB — user-facing long-form prose
- Workspace SOUL.md template's first line: `# SOUL.md - Who You Are — You're not a chatbot. You're becoming someone.` — `openclaw/docs/reference/templates/SOUL.md`
- The core loop explicitly constructs `HEARTBEAT.md / BOOT.md / USER.md / IDENTITY.md` files — `openclaw/src/agents/workspace.ts:25-32`
- This is **a persistent AI aspiring to become "someone"**, not "an agent that completes tasks"

## 2.2 Technology Stack
- TypeScript/ESM, Node `>=22.12.0`, pnpm@10.23.0, `tsdown` for build, `tsx` for dev — `openclaw/package.json:245-248`
- Lint: `oxlint` + `oxfmt`; Test: `vitest` with **7 configs** (unit / gateway / channels / extensions / e2e / live / default)
- **Agent core is a closed-source SDK**: `@mariozechner/pi-agent-core@0.55.3` + `pi-ai@0.55.3` + `pi-coding-agent@0.55.3` + `pi-tui@0.55.3` — `openclaw/package.json:170-173`
- `ws@^8.19.0` (WebSocket), `express@^5.2.1`, `croner@^10.0.1`, `@sinclair/typebox@0.34.48` (tool schemas)
- Channels directly integrate official/community SDKs: `@whiskeysockets/baileys` (WhatsApp), `grammy` (Telegram), `@slack/bolt`, `@buape/carbon` (Discord), `@line/bot-sdk`, `@larksuiteoapi/node-sdk` (Feishu), `@discordjs/voice`
- Local capabilities: `@lydell/node-pty` / `sharp` / `pdfjs-dist` / `sqlite-vec@0.1.7-alpha.2` / `playwright-core@1.58.2` / optional `@discordjs/opus`
- **Peer deps**: `node-llama-cpp@3.16.2` (for local embedding inference) + `@napi-rs/canvas`
- **Supply-chain safety**: pnpm `minimumReleaseAge: 2880` — **48-hour minimum release delay** against npm new-version supply chain attacks — `openclaw/package.json:250`
- Workspace: `.` + `ui` + `packages/*` + `extensions/*` — `openclaw/pnpm-workspace.yaml`

## 2.3 Top-Level Architecture
- CLI entry `openclaw.mjs` (bin), dist `dist/index.js`; `openclaw/plugin-sdk` published as a subpath export for plugin authors — `openclaw/package.json:36-48`
- **Single-process**: gateway, agent runner, TUI, CLI, and channels all dispatched via subcommands in one process
- Gateway WebSocket server: `new WebSocketServer({...})` — `openclaw/src/gateway/server-runtime-state.ts:174`
- **`NodeRegistry`** is the heart of the multi-device control plane, with three maps: `nodesById / nodesByConn / pendingInvokes` — `openclaw/src/gateway/node-registry.ts:38-41`
- Native app directories: `apps/macos/` (Swift) / `apps/ios/` (Swift) / `apps/android/` (Kotlin) / `apps/shared/OpenClawKit/` (shared Swift Package)
- Additional subsystems: `acp/` (Agent Client Protocol) / `canvas-host/a2ui/` / `cron/` / `auto-reply/` / `link-understanding/` / `media-understanding/` / `node-host/` / `pairing/` / `plugins/` / **`memory-host-sdk/` (hosts Dreaming — see §2.19)**
- **Plugin SDK published as `./dist/plugin-sdk/` subpath** — plugins can be developed as standalone npm packages

## 2.4 Agent Framework & Main Loop
- **OpenClaw does not build its own main loop**. The real loop lives in `@mariozechner/pi-coding-agent` and `@mariozechner/pi-agent-core` — closed source
- Entry in one line: `await abortable(activeSession.prompt(effectivePrompt, { images }))` — `openclaw/src/agents/pi-embedded-runner/run/attempt.ts:1418-1420`
- Session creation: `createAgentSession({ cwd, agentDir, authStorage, modelRegistry, model, thinkingLevel, tools, customTools, sessionManager, settingsManager, resourceLoader })` — attempt.ts:869-881
- **Streaming subscriptions** via `params.session.subscribe(handler)`, listening to events: `message_start/update/end`, `tool_execution_start/update/end`, `agent_start/end`, `auto_compaction_start/end`
- **The `streamFn` field is replaceable** on `activeSession.agent.streamFn`:
  - Default `streamSimple`
  - Ollama native API uses `createOllamaStreamFn(baseUrl)` (bypasses the SDK to get reliable tool-call streaming) — attempt.ts:918-931
  - OpenAI Responses + direct openai uses WebSocket `createOpenAIWebSocketStreamFn(wsApiKey, sessionId, {signal})` — attempt.ts:932-941
- **Then a chain of streamFn middleware wrappers**:
  - `cacheTrace.wrapStreamFn` records multi-stage cache traces
  - `anthropicPayloadLogger.wrapStreamFn` (toggle-able)
  - `wrapOllamaCompatNumCtx` injects `num_ctx` (Ollama's default is 4096 otherwise) — attempt.ts:958-966
  - `wrapStreamFnTrimToolCallNames` strips stray whitespace from tool names
  - `dropThinkingBlocks`: Copilot/Claude paths sanitize `thinking` blocks from any downstream call to avoid provider rejections — attempt.ts:990-1008
  - `sanitizeToolCallIdsForCloudCodeAssist` (Mistral and other strict providers only accept `[a-zA-Z0-9]{9}`) — attempt.ts:1015-1034
  - `downgradeOpenAIFunctionCallReasoningPairs` — attempt.ts:1036-1057
- **Tool schemas use `@sinclair/typebox`** (`Type.Object(...)`), not Zod nor raw JSON Schema — `openclaw/src/agents/tools/memory-tool.ts:13-17`
- Tool registration is one-shot: `createOpenClawCodingTools({agentId, exec, sandbox, messageProvider, ...})` + `splitSdkTools({tools, sandboxEnabled})` which splits into `builtInTools` / `customTools` — attempt.ts:567,842-845
- **Session control**: `activeSession.steer(text)` interrupts mid-stream / `activeSession.abort()` / `activeSession.dispose()` — attempt.ts:1111,1141,1208
- **Hook system** (OpenClaw's primary extension surface): `before_prompt_build`, `before_agent_start`, `llm_input`, `before_compaction`, `after_compaction`, `agent_end`, `after_tool_call`, `message_*`, `session_*` — attempt.ts:632,685,1389-1413
- **Built-in tool list** (`openclaw/src/agents/tools/`): `agent-step`, `agents-list`, `browser`, `canvas`, `cron`, `gateway`, `image`, `memory` (search/get), `message`, `nodes`, `pdf`, `session-status`, `sessions-access`, `sessions-history`, `sessions-list`, `discord-actions-*`, `bash-tools.exec`, `apply-patch`
- **Unknown**: pi-agent-core's internal for-loop shape, token accounting, and tool stream chunk granularity are all inside the closed-source binary. OpenClaw's author `mariozechner` also maintains pi-agent-core, so they're effectively **the same author** — but the code is still closed

## 2.5 Model Access Layer
- 20+ providers have dedicated docs: anthropic / bedrock / claude-max-api-proxy / cloudflare-ai-gateway / deepgram / github-copilot / glm / huggingface / kilocode / litellm / minimax / mistral / moonshot / nvidia / ollama / openai / opencode / openrouter / qianfan / qwen / synthetic / together / venice / vercel-ai-gateway / vllm / xiaomi / zai — `openclaw/docs/providers/`
- Auth mode enum: `"api-key" | "aws-sdk" | "oauth" | "token"` — `openclaw/src/agents/model-auth.ts:64`
- **Multi-account rotation**: a full `auth-profiles/` subsystem (profiles/store/order/usage/oauth/repair/session-override)
- **Failover error classification** (affects cooldown priority): `auth_permanent, auth, billing, format, model_not_found, timeout, rate_limit, unknown` — `openclaw/src/agents/auth-profiles/usage.ts:6-15`
- OAuth paths cover Copilot / Codex / Chutes / Qwen / Moonshot / MiniMax; `minimax-portal-auth`, `qwen-portal-auth`, `google-gemini-cli-auth` live as extensions

## 2.6 Tool System
- `createOpenClawCodingTools(...)` returns all tools in one shot
- Sandbox toggle affects categorization: `splitSdkTools({tools, sandboxEnabled})`
- Schemas use `@sinclair/typebox` `Type.Object({...})`
- **Exec tool has three backends**: `bash-tools.exec-host-node.ts` (in-process), `bash-tools.exec-host-gateway.ts` (proxied through gateway to a device), `bash-tools.exec-runtime.ts`
- **Tool-result context guard**: `installToolResultContextGuard({agent, contextWindowTokens})` prevents tool output from blowing up the context — attempt.ts:887-895
- Oversized result truncation: `truncateOversizedToolResultsInSession`, `sessionLikelyHasOversizedToolResults`
- Tool-loop detection configurable per agent — attempt.ts:849-852
- **Visible tools gated by channel capabilities**: `listChannelSupportedActions` / `resolveChannelMessageToolHints` — attempt.ts:35-37 (whether a channel can react / send files / send images determines which tools the agent sees)

## 2.7 Memory
- **Two coexisting backends**: `qmd` (markdown files) and `vector` (native sqlite-vec or the LanceDB extension) — `openclaw/src/memory/backend-config.ts` + `openclaw/src/agents/tools/memory-tool.ts:79-83`
- **5 embedding providers**: `openai | local | gemini | voyage | mistral`; `auto` prefers local with remote fallback — `openclaw/src/memory/embeddings.ts:37-41`
- **Default local embedding** is `hf:ggml-org/embeddinggemma-300m-qat-q8_0-GGUF/embeddinggemma-300m-qat-Q8_0.gguf`, powered by the `node-llama-cpp@3.16.2` peer dep — `openclaw/src/memory/embeddings.ts:72-74`
- Vector store: `sqlite-vec` built in, `@lancedb/lancedb` as an extension
- Filesystem layer: `MEMORY.md / memory.md`, using `dev:ino:size:mtimeMs` inode identity for stale detection — `openclaw/src/agents/workspace.ts:52-53`
- **Advanced search features**: MMR re-ranking, temporal decay, query expansion, hybrid search, async search — corresponding test files under `openclaw/src/memory/`
- Embedding pipeline: batching + dedup + atomic reindex + readonly recovery
- **LanceDB plugin** (`openclaw/extensions/memory-lancedb/index.ts`):
  - `before_agent_start` hook for **auto-recall**: top-3 + min score 0.3, prepended to context — lines 543-567
  - `agent_end` hook for **auto-capture**: **only learns from user messages**, at most 3 entries per conversation, dedup at 0.95 cosine similarity — lines 585-644
- **Session compaction** calls `session.compact(customInstructions)` (SDK-provided); OpenClaw wraps it with `compactWithSafetyTimeout` plus `selectCompactionTimeoutSnapshot` / `shouldFlagCompactionTimeout` to distinguish prompt-timeout vs compaction-timeout — `openclaw/src/agents/pi-embedded-runner/compact.ts:664-666`

## 2.8 Knowledge & Skills
- `skills/` is a first-class top-level directory with **54 entries** — `openclaw/skills/`
- Loading entry `loadWorkspaceSkillEntries(effectiveWorkspace)` + `resolveSkillsPromptForRun({skillsSnapshot, entries, config, workspaceDir})` — attempt.ts:516,528
- **Env-var overrides**: `applySkillEnvOverrides` lets skill packages declare the env vars they need
- Skill install: `skills-install.ts` / `skills-install-download.ts` (with fallback tests)
- Bundled allowlist can be merged
- Workspace template inventory: `AGENTS.md, AGENTS.dev.md, BOOT.md, BOOTSTRAP.md, HEARTBEAT.md, IDENTITY.md, IDENTITY.dev.md, SOUL.md, SOUL.dev.md, TOOLS.md, TOOLS.dev.md, USER.md, USER.dev.md`

## 2.9 Self-Improvement / Learning Loop (old assessment as of 2026.3.2)
**Core conclusion (2026.3.2): OpenClaw has no trajectory-based self-improvement, no RL, and no automatic skill synthesis.**

- Repo search found no `rl_*` / `reward` / `trajectory` implementations
- The only "learning" loop was **memory-lancedb's auto-capture plugin**: only from user messages, max 3 entries per capture, dedup at 0.95 cosine similarity
- Session compaction = traditional LLM-summary style, fired via the SDK's `session.compact()`
- **Skills are installed manually** (via catalog), not synthesized from successful trajectories
- SOUL.md-level identity is enforced via value-aligned prompts asking the agent to read SOUL.md every turn
- **Unknown**: pi-agent-core is closed-source, and might contain a deeper learning loop not visible to me, but **the OpenClaw source tree shows zero trajectory self-improvement**

> **⚠️ The above assessment was invalidated in 2026.4.x** — the Dreaming subsystem introduced three-phase background memory consolidation. See §2.19.1.

## 2.10 Messaging Gateway / Multi-Channel
- 8 built-in chat channel IDs: `telegram, whatsapp, discord, irc, googlechat, slack, signal, imessage` — `openclaw/src/channels/registry.ts:7-16`
- **At least 21 channel plugins under `extensions/`**: `bluebubbles, discord, feishu, googlechat, imessage, irc, line, lobster, matrix, mattermost, msteams, nextcloud-talk, nostr, signal, slack, telegram, tlon, twitch, whatsapp, zalo, zalouser`
- Gateway WebSocket server: `new WebSocketServer({...})` at `openclaw/src/gateway/server-runtime-state.ts:174`
- **`NodeRegistry`** manages all device connections, sending `{type: "event", event: "node.invoke.request", payload: {id, nodeId, command, paramsJSON, timeoutMs, idempotencyKey}}` — `openclaw/src/gateway/node-registry.ts:121-131`
- **Default 30-second invoke timeout** (client and server agree): server 30_000, Swift `defaultInvokeTimeoutMs = 30_000` — `openclaw/apps/shared/OpenClawKit/Sources/OpenClawKit/GatewayNodeSession.swift:19`
- **Symmetric Android protocol**: `GatewaySession.kt, GatewayProtocol.kt, GatewayEndpoint.kt, GatewayEventHandler.kt, GatewayTls.kt, GatewayDiscovery.kt`
- **Pairing system**: 8-character code, alphabet `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` (excludes confusables 0/O/I/1), TTL 1 hour, max 3 pending, channel-isolated, path-traversal filtered — `openclaw/src/pairing/pairing-store.ts:13-16,54-60`
- **Control-plane vs data-plane separation**: `control-plane-audit.ts` / `control-plane-rate-limit.ts` / `control-ui.ts` (with CSP) / Canvas uses its own `WebSocketServer({noServer: true})` with independent auth
- mDNS discovery: `@homebridge/ciao@^1.3.5` + Android-side `GatewayDiscovery.kt`
- **Allowlist / gating**: `channels/allowlists/` / `channels/allow-from.ts` / `channels/mention-gating.ts` / `channels/command-gating.ts`
- **Unauthorized flood guard** + auth rate limit + control-plane rate limit

## 2.11 Execution / Compute Backends
- Three local exec backends: host-node (in-process) / host-gateway (proxied to a device node) / runtime abstraction
- pty: `@lydell/node-pty@1.2.0-beta.3` + pty-fallback tests + pty-cleanup tests
- **Docker sandbox**: `Dockerfile.sandbox`, `Dockerfile.sandbox-common`, `Dockerfile.sandbox-browser`
- **Podman support**: `setup-podman.sh` + `openclaw.podman.env`
- Sandbox permissions: `validate-sandbox-security.ts` / `tool-policy.ts` / `runtime-status.ts`; workspace access can be `rw` mode
- **Elevated access**: `exec.elevated` + `bashElevated` params + `exec-approval-manager.ts` for user approval flow
- **Node command policies**: 5 distinct `node-invoke-system-run-approval*.ts` files
- Device nodes declare commands/permissions in NodeSession
- iOS signing setup: `scripts/ios-configure-signing.sh`; Android gradle sub-tasks fully wired

## 2.12 Extensibility / Plugin Surface
- **Plugin SDK** published as subpath exports: `openclaw/plugin-sdk` + `openclaw/plugin-sdk/account-id`
- **Plugin discovery**: `discoverOpenClawPlugins(...)` scans and validates manifests — `openclaw/src/plugins/discovery.ts:1-46`
- **Path-safety block reasons**: `source_escapes_root / path_world_writable / path_suspicious_ownership` — `openclaw/src/plugins/discovery.ts:47-83`
- **PluginOrigin priority**: `config > workspace > global > bundled` — `openclaw/src/channels/plugins/catalog.ts:41-46`
- **Hook inventory**: `before_agent_start, before_prompt_build, llm_input, before_compaction, after_compaction, agent_end, after_tool_call, message_*, session_*`
- **No MCP** (Grep found no MCP client implementation). The extension mechanism is **private RPC + hooks**, not the MCP ecosystem
- **ACP (Agent Client Protocol) support**: `openclaw/src/acp/` has `server.ts`, `client.ts`, `translator.ts`, `event-mapper.ts` + dependency `@agentclientprotocol/sdk@0.14.1`

## 2.13 Compatibility
- Node `>=22.12.0`, TypeScript target `es2023`, module `NodeNext`
- Supports macOS / iOS / Android / Linux (Docker)
- Model API compat layer: `model-compat.ts` / `model.forward-compat.test.ts`
- **Provider quirk fixes**:
  - Google/Gemini turn ordering: `applyGoogleTurnOrderingFix` + `google-shared.ensures-function-call-comes-after-user-turn.test.ts`
  - Anthropic refusal magic-string replacement — `openclaw/src/agents/pi-embedded-runner/run.ts:80-91`
  - Mistral tool_call_id sanitization
  - Copilot thinking block drop

## 2.14 Performance & Overhead
- **Cache strategy**: Anthropic `cache_control` is tracked via `cacheTrace.wrapStreamFn` middleware; `cacheRetention` / `cacheControlTtl` are configurable, with a legacy compat path — `openclaw/src/agents/pi-embedded-runner/extra-params.ts:54,73,86-87`
- Usage stats fields: `lastCacheRead, lastCacheWrite, lastInput` + cumulative `input/output/cacheRead/cacheWrite/total` — `openclaw/src/agents/pi-embedded-runner/run.ts:94-115`
- **Session file prewarm**: `prewarmSessionFile(params.sessionFile)` + `trackSessionManagerAccess` — attempt.ts:793,801
- **Session manager LRU cache**: `openclaw/src/agents/pi-embedded-runner/session-manager-cache.ts`
- **History image pruning**: `pruneProcessedHistoryImages(messages)` idempotently cleans stale image blobs from old sessions — attempt.ts:1343-1346
- **History turn limit**: `getDmHistoryLimitFromSessionKey` + `limitHistoryTurns`
- **Context window guard**: `CONTEXT_WINDOW_HARD_MIN_TOKENS`, `CONTEXT_WINDOW_WARN_BELOW_TOKENS`, `evaluateContextWindowGuard` — run.ts:19-23
- CLI "cache preaction lazy module imports" commit optimizes startup
- **Per-session lane queue**: `enqueueCommandInLane` (`openclaw/src/agents/pi-embedded-runner/lanes.ts`, `openclaw/src/process/command-queue.ts`)
- Standalone serial test profile: `OPENCLAW_TEST_PROFILE=serial`
- **LOC 500-line cap as a lint rule**: `check:loc: node --import tsx scripts/check-ts-max-loc.ts --max 500` — `package.json:65`

## 2.15 Security & Trust
- **Pairing store file lock**: `retries: 10, factor: 2, min 100ms, max 10s, randomize: true`, stale 30s
- **Secrets baseline**: `.secrets.baseline` 435 KB + `.detect-secrets.cfg` + pre-commit hook
- **Custom lint rules** to prevent architectural regression: `check-no-pairing-store-group-auth.mjs` / `check-pairing-account-scope.mjs` / `check-no-random-messaging-tmp.mjs` / `check-channel-agnostic-boundaries.mjs` / `check-no-raw-channel-fetch.mjs`
- **TLS pinning**: `GatewayTLSPinning.swift` + `openclaw/src/gateway/server/tls.ts`
- Auth rate limit + flood guard
- **Browser sandbox has its own Docker image**
- **Host env policy generator**: `check:host-env-policy:swift` auto-generates the Swift-side host env security policy
- Control UI CSP
- `zizmor.yml` (GitHub Actions security scanner config)

## 2.16 Observability & Operations
- Logger: `tslog@^4.10.2` + `createSubsystemLogger("gateway/boot" / "agent/embedded")`
- **OTEL extension**: `openclaw/extensions/diagnostics-otel/`
- **Multi-stage cache trace**: `cacheTrace.recordStage("prompt:before"/"prompt:images"/...)`
- **Anthropic payload logger** as a standalone toggle
- Doctor commands: `openclaw/src/commands/doctor*` + sandbox/docker probes
- **Three dead-code tools**: `knip` + `ts-prune` + `ts-unused-exports`, each producing CI artifacts
- macOS auto-update `appcast.xml` (74 KB)
- Each run's `runId` + `sessionId` correlate traces; `redactRunIdentifier` for log scrubbing

## 2.17 Scale Signals (2026.3.2 measurements)
**Counted with cloc 2.08 (excluding node_modules / dist / build / .gradle / DerivedData / .build / Pods / .next / coverage):**

| Scope | Files | LOC |
|-----|------|----|
| src/ + extensions/ + apps/ + ui/ combined | 5,755 | **935,142** |
| TypeScript combined | 4,903 | **812,729** |
| Swift (apps/) | 541 | 74,818 |
| Kotlin (apps/) | 112 | 20,394 |
| src/ alone | 4,069 | 678,235 |
| src/ non-.test.ts TS | 2,480 | **391,026** |
| extensions/ alone | 789 | 117,231 |

- **Test files**: **1,772 `*.test.ts` files**
- **Git velocity**: total commits ≈16k as of 2026.3.2; **14,870 commits in the window** leading up to 2026.4.15-beta.1 alone (last 6 weeks)
- Version: `2026.3.2` → `2026.4.15-beta.1` (calendar versioning)
- extensions/ had 41 subdirectories → **106 plugin packages** after the v2026.4.x manifest split

## 2.18 Unique Innovation Points (2026.3.2 scope)
1. **SOUL.md + AGENTS.md identity injection**: positions the agent as "someone who is growing" rather than a tool
2. **21+ channel ecosystem** (including IRC / Matrix / Nostr / Twitch / iMessage via BlueBubbles / Feishu / Lark / Tlon)
3. **Gateway + multi-device Node RPC + three native apps** as a family topology
4. **iOS + macOS + Android share the same `GatewayProtocol`** (symmetric Swift/Kotlin implementations)
5. **Memory auto-capture learns ONLY from user messages** (explicit anti-self-poisoning)
6. **StreamFn as a wrappable middleware stack** (cacheTrace → numCtx → dropThinking → sanitizeToolId → downgrade → trimToolCallNames)
7. **`minimumReleaseAge: 2880`** — 48-hour supply-chain delay
8. **Custom lint guards against architectural regression** (5+ `check-*.mjs` rules)
9. **Fine-grained provider cooldown classification** (`billing / auth_permanent / rate_limit` have distinct priorities)
10. **LOC 500-line hard cap lint rule** (to prevent re-growing a god class)
11. **Calendar versioning** `2026.3.2`
12. **Pairing + TLS pinning + Control UI CSP + Flood guard** — a full transport-layer security stack
13. **LanceDB / sqlite-vec / local embeddinggemma-300m** — can run fully offline
14. **plugin-sdk as a standalone subpath export**
15. **knip + ts-prune + ts-unused-exports** — triple-stack dead-code detection
16. **(New in 2026.4.x) Three-phase Dreaming background memory consolidation** (see §2.19.1)
17. **(New in 2026.4.x) Active Memory sub-agent as default pre-reply phase** (see §2.19.2)

---

## 2.19 What's New in 2026.4.x (2026-03-02 → 2026-04-15)

**Release milestones**: `2026.3.2` (`85377a2817`, 2026-03-02) → `2026.4.15-beta.1` (`7694a926c4`, 2026-04-15). ~6-week window, **14,870+ commits** (sustained high-intensity iteration). The headline is **Dreaming** — openclaw finally grew a real learning loop.

### 2.19.1 Dreaming: Three-Phase Background Memory Consolidation (biggest addition)

**§2.9 previously stated "OpenClaw has no trajectory-based self-improvement, no automatic skill synthesis" — in v2026.4 this is no longer true** (skill synthesis still absent, but "consolidating experience into memory" now exists as a real code path).

Dreaming lives at [src/memory-host-sdk/dreaming.ts](openclaw/src/memory-host-sdk/dreaming.ts) **629 lines** + companion test `dreaming.test.ts`. Default is still opt-in (`DEFAULT_MEMORY_DREAMING_ENABLED = false`, `openclaw/src/memory-host-sdk/dreaming.ts:12`), but it has moved from experimental to stable. Plugin ownership is pinned to `memory-core` (`DEFAULT_MEMORY_DREAMING_PLUGIN_ID = "memory-core"`).

**Three-phase structure** (all registered as cron tasks by the `memory-core` plugin; each phase has its own enable toggle):

| Phase | Cron default | Lookback | Limit | Thresholds | Sources | Budget |
|------|----------|---------|------|-----|--------|-----|
| **Light** | `0 */6 * * *` (every 6 hours) | 2 days | 100 | dedupe 0.9 | daily / sessions / recall | fast / low / cheap |
| **Deep**  | `0 3 * * *` (3am nightly) | ≤30 days | 10 | min score 0.8, min 3 recalls, min 3 unique queries, recency half-life 14 days | daily / memory / sessions / logs / recall | balanced / medium / medium |
| **REM**   | `0 5 * * 0` (Sunday 5am) | 7 days | 10 | pattern strength ≥ 0.75 | memory / daily / deep | slow / high / expensive |

**Key constants** (`openclaw/src/memory-host-sdk/dreaming.ts:20-47`):

```ts
DEFAULT_MEMORY_LIGHT_DREAMING_CRON_EXPR = "0 */6 * * *";
DEFAULT_MEMORY_LIGHT_DREAMING_DEDUPE_SIMILARITY = 0.9;
DEFAULT_MEMORY_DEEP_DREAMING_CRON_EXPR = "0 3 * * *";
DEFAULT_MEMORY_DEEP_DREAMING_MIN_SCORE = 0.8;
DEFAULT_MEMORY_DEEP_DREAMING_MIN_RECALL_COUNT = 3;
DEFAULT_MEMORY_DEEP_DREAMING_MIN_UNIQUE_QUERIES = 3;
DEFAULT_MEMORY_DEEP_DREAMING_RECENCY_HALF_LIFE_DAYS = 14;
DEFAULT_MEMORY_DEEP_DREAMING_MAX_AGE_DAYS = 30;
DEFAULT_MEMORY_REM_DREAMING_CRON_EXPR = "0 5 * * 0";
DEFAULT_MEMORY_REM_DREAMING_MIN_PATTERN_STRENGTH = 0.75;
DEFAULT_MEMORY_DREAMING_SPEED = "balanced";
DEFAULT_MEMORY_DREAMING_THINKING = "medium";
DEFAULT_MEMORY_DREAMING_BUDGET = "medium";
DEFAULT_MEMORY_DREAMING_STORAGE_MODE = "separate"; // ← critical, see below
```

**Deep phase recovery sub-mode** (`openclaw/src/memory-host-sdk/dreaming.ts:33-38`) — auto-triggered when memory "health score" `< 0.35`, scans a 30-day window for up to 20 candidates, confidence ≥ 0.9 to enter the pool and ≥ 0.97 to auto-write:

```ts
DEFAULT_MEMORY_DEEP_DREAMING_RECOVERY_ENABLED = true;
DEFAULT_MEMORY_DEEP_DREAMING_RECOVERY_TRIGGER_BELOW_HEALTH = 0.35;
DEFAULT_MEMORY_DEEP_DREAMING_RECOVERY_LOOKBACK_DAYS = 30;
DEFAULT_MEMORY_DEEP_DREAMING_RECOVERY_MAX_CANDIDATES = 20;
DEFAULT_MEMORY_DEEP_DREAMING_RECOVERY_MIN_CONFIDENCE = 0.9;
DEFAULT_MEMORY_DEEP_DREAMING_RECOVERY_AUTO_WRITE_MIN_CONFIDENCE = 0.97;
```

This is **the first time the system has an automatic "memory health" safeguard** — when health dips, deep dreaming digs harder to backfill candidates.

**Storage separation** (fix #66412, `8c392f0019`): `storage.mode` default changed from `"inline"` to `"separate"`. Phase blocks now write to `memory/dreaming/{light|deep|rem}/YYYY-MM-DD.md` instead of polluting daily memory. This prevents dreaming output from drowning daily ingestion. **Ingestion date bucketing** (fix #67091, `4de56b18ba fix(dreaming): use ingestion date for dayBucket instead of file date`): buckets by **write time** rather than file mtime — otherwise stale content carried by complex sessions would mis-bucket into the future. **Session store pass-through** (fix #67315, `a1b01f0281 fix(memory-core): skip dreaming transcript ingestion via session store`): prevents dreaming output from being re-ingested by the session store, which would form a feedback-loop pollution.

**Comparison with the old §2.9 assessment**:

| Dimension | Old (2026.3.2) | New (2026.4.15-beta.1) |
|-----|--------------|---------------------|
| Self-improvement loop | None (only memory-lancedb auto-capture) | **Three-phase Dreaming** (light 6h, deep 24h, REM weekly) + recovery auto-backfill |
| Trigger | `agent_end` event | Cron-scheduled (registered by `memory-core` plugin) |
| What it learns | User-message embeddings | Extracts candidates from daily / sessions / recall / logs / memory; writes to separated dreaming files |
| Philosophy | "Only remember what the user said" | "Periodically consolidate experience into summaries + pattern synthesis + health backfill" |
| Anti-pollution | User-role only | Separate storage mode isolates dreaming output + session-store pass-through + ingestion-date bucketing |
| Still missing | Skill synthesis / RL | Same — dreaming output is still "memory", not "skills" |

**Comparison with hermes's nudge review agent**: both **consolidate experience into persistent structure**, but:
- hermes's nudge is **reactive post-turn** (fires every 10 iter, forks a new AIAgent on a daemon thread)
- openclaw's dreaming is **async cron-scheduled** (6h / 24h / weekly, registered by the memory-core plugin)

Each design has clear trade-offs: hermes reacts fast but adds daemon overhead to the main thread; openclaw is fully async, can batch, has latency but low coupling.

**Still missing**: skill synthesis (OpenClaw still relies on catalog manual installation), RL fine-tuning, weight self-modification — those three remain exclusive to hermes.

### 2.19.2 Active Memory: Memory Sub-Agent as Default Pre-Reply Phase

**New plugin** [extensions/active-memory/](openclaw/extensions/active-memory/) 2,027 lines (`openclaw/extensions/active-memory/index.ts`) — **spawns an independent sub-agent before the main reply** to recall relevant memories and prepend them to context.

**Key parameters** (`openclaw/extensions/active-memory/index.ts:19-46`):
- Default timeout 15 seconds (`DEFAULT_TIMEOUT_MS = 15_000`)
- Default agent id `"main"`
- Query mode: `"message" | "recent" | "full"` (default `"recent"`)
- Default recent user turns = 2, assistant turns = 1; char cap 220 / 180
- Cache TTL 15 seconds, max 1000 entries
- Max summary chars 220

**Prompt style options**: `balanced / strict / contextual / recall-heavy / precision-heavy / preference-only` — six levels of recall aggressiveness.

**No-recall sentinels** (`openclaw/extensions/active-memory/index.ts:33-46`) defines a set of "do not recall" strings (`"none" / "no_reply" / "nothing useful" / "no relevant memory" / "[]" / "{}" / "null" / "n/a" / "timeout"`) to prevent the sub-agent from injecting "empty result" text into context.

**Comparison with hermes's `delegate_task`**: hermes's `delegate_task` is an agent-triggered tool invoked for "go execute this sub-task". OpenClaw's active-memory is **unconditionally invoked as a RAG sub-agent before every main reply**. This is OpenClaw's first time elevating a sub-agent from "optional tool" to "default pre-stage".

### 2.19.3 Plugin Manifest-Driven Loading Refactor
- commits #65120 / #65259 / #65429 / #65459
- CLI, provider, and channel activation switched from "load everything + gate at runtime" to "load only what the manifest declares"
- Result: startup bloat reduced; test harness smoke configs tightened accordingly (multiple `test(parallels): harden smoke harness` commits)
- **Paired with the `check:loc` 500-line lint**, this is another signal of ongoing architectural convergence
- extensions subdirectories went from ~41 → **106 plugin packages**

### 2.19.4 Context Window Tightening
- fix #67277 `fix(context-window): Tighten context limits and bound memory excerpts`
- `memory_get` caps excerpt length by default + explicit continuation markers
- QMD reads aligned to the same excerpt contract
- Goal: prevent a single `memory_get` return from blowing up the context in long sessions — complements the existing `installToolResultContextGuard` from §2.7

### 2.19.5 LanceDB Cloud Storage Backend (feat #63502)
- The LanceDB plugin originally supported only local disk; now supports S3 and other object stores
- Implication: `extensions/memory-lancedb/` evolved from "pure local privacy" toward "cloud-shareable" — creates an opening for multi-device / team-shared memory
- **But the defaults remain local-first** (local embedding + sqlite-vec)

### 2.19.6 New Bundled Providers
- **LM Studio** (feat #53248): local model discovery / stream preload / memory-search embedding
- **Codex bundled**: Codex provider now ships a plugin-owned app-server harness, forward-compatible with `gpt-5.4-pro` (feat #66453)
- **GitHub Copilot embedding search** (feat #61718): Copilot as an embedding provider, reusing transport + token refresh
- **msteams federated credentials** (feat #53615): certificate + managed identity
- **Model Auth status card** (v2026.4.14+ / 2026.4.15-beta.1): OAuth health and rate limit visualization

### 2.19.7 Native Apps Layer
- **macOS Talk Mode** (feat #63539): experimental MLX speech provider for local STT/TTS without cloud round-trips; system-voice fallback
- All three native apps bumped to `2026.4.15-beta.1` (build `#cb790c858b`)
- No platform-level rewrites; focus was on server-/gateway-side polish

### 2.19.8 Continuous Security Hardening (8+ fixes in 6 weeks)
1. **Matrix DM pairing isolation** (fix #67294 `f8705f512b`, #67325 `2bfd808a83`): prevents pairing-store entries from authorizing room control; room traffic skips DM pairing-store reads
2. **Webchat `file://` URL rejection** (fix #67293 `1470de5d3e`): blocks remote-host `file://` URLs from being embedded as media
3. **LocalRoots containment** (fix #67298 `6e58f1f9f5`): gateway enforces path boundary on webchat audio embedding
4. **Trusted tool media passthrough tightening** (fix #67303 `52ef42302e`): `MEDIA:` tool-result passthrough anchored on registered built-in names; rejects client tool definitions that collide with built-in names
5. **Exec approval credential redaction** (fix #61077, #64790): exec approval prompts no longer leak credential material
6. **Workspace file symlink safety** (fix #66636): validates opened-file real paths via file descriptor before falling back to `realpath`; rejects symlink aliases
7. **MCP loopback auth** (fix #66665): bearer comparison uses constant-time `safeEqualSecret`; rejects non-loopback browser origins via `checkBrowserOrigin`
8. **Replay error classification** (fix #66475 `bd7418d4e9`): `connection mismatch replay errors` → `replay-invalid`

### 2.19.9 Agent Runtime / Session Management Fixes
- **Compaction reserve floor** (fix #65671): capped to model context window, preventing small-context local models (16K Ollama) from triggering overflow errors
- **Context-engine per-iteration ingest/assemble** (feat #63555 / fix #66930): graceful degradation to legacy engine on plugin resolution failure
- **Replay error classification** (fix #66475): `401 input item ID does not belong to this connection` → `replay-invalid` for clearer user guidance
- **Local-model "lean" mode** (feat #66495): `agents.defaults.experimental.localModelLean: true` drops heavyweight tools (browser/cron/message) for weak hardware
- **Session expiry classification** (fix #65028): `No conversation found with session ID` → `session_expired` (for Claude CLI recovery paths)
- **Tool name validation** (fix #66145): streamed unknown-tool retries only counted when the streamed message actually names an unavailable tool; incomplete names no longer reset the streak
- **Exec.finished node event dedup** (fix #67281 `5dcf526a43 fix: dedupe replayed exec.finished node events`)

### 2.19.10 Other Notable Changes
- **BlueBubbles webhook durability** (feat #66857 / fix #66816): persistent GUID dedup + file-backed cursor; replays via `/api/v1/message/query` after BB Server restart
- **Feishu hardening** (fix #66707): webhook transport, card action replay guards, mandatory encryption key enforcement
- **Gateway live docker flake handling** — multiple hardening commits (`4caa882476`, `89d2c145df`)
- **Runner SDK seam exported** (`943cb47274`)
- **QA private branch excluded from npm package** (`229eb72cf6 build: exclude private QA from npm package`)

### 2.19.11 Scale Changes

| Metric | 2026.3.2 | 2026.4.15-beta.1 |
|-----|---------|------------------|
| Version | 2026.3.2 | **2026.4.15-beta.1** |
| Extensions count | ~41 directories | **106 plugin packages** (after manifest split) |
| src/ TS files | ~4,069 | ~6,622 |
| New major subsystems | — | [src/memory-host-sdk/dreaming.ts](openclaw/src/memory-host-sdk/dreaming.ts), [extensions/active-memory/](openclaw/extensions/active-memory/) |
| Self-improvement loop | None | Three-phase Dreaming + Active Memory |
| Storage backends | sqlite-vec / LanceDB local | + LanceDB remote object storage |
| 6-week commits | n/a | **14,870** |

### 2.19.12 Judgment

In 6 weeks, openclaw did not just "add a few features" — **the arrival of Dreaming moves it from "only remembering what the user said" to "periodically consolidating its own experience", a fundamental philosophical turn**. It is **not copying hermes's nudge path**; it walked its own sleep-phase metaphor (light / deep / REM, clearly referencing human sleep cycles). Both projects are converging toward "the agent actively digests history", and they converge quite thoroughly — hermes's review agent and openclaw's deep dreaming serve nearly identical purposes, the only difference being reactive vs cron.

**Active Memory is the second structural turn**: promoting "whether to recall memory" from an agent-optional tool to **the default pre-reply sub-agent stage**. This reduces the main loop's thinking burden around "should I recall" but adds a 15-second-timeout sub-agent call before every main reply — a clear trade-off of cost for stability.

**Plugin manifest-driven activation** is a continuation of "engineering correctness" — another anti-god-class guardrail following the 500-line lint cap. **LanceDB cloud storage** creates the first opening for "multi-device shared memory" (though the default remains local-only). **Continuous security hardening** — 8+ fixes across pairing isolation, path containment, and constant-time auth — extends the old report's "TLS pinning + pairing + CSP + flood guard" line of thinking.

---

_End of deep dive. See [hermes-vs-openclaw.md](hermes-vs-openclaw.md) for cross-project comparison and scenario recommendations._
