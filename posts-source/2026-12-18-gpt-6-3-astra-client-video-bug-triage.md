在前端业务系统里排查“用户点完按钮卡死、报错提示音一闪而过”这类偶发缺陷时，客服或测试团队常常会发来一段十几秒的桌面录屏。过去要把这段视频交给模型分析，工程上只有两条路：要么提前用 FFmpeg 按固定 `1 fps` 把整段视频切成长长的图片列表塞进多模态请求——既浪费大量无效帧 Token，又丢掉了报错瞬间的声轨线索；要么把包含客户表单信息或内部后台界面的原始录屏整包上传到模型平台。

OpenAI 最新旗舰模型 **GPT-6.3 Astra**（API 模型标识 `gpt-6.3-astra`）在 Responses API 中引入了原生的 **`video_read`** 视频理解工具，而且当前只有 `gpt-6.3-astra` 支持这项能力。[GPT-6.3 Astra 模型文档](https://developers.openai.com/api/docs/models/gpt-6.3-astra) · [OpenAI 视频理解指南](https://developers.openai.com/api/docs/guides/tools-video-understanding) 它最有工程价值的设计在于允许模型以 Agent 的方式按需局部读取视频，并且把执行模式拆成两种：`execution: "server"`（通过 Files API 上传后由平台托管读取）与 **`execution: "client"`**（原视频始终留在你自己的存储或本地服务里，模型每次通过 `video_read_call` 点名索要某几秒的帧和音轨）。

本文围绕虚构工作区 `VIDEO-TRIAGE-618`、录屏 `checkout-bug-618` 与缺陷单 `BUG-618`，拆解如何基于 `execution: "client"` 构建前端录屏 Bug 排查循环，把官方要求的四道契约、负载与状态链守卫做进 Vue 3 + TypeScript 离线工作台。[OpenAI Python SDK 客户端视频示例](https://github.com/openai/openai-python/tree/main/examples/responses/client_side_video_understanding) · [OpenAI 音频理解文档](https://developers.openai.com/api/docs/guides/audio-understanding) 文中所有录屏元数据、抽帧回执与缺陷单确认均在本地规则引擎运行，不向 OpenAI 发送真实请求，也不读取或提交 API 密钥。

[打开 Vue 交互示例](/examples/gpt-6-3-astra-client-video-bug-triage/) · [下载完整源码](/examples/gpt-6-3-astra-client-video-bug-triage/source.zip)

![手绘圆滚滚的青色小机器人坐在阳光木桌剪辑台前，举着黄铜放大镜和胶片剪刀检查发光看片台上的四帧高亮胶片，左侧木质带锁玻璃保险箱里封存着一卷未外传的胶片卷轴，右侧放着黄铜声学喇叭与橙色蜡封铜罐。](/images/gpt-6-3-astra-client-video-bug-triage/cover.webp)

*图 1　客户端无上传视频排查隐喻：左侧上锁玻璃保险箱内的胶片卷轴象征 `execution: "client"` 下原始录屏留在本地存储，看片台上的四帧胶片对应 `video_read_call` 按区间与 FPS 精准抽帧，右侧黄铜声学喇叭代表按需抽取的 WAV/M4A 音轨片段。*

## 为什么客户端无上传循环适合前端录屏排查

前几天我们在[上一篇关于 GPT-6.3 Astra 的迁移拆解](/2026/12/13/gpt-6-3-astra-multimodal-persistent-mode/)里提到过，`gpt-6.3-astra` 原生支持音视频感知，但如果你要排查的是一段包含客户订单号、真实邮箱或内部运营看板的录屏，直接用 `execution: "server"` 把整段 MP4 通过 Files API（`purpose: "user_data"`）传上云端，往往会撞上数据合规或区域存储限制。

把 `tools` 与 `input_video_reference` 同时设为 `execution: "client"` 之后，模型不再拿到整份原视频文件，而是走一套类似函数调用的按需读取循环：

| 对比维度 | 托管读取 (`execution: "server"`) | 客户端无上传 (`execution: "client"`) | 工程选型约束 |
| --- | --- | --- | --- |
| 视频引用方式 | Files API 上传（`purpose: "user_data"`），传 `file_id` | 保留在自有存储或本地服务，传应用自定 `video_id` | `tools` 与 `input_video_reference` 的 `execution` 必须完全一致 |
| 模型调用行为 | 单次请求内在服务端自动读取并给出结果 | 模型返回 `video_metadata_call` 或 `video_read_call`，应用抽帧后回传 | 需在应用侧实现媒体元数据与片段抽取循环 |
| 隐私与敏感区 | 整份视频先上传至 OpenAI Files 存储 | 仅按模型点名的时间窗裁剪并回传必要帧与短音轨 | 可在回传前利用 `frames.crop` 仅截取报错弹窗区域 |
| 传输与体积限制 | 受 Files API 上传与服务端临时副本生命周期约束 | 单图编码前 `<= 50 MiB`、单音频 `<= 50 MiB`、整请求 inline `< 512 MiB` | 多轮回放的历史帧与音频全部计入 512 MiB 与 64 MiB 音频上限 |

实际排查一段 18 秒的结账页卡死录屏时，模型通常会先发一次元数据请求确认时长、分辨率与是否有音轨，我们返回 `video_metadata_call_output`（例如 `duration_seconds: 18`、`width: 1920`、`height: 1080`、`source_fps: 30`、`has_audio: true`）。接着模型发现第 1 秒到第 3 秒用户点击结算按钮后页面无响应，就会下发一个 `video_read_call`：`start_seconds: 1`、`end_seconds: 3`、`modalities: ["frames", "audio"]`、`frames: { fps: 2, size: { width: 768, height: 432 } }`、`compression: 0.05`。客户端只切出这 2 秒里的 4 帧和 2 秒 WAV 音轨，比整段 18 秒 30fps 视频省下了绝大部分 Token 和带宽。

## 客户端循环与四道必须守住的契约防线

然而把 `video_read` 接进真实前端排障工具时，最容易出问题的恰恰是客户端自己拼出来的 `video_read_call_output` 和多轮状态链。对照 OpenAI 官方文档，我在示例网关层串联了四道发包前守卫：

```text
客户端视频排查请求 + video_read_call_output
  ▼ [1] 模型与执行模式契约：
  ├─ model ≠ "gpt-6.3-astra" ─▶ 拦截（仅 6.3 Astra 支持 video_read）
  ├─ tools.execution ≠ input_video_reference.execution ─▶ 拦截
  └─ client 缺 video_id，或 server 缺 file_id / purpose ≠ "user_data" ─▶ 拦截
  ▼ [2] 客户端抽帧、裁剪、音轨与降级规范：
  ├─ 帧时间戳未严格递增，或 >= min(end_seconds, duration_seconds) ─▶ 越界拦截
  ├─ frames.crop 超出源像素尺寸，或先缩放到 frames.size 再裁剪 ─▶ 拦截
  ├─ 回放丢弃 compression 值、静音视频附带 audio、音频格式非 WAV/M4A 或 < 12.5ms ─▶ 拦截
  └─ 不可用媒体降级 output 缺失原 call_id / status:"completed"，或泄露路径/FFmpeg 报错 ─▶ 拦截
  ▼ [3] 负载硬限、64 MiB 音频帽与状态链顺序：
  ├─ 单图 > 50 MiB / 单音频 > 50 MiB / 全请求 inline（含历史回放）>= 512 MiB ─▶ 拦截
  ├─ 累计解码音频（含早期读取）> 64 MiB (audio_too_large) ─▶ 拦截并指导摘要重启
  ├─ background: true 混用 store: true 或 previous_response_id ─▶ 拦截
  └─ store: false 漏 include: ["reasoning.encrypted_content"]，或 Compaction 前未回填 call_id ─▶ 拦截
  ▼ [4] 成本与 272K 长上下文陡崖预警：
  └─ 整单输入 > 272,000 tokens 触发 Long 费率（$16/$60 per 1M）；Fast 档位 ×2；重复读取双倍计费
```

有三个细节在工程联调中最容易踩空。第一是 **`end_seconds` 为半开区间上界**：文档要求帧时间戳从源视频起点按秒计算、严格递增，并**停在 `end_seconds` 或视频总时长之前**。当请求 `start_seconds: 1`、`end_seconds: 3`、`fps: 2` 时，合法帧是 `[1, 1.5, 2, 2.5]` 四帧，如果循环写成了 `<= end_seconds` 把 `3.0` 也塞进去，就会直接越界报错。第二是 **`frames.crop` 的执行顺序与 `compression` 的语义**：如果模型同时给了 `frames.crop` 和 `frames.size`，必须先在源视频像素坐标系（从左上角起算）完成裁剪，再缩放到 `frames.size`；而回放历史消息时必须保留响应里的 `compression`（例如 `0.05`），官方用它做上下文相似帧压缩，但它**既不改变应返回的帧数，也不是 JPEG 压缩质量参数**。第三是 **静音视频与极短音频**：当源录屏 `has_audio: false` 时，返回帧必须彻底省略 `audio` 字段；而有声录屏提取的 WAV/M4A 片段必须至少 `12.5 ms`，否则同样会触发解码失败。

## 最小可运行实现

示例将抽帧采样器 `sampleClientFrames`、四道守卫预检 `auditVideoReadTurn`、一键推荐修复 `buildRecommendedFix`、脱敏 Responses API 载荷生成以及内存缺陷单草稿状态机全部收敛在 `demo/src/core.ts` 中，前端交互由 `demo/src/app.ts` 通过 Vue 3 响应式表单驱动。

下面是抽帧半开区间采样与四道守卫中处理状态链与 64 MiB 音频上限的关键代码节选：

```ts
export function sampleClientFrames(
  startSeconds: number,
  endSeconds: number,
  durationSeconds: number,
  fps: number,
): number[] {
  if (fps <= 0 || startSeconds < 0 || durationSeconds <= 0) return []
  const upperBound = Math.min(endSeconds, durationSeconds)
  if (upperBound <= startSeconds) return []
  const step = 1 / fps
  const result: number[] = []
  for (let i = 0; i < 240; i += 1) {
    const t = Number((startSeconds + i * step).toFixed(4))
    if (t >= upperBound - 1e-6) break
    result.push(t)
  }
  return result
}
```

在多轮排查的状态链与负载守卫部分，`auditVideoReadTurn` 会把全请求 inline 体积（含历史回放与 data URL 前缀）卡在严格小于 `512 MiB`，把累计解码音频卡在 `64 MiB` 以内，同时拦截 Background Mode 与 Compaction 的顺序冲突：

```ts
if (input.totalInlineMiB >= MAX_INLINE_REQUEST_MIB) {
  diagnostics.push({
    code: 'inline_payload_exceeds_512mib',
    guard: 'payload_state',
    severity: 'blocker',
    title: `请求 inline 媒体总量 ${input.totalInlineMiB} MiB 达到/超过 512 MiB 硬限`,
    detail: '包含历史回放与 URL 前缀在内，单次请求所有 inline 图片与音频总和必须严格小于 512 MiB。',
  })
}
if (input.backgroundMode && (input.storeResponses || input.previousResponseId.trim() !== '')) {
  diagnostics.push({
    code: 'background_requires_stateless',
    guard: 'payload_state',
    severity: 'blocker',
    title: 'Background 模式强制要求 store: false 且省略 previous_response_id',
    detail: '后台异步运行视频排查时必须把历史消息放入 input，不得携带 previous_response_id。',
  })
}
```

此外，工作台还内建了本地缺陷单乐观锁流转：当且仅当 `auditVideoReadTurn` 的 `blockers` 为零时，才允许点击生成本地草稿 `TRIAGE-DRAFT-r<rev>-<seq>`；点击确认写入工单 `BUG-618` 时，`confirmBugTriageDraft` 会同时校验工作区标识 `VIDEO-TRIAGE-618` 与 `expectedRevision`，拦截过期修订号（`409 Conflict`）与跨工作区提交（`403 Forbidden`）。

## 失败处理与真实环境边界

离线演示工作台使用本地规则引擎与固定数值估算验证客户端视频循环的协议边界，但在接入真实生产视频排查系统时，还需要在网关与媒体处理服务层补齐以下防线：

| 异常与风险场景 | 演示工作台处理方式 | 真实生产接入必须补齐的防线 |
| --- | --- | --- |
| 不可用媒体降级泄漏内网信息 | 拦截包含 `/Users/`、`ENOENT`、`ffmpeg`、`libav` 的降级 `output` | 解码失败时仅向模型返回统一的“区间过长，建议缩小秒数”脱敏提示，保持 `status: "completed"` |
| 累计解码音频触发 `audio_too_large` | 超过 `64 MiB` 直接阻断并提示摘要重启路径 | 服务端维护本轮及历史回放的解码音频字节账本，超限时自动总结前文并开启无 `previous_response_id` 新会话 |
| Compaction 压缩后丢失视频上下文 | 存在待决 `call_id` 或压缩丢失引用且未补回时阻断 | 先把所有挂起的 `video_read_call_output` 回填完毕再压缩；若压缩摘要裁掉了引用，在下一条消息重附 `input_video_reference` |
| 272K 长上下文费率陡崖与重复读取 | 按 4 帧 768×432 ≈ 1,616 tokens、2s 音频 40 tokens 估算，超 272K 切换 `\$16/\$60` 费率并提示重复读取双计费 | 在客户端按 `[video_id, start, end, fps, crop]` 缓存已抽取结果；若整单逼近 272K 改用文字摘要重启，非交互式批处理关闭 `service_tier: "fast"` |
| 真实视频解码器安全（CVE/恶意封装） | 使用内存元数据模拟 `checkout-bug-618`（18s 1080p） | 禁止直接用高权限进程跑 FFmpeg/PyAV 解析用户上传的未知视频，须放在无网隔离沙箱容器并限制单次解码内存与时长 |

## 验证成功与失败路径

打开 Vue 交互工作台后，可以依次切换顶部的 6 组预设剧本核验放行、阻断与一键修复行为：

1. **客户端无上传放行与官方 Token 对齐（剧本 1）**：使用 `gpt-6.3-astra` 与 `execution: "client"`，按 `2 fps` 采样 `[1, 3)` 得到 `[1, 1.5, 2, 2.5]` 四帧 768×432 图片（1,616 image tokens）和 2 秒 WAV 音轨（40 input tokens），四道守卫全部放行。
2. **协议、抽帧与静音降级拦截（剧本 2、3）**：剧本 2 同时拦截误用 `gpt-6.2-astra`、`execution` 错配、含入终点 `3s` 的越界帧、先缩后裁与回放丢 `compression`；剧本 3 验证无音轨录屏强塞 `8 ms` MP3 的阻断，以及降级分支泄露本地路径和 `ffmpeg` 报错的拦截。
3. **512/64 MiB 超限、状态链冲突与长上下文费率（剧本 4、5、6 与草稿确认）**：剧本 4 拦截 `54 MiB` 单图、`524 MiB` inline 总量与 `72 MiB` 累计解码音频；剧本 5 拦截 `background: true` 混用 `store: true` / `previous_response_id` 与未回填 `call_id` 即发起 Compaction；剧本 6 展示 `274,000` 历史输入触发 Long 上下文费率陡崖与 `Fast 2×`（`\$32/\$120 per 1M`）及重复读取双计费预警。点击「一键应用推荐修复」可让任意阻断剧本转为放行，随后完成「生成本地缺陷单草稿」「确认采纳草稿（`rev 1 -> rev 2`）」并验证「模拟过期修订号提交（`409 Conflict`）」。

在 `demo/` 目录下运行以下命令可离线完成依赖安装、TypeScript 类型检查、12 项单元测试与生产构建（需要 Node.js 20+）：

```sh
npm ci --offline --ignore-scripts
./node_modules/.bin/tsc --noEmit
node build.mjs --test
node build.mjs
```

## 还可以怎么扩展

把单段录屏的 `video_read` 客户端循环与四道守卫跑通之后，还有两条非常贴近前端研发流水的扩展方向：**第一，在浏览器或桌面端 QA 工具里把 `frames.crop` 与 DOM 布局树坐标自动联动**——用户圈选报错弹窗或某块表格区域后，前端把页面区域换算为录屏源像素坐标，只让模型在局部裁剪区域里高帧率排查动画闪烁与按钮禁用状态，进一步压低图像 Token 与敏感信息暴露面；**第二，把 `client` 抽帧网关与自动化回归回放结合**——让 Playwright 失败用例在 CI 里自动保留最后 10 秒录屏与控制台时间戳，先由轻量规则定位报错前 2 秒区间再交给 `gpt-6.3-astra` 抽帧归因，并把最终分析附在只读缺陷单草稿里等待工程师复核确认。
