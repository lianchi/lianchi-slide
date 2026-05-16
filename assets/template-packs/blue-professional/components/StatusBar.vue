<script setup lang="ts">
defineProps<{
  label: string
  value: number
}>()
</script>

<template>
  <div class="status-bar">
    <span class="bar-label">{{ label }}</span>
    <div class="bar-track">
      <div class="bar-fill" :style="{ width: `${value}%` }" />
    </div>
    <strong class="bar-value">{{ value }}%</strong>
  </div>
</template>

<style scoped>
.status-bar {
  display: grid;
  grid-template-columns: 180px 1fr 64px;
  gap: 16px;
  align-items: center;
}

.bar-label {
  font-size: 15px;
  color: var(--theme-fg);
}

.bar-track {
  height: 12px;
  background: var(--theme-surface);
}

.bar-fill {
  height: 100%;
  background: var(--theme-primary);
}

.bar-value {
  font-family: var(--theme-display);
  font-size: 16px;
  text-align: right;
  color: var(--theme-primary);
}
</style>
