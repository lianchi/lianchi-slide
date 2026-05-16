<template>
  <div class="nb-grid">
    <slot />
  </div>
</template>

<style scoped>
.nb-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 22px;
  margin-top: 40px;
}

/* 根据 nth-child 自动处理倾斜和颜色 */
.nb-grid :deep(.nb-card:nth-child(2)) {
  background: var(--theme-secondary);
  transform: rotate(1.5deg);
}

.nb-grid :deep(.nb-card:nth-child(3)) {
  background: var(--theme-green);
  transform: rotate(-1.5deg);
}
</style>
