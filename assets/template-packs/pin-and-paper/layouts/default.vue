<script setup lang="ts">
defineProps<{
  label?: string
  tone?: 'paper' | 'alt'
}>()
</script>

<template>
  <main class="pap-page" :class="tone">
    <div v-if="label" class="pap-label">{{ label }}</div>
    <div class="pap-body">
      <slot />
    </div>

  </main>
</template>
