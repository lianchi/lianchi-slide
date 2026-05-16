<script setup lang="ts">
withDefaults(defineProps<{
  columns?: number
}>(), {
  columns: 4,
})
</script>

<template>
  <div class="capsule-stats" :style="{ gridTemplateColumns: `repeat(${columns}, minmax(0, 1fr))` }">
    <slot />
  </div>
</template>

<style scoped>
.capsule-stats {
  display: grid;
  gap: 18px;
  margin-top: 44px;
}
</style>
