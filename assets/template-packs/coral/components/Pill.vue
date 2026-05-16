<script setup lang="ts">
defineProps<{
  tone?: 'coral' | 'cream' | 'yellow'
}>()
</script>

<template>
  <span class="coral-pill" :class="tone">
    <slot />
  </span>
</template>

<style scoped>
.coral-pill {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 12px 20px;
  border: 2px solid var(--theme-fg);
  border-radius: 999px;
  background: var(--theme-secondary);
  font-family: var(--theme-body);
  font-weight: 600;
  color: var(--theme-fg);
}
.coral { background: var(--theme-primary); }
.cream { background: var(--theme-bg); }
.yellow { background: var(--theme-yellow); }
</style>
