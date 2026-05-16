<script setup lang="ts">
defineProps<{
  section?: string
  badge?: string
  layers?: string[]
}>()
</script>

<template>
  <main class="cm-page">
    <header class="cm-topbar">
      <span v-if="section">{{ section }}</span>
      <span v-if="badge" class="cm-pill">{{ badge }}</span>
    </header>
    <div class="cm-body stack-body">
      <section class="cm-stack-wrap">
        <div>
          <slot />
        </div>
        <div class="cm-iso">
          <div class="cm-iso-layer" v-for="(layer, i) in layers" :key="i">{{ layer }}</div>
        </div>
      </section>
    </div>

  </main>
</template>

<style scoped>
.cm-stack-wrap {
  display: grid;
  grid-template-columns: .68fr 1fr;
  gap: 24px;
  align-items: center;
  min-height: 0;
  height: 100%;
}

.cm-iso {
  position: relative;
  min-height: 260px;
  display: grid;
  place-items: center;
  background: var(--theme-green);
  border: 3px solid var(--theme-fg);
  height: 100%;
  margin-top: 24px;
}

.cm-iso-layer {
  position: absolute;
  width: 36%;
  min-width: 190px;
  height: 54px;
  padding: 9px;
  border: 3px solid var(--theme-fg);
  box-shadow: 10px 10px 0 var(--theme-fg);
  font-family: var(--theme-mono);
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: var(--theme-fg);
}

.cm-iso-layer:nth-child(1) {
  top: 34px;
  left: 34%;
  background: var(--theme-pink);
}

.cm-iso-layer:nth-child(2) {
  top: 92px;
  left: 23%;
  width: 46%;
  background: var(--theme-yellow);
}

.cm-iso-layer:nth-child(3) {
  top: 150px;
  left: 39%;
  background: var(--theme-orange);
  color: var(--theme-bg);
}

.cm-iso-layer:nth-child(4) {
  top: 208px;
  left: 28%;
  width: 42%;
  background: var(--theme-bg);
}

.cm-iso-layer:nth-child(n+5) {
  top: 266px;
  left: 34%;
  background: var(--theme-secondary);
}
</style>
