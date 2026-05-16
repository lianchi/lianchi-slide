<script setup lang="ts">
defineProps<{
  tone?: 'paper' | 'alt'
}>()
</script>

<template>
  <main class="pap-page" :class="tone">
    <div class="pap-body cover-body">

      <slot />
    </div>
  </main>
</template>

<style scoped>
.cover-body {
  justify-content: center;
  align-items: center;
  text-align: center;
}

.cover-body :deep(h1) {
  font-size: 96px;
  line-height: .9;
}
</style>
