<script setup lang="ts">
withDefaults(defineProps<{
  badge?: string
  badgeColor?: string
  subtitle?: string
  pill1?: string
  pill2?: string
  pill3?: string
  pill4?: string
}>(), {
  badgeColor: 'yellow',
  pill1: 'Concept',
  pill2: 'Strategy',
  pill3: 'Vision',
  pill4: 'Future'
})
</script>

<template>
  <main class="cap-page cover-page">
    <div class="floating-pills">
      <span v-if="pill1" class="cap-pill pill-1">{{ pill1 }}</span>
      <span v-if="pill2" class="cap-pill pill-2">{{ pill2 }}</span>
      <span v-if="pill3" class="cap-pill pill-3">{{ pill3 }}</span>
      <span v-if="pill4" class="cap-pill pill-4">{{ pill4 }}</span>
    </div>
    
    <div class="capsule-cover">
      <PillBadge v-if="badge" :color="badgeColor">{{ badge }}</PillBadge>
      <slot />
      <span v-if="subtitle" class="capsule-subtitle">{{ subtitle }}</span>
    </div>
  </main>
</template>

<style scoped>
.cap-page {
  position: relative;
  z-index: 1;
  height: 100%;
  padding: 54px;
  box-sizing: border-box;
}

.cover-page {
  display: grid;
  place-items: center;
  text-align: center;
}

.capsule-cover {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.capsule-cover :deep(h1) {
  max-width: 900px;
  font-size: 94px;
  font-weight: 850;
  line-height: .9;
  margin-top: 24px;
  margin-bottom: 0;
}

.capsule-subtitle {
  display: block;
  margin-top: 24px;
  font-family: var(--theme-body);
  font-size: 15px;
  font-weight: 500;
  letter-spacing: .16em;
  text-transform: uppercase;
}

.floating-pills {
  position: absolute;
  inset: 0;
  pointer-events: none;
}

.cap-pill {
  position: absolute;
  font-size: 12px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border: 2px solid var(--theme-border);
  border-radius: 9999px;
  padding: 14px 30px;
  font-weight: 650;
  letter-spacing: .08em;
  text-transform: uppercase;
  color: var(--theme-fg);
}

.pill-1 { top: 12%; left: 8%; transform: rotate(-12deg); background: var(--theme-coral); }
.pill-2 { top: 16%; right: 12%; transform: rotate(8deg); background: var(--theme-lavender); }
.pill-3 { bottom: 14%; left: 14%; transform: rotate(7deg); background: var(--theme-sky); }
.pill-4 { bottom: 12%; right: 16%; transform: rotate(-8deg); background: var(--theme-lime); }
</style>
