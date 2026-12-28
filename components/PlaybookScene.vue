<script setup lang="ts">
import AmbientBackdrop from './AmbientBackdrop.vue'
import DeckFooter from './DeckFooter.vue'
import DeckHeader from './DeckHeader.vue'
import SlideHeading from './SlideHeading.vue'
</script>

<template>
  <div class="playbook-scene scene">
    <AmbientBackdrop variant="bridge" />
    <DeckHeader />

    <SlideHeading index="PLAYBOOK" eyebrow="带走一张行动清单" latin="HOW TO WRITE A GOOD PROMPT" size="lg">
      好指令，<span class="hl-lime">长什么样？</span>
      <template #lede>
        先用「用 Playwright MCP」锁定工具，再把下面四件事说清楚。
      </template>
    </SlideHeading>

    <div class="playbook-tool">
      <span class="playbook-tool__label">+ TOOL</span>
      <span>先告诉它</span>
      <strong>用 playwright-mcp</strong>
      <i />
    </div>

    <div class="playbook-cards">
      <article class="play-card play-card--cyan" style="--i: 0">
        <div class="play-card__head">
          <span class="play-card__no">01</span>
          <span class="play-card__en">GOAL</span>
          <span class="play-card__icon">
            <svg viewBox="0 0 24 24" width="21" height="21" fill="none" stroke="currentColor" stroke-width="1.45" stroke-linecap="round">
              <circle cx="12" cy="12" r="7.8" />
              <circle cx="12" cy="12" r="3.2" />
              <path d="M12 1.8v4M12 18.2v4M1.8 12h4M18.2 12h4" />
            </svg>
          </span>
        </div>
        <h2>目标</h2>
        <p>一句话说清：最终要完成什么。</p>
        <div class="play-card__example">
          <small>EXAMPLE</small>
          <span>“帮我打开 LeetCode，<mark>帮我通过</mark> Hot 100 第 2 题。”</span>
        </div>
        <span class="play-card__sweep" />
      </article>

      <article class="play-card play-card--lime" style="--i: 1">
        <div class="play-card__head">
          <span class="play-card__no">02</span>
          <span class="play-card__en">SCOPE</span>
          <span class="play-card__icon">
            <svg viewBox="0 0 24 24" width="21" height="21" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
              <path d="M8 4H4v4M16 4h4v4M20 16v4h-4M8 20H4v-4" />
              <path d="M9 9h6v6H9z" />
            </svg>
          </span>
        </div>
        <h2>范围</h2>
        <p>说清边界：几条、几页、哪些账号。</p>
        <div class="play-card__example">
          <small>EXAMPLE</small>
          <span>“先检查<mark>前 20 个账号</mark>；从首页开始，采集<mark>前 2 页，共 40 本</mark>。”</span>
        </div>
        <span class="play-card__sweep" />
      </article>

      <article class="play-card play-card--amber" style="--i: 2">
        <div class="play-card__head">
          <span class="play-card__no">03</span>
          <span class="play-card__en">FORMAT</span>
          <span class="play-card__icon">
            <svg viewBox="0 0 24 24" width="21" height="21" fill="none" stroke="currentColor" stroke-width="1.45" stroke-linecap="round" stroke-linejoin="round">
              <path d="M8.2 4.2c-2 0-3 1.1-3 3v2.7c0 1.4-.8 2.1-2.1 2.1 1.3 0 2.1.7 2.1 2.1v2.7c0 1.9 1 3 3 3M15.8 4.2c2 0 3 1.1 3 3v2.7c0 1.4.8 2.1 2.1 2.1-1.3 0-2.1.7-2.1 2.1v2.7c0 1.9-1 3-3 3" />
              <path d="M9.5 12h5" />
            </svg>
          </span>
        </div>
        <h2>规则与格式</h2>
        <p>字段、格式、输出位置，都写具体。</p>
        <div class="play-card__example">
          <small>EXAMPLE</small>
          <span>“读取完整书名、英镑价格、库存数量、详情链接，整理成表格，保存为 <mark>书籍汇总.md</mark>。”</span>
        </div>
        <span class="play-card__sweep" />
      </article>

      <article class="play-card play-card--coral" style="--i: 3">
        <div class="play-card__head">
          <span class="play-card__no">04</span>
          <span class="play-card__en">BOUNDARY</span>
          <span class="play-card__icon">
            <svg viewBox="0 0 24 24" width="21" height="21" fill="none" stroke="currentColor" stroke-width="1.45" stroke-linecap="round" stroke-linejoin="round">
              <path d="M12 2.8 19.2 5.7v5.6c0 4.6-2.8 7.9-7.2 10.1-4.4-2.2-7.2-5.5-7.2-10.1V5.7z" />
              <path d="M12 8.2v4.5M12 15.8v.3" />
            </svg>
          </span>
        </div>
        <h2>边界</h2>
        <p>什么不能做，什么时候先停下来问你。</p>
        <div class="play-card__example">
          <small>EXAMPLE</small>
          <span>“<mark>我确认后再取关</mark>；不要改游戏代码，失败先重试，卡住就告诉我哪一关。”</span>
        </div>
        <span class="play-card__sweep" />
      </article>
    </div>

    <DeckFooter page="14" section="行动清单 / 把需求说具体" meta="GOAL · SCOPE · FORMAT · BOUNDARY" />
  </div>
