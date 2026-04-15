# openclaw 深度解读

> 产出时间：2026-04-15
> 版本覆盖：`2026.3.2` (commit `85377a2817`, 2026-03-02) → **`2026.4.15-beta.1` (commit `7694a926c4`)**
> 仓库根：`/Users/vincez/Documents/Workspace/Github/openclaw`（非 VSCode workspace 内，引用以完整路径为准）
> 姐妹文档：[hermes-deep-dive.md](hermes-deep-dive-cn.md) · [hermes-vs-openclaw.md](hermes-vs-openclaw-cn.md)
>
> §2.1–2.18 描述 `2026.3.2` 时的结构性设计；§2.19 专门记录 2026.3.2 → 2026.4.15-beta.1 的 6 周增量（14,870+ commit）。**最大的变化是 Dreaming 子系统——openclaw 首次真正长出了一条自改进回路**。

---

## 2.1 项目定位 & 目标用户
- `package.json` 里的描述："Multi-channel AI gateway with extensible messaging integrations"——`openclaw/package.json:2-4`
- 仓库根下 `VISION.md` 存在——`openclaw/VISION.md`
- README 122 KB、CHANGELOG 528 KB——面向普通用户的长文
- 工作区 SOUL.md 模板的第一行：`# SOUL.md - Who You Are — You're not a chatbot. You're becoming someone.`——`openclaw/docs/reference/templates/SOUL.md`
- 核心循环显式构造 `HEARTBEAT.md / BOOT.md / USER.md / IDENTITY.md` 文件——`openclaw/src/agents/workspace.ts:25-32`
- 这是一个 **想成为"某个人"的永驻 AI**，不是"让 agent 完成任务"

## 2.2 技术选型
- TypeScript/ESM、Node `>=22.12.0`、pnpm@10.23.0、`tsdown` 做构建、`tsx` 做开发——`openclaw/package.json:245-248`
- Lint: `oxlint` + `oxfmt`；Test: `vitest` 有 **7 套 config**（unit / gateway / channels / extensions / e2e / live / 默认）
- **Agent 核心是闭源 SDK**：`@mariozechner/pi-agent-core@0.55.3` + `pi-ai@0.55.3` + `pi-coding-agent@0.55.3` + `pi-tui@0.55.3`——`openclaw/package.json:170-173`
- `ws@^8.19.0`（WebSocket）、`express@^5.2.1`、`croner@^10.0.1`、`@sinclair/typebox@0.34.48`（工具 schema）
- 各通道直接集成官方/社区 SDK：`@whiskeysockets/baileys`（WhatsApp）、`grammy`（Telegram）、`@slack/bolt`、`@buape/carbon`（Discord）、`@line/bot-sdk`、`@larksuiteoapi/node-sdk`（Feishu）、`@discordjs/voice`
- 本地能力：`@lydell/node-pty` / `sharp` / `pdfjs-dist` / `sqlite-vec@0.1.7-alpha.2` / `playwright-core@1.58.2` / optional `@discordjs/opus`
- **Peer dep**：`node-llama-cpp@3.16.2`（本地 embedding 推理用） + `@napi-rs/canvas`
- **供应链安全**：pnpm `minimumReleaseAge: 2880`（**48 小时最小发布延迟**，防 npm 新版突袭）——`openclaw/package.json:250`
- Workspace：`.` + `ui` + `packages/*` + `extensions/*`——`openclaw/pnpm-workspace.yaml`

## 2.3 顶层架构
- CLI 入口 `openclaw.mjs` (bin)，dist `dist/index.js`，并且 `openclaw/plugin-sdk` 作为子 export 发布供插件使用——`openclaw/package.json:36-48`
- **单进程**既承载 gateway、agent runner、TUI、CLI、channels——子命令分派
- Gateway WebSocket server：`new WebSocketServer({...})`——`openclaw/src/gateway/server-runtime-state.ts:174`
- **`NodeRegistry`** 是多设备控制面的心脏，三张 map：`nodesById / nodesByConn / pendingInvokes`——`openclaw/src/gateway/node-registry.ts:38-41`
- 原生 App 目录：`apps/macos/` (Swift) / `apps/ios/` (Swift) / `apps/android/` (Kotlin) / `apps/shared/OpenClawKit/` (共享 Swift Package)
- 额外子系统：`acp/` (Agent Client Protocol) / `canvas-host/a2ui/` / `cron/` / `auto-reply/` / `link-understanding/` / `media-understanding/` / `node-host/` / `pairing/` / `plugins/` / **`memory-host-sdk/`（承载 Dreaming，详见 §2.19）**
- **Plugin SDK 以 `./dist/plugin-sdk/` subpath 发布**，插件可以独立作为 npm 包开发

