<script setup lang="ts">
defineProps<{
  label: string
  value: string
  percent?: string | number
}>()
</script>

<template>
  <div class="sg-metric-row">
    <div class="label">{{ label }}</div>
    <div class="track">
      <div class="bar" :style="{ width: percent + '%' }"></div>
    </div>
    <div class="value">{{ value }}</div>
  </div>
</template>

<style scoped>
.sg-metric-row {
  display: grid;
  grid-template-columns: 140px 1fr 100px;
  align-items: center;
  gap: 24px;
  padding: 16px 0;
  border-bottom: 1px solid rgba(200, 168, 112, 0.2);
}
.label {
  font-family: var(--theme-mono);
  font-size: 13px;
  letter-spacing: 1px;
  text-transform: uppercase;
  opacity: .7;
}
.track {
  height: 2px;
  background: rgba(200, 168, 112, 0.1);
}
.bar {
  height: 100%;
  background: var(--theme-accent);
}
.value {
  font-family: var(--theme-display);
  font-size: 24px;
  font-weight: 600;
  text-align: right;
}
</style>
