<script setup lang="ts">
withDefaults(defineProps<{
  section?: string
  label?: string
}>(), {
  section: '',
  label: '8-BIT ORBIT',
})
</script>

<template>
  <div class="orbit-page">
    <header v-if="label || section" class="orbit-chrome">
      <span>{{ label }}</span>
      <span v-if="section">SECTOR {{ section }}</span>
    </header>
    <section class="orbit-body">
      <slot />
    </section>
  </div>
</template>

<style scoped>
.orbit-page {
  position: relative;
  z-index: 1;
  display: grid;
  grid-template-rows: auto 1fr auto;
  height: 100%;
  padding: 34px 48px;
}

.orbit-body {
  align-self: center;
  padding-top: 8px;
}
</style>
