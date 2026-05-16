<script setup lang="ts">
defineProps<{
  meta?: string
  tone?: 'paper' | 'cream'
  labelLeft?: string
  labelRight?: string
}>()
</script>

<template>
  <main class="mc-page" :class="tone">
    <header v-if="meta" class="mc-topbar">
      <span>{{ meta }}</span>
    </header>
    <div class="mc-body">
      <div v-if="labelLeft || labelRight" class="mc-chrome">
        <span>{{ labelLeft }}</span>
        <span>{{ labelRight }}</span>
      </div>
      <slot />
    </div>

  </main>
</template>
