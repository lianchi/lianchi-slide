<script setup lang="ts">
defineProps<{
  label?: string
}>()
</script>

<template>
  <main class="lt-page">
    <div class="lt-body">
      <div v-if="label" class="lt-label">{{ label }}</div>
      <slot />
    </div>

  </main>
</template>
