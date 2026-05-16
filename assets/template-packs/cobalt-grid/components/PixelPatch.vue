<template>
  <div class="pixel-patch" aria-hidden="true">
    <i v-for="n in 64" :key="n" :class="{ on: [1,2,3,8,9,12,16,18,19,22,25,31,32,36,37,41,45,46,50,53,56,57,61,62,63,64].includes(n) }" />
  </div>
</template>

<style scoped>
.pixel-patch {
  display: grid;
  grid-template-columns: repeat(8, 12px);
  grid-template-rows: repeat(8, 12px);
  gap: 2px;
  width: max-content;
  padding: 6px;
  background: var(--theme-bg);
  box-shadow: 0 0 0 2px var(--theme-bg);
}
.pixel-patch i {
  display: block;
  background: transparent;
}
.pixel-patch i.on {
  background: var(--theme-fg);
}
</style>
