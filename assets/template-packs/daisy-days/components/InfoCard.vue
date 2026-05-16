<script setup lang="ts">
defineProps<{
  icon: string
  title: string
}>()
</script>

<template>
  <div class="dd-info-card">
    <div class="dd-info-icon">{{ icon }}</div>
    <div class="dd-info-title">{{ title }}</div>
    <div class="dd-info-text"><slot /></div>
  </div>
</template>

<style scoped>
.dd-info-card {
  padding: 20px;
  background: #fff;
  border: var(--theme-border);
  border-radius: 22px;
  box-shadow: var(--theme-shadow-sm);
  text-align: left;
}
.dd-info-icon {
  display: grid;
  place-items: center;
  width: 40px;
  height: 40px;
  margin-bottom: 10px;
  border: var(--theme-border);
  border-radius: 999px;
  background: var(--theme-pink);
  font-family: var(--theme-display);
  color: var(--theme-fg);
}
.dd-info-title {
  font-family: var(--theme-display);
  font-size: 18px;
  color: var(--theme-fg);
}
.dd-info-text {
  margin-top: 8px;
  color: var(--theme-muted);
  font-size: 14px;
  font-weight: 700;
  line-height: 1.35;
}
</style>
