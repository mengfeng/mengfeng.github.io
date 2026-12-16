把多步工具调用、长文档研判或夜间批量审阅放进长程 Agent 时，同步请求最常碰到的问题不是模型能力不够，而是 HTTP 连接动辄挂起几分钟甚至更久——网关超时、客户端断线重连丢进度，或者在非高峰业务上白白按实时优先级付全价。到了 2026 年，OpenAI 在 Responses API 中把 **Background Mode**、`2h` / `8h` **折扣完成窗口（Completion Windows）** 与 **Standard Webhooks** 串成了一套标准的异步长程链路；Anthropic 与 Google Gemini 也分别提供面向异步批处理的 **Message Batches API** 与 **Batch API**。[OpenAI Background Mode 指南](https://platform.openai.com/docs/guides/background) · [OpenAI Webhooks 指南](https://platform.openai.com/docs/guides/webhooks)

但真正把异步调度接进前端运营后台或 Node 网关时，往往一上手就会撞上几类隐蔽故障：在 `2h` / `8h` 折扣窗口里习惯性开启 `stream: true` 或保留 `service_tier: "ultrafast"`，直接吃回一个 `400`；为了合规设置了 `store: false` 或严格零数据保留（ZDR），却不知道 Background Mode 依然会加密临时落盘；Webhook 回调接入了 `express.json()` 中间件，结果原始字节被重序列化后 HMAC-SHA256 验签全线报错；或者收到 `response.completed` 回调后没有校验 5 分钟重放窗口，也没有用 `webhook-id` 对 72 小时重试做幂等去重。

本文围绕虚构工作区 `ASYNC-BG-616` 与任务 `JOB-804`，拆解 Responses API Background Mode、折扣完成窗口、ZDR 临时存储边界以及 Standard Webhooks 验签与回拉链路，并与 Anthropic Message Batches、Gemini Batch API 做工程对照。[Anthropic Message Batches 指南](https://platform.claude.com/docs/en/build-with-claude/batch-processing) · [Google Gemini Batch API 文档](https://ai.google.dev/gemini-api/docs/batch) 文中示例使用 Vue 3 + TypeScript 与纯 TypeScript 离线 HMAC-SHA256 验签引擎，所有请求载荷、演示签名密钥 `whsec_` 与价格基准均在本地内存运行，不发送真实模型请求，也不读取或提交真实凭据；确认采纳草稿仅更新内存中的修订号。

[打开 Vue 交互示例](/examples/background-mode-completion-windows-webhooks-guard/) · [下载完整源码](/examples/background-mode-completion-windows-webhooks-guard/source.zip)

![手绘小机器人坐在阳光照耀的木桌前，把长程任务卷轴分入带黄铜沙漏与发条计时器的木格，并用黄铜放大镜核对橙色蜡封信件与上锁档案铁盒。](/images/background-mode-completion-windows-webhooks-guard/cover.webp)

*图 1　长程异步 Agent 调度隐喻：黄铜沙漏与发条计时器对应 `soonest` / `2h` / `8h` 完成窗口，上锁档案铁盒代表严格 ZDR 与临时加密存储边界，而用放大镜核对的蜡封橙色信封则象征 Standard Webhooks 的原始字节验签与幂等收件守卫。*

## Background Mode 窗口机制与跨厂商异步对照

OpenAI Responses API 的异步能力并不是“把普通请求改成不等待”，而是围绕 `background: true` 与 `background_options` 区分了实时与延迟调度通道。只要传入 `background: true`，服务端就会返回任务响应 ID（例如 `resp_...`），任务经由 `queued`、`in_progress` 进入 `completed`、`failed`、`incomplete` 或 `cancelled` 等终态，应用层也可随时调用 `POST /v1/responses/{response_id}/cancel` 发起尽力取消。

| 平台与异步模式 | 接口入口与关键字段 | 成本折扣与周转目标 | 工程接入约束 |
| --- | --- | --- | --- |
| OpenAI `soonest`（默认） | `POST /v1/responses`，`background: true` | 按标准价计费（0% 折扣），即时排队 | 唯一支持 `stream: true` 的窗口，断线可用 `starting_after` 续传 |
| OpenAI `2h` / `8h` 折扣窗口 | `background_options.completion_window: "2h" \| "8h"` | `2h` 省 **30%**，`8h` 省 **40%** | 须 `background: true`、`stream: false`、Standard tier（`default`/`auto`），适用 GPT-6.3 Astra / GPT-6.2 / GPT-6.1 Terra / GPT-6 Luna 等模型 |
| Anthropic Message Batches | `POST /v1/messages/batches` | 标准 Token 费率 **50% 折扣**，≤ 24 小时 | 面向批量消息数组，通过 `GET /v1/messages/batches/{id}` 轮询状态与结果，[Batches API 参考](https://platform.claude.com/docs/en/api/messages-batches) |
| Google Gemini Batch API | Inline（<20MB）或 JSONL 文件批量提交 | 标准价格 **50% 折扣**，目标 24 小时 | 独立于实时交互配额，适合大规模离线推理、评测与数据标注 |

这里有两个容易在代码审查时漏掉的细节。**第一是 `continuation_id`**：如果你的长程 Agent 是多轮推进（比如先收集证据、暂停等待再继续下一轮推理），可以在 `background_options` 里传入一个稳定的不透明标识符 `continuation_id`，把同一条工作流的多次后台请求归成一组，以便调度器维持队列连续性与调度优先级。**第二是 ZDR 与 `store: false` 的临时存储例外**：按照 OpenAI 官方文档，即便你在请求里显式写了 `store: false`，或者组织启用了零数据保留（Zero Data Retention），**Background Mode 依然会在执行与结果待取回期间把数据加密临时落盘**。因此，凡是合规红线明确要求“任何情况下都不允许临时存储响应体”的严格 ZDR 场景，绝不能开启 `background: true`。

## 从发包预检到 Webhook 验签回拉的四道守卫

把异步任务放进后台之后，最稳妥的工程链路不是客户端死循环轮询 `GET /v1/responses/{id}`，而是让项目配置接收 Standard Webhooks 回调。按官方规范，OpenAI 发出的每个回调请求都会带上三个标准请求头——`webhook-id`、`webhook-timestamp`（Unix 秒级时间戳）和 `webhook-signature`（`v1,<Base64>`），请求体则只携带轻量事件元数据（如 `type: "response.completed"` 与 `data.id: "resp_..."`），不包含完整生成文本。整个发包与回调过程需要串起四道守卫：

```text
异步调度配置与 Webhook 回调
  ▼ [1] 请求与窗口契约校验：
  ├─ completion_window ∈ {2h, 8h} 且 stream=true 或 service_tier∉{default,auto} ─▶ 阻断（400）
  └─ 多轮异步缺 continuation_id 或 8h 窗口高频轮询 ─▶ 提醒补充参数 / 改用 Webhook
  ▼ [2] ZDR 与数据保留边界：
  ├─ strictZdrPolicy=true 且 background=true ─▶ 阻断（Background 存在加密临时落盘）
  └─ store=false 且非严格 ZDR ─▶ 显式提示异步执行期间存在短时加密暂存
  ▼ [3] Standard Webhooks 原始字节验签与重放守卫：
  ├─ 计算 signed = "${webhook-id}.${webhook-timestamp}.${rawBody}"（禁止先经 JSON 重序列化）
  ├─ 用 whsec_ Base64 解码密钥校验 v1,<hmac_sha256_b64> ─▶ 失败返回 401
  └─ |now - timestamp| > 300s 拒收；production 环境禁止将 tolerance 放宽超 300s
  ▼ [4] 幂等去重与按 ID 回拉：
  ├─ OpenAI 对失败回调最长重试 72h：命中已处理 webhook-id ─▶ 返回 200 并跳过重复回拉
  └─ 终态事件先入队再快返 200，由后台 Worker 调 GET /v1/responses/{data.id} 取回结果
```

在服务端实现时，最常见的线上踩坑集中在第三步：**Web 框架的全局 `express.json()` 中间件**。签名原文把“未经任何解析和空白重排的原始 HTTP Body 字节”直接拼进 `${webhook-id}.${webhook-timestamp}.${rawBody}`；只要中间件先 `JSON.parse` 再在验签前 `JSON.stringify`，哪怕只是缩进或换行少了一个空格，算出来的 HMAC-SHA256 就会和请求头里的 `v1,...` 完全对不上。此外，本地开发为了重放几小时前抓包存下来的测试回调，可以临时调大 SDK `unwrap()` 的 `tolerance`（例如 86400 秒），但**上线配置必须把容差锁死在 300 秒（5 分钟）以内**，否则攻击者截获一条合法回调就能无限期重放。

## 最小可运行实现

示例把纯 TypeScript 实现的 FIPS 180-4 SHA-256、RFC 2104 HMAC-SHA256、请求窗口规则引擎、费用估算器与本地乐观锁工作区放在 `demo/src/core.ts`，Vue 3 交互工作台放在 `demo/src/app.ts`。这样不需要把 Node `crypto` 打进浏览器包，前端页和 Node 测试跑的是完全同一套验签函数。下面展示 Webhook 验签核心与原始字节比对逻辑：

```ts
export function signStandardWebhook(
  secret: string,
  webhookId: string,
  timestampSec: number,
  rawBody: string,
): string | null {
  const key = decodeWebhookSecret(secret)
  if (!key || key.length === 0) return null
  const signedContent = `${webhookId}.${timestampSec}.${rawBody}`
  const mac = hmacSha256Bytes(key, utf8Bytes(signedContent))
  return `v1,${bytesToBase64(mac)}`
}
```

而在 `evaluateWebhookSecurity` 中，一旦配置切换到 `express.json_reserialized`，守卫会真实把格式化后的事件 JSON 用 `JSON.stringify(JSON.parse(originalPayload))` 压缩成单行字符串，再与原始签名做恒定时间比对（`constantTimeEqual`），直观复现“Payload 字段一个没少，却因为丢失原格式而导致 401 验签失败”的现场。

与此同时，本地策略工作区 `ASYNC-BG-616` 通过 `stageAsyncPolicyDraft` 与 `confirmAsyncPolicyDraft` 严格卡住草稿写入条件：只要请求契约、严格 ZDR 边界或 Webhook 验签仍处于阻断态，就不允许生成策略草稿；只有全部修复并通过预检后，才能生成带 `baseRevision` 的 `BG-DRAFT-<rev>-<seq>`，并在确认时同步校对 `workspaceId` 与 `expectedRevision`，拦截过期修订号提交（`409`）。

## 失败处理与真实环境边界

离线工作台用规则引擎与纯 TS HMAC 演算覆盖了发包与回调接入前的高频坑，但把异步链路接入真实线上集群时，仍需补齐运行期防线：

| 异常与风险场景 | 演示工作台处理方式 | 真实生产接入必须补齐的防线 |
| --- | --- | --- |
| `2h`/`8h` 混用 `stream` 或非标 `service_tier` | 发包前直接拦截并生成修复后的载荷预览 | 在统一 Responses 客户端封装层加类型与运行时断言，禁止非法组合透传 |
| 严格 ZDR 工作区误开 `background: true` | 拦截 `strict_zdr_prohibits_background_temp_storage` | 按租户合规标签路由到同步通道，或在法务审批白名单内豁免 |
| `express.json()` 破坏原始字节导致验签失败 | 真实重序列化对比并报 `401` 阻断 | Webhook 路由独立挂载 `express.raw({ type: 'application/json' })`，验签后再解析 |
| 重放攻击与本地测试容差误带入生产 | 超 `300s` 或生产 `tolerance > 300` 直接阻断 | `tolerance` 只读受控常量（300s），通过环境变量强制区分 dev/prod |
| 72 小时重试重复投递与非 `completed` 终态 | 命中 `processedWebhookIds` 返回 200 并跳过回拉 | 使用 Redis/数据库唯一约束持久化 `webhook-id` 与任务状态机，仅按 `event.data.id` 回拉 |

## 验证成功与失败路径

打开 Vue 交互工作台后，可以依次切换顶部 6 组预设剧本核验放行与拦截行为：

1. **折扣窗口与 Webhook 验签放行（剧本 1）**：使用 `gpt-6.3-astra`、`background: true`、`completion_window: "2h"`、`stream: false`、`service_tier: "default"` 与 `continuation_id: "cont_audit_804"`，配合 `express.raw` 原始字节在 15 秒偏差内完成 HMAC-SHA256 验签，工作台放行并给出 `-30%` 费用测算及 `GET /v1/responses/resp_804_ok` 回拉指引。
2. **参数互斥、严格 ZDR 与中间件破坏（剧本 2、3、4）**：分别演示 `2h` 窗口开启 `stream: true` + `ultrafast` 触发 `400`、严格 ZDR 开启 `background` 触发合规阻断，以及 `express.json()` 重序列化导致期望签名与接收签名不一致而返回 `401`。
3. **重放拦截、幂等去重与草稿乐观锁（剧本 5、6 与修复流）**：剧本 5 拦截超过 5 分钟的重放回调及生产放宽容差；剧本 6 展示 `wh_..._801` 重复到达时的幂等跳过与 `response.cancelled` 处理；对任意阻断剧本点击「一键应用推荐修复」，再依次点击「生成本地策略草稿」「确认采纳草稿（rev + 1）」与「模拟过期修订号提交」，可观察修订从 `rev 1` 升至 `rev 2` 并拦截 `409` 冲突。

在 `demo/` 目录下运行以下离线命令可完成依赖安装、TypeScript 类型检查、12 项单元测试与构建（需要 Node.js 20+）：

```sh
npm ci --offline --ignore-scripts
./node_modules/.bin/tsc --noEmit
node build.mjs --test
node build.mjs
```

## 还可以怎么扩展

当你的服务已经把单次后台请求与 Webhook 验签跑稳之后，还可以顺着两条方向继续完善：**第一，按任务 SLA 自动在 `soonest`、`2h`、`8h` 与 Batch API 之间分流**——前台交互或需要断线续传的流式展示保留 `soonest`，而夜间文档汇总、批量合规审查或异步评测自动降档到 `8h`（省 40%）或 Anthropic / Gemini Batch API（省 50%）；**第二，给长时间处于 `queued`/`in_progress` 的后台任务加上超时兜底与可取消开关**——当业务方主动撤回工单时，由工作台调用 `POST /v1/responses/{response_id}/cancel` 并将本地状态标记为“已请求取消（等待终态回调）”，避免无效消耗算力与重复触发下游动作。
