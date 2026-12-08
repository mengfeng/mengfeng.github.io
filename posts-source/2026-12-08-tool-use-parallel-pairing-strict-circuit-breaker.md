接入多工具循环后，模型往往在同一轮响应里吐出多个工具调用。开发中最常遇到的故障不是答偏，而是刚把部分结果塞回上下文，下一轮接口就直接报 `HTTP 400`——提示某个 `tool_call_id` 缺响应、Gemini 缺 `thought_signature`，或模型原地连发十几次相同调用耗尽步数。

并发 Tool Use 的核心原则是：**执行可以失败、超时或被拦截，但协议层的「请求—回填」配对必须保持 1:1 完整，并由 Strict 校验与循环熔断守住边界**。本文对照 OpenAI、Anthropic Claude 与 Google Gemini 官方规范，用 Vue 3 + TypeScript 实现离线并发编排与配对审计工作台。示例均使用虚构工单 `TK-3072`、订单 `ORD-8821` 与确定性模拟载荷，不请求真实模型或支付 API，草稿确认仅更新浏览器内存。

[打开 Vue 交互示例](/examples/tool-use-parallel-pairing-strict-circuit-breaker/) · [下载完整源码](/examples/tool-use-parallel-pairing-strict-circuit-breaker/source.zip)

![手绘机器人在木质工作台前核对三条气动铜管与分拣盒：两个绿蜡标签稳稳卡入槽位，第三个橙色标签落入侧托盘，铜拨杆刹住齿轮。](/images/tool-use-parallel-pairing-strict-circuit-breaker/cover.webp)

*图 1　三条并行调用管道：合规结果按槽位 1:1 配对，异常标签进侧托盘补齐回执，铜杆刹住重复齿轮。*

## 为什么并发工具调用会在下一轮报错 400

很多团队写工具循环时习惯用 `for` 逐个解析：JSON 报错就 `continue`，首个超时就 `break`，或存库时丢掉厂商扩展字段。单工具成功时这没问题，一旦进入并发与部分失败，就会触发三家模型的强约束：

| 平台 | 调用形态与开关 | Strict 约束 | 下一轮回填与 400 雷区 |
| --- | --- | --- | --- |
| OpenAI | `tool_calls[]`；`parallel_tool_calls` | `strict: true`（全必填、禁额外键） | 紧随其后须为**每个** `tool_call_id` 补 `role: "tool"`；漏填或插文本即 `400` |
| Claude | `tool_use` 块；`disable_parallel_tool_use` | `strict: true`（复杂工具防语法超限） | 同一 `user` 消息返回全部 `tool_result`；跳过后续也须填 `is_error: true` |
| Gemini | `functionCall`；`FunctionCallingConfig` | `VALIDATED`（Gemini 3+ 强约束必填） | `functionResponse` 数量、`name` 和 `id` 严格对齐；首项须留 `thought_signature` |

