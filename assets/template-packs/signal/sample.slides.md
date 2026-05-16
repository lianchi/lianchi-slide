---
theme: default
title: Signal Sample
transition: fade
aspectRatio: 16/9
layout: brief
meta: "Board Brief"
---

# A calm brief with <em>authority</em>.

Signal 用深海军蓝、古金色和编辑衬线字体，建立董事会和咨询交付需要的安静权威感。

---
layout: brief
tone: light
meta: "Metrics"
---

## Signals that deserve attention.

<div class="mt-10 max-w-2xl">
  <MetricRow label="Risk" value="Low" :percent="32" />
  <MetricRow label="Trust" value="High" :percent="78" />
  <MetricRow label="Cost" value="Mid" :percent="56" />
</div>

---
layout: brief
tone: light
meta: "Decision"
---

## Options, compared without noise.

<BriefTable 
  :headers="['Lever', 'Option A', 'Option B', 'Option C']"
  :rows="[
    ['Time', '4 weeks', '6 weeks', '8 weeks'],
    ['Risk', 'Low', 'Medium', 'High'],
    ['Impact', 'Direct', 'Scaling', 'Strategic']
  ]"
/>
