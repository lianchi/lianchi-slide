<script setup lang="ts">
defineProps<{
  orange?: boolean
  rect?: boolean
}>()
</script>

<template>
  <div class="mt-tag" :class="{ orange, rect }">
    <slot />
  </div>
</template>

<style scoped>
.mt-tag {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 10px 18px;
  border: 1.5px solid currentColor;
  border-radius: 999px;
  font-family: var(--theme-display);
  color: var(--theme-paper-alt);
  font-size: 18px;
  line-height: 1;
  text-transform: uppercase;
}

.orange {
  background: var(--theme-accent);
  color: var(--theme-paper);
  border-color: var(--theme-accent);
}

.rect {
  border-radius: 14px;
}
</style>
