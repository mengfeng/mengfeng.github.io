运营说“美国东部市场的活动排在 11 月 1 日凌晨 1:30”。Agent 把日期和时间填进表单，页面看起来已经可以确认。可在 2026 年美国东部的夏令时回拨日，墙上的时钟会显示两次 1:30。两次相差一小时，点错就会得到另一个真实开始时刻。

这篇做一个 Vue 3 + TypeScript 的跨境活动排期预览。Agent 只提供结构化的当地时间建议，应用按市场时区算出候选，运营核对后确认。活动、市场映射和 Agent 回复均为演示数据，确认只在页面内生成回执。

[打开 Vue 交互示例](/examples/agent-campaign-dst-disambiguation/) · [下载完整源码](/examples/agent-campaign-dst-disambiguation/source.zip)

![手绘机器人指着两座显示相同当地时间的时钟，身后是一条分叉的时间线。](/images/agent-campaign-dst-disambiguation/cover.webp)

*图 1　同一个钟面时间可能对应两个真实时刻。以示例页面算出的偏移和 UTC 为准。*

## 一、本地日期时间和真实时刻要一起核对

`2026-11-01T01:30` 是运营在纽约当地看到的日期和时间。调度器最终要执行的是某个绝对时刻，例如 `2026-11-01T06:30:00Z`。中间还需要知道市场的 IANA 时区，本例为 `America/New_York`。时区规则按日期给出当时的 UTC 偏移，纽约在回拨前后的偏移分别是 `-04:00` 和 `-05:00`。 [Temporal 时区及夏令时歧义](https://tc39.es/proposal-temporal/docs/timezone.html)

| 市场与当地时间 | 候选 UTC | 页面处理 |
| --- | --- | --- |
| 美国东部 2026-11-01 01:30 | 05:30Z、06:30Z | 同时显示偏移和 UTC，等待运营选择 |
| 美国东部 2026-03-08 02:30 | 无 | 提示当地时间不存在，保留输入便于改正 |
| 中国大陆 2026-11-20 09:00 | 01:00Z | 显示唯一候选，等运营确认 |

`datetime-local` 很适合收集日期和钟面时间。按 HTML 标准，它的值没有时区偏移。页面把市场时区单独显示，解析时显式传入这项配置。运营电脑所在的时区不参与计算。 [HTML 标准 datetime-local](https://html.spec.whatwg.org/multipage/input.html#local-date-and-time-state-(type=datetime-local))

## 二、Agent 只提交当前市场的当地时间

演示回复中只有两项业务输入。例如下面这个固定 JSON。

```json
{
  "market": "us-east",
  "localStart": "2026-11-01T01:30"
}
```

在 `readSuggestion` 中，把回复视为 `unknown`。先检查对象形状与字段类型，再比对表单当前市场，最后检查日期时间格式。时区来自市场配置。即使回复附带看似合理的时区或偏移，示例也只读取上面的业务输入，按应用配置重新计算。

市场切换会让旧建议失去上下文。例如运营在中国大陆市场载入美国东部的建议时，页面会提示市场不一致，并清除旧预览。这也适用于真实 Agent 请求的迟到响应。接入异步接口时，可以给每次请求绑定市场和表单版本，回到原市场时仍检查版本，避免旧请求覆盖这次编辑。

## 三、把 earlier 和 later 当作探测

Temporal 可以指定歧义处理选项。回拨时，`earlier` 和 `later` 得到两个真实时刻。跳时期间，它们也能给出两个值，但会把输入移到跳过时段之前或之后。页面要识别哪种情况发生，就把解析结果转回同一市场的当地时间，再和原输入比一次。 [Temporal PlainDateTime 的时区转换](https://tc39.es/proposal-temporal/docs/plaindatetime.html#datetimetozoneddatetime) · [Temporal 的歧义处理](https://tc39.es/proposal-temporal/docs/timezone.html#resolving-time-ambiguity-in-temporal)

```ts
const earlier = local.toZonedDateTime(zone, { disambiguation: 'earlier' })
const later = local.toZonedDateTime(zone, { disambiguation: 'later' })
const matching = [earlier, later].filter(value =>
  value.toPlainDateTime().equals(local)
)
const utcOptions = [...new Set(matching.map(value => value.toInstant().toString()))]
```

等于原输入的结果才是有效候选。两个结果都回到同一个时刻时，去重后只剩一个。两个结果都回到原本的钟面时间但 UTC 不同时，展示两个选项。两个结果都回不到原输入时，提示跳时并要求重新输入。正式示例保留每一项的 UTC 偏移，方便对照回拨前后的时刻。

## 四、页面把候选、选择和确认分开

Vue 用 `computed` 从当前市场和当地时间推导候选。回拨分支展示单选项，默认空选。每行同时显示“第几次”、UTC 偏移与 UTC 时刻，运营确认哪一个时间更符合原计划。唯一候选仍然需要点确认。跳时与非法输入分支不提供可确认的时刻。 [Vue 计算属性](https://vuejs.org/guide/essentials/computed.html)

改市场会清空当地时间、选项和回执。改当地时间或换模拟建议时也会重置选项与回执。回拨选项从第一次改到第二次时，页面也会清掉旧回执。点确认时，`confirmStart` 用当前输入重算候选，并检查所选 UTC 是否在当前集合内。这样，页面显示 06:30Z 已确认就有一个具体含义：它对应的是刚才这组输入和运营选择。

例如选中第二次 1:30 后，演示回执包含 `market`、`localStart`、`timeZone`、`offset` 和 `startAtUtc`。调度系统可以使用 `startAtUtc` 执行一次性任务，旁边保留运营确认时的本地信息，便于复核。

## 五、验证两条最容易误判的链路

1. 在美国东部载入回拨建议。应看到 `05:30Z` 和 `06:30Z`，确认按钮先保持禁用。选第二次再确认，回执应是 `06:30:00Z`。改选第一次后，上一张回执应消失。
2. 载入跳时建议。页面提示“当地没有这个时刻”，保持确认禁用。把输入改成同日 03:30，页面应恢复到唯一时刻并允许确认。
3. 切到中国大陆后载入美国东部的建议，验证市场不匹配提示。再载入中国大陆的普通时段，回执应是 01:00Z。切回美国东部并载入格式错误的建议，确认按钮应继续禁用。

离线测试另核对了日期不合法、有意给错 UTC、表单变化后引用旧候选等情况。测试在不同的进程本地时区执行，示例的市场时区仍保持显式一致。

## 六、把示例运行起来

直接打开下载包中的 `index.html` 可以运行预编译页面。需要更改源码时，安装 Node.js 20 或更新版本后运行下面的命令。

```sh
npm ci
npm run typecheck
npm test
npm run build
```

源码固定了 Vue 和 `@js-temporal/polyfill` 的依赖版本，浏览器打开编译后的页面即可离线验证。首次安装依赖需要访问 npm。包中的 `src/core.ts` 负责解析与确认，`src/app.ts` 负责输入、预览和回执。 [Temporal polyfill 项目](https://github.com/js-temporal/temporal-polyfill)

## 七、从演示接到实际排期

真实调度由服务端在执行前按市场配置和其时区规则重新解析。它可以核对前端提交的当地时间、偏移和 UTC。如果规则更新导致候选变化，就把新的候选还给页面，由运营重新确认。一次性排期可以记录确认的绝对时刻。每周固定在当地 09:00 的周期任务还需要保存当地时间、时区和周期规则，在每次生成计划时计算对应的日期与偏移。 [Temporal 对时区规则变化的说明](https://tc39.es/proposal-temporal/docs/timezone.html#ambiguity-caused-by-permanent-changes-to-a-time-zone-definition)

这里的 Agent 提供输入，业务系统决定候选，运营决定用哪一次。三个角色各自留下证据，之后就能解释为什么一条“凌晨 1:30”的建议最终排在 UTC 06:30。
