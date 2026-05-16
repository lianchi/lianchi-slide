<script setup lang="ts">
defineProps<{
  meta?: string
  tone?: 'pink' | 'yellow' | 'burgundy'
}>()
</script>

<template>
  <main class="ett-page" :class="tone">
    <header v-if="meta" class="ett-meta">

    </header>
    <div class="ett-body">
      <slot />
    </div>

  </main>
</template>
