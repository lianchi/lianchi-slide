<script setup lang="ts">
defineProps<{
  meta?: string
  tone?: 'pink' | 'yellow' | 'burgundy'
}>()
</script>

<template>
  <main class="ett-page" :class="tone">
    <header v-if="meta" class="ett-meta">
      <span>{{ meta }}</span>
    </header>
    <div class="ett-body cover-body">
      <slot />
    </div>

  </main>
</template>

<style scoped>
.cover-body :deep(h1) {
  position: absolute;
  left: 54px;
  right: 54px;
  bottom: 130px;
  font-size: 148px;
  line-height: .8;
  margin-bottom: 0;
  text-transform: none;
}
</style>
