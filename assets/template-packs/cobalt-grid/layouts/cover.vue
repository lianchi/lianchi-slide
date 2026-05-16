<script setup lang="ts">
defineProps<{
  label?: string
}>()
</script>

<template>
  <main class="cb-page">

    <div v-if="label" class="cb-label">{{ label }}</div>
    <div class="cb-body cover-body">
      <slot />
    </div>
  </main>
</template>

<style scoped>
.cover-body :deep(h1) {
  max-width: 760px;
  padding-top: 44px;
  font-size: 128px;
  line-height: .92;
}

.cover-body :deep(h1 + p) {
  margin-top: 8px;
  font-family: var(--theme-display);
  font-size: 36px;
  font-style: italic;
}
</style>
