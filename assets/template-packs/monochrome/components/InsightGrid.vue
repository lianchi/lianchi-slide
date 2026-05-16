<template>
  <div class="lg-card-grid">
    <slot />
  </div>
</template>

<style scoped>
.lg-card-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 20px;
  margin-top: 24px;
}
</style>
