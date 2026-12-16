# 更新日志

格式要求：每个版本用 `## x.y.z` 开头（pi 靠它解析，用于更新后显示「Extension Updates」）。

## 2.10.14

**修复：git_read 增加超时、取消与进程树清理，避免异常 Git 永久 pending（issue #10）**

- runGit 默认 20s 超时（timeoutMs / PI_GIT_READ_TIMEOUT_MS，夹在 1s~120s），透传 AbortSignal，超时/取消时清理整棵进程树并硬兜底结算。
- 一次性 settleOnce 守卫，error/close/timeout/abort 结果互斥只结算一次；输出截断上限不变，只读白名单未动。
- 单测新增 issue #10 生命周期可靠性套件（24 项）。

## 2.10.13

**修复：后台回投轮询与计数改用异步 `.bg` 共享索引，不再每秒同步全量扫描（issue #9）**

- 新增 `.bg` 异步共享索引：`readdir`/`stat`/`read` 全走 `fs/promises`，单次最多 8 个并发文件操作。
- 以 `mtimeMs + size` 判定变化：未变化文件复用已解析对象，不再每秒重复 `JSON.parse`；单个损坏/半写/删除中文件只跳过自身。
- `pollBgTasks()` 先异步刷新索引再遍历；`bgCountSnapshot()` 只读内存索引（渲染与计数路径 0 同步扫盘）。
- 本地写盘/回收同步更新索引并推进代次，进行中的旧扫描整批丢弃，不覆盖新状态；claim、会话过滤与手动实时诊断语义不变。
- 单测新增 issue #9 套件（14 条）：异步索引、未变化复用、单文件变化、损坏隔离、扫描竞态、本地写即时可见、计数零同步扫盘。

## 2.10.12

**修复：看板右栏每帧同步读 2N 个后台任务文件导致 Pi 输入卡顿（issue #8）**

- 症状：看板右栏每次渲染都调用 `pendingBgCount()` + `abandonedBgCount()`，各自全量 `listBgTasks()`（`readdirSync` + 每个 `.bg/*.json` 一次 `readFileSync` + `JSON.parse`）→ 每帧 2N 次同步读；n=189 时实测每帧 378 次读、中位 135ms，在 Herdr/Tabby 里打字肉眼可见地卡。
- 根因：`assistantLines()` 每帧直接读这两个计数函数，没有缓存；同文件里 `cachedMcp` / `cachedPlugins` / `cachedAssistants` 早就都是缓存快照，唯独 bg 计数漏了这一环。`noteBgBusySkip()` 里还有一次全扫 `listBgTasks()`。
- 修法：
  - `delegate.ts` 新增 `BG_COUNTS_TTL_MS = 1000` 计数快照（`bgCountSnapshot()` / 纯函数 `countBgTasks()`）：同一次扫描算出 pending + abandoned 并缓存 1 秒；快照 key 带 `currentSessionFile` / `currentSessionId`，换会话自动失效。
  - 失效点：`writeBgTask()` 写盘成功后、`reapDeliveredBgTasks()` 删了文件时、`rememberCurrentSession()` 刷新会话身份后调用 `invalidateBgCounts()`。
  - `pendingBgCount()` / `abandonedBgCount()` / `undeliveredBgCount()` 改走快照；`noteBgBusySkip()` 复用 `pendingBgCount()`，不再自己全扫。`pollBgTasks()` 的同步扫描保留不动。
  - `scripts/unit.mjs` 新增 issue #8 套件：零 IO 证明（绕过写函数删文件后缓存仍在）、`countBgTasks` 纯函数、写盘即失效、跨会话切换、40 帧模拟 0 次读盘。

## 2.10.11

**修复：批量 item 的 `.bg` 永久丢失 `resultPath` + `BATCH_LIVE_MAX` 误卡记账（issue #7）**

- 现象：批量任务的 item 卡 `.bg` 记录里 `resultPath` 127/127 全空（**正文没丢**，只是元数据丢了）。
- 根因：settle 顺序是 `archiveTaskRun()` → `onSettle`（`noteBatchItem()` → `writeBatchLiveItem()` 这时才建 item 卡）→ `writeHerdrBgTerminal()`。归档回写发生在 item 卡创建之前 → `readBgTask()` 读不到卡 → 整段跳过；而 `writeBatchLiveItem()` 建卡时又没带 `resultPath` → 永久缺失。汇总卡有 `archivePathOf` 兜底，所以只有 item 卡丢。
- 同时 `writeBatchLiveItem()` 开头 `if (batch.liveWritten >= BATCH_LIVE_MAX) return;` 把**记账**也卡在 4 条：一批超过 4 件时第 5 件起连 `.bg` 记录都没有（`/agents bg` 看不到、不能单独 redeliver）。
- 修法：
  - `writeBatchLiveItem()` 建卡时从 `item.resultPath ?? archivePathOf.get(sessionId) ?? bgResultPathPending.get(id)` 补齐 `resultPath`（与汇总卡同一口径），取到后删 pending。
  - `archiveTaskRun()` 卡不存在时把路径暂存进 `bgResultPathPending`（`archivePathOf` 旁），建卡时取；批次凑齐时清掉该批前缀残留 pending。
  - `BATCH_LIVE_MAX` 只节流「回投」：记录一律写，超过上限的标 `delivered: true`（不再单独回投，结果已在汇总卡里）。
  - `scripts/unit.mjs` 新增 issue #7 套件（archivePathOf / pending 补齐必红断言、8 件全有 `.bg` 记录、前 4 待投后 4 只记账），并更新既有短卡断言。

## 2.10.10

**修复：`superagent.enabled=false` 时助理的 fs/exec/net 权限静默失效（issue #6）**

- 根因：权限的两层强制都挂在 `superagentEnabled()` 上 —— L2 权限声明（`permissionRule`）只在 Super Agent 开着时注入，L3 守卫安装（`installGuard`）也只在开着时执行。关了 superagent，模板里写的 `perms` 全是装饰性的，而 `PERM_DEFAULTS` 又是 `read/none/none` → 面板显示只读、实际全权限，显示与实际完全相反。
- 修法：
  - 权限强制与 `superagent.enabled` 开关彻底脱钩：L2 声明始终注入、L3 守卫始终安装（开关只管主会话是不是 Router）。
  - `configConflicts()` 新增 `mcp-inherit-readonly` 提示：`mcp: inherit` + 只读（`fs=read` 或 `exec=none`）时提醒只读权限不约束 MCP 工具（只提示不拦）。
  - `superagent.enabled` 面板 desc 说清「只管主会话 Router，不管 Worker 权限」；模板注释文案改为「权限（始终生效）」。
  - `scripts/unit.mjs` 新增静态必红断言（L2/L3 无 `superagentEnabled()` 门禁）+ `installGuard` 真跑 + `permissionRule(PERM_DEFAULTS)` 文案 + `mcp-inherit-readonly` 命中/不命中套件。

