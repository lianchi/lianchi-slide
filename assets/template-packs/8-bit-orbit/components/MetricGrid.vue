<script setup lang="ts">
withDefaults(defineProps<{
  columns?: number
}>(), {
  columns: 3,
})
</script>

<template>
  <div class="metric-grid" :style="{ gridTemplateColumns: `repeat(${columns}, minmax(0, 1fr))` }">
    <slot />
  </div>
</template>

<style scoped>
.metric-grid {
  display: grid;
  gap: 22px;
  margin-top: 42px;
}
</style>
