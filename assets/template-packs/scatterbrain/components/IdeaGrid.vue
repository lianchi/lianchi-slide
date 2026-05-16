<template>
  <div class="sb-grid">
    <slot />
  </div>
</template>

<style scoped>
.sb-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 32px;
  margin-top: 48px;
}
</style>
