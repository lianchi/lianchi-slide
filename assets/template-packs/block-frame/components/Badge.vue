<script setup lang="ts">
withDefaults(defineProps<{
  color?: 'yellow' | 'pink' | 'blue' | 'green' | 'cream'
}>(), {
  color: 'yellow',
})
</script>

<template>
  <span class="nb-label" :class="color">
    <slot />
  </span>
</template>

<style scoped>
.nb-label {
  display: inline-block;
  border: 3px solid var(--theme-fg);
  padding: 6px 14px;
  background: var(--theme-accent);
  box-shadow: var(--theme-shadow-sm);
  font-family: var(--theme-mono);
  font-size: 14px;
  font-weight: 700;
  letter-spacing: .08em;
  text-transform: uppercase;
  margin-bottom: 24px;
}

.nb-label.pink { background: var(--theme-primary); }
.nb-label.blue { background: var(--theme-secondary); }
.nb-label.green { background: var(--theme-green); }
.nb-label.cream { background: var(--theme-cream); }
</style>
