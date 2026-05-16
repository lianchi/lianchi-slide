<script setup lang="ts">
defineProps<{
  tone?: 'paper' | 'alt'
}>()
</script>

<template>
  <main class="pf-page" :class="tone">
    <div class="pf-body cover-body">
      <slot />
    </div>

  </main>
</template>

<style scoped>
.cover-body {
  justify-content: center;
  padding-bottom: 40px;
}

.cover-body :deep(h1) {
  font-size: 70px;
  max-width: 720px;
  line-height: 1.05;
}
</style>
