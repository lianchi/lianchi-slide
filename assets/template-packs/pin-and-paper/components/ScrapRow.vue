<script setup lang="ts">
defineProps<{
  num: string | number
  title: string
}>()
</script>

<template>
  <div class="pap-row">
    <div class="num">{{ num }}</div>
    <div class="title">{{ title }}</div>

  </div>
</template>

<style scoped>
.pap-row {
  display: grid;
  grid-template-columns: 80px 1fr 120px;
  gap: 20px;
  align-items: center;
  padding: 16px 0;
  border-bottom: 2px solid var(--theme-ink);
}

.num {
  font-family: var(--theme-script);
  font-size: 32px;
  line-height: 1;
  color: var(--theme-accent);
}

.title {
  font-weight: 700;
  font-size: 24px;
  text-transform: uppercase;
}
</style>
