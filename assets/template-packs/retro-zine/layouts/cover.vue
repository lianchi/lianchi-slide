<script setup lang="ts">
import ZineStamp from '../components/ZineStamp.vue'
defineProps<{
  label?: string
  stamp?: string
}>()
</script>

<template>
  <main class="rz-page">
    <div class="rz-body cover-body">
      <div v-if="label" class="rz-label">{{ label }}</div>
      <slot />
      <ZineStamp v-if="stamp" :text="stamp" />
    </div>
  </main>
</template>

<style scoped>
.cover-body {
  justify-content: center;
}
.rz-label {
  font-size: 16px;
  font-weight: 700;
  letter-spacing: 4px;
  text-transform: uppercase;
  color: var(--theme-green);
  margin-bottom: 12px;
}
.cover-body :deep(h1) {
  max-width: 800px;
}
</style>
