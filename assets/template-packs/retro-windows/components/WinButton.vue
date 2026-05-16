<template>
  <button class="rw-btn rw-outset">
    <slot />
  </button>
</template>

<style scoped>
.rw-btn {
  padding: 6px 20px;
  font-family: "VT323", monospace;
  font-size: 22px;
  cursor: pointer;
  color: #000;
}
.rw-btn:active {
  border: 2px solid var(--theme-ink);
  border-right-color: #fff;
  border-bottom-color: #fff;
  padding: 7px 19px 5px 21px;
}
</style>
