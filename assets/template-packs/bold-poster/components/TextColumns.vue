<template>
  <div class="text-columns">
    <slot />
  </div>
</template>

<style scoped>
.text-columns {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 46px;
  margin-bottom: 34px;
}

.text-columns :deep(p) {
  margin: 0;
  color: var(--theme-fg);
  font-size: 16px;
  line-height: 1.72;
}

.text-columns :deep(strong) {
  font-family: var(--theme-mono);
}
</style>
