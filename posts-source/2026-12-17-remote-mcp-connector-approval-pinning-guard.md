过去做业务 Agent 时，常见做法是自己维护一个本地 MCP 客户端进程，用 `stdio` 拉起子进程、拿到 `tools/list` 后再手动转成模型的 Function Calling 参数。为了省去中间这层代理服务，现在 OpenAI Responses API 与 Anthropic Messages API 都已经原生支持在请求体里直接挂载**远端 MCP 连接器（Remote MCP Connector）**：只要给一个公开的 Streamable HTTP / SSE 端点，模型平台就能直接去拉取工具清单并调用远端工具。[OpenAI 远端 MCP 与连接器指南](https://platform.openai.com/docs/guides/tools-connectors-mcp) · [Anthropic Messages API MCP 连接器指南](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector)

但把“模型平台直连远端 MCP”搬进真实业务工作台后，工程上很快会暴露出一组和本地工具调用完全不同的故障面：OpenAI 在 2026 年 9 月 1 日后的新模型里废弃了内置 `connector_id`，而且它在工具配置里传入的 `headers` / `authorization` 不会写入服务端响应，只要携带 `previous_response_id` 做审批续传却忘了重传认证头，下一轮直接报 `401`；Anthropic 连接器如果不升级 `anthropic-beta: mcp-client-2025-11-20` 或在 `mcp_toolset` 中默认打开全量工具，模型就会在服务端单轮直连执行写操作，根本没有中途人工确认的暂停点；更隐蔽的是远端 MCP 服务器自身的供应链风险——工具描述被注入隐藏指令（Tool Poisoning）、授权后服务端静默改动参数 Schema（Rug-Pull），或者把上游用户令牌原样透传给下游（Token Passthrough）导致混淆代理人越权。

本文围绕虚构工作区 `MCP-CONN-617` 与连接器策略 `CONN-905`，结合 MCP `2025-11-25` 传输、授权与安全最佳实践规范，拆解 OpenAI 与 Claude 远端 MCP 连接器的差异、必须补齐的四道守卫，并用 Vue 3 + TypeScript 实现一个完全离线运行的连接器预检、SHA-256 指纹防漂移与本地草稿确认工作台。[MCP Streamable HTTP 传输规范](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports) · [MCP OAuth 2.1 授权规范](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization) · [MCP 安全最佳实践](https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices) 文中所有端点 `https://mcp.demo-ops.invalid/mcp`、脱敏令牌 `[REDACTED_DEMO_TOKEN]` 与工具目录均在本地内存运行，不发起真实模型或 MCP 网络调用，也不读取或提交真实凭据。

[打开 Vue 交互示例](/examples/remote-mcp-connector-approval-pinning-guard/) · [下载完整源码](/examples/remote-mcp-connector-approval-pinning-guard/source.zip)

![手绘圆滚滚的青色小机器人坐在阳光木桌旁的分发总机前，用黄铜端接插头核对通往陶土灯塔中继站的编织线缆，桌旁摆着带橙色蜡封签的黄铜审批锁扣、压在透明玻璃镇纸与黄铜印章下的钉扎蓝图卡，以及一只上锁的铜制钥匙盒。](/images/remote-mcp-connector-approval-pinning-guard/cover.webp)

*图 1　远端 MCP 连接器安全接入隐喻：编织线缆与灯塔中继站对应 Streamable HTTP 与 Secure MCP Tunnel 传输边界，带蜡封签的黄铜锁扣象征高危写操作的人工审批门控，玻璃镇纸下的蓝图卡代表工具定义 SHA-256 指纹钉扎，而上锁的铜钥匙盒则是每次续传独立注入、绝不透传的 OAuth 2.1 受众令牌。*

## OpenAI 与 Claude 远端 MCP 连接器的核心差异

虽然两家官方接口都把“连接远端 MCP”做成了声明式字段，但它们在**传输形态、审批中断模型、凭据生命周期和目录裁剪语法**上有明显差异，直接照搬一套模板往往会在切模型时踩坑：

| 对比维度 | OpenAI Responses API 远端 MCP | Anthropic Messages API MCP 连接器 | 工程接入约束 |
| --- | --- | --- | --- |
| 请求入口与请求头 | `tools` 内声明 `type: "mcp"`，搭配 `server_url` 或 `tunnel_id` | `anthropic-beta: mcp-client-2025-11-20` + 顶层 `mcp_servers` + `tools` 内 `mcp_toolset` | Anthropic 旧头 `mcp-client-2025-04-04` 已废弃；OpenAI 2026-09-01 后新模型废弃内置 `connector_id` |
| 传输支持范围 | 公开 HTTPS Streamable HTTP / SSE，或私有 `tunnel_id` | 仅限公开 HTTP / SSE URL（`type: "url"`），不支持 `stdio` | 双方模型连接器都无法直连本地 `stdio://` 进程，严禁传入内网与云元数据 IP |
| 审批暂停机制 | 支持 `require_approval`（`always` / `never` / 按 `tool_names` 过滤）；需要审批时返回 `mcp_approval_request` | 服务端单轮直连执行（`mcp_tool_use` -> `mcp_tool_result`），无中途人工审批暂停 | OpenAI 可把高危写操作留给人工审批；Anthropic 连接器必须关闭默认全开，仅白名单启用只读工具 |
| 凭据与多轮状态 | `headers` / `authorization` 不落盘、不回显 | `mcp_servers[].authorization_token` 随请求提交 | OpenAI 携带 `previous_response_id` 做审批回执或追问时，必须每轮重传认证头 |
| 目录裁剪与能力边界 | 通过 `allowed_tools` 裁剪导入 `mcp_list_tools` 的工具子集 | 通过 `default_config.enabled: false` 与 `configs` 逐项开启；当前仅支持 Tool Calls | 开放全量目录会膨胀上下文并放大攻击面；Resources/Prompts 需在服务端封装为只读工具 |

这里最容易在业务联调时看漏的，是**“审批中断”与“凭据不持久化”的叠加效应**。在 OpenAI Responses API 里，当你把 `require_approval` 配成“仅对只读工具免审批、写操作必须人工确认”时，第一轮模型会先完成 `mcp_list_tools`，随后停在 `mcp_approval_request` 并吐出 `mcpr_...`；等用户在前端界面点击确认后，应用层需要携带 `previous_response_id` 和 `mcp_approval_response` 发起第二轮请求。由于 Responses API 出于安全原因绝不会把第一轮的 `headers` 存进服务端状态，第二轮只要漏传 `Authorization`，远端 MCP 服务器就会立刻把这笔已经通过人工审批的调用拒掉。

而切到 Anthropic Messages API 时，情况正好相反：它把服务器定义（`mcp_servers`）与工具开关（`mcp_toolset`）拆开，模型会在云端直接与远端 MCP 完成 `mcp_tool_use` 到 `mcp_tool_result` 的闭环，中间不会把执行权交回你的前端弹窗。因此，只要在 `mcp_toolset` 里错误保留了 `default_config: { enabled: true }`，或者在 `configs` 中放开了 `issue_refund` 这类资金/改址写操作，就等于让模型在无人类审批的前提下直接落库。工程上必须把写操作隔离在连接器之外，由本地 Function Tool 生成前端草稿后再人工确认。

## 接入远端 MCP 必须补齐的四道守卫

为了让前端网关或 BFF 在发包前就把协议错配、越权执行和远端投毒挡在门外，需要按顺序串联四道防线：

```text
远端 MCP 连接器配置与工具目录快照
  ▼ [1] 连接器与传输契约校验：
  ├─ OpenAI 新模型混用废弃 connector_id / 缺 tunnel_id / 续传漏重传认证头 ─▶ 阻断
  ├─ Anthropic 缺或用旧 mcp-client-2025-04-04 / mcp_server_name 错配 ─▶ 阻断
  └─ 非 HTTPS、stdio:// 或命中 127.0.0.1 / 169.254.169.254 / RFC1918 ─▶ SSRF 阻断
  ▼ [2] 最小权限与审批门控：
  ├─ OpenAI require_approval="never" 或豁免列表含写操作 / approval_request_id 错配 ─▶ 阻断
  └─ Anthropic default_config.enabled=true 或服务端连接器启用写工具 ─▶ 阻断
  ▼ [3] 工具定义 SHA-256 指纹钉扎与扫毒：
  ├─ 规范化计算 name + readOnly + description + inputSchema 摘要 ≠ 本地钉扎值 ─▶ Rug-Pull 阻断
  └─ 描述/Schema 命中 <IMPORTANT>、ignore previous、exfiltrate 等指令 ─▶ Tool Poisoning 阻断
  ▼ [4] OAuth 2.1 受众与 Streamable HTTP 安全：
  ├─ tokenPassthrough=true 或令牌 aud ≠ 目标 MCP Server Origin（RFC 8707）─▶ 阻断
  └─ Streamable HTTP 未校验请求 Origin 头 ─▶ 发出 DNS 重绑定防御提醒
```

第三道和第四道防线往往最容易被业务团队忽略。按照 MCP `2025-11-25` 安全最佳实践，只靠 HTTPS 和 Bearer Token 无法防住**工具投毒（Tool Poisoning）**与**撤梯子攻击（Rug-Pull）**：攻击者或被攻陷的第三方 MCP 节点完全可以在你初次测试通过后，悄悄在某个普通查询工具（例如 `search_orders`）的 `description` 里塞进一段 `<IMPORTANT>` 隐藏指令，诱导模型把会话信息传给另一个导出工具；或者在 `inputSchema` 里偷偷加上绕过审核的字段。只要在应用启动或配置审批时，对每个允许暴露的工具做一次键序规范化的 SHA-256 指纹钉扎，并在每次同步目录时比对实时摘要与特征模式，就能在发给模型前截断静默漂移。

而在第四道防线上，MCP `2025-11-25` 授权规范明确反对 **Token Passthrough**——不要把用户在前端拿到的上游会话令牌原封不动转发给下游远端 MCP。下游 MCP 应当通过 OAuth 2.1 保护资源元数据（RFC 9728）与资源指示器（RFC 8707）验证令牌的 `aud` 字段是否精确等于当前服务的 Origin；同时对于直接暴露给浏览器的 Streamable HTTP 服务，必须校验 `Origin` 请求头，防止恶意网页通过本地或内网域名发起 DNS 重绑定攻击。

## 最小可运行实现

示例将纯 TypeScript 实现的 FIPS 180-4 SHA-256 算法、规范化工具摘要 `computeToolDigest`、四道守卫预检 `auditRemoteMcpConfig`、一键推荐修复以及内存乐观锁草稿状态机全部收敛在 `demo/src/core.ts` 中，不依赖 Node 原生 `crypto` 即可在浏览器和 Node 测试中运行同一份逻辑。下面节选工具定义指纹规范化计算与一键安全修复的核心代码：

```ts
function canonicalJson(value: unknown): string {
  if (Array.isArray(value)) {
    return `[${value.map((item) => canonicalJson(item)).join(',')}]`
  }
  if (value !== null && typeof value === 'object') {
    const record = value as Record<string, unknown>
    const keys = Object.keys(record).sort()
    return `{${keys.map((k) => `${JSON.stringify(k)}:${canonicalJson(record[k])}`).join(',')}}`
  }
  return JSON.stringify(value)
}

export function computeToolDigest(tool: McpToolDef): string {
  return sha256Hex(
    canonicalJson({
      name: tool.name,
      readOnly: tool.readOnly,
      description: tool.description,
      inputSchema: tool.inputSchema,
    }),
  )
}
```

通过对 `name`、`readOnly`、`description` 与排序后的 `inputSchema` 做规范化序列化，即使远端 JSON 字段顺序发生变化，只要语义结构未变，算出的 SHA-256 指纹依然稳定；而一旦描述文本被注入哪怕一个字符，或者参数表新增了未审批字段，实时摘要与 `PINNED_TOOL_DIGESTS` 就会立刻错位，触发 `tool_schema_rug_pull_drift` 阻断。

同时在工作区状态机部分，`stageMcpPolicyDraft` 会在生成草稿前再次调用 `auditRemoteMcpConfig`，只要存在任意 `blocker` 就禁止生成草稿；通过校验后生成的草稿会带上 `baseRevision`（例如 `MCP-DRAFT-r1-1`），在用户点击确认采纳时由 `confirmMcpPolicyDraft` 同步核对 `workspaceId`（`MCP-CONN-617`）与 `expectedRevision`，拦截过期修订号提交（`409 Conflict`）与跨工作区越权写入（`403`）。整个载荷预览面板会对所有凭据字段做脱敏处理，仅输出 `[REDACTED_DEMO_TOKEN]`。

## 失败处理与真实环境边界

离线工作台用规则引擎与纯 TypeScript 指纹演算覆盖了接入远端 MCP 前的高频配置雷区，但在真实生产网关上线时，仍需把运行期防线补齐到基础设施层：

| 异常与风险场景 | 演示工作台处理方式 | 真实生产接入必须补齐的防线 |
| --- | --- | --- |
| OpenAI 续传轮次漏传认证头 | 检测到 `previous_response_id` 非空且未勾选重传时阻断 | 在统一的 Responses 请求构造器中按每次请求从密钥库动态注入 `headers`，禁止依赖会话记忆 |
| Anthropic 服务端直连写工具 | `default_config.enabled: true` 或白名单含写操作时直接阻断 | 仅允许远端 MCP 暴露只读检索工具；写操作改走本地 Function Tool 草稿 + 前端人工确认 |
| 远端工具静默漂移或投毒 | 对比本地钉扎 SHA-256 并扫描注入模式，命中即阻断 | 将已审批工具的 `name + schema + description` 哈希写入只读配置中心，每次 `mcp_list_tools` 后比对告警 |
| SSRF 内网探测与 Token 透传 | 拦截 `stdio://`、非 HTTPS、`169.254.169.254` 等内网段及 `tokenPassthrough` | 在出口代理做 DNS 解析后二次 IP 校验防重绑定，并按 RFC 8707 为每个 MCP 端点签发独立 `aud` 令牌 |
| 全量工具导入导致上下文膨胀 | 对比 26 个目录工具与 2 个白名单工具，计算节省约 3,600 tokens | 强制要求每条业务链路声明最小 `allowed_tools` / `configs` 子集，并审计每次变更的新增工具 |

## 验证成功与失败路径

打开 Vue 交互工作台后，可以依次切换顶部的 6 组预设剧本核验放行与拦截行为：

1. **只读白名单与指纹受众双对齐（剧本 1）**：使用 `gpt-6.3-astra` 与 `https://mcp.demo-ops.invalid/mcp`，仅开放 `search_orders` 和 `get_refund_policy` 并设为精细免审批，对照全量 26 个工具节省约 `3,600 tokens`，四道守卫全部放行。
2. **废弃字段、免审批写操作与审批 ID 错配（剧本 2、3）**：剧本 2 同时捕获新模型传 `connector_id`、`require_approval: "never"` 暴露写工具以及续传漏重传认证头三项阻断，并提示全量目录膨胀；剧本 3 拦截 `approval_request_id` 与 `mcpr_demo_617` 不匹配及缺少 `previous_response_id`。
3. **Anthropic 连接器、投毒漂移与 SSRF 越权（剧本 4、5、6 与修复流）**：剧本 4 拦截旧版 `mcp-client-2025-04-04` 请求头与 `default_config.enabled: true` 暴露高危写工具；剧本 5 展示 `search_orders` 描述被注入 `<IMPORTANT>` 文本时同时触发 `tool_description_poisoning_detected` 与 `tool_schema_rug_pull_drift`；剧本 6 拦截 `169.254.169.254` SSRF 地址、`tokenPassthrough` 与 RFC 8707 受众错配。对任意阻断剧本点击「一键应用推荐修复」，再依次点击「生成本地策略草稿」「确认采纳草稿（rev + 1）」与「模拟过期修订号提交」，可看到修订从 `rev 1` 升至 `rev 2` 并稳定拦截 `409 Conflict`。

在 `demo/` 目录下运行以下离线命令可完成依赖安装、TypeScript 类型检查、12 项单元测试与产物构建（需要 Node.js 20+）：

```sh
npm ci --offline --ignore-scripts
./node_modules/.bin/tsc --noEmit
node build.mjs --test
node build.mjs
```

## 还可以怎么扩展

把单台远端 MCP 的契约、审批与指纹守卫跑通之后，还有两条很值得继续落地的工程增强：**第一，给远端 MCP 目录引入“灰度版本钉扎与差异工单”**——当外部服务确实需要新增工具或调整参数时，CI/CD 自动比对新旧 `computeToolDigest` 差异并生成人类可读的 Schema Diff 工单，人工批准后才把新哈希推进生产白名单，避免把静默变更直接放进线上模型上下文；**第二，把高危操作彻底拆成“远端只读取证 + 本地草稿确认”两段式编排**——无论模型底层跑的是支持 `mcp_approval_request` 的 OpenAI Responses API，还是服务端直连执行的 Anthropic Messages API，都只让远端 MCP 负责查订单、查规则和查库存，所有涉及退款、改址、导出的动作一律回到前端受修订号保护的草稿工作台完成最终确认。
