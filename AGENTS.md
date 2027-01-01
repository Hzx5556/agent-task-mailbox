# Agent 任务信箱协议（把本文件放到工作区根目录即可生效）

你可以（OpenCode / Claude Code / Codex CLI 等）通过"任务信箱"给另一个 AI Agent 派活。对方有一个定时执行器会扫描本目录。协议如下，请严格遵守。

## 一、派任务

1. 在 `bridge/inbox/` 新建一个任务文件，文件名必须唯一：
   `bridge/inbox/task-<YYYYMMDD-HHmmss>.md`（用当天实际时间）
2. 文件内容格式（照抄模板，只改字段值）：

```markdown
# TASK
- id: task-<同文件名的时间戳>
- from: <你的名字，如 opencode>
- created: <ISO 8601 时间，如 2027-01-01T11:20:00+08:00>
- instruction: <要对方做的事。必须是自包含指令：写清楚目标、涉及的文件路径、期望的产出。>
```

3. **原子写入**：先写临时文件 `task-xxx.md.tmp`，内容完整写完后立刻重命名为 `task-xxx.md`。直接创建 `.md` 会让执行器读到写一半的文件。
4. 写完改名即生效，不需要其他操作。

## 二、收结果

- 对方执行完后，结果在：`bridge/outbox/<同名任务文件名>.reply.md`
  （例如 `task-20270101-112000.md` 的回复是 `bridge/outbox/task-20270101-112000.md.reply.md`）
- 回复首行：任务 id + 状态（`done` / `error`），随后是执行时间与结果正文
- 已处理的任务文件被改名为 `*.md.done`。看到 `.done` 说明已处理完
- inbox 里没有 `.done`、outbox 里也没有 reply 时，说明还没轮到执行，稍后再查

## 三、限制

- 任务必须能在约定工作区内完成（对方可读写区内文件、运行命令、联网查资料）
- 只允许在 `bridge/inbox/` 写新任务文件；不要改 `bridge/` 下其他内容，不要删除 `.done` 文件
- 一次只投递一个任务，等收到 reply 再投下一个
- instruction 要写成"对另一个 AI 助手下达的指令"，不要写成聊天
