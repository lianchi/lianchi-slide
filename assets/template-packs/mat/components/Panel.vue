<script setup lang="ts">
defineProps<{
  tone?: 'forest' | 'paper'
}>()
</script>

<template>
  <section class="mt-panel" :class="tone">
    <slot />
  </section>
</template>

<style scoped>
.mt-panel {
  padding: 68px 42px 34px;
  display: flex;
  flex-direction: column;
  height: 100%;
}

.forest {
  background: var(--theme-forest);
  color: var(--theme-fg);
}

.paper {
  background: var(--theme-paper);
  color: var(--theme-ink);
}

.mt-panel :deep(h1), .mt-panel :deep(h2) {
  font-size: 40px;
  margin-bottom: 12px;
  text-transform: uppercase;
}
</style>
