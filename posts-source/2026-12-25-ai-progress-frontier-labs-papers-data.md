聊到“AI 到底发展到哪种程度了”，眼下网上很容易分裂成两个极端：一边看着各种奥数金牌、编程榜逼近满分的战报，觉得 AGI 明天就要接管一切；另一边看着业务线上 Agent 动不动理解错历史代码、在多步任务里中途翻车，又觉得 AI 也就停在聊天辅助，早就撞墙了。

如果把各大实验室近两年公开发表的论文和评估数据摊在桌面上，你会发现这两个判断都只看到了半张图。最贴近事实的描述，是研究界常说的**“锯齿状前沿（Jagged Frontier）”**——**只要任务存在明确、可自动运行的校验器（单元测试、数学判题器、形式化适应度函数），AI 已经能冲到人类竞赛金牌甚至发现新算法的高度；可一旦进入低可验证、上下文高度耦合、需要承担真实商业后果的开放任务，它的可靠性依然会骤降**。

本文结合 DeepSeek-R1、Google DeepMind（IMO 金牌与 AlphaEvolve）、METR 任务时间地平线、Stanford HAI AI Index、Anthropic Economic Index、OpenAI（SWE-Lancer / PaperBench / GDPval），以及 FrontierMath、ARC-AGI-2 与 Humanity’s Last Exam（HLE）的公开论文与报告数据，盘点 AI 能力的真实水位，并附一个完全离线的 Vue 3 + TypeScript 任务可行性推演工作台。需要提前说明：**文中表格与卡片引用的均是已发表的公开论文/报告数据；交互工作台中的时间地平线外推与成功率估算则是简化教学模型，仅用于建立直觉，不代表真实模型线上实测或对未来的预测**。

[打开 Vue 推演工作台](/examples/ai-progress-frontier-labs-papers-data/) · [下载完整源码](/examples/ai-progress-frontier-labs-papers-data/source.zip)

![手绘圆滚滚的青色小机器人戴着黄铜天线坐在阳光木桌前，正用黄铜单筒望远镜观察桌上一座起伏锯齿状的纸质与水晶地形沙盘，一侧是高耸明亮、带阶梯的纸山，另一侧是笼罩在薄雾中、架着木质脚手架的未知山峰。](/images/ai-progress-frontier-labs-papers-data/cover.webp)

*图 1　“锯齿状前沿”隐喻：一侧明亮陡峭的阶梯纸山代表可自动校验任务上的高速突破，另一侧雾中未绘制完的山峰与木质脚手架，则对应开放真实世界里仍需人工搭桥与核验的长程任务。*

## 一张表看懂大厂论文与实验室数据的四个坐标

与其听碎片化的自媒体结论，不如直接看四个维度上各家实验室给出的一手数据：

