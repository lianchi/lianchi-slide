<script setup lang="ts">
defineProps<{
  value: string | number
  label: string
}>()
</script>

<template>
  <div class="mt-metric-card">
    <div class="mt-metric-value">{{ value }}</div>
    <div class="mt-metric-text">
      <strong>{{ label }}</strong> — <slot />
    </div>
  </div>
</template>

<style scoped>
.mt-metric-card {
  min-height: 120px;
  padding: 16px 20px;
  border: 1px solid currentColor;
  border-radius: 20px;
  background: rgba(255,255,255,.02);
  display: flex;
  flex-direction: column;
  justify-content: center;
}
.mt-metric-value {
  font-family: var(--theme-display);
  font-size: 34px;
  font-weight: 800;
  line-height: 1;
  color: var(--theme-accent);
}
.mt-metric-text {
  margin-top: 10px;
  font-size: 14px;
  line-height: 1.4;
  opacity: 0.9;
}
.mt-metric-text strong {
  text-transform: uppercase;
  font-family: var(--theme-mono);
  font-size: 11px;
  letter-spacing: 1px;
}
</style>