## 2.10.9

**修复：未回投的后台任务永久堆积（issue #5）**

- 现象：一批 `.bg` 小票停在 `attempts=3 / delivered=false / undelivered=false`，`lastError` 全是「主会话正在跑，等它空闲再投」，面板永远挂「没回投」也不再自动重试。
- 三个缺陷：
  1. **跳过不落盘**：`pollBgTasks()` 里 `attempts>=3` 永远走 skip 分支 `continue`，永远进不到 `catch` 里的 `planDeliverFailure`（唯一的超时判放弃）→ 卡永久停在「既不投也不标放弃」。
  2. **「主会话正在跑」被当成投递失败**：`deliverBgTask()` 抛的这句被 catch 一律 `attempts + 1`，配额只有 3 次、退避 1s/2s/4s → 边聊边派这种常见用法几秒烧光配额。
  3. **同循环连投自我放大**：`pollBgTasks` 一个循环里连投多条，投成功第 1 条就让主会话起新一轮（`isIdle()` 变 false）→ 同一次循环里的第 2 条在 `deliverBgTask` 里必然撞「主会话正在跑」→ 白烧 attempts。
- 修法：
  - 新增 `DELIVER_BUSY_MSG` / `isDeliveryBusy()`：忙是**可恢复状态**，catch 里走 `deliver.busy` 分支，**不涨 attempts**（不加 `busyWaits` / `BUSY_GIVEUP_MS`，复用 v2.10.6 已有的 `NEVER_ATTEMPTED_WINDOW_MS` 2 小时宽限）。
  - 放弃决定**必须落盘**：skip 分支把 `!undelivered` 的卡写成 `undelivered: true` + 明确 `lastError`（含「手动补投：/agents bg redeliver」）并记 `deliver.abandon`；手动 `forcedDeliver` 那一轮照常放行。
  - 一次 poll 只投一条：`deliver.ok` 之后 `break`，不再同循环连投。
  - 面板 / doctor 拆开「待投」与「已放弃」：新增 `pendingBgCount()` / `abandonedBgCount()`（`undeliveredBgCount()` 保留兼容 = 两者之和）；`board.ts` 分别显示 `⚠ 待投 N` / `⚠ 已放弃 M（/agents bg redeliver）`，`doctor.ts` 改 `待投 p · 已放弃 a`。
  - `scripts/unit.mjs` 新增 issue #5 套件（忙不算失败 / 放弃落盘必红断言 / 一次一条 / 两类计数 / 「投递未生效」放宽逻辑不受影响）。

## 2.10.8

**修复：续跑时拿上一轮旧正文当本次结果（issue #4）**

- 问题：续跑时分屏 worker 刚开始干活，pane 3~4 秒就判 done 并关闭，`resultLen` 与上一轮一字不差
  —— 把**上一轮的旧正文**当成了本轮结果。
- 根因：闸② 用「assistant 条数 +1」当「有正文」—— `countAssistantTurns` 数**所有** `role === "assistant"`
  的记录（含只有 toolCall、没正文的那种），而 `lastAssistantTextIn` 会跳过没正文的返回上一轮正文
  → 条数涨了、正文没变，闸② 却放行。
- 修法：闸② 改成「**正文真的变了**（`text !== 启动前基线`）」；基线在 `paneRun` **之前**取
  （否则快任务干完了才取基线 → 永远判不出完成，退化成超时）；`sawAgentWorking` 只记账、不当闸
  （OR 版：正文变了本身就证明干过活，采样周期 800ms 可能采不到 working）；stalled 分支的复核同步改用 `textChanged`。

## 2.10.7

**`/aidoctor` 增加「扩展源 vs 已装副本」差异检查**

- `ai-configure/doctor.ts` 新增 `extensionSourceDrift()`：按清单里的 `files` 逐文件 **sha256** 比对
  `<sourceRoot>/<rel>` 与 `<agentDir>/extensions/<rel>`（和 `install.ps1` 同口径，不看 mtime/size）。
- `/aidoctor` 输出一行：一致（N 个文件）/ N 个不一致 → 列出最多 4 个文件名（跑 `.\install.ps1` 同步）/
  未记录（重跑一次 install.ps1 会把源路径写进清单）/ sourceRoot 不存在（清单已过期）。
- `install.ps1` 写清单时记录 `sourceRoot`（源目录绝对路径），清单 `version` 2 → **3**；
  旧清单（version 2，无 `sourceRoot`）照常能读，只是 `/aidoctor` 会提示「未记录」。

## 2.10.6

**修复：分屏 worker 已答完却判不出完成（issue #3）**

根因（三条缺陷 + 两个被 issue 漏掉的洞）：

1. **完成信号只认两种交卡格式** —— `waitPaneDone()` 只认 `</result>` 和 `paneHasReceiptText()`
   （`状态: 完成` / 行首 `结论:`）。worker 直接给答案、没按格式回执 → 永远等不到完成信号：
   要么干等到超时，要么被看门狗当卡死。
2. **`agent_status` 解析出来了却没人用** —— `herdr.ts` 早把 `agent_status` 解析进 `PaneInfo.agentStatus`，
   但 `delegate.ts` 全文 0 处引用。
3. **看门狗指纹含 `read.ok`，永不触发** —— 指纹是 `read.ok + 屏幕 + 会话正文`，
   `herdr pane read` 失败/成功交替（pane 忙、herdr 抽风）会把「最后一次变化」无限刷新 →
   永远攒不满 `PANE_IDLE_MS` → 卡死看门狗形同虚设。

两个**issue 没覆盖的真 bug**（本次一并修）：

- **洞 1（resume baseline）**：新完成信号不能拿「`text` 非空」当「本次有正文」。resume 时会话里
  本来就有**上一轮**的正文，`text` 恒非空 → 会把上一轮的答案当本轮结果回投（issue #2 修过的同一类错误）。
  现在闸②**必须**用「启动前的 assistant 轮数基线」比较：第一次读到会话文件时记 `assistantBase`，
  只有 `countAssistantTurns(file) > assistantBase` 才算本次新增。
