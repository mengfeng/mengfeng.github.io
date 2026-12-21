用 AI 写代码之后，很多团队很快就会碰到一个反直觉的体感：**功能提交得比以前快了两三倍，但代码审查反而成了最痛苦的瓶颈，线上小事故和返工并没有明显变少**。

以前开发者提交一个 120 行的 PR，评审者顺手把上下文和边界看完就能给出意见；现在编码 Agent 几分钟就能吐出上千行改动，命名工整、注释齐全、结构看起来相当像样，但你很难一眼看穿它是不是悄悄删掉了两处测试断言、塞进了 `@ts-ignore`、重复实现了仓库里早有的工具函数，或者在鉴权和幂等逻辑上留了一道隐蔽的口子。面对堆积如山的“看着挺顺眼”的大 diff，人类评审者最容易掉进**“橡皮图章（Rubber-Stamp）”**陷阱——草草扫两眼就点 Approve，直到线上报错才开始救火。

结合 DORA、GitClear、Google Engineering Practices 以及 GitHub / Anthropic 的公开评审实践，我觉得 AI 时代的 AI Review 不能再指望“再挂一个模型帮我通读所有代码就高枕无忧”，而必须重构成一套**三层质量门控**：先让确定性机器门控挡掉低级错误与大批量倾倒，再让 AI Review 作为带证据核验的初筛助手去噪，最后把人类的稀缺判断力牢牢锁在高危路径与具名责任上。本文附带一个完全离线的 Vue 3 + TypeScript PR 门控工作台（工作区 `REVIEW-GATE-621`、`PR-621`），所有检查和合并签字都在本地内存演练，不发起真实 Git/CI 或模型请求，也不读取凭据。

[打开 Vue 门控工作台](/examples/ai-code-review-quality-gate-human-judgment/) · [下载完整源码](/examples/ai-code-review-quality-gate-human-judgment/source.zip)

![手绘圆滚滚的青色小机器人站在阳光木桌旁，看着一条折叠纸带依次经过左侧的黄铜卡尺与细金属筛网、中段的悬臂玻璃放大镜、以及右侧木柄红橙色蜡封印章和冒热气的陶瓷茶杯，桌下系着陶土色标签的编织篮里接着被拦下的褶皱纸团。](/images/ai-code-review-quality-gate-human-judgment/cover.webp)

*图 1　AI 代码评审三层门控隐喻：折叠纸带从左至右依次经过黄铜卡尺与筛网（确定性 CI 门控）、悬臂玻璃放大镜（AI 证据初筛）和木柄蜡封印章与热茶（具名人工判断与最终签字），桌下编织篮接着被拦下的重复与废料纸团。*

## 为什么 AI 写代码越快，橡皮图章风险越高

这不是某一个团队的主观焦虑，行业里的几组公开研究刚好从不同角度印证了同一个问题：

