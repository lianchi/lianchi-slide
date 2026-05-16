<script setup lang="ts">
defineProps<{
  value: string | number
  label: string
  tone?: 'green' | 'pink' | 'orange' | 'yellow'
}>()
</script>

<template>
  <div class="cm-stat-cell" :class="tone">
    <div>
      <div class="cm-stat-value">{{ value }}</div>
      <div class="cm-stat-label">{{ label }}</div>
    </div>
    <div class="cm-stat-detail"><slot /></div>
  </div>
</template>

<style scoped>
.cm-stat-cell {
  position: relative;
  min-height: 128px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: 14px;
  border: 3px solid var(--theme-fg);
}
.green { background: var(--theme-green); color: var(--theme-bg); }
.pink { background: var(--theme-pink); }
.orange { background: var(--theme-orange); color: var(--theme-bg); }
.yellow { background: var(--theme-yellow); }

.cm-stat-value {
  font-family: var(--theme-display);
  font-size: 42px;
  line-height: .86;
}
.cm-stat-label {
  font-family: var(--theme-mono);
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 2px;
  text-transform: uppercase;
}
.cm-stat-detail {
  max-width: 420px;
  margin-top: 4px;
  font-size: 12px;
  line-height: 1.22;
}
</style>
