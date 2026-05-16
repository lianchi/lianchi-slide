<script setup lang="ts">
defineProps<{
  num?: string | number
  title?: string
  tone?: 'sienna' | 'magenta' | 'orange' | 'teal'
}>()
</script>

<template>
  <div class="st-tablet" :class="tone ? `tone-${tone}` : ''">
    <div v-if="num" class="st-num">{{ num }}</div>
    <div class="footer">
      <h3 v-if="title">{{ title }}</h3>
      <div class="content">
        <slot />
      </div>
    </div>
  </div>
</template>

<style scoped>
.st-tablet {
  min-height: 280px;
  display: flex;
  flex-direction: column;
  padding: 24px;
  border-radius: 24px;
  background: var(--theme-paper);
  border: 2px solid var(--theme-ink);
  color: var(--theme-ink) !important;
}

.tone-sienna {
  border-color: var(--theme-sienna);
  --accent: var(--theme-sienna);
}

.tone-magenta {
  border-color: var(--theme-magenta);
  --accent: var(--theme-magenta);
}

.tone-orange {
  border-color: var(--theme-orange);
  --accent: var(--theme-orange);
}

.tone-teal {
  border-color: var(--theme-teal);
  --accent: var(--theme-teal);
}

.st-num {
  font-family: var(--theme-display);
  font-size: 100px;
  line-height: .85;
  color: var(--accent, var(--theme-ink));
}

.footer {
  margin-top: auto;
}

h3 {
  font-size: 28px !important;
  margin-bottom: 8px;
  color: var(--accent, var(--theme-ink)) !important;
}

.content {
  font-size: 18px;
  line-height: 1.4;
}
</style>
