<script setup lang="ts">
withDefaults(defineProps<{
  section?: string
  tag?: string
}>(), {
  section: '',
  tag: '',
})
</script>

<template>
  <div class="blue-page">
    <header v-if="section || tag" class="blue-header">
      <span>{{ section }}</span>
      <span v-if="tag" class="tag">{{ tag }}</span>
    </header>
    <section class="blue-body">
      <slot />
      <div class="split-content">
        <div class="split-left">
          <slot name="left" />
        </div>
        <div class="split-right">
          <slot name="right" />
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
.blue-page {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  height: 100%;
  padding: 42px 58px;
  background: var(--theme-bg);
}

.blue-body {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.split-content {
  display: grid;
  grid-template-columns: .9fr 1.1fr;
  gap: 42px;
  align-items: start;
}

.split-left,
.split-right {
  border: 1px solid var(--theme-border);
  background: var(--theme-surface);
  padding: 32px;
}

.split-content :deep(p) {
  max-width: none;
}

.split-left :deep(strong),
.split-right :deep(strong) {
  display: block;
  margin-bottom: 10px;
  color: var(--theme-fg);
  font-family: var(--theme-display);
  font-size: 22px;
}
</style>
