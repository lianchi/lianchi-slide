<script setup lang="ts">
defineProps<{
  meta?: string
  tone?: 'pink' | 'yellow' | 'burgundy'
}>()
</script>

<template>
  <main class="ett-page" :class="tone">
    <header v-if="meta" class="ett-meta">
      {{ meta }}
    </header>
    <div class="ett-body stat-body">
      <slot />
    </div>

  </main>
</template>

<style scoped>
.stat-body :deep(h1) {
  font-size: 250px;
  line-height: .74;
  margin-top: 20px;
  color: var(--theme-pink);
}

.stat-body :deep(.burgundy h1) {
  color: var(--theme-pink);
}

.stat-body :deep(h1 span) {
  font-family: var(--theme-serif);
  font-size: 100px;
  font-style: italic;
  font-weight: 400;
  margin-left: 18px;
  color: var(--theme-yellow);
}
</style>