| 观察维度 | 代表论文 / 报告 | 核心实测数据 | 这组数据真正说明了什么 |
| --- | --- | --- | --- |
| 推理与科学发现 | [DeepSeek-R1（arXiv / Nature）](https://arxiv.org/abs/2501.12948) · [AlphaEvolve（arXiv）](https://arxiv.org/abs/2506.13131) | 纯强化学习（RLVR）解锁自反思与回溯；Gemini Deep Think 在 4.5h 时限内自然语言端到端解出 IMO 5/6 题（35/42 金牌线）；AlphaEvolve 找到 4×4 复矩阵 48 次乘法算法（打破 Strassen 56 年纪录），并在 Borg 调度上持续回收约 **0.7%** 集群算力 | 当问题具备客观、快速的自动评估器时，模型已经从“复述知识”迈向“自主搜索并改进算法” |
| 软件工程与自主时长 | [METR Time Horizon（NeurIPS 2025）](https://arxiv.org/abs/2503.14499) · [METR 追踪器](https://metr.org/) | **50% 完成率时间地平线**自 2019 年起约每 7 个月翻倍（2025 初约 50–110 分钟），后续 2025–2026 TH 1.1 子集翻倍节奏缩短至约 3–6 个月，迈入多小时级 | 长程多步可靠性在指数改善；但“50% 成功率”离生产所需的 80%–95% 可靠性仍有很大剪刀差 |
| 成本与经济落地 | [Stanford HAI AI Index](https://hai.stanford.edu/ai-index) · [Anthropic Economic Index](https://www.anthropic.com/economic-index) | GPT-3.5 同级推理成本在 2022-11 至 2024-10 下降 **>280 倍**（约 \$20 → <\$0.07 / 百万 Token）；SWE-bench 从 2023 年 4.4% 逼近人类基线；Anthropic 测得 SWE-bench Verified 80%+、SWE-bench Pro ~70%、OSWorld-Verified 80%+ | 算力成本断崖式下跌，但真实企业仍存在巨大“能力悬置”，资深用户的提示与校验能力决定了落地收益 |
| 真实市场与未解前沿 | [SWE-Lancer](https://arxiv.org/abs/2502.12115) · [PaperBench](https://arxiv.org/abs/2504.01848) · [GDPval](https://arxiv.org/abs/2510.04374) · [FrontierMath](https://arxiv.org/abs/2411.04872) · [ARC-AGI-2](https://arcprize.org/) · [HLE](https://arxiv.org/abs/2501.14249) | SWE-Lancer 覆盖 1,400+ Upwork 任务（\$1M 真实报酬）；PaperBench（20 篇 ICML 2024 论文，8,316 细项）早期代理仅约 **21.0%**；GDPval 覆盖 9 大 GDP 行业 44 职业；FrontierMath 从 <2% 升至 >50%（人类团队约 30%–50%）；ARC-AGI-2 升至 94%–97% 趋于饱和；HLE 仍停在 **~35%–38%** | 旧静态榜单每 1–2 年就会被攻克，而跨学科专家判断、开放科研复现与高耦合真实交付仍是硬骨头 |

把这张表竖着读一遍，趋势非常清晰：**AI 正在以惊人的速度横扫“封闭、可自动判分、反馈周期短”的高智商赛道，同时把价格压低了两个数量级以上**。DeepSeek-R1 证明了不需要堆砌海量人工思维轨迹，仅靠可验证奖励的强化学习就能让开源权重涌现反思与纠错；Google DeepMind 则在 [AlphaEvolve 博客](https://deepmind.google/discover/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/) 与论文中证明，把大模型接到自动评估器上形成进化循环，已经能直接改进真实数据中心调度和硬件电路。

## 为什么“跑分逼近满分”和“落地还会翻车”同时发生

既然奥数能拿金牌、SWE-bench Verified 和 ARC-AGI-2 都逼近饱和，为什么回到公司代码库里，很多团队依然觉得“离全自动干活差得远”？核心原因有三层：

```text
同样是前沿模型，为什么体感差异如此悬殊？
  ├─ [1] 可验证闭环 vs 开放判断：
  │      ├─ 数学/单测/算法评估器 ─▶ 可反复试错、奖励信号清晰（AlphaEvolve / RLVR 主场）
  │      └─ 需求澄清/科研复现/跨部门交付 ─▶ 目标模糊、无廉价判题器（PaperBench / HLE 缺口）
  ├─ [2] 50% vs 95% 可靠性剪刀差（METR 曲线）：
  │      ├─ 50% 地平线 ≈ 2 小时（实验评估里“跑两回成一回”）
  │      └─ 80% / 95% 生产可用时长 ─▶ 随逻辑曲线陡峭压缩至十几到几十分钟
  └─ [3] 绿地基准 vs 棕地历史上下文：
         ├─ 独立清洗后的单仓库 Issue（SWE-bench Verified 80%–94%+）
         └─ 强耦合老系统 + 隐性业务约定（SWE-bench Pro ~70% / 生产“能力悬置”）
```

**第一层是“有没有廉价的自动校验器”**。强化学习与测试时算力（test-time compute）最擅长的不是一锤定音，而是在毫秒到秒级内试错并自我修正。单测、编译器、形式化证明器和适应度函数给模型装上了极其锐利的“反馈雷达”；而企业里大量工作——比如“这个字段到底算不算坏账”“这份技术方案有没有踩到历史兼容雷区”——根本没有现成的自动判分脚本，模型再聪明也很难靠纯自我博弈收敛。

**第二层是“50% 成功率和 95% 成功率之间差着量级”**。METR 论文最有价值的地方，在于它没有只报一个总分，而是刻画了任务耗时和成功率的关系。一个在 50% 成功率下能完成 2 小时任务的 Agent，听起来已经能替你干一下午活了；但按典型的逻辑衰减曲线折算，当你要求生产流程达到 **80% 或 95% 可靠性**时，它能稳妥独自完成的任务长度会骤降到三十多分钟甚至十几分钟。这也是为什么 Stanford HAI 2026 报告一方面记录了 SWE-bench Verified 逼近满值，另一方面仍反复强调真实企业生产环境的锯齿状落差。

**第三层是“基准饱和”与“能力悬置”的错位**。从 MMLU 到 SWE-bench Verified 再到 ARC-AGI-2，静态基准几乎都在一两年内被快速打穿，导致很多人误以为“模型在所有维度都通关了”。事实上，Anthropic Economic Index 的真实遥测数据提醒我们，哪怕在已经具备能力的领域，**团队的学习曲线、上下文工程和流程重构速度也远远滞后于模型迭代**；同时像 PaperBench 这样要求从零复现 ICML 论文（8,316 个评分细项）的任务，早期前沿代理也只拿到约 21% 左右，和人类机器学习博士依然差距明显。

## 用离线推演工作台把“任务可行性”算清楚

为了把上面这些论文指标变成工程团队能亲手调节的直觉，我写了一个纯离线的 Vue 3 + TypeScript 推演工作台（工作区 `FRONTIER-LAB-625`、评估单 `ASSESS-625`）。它的核心逻辑在 `demo/src/core.ts` 中，用简单的逻辑曲线演示 **50% 地平线外推、目标可靠性剪刀差、可验证度修正与棕地耦合惩罚**，并专门设置了四道诊断门控拦截非法口径和“基准饱和幻觉”：

```ts
const projectedHorizon50Min = round1(
  input.baselineHorizon50Min * Math.pow(2, input.monthsAhead / input.doublingMonths),
)
const r = input.targetReliabilityPct / 100
const reliabilityRatio = Math.pow((1 - r) / r, 1 / LOGISTIC_STEEPNESS)
const verifiabilityFactor = round1((0.55 + 0.6 * (input.verifiabilityScore / 100)) * 100) / 100
const brownfieldFactor = round1((1 - 0.55 * (input.brownfieldCouplingPct / 100)) * 100) / 100

const effectiveHorizon50Min = round1(projectedHorizon50Min * verifiabilityFactor * brownfieldFactor)
const effectiveHorizonAtTargetMin = round1(effectiveHorizon50Min * reliabilityRatio)
const effectiveSuccessPct = round1(
  (1 / (1 + Math.pow(input.humanMinutes / Math.max(0.1, effectiveHorizon50Min), LOGISTIC_STEEPNESS))) * 100,
)
```

在默认基线（50% 地平线 120 分钟、陡峭度 `1.2`）下，当你把目标可靠性从 `50%` 拉高到 `80%` 或 `95%`，等效时长系数会分别掉到约 `0.31x` 和 `0.09x`。你可以切换工作台里的 6 组预设剧本感受这种差距：

- **剧本 1（单测闭环修 Bug）**：25 分钟任务、可验证度 92、低耦合，落入 `autopilot_ready`，零预警。
- **剧本 2（多文件老旧仓库重构）**：120 分钟任务、高棕地耦合 70%，落入 `human_in_loop` 并提示需要人工拆分和评审。
- **剧本 3（PaperBench 类科研复现）**：480 分钟、低可验证度 30%，落入 `frontier_gap`。
- **剧本 4（迷信榜单高分无人值守）**：勾选“按 SWE-bench 高分直接全自动上线”却面对低可验证高耦合任务，直接命中 `BENCHMARK_SATURATION_TRAP`。
- **剧本 5（95% 高可靠审批）**：把 2 小时 50% 地平线误套用到 95% 可靠性目标，直观暴露可靠性剪刀差。
- **剧本 6（非法口径阻断）**：输入负耗时、105% 可靠性或 0 翻倍周期，系统进入 `blocked` 状态并阻断暂存草稿（`400`）。

点击“一键恢复/收敛方案”可将所有剧本修复为合法、无饱和幻觉且带人工检查点的方案；随后可测试基于 `workspaceId` 和 `revision` 的乐观锁草稿流转（`rev 1 -> rev 2`、拦截 `403` 跨工作区与 `409` 过期修订号提交），并对照工作台底部的 8 张实验室证据卡片与 5 项评估就绪度自检。

## 看懂实验室数据时的四个边界与常见误读

阅读这类前沿进度报告时，有四条边界务必牢记：

1. **教学模型与真实实测边界**：工作台里的逻辑衰减系数 `1.2`、可验证度与棕地修正系数都是为了演示趋势而设计的简化教学参数，**不能**拿它算出某个具体模型在自家业务上的真实成功率承诺。
2. **避免把已饱和静态榜单当选型唯一标尺**：像早期 MMLU、甚至正在逼近饱和的 SWE-bench Verified 和 ARC-AGI-2，越来越难区分工程真实体感。团队更应补充接近 SWE-bench Pro、SWE-Lancer、GDPval 形态的私有回归集。
3. **50% 时间地平线不等于无人值守时长**：任何高风险写操作（发布、付款、数据库变更、核心审批）都不能拿 50% 地平线拍板，必须以目标可靠性、自动回滚与人工确认门控为准。
4. **评估分数依赖 Harness 与推理预算**：同样一个模型，在单轮问答、带 Bash 沙箱多轮重试或并行思考（如 Deep Think / test-time compute）下的表现可以差出数倍。引用任何论文分数时，最好同时看清它有没有用工具、给了多少思考时间和重试次数。

## 离线验证与独立构建结果

为确认推演逻辑、边界拦截与构建产物一致性，我在离线环境下运行了 TypeScript 类型检查（`./node_modules/.bin/tsc --noEmit`）、12 项 Node 内置测试（`node build.mjs --test`）以及生产构建（`node build.mjs`）：

- **证据快照与剧本判定**：验证 8 条实验室快照均附真实 HTTPS 来源；剧本 1–6 分别准确落入 `autopilot_ready`、`human_in_loop`、`frontier_gap`（含 `BENCHMARK_SATURATION_TRAP`）、可靠性剪刀差预警与 `blocked`。
- **指数外推与一键收敛**：验证 50% 时间地平线在翻倍周期处精确翻倍；`buildRecommendedMitigation` 可修复全部 6 组剧本并消除阻断与饱和幻觉。
- **乐观锁草稿与独立重现**：验证草稿状态机拦截阻断态 `400`、跨工作区 `403` 与过期修订号 `409` 并完成 `rev 1 -> rev 2`；5 项就绪度自检计数准确；`source.zip` 解压到全新临时目录后离线构建的 `app.js` 与草稿目录产物 SHA-256 逐字节一致。