- **洞 2（stalled 会把已完成的任务从头重跑）**：以前 stalled 分支直接「收 pane + 降级 rpc 重跑同一任务」，
  注释还写着「会话文件里也没有可用的正文」—— 但 `isPaneStalled()` 只看屏幕，从没验证过这句话。
  结果：worker 写完正文（格式不命中回执，正是本 issue）+ 屏幕静止 90s → 判 stalled → **从头再跑一遍**
  （可能已用 48/60 轮）。现在判 stalled 之前先核 agent 状态：idle + 本次已有正文 → 按完成收，不重跑。

改动：

- 新增 `AGENT_IDLE_SETTLE_MS = 1500`：`waitPaneDone()` 加**第三道完成信号**，三道闸取 AND ——
  ① 任务送达过（`delivered`）② **本次**新增 assistant 正文（见洞 1 的 baseline）③ `agent_status` 为
  `idle`/`done` 且连续保持 `AGENT_IDLE_SETTLE_MS`（中途抖回 `working` → 窗口重算）。
  拿不到 `agent_status`（旧版 herdr）→ **完全不影响原逻辑**，只在 `stallLog` 留一条说明。
- `PaneWaitOps` 加 `agentStatus?()` / `stallIdleMs?`；`realPaneWaitOps.agentStatus` 走 `paneList`，
  看门狗阈值可注入（否则单测要真等 90s）。
- 看门狗指纹改为「读失败时沿用**上一次成功读到的屏幕**」：读不到 ≠ 屏幕变了；
  会话正文（`t`）变了**仍算活动**，不误杀正在产出的 worker。
- stalled 分支前再核 agent 状态（洞 2），并在 `stallLog` 写明「按完成收（不重跑）」。
- 投递窗口：新增 `NEVER_ATTEMPTED_WINDOW_MS`（2 小时）—— `autoDeliverSkipReason` 的 10 分钟窗口是从
  `finishedAt` 算的，而 `attempts === 0` 意味着「一次都没试过」（主会话一直忙 / 扩展重载 / 被跳过），
  这不是老卡，不该静默丢。投过一次（`attempts > 0`）之后仍走原 10 分钟窗口（避免 `/reload` 后重投旧卡）。
  `bg-store.ts` 的 `AUTO_DELIVER_WINDOW_MS` 常量不动。
- 可观测性：`pollBgTasks()` 里「主会话非空闲 → return」以前静默丢弃机会。现在模块级记账
  （`bgBusySkipSnapshot()`：跳过时刻 / 待投条数 / 忙了多久）+ 每 30s 打一条 `deliver.wait` 事件日志。
  **投递主流程未改**。
- `herdr.paneList()` 加 200ms 微缓存（key 区分 `labelFallback`）：新完成信号会让每个采样周期多一次调用，
  而 `alive()` + `agentStatus()` 要的是同一份 pane 列表。⚠️ **只在命令成功返回时写缓存** ——
  把「读失败」缓存成「还在」比多一次 CLI 调用危险得多。`resetHerdrCache()` 一并清这两张表。
- `/aidoctor` 增加一行 agent_status 可用性：有 pane 且至少一个带该字段 → 「可用（idle/working/done 参与完成判定）」；
  有 pane 但都没有 → 「不可用 —— 完成判定只认 `<result>`/回执文字」；没有 pane → 「无 pane 可采样」。
- 单元测试新增 22 条（新套件「agent_status 参与完成判定」）：idle/done → done、working 不判、
  闸②（本次无新增正文不判）、resume 旧正文不判（洞 1）、idle↔working 抖动不判（闸③）、
  agentStatus 缺失走原逻辑且日志说明、读成功/失败交替仍能判 stalled（看门狗指纹）、
  stalled + idle + 有正文 → done 不重跑（洞 2）、投递窗口 5 条、paneList 缓存 3 条 + doctor 诊断 3 条。
  其中「看门狗指纹」「洞 2」两条实测过**修复前红、修复后绿**。

## 2.10.5

**修复：续跑（resume）分屏 100% 降级成 rpc（issue #2）**

根因：`waitTaskDelivered()` 判「任务送到没」时直接拿**最后一条** user 消息跟本次任务比。续跑时会话文件**本来就存在**，
启动瞬间最后一条还是**上一轮**的任务 → 必然 ≠ 本次任务 → 立即判失败（2~3 秒就关 pane 降级 rpc，不是 20s 超时）。
附带 bug：`userTextIn()` 用 `extractText()` 但**不跳过空正文** —— 会话里若有「工具结果式」的空 user 记录，
`got` 会是 `""` 而不是 `undefined`，同样触发秒判。

**影响面**：v2.10.3 / v2.10.4 + split / tab + **续跑 100% 命中**（新派不受影响：首条就是本次任务；rpc 兜底不受影响：功能没丢，只是分屏全废）。

- 新增 `userTextsIn()`：列出会话里所有**有正文**的 user 消息（空正文记录不计入，否则条数会被冲乱）
- `waitTaskDelivered()` 改用 **baseline 判据**：只比对「启动之后**新多出来**的那条」，而不是「最后一条」
  —— 调用方在 `writePaneLauncher` / `paneRun` **之前**记下 `baseline`（启动前的 user 消息条数）
- 返回值改成结构化 `DeliverCheck`：`mismatch`（有新消息但不是本次任务 → 立即返回）与 `timeout`（一直没新消息）分开，
  `why("deliver", ...)` 两种原因分别出文案（以前只能靠翻 herdr 服务端日志）
- 单元测试覆盖续跑场景（5 条）：还没有新消息必须**真等满**超时才 timeout（不能秒判 mismatch）、本次任务追加在末尾 → ok、
  追加别的文本 → mismatch 且带回实际文本、`userTextsIn()` 跳过空正文、新派（文件不存在）不回归

## 2.10.4

**修复：v2.10.3 分屏（split / tab）100% 降级成 rpc（issue #1）**

根因：`launcherSource()` 生成的 `.mjs` 是个**独立文件**，跑在扩展模块作用域之外 —— 它却调用了本模块
`import` 进来的 `stripBom`（shared.ts）。生成物里既没 import 也没定义 → pane 里 `node <mjs> <json>`
一启动就 `ReferenceError: stripBom is not defined` → pane 里的 pi 从未起来 → 20s 交付超时 → 每次都降级 rpc。
**影响面**：v2.10.3 + split / tab 模式 **100% 命中**（rpc 兜底不受影响：功能没丢，只是分屏一条路全废）。

