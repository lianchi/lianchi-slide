<script setup lang="ts">
defineProps<{
  label: string
  value: string | number
  width: string
}>()
</script>

<template>
  <div class="gr-metric">
    <div class="gr-metric-label">{{ label }}</div>
    <div class="gr-metric-bar">
      <i :style="{ width: width }"></i>
    </div>
    <div class="gr-metric-value">{{ value }}</div>
  </div>
</template>

<style scoped>
.gr-metric {
  display: grid;
  grid-template-columns: 88px 1fr 80px;
  gap: 16px;
  align-items: center;
  padding: 14px 0;
  border-top: 1px solid rgba(212, 207, 191, 0.14);
  font-size: 18px;
}
.gr-metric-label {
  font-family: var(--theme-mono);
  font-size: 13px;
  letter-spacing: 2.4px;
  text-transform: uppercase;
}
.gr-metric-bar {
  height: 10px;
  overflow: hidden;
  border-radius: 999px;
  background: rgba(212, 207, 191, .12);
}
.gr-metric-bar i {
  display: block;
  height: 100%;
  border-radius: inherit;
  background: var(--theme-accent);
}
.gr-metric-value {
  text-align: right;
  font-weight: 500;
}
</style>
