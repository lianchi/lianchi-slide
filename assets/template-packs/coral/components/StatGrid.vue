<template>
  <div class="coral-stats">
    <slot />
  </div>
</template>

<style scoped>
.coral-stats {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 18px;
  margin-top: 34px;
}
</style>
