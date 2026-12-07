接入长上下文和 Agent 工具循环后，团队常把操作手册、工具 Schema 与历史对话一起发给模型，希望借助 Prompt Caching 降低延迟和费用。但查看响应统计时，缓存命中数却常常为 `0`，或者只命中一小段就中断。

主流模型的 Prompt Caching 依赖**精确前缀匹配**，而非语义相似。只要前端滑入一个动态时间戳、工具数组顺序漂移，或静态前缀不足最小令牌门槛，整段缓存就会失配或被跳过。本文对照 OpenAI、Anthropic Claude 与 Google Gemini 官方规范，用 Vue 3 + TypeScript 实现离线前缀诊断与局部重排工作台。示例均使用预设令牌估算与离线模拟载荷，不请求真实 API，采纳重排仅更新浏览器内存中的本地演示草稿。

[打开 Vue 交互示例](/examples/prompt-caching-prefix-stability/) · [下载完整源码](/examples/prompt-caching-prefix-stability/source.zip)

![手绘机器人在工作台前核对两条印章轨道：上方木块对齐命中，下方被滑入前端的黄铜怀表顶歪导致印章落空。](/images/prompt-caching-prefix-stability/cover.webp)

*图 1　两条带刻度的木质印章轨道：静态木块对齐时能准确落印，前端滑入变化元素就会把整条轨道顶偏。*

## 为什么长上下文仍然 0% 缓存命中

跨厂商缓存的共性规则是从偏移 `0` 开始逐位比对，遇到首个分叉即停止，再校验公共前缀是否达到最小门槛。但三家在层序、门槛、步进与观测字段上差异显著：

| 平台 | 触发方式 | 层序与结构 | 最小门槛 | 粒度与 TTL | 观测字段 |
| --- | --- | --- | --- | --- | --- |
| OpenAI | 自动，可配 `prompt_cache_key` | 系统、工具、消息与媒体精确前缀 | `1,024` tokens | 达标后按 `128` 步进对齐 | `usage.prompt_tokens_details.cached_tokens` |
| Claude | 自动或 `cache_control` | 严格按 `tools -> system -> messages` | 常见 `512`–`2,048` | 最多 `4` 断点；`5m` 或 `1h` TTL | `cache_read_input_tokens` |
| Gemini | 隐式默认或显式创建 | 静态内容须前置 | Gemini 3/4 常见 `4,096` | 隐式无存储费；显式按时长计费 | `usage_metadata.cachedContentTokenCount` |

