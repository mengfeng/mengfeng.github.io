接入多模态视觉能力后，商品质检或售后工单常要连带商品实拍、物流面单或详情页截图一起送给模型。开发阶段容易遇到两个反直觉现象：同一批图在默认参数下跑一次账单翻了好几倍，或者把一张 1200×6400 的竖屏长截图直接喂给模型后，页面文字压扁糊成一片，模型甚至直接漏掉关键条款。

多模态视觉调优的核心在于：**送入推理请求前，前端或网关必须先算清各家缩放规则、瓦片与像素计费公式以及格式/体积硬限，并在预算内完成预缩放与长图切块**。本文对照 OpenAI、Anthropic Claude 与 Google Gemini 官方视觉文档，用 Vue 3 + TypeScript 实现离线图像预算审计与预处理草稿工作台。文中示例全部使用虚构工作区 `WS-609`、质检工单 `QC-4108` 与确定性图像元数据，不上传真实图片、不请求真实模型 API，采纳预处理提案仅更新浏览器内存。

[打开 Vue 交互示例](/examples/multimodal-image-resolution-token-budget/) · [下载完整源码](/examples/multimodal-image-resolution-token-budget/source.zip)

![手绘机器人在木质工作台前用黄铜网格尺核对三块木框画板，长纸卷被铜切纸刀切分方格，铜天平称量绿色瓦片。](/images/multimodal-image-resolution-token-budget/cover.webp)

*图 1　图像送审前的计量工作台：大长图先经铜刀按方格切片，再由天平按跨厂商瓦片与像素档位称重核对预算。*

## 同一张图在不同平台为什么账单差十倍

很多团队默认把手机原图直接 Base64 塞进对话，以为模型自己会合理压缩。事实上，三家平台在缩放管线、瓦片网格与硬性上限上的差异极大，参数选错就会立刻拉高成本或直接报错 `400`：

| 平台 | 自动缩放规则 | Token 计算公式 / 档位 | 硬性限制与常见坑 |
| --- | --- | --- | --- |
| OpenAI | `low` 跳过切片；`high` 先缩入 `2048×2048` 内，再缩短边至 `<= 768` | `low` 固定 `85`；`high` 为 `85 + 170 × 512px 瓦片数` | 单请求/文件上限 `50 MB`；1024×1024 按 `2×2` 算 `765` tokens |
| Claude | 任一边超 `1568px` 服务端自动缩放（建议前端预缩在 `200–1568px`） | 约 `ceil((缩放宽 × 缩放高) / 750)` | API 单图 `<= 10 MB`、最大 `8000×8000`；超 `20` 张图时单边收紧至 `3000px` |
| Gemini | `<= 384px` 整图；大图按 `min(w,h)/1.5` 切 `768×768` 瓦片 | 传统 `258 × 瓦片数`；`media_resolution` 分档 `low ~64` / `medium ~256` / `high` | 细小文字与 OCR 须用 `high` 或先切块，低档会丢失小字 |