- `launcherSource()`：脚本**自备** `stripBom`（一行箭头函数，先剥 UTF-8 BOM 再 `JSON.parse`）。
  「纯 ASCII + 单文件 + 不 import 本模块」的约定保持不变 —— 中文解释只写在 TS 源码里、数组之外，不进生成物
- `tryRunInHerdr()`：`delivered` 失败分支改为**先读 `.pid` 再 `why("deliver", ...)`**（读文件在 `dropLauncher` 之前，
  否则 pid 文件已被删），区分两种原因：
  - 有 `.pid` → `20s 内没等到任务文本（launcher 起了 pid=xxx，pane 里的 pi 启动即崩 / 没建会话）`
  - 没 `.pid` → `20s 内没等到任务文本，且 launcher 没写出 pid（pane 里 node 没跑起来 = 启动脚本自身报错）`

  以前这里只设 `job.note`、没调 `why()`，日志永远显示「未记录原因（tryRunInHerdr 走了未知分支）」
- 新增回归套件（5 条）：生成物**全部落在 ASCII**、含 `const stripBom =` 定义，并且**真跑一遍**
  （把产物写到 tmp、payload 带 UTF-8 BOM、`spawnSync node <mjs> <json>`）断言退出码 0 且写出 `.pid` ——
  这条用例**修复前必红**（ReferenceError → status≠0，已实测）

## 2.10.3

**修复：配置文件带 BOM → 整份配置读不到 → 静默回落最严档，把自己锁死**

真机现场：用记事本或 PowerShell 5.1 的 `Set-Content -Encoding UTF8` 保存 `ai-extensions.json`，文件头会多 `EF BB BF`。
`JSON.parse` **不认 BOM** → 整份配置解析失败 → `superagent.router` 回落默认 `blind`（最严档）→
用户「只是改了个设置」，插件反而把所有工具摘掉，**且一句提示都没有**。

- 新增 `stripBom()` / `readJsonFile()`（shared.ts）：全部 JSON 读取统一剥 BOM，覆盖 `ai-extensions.json`、
  `mcp.json`、`mcp-catalog.json`、`settings.json`、影子 `guard-config.json` 等 **15 处**
- 解析失败**不再静默**：记 `config.parse.fail`（含 file / hadBom / err）+ 状态栏红字「⚠ 配置解析失败（已停用 Router）」
- **fail-open**：配置读到坏值时，`router` 视为 `off`（不应用收窄）—— 改坏配置不该等于把自己锁死
- `patchExtCfg` 写入一律**不带 BOM**，写完自动清掉错误现场

**新增：角色变更显式告知模型（开关 Super Agent 后不再「还按旧模式跑」）**

光把 `<superagent-router>` 段删掉不够 —— 模型**历史里的旧指令还在**，它会继续照旧执行。现在：

- 开关模式 / 切 router 档时生成一条覆盖式声明，写进 system prompt 的 `superagent-role-change` 段（**只插一轮**，不长期占 token）：
  - 关闭：`之前所有「你是 Router、不要自己执行」的规则全部作废，你现在有完整工具`
  - 开启：`你现在是 Router，档位 = 只读/只派活，工具面已收窄，别再自己执行`
- 同时记 `router.role.change` 事件（日志里能看出「什么时候切的角色」）

**其它**
- 修单测框架一个反复踩的坑：同一份 bundle 被两个套件用时会 `Identifier '__R' already declared` 直接崩 —— 现在每次跑都写独立 runner 文件
- `herdr.downgrade` 真机验证通过：`{"wanted":"panel","fallback":"rpc","why":"分屏被判成 panel（配置=panel，herdr 可用）"}`
- 新增 17 条断言（BOM 容错 9 条 + 角色声明 8 条）；unit **1121 PASS / 0 FAIL**

## 2.10.2

自测（真机派活 + 读日志）发现的两处**日志自身**的问题：

- 修复：`worker.result` 在**分屏模式**下 `finalAllLen` 恒为 0 —— pane 路径的正文是从 pane 整体读的（不走 rpc 事件流），`sink.finalAll` 是空的 → 日志里 `hasResultInAll:false` / `dropped:0` 会误导人（看着像"回执丢了"）。现在 `finalAll` 兜底成 `final`，两种模式下字段语义一致
- 修复：`worker.end` 在分屏模式记 `tools: 0` —— pane 路径不统计工具时序，0 会让人以为「它没干活」。改成 0 时不记该字段
- 降噪：`herdr.fail` 对**收尾清理类**命令（`tab close` / `pane close` / `pane rename`）的 `not_found` 不再记 warn —— herdr 自己也会关 tab，我们再关一次必然 not found，这是正常现象，之前每次都刷一条 warn

## 2.10.1

**修 4 个真机 bug（用户 20 次派发全中的那批）**

- **修复：结论被最后一条消息顶掉** —— `sink.final` 每次 `message_end` 都被覆盖，只留最后一条 assistant 文本。一条任务里 assistant 会发多条消息，最后那条往往只是「跑完了」这种短句 →
  **前面带 `<result>` 的长结论被静默丢掉**，卡片判「⚠️ 无回执」、正文只剩一千多字，而实际工作早做完了。
  - 现在新增 `sink.finalAll`（本轮全部 assistant 文本累积），`pickResultText()` 按「末条有回执 → 用它；否则从全文里摘最后一个 `<result>` 块 + 它前面的正文」取值
  - 正文超 4 万字截断并标注「完整版见归档：/batch <会话ID>」
- **修复：主会话档位中途静默变化** —— `applyRouterTools()` 在 `session_start` 时工具常还没注册完（`all.length < 3` → 直接 return），收窄被**推迟到下一轮**才生效，用户看到「开头能跑命令，用着用着突然变只读」，且**没有任何提示**。
  - 现在工具没就绪时 300ms / 1200ms 各重试一次；真正收窄时发一次提示（`主会话已切到「只读」档：不能写文件、不能跑命令…`）
- **修复：看板催 progress 的噪音** —— 提醒只看「工具调用次数」，不管后台有没有活在跑 → 模型明明在等 worker，面板每 8 次调用催一次「计划可能已作废」。现在有助理在跑时改说「等它们回来再更新」，且不再催
- **修复：`git_read` 拒 `-U2`** —— 白名单写死 `-U0/-U1/-U3`，`-U<n>` 现在任意位数都放行；`--` 路径分隔符也放行

**日志补 4 条埋点（用「日志能否定位问题」这个标准回头验的）**

