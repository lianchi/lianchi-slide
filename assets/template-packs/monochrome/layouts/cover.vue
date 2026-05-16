<script setup lang="ts">
defineProps<{
  meta?: string
  tone?: 'paper' | 'cream'
}>()
</script>

<template>
  <main class="mc-page" :class="tone">
    <header v-if="meta" class="mc-topbar">
      <span>{{ meta }}</span>
    </header>
    <div class="mc-body">
      <div class="mc-content">
        <slot />
      </div>
    </div>

  </main>
</template>

<style scoped>
.mc-content {
  max-width: 840px;
  display: flex;
  flex-direction: column;
}
</style>
