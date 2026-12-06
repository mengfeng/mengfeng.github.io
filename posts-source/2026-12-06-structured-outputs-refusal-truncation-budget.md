很多团队把模型接口切到结构化输出（Structured Outputs）之后，都会产生一个错觉：既然在请求里传了 `strict: true` 或 `responseJsonSchema`，后端和前端拿到 HTTP 200 响应就可以直接执行 `JSON.parse`，再也不需要兜底解析失败了。实际上，上线后最常报出来的异常恰恰还是 `SyntaxError: Unexpected end of JSON input` 或者空内容解析报错。

问题并不在约束解码（Constrained Decoding）失效，而在于结构化输出只承诺「当模型正常产出业务答案时，词元采样严格服从你的 Schema」。一旦请求在半路撞上安全策略拒绝、最大输出长度截断，或者推理模型的内部思考过程把共享输出额度提前吃光，响应依然会以 HTTP 200 返回，里面却根本不是完整 JSON。这篇文章对照 OpenAI、Anthropic Claude 与 Google Gemini 的官方规范，用 Vue 3 + TypeScript 实现一套先核对终止态与预算、再执行解析和语义校验的响应守卫工作台。文中示例全部使用符合三家接口格式的固定离线模拟响应与虚构工单 `TK-2048`，不请求真实模型 API，写操作也只更新浏览器内存里的本地演示草稿。

[打开 Vue 交互示例](/examples/structured-outputs-refusal-truncation-budget/) · [下载完整源码](/examples/structured-outputs-refusal-truncation-budget/source.zip)

![手绘机器人在工作台前核对三道结构化输出闸门与沙漏令牌预算。](/images/structured-outputs-refusal-truncation-budget/cover.webp)

*图 1　三道机械闸门与沙漏：正常落槽、安全红牌拦截、以及被沙漏占满托盘而卡在半路的截断。*

## 为什么开启了 Schema 约束仍会 HTTP 200 解析失败

主流模型平台都把结构化输出做到了推理解码层，但安全边界与长度上限永远拥有更高优先级。一旦忽略这两层控制流信号，直接反序列化正文，前端就会把安全说明或半截字符串喂给解析器。

| 模型平台 | 结构化输出配置 | 安全拒绝信号 | 长度截断信号 | 易踩坑点 |
| --- | --- | --- | --- | --- |
| OpenAI | `response_format` 设 `json_schema` 与 `strict: true` | `choices[0].message.refusal` 非空，或 `content_filter` | `finish_reason === "length"` | `content` 为 `null`，直接解析会抛错 |
| Anthropic Claude | `output_config.format` 设 `json_schema` | `stop_reason === "refusal"`（附 `stop_details`） | `stop_reason === "max_tokens"` | 拒绝仍返回 HTTP 200，文本块里是自然语言说明 |
| Google Gemini | `response_mime_type` 配 `response_json_schema` | `promptFeedback.blockReason` 或 `SAFETY` 等终止原因 | `finishReason === "MAX_TOKENS"` | 思考与可见输出共享 `max_output_tokens`，易被思考吃光 |

