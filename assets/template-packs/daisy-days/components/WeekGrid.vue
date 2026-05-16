<template>
  <div class="dd-week-grid">
    <slot />
  </div>
</template>

<style scoped>
.dd-week-grid {
  position: relative;
  z-index: 2;
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  gap: 8px;
  width: min(920px, 100%);
}
</style>
