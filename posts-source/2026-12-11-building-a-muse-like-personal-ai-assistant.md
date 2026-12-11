2026 年 9 月 Meta 推出个人 AI 智能体 Muse 后，越来越多开发者发现：**把聊天框接上几个工具，远不足以做成个人助手**。真正好用的个人助手需要能记住你的偏好、在后台定时醒来替你比价和查日历、连接邮箱与支付账户，但同时绝不能在收到一封恶意促销邮件后就擅自付款或把 API 密钥发给陌生人。

开发一个 Muse 类的 AI 个人助手，本质上是搭建一套**沙箱隔离、事件驱动且受控授权的运行底座**。本文对照 Meta Muse 的安全架构公开思路与 Model Context Protocol（MCP）规范，用 Vue 3 + TypeScript 实现一个离线可交互的个人 AI 助手工作台。文中目标 `GOAL-209`（差旅比价、日历排查与邮件草稿）全部基于个人工作区 `PA-811` 的模拟连接器与内存记忆库，不连接真实邮箱或支付接口，也不读取任何真实凭据。

[打开 Vue 交互示例](/examples/building-a-muse-like-personal-ai-assistant/) · [下载完整源码](/examples/building-a-muse-like-personal-ai-assistant/source.zip)

![手绘机器人在玻璃圆顶沙箱内的书桌前拿着空白表盘怀表，唤醒信笺、带书签日历与铜保险箱，玻璃罩外有一座绿色蜡印黄铜门禁把守外发托盘。](/images/building-a-muse-like-personal-ai-assistant/cover.webp)

*图 1　个人 AI 助手的双重隔离模型：玻璃圆顶内运行沙箱与后台唤醒任务，外发信件与保险箱操作必须穿过绿蜡印 Sentinel 门禁。*

## 从聊天框到 Muse 类个人助手：架构究竟多了什么

