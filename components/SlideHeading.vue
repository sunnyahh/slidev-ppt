<script setup lang="ts">
withDefaults(defineProps<{
  index: string
  eyebrow: string
  latin?: string
  size?: 'sm' | 'md' | 'lg'
}>(), {
  size: 'md',
})
</script>

<template>
  <header class="slide-heading" :class="`slide-heading--${size}`">
    <div class="slide-heading__kicker">
      <span class="slide-heading__index">{{ index }}</span>
      <span class="slide-heading__eyebrow">{{ eyebrow }}</span>
      <span v-if="latin" class="slide-heading__latin">{{ latin }}</span>
      <span class="slide-heading__rule" aria-hidden="true" />
    </div>
    <h1 class="slide-heading__title">
      <slot />
    </h1>
    <p v-if="$slots.lede" class="slide-heading__lede">
      <slot name="lede" />
    </p>
  </header>
</template>

<style scoped>
.slide-heading {
  position: absolute;
  z-index: 12;
  top: 98px;
  left: 64px;
  width: 1152px;
}

.slide-heading__kicker {
  display: flex;
  align-items: center;
  gap: 10px;
  height: 23px;
  margin-bottom: 15px;
  font-family: var(--font-mono);
  font-size: 9.5px;
  font-weight: 500;
  letter-spacing: 0.12em;
  color: #9bb0a2;
  animation: headingKickerIn 0.8s cubic-bezier(0.16, 1, 0.3, 1) 0.05s both;
}

.slide-heading__index {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 21px;
  padding: 0 7px 1px;
  border: 1px solid rgba(203, 255, 61, 0.4);
  border-radius: 4px;
  background: rgba(203, 255, 61, 0.07);
  font-family: var(--font-mono);
  font-size: 8.5px;
  line-height: 1;
  letter-spacing: 0.08em;
  color: var(--lime);
  white-space: nowrap;
}

.slide-heading__eyebrow {
  font-family: var(--font-body);
  font-size: 13px;
  font-weight: 550;
  letter-spacing: 0.08em;
  color: #d1e0d4;
  white-space: nowrap;
}

.slide-heading__latin {
  font-size: 8.5px;
  letter-spacing: 0.14em;
  color: #7c9585;
  white-space: nowrap;
}

.slide-heading__rule {
  width: 48px;
  height: 1px;
  margin-left: 1px;
  background: linear-gradient(90deg, rgba(203, 255, 61, 0.65), transparent);
}

.slide-heading__title {
  margin: 0;
  font-family: var(--font-body);
  font-size: 76px;
  font-weight: 900;
  line-height: 1.12;
  letter-spacing: -0.038em;
  color: #f2f7ee;
  animation: headingTitleIn 0.95s cubic-bezier(0.16, 1, 0.3, 1) 0.1s both;
}

.slide-heading--sm .slide-heading__title {
  font-size: 66px;
}

.slide-heading--lg .slide-heading__title {
  font-size: 86px;
  line-height: 1.08;
}

.slide-heading__lede {
  margin: 15px 0 0;
  font-family: var(--font-body);
  font-size: 18px;
  font-weight: 450;
  line-height: 1.65;
  letter-spacing: 0.015em;
  color: #b6c8bb;
  animation: headingLedeIn 0.9s cubic-bezier(0.16, 1, 0.3, 1) 0.42s both;
}

.slide-heading__lede :deep(strong) {
  font-weight: 650;
  color: var(--paper);
}

.slide-heading__lede :deep(em) {
  font-style: normal;
  color: var(--lime);
}

@keyframes headingKickerIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes headingTitleIn {
  from { opacity: 0; transform: translateY(28px); filter: blur(5px); }
  to { opacity: 1; transform: translateY(0); filter: blur(0); }
}

@keyframes headingLedeIn {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
