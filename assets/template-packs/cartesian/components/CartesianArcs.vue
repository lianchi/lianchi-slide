<template>
  <div class="cart-arcs">
    <div class="arc-outer"></div>
    <div class="arc-inner"></div>
  </div>
</template>

<style scoped>
.cart-arcs {
  position: absolute;
  inset: 0;
  pointer-events: none;
  z-index: 0;
  overflow: hidden;
}
.arc-outer {
  position: absolute;
  right: 59px;
  bottom: 44px;
  width: 294px;
  height: 294px;
  border: 1px solid var(--theme-border);
  border-radius: 50%;
  opacity: .55;
}
.arc-inner {
  position: absolute;
  right: 88px;
  bottom: 72px;
  width: 216px;
  height: 216px;
  border: 1px dashed var(--theme-border);
  border-radius: 50%;
  opacity: .45;
}
</style>
