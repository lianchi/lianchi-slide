<script setup lang="ts">
defineProps<{
  winTitle?: string
}>()
</script>

<template>
  <main class="rw-page center">
    <div class="rw-dialog rw-outset">
      <div class="rw-titlebar">
        <div class="title">{{ winTitle || 'Message' }}</div>
        <div class="btn">x</div>
      </div>
      <div class="rw-dialog-body">
        <slot />
      </div>
    </div>
  </main>
</template>

<style scoped>
.center {
  display: grid;
  place-items: center;
}
.rw-dialog {
  min-width: 500px;
  max-width: 800px;
}
.rw-titlebar {
  background: var(--theme-gray);
  color: #fff;
  padding: 3px 6px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-family: sans-serif;
  font-size: 12px;
}
.btn {
  width: 16px;
  height: 14px;
  background: var(--theme-surface);
  border: 1px solid #fff;
  border-right-color: #000;
  border-bottom-color: #000;
  color: #000;
  display: grid;
  place-items: center;
  font-size: 9px;
}
.rw-dialog-body {
  padding: 40px;
  text-align: center;
}
</style>
