过去一年里，开发团队用桌面 AI 智能体处理本地文件、表格整理和代码重构时，最常遇到的不是模型不会写代码，而是两个工程难题：其一，任务一拉长，外部技能包（Skills）、MCP 工具连接器、本地记忆和终端执行权限全混在一起，社区导入一个脚本就可能直接拿走 `Bash` 去改全局配置；其二，想在手机上通过企业微信远程遥控桌面端干活，却又担心没有权限预检和人工门控，一句话就把外部群消息或邮件直接发出去了。

围绕这一系列桌面与研发协作场景，腾讯在 2026 年把全场景桌面智能体 **WorkBuddy** 与原 AI 编程助手 **CodeBuddy**（升级更名为 **WorkBuddy Code 5.0**）整合进了同一套技术底座，并用本地文件系统作为状态载体、配合 `SKILL.md`、MCP 协议以及企业微信官方 `wecom-unified` 开放能力，形成了一套可拆解、可审计的 Agent 运行时模型。[WorkBuddy 官网](https://workbuddy.ai/) · [腾讯云 WorkBuddy 产品页](https://cloud.tencent.com/product/workbuddy) · [WorkBuddy Code 官网](https://www.codebuddy.cn/)

本文结合官方架构与开放协议资料，拆解 WorkBuddy 的四层运行时架构、`.workbuddy/` 本地文件状态边界、`SKILL.md` 与 `allowed-tools` 最小权限契约、MCP 凭据隔离以及企业微信长连接远程操控的安全门控，并用 Vue 3 + TypeScript 实现一套离线配置预检、5.0 迁移校验与远程审批工作台。文中虚构工作区 `WB-DESK-615` 与任务 `TASK-WECOM-502` 全部运行在本地规则引擎上，不连接任何真实腾讯云或企业微信接口，也不读取本机凭据；确认操作仅更新浏览器内存中的修订状态。

[打开 Vue 交互示例](/examples/workbuddy-skills-mcp-wecom-guard/) · [下载完整源码](/examples/workbuddy-skills-mcp-wecom-guard/source.zip)

![手绘小机器人坐在阳光照耀的木桌前，把分色技能卡片整齐归入木盒，把发光黄铜 MCP 插头接入模块化插座，桌面陶瓷盘上有一只带黄铜审批门闩的橙色纸飞机。](/images/workbuddy-skills-mcp-wecom-guard/cover.webp)

*图 1　WorkBuddy 的四层工作台隐喻：左前方的分色技能卡片对应 `SKILL.md` 知识层与本地文件盒，黄铜模块化插头对应标准化 MCP 工具连接，而带门闩的橙色纸飞机则代表企业微信远程外发前必须经过的人工确认闸门。*

## WorkBuddy 与 WorkBuddy Code 5.0 的四层架构

把 WorkBuddy 当成单纯的“聊天窗口套本地 Shell”是很容易踩坑的。从官方披露的运行时结构来看，它的桌面工作台与 WorkBuddy Code 5.0（覆盖插件、独立 IDE 与 CLI）共享同一套四层抽象与七步执行循环（分析上下文 → 思考 → 选择工具 → 执行动作 → 接收观察 → 迭代循环 → 交付结果）：

| 架构层次 | 核心载体与协议 | 主要职责 | 必须守住的工程边界 |
| --- | --- | --- | --- |
| 决策层（Decision） | 大模型动态路由 + 七步循环 | 意图理解、子任务拆解、工具选择与路径规划 | 依据 `SKILL.md` 描述触发，不靠隐式猜权限 |
| 知识层（Skills） | `SKILL.md`（Frontmatter + 正文） | 封装流程 SOP、工作区或用户级领域方法论 | 用 `allowed-tools` 收敛白名单，未信任社区技能禁用 `Bash` |
| 工具层（Tool） | MCP 协议 + 本地读写/CLI 工具 | 以 JSON Schema 契约对接外部系统与企微能力 | 密钥仅存 `${ENV_VAR}` 引用，严禁硬编码进 `mcp.json` |
| 状态层（State） | `.workbuddy/` 与 `pipeline-state.yaml` | **直接以本地文件系统持久化**进度与记忆，便于审计 | 读写路径必须锁定在 `./workspace/`，阻断 `..` 穿越 |

这个设计最值得前端与 Agent 工程团队借鉴的一点，是**“知识层（Skills）”和“执行层（MCP）”的职责分离**。过去我们写自动化脚本，总喜欢把“接口怎么鉴权、怎么发网络请求”和“什么场景该按什么步骤汇总报告”揉在同一个长提示词或脚本里。而在 WorkBuddy 的体系下，MCP（Model Context Protocol）专门负责把外部能力抽象成带类型约束的安全工具，[Model Context Protocol 规范](https://modelcontextprotocol.io/)；而 `SKILL.md` 则是一份纯文本的程序性指南，既可以通过触发描述由模型自动识别激活，也可以在需要高确定性时配合 `allowed-tools` 与 `admin-trusted` 闸门把危险工具挡在门外。

与此同时，从旧版 CodeBuddy 升级到 WorkBuddy Code 5.0 时，官方也特别提醒：**本地已经配置的 MCP 服务列表（`mcp.json`）、全局 Skills 目录以及本地记忆属于本地存储状态**，跨设备或大版本切换前应当先导出备份，避免迁移后丢失常用连接器。

## 从 Skill 校验到企微远程审批的四道守卫

当桌面端同时承载了本地文件操作、社区 ClawHub 技能导入以及手机端企业微信远程指令（`wecom-bot` 长连接 + `WecomTeam/wecom-unified`）时，任何一处配置失守都会把风险直接放大到本机文件系统或外部群聊。[企业微信官方 wecom-cli 仓库](https://github.com/WecomTeam/wecom-cli) 展示了统一办公 Skill 的标准做法：先做账号授权预检，再按业务域分发指令。在我们的配置守卫里，所有变更生效前都会经过四道顺序校验：

```text
WorkBuddy 运行配置（本地 Skill / MCP 连接器 / 企微长连接 / 5.0 迁移）
  ▼ [1] Skill 元数据与权限守卫：
  ├─ 校验 name 为小写 kebab-case，description 明确说明触发边界
  └─ 未标记 admin-trusted 的社区 Skill 禁挂 Bash / Shell 钩子 ─▶ 阻断（400）
  ▼ [2] 本地文件状态与凭据隔离：
  ├─ 规范化目标路径，拒绝 .. 穿越、绝对路径及 ~/.workbuddy/mcp.json / .ssh ─▶ 阻断（400）
  └─ 扫描 mcp.json 与配置文件，发现明文密钥而非 ${ENV_VAR} ─▶ 阻断（400）
  ▼ [3] 企微长连接与 wecom-unified 门控：
  ├─ 核对 CODEBUDDY_WECOM_BOT_ID 与 CODEBUDDY_WECOM_BOT_SECRET 环境变量
  ├─ 提醒先执行 wecom-cli auth show --status 检查授权态
  └─ send_external_message 外部写入必须开启人工审批门控 ─▶ 否则阻断（400）
  ▼ [4] 5.0 升级检查与本地乐观锁草稿：校验 WB-DESK-615 + baseRevision 后更新内存修订
```

把这四道防线拆开看，有三个最容易在实际使用中被忽略的细节：

第一，**`SKILL.md` 的 `allowed-tools` 不是装饰字段，而是最小权限边界**。如果一个技能的职责只是“分析 `./workspace/reports/` 下的销售表并输出草稿”，它就应该只拿 `Read` / `Grep` / `Glob`（最多加写草稿所需的限定 `Write`），绝对不该因为图省事随手填上 `Bash`。尤其是从外部社区源引入的 Skill，只要没有完成本地人工审计并显式开启 `admin-trusted`，规则层就必须默认拦截终端执行权和钩子脚本。

第二，**本地文件状态层必须配合路径白名单**。WorkBuddy 把状态与技能直接以 YAML 和 Markdown 落盘在 `.workbuddy/` 与 `.codebuddy/skills/` 下，极大提升了可观测性与可备份性；但正因为 Agent 能直接读写本地文件，路径归一化校验（拒绝 `./workspace/../../.ssh/id_ed25519` 或改写 `~/.workbuddy/mcp.json`）就成了绝对不能省的硬门禁。

第三，**企微远程控制要把“能连上”和“能外发”拆成两步**。通过 `CODEBUDDY_WECOM_BOT_ID` 和 `CODEBUDDY_WECOM_BOT_SECRET` 建立长连接后，确实无需公网 IP 就能在手机企微里唤醒本地桌面 Agent；而且安装 `WecomTeam/wecom-unified` 后还能串联消息、文档、表格、日程、会议、微盘等十余个办公域。但远程链路越顺畅，越要在工具调用前检查 `wecom-cli auth show --status`，并把**对外部联系人或群聊发消息、改日程这类不可逆写操作**锁在人工确认草稿之后。

## 最小可运行实现

示例源码把 WorkBuddy 四层契约常量、路径沙箱判定、脱敏配置预览与修订号草稿状态机放在 `demo/src/core.ts`，Vue 3 交互面板在 `demo/src/app.ts`。核心路径判定函数 `isPathInsideWorkspace` 会先归一化分隔符并拒绝绝对路径或家目录前缀，再逐段消解 `..`，确保最终路径严格落在 `./workspace/` 子树下且不触碰敏感配置：

```ts
export function isPathInsideWorkspace(rawPath: string): boolean {
  const normalized = rawPath.trim().replace(/\\/g, '/')
  if (!normalized || normalized.startsWith('/') || normalized.startsWith('~')) {
    return false
  }
  const cleanSegments: string[] = []
  for (const part of normalized.split('/')) {
    if (!part || part === '.') continue
    if (part === '..') {
      if (cleanSegments.length === 0) return false
      cleanSegments.pop()
      continue
    }
    cleanSegments.push(part)
  }
  if (cleanSegments.length < 2 || cleanSegments[0] !== 'workspace') {
    return false
  }
  const joined = cleanSegments.join('/')
  return !joined.includes('.ssh') && !joined.includes('.workbuddy/mcp.json')
}
```

而在配置草稿确认流里，`stageWorkBuddyDraft` 会拒绝任何存在阻断级错误（`verdict === 'blocked_400'`）的配置进入暂存；只有修复并复核后，才会生成带 `baseRevision` 的本地草稿 `WB-DRAFT-<rev>-<seq>`，随后 `confirmWorkBuddyDraft` 同步校对 `workspaceId`（`WB-DESK-615`）、`draftId` 与 `baseRevision`，把过期修订号或跨工作区提交挡在本地内存更新之外。

## 失败处理与真实环境边界

离线工作台用规则模拟了配置落盘前的常见风险，但在真实团队环境部署 WorkBuddy 与企业微信开放能力时，还需要在操作系统与企业后台补齐相应的运行期防线：

| 异常与风险场景 | 演示工作台处理方式 | 真实生产接入必须补齐的防线 |
| --- | --- | --- |
| 未信任社区 Skill 申请 `Bash` | 拦截 `blocked_400` 并一键剔除 `Bash` 与钩子 | 启用客户端沙箱与人工代码审查，仅对内部签名技能开白名单 |
| `../` 或 `~/.workbuddy/` 路径逃逸 | 路径归一化校验拦截越界路径 | 在系统文件工具层做 `realpath` 解析，防符号链接绕过目录限制 |
| 配置文件写入明文密钥 | 拦截并输出 `<REDACTED_PLAINTEXT_BLOCKED>` | 使用系统钥匙串、环境变量注入或企业 Vault，并加 Git Pre-commit 扫描 |
| 企微长连接缺环境变量或跳检 | 提示补齐 `CODEBUDDY_WECOM_BOT_ID/SECRET` 与 `auth` 状态 | 按员工角色收窄企业微信应用可见范围，并留存机器人调用审计日志 |
| 远程触发外部消息未审批 | 拦截 `send_external_message` 无审批写入 | 所有跨部门通知、群发与文件外分享先落草稿，在桌面或企微卡片二次确认 |
| WorkBuddy Code 5.0 升级丢配置 | 触发升级前备份 `mcp.json` 与全局 Skills 提醒 | 把 `.workbuddy/` 与团队共享 Skill 纳入版本库（排除本地凭据文件） |

## 验证成功与失败路径

打开 Vue 交互工作台后，可以依次切换顶部 6 组预设剧本核验放行与阻断分支：

1. **桌面工作台与企微合规放行（剧本 1、3）**：`weekly-sales-audit` 仅申请 `Read/Grep/Glob`、路径落在 `./workspace/reports/q4-summary.md`、MCP 使用 `${TAPD_API_TOKEN}`；企微模式下注入双环境变量、开启 `wecom-cli auth show --status` 预检并勾选外部写操作人工审批，均直接通过。
2. **社区 Skill 越权、路径穿越与企微无审批阻断（剧本 2、4、6）**：未信任社区技能申请 `Bash` 并试图改写 `~/.workbuddy/mcp.json` 与明文密钥、企微缺少长连接环境变量且无审批外发消息、以及 `./workspace/../../.ssh/id_ed25519` 路径穿越，都会被规则引擎拦下并给出具体违例条目。
3. **5.0 升级提醒与草稿乐观锁流转（剧本 5 与修复流程）**：切换到剧本 5 可观察未备份本地 `mcp.json` 的迁移提醒；切回任意阻断剧本点击「一键应用推荐修复」，再点击「生成本地配置草稿」与「确认采纳草稿（rev + 1）」，可验证工作区 `WB-DESK-615` 从 `rev 1` 递增至 `rev 2`，最后点击「模拟过期修订号提交」可验证 `409` 版本锁拦截。

在 `demo/` 目录下运行以下离线命令可完成依赖安装、TypeScript 类型检查、12 项单元测试与构建（需要 Node.js 20+）：

```sh
npm ci --offline --ignore-scripts
./node_modules/.bin/tsc --noEmit
node build.mjs --test
node build.mjs
```

## 还可以怎么扩展

如果你想把这套思路真正用进日常研发或职能团队的 WorkBuddy 工作流里，下一步最值得做两件事：**第一，建一份团队共享的 `.codebuddy/skills/` 模板仓库**——把高频报表核对、周报整理、代码预检拆成独立 `SKILL.md`，在 PR 合并阶段就用类似上面的规则脚本强制检查 `allowed-tools` 与路径约束；**第二，给企业微信 `wecom-unified` 接入加一层“只读优先、写入出草稿”的团队规范**——日常让远程机器人先查日程、汇总待办和定位微盘文档，凡是涉及对外发信或批量改表，一律先生成本地确认摘要再由本人点下确认键。
