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
  </main>
</template>
