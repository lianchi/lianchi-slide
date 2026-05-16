<script setup lang="ts">
defineProps<{
  title: string
  num?: string | number
}>()
</script>

<template>
  <div class="ett-value-card">
    <div class="ett-card-top">
      <div v-if="num" class="ett-card-num">{{ num }}</div>
      <div class="ett-card-title">{{ title }}</div>
    </div>
    <div class="ett-card-text"><slot /></div>
  </div>
</template>

<style scoped>
.ett-value-card {
  min-height: 188px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: 16px;
  border-radius: 20px;
  background: var(--theme-burgundy);
  color: var(--theme-yellow);
}

.ett-value-card:nth-child(even) {
  background: var(--theme-yellow);
  color: var(--theme-burgundy);
}

.ett-card-num {
  font-family: var(--theme-mono);
  font-size: 14px;
  letter-spacing: 2.4px;
  opacity: .72;
  margin-bottom: 4px;
}

.ett-card-title {
  font-size: 26px;
  font-weight: 650;
  line-height: .95;
}

.ett-card-text {
  font-size: 16px;
  line-height: 1.28;
  opacity: .86;
  margin-top: 12px;
}
</style>
