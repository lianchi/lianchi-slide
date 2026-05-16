<script setup lang="ts">
withDefaults(defineProps<{
  bg?: 'plain' | 'dots' | 'cream' | 'blue'
}>(), {
  bg: 'plain',
})
</script>

<template>
  <main class="bf-page" :class="[`bg-${bg}`]">
    <div class="bf-content">
      <div class="split-left">
        <slot />
      </div>
      <div class="split-right">
        <slot name="right" />
      </div>
    </div>
  </main>
</template>

<style scoped>
.bf-page {
  position: relative;
  z-index: 1;
  box-sizing: border-box;
  height: 100%;
  padding: 46px;
  background: var(--theme-bg);
}

.bg-dots {
  background-image: radial-gradient(circle, var(--theme-fg) 1.2px, transparent 1.2px);
  background-size: 24px 24px;
}

.bg-cream {
  background-color: var(--theme-cream);
}

.bg-blue {
  background-color: var(--theme-secondary);
}

.bf-content {
  position: relative;
  z-index: 1;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
}

/* 左右对比框样式 */
.bf-content>div {
  border: var(--theme-border);
  padding: 26px;
  background: var(--theme-surface);
  box-shadow: var(--theme-shadow);
}

.split-right {
  background: var(--theme-accent) !important;
}

.bf-content :deep(h3) {
  margin-top: 0;
}

.bf-content :deep(p) {
  margin-bottom: 0;
}
</style>
