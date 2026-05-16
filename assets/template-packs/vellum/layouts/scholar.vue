<template>
  <main class="vl-page">
    <div class="vl-body scholar-body">
      <slot />
    </div>

  </main>
</template>

<style scoped>
.scholar-body {
  justify-content: center;
}

.scholar-body :deep(h1) {
  max-width: 900px;
  margin-bottom: 24px;
}
</style>
