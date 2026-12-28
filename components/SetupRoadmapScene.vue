<script setup lang="ts">
import { computed } from 'vue'
import AmbientBackdrop from './AmbientBackdrop.vue'
import DeckFooter from './DeckFooter.vue'
import DeckHeader from './DeckHeader.vue'
import SlideHeading from './SlideHeading.vue'

const props = withDefaults(defineProps<{
  step?: number
}>(), {
  step: 0,
})

const stage = computed(() => Math.max(0, Math.min(3, Number(props.step) || 0)))
const statusText = computed(() => {
  if (stage.value === 0) return 'READY · 按 → 依次点亮'
  if (stage.value === 1) return '1 / 3 · 扩展已就位'
  if (stage.value === 2) return '2 / 3 · 配置已就位'
  return '3 / 3 · 重启，然后试一次'
})
</script>

<template>
  <div class="setup-scene scene" :class="`setup-scene--step-${stage}`">
    <AmbientBackdrop variant="bridge" />
    <DeckHeader />

    <SlideHeading index="SETUP" eyebrow="安装与配置" latin="THREE STEPS TO CONNECT">
      三步，把浏览器<span class="hl-lime">交给 Agent。</span>
      <template #lede>
        先装官方扩展，再让 Agent 完成配置；最后<strong>重启 OpenCode</strong>，让它亲自试一次。
      </template>
    </SlideHeading>

    <div class="setup-status">
      <span class="setup-status__led" />
      <span>{{ statusText }}</span>
    </div>

    <div class="setup-flow">
      <article class="setup-card setup-card--one" :class="{ 'is-active': stage >= 1 }">
        <span class="setup-card__sheen" />
        <div class="setup-card__top">
          <span class="setup-card__step">STEP 01</span>
          <span class="setup-card__tag">EXTENSION</span>
          <span class="setup-card__check">✓</span>
        </div>
        <span class="setup-card__ghost" aria-hidden="true">01</span>
        <div class="setup-card__icon">
          <svg viewBox="0 0 24 24" width="27" height="27" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round">
            <path d="M9.5 3.5h5v2.9a2.2 2.2 0 0 0 4.4 0V6h2.6v5.2h-2a2.2 2.2 0 0 0 0 4.4h2V21h-5.2v-3.1" />
            <path d="M9.5 17.9H6.9a2.2 2.2 0 1 1 0-4.4h2.6V8.3" />
            <path d="M2.5 8.3h4.5M2.5 8.3v3.2h2.2" />
          </svg>
        </div>
        <h2>装官方扩展</h2>
        <p>在 Chrome / Edge 安装官方 <strong>Playwright Extension</strong>。</p>
        <div class="setup-card__foot">
          <span>Chrome</span>
          <i />
          <span>Edge</span>
          <b>官方扩展</b>
        </div>
      </article>

      <div class="setup-link setup-link--one" :class="{ 'is-live': stage >= 1 }" aria-hidden="true">
        <span class="setup-link__rail"><i class="setup-link__fill" /><b class="setup-link__packet" /></span>
        <span class="setup-link__arrow">›</span>
      </div>

      <article class="setup-card setup-card--two" :class="{ 'is-active': stage >= 2 }">
        <span class="setup-card__sheen" />
        <div class="setup-card__top">
          <span class="setup-card__step">STEP 02</span>
          <span class="setup-card__tag">OPENCODE</span>
          <span class="setup-card__check">✓</span>
        </div>
        <span class="setup-card__ghost" aria-hidden="true">02</span>
        <div class="setup-card__icon">
          <svg viewBox="0 0 24 24" width="27" height="27" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
            <rect x="3" y="4.5" width="18" height="15" rx="3" />
            <path d="m7 9 3.2 2.8L7 14.6M12.2 14.8h4.8" />
          </svg>
        </div>
        <h2>让 Agent 配 OpenCode</h2>
        <p>告诉它：添加 Playwright MCP，<strong>保留已有配置</strong>，并说明你用的浏览器。</p>
        <div class="setup-card__foot">
          <span>保留已有配置</span>
          <i />
          <span>我装的是 Edge</span>
        </div>
      </article>

      <div class="setup-link setup-link--two" :class="{ 'is-live': stage >= 2 }" aria-hidden="true">
        <span class="setup-link__rail"><i class="setup-link__fill" /><b class="setup-link__packet" /></span>
        <span class="setup-link__arrow">›</span>
      </div>

      <article class="setup-card setup-card--three" :class="{ 'is-active': stage >= 3 }">
        <span class="setup-card__sheen" />
        <div class="setup-card__top">
          <span class="setup-card__step">STEP 03</span>
          <span class="setup-card__tag">RESTART + RUN</span>
          <span class="setup-card__check">✓</span>
        </div>
        <span class="setup-card__ghost" aria-hidden="true">03</span>
        <div class="setup-card__icon">
          <svg viewBox="0 0 24 24" width="27" height="27" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
            <path d="M19.4 8.4V4.8l-2.1 2.1A8 8 0 1 0 20 13.5" />
            <path d="M12 8v4l2.6 1.6" />
          </svg>
        </div>
        <h2>重启，再试一次</h2>
        <p>重启 OpenCode，给 Agent 发第一条指令，让它<strong>实际跑一遍</strong>。</p>
        <div class="setup-card__foot">
          <span>Restart</span>
          <i />
          <span>First run</span>
          <b>亲眼验收</b>
        </div>
      </article>
    </div>

    <DeckFooter page="04" section="安装与配置 / 接入三步" meta="SETUP / 先接通，再开跑" />
  </div>
