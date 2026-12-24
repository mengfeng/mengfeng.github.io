把模型从“请求—响应”的文字聊天，升级成浏览器里能听、能看、能随时插嘴的**实时语音和视频 Agent**，开发团队最先感受到的往往不是低延迟的丝滑，而是三类在普通 HTTP 接口上几乎没遇到过的线上事故：

第一类是**浏览器直连把主密钥直接发进前端，或者会话中途改参数直接报错**——为了省去服务端中转音频流的延迟，直接把长期 API Key 塞进前端 WebRTC / WebSocket 初始化请求，或是连接建立后顺手用 `session.update` 热切换模型或已发声后的声线；第二类是**“一插嘴就串台、甚至上下文出现幻觉”**——模型生成音频的速度远快于人耳播放速度，用户中途开口打断（Barge-in）时，自建 WebSocket 客户端如果只停播却忘了清空缓冲队列、忘了按真实播放进度回传 `conversation.item.truncate`，模型就会以为用户已经听完了整段还没播出的下半句，更糟的是如果估算的 `audio_end_ms` 大于音频总时长，服务端还会直接报错；第三类是**“开着视频聊两分钟就莫名断连，或者后台异步查完工具突然乱插话”**——不了解 128k 实时窗口在音视频流下的消耗速度、漏接服务端 `GoAway` 预警前的续传句柄，或者在异步工具刚被取消后把过期结果又回填进会话。

