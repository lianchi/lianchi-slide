<script setup lang="ts">
defineProps<{
  tone?: string
  titleLight?: boolean
}>()
</script>

<template>
  <main class="dy-page" :class="[tone, { 'title-light': titleLight }]">
    <slot name="decor" />
    <div style="position:relative; z-index:2; width: 100%; display: flex; flex-direction: column; align-items: center;">
      <slot />
    </div>
  </main>
</template>
