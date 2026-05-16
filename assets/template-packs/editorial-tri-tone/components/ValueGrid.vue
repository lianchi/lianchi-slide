<template>
  <div class="ett-value-grid">
    <slot />
  </div>
</template>

<style scoped>
.ett-value-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 12px;
}
</style>