本文对照 OpenAI Realtime API 与 Google Gemini Live API 官方文档，拆解两者在前端短期鉴权、会话时长与窗口压缩、打断毫秒级截断、异步工具调度及 `GoAway` 续传上的核心契约差异，并用 Vue 3 + TypeScript 实现一个完全离线的实时音视频会话四道守卫与策略草稿工作台。[OpenAI Realtime API 指南](https://developers.openai.com/api/docs/guides/realtime) · [Google Gemini Live API 指南](https://ai.google.dev/gemini-api/docs/live) · [Gemini Live 会话管理与压缩续传](https://ai.google.dev/gemini-api/docs/live-session) · [Gemini Live 工具调用规范](https://ai.google.dev/gemini-api/docs/live-tools) · [Gemini 临时令牌文档](https://ai.google.dev/gemini-api/docs/ephemeral-tokens) 文中虚构工作区 `LIVE-GUARD-623` 与会话 `SESSION-LIVE-623` 全部运行在本地内存规则引擎与预设模拟参数上，不建立真实 WebRTC 或 WebSocket 连接，不打开浏览器麦克风或摄像头，也不调用真实在线模型接口或读取任何 API 密钥。

[打开 Vue 守卫工作台](/examples/realtime-voice-video-barge-in-session-guard/) · [下载完整源码](/examples/realtime-voice-video-barge-in-session-guard/source.zip)

![手绘圆滚滚的青色小机器人戴着黄铜边耳机坐在阳光木桌前，桌上放着电容麦克风、玻璃罩沙漏与装着翡翠令牌珠的黄铜密钥盒，机器人一手握着黄铜秒表，一手用纸艺剪刀轻触铜色磁带盘。](/images/realtime-voice-video-barge-in-session-guard/cover.webp)

*图 1　实时音视频 Agent 四道守卫隐喻：黄铜秒表与纸艺剪刀轻触铜色磁带盘对应 WebSocket 打断时的毫秒级 `audio_end_ms` 播放截断同步，桌上玻璃罩沙漏与装着翡翠令牌珠的密钥盒则对应短期 Ephemeral Token 鉴权隔离与 `GoAway` 会话无缝续传。*

## OpenAI Realtime 与 Gemini Live 的核心契约差异

虽然 OpenAI Realtime（包括 `gpt-realtime` 与支持全双工视频屏幕共享的 `gpt-live-1.2`）和 Google Gemini Live（`gemini-live-1` 等双向流式模型）都围绕“低延迟双向流 + 随时打断 + 异步工具调用”设计，但在鉴权端点、传输托管职责与会话寿命限制上有明显分工，把一套逻辑硬套在另一套上最容易踩坑：

| 对比维度 | OpenAI Realtime API | Google Gemini Live API | 工程接入约束 |
| --- | --- | --- | --- |
| 浏览器短期鉴权 | 后端调 `POST /v1/realtime/client_secrets` 签发临时密钥，WebRTC 走 `/v1/realtime/calls` | 后端调 `/v1beta/auth_tokens` 签发 Ephemeral Token 直连 `BidiGenerateContent` | 严禁把主密钥放进前端；须收敛过期时间与单令牌可用次数 |
| 打断与播放截断 | WebRTC 由服务端自动截断未播轨道；WebSocket 须自停播并发 `conversation.item.truncate` | 服务端下发 `interrupted` 与 `toolCallCancellation` 信号，客户端清缓冲停播 | WebSocket 模式下 `audio_end_ms` 必须落在 `[0, generatedAudioMs]` 区间内 |
| 会话寿命与窗口 | 单个 Realtime 会话最长 60 分钟；`session.update` 不可热换 `model` 或发声后改 `voice` | 128k 窗口无压缩时纯音频约 15 分钟、音视频约 2 分钟；连接到期前发 `GoAway` | 长会话须开启 `contextWindowCompression`，并在断连前凭 `sessionResumption` 续传 |
| 异步工具调度 | 通过对话项回填函数输出并控制响应触发 | 声明 `NON_BLOCKING` 后可在 `FunctionResponse` 中指定 `SILENT`、`WHEN_IDLE` 或 `INTERRUPT` | 并非所有思考/预览变体都支持显式 `scheduling`，混传会直接报 WebSocket 错误 |

这里最反直觉的是两件事。第一件是**音频生成速率与播放速率的剪刀差**：模型在服务端吐出一段 4 秒的回复可能只花 400 毫秒，如果用户听到第 1.5 秒时插嘴打断，客户端停播本地声卡却不告诉服务端截断到 `1500 ms`，服务端上下文里依然保留着后面 2.5 秒的文字逐字稿，下一轮模型就会顺着“用户根本没听到的结论”往下聊。第二件是**音视频场景下的 128k 上下文黑洞**：按 Gemini Live 文档，音频输入约每秒 25 tokens（每分钟约 1,500 tokens），一旦叠加连续视频帧输入，未开启 `contextWindowCompression` 的音视频会话往往不到 2 分钟就会顶满 128k 上下文被强制断开。

## 建立直连与处理回合前必须串联的四道守卫

为了避免前端音视频直连沦为“密钥裸奔 + 插嘴串台 + 两分钟掉线”，可以在客户端与信令层之间串联四道顺序守卫：

```text
前端发起 Realtime / Live 会话建连或处理回合事件
  ▼ [1] 鉴权隔离与会话上限：
  ├─ 使用硬编码主密钥或混用 client_secrets / auth_tokens ─▶ 阻断
  ├─ OpenAI session.update 尝试热换 model 或发声后改 voice ─▶ 阻断
  ├─ OpenAI 计划时长 > 60 min 或 Gemini 未开压缩超 15 min / 2 min ─▶ 阻断
  └─ 令牌 TTL > 600s 或音视频抽帧 > 2 FPS ─▶ 发出预算与权限收敛预警
  ▼ [2] 打断与播放毫秒同步（Barge-in）：
  ├─ 发生打断但 WebSocket 未清空本地播放缓冲 ─▶ 阻断（防双声串台）
  ├─ playedAudioMs < 0 或 > generatedAudioMs ─▶ 阻断（防服务端拒收报错）
  ├─ OpenAI WebSocket 未发送 conversation.item.truncate ─▶ 阻断（防上下文幻觉）
  └─ 未发送 response.cancel 停止在途流 ─▶ 发出带宽浪费预警
  ▼ [3] 异步工具调度与高危门控：
  ├─ Gemini 传 scheduling 却未声明 NON_BLOCKING 或模型不支持 ─▶ 阻断
  ├─ 工具 ID 已在 toolCallCancellation 列表却仍试图回填结果 ─▶ 阻断
  └─ send_notification / charge_payment 未获人工明确批准 ─▶ 阻断
  ▼ [4] GoAway 续传与音视频隐私边界：
  ├─ 浏览器采集缺显式授权或界面无可见录制指示灯 ─▶ 阻断
  └─ 收到 GoAway 却未保存 sessionResumptionUpdate.newHandle 或句柄超 120 分钟 ─▶ 阻断
```

这四道守卫把最容易被忽略的边界提前暴露在本地：只要出现任何一项阻断，执行器就拒绝发起连接或拒绝回放该回合事件，也不会把不合规配置写入会话策略。

## 最小可运行实现

示例将打断毫秒对齐校验 `evaluateBargeInSync`、窗口预算估算 `estimateWindowBudget`、四道守卫核心函数 `auditLiveSession`、一键推荐修复 `buildRecommendedFix` 以及乐观锁本地策略草稿状态机全部收敛在 `demo/src/core.ts` 中，前端交互由 `demo/src/app.ts` 通过 Vue 3 驱动。其中打断校验与窗口预算的核心实现如下：

```ts
export function evaluateBargeInSync(input: LiveAuditInput): BargeInSyncResult {
  const unplayedAudioMs = Math.max(0, input.generatedAudioMs - input.playedAudioMs)
  const outOfBounds = input.playedAudioMs < 0 || input.playedAudioMs > input.generatedAudioMs
  const autoManagedByWebRTC = input.provider === 'openai' && input.transport === 'webrtc'
  return { unplayedAudioMs, outOfBounds, autoManagedByWebRTC }
}

export function estimateWindowBudget(input: LiveAuditInput): WindowBudgetResult {
  const audioTokensPerMin = 1500
  const videoTokensPerMin =
    input.mediaMode === 'audio_video' ? Math.round(Math.max(0, input.videoFrameFps) * 15480) : 0
  const estimatedTokens = Math.round(
    (audioTokensPerMin + videoTokensPerMin) * Math.max(0, input.plannedDurationMinutes),
  )
  const contextCeiling = 128000
  const exceedsUncompressedLimit =
    input.provider === 'gemini' &&
    !input.contextWindowCompressionEnabled &&
    ((input.mediaMode === 'audio_only' && input.plannedDurationMinutes > 15) ||
      (input.mediaMode === 'audio_video' && input.plannedDurationMinutes > 2))

  return {
    audioTokensPerMin,
    videoTokensPerMin,
    estimatedTokens,
    contextCeiling,
    exceedsUncompressedLimit,
  }
}
```

在 `demo/src/app.ts` 中，你可以切换 6 组预设剧本，实时观察第 1 到第 4 道守卫的诊断状态与脱敏后的会话建立/截断/续传载荷预览；点击“一键应用推荐修复”后，规则引擎会自动补齐对应的 `client_secrets` / `auth_tokens`、清空播放队列、对齐 `audio_end_ms`、开启 `contextWindowCompression` 并切换 `NON_BLOCKING` 声明，使所有阻断归零；随后可通过“暂存会话策略草稿”与“确认采纳（rev + 1）”在本地内存中演练乐观锁状态流转，并刻意触发一次 `409 Conflict` 过期修订号提交验证并发保护。

## 失败处理与能力边界

实时音视频场景下，除了接口返回码本身，工程上还有四条必须守住的边界：

1. **演示范围与真实调用边界**：本工作台全部计算都在离线内存完成，预设剧本中的 `generatedAudioMs`、`playedAudioMs` 与 `GoAway` 预警均属演示参数，未采集真实音频流，也不代表真实网络抖动下的端到端延迟测量值。
2. **WebRTC 与 WebSocket 的职责分离**：OpenAI Realtime 官方明确区分两条传输链路——WebRTC 适合浏览器直连，因为服务端托管输出轨道并在用户插嘴时自动完成截断；一旦因为私有代理或自定义降噪需要退回 WebSocket 自管播放队列，就必须自己承担“停播清空 + `audio_end_ms` 精确上报 + `response.cancel`”的三步同步责任。
3. **高危动作不能单靠语音识别放行**：真实麦克风环境下存在背景人声、回声串扰与同音误识别风险，涉及对外发送通知（`send_notification`）或资金操作（`charge_payment`）时，必须通过屏幕上的二次确认控件完成人工授权，不能仅靠模型口头听懂了就自动落库。
4. **音视频采集的显式透明性**：在浏览器打开麦克风、摄像头或屏幕共享轨道前，必须由用户主动触发授权，并在界面持续保留可见的采集状态灯与一键静音/断流入口，避免页面切后台后仍静默上传画面与音频。

## 离线验证与独立构建结果

为验证核心规则、边界拦截与构建一致性，我在离线环境下执行了 TypeScript 类型检查（`tsc --noEmit`）、12 项 Node 内置测试（`node build.mjs --test`）以及打包构建（`node build.mjs`），覆盖以下成功与失败路径：

- **毫秒截断与越界拦截**：核对 `evaluateBargeInSync` 对未播出毫秒的计算；在 WebSocket 剧本中验证未清播放队列、缺少 `conversation.item.truncate` 与 `audio_end_ms` 大于 `generatedAudioMs` 全部被阻断。
- **鉴权隔离与会话上限**：验证浏览器硬编码主密钥、`client_secrets` 与 `auth_tokens` 混用、OpenAI `session.update` 违规修改不可变字段、OpenAI 超 60 分钟以及 Gemini 未开压缩超 15 分钟纯音频 / 2 分钟音视频硬限均被精确拦下。
- **异步工具与续传门控**：验证 Gemini 传 `scheduling` 却漏声明 `NON_BLOCKING`、思考/预览模型不支持 `scheduling`、回填已被 `toolCallCancellation` 取消的调用 ID、高危语音动作缺人工确认、`GoAway` 漏接续传句柄或句柄超 120 分钟过期，以及缺少采集授权与指示灯时均被拦截。
- **一键修复与状态机校验**：验证全部 6 组预设剧本经 `buildRecommendedFix` 修复后阻断数归零；乐观锁草稿状态机正确拦截阻断态暂存（400）、跨工作区写入（403）和过期修订号提交（409），并通过 5 项接入就绪度自检器。
- **独立源码包重建**：将 `source.zip` 解压到全新临时目录，离线安装依赖并重新构建出的 `app.js` 与工作区草稿产物 SHA-256 完全一致。

## 向真实业务扩展

把这套离线守卫演进为真实生产可用的语音/视频 Agent 前端架构时，通常只需顺着四步接入：第一步，在后端 API 网关实现短期凭证签发接口，按当前登录用户身份严格限制 `client_secrets` / `auth_tokens` 的单次 TTL 与 `uses` 次数，并把系统 Prompt 和敏感业务工具定义留在服务端；第二步，在前端封装统一的 `RealtimeSessionController`，按当前链路（WebRTC 还是 WebSocket）自动决定由谁发送 `conversation.item.truncate`，并用 `AudioContext.currentTime` 与播放节点偏移精确追踪 `audio_end_ms`；第三步，为服务端 `GoAway` 和连接断开事件建立双令牌热切换队列，确保在旧连接关闭前拿着最新的 `sessionResumptionUpdate.newHandle` 静默接续；第四步，将本地内存的草稿确认流替换成真实接口，所有写操作先生成可见预览卡片，等用户点击确认后再提交执行。
