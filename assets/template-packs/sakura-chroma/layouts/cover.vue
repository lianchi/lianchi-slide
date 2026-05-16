<script setup lang="ts">
import SakuraRail from '../components/SakuraRail.vue'
import SakuraPetals from '../components/SakuraPetals.vue'
defineProps<{
  label?: string
}>()
</script>

<template>
  <main class="sc-page cover-page">
    <SakuraRail />
    <SakuraPetals />
    <div class="sc-body cover-body">
      <div v-if="label" class="sc-micro">{{ label }}</div>
      <slot />
    </div>
  </main>
</template>

<style scoped>
.cover-body {
  justify-content: flex-end;
  padding-bottom: 40px;
}
.cover-body :deep(h1) {
  max-width: 650px;
  margin: 0;
}
</style>
