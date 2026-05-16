<script setup lang="ts">
withDefaults(defineProps<{
  color?: string
}>(), {
  color: 'yellow'
})
</script>

<template>
  <span class="pill-badge" :style="{ background: `var(--theme-${color}, var(--theme-yellow))` }">
    <slot />
  </span>
</template>

<style scoped>
.pill-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border: 2px solid var(--theme-border);
  border-radius: 9999px;
  padding: 14px 30px;
  font-weight: 650;
  letter-spacing: .08em;
  text-transform: uppercase;
  color: var(--theme-fg);
}
</style>
