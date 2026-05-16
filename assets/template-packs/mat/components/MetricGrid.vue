<template>
  <div class="mt-metric-grid">
    <slot />
  </div>
</template>

<style scoped>
.mt-metric-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 14px;
  margin-top: 24px;
}
</style>
