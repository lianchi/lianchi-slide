<script setup lang="ts">
defineProps<{
  tone?: 'forest' | 'paper'
  label?: string
  dot?: boolean
}>()
</script>

<template>
  <main class="mt-page" :class="tone">
    <div class="mt-body cover-body">
      <div v-if="label" class="mt-label">{{ label }}</div>
      <slot />
      <slot name="footer" />
      <WoodDot v-if="dot" />
    </div>

  </main>
</template>

<style scoped>
.cover-body {
  padding-top: 32px;
}
</style>
