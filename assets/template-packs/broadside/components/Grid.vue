<script setup lang="ts">
withDefaults(defineProps<{
  columns?: number
}>(), {
  columns: 3,
})
</script>

<template>
  <div class="broadside-grid" :style="{ gridTemplateColumns: `repeat(${columns}, minmax(0, 1fr))` }">
    <slot />
  </div>
</template>

<style scoped>
.broadside-grid {
  display: grid;
  gap: 0;
  margin-top: 42px;
  border: 2px solid var(--local-border, var(--theme-border));
}

.broadside-grid > :deep(.broadside-cell) {
  border-right: 1px solid var(--local-border, var(--theme-border));
  border-bottom: 1px solid var(--local-border, var(--theme-border));
}

.broadside-grid > :deep(.broadside-cell:nth-child(3n)) {
  border-right: 0;
}
</style>
