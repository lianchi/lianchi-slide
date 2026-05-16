<script setup lang="ts">
defineProps<{
  label?: string
}>()
</script>

<template>
  <main class="rg-page">
    <div class="rg-body">
      <div v-if="label" class="rg-label-container">
        <div class="rg-label">{{ label }}</div>
      </div>
      <slot />
    </div>

  </main>
</template>

<style scoped>
.rg-body {
  padding: 64px 72px;
  height: 100%;
  display: flex;
  flex-direction: column;
}
</style>
