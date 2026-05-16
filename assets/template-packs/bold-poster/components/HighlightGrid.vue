<script setup lang="ts">
withDefaults(defineProps<{
  columns?: number
}>(), {
  columns: 3,
})
</script>

<template>
  <div class="highlight-grid" :style="{ gridTemplateColumns: `repeat(${columns}, 1fr)` }">
    <slot />
  </div>
</template>

<style scoped>
.highlight-grid {
  display: grid;
  border: 2px solid var(--theme-border);
}

.highlight-grid > :deep(.highlight-item) {
  border-right: 1px solid var(--theme-border);
}

.highlight-grid > :deep(.highlight-item:last-child) {
  border-right: 0;
}
</style>
