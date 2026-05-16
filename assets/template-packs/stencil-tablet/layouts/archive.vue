<script setup lang="ts">
defineProps<{
  left?: string
  right?: string
  tone?: 'dark' | 'light'
}>()
</script>

<template>
  <main class="st-page" :class="tone || 'light'">
    <div class="st-topbar">
      <span>{{ left || 'ARCHIVE 01' }}</span>
      <span>{{ right || 'FIELD NOTES' }}</span>
    </div>
    <div class="st-body archive-body">
      <slot />
    </div>
  </main>
</template>

<style scoped>
.archive-body {
  justify-content: center;
}
.archive-body :deep(h1) {
  margin-top: 40px;
}
</style>
