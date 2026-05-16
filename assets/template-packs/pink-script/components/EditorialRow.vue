<script setup lang="ts">
defineProps<{
  num: string | number
  title: string
}>()
</script>

<template>
  <div class="ps-row">
    <div class="num">{{ num }}</div>
    <div class="title">{{ title }}</div>

  </div>
</template>

<style scoped>
.ps-row {
  display: grid;
  grid-template-columns: 80px 1fr 160px;
  gap: 24px;
  align-items: baseline;
  padding: 16px 0;
  border-bottom: 1px solid var(--theme-hair);
}

.num {
  font-family: var(--theme-display);
  font-size: 52px;
  font-style: italic;
  line-height: .8;
  color: var(--theme-pink);
}

.title {
  font-family: var(--theme-display);
  font-size: 40px;
  font-style: italic;
}
</style>
