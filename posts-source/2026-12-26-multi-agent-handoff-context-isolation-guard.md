把单 Agent 拆成“分诊路由 + 多个专家子 Agent”之后，很多团队在联调阶段最先遇到的并不是能力不够，而是三类极容易在灰度上线后才暴露的工程事故：

第一类是**上下文一交接就爆炸，或者干脆粘滞死循环**——在 OpenAI Agents SDK 中，[`handoff()`](https://openai.github.io/openai-agents-js/guides/handoffs/) 默认会把截至交接时刻的**完整对话历史**转发给下一个 Agent；如果分诊节点刚做过十几轮工具检索和报错重试，下游专家的上下文窗口就会瞬间被无关噪声填满。而在 Google ADK 中，如果一个仅需单次核对的子 Agent 误配了 `transfer_to_agent` 却没有关闭 `disallow_transfer_to_parent`，下一轮用户输入会被框架“粘滞”留在这个子 Agent 里，或者和兄弟节点互相踢皮球，直接把调用链烧成死循环。

第二类是**嵌套层数与并发子线程撞上平台硬限，甚至引发上下文回流污染**——Anthropic 在 [Claude Agent SDK Subagents 文档](https://platform.claude.com/docs/en/agent-sdk/subagents) 与 [Claude Managed Agents 文档](https://platform.claude.com/docs/en/managed-agents) 中明确要求：每个 Subagent 运行在独立上下文窗口中，只向父级回传精简摘要；同时嵌套深度存在 **5 层硬上限**（第 5 层会自动撤掉 `Agent` 工具），Managed Agents 单次会话层级最多管理 **25 个子线程**。如果业务层无限制地让子 Agent 递归派发任务，或者把父级全量原始日志重新灌入子线程，轻则触发平台截断，重则让主会话上下文迅速枯竭。

第三类是**“混淆代理人（Confused Deputy）”越权升级**——当上游信息收集 Agent 刚刚读取过不可信外部网页或用户附件（其中潜藏间接提示注入），如果编排层没有先用 `input_filter` 剥离原始外部输入、也没有对交接参数做强类型 Schema 校验，就直接 Handoff 给持有退款、改单或外发邮件权限的下游 Agent，攻击指令就会顺着交接上下文直接触发高危写操作。

本文对照 OpenAI、Anthropic 与 Google ADK 官方最新多智能体文档，拆解 **Handoff 与 Agent-as-Tool 模式选型、上下文隔离过滤、循环拓扑收敛与预算/权限守卫**的核心契约差异，并用 Vue 3 + TypeScript 实现一个完全离线的四道守卫与策略草稿工作台。参考来源：[OpenAI Agents SDK Handoffs 指南（JS/TS）](https://openai.github.io/openai-agents-js/guides/handoffs/) · [OpenAI Agents SDK Handoffs（Python）](https://openai.github.io/openai-agents-python/handoffs/) · [OpenAI Agents SDK Running Agents](https://openai.github.io/openai-agents-python/running_agents/) · [Anthropic Claude Agent SDK Subagents](https://platform.claude.com/docs/en/agent-sdk/subagents) · [Anthropic Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents) · [Anthropic 多智能体研究系统工程实践](https://www.anthropic.com/engineering/multi-agent-research-system) · [Google ADK Multi-Agent Systems](https://google.github.io/adk-docs/agents/multi-agents/) · [Google ADK Context Management](https://google.github.io/adk-docs/context/)。文中虚构工作区 `ORCH-GUARD-626` 与策略单 `FLOW-626` 全部基于本地规则引擎与演示参数运算，不发起真实公网请求，也不调用真实在线模型接口或读取任何 API 密钥。

[打开 Vue 守卫工作台](/examples/multi-agent-handoff-context-isolation-guard/) · [下载完整源码](/examples/multi-agent-handoff-context-isolation-guard/source.zip)

![手绘圆滚滚的青色小机器人戴着黄铜天线坐在阳光木桌前，正把一封叠得整整齐齐的奶油色火漆摘要信封放进带黄铜滤网的玻璃气动管道，把杂乱废纸条过滤进铜丝废纸篓，再把干净信封传送给玻璃隔间里的铜青色助手小机器人，桌上摆着黄铜沙漏、步数表盘和带暖色提灯的锁定黄铜闸门。](/images/multi-agent-handoff-context-isolation-guard/cover.webp)

*图 1　多智能体交接与上下文隔离隐喻：黄铜滤网把杂乱废纸条拦在气动管外、只送出整洁火漆摘要信封，对应 `inputFilter` 与 Subagent 摘要隔离；玻璃隔间对应独立上下文窗口；黄铜沙漏、表盘与带灯锁定闸门则对应 `maxTurns` / `maxBudgetUsd` 预算上限与高危写工具的人工确认门控。*

## 三家多智能体交接与上下文隔离的核心契约差异

虽然 OpenAI Agents SDK、Claude Agent SDK / Managed Agents 和 Google ADK 都支持把复杂流程拆给多个专业 Agent 协同完成，但三者在控制权转移语义、默认历史可见性、环路限制与预算熔断机制上存在明显差异：

| 对比维度 | OpenAI Agents SDK | Anthropic Claude Agent SDK / Managed Agents | Google ADK | 工程接入约束 |
| --- | --- | --- | --- | --- |
| 控制权转移 vs 工具化委派 | `handoff()` 移交会话控制权；`agent.asTool()` 作为主 Agent 工具调用 | Subagent / `Agent` 工具在子线程运行，主 Agent 保持主导权并接收摘要 | `transfer_to_agent` 切换控制权；`AgentTool` 单轮调用后自动返回父级 | 需直接与用户多轮交互选 Handoff；纯查询/分析子任务优先 Tool / Subagent |
| 默认上下文与过滤开关 | `handoff()` 默认转发全部历史；用 `inputFilter`（如 `removeAllTools`）裁剪 | 原生强隔离：每个 Subagent 拥有独立上下文窗口，仅向父级返回摘要 | 默认共享会话历史；可设 `include_contents="none"` 仅传 `state` / `temp:` | 明确 `nestHandoffHistory` **不是**脱敏手段，敏感与不可信字段必须显式清洗 |
| 环路、深度与并发硬限 | 通过 `Runner` `maxTurns` 兜底，超限抛 `MaxTurnsExceeded` | Subagent 嵌套硬顶 **5 层**；Managed Agents 单会话最多 **25 个子线程** | `disallow_transfer_to_parent` 防下轮粘滞；`disallow_transfer_to_peers` 禁横向互转 | 路由路径必须为有向无环；批量子任务超过 25 个需在编排层分批队列 |
| 成本与权限收敛 | `handoff()` 可配 `inputType` / Zod 参数校验与 `onHandoff` 审计钩子 | 可为每个 Subagent 独立限定 `tools` 最小权限与 `maxBudgetUsd` | 通过 `disallow_transfer_to_*` 与分域状态前缀（`app:` / `user:` / `temp:`）隔离 | 写操作工具严禁直接暴露给未隔离不可信输入的子流程，须配人工审批（HITL） |

这里有两个最容易在上线后才被账单和工单暴露的误区。第一个误区是**把 `nestHandoffHistory` 或单纯的对话折叠当成安全脱敏边界**。OpenAI 官方文档特别指出，历史折叠只会改变消息排布格式，并不会剔除敏感数据或注入指令；如果上游曾调用过读取外部网页或客服附件的工具，必须通过 `inputFilter` 显式移除或改写原始 `tool_call` / `tool_result` 载荷。第二个误区是**误用“控制权移交”处理单轮子任务**。如 Google ADK 文档所述，如果把一个只需要查一次政策的子 Agent 用 `transfer_to_agent` 接入且没有设 `disallow_transfer_to_parent=True`，框架默认会保留会话粘滞（stickiness），下一句用户追问别的业务时仍被送进那个政策子 Agent，反而把流程绕死。

## 上线前必须串联的四道编排守卫

为了把乒乓环路、上下文膨胀、平台硬限报错与混淆代理人越权拦在运行之前，可以在编排配置校验层与本地策略工作区之间串联四道顺序守卫：

```text
前端或网关提交多智能体编排配置 / 交接拓扑
  ▼ [1] 模式匹配、环路拓扑与平台硬限守卫：
  ├─ depth < 1、childThreads < 1 或 maxTurns / budget <= 0 ─▶ 阻断（参数非法）
  ├─ 路由路径存在重复节点（如 triage -> billing -> triage） ─▶ 阻断（乒乓死循环）
  ├─ Claude 嵌套 > 5 层或 Managed Agents 子线程 > 25 个 ─▶ 阻断（撞平台硬限）
  └─ ADK 单轮专员未禁回传 / 多轮对话误用 Agent-as-Tool ─▶ 预警（粘滞或传话筒开销）
  ▼ [2] 上下文隔离与 Token 污染守卫：
  ├─ OpenAI handoff 裸传 >= 8 轮工具历史未配 inputFilter ─▶ 预警或阻断（含不可信源时阻断）
  ├─ Claude Subagent 企图回放父级全量原始日志 ─▶ 阻断（违背独立窗口摘要原则）
  └─ Google ADK include_contents="default" 透传冗余历史 ─▶ 预警或阻断
  ▼ [3] 跨 Agent 权限升级与人工审批（HITL）守卫：
  ├─ 上游含不可信外部文本且未过滤/未校验直通写工具 Agent ─▶ 阻断（防混淆代理人）
  └─ 下游持有退款/改单/外发写工具却缺少人工二次确认 ─▶ 阻断
  ▼ [4] 交接 Schema 与运行预算熔断守卫：
  ├─ 切换 Agent 前未校验强类型 Handoff 参数与工作区归属 ─▶ 阻断
  └─ OpenAI maxTurns > 25 或 Claude maxBudgetUsd > $5 ─▶ 预警（收紧熔断水位）
```

只有四道守卫全部无阻断（允许保留带明确工程提示的可控预警），系统才允许把这份多智能体路由策略暂存到本地乐观锁工作区，并通过版本号确认采纳。

## 最小可运行实现

示例将三家官方规范快照 `OFFICIAL_REFERENCES`、路由环路检测 `detectRouteCycle`、上下文 Token 隔离估算 `estimateContextBudget`、四道顺序守卫引擎 `auditMultiAgentFlow`、一键推荐修复 `buildRecommendedFix`、脱敏配置代码生成器以及乐观锁本地草稿状态机全部收敛在 `demo/src/core.ts` 中，前端交互由 `demo/src/app.ts` 通过 Vue 3 驱动。其中负责把四道守卫与环路、硬限和混淆代理人校验串成纯函数审计引擎的核心逻辑如下：

```ts
export function auditMultiAgentFlow(spec: OrchestrationSpec): AuditReport {
  const findings: GuardFinding[] = []
  const repeatedNode = detectRouteCycle(spec.routePath)
  const budget = estimateContextBudget(spec)

  if (repeatedNode !== null) {
    findings.push({
      gate: 1,
      code: 'PING_PONG_CYCLE_RISK',
      severity: 'block',
      title: `检测到路由环路（节点 "${repeatedNode}" 重复出现）`,
      detail: '多智能体交接必须是有向无环路径；请禁用双向回传或通过状态机显式收敛。',
    })
  }
  if (spec.provider === 'claude_sdk' && spec.subagentDepth > CLAUDE_MAX_NESTED_DEPTH) {
    findings.push({
      gate: 1,
      code: 'CLAUDE_MAX_NESTED_DEPTH',
      severity: 'block',
      title: `Claude Subagent 嵌套深度 ${spec.subagentDepth} 超过官方 5 层上限`,
      detail: 'Claude Agent SDK / Code 在第 5 层会自动撤掉 Agent 工具以防无限递归；请扁平化委派层级。',
    })
  }
  if (spec.sourceContainsUntrustedInput && spec.targetHasWriteTools && (spec.forwardRawHistory || !spec.handoffSchemaValidated)) {
    findings.push({
      gate: 3,
      code: 'CONFUSED_DEPUTY_ESCALATION',
      severity: 'block',
      title: '不可信输入直通高权限写工具 Agent（混淆代理人风险）',
      detail: '上游曾读取不可信外部文本，必须先剥离原始输入与工具输出并校验强类型 Handoff 参数，禁止直接交接给写工具。',
    })
  }
  // ... 其余守卫与统计汇总
  const blockCount = findings.filter((f) => f.severity === 'block').length
  const warnCount = findings.filter((f) => f.severity === 'warn').length
  return { verdict: blockCount > 0 ? 'blocked' : warnCount > 0 ? 'warn' : 'ready', blockCount, warnCount, hasCycle: repeatedNode !== null, budget, findings }
}
```

在交互工作台里，你可以直接在 6 组预设剧本间切换：

- **剧本 1（规范隔离分诊）**：OpenAI `handoff` 配合 `removeAllTools` 过滤 16 轮历史（14,400 tokens 压缩到 450 tokens 摘要，节省 **97%** 上下文开销），有向无环且写工具带人工审批，四道守卫全部 `ready`。
- **剧本 2（乒乓死循环与噪声透传）**：路由路径 `triage -> billing -> triage` 直接被检出环路，叠加无 `inputFilter` 与 `maxTurns: 35` 风险，阻断暂存。
- **剧本 3（Claude 嵌套深度与子线程超限）**：模拟 6 层嵌套和 30 个并行子线程，精确拦截超过 5 层嵌套与 25 子线程平台上限。
- **剧本 4（混淆代理人权限升级）**：上游读取过外部不可信网页，未清洗历史且未校验参数就直接交接给无人工审批的退款 Agent，直接触发 `CONFUSED_DEPUTY_ESCALATION` 与 `WRITE_TOOL_MISSING_HITL` 双重阻断。
- **剧本 5（Google ADK 单轮专员粘滞）**：单轮任务未关 `allowReturnToParent` 且 `include_contents="default"`，清晰暴露下一轮粘滞与历史泄漏预警。
- **剧本 6（非法预算参数）**：零深度与零预算被 `INVALID_BUDGET_PARAM` 直接拦截。

点击右上角“一键应用推荐修复”后，工作台会去重环路节点、开启隔离摘要、收紧 `maxTurns` / `maxBudgetUsd`、关闭越权互转并启用强类型校验与 HITL 审批；接着即可演练工作区 `ORCH-GUARD-626` 的乐观锁草稿状态机（`rev 1 -> rev 2`），或主动触发 `403` 跨工作区与 `409` 过期修订号拦截。

## 失败处理与能力边界

将多智能体架构真正落到线上环境时，还有四条不能靠离线规则面板替代的边界：

1. **演示数据与真实运行边界**：本工作台全部审计逻辑与 Token 估算都在浏览器或 Node 内存中完成，预设的 16–20 轮对话历史与 450 tokens 摘要上限属于教学估算值，不代表实际调用 OpenAI Agents SDK、Claude Agent SDK 或 Google ADK 时模型真实的路由决策准确率与真实计费账单。
2. **模型层“传话筒”与延迟折中**：Anthropic 工程团队在 [Multi-Agent Research System](https://www.anthropic.com/engineering/multi-agent-research-system) 中提到，多智能体相比单智能体能靠并行上下文显著提升复杂检索召回，但整体 Token 消耗往往会成倍放大。因此只有当子任务确实需要独立上下文隔离或专业工具集时才应拆分 Agent，简单串行步骤强行拆成三四个 Agent 只会平白增加首字延迟和失败面。
3. **跨 Agent 写入的幂等与状态锁**：当多个并行 Subagent 共享同一个外部环境或工作目录（如 Managed Agents 共享容器文件系统）时，即使对话上下文彼此隔离，磁盘文件或业务单据依然存在并发写覆盖。高危写操作除了加人工确认门控，还应像我们在前面单 Agent 系列中那样配合 `workspaceId`、幂等键与乐观锁修订号。
4. **提示注入的纵深防御**：`inputFilter` 和只传结构化摘要能大幅压缩注入攻击面，但只要上游提炼出的自由文本字段（如 `summary`）仍会进入下游系统提示词，文字层面的指令诱导就依然存在。因此强类型枚举参数校验、最小工具白名单与写操作人工门控三者缺一不可。

## 离线验证与独立构建结果

为确保四道守卫逻辑、边界拦截与构建产物一致性，我在离线环境下执行了 TypeScript 严格类型检查（`./node_modules/.bin/tsc --noEmit`）、12 项 Node 内置单元测试（`node build.mjs --test`）及生产构建（`node build.mjs`）：

- **四道守卫与 6 组剧本判定**：验证 4 条官方文档快照均含有效 HTTPS 链接；剧本 1 通过并节省 13,950 tokens；剧本 2 检出 `triage` 环路与 `MISSING_HANDOFF_INPUT_FILTER`；剧本 3 精准阻断超过 5 层嵌套与 25 子线程；剧本 4 拦截 `CONFUSED_DEPUTY_ESCALATION`、`WRITE_TOOL_MISSING_HITL` 与 `UNVALIDATED_HANDOFF_PAYLOAD`；剧本 5 检出 ADK 粘滞与历史泄漏预警；剧本 6 拦截零预算参数。
- **一键收敛与 Token 计算**：验证 `buildRecommendedFix` 可使全部 6 组剧本的阻断与预警归零；`estimateContextBudget` 与 `buildSanitizedConfigPreview` 准确反映隔离状态与三家配置差异。
- **乐观锁草稿与独立重现**：验证草稿状态机拦截阻断态 `400`、跨工作区 `403` 与过期修订号 `409` 并完成 `rev 1 -> rev 2`；5 项接入就绪度自检计数准确；将 `source.zip` 解压到全新临时目录执行 `npm ci --offline --ignore-scripts` 与构建，重建出的 `app.js` 与草稿目录产物 SHA-256 逐字节一致。
