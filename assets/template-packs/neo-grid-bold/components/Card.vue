<script setup lang="ts">
defineProps<{
  col?: string
  row?: string
  tone?: 'paper' | 'ink' | 'lemon' | 'pattern'
  label?: string
}>()
</script>

<template>
  <div 
    class="ng-card" 
    :class="tone" 
    :style="{ gridColumn: col, gridRow: row }"
  >
    <div v-if="label" class="ng-label">{{ label }}</div>
    <slot />
  </div>
</template>