## 2.4 Agent 框架与主循环
- **OpenClaw 不自建 agent 主循环**。真正的循环在 `@mariozechner/pi-coding-agent` 和 `@mariozechner/pi-agent-core` 二进制里——闭源
- 入口一句话：`await abortable(activeSession.prompt(effectivePrompt, { images }))`——`openclaw/src/agents/pi-embedded-runner/run/attempt.ts:1418-1420`
- Session 创建：`createAgentSession({ cwd, agentDir, authStorage, modelRegistry, model, thinkingLevel, tools, customTools, sessionManager, settingsManager, resourceLoader })`——`attempt.ts:869-881`
- **流式订阅**走 `params.session.subscribe(handler)` 注册 eventbus：`message_start/update/end`、`tool_execution_start/update/end`、`agent_start/end`、`auto_compaction_start/end`
- **Stream 函数是可替换字段** `activeSession.agent.streamFn = ...`：
  - 默认 `streamSimple`
  - Ollama native API 用 `createOllamaStreamFn(baseUrl)`（绕开 SDK 以获得可靠 tool-call 流）——attempt.ts:918-931
  - OpenAI Responses + 直连 openai 用 WebSocket `createOpenAIWebSocketStreamFn(wsApiKey, sessionId, {signal})`——attempt.ts:932-941
- **然后是一整串 streamFn 中间件包装**：
  - `cacheTrace.wrapStreamFn` 记录多 stage cache trace
  - `anthropicPayloadLogger.wrapStreamFn`（可开关）
  - `wrapOllamaCompatNumCtx` 注入 `num_ctx`（不然 Ollama 默认 4096）——attempt.ts:958-966
  - `wrapStreamFnTrimToolCallNames` 去掉工具名的 stray whitespace
  - `dropThinkingBlocks`：Copilot/Claude 路径在任何后续调用都把 `thinking` block 净化掉——attempt.ts:990-1008
  - `sanitizeToolCallIdsForCloudCodeAssist`（Mistral 等严格 provider 只认 `[a-zA-Z0-9]{9}` 形态）——attempt.ts:1015-1034
  - `downgradeOpenAIFunctionCallReasoningPairs`——attempt.ts:1036-1057
- **工具 schema 使用 `@sinclair/typebox`** (`Type.Object(...)`)，不是 Zod 也不是 JSON Schema——`openclaw/src/agents/tools/memory-tool.ts:13-17`
- 工具注册一次性 `createOpenClawCodingTools({agentId, exec, sandbox, messageProvider, ...})` + `splitSdkTools({tools, sandboxEnabled})` 分成 `builtInTools` / `customTools`——attempt.ts:567,842-845
- **Session 控制**：`activeSession.steer(text)` 在流中插队 / `activeSession.abort()` / `activeSession.dispose()`——attempt.ts:1111,1141,1208
- **Hook 系统**（OpenClaw 的核心扩展点）：`before_prompt_build`, `before_agent_start`, `llm_input`, `before_compaction`, `after_compaction`, `agent_end`, `after_tool_call`, `message_*`, `session_*`——attempt.ts:632,685,1389-1413
- **内置工具清单**（`openclaw/src/agents/tools/`）：`agent-step`、`agents-list`、`browser`、`canvas`、`cron`、`gateway`、`image`、`memory`（search/get）、`message`、`nodes`、`pdf`、`session-status`、`sessions-access`、`sessions-history`、`sessions-list`、`discord-actions-*`、`bash-tools.exec`、`apply-patch`
- **不确定**：pi-agent-core 内部的 for-loop 形态、token 记账、tool stream chunk 粒度都在闭源二进制里。OpenClaw 作者 `mariozechner` 同时是 pi-agent-core 维护者，所以这两者**事实上同一作者**但代码仍是闭源的

## 2.5 模型接入层
- 20+ 家 provider 有独立文档：anthropic / bedrock / claude-max-api-proxy / cloudflare-ai-gateway / deepgram / github-copilot / glm / huggingface / kilocode / litellm / minimax / mistral / moonshot / nvidia / ollama / openai / opencode / openrouter / qianfan / qwen / synthetic / together / venice / vercel-ai-gateway / vllm / xiaomi / zai——`openclaw/docs/providers/`
- 认证模式枚举：`"api-key" | "aws-sdk" | "oauth" | "token"`——`openclaw/src/agents/model-auth.ts:64`
- **多账户轮换**：完整 `auth-profiles/` 子系统（profiles/store/order/usage/oauth/repair/session-override）
- **Failover 错误分类**（影响 cooldown 优先级）：`auth_permanent, auth, billing, format, model_not_found, timeout, rate_limit, unknown`——`openclaw/src/agents/auth-profiles/usage.ts:6-15`
- OAuth 路径覆盖 Copilot / Codex / Chutes / Qwen / Moonshot / MiniMax；`minimax-portal-auth`、`qwen-portal-auth`、`google-gemini-cli-auth` 作为 extensions

## 2.6 工具系统
- `createOpenClawCodingTools(...)` 一次性返回所有工具
- sandbox 开关影响分类：`splitSdkTools({tools, sandboxEnabled})`
- Schema 用 `@sinclair/typebox` `Type.Object({...})`
- **Exec 工具有三种后端**：`bash-tools.exec-host-node.ts`（本进程）、`bash-tools.exec-host-gateway.ts`（通过 gateway 代理到设备）、`bash-tools.exec-runtime.ts`
- **Tool result context guard**：`installToolResultContextGuard({agent, contextWindowTokens})` 防止工具输出撑爆 context——attempt.ts:887-895
- 超大结果截断：`truncateOversizedToolResultsInSession`、`sessionLikelyHasOversizedToolResults`
- Tool-loop detection 可按 agent 独立设置——attempt.ts:849-852
- **可见工具由通道能力决定**：`listChannelSupportedActions` / `resolveChannelMessageToolHints`——attempt.ts:35-37（每个通道能不能 react、发文件、发图片，决定 agent 能看到什么工具）

