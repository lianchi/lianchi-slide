<template>
  <div class="pf-grid">
    <slot />
  </div>
</template>

<style scoped>
.pf-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 24px;
  margin-top: 48px;
}
</style>
