<script setup lang="ts">
withDefaults(defineProps<{
  date?: string
}>(), {
  date: '',
})
</script>

<template>
  <div class="by-page by-page--cover">
    <div v-if="date" class="by-date">{{ date }}</div>
    <div class="by-body">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.by-page {
  position: relative;
  box-sizing: border-box;
  height: 100%;
  padding: 48px 64px;
  overflow: hidden;
}

.by-page--cover::before {
  content: "";
  position: absolute;
  inset: 0;
  background: var(--theme-primary);
}

.by-body {
  position: relative;
  z-index: 1;
  height: 100%;
}

/* 封面段落宽度限制 */
.by-body :deep(p) {
  max-width: 560px;
}

.by-date {
  position: absolute;
  top: 40px;
  right: 40px;
  z-index: 2;
  font-family: var(--theme-display);
  font-size: 32px;
  text-align: right;
  color: var(--theme-fg);
}
</style>
