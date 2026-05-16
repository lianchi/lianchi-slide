<template>
  <div class="sc-petals">
    <div class="sc-petal red"></div>
    <div class="sc-petal pink"></div>
    <div class="sc-petal orange"></div>
    <div class="sc-petal green"></div>
    <div class="sc-petal blue"></div>
  </div>
</template>

<style scoped>
.sc-petals {
  position: absolute;
  right: 72px;
  top: 72px;
  width: 220px;
  height: 220px;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}
.sc-petal {
  width: 100px;
  height: 100px;
  border-radius: 50%;
}
.red { background: var(--theme-red); }
.pink { background: var(--theme-pink); }
.orange { background: var(--theme-orange); }
.green { background: var(--theme-green); }
.blue { background: var(--theme-blue); }
</style>
