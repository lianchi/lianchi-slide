<template>
  <div class="cobalt-note-grid">
    <slot />
  </div>
</template>

<style scoped>
.cobalt-note-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 0;
  margin-top: 56px;
  border: 1.5px solid var(--theme-fg);
  background: rgba(240, 235, 222, .86);
}
</style>