| 公开研究 / 工程指南 | 核心发现或原则 | 对 AI Review 流程的直接约束 |
| --- | --- | --- |
| DORA 研究报告（2025/2026）[DORA Research](https://dora.dev/research/) | AI 是组织放大器：缺乏测试与快反馈的团队强上 AI，变更失败率（CFR）反而易上升，并出现“验证税” | 不能只考核代码量或部署频次；必须同步强化自动化测试与小批量门控 |
| GitClear 代码质量分析 [GitClear](https://www.gitclear.com/) | AI 辅助代码普及后，重复代码块增多、重构与复用比例下降、短期返工率（churn）抬升 | 评审不能只看“能不能跑”，必须检查重复块与是否复用了既有模块 |
| Google Engineering Practices [Google Eng Practices](https://google.github.io/eng-practices/review/) | 每次变更应让代码库整体健康度递增；强制保持小而聚焦的变更集（CL/PR） | 拒收千行 AI 巨型 PR，按独立意图拆片后再送审 |
| GitHub Copilot Code Review 指南 [GitHub Docs](https://docs.github.com/en/copilot/using-github-copilot/code-review/using-copilot-code-review) | 确定性 CI 与安全扫描先行；把 AI 评审发现当成待核验主张而非事实；禁止削弱 CI | 不允许为了通过 AI 改动而删断言、跳过测试或启用 AI 自动合并 |

如果把这四份材料压缩成一句话，就是：**AI 极大降低了“产生代码”的成本，却没有自动降低“验证代码正确性与系统长期可维护性”的成本**。相反，当 AI 一次性输出大量局部正确、全局割裂的改动时，验证成本会成倍转移到评审者和线上值班同学身上。如果再让同一个 AI 会话既当运动员又当裁判员（自己写完自己审），模型很容易顺着刚才的生成惯性给出“看起来没问题”的自我背书，缺陷检出率会进一步下滑。

## 三层质量门控：把机器、AI 和人放回各自擅长的位置

要避免线下省五分钟、线上修半天，最实用的做法不是要求人工把每一行样板代码盯出花来，而是按成本从低到高搭建三层门控：

```text
AI 生成或修改的 Pull Request（PR）
  ▼ [第 1 层] 确定性机器门控（零幻觉、先于一切评审）：
  ├─ CI 单测 / TypeScript 类型检查 / SAST 安全扫描任一红灯 ─▶ 直接阻断
  ├─ 删减测试断言 / 新增 @ts-ignore / any 逃生舱 ─▶ 直接阻断
  └─ 变更 > 400 行或 > 12 文件 / 新增 >= 3 处重复块 ─▶ 阻断并要求拆分或复用
  ▼ [第 2 层] AI 审查证据核验（独立只读会话 / 交叉复核）：
  ├─ 启用 AI 自动最终 Approve / Merge ─▶ 阻断（合并权必须归人）
  ├─ 有行号与复现证据的高危缺陷未关闭 ─▶ 阻断
  ├─ 无行号、无复现的泛泛 AI 主张 ─▶ 仅预警待人工去噪（防盲改误报）
  └─ 与写代码共用同一 AI 上下文 ─▶ 自我背书偏差预警
  ▼ [第 3 层] 人工高危路径判断与具名签字：
  ├─ 评审后又追加新提交（HEAD 基线漂移）─▶ 旧 Approve 失效并阻断
  └─ 触及鉴权 / 资金幂等 / Schema 迁移 / 外部契约 ─▶ 强制具名人工、工单意图对齐、回滚方案与逐项核对
```

这三层分工里有两个特别容易被忽略的细节。**第一是“把 AI 评论当主张，不当圣旨”**。很多人用 AI Review 时走两个极端：要么彻底无视它的评论，要么它说哪行有问题就顺手叫编码 Agent 全改一遍。结果 AI 误报一条边界风格，Agent 却为了迎合意见重构了半个函数，反而引入新 Bug。所以在第 2 层里，应当明确区分“带行号、调用链或复现用例的已验证高危发现”（必须阻断修复）与“缺乏证据的泛泛建议”（只提示人工快速判断去噪）。

**第二是“把人工注意力严格集中在机器和 AI 最不擅长的四类高危路径”**。缩进、变量命名、简单空值检查交给确定性工具和 AI 去扫；真正需要人类工程师坐下来喝口茶、仔细核对的是：权限与账号边界是否漏判、资金/写操作是否幂等可恢复、数据库 Schema 迁移是否向后兼容以及外部接口契约有没有悄悄破坏老调用方。并且一旦 AI 在收到评审意见后又追加了新提交，旧的 Approve 基线就必须作废，避免“审过的是 A，合进去的是 B”。

## 最小可运行实现

配套示例把三层门控判定 `auditAiPullRequest`、一键修复 `buildRecommendedFix`、决策快照 JSON 以及本地合并签字状态机都收敛在 `demo/src/core.ts` 中，前端交互由 `demo/src/app.ts` 通过 Vue 3 驱动。核心规则按风险分级（触及鉴权、资金幂等、Schema 或外部契约自动升为 `high`），并逐层收集阻断与预警：

```ts
const riskTier: RiskTier =
  highRiskAreas.length > 0 ? 'high' : input.changedLines > 250 || input.changedFiles > 8 ? 'medium' : 'low'

if (input.weakenedTestsCount > 0) {
  diagnostics.push({
    code: 'test_assertion_weakened',
    layer: 'ci_gate',
    severity: 'blocker',
    title: `检测到 ${input.weakenedTestsCount} 处测试断言被削弱或删除`,
    detail: '严禁为了让 AI 代码通过 CI 而删除断言、加 .skip 或放宽期望值。',
  })
}
if (!input.diffBaseShaMatch) {
  diagnostics.push({
    code: 'stale_review_after_new_commit',
    layer: 'human_gate',
    severity: 'blocker',
    title: '评审后追加了新提交，旧 Approve 基线已失效',
    detail: 'AI 在收到评论后改代码可能引入回归；必须基于最新 HEAD commit 重新验证与签字。',
  })
}
```

在合并签字流程上，`stageMergeDecision` 会强制要求 `auditAiPullRequest` 的 `blockers` 为零才允许暂存草稿 `MERGE-SIGN-r<rev>-<seq>`；点击确认签署时，`confirmMergeDecision` 同时校验工作区 `REVIEW-GATE-621` 与 `expectedRevision`，防止多人或多次点击产生过期签字覆盖（拦截 `409 Conflict`）与跨工作区误签（拦截 `403 Forbidden`）。

## 失败处理与真实落地边界

这个离线工作台演示的是三层门控的规则模型，真正把它落进 GitHub / GitLab 工程流水线时，有几类常见失败场景必须用确定性机制托底，而不能只靠一段写在 `AGENTS.md` 或口头约定里的提示词：

| 常见失控场景 | 演示工作台处理方式 | 真实流水线必须补齐的护栏 |
| --- | --- | --- |
| AI 为跑通 CI 删断言或加 `@ts-ignore` | 计数器 >0 时在第 1 层阻断 | 在 CI 增加 diff 规则检查，拦截未经授权的 `.skip`、断言减少与新增类型压制注释 |
| PR 动辄上千行导致人工走过场 | 超过 400 行或 12 文件直接阻断 | 分支保护叠加 PR 大小标签与拆分要求，大重构须先提交接口边界与回滚方案 |
| AI 自动合入高危改动 | `aiAutoApproveEnabled=true` 阻断 | 平台权限上禁止 Bot 账号持有最终 Approve / Merge 权限，高危目录配 `CODEOWNERS` |
| 评审后 AI 又追加修改引入回归 | `!diffBaseShaMatch` 失效旧签字 | 开启平台“Dismiss stale pull request approvals when new commits are pushed”规则 |
| 团队盲改 AI 误报反而弄坏代码 | 无证据 AI 主张仅记为预警去噪 | 要求 AI Review 评论附带文件行号与复现/推理依据；连续高误报规则及时下线调优 |

这里还要强调一点：**演示工作台不会真正扫描你的 Git diff，也不会替代真实 SAST、单元测试和人工阅读调用链**。离线规则只是把容易遗忘的门控动作显式化、可演练化。

## 验证成功与失败路径

打开 Vue 门控工作台后，可以依次切换顶部的 6 组预设剧本体验各类阻断、去噪与修复路径：

1. **小批量全绿放行（剧本 1）**：148 行 / 4 文件、三项机器门控全绿、独立复核无高危发现，自动判定为 `low` 风险并放行（`ready`）。
2. **第 1 层失控倾倒与红灯拦截（剧本 2、6）**：剧本 2 同时拦截 1,180 行 / 18 文件巨型 PR、2 处削弱测试断言、3 处类型逃生舱与 4 处重复块；剧本 6 演示 CI/类型/SAST 未通过时直接拦在送审之前。
3. **第 2 层 AI 误用与去噪（剧本 3、4）**：剧本 3 拦截 AI 自动合并与 1 项未解决的高危证据缺陷，并对同上下文自审发出偏差预警；剧本 4 演示 3 条无证据 AI 主张、290 行改动与 2 处相似块只触发预警、不误阻断。
4. **第 3 层高危路径与签字状态机（剧本 5）**：同时勾选鉴权与资金幂等路径后自动升为 `high` 风险，集中阻断缺具名人工、意图未对齐、缺回滚方案、未人工核对高危路径以及评审后新提交基线漂移。点击「一键应用推荐修复」即可转为零阻断，再依次点击「暂存合并签字草稿」「确认签署（`rev 1 -> rev 2`）」和「模拟过期修订号提交（`409`）」验证乐观锁拦截。

在 `demo/` 目录下运行以下命令可完成离线依赖安装、TypeScript 类型检查、12 项单元测试与生产构建（需要 Node.js 20+）：

```sh
npm ci --offline --ignore-scripts
./node_modules/.bin/tsc --noEmit
node build.mjs --test
node build.mjs
```

## 还可以怎么扩展

把这套三层门控跑顺之后，团队还可以往两个很实在的方向继续推进：**第一，给 AI Review 建立“误报率与逃逸率”月度账本**——记录哪些高危评论真拦住了线上故障、哪些规则天天刷屏却没人采纳，定期砍掉噪音规则、把高频真实缺陷沉淀成确定性的 Lint 或单测；**第二，把“写改动”和“审改动”拆成不同权限的 Agent 与工作区**——让评审 Agent 只拥有只读仓库与运行测试的权限，无法直接改代码或点合并，再结合仓库 `CODEOWNERS` 把资金、鉴权和核心契约固定路由给对应模块负责人，既保住了 AI 编码的速度，也守住了线上的底线。
