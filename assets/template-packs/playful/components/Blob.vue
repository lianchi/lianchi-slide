<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{
  w?: string | number
  h?: string | number
  top?: string | number
  left?: string | number
  right?: string | number
  bottom?: string | number
}>()

const formatUnit = (val: string | number | undefined) => {
  if (val === undefined) return undefined
  return isNaN(Number(val)) ? val : `${val}px`
}

const style = computed(() => ({
  width: formatUnit(props.w) || '240px',
  height: formatUnit(props.h) || '280px',
  top: formatUnit(props.top),
  left: formatUnit(props.left),
  right: formatUnit(props.right),
  bottom: formatUnit(props.bottom)
}))
</script>

<template>
  <div class="pf-blob" :style="style"></div>
</template>

<style scoped>
.pf-blob {
  z-index: -1;
}
</style>
