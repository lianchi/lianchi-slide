<script setup lang="ts">
defineProps<{
  title?: string
  tone?: 'yellow' | 'blue' | 'pink' | 'green' | 'orange'
  rot?: string | number
}>()
</script>

<template>
  <div class="sb-postit" :style="{ 
    '--rot': isNaN(Number(rot)) ? rot : `${rot}deg`,
    background: tone ? `var(--theme-${tone})` : undefined
  }">
    <h3 v-if="title">{{ title }}</h3>
    <div class="content">
      <slot />
    </div>
  </div>
</template>

<style scoped>
h3 {
  font-family: var(--theme-hand);
  font-size: 38px;
  margin-bottom: 8px;
  line-height: 1;
  color: var(--theme-ink);
}
.content {
  font-size: 20px;
  line-height: 1.4;
  color: var(--theme-ink);
}
</style>
