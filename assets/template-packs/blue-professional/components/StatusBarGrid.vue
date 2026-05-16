<template>
  <div class="status-bar-grid">
    <slot />
  </div>
</template>

<style scoped>
.status-bar-grid {
  display: grid;
  gap: 14px;
  margin-top: 32px;
}
</style>
