<script setup lang="ts">
defineProps<{
  value: string | number
  label?: string
  col?: string
  row?: string
  tone?: 'paper' | 'ink' | 'lemon'
}>()
</script>

<template>
  <div 
    class="ng-card" 
    :class="tone" 
    :style="{ gridColumn: col, gridRow: row }"
  >
    <div class="ng-stat-value">{{ value }}</div>
    <div v-if="label" class="ng-stat-label">{{ label }}</div>
  </div>
</template>

<style scoped>
.ng-stat-value {
  font-size: 82px;
  font-weight: 700;
  line-height: .86;
  letter-spacing: -.03em;
  margin-top: auto;
}
.ng-stat-label {
  font-family: var(--theme-mono);
  font-size: 13px;
  letter-spacing: 2px;
  text-transform: uppercase;
  margin-top: 8px;
}
</style>
