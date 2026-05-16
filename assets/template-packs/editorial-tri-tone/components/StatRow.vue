<script setup lang="ts">
defineProps<{
  label: string
  value: string | number
  width: string
}>()
</script>

<template>
  <div class="ett-row">
    <div class="label">{{ label }}</div>
    <div class="ett-bar">
      <i :style="{ width: width }"></i>
    </div>
    <div class="value">{{ value }}</div>
  </div>
</template>

<style scoped>
.ett-row {
  display: grid;
  grid-template-columns: 100px 1fr 56px;
  gap: 14px;
  align-items: center;
  padding: 13px 0;
  border-top: 1px solid rgba(246, 237, 220, .26);
  font-size: 16px;
}

.ett-bar {
  height: 10px;
  overflow: hidden;
  border-radius: 999px;
  background: rgba(246, 237, 220, .16);
}

.ett-bar i {
  display: block;
  height: 100%;
  border-radius: inherit;
  background: var(--theme-pink);
}
</style>
