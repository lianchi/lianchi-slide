<script setup lang="ts">
defineProps<{
  eyebrow?: string
}>()
</script>

<template>
  <main class="se-page">
    <div v-if="eyebrow" class="se-eyebrow">{{ eyebrow }}</div>
    <div class="se-body col-body">
      <slot />
    </div>

  </main>
</template>

<style scoped>
.col-body {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 64px;
  align-items: flex-start;
  padding-top: 40px;
}

.col-body :deep(h2) {
  grid-column: span 2;
  margin-bottom: 24px;
}
</style>
