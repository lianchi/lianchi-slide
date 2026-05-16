<template>
  <div class="orbit-page orbit-page--cover">
    <div class="orbit-stars" aria-hidden="true">
      <div class="star s1" /><div class="star s2" /><div class="star s3" />
      <div class="star s4" /><div class="star s5" /><div class="star s6" />
      <div class="star s7" /><div class="star s8" />
    </div>
    <div class="orbit-glow" aria-hidden="true" />
    <section class="orbit-body">
      <slot />
    </section>
    <footer class="orbit-status">
      <span>PRESS START</span>
      <span>CRT MODE / ON</span>
    </footer>
  </div>
</template>

<style scoped>
.orbit-page {
  position: relative;
  z-index: 1;
  display: grid;
  grid-template-rows: 1fr auto;
  height: 100%;
  padding: 48px 56px;
}

.orbit-body {
  align-self: center;
}

/* 霓虹光晕 */
.orbit-glow {
  position: absolute;
  inset: 0;
  pointer-events: none;
  background:
    radial-gradient(circle at 78% 18%, rgba(240, 166, 202, 0.22), transparent 28%),
    radial-gradient(circle at 22% 75%, rgba(94, 220, 244, 0.12), transparent 22%);
}

/* 星场装饰 */
.orbit-stars {
  position: absolute;
  inset: 0;
  pointer-events: none;
}

.star {
  position: absolute;
  width: 2px;
  height: 2px;
  border-radius: 50%;
  animation: twinkle 3s ease-in-out infinite alternate;
}

.s1 { top: 12%; left: 8%;  background: var(--theme-accent);    box-shadow: 0 0 6px var(--theme-accent); }
.s2 { top: 28%; left: 42%; background: var(--theme-secondary); box-shadow: 0 0 4px var(--theme-secondary); animation-delay: 0.5s; }
.s3 { top: 15%; left: 72%; background: var(--theme-primary);   box-shadow: 0 0 6px var(--theme-primary); animation-delay: 1s; }
.s4 { top: 55%; left: 86%; background: var(--theme-fg);        box-shadow: 0 0 3px var(--theme-fg); animation-delay: 1.5s; }
.s5 { top: 82%; left: 56%; background: var(--theme-secondary); box-shadow: 0 0 5px var(--theme-secondary); animation-delay: 0.8s; }
.s6 { top: 68%; left: 15%; background: var(--theme-accent);    box-shadow: 0 0 4px var(--theme-accent); animation-delay: 2s; }
.s7 { top: 40%; left: 92%; background: var(--theme-primary);   box-shadow: 0 0 3px var(--theme-primary); animation-delay: 0.3s; }
.s8 { top: 90%; left: 35%; background: var(--theme-fg);        box-shadow: 0 0 4px var(--theme-fg); animation-delay: 1.2s; }

@keyframes twinkle {
  0%   { opacity: 0.3; transform: scale(1); }
  100% { opacity: 1;   transform: scale(1.5); }
}
</style>
