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
    <div class="cart-body statement-body">
      <slot />
    </div>
  </main>
</template>

<style scoped>
.statement-body :deep(h1) {
  max-width: 850px;
  margin-top: 77px;
  color: var(--theme-fg);
  font-family: var(--theme-display);
  font-size: 66px;
  font-weight: 400;
  line-height: 1.12;
  margin-bottom: 0;
}
</style>
