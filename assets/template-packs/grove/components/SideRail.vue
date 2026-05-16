<script setup lang="ts">
defineProps<{ text: string }>()
</script>

<template>
  <div class="gr-rail">
    <span>{{ text }}</span>
  </div>
</template>

<style scoped>
.gr-rail {
  position: absolute;
  top: 0;
  bottom: 0;
  right: 0;
  width: 76px;
  border-left: 1px solid rgba(212, 207, 191, 0.14);
  display: grid;
  place-items: center;
}

.gr-rail span {
  writing-mode: vertical-rl;
  transform: rotate(180deg);
  font-family: var(--theme-mono);
  color: var(--theme-paper);
  font-size: 12px;
  letter-spacing: 4px;
  text-transform: uppercase;
  opacity: .4;
}
</style>
