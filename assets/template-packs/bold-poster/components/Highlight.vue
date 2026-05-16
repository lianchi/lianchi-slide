<script setup lang="ts">
defineProps<{
  num: string | number
  label: string
}>()
</script>

<template>
  <div class="highlight-item">
    <span class="num">{{ num }}</span>
    <span class="label">{{ label }}</span>
    <span class="body"><slot /></span>
  </div>
</template>

<style scoped>
.highlight-item {
  min-height: 136px;
  padding: 20px 24px;
}

.num {
  display: block;
  color: var(--theme-primary);
  font-family: var(--theme-display);
  font-size: 48px;
  line-height: 1;
}

.label {
  display: block;
  margin-top: 8px;
  font-family: var(--theme-mono);
  font-size: 10px;
  font-weight: 700;
  letter-spacing: .18em;
  text-transform: uppercase;
  color: var(--theme-fg);
}

.body {
  display: block;
  margin-top: 6px;
  color: var(--theme-muted);
  font-size: 13px;
  line-height: 1.45;
}
</style>
