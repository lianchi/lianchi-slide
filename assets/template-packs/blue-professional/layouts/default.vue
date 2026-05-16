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

.blue-body :deep(p) {
  max-width: 620px;
}
</style>
