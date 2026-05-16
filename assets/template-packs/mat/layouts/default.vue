<script setup lang="ts">
defineProps<{
  tone?: 'forest' | 'paper'
  label?: string
}>()
</script>

<template>
  <main class="mt-page" :class="tone">
    <div class="mt-body">
      <div v-if="label" class="mt-label">{{ label }}</div>
      <slot />
    </div>

  </main>
</template>
