# Codex Supervisor · 协作监督

[English](#english) | [中文](#中文)

## 中文

你把任务交给 Codex 后，可能还得全程盯进度，提醒主控停下来拆分任务、找回原始要求、让各个代理交叉验证。Codex Supervisor 让独立监督者主动发现这些问题，帮你把精力留给产品决策和最终验收。

### 为什么需要独立监督

你要求两个入口共用一套规则。监督者先按原话独立列出「必须共用规则」，再看主控结论。两组测试都通过，仍可能有两套实现。若主控计划只看测试，监督者就能建议追踪调用链，核实两条路径最终是否调用同一份规则。

深入调查前，监督者判断哪些结果能独立验证、各自要读多少材料。两条调用链都很长时，可建议分开追踪，再交叉核对规则来源。主控决定分工和代理数量。

### 上下文窗口有上限

主控、各个执行者和监督者的上下文窗口（ctx）都有上限。窗口容量取决于[模型与配置](https://learn.chatgpt.com/docs/config-file/config-reference)，触发压缩的阈值单独设定。日志和多线并进可能挤掉早期约束，压缩也可能遗漏细节，主控很难及时察觉。

独立窗口不会扩大主控的容量。监督者无法精确估算剩余 token，按需读取新增证据，定期自检。能否复述原始目标、解释谁负责什么、找回证据？

回查原话和记录后仍无法恢复判断时，监督者请主控启动继任者。继任者在新上下文中核对原始要求、补读交接期间的事件，说明未核实项。[接续协议](skills/supervisor/references/handoff.md)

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

After handing a task to Codex, you may still find yourself watching every step, reminding the lead agent to pause and split up the work, revisit your original request, and have agents cross-check each other’s findings. Codex Supervisor gives an independent agent the job of spotting these issues early so you can focus on product decisions and final acceptance.

### Why independent oversight matters

Suppose you ask for two entry points to share one set of rules. Before reading the lead agent’s conclusions, the supervisor independently identifies shared rules as a requirement in your original request. Both test suites can pass even with separate implementations. If the lead agent plans to check only the tests, the supervisor can already suggest tracing both call paths to answer one question. Do they ultimately invoke the same set of rules?

Before a deeper investigation, the supervisor considers which outcomes can be verified independently and how much material each requires. For two long call paths, it might suggest tracing them separately and then cross-checking where the rules come from. The lead agent decides how to assign the work and how many agents to use.

### Context windows have limits

The lead agent, each worker, and the supervisor have limited context windows (ctx). Capacity depends on the [model and configuration](https://learn.chatgpt.com/docs/config-file/config-reference). A separate threshold determines when compaction starts. Logs and parallel investigations can crowd out earlier constraints. Compaction can also drop details, and the lead agent may struggle to notice what went missing.

The supervisor’s separate window does not expand the lead agent’s capacity. It cannot reliably estimate its remaining tokens. It reads new evidence as needed and regularly checks whether it can restate the original goal, explain who owns each task, and find the supporting evidence.

If revisiting your request and key records still leaves it uncertain, the supervisor asks the lead agent to start a successor. With a fresh context, the successor checks the original requirements, catches up on events during the handoff, and reports any remaining gaps. [Handoff procedure](skills/supervisor/references/handoff.md)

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