</template>

<style scoped>
.setup-scene {
  font-family: var(--font-body);
}

.setup-status {
  position: absolute;
  z-index: 12;
  top: 268px;
  right: 64px;
  display: flex;
  align-items: center;
  gap: 7px;
  font-family: var(--font-mono);
  font-size: 9px;
  font-weight: 500;
  letter-spacing: 0.06em;
  color: #a5b9aa;
  white-space: nowrap;
}

.setup-status__led {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: #657c6d;
  transition: background 0.35s ease, box-shadow 0.35s ease;
}

.setup-scene:not(.setup-scene--step-0) .setup-status__led {
  background: var(--lime);
  box-shadow: 0 0 8px rgba(203, 255, 61, 0.84);
}

.setup-flow {
  position: absolute;
  z-index: 8;
  top: 312px;
  left: 64px;
  width: 1152px;
  height: 314px;
  display: grid;
  grid-template-columns: 336px minmax(0, 1fr) 336px minmax(0, 1fr) 336px;
  align-items: stretch;
  animation: setupFlowIn 0.9s cubic-bezier(0.16, 1, 0.3, 1) 0.28s both;
}

.setup-card {
  --accent: var(--lime);
  --accent-rgb: 203, 255, 61;
  position: relative;
  height: 314px;
  overflow: hidden;
  padding: 20px 22px 19px;
  border: 1px solid rgba(232, 250, 225, 0.09);
  border-radius: 19px;
  background:
    radial-gradient(ellipse 90% 70% at 100% 0%, rgba(var(--accent-rgb), 0.065), transparent 72%),
    linear-gradient(155deg, rgba(20, 36, 28, 0.78), rgba(8, 15, 12, 0.82));
  box-shadow: 0 27px 54px rgba(0, 0, 0, 0.27), inset 0 1px 0 rgba(255, 255, 255, 0.045);
  opacity: 0.74;
  transform: translateY(0);
  transition:
    opacity 0.45s ease,
    transform 0.5s cubic-bezier(0.16, 1, 0.3, 1),
    border-color 0.45s ease,
    box-shadow 0.45s ease,
    background 0.45s ease;
  backdrop-filter: blur(7px);
}

.setup-card::before {
  content: '';
  position: absolute;
  z-index: 2;
  left: 22px;
  top: -1px;
  width: 47px;
  height: 2px;
  background: var(--accent);
  opacity: 0.7;
  box-shadow: 0 0 13px rgba(var(--accent-rgb), 0.42);
  transition: width 0.6s cubic-bezier(0.16, 1, 0.3, 1), opacity 0.4s ease;
}