OpenAI 文档指出，前缀达到 `1,024` tokens 后才触发缓存并按 `128` tokens 步进命中；高并发下传入 `prompt_cache_key` 可辅助路由到同一缓存副本。[OpenAI Prompt Caching 指南](https://platform.openai.com/docs/guides/prompt-caching)

Claude 按 `tools -> system -> messages` 顺序求值，单请求最多 `4` 个 `ephemeral` 断点；若断点前内容不足最小门槛会静默跳过（写入为 `0`），默认 `5` 分钟 TTL 每次命中免费续期，也可选 `1` 小时扩展 TTL。[Anthropic Claude Prompt Caching 文档](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

Gemini 区分隐式与显式缓存：Gemini 2.5+ 默认开启隐式缓存且不收存储费（Gemini 4 主要依赖隐式模式）；显式缓存可指定 TTL 并获得确定折扣，但 Gemini 3/4 若不足 `4,096` tokens 会在创建时直接报错 `INVALID_ARGUMENT`。[Google Gemini Context Caching 文档](https://ai.google.dev/gemini-api/docs/caching)

## 四类最容易破坏前缀稳定性的工程陷阱

1. **系统开头拼入时间戳或 Trace ID**：偏移 `0` 处直接分叉，后面几千 token 的静态规范全盘失效。
2. **工具数组顺序漂移**：动态从对象或权限集合生成 `tools` 顺序，在 Claude（`tools` 排最前）下会触发全量失配。
3. **动态 RAG 插在静态手册前**：每轮变化的检索片段会阻断后方固定知识库的匹配。
4. **中途改写早期对话**：滑动窗口删改第 1 轮历史时，第 2 轮及之后的缓存前缀全部失效。

## 前缀诊断与静态前置重排流程

在请求发往模型前，诊断状态机按四步收拢配置报错、门槛跳过与前缀漂移：

```text
分段列表与厂商配置 ─▶ [1] 硬配置检查（Claude 断点 > 4 / Gemini 显式 < 4096）
                          ├─ 不合规 ─▶ 返回 config_error
                          ▼
                      [2] 按厂商层序重排（Claude: tools->system->messages）
                          ▼
                      [3] 逐段对比基准，定位 firstDivergence 偏移
                          ▼
                      [4] 应用门槛与 OpenAI 128 步进 ─▶ 输出诊断结论
                          ▼
                      可选：生成静态前置重排草稿 ─▶ 校验 workspaceId 与 rev 更新本地状态
```

## 最小可运行实现

示例基于 Vue 3 + TypeScript，核心诊断在 `src/core.ts`，界面交互在 `src/app.ts`。`diagnosePrefixCache` 先拦截超限配置，再按厂商层序定位首个分叉点，最后应用门槛与 `128` 步进：

```ts
if (profile.maxBreakpoints !== null && breakpointCount > profile.maxBreakpoints) {
  return {
    status: 'config_error',
    provider: params.provider,
    breakpointCount,
    errorDetail: `显式设置了 ${breakpointCount} 个 cache_control 断点，超过 Claude 单请求最多 ${profile.maxBreakpoints} 个断点限制。`,
    ...
  }
}

let cachedTokens = 0
if (matchedRawTokens >= profile.minTokens) {
  cachedTokens = profile.stepTokens > 1
    ? profile.minTokens + Math.floor((matchedRawTokens - profile.minTokens) / profile.stepTokens) * profile.stepTokens
    : matchedRawTokens
}
```

检测到漂移或断点超限后，`proposeStaticFirstLayout` 将所有 `isStatic` 分段按层序前置、同层按 `sortKey` 稳定排序、动态内容置尾并将断点收敛至最多 `4` 个。`applyLayoutProposal` 校验工作区 `WS-409` 与 `baseRevision` 后仅更新本地内存草稿并递增 `revision`，拦截过期提案重复写入。

## 失败处理与真实环境边界

| 异常情形 | 演示工作台处理 | 生产网关必须补充的防线 |
| --- | --- | --- |
| 不足最小门槛 | 标记 `below_threshold`（显式 Gemini 报 `config_error`） | 短前缀走隐式或合并模板，避免显式建缓存失败 |
| 动态变量进前缀 | 高亮首个分叉点，支持局部重排 | 模板编译阶段禁止变量写入静态首段 |
| 工具顺序抖动 | 按 `sortKey` 稳定排序 | 对 `tools` 数组及 Schema 字段做确定性排序 |
| 断点超限或并发抖动 | 拦截并收敛断点；检查 `prompt_cache_key` | 网关自动合并静态块，按租户或场景生成稳定路由键 |

此外，切勿把单用户私有数据或凭据放进跨租户共享的静态缓存块中，避免逻辑隔离疏漏引发越权风险。

## 验证成功与失败路径

1. **三家基线命中**：默认 `OpenAI` 与「1. 静态前置 + 动态置尾」下，`4,608` tokens 完整命中（`36 × 128`），切至 `Claude` 与 `Gemini` 均命中 `4,608` tokens。
2. **开头时间戳与局部重排**：切到「2. 系统提示词开头注入时间戳」，偏移 `0` 分叉且命中归零；点击「生成并采纳静态前置重排草稿（仅本地）」，`rev 1` 升至 `rev 2` 并恢复全量命中。
3. **跨厂商差异与试算器**：在「3. 工具定义顺序漂移」对比 `Claude`（`0` 命中）与 `OpenAI`（部分命中 `1,536`）；在「5. 前缀不足最小门槛」切换 `Gemini` 隐式与显式（报 `400`）；在「6. Claude 显式断点超过 4 个上限」采纳收敛至 `4` 个；最后在底部试算器点击「填入 4,608 / 320 / 2（三家达标）」。

本地离线验证命令（Node.js 20+）：

```sh
npm ci
npm run typecheck
npm test
npm run build
```

## 还可以怎么扩展

接入真实网关时，可做两项延伸：一是在响应解析后监控 `cached_tokens`、`cache_read_input_tokens` 与 `cachedContentTokenCount`，若命中率骤降立刻对比分段指纹定位漂移；二是把「静态前置 + 工具稳定排序」纳入 CI 单测，在上线前拦截会破坏缓存前缀的模板改动。
