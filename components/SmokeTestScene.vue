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
const browserState = computed(() => {
  if (stage.value === 0) return 'READY'
  if (stage.value === 1) return 'SEARCHING'
  return 'CAPTURED'
})
</script>

<template>
  <div class="smoke-scene scene" :class="`smoke-scene--step-${stage}`">
    <AmbientBackdrop variant="bridge" />
    <DeckHeader />

    <SlideHeading index="STEP 03" eyebrow="重启之后 · 第一次实测" latin="FIRST RUN / SEARCH & EXTRACT">
      第一条指令：搜<span class="hl-gradient">「AI Agent」</span>
      <template #lede>
        先做一件低风险的小事：<strong>打开百度 → 搜索 → 整理前 3 条结果的标题和链接。</strong>
      </template>
    </SlideHeading>

    <div class="smoke-browser">
      <div class="smoke-chrome">
        <span class="smoke-dots"><i /><i /><i /></span>
        <span class="smoke-address">
          <svg viewBox="0 0 12 12" width="9" height="9" fill="none">
            <rect x="2.2" y="5.2" width="7.6" height="5.4" rx="1.4" stroke="currentColor" stroke-width="1.1" />
            <path d="M3.8 5.2V4A2.2 2.2 0 0 1 6 1.8 2.2 2.2 0 0 1 8.2 4v1.2" stroke="currentColor" stroke-width="1.1" stroke-linecap="round" />
          </svg>
          <span>baidu.com</span>
        </span>
        <span class="smoke-state"><i /> {{ browserState }}</span>
      </div>

      <div class="smoke-body">
        <section class="search-pane">
          <div class="search-pane__top">
            <span class="search-pane__brand">百度搜索</span>
            <span class="search-pane__meta">STEP 01 · 打开百度，搜索 “AI Agent”</span>
          </div>

          <div class="search-row">
            <div class="search-box">
              <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
                <circle cx="10.8" cy="10.8" r="6.3" />
                <path d="m15.6 15.6 4.1 4.1" />
              </svg>
              <span class="search-query">AI Agent</span>
              <i class="search-caret" />
              <span class="search-hint">示例结构 / 实际内容以运行结果为准</span>
            </div>
            <div class="search-button">
              {{ stage === 0 ? '百度一下' : stage === 1 ? '搜索中…' : '已搜索 ✓' }}
            </div>
          </div>

          <div class="search-trace">
            <span class="search-trace__label">RUN TRACE</span>
            <span>打开百度</span>
            <i>→</i>
            <span>搜索 “AI Agent”</span>
            <i>→</i>
            <span>整理前 3 条</span>
          </div>

          <div class="result-list">
            <div v-for="n in 3" :key="n" class="result-row" :style="{ '--n': n }">
              <span class="result-rank">0{{ n }}</span>
              <div class="result-main">
                <strong>TITLE_0{{ n }}<em>标题</em></strong>
                <span>https://… <em>链接</em></span>
              </div>
              <span class="result-check">✓</span>
            </div>
            <div class="result-scan" />
          </div>
        </section>

        <aside class="extract-pane">
          <div class="extract-pane__top">
            <span>OUTPUT</span>
            <span><i /> TOP 3 / 标题 + 链接</span>
          </div>
          <h3>整理结果</h3>
          <div class="extract-list">
            <div v-for="n in 3" :key="n" class="extract-row" :style="{ '--n': n }">
              <span class="extract-row__no">0{{ n }}</span>
              <span v-if="stage >= 2" class="extract-row__value">标题 <b>+</b> 链接</span>
              <span v-else class="extract-row__waiting">等待{{ stage === 0 ? '执行' : '提取' }}…</span>
              <span class="extract-row__tick">✓</span>
            </div>
          </div>
          <div class="extract-foot">
            <span><i />{{ stage >= 2 ? '3 条已整理' : stage === 1 ? '正在读取结果…' : '等待你的第一条指令' }}</span>
            <strong>{{ stage >= 2 ? 'DONE ✓' : stage === 1 ? 'SCANNING' : 'STANDBY' }}</strong>
          </div>
        </aside>
      </div>

      <div class="smoke-scan" />
    </div>

    <DeckFooter page="07" section="第一次实测 / 百度搜索 + 整理前三条" meta="FIRST RUN / 一条最短闭环" />
  </div>
</template>

