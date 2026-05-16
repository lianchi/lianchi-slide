<script setup lang="ts">
defineProps<{
  title?: string
  tone?: 'pink' | 'green' | 'yellow' | 'black' | 'white'
  num?: string | number
}>()
</script>

<template>
  <div class="rg-card" :class="tone">
    <div v-if="num" class="num">{{ num }}</div>
    <h3 v-if="title">{{ title }}</h3>
    <div class="content">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.num {
  font-size: 64px;
  font-weight: 900;
  line-height: .9;
  margin-bottom: 12px;
  font-family: var(--theme-display);
}
h3 {
  margin-bottom: 12px;
  text-transform: uppercase;
}
.content {
  font-weight: 500;
  line-height: 1.45;
}
</style>
