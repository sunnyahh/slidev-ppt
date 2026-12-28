<script setup lang="ts">
import AmbientBackdrop from './AmbientBackdrop.vue'
import CoverBrowser from './CoverBrowser.vue'
import DeckFooter from './DeckFooter.vue'
import DeckHeader from './DeckHeader.vue'

const agentLetters = ['A', 'g', 'e', 'n', 't']
const takeoverLetters = ['接', '管', '浏', '览', '器']
</script>

<template>
  <div class="cover-scene scene">
    <AmbientBackdrop variant="cover" />
    <span class="cover-watermark" aria-hidden="true">07</span>

    <DeckHeader />

    <main class="cover-copy">
      <div class="cover-kicker">
        <span class="cover-kicker__num">ISSUE 07</span>
        <span class="cover-kicker__rule" />
        <span>浏览器自动化 · 实战指南</span>
      </div>

      <h1 class="cover-title" aria-label="让 Agent 接管浏览器">
        <span class="title-line title-line--one" aria-hidden="true">
          <span
            class="cover-title__char title-cn title-cn--let"
            :style="{ '--i': 0, '--base': '0.14s' }"
          >让</span>
          <span class="agent-word">
            <span
              v-for="(letter, index) in agentLetters"
              :key="letter + index"
              class="cover-title__char agent-letter"
              :style="{ '--i': index + 1, '--base': '0.22s' }"
            >{{ letter }}</span>
          </span>
        </span>

        <span class="title-line title-line--two" aria-hidden="true">
          <span
            v-for="(letter, index) in takeoverLetters"
            :key="letter"
            class="cover-title__char title-cn"
            :class="{ 'title-cn--soft': index >= 2 }"
            :style="{ '--i': index + 2, '--base': '0.36s' }"
          >{{ letter }}</span>
          <span class="title-caret" />
        </span>

        <svg class="title-scribble" viewBox="0 0 548 26" fill="none" aria-hidden="true">
          <path
            class="title-scribble__ghost"
            d="M4 15.5C110 7.5 214 19.5 326 11.5C402 6 479 9.5 542 7.5"
            pathLength="1"
          />
          <path
            class="title-scribble__ink"
            d="M4 15.5C110 7.5 214 19.5 326 11.5C402 6 479 9.5 542 7.5"
            pathLength="1"
          />
          <path
            class="title-scribble__tick"
            d="M433 20.5C454 20 472 19 493 18.5"
            pathLength="1"
          />
        </svg>
      </h1>

      <p class="cover-lede">
        像真人一样，打开网页、点击、填写、上传。
      </p>

      <div class="cover-chips">
        <span class="chip chip--lime"><i />PLAYWRIGHT MCP</span>
        <span class="chip">官方浏览器扩展</span>
        <span class="chip">Chrome / Edge 登录态直连</span>
      </div>
    </main>

    <div class="cover-visual">
      <CoverBrowser />
    </div>

    <DeckFooter page="01" section="PLAYWRIGHT MCP / 浏览器自动化" meta="OPENING / 让 AGENT 接管浏览器" />
  </div>
</template>

<style scoped>
.cover-scene {
  position: relative;
  width: 1280px;
  height: 720px;
  overflow: hidden;
  background: var(--ink);
  color: var(--paper);
  font-family: var(--font-body);
}

