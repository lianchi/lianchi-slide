<script setup lang="ts">
defineProps<{
  title: string
}>()
</script>

<template>
  <div class="dd-time-row">
    <div class="dd-time-dot"></div>
    <div class="dd-time-card">
      <div class="dd-time-title">{{ title }}</div>
      <div class="dd-time-text"><slot /></div>
    </div>
  </div>
</template>

<style scoped>
.dd-time-row {
  display: grid;
  grid-template-columns: 48px 1fr;
  gap: 18px;
  align-items: center;
}
.dd-time-dot {
  display: grid;
  place-items: center;
  width: 44px;
  height: 44px;
  border: var(--theme-border);
  border-radius: 999px;
  background: var(--theme-orange);
  color: #fff;
  box-shadow: var(--theme-shadow-sm);
  font-family: var(--theme-display);
  font-size: 16px;
}
.dd-time-card {
  padding: 14px 18px;
  background: #fff;
  border: var(--theme-border);
  border-radius: 20px;
  box-shadow: var(--theme-shadow-sm);
  text-align: left;
}
.dd-time-title {
  font-family: var(--theme-display);
  font-size: 18px;
  color: var(--theme-fg);
}
.dd-time-text {
  margin-top: 4px;
  color: var(--theme-muted);
  font-size: 14px;
  font-weight: 700;
  line-height: 1.35;
}
</style>
