<script setup lang="ts">
import SoftSwatches from '../components/SoftSwatches.vue'
defineProps<{
  eyebrow?: string
  swatches?: boolean
}>()
</script>

<template>
  <main class="se-page">
    <div v-if="eyebrow" class="se-eyebrow">{{ eyebrow }}</div>
    <SoftSwatches v-if="swatches" />
    <div class="se-body editorial-body">
      <slot />
    </div>

  </main>
</template>

<style scoped>
.editorial-body {
  justify-content: center;
}

.editorial-body :deep(h1) {
  margin-bottom: 32px;
}
</style>