## 2.7 记忆机制
- **两套后端并存**：`qmd`（markdown 文件）和 `vector`（sqlite-vec 原生或 LanceDB 插件）——`openclaw/src/memory/backend-config.ts` + `openclaw/src/agents/tools/memory-tool.ts:79-83`
- **5 种 embedding provider**：`openai | local | gemini | voyage | mistral`，`auto` 优先 local，远程 fallback——`openclaw/src/memory/embeddings.ts:37-41`
- **Local embedding 默认** `hf:ggml-org/embeddinggemma-300m-qat-q8_0-GGUF/embeddinggemma-300m-qat-Q8_0.gguf`，通过 peer dep `node-llama-cpp@3.16.2`——`openclaw/src/memory/embeddings.ts:72-74`
- Vector store：`sqlite-vec` 内置，`@lancedb/lancedb` 作 extension
- 文件系统层：`MEMORY.md / memory.md`，用 `dev:ino:size:mtimeMs` inode identity 做 stale 检测——`openclaw/src/agents/workspace.ts:52-53`
- **搜索高级功能**：MMR re-ranking、temporal decay、query expansion、hybrid search、async search——在 `openclaw/src/memory/` 下有对应测试文件
- Embedding 流程：批处理 + 去重 + atomic reindex + readonly recovery
- **LanceDB 插件** (`openclaw/extensions/memory-lancedb/index.ts`)：
  - `before_agent_start` hook 做 **auto-recall**：top-3 + min score 0.3，prepend 到 context——lines 543-567
  - `agent_end` hook 做 **auto-capture**：**只从 user 消息学习**、每次最多 3 条、0.95 余弦相似度去重——lines 585-644
- **Session 压缩**走 `session.compact(customInstructions)`（SDK 提供），OpenClaw 包一层 `compactWithSafetyTimeout` 外加 `selectCompactionTimeoutSnapshot` / `shouldFlagCompactionTimeout` 区分 prompt 超时 vs 压缩超时——`openclaw/src/agents/pi-embedded-runner/compact.ts:664-666`

## 2.8 知识与技能
- `skills/` 是一等顶层目录，**54 个 entry**——`openclaw/skills/`
- 加载入口 `loadWorkspaceSkillEntries(effectiveWorkspace)` + `resolveSkillsPromptForRun({skillsSnapshot, entries, config, workspaceDir})`——attempt.ts:516,528
- **环境变量 override**：`applySkillEnvOverrides` 允许 skill 包声明自己需要的环境变量
- Skill 安装：`skills-install.ts` / `skills-install-download.ts`（含 fallback 测试）
- 可 merge bundled allowlist
- Workspace 模板清单：`AGENTS.md, AGENTS.dev.md, BOOT.md, BOOTSTRAP.md, HEARTBEAT.md, IDENTITY.md, IDENTITY.dev.md, SOUL.md, SOUL.dev.md, TOOLS.md, TOOLS.dev.md, USER.md, USER.dev.md`

## 2.9 自改进 / 学习回路（2026.3.2 时的旧判断）
**核心结论（2026.3.2）：OpenClaw 没有 trajectory-based self-improvement，也没有 RL，也没有 skill 自动合成。**

- 遍历仓库没有发现 `rl_*` / `reward` / `trajectory` 相关实现
- 唯一"学习"回路是 **memory-lancedb 插件的 auto-capture**：只从 user 消息抓、每次最多 3 条、0.95 余弦相似度去重
- Session 压缩 = 传统 LLM summary 式，SDK 的 `session.compact()` 触发
- **Skills 是人工 install**（catalog 下载），不是从成功轨迹合成的
- SOUL.md 层面靠价值观 prompt 让 agent 每次先读 SOUL.md
- **不确定**：pi-agent-core 是闭源二进制，可能含有我看不到的更深层学习回路，但 OpenClaw 源码层**完全看不到任何 trajectory self-improvement**

> **⚠️ 上述判断在 2026.4.x 已被推翻**——Dreaming 子系统引入了三相后台记忆整合回路。详见 §2.19.1。