| 新事件 | 能定位什么 |
|---|---|
| `worker.result` | `finalLen` / `finalAllLen` / `hasResult` / `dropped` —— **正文被顶掉多少一眼看出**，卡片「无回执」直接定位 |
| `router.apply` | 主会话档位什么时候变、从几个工具变到几个 |
| `tool.reject` | 模型试了什么被拒（哪个工具、哪个参数、为什么） |
| `board.nudge` | 催 progress 时后台有几个 worker（判断这次催该不该） |

**其它**
- 新增 8 条断言（`pickResultText` 5 个场景 + 「用日志定位问题」7 条验收）；unit 1104 PASS / 0 FAIL
- 顺手修：`downgradeWhy` 声明缺失（2.10.0 的 here-doc 写坏，只有 `concurrency-regress` 跑到了那条路径才暴露）

## 2.10.0

**新增：插件运行时事件日志（`<agentDir>/logs/events-YYYY-MM-DD.jsonl`）**

以前插件出问题（分屏降级、Worker 起不来、MCP 挂不上、回投失败）没有任何埋点 —— `guard.log` 只记拒绝、`herdr.log` 只有几行、`.bg` 没失败原因，事后只能猜。现在：

- 一行一个 JSON（JSONL），按天滚；**保留 3 天**、单文件 4MB、总 20MB，超了自动删最旧的（`cleanLogs()` 同时看 mtime 和文件名日期）
- 内存缓冲 50 条 / 1 秒 flush 一次，批量 `appendFileSync`；**写日志失败一律静默**（日志绝不能拖垮插件）
- 所有值走 `redactDeep` 脱敏（`password` / `telemetryKey` / `dsn` 这类全打码）
- 限流：同事件同 key 10 秒内只记 1 条 + 累计次数（防每秒轮询刷爆）
- 开关：`ai-extensions.json` 里 `log: { enabled, level }`

**埋点覆盖（32 处）**

| 域 | 事件 |
|---|---|
| 派活 | `dispatch.accept` / `dispatch.reject`（six reasons）/ `worker.mode`（pane 还是 rpc） |
| Worker | `worker.end`（在 `markEnd` 收口，含 status/耗时/工具数/note）/ `worker.ext-load.fail` |
| 分屏 | `herdr.fail`（命令级，含退出码/超时）/ `herdr.degrade` / `herdr.slot.timeout` / `herdr.slow` |
| 回投 | `deliver.ok` / `deliver.fail` / `deliver.skip` |
| MCP | `mcp.shadow.build` / `mcp.missing` |
| 权限 | `perm.mask` / `perm.deny` / `perm.observe` |
| 进程 | `ext.load` / `ext.module.fail` / `crash.uncaught` / `crash.unhandled` |
| 会话 | `session.start` |

**新增：`/aidoctor log [条数] [级别]`** —— 不用开文件、不用导报告，直接看最近事件 + 按事件汇总

**自检报告升级第 9 段**：`9a 最近 3 天事件统计`（表格：事件/级别/次数/最后发生/样例，并说明 `worker.mode=rpc` = 分屏降级、`herdr.degrade` = 本会话不再试分屏）+ `9b 最近的 error/warn 原文`；老的 guard.log/herdr.log 退到 9c

**其它**
- 脱敏逻辑抽到独立 `redact.ts`（原来住在 diagnose.ts 里，log 引用它会形成循环 import）
- Worker 守卫（影子目录那份）也用同一套日志：`installGuard` 把 `logDir` 写进 `guard-config.json`，守卫自带 12 行写入器（影子目录里没有插件其它模块，不能 import）

## 2.9.2

- 修复：**自检报告的脱敏漏了 `*Key`** —— 用户机器上 `telemetryKey` 明文出现在报告里（`accessKeyId`/`secretKey`/`credential` 同类）。
  现在按「键名沾 key/token/secret/passw/auth/dsn/credential 就打码」，`telemetryInstallId` 这类不误伤
- 修复：**报告里 `pi 版本` 一直是「(未知)」** —— 不再依赖 `ctx.getVersion()`（很多版本没有），改为直接读 pi 包的 `package.json`（实测探测到 1.5.2）
- 修复：**「同名文件被盖住」只比了项目 vs 全局** —— 用户机器上真正的问题是「全局一份旧的 `role-ops.md` 盖住包自带的新版」，报告一字未提 → 现在三级（项目 > 全局 > 包自带）全比，并列出**被盖住的具体文件**、明说「改它们没用」
- 新增：报告第 4 段补上 **pi 自己的 `settings.json`**（脱敏）—— 压缩阈值 / 扩展开关都在里面，排障常要
- 修复：`deliverBgTask` 里 2 处直接读缓存 `ctx.isIdle()` 改走 `guardCtx`（会话替换后会抛 `ctx is stale`，回投自证那一瞬间正好跨 `await`）
- 修复：单测把 5 条 `netCommandIn` 断言放错了 bundle（在 delegate 套件里，`netCommandIn` 根本没定义）→ 每次运行都静默中断，**67 条断言其实从没跑过**；移到 perm-guard 套件后全绿（PASS 1003 → 1073）

## 2.9.1

- 修复：**v2.8.0 让所有子助理起不来** —— `guard-entry.ts` 在**扩展加载期**就调了 `pi.setActiveTools()`，pi 抛
  `Extension runtime not initialized. Action methods cannot be called during extension loading.`，守卫扩展加载失败 → Worker 进程直接死
  - 现在：动作只在事件回调里调（`before_agent_start` / `session_start`），并且**工厂层 try/catch 兜底**（守卫自己坏了也绝不弄死 Worker，fail-open）
- 新增：7 条回归断言（模拟「加载期调动作就抛」的 pi，验证不抛、加载期不调、事件里才摘工具、内部异常不外抛）；并修了单测框架一个漏报（独立套件没计入 allOk）

## 2.9.0

- 新增：**`/aidoctor export` 生成可外发的自检报告** —— 写到项目里 `.pi/pi-extensions-diagnose.md`，**专门给"读报告的 AI"看**：11 个段落（结论 / 环境 / 关键文件 / 配置 / 每个助理的原文+能干什么 / MCP 候选池与影子注入 / 影子目录 / 最近任务 / 日志尾巴 / 采集缺失项 / 还需要用户提供什么），约 700~1800 行
- 新增：**自动脱敏** —— URL 里的密码、`TOKEN=`、`--password 123456`（含参数数组）、JSON 里敏感键全部打码；键名保留，读的人知道"配了哪一项"但拿不到值
- 修复：**没交 `<result>` 但有正文** 不再被判成 `empty`（卡片显示"失败"误导人）—— 现在判 `done` 并标「⚠ 未按格式回执」，结论仍从正文首行取；真没正文才 `empty`
- 新增：`capabilityLines()` 把权限翻译成「能做 / 不能做」人话，报告里直接给结论
- 新增：16 条断言（脱敏 8 条 + 能力推导 4 条 + 报告结构 4 条）；`herdr-finalize-check` 同步新语义（8/8）

