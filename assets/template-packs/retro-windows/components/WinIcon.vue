<script setup lang="ts">
defineProps<{
  label: string
}>()
</script>

<template>
  <div class="rw-icon">
    <div class="box">
      <span v-if="label.endsWith('.exe')">⚙️</span>
      <span v-else-if="label.endsWith('.txt')">📄</span>
      <span v-else-if="label.endsWith('.xls')">📊</span>
      <span v-else>📁</span>
    </div>
    <div class="label">{{ label }}</div>
  </div>
</template>

<style scoped>
.rw-icon {
  width: 100px;
  text-align: center;
  cursor: pointer;
}
.box {
  width: 48px;
  height: 48px;
  margin: 0 auto 8px;
  display: grid;
  place-items: center;
  font-size: 32px;
}
.label {
  color: #fff;
  font-family: "VT323", monospace;
  font-size: 18px;
  text-shadow: 1px 1px 0 #000;
  line-height: 1.2;
}
</style>
