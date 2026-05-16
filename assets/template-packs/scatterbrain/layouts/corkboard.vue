<script setup lang="ts">
defineProps<{
  label?: string
}>()
</script>

<template>
  <main class="sb-page cork">
    <div class="sb-body">
      <div v-if="label" class="sb-label">{{ label }}</div>
      <slot />
    </div>
  </main>
</template>

<style scoped>
.sb-label {
  font-family: var(--theme-hand);
  font-size: 24px;
  background: var(--theme-yellow);
  display: inline-block;
  padding: 4px 12px;
  transform: rotate(-2deg);
  margin-bottom: 24px;
  box-shadow: 2px 2px 0 var(--theme-shadow);
  color: var(--theme-ink);
}
</style>