## 2.10 消息网关 / 多通道
- 内置 8 个 chat channel id：`telegram, whatsapp, discord, irc, googlechat, slack, signal, imessage`——`openclaw/src/channels/registry.ts:7-16`
- **`extensions/` 下至少 21 个通道插件**：`bluebubbles, discord, feishu, googlechat, imessage, irc, line, lobster, matrix, mattermost, msteams, nextcloud-talk, nostr, signal, slack, telegram, tlon, twitch, whatsapp, zalo, zalouser`
- Gateway WebSocket 服务器：`new WebSocketServer({...})` 在 `openclaw/src/gateway/server-runtime-state.ts:174`
- **`NodeRegistry`** 管理所有设备连接，发送 `{type: "event", event: "node.invoke.request", payload: {id, nodeId, command, paramsJSON, timeoutMs, idempotencyKey}}`——`openclaw/src/gateway/node-registry.ts:121-131`
- **默认 30 秒 invoke 超时**（client 和 server 一致）：server 30_000、Swift `defaultInvokeTimeoutMs = 30_000`——`openclaw/apps/shared/OpenClawKit/Sources/OpenClawKit/GatewayNodeSession.swift:19`
- **Android 侧对称协议**：`GatewaySession.kt, GatewayProtocol.kt, GatewayEndpoint.kt, GatewayEventHandler.kt, GatewayTls.kt, GatewayDiscovery.kt`
- **Pairing 系统**：8 字符码，alphabet `ABCDEFGHJKLMNPQRSTUVWXYZ23456789`（排除易混淆 0/O/I/1）、TTL 1 小时、最多 3 个 pending、按 channel 隔离、过滤路径穿越——`openclaw/src/pairing/pairing-store.ts:13-16,54-60`
- **控制面 vs 数据面分离**：`control-plane-audit.ts` / `control-plane-rate-limit.ts` / `control-ui.ts` (带 CSP) / Canvas 专用 `WebSocketServer({noServer: true})` 独立 auth
- mDNS 发现：`@homebridge/ciao@^1.3.5` + Android 侧 `GatewayDiscovery.kt`
- **Allowlist / gating**：`channels/allowlists/` / `channels/allow-from.ts` / `channels/mention-gating.ts` / `channels/command-gating.ts`
- **Unauthorized flood guard** + auth rate limit + control-plane rate limit

## 2.11 执行 / 计算后端
- 本地 exec 三个后端：host-node (本进程) / host-gateway (代理到设备 node) / runtime 抽象
- pty：`@lydell/node-pty@1.2.0-beta.3` + pty-fallback 测试 + pty-cleanup 测试
- **Docker 沙箱**：`Dockerfile.sandbox`, `Dockerfile.sandbox-common`, `Dockerfile.sandbox-browser`
- **Podman 支持**：`setup-podman.sh` + `openclaw.podman.env`
- Sandbox 权限：`validate-sandbox-security.ts` / `tool-policy.ts` / `runtime-status.ts`；workspace 访问可选 `rw` 模式
- **Elevated access**：`exec.elevated` + `bashElevated` 参数 + `exec-approval-manager.ts` 处理用户审批
- **Node 命令策略**：5 个 `node-invoke-system-run-approval*.ts` 文件细分
- 设备节点 commands/permissions 在 NodeSession 声明
- iOS 签名生成脚本：`scripts/ios-configure-signing.sh`；Android gradle 子任务齐全

## 2.12 扩展性 / 插件机制
- **Plugin SDK** 作为 subpath export 发布：`openclaw/plugin-sdk` + `openclaw/plugin-sdk/account-id`
- **Plugin 发现**：`discoverOpenClawPlugins(...)` 扫描 + 清单验证——`openclaw/src/plugins/discovery.ts:1-46`
- **路径安全 block 原因**：`source_escapes_root / path_world_writable / path_suspicious_ownership`——`openclaw/src/plugins/discovery.ts:47-83`
- **PluginOrigin 优先级**：`config > workspace > global > bundled`——`openclaw/src/channels/plugins/catalog.ts:41-46`
- **Hook 类型清单**：`before_agent_start, before_prompt_build, llm_input, before_compaction, after_compaction, agent_end, after_tool_call, message_*, session_*`
- **没有 MCP**（Grep 未发现 MCP client 实现）。扩展机制是**私有 RPC + hook**，不是 MCP 生态
- **ACP (Agent Client Protocol) 支持**：`openclaw/src/acp/` 下有 `server.ts`, `client.ts`, `translator.ts`, `event-mapper.ts` + dependency `@agentclientprotocol/sdk@0.14.1`

## 2.13 兼容性
- Node `>=22.12.0`，TypeScript target `es2023`、module `NodeNext`
- 支持 macOS / iOS / Android / Linux (Docker)
- 模型 API 兼容层：`model-compat.ts` / `model.forward-compat.test.ts`
- **Provider quirks 修复**：
  - Google/Gemini turn ordering：`applyGoogleTurnOrderingFix` + `google-shared.ensures-function-call-comes-after-user-turn.test.ts`
  - Anthropic refusal magic string 替换——`openclaw/src/agents/pi-embedded-runner/run.ts:80-91`
  - Mistral tool_call_id 清洗
  - Copilot thinking block drop

