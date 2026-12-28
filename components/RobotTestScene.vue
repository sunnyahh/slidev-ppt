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

const stage = computed(() => Math.max(0, Math.min(2, Number(props.step) || 0)))

const tiles = [
  { icon: '🚦', tone: 'coral', target: true },
  { icon: '🚌', tone: 'cyan', target: false },
  { icon: '🚦', tone: 'cyan', target: true },
  { icon: '🚲', tone: 'lime', target: false },
  { icon: '🚦', tone: 'lime', target: true },
  { icon: '🚗', tone: 'amber', target: false },
]
</script>

<template>
  <div class="robot-scene scene" :class="`robot-scene--step-${stage}`">
    <AmbientBackdrop variant="bridge" />
    <DeckHeader />

    <SlideHeading class="robot-heading" index="CASE 01" eyebrow="图灵测试" latin="I'M NOT A ROBOT">
      有图片关卡？<br>
      换<span class="hl-lime">能看图</span>的模型。
      <template #lede>
        让 Agent 自己玩 <strong>I'm Not a Robot</strong>，证明它不是机器人。
      </template>
    </SlideHeading>

    <aside class="robot-quote">
      <span class="robot-quote__mark">“</span>
      <p>有图片关卡，<br><strong>记得使用能看图的模型。</strong><span>”</span></p>
      <small>原文提醒 / THE ONE THING</small>
    </aside>

    <ul class="robot-rules">
      <li><span>01</span>通过实际页面操作完成挑战</li>
      <li><span>02</span>不修改游戏代码或通关状态</li>
      <li><span>03</span>失败重试；卡住就告诉你是哪一关、遇到什么问题</li>
    </ul>

    <div class="robot-window">
      <div class="robot-chrome">
        <span class="robot-dots"><i /><i /><i /></span>
        <span class="robot-address">
          <svg viewBox="0 0 12 12" width="9" height="9" fill="none">
            <rect x="2.2" y="5.2" width="7.6" height="5.4" rx="1.4" stroke="currentColor" stroke-width="1.1" />
            <path d="M3.8 5.2V4A2.2 2.2 0 0 1 6 1.8 2.2 2.2 0 0 1 8.2 4v1.2" stroke="currentColor" stroke-width="1.1" stroke-linecap="round" />
          </svg>
          neal.fun/not-a-robot
        </span>
        <span class="robot-vision"><svg viewBox="0 0 24 24" width="13" height="13" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M2.8 12s3.3-6.2 9.2-6.2S21.2 12 21.2 12s-3.3 6.2-9.2 6.2S2.8 12 2.8 12Z" /><circle cx="12" cy="12" r="2.7" /></svg>VISION · ON</span>
      </div>

      <div class="robot-page">
        <div class="robot-head">
          <div>
            <div class="robot-eyebrow"><span /> HUMAN VERIFICATION · ROUND 02</div>
            <h3>I'm Not a Robot</h3>
          </div>
          <div class="robot-chip">
            <i />
            IMAGE INPUT
          </div>
        </div>

        <div class="robot-prompt">
          <span class="robot-prompt__label">SELECT ALL</span>
          <span>包含 <b>「红绿灯」</b> 的图片</span>
          <small>{{ stage >= 1 ? '3 / 3 已选' : '点它，别只给答案' }}</small>
        </div>

        <div class="robot-grid">
          <div
            v-for="(tile, index) in tiles"
            :key="index"
            class="robot-tile"
            :class="[`robot-tile--${tile.tone}`, { 'is-selected': stage >= 1 && tile.target }]"
          >
            <span class="robot-tile__no">0{{ index + 1 }}</span>
            <span class="robot-tile__icon" :class="{ 'is-robot': true }">{{ tile.icon }}</span>
            <span class="robot-tile__selected">✓</span>
            <span class="robot-tile__grain" />
          </div>
        </div>

        <div class="robot-actions">
          <span class="robot-count">
            <i />
            {{ stage === 0 ? '0 / 3 SELECTED' : stage === 1 ? '3 / 3 SELECTED' : 'HUMANITY: PROVEN?' }}
          </span>
          <div class="robot-verify">
            <template v-if="stage < 2">VERIFY <span>→</span></template>
            <template v-else><span>✓</span> PASSED</template>
          </div>
        </div>

        <div class="robot-next" :class="{ 'is-visible': stage >= 2 }">
          <span>✓</span>
          这一关，过了。
          <small>NEXT CHALLENGE →</small>
        </div>
      </div>

      <div class="robot-cursor" aria-hidden="true">
        <svg viewBox="0 0 28 28" width="28" height="28">
          <path d="M2.5 2.3 2.5 22.6 8.5 16.9 12.6 25.7 16.7 23.8 12.6 15.3 21 15.1Z" fill="#cbff3d" stroke="#06100a" stroke-width="1.6" stroke-linejoin="round" />
        </svg>
        <span>AGENT</span>
      </div>

      <div class="robot-flare" />
    </div>

    <DeckFooter page="09" section="案例一 / 图灵测试 I'm Not a Robot" meta="CLICK × 2 / 看图，选择，验证" />
  </div>