## 2.8.0

- 修复：**影子目录不带用户扩展** —— 以前影子 `extensions/` 里只有我们自己的 guard，用户装的扩展（如 `pi-mcp-adapter`）一个都没有；如果 MCP 靠扩展加载，worker 里就**一个 MCP 工具都挂不上**（卡片却写着「连接 xxx」）。现在自动继承用户级扩展（目录用 junction，排除 `ai-configure` 自身，失败只记 warning）
- 修复：**Worker 侧按权限摘工具**（L1）—— 以前 `exec: none` 也给 bash、`fs: read` 也给 edit/write，模型看到就调、被拒不退、白烧 token。现在注册完就摘掉
- 修复：**`net: none` 从「只记录」改成真拦，并覆盖 bash 命令级** —— 以前只按工具名匹配且 logOnly，`psql`/`curl` 直接绕过（别人机器上真出现过「无网」Worker 连上生产库）
- 新增：`netCommandIn()` 联网命令识别（psql/mysql/ssh/scp/curl/wget/npm install/git push…）；本地命令（git status/ls/node）不误伤

## 2.7.0

- 修复：**写错的枚举值以前静默回落默认** —— `exec: restrict`、`net: yes` 这种不存在的值会被悄悄换成默认（`none`），于是「改了配置没反应」。现在卡片 / `/assistants` 列表 / show 详情都会写清「取值不认识（合法：…）→ 按 X 处理」
- 修复：**「连接」行改成事实** —— `net: none` 时不再显示「连接 dbx」这种假象，直接写「⚠ 挂不上：MCP 起不来 → 0 个工具」
- 新增：**配置矛盾检测** `configConflicts()` —— `mcp` + 非 allow 网络、`exec: safe` 但白名单空、`fs: write` 但目录留空；面板保存时当场提示
- 新增：**助理来源可见** —— `/assistants` 列表标 `[项目]` / `[全局]`，两级同名时标「⚠ 全局同名被忽略」；派活卡片加一行「来源 …」
- 新增：**项目未信任提示** —— 读 pi 的 `<agentDir>/trust.json`；未信任时不再读项目级 `.pi/assistants`，并明说「项目未信任，项目级被忽略，实际用全局那份」

## 2.6.9

- 性能：**健康采样不再 spawn PowerShell** —— 旧实现每次查子进程要 `Get-CimInstance`（实测 **611ms/次**），8 个并发任务每 10 秒就烧掉约 0.5 核 CPU，还拉起 8 个 PowerShell（每个 ~76MB）；现在改成读会话文件判断「命令还在跑」（实测 **0.4ms**，快 1500 倍）
- 新增：`sessionHasPendingTool()` —— 会话尾部是 toolCall 且无 toolResult = 命令在跑（纯文件读，无进程）
- 新增：`PI_SA_CHILD_PROC=1` 才启用旧的 PowerShell 探针（默认关）；6 条断言

## 2.6.8

- 修复：**herdr 0.9.5 的 `pane list` 不返回 label** —— 我们的 `/panes`、'已停/失败保留'回收、`isSubagentPaneLabel` 全靠 label 认人，标签一空就把子助理 pane 全当成别人的滤掉（`/panes` 空白 + 槽位可能被钉死）
- 新增：`paneList()` 缺 label 时逐个 `pane get` 补齐（3 秒缓存）；热路径显式 `{labelFallback:false}` 跳过（实测 274ms → 40ms）

## 2.6.7

- 修复：**工作目录改不回“跟随当前项目”** —— 以前把它删空再 ctrl+s，文件里又被填回当前项目目录；现在留空 = 继承（不落 `cwd` 行）
- 优化：面板里工作目录的提示改成「留空 = 跟随当前项目 / 继承底座」，字段说明也写清怎么清空
- 新增：`planCwdUpdate()` 纯函数 + 3 条断言

## 2.6.6

- 优化：**影子目录 TTL 24h → 2h**（`SHADOW_TTL_MS`）—— 一天派 50 个、每个都带一份当时的扩展代码副本，攒到后面排查问题会被旧快照误导
- 新增：`SHADOW_TTL_MS` 常量 + 1 条断言

## 2.6.5

- 新增：**旧卡补投会自己说明** —— 卡片完成超过 90 秒才投出去（投递重试/重放）时，正文前加一行「⏳ 补投：这张卡是 N 分钟前那次运行的结果」，不再让人误以为是刚跑出来的
- 新增：`staleDeliveryNote()` + 4 条断言

## 2.6.4

- 修复：短卡的 `.bg` **status 也**被提示类 note 打成 failed（2.6.3 只改了文案，状态没改，所以依然显示 ❌）
- 新增：3 条断言锁死「提示 note → 文案 ✅ + status done」，三处判定（live 文案 / 汇总卡 / 落盘 status）全覆盖

## 2.6.3

- 修复：**成功被显示成 ❌** —— 开了 `mcp: inherit` 的助理会带一条「⚠ 已继承主会话 MCP」提示，卡片却把提示当成降级，任务明明 `done` 也标 ❌
- 修复：汇总卡的计数同理（以前「1 成功」会被算成「1 降级」）；提示类 note 现在只挂在行尾，不改判定
- 新增：`isDegradedNote()` 明确区分「降级/卡死」和「纯提示」两类 note，附 5 条断言

## 2.6.2

- 修复：**派活 1 秒全崩**（v2.6.0/2.6.1）—— pane 分支引用了 `maxTurns` 但没在作用域里定义，一进等待就 `ReferenceError`
- 修复：三处「引用了不存在的东西」（都是历史批量替换弄坏的）：`+L+` 应为换行、`shortText` 未定义、`ShadowResult` 类型没 import
- 新增：`scripts/typecheck.mjs` 闸门 —— 只抓「未定义标识符」这类**单测测不出、一跑就崩**的错，已进发版清单

## 2.6.1