## 2.14 性能与开销
- **Cache strategy**：Anthropic cache_control 通过 `cacheTrace.wrapStreamFn` 中间件追踪；`cacheRetention` / `cacheControlTtl` 可配，有 legacy 兼容路径——`openclaw/src/agents/pi-embedded-runner/extra-params.ts:54,73,86-87`
- Usage 统计字段：`lastCacheRead, lastCacheWrite, lastInput` + 累计 `input/output/cacheRead/cacheWrite/total`——`openclaw/src/agents/pi-embedded-runner/run.ts:94-115`
- **Session file prewarm**：`prewarmSessionFile(params.sessionFile)` + `trackSessionManagerAccess`——attempt.ts:793,801
- **Session manager LRU cache**：`openclaw/src/agents/pi-embedded-runner/session-manager-cache.ts`
- **History image pruning**：`pruneProcessedHistoryImages(messages)` 幂等清理旧 session 的图 blob——attempt.ts:1343-1346
- **History turn limit**：`getDmHistoryLimitFromSessionKey` + `limitHistoryTurns`
- **Context window guard**：`CONTEXT_WINDOW_HARD_MIN_TOKENS`, `CONTEXT_WINDOW_WARN_BELOW_TOKENS`, `evaluateContextWindowGuard`——run.ts:19-23
- CLI "cache preaction lazy module imports" commit 优化启动
- **Per-session lane 队列**：`enqueueCommandInLane` (`openclaw/src/agents/pi-embedded-runner/lanes.ts`, `openclaw/src/process/command-queue.ts`)
- 独立 serial test profile：`OPENCLAW_TEST_PROFILE=serial`
- **LOC 500 行上限的 lint 规则**：`check:loc: node --import tsx scripts/check-ts-max-loc.ts --max 500`——`package.json:65`

## 2.15 安全与信任
- **Pairing store 文件锁**：`retries: 10, factor: 2, min 100ms, max 10s, randomize: true`, stale 30s
- **Secrets baseline**：`.secrets.baseline` 435 KB + `.detect-secrets.cfg` + pre-commit hook
- **自研 lint 规则**防止架构退化：`check-no-pairing-store-group-auth.mjs` / `check-pairing-account-scope.mjs` / `check-no-random-messaging-tmp.mjs` / `check-channel-agnostic-boundaries.mjs` / `check-no-raw-channel-fetch.mjs`
- **TLS pinning**：`GatewayTLSPinning.swift` + `openclaw/src/gateway/server/tls.ts`
- Auth rate limit + flood guard
- **Browser sandbox 独立 Docker image**
- **Host env policy generator**：`check:host-env-policy:swift` 自动生成 Swift 侧 host env 安全策略
- Control UI CSP
- `zizmor.yml` (GitHub Actions 安全扫描器配置)

## 2.16 可观测性 & 运维
- Logger: `tslog@^4.10.2` + `createSubsystemLogger("gateway/boot" / "agent/embedded")`
- **OTEL 扩展**：`openclaw/extensions/diagnostics-otel/`
- **Cache trace 多 stage**：`cacheTrace.recordStage("prompt:before"/"prompt:images"/...)`
- **Anthropic payload logger** 独立开关
- Doctor 命令：`openclaw/src/commands/doctor*` + 沙箱/docker 探针
- **三套 dead code 工具**：`knip` + `ts-prune` + `ts-unused-exports`，各自 CI artifact
- macOS 自动更新 `appcast.xml` (74 KB)
- 每个 run 的 `runId` + `sessionId` 关联 trace，`redactRunIdentifier` 用于日志脱敏

## 2.17 规模信号（2026.3.2 口径）
**用 cloc 2.08 精确计数（排除 node_modules / dist / build / .gradle / DerivedData / .build / Pods / .next / coverage）**：

| 范围 | 文件数 | LOC |
|-----|------|----|
| src/ + extensions/ + apps/ + ui/ 总计 | 5,755 | **935,142** |
| TypeScript 总计 | 4,903 | **812,729** |
| Swift (apps/) | 541 | 74,818 |
| Kotlin (apps/) | 112 | 20,394 |
| src/ 单独 | 4,069 | 678,235 |
| src/ 非 .test.ts 的 TS | 2,480 | **391,026** |
| extensions/ 单独 | 789 | 117,231 |

- **测试文件**：`*.test.ts` 共 **1,772 个**
- **Git 活跃度**：2026.3.2 时总 commit ≈16k，2026.4.15-beta.1 时 **14,870 commit in window**（仅最近 6 周）
- 版本号：`2026.3.2` → `2026.4.15-beta.1`（日历版本）
- extensions/ 下 41 个子目录 → **106 插件包**（v2026.4.x manifest 拆分后）

## 2.18 独特创新点（2026.3.2 口径）
1. **SOUL.md + AGENTS.md 人格注入**：把 agent 定位为"成长中的某个人"而非工具
2. **21+ 通道生态**（含 IRC / Matrix / Nostr / Twitch / iMessage via BlueBubbles / Feishu / Lark / Tlon）
3. **Gateway + 多设备 Node RPC + 三平台原生 App** 的家庭拓扑
4. **iOS + macOS + Android 共用同一 `GatewayProtocol`**（Swift/Kotlin 对称实现）
5. **Memory auto-capture 显式只从 user 消息学习**（防自污染）
6. **StreamFn 作为可包装中间件栈**（cacheTrace → numCtx → dropThinking → sanitizeToolId → downgrade → trimToolCallNames）
7. **`minimumReleaseAge: 2880`** 48 小时供应链延迟保护
8. **自研 lint 守卫防止架构退化**（5+ 条 `check-*.mjs`）
9. **Provider cooldown 分类细**（`billing / auth_permanent / rate_limit` 独立优先级）
10. **LOC 500 行上限 lint**（防止再长出 god-class）
11. **日历版本号** `2026.3.2`
12. **Pairing + TLS pinning + Control UI CSP + Flood guard** 的完整 transport 层安全栈
13. **LanceDB / sqlite-vec / 本地 embeddinggemma-300m** 可完全离线
14. **plugin-sdk 作为独立 subpath export**
15. **knip + ts-prune + ts-unused-exports 三栈死代码检测**
16. **（2026.4.x 新）三相 Dreaming 后台记忆整合**（详见 §2.19.1）
17. **（2026.4.x 新）Active Memory 子 agent 默认前置阶段**（详见 §2.19.2）

