# herdr-core 改进建议（全局 agent 编排 / 跨机调度）

> 调研日期：2026-12-01　范围：全局 `~/.pi/agent` 能力层、相关工具与 herdr-core 官方文档
> 状态：建议稿，未实施

## 1. 结论先行

团队在「agent 编排 / 多 agent 协作 / 跨机统一调度」上已有三套实现，但**没有一套基于 herdr-core 的原生 API**：

| 实现 | 定位 | 底层 | 是否用 herdr-core |
| --- | --- | --- | --- |
| `alma-swarm` skill | 多 agent 协作（共享消息板、@ 派活、协调者监控） | Alma 的 `alma swarm` 服务，跑在 Herdr pane（`HERDR_PANE_ID`） | 否，借 Herdr 生态但用 Alma 私有服务 |
| `agent-call` + `pi-intercom` | 会话间调用、唤醒、ask/send | 自架 broker（`~/.pi/agent/intercom/broker.sock`）+ tmux 起会话 + SSH 跨机 | 否，完全自研 |
| `macmini-use` / 后台任务 | 重活分流、常驻会话 | tmux + `macmini_run` + pi-intercom；`duty-macmini`、`session-link` 已停用 | 否 |

herdr-core 已经提供这些能力，且是它们更干净的替代：父子 agent 编排（`hc send` / `hc wait --children` / `--outlive-parent`）、跨机统一列表（`hc machine add` + `hc ls --on`）、开放 API（OpenRPC / `hc schema` / events 流）、程序与客户端解耦、背压与恢复机制。

**建议优先级**：先从 pi-intercom 的会话唤醒与跨机层入手（重复度最高、替代最干净、不动 Alma 可视化）；`alma-swarm` 仅在需要脱离 Alma GUI 的场景才迁移；状态侧栏、手机端、session 恢复不迁移（cmux 与 Alma 已覆盖，herdr-core 无增量）。

## 2. 现状细节

### 2.1 alma-swarm（多 agent 协作）

- 全局 skill `~/.pi/agent/skills/alma-swarm/SKILL.md`，由 Alma 维护（`alma-managed-skill` 注释）。
- 所有操作走 `alma swarm`（`~/.local/bin/alma` 是启动脚本，拉起 Alma.app 内置的 bun + cli）。
- 能力：共享消息板、`@name` 派活并唤醒、`wait` / `read --since`、worker 状态机（waiting / working / blocked / starting / stopped / killed）、channel 分组、`--workspace share|branch` 给作者独立 worktree、`@you` 找用户、stall 监控。
- 入口要求 `HERDR_PANE_ID`，即会话必须跑在 Herdr pane 里；可视化在 Alma 的 Swarm 面板。

### 2.2 agent-call + pi-intercom（会话协作）

- `~/.pi/agent/extensions/agent-call.ts`：检查目标会话是否在线，不在线用 tmux 在目标项目目录起 `pi -n <name>`，轮询等注册，再 send/ask。
- `pi-intercom` v0.19.0：自架 broker + 扩展 Outbox 通道 + CLI 阻塞 ask；`send` 走事件通道、`ask` 走 CLI。
- 跨机：`cross-machine-transport.ts` / `cross-machine-discovery.ts`，通过 SSH 发现远端 agent 并投递。
- 已部分适配 Herdr：`herdr-location.ts` 会读 `herdr-app ls` 和 TUI snapshot 定位会话，但通信与唤醒仍是自己的一套。

### 2.3 跨机调度

- 本机 `background_run`（内部 tmux）、macmini `macmini_run` 或临时 tmux 会话 + pi-intercom ask/send。
- `patch/duty-macmini`、`patch/session-link` 做过常驻值班与链式重启，2026-11-12 起停用。

## 3. herdr-core 相关能力（官方文档核实）

来自 `herdrdev/herdr-core` 的 README、`docs/commands.md`、`schema/README.md`：

- **进程树**：`hc run` 的默认 `--parent` 是启动它的终端；在 hc 终端里起的 agent 自动成为子 agent，可用 `hc send` 回报、`hc wait --children all|any` 等待，父收到子的状态与结束通知。子默认随父结束，`--outlive-parent` 才保留。
- **生命周期**：Unix 下结束终端是挂断其程序与前台 job；holder 意外丢失时用继承的 cleanup token 结束被遗弃程序（含 detached）。
- **恢复**：`--keep` 程序丢失后在原终端恢复成 shell（或 OSC 7577 resume），绝不重跑原任务。
- **跨机**：`hc machine add` 纳管 SSH 主机，`hc ls` 列出本机与远端终端，`hc run --on <m>` 直接在远端跑。
- **API**：`hc schema` 输出 OpenRPC，`hc connect` 走 stdin/stdout，`events.subscribe` 推 created/lost/status/foreground 等事件；attach 流有 credit 流控，落后超过 4 MiB 给全新重绘而非积压，卡死的流不阻塞其它流。
- **状态**：只认 OSC 7501，程序自报 working/done/needs you，core 不猜测、不识别 agent 品牌。

## 4. 改进建议

### 建议 A（高优先级）：pi-intercom 的唤醒与跨机层迁到 herdr-core

**要解决的问题**：自架 broker + tmux 起会话 + 轮询注册 + SSH 发现，重复造了 herdr-core 已有的轮子，且跨机列表与会话生命周期各自为政。

