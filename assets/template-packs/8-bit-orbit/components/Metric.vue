<script setup lang="ts">
defineProps<{
  value: string
  label: string
}>()
</script>

<template>
  <article class="metric-item">
    <span class="metric-value">{{ value }}</span>
    <span class="metric-label">{{ label }}</span>
    <span v-if="$slots.default" class="metric-detail"><slot /></span>
  </article>
</template>

<style scoped>
.metric-item {
  position: relative;
  background: var(--theme-surface);
  color: var(--theme-fg);
  padding: 24px;
  box-shadow: var(--theme-shadow);
}

.metric-item::before {
  content: "";
  position: absolute;
  inset: -4px;
  border: var(--theme-border);
  pointer-events: none;
}

.metric-value {
  display: block;
  color: var(--theme-accent);
  font-family: var(--theme-display);
  font-size: 52px;
  font-weight: 900;
  line-height: 1;
}

.metric-label {
  display: block;
  margin-top: 10px;
  color: var(--theme-secondary);
  font-family: var(--theme-mono);
  font-size: 13px;
  text-transform: uppercase;
}

.metric-detail {
  display: block;
  margin-top: 8px;
  color: var(--theme-muted);
  font-size: 15px;
  line-height: 1.45;
}
</style>
