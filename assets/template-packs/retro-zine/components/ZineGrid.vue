<template>
  <div class="rz-grid">
    <slot />
  </div>
</template>

<style scoped>
.rz-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 24px;
  margin-top: 32px;
}
</style>
