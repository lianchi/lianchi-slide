<script setup lang="ts">
defineProps<{
  time: string
  title: string
}>()
</script>

<template>
  <div class="schedule-item">
    <time>{{ time }}</time>
    <div>
      <strong>{{ title }}</strong>
      <span class="schedule-desc"><slot /></span>
    </div>
  </div>
</template>

<style scoped>
.schedule-item {
  display: grid;
  grid-template-columns: 88px 1fr;
  gap: 22px;
  border-top: 1px solid rgba(27, 37, 102, 0.2);
  padding-top: 16px;
}

.schedule-item + .schedule-item {
  margin-top: 6px;
}

.schedule-item time {
  font-family: var(--theme-mono);
  font-size: 13px;
  color: var(--theme-muted);
  padding-top: 2px;
}

.schedule-item strong {
  display: block;
  margin-bottom: 4px;
  font-size: 18px;
  color: var(--theme-fg);
}

.schedule-desc {
  display: block;
  font-size: 15px;
  line-height: 1.5;
  color: var(--theme-muted);
}
</style>
