---
theme: default
title: Mat Sample
transition: fade
aspectRatio: 16/9
layout: cover
colorSchema: light
page: "01/04"
label: "Warm material, not cold glass."
dot: true
---

# A deck that feels like a real object.

<p>世纪中叶感、深绿、暖橙和纸感把页面变成一件物件，而不是纯数字界面。</p>

<template v-slot:footer>
  <TagRow>
    <Tag orange>Forest</Tag>
    <Tag>Texture</Tag>
    <Tag>Product</Tag>
    <Tag rect>Measured</Tag>
  </TagRow>
</template>

---
layout: default
tone: paper
meta: "Material Notes"
page: "02/04"
label: "Touch, weight, and restraint."
---

## A palette that leans into substance.

<MetricGrid>
  <MetricCard value="01" label="Surface">深绿像工作台，暖橙像点燃的边缘。</MetricCard>
  <MetricCard value="02" label="Tone">比现代主义更柔和，比怀旧更克制。</MetricCard>
  <MetricCard value="03" label="Use">适合品牌、工艺和建筑类表达。</MetricCard>
  <MetricCard value="04" label="Feel">让人想到纸张、木头和压纹。</MetricCard>
</MetricGrid>

---
layout: split
---

<template v-slot:left>
  <Panel tone="forest">
    <h1>Design studio<br>or craft brand.</h1>
    <p>左侧保留产品式头图和大字标题，像把页面做成一个带手感的展示柜。</p>
  </Panel>
</template>

<template v-slot:right>
  <Panel tone="paper">
    <h1>Materials speak before copy does.</h1>
    <p>右侧更安静，适合补充说明、参数、案例或讲述品牌的材料逻辑。</p>
  </Panel>
</template>

---
layout: default
meta: "Closing"
page: "04/04"
label: "Quiet End"
---

## A deliberate finish, not a glossy one.

<p>Mat 的目的不是炫技，而是让观众感受到物件、纹理和温度。</p>
