<script setup lang="ts">
defineProps<{
  num?: string | number
  title: string
}>()
</script>

<template>
  <div class="cobalt-note">
    <span v-if="num" class="index">{{ num }}</span>
    <strong>{{ title }}</strong>
    <span><slot /></span>
  </div>
</template>

<style scoped>
.cobalt-note {
  min-height: 190px;
  padding: 22px;
  border-right: 1.5px solid var(--theme-fg);
}
.cobalt-note:last-child {
  border-right: 0;
}
.index {
  display: block;
  margin-bottom: 20px;
  font-family: var(--theme-mono);
  font-size: 12px;
  color: var(--theme-fg);
}
strong {
  display: block;
  margin-bottom: 10px;
  font-family: var(--theme-body);
  font-size: 20px;
  color: var(--theme-fg);
}
span {
  font-size: 15px;
  line-height: 1.52;
  color: var(--theme-fg);
}
</style>
