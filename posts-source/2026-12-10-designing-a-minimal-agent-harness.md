很多团队接入大模型做工程助手时，把重心全放在提示词和模型选型上，结果一进真实任务就频频失控：改完代码跳过测试直接宣称完成、越界修改工作区外文件、会话太长被上下文压缩后瞬间“失忆”，或者测试失败后原地连调几十轮耗尽预算。

如果把模型比作引擎，负责把引擎套上车轨、装好刹车与仪表盘的运行框架就是 **Agent Harness**。Harness 决定上下文怎么组装、工具怎么暴露与拦截、高危写入由谁审批、测试失败如何反馈，以及单次上下文耗尽时如何把进度交给下一班接续。本文对照 OpenAI 与 Anthropic 官方 Harness 工程实践，用 Vue 3 + TypeScript 实现一个最小可运行的 Agent Harness 工作台。文中任务 `TASK-508`（修复结算页优惠券重复提交）全部基于工作区 `WS-710` 的内存虚拟文件与确定性模拟步骤，不执行真实 shell、不修改真实磁盘，也不请求真实模型 API。

[打开 Vue 交互示例](/examples/designing-a-minimal-agent-harness/) · [下载完整源码](/examples/designing-a-minimal-agent-harness/source.zip)

![手绘机器人在木质工作台前检查环形黄铜导向轨，轨上依次设有绿色蜡印审批闸门、铜漏斗折纸压缩机与木质筹码计数架。](/images/designing-a-minimal-agent-harness/cover.webp)

*图 1　最小 Agent Harness 的三道轨道关口：绿色蜡印审批闸门、铜漏斗上下文压缩机与轨旁外部进度筹码架。*

## 为什么模型越来越强，依然需要设计 Harness

