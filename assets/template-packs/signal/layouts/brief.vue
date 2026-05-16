<script setup lang="ts">
defineProps<{
  tone?: 'light' | 'navy'
}>()
</script>

<template>
  <main class="sg-page" :class="tone || 'navy'">

    <div class="sg-body">
      <slot />
    </div>
  </main>
</template>
