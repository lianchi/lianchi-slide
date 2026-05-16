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
    <div class="cart-body">
      <slot />
    </div>
  </main>
</template>
