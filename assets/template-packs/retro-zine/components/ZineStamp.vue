<script setup lang="ts">
defineProps<{
  text: string
  top?: string
  right?: string
}>()
</script>

<template>
  <div class="rz-stamp" :style="{ top: top || '15%', right: right || '10%' }">
    {{ text }}
  </div>
</template>

<style scoped>
.rz-stamp {
  position: absolute;
  display: inline-block;
  padding: 12px 24px;
  border: 3px solid var(--theme-ink);
  background: var(--theme-green);
  color: var(--theme-white);
  transform: rotate(-8deg);
  font-family: var(--theme-display);
  font-size: 32px;
  letter-spacing: 2px;
  z-index: 10;
}
</style>
