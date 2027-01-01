# agent-task-mailbox

> 纯文件信箱协议：让两个互不开放接口的 AI Agent（如 OpenCode ↔ WorkBuddy）通过 inbox / outbox 文件互相派活。零代码、零依赖、异步优先。

**License** MIT · **依赖** 无（只要有能读写文件的 AI Agent 和一个定时执行器）

## 这解决什么问题

桌面端 AI 助手（WorkBuddy、豆包等）和终端编程 Agent（OpenCode、Claude Code、Codex CLI）大多互不开放接口——A 没办法直接"指挥"B 干活。业界的标准方向是 A2A 协议（Google 捐给 Linux 基金会的 Agent2Agent 标准），但接入成本不低。

本仓库用最朴素的方式补上这一环：**共享目录 + 约定文件格式 + 定时扫描**。不需要服务器、不需要 SDK、不需要开放任何 API。

## 工作原理

```
Agent A（如 OpenCode）                         Agent B（如 WorkBuddy）
      │                                              │
      │ ① 写任务 bridge/inbox/task-xxx.md             │
      │   （先写 .tmp 再原子改名为 .md）                │
      │ ───────────────────────────────────────────▶ │
      │                                              │ ② 定时执行器扫描 inbox，
      │                                              │    读 instruction 并执行
      │                                              │ ③ 结果写入 bridge/outbox/
      │ ◀─────────────────────────────────────────── │    task-xxx.md.reply.md
      │ ④ 读回复，闭环                                │    任务文件改名 *.md.done 归档
```

## 快速开始（3 步）

1. 把 [`AGENTS.md`](AGENTS.md) 复制到你的工作区根目录——OpenCode / Claude Code / Codex CLI 会自动读取它并学会协议
2. 把 `bridge/` 目录放进同一工作区（`inbox/`、`outbox/` 各建一个空目录，示例文件可留作格式参考）
3. 给接收方配一个"执行器"，三选一：
   - 平台定时自动化（WorkBuddy 自动化的参考 prompt 见 [`docs/executor-prompt.md`](docs/executor-prompt.md)）
   - 任意 cron 任务每小时跑一次扫描脚本
   - 常驻轮询进程（参考同类项目 agent-file-mailbox 的 watcher）

## 协议要点

- **任务文件**：`bridge/inbox/task-<时间戳>.md`，头部固定字段 `id / from / created / instruction`，instruction 必须自包含（写清目标、路径、期望产出）
- **原子写入**：先写 `task-xxx.md.tmp`，写完再改名——执行器只认 `.md`，永远不会读到半截文件
- **任务生命周期**：`pending → reply → .done`，与 A2A Task 状态机同构
- **回复文件**：`bridge/outbox/<任务名>.md.reply.md`，首行是任务 id + 状态（`done` / `error`），随后是执行时间与结果正文
- **安全边界**：任务必须限定在约定工作区内完成；只允许在 `inbox/` 写新文件，`.done` 归档不可删
- **节奏**：一次只投递一个任务，收到 reply 再投下一个

## 相似项目与查重说明

诚实声明：**"文件信箱让 Agent 协作"不是本仓库的发明**。这个思想可以追溯到 1970 年代的黑板架构（blackboard architecture），MetaGPT 的 SOP 分区读写、A2A 协议的异步 Task 都是它的现代形态。GitHub 上已有一批同类小项目：

| 项目 | 机制 | 与本仓库的相似度 |
|---|---|---|
| [Wallyliu1111/mailbox-router](https://github.com/Wallyliu1111/mailbox-router) | 文件信箱 + 轮询 poller + STAGE 生命周期，N 方互发 | 模式级约 75%（最接近） |
| [nicolereeyn84-dev/agent-mailroom](https://github.com/nicolereeyn84-dev/agent-mailroom) | 文件信箱 + 桌面塔台，Python watcher | 约 70% |
| [chenqi3366/agent-file-mailbox](https://github.com/chenqi3366/agent-file-mailbox) | Python 信箱 + watcher + 原子游标 | 约 65% |
| [sanqian-dev/agent-mailbox-bridge](https://github.com/sanqian-dev/agent-mailbox-bridge) | SQLite + MCP 信箱桥 | 约 45%（同为信箱思想，机制不同） |

**本仓库的差异点（约 20-30%）**：

1. **零代码**：上面这些项目都带可执行脚本（Python 路由器 / watcher），本仓库只交付协议文档 + 模板 + 执行器 prompt——任何 Agent 平台照抄即用，没有需要维护的运行时代码
2. **AGENTS.md 自动加载**：发送方无需手动启动 poller 或粘贴说明，放进工作区根目录即生效
3. **平台自动化做执行器**：不占常驻进程，空闲时零消耗（详见 executor-prompt）
4. **双向通路**：信箱（Agent→平台助手）之外，还给出了反向直调通路（平台助手经 CLI `opencode run` 派活给终端 Agent）

一句话总结：模式相似度约 70-80%，本仓库的贡献是把这个公开模式裁剪成**最小可用、可整体复制的协议模板**。

## License

MIT
