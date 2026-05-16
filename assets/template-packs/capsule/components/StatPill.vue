<script setup lang="ts">
defineProps<{
  value: string | number
  label: string
}>()
</script>

<template>
  <div class="capsule-stat">
    <span class="value">{{ value }}</span>
    <span class="label">{{ label }}</span>
  </div>
</template>

<style scoped>
.capsule-stat {
  border: 2px solid var(--theme-border);
  border-radius: 999px;
  background: var(--theme-surface);
  padding: 24px 18px;
  text-align: center;
}

.value {
  display: block;
  color: var(--theme-coral);
  font-family: var(--theme-display);
  font-size: 44px;
  line-height: 1;
}

.label {
  display: block;
  margin-top: 8px;
  font-size: 12px;
  font-weight: 650;
  letter-spacing: .08em;
  text-transform: uppercase;
  color: var(--theme-fg);
}
</style>
