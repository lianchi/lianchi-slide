<script setup lang="ts">
defineProps<{
  value: string | number
}>()
</script>

<template>
  <div class="pp-stat-container">
    <div class="pp-big pp-shadow">{{ value }}</div>
    <div class="pp-stat-content">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.pp-stat-container {
  display: grid;
  grid-template-columns: 1fr 1.1fr;
  gap: 56px;
  align-items: center;
  padding-top: 24px;
}
.pp-big {
  font-family: var(--theme-display);
  font-size: 172px;
  line-height: .82;
  color: var(--theme-orange);
}
</style>
