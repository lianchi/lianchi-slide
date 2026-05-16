<script setup lang="ts">
defineProps<{
  alt?: boolean
}>()
</script>

<template>
  <div class="lt-pill" :class="{ alt }">
    <slot />
  </div>
</template>

<style scoped>
.lt-pill {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 11px 22px;
  border: 1.5px solid var(--theme-ink);
  border-radius: 999px;
  font-family: var(--theme-body);
  font-style: italic;
  font-size: 18px;
  line-height: 1;
  white-space: nowrap;
}
.alt {
  background: var(--theme-ink);
  color: var(--theme-paper);
}
</style>
