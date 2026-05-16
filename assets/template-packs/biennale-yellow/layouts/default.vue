<template>
  <div class="by-page">
    <slot />
  </div>
</template>

<style scoped>
.by-page {
  position: relative;
  box-sizing: border-box;
  height: 100%;
  padding: 48px 64px;
  overflow: hidden;
}

/* 让 default 页的正文段落宽度合理 */
.by-page :deep(p) {
  max-width: 620px;
}
</style>