---

## 2.19 2026.4.x 新增与变更（2026-03-02 → 2026-04-15）

**发布里程碑**：`2026.3.2` (`85377a2817`, 2026-03-02) → `2026.4.15-beta.1` (`7694a926c4`, 2026-04-15)。跨度约 6 周、**14,870+ commit**（持续高强度迭代）。最大一条线是 **Dreaming**——openclaw 终于也长出了一条真正意义上的"学习回路"。

### 2.19.1 Dreaming：三相后台记忆整合（最大新增）

**在 §2.9 里曾写「OpenClaw 没有 trajectory-based self-improvement，也没有 skill 自动合成」——这句话在 v2026.4 里已经不再成立**（skill 合成仍然无；但"从经验整合记忆"这条路径已经存在）。

Dreaming 实现在 [src/memory-host-sdk/dreaming.ts](openclaw/src/memory-host-sdk/dreaming.ts) **629 行** + 伴随测试 `dreaming.test.ts`。默认仍 opt-in（`DEFAULT_MEMORY_DREAMING_ENABLED = false`，`openclaw/src/memory-host-sdk/dreaming.ts:12`），但已从实验移到稳态，plugin 所有权挂在 `memory-core`（`DEFAULT_MEMORY_DREAMING_PLUGIN_ID = "memory-core"`）。

**三相结构**（全部由 `memory-core` 插件注册 cron 任务触发，默认开关各自独立）：

| Phase | Cron 默认 | Lookback | Limit | 阈值 | Sources | 预算 |
|------|----------|---------|------|-----|--------|-----|
| **Light** | `0 */6 * * *`（每 6 小时） | 2 天 | 100 | dedupe 0.9 | daily / sessions / recall | fast / low / cheap |
| **Deep**  | `0 3 * * *`（每晚 3 点） | ≤30 天 | 10 | min score 0.8、min 3 recall、min 3 unique query、recency half-life 14 天 | daily / memory / sessions / logs / recall | balanced / medium / medium |
| **REM**   | `0 5 * * 0`（每周日 5 点） | 7 天 | 10 | pattern strength ≥ 0.75 | memory / daily / deep | slow / high / expensive |

