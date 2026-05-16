<script setup lang="ts">
defineProps<{
  value: string | number
}>()
</script>

<template>
  <div class="ps-stat-card">
    <div class="value">{{ value }}</div>
    <div class="desc"><slot /></div>
  </div>
</template>

<style scoped>
.ps-stat-card {
  padding-bottom: 16px;
  border-bottom: 1px solid var(--theme-hair);
}
.value {
  font-family: var(--theme-display);
  font-size: 96px;
  font-style: italic;
  line-height: .9;
  color: var(--theme-pink);
}
.desc {
  margin-top: 12px;
  color: var(--theme-mute);
  font-size: 18px;
  line-height: 1.4;
  font-weight: 300;
}
</style>
