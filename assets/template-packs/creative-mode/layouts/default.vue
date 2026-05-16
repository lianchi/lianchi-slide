<script setup lang="ts">
defineProps<{
  section?: string
  badge?: string
}>()
</script>

<template>
  <main class="cm-page">
    <header class="cm-topbar">
      <span v-if="section">{{ section }}</span>
      <span v-if="badge" class="cm-pill">{{ badge }}</span>
    </header>
    <div class="cm-body">
      <slot />
    </div>

  </main>
</template>
