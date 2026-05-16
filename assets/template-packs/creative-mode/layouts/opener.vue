<script setup lang="ts">
defineProps<{
  section?: string
  badge?: string
  kicker?: string
  marker?: string
}>()
</script>

<template>
  <main class="cm-page">
    <header class="cm-topbar">
      <span v-if="section">{{ section }}</span>
      <span v-if="badge" class="cm-pill">{{ badge }}</span>
    </header>
    <div class="cm-body opener-body">
      <section class="cm-section-grid">
        <div>
          <div v-if="kicker" class="cm-kicker">{{ kicker }}</div>
          <slot name="title" />
          <div v-if="marker" class="cm-marker">{{ marker }}</div>
        </div>
        <div class="cm-copy-col">
          <slot />
        </div>
        <div class="cm-icon-block" aria-hidden="true" />
      </section>
    </div>

  </main>
</template>

<style scoped>
.cm-section-grid {
  display: grid;
  grid-template-columns: minmax(300px, .86fr) minmax(260px, 1fr) 180px;
  gap: 22px;
  align-items: start;
  min-height: 0;
  padding-top: 28px;
}

.cm-kicker {
  display: inline-block;
  margin-bottom: 28px;
  padding: 8px 14px;
  background: var(--theme-fg);
  color: var(--theme-bg);
  font-family: var(--theme-mono);
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 2px;
  text-transform: uppercase;
}

.cm-marker {
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 210px;
  min-height: 56px;
  margin-top: 20px;
  background: var(--theme-pink);
  border: 4px solid var(--theme-fg);
  font-family: var(--theme-display);
  font-size: 23px;
  text-transform: uppercase;
  color: var(--theme-fg);
}

.cm-marker::after {
  content: "";
  position: absolute;
  inset: 12px -16px -16px 12px;
  z-index: -1;
  background: var(--theme-orange);
  border: 4px solid var(--theme-fg);
}

.cm-icon-block {
  position: relative;
  width: 150px;
  aspect-ratio: 1;
  background: var(--theme-green);
  border: 4px solid var(--theme-fg);
}

.cm-icon-block::after {
  content: "";
  position: absolute;
  inset: 34px;
  border-radius: 999px;
  background: var(--theme-yellow);
  border: 4px solid var(--theme-fg);
}

.opener-body :deep(h1) {
  font-size: 54px;
  line-height: .84;
}
</style>
