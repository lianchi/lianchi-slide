<script setup lang="ts">
defineProps<{
  title: string
  cream?: boolean
}>()
</script>

<template>
  <div class="lg-card" :class="{ cream }">
    <div class="lg-card-title">{{ title }}</div>
    <div class="lg-card-body"><slot /></div>
  </div>
</template>

<style scoped>
.lg-card {
  min-height: 240px;
  padding: 24px;
  border: 1px solid var(--theme-ink);
  background: var(--theme-paper);
}

.cream {
  background: var(--theme-cream);
}

.lg-card-title {
  margin-top: 28px;
  font-family: var(--theme-serif);
  font-size: 32px;
  line-height: 1.12;
}

.lg-card-body {
  margin-top: 14px;
  font-size: 18px;
  line-height: 1.55;
  color: var(--theme-gray);
}
</style>