OpenAI 文档明确要求，带 `tool_calls` 的 `assistant` 消息后必须紧跟响应每个 `tool_call_id` 的 `tool` 消息，否则直接拒绝请求。[OpenAI 指南](https://platform.openai.com/docs/guides/function-calling)

Claude 文档要求并行 `tool_use` 必须在下一条 `user` 消息中统一返回全部 `tool_result`；因前序失败跳过后续调用时，仍须为被跳过的 ID 回填 `is_error: true`。[Claude 文档](https://platform.claude.com/docs/en/agents-and-tools/tool-use/implement-tool-use)

Gemini 文档规定 `functionResponse` 的数量、`name` 与 `id` 必须严格匹配 `functionCall`；Gemini 3+ 并发还会在首个 `functionCall` 上附带 `thought_signature`，回传历史必须原样保留（仅合成迁移可用官方哨兵 `skip_thought_signature_validator`），否则报 `400` 或空响应。[Gemini 文档](https://ai.google.dev/gemini-api/docs/function-calling)

## 并发调度、Strict 校验与熔断的五道关卡

为兼顾业务安全与协议不断链，编排层拿到模型并发请求后须依次穿过五道关卡：

```text
calls[] ─▶ [1] 预检：ID 唯一性 / Gemini thought_signature / serial_only 策略
             ├─ 异常 ID ──▶ 拦截整批，拒绝发送残缺历史
             ▼
         [2] 熔断与去重：stepIndex > maxSteps 或重复签名达阈值
             ├─ 命中熔断 ─▶ 标记 circuit_open，停止请求模型
             ▼
         [3] 解析与 Strict 校验：JSON 捕获截断 + 白名单 + Schema + 权限门控
             ├─ 畸形/越权 ─▶ 拦截执行，封装结构化 error 载荷
             ▼
         [4] 隔离执行：只读工具并发（单超时不拖垮同批）；草稿挂起待确认
             ▼
         [5] 1:1 严格配对回填：无论执行、拦截或 fail-fast 跳过，全量补齐回执
```

这套流程重点防范四类高发事故：

1. **参数截断或畸形 JSON**：即便开启 `strict: true`，遇到 `max_tokens` 截断仍可能产出半截 JSON。`JSON.parse` 必须受控捕获并转成合法错误回填，不能抛异常导致漏回填。
2. **高危写操作混发**：模型查完订单常顺手吐出 `issue_direct_refund`。注册表必须区分 `readonly`、`confirm_draft` 与 `forbidden_direct_write`，高危写入直接拦截，补偿建议挂起本地草稿等人工确认。
3. **重复参数死循环**：按递归排序键生成 `name:canonicalArgs` 签名，同时做同轮幂等去重与历史计数，达阈值即拉下 `circuit_open` 断路器。
4. **Fail-Fast 跳过漏回填**：首个超时后若跳过后续调用，仍须为被跳过的 ID 补齐错误回执（Claude 标 `is_error: true`）。

## 最小可运行实现

示例基于 Vue 3 + TypeScript，核心在 `src/core.ts`，界面在 `src/app.ts`。下面展示规范化签名与循环熔断逻辑：

```ts
export function canonicalSignature(name: string, args: Record<string, unknown>): string {
  return `${name}:${JSON.stringify(canonicalValue(args))}`
}

if (stepExceeded || priorSame >= repeatThreshold) {
  circuitOpen = true
  records.push({
    id: call.id,
    name: call.name,
    signature: sig,
    outcome: 'circuit_open',
    detail: stepExceeded
      ? `轮次 ${scenario.stepIndex} 超过上限 ${scenario.maxSteps}，触发循环熔断。`
      : `相同参数签名已在历史重复 ${priorSame} 次，达到熔断阈值 ${repeatThreshold}，拒绝继续调用。`,
    payload: {
      ok: false,
      error: 'loop_circuit_breaker_open',
      message: 'Repeated identical tool call blocked by circuit breaker. Summarize known facts or ask user.',
    },
  })
  continue
}
```

遇到 `create_compensation_draft` 时，状态机只挂起绑定 `WS-512`、`TK-3072` 与 `baseRevision` 的本地提案，人工核对后经 `confirmCompensationDraft` 才递增 `revision`；旧修订号或跨工作区提交一律拒绝。最后 `buildFollowupJson` 按三家格式拼装 1:1 配对载荷。

## 失败处理与真实环境边界

| 异常情形 | 演示工作台处理 | 生产网关必须补充的防线 |
| --- | --- | --- |
| 截断或畸形 JSON | 捕获为 `invalid_json_args` 并按 ID 回填 | 联动 `length` 调高上限或精简入参 |
| Strict 违例或未知工具 | 拦截并报字段错误，不拖垮只读 | 启用 `strict: true` / `VALIDATED` |
| 高危写操作混发 | 拦退款；草稿须人工确认并校版本 | 服务端做 RBAC 与资金幂等键 |
| 重复调用死循环 | 规范签名去重并触发 `circuit_open` | 会话级限总步数、耗时与 Token |
| Gemini 缺签名 | 标出 `400` 风险，演示透传或哨兵 | 持久化完整元数据，禁裁剪丢弃 |
| Fail-Fast 跳过 | 默认补齐跳过项；提供漏填对照 | 历史裁剪以完整工具回合为单位 |

## 验证成功与失败路径

工作台可逐一验证以下路径（均为本地模拟响应与固定数据）：

1. **三家并发基线**：样本 1 下切换 OpenAI / Claude / Gemini，均保持 `2 : 2` 配对，Gemini 完整透传 `sig_g3_turn1_parallel_9f2a`。
2. **截断、Strict 与人工门控**：样本 2 捕获半截 JSON 并放行同批第 2 条；样本 3 拦下 `"2"` 类型错与多余键；样本 4 拦下直接退款，点击「确认写入本地补偿草稿（仅内存）」后工作区升至 `rev 2`。
3. **熔断、签名与跳过对照**：样本 5 触发 `circuit_open`；样本 6 切「填充官方哨兵」消除 `400` 风险；样本 7 切「错误对照：跳过失败/被跳过 ID」暴露 `3 : 0` 失衡报警。底部校验器点击「填入 3:3 严格配对合规配置」后三家同步合规。

本地离线验证命令（Node.js 20+）：

```sh
npm ci
npm run typecheck
npm test
npm run build
```

## 还可以怎么扩展

生产网关落地时建议补两道守卫：一是在消息入库前断言「调用 ID 与响应 ID 集合完全相等」，裁剪历史窗口时整组保留工具回合；二是按工具名统计 `schema_violation` 与 `circuit_open` 占比，占比偏高时优先优化工具描述与错误提示，让模型一次纠偏。
