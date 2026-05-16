<script setup lang="ts">
withDefaults(defineProps<{
  tag?: string
  note?: string
}>(), {
  tag: '',
  note: '',
})
</script>

<template>
  <main class="poster-page">

    <slot />
    <aside v-if="tag || note" class="poster-tagline">
      <strong>{{ tag }}</strong>
      <span>{{ note }}</span>
    </aside>
  </main>
</template>

<style scoped>
.poster-page {
  position: relative;
  min-height: 100%;
  padding: 52px 7vw;
  background: var(--theme-bg);
  overflow: hidden;
}

/* 巨型标题样式：通过强依赖 markdown 语法来触发特定效果 */
.poster-page :deep(h1) {
  font-size: 130px;
  line-height: .86;
  margin-bottom: 0;
}

/* **加粗** 会变为红色倾斜的大字 */
.poster-page :deep(h1 strong) {
  display: inline-block;
  margin-left: -8px;
  color: var(--theme-primary);
  font-size: 144px;
  transform: rotate(-4deg);
  font-weight: normal;
  font-family: var(--theme-display);
}

/* *斜体* 会变为底部微翘的文字 */
.poster-page :deep(h1 em) {
  display: inline-block;
  transform: rotate(2deg);
  font-style: normal;
}

.poster-tagline {
  position: absolute;
  right: 7vw;
  bottom: 8vh;
  max-width: 310px;
  text-align: right;
}

.poster-tagline strong {
  display: block;
  margin-bottom: 8px;
  color: var(--theme-primary);
  font-family: var(--theme-mono);
  font-size: 12px;
  letter-spacing: .24em;
  text-transform: uppercase;
}

.poster-tagline span {
  color: var(--theme-fg);
  font-style: italic;
  line-height: 1.6;
}
</style>
