<script setup lang="ts">
withDefaults(defineProps<{
  number?: string
  kicker?: string
}>(), {
  number: '',
  kicker: '',
})
</script>

<template>
  <div class="by-spread">
    <aside class="by-spread-left">
      <span v-if="kicker" class="biennale-label">{{ kicker }}</span>
      <span v-if="number" class="by-number">{{ number }}</span>
    </aside>
    <section class="by-spread-right">
      <slot />
    </section>
  </div>
</template>

<style scoped>
.by-spread {
  display: grid;
  grid-template-columns: 0.95fr 1.05fr;
  height: 100%;
}

.by-spread-left {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: 56px;
  background: var(--theme-primary);
  color: var(--theme-fg);
}

.by-number {
  font-family: var(--theme-display);
  font-size: 180px;
  line-height: 0.8;
  color: var(--theme-fg);
}

.by-spread-right {
  padding: 56px;
  background: var(--theme-bg);
}
</style>