</template>

<style scoped>
.playbook-scene {
  font-family: var(--font-body);
}

.playbook-tool {
  position: absolute;
  z-index: 14;
  top: 117px;
  right: 64px;
  height: 36px;
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 0 11px 0 7px;
  border: 1px solid rgba(89, 229, 255, 0.26);
  border-radius: 8px;
  background: rgba(10, 24, 21, 0.65);
  box-shadow: 0 12px 28px rgba(0, 0, 0, 0.2), inset 0 1px 0 rgba(255, 255, 255, 0.04);
  font-family: var(--font-mono);
  font-size: 8.5px;
  letter-spacing: 0.04em;
  color: #8da798;
  white-space: nowrap;
  animation: toolIn 0.85s cubic-bezier(0.16, 1, 0.3, 1) 0.4s both;
}

.playbook-tool__label {
  padding: 4px 6px;
  border-radius: 4px;
  background: rgba(89, 229, 255, 0.1);
  font-size: 7.5px;
  font-weight: 600;
  letter-spacing: 0.09em;
  color: var(--cyan);
}

.playbook-tool strong {
  font-family: var(--font-mono);
  font-size: 9px;
  font-weight: 500;
  color: #dffaff;
}

.playbook-tool i {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--lime);
  box-shadow: 0 0 7px rgba(203, 255, 61, 0.8);
  animation: toolDot 1.6s ease-in-out infinite;
}

.playbook-cards {
  position: absolute;
  z-index: 8;
  top: 295px;
  left: 64px;
  width: 1152px;
  height: 345px;
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 13px;
}

.play-card {
  --accent: var(--cyan);
  --accent-rgb: 89, 229, 255;
  position: relative;
  height: 345px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  padding: 18px 17px 15px;
  border: 1px solid rgba(232, 250, 225, 0.09);
  border-radius: 18px;
  background:
    radial-gradient(ellipse 95% 72% at 100% 0%, rgba(var(--accent-rgb), 0.12), transparent 72%),
    linear-gradient(155deg, rgba(17, 31, 23, 0.9), rgba(7, 14, 11, 0.92));
  box-shadow: 0 27px 52px rgba(0, 0, 0, 0.29), inset 0 1px 0 rgba(255, 255, 255, 0.055);
  backdrop-filter: blur(8px);
  opacity: 0;
  transform: translateY(24px);
  animation: playCardIn 0.85s cubic-bezier(0.16, 1, 0.3, 1) both;
  animation-delay: calc(0.32s + var(--i) * 0.1s);
  transition: border-color 0.4s ease, box-shadow 0.4s ease;
}

.play-card--lime {
  --accent: var(--lime);
  --accent-rgb: 203, 255, 61;
}

.play-card--amber {
  --accent: #ffc857;
  --accent-rgb: 255, 200, 87;
}

.play-card--coral {
  --accent: var(--coral);
  --accent-rgb: 255, 139, 104;
}

