<script setup lang="ts">
withDefaults(defineProps<{
  label?: string
  secondary?: boolean
}>(), {
  secondary: false
})
</script>

<template>
  <main class="cart-page" :class="{ 'bg-secondary': secondary }">
    <CartesianArcs />
    <div class="cart-label" v-if="label">{{ label }}</div>
    <div class="cart-body cover-body">
      <slot />
    </div>
  </main>
</template>

<style scoped>
.cover-body :deep(h1 + p) {
  max-width: 520px;
  margin-top: 22px;
  color: var(--theme-muted);
  font-size: 20px;
  line-height: 1.6;
}
</style>
