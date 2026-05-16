<script setup lang="ts">
defineProps<{
  value: string
  label: string
}>()
</script>

<template>
  <article class="metric-card">
    <span class="metric-value">{{ value }}</span>
    <span class="metric-label">{{ label }}</span>
    <p v-if="$slots.default" class="metric-detail"><slot /></p>
  </article>
</template>

<style scoped>
.metric-card {
  min-height: 172px;
  padding: 22px;
  border: 1px solid var(--theme-border);
  background: var(--theme-surface);
}

.metric-value {
  display: block;
  color: var(--theme-primary);
  font-family: var(--theme-display);
  font-size: 52px;
  font-weight: 700;
  line-height: 1;
}

.metric-label {
  display: block;
  margin-top: 14px;
  color: var(--theme-fg);
  font-weight: 600;
}

.metric-detail {
  display: block;
  margin-top: 8px;
  color: var(--theme-secondary);
  font-size: 14px;
  line-height: 1.45;
  max-width: none;
}
</style>
