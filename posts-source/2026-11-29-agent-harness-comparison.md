假设我们请编程 Agent 修复结算页双击导致优惠券重复提交的问题，并补上回归测试。模型可以决定先查事件处理函数，还是先写一个能复现问题的测试。接下来还得决定它能读哪些文件。能不能改代码？测试依赖装不上时，界面应该显示什么？换一个终端或 IDE，正在等待的审批又该如何呈现？

这些问题由 **Agent Harness（运行框架）** 处理。它负责组装模型上下文、暴露可用工具、执行或拦截工具调用、回传结果，以及管理会话与交互。一次典型的工具调用会经过这四步。

```text
组装上下文 → 请求模型 → 校验并执行工具 → 回填结果，再请求模型
                                  └─ 权限需要确认时，暂停并等待决策
```

Pi、Codex CLI、Claude Code、OpenCode 和 SWE-agent 都能让模型参与代码修复，这五个案例分别体现了对最小核心、执行控制、项目工作流、多模型接入和可复现评测的侧重。文中的优惠券任务是用于对照的虚构示例。 [OpenAI 对 Agent 循环的拆解](https://openai.com/index/unrolling-the-codex-agent-loop/)

## 一、架构对比图

![五种编程 Agent Harness 的架构对比。上方是准备上下文、模型请求工具、策略与执行、回传结果的共同循环。下方按任务与上下文、工具与策略、观察与反馈对比五个项目。](/images/agent-harness-comparison/architecture.webp)

*图 1　上方是工具调用闭环，下方是五种设计的介入点。*

[打开原尺寸架构图](/images/agent-harness-comparison/architecture.webp)

图中第一列用来找**上下文由谁准备**，中列用来找**什么条件允许操作真正执行**，最后一列用来找**谁会收到什么结果**。例如 Codex CLI 的审批决定回答的是“这条命令能否继续”，SWE-agent 的编辑反馈回答的是“这次改动是否保留”。这两类结果都会影响任务推进，在前端应有各自的状态。

| Harness | 设计重点 | 使用代价 |
| --- | --- | --- |
| Pi | 最小工具集，按需扩展 | 隔离需要单独配置 |
| Codex CLI | 沙箱、审批与会话事件 | 需要处理更多执行状态 |
| Claude Code | 项目指令与钩子 | 需要核对规则和触发范围 |
| OpenCode | 模型、角色与客户端可配置 | 需要维护兼容性和权限 |
| SWE-agent | 面向模型的编辑接口和轨迹 | 环境与检查规则需适配 |

## 二、Pi 用四种默认工具跑通闭环

Pi 启用的默认工具是 `read`、`bash`、`edit` 和 `write`。以优惠券任务为例，这套工具足够定位组件、修改提交处理逻辑，并调用仓库已有测试。源码中，`agent-loop.ts` 执行模型请求的工具调用，把生成的结果放回 `currentContext.messages`，供下一轮推理使用。工具结果如何回到模型，可以沿一条清晰的代码路径看到。 [Pi 默认工具设置](https://docs.pi.dev/latest/settings#tools) · [Pi Agent 循环源码](https://github.com/earendil-works/pi/blob/main/packages/agent/src/agent-loop.ts)

应用有额外需求时，可以用 TypeScript 扩展注册工具或订阅运行事件。例如，给电商团队增加一个 `run_checkout_tests` 工具，将测试路径、超时和返回结构封装起来，模型只传必要参数。长会话则可通过压缩保留近期消息和较早内容的摘要。这里需要分别检查完整会话记录能回看什么，以及下一轮模型实际拿到哪些信息。 [Pi 扩展](https://docs.pi.dev/latest/extensions) · [Pi 上下文压缩](https://docs.pi.dev/latest/compaction)

**优势**是学习和扩展成本较低。可以先搞懂工具结果如何进入下一轮，再按业务需要逐项增加能力。**代价**是更严格的运行边界需要由部署来提供。Pi 文档明确说明，工作目录决定资源发现和默认执行位置，进程仍可以访问其拥有权限的其他路径。给模型增加一个专用测试工具，只会让它更容易选对操作。要限制同一进程仍能执行的其他操作，还得配置工具集或采用容器等执行隔离。 [Pi 安全说明](https://docs.pi.dev/latest/security) · [Pi 隔离运行指南](https://docs.pi.dev/latest/containerization)

### 测试工具应该返回什么

如果把测试封装为专用工具，可以将“通过了多少测试”和“有没有执行”建模成不同字段。假设依赖未安装，工具应把缺失依赖作为环境问题回传。模型可据此寻找仓库内可运行的测试，或者在当前权限范围内结束并说明未验证项。Pi 的上下文压缩会在符合条件的工具批次之后、下一次模型响应之前触发。对后续决策有影响的未解决约束，应在压缩前后都能被追踪。 [压缩触发时机](https://docs.pi.dev/latest/compaction#when-it-triggers)

## 三、Codex CLI 把审批和隔离放进执行链路

读 Codex 的 Rust 核心，可以从 `core/src/session/turn.rs` 的 `run_turn` 看一轮模型与工具的交互，再去 `core/src/tools/orchestrator.rs` 看受控工具的执行。执行时会做两道判断。**沙箱限制命令能接触的资源，审批策略控制何时需要请求授权。** 在工作区内改测试文件可以由策略允许。安装依赖涉及网络时，是否能继续取决于当前执行权限以及适用的审批策略。 [Codex Turn 源码](https://github.com/openai/codex/blob/main/codex-rs/core/src/session/turn.rs) · [工具编排源码](https://github.com/openai/codex/blob/main/codex-rs/core/src/tools/orchestrator.rs) · [审批与沙箱](https://learn.chatgpt.com/docs/agent-approvals-security)

App Server 把 Harness 能力通过双向 JSON-RPC 暴露给客户端。前端可以收到会话、轮次和工具事件，遇到需要审批的操作则收到服务端请求，并回传决定。以同一个测试为例，IDE 可以分别显示“正在执行”“等待批准”“执行结束”与失败原因。用户拒绝时，任务结论应据实注明哪些检查因此无法运行。 [Codex App Server 架构](https://openai.com/index/unlocking-the-codex-harness/) · [App Server 协议](https://learn.chatgpt.com/docs/app-server)

**优势**是权限判断、执行和展示有清楚的边界。**代价**是实现集成时需要处理更多状态。命令被策略拒绝、沙箱拦截、进程超时、测试断言失败，分别需要不同的恢复操作。如果客户端只显示一句“失败”，服务端保留的这些信息便失去了作用。

### 让界面显示审批和命令各自的进度

假设方案和补丁已经完成，测试缺依赖，模型提出执行安装命令。在 App Server 支持的审批流程中，`item/commandExecution/requestApproval` 带有 `threadId`、`turnId`、`itemId` 等关联字段。客户端可以把审批卡挂在对应命令上。用户拒绝后，卡片可以显示“授权已拒绝”，此前的补丁仍应独立展示。实际执行的 stdout、stderr 和完成结果则归到命令项。重新打开页面时，应结合服务端当前状态恢复界面。 [Codex App Server 事件与审批](https://learn.chatgpt.com/docs/app-server)

## 四、Claude Code 把团队规范接入开发流程

Claude Code 的公开文档将循环概括为收集上下文、采取行动与验证结果。落实到项目里，`CLAUDE.md` 可以说明结算模块入口、单测命令和代码风格，hooks 则能在具体事件发生时执行程序。比如在 `PreToolUse` 拦下匹配到的写操作，在 `PostToolUse` 记录成功工具调用的结果，或在适用的失败事件中收集错误。项目说明辅助模型决策，权限规则和匹配到的钩子可以执行明确约束。 [Claude Code 运行方式](https://code.claude.com/docs/en/how-claude-code-works) · [项目指令与记忆](https://code.claude.com/docs/en/memory) · [Hooks 参考](https://code.claude.com/docs/en/hooks)

**优势**是团队可以把已有开发约定放在代码库里，供后续会话重复使用。**代价**是需要维护配置和事件匹配。一个只匹配 `Edit|Write` 的 `PostToolUse` 钩子，覆盖的是这些工具的调用，Bash 写入同一文件时走的是另一条路径。要观察不同来源的文件修改，可以检查 `FileChanged` 的适用范围。必须阻止的操作，则应在权限、沙箱或执行前的相应控制点处理。项目和组织同时维护配置时，还要检查真正生效的设置来源。 [Hooks 触发时机](https://code.claude.com/docs/en/hooks#posttooluse) · [配置来源与优先级](https://code.claude.com/docs/en/settings)

### 验证规范有没有生效

以“改到结算核心目录前必须确认”为例，`CLAUDE.md` 可以解释为什么这里敏感，受管权限决定工具能否执行对应动作，hooks 可以追加有条件的检查。验收时分别使用文件编辑工具和 Bash 触发测试用例，再检查规则命中与审计结果。钩子还可能超时或启动失败，是否阻断取决于事件和配置。把规则写进项目的说明文件之后，仍需要观察一次实际拦截来验证控制生效。 [钩子的失败处理与工具事件覆盖](https://code.claude.com/docs/en/hooks) · [Claude Code 配置优先级](https://code.claude.com/docs/en/settings)

## 五、OpenCode 让模型、角色和客户端独立配置

OpenCode 将模型供应商接入和 Agent 角色分开。以 v2 文档为例，`Plan` 角色可调查代码、形成方案，普通项目文件的编辑受限，Shell 行为仍受权限规则约束。切到 `Build` 后，可在该角色的权限下修改组件和运行测试。规则支持 `allow`、`deny` 与 `ask`，按文档定义的顺序合并，最后一条匹配规则生效。 [OpenCode 模型供应商](https://opencode.ai/docs/providers) · [Agent 角色](https://opencode.ai/docs/agents) · [权限规则](https://opencode.ai/docs/permissions)

服务端插件可以接入工具或钩子，客户端能用 TypeScript 客户端库连接 HTTP API。这为自建开发工作台留出了组合空间。比如在一个页面里展示结算模块的排查计划、应用补丁时的授权，以及测试进度，无需在前端重新实现每家模型的调用。 [OpenCode TypeScript 客户端](https://opencode.ai/docs/build/client) · [服务端插件](https://opencode.ai/docs/build/plugins/server)

**优势**是模型、角色和客户端可以分别迭代，也便于用同一套任务比较不同模型。**代价**是接入多家供应商之后，仍要验证工具调用、流式事件、长上下文和异常处理是否符合业务要求。切换角色前后也应分别检查命令与文件权限。文档版本同样要固定，v1 扩展示例与 v2 API 应按各自版本核对。 [插件迁移文档](https://opencode.ai/docs/build/plugins/migrate-v1/)

### 切换模型以后，前端还要守住结果语义

在同一角色下换供应商时，可以检查工具参数是否仍能解析、工具结果能否进入下一轮、连接中断后能否恢复任务详情。OpenCode v2 TypeScript 客户端的事件流是实时订阅，文档说明它不重放历史事件，也不自动重连。自建 UI 可以在重连前标记状态待同步，重新读取会话或当前任务状态，再继续消费事件。这项工作和选哪个模型可以分别处理。 [OpenCode 客户端事件流](https://opencode.ai/docs/build/client#stream-events)

## 六、SWE-agent 为模型设计文件操作和反馈

SWE-agent 的论文把文件搜索、阅读与编辑抽象为 ACI（Agent-Computer Interface，Agent 与计算机之间的交互接口）。原始实验的文件视图按窗口返回带行号的代码，编辑命令可在发现指定 lint 错误时撤销刚才的编辑，把错误带回给模型。下一轮推理时，模型就能判断刚才改到了哪几行，以及修改是否真的保留在工作区。 [SWE-agent 论文第 3 节及附录 A](https://arxiv.org/html/2405.15793v3#S3)

论文用 GPT-4 Turbo 在当时的 SWE-bench Lite 上对照，Shell-only 基线解决了 **11%** 的任务，SWE-agent 解决了 **18%**，移除原实验中的编辑 lint 校验后降至 **15%**。这组数字的适用范围是论文所用的模型、数据集与配置。它提示我们可以把**工具输出和失败反馈**作为独立变量，观察它们对同一模型的影响。 [SWE-agent 论文第 4 至 5 节](https://arxiv.org/html/2405.15793v3#S4)

**优势**是问题、补丁与执行轨迹可以对应起来，适合批量复现和比较。**代价**是环境与检查规则要适配目标仓库。在 Vue 优惠券案例里，要把原论文的 Python lint 思路换成适合当前项目的 TypeScript 检查与回归测试。部署隔离也取决于运行环境，SWE-ReX 的本地示例可以直接执行命令，另有容器等部署方式。SWE-agent 已被维护方的 mini-SWE-agent 接续。做新研究基线可以先看 mini，研究专用工具与上下文处理仍可对读原项目。 [SWE-agent 运行轨迹](https://swe-agent.com/latest/usage/hello_world/) · [SWE-ReX 运行环境](https://swe-rex.com/latest/usage/) · [维护方对两个项目的比较](https://mini-swe-agent.com/latest/)

### 编辑的成功和任务的成功要分别判断

原论文的 `edit` 可以把问题反馈到发生错误的那一次操作。若工具回退修改，模型下一步应当基于原文件重新编辑。补丁即使通过了语法检查，也可能漏掉“请求失败后允许重试”的业务条件。这里需要独立的任务级验收，使用双击时只发一次请求与失败后能再次提交两条回归用例。示例场景的验收依据来自这些断言。论文数据依然只适用于论文实验设置。 [SWE-agent 原论文的编辑接口与评测](https://arxiv.org/html/2405.15793v3#S3)

## 七、用同一个缺陷观察五种执行结果

把“连续点击只发一次请求”和“请求失败后可以重试”设成验收条件。下面的对照表是针对虚构任务的测试设计。它把改代码、执行测试、评估结果拆成可独立检查的环节。

| 注入的情况 | 应该观察到的执行信号 | 用户看到的结果 |
| --- | --- | --- |
| 补丁应用，目标用例通过 | 补丁对应当前代码，目标测试有真实退出状态与用例结果 | 已应用补丁，目标用例通过 |
| 缺测试依赖，安装等待授权 | 自身未运行测试，安装命令处于待审批状态 | 已应用补丁，等待授权安装依赖 |
| 安装被拒绝或环境不可达 | 审批结果或环境错误，测试进程未启动 | 已应用补丁，测试受阻 |
| 编辑引入语法错误，工具主动回退 | 编辑报告回退，工作区仍是编辑前的内容 | 该次修改已回退，可以继续修正 |
| 目标测试真的运行并失败 | 测试进程退出，返回断言与失败位置 | 测试失败，显示失败用例 |

例如，缺依赖且网络请求被拒绝时，工作台可以把执行信息转成以下记录。这是本文的**示意数据结构**，由应用根据运行事实填写。

```json
{
  "patch": { "status": "applied" },
  "dependencyInstall": {
    "status": "blocked",
    "reason": "approval_denied"
  },
  "regressionTests": {
    "status": "not_run",
    "reason": "missing_dependencies"
  }
}
```

如果要比较两套 Harness 的运行结果，先固定任务、仓库提交、测试环境与预算。在双方都支持的情况下固定模型及版本，再分别记录工具、权限和提示配置。用各自默认搭配做对比时，可以评估开箱体验，结论应归到整个配置组合。本文引述的 11%、18% 和 15% 均来自 SWE-agent 原论文，优惠券任务用于说明设计取舍。 [SWE-agent 原论文实验设置](https://arxiv.org/html/2405.15793v3#S4)

## 八、从哪一个案例开始

- **需要自己搭一套编程 Agent**，可以先读 Pi 的工具结果回填，再用 SWE-agent 的原始编辑接口对照如何提供可纠正的错误信息。 [Pi 循环源码](https://github.com/earendil-works/pi/blob/main/packages/agent/src/agent-loop.ts) · [SWE-agent ACI](https://arxiv.org/html/2405.15793v3#S3)
- **需要接入团队现有开发流程**，Claude Code 提供项目指令与 hooks 的观察样本。需要自建 IDE 或工作台时，可分别研究 Codex App Server 的双向审批与 OpenCode 的 HTTP 客户端和运行角色。 [Claude Code Hooks](https://code.claude.com/docs/en/hooks) · [Codex App Server](https://learn.chatgpt.com/docs/app-server) · [OpenCode 客户端](https://opencode.ai/docs/build/client)
- **需要跑可对照的修复实验**，可以用维护方推荐的 mini-SWE-agent 作为起点，同时保留 SWE-agent 的原始 ACI 作为分析工具输入与反馈的案例。 [后继项目与用途说明](https://mini-swe-agent.com/latest/)

实际接入时，可以先用一个故意失败的任务做验收。确认补丁是否写入、授权是否生效、测试是否启动，再检查失败原因是否同时传给模型和用户。能在故障发生时说清这些状态，团队才能决定该重试、补授权，还是继续改代码。