</template>

<style scoped>
.robot-scene {
  font-family: var(--font-body);
}

.robot-heading {
  width: 632px;
}

.robot-heading :deep(.slide-heading__title) {
  line-height: 1.1;
}

.robot-heading :deep(.slide-heading__lede) {
  font-size: 17.5px;
}

.robot-quote {
  position: absolute;
  z-index: 10;
  top: 376px;
  left: 64px;
  width: 572px;
  min-height: 113px;
  padding: 17px 22px 15px 24px;
  border: 1px solid rgba(255, 139, 104, 0.27);
  border-radius: 17px;
  background:
    radial-gradient(ellipse 65% 110% at 0% 0%, rgba(255, 139, 104, 0.09), transparent 70%),
    linear-gradient(145deg, rgba(20, 29, 23, 0.84), rgba(8, 14, 11, 0.84));
  box-shadow: 0 24px 50px rgba(0, 0, 0, 0.25), inset 0 1px 0 rgba(255, 255, 255, 0.045);
  backdrop-filter: blur(8px);
  animation: robotQuoteIn 0.9s cubic-bezier(0.16, 1, 0.3, 1) 0.42s both;
}

.robot-quote::before {
  content: '';
  position: absolute;
  left: 24px;
  top: 0;
  width: 52px;
  height: 2px;
  background: var(--coral);
  box-shadow: 0 0 12px rgba(255, 139, 104, 0.49);
}

.robot-quote__mark {
  position: absolute;
  left: 23px;
  top: 31px;
  font-family: Georgia, serif;
  font-size: 62px;
  line-height: 1;
  color: rgba(255, 139, 104, 0.35);
}

.robot-quote p {
  margin: 0 0 0 37px;
  font-size: 22px;
  font-weight: 500;
  line-height: 1.55;
  letter-spacing: 0.015em;
  color: #d4e0d5;
}

.robot-quote p strong {
  font-weight: 750;
  color: var(--lime);
  text-shadow: 0 0 22px rgba(203, 255, 61, 0.13);
}

.robot-quote p > span {
  font-family: Georgia, serif;
  font-size: 36px;
  line-height: 1;
  color: rgba(203, 255, 61, 0.56);
  vertical-align: -0.15em;
}

.robot-quote small {
  position: absolute;
  right: 20px;
  top: 13px;
  font-family: var(--font-mono);
  font-size: 7.5px;
  letter-spacing: 0.1em;
  color: #8b9f90;
}

.robot-rules {
  position: absolute;
  z-index: 10;
  top: 508px;
  left: 68px;
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin: 0;
  padding: 0;
  list-style: none;
  animation: robotRulesIn 0.85s cubic-bezier(0.16, 1, 0.3, 1) 0.68s both;
}

