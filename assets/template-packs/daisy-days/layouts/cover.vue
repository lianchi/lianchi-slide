<script setup lang="ts">
defineProps<{
  tone?: string
  badge?: string
}>()
</script>

<template>
  <main class="dy-page" :class="tone">
    <slot name="decor" />
    <div class="dd-title-box">
      <div v-if="badge" class="dy-badge">{{ badge }}</div>
      <slot />
    </div>
  </main>
</template>
