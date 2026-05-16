<script setup lang="ts">
defineProps<{
  title?: string
  tone?: 'green' | 'white'
}>()
</script>

<template>
  <div class="rz-card" :class="tone">
    <h3 v-if="title">{{ title }}</h3>
    <div class="content">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.rz-card {
  padding: 24px;
  border: var(--theme-border);
  background: var(--theme-white) !important;
  color: var(--theme-ink) !important; /* 强制深色文字 */
  min-height: 200px;
}
.rz-card.green {
  background: var(--theme-green) !important;
  color: var(--theme-white) !important;
}
.rz-card.green h3 { color: var(--theme-white) !important; }
h3 { 
  margin-bottom: 12px; 
  text-transform: uppercase;
  color: inherit; /* 继承父容器强制色 */
}
.content { font-size: 18px; line-height: 1.45; }
</style>
