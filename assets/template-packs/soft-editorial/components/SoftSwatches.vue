<template>
  <div class="se-swatches">
    <div class="swatch pink"></div>
    <div class="swatch lemon"></div>
    <div class="swatch blush"></div>
    <div class="swatch sage"></div>
  </div>
</template>

<style scoped>
.se-swatches {
  position: absolute;
  top: 60px;
  right: 80px;
  display: flex;
  gap: 12px;
}
.swatch {
  width: 48px;
  height: 48px;
  border-radius: 50%;
}
.pink { background: var(--theme-pink); }
.lemon { background: var(--theme-lemon); }
.blush { background: var(--theme-blush); }
.sage { background: var(--theme-sage); }
</style>
