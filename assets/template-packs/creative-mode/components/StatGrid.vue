<template>
  <div class="cm-stat-grid">
    <slot />
  </div>
</template>

<style scoped>
.cm-stat-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
  padding-top: 18px;
}
</style>
