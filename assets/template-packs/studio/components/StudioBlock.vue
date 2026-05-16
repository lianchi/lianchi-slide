<script setup lang="ts">
defineProps<{
  label: string
  value: string
}>()
</script>

<template>
  <div class="sd-block">
    <div class="val">{{ value }}</div>
    <div class="lab">{{ label }}</div>
  </div>
</template>

<style scoped>
.sd-block {
  padding: 24px;
  border: 1px solid currentColor;
  min-height: 180px;
  display: flex;
  flex-direction: column;
}
.val {
  font-family: var(--theme-display);
  font-size: 82px;
  font-weight: 900;
  line-height: .8;
}
.lab {
  margin-top: auto;
  font-family: var(--theme-mono);
  font-size: 14px;
  text-transform: uppercase;
  letter-spacing: 2px;
}
</style>
