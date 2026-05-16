<template>
  <main class="cap-page">
    <slot />
  </main>
</template>

<style scoped>
.cap-page {
  position: relative;
  z-index: 1;
  height: 100%;
  padding: 54px;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
}
</style>
