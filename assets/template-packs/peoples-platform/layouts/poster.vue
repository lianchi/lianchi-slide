<script setup lang="ts">
defineProps<{
  tone?: 'blue' | 'orange' | 'paper'
  frame?: boolean
}>()
</script>

<template>
  <main class="pp-page" :class="tone">
    <div v-if="frame" class="pp-frame" />
    <header class="pp-footer">


    </header>
    <div class="mc-body poster-body">
      <slot />
    </div>
  </main>
</template>

<style scoped>
.poster-body {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding-bottom: 60px;
}

.poster-body :deep(h1) {
  font-size: 108px;
  line-height: .9;
}
</style>
