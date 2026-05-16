<template>
  <div class="lt-card-grid">
    <slot />
  </div>
</template>

<style scoped>
.lt-card-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 20px;
  margin-top: 34px;
}
</style>
