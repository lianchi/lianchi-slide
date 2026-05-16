<script setup lang="ts">
defineProps<{
  tone?: 'forest' | 'paper'
}>()
</script>

<template>
  <section class="gr-panel" :class="tone">
    <slot />
  </section>
</template>

<style scoped>
.gr-panel {
  min-height: 100%;
  padding: 96px 64px;
  display: flex;
  flex-direction: column;
}

.forest {
  background: var(--theme-forest);
  color: var(--theme-cream);
}

.paper {
  background: var(--theme-paper);
  color: var(--theme-ink);
}

.gr-panel :deep(.gr-panel-title) {
  font-family: var(--theme-display);
  font-size: 60px;
  line-height: .95;
}

.gr-panel :deep(.gr-panel-copy) {
  max-width: 560px;
  margin-top: 34px;
  font-size: 22px;
  color: inherit;
  line-height: 1.58;
}
</style>
