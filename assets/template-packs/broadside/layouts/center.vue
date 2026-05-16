<script setup lang="ts">
withDefaults(defineProps<{
  tone?: 'dark' | 'orange' | 'light'
  section?: string
  tag?: string
}>(), {
  tone: 'dark',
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
    <div class="bs-body center-body">
      <slot />
    </div>
  </main>
</template>

<style scoped>
.center-body {
  align-items: center;
  justify-content: center;
  text-align: center;
}

.center-body :deep(h1) {
  max-width: 20ch;
}
</style>