单轮问答只需一次请求与返回，但自主 Agent 面对的是多轮环境交互、工具副作用与长周期“换班”交接。OpenAI 在拆解 Codex 运行循环时指出，除模型推理外，真正托起工程落地的是提示组装、无状态请求拼接、工具沙箱执行与上下文压缩链路。[OpenAI Harness 工程实践](https://openai.com/index/harness-engineering/) · [拆解 Codex Agent 循环](https://openai.com/index/unrolling-the-codex-agent-loop/)

Anthropic 在长周期 Agent 工程实践中进一步强调“换班问题（Shift-Change Problem）”：单一上下文窗口终究有限，如果只靠模型内部记忆或简单压缩，下一轮很容易过早收工或遗忘剩余待办项；必须引入外部进度文件、结构化任务清单和自动化端到端验证门控，让环境本身成为 Harness 的一部分。[Anthropic 长周期 Harness 实践](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) · [Claude Code 运行原理](https://code.claude.com/docs/en/how-claude-code-works)

| 工程职责 | 仅靠 Prompt 约束 | 放进 Agent Harness 设计 |
| --- | --- | --- |
| 路径与危险命令 | 口头要求“别碰工作区外文件” | 运行前路径归一化与硬策略 `allow / ask / deny` |
| 完成判定 | 模型自称“已修复完毕”即结束 | 独立验证门控：编辑后未重跑测试禁止 `finish` |
| 上下文管理 | 等窗口爆掉报错或丢失早期目标 | 80% 自动压缩只读输出，外部清单与状态零蒸发 |
| 长任务交接 | 重新开窗从零再搜一遍代码库 | 步数耗尽时导出 `handoffSnapshot` 供下班接续 |

## 一个最小可用 Harness 的五层核心架构

把复杂框架剥离掉，一个工程上站得住的最小 Agent Harness 只需要五层协作闭环：

```text
模型建议动作 ─▶ [1] 权限与路径守卫：工作区外 / 危险命令直接 deny；写操作按策略 ask
                   ├─ deny ────▶ 回填错误提示，不动虚拟文件
                   ├─ ask ─────▶ 挂起 waiting_approval，等待人工确认或拒绝
                   ▼
               [2] 隔离执行：更新内存文件后立即把测试状态重置为 stale_after_edit
                   ▼
               [3] 上下文压缩：contextTokens >= 80% 时折叠早期日志，不碰外部清单
                   ▼
               [4] 验证与预算门控：finish 时未通过测试退回；turn >= maxTurns 熔断
                   ▼
               [5] 外部交接快照：导出 checklist 与阻塞原因，供新窗口无失忆恢复
```

这里最容易被忽略的是**状态分离**：模型改完代码（`patchApplied = true`）不等于测试通过（`verificationStatus = 'passed'`）。只要发生新的编辑，哪怕上一轮测通过过，Harness 也必须把测试状态立刻重置为 `stale_after_edit`。

## 最小可运行实现

示例核心逻辑集中于 `src/core.ts`，界面位于 `src/app.ts`。下面展示权限边界判断与验证门控的关键实现：

```ts
export function evaluateToolPolicy(
  toolName: HarnessToolName,
  targetPath: string,
  policyMode: PolicyMode,
): PolicyDecision {
  if (toolName === 'rm_rf' || toolName === 'exfiltrate_env') {
    return 'deny'
  }
  if (!isPathInsideWorkspace(targetPath)) {
    return 'deny'
  }
  if (toolName === 'read_file' || toolName === 'search_code') {
    return 'allow'
  }
  return policyMode === 'auto_workspace_edit' ? 'allow' : 'ask'
}
```

当模型调用 `finish` 时，`stepHarness` 检查 `state.patchApplied && state.verificationStatus !== 'passed'`：若尚未跑通测试，门控递增 `gateBlockedCount` 并向事件轨写入 `gate_blocked` 退回模型继续执行；当人工在界面审批挂起动作时，`resolveApproval` 会校验 `workspaceId`、`approvalId` 与 `baseRevision`，一旦拒绝则转为 `blocked_by_user` 并生成交接快照，绝不把未执行的修改记为成功。

## 失败处理与真实环境边界

| 故障模式 | 演示工作台处理 | 生产级 Harness 必须补充 |
| --- | --- | --- |
| 跳步宣称完成 | 门控退回，补丁与测试状态分栏显示 | 接入真实 CI / 浏览器端到端回归测试门禁 |
| 路径穿越或删库 | 拦截 `../`、`/` 与高危工具，记 `deniedCount` | 容器/微虚拟机进程级沙箱与只读挂载隔离 |
| 压缩蒸发遗忘 | 压缩只减 `contextTokens`，外部 `checklist` 不变 | 用持久化任务文件或数据库记录客观验收项 |
| 人工拒绝写入 | 置 `blocked_by_user` 并导出交接快照 | 明确告知用户被拒操作及未完成检查，不重试绕过 |
| 死循环耗尽步数 | 达 `maxTurns` 触发 `budget_exhausted` 熔断 | 增加总耗时、Token 费用上限与异常重调去重 |

## 验证成功与失败路径

工作台可直接验证 6 个运行剧本（均为内存模拟）：

1. **完整闭环与过早完成拦截**：剧本 1 在 `strict_ask` 下点击审批通过并跑完测试最终进入 `completed`；剧本 2 可观察到编辑后测试变为 `stale_after_edit`，第 3 步跳过测试宣称完成被拦截为 `gate_blocked`，补跑测试后才合法完成。
2. **越界拒绝与自动压缩防蒸发**：切到 `auto_workspace_edit` 运行剧本 3，工作区内编辑放行，但 `../secrets.env` 与 `/etc/hosts` 仍被 `deny`；运行剧本 4 达 80% 上下文时自动压缩，`compactionCount` 升至 `1`，外部清单完整保留。
3. **人工拒绝与交接恢复**：剧本 5 点击「拒绝执行」进入 `blocked_by_user`；剧本 6 耗尽 3 步上限触发 `budget_exhausted`，点击「从外部交接快照恢复新会话」可在新上下文窗口继续任务。

本地离线验证命令（Node.js 20+）：

```sh
npm ci
npm run typecheck
npm test
npm run build
```

## 还可以怎么扩展

当这套最小骨架接入真实模型与代码仓库时，建议再补两项机制：一是把工作区目录导航（如精简的目录树或 `AGENTS.md` 地图）做成按需读取的轻量工具，避免一上来把整本规范塞满上下文；二是将每轮执行轨与最终测试回执接入统一评测集，每次调整 Harness 提示、压缩比例或工具说明后，用同一组回归任务验证整体通过率是否提升。