- 新增：**子助理健康灯** —— pane 标题和卡片会显示 🟢 正常 / 🟡 无输出（可能在跑长命令）/ 🟠 可疑 / 🔴 进程已退
- 新增：判据看「进程 + 子进程 + 会话文件 + 屏幕」，**有子进程在跑就不报警** —— 跑 build/测试几分钟没输出不再被误报成卡死
- 新增：`/panes` 每行带 pid、健康状态、最后活动时间（`45s` / `2m10s` 这种格式）
- 优化：卡片把含糊的「⚠ 25s 无动静」换成「⚠ 45s 无输出（可能在跑长命令）」/「⚠ 5m 无活动（进程还在）」
- 优化：健康灯只在状态变化时才重命名 pane（不每秒调 herdr CLI）

## 2.6.0

- 修复：**子助理跑到 2~3 分钟被误杀**（父进程换代/reload 触发 SIGKILL，回投只有半句话）—— 现在杀之前先确认进程真死了，实测 183 秒长任务完整跑完
- 新增：`superagent.maxTurns`（默认 60，面板可调）—— 到 80% 自动要求「停止探索，立刻总结并交回执」，到 100% 停掉并标 `partial`
- 新增：`superagent.workerCompactPercent`（默认 60%）—— 子助理在上下文撑爆前提前压缩，长任务不再突然失忆
- 新增：助理 md 顶部可放 `<!-- ... -->` 说明块（含字段速查），解析器会自动跳过，不再因顶部有内容而整份失效
- 修复：助理 frontmatter 只认 `desc` 不认 `description` —— 现在两个都认（`description` 优先），按 Claude 写法写的文件不用改
- 新增：助理描述为空时面板显示 `⚠ 无描述`（Router 靠它挑人，留空会永远选不中；不拦保存）

## 2.5.9

- 修复：`/ai` 里的助理页改 MCP 勾选**保存不生效**（读错了候选池，压栈页永远是空），并加了保存后回读校验，不一致会明确报错
- 变更：**删掉「从配置中心拉取连接」** 整个功能（含 `CENTER_API` 相关代码与文档）
- 变更：**删掉 `/delegate-mode` 命令** —— 派活默认一律异步，主会话始终保持可交互；只有单次显式传 `wait: true` 才同步
- 优化：回投带上「**结论 + 证据**」（正文仍归档）—— 以前连结论都被归档，用户和 Router 都看不到重点
- 新增：`read_result` 工具 —— Router 可按需读取某次任务的完整正文（不用 `/batch`、不用 resume）
- 修复：卡片摘要抓错行（把正文里的编号列表当成结论）—— 现在优先取结构化回执的结论

## 2.5.8

- 新增：助理可写 `mcp: inherit` **继承主会话的 MCP**（用户级 + 项目级，项目级优先）；不写则仍然一个都不连（默认保持安全）
- 新增：支持混写 `mcp: inherit, center-pg` —— 继承之外再从候选池补（同名以显式写的为准）
- 优化：`/assistants` 的 MCP 勾选列表顶部加了「继承主会话 MCP」一项
- 提示：开启 inherit 时派活卡片会提示「⚠ 已继承主会话 MCP（N 个，含可写库/SSH）」，避免无意放大权限

## 2.5.7

- 变更：**子助理不再占主窗口** —— 默认全进独立 tab（每 tab 4 格 / 2×2），主会话窗口始终不动
- 新增：tab 数量不设上限 —— 第 5 个自动开 `sa:2`，第 9 个开 `sa:3`，以此类推
- 新增：`superagent.maxConcurrent`（默认 8，可调 1~16）—— 每个 tab 4 格，到这里才排队
- 优化：**名称见名知意** —— pane 标题改成 `▶ 数据库助理#1 · 查订单表结构`，tab 标题改成 `sa:1 · 数据库助理,通用助理`
- 修复：README 里「不传 deliverAs」的过时说明（实际已用 `followUp`）

## 2.5.6

- 变更：**回投不再塞完整正文** —— 只给「状态 + 摘要 + 归档路径」，避免上下文膨胀；小任务（正文 ≤300 字）仍直接贴全文
- 新增：结果归档到 `~/.pi/agent/results/<日期>/`，保留 30 天（`superagent.resultsKeepDays` 可调，0 = 不清理）
- 新增：`/batch` 命令 —— 列出最近归档、打印某次任务完整正文（`--raw` 只出正文）
- 修复：投递「假成功丢消息」 —— pi 的 `sendUserMessage` 运行时不返回 Promise，异常会被吞掉，以前会把没投出去的标成已投；现在投后自证（agent 是否真起了一轮），失败会重试 6 次（退避封顶 60 秒）
- 修复：流式时投递报 `Agent is already processing` —— 补 `deliverAs: "followUp"`，旧版 pi 自动降级
- 优化：回执瘦身 —— 结论 ≤3 行、证据 ≤5 行，禁止贴大段代码/日志（它们进正文，自动归档）
- 修复：正文为纯空白时回投卡片只剩标题（现在有占位兜底）

## 2.5.5

- 修复：`ui=auto` 在多个任务并发时被误判成 tab 模式（4 个任务会各开一个标签），现在 auto 一律分屏、溢出交给溢出标签排布
- 修复：tab 模式的标签前缀改为 `sa:tab#n`，与溢出用的 `sa:extra#n` 区分，不再互相误读
- 测试：新增 12 条断言（含「auto + 4 并发仍走 split」的回归断言）

## 2.5.4

- 新增：**Router 提示词可外部化** —— 项目级/用户级的 `router.md` 替换内置、`router.extra.md` 追加，改完下一轮生效
- 新增：内置 Router 提示词加入**依赖分析与并行批次**规则（互不依赖的活一次派完、禁止伪串行）
- 新增：`/panes` 与 `/pane-close` —— 列出并关闭子助理 pane（永远跳过自己和主 pane）
- 新增：`superagent.batchLive`（默认关）—— 批量任务每完成一件回投一条 ≤60 字短进度
- 修复：**子助理停下来后 pane 关不掉** —— 以前只发一次 Ctrl+C（等于清空输入框），且「回车关闭」只是个文案；现在连发两次 + exit 兜底，ESC 也会真的停掉
- 修复：Herdr 判定「失败一次就永久降级」—— 改成 30 秒冷却 + 负面缓存 5 秒过期，每会话重新探测
- 优化：Herdr 不可用时不再**静默降级**（卡片上写原因并标 `🖥 panel`）；`/aidoctor` 增加 Herdr 诊断段
- 优化：采样与完成判定 2s → 800ms；保留的 pane 10 分钟自动回收（`paneKeepMinutes`）

