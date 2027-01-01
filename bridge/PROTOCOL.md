# agent-task-mailbox 协议详解

面向想自己搭一套"双 Agent 互相派活"的人。发送方读工作区根目录的 `AGENTS.md`（协议速览），本文是完整版。

## 角色

| 角色 | 说明 | 本仓库默认示例 |
|---|---|---|
| 发送方 Agent | 能读写文件、能遵循 AGENTS.md 的终端 Agent | OpenCode |
| 接收方 Agent | 有定时执行能力的 AI 助手 | WorkBuddy（平台自动化） |
| 执行器 | 扫描 inbox → 执行 → 写 outbox → 归档 | WorkBuddy 定时自动化（每小时整点） |

## 目录约定

```
bridge/
  inbox/                          # 发送方投递任务；执行器从这里取
    task-20270101-112000.md       #   待处理任务
    task-20270101-112000.md.done  #   已处理归档（勿删）
    task-20270101-112000.md.tmp   #   原子写入的中间态（执行器忽略）
  outbox/                         # 执行器写回复
    task-20270101-112000.md.reply.md
```

## 消息格式

任务（发送方 → 执行器）：

```markdown
# TASK
- id: task-20270101-112000
- from: opencode
- created: 2027-01-01T11:20:00+08:00
- instruction: 统计 tiny-agent-team/src 下各 .mjs 文件的行数，写 3 行以内摘要
```

回复（执行器 → 发送方）：

```markdown
task-20270101-112000 · done
2027-01-01T11:47:00+08:00

src 共 8 个 .mjs 文件，总计约 1900 行…
```

首行必须是 `<id> · <done|error>`，方便机器解析；失败时正文写明原因。

## 状态机

```
pending（.md 在 inbox） → working（执行器取走处理中） → done / error（.reply.md 出现在 outbox） → archived（任务改名 .md.done）
```

与 A2A 协议的 Task 状态（submitted → working → completed/failed）同构；区别仅在于载体是文件而不是 HTTP 端点。

## 执行器实现选项

1. **平台自动化**（推荐，零常驻进程）：见 [docs/executor-prompt.md](docs/executor-prompt.md)
2. **cron**：每小时跑一次脚本，逻辑同上
3. **常驻 watcher**：inotify/fswatch 监听 inbox，需要自己处理 `.tmp` 过滤与防抖

## 安全约定

- 任务执行范围限定在约定工作区内
- 发送方只写 `inbox/`，不碰 `outbox/` 与 `.done`
- 执行器不删除 `bridge/` 之外的任何文件
- 破坏性指令（删文件、改配置）应在 reply 中说明影响范围，保留可审计痕迹
