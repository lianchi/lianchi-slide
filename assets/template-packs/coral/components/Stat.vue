<script setup lang="ts">
defineProps<{
  value: string | number
  label: string
}>()
</script>

<template>
  <div class="coral-stat">
    <span class="value">{{ value }}</span>
    <span class="label">{{ label }}</span>
    <span class="detail"><slot /></span>
  </div>
</template>

<style scoped>
.coral-stat {
  min-height: 160px;
  padding: 22px;
  background: var(--theme-bg);
  border: 1px solid rgba(26, 26, 26, .12);
}
.value {
  display: block;
  color: var(--theme-primary-dark);
  font-family: var(--theme-display);
  font-size: 58px;
  line-height: 1;
}
.label {
  display: block;
  margin-top: 10px;
  color: var(--theme-fg);
  font-weight: 600;
}
.detail {
  display: block;
  margin-top: 8px;
  color: var(--theme-muted);
  font-size: 14px;
  line-height: 1.5;
}
</style>
