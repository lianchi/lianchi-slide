<script setup lang="ts">
defineProps<{
  title: string
  tone?: 'red' | 'blue' | 'green' | 'pink' | 'orange' | 'yellow'
}>()
</script>

<template>
  <div class="sc-card">
    <div class="sc-card-title" :class="tone">{{ title }}</div>
    <div class="sc-card-content">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.sc-card {
  padding: 24px;
  border: var(--theme-border);
  background: rgba(58, 37, 22, 0.05);
  color: var(--theme-ink) !important;
  min-height: 200px;
}
.sc-card-title {
  font-family: var(--theme-display);
  font-size: 42px;
  margin-bottom: 12px;
  line-height: 0.9;
  color: var(--theme-ink); /* 默认 */
}
.sc-card-title.red { color: var(--theme-red); }
.sc-card-title.blue { color: var(--theme-blue); }
.sc-card-title.green { color: var(--theme-green); }
.sc-card-title.pink { color: var(--theme-pink); }
.sc-card-title.orange { color: var(--theme-orange); }
.sc-card-title.yellow { color: var(--theme-yellow); }

.sc-card-content {
  font-size: 18px;
  line-height: 1.45;
}
</style>