.setup-card--one {
  --accent: var(--coral);
  --accent-rgb: 255, 139, 104;
}

.setup-card--two {
  --accent: var(--cyan);
  --accent-rgb: 89, 229, 255;
}

.setup-card--three {
  --accent: var(--lime);
  --accent-rgb: 203, 255, 61;
}

.setup-card.is-active {
  opacity: 1;
  transform: translateY(-5px);
  border-color: rgba(var(--accent-rgb), 0.53);
  background:
    radial-gradient(ellipse 90% 76% at 100% 0%, rgba(var(--accent-rgb), 0.16), transparent 72%),
    linear-gradient(155deg, rgba(21, 39, 30, 0.95), rgba(8, 16, 13, 0.93));
  box-shadow:
    0 30px 58px rgba(0, 0, 0, 0.36),
    0 0 37px rgba(var(--accent-rgb), 0.105),
    inset 0 1px 0 rgba(255, 255, 255, 0.075);
}

.setup-card.is-active::before {
  width: calc(100% - 44px);
  opacity: 1;
}

.setup-card__sheen {
  position: absolute;
  z-index: 3;
  inset: -20%;
  pointer-events: none;
  opacity: 0;
  background: linear-gradient(115deg, transparent 37%, rgba(var(--accent-rgb), 0.14) 50%, transparent 63%);
  transform: translateX(-120%);
}

.setup-card.is-active .setup-card__sheen {
  animation: setupSheen 1.05s cubic-bezier(0.16, 1, 0.3, 1) both;
}

.setup-card__top {
  position: relative;
  z-index: 4;
  display: flex;
  align-items: center;
  gap: 8px;
  height: 17px;
  font-family: var(--font-mono);
  font-size: 8px;
  font-weight: 500;
  letter-spacing: 0.11em;
}

.setup-card__step {
  color: var(--accent);
}

.setup-card__tag {
  color: #6e8779;
}

.setup-card__check {
  display: grid;
  place-items: center;
  width: 15px;
  height: 15px;
  margin-left: auto;
  border: 1px solid rgba(var(--accent-rgb), 0.36);
  border-radius: 50%;
  color: var(--accent);
  font-family: var(--font-mono);
  font-size: 9px;
  font-weight: 700;
  line-height: 1;
  opacity: 0.38;
  transform: scale(0.85);
  transition: opacity 0.35s ease, transform 0.45s cubic-bezier(0.2, 1.4, 0.3, 1), background 0.35s ease, color 0.35s ease;
}

.setup-card.is-active .setup-card__check {
  opacity: 1;
  transform: scale(1);
  background: var(--accent);
  color: #07110a;
  box-shadow: 0 0 13px rgba(var(--accent-rgb), 0.36);
}

.setup-card__ghost {
  position: absolute;
  right: 8px;
  top: 30px;
  font-family: var(--font-display);
  font-size: 116px;
  font-weight: 700;
  line-height: 1;
  letter-spacing: -0.1em;
  color: transparent;
  -webkit-text-stroke: 1px rgba(var(--accent-rgb), 0.14);
  opacity: 0.9;
  pointer-events: none;
}

.setup-card__icon {
  position: relative;
  z-index: 4;
  width: 51px;
  height: 51px;
  display: grid;
  place-items: center;
  margin-top: 21px;
  border: 1px solid rgba(var(--accent-rgb), 0.29);
  border-radius: 14px;
  background: rgba(var(--accent-rgb), 0.07);
  color: var(--accent);
  transition: background 0.4s ease, box-shadow 0.4s ease, border-color 0.4s ease;
}

.setup-card.is-active .setup-card__icon {
  border-color: rgba(var(--accent-rgb), 0.62);
  background: rgba(var(--accent-rgb), 0.12);
  box-shadow: 0 0 23px rgba(var(--accent-rgb), 0.17);
}

.setup-card h2 {
  position: relative;
  z-index: 4;
  margin: 15px 0 0;
  font-size: 29px;
  font-weight: 800;
  line-height: 1.18;
  letter-spacing: 0.005em;
  color: #f0f6ec;
}

