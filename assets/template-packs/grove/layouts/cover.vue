<script setup lang="ts">
defineProps<{
  meta?: string
  tone?: 'forest' | 'paper'
  kicker?: string
  rail?: string
}>()
</script>

<template>
  <main class="gr-page" :class="tone">
    <header v-if="meta" class="gr-topbar">
      <span>{{ meta }}</span>
    </header>
    <div class="gr-body cover-body">
      <div v-if="kicker" class="gr-kicker">{{ kicker }}</div>
      <slot />
      <SideRail v-if="rail" :text="rail" />
    </div>

  </main>
</template>

<style scoped>
.cover-body {
  padding-top: 100px;
}
</style>
