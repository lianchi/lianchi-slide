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
    <div class="ps-body cover">
      <slot />
    </div>

  </main>
</template>

<style scoped>
.ps-runner strong {
  color: var(--theme-pink);
}

.ps-body.cover {
  align-items: center;
  text-align: center;
}

.ps-body.cover :deep(h1) {
  margin-bottom: 24px;
}
</style>
