<script setup lang="ts">
defineProps<{
  cite?: string
}>()
</script>

<template>
  <div class="vl-note">
    <div v-if="cite" class="cite">{{ cite }}</div>
    <div class="content">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.vl-note {
  padding: 20px 0;
  border-top: 1px solid rgba(232, 216, 92, 0.2);
}
.cite {
  font-family: var(--theme-mono);
  font-size: 14px;
  opacity: .6;
  margin-bottom: 8px;
  text-transform: uppercase;
  letter-spacing: 1px;
}
.content {
  font-size: 20px;
  line-height: 1.5;
}
</style>
