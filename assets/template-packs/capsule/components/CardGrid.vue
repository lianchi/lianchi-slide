<script setup lang="ts">
withDefaults(defineProps<{
  columns?: number
}>(), {
  columns: 3,
})
</script>

<template>
  <div class="capsule-card-grid" :style="{ gridTemplateColumns: `repeat(${columns}, minmax(0, 1fr))` }">
    <slot />
  </div>
</template>

<style scoped>
.capsule-card-grid {
  display: grid;
  gap: 22px;
  margin-top: 40px;
}
</style>
