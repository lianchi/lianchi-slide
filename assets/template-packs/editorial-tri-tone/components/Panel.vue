<script setup lang="ts">
defineProps<{
  dark?: boolean
}>()
</script>

<template>
  <section class="ett-panel" :class="{ dark }">
    <slot />
  </section>
</template>

<style scoped>
.ett-panel {
  box-sizing: border-box;
  height: 100%;
  min-height: 0;
  padding: 68px 48px 42px;
  display: flex;
  flex-direction: column;
}

.dark {
  background: var(--theme-burgundy);
  color: var(--theme-yellow);
}

.ett-panel :deep(.ett-chapter) {
  font-family: var(--theme-serif);
  font-size: 126px;
  font-style: italic;
  line-height: .86;
}

.ett-panel :deep(.ett-lede) {
  max-width: 480px;
  margin-top: 24px;
  font-size: 34px;
  font-weight: 500;
  line-height: 1.02;
}

.ett-panel :deep(.ett-label) {
  font-family: var(--theme-mono);
  font-size: 14px;
  letter-spacing: 2.8px;
  text-transform: uppercase;
}

.ett-panel :deep(.ett-signature) {
  margin-top: auto;
  font-family: var(--theme-serif);
  font-size: 44px;
  font-style: italic;
}
</style>
