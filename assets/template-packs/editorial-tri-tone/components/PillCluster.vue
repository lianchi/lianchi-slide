<template>
  <div class="ett-pill-cluster">
    <slot />
  </div>
</template>

<style scoped>
.ett-pill-cluster {
  position: relative;
  z-index: 2;
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  max-width: 900px;
  padding-top: 40px;
}

.ett-pill-cluster :deep(.ett-pill) {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 10px 20px;
  border-radius: 999px;
  background: var(--theme-burgundy);
  color: var(--theme-yellow);
  font-size: 24px;
  font-weight: 600;
  line-height: 1;
}

.ett-pill-cluster :deep(.ett-pill:nth-child(even)) {
  background: var(--theme-yellow);
  color: var(--theme-burgundy);
}
</style>
