<script setup lang="ts">
defineProps<{
  label?: string
  labelRight?: string
}>()
</script>

<template>
  <main class="lt-page">
    <div class="lt-body">
      <div class="lt-cover-grid">
        <section>
          <div v-if="label" class="lt-label">{{ label }}</div>
          <slot />
          <slot name="pills" />
        </section>
        <section>
          <div v-if="labelRight" class="lt-label">{{ labelRight }}</div>
          <slot name="right" />
        </section>
      </div>
    </div>

  </main>
</template>
