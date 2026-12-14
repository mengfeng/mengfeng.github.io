做长程编码或客服排查 Agent 时，团队很快都会撞上同一个拐点：哪怕模型已经支持百万级上下文窗口，对话跑到几十轮工具调用之后，输入成本和尾延迟还是会一路往上飙，逼近门槛时还得压缩历史。过去常见的做法是自己在前端或网关里拼一句“请总结上面的对话”，再把旧消息删掉。但一旦进入多轮推理、严格 Zero Data Retention（ZDR）或者带思考块（Thinking Block）的会话，这种客户端土法总结很容易把模型的内部推理状态和关键格式约束一起抹掉。

截至 2026 年末，OpenAI 和 Anthropic 都已经把上下文压缩收进了官方 API 原生能力：OpenAI 在 Responses API 中提供基于 `context_management` 的自动服务端压缩以及独立的 `/responses/compact` 端点，Anthropic 则在 `2026-10-21` API 版本体系中彻底移除了旧 SDK 的客户端 `compactionControl`，全面转向 Messages API 下的服务端 `compact_20260112`。[OpenAI Compaction 指南](https://platform.openai.com/docs/guides/compaction) · [Anthropic API 版本控制文档](https://platform.claude.com/docs/en/api/versioning)

然而把“客户端总结”换成“服务端 Compaction”，并不意味着只要加一个参数就能高枕无忧。ZDR 模式误连 `previous_response_id`、无状态数组回放丢掉紧随压缩项后的 `configuration_update`、Claude `2026-10-21` 仍传 `temperature` 或把 `trigger.value` 设成低于 50,000，都会在发包或下一轮续写时直接触发 400 或静默配置回退。本文结合两家官方最新文档，拆解服务端 Compaction 的契约边界与状态链回放规则，并用 Vue 3 + TypeScript 实现一个离线压缩策略预检与上下文链裁剪工作台。文中虚构工作区 `COMPACT-614` 与会话 `SESSION-904` 全部基于本地规则引擎演练，不连接真实 API 或读取任何密钥，确认动作仅更新浏览器内存修订。

[打开 Vue 交互示例](/examples/server-side-context-compaction-guard/) · [下载完整源码](/examples/server-side-context-compaction-guard/source.zip)

![手绘小机器人坐在阳光照耀的木桌前，把一叠卷曲纸卷送进黄铜压片机，压出一枚发光的密封胶囊，胶囊上系着醒目的橙色书签带，桌旁竹篮里整齐收着旧纸卷，杯边放着一只小铜铃。](/images/server-side-context-compaction-guard/cover.webp)

*图 1　服务端 Compaction 的工作图景：把冗长纸卷压进受保护的加密胶囊，同时确保系在胶囊上的橙色设置书签带不会在裁剪旧纸卷时一并丢失，需要人工介入时还可以用旁边的铜铃暂停接续。*

## OpenAI 与 Claude 服务端 Compaction 的核心契约

同样叫“服务端压缩”，OpenAI 与 Anthropic 的协议设计其实走了两条截然不同的路线：OpenAI 返回的是一份**不透明的加密状态项**（opaque encrypted compaction item），目的是把模型内部推理链和隐式状态原封不动带到下一轮；Anthropic 返回的则是一个**结构化的压缩摘要块**，并且允许通过 `pause_after_compaction` 在压缩完成瞬间交还控制权，让应用层自己决定还要把哪些近邻轮次重新插回去。[OpenAI Responses API 参考](https://platform.openai.com/docs/api-reference/responses) · [Anthropic Compaction 官方文档](https://platform.claude.com/docs/en/build-with-claude/compaction)

| 对比维度 | OpenAI Responses API | Anthropic Messages API（`2026-10-21`） |
| --- | --- | --- |
| 自动触发配置 | `context_management: [{ type: "compaction", compact_threshold }]` | `context_management.edits: [{ type: "compact_20260112", trigger }]` |
| 显式/手动触发 | 独立端点 `POST /responses/compact` | 启用 `pause_after_compaction: true` 暂停接续 |
| 触发门槛下限 | 按渲染 Token 触发正整数阈值，过低会频繁重压 | `trigger.value` 默认 `150,000`，**最小可配 `50,000`** |
| ZDR 与状态延续 | `store: false` 兼容 ZDR，靠加密 `compaction` 项延续 | 伴随 Beta 头 `compact-2026-01-12` 与服务端摘要块延续 |
| 隐性漂移高发点 | 漏留 `configuration_update`、独立端点不继承旧指令 | 自定义 `instructions` **完全替换**而非追加默认模板 |
| 代际迁移 400 陷阱 | `store: false` 下混用 `previous_response_id` | `2026-10-21` 禁用 `temperature`/`top_p`/`top_k` 与旧 `compactionControl` |

在 `2026-10-21` 之前，很多团队习惯用 Anthropic TypeScript 或 Ruby SDK 自带的客户端 `compactionControl` 在本地拦截并做总结，再配合 `temperature: 0` 试图稳定 JSON 输出。但在 `2026-10-21` 版本规范与对应新版 SDK 中，采样参数 `temperature`、`top_p`、`top_k` 已从 Messages API 彻底移除（传入即报 400），客户端 `compactionControl` 也已下线，如果只升级 SDK 版本而不清扫网关模板，上线瞬间就会大面积报错。

## 从触发预检到状态链回放的四道守卫

不管是 OpenAI 还是 Claude，真正容易出事故的都不止是“第一次压缩能不能发出去”，而是**压缩发生之后，下一轮怎么把状态接上**。我们在网关层把预检拆成四道顺序检查：

```text
长程 Agent 会话配置（OpenAI Responses / Claude Messages 2026-10-21）
  ▼ [1] 代际与鉴权校验：
  ├─ OpenAI store=false（ZDR）禁连 previous_response_id ─▶ 拦截（400）
  └─ Claude 2026-10-21 禁用 temperature/top_p/top_k 与旧 compactionControl ─▶ 拦截（400）
  ▼ [2] 门槛与 Beta 声明校验：
  ├─ OpenAI compact_threshold > 0 且 <= 1M；过小（< 1,000）发出频繁压缩提醒
  └─ Claude trigger.value >= 50,000 且携带 compact-2026-01-12 ─▶ 否则拦截（400）
  ▼ [3] 输出重放与暂停接续检查：
  ├─ OpenAI 必须保留最新 compaction 项及紧随其后的 configuration_update，再裁剪压缩点前旧消息
  └─ Claude 开启 pause_after_compaction 时必须接续 stop_reason="compaction"；独立 /compact 需重传指令
  ▼ [4] 本地策略草稿门控：校验工作区 COMPACT-614 + baseRevision 后更新内存修订
```

这里面有三个非常反直觉的细节，最容易在代码评审时被忽略：

第一，**OpenAI 的 `configuration_update` 延续项**。如果在前面十几轮对话中，你的路由策略中途改过 `reasoning.effort` 或 `text.format`，服务端执行压缩时会在加密 `compaction` 项之后紧接着再吐出一条全新的 `configuration_update` 项，用来把当前生效的参数带进新窗口。如果客户端的“历史裁剪器”只认 `compaction` 项并把其它系统级输出项一刀切掉，下一轮推理档位就会静默退回默认值。与此同时，对于无状态数组回放，如果保留了 `compaction` 项却忘了删掉它之前的原始旧消息，Token 数量和尾延迟依然降不下来。

第二，**OpenAI 独立端点 `/responses/compact` 的指令继承边界**。当你通过 `POST /responses/compact` 并搭配 `previous_response_id` 手动瘦身时，之前响应里挂过的 `system` 或 `developer` 指令并不会自动带进压缩后的上下文，必须在后续调用中显式重新传入，否则模型会丢失角色边界与只读约束。

第三，**Claude `pause_after_compaction` 与 `instructions` 的替换语义**。开启 `pause_after_compaction: true` 后，接口会在生成摘要块后立刻停下并返回 `stop_reason: "compaction"`。这个设计非常实用——你可以在代码里趁机把最近几轮关键代码片段或本地工单状态重新拼回去再发下一轮；但前提是你的 Agent 主循环必须显式识别 `"compaction"` 这个停止原因，否则就会把它当成正常结束直接退出。另外，传给 `compact_20260112` 的 `instructions` **会完全覆盖而不是追加**官方默认摘要提示词。如果你只写了一句“保留报错码”，任务原始目标、文件路径和约束条件在压缩后会全部消失。

## 最小可运行实现

演示源码将两家厂商的规格矩阵、契约预检、重放裁剪模拟与修订号状态机收拢在 `demo/src/core.ts`，Vue 3 交互面板放在 `demo/src/app.ts`。核心函数 `validateCompactionRequest` 会区分“发包即 400 的硬错误（`error_400`）”与“接口能通但会丢设定或降效的风险（`warn_risk`）”，同时用 `buildRecommendedFix` 生成可直接应用的合规补丁：

```ts
if (!input.store && input.usePreviousResponseId) {
  pushDiag(
    diagnostics,
    'openai_zdr_previous_response_conflict',
    'error_400',
    'ZDR 模式（store: false）禁止使用 previous_response_id 串联',
    '当 store=false 时服务端不持久化会话历史，后续轮次必须携带完整输入数组与加密 compaction 项进行无状态回放。',
  )
}
if (input.hasPriorConfigUpdates && !input.keepConfigurationUpdate) {
  pushDiag(
    diagnostics,
    'openai_config_update_dropped',
    'warn_risk',
    '回放时丢弃了 configuration_update，推理与格式设定将静默回退',
    '存在历史配置更新时，OpenAI 会在 compaction 项后紧跟一条新的 configuration_update 延续 reasoning.effort 与 text.format；若裁剪误删该项，设定会失效。',
  )
}
```

而在需要调整线上网关策略时，工作台并没有采用“点击即生效”的危险做法，而是走了一套本地乐观锁草稿流：`stageCompactionDraft` 在 `verdict === 'blocked_400'` 时直接拒绝生成草稿；只有通过预检后才会生成带 `baseRevision` 的 `COMPACT-DRAFT-<rev>-<seq>`，人工核对无误后再调用 `confirmCompactionDraft` 同时校对 `workspaceId`（`COMPACT-614`）、`draftId` 与 `baseRevision`，任何过期修订号提交都会被拦截为 `409` 冲突。

## 失败处理与真实环境边界

离线规则引擎只能替我们在发包前挡住已知的契约错误和裁剪缺陷，不能代替真实长会话里的语义召回评测。把这套守卫放进真实业务后端时，还需要补齐对应的生产防线：

| 异常与风险场景 | 演示工作台处理方式 | 真实生产接入必须补齐的防线 |
| --- | --- | --- |
| ZDR 与 `previous_response_id` 混用 | 拦截 400 并一键切换无状态数组回放 | 在请求客户端封装层面禁止 `store: false` 与 `previous_response_id` 共存 |
| 丢失 `configuration_update` | 发出静默回退提醒并演示保留项计数 | 编写回放构建器单测，锁定“最新 `compaction` 项及其之后所有非冗余项” |
| 独立 `/responses/compact` 丢指令 | 提醒重传 `instructions` 并生成补丁预览 | 把系统提示词版本 ID 纳入统一构造器，压缩后强制重新注入 |
| Claude `2026-10-21` 旧参数残留 | 拦截 `temperature` 与 `compactionControl` 400 | CI 中对 `anthropic-version` 与 SDK 大版本升级跑契约回归测试 |
| `trigger.value` 低于 `50,000` | 拦截 400 并回正至 `150,000` 默认门槛 | 为不同模型配置受控下限常量，避免测试环境把小数值带入生产 |
| `pause_after_compaction` 中断循环 | 检测 `handlesCompactionStopReason` 开关并提醒 | 在编排状态机里处理 `stop_reason === "compaction"`，记录压缩次数防死循环 |

## 验证成功与失败路径

打开 Vue 交互工作台后，可以通过顶部的 6 组预设剧本逐一验证成功放行与失败拦截逻辑：

1. **OpenAI ZDR 无状态回放与 Claude 暂停接续放行（剧本 1、4）**：在 `store: false`、`compact_threshold: 80,000` 下模拟 42 条历史压缩裁剪为 6 条回放项（含 `compaction` 与 `configuration_update`）；切到 Claude `2026-10-21` 时，120K 门槛与完整摘要模板配合 `stop_reason: "compaction"` 接续同样直接放行。
2. **OpenAI ZDR 冲突与独立压缩遗漏指令（剧本 2、3）**：`store: false` 搭配 `previous_response_id` 会立刻被判为 `blocked_400`，同时指出丢弃 `configuration_update` 和未裁剪压缩点前 38 条旧消息的风险；切到 `/responses/compact` 未补传指令时则给出风险提醒。
3. **Claude 2026-10-21 迁移三连 400 与碎片化 `instructions`（剧本 5、6）**：同时携带 `temperature`、旧 SDK `compactionControl` 且把 `trigger.value` 设成 `24,000`，预检会准确报出三项 400 阻断与鉴权头提醒；点击「一键应用推荐修复」后，再点「生成本地配置草稿」与「确认采纳草稿」，可以验证工作区 `COMPACT-614` 从 `rev 1` 升级为 `rev 2`，最后点击「模拟过期修订号提交」验证版本锁拦截。

在 `demo/` 目录下运行以下离线命令可完成依赖安装、TypeScript 类型检查、12 项单元测试与构建（需要 Node.js 20+）：

```sh
npm ci --offline --ignore-scripts
./node_modules/.bin/tsc --noEmit
node build.mjs --test
node build.mjs
```

## 还可以怎么扩展

如果你的团队已经在线上跑通了长程 Agent，接下来最值得落地的两项工程配套是：**第一，给压缩后摘要建立“关键信息不丢失”回归集**——在每次调整 Claude `instructions` 或 OpenAI `compact_threshold` 时，用固定长对话快照回放检查原始任务目标、权限边界和未完成测试是否还在；**第二，把压缩次数纳入总预算熔断器**——不管是 OpenAI 的加密 `compaction` 项还是 Claude 的 `stop_reason: "compaction"`，如果单个任务连续触发三到四轮压缩仍未收敛，就应该暂停自动推进并转交人工接管，而不是在死循环里无限烧掉上下文预算。
