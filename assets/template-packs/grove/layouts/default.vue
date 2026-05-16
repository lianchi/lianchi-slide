<script setup lang="ts">
defineProps<{
  meta?: string
  tone?: 'forest' | 'paper'
}>()
</script>

<template>
  <main class="gr-page" :class="tone">
    <header v-if="meta" class="gr-topbar">
      <span>{{ meta }}</span>
    </header>
    <div class="gr-body">
      <slot />
    </div>

  </main>
</template>
