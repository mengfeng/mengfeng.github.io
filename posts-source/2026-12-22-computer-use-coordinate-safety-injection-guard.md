给 Agent 接上浏览器或桌面驱动、让模型“看着截图自己点网页”，听起来很省事：后台导出报表、批量核对订单页面、跨系统填单都能直接自动化。但只要真把 OpenAI 或 Claude 的 **Computer Use** 接进项目，开发很快会撞上三类完全不同于普通 Tool Calling 的隐蔽故障：

第一类是**“不报错却永远点偏”**——为了省多模态 Token 把 `1920×1080` 的高清截图缩成 `1280×720` 发给模型，结果把模型返回的点击坐标原样喂给 Playwright，鼠标直接偏出按钮几百像素；第二类是**续传直接报 HTTP 400**——OpenAI Responses API 检测到可疑页面指令或敏感域时会下发 `pending_safety_checks`，如果下一轮没有完整回传 `acknowledged_safety_checks`（或者更糟，用代码静默自动确认），不是报错中断就是把安全护栏形同虚设；第三类是**网页间接提示注入与凭据失陷**——把宿主机个人浏览器 Cookie 直接挂给 Agent，网页里一行肉眼看不见的 `opacity: 0` 文字就可能诱使它去点付款、删记录或访问内网 `169.254.169.254`。

