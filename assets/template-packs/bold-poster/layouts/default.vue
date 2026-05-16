<template>
  <main class="poster-page">
    <slot />
  </main>
</template>

<style scoped>
.poster-page {
  position: relative;
  min-height: 100%;
  padding: 62px 7vw;
  background: var(--theme-bg);
  overflow: hidden;
}
</style>