.setup-card--two h2 {
  font-size: 25px;
  letter-spacing: -0.01em;
  white-space: nowrap;
}

.setup-card p {
  position: relative;
  z-index: 4;
  margin: 9px 0 0;
  font-size: 14.5px;
  font-weight: 450;
  line-height: 1.63;
  letter-spacing: 0.005em;
  color: #9eb4a6;
}

.setup-card p strong {
  font-weight: 600;
  color: #d2e3d5;
}

.setup-card.is-active p strong {
  color: #f1f8ed;
}

.setup-card__foot {
  position: absolute;
  z-index: 4;
  left: 22px;
  right: 22px;
  bottom: 17px;
  display: flex;
  align-items: center;
  gap: 7px;
  padding-top: 10px;
  border-top: 1px solid rgba(255, 255, 255, 0.075);
  font-family: var(--font-mono);
  font-size: 8px;
  letter-spacing: 0.03em;
  color: #809789;
  white-space: nowrap;
}

.setup-card__foot i {
  width: 3px;
  height: 3px;
  border-radius: 50%;
  background: rgba(var(--accent-rgb), 0.65);
}

.setup-card__foot b {
  margin-left: auto;
  font-family: var(--font-body);
  font-size: 9px;
  font-weight: 500;
  letter-spacing: 0.06em;
  color: var(--accent);
  opacity: 0.86;
}

.setup-link {
  --from: var(--coral);
  --to: var(--cyan);
  position: relative;
  height: 314px;
  pointer-events: none;
}

.setup-link--two {
  --from: var(--cyan);
  --to: var(--lime);
}

.setup-link__rail {
  position: absolute;
  top: 155px;
  left: 6px;
  right: 15px;
  height: 2px;
  border-radius: 99px;
  background: rgba(255, 255, 255, 0.11);
}

.setup-link__fill {
  position: absolute;
  inset: 0;
  border-radius: inherit;
  background: linear-gradient(90deg, var(--from), var(--to));
  transform: scaleX(0);
  transform-origin: 0 50%;
  transition: transform 0.8s cubic-bezier(0.16, 1, 0.3, 1), box-shadow 0.45s ease;
}

.setup-link.is-live .setup-link__fill {
  transform: scaleX(1);
  box-shadow: 0 0 10px rgba(89, 229, 255, 0.35);
}

.setup-link--two.is-live .setup-link__fill {
  box-shadow: 0 0 10px rgba(203, 255, 61, 0.38);
}

.setup-link__arrow {
  position: absolute;
  top: 142px;
  right: 7px;
  font-family: var(--font-display);
  font-size: 25px;
  font-weight: 400;
  line-height: 1;
  color: var(--to);
  opacity: 0.38;
  transition: opacity 0.4s ease, transform 0.4s ease, filter 0.4s ease;
}

.setup-link.is-live .setup-link__arrow {
  opacity: 1;
  transform: translateX(2px);
  filter: drop-shadow(0 0 6px rgba(203, 255, 61, 0.35));
}

.setup-link__packet {
  position: absolute;
  top: 50%;
  left: 0;
  width: 6px;
  height: 6px;
  margin-top: -3px;
  border-radius: 50%;
  background: var(--to);
  box-shadow: 0 0 11px 3px rgba(89, 229, 255, 0.48);
  opacity: 0;
}

.setup-link.is-live .setup-link__packet {
  animation: setupPacket 1.85s linear 0.45s infinite;
}

@keyframes setupFlowIn {
  from { opacity: 0; transform: translateY(26px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes setupSheen {
  0% { transform: translateX(-120%); opacity: 0; }
  24% { opacity: 1; }
  100% { transform: translateX(120%); opacity: 0; }
}

@keyframes setupPacket {
  0% { left: 0%; opacity: 0; }
  12% { opacity: 1; }
  86% { left: calc(100% - 22px); opacity: 1; }
  100% { left: calc(100% - 22px); opacity: 0; }
}

@media (prefers-reduced-motion: reduce) {
  .setup-scene *, .setup-scene *::before, .setup-scene *::after {
    animation: none !important;
  }
}
</style>
