很多团队升级新一代大模型时，只改了请求里的 `model` 字段，结果刚一上线，接口就批量返回 HTTP `400 Bad Request`；即便没报错，简单分类请求的延迟也可能突然飙升，或者长对话后半段的 Prompt Caching 命中率归零。

问题的根源在于，OpenAI、Anthropic Claude 与 Google Gemini 都不约而同地完成了思考控制范式的代际切换：从手动写死整数 `budget_tokens` 或 `thinkingBudget`，转向按复杂度动态调度的自适应推理与分级 `effort` 控制。参数名变了、旧字段在新模型上被禁用、推理开启后温度被锁死，再加上思考 token 与可见输出共享同一个上限，任何一项沿用旧习惯都会在网关层直接撞墙。

本文对照三家最新官方思考配置文档，用 Vue 3 + TypeScript 实现一套跨厂商 Effort 路由与前置守卫工作台。文中虚构网关策略 `GW-312` 与工单 `ROUTE-408` 全部运行在离线规则引擎上，不发送真实模型请求，也不读取任何 API 密钥；确认操作仅更新浏览器内存中的本地策略草稿。

[打开 Vue 交互示例](/examples/adaptive-thinking-effort-routing/) · [下载完整源码](/examples/adaptive-thinking-effort-routing/source.zip)

![手绘机器人在工作台前拨动多档棱镜拨杆，左侧卡住方形铜块与齿轮的滑槽冒出火花，右侧立着带铜锁的温度计和共享沙漏。](/images/adaptive-thinking-effort-routing/cover.webp)

*图 1　思考配置升级的三道关卡：旧版固定铜块与新版档位齿轮卡槽冲突、温度计锁定约束，以及思考与输出共用的沙漏上限。*

## 从固定预算切到自适应 Effort：三家接口改了什么

固定整数预算有两个明显短板：对简单字段抽取给 `8000` 预算纯粹浪费延迟；对复杂排障写死固定数字又可能半路掐断思考。因此三家平台陆续转向「声明思考意愿 + 粗粒度 Effort 档位」，但不同代际的参数严格互斥：

| 平台 | 现代推荐配置 | 旧代配置 | 触发 400 的常见冲突 | 其他硬约束 |
| --- | --- | --- | --- | --- |
| OpenAI | `reasoning.effort`（`none`~`xhigh`） | 仅 `low`/`medium`/`high` | 给严格模型传 `none` | 非 `none` 锁 `temperature=1` |
| Claude | `adaptive` + `output_config.effort` | `enabled` + `budget_tokens` | 4.7+ 拒收 `budget_tokens` | 激活时锁温度；共享 `max_tokens` |
| Gemini | `thinkingConfig.thinkingLevel` | `thinkingBudget`（`-1`/`0`） | 混传 `thinkingLevel` 与 `thinkingBudget` | 思考 token 计费；共享上限 |

