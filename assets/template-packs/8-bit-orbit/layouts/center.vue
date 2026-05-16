<template>
  <div class="orbit-page">
    <section class="orbit-body">
      <slot />
    </section>
  </div>
</template>

<style scoped>
.orbit-page {
  position: relative;
  z-index: 1;
  display: grid;
  place-items: center;
  height: 100%;
  padding: 48px 56px;
}

.orbit-body {
  text-align: center;
  max-width: 860px;
}
</style>
