<script setup lang="ts">
defineProps<{
  num: string | number
  title: string
}>()
</script>

<template>
  <div class="cartesian-agenda-item">
    <div class="num">{{ num }}</div>
    <div>
      <strong>{{ title }}</strong>
      <span><slot /></span>
    </div>
  </div>
</template>

<style scoped>
.cartesian-agenda-item {
  display: grid;
  grid-template-columns: 54px 1fr;
  gap: 20px;
  border-top: 1px solid var(--theme-border);
  padding-top: 18px;
}

.num {
  color: var(--theme-accent);
  font-family: var(--theme-display);
  font-size: 34px;
  line-height: 1;
}

strong {
  display: block;
  margin-bottom: 6px;
  color: var(--theme-fg);
  font-weight: 500;
}

span {
  display: block;
  color: var(--theme-muted);
  line-height: 1.5;
  font-size: 16px;
}
</style>