.robot-rules li {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 12.5px;
  font-weight: 450;
  line-height: 1.45;
  letter-spacing: 0.02em;
  color: #a8bdaf;
  white-space: nowrap;
}

.robot-rules span {
  display: inline-grid;
  place-items: center;
  width: 21px;
  height: 16px;
  border: 1px solid rgba(255, 139, 104, 0.31);
  border-radius: 4px;
  font-family: var(--font-mono);
  font-size: 6.5px;
  letter-spacing: 0.03em;
  color: #ffb19d;
}

.robot-window {
  position: absolute;
  z-index: 8;
  top: 113px;
  left: 720px;
  width: 496px;
  height: 520px;
  overflow: visible;
  display: flex;
  flex-direction: column;
  border: 1px solid rgba(255, 139, 104, 0.32);
  border-radius: 22px;
  background: #0a110e;
  box-shadow:
    0 39px 88px rgba(0, 0, 0, 0.52),
    0 0 0 1px rgba(255, 255, 255, 0.035),
    0 0 66px rgba(255, 139, 104, 0.07);
  animation: robotWindowIn 1s cubic-bezier(0.16, 1, 0.3, 1) 0.16s both;
}

.robot-window::before {
  content: '';
  position: absolute;
  z-index: 4;
  left: 24px;
  top: -1px;
  width: 69px;
  height: 2px;
  background: var(--coral);
  box-shadow: 0 0 14px rgba(255, 139, 104, 0.58);
}

.robot-chrome {
  flex: none;
  height: 37px;
  display: flex;
  align-items: center;
  gap: 11px;
  padding: 0 15px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.065);
  border-radius: 22px 22px 0 0;
  background: linear-gradient(180deg, rgba(23, 36, 29, 0.99), rgba(14, 23, 18, 0.99));
}

.robot-dots {
  display: flex;
  gap: 5px;
  width: 31px;
}

.robot-dots i {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #ff7e67;
}

