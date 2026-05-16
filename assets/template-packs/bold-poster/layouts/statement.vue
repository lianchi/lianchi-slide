<template>
  <main class="statement-page">
    <section class="statement-inner">
      <slot />
    </section>
  </main>
</template>

<style scoped>
.statement-page {
  position: relative;
  min-height: 100%;
  display: grid;
  place-items: center;
  padding: 70px;
  background: var(--theme-primary);
  color: var(--theme-bg);
  text-align: center;
  overflow: hidden;
}

/* 重载内部文字颜色 */
.statement-inner {
  color: var(--theme-bg);
}

.statement-inner :deep(h1),
.statement-inner :deep(h2),
.statement-inner :deep(h3) {
  color: var(--theme-bg);
}

/* statement 主标语 */
.statement-inner :deep(h1) {
  max-width: 980px;
  margin: 0;
  font-size: 82px;
  line-height: 1.12;
  text-shadow: 3px 3px 0 rgba(28, 20, 16, .25), 6px 6px 0 rgba(28, 20, 16, .18);
}

/* statement 引用来源/补充说明 */
.statement-inner :deep(p) {
  margin-top: 28px;
  color: var(--theme-bg);
  font-style: italic;
  opacity: .84;
}
</style>
