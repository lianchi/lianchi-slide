<script setup lang="ts">
defineProps<{
  icon?: string
}>()
</script>

<template>
  <div class="capsule-card">
    <div v-if="icon" class="icon">{{ icon }}</div>
    <slot />
  </div>
</template>

<style scoped>
.capsule-card {
  min-height: 190px;
  padding: 26px;
  border: 2px solid var(--theme-border);
  border-radius: 38px;
  background: var(--theme-surface);
  box-shadow: 0 16px 30px rgba(26, 26, 26, .08);
}

.icon {
  width: 54px;
  height: 54px;
  margin-bottom: 22px;
  border: 2px solid var(--theme-border);
  border-radius: 50%;
  display: grid;
  place-items: center;
  background: var(--theme-lime);
  font-weight: 700;
  color: var(--theme-fg);
}

.capsule-card :deep(h3) {
  margin: 0 0 10px;
  font-size: 24px;
}

.capsule-card :deep(p) {
  margin: 0;
  color: var(--theme-muted);
  line-height: 1.5;
}
</style>
