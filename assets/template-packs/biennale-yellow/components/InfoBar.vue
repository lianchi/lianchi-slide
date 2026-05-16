<template>
  <footer class="info-bar">
    <slot />
  </footer>
</template>

<style scoped>
.info-bar {
  position: absolute;
  left: 64px;
  right: 64px;
  bottom: 100px;
  z-index: 2;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
  gap: 30px;
}
</style>
