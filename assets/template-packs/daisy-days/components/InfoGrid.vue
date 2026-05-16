<template>
  <div class="dd-info-grid">
    <slot />
  </div>
</template>

<style scoped>
.dd-info-grid {
  position: relative;
  z-index: 2;
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 16px;
  width: min(760px, 84vw);
}
</style>
