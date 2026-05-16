<script setup lang="ts">
defineProps<{
  label?: string
}>()
</script>

<template>
  <main class="sc-page">
    <div class="sc-body">
      <div v-if="label" class="sc-micro">{{ label }}</div>
      <slot />
    </div>

  </main>
</template>
