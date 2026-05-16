<template>
  <div class="blue-page">
    <section class="blue-body">
      <slot />
    </section>
  </div>
</template>

<style scoped>
.blue-page {
  position: relative;
  z-index: 1;
  display: grid;
  place-items: center;
  height: 100%;
  padding: 42px 58px;
  background: var(--theme-bg);
}

.blue-body {
  text-align: center;
}

.blue-body :deep(p) {
  margin-left: auto;
  margin-right: auto;
}

.blue-body :deep(blockquote) {
  max-width: 820px;
  margin: 0 auto;
  border: none;
  padding: 0;
  color: var(--theme-fg);
  font-family: var(--theme-display);
  font-size: 54px;
  font-weight: 600;
  line-height: 1.12;
  font-style: normal;
}

.blue-body :deep(blockquote p) {
  font-size: inherit;
  line-height: inherit;
}
</style>
