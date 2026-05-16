<template>
  <div class="dd-timeline">
    <slot />
  </div>
</template>

<style scoped>
.dd-timeline {
  position: relative;
  z-index: 2;
  display: grid;
  gap: 14px;
  width: min(720px, 84vw);
}
</style>
