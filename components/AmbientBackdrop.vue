<script setup lang="ts">
withDefaults(defineProps<{
  variant?: 'cover' | 'bridge'
}>(), {
  variant: 'cover',
})
</script>

<template>
  <div class="ambient" :class="`ambient--${variant}`" aria-hidden="true">
    <div class="ambient__wash" />
    <div class="ambient__mesh" />
    <div class="ambient__rings">
      <span class="ambient__ring ambient__ring--outer" />
      <span class="ambient__ring ambient__ring--mid" />
      <span class="ambient__ring ambient__ring--inner" />
    </div>
    <div class="ambient__floor" />
    <div class="ambient__beam" />
    <div class="ambient__noise" />
    <div class="ambient__vignette" />
  </div>
</template>

<style scoped>
.ambient {
  position: absolute;
  inset: 0;
  overflow: hidden;
  pointer-events: none;
  background: #050807;
}

.ambient__wash {
  position: absolute;
  inset: -22%;
  background:
    radial-gradient(ellipse 31% 46% at 78% 39%, rgba(150, 255, 76, 0.19), transparent 72%),
    radial-gradient(ellipse 27% 39% at 11% 92%, rgba(55, 203, 233, 0.1), transparent 74%),
    radial-gradient(ellipse 34% 26% at 58% 106%, rgba(203, 255, 61, 0.07), transparent 76%);
  filter: blur(10px);
  animation: washDrift 16s ease-in-out infinite alternate;
}

.ambient--bridge .ambient__wash {
  background:
    radial-gradient(ellipse 31% 42% at 85% 10%, rgba(89, 229, 255, 0.11), transparent 73%),
    radial-gradient(ellipse 36% 40% at 86% 86%, rgba(203, 255, 61, 0.14), transparent 76%),
    radial-gradient(ellipse 24% 28% at 7% 80%, rgba(255, 139, 104, 0.055), transparent 78%);
}

.ambient__mesh {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(203, 255, 61, 0.065) 1px, transparent 1px),
    linear-gradient(90deg, rgba(203, 255, 61, 0.065) 1px, transparent 1px);
  background-size: 64px 64px;
  mask-image: radial-gradient(ellipse 95% 76% at 58% 38%, #000 0%, transparent 79%);
  animation: meshShift 30s linear infinite;
}

.ambient__rings {
  position: absolute;
  right: -126px;
  top: -20px;
  width: 720px;
  height: 720px;
  opacity: 0.8;
  transition: opacity 0.6s ease;
}

.ambient--bridge .ambient__rings {
  right: -310px;
  top: -250px;
  opacity: 0.43;
  transform: scale(1.24);
}

.ambient__ring {
  position: absolute;
  border-radius: 50%;
}

.ambient__ring--outer {
  inset: 0;
  border: 1px solid rgba(203, 255, 61, 0.1);
}

.ambient__ring--outer::before {
  content: '';
  position: absolute;
  inset: -1px;
  border-radius: 50%;
  border: 2px solid transparent;
  border-top-color: rgba(203, 255, 61, 0.68);
  border-right-color: rgba(203, 255, 61, 0.16);
  filter: drop-shadow(0 0 8px rgba(203, 255, 61, 0.42));
  animation: spin 24s linear infinite;
}

.ambient__ring--mid {
  inset: 78px;
  border: 1px dashed rgba(89, 229, 255, 0.2);
  animation: spin 72s linear infinite reverse;
}

.ambient__ring--inner {
  inset: 176px;
  border: 1px solid rgba(255, 255, 255, 0.055);
}

.ambient__ring--inner::before {
  content: '';
  position: absolute;
  top: 34%;
  right: -3px;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--cyan);
  box-shadow: 0 0 12px rgba(89, 229, 255, 0.8);
}

.ambient__floor {
  position: absolute;
  left: -22%;
  right: -22%;
  bottom: -112px;
  height: 380px;
  transform-origin: 50% 100%;
  transform: perspective(540px) rotateX(63deg);
  background-image:
    linear-gradient(rgba(203, 255, 61, 0.17) 1px, transparent 1px),
    linear-gradient(90deg, rgba(203, 255, 61, 0.17) 1px, transparent 1px);
  background-size: 56px 56px;
  opacity: 0.27;
  mask-image: linear-gradient(to top, rgba(0, 0, 0, 0.9) 8%, transparent 89%);
  animation: floorMove 7s linear infinite;
}

.ambient__beam {
  position: absolute;
  top: -10px;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent 4%, rgba(203, 255, 61, 0.62), transparent 83%);
  opacity: 0;
  animation: ambientScan 11s linear 2.5s infinite;
}

.ambient__noise {
  position: absolute;
  inset: 0;
  background-image: url('/noise.svg');
  background-size: 180px 180px;
  opacity: 0.12;
  mix-blend-mode: overlay;
}

.ambient__vignette {
  position: absolute;
  inset: 0;
  background:
    linear-gradient(180deg, rgba(5, 8, 7, 0.4), transparent 20%, transparent 78%, rgba(5, 8, 7, 0.55)),
    radial-gradient(ellipse at 50% 48%, transparent 43%, rgba(2, 5, 4, 0.52) 100%);
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

@keyframes washDrift {
  from { transform: translate3d(-1.2%, -0.6%, 0) scale(1); }
  to { transform: translate3d(1%, 1%, 0) scale(1.035); }
}

@keyframes meshShift {
  to { background-position: 64px 64px, 64px 64px; }
}

@keyframes floorMove {
  to { background-position: 0 56px, 0 56px; }
}

@keyframes ambientScan {
  0% { transform: translateY(0); opacity: 0; }
  7% { opacity: 0.65; }
  73% { opacity: 0.35; }
  88%, 100% { transform: translateY(760px); opacity: 0; }
}

@media (prefers-reduced-motion: reduce) {
  .ambient *,
  .ambient *::before {
    animation: none !important;
  }
}
</style>
