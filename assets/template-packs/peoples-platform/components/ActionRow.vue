<script setup lang="ts">
defineProps<{
  num: string | number
  title: string
}>()
</script>

<template>
  <div class="pp-row">
    <div class="num">{{ num }}</div>
    <div class="lab">{{ title }}</div>

  </div>
</template>

<style scoped>
.pp-row {
  display: grid;
  grid-template-columns: 92px 1fr 120px;
  gap: 16px;
  align-items: center;
  padding: 14px 0;
  border-bottom: 4px solid currentColor;
}

.num {
  font-family: var(--theme-display);
  font-size: 44px;
  line-height: 1;
  color: var(--theme-orange);
  text-shadow: 2px 2px 0 var(--theme-shadow-1);
}

.lab {
  font-family: var(--theme-display);
  font-size: 32px;
  line-height: 1;
  text-transform: uppercase;
}
</style>
