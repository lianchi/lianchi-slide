<template>
  <div class="by-page by-page--center">
    <div class="by-body">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.by-page {
  position: relative;
  box-sizing: border-box;
  display: grid;
  place-items: center;
  height: 100%;
  padding: 48px 64px;
  overflow: hidden;
}

/* 居中页专属：太阳渐变 — biennale 的氛围签名 */
.by-page--center {
  background:
    radial-gradient(ellipse 56% 42% at 54% 42%, rgba(241, 238, 46, 0.9), rgba(248, 243, 155, 0.45) 42%, transparent 78%),
    var(--theme-bg);
}

.by-body {
  position: relative;
  z-index: 1;
  text-align: center;
}
</style>
