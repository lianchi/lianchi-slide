<template>
  <article class="nb-card">
    <slot />
  </article>
</template>

<style scoped>
.nb-card {
  border: var(--theme-border);
  background: var(--theme-surface);
  box-shadow: var(--theme-shadow);
  padding: 24px;
}

.nb-card :deep(h3) {
  margin: 0 0 14px;
  font-family: var(--theme-display);
  font-size: 28px;
  font-weight: 900;
  line-height: 1;
}

.nb-card :deep(p) {
  margin: 0;
  font-family: var(--theme-body);
  font-size: 18px;
  font-weight: 550;
  line-height: 1.45;
}
</style>
