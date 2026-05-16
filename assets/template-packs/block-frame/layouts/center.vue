<script setup lang="ts">
withDefaults(defineProps<{
  bg?: 'plain' | 'dots' | 'cream' | 'blue'
}>(), {
  bg: 'plain',
})
</script>

<template>
  <main class="bf-page" :class="[`bg-${bg}`]">
    <section class="bf-frame">
      <div class="bf-content">
        <slot />
      </div>
    </section>
  </main>
</template>

<style scoped>
.bf-page {
  position: relative;
  z-index: 1;
  box-sizing: border-box;
  height: 100%;
  padding: 46px;
  background: var(--theme-bg);
}

.bg-dots {
  background-image: radial-gradient(circle, var(--theme-fg) 1.2px, transparent 1.2px);
  background-size: 24px 24px;
}

.bg-cream { background-color: var(--theme-cream); }
.bg-blue { background-color: var(--theme-secondary); }

.bf-frame {
  position: relative;
  box-sizing: border-box;
  height: 100%;
  border: var(--theme-border);
  background: var(--theme-bg);
  box-shadow: var(--theme-shadow);
  padding: 52px;
  display: grid;
  place-items: center;
}

.bf-frame::before,
.bf-frame::after {
  content: "";
  position: absolute;
  border: var(--theme-border);
  background: var(--theme-primary);
  width: 92px;
  height: 92px;
  z-index: 0;
}

.bf-frame::before {
  right: 32px;
  top: 32px;
  transform: rotate(8deg);
}

.bf-frame::after {
  left: 42px;
  bottom: 38px;
  width: 70px;
  height: 70px;
  background: var(--theme-green);
  transform: rotate(-8deg);
}

.bf-content {
  position: relative;
  z-index: 1;
  text-align: center;
}

.bf-content :deep(p) {
  margin-left: auto;
  margin-right: auto;
}
</style>