.play-card::before {
  content: '';
  position: absolute;
  left: 18px;
  top: 0;
  width: 48px;
  height: 2px;
  background: var(--accent);
  box-shadow: 0 0 13px rgba(var(--accent-rgb), 0.52);
  transition: width 0.55s cubic-bezier(0.16, 1, 0.3, 1);
  animation: cardLine 4.5s ease-in-out infinite alternate;
  animation-delay: calc(var(--i) * 0.55s);
}

.play-card__head {
  display: flex;
  align-items: center;
  gap: 8px;
  height: 25px;
  font-family: var(--font-mono);
  font-size: 8px;
  font-weight: 600;
  letter-spacing: 0.11em;
  color: var(--accent);
}

.play-card__no {
  display: inline-grid;
  place-items: center;
  width: 21px;
  height: 21px;
  border: 1px solid rgba(var(--accent-rgb), 0.4);
  border-radius: 5px;
  background: rgba(var(--accent-rgb), 0.075);
  font-size: 7.5px;
  font-weight: 500;
}

.play-card__en {
  color: var(--accent);
  opacity: 0.9;
}

.play-card__icon {
  width: 33px;
  height: 33px;
  display: grid;
  place-items: center;
  margin-left: auto;
  border: 1px solid rgba(var(--accent-rgb), 0.23);
  border-radius: 9px;
  background: rgba(var(--accent-rgb), 0.065);
  color: var(--accent);
}

.play-card h2 {
  margin: 16px 0 0;
  font-size: 32px;
  font-weight: 850;
  line-height: 1.18;
  letter-spacing: 0.015em;
  color: #f0f6ec;
}

.play-card--amber h2 {
  font-size: 30px;
}

.play-card p {
  margin: 8px 0 0;
  font-size: 12.5px;
  font-weight: 450;
  line-height: 1.6;
  letter-spacing: 0.015em;
  color: #a7bbae;
}

.play-card__example {
  min-height: 112px;
  margin-top: auto;
  padding: 10px 10px 11px;
  border: 1px solid rgba(var(--accent-rgb), 0.2);
  border-radius: 10px;
  background: rgba(var(--accent-rgb), 0.052);
  transition: border-color 0.4s ease, background 0.4s ease;
}

.play-card__example small {
  display: block;
  margin-bottom: 5px;
  font-family: var(--font-mono);
  font-size: 6.5px;
  font-weight: 500;
  letter-spacing: 0.12em;
  color: var(--accent);
  opacity: 0.8;
}

.play-card__example > span {
  display: block;
  font-family: var(--font-body);
  font-size: 11.5px;
  font-weight: 450;
  line-height: 1.7;
  letter-spacing: 0.012em;
  color: #c6d8ca;
}

.play-card__example mark {
  padding: 0 1px;
  border-radius: 2px;
  background: rgba(var(--accent-rgb), 0.14);
  color: #f3fce9;
  white-space: nowrap;
}

.play-card__sweep {
  position: absolute;
  z-index: 3;
  inset: 0;
  pointer-events: none;
  background: linear-gradient(112deg, transparent 34%, rgba(var(--accent-rgb), 0.115) 50%, transparent 66%);
  opacity: 0;
  transform: translateX(-120%);
  animation: playSweep 4.6s cubic-bezier(0.2, 0.5, 0.3, 1) infinite;
  animation-delay: calc(1.2s + var(--i) * 0.38s);
}

@keyframes playCardIn {
  from { opacity: 0; transform: translateY(24px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes cardLine {
  from { width: 48px; }
  to { width: calc(100% - 36px); }
}

@keyframes playSweep {
  0% { transform: translateX(-120%); opacity: 0; }
  7% { opacity: 0.8; }
  23%, 100% { transform: translateX(120%); opacity: 0; }
}

@keyframes toolIn {
  from { opacity: 0; transform: translateY(-9px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes toolDot {
  0%, 100% { opacity: 0.4; transform: scale(0.8); }
  50% { opacity: 1; transform: scale(1.1); }
}

@media (prefers-reduced-motion: reduce) {
  .playbook-scene *, .playbook-scene *::before, .playbook-scene *::after {
    animation: none !important;
  }
  .play-card {
    opacity: 1;
    transform: none;
  }
}
</style>
