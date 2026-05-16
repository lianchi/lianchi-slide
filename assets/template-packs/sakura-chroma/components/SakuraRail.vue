<template>
  <div class="sc-rail">
    <div class="bar red"></div>
    <div class="bar pink"></div>
    <div class="bar orange"></div>
    <div class="bar green"></div>
    <div class="bar blue"></div>
  </div>
</template>

<style scoped>
.sc-rail {
  position: absolute;
  left: -20px;
  bottom: 80px;
  width: 60%;
  transform: rotate(-10deg);
  display: flex;
  flex-direction: column;
  gap: 4px;
  z-index: 0;
}
.bar {
  height: 12px;
  width: 100%;
}
.red { background: var(--theme-red); }
.pink { background: var(--theme-pink); }
.orange { background: var(--theme-orange); }
.green { background: var(--theme-green); }
.blue { background: var(--theme-blue); }
</style>
