---
theme: default
title: Blue Professional Sample
transition: fade
highlighter: shiki
lineNumbers: true
aspectRatio: 16/9
layout: cover
colorSchema: light
---

# Reliability Review for Growth Systems

适合咨询交付、投资人更新、内部复盘和研究综述。视觉表达克制，但数据层级清楚。

---
layout: default
section: "01 / Signals"
tag: Q2 Review
---

## Three metrics explain the change

<MetricGrid>
  <Metric value="32%" label="Activation lift">来自注册路径收敛</Metric>
  <Metric value="18%" label="Latency drop">来自核心接口缓存</Metric>
  <Metric value="2.4x" label="Experiment speed">来自统一看板模板</Metric>
</MetricGrid>

---
layout: default
section: "02 / Dashboard"
tag: Evidence
---

## Where the system improved

<StatusBarGrid>
  <StatusBar label="Signup completion" :value="79" />
  <StatusBar label="First action" :value="68" />
  <StatusBar label="Team invite" :value="43" />
  <StatusBar label="Report export" :value="31" />
</StatusBarGrid>

---
layout: split
section: "03 / Trade-off"
tag: Decision
---

## The decision is structural

::left::

**Before**

更多入口和提示让页面看似完整，但用户仍然要自己判断下一步。

::right::

**After**

把关键动作前置，让系统用反馈帮助用户完成真实意图。

---
layout: center
---

> "The goal is to turn data into information, and information into insight."

---
layout: default
---

# Appendix: Next Steps

- [ ] Complete registration path convergence
- [ ] Implement core interface caching
- [ ] Standardize dashboard templates
