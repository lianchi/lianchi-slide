---
theme: default
title: Daisy Days Sample
transition: fade
aspectRatio: 16/9
layout: cover
colorSchema: light
badge: "Community Workshop"
---

<template v-slot:decor>
  <Decor type="daisy" top="-28px" left="-24px" size="210px" />
  <Decor type="daisy" bottom="-34px" right="-20px" size="190px" />
  <Decor type="star" top="8%" right="5%" size="76px" color="var(--theme-yellow)" />
  <Decor type="rainbow" bottom="8%" left="12%" size="170px" />
</template>

# Daisy Days
<p>温暖、轻松、好亲近的教育和社区主题模板。</p>

---
layout: card
tone: cream
cardTitle: "Welcome To The Session"
---

<template v-slot:decor>
  <Decor type="sun" top="7%" left="5%" size="118px" />
  <Decor type="rainbow" bottom="7%" right="6%" size="170px" />
</template>

- 用友好的语言开场，降低听众进入门槛。
- 把议程拆成短句，适合儿童、家庭、社区或内部启动会。
- 圆润标题、粗描边和柔和彩色块负责建立情绪。

---
layout: default
tone: turquoise
titleLight: true
---

<template v-slot:decor>
  <Decor type="daisy" top="-26px" left="-26px" size="150px" />
  <Decor type="star" bottom="8%" left="8%" size="76px" color="#fff" />
</template>

## Weekly Plan

<WeekGrid>
  <WeekDay name="Mon" tone="pink">
    <li>Story circle</li>
    <li>Warm up</li>
    <li>Tiny project</li>
  </WeekDay>
  <WeekDay name="Tue" tone="mint">
    <li>Group task</li>
    <li>Practice cards</li>
    <li>Share</li>
  </WeekDay>
  <WeekDay name="Wed" tone="coral">
    <li>Experiment</li>
    <li>Draw notes</li>
    <li>Ask why</li>
  </WeekDay>
  <WeekDay name="Thu" tone="butter">
    <li>Build together</li>
    <li>Peer review</li>
    <li>Reflect</li>
  </WeekDay>
  <WeekDay name="Fri" tone="lavender">
    <li>Showcase</li>
    <li>Celebrate</li>
    <li>Next step</li>
  </WeekDay>
</WeekGrid>

---
layout: default
tone: pink
titleLight: true
---

<template v-slot:decor>
  <Decor type="star" top="12%" left="7%" size="72px" color="var(--theme-yellow)" />
  <Decor type="daisy" bottom="5%" right="6%" size="124px" />
</template>

## Session Timeline

<Timeline>
  <TimelineItem title="Arrive">用一个轻松问题让大家进入状态。</TimelineItem>
  <TimelineItem title="Explore">共同观察材料，先不急着给答案。</TimelineItem>
  <TimelineItem title="Make">把概念变成可以摸到的产物。</TimelineItem>
  <TimelineItem title="Share">留下一个可以继续讨论的问题。</TimelineItem>
</Timeline>

---
layout: default
tone: cream
---

<template v-slot:decor>
  <Decor type="rainbow" top="5%" right="5%" size="150px" />
  <Decor type="sun" bottom="5%" right="6%" size="110px" />
</template>

## Friendly Info Cards

<InfoGrid>
  <InfoCard icon="1" title="Soft Start">先给安全感，再给任务。</InfoCard>
  <InfoCard icon="2" title="Small Steps">用短句和小模块降低认知负担。</InfoCard>
  <InfoCard icon="3" title="Playful Data">图表也可以有温度，不必严肃板正。</InfoCard>
  <InfoCard icon="4" title="Shared Close">以共同回顾收尾，而不是硬性总结。</InfoCard>
</InfoGrid>
