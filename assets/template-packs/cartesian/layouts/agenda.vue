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
    <div class="cart-body agenda-body">
      <div class="left">
        <slot />
      </div>
      <div class="right">
        <slot name="right" />
      </div>
    </div>
  </main>
</template>

<style scoped>
.agenda-body {
  display: grid;
  grid-template-columns: .95fr 1.05fr;
  gap: 59px;
  align-items: center;
  height: 100%;
}
.left :deep(h1),
.left :deep(h2) {
  margin-bottom: 0;
}
.left :deep(h1 + p),
.left :deep(h2 + p) {
  max-width: 520px;
  margin-top: 22px;
  color: var(--theme-muted);
  font-size: 20px;
  line-height: 1.6;
}
</style>
