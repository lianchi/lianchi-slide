---
theme: default
title: Long Table Sample
transition: slide-left
aspectRatio: 16/9
layout: cover
colorSchema: light
meta: "Private Dinner / 2026"
page: "01/04"
label: "Supper Club Edition"
labelRight: "Menu Notes"
---

# Long<br><em>Table</em>

<p>适合晚宴、会员推介、私房菜或任何需要温暖强调色和现代编辑语气的页面。</p>

<template v-slot:pills>
  <PillRow>
    <Pill alt>Warm</Pill>
    <Pill>Friendly</Pill>
    <Pill alt>Editorial</Pill>
  </PillRow>
</template>

<template v-slot:right>
  <StatTable>
    <StatRow label="Taste" value="Rich" width="66%" />
    <StatRow label="Mood" value="Intimate" width="48%" />
    <StatRow label="Pace" value="Slow" width="72%" />
  </StatTable>
</template>

---
layout: default
meta: "Menu Grid"
page: "02/04"
label: "Four small courses, one table."
---

## A menu can read like a deck.

<MenuGrid>
  <MenuCard num="01" title="Starter">用低门槛信息打开第一口。</MenuCard>
  <MenuCard num="02" title="Course">把重点拆成易消化的段落。</MenuCard>
  <MenuCard num="03" title="Pairing">让图像与文字互相陪衬。</MenuCard>
  <MenuCard num="04" title="Finish">最后留一点余味。</MenuCard>
</MenuGrid>

---
layout: default
meta: "Closing Note"
page: "03/04"
label: "Closing Statement"
---

## An <em>intimate</em> deck, not a loud one.

<p>这个模板更适合讲“款待”“品味”“慢节奏”和“邀请感”，而不是大声宣告。</p>
