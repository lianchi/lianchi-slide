<script setup lang="ts">
defineProps<{
  label?: string
}>()
</script>

<template>
  <main class="cb-page">

    <div v-if="label" class="cb-label">{{ label }}</div>
    <div class="cb-body">
      <slot />
    </div>
    <div class="cobalt-side-patch"></div>
  </main>
</template>

<style scoped>
.cobalt-side-patch {
  position: absolute;
  right: 90px;
  top: 120px;
  width: 180px;
  height: 360px;
  background: repeating-linear-gradient(90deg, var(--theme-fg) 0 2px, transparent 2px 8px);
  clip-path: polygon(30% 0, 100% 0, 100% 82%, 72% 82%, 72% 100%, 0 100%, 0 18%, 30% 18%);
  opacity: .9;
  z-index: 0;
  pointer-events: none;
}
</style>