在 OpenAI Responses API 中，官方建议按任务难度设置 `reasoning.effort`：低延迟检索用 `none` 或 `minimal`，日常工具调用用 `low`/`medium`，多步规划再升到 `high`/`xhigh`。但部分严格推理模型并不支持 `none`，且推理激活后修改 `temperature` 会直接校验报错。[OpenAI Reasoning 模型指南](https://platform.openai.com/docs/guides/reasoning)

Anthropic 在新一代 Claude 中主推 **Adaptive Thinking**（`thinking: { type: "adaptive" }`）：简单问答可自动跳过思考，配合 `output_config.effort`（`low`/`medium`/`high`/`xhigh`/`max`）给出软性引导。文档同时警示：新模型不再接受旧版 `budget_tokens` 并会返回 400；而且在多轮对话中途修改 `effort` 会打破 Prompt Caching 命中，因此同一会话应锁定思考档位。[Anthropic Adaptive Thinking 文档](https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking) · [Anthropic Extended Thinking 文档](https://platform.claude.com/docs/en/build-with-claude/extended-thinking)

Google Gemini 的代际分界同样明确：Gemini 2.5 使用整数 `thinkingBudget`（`0` 关闭、`-1` 动态），Gemini 3 与 4 系列切换为枚举 `thinkingLevel`；官方文档强调在同一请求里混传两者会直接返回 400。若通过 OpenAI 兼容端点调用 Gemini，标准 `reasoning_effort`（`minimal`/`low`/`medium`/`high`）会自动映射，但 `xhigh` 等高阶能力仍需原生字段；思考 token 全额计费且计入 `max_output_tokens` 总上限。[Google Gemini Thinking 文档](https://ai.google.dev/gemini-api/docs/thinking)

## 前置守卫与 Effort 路由流程

既然参数规则在模型代际、温度采样、输出上限和缓存稳定性上存在多重互斥，工程上就应该在网关入口收拢成统一的「任务分级 + 发包前预检（Preflight）」流水线：

```text
任务复杂度（intent_triage / ticket_draft / multi_file_debug / formal_audit）
    ▼ [1] Effort Router：映射标准档位，若会话已锁定则沿用会话档位保缓存
    ▼ [2] 代际与互斥校验（Preflight）：
    ├─ Claude 4.7+ 带 budget_tokens / 4.5 带 adaptive ──────▶ 拦截（400）
    ├─ Gemini 混传 thinkingLevel + thinkingBudget ────────▶ 拦截（400）
    ├─ 不支持 effort="none" 或推理激活时 temperature != 1 ▶ 拦截（400）
    ├─ 手动模式 budget_tokens >= max_tokens 或 < 1024 ────▶ 拦截（400）
    └─ 共享上限低于安全建议 / 会话中途换档 ───────────────▶ 预警 + 补丁
    ▼ [3] 输出归一化载荷，或暂存网关本地草稿（核对 workspaceId + revision 确认）
```

## 最小可运行实现

示例将模型代际表、Effort 对齐、前置预检与修订号草稿状态机集中在 `src/core.ts`，Vue 3 交互在 `src/app.ts`。核心对齐函数 `clampEffortForModel` 会把标准档位安全收敛到目标模型支持的枚举范围：

```ts
export function clampEffortForModel(desired: EffortLevel, model: ModelSpec): {
  effort: EffortLevel
  adjusted: boolean
} {
  if (model.allowedEfforts.includes(desired)) {
    return { effort: desired, adjusted: false }
  }
  const desiredIdx = EFFORT_ORDER.indexOf(desired)
  let best = model.defaultEffort
  let bestDist = Infinity
  for (const candidate of model.allowedEfforts) {
    const dist = Math.abs(EFFORT_ORDER.indexOf(candidate) - desiredIdx)
    if (dist < bestDist) {
      bestDist = dist
      best = candidate
    }
  }
  return { effort: best, adjusted: true }
}
```

拦截到冲突后，`buildRecommendedFix` 会自动生成合法参数补丁：把新代 Claude 切到 `adaptive`、收敛 Gemini 双字段、恢复 `temperature = 1`，并按 `effort` 抬高共享上限。修改网关默认路由时，须先暂存 `DRAFT-<rev>-<seq>`，再由 `confirmPolicyDraft` 核对 `workspaceId`、`draftId` 与 `baseRevision`：

```ts
if (approval.baseRevision !== state.revision || approval.baseRevision !== state.pendingDraft.baseRevision) {
  return {
    ok: false,
    state,
    reason: `修订号冲突（过期草稿）：当前为 rev ${state.revision}，提交基线为 rev ${approval.baseRevision}。`,
  }
}
```

## 失败处理与真实环境边界

| 异常情形 | 演示工作台处理 | 生产网关需补齐的防线 |
| --- | --- | --- |
| 跨代参数混传 | 标红 `blocked_400` 并生成修复补丁 | 在模型注册表绑定强契约，禁止旧字段透传 |
| 推理激活改 `temperature` | 拦截非 `1` 采样温度 | 在模板编译期按模型能力校验参数 |
| 高档位配过小上限 | 发出 `shared_ceiling_starved` 预警 | 监控截断率并设置思考 token 费用熔断 |
| 会话中途升档 `effort` | 检测 `sessionLockedEffort` 变更预警 | 会话首轮锁定配置，仅在新会话调整 |
| 过期草稿覆盖配置 | 校验工作区与 `baseRevision` | 配置变更走 CAS 版本锁与灰度发布 |

演示中各档位的安全上限建议值（如 `high` 对应 `4096`、`xhigh` 对应 `8192`）属于工程经验启发值，线上需结合 P95 思考长度微调；而代际互斥、手动预算边界和温度锁规则均对照官方文档实现。

## 验证成功与失败路径

工作台内置 6 个预设剧本，覆盖正常放行、400 阻断与缓存预警：

1. **正常自适应路由（剧本 1）**：Claude 4.7+ 配 `adaptive` + `effort: "high"`、`temperature: 1`、`max_tokens: 8192`，预检直接通过。
2. **Claude 与 Gemini 代际冲突（剧本 2、3）**：分别复现向 Claude 新模型传 `budget_tokens: 8000`，以及向 Gemini 3/4 混传 `thinkingLevel` 与 `thinkingBudget`，均被阻断；应用修复并确认草稿后 `GW-312` 升至 `rev 2`，再点击「模拟过期修订号提交」会触发版本冲突拒绝。
3. **温度锁、越界档位与预算倒挂（剧本 4）**：严格推理模型传 `effort: "none"` 且 `temperature: 0.2` 命中两项 400；Claude 4.5 设 `budget_tokens >= max_tokens` 同样被拦截。
4. **共享上限吃紧与中途换档（剧本 5、6）**：`xhigh` 配 `1024` 上限触发截断预警；会话锁定 `medium` 后改 `high` 触发缓存击穿提示。底部提供三家配置实时对照与 5 项架构自检。

在 `demo/` 目录执行离线校验命令（需 Node.js 20+）：

```sh
npm ci
npm run typecheck
npm test
npm run build
```

## 还可以怎么扩展

落地到真实模型网关后，可以继续补齐两项能力：第一，实现**任务入口分级 + 失败再新开会话升级**的阶梯策略，简单抽取先用 `low` / `minimal` 保住低延迟，Schema 校验失败时再另起高档位任务复核，既不破坏首轮缓存又控制账单；第二，把各厂商返回的思考 token 统计接入网关指标，按任务类型与 `effort` 档位校准共享上限。
