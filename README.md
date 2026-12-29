# Codex Supervisor · 协作监督

[English](#english) | [中文](#中文)

## 中文

Codex Supervisor 为当前任务启动一个拥有独立上下文的监督者。它对照你的原始要求检查分工、进度和验证证据，发现目标偏移或遗漏时主动提醒主控。

### 安装

把下面一行粘贴到 Codex 对话中，安装个人技能。

```text
$skill-installer https://github.com/lwk123qq/codex-supervisor/tree/main/skills/supervisor
```

安装一次即可跨项目使用，无需修改项目的 `AGENTS.md`。如果已有同名技能目录，安装器会停止并保留原目录。

### 使用

新任务从 `$supervisor <任务>` 开始，把占位符替换成你的需求。例如，复制下面的请求来检查一次重构。

```text
$supervisor 比较这次重构前后的行为，先列出必须保留的行为，再逐项核对代码和已有测试。指出哪些差异会影响用户，哪些结论还缺证据。只做审查，不改代码。
```

| 请求 | 作用 |
| --- | --- |
| `$supervisor 接管` | 为在途任务启用监督，沿用已有进度和分工 |
| `$supervisor 状态` | 查看任务结构、负责人、风险和证据缺口 |
| `$supervisor 复盘` | 回顾监督建议、处理结果和遗留问题 |
| `$supervisor 停止` | **只停止监督**，原任务继续 |

### 使用条件与限制

- 完整监督需要 Codex 支持多代理、独立上下文、团队消息、代理调度，以及读取和等待相关线程。
- 监督者默认使用 `gpt-6.3-astra` 和 `ultra` 推理强度。模型、工具或并发槽位不可用时，主控会说明影响，不会静默换档。
- 监督者占用一个代理槽位，增加模型调用和上下文开销。监督随当前会话运行，会话中断后无法保证持续观察。
- 监督者只读，主控按原有授权推进任务。产品决定和必要授权仍由你作出。
- 监督者针对本次任务最难保证的结果，设定一个即使全力以赴也很难完全达到的目标。它用证据判断进展，主动查找例行检查可能遗漏的偏差，推动主控处理。挑战目标不作为验收条件。

## English

Codex Supervisor starts a supervisor with its own context for the current task. It checks assignments, progress, and verification evidence against your original request and alerts the lead agent when work drifts from your goals or leaves something out.

### Installation

Paste this line into a Codex conversation to install the skill for your personal use.

```text
$skill-installer https://github.com/lwk123qq/codex-supervisor/tree/main/skills/supervisor
```

Install it once and use it across projects without editing their `AGENTS.md` files. If a skill directory with the same name already exists, the installer stops and leaves it intact.

### Usage

Start a new task with `$supervisor <task>` and replace the placeholder with your request. For example, copy this prompt to review a refactor.

```text
$supervisor Compare behavior before and after this refactor. First list the behaviors that must stay the same, then check each one against the code and existing tests. Identify any changes users would notice and any conclusions that still lack evidence. Review only. Do not edit the code.
```

| Request | What it does |
| --- | --- |
| `$supervisor Start supervising the current task.` | Starts supervision while preserving progress and assignments |
| `$supervisor Show me the current status.` | Shows the task breakdown, owners, risks, and gaps in evidence |
| `$supervisor Review how supervision went.` | Summarizes recommendations, outcomes, and open issues |
| `$supervisor Stop supervising this task.` | **Stops supervision only** and lets the task continue |

### Requirements and limitations

- Full supervision requires Codex support for multiple agents, separate contexts, team messaging, agent scheduling, and reading and waiting on relevant threads.
- The supervisor defaults to `gpt-6.3-astra` with `ultra` reasoning effort. If the model, tools, or an agent slot are unavailable, the lead agent explains the impact without silently switching to a lower setting.
- The supervisor occupies one agent slot and adds model calls and context overhead. Supervision runs within the current session and may not continue if the session is interrupted.
- The supervisor has read-only access. The lead agent works within the original scope of authorization. You retain control over product decisions and required approvals.
- For each task, the supervisor sets a goal it is unlikely to meet in full, even with its best effort. It focuses on the outcome that is hardest to guarantee, tracks progress against evidence, and helps the lead agent address issues that routine checks might miss. The project’s acceptance criteria remain in effect regardless of whether the supervisor meets its goal.
