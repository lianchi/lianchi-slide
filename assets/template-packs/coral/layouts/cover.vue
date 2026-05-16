<script setup lang="ts">
defineProps<{
  brand?: string
}>()
</script>

<template>
  <main class="cr-page split">
    <header class="coral-top">
      <div v-if="brand" class="coral-brand">{{ brand }}</div>
    </header>
    <section class="coral-bottom">
      <div>
        <slot />
        <div class="coral-rule" />
      </div>

    </section>
  </main>
</template>

<style scoped>
.coral-top {
  position: relative;
  min-height: 0;
  overflow: hidden;
  padding: 32px 72px;
  background: var(--theme-primary);
}

.coral-top::after {
  content: "";
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(135deg, transparent 0 48%, rgba(26, 26, 26, .16) 48% 52%, transparent 52% 100%);
  opacity: .35;
  pointer-events: none;
}

.coral-bottom {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  height: 100%;
  min-height: 0;
  padding: 40px 72px 32px;
  background: var(--theme-bg);
}

.coral-brand {
  position: relative;
  z-index: 1;
  color: var(--theme-fg);
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 4px;
  opacity: .7;
}

.coral-bottom :deep(h1) {
  font-size: 100px;
  line-height: .9;
  letter-spacing: 4px;
  margin-bottom: 0;
}

.coral-rule {
  width: 100%;
  height: 3px;
  margin-top: 18px;
  background: var(--theme-fg);
  opacity: .15;
}
</style>