<style scoped>
.smoke-scene {
  font-family: var(--font-body);
}

.smoke-browser {
  position: absolute;
  z-index: 8;
  top: 296px;
  left: 64px;
  width: 1152px;
  height: 347px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  border: 1px solid rgba(203, 255, 61, 0.22);
  border-radius: 20px;
  background: #09110e;
  box-shadow:
    0 32px 76px rgba(0, 0, 0, 0.42),
    0 0 0 1px rgba(255, 255, 255, 0.03),
    0 0 62px rgba(89, 229, 255, 0.06);
  animation: smokeBrowserIn 1s cubic-bezier(0.16, 1, 0.3, 1) 0.22s both;
}

.smoke-browser::before {
  content: '';
  position: absolute;
  z-index: 2;
  left: 22px;
  top: 0;
  width: 61px;
  height: 2px;
  background: var(--cyan);
  box-shadow: 0 0 12px rgba(89, 229, 255, 0.5);
}

.smoke-chrome {
  position: relative;
  z-index: 2;
  flex: none;
  height: 39px;
  display: flex;
  align-items: center;
  gap: 13px;
  padding: 0 17px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.065);
  background: linear-gradient(180deg, rgba(23, 36, 29, 0.99), rgba(14, 23, 18, 0.99));
}

.smoke-dots {
  display: flex;
  gap: 6px;
  width: 40px;
}

.smoke-dots i {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #ff7e67;
}

.smoke-dots i:nth-child(2) { background: #f4c95d; }
.smoke-dots i:nth-child(3) { background: var(--lime); }

.smoke-address {
  flex: 1;
  height: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  border: 1px solid rgba(255, 255, 255, 0.05);
  border-radius: 7px;
  background: rgba(1, 5, 3, 0.36);
  font-family: var(--font-mono);
  font-size: 9px;
  color: #b9cbbd;
}

.smoke-address svg { color: var(--lime); }

.smoke-state {
  width: 88px;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 5px;
  font-family: var(--font-mono);
  font-size: 7.5px;
  font-weight: 600;
  letter-spacing: 0.1em;
  color: var(--cyan);
}

.smoke-state i {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--cyan);
  box-shadow: 0 0 7px rgba(89, 229, 255, 0.8);
  animation: smokeBlink 1.5s ease-in-out infinite;
}

.smoke-scene--step-2 .smoke-state {
  color: var(--lime);
}

.smoke-scene--step-2 .smoke-state i {
  background: var(--lime);
  box-shadow: 0 0 7px rgba(203, 255, 61, 0.8);
}

