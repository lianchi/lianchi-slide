<script setup lang="ts">
defineProps<{ label: string }>()
</script>

<template>
  <div class="cm-switch-poster">
    <div class="cm-switch" :data-label="label"></div>
  </div>
</template>

<style scoped>
.cm-switch-poster {
  position: absolute;
  top: 110px;
  right: 0px;
  bottom: 104px;
  width: min(36%, 420px);
  min-width: 300px;
  display: grid;
  place-items: center;
  background: var(--theme-green);
  border: 4px solid var(--theme-fg);
}

.cm-switch {
  position: relative;
  width: min(300px, 58%);
  aspect-ratio: 1;
  background: var(--theme-pink);
  border: 4px solid var(--theme-fg);
  box-shadow: 22px 22px 0 var(--theme-orange), 22px 22px 0 4px var(--theme-fg);
}

.cm-switch::before {
  content: "";
  position: absolute;
  top: 17%;
  left: 16%;
  width: 64%;
  height: 45%;
  background: var(--theme-pink-light);
  border: 4px solid var(--theme-fg);
  transform: skewY(-8deg);
}

.cm-switch::after {
  content: attr(data-label);
  position: absolute;
  left: 0;
  right: 0;
  bottom: 13%;
  text-align: center;
  font-family: var(--theme-display);
  font-size: 28px;
  text-transform: uppercase;
}
</style>