**关键常量**（`openclaw/src/memory-host-sdk/dreaming.ts:20-47`）：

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
DEFAULT_MEMORY_DREAMING_STORAGE_MODE = "separate"; // ← 关键，见下
```

**Deep phase 的 recovery 子模式**（`openclaw/src/memory-host-sdk/dreaming.ts:33-38`）——记忆"健康分"`< 0.35` 时自动触发，扫 30 天窗口最多 20 个候选，置信度 ≥ 0.9 进候选池、≥ 0.97 才允许自动写入：

```ts
DEFAULT_MEMORY_DEEP_DREAMING_RECOVERY_ENABLED = true;
DEFAULT_MEMORY_DEEP_DREAMING_RECOVERY_TRIGGER_BELOW_HEALTH = 0.35;
DEFAULT_MEMORY_DEEP_DREAMING_RECOVERY_LOOKBACK_DAYS = 30;
DEFAULT_MEMORY_DEEP_DREAMING_RECOVERY_MAX_CANDIDATES = 20;
DEFAULT_MEMORY_DEEP_DREAMING_RECOVERY_MIN_CONFIDENCE = 0.9;
DEFAULT_MEMORY_DEEP_DREAMING_RECOVERY_AUTO_WRITE_MIN_CONFIDENCE = 0.97;
```

这是**整个系统第一次有「记忆健康」自动防护**——不健康时 deep dreaming 会多挖候选回填。

**存储分离**（fix #66412, `8c392f0019`）：`storage.mode` 默认从 `"inline"` 改为 `"separate"`，phase block 写到 `memory/dreaming/{light|deep|rem}/YYYY-MM-DD.md`，不再污染每日 memory。这避免了 dreaming 产物让每日 ingestion 被 phase block 淹。**Ingestion date bucketing**（fix #67091, `4de56b18ba fix(dreaming): use ingestion date for dayBucket instead of file date`）：按**写入时间**而不是 file mtime 归桶——否则复杂 session 拖带的旧内容会错位到未来 bucket。**Session store 放行**（fix #67315, `a1b01f0281 fix(memory-core): skip dreaming transcript ingestion via session store`）：防止 dreaming 产物被 session 存储再次吞入，形成回流污染。

**与 §2.9 旧判断的对比**：

| 维度 | 旧 (2026.3.2) | 新 (2026.4.15-beta.1) |
|-----|--------------|---------------------|
| 自改进回路 | 无（只有 memory-lancedb auto-capture） | **三相 Dreaming**（light 6h、deep 24h、REM 周末）+ recovery 自动回填 |
| 触发方式 | `agent_end` 事件 | Cron 定时（`memory-core` 插件注册） |
| 学什么 | user 消息 embedding | 从 daily / sessions / recall / logs / memory 抽 candidate，写入分离 dreaming 文件 |
| 哲学 | "只记用户说过什么" | "定时把经验整合成摘要 + pattern 合成 + 健康回填" |
| 防污染 | 只取 role=user | separate storage mode 隔离 dreaming 产物 + session store 放行 + ingestion date bucketing |
| 仍没有 | skill 自动合成 / RL | 同上——dreaming 产物仍是"记忆"不是"技能" |

**对比 hermes 的 nudge review agent**：两者都是**把经验整合成持久结构**，但：
- hermes 的 nudge 是 **post-turn 反应式**（每 10 iter fork 新 AIAgent 在 daemon thread）
- openclaw 的 dreaming 是 **cron 异步式**（6h / 24h / 周末由 memory-core 插件定时触发）

两种设计都有明确取舍：hermes 响应快、但占主线程后 daemon 开销；openclaw 纯异步、能做大 batch、有延迟但天然低耦合。

**仍没有的**：skill 自动合成（OpenClaw 仍然靠 catalog 人工安装）、RL finetune、权重自修改——这三条 hermes 路径上仍然独一份。

### 2.19.2 Active Memory：记忆子 agent 成为主回复前置阶段

**新插件** [extensions/active-memory/](openclaw/extensions/active-memory/) 2,027 行（`openclaw/extensions/active-memory/index.ts`）——**在主 reply 前 spawn 一个独立子 agent** 去 recall 相关记忆，然后把结果 prepend 到 context。

**关键参数**（`openclaw/extensions/active-memory/index.ts:19-46`）：
- 默认 timeout 15 秒（`DEFAULT_TIMEOUT_MS = 15_000`）
- 默认 agent id `"main"`
- Query mode：`"message" | "recent" | "full"`（默认 `"recent"`）
- 默认 recent user turns 2 条、assistant turns 1 条；char 上限 220 / 180
- Cache TTL 15 秒、max 1000 条
- Max summary chars 220

**Prompt style 可选**：`balanced / strict / contextual / recall-heavy / precision-heavy / preference-only`——六档调 recall 积极程度。

**No-recall sentinels**（`openclaw/extensions/active-memory/index.ts:33-46`）定义了一组"不召回"字符串集合（`"none" / "no_reply" / "nothing useful" / "no relevant memory" / "[]" / "{}" / "null" / "n/a" / "timeout"`），防止子 agent 把"空结果"以文字形式注入 context。

**与 hermes `delegate_task` 对照**：hermes 的 `delegate_task` 是 agent 主动调用的工具，给的是"去执行这个子任务"；openclaw active-memory 是**无条件在每次主回复前跑一次**的 RAG 子 agent。这是 OpenClaw 首次把子 agent 从"可选工具"变成"默认前置阶段"。

### 2.19.3 Plugin Manifest-Driven Loading 重构
- commits #65120 / #65259 / #65429 / #65459
- CLI、provider、channel 激活从"全部加载 + 运行时 gate"变成"只加载 manifest 声明需要的部分"
- 结果：启动 bloat 减少，测试 harness 的 smoke 配置也相应收紧（多个 `test(parallels): harden smoke harness` 提交）
- **配合 `check:loc` 500 行上限 lint**，这是架构继续收敛的信号
- extensions 子目录数从 ~41 拆分到 **106 插件包**

### 2.19.4 Context Window 缩紧
- fix #67277 `fix(context-window): Tighten context limits and bound memory excerpts`
- `memory_get` 默认 cap 摘录长度 + 显式 continuation marker
- QMD 读取对齐相同 excerpt 契约
- 目标：长会话里不让单次 memory_get 返回把 context 撑爆——这是对 §2.7 既有 `installToolResultContextGuard` 的补充

### 2.19.5 LanceDB 云存储后端（feat #63502）
- LanceDB 插件原本只支持本地磁盘，现在支持 S3 等对象存储
- 含义：`extensions/memory-lancedb/` 从"纯本地隐私"路径演变为"可上云共享"——给多设备 / 团队共用记忆库开口子
- **但核心默认值仍然是本地优先**（local embedding + sqlite-vec）

### 2.19.6 新 Bundled Provider
- **LM Studio** (feat #53248)：本地模型发现 / stream preload / memory-search embedding
- **Codex bundled**：Codex provider 现带 plugin-owned app-server harness，前瞻 `gpt-5.4-pro`（feat #66453）
- **GitHub Copilot embedding search** (feat #61718)：Copilot 作为 embedding provider，重用 transport + token refresh
- **msteams federated credentials** (feat #53615)：certificate + managed identity
- **Model Auth 状态卡**（v2026.4.14+ / 2026.4.15-beta.1）：OAuth 健康、rate limit 可视化

### 2.19.7 Native App 层
- **macOS Talk Mode** (feat #63539)：实验性 MLX speech provider，本地 STT/TTS 不走云；system voice fallback
- 三套原生 App 版本号统一 bump 到 `2026.4.15-beta.1`（build `#cb790c858b`）
- 没有平台级重写，主要是服务器/gateway 侧的 polish

