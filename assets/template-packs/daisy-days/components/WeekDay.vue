<script setup lang="ts">
defineProps<{
  name: string
  tone?: 'pink' | 'mint' | 'coral' | 'butter' | 'lavender'
}>()
</script>

<template>
  <div class="dd-day">
    <div class="dd-day-head" :class="tone">{{ name }}</div>
    <ul class="dd-day-list">
      <slot />
    </ul>
  </div>
</template>

<style scoped>
.dd-day {
  overflow: hidden;
  background: #fff;
  border: var(--theme-border);
  border-radius: 20px;
  box-shadow: var(--theme-shadow-sm);
}
.dd-day-head {
  padding: 9px 8px;
  border-bottom: var(--theme-border);
  text-align: center;
  font-family: var(--theme-display);
  font-size: 16px;
}
.pink { background: var(--theme-pink); }
.mint { background: var(--theme-mint); }
.coral { background: var(--theme-orange); color: #fff; }
.butter { background: var(--theme-yellow); }
.lavender { background: var(--theme-purple); }

.dd-day-list {
  display: grid;
  gap: 5px;
  margin: 0;
  padding: 10px 12px;
  list-style: none;
}
.dd-day-list :deep(li) {
  position: relative;
  padding-left: 12px;
  color: var(--theme-muted);
  font-size: 12px;
  font-weight: 700;
  line-height: 1.25;
  text-align: left;
}
.dd-day-list :deep(li::before) {
  content: "-";
  position: absolute;
  left: 0;
  top: 0;
  width: auto;
  height: auto;
  border: none;
  background: none;
  color: inherit;
}
</style>