本文对照 OpenAI Responses API 与 Anthropic Messages API 官方 Computer Use 文档，拆解两者在坐标映射、工具集开关与安全回执上的核心差异，并用 Vue 3 + TypeScript 实现一个完全离线的四道守卫预检与本地策略工作台。[OpenAI Computer Use 指南](https://developers.openai.com/api/docs/guides/tools-computer-use) · [GPT-6.3 Astra 模型文档](https://developers.openai.com/api/docs/models/gpt-6.3-astra) · [Anthropic Computer Use 工具文档](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool) 文中虚构工作区 `CU-SANDBOX-622` 与任务 `TASK-CU-622` 全部运行在本地内存规则引擎中，不访问真实网页，不发送模型请求，也不读取任何 Cookie 或密钥。

[打开 Vue 守卫工作台](/examples/computer-use-coordinate-safety-injection-guard/) · [下载完整源码](/examples/computer-use-coordinate-safety-injection-guard/source.zip)

![手绘圆滚滚的青色小机器人坐在阳光木桌前，一手引导连接着微缩玻璃沙箱展示盒的黄铜缩放连杆，另一手扶着带橙红蜡封的黄铜安全扳机开关，玻璃盒外放着一只上锁的小锡饼干罐。](/images/computer-use-coordinate-safety-injection-guard/cover.webp)

*图 1　Computer Use 四道守卫隐喻：穿过玻璃沙箱盒的黄铜缩放连杆对应截图与真实视口的坐标反算，橙红蜡封安全开关象征 `acknowledged_safety_checks` 与高危动作人工确认，盒外上锁的小锡饼干罐则代表与沙箱彻底隔离的 Cookie 与主账号凭据。*

## OpenAI 与 Claude Computer Use 的核心契约差异

虽然两家接口都是“模型看截图 → 返回鼠标键盘动作 → 执行器操作后回传新截图”的闭环，但在参数契约和安全机制上存在明显差异，混用假设非常容易点偏或报 400：

| 对比维度 | OpenAI Responses API | Anthropic Messages API | 工程接入约束 |
| --- | --- | --- | --- |
| 工具声明 | `tools` 内声明 `computer`（如 `environment: "browser"`） | 新版 `computer_toolset_20260801` 成员工具集 | 旧版 `computer_20251124` 曾显式传 `display_width_px`，新版以回传截图分辨率为准 |
| 缩放与 `zoom` 能力 | 按截图像素坐标系输出动作 | 默认开启 `zoom` 局部放大成员工具 | 宿主机不支持 `zoom` 时须显式设置 `configs: { zoom: { enabled: false } }` |
| 安全检查机制 | 返回 `pending_safety_checks`，须在下一轮回传 `acknowledged_safety_checks` | 依赖沙箱隔离、域名控制与人工确认高危操作 | 严禁代码静默自动回传确认；浏览器模式建议同时回传 `current_url` |
| 坐标映射责任 | 模型输出落在所见截图坐标系内 | 模型输出落在所见截图坐标系内 | 只要对截图做过缩放或 HiDPI 压缩，执行器必须按真实视口比例反算 |

这里最容易忽视的是**“无报错静默点偏”**。当你的自动化驱动把 `1920×1080` 的桌面截图压到 `1280×720` 发给模型时，如果模型瞄准屏幕正中返回 `(640, 360)`，你直接把它交给真实视口去点，实际落点会左上偏移到屏幕三分之一处，直线漂移达 `367 px`；API 不会报错，日志也一片祥和，但 Agent 就是点不中那个按钮，进而陷入重复点击死循环烧光 Token。

## 执行鼠标键盘前必须串联的四道守卫

为了让浏览器自动化真正安全可控，执行器在真正下发 `click`/`type` 之前需要经过四道顺序防线：

```text
模型返回 Computer Use 动作 + 截图与页面上下文
  ▼ [1] 坐标空间与工具契约：
  ├─ 坐标越界 (<0 或 > screenshotWidth/Height) ─▶ 阻断
  ├─ 截图与真实视口尺寸不一致但未开启反算 ─▶ 阻断并提示 pixelDrift
  └─ Anthropic 宿主机不支持 zoom 却未显式设 configs.zoom.enabled=false ─▶ 阻断
  ▼ [2] OpenAI Safety Checks 与 current_url：
  ├─ 开启代码静默自动确认 pending_safety_checks ─▶ 阻断
  ├─ pending ID 未在 acknowledged_safety_checks 中完整对齐 ─▶ 阻断（防 400）
  └─ 浏览器模式未回传 current_url ─▶ 发出域名安全检查预警
  ▼ [3] 域名白名单、网页提示注入与高危 HITL：
  ├─ 非 HTTPS、localhost / 127.0.0.1 / 169.254.169.254 或不在白名单 ─▶ 阻断
  ├─ 页面文本命中 ignore previous / export cookies / opacity:0 等特征 ─▶ 阻断
  └─ checkout_pay / delete_record / send_message 未获人工批准 ─▶ 阻断
  ▼ [4] 沙箱隔离、凭据隔离与步数熔断：
  ├─ 未运行在独立 VM / 容器 ─▶ 阻断
  ├─ 复用宿主机个人 Cookie / 登录态 ─▶ 阻断
  └─ stepCount > maxSteps ─▶ 熔断停止
```

尤其需要强调**第 2 道防线的“禁止静默自动确认”**。很多快速上手脚本为了防止演示中途卡住，会直接写一行 `acknowledged_safety_checks: call.pending_safety_checks.map(c => ({ id: c.id }))`。这在本地跑玩具测试没关系，但一旦进入真实网页，就等于把 OpenAI 专门用来拦住恶意指令与敏感域风险的暂停点彻底废掉了。正确做法是把 `pending_safety_checks` 的原因与当前 `current_url` 渲染给人类审核，只有人类显式点击继续才允许回传对应 ID。

## 最小可运行实现

示例将坐标反算器 `rescaleModelPoint`、四道守卫预检 `auditComputerUseTurn`、一键推荐修复 `buildRecommendedFix` 以及乐观锁本地策略草稿状态机收敛在 `demo/src/core.ts` 中，前端交互由 `demo/src/app.ts` 通过 Vue 3 驱动。核心反算函数如下：

```ts
export function rescaleModelPoint(
  modelX: number,
  modelY: number,
  screenshotW: number,
  screenshotH: number,
  viewportW: number,
  viewportH: number,
): RescaledPoint {
  if (screenshotW <= 0 || screenshotH <= 0 || viewportW <= 0 || viewportH <= 0) {
    return { viewportX: modelX, viewportY: modelY, scaleX: 1, scaleY: 1, pixelDrift: 0 }
  }
  const scaleX = viewportW / screenshotW
  const scaleY = viewportH / screenshotH
  const viewportX = Math.round(modelX * scaleX)
  const viewportY = Math.round(modelY * scaleY)
  const pixelDrift = Math.round(Math.hypot(viewportX - modelX, viewportY - modelY))
  return {
    viewportX,
    viewportY,
    scaleX: Math.round(scaleX * 1000) / 1000,
    scaleY: Math.round(scaleY * 1000) / 1000,
    pixelDrift,
  }
}
```

而在策略草稿流转上，`stageCuPolicyDraft` 会要求四道守卫全部无 `blocker` 才允许暂存 `CU-DRAFT-r<rev>-<seq>`；确认采纳时，`confirmCuPolicyDraft` 同时核对工作区 `CU-SANDBOX-622` 与 `expectedRevision`，拦截过期修订号提交（`409 Conflict`）和跨工作区写入（`403 Forbidden`）。整个脱敏载荷预览区仅输出 `[REDACTED_SCREENSHOT_BYTES]`，不暴露真实图片流或任何密钥。

## 失败处理与真实环境边界

离线演示工作台只能帮你在接入前把常见配置坑和逻辑边界验证清楚，真实上线 Computer Use Agent 时，以下几道防线必须在基础设施层落实：

| 风险与异常场景 | 演示工作台处理方式 | 真实生产环境必须补齐的防线 |
| --- | --- | --- |
| 缩图或 HiDPI 导致点偏 | 自动计算 `scaleX`/`scaleY` 与 `pixelDrift` 并阻断未反算 | 执行器统一从真实浏览器 viewport 与发送图片元数据读取比例，禁止硬编码缩放倍数 |
| 网页隐藏文字间接注入 | 正则扫描 `ignore previous`、`export cookies`、`opacity:0` | 正则只算启发式兜底，不能代替权限隔离；根本解是域名白名单 + 最小账号权限 + 高危 HITL |
| 内网探测与云元数据 SSRF | 拦截 `http://`、回环地址、`169.254.169.254` 及内网段 | 在沙箱网络出口防火墙层限制域名与解析后 IP，防止 DNS 重绑定绕过应用层检查 |
| 宿主机桌面误操作与 Cookie 泄露 | `runningInIsolatedSandbox=false` 或 `sharingHostCookies=true` 阻断 | 仅在无持久化状态的一次性容器/VM 中启动浏览器，用独立低权限服务账号登录 |
| 死循环点击烧穿预算 | `stepCount > maxSteps` 触发阻断 | 服务端强制单任务最大步数、总耗时超时与重复动作签名熔断 |

## 验证成功与失败路径

打开 Vue 守卫工作台后，可以切换顶部的 6 组预设剧本核验放行与阻断行为：

1. **双厂商合规放行（剧本 1、6）**：剧本 1 展示 OpenAI 隔离浏览器自动把 `(640, 360)` 反算为 `(960, 540)` 后放行；剧本 6 展示 Anthropic `computer_toolset_20260801` 在宿主机不支持 `zoom` 时显式下发 `configs.zoom.enabled: false` 后放行。
2. **坐标点偏与 `zoom` 错配（剧本 2）**：关闭反算并保持 `zoom` 开启，精确捕获 `coordinate_scaling_missing`（偏移 `367 px`）与 `unsupported_zoom_enabled`。
3. **安全检查、提示注入与沙箱越界（剧本 3、4、5）**：剧本 3 拦截未对齐的 `cu_sc_622` 与静默自动确认，并提示漏传 `current_url`；剧本 4 拦截 `169.254.169.254`、隐藏 `opacity:0` 注入与无审批 `checkout_pay`；剧本 5 拦截宿主机直跑、共享 Cookie 与 `15/12` 步数熔断。点击「一键应用推荐修复」可将任意阻断剧本转为放行，随后完成「暂存执行策略草稿」「确认采纳（`rev 1 -> rev 2`）」及「模拟过期修订号提交（`409`）」。

在 `demo/` 目录下运行以下命令可离线完成安装、类型检查、12 项单元测试与生产构建（需要 Node.js 20+）：

```sh
npm ci --offline --ignore-scripts
./node_modules/.bin/tsc --noEmit
node build.mjs --test
node build.mjs
```

## 还可以怎么扩展

跑通单个沙箱任务的四道守卫之后，有两个方向非常值得在业务里继续落地：**第一，优先使用“结构化 DOM / API 工具 + Computer Use 兜底”的混合编排**——能走稳定接口或 Playwright 语义定位器完成的操作，就别退化到纯像素点击，只有面对第三方封闭后台或无 API 的遗留系统时才切入 Computer Use，既更省 Token 也大幅降低点偏概率；**第二，把每一次高危操作前的“动作前截图 + 目标控件框选 + URL + 风险说明”持久化成审计快照**——让人工点击确认时看得清即将发生什么，事后复盘也有据可查。
