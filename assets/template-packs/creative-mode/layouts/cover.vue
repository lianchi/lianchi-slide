<script setup lang="ts">
defineProps<{
  section?: string
  badge?: string
  tagline?: string
}>()
</script>

<template>
  <main class="cm-page">
    <header class="cm-topbar">
      <span v-if="section">{{ section }}</span>
      <span v-if="badge" class="cm-pill">{{ badge }}</span>
    </header>
    <div class="cm-body cover-body">
      <div v-if="tagline" class="cm-tagline">{{ tagline }}</div>
      <slot />
    </div>

  </main>
</template>

<style scoped>
.cover-body :deep(h1) {
  position: absolute;
  left: 0px;
  top: 50%;
  max-width: 46%;
  transform: translateY(-50%);
  font-size: 88px;
  line-height: .86;
  margin: 0;
}

.cover-body :deep(h1 + p) {
  position: absolute;
  left: 0px;
  bottom: 70px;
  max-width: 470px;
  margin: 0;
}

.cm-tagline {
  position: absolute;
  left: 0px;
  top: 60px;
  font-family: var(--theme-mono);
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 3px;
  text-transform: uppercase;
}

.cm-tagline::before {
  content: "";
  display: inline-block;
  width: 46px;
  height: 3px;
  margin-right: 14px;
  background: currentColor;
  vertical-align: middle;
}
</style>
