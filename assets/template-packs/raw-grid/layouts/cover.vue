<script setup lang="ts">
defineProps<{
  label?: string
  tone?: 'pink' | 'green' | 'yellow' | 'white'
}>()
</script>

<template>
  <main class="rg-page">
    <div class="rg-split">
      <div class="rg-panel left" :class="tone || 'pink'">
        <div v-if="label" class="rg-label">{{ label }}</div>
        <slot name="left" />
      </div>
      <div class="rg-panel right">
        <slot />
      </div>
    </div>
  </main>
</template>

<style scoped>
.rg-split {
  display: grid;
  grid-template-columns: 1.1fr 0.9fr;
  height: 100%;
}
.rg-panel {
  padding: 64px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}
.rg-panel.left {
  border-right: var(--theme-border);
}
.rg-panel.pink { background: var(--theme-pink); }
.rg-panel.green { background: var(--theme-green); }
.rg-panel.yellow { background: var(--theme-yellow); }
.rg-panel.white { background: var(--theme-bg); }

.rg-panel :deep(h1) {
  font-size: 104px;
  margin: 0;
}
</style>
