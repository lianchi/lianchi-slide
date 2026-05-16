<script setup lang="ts">
defineProps<{
  tone?: 'blue' | 'orange' | 'paper'
  frame?: boolean
}>()
</script>

<template>
  <main class="pp-page" :class="tone">
    <div v-if="frame" class="pp-frame" />
    <div class="pp-body">

      <slot />
    </div>

  </main>
</template>
