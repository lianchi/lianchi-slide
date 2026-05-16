<template>
  <main class="poster-page">
    <section class="poster-inner">
      <slot />
    </section>
  </main>
</template>

<style scoped>
.poster-page {
  position: relative;
  min-height: 100%;
  display: grid;
  place-items: center;
  padding: 62px 7vw;
  background: var(--theme-bg);
  overflow: hidden;
}

.poster-inner {
  width: min(1100px, 100%);
}

.poster-inner :deep(h1) {
  font-size: 64px;
}
</style>