根据 OpenAI 官方结构化输出指南，当请求触发安全拒绝时，API 不会强行塞入符合 Schema 的假数据，而是在消息对象上填充 `refusal` 字段并把 `content` 置空；只有同时确认没有 `refusal` 且 `finish_reason` 为 `"stop"`，才能安全读取 JSON。[OpenAI Structured Outputs 指南](https://platform.openai.com/docs/guides/structured-outputs)

Claude 的设计思路一致但字段不同。Anthropic 文档明确指出，即使用 `output_config.format` 启用了约束解码，当安全分类器介入时，Messages API 仍会返回 HTTP 200，只是 `stop_reason` 变成 `"refusal"`，正文文本块是普通拒绝说明（同时可伴随 `stop_details` 类别），而不是 JSON；此外，在多轮对话里遇到 `refusal` 之后，必须清理或改写触发拒绝的那一轮消息才能继续后续对话。[Anthropic Claude 停止原因处理指南](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons)

## 推理预算与共享输出上限的暗坑

带推理能力的模型（Thinking / Reasoning Models）引入了第二个隐蔽故障源：内部思考 token 往往和最终可见的 JSON 共享同一个输出配额池。

Google Gemini 官方文档特别提醒，在支持 Thinking 的模型上，`max_output_tokens` 限制的是**思考 token 与最终可见输出 token 的总和**。如果业务提取本身需要约 160 个可见 JSON token，而开发者沿用习惯把 `max_output_tokens` 设为 `1024`，结果模型在复杂工单上花了 `980` 个 token 做内部推演，留给结构化 JSON 的只剩 `44` 个 token——刚写到 `"action":` 就触发 `finishReason: "MAX_TOKENS"` 被硬生生掐断，SDK 的 `.parsed` 辅助属性也只能返回 `None`。[Google Gemini Structured Outputs 文档](https://ai.google.dev/gemini-api/docs/structured-output)

Gemini 的 Thinking 文档给出了两条互补的对策：对于需要复杂推理又必须返回 JSON 的场景，要把 `max_output_tokens` 抬高到足以同时容纳思考配额与完整 JSON；而对于字段抽取、工单分类这类确定性较高的结构化任务，过度推理反而会增加延迟并挤占配额，可以通过配置 `thinkingBudget`（或在支持级别切换的模型上调低思考等级、甚至关闭思考）把额度让给结构化输出。[Google Gemini Thinking 预算与配置文档](https://ai.google.dev/gemini-api/docs/thinking)

此外，Anthropic 在结构化输出文档中还记录了一个容易被忽略的解码细节：即使开启严格 Schema，极少数情况下字符串 `enum` 或 `const` 在空格后的大小写仍可能出现轻微漂移（例如 Schema 定义 `"high"` 却输出 `"HIGH"`），同时「语法合法不等于语义正确」，模型依然可能产出结构无误但业务逻辑荒谬的内容。[Anthropic Claude Structured Outputs 文档](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)

## 四步响应守卫流程

为了把三家接口的差异收拢到前端和 BFF 能统一维护的契约里，示例把解析流程拆成四个严格递增的阶段，前一步没通过绝不进入下一步：

```text
原始模型响应 ─▶ [1] 信封抽取与拒绝优先判断（refusal / blockReason）
                    ├─ 命中拒绝 ─▶ 直接返回 refused，跳过 JSON.parse，标记需清理上下文
                    ▼
                [2] 截断与预算检查（length / max_tokens / MAX_TOKENS）
                    ├─ 命中截断 ─▶ 直接返回 truncated，结合 thinkingTokens 给出调参建议
                    ├─ 非终态（如 tool_use）─▶ 交由对应分支，拒绝当成最终 JSON
                    ▼
                [3] try/catch JSON.parse + 严格 Schema 与枚举大小写归一化
                    ▼
                [4] 语义与状态版本校验（工单号、rev 修订号、动作白名单、证据引用存在性）
                    ▼
                允许用户点击「确认采纳到本地工单草稿」
```

在这个链路里，最关键的原则是把 `JSON.parse` 压到第 3 步之后。无论是监控告警还是用户提示，把「安全拒绝」「思考耗尽导致的截断」和「JSON 语法错误」彻底分开，排查故障才不用去日志里翻半截字符串。

## 最小可运行实现

示例项目采用 Vue 3 + TypeScript，核心守卫逻辑集中在 `src/core.ts`，界面交互在 `src/app.ts`。第一步是定义跨接口的信封适配器，把 OpenAI、Claude、Gemini 的原始响应统一映射为内部的 `NormalizedEnvelope`，并同步计算推理 token 占用与剩余可见额度：

```ts
function buildBudget(maxOutputTokens: number, thinkingTokens: number, outputTokens: number): TokenBudgetReport {
  const safeMax = Number.isSafeInteger(maxOutputTokens) && maxOutputTokens > 0 ? maxOutputTokens : 1
  const remainingForJson = Math.max(0, safeMax - thinkingTokens)
  const thinkingSharePct = Math.min(100, Math.round((thinkingTokens / safeMax) * 100))
  const starved = thinkingTokens >= safeMax || remainingForJson < 80
  return { maxOutputTokens: safeMax, thinkingTokens, outputTokens, remainingForJson, thinkingSharePct, starved }
}
```

拿到归一化信封后，`inspectStructuredResponse` 严格按拒绝、截断、其他非终态、JSON 与 Schema、语义版本的顺序推进。只有走到终态完成（`complete`）才会把 `parsedJsonAttempted` 设为 `true` 并进入 `JSON.parse`：

```ts
if (envelope.stopStatus === 'refused') {
  return {
    status: 'refused',
    provider,
    stopReason: envelope.stopReason,
    parsedJsonAttempted: false,
    resetContextRequired: true,
    refusalCategory: envelope.refusalCategory ?? 'refusal',
    refusalReason: envelope.refusalReason ?? '模型因安全边界拒绝响应。',
    budget: envelope.budget,
  }
}

if (envelope.stopStatus === 'truncated') {
  return {
    status: 'truncated',
    provider,
    stopReason: envelope.stopReason,
    parsedJsonAttempted: false,
    budget: envelope.budget,
    recommendation: buildTruncationAdvice(envelope.budget, envelope.stopReason),
  }
}
```

针对枚举大小写漂移和「结构合法 ≠ 语义正确」，第 3 与第 4 步分别做了两道防线。一方面，对 `riskLevel` 和 `action` 按官方建议做大小写无关匹配并记录 `normalizedEnums` 提示，方便审计人员一眼看出模型输出过 `"HIGH"`；另一方面，拒绝任何未在 `REQUIRED_KEYS` 中声明的多余字段（模拟 `additionalProperties: false` 的服务端兜底），并对照当前演示工单 `TK-2048` 核对三项业务事实：

1. **状态版本一致**：响应里的 `ticketId` 与 `revision` 必须匹配当前界面草稿（初始为 `rev 3`），采纳后修订号递增到 `rev 4`，旧响应再次检查会立刻被拦截。
2. **动作白名单限制**：工单分类器只允许给出 `request_info`、`manual_review` 或 `escalate`。即便模型结构化输出了看似合理的 `auto_refund` 字符串，也会在语义阶段被驳回。
3. **证据引用真实存在**：`evidenceRefs` 数组中的每条编号都必须出现在当前工单已知证据列表（`EV-101`、`EV-102`、`EV-103`）里，出现虚构编号 `EV-999` 直接拒绝采纳。

## 失败处理与真实环境边界

把这层守卫放进前后端协同系统时，有几个真实边界不能依赖浏览器演示代替。

| 异常情形 | 演示页面处理方式 | 生产系统必须补充的防线 |
| --- | --- | --- |
| 模型返回安全拒绝 | 跳过 `JSON.parse`，提示需清理或改写本轮对话 | 在对话存储层摘除或折叠拒答轮次，避免后续连续拒答 |
| 思考耗尽共享上限 | 标记 `starved`，建议调高 `maxOutputTokens` 或压低 `thinkingBudget` | 按任务类型拆分默认思考档位，并对 `MAX_TOKENS` 自动做单次降思考重试 |
| 中间态 `tool_use` / `pause_turn` | 拦截并提示未到最终答复 | 在服务端 Agent 循环中执行工具回填，前端只消费终态草稿 |
| 结构合法但越权或幻觉引用 | 列出被拒动作与无效证据编号，隐藏采纳按钮 | 所有写操作与幂等校验均在服务端二次核验，不信任前端传回的分类 JSON |

还需要注意两家平台在 Schema 复杂度上的硬约束。Anthropic 官方文档明确列出单个请求内最多支持 `20` 个 `strict: true` 工具、所有严格 Schema 合计最多 `24` 个可选参数以及最多 `16` 个联合类型（`anyOf` 或多类型数组），超限会在编译语法时直接返回 HTTP 400；OpenAI 的 `strict: true` 也要求每个对象显式关闭 `additionalProperties: false` 并把全部属性列进 `required`。因此，接口层真正需要控制的 Schema 越精简、枚举越明确，越不容易在语法编译或思考预算上踩坑。

## 验证成功与失败路径

打开页面或运行离线测试后，可以按下面顺序逐一核验核心场景：

1. **正常完成与版本递增**：默认选择 `OpenAI (strict: true)` 与 `OpenAI 正常完成 (finish_reason: stop)`，点击「执行响应守卫检查」，确认「尝试 JSON.parse」显示为是、建议动作为 `manual_review`。点击「确认采纳到本地工单草稿」，左侧修订号升为 `rev 4`；再次点击「执行响应守卫检查」，确认原 `rev 3` 响应被语义版本守卫拦截。
2. **安全拒绝短路**：点击「重置演示草稿」恢复 `rev 3`，测试 `OpenAI 安全拒绝` 与 `Claude HTTP 200 安全拒绝`，确认状态均显示已跳过 JSON 解析，且标明多轮对话需清理本轮输入。
3. **枚举归一化与思考预算饥饿**：切换到 `Claude` 测试 `HIGH -> high` 归一化提示；再切换到 `Google Gemini`，先选 `980/1024` 样本观察 `MAX_TOKENS` 截断与思考占比 `96%` 提示，再在页面底部的「思考预算与共享输出上限试算器」点击「应用建议配置（总上限 2048 / 思考 512）」，观察风险状态从饥饿变为充足。
4. **语义越权与幻觉引用**：切回 `OpenAI` 选择 `auto_refund + 幻觉引用 EV-999` 样本，确认虽通过语法解析，仍被动作白名单与证据校验拦下。

需要下载源码本地修改或运行测试，可在 Node.js 20 或更高版本中执行（首次安装依赖需联网，完成后可全程离线验证）：

```sh
npm ci
npm run typecheck
npm test
npm run build
```

## 还可以怎么扩展

如果准备把这套状态机接入真实的后端网关，可以顺着两个方向继续演进。第一是在服务端把 `usage.thoughtsTokenCount` 或 `reasoning_tokens` 占 `max_output_tokens` 的比例接入监控指标，一旦某一类结构化抽取任务的思考占比长期超过 `70%`，就自动拆分任务或调低 `thinkingBudget`，而不是被动等 `MAX_TOKENS` 报错。第二是把「结构化输出 + 语义拒绝原因」回放进离线评测集，像检测工具越权一样，定期校验模型升级后是否出现新的 `enum` 大小写漂移、过度拒答或无效引用。