### 2.19.8 安全硬化连续修复（6 周内 8+ 条）
1. **Matrix DM 配对隔离**（fix #67294 `f8705f512b`, #67325 `2bfd808a83`）：阻止 pairing-store 条目越权 room 控制；room 流量跳过 DM pairing-store 读取
2. **Webchat `file://` URL 拒收**（fix #67293 `1470de5d3e`）：防止远程主机 `file://` 被嵌入媒体路径
3. **LocalRoots 包含检查**（fix #67298 `6e58f1f9f5`）：Webchat audio embedding 的 gateway 侧强制路径边界
4. **Trusted Tool Media Passthrough 收紧**（fix #67303 `52ef42302e`）：`MEDIA:` 工具结果透传锚定在已注册 builtin 名；拒绝和 builtin 同名的 client 工具定义
5. **Exec Approval 凭证脱敏**（fix #61077、#64790）：exec 审批 prompt 不再泄漏凭证材料
6. **Workspace 文件符号链接安全**（fix #66636）：通过 fd 验 real path 再 fallback realpath；拒绝 symlink 别名
7. **MCP loopback auth**（fix #66665）：bearer 用 constant-time `safeEqualSecret`，拒绝非 loopback 浏览器 origin via `checkBrowserOrigin`
8. **Replay 错误分类**（fix #66475 `bd7418d4e9`）：`connection mismatch replay errors` → `replay-invalid`

### 2.19.9 Agent Runtime / Session 管理修复
- **Compaction reserve floor**（fix #65671）：capped to model context window，防小 context 本地模型（16K Ollama）触发 overflow
- **Context-engine per-iteration ingest/assemble**（feat #63555 / fix #66930）：graceful degradation to legacy engine on plugin resolution failure
- **Replay error classification**（fix #66475）：`401 input item ID does not belong to this connection` → `replay-invalid` 给用户更清晰的提示
- **Local-model "lean" 模式**（feat #66495）：`agents.defaults.experimental.localModelLean: true` — 弱硬件下 drop browser/cron/message 重工具
- **Session expiry 分类**（fix #65028）：`No conversation found with session ID` → `session_expired`（Claude CLI 恢复路径）
- **Tool name validation**（fix #66145）：streamed unknown-tool retries 只在 streamed message 实际 name 一个不可用工具时才计数，incomplete name 不重置 streak
- **Exec.finished node 事件重复消除**（fix #67281 `5dcf526a43 fix: dedupe replayed exec.finished node events`）

### 2.19.10 其他值得记的
- **BlueBubbles webhook durability**（feat #66857 / fix #66816）：持久 GUID dedupe + 文件背书 cursor；BB Server 重启后 `/api/v1/message/query` 重播
- **Feishu 硬化**（fix #66707）：webhook transport、card action replay guard、强制加密 key
- **gateway live docker flake handling** 多个加固（`4caa882476`、`89d2c145df`）
- **Runner SDK seam 导出**（`943cb47274`）
- **QA 私有分支打包排除**（`229eb72cf6 build: exclude private QA from npm package`）

### 2.19.11 规模变化

| 指标 | 2026.3.2 | 2026.4.15-beta.1 |
|-----|---------|------------------|
| 版本号 | 2026.3.2 | **2026.4.15-beta.1** |
| Extensions 数量 | ~41 目录 | **106 插件包**（manifest 拆分后） |
| src/ TS 文件 | ~4,069 | ~6,622 |
| 主要新子系统 | — | [src/memory-host-sdk/dreaming.ts](openclaw/src/memory-host-sdk/dreaming.ts)、[extensions/active-memory/](openclaw/extensions/active-memory/) |
| 自改进回路 | 无 | 三相 Dreaming + Active Memory |
| Storage 后端 | sqlite-vec / LanceDB 本地 | + LanceDB 远端对象存储 |
| 6 周 commit 数 | n/a | **14,870** |

### 2.19.12 判断

6 周内 openclaw 不只是"多加了几个功能"——**Dreaming 的出现让它从"只记住用户说的"进化成"定时整合自己的经验"，这在设计哲学上是一次根本转向**。它**不是抄 hermes 的 nudge 路径**，而是走了自己的 sleep-phase 隐喻（light / deep / REM，明显对应人类睡眠相）；两者都在朝"agent 会主动消化历史"的方向收敛，而且收敛得很彻底——hermes 的 review agent 和 openclaw 的 deep dreaming 在用途上几乎一致，只是触发方式分别是 reactive 和 cron。

**Active Memory 是第二个结构性转向**：把"是否召回记忆"从 agent 的可选工具变成**默认的前置子 agent 阶段**。这降低了主 loop 对"是否需要 recall"的思考负担，但每次主回复前要加 15 秒超时的额外子 agent 调用——成本换稳定性的明确取舍。

**Plugin manifest-driven activation** 重构是"工程正确性"的延续——继 500 行上限 lint 之后的又一条反 god-class 护栏。**LanceDB 云存储后端** 第一次给"多设备共享一份记忆"留下了实现入口（虽然默认仍然 local-only）。**安全连续硬化** 8+ 条修复集中在配对隔离、路径包含、constant-time auth 三条主线——和旧报告里"TLS pinning + pairing + CSP + flood guard"的思路一脉相承。

---

_深度解读结束。横向对比与场景建议见 [hermes-vs-openclaw.md](hermes-vs-openclaw-cn.md)。_