.robot-dots i:nth-child(2) { background: #f4c95d; }
.robot-dots i:nth-child(3) { background: var(--lime); }

.robot-address {
  flex: 1;
  height: 23px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 5px;
  border: 1px solid rgba(255, 255, 255, 0.05);
  border-radius: 6px;
  background: rgba(1, 5, 3, 0.36);
  font-family: var(--font-mono);
  font-size: 8px;
  color: #b9cbbd;
  white-space: nowrap;
}

.robot-address svg { color: var(--lime); }

.robot-vision {
  display: flex;
  align-items: center;
  gap: 4px;
  font-family: var(--font-mono);
  font-size: 6.5px;
  font-weight: 600;
  letter-spacing: 0.04em;
  color: var(--cyan);
  white-space: nowrap;
  transition: color 0.4s ease, text-shadow 0.4s ease;
}

.robot-scene:not(.robot-scene--step-0) .robot-vision {
  text-shadow: 0 0 12px rgba(89, 229, 255, 0.3);
}

.robot-page {
  position: relative;
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  padding: 14px 18px 14px;
  overflow: hidden;
  border-radius: 0 0 22px 22px;
  background:
    radial-gradient(ellipse 80% 67% at 90% 0%, rgba(255, 139, 104, 0.1), transparent 65%),
    linear-gradient(180deg, #0d1511 0%, #080e0c 100%);
}

.robot-page::before {
  content: '';
  position: absolute;
  inset: 0;
  background-image: radial-gradient(rgba(255, 220, 207, 0.12) 0.7px, transparent 0.7px);
  background-size: 14px 14px;
  opacity: 0.22;
  mask-image: linear-gradient(125deg, #000, transparent 68%);
  pointer-events: none;
}

.robot-head {
  position: relative;
  z-index: 2;
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 10px;
}

.robot-eyebrow {
  display: flex;
  align-items: center;
  gap: 5px;
  font-family: var(--font-mono);
  font-size: 7px;
  letter-spacing: 0.1em;
  color: #8a9e90;
}

.robot-eyebrow span {
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: var(--coral);
  box-shadow: 0 0 6px rgba(255, 139, 104, 0.7);
}

.robot-head h3 {
  margin: 3px 0 0;
  font-family: var(--font-display);
  font-size: 29px;
  font-weight: 650;
  line-height: 1.1;
  letter-spacing: -0.035em;
  color: #f1f6ed;
}

.robot-chip {
  display: flex;
  align-items: center;
  gap: 5px;
  margin-top: 3px;
  padding: 6px 8px;
  border: 1px solid rgba(89, 229, 255, 0.26);
  border-radius: 6px;
  background: rgba(89, 229, 255, 0.055);
  font-family: var(--font-mono);
  font-size: 6.5px;
  font-weight: 500;
  letter-spacing: 0.07em;
  color: #9feefe;
  white-space: nowrap;
}

.robot-chip i {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--cyan);
  box-shadow: 0 0 7px rgba(89, 229, 255, 0.8);
  animation: robotBlink 1.4s ease-in-out infinite;
}

.robot-prompt {
  position: relative;
  z-index: 2;
  height: 39px;
  display: flex;
  align-items: center;
  gap: 9px;
  margin-top: 10px;
  padding: 0 10px;
  border: 1px solid rgba(255, 200, 87, 0.23);
  border-radius: 9px;
  background: rgba(255, 200, 87, 0.055);
  font-size: 13.5px;
  font-weight: 500;
  color: #e6e2d0;
  white-space: nowrap;
}

.robot-prompt__label {
  padding: 4px 5px;
  border-radius: 3px;
  background: rgba(255, 200, 87, 0.13);
  font-family: var(--font-mono);
  font-size: 6.5px;
  font-weight: 600;
  letter-spacing: 0.1em;
  color: #ffd76f;
}

.robot-prompt b {
  font-weight: 700;
  color: #ffd76f;
}

.robot-prompt small {
  margin-left: auto;
  font-size: 9px;
  font-weight: 450;
  color: #82998a;
}

.robot-grid {
  position: relative;
  z-index: 2;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
  margin-top: 9px;
}

.robot-tile {
  position: relative;
  height: 104px;
  overflow: hidden;
  display: grid;
  place-items: center;
  border: 1px solid rgba(255, 255, 255, 0.09);
  border-radius: 10px;
  background: linear-gradient(140deg, #253f36, #11251e 55%, #0c1713);
  transition:
    border-color 0.4s ease,
    box-shadow 0.45s ease,
    transform 0.45s cubic-bezier(0.2, 1.4, 0.3, 1),
    filter 0.45s ease;
}

.robot-tile--coral { background: linear-gradient(145deg, #5d382a 0%, #322823 51%, #17201b 100%); }
.robot-tile--cyan { background: linear-gradient(145deg, #16414b 0%, #17302e 51%, #101b18 100%); }
.robot-tile--lime { background: linear-gradient(145deg, #3a4d25 0%, #223222 51%, #111a15 100%); }
.robot-tile--amber { background: linear-gradient(145deg, #514421 0%, #2b2c20 51%, #151c17 100%); }

.robot-tile::before {
  content: '';
  position: absolute;
  inset: 0;
  background: repeating-linear-gradient(0deg, rgba(255, 255, 255, 0.035) 0 1px, transparent 1px 3px);
  opacity: 0.42;
  pointer-events: none;
}

.robot-tile__no {
  position: absolute;
  left: 7px;
  top: 6px;
  font-family: var(--font-mono);
  font-size: 6.5px;
  letter-spacing: 0.04em;
  color: rgba(255, 255, 255, 0.4);
}

.robot-tile__icon {
  position: relative;
  z-index: 1;
  font-size: 45px;
  line-height: 1;
  filter: drop-shadow(0 8px 12px rgba(0, 0, 0, 0.33)) saturate(0.82) brightness(0.93);
  transform: rotate(-2deg);
  transition: transform 0.45s cubic-bezier(0.2, 1.4, 0.3, 1), filter 0.45s ease;
}

.robot-tile:nth-child(2) .robot-tile__icon { transform: rotate(3deg); }
.robot-tile:nth-child(3) .robot-tile__icon { transform: rotate(3deg); }
.robot-tile:nth-child(4) .robot-tile__icon { transform: rotate(-4deg); }
.robot-tile:nth-child(5) .robot-tile__icon { transform: rotate(2deg); }
.robot-tile:nth-child(6) .robot-tile__icon { transform: rotate(-2deg); }

.robot-tile__grain {
  position: absolute;
  inset: 0;
  background-image: url('/noise.svg');
  background-size: 150px 150px;
  mix-blend-mode: overlay;
  opacity: 0.3;
  pointer-events: none;
}

.robot-tile__selected {
  position: absolute;
  z-index: 4;
  right: 7px;
  top: 7px;
  display: grid;
  place-items: center;
  width: 19px;
  height: 19px;
  border-radius: 50%;
  background: var(--lime);
  color: #06110a;
  font-family: var(--font-mono);
  font-size: 12px;
  font-weight: 800;
  box-shadow: 0 0 13px rgba(203, 255, 61, 0.35);
  opacity: 0;
  transform: scale(0.3);
  transition: opacity 0.32s ease, transform 0.4s cubic-bezier(0.2, 1.5, 0.3, 1);
}

.robot-tile.is-selected {
  border-color: rgba(203, 255, 61, 0.77);
  box-shadow: 0 0 0 1px rgba(203, 255, 61, 0.18), 0 0 22px rgba(203, 255, 61, 0.13), inset 0 0 22px rgba(203, 255, 61, 0.06);
  transform: scale(0.975);
  filter: brightness(1.2) saturate(1.05);
}

.robot-tile.is-selected .robot-tile__selected {
  opacity: 1;
  transform: scale(1);
}

.robot-tile.is-selected .robot-tile__icon {
  filter: drop-shadow(0 8px 12px rgba(0, 0, 0, 0.38)) saturate(1.12) brightness(1.1);
}

.robot-actions {
  position: relative;
  z-index: 3;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  margin-top: auto;
  padding-top: 9px;
}

.robot-count {
  display: flex;
  align-items: center;
  gap: 5px;
  font-family: var(--font-mono);
  font-size: 7px;
  letter-spacing: 0.07em;
  color: #9ab1a1;
  white-space: nowrap;
}

.robot-count i {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: #688374;
  transition: background 0.4s ease, box-shadow 0.4s ease;
}

.robot-scene:not(.robot-scene--step-0) .robot-count i {
  background: var(--lime);
  box-shadow: 0 0 7px rgba(203, 255, 61, 0.78);
}

.robot-verify {
  width: 115px;
  height: 37px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  border: 1px solid rgba(255, 200, 87, 0.44);
  border-radius: 9px;
  background: rgba(255, 200, 87, 0.11);
  font-family: var(--font-mono);
  font-size: 9px;
  font-weight: 600;
  letter-spacing: 0.06em;
  color: #ffe09a;
  transition: all 0.4s ease;
  animation: robotVerifyPulse 1.9s ease-in-out infinite;
}

.robot-verify span {
  font-size: 13px;
}

.robot-scene--step-1 .robot-verify {
  border-color: rgba(203, 255, 61, 0.5);
  background: rgba(203, 255, 61, 0.11);
  color: #e6ffb2;
  box-shadow: 0 0 19px rgba(203, 255, 61, 0.08);
  animation-duration: 1.15s;
}

.robot-scene--step-2 .robot-verify {
  border-color: var(--lime);
  background: var(--lime);
  color: #06110a;
  box-shadow: 0 0 27px rgba(203, 255, 61, 0.28);
  animation: robotPassPop 0.55s cubic-bezier(0.2, 1.4, 0.3, 1) both;
}

.robot-next {
  position: absolute;
  z-index: 5;
  left: 18px;
  right: 18px;
  bottom: 61px;
  height: 27px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  border: 1px solid rgba(203, 255, 61, 0.3);
  border-radius: 7px;
  background: rgba(10, 25, 14, 0.94);
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.055em;
  color: #e3ffb4;
  opacity: 0;
  transform: translateY(7px);
  transition: opacity 0.4s ease, transform 0.45s cubic-bezier(0.16, 1, 0.3, 1);
  pointer-events: none;
}

.robot-next > span {
  display: inline-grid;
  place-items: center;
  width: 13px;
  height: 13px;
  border-radius: 50%;
  background: var(--lime);
  color: #06110a;
  font-family: var(--font-mono);
  font-size: 8px;
  font-weight: 700;
}

.robot-next small {
  margin-left: 6px;
  font-family: var(--font-mono);
  font-size: 6.5px;
  letter-spacing: 0.08em;
  color: #9eb88c;
}

.robot-next.is-visible {
  opacity: 1;
  transform: translateY(0);
  transition-delay: 0.15s;
}

.robot-cursor {
  position: absolute;
  z-index: 12;
  top: 0;
  left: 0;
  display: flex;
  align-items: flex-start;
  opacity: 0;
  pointer-events: none;
  filter: drop-shadow(0 5px 8px rgba(0, 0, 0, 0.55)) drop-shadow(0 0 9px rgba(203, 255, 61, 0.2));
  transform: translate(270px, 155px);
  transition: transform 0.75s cubic-bezier(0.3, 1.12, 0.35, 1), opacity 0.3s ease;
}

.robot-cursor span {
  margin-top: 19px;
  margin-left: 1px;
  padding: 4px 6px 3px;
  border-radius: 5px 5px 5px 1px;
  background: var(--lime);
  font-family: var(--font-mono);
  font-size: 7.5px;
  font-weight: 700;
  line-height: 1;
  letter-spacing: 0.08em;
  color: #08110a;
}

.robot-scene--step-1 .robot-cursor {
  opacity: 1;
  transform: translate(389px, 240px);
}

.robot-scene--step-2 .robot-cursor {
  opacity: 1;
  transform: translate(385px, 476px);
}

.robot-flare {
  position: absolute;
  z-index: 7;
  left: 10px;
  right: 10px;
  top: 50px;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(203, 255, 61, 0.74), transparent);
  box-shadow: 0 0 17px 2px rgba(203, 255, 61, 0.22);
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.3s ease;
}

.robot-scene--step-2 .robot-flare {
  animation: robotFlare 3.7s ease-in-out 0.25s infinite;
}

@keyframes robotQuoteIn {
  from { opacity: 0; transform: translateY(18px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes robotRulesIn {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes robotWindowIn {
  from { opacity: 0; transform: translateY(33px) rotate(2.2deg) scale(0.94); filter: blur(5px); }
  to { opacity: 1; transform: translateY(0) rotate(0) scale(1); filter: blur(0); }
}

@keyframes robotBlink {
  0%, 100% { opacity: 0.4; }
  50% { opacity: 1; }
}

@keyframes robotVerifyPulse {
  0%, 100% { box-shadow: 0 0 15px rgba(255, 200, 87, 0.08); }
  50% { box-shadow: 0 0 26px rgba(255, 200, 87, 0.18); }
}

@keyframes robotPassPop {
  0% { transform: scale(0.55) rotate(-5deg); opacity: 0; }
  65% { transform: scale(1.1) rotate(2deg); }
  100% { transform: scale(1) rotate(0); opacity: 1; }
}

@keyframes robotFlare {
  0% { top: 50px; opacity: 0; }
  10% { opacity: 0.45; }
  80% { top: 510px; opacity: 0.25; }
  92%, 100% { top: 510px; opacity: 0; }
}

@media (prefers-reduced-motion: reduce) {
  .robot-scene *, .robot-scene *::before, .robot-scene *::after {
    animation: none !important;
  }
}
</style>
