<script setup lang="ts">
defineProps<{
  tone?: string
  cardTitle?: string
}>()
</script>

<template>
  <main class="dy-page" :class="tone">
    <slot name="decor" />
    <section class="dy-card-container">
      <div v-if="cardTitle" class="dy-card-head">{{ cardTitle }}</div>
      <div class="dy-card-body">
        <slot />
      </div>
    </section>
  </main>
</template>

<style scoped>
.dy-card-head {
  padding: 14px 26px;
  border-bottom: var(--theme-border);
  border-radius: 21px 21px 0 0;
  background: var(--theme-mint);
  text-align: center;
  font-family: var(--theme-display);
  font-size: 24px;
}
.dy-card-body {
  padding: 26px 34px;
}
</style>
