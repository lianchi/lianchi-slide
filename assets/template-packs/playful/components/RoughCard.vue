<script setup lang="ts">
defineProps<{
  title: string
}>()
</script>

<template>
  <div class="pf-rough">
    <h3>{{ title }}</h3>
    <div class="pf-card-content">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.pf-card-content {
  margin-top: 16px;
  font-size: 18px;
  line-height: 1.45;
}
</style>
