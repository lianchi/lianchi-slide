<script setup lang="ts">
withDefaults(defineProps<{
  tone?: 'dark' | 'orange' | 'light'
  section?: string
  tag?: string
}>(), {
  tone: 'orange',
  section: '',
  tag: '',
})
</script>

<template>
  <main class="bs-page" :class="`tone-${tone}`">
    <div v-if="section || tag" class="bs-topline">
      <span>{{ section }}</span>
      <span>{{ tag }}</span>
    </div>
    <div class="bs-body cover-body">
      <slot />
    </div>
  </main>
</template>

<style scoped>
.cover-body :deep(h1) {
  font-size: 128px;
}

.cover-body :deep(h1 + p) {
  max-width: 340px;
  margin-top: 18px;
  font-size: 14px;
  line-height: 1.55;
  opacity: 0.9;
}
</style>
