<script setup lang="ts">
defineProps<{
  num: string | number
  label: string
}>()
</script>

<template>
  <div class="broadside-cell">
    <span class="num">{{ num }}</span>
    <span class="label">{{ label }}</span>
    <span class="body"><slot /></span>
  </div>
</template>

<style scoped>
.broadside-cell {
  min-height: 170px;
  padding: 22px 20px;
  background: var(--theme-surface);
}

.num {
  display: block;
  color: var(--local-accent, var(--theme-accent));
  font-family: var(--theme-display);
  font-size: 52px;
  line-height: 1;
}

.label {
  display: block;
  margin-top: 8px;
  font-family: var(--theme-mono);
  font-size: 10px;
  letter-spacing: .16em;
  text-transform: uppercase;
}

.body {
  display: block;
  margin-top: 10px;
  font-size: 13px;
  line-height: 1.55;
  color: inherit;
  opacity: .8;
}
</style>