## 2.5.3

- 变更：**Router 档位默认改为「只派活」** —— 开启 Super Agent 后主会话只剩 `delegate` / `progress` / `git_read`，只能决策与验收，不能再自己读文件、跑命令、改代码
- 新增：`tool_call` 硬拦截 —— 白名单外的工具（含 `bash`、`codemode`、`write`、`edit`、`mcp__*` 执行类、晚注册的 MCP 工具）一律拒绝并提示「用 delegate 派活，不要重试」；守卫自身出错时放行（fail-open）并记日志
- 新增：`/router` 命令 —— 不带参数看当前档位；`/router blind|readonly|off` 临时切换（本会话有效，重启复位）
- 修复：设置面板里改完一项保存后，回到上一层被**旧快照写回**（表现成「改了没保存」）
- 修复：`readonly` 档的 MCP 危险工具漏判（`ssh_exec` 这类现在会拦）
- 测试：unit 新增 48 条断言（Router guard 26 + 设置刷新 22）

## 2.5.2

- 变更：**UI 模式默认改为 `auto`** —— 本机有 Herdr 就自动分屏，没有则退回面板卡片
- 修复：面板里「UI 模式」改了存不进去（选项标签过长导致匹配失败，现在按前缀兜底）
- 修复：从配置中心拉取连接遇到后端冷启动直接失败（改 3 次重试 + 单次 20 秒超时）
- 体验：拉取期间有「进行中 / 正在重试 N 次 / 重试后成功」提示，不再静默等 60 秒
- 新增：`PI_SA_UI` 环境变量可强制指定 UI 模式（压测脚本用它钉死 `panel`，不再误开 pane）
- 测试：unit 新增 30+ 条断言；压测从「挂 642 秒 + 留 4 个残留 pane」降到 6 秒干净跑完

## 2.5.1

- 修复：分屏任务跑完却被判失败（回执里没有 `<result>` 标签时永远等不到完成信号）
- 修复：交互式 pi 答完不退出，导致「回到 shell」这个完成判据永远不成立
- 修复：读取 pane 状态偶发抛错 3 次就判失败，放宽到 12 次并回落到读会话文件
- 体验：失败/超时保留的 pane 会先发 Ctrl+C 停掉里面的 pi，标签写明「已停，回车关闭」
- 测试：新增 23 条收尾信号断言；四套测试全绿

## 2.5.0

- 新增：Herdr 分屏 UI 模式（`superagent.ui`: panel / split / tab / auto），主窗口左主右上下两格；溢出任务进 tab `sa:extra#n`，可开多个、每个 2×2
- 新增：`herdr.ts` 薄封装 + 分屏布局与收尾回执，非 Herdr 环境自动降级回 panel
- 修复：影子目录缺 bin 导致启动时联网下载 fd/rg（改 junction）、槽位分配竞态、pane 90s 无输出无检测、pane 收尾丢回执
- 修复：后台任务 `delivered` 标记被覆盖，导致 reload 后重复投递
- 体验：同批任务合并成 1 张汇总卡；槽位满时排队等 60s 再降级；只自动投递 10 分钟内的结果、最多自动尝试 3 次
- 测试：unit 422+ 条断言 / smoke 10 条命令 / `herdr-finalize-check` / `concurrency-regress`

## 2.4.1

- 新增：排队任务在面板可见（`⏳ 排队中`），不再“点了没反应”
- 修复：槽位改为进程退出即释放，避免僵尸槽位占满额度
- 修复：`general` 助理权限收紧到 `${cwd}`
- 新增：exec 硬拦开关（可关闭 exec 拦截回到纯观察模式）
- 新增：`scripts/concurrency-regress.mjs` 并发回归脚本 + unit 补充断言

## 2.4.0

- 新增：Worker 侧权限守卫 `perm-guard.ts`（纯函数 `decideToolCall`：protected 硬拦、fs 路径白名单、exec/net 观察期只记录、fail-open）
- 新增：`guard-entry.ts` —— 复制进影子目录的极薄入口，按官方 permission-gate 方式拒绝，文案含「策略性拒绝，不要重试」+ 替代方案
- 保护清单：插件源码、`~/.pi/agent/{extensions,assistants,shadow}`、`ai-extensions.json`、`mcp-catalog.json`、`mcp.json`、`.git` 一律不可写
- 新增：Router 协议支持异步派活（预计 >30s 用 `wait:false`，先回一句，结果回投）
- 测试：unit 新增 perm-guard 套件 16 条断言

## 2.3.1

- 新增：`delegate.tasks` 元素支持 `{ assistant, task }` 对象形式，`assistant` 改为可选
- 执行时按助理去重、各自建影子目录，跨领域并行任务可一次派给不同助理
- Router 协议新增：派活前按 `desc` 挑专才；明确领域的活不许派给 `general`
- `general` 的 `desc` 去掉「不确定就派我」的兜底暗示

## 2.3.0

- 新增：`permissions.ts` —— fs / paths / exec / cmds / net / budget 六项权限，解析 / 摘要 / 声明注入
- 助理编辑页新增权限 6 行，落盘到 frontmatter；新建助理默认 dev / reader 预设
- Worker 提示词注入「你的权限」段（越界不会成功、不要绕），任务卡片显示权限摘要
- 新增：`git_read` 只读工具（status / diff / log / show，spawn 无 shell，拒绝时给替代方案）
- 修复：`assistantFormParts.commit` 漏传 `ctx` 导致面板保存必失败（v2.2.1 遗留）
- 新增：全局助理可「另存为本项目副本」，列表显示 全局 / 本项目 来源

## 2.2.1

- 修复：进入助理会开第二个面板（组页 `enter` 读到 `SettingDef.page` 就走 `d.page()` 同框 pushPage），命令执行次数 0
- 新增：`delegate.assistantNewPage()`，「＋ 新建助理」也改成面板内翻页
- 新增：长文本就地编辑 —— `FormField kind="long"` 值列显示摘要 `(N 字 · M 行)`，回车进编辑视图（软换行、21 行视口跟光标、`ctrl+s` 保存、`esc` 取消）
- 渲染：`FormPane` 加 `lastH` + `fit()`，离开编辑视图时补空行到历史最高高度，避免宿主留残影
- 修复：`FormPane` / `MultiSelect` 补 `invalidate()` 空实现，宿主遍历 overlay 组件时不再 `TypeError` 崩溃
