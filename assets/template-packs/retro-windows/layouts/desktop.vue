<script setup lang="ts">
defineProps<{
  winTitle?: string
}>()
</script>

<template>
  <main class="rw-page">
    <div class="rw-window rw-outset">
      <div class="rw-titlebar">
        <div class="title">{{ winTitle || 'window.exe' }}</div>
        <div class="controls">
          <div class="btn">?</div>
          <div class="btn">x</div>
        </div>
      </div>
      <div class="rw-content">
        <slot />
      </div>
    </div>
  </main>
</template>

<style scoped>
.rw-window {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
}
.rw-titlebar {
  background: linear-gradient(90deg, var(--theme-blue), var(--theme-blue-light));
  color: #fff;
  padding: 4px 6px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-family: sans-serif;
  font-size: 14px;
  font-weight: bold;
}
.controls {
  display: flex;
  gap: 2px;
}
.btn {
  width: 18px;
  height: 16px;
  background: var(--theme-surface);
  border: 1px solid #fff;
  border-right-color: #000;
  border-bottom-color: #000;
  color: #000;
  display: grid;
  place-items: center;
  font-size: 10px;
}
.rw-content {
  flex: 1;
  padding: 64px 100px;
  overflow: hidden;
}
</style>
