<template>
  <div class="pap-scrap-grid">
    <slot />
  </div>
</template>

<style scoped>
.pap-scrap-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
  margin-top: 32px;
}
</style>
