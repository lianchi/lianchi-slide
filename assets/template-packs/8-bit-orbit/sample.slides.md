---
theme: default
title: 8-Bit Orbit Sample
transition: fade
highlighter: shiki
lineNumbers: true
aspectRatio: 16/9
layout: cover
---

# Ship The Weird Build

把黑客松、游戏、Web3 或复古技术分享做成一台深夜 CRT 终端。

---
layout: default
section: "01"
label: Signals
---

# Runtime Signals

<MetricGrid>
  <Metric value="24h" label="Build Window">从想法到可玩原型</Metric>
  <Metric value="8-bit" label="Visual Rule">像素边框、星场和霓虹状态</Metric>
  <Metric value="3x" label="Demo Energy">适合短节奏演示推进</Metric>
</MetricGrid>

---
layout: orbit
section: "02"
label: Orbit Map
---

# One Loop, Three Nodes

### Demo Orbit

先给观众一个可感知的世界，再展示关键机制，最后用一条结果数据收束。

---
layout: default
section: "03"
label: Code
---

# Pixel Code Path

```ts {1|3-5|7|all}
const ship = await launch({
  mode: 'demo',
  visual: 'crt-orbit',
  risk: 'contained',
})

render(ship.signal)
```
