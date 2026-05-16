<script setup lang="ts">
defineProps<{
  label: string
  value: string | number
  width: string
}>()
</script>

<template>
  <div class="lt-stat-row">
    <div class="lt-stat-label">{{ label }}</div>
    <div class="lt-stat-bar">
      <i :style="{ width: width }"></i>
    </div>
    <div class="lt-stat-value">{{ value }}</div>
  </div>
</template>

<style scoped>
.lt-stat-row {
  display: grid;
  grid-template-columns: 128px 1fr 72px;
  gap: 16px;
  align-items: center;
  padding: 14px 0;
  border-top: 1px solid rgba(181, 61, 42, .2);
  font-size: 20px;
}
.lt-stat-row:last-child {
  border-bottom: 1px solid rgba(181, 61, 42, .2);
}
.lt-stat-label {
  font-family: var(--theme-body);
  font-style: italic;
}
.lt-stat-bar {
  height: 10px;
  overflow: hidden;
  border-radius: 999px;
  background: rgba(181, 61, 42, .12);
}
.lt-stat-bar i {
  display: block;
  height: 100%;
  border-radius: inherit;
  background: var(--theme-ink);
}
.lt-stat-value {
  text-align: right;
  font-family: var(--theme-display);
  font-weight: 700;
}
</style>
