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
  gap: 18px;
  margin-top: 34px;
}
</style>
