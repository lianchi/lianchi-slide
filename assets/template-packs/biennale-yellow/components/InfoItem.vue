<script setup lang="ts">
defineProps<{
  label: string
}>()
</script>

<template>
  <div class="info-item">
    <strong>{{ label }}</strong>
    <span class="info-text"><slot /></span>
  </div>
</template>

<style scoped>
.info-item {
  border-top: 1px solid var(--theme-fg);
  padding-top: 12px;
}

.info-item strong {
  display: block;
  margin-bottom: 6px;
  font-size: 11px;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: var(--theme-fg);
}

.info-text {
  display: block;
  font-size: 14px;
  line-height: 1.45;
  color: var(--theme-muted);
}
</style>
