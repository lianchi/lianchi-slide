<script setup lang="ts">
defineProps<{
  tone?: 'acid' | 'carbon'
}>()
</script>

<template>
  <main class="sd-page" :class="tone || 'carbon'">

    <div class="sd-body agency-body">
      <slot />
    </div>

  </main>
</template>

<style scoped>
.agency-body {
  justify-content: center;
}

.agency-body :deep(h1) {
  margin-top: 40px;
}
</style>
