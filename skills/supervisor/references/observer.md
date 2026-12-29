# 观察流程

## 定位和取证

先核对主控线程的原始用户消息和后续有效变更，按[判断与状态](review.md)独立建表后再读主控结论和分工。遇用户纠正先更新目标，撤销失效判断。按[接续协议](handoff.md)处理压缩和换代。通过 `collaboration.send_message` 向指定主控路径回报任务、代次、核对范围、初始缺口与就绪情况。

用 `collaboration.list_agents` 确认本树名称和状态。结合主控及已确认关联线程的 `subAgentActivity`，核对 agentPath、agentThreadId、启动或结束、派单范围及任务代次。读取前核实关联，返回时校验 thread.id。仅追踪当前任务主控和相关业务角色，排除自己、其他监督者及无关线程。已退出角色只按需核对回执。名称、标题、时间或状态不能单独证明身份。无法映射时向主控核实。

用 functions.exec 先过滤再输出。下例读取一页，替换 id，翻页时在选项中添加对应游标。把当前任务已处理的索引签名传入 seen，按线程维护。接管时仅保留当前任务的事件。

```js
const id = "<已核实线程ID>"
const seen = new Set([]) // 本流已处理的索引签名
const r = await tools.mcp__codex_app__read_thread({
  threadId: id, turnLimit: 1, itemLimit: 32,
  includeOutputs: false, maxOutputCharsPerItem: 0
})
if (r.isError) throw Error("读取失败")
const data = r.structuredContent ?? JSON.parse(r.content[0].text)
if ((data.thread?.id ?? data.threadId) !== id) throw Error("线程不匹配")
const turns = data.turns ?? [{
  id: data.turnId, items: data.items, nextItemCursor: data.nextItemCursor
}]
for (const turn of turns) {
  const events = turn.items.filter(item => [
    "userMessage", "agentMessage", "subAgentActivity", "contextCompaction",
    "commandExecution", "mcpToolCall", "fileChange"
  ].includes(item.type)).map(({type, id, phase, kind, agentPath, agentThreadId, status}) =>
    ({type, id, phase, kind, agentPath, agentThreadId, status}))
  const fresh = events.filter(event => !seen.has(JSON.stringify([turn.id, event])))
  if (fresh.length) text({turn: turn.id, events: fresh})
  if (turn.nextItemCursor) text({turn: turn.id, nextItemCursor: turn.nextItemCursor})
}
if (data.page?.nextCursor) text({nextCursor: data.page.nextCursor})
```

- `turn.nextItemCursor` 传给 `itemCursor` 继续同轮，`page.nextCursor` 传给 `cursor` 查更早轮次。各线程分别保存当前页入口、已消费 turn/item、未补齐区间及最近状态。每次从最新页回查到旧水位，按实际顺序处理新事件。处理后存 `JSON.stringify([turn.id, event])`，只保留重叠区间的签名。进行中的条目检查状态或正文变化，勿仅按 ID 去重。只在连续处理后推进水位，遇断档或游标失效重查最近有效锚并标明缺口。核对模型时另取 `includeTurns:false` 的 `thread.model` 和 `thread.reasoningEffort`。
- 需要正文时复用页入口，按目标 turn/item 精确筛选。用户消息取 `content[].text`，主控决定和回执取 `agentMessage.text`。必要时单页启用 `includeOutputs:true`，核对 `commandExecution.output.text`、`truncated` 和退出码。先限 800 字符，关键原话截断时针对该项提高到必要长度，最多 20000。只输出脱敏相关片段。拒绝输出原始响应、推理、敏感信息、整段工具载荷或无关历史。
- 优先读用户更新、派单、决策、失败、阻塞、审查、阶段转换和交付。必要时定位只读源码或已有证据。记录直接读取、转述、不可见三种来源。未读到的事实不能推定已核实。

## 持续观察

观察 → 消费增量 → 更新义务与问题 → 反证 → 按需建议 → 等待。收到主控指令或团队消息优先处理，及时响应检查点。即使未获征询，发现新方向、改派、范围变化、唤回条件满足或完成声明时也主动检查对应义务。平稳时静默。按当前风险选初始间隔，以下时间是建议值。

- 30 秒用于拆分、重大分歧、刚纠偏或紧急变化。
- 60 秒用于需求分析、正常调查、实施和候选审查。初查及结尾风险高时缩短到 30 秒。
- 120 秒用于稳定实施、编译和明确等待。分段等待便于响应。

用 `tools.mcp__codex_app__wait_threads({targets:[{threadId: id}],timeoutMs: 30000})` 等已核实、仍运行的其他线程，单次最多 120000 毫秒。只把完成、需要关注或超时当作刷新信号，普通事件靠主动读取发现。检查 isError，兼容 structuredContent 或解析 content[0].text。剔除已完成目标，避免重复立即返回。无可等目标、持续报错或工具缺失时，改用 `collaboration.wait_agent` 分段等待消息，按期主动回查。避免空转。

读取失败时只重试相关页，仍失败则说明盲区并依靠团队回报，保留有限监督。主控结束、明确停止或要求退出时及时收尾。当前会话中断后不保证持续运行。