OpenAI 文档详细列出了 `detail: "low"`（固定 `85` tokens）与 `detail: "high"`（两段式缩放加 `512×512` 瓦片 `85 + 170 × tiles`）的计算过程。[OpenAI 视觉指南](https://platform.openai.com/docs/guides/images-vision)

Anthropic 文档建议将图片尺寸控制在 `200–1568px` 以免服务端二次缩放拖慢首字延迟，同时明确 API 单图 Base64 上限 `10 MB`、单图最大 `8000×8000`、200k 上下文最多 `100` 张，超过 `20` 张时单边需收紧。[Claude 视觉文档](https://platform.claude.com/docs/en/build-with-claude/vision)

Google Gemini 文档除说明 `<= 384px` 固定 `258` tokens 及 `768×768` 瓦片规则外，还提供 `media_resolution` 参数让开发者按 `LOW`、`MEDIUM`、`HIGH` 显式控制每张图的视觉 Token 档位。[Gemini 图像文档](https://ai.google.dev/gemini-api/docs/image-understanding) · [Media Resolution 文档](https://ai.google.dev/gemini-api/docs/media-resolution)

## 预处理与预算守卫的五步流程

在把图片放入模型请求之前，前端或 BFF 层应依次经过五道把关：

```text
待送审图片[] ─▶ [1] MIME 与载荷检查：只允许 JPEG/PNG/WebP/GIF，拦截 SVG 与超 MB 图
                   ├─ 不合规 ──▶ 标记 blocked_invalid_asset，禁止直接发往接口
                   ▼
               [2] 像素硬限：单边 > 8000px 或 Claude >20 张且单边 > 3000px
                   ├─ 超像素 ──▶ 强制要求前端先降采样
                   ▼
               [3] 厂商缩放与公式估算：分别计算缩放宽高、瓦片数与 Token 消耗
                   ▼
               [4] 几何失真预警：长宽比 > 4 标记压扁风险；短边 < 200px 标记低清
                   ▼
               [5] 批次预算对比与本地提案：超出预算时生成预缩、切片或降档草稿
```

这套流程序列化拦截了最容易在线上踩雷的四类问题：第一，**SVG 等不支持格式混入**导致整批接口报 `400`；第二，**原图 4K 手机拍照不压缩**，6 张图轻松吃掉数千上万视觉 Token；第三，**长宽比大于 4:1 的详情页长图**被缩放到 `1568px` 内后短边只剩两三百像素，字迹全糊；第四，**多图数量边界**（例如 Claude 超过 20 张图片后对单图尺寸突然收紧）。

## 最小可运行实现

示例采用 Vue 3 + TypeScript，核心计算在 `src/core.ts`，界面交互在 `src/app.ts`。下面展示 OpenAI 与 Gemini 的核心估算逻辑：

```ts
export function computeOpenAITokens(
  width: number,
  height: number,
  detail: OpenAIDetailMode,
): { scaledWidth: number; scaledHeight: number; tiles: number; tokens: number } {
  if (detail === 'low') {
    const fitted = fitWithinBox(width, height, 512)
    return { scaledWidth: fitted.width, scaledHeight: fitted.height, tiles: 1, tokens: 85 }
  }
  const box = fitWithinBox(width, height, 2048)
  const shortSide = Math.min(box.width, box.height)
  let scaledW = box.width
  let scaledH = box.height
  if (shortSide > 768) {
    const scale = 768 / shortSide
    scaledW = Math.max(1, Math.round(box.width * scale))
    scaledH = Math.max(1, Math.round(box.height * scale))
  }
  const tiles = Math.ceil(scaledW / 512) * Math.ceil(scaledH / 512)
  return { scaledWidth: scaledW, scaledHeight: scaledH, tiles, tokens: 85 + 170 * tiles }
}
```

当批次存在非法格式、超像素、长图失真或超过 `budgetTokens` 时，`buildPreprocessProposal` 会构造绑定 `WS-609`、`QC-4108` 与 `baseRevision` 的调整方案：剔除 SVG、把 4K 或 9K 图等比降采样至 `<= 1568px`（多图批降为 `<= 1024px`），并把竖向长截图切成每片高 `<= 1400px` 的分段。经人工点击「应用本地预处理方案草稿」调用 `applyPreprocessProposal` 才更新内存并递增 `revision`，拦截过期提案重复写入。

## 失败处理与真实环境边界

| 异常情形 | 演示工作台处理 | 生产环境必须补充的防线 |
| --- | --- | --- |
| 非法 MIME 或超大字节 | 拦截为 `unsupported_mime` / `size_exceeded` | 上传入口基于文件头魔数校验格式，前端 Canvas/Wasm 转码为 WebP |
| 6 张 4K 图超预算 | 标出 `over_budget`，建议预缩及切低档 | 按场景区分 OCR（高分）与分类（低分），先低分初筛再高分复核 |
| 长宽比 > 4 压扁失真 | 标记 `aspect_ratio_crush` 并竖向切块 | 按文字段落或固定高度重叠切分，避免文字正好被切在接缝处 |
| 短边 < 200px 低清 | 标记 `low_res_blurry` 提示模糊风险 | 拦截缩略图上传，前端直接引导用户重拍清晰原图 |
| 多图超 20/100 张或 >8000px | 拦截为 `dimension_exceeded` 等硬限错 | 网关限制单轮图数上限，超长图集自动分批并发或走批处理队列 |

## 验证成功与失败路径

工作台可直接验证以下路径（均为确定性本地元数据计算）：

1. **三家基线与官方样本**：样本 1 下切换 OpenAI / Claude / Gemini 均显示预算内合规；底部试算器点击「填入 1024×1024 对比」，OpenAI 为 `765` tokens（`4` 瓦片），Claude 为 `1,399` tokens，Gemini high 为 `1,032` tokens。
2. **4K 超预算与长图切片**：样本 2 触发超预算告警，采纳本地预处理方案后工作区升至 `rev 2` 且恢复预算内通过；样本 3 下 `1200×6400` 触发 `aspect_ratio_crush`，采纳后自动切分多段并消除压扁告警。
3. **硬限拦截与多图限制**：样本 4 拦截 SVG 与 `14.5 MB` 大图；样本 5 触发 Claude 超 `20` 张图的单边 `3000px` 严格限制；样本 6 给出低于 `200px` 低清警告；样本 7 拦截 `9000×6000` 超限图，采纳预缩后恢复合规。

本地离线验证命令（Node.js 20+）：

```sh
npm ci
npm run typecheck
npm test
npm run build
```

## 还可以怎么扩展

实际业务接入时，可进一步做两项优化：一是在浏览器端用 `OffscreenCanvas` 或 WebAssembly 在上传前完成 `<= 1568px` 降采样与长图重叠切片，直接省去服务端二次转码带宽；二是在路由层建立「低档粗筛 + 高档精读」两段式流水线，先用 OpenAI `detail: "low"` 或 Gemini `MEDIA_RESOLUTION_LOW` 过滤无效图，仅对含关键面单的图片拉高分辨率。
