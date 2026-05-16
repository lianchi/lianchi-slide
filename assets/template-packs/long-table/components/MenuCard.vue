<script setup lang="ts">
defineProps<{
  num?: string | number
  title: string
}>()
</script>

<template>
  <div class="lt-card">
    <div v-if="num" class="lt-card-num">{{ num }}</div>
    <div class="lt-card-title">{{ title }}</div>
    <div class="lt-card-text"><slot /></div>
  </div>
</template>

<style scoped>
.lt-card {
  min-height: 230px;
  padding: 22px;
  border: 1.5px solid var(--theme-ink);
  border-radius: 28px;
  background: var(--theme-paper-dark);
  display: flex;
  flex-direction: column;
}
.lt-card:nth-child(2n) {
  background: var(--theme-paper-vdark);
}
.lt-card-num {
  font-family: var(--theme-body);
  font-style: italic;
  font-size: 14px;
}
.lt-card-title {
  margin-top: 42px;
  font-family: var(--theme-display);
  font-size: 30px;
  font-weight: 700;
  line-height: 1;
  text-transform: uppercase;
}
.lt-card-text {
  margin-top: 12px;
  font-size: 18px;
  line-height: 1.4;
}
</style>
