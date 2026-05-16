<script setup lang="ts">
defineProps<{
  tone?: 'paper' | 'alt'
}>()
</script>

<template>
  <main class="pf-page" :class="tone">
    <div class="pf-body">
      <slot />
    </div>

  </main>
</template>
