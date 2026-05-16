<script setup lang="ts">
defineProps<{
  title: string
  tag?: string
  rotate?: string | number
}>()
</script>

<template>
  <div class="pap-card" :style="{ transform: rotate ? `rotate(${rotate}deg)` : '' }">
    <div v-if="tag" class="pap-handnote card-tag">{{ tag }}</div>
    <h3>{{ title }}</h3>
    <div class="card-content">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.pap-card h3 {
  margin: 16px 0 12px;
}
.card-tag {
  top: -12px;
  right: -10px;
  transform: rotate(15deg);
  white-space: nowrap;
}
.card-content {
  font-size: 17px;
  line-height: 1.45;
}
</style>