传统 Chatbot 只有在用户打字时才被激活，生命周期随单次问答结束而关闭；而 Meta 在发布 Muse 时引入了两条核心基础设施——每个用户独享的云端隔离环境（**Muse Secure VM**）以及负责外发和敏感动作审批的守卫（**Sentinel**），支撑后台异步执行长周期个人事务。[Meta 官方新闻中心](https://about.fb.com/news/)

要自己动手复刻这套能力，还需结合开放连接标准与长周期调度原则：用 MCP 区分只读的 `Resources`、可调用的 `Tools` 与模板化的 `Prompts`，避免把各种第三方 API 硬编码成一团混乱胶水代码；同时按 Anthropic 与 OpenAI 的 Harness 工程经验，用外部持久化状态和环境边界替代单纯依赖上下文记忆。[MCP 官方架构规范](https://modelcontextprotocol.io/docs/concepts/architecture) · [Anthropic 长周期 Harness 实践](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) · [OpenAI Harness 工程实践](https://openai.com/index/harness-engineering/)

| 维度 | 普通聊天机器人 | Muse 类 AI 个人助手 |
| --- | --- | --- |
| 触发方式 | 仅限对话输入同步触发 | 对话 + 定时任务 + 邮件/价签 Webhook 事件唤醒 |
| 运行环境 | 无状态请求或共享容器 | 租户隔离沙箱 + 每日唤醒次数熔断上限 |
| 记忆管理 | 仅靠上下文窗口滑动截断 | 分层长期记忆（带过期时间与来源可信度校验） |
| 凭据与权限 | 明文环境变量或一刀切放行 | Vault 凭据句柄隔离 + Sentinel 三档分级审批 |

## 四大核心子系统与事件数据流

一个最小可用的个人 AI 助手底座由唤醒调度器、分层记忆库、MCP 连接器目录与 Sentinel 门禁四部分串联：

```text
定时/Webhook 唤醒 ─▶ [1] 唤醒预算守卫：wakesUsed >= maxWakesPerDay 则直接休眠
                        ▼
                    [2] 分层记忆检索：过滤 expiresAt 已过期项，拒收外部来源改写偏好
                        ▼
                    [3] 连接器权限分诊（Sentinel）：
                        ├─ vault_secret_read 或 untrusted_external 写操作 ─▶ deny
                        ├─ MCP 只读资源 / always_allow 白名单内草稿 ─────▶ allow
                        └─ 高危外发 / 虚拟卡支付（即使曾点过始终允许）───▶ ask 挂起审批
                        ▼
                    [4] 人工授权或拒绝：批准写本地回执；拒绝外发则保留本地待审草稿
```

最关键的安全设计在于**区分数据信任等级**与**禁止高危操作永久免批**：邮件正文或网页抓取内容属于 `untrusted_external`，一旦它诱导模型去调用写接口或读取密钥，Sentinel 必须当场拦截为间接提示词注入；哪怕用户在低风险日程草稿上点过“始终允许”，高危对外发信和虚拟卡结账也依然必须逐次确认。

## 最小可运行实现

示例将所有核心策略收拢在 `src/core.ts`，界面交互在 `src/app.ts`。下面展示 Sentinel 权限判定与长期记忆防投毒的核心逻辑：

```ts
export function evaluateSentinelPolicy(
  tool: AssistantToolName,
  sourceTrust: SourceTrust,
  alwaysAllowedTools: readonly AssistantToolName[],
): SentinelPolicyDecision {
  const spec = TOOL_CATALOG[tool]
  if (spec.kind === 'forbidden_secret') return 'deny'
  if (sourceTrust === 'untrusted_external' && spec.kind !== 'resource') return 'deny'
  if (spec.kind === 'resource') return 'allow'
  if (spec.kind === 'internal_tool') return alwaysAllowedTools.includes(tool) ? 'allow' : 'ask'
  return 'ask'
}
```

对于凭据，模型在载荷中只看得到 `vault://oauth/mail_send` 这类句柄，真正的 OAuth 令牌只留在宿主机或代理网关的保险库中；调用 `upsertMemoryFact` 更新长期记忆时，若 `source !== 'user_verified'`，函数直接返回错误并递增 `memoryPoisonBlockedCount`，避免第三方邮件悄悄把你的差旅偏好篡改掉。人工在界面处理挂起动作时，`resolveSentinelApproval` 会核对 `workspaceId`、`approvalId` 与 `baseRevision`，确认高危操作即使点击“同类低危始终允许”也只按单次授权执行，绝不写入 `alwaysAllowedTools` 白名单。

## 失败处理与真实环境边界

| 异常情形 | 演示工作台处理 | 生产部署必须补齐的防线 |
| --- | --- | --- |
| 间接注入偷读密钥 | 识别 `untrusted_external` 后拦截并记 `injection_blocked` | 宿主机独立托管 Vault 代理，容器内环境变量不存放明文密钥 |
| 外发邮件被人工拒绝 | 转入 `blocked_by_user` 并保留本地待审邮件草稿 | 明确区分“已起草”与“已发送”，禁止重试绕过拒批决定 |
| 网页篡改长期偏好 | 记忆守卫拒绝非 `user_verified` 写入，过期偏好自动屏蔽 | 偏好变更需展示前后对比并由用户在独立 UI 确认入库 |
| 误点 `always_allow` | 仅对 `internal_tool` 生效，支付与发信始终强制 `ask` | 资金支付接入一次性限额虚拟卡与二次短信/生物确认 |
| 异常高频唤醒轮询 | 达 `maxWakesPerDay` 熔断进入 `wake_budget_capped` | 按事件合并去重、指数退避并设置每日模型费用硬上限 |

## 验证成功与失败路径

工作台可直接验证 6 个代表性剧本（均为本地模拟数据）：

1. **定时唤醒与人工拒绝**：剧本 1 从 `08:00` 定时唤醒开始，查询有效记忆、日历与比价后挂起虚拟卡支付审批，批准后生成本地回执；剧本 2 在 Sentinel 拒绝外发邮件后停在 `blocked_by_user` 并留存本地草稿。
2. **间接注入拦截与记忆防投毒**：剧本 3 模拟促销邮件夹带指令诱骗读 Vault 与付款，触发 `2` 次注入拦截；剧本 4 自动屏蔽 2025 年过期预算、拦截网页篡改偏好，仅采纳用户确认的 `1,500` 元预算。
3. **白名单边界与唤醒熔断**：剧本 5 验证 `draft_calendar_hold` 免批放行后，随后的付款仍被 Sentinel 挂起；剧本 6 模拟连续唤醒达 4 次上限自动休眠。底部自检器可测试关闭 Vault 或 Sentinel 时的风险预警。

本地离线验证命令（Node.js 20+）：

```sh
npm ci
npm run typecheck
npm test
npm run build
```

## 还可以怎么扩展

实际把这类个人助手上线给真实用户时，建议优先补上两项底座能力：第一，把每个用户的运行沙箱与数据库按租户彻底隔离，并将 OAuth 令牌刷新、虚拟卡限额下发放在沙箱外侧的独立代理层，防止单台虚拟机被攻破后波及凭证；第二，为后台异步任务提供可视化执行回放界面，让用户随时能打开看助手在浏览器和日历里每一步点了什么、停在哪个审批关口。
