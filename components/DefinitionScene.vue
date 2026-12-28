<script setup lang="ts">
import AgentFlow from './AgentFlow.vue'
import AmbientBackdrop from './AmbientBackdrop.vue'
import DeckFooter from './DeckFooter.vue'
import DeckHeader from './DeckHeader.vue'
</script>

<template>
  <div class="definition-scene scene">
    <AmbientBackdrop variant="bridge" />
    <span class="definition-watermark" aria-hidden="true">MCP</span>

    <DeckHeader />

    <section class="definition-head">
      <div class="definition-kicker">
        <span class="definition-kicker__num">01</span>
        <span class="definition-kicker__cn">先搞懂它是什么</span>
        <span class="definition-kicker__en">WHAT IS PLAYWRIGHT MCP?</span>
        <span class="definition-kicker__rule" aria-hidden="true" />
      </div>
      <h1 class="definition-title" aria-label="给 Agent 一双手">
        <span class="definition-title__chunk definition-title__give" aria-hidden="true">给</span>
        <span class="definition-title__chunk definition-title__agent" aria-hidden="true">Agent</span>
        <span class="definition-title__chunk definition-title__accent" aria-hidden="true">一双手</span>
      </h1>
    </section>

    <aside class="definition-note">
      <div class="definition-note__label">
        <span>PLAYWRIGHT MCP</span>
        <i />
        <span>一句话说清</span>
      </div>
      <p>
        <strong>Playwright MCP</strong> 通过 <em>MCP 接口</em>，把浏览器操作能力接给 <em>Agent</em>。
      </p>
    </aside>

    <AgentFlow :step="$clicks" />

    <DeckFooter page="02" section="先搞懂它是什么 / PLAYWRIGHT MCP" meta="THE IDEA / 给 AGENT 一双手" />
  </div>
</template>

<style scoped>
.definition-scene {
  position: relative;
  width: 1280px;
  height: 720px;
  overflow: hidden;
  background: var(--ink);
  color: var(--paper);
  font-family: var(--font-body);
}

.definition-watermark {
  position: absolute;
  z-index: 1;
  right: -24px;
  top: 260px;
  font-family: var(--font-display);
  font-size: 356px;
  font-weight: 700;
  line-height: 1;
  letter-spacing: -0.085em;
  color: transparent;
  -webkit-text-stroke: 1px rgba(89, 229, 255, 0.07);
  mask-image: linear-gradient(110deg, transparent 15%, #000 72%, transparent 100%);
  pointer-events: none;
  animation: watermarkIn 1.4s ease 0.55s both;
}

.definition-head {
  position: absolute;
  z-index: 10;
  top: 107px;
  left: 64px;
}

.definition-kicker {
  display: flex;
  align-items: center;
  gap: 10px;
  height: 22px;
  margin-bottom: 20px;
  font-family: var(--font-mono);
  font-size: 9.5px;
  font-weight: 500;
  letter-spacing: 0.12em;
  color: #9bb0a2;
  animation: kickerIn 0.85s cubic-bezier(0.16, 1, 0.3, 1) 0.08s both;
}

.definition-kicker__num {
  padding: 4px 7px 3px;
  border: 1px solid rgba(203, 255, 61, 0.4);
  border-radius: 4px;
  background: rgba(203, 255, 61, 0.07);
  font-size: 9px;
  line-height: 1;
  color: var(--lime);
}

.definition-kicker__cn {
  font-family: var(--font-body);
  font-size: 13px;
  letter-spacing: 0.08em;
  color: #d1e0d4;
}

.definition-kicker__en {
  color: #7c9585;
  font-size: 8.5px;
  letter-spacing: 0.14em;
}

.definition-kicker__rule {
  width: 52px;
  height: 1px;
  margin-left: 2px;
  background: linear-gradient(90deg, rgba(203, 255, 61, 0.65), transparent);
}

.definition-title {
  display: flex;
  align-items: baseline;
  gap: 0.14em;
  margin: 0;
  font-size: 94px;
  font-weight: 900;
  line-height: 1.05;
  letter-spacing: -0.035em;
  white-space: nowrap;
}

.definition-title__chunk {
  display: inline-block;
  will-change: transform, opacity, filter;
  animation: titleChunkIn 0.95s cubic-bezier(0.16, 1, 0.3, 1) both;
}

.definition-title__give {
  color: #f1f7ed;
  animation-delay: 0.13s;
}

.definition-title__agent {
  padding-right: 0.04em;
  font-family: var(--font-display);
  font-size: 1.035em;
  font-weight: 700;
  letter-spacing: -0.065em;
  color: transparent;
  background: linear-gradient(110deg, #eaffc8 0%, #d0ff53 32%, #85f3ff 100%);
  background-size: 210% auto;
  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  filter: drop-shadow(0 0 24px rgba(89, 229, 255, 0.14));
  animation-delay: 0.23s, 1.4s;
  animation-name: titleChunkIn, agentShimmer;
  animation-duration: 0.95s, 6s;
  animation-timing-function: cubic-bezier(0.16, 1, 0.3, 1), ease-in-out;
  animation-iteration-count: 1, infinite;
  animation-direction: normal, alternate;
  animation-fill-mode: both, none;
}

.definition-title__accent {
  color: var(--lime);
  text-shadow: 0 0 34px rgba(203, 255, 61, 0.19);
  animation-delay: 0.34s;
}

.definition-note {
  position: absolute;
  z-index: 10;
  top: 138px;
  left: 844px;
  width: 372px;
  padding: 2px 0 4px 23px;
  animation: noteIn 0.9s cubic-bezier(0.16, 1, 0.3, 1) 0.5s both;
}

.definition-note::before {
  content: '';
  position: absolute;
  left: 0;
  top: 1px;
  bottom: 2px;
  width: 2px;
  border-radius: 2px;
  background: linear-gradient(180deg, var(--cyan), var(--lime));
  box-shadow: 0 0 14px rgba(89, 229, 255, 0.23);
}

.definition-note__label {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 11px;
  font-family: var(--font-mono);
  font-size: 8.5px;
  font-weight: 500;
  letter-spacing: 0.13em;
  color: #859f90;
}

.definition-note__label span:first-child {
  color: var(--lime);
}

.definition-note__label i {
  width: 18px;
  height: 1px;
  background: rgba(203, 255, 61, 0.38);
}

.definition-note__label span:last-child {
  font-family: var(--font-body);
  letter-spacing: 0.09em;
}

.definition-note p {
  margin: 0;
  font-family: var(--font-body);
  font-size: 17.5px;
  font-weight: 450;
  line-height: 1.78;
  letter-spacing: 0.012em;
  color: #c0d2c5;
}

.definition-note strong {
  font-family: var(--font-display);
  font-size: 0.97em;
  font-weight: 650;
  letter-spacing: -0.01em;
  color: #eff8eb;
}

.definition-note em {
  font-style: normal;
  font-weight: 650;
  color: var(--lime-soft);
}

@keyframes watermarkIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes kickerIn {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes titleChunkIn {
  from { opacity: 0; transform: translateY(36px) rotate(2.5deg); filter: blur(7px); }
  to { opacity: 1; transform: translateY(0) rotate(0); filter: blur(0); }
}

@keyframes agentShimmer {
  from { background-position: 0% 50%; }
  to { background-position: 100% 50%; }
}

@keyframes noteIn {
  from { opacity: 0; transform: translateY(17px); }
  to { opacity: 1; transform: translateY(0); }
}

@media (prefers-reduced-motion: reduce) {
  .definition-scene *,
  .definition-scene *::before,
  .definition-scene *::after {
    animation: none !important;
  }
}
</style>
