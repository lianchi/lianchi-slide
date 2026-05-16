<script setup lang="ts">
defineProps<{
  label: string
  value: string | number
  width: string
}>()
</script>

<template>
  <div class="lg-stat">
    <div class="label">{{ label }}</div>
    <div class="bar">
      <i :style="{ width: width }"></i>
    </div>
    <div class="value">{{ value }}</div>
  </div>
</template>

<style scoped>
.lg-stat {
  display: grid;
  grid-template-columns: 92px 1fr 72px;
  gap: 14px;
  align-items: center;
  padding: 12px 0;
  border-top: 1px solid rgba(26, 26, 22, .12);
  font-size: 18px;
}
.lg-stat:last-child {
  border-bottom: 1px solid rgba(26, 26, 22, .12);
}
.label {
  font-family: var(--theme-mono);
  font-size: 13px;
  letter-spacing: 2px;
  text-transform: uppercase;
}
.bar {
  height: 10px;
  overflow: hidden;
  border-radius: 999px;
  background: rgba(26, 26, 22, .1);
}
.bar i {
  display: block;
  height: 100%;
  border-radius: inherit;
  background: var(--theme-ink);
}
.value {
  text-align: right;
  font-family: var(--theme-mono);
  font-size: 16px;
}
</style>
