<script setup lang="ts">
withDefaults(defineProps<{
  section?: string
  label?: string
}>(), {
  section: '',
  label: '',
})
</script>

<template>
  <div class="orbit-page">
    <header v-if="label || section" class="orbit-chrome">
      <span>{{ label }}</span>
      <span v-if="section">SECTOR {{ section }}</span>
    </header>
    <section class="orbit-panel">
      <div class="orbit-panel-text">
        <slot />
      </div>
      <div class="orbit-ring-wrap" aria-hidden="true">
        <div class="orbit-ring">
          <div class="node node-a" />
          <div class="node node-b" />
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
.orbit-page {
  position: relative;
  z-index: 1;
  display: grid;
  grid-template-rows: auto 1fr auto;
  height: 100%;
  padding: 34px 48px;
}

/* 轨道面板：像素边框 + 右侧轨道环 */
.orbit-panel {
  display: grid;
  grid-template-columns: 1fr 220px;
  gap: 32px;
  align-items: center;
  align-self: center;
  position: relative;
  background: var(--theme-surface);
  padding: 28px 32px;
  box-shadow: var(--theme-shadow);
}

.orbit-panel::before {
  content: "";
  position: absolute;
  inset: -4px;
  border: var(--theme-border);
  pointer-events: none;
}

.orbit-panel :deep(p) {
  max-width: none;
}

/* 轨道环装饰 */
.orbit-ring-wrap {
  display: grid;
  place-items: center;
}

.orbit-ring {
  width: 180px;
  aspect-ratio: 1;
  border: 3px dashed var(--theme-primary);
  border-radius: 50%;
  position: relative;
  animation: orbit-spin 20s linear infinite;
}

.node {
  position: absolute;
  width: 16px;
  height: 16px;
  border-radius: 2px;
}

.node-a {
  top: 18px;
  left: 32px;
  background: var(--theme-accent);
  box-shadow: 0 0 16px var(--theme-accent);
}

.node-b {
  right: 26px;
  bottom: 22px;
  background: var(--theme-secondary);
  box-shadow: 0 0 16px var(--theme-secondary);
}

@keyframes orbit-spin {
  to {
    transform: rotate(360deg);
  }
}
</style>
