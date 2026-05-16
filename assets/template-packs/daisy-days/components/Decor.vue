<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{
  type: 'daisy' | 'star' | 'sun' | 'rainbow'
  top?: string
  bottom?: string
  left?: string
  right?: string
  size?: string
  color?: string
}>()

const style = computed(() => ({
  top: props.top,
  bottom: props.bottom,
  left: props.left,
  right: props.right,
  '--size': props.size,
  '--color': props.color
}))
</script>

<template>
  <div class="dd-decor" :class="type" :style="style" aria-hidden="true" />
</template>

<style scoped>
.dd-decor {
  position: absolute;
  z-index: 1;
  pointer-events: none;
}
.daisy {
  width: var(--size, 140px);
  height: var(--size, 140px);
  border-radius: 50%;
  background:
    radial-gradient(circle at 50% 50%, var(--theme-yellow) 0 20%, transparent 21%),
    radial-gradient(ellipse at 50% 0%, #fff 0 24%, transparent 25%),
    radial-gradient(ellipse at 100% 50%, #fff 0 24%, transparent 25%),
    radial-gradient(ellipse at 50% 100%, #fff 0 24%, transparent 25%),
    radial-gradient(ellipse at 0% 50%, #fff 0 24%, transparent 25%),
    radial-gradient(ellipse at 18% 18%, #fff 0 18%, transparent 19%),
    radial-gradient(ellipse at 82% 18%, #fff 0 18%, transparent 19%),
    radial-gradient(ellipse at 82% 82%, #fff 0 18%, transparent 19%),
    radial-gradient(ellipse at 18% 82%, #fff 0 18%, transparent 19%);
  filter: drop-shadow(0 0 0 var(--theme-fg));
}
.star {
  width: var(--size, 70px);
  height: var(--size, 70px);
  background: var(--color, #fff);
  clip-path: polygon(50% 0, 62% 32%, 98% 35%, 70% 57%, 79% 94%, 50% 74%, 21% 94%, 30% 57%, 2% 35%, 38% 32%);
  outline: 2px solid var(--theme-fg);
}
.sun {
  width: var(--size, 126px);
  height: var(--size, 126px);
  border: var(--theme-border);
  border-radius: 50%;
  background: var(--theme-yellow);
  box-shadow: var(--theme-shadow-sm);
}
.rainbow {
  width: var(--size, 180px);
  aspect-ratio: 1.55;
  border: var(--theme-border);
  border-bottom: 0;
  border-radius: 180px 180px 0 0;
  background:
    radial-gradient(ellipse at 50% 100%, transparent 0 32%, var(--theme-bg) 33% 41%, var(--theme-blue) 42% 53%, var(--theme-purple) 54% 65%, var(--theme-pink) 66% 77%, var(--theme-orange) 78% 100%);
}
</style>