**做法**：
1. 用 `hc machine add` 把 macmini 纳管，替代 `cross-machine-discovery.ts` 的 SSH 发现与 `cross-machine-transport.ts` 的手工投递。
2. 用 `hc run --on <machine> --bg pi -n <name>` 起会话，替代 tmux 起 pi + 轮询注册；会话天然在 `hc ls` 单一列表里，不再需要 broker 维护在线状态。
3. 用 `events.subscribe` 的事件流替代轮询与 `herdr-location.ts` 的快照拉取，定位与状态走同一套。
4. send/ask 语义映射到 `hc send` + 子 agent 通知；ask 的阻塞等待映射到 `hc wait`。

**收益**：砍掉 broker 进程、tmux 唤醒、跨机 SSH 三套自研机制；跨机调度统一到一个列表，会话生命周期由 herdr-core 管。

**边界**：pi-intercom 的 `agent_call` / `agent_wake` 工具接口保持不变，只换底层实现，避免动到全局 AGENTS.md 的协作规则与所有 agent 的调用习惯。

### 建议 B（中优先级）：仅在需要脱离 Alma GUI 的场景，让 alma-swarm 对接 herdr-core

**要解决的问题**：alma-swarm 依赖 Alma.app 与 `HERDR_PANE_ID`，无 GUI 环境（如 macmini 纯终端）跑不了；消息板是 Alma 私有实现。

**做法（可选）**：worker 改成 `hc run --bg` 起的终端，board 用 herdr-core 的事件流 + `hc send` 实现，协调者用 `hc wait --children` 等结果。

**收益**：swarm 可在无 Alma GUI 的机器上运行；与建议 A 共用同一套跨机列表。

**代价**：丢掉 Alma Swarm 面板的可视化（成员拓扑、@ 关系图、用户从面板发帖）。**只有在明确需要无 GUI 协作时才做**，否则保留现状。

### 建议 C（不建议迁移）：状态侧栏、手机端、session 恢复

cmux 已支持 OSC 7501 并有 iOS app，Alma 有手机端和 Swarm 面板，两者都有 session 恢复机制。herdr-core 在这些项上对团队无增量，迁移只是重复建设。

## 5. 进程归属原则（实施建议 A/B 时配套）

「跑在 herdr-core 上」分两层，不要全塞成独立终端（screen 与 cleanup token 都有成本，本机内存常年紧张）：

| 进程类型 | 归属 | 理由 |
| --- | --- | --- |
| agent 进程本身（Claude / Codex / pi） | `hc run --bg` 起为终端 | 要被观察状态、被追问、被编排 |
| agent 派生的 helper agent | `hc run --bg --parent`，子终端 | 享受 `hc send` / `hc wait --children` 编排 |
| 短命令（编译 / 测试 / 查找） | 作为前台 job 跑在 agent 终端里 | 继承生命周期即可，不需要独立终端 |
| 长期服务（dev server / 常驻 worker） | `hc run --bg --outlive-parent` 或 `--keep` | 要活过父 agent，且可恢复 |
| 纯计算一次性执行 | `hc exec` 或普通子进程 | 只要输出和退出码，不要 screen |
| 重活（构建 / 回测 / 转码） | 扔 macmini | 资源问题，与终端归属无关 |

## 6. 风险与注意事项

1. **生命周期语义冲突**：herdr-core 的子进程默认随父结束，holder 丢失时 cleanup token 连 detached 进程一起清理；全局现行规则「后台进程一律 tmux」的意图是「窗口挂了任务不丢」。两者目标不同，迁移前要对每类进程明确选哪种语义，不能一刀切。
2. **不要动 `alma-swarm` 的可视化**：除非确定要无 GUI 协作，否则保留 Alma 的 Swarm 面板。
3. **接口稳定优先**：`agent_call` / `agent_wake` 的工具签名和全局 AGENTS.md 的协作规则不动，只替换底层，降低对全部 agent 的影响面。
4. **`hc exec` 与 `hc run` 别混用**：需要实时交互、能中途插话的用 `run`；只要结果的用 `exec`。
5. **本机资源**：herdr-core 的终端有 screen 缓冲（本机 `terminals.json` 里是 200×120），大量终端会吃内存；本机 8GB 且 swap 压力大，控制终端数量。

## 7. 落地顺序

1. **概念验证**：在一台机器上用 `hc machine add` 纳管 macmini，`hc run --on mac-mini --bg pi -n <test>` 起一个测试会话，验证 `hc ls` / `hc send` / `hc wait` 的端到端行为与延迟。
2. **并行试验**：保留 pi-intercom 现状，新写一条基于 herdr-core 的调用路径，两者并存一段时间对比稳定性。
3. **迁移 A**：先迁 `send`（通知类，容错高），再迁 `ask`（阻塞类，要求高）。
4. **收尾**：稳定后移除 broker / tmux 唤醒 / SSH 发现相关代码，更新 pi-intercom 文档与全局规则里对底层实现的描述。
5. **B 按需启动**：只有出现无 GUI 协作需求时再立专项。

## 8. 待确认

- 是否要求 `agent_call` 的 `ask` 在 herdr-core 上保持「对方会话不在线则自动唤醒」的语义——`hc run --bg` 起的会话是否需要额外的名字注册机制。
- herdr-core 的事件流能否完全替代 `pi-intercom` 的 pending-ask 通道（ask 的回复路由）。
- 是否保留 pi-intercom 的跨会话 handover / attachments 等上层能力（这些与底层传输无关，应保留）。
