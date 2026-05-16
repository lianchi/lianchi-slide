<script setup lang="ts">
defineProps<{
  num: string | number
  title: string
  tone?: 'green' | 'pink' | 'orange' | 'yellow'
}>()
</script>

<template>
  <div class="cm-step" :class="tone">
    <div class="cm-step-number">{{ num }}</div>
    <div class="cm-step-title">{{ title }}</div>
    <div class="cm-step-detail"><slot /></div>
  </div>
</template>

<style scoped>
.cm-step {
  position: relative;
  min-height: 190px;
  display: flex;
  flex-direction: column;
  padding: 18px;
  border: 4px solid var(--theme-fg);
  z-index: 1;
}
.cm-step:not(:last-child)::after {
  content: "";
  position: absolute;
  top: 50%;
  right: -24px;
  z-index: 2;
  width: 0;
  height: 0;
  border-top: 18px solid transparent;
  border-bottom: 18px solid transparent;
  border-left: 24px solid var(--theme-fg);
  transform: translateY(-50%);
}
.green { background: var(--theme-green); color: var(--theme-bg); }
.pink { background: var(--theme-pink); }
.orange { background: var(--theme-orange); color: var(--theme-bg); }
.yellow { background: var(--theme-yellow); }

.cm-step-number {
  font-family: var(--theme-display);
  font-size: 64px;
  line-height: .8;
}
.cm-step-title {
  margin-top: 10px;
  font-family: var(--theme-display);
  font-size: 20px;
  line-height: .92;
  text-transform: uppercase;
}
.cm-step-detail {
  margin-top: 10px;
  font-size: 13px;
  line-height: 1.25;
}
</style>