.cover-watermark {
  position: absolute;
  z-index: 1;
  left: 5px;
  bottom: -168px;
  font-family: var(--font-display);
  font-size: 480px;
  font-weight: 700;
  line-height: 1;
  letter-spacing: -0.11em;
  color: transparent;
  -webkit-text-stroke: 1px rgba(203, 255, 61, 0.13);
  opacity: 0.8;
  pointer-events: none;
  mask-image: linear-gradient(to top, #000 30%, transparent 88%);
  animation: watermarkIn 1.5s ease 0.6s both;
}

.cover-copy {
  position: absolute;
  z-index: 10;
  top: 122px;
  left: 64px;
  width: 640px;
}

.cover-kicker {
  display: flex;
  align-items: center;
  gap: 11px;
  margin-left: 4px;
  margin-bottom: 21px;
  font-family: var(--font-body);
  font-size: 12px;
  font-weight: 500;
  letter-spacing: 0.16em;
  color: #bacdbf;
  animation: kickerIn 0.85s cubic-bezier(0.16, 1, 0.3, 1) 0.12s both;
}

.cover-kicker__num {
  padding: 4px 8px 3px;
  border: 1px solid rgba(203, 255, 61, 0.36);
  border-radius: 4px;
  background: rgba(203, 255, 61, 0.065);
  font-family: var(--font-mono);
  font-size: 9px;
  font-weight: 500;
  line-height: 1;
  letter-spacing: 0.12em;
  color: var(--lime);
}

.cover-kicker__rule {
  width: 37px;
  height: 1px;
  background: linear-gradient(90deg, rgba(203, 255, 61, 0.74), rgba(203, 255, 61, 0.08));
}

.cover-title {
  position: relative;
  width: 640px;
  margin: 0 0 0 -5px;
  font-weight: 900;
  font-size: 112px;
  line-height: 0.93;
  letter-spacing: -0.02em;
}

.title-line {
  display: flex;
  align-items: baseline;
  white-space: nowrap;
}

.title-line--one {
  height: 0.99em;
  gap: 0.14em;
}

.title-line--two {
  height: 1.01em;
  margin-top: -0.015em;
  letter-spacing: -0.025em;
}

.cover-title__char {
  display: inline-block;
  transform-origin: 0% 100%;
  will-change: transform, opacity, filter;
  animation: charIn 0.95s cubic-bezier(0.16, 1, 0.3, 1) both;
  animation-delay: calc(var(--base, 0.2s) + var(--i, 0) * 55ms);
}

.title-cn {
  font-family: var(--font-body);
  font-weight: 900;
  color: #f2f7ee;
}

.title-cn--let {
  color: #f2f7ee;
}

.title-cn--soft {
  color: #e9f4e7;
}

.agent-word {
  display: inline-flex;
  align-items: baseline;
  margin-left: -0.015em;
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 1.045em;
  line-height: 0.84;
  letter-spacing: -0.07em;
  color: transparent;
  background: linear-gradient(110deg, #f1ffd5 0%, #d6ff53 28%, #9eff9e 58%, #50e4ff 100%);
  background-size: 210% auto;
  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  filter: drop-shadow(0 0 24px rgba(203, 255, 61, 0.16));
  animation: agentShimmer 6s ease-in-out 1.4s infinite alternate;
}

.agent-letter {
  padding-right: 0.045em;
  margin-right: -0.045em;
}

.title-caret {
  display: inline-block;
  align-self: flex-end;
  width: 0.105em;
  height: 0.76em;
  margin-left: 0.07em;
  margin-bottom: 0.105em;
  border-radius: 2px;
  background: var(--lime);
  box-shadow: 0 0 22px rgba(203, 255, 61, 0.36);
  opacity: 0;
  animation: caretBlink 1.05s steps(1, end) 1.6s infinite;
}

.title-scribble {
  position: absolute;
  left: 2px;
  bottom: -11px;
  width: 548px;
  height: 26px;
  overflow: visible;
  pointer-events: none;
  filter: drop-shadow(0 0 8px rgba(203, 255, 61, 0.24));
}

.title-scribble path {
  fill: none;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-dasharray: 1;
  stroke-dashoffset: 1;
}

.title-scribble__ghost {
  stroke: rgba(203, 255, 61, 0.15);
  stroke-width: 9;
  animation: scribbleDraw 1.05s cubic-bezier(0.65, 0, 0.35, 1) 1.12s forwards;
}

.title-scribble__ink {
  stroke: var(--lime);
  stroke-width: 3.2;
  animation: scribbleDraw 1.05s cubic-bezier(0.65, 0, 0.35, 1) 1.1s forwards;
}

.title-scribble__tick {
  stroke: rgba(203, 255, 61, 0.68);
  stroke-width: 2.2;
  animation: scribbleDraw 0.6s cubic-bezier(0.65, 0, 0.35, 1) 1.95s forwards;
}

.cover-lede {
  margin: 33px 0 0 3px;
  font-family: var(--font-body);
  font-size: 21px;
  font-weight: 500;
  line-height: 1.5;
  letter-spacing: 0.026em;
  color: #cbd9ce;
  animation: ledeIn 0.9s cubic-bezier(0.16, 1, 0.3, 1) 1s both;
}

.cover-chips {
  display: flex;
  align-items: center;
  gap: 9px;
  margin: 19px 0 0 3px;
}

.chip {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  height: 30px;
  padding: 0 12px;
  border: 1px solid rgba(232, 250, 225, 0.13);
  border-radius: 999px;
  background: rgba(14, 25, 19, 0.5);
  font-family: var(--font-body);
  font-size: 11.5px;
  font-weight: 500;
  letter-spacing: 0.035em;
  color: #b2c5b7;
  white-space: nowrap;
  backdrop-filter: blur(6px);
  animation: chipIn 0.8s cubic-bezier(0.16, 1, 0.3, 1) both;
}

.chip:nth-child(1) {
  animation-delay: 1.25s;
}

.chip:nth-child(2) {
  animation-delay: 1.34s;
}

.chip:nth-child(3) {
  animation-delay: 1.43s;
}

.chip--lime {
  border-color: rgba(203, 255, 61, 0.33);
  background: rgba(203, 255, 61, 0.075);
  font-family: var(--font-mono);
  font-size: 9.5px;
  font-weight: 500;
  letter-spacing: 0.095em;
  color: #e4ffac;
}

.chip--lime i {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--lime);
  box-shadow: 0 0 8px rgba(203, 255, 61, 0.82);
  animation: dotPulse 1.6s ease-in-out infinite;
}

.cover-visual {
  position: absolute;
  z-index: 5;
  top: 92px;
  left: 640px;
  width: 600px;
  height: 552px;
}

@keyframes watermarkIn {
  from { opacity: 0; transform: translateY(30px); }
  to { opacity: 0.8; transform: translateY(0); }
}

@keyframes kickerIn {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes charIn {
  from { opacity: 0; transform: translateY(0.52em) rotate(5deg) scale(0.94); filter: blur(7px); }
  to { opacity: 1; transform: translateY(0) rotate(0) scale(1); filter: blur(0); }
}

@keyframes agentShimmer {
  from { background-position: 0% 50%; }
  to { background-position: 100% 50%; }
}

@keyframes scribbleDraw {
  to { stroke-dashoffset: 0; }
}

@keyframes caretBlink {
  0%, 48% { opacity: 1; }
  49%, 100% { opacity: 0; }
}

@keyframes ledeIn {
  from { opacity: 0; transform: translateY(16px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes chipIn {
  from { opacity: 0; transform: translateY(12px) scale(0.94); }
  to { opacity: 1; transform: translateY(0) scale(1); }
}

@keyframes dotPulse {
  0%, 100% { opacity: 0.5; transform: scale(0.85); }
  50% { opacity: 1; transform: scale(1); }
}

@media (prefers-reduced-motion: reduce) {
  .cover-scene *,
  .cover-scene *::before,
  .cover-scene *::after {
    animation: none !important;
  }

  .title-scribble path {
    stroke-dashoffset: 0;
  }

  .title-caret {
    opacity: 1;
  }
}
</style>
