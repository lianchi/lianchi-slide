<script setup lang="ts">
defineProps<{
  cols?: number | string
}>()
</script>

<template>
  <div class="rg-grid" :style="{ gridTemplateColumns: `repeat(${cols || 3}, 1fr)` }">
    <slot />
  </div>
</template>

<style scoped>
.rg-grid {
  display: grid;
  gap: 32px;
  margin-top: 32px;
}
</style>