.smoke-body {
  position: relative;
  z-index: 2;
  flex: 1;
  display: grid;
  grid-template-columns: minmax(0, 1fr) 384px;
  gap: 20px;
  padding: 14px 20px 15px;
  background:
    radial-gradient(ellipse 55% 75% at 0% 0%, rgba(89, 229, 255, 0.06), transparent 67%),
    linear-gradient(180deg, #0b1612 0%, #080e0c 100%);
}

.smoke-body::before {
  content: '';
  position: absolute;
  inset: 0;
  background-image: radial-gradient(rgba(218, 255, 199, 0.13) 0.7px, transparent 0.7px);
  background-size: 16px 16px;
  opacity: 0.18;
  mask-image: linear-gradient(110deg, #000, transparent 65%);
  pointer-events: none;
}

.search-pane,
.extract-pane {
  position: relative;
  z-index: 2;
  min-width: 0;
}

.search-pane__top {
  height: 17px;
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 6px;
  font-family: var(--font-mono);
  font-size: 7.5px;
  letter-spacing: 0.1em;
  color: #7d9887;
}

.search-pane__brand {
  font-family: var(--font-body);
  font-size: 13px;
  font-weight: 650;
  letter-spacing: 0.06em;
  color: #e4f0e4;
}

.search-pane__meta {
  padding-left: 10px;
  border-left: 1px solid rgba(255, 255, 255, 0.13);
  color: #7f9888;
}

.search-row {
  display: flex;
  align-items: center;
  gap: 8px;
}

.search-box {
  flex: 1;
  height: 45px;
  display: flex;
  align-items: center;
  gap: 9px;
  padding: 0 13px;
  border: 1px solid rgba(89, 229, 255, 0.42);
  border-radius: 11px;
  background: rgba(6, 17, 16, 0.76);
  box-shadow: 0 0 0 3px rgba(89, 229, 255, 0.045), inset 0 1px 0 rgba(255, 255, 255, 0.05);
  color: var(--cyan);
  transition: border-color 0.4s ease, box-shadow 0.4s ease;
}

.smoke-scene:not(.smoke-scene--step-0) .search-box {
  border-color: rgba(89, 229, 255, 0.65);
  box-shadow: 0 0 0 3px rgba(89, 229, 255, 0.075), 0 0 24px rgba(89, 229, 255, 0.08), inset 0 1px 0 rgba(255, 255, 255, 0.065);
}

.search-query {
  font-family: var(--font-display);
  font-size: 18px;
  font-weight: 550;
  letter-spacing: -0.015em;
  color: #e4f6fc;
  white-space: nowrap;
}

.search-caret {
  width: 2px;
  height: 19px;
  background: var(--cyan);
  box-shadow: 0 0 8px rgba(89, 229, 255, 0.55);
  animation: smokeCaret 1.05s steps(1, end) infinite;
}

.search-hint {
  margin-left: auto;
  font-family: var(--font-body);
  font-size: 9px;
  letter-spacing: 0.02em;
  color: #6c8a80;
  white-space: nowrap;
}

.search-button {
  flex: none;
  width: 100px;
  height: 45px;
  display: grid;
  place-items: center;
  border-radius: 11px;
  background: linear-gradient(135deg, #8ff2ff, #4dd5ef);
  box-shadow: 0 0 22px rgba(89, 229, 255, 0.2), inset 0 1px 0 rgba(255, 255, 255, 0.5);
  font-size: 12.5px;
  font-weight: 700;
  letter-spacing: 0.04em;
  color: #061316;
  white-space: nowrap;
  transition: all 0.4s ease;
  animation: smokeButtonPulse 1.8s ease-in-out infinite;
}

.smoke-scene--step-1 .search-button {
  border: 1px solid rgba(89, 229, 255, 0.4);
  background: rgba(89, 229, 255, 0.1);
  box-shadow: 0 0 19px rgba(89, 229, 255, 0.08);
  color: var(--cyan);
  animation: none;
}

.smoke-scene--step-2 .search-button {
  border: 1px solid rgba(203, 255, 61, 0.33);
  background: rgba(203, 255, 61, 0.085);
  box-shadow: 0 0 19px rgba(203, 255, 61, 0.07);
  color: var(--lime);
  animation: none;
}

.search-trace {
  height: 18px;
  display: flex;
  align-items: center;
  gap: 7px;
  margin-top: 8px;
  font-family: var(--font-mono);
  font-size: 7.5px;
  letter-spacing: 0.025em;
  color: #829b8d;
  white-space: nowrap;
}

.search-trace__label {
  color: var(--cyan);
  font-weight: 500;
  letter-spacing: 0.1em;
}

.search-trace i {
  color: #4a6255;
  font-style: normal;
}

.result-list {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 5px;
  margin-top: 6px;
  overflow: hidden;
}

.result-row {
  height: 41px;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 0 11px 0 9px;
  border: 1px solid rgba(255, 255, 255, 0.07);
  border-radius: 9px;
  background: rgba(255, 255, 255, 0.026);
  opacity: 0.33;
  transform: translateY(7px);
  transition:
    opacity 0.55s ease,
    transform 0.55s cubic-bezier(0.16, 1, 0.3, 1),
    border-color 0.4s ease,
    background 0.4s ease;
  transition-delay: calc(var(--n) * 75ms);
}

.smoke-scene:not(.smoke-scene--step-0) .result-row {
  opacity: 1;
  transform: translateY(0);
}

.smoke-scene--step-2 .result-row {
  border-color: rgba(203, 255, 61, 0.33);
  background: rgba(203, 255, 61, 0.06);
}

.result-rank {
  width: 22px;
  flex: none;
  font-family: var(--font-display);
  font-size: 15px;
  font-weight: 600;
  color: #5e8c89;
}

.smoke-scene:not(.smoke-scene--step-0) .result-rank {
  color: var(--cyan);
}

.smoke-scene--step-2 .result-rank {
  color: var(--lime);
}

.result-main {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 1px;
}

.result-main strong {
  display: flex;
  align-items: center;
  gap: 6px;
  font-family: var(--font-display);
  font-size: 13.5px;
  font-weight: 600;
  letter-spacing: 0.025em;
  color: #deebdf;
}

.result-main span {
  display: block;
  font-family: var(--font-mono);
  font-size: 8.5px;
  color: #789589;
  white-space: nowrap;
}

.result-main em {
  padding: 2px 4px;
  border-radius: 3px;
  background: rgba(255, 255, 255, 0.065);
  font-family: var(--font-body);
  font-size: 8px;
  font-style: normal;
  font-weight: 400;
  letter-spacing: 0.03em;
  color: #91aa9b;
}

.result-check {
  flex: none;
  display: grid;
  place-items: center;
  width: 17px;
  height: 17px;
  border: 1px solid rgba(203, 255, 61, 0.28);
  border-radius: 50%;
  font-family: var(--font-mono);
  font-size: 10px;
  font-weight: 600;
  color: var(--lime);
  opacity: 0.25;
  transition: opacity 0.4s ease, background 0.4s ease, color 0.4s ease, transform 0.4s cubic-bezier(0.2, 1.4, 0.3, 1);
}

.smoke-scene--step-2 .result-check {
  opacity: 1;
  background: var(--lime);
  color: #07110a;
  transform: scale(1.08);
  box-shadow: 0 0 12px rgba(203, 255, 61, 0.23);
}

.result-scan {
  position: absolute;
  z-index: 4;
  left: 0;
  right: 0;
  top: 0;
  height: 2px;
  background: linear-gradient(90deg, transparent, #cff9ff 20%, var(--cyan) 55%, transparent);
  box-shadow: 0 0 15px 2px rgba(89, 229, 255, 0.28);
  opacity: 0;
  pointer-events: none;
}

.smoke-scene--step-1 .result-scan {
  animation: resultScan 1.4s ease-in-out 0.2s infinite;
}

.smoke-scene--step-2 .result-scan {
  background: linear-gradient(90deg, transparent, #efffc9 20%, var(--lime) 55%, transparent);
  box-shadow: 0 0 15px 2px rgba(203, 255, 61, 0.28);
  animation: resultScan 1.4s ease-in-out 0.2s infinite;
}

.extract-pane {
  padding: 13px 15px 11px;
  border: 1px solid rgba(255, 255, 255, 0.075);
  border-radius: 14px;
  background:
    radial-gradient(ellipse 85% 75% at 100% 0%, rgba(203, 255, 61, 0.055), transparent 72%),
    linear-gradient(140deg, rgba(16, 29, 22, 0.9), rgba(8, 15, 12, 0.84));
  transition: border-color 0.4s ease, box-shadow 0.4s ease;
}

.extract-pane::before {
  content: '';
  position: absolute;
  left: -23px;
  top: 50%;
  width: 15px;
  height: 15px;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
  border-right: 1px solid rgba(255, 255, 255, 0.1);
  transform: translateY(-50%) rotate(45deg);
  transition: border-color 0.4s ease, filter 0.4s ease, transform 0.45s cubic-bezier(0.2, 1.4, 0.3, 1);
}

.smoke-scene:not(.smoke-scene--step-0) .extract-pane::before {
  border-color: rgba(89, 229, 255, 0.55);
}

.smoke-scene--step-2 .extract-pane {
  border-color: rgba(203, 255, 61, 0.45);
  box-shadow: 0 0 34px rgba(203, 255, 61, 0.07), inset 0 1px 0 rgba(255, 255, 255, 0.045);
}

.smoke-scene--step-2 .extract-pane::before {
  border-color: var(--lime);
  filter: drop-shadow(0 0 5px rgba(203, 255, 61, 0.5));
  transform: translateY(-50%) translateX(3px) rotate(45deg);
}

.extract-pane__top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  font-family: var(--font-mono);
  font-size: 7.5px;
  letter-spacing: 0.11em;
  color: #93ac9a;
}

.extract-pane__top span:first-child {
  font-weight: 600;
  color: var(--lime);
}

.extract-pane__top span:last-child {
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 6.5px;
  color: #7c9485;
}

.extract-pane__top i {
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: var(--lime);
}

.extract-pane h3 {
  margin: 5px 0 9px;
  font-size: 24px;
  font-weight: 800;
  line-height: 1.15;
  letter-spacing: 0.01em;
  color: #f0f6ec;
}

.extract-list {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.extract-row {
  height: 35px;
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 0 9px;
  border: 1px solid rgba(255, 255, 255, 0.07);
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.026);
  font-family: var(--font-mono);
  font-size: 9px;
  color: #80998a;
  transition: border-color 0.4s ease, background 0.4s ease, color 0.4s ease;
  transition-delay: calc(var(--n) * 80ms);
}

.extract-row__no {
  color: #6e8b7f;
  font-size: 8px;
}

.extract-row__waiting {
  letter-spacing: 0.02em;
  color: #5e786b;
}

.extract-row__value {
  font-family: var(--font-body);
  font-size: 13px;
  font-weight: 500;
  letter-spacing: 0.06em;
  color: #e6f7d1;
}

.extract-row__value b {
  margin: 0 5px;
  font-family: var(--font-mono);
  font-weight: 400;
  color: var(--lime);
}

.extract-row__tick {
  margin-left: auto;
  font-family: var(--font-mono);
  font-size: 10px;
  font-weight: 600;
  color: var(--lime);
  opacity: 0;
  transform: scale(0.5);
  transition: opacity 0.4s ease, transform 0.4s cubic-bezier(0.2, 1.4, 0.3, 1);
  transition-delay: calc(0.25s + var(--n) * 100ms);
}

.smoke-scene--step-2 .extract-row {
  border-color: rgba(203, 255, 61, 0.3);
  background: rgba(203, 255, 61, 0.07);
  color: #dff5c1;
}

.smoke-scene--step-2 .extract-row__tick {
  opacity: 1;
  transform: scale(1);
}

.extract-foot {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: 10px;
  padding-top: 9px;
  border-top: 1px solid rgba(255, 255, 255, 0.075);
  font-family: var(--font-mono);
  font-size: 7.5px;
  letter-spacing: 0.025em;
  color: #8ca496;
}

.extract-foot span {
  display: flex;
  align-items: center;
  gap: 5px;
}

.extract-foot i {
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: #5e7a6c;
}

.smoke-scene--step-2 .extract-foot i {
  background: var(--lime);
  box-shadow: 0 0 7px rgba(203, 255, 61, 0.7);
}

.extract-foot strong {
  font-weight: 600;
  letter-spacing: 0.08em;
  color: #9bb6a5;
}

.smoke-scene--step-2 .extract-foot strong {
  color: var(--lime);
}

.smoke-scan {
  position: absolute;
  z-index: 5;
  left: 0;
  right: 0;
  top: 0;
  height: 1px;
  opacity: 0;
  pointer-events: none;
  background: linear-gradient(90deg, transparent, rgba(203, 255, 61, 0.74), transparent);
  box-shadow: 0 0 17px 2px rgba(203, 255, 61, 0.18);
}

.smoke-scene--step-2 .smoke-scan {
  animation: smokeFullScan 3.6s ease-in-out 0.4s infinite;
}

@keyframes smokeBrowserIn {
  from { opacity: 0; transform: translateY(27px) scale(0.985); filter: blur(4px); }
  to { opacity: 1; transform: translateY(0) scale(1); filter: blur(0); }
}

@keyframes smokeBlink {
  0%, 100% { opacity: 0.46; }
  50% { opacity: 1; }
}

@keyframes smokeCaret {
  0%, 45% { opacity: 1; }
  46%, 100% { opacity: 0; }
}

@keyframes smokeButtonPulse {
  0%, 100% { box-shadow: 0 0 19px rgba(89, 229, 255, 0.17), inset 0 1px 0 rgba(255, 255, 255, 0.5); }
  50% { box-shadow: 0 0 31px rgba(89, 229, 255, 0.32), inset 0 1px 0 rgba(255, 255, 255, 0.56); }
}

@keyframes resultScan {
  0% { top: 0; opacity: 0; }
  10% { opacity: 1; }
  75% { top: 100%; opacity: 0.9; }
  90%, 100% { top: 100%; opacity: 0; }
}

@keyframes smokeFullScan {
  0% { top: 44px; opacity: 0; }
  10% { opacity: 0.78; }
  79% { top: 335px; opacity: 0.62; }
  90%, 100% { top: 335px; opacity: 0; }
}

@media (prefers-reduced-motion: reduce) {
  .smoke-scene *, .smoke-scene *::before, .smoke-scene *::after {
    animation: none !important;
  }
}
</style>
