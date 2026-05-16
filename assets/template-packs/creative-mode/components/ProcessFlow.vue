<template>
  <div class="cm-flow">
    <slot />
  </div>
</template>

<style scoped>
.cm-flow {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 16px;
  padding-top: 42px;
}
.cm-flow::before {
  content: "";
  position: absolute;
  left: 72px;
  right: 72px;
  top: 156px;
  border-top: 3px dashed var(--theme-fg);
  z-index: 0;
}
</style>
