<template>
  <div class="blue-page blue-page--cover">
    <div class="blue-accent-line" aria-hidden="true" />
    <section class="blue-body">
      <slot />
    </section>
  </div>
</template>

<style scoped>
.blue-page {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  height: 100%;
  padding: 42px 58px 42px 8vw;
  background: var(--theme-bg);
}

.blue-page--cover::after {
  content: "";
  position: absolute;
  inset: 0 0 0 auto;
  width: 35vw;
  background: var(--theme-surface);
  clip-path: polygon(30% 0, 100% 0, 100% 100%, 0% 100%);
  z-index: -1;
}

.blue-accent-line {
  width: 64px;
  height: 4px;
  margin-bottom: 22px;
  border-radius: 99px;
  background: var(--theme-primary);
}

.blue-body :deep(p) {
  max-width: 560px;
  margin-top: 22px;
  color: var(--theme-muted);
  font-size: 20px;
  line-height: 1.55;
}
</style>
