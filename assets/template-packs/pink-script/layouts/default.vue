<script setup lang="ts">
defineProps<{
  meta?: string
  brand?: string
}>()
</script>

<template>
  <main class="ps-page">
    <header class="ps-runner">
      <span>{{ meta }}</span>
      <strong v-if="brand">{{ brand }}</strong>
    </header>
    <div class="ps-body">
      <slot />
    </div>

  </main>
</template>

<style scoped>
.ps-runner strong {
  color: var(--theme-pink);
}
</style>
