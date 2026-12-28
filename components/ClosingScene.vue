<script setup lang="ts">
import AmbientBackdrop from './AmbientBackdrop.vue'
import DeckFooter from './DeckFooter.vue'
import DeckHeader from './DeckHeader.vue'

const rotatingPrompts = [
  '帮我搜索一次「AI Agent」，整理前 3 条结果的标题和链接。',
  '帮我打开 LeetCode Hot 100 第 2 题，试着帮我通过。',
  '先检查我的 B 站关注列表前 20 个账号，我确认后再取关。',
  '把 Books to Scrape 前 2 页整理成表格，保存为 书籍汇总.md。',
]

const starters = ['搜一次', '过一题', '清关注', '采两页']
</script>

<template>
  <div class="closing-scene scene">
    <AmbientBackdrop variant="cover" />
    <DeckHeader />

    <div class="closing-kicker">
      <span class="closing-kicker__index">END / YOUR TURN</span>
      <span class="closing-kicker__cn">现在，轮到你</span>
      <span class="closing-kicker__en">WRITE YOUR FIRST PROMPT</span>
      <span class="closing-kicker__rule" />
    </div>

    <h1 class="closing-title" aria-label="浏览器已接管，轮到你开口">
      <span class="closing-title__line closing-title__line--one">浏览器已接管。</span>
      <span class="closing-title__line closing-title__line--two">轮到你开口。<i class="closing-title__caret" /></span>
    </h1>

    <p class="closing-lede">
      先挑一个低风险的小任务，把刚才的公式写成<strong>你的第一条指令</strong>。
    </p>

    <div class="turn-orb" aria-hidden="true">
      <div class="turn-orb__halo" />
      <div class="turn-orb__ticks" />
      <div class="turn-orb__orbit turn-orb__orbit--one" />
      <div class="turn-orb__orbit turn-orb__orbit--two" />
      <span class="turn-orb__sat turn-orb__sat--one" />
      <span class="turn-orb__sat turn-orb__sat--two" />
      <div class="turn-orb__core">
        <span class="turn-orb__prompt">›</span>
        <i class="turn-orb__cursor" />
      </div>
      <span class="turn-orb__tag turn-orb__tag--top">AWAITING INPUT</span>
      <span class="turn-orb__tag turn-orb__tag--bottom">YOUR MOVE →</span>
    </div>

    <section class="closing-console">
      <div class="closing-console__top">
        <span><i /> NEW TASK <em>/</em> 现在，写下你的第一条指令</span>
        <span class="closing-console__state">AGENT IS LISTENING <b /></span>
      </div>
      <div class="closing-console__body">
        <span class="closing-console__prompt">❯</span>
        <span class="closing-console__prefix">用 Playwright MCP，</span>
        <span class="closing-reel">
          <span class="closing-reel__track">
            <span v-for="(prompt, index) in [...rotatingPrompts, rotatingPrompts[0]]" :key="index" :class="{ 'closing-reel__first': index === 0 }">{{ prompt }}</span>
          </span>
        </span>
        <span class="closing-send">发送 <b>↵</b></span>
      </div>
      <div class="closing-starters">
        <span class="closing-starters__label">STARTERS</span>
        <span v-for="(starter, index) in starters" :key="starter" :style="{ '--i': index }">{{ starter }}</span>
        <small>选一个，从少量开始。</small>
      </div>
      <div class="closing-console__scan" />
    </section>

    <DeckFooter page="15" section="结束 / Now it's your turn" meta="ISSUE 07 / 让 AGENT 自动化操作浏览器" />
  </div>
</template>

<style scoped>
.closing-scene {
  font-family: var(--font-body);
}

.closing-kicker {
  position: absolute;
  z-index: 10;
  top: 103px;
  left: 64px;
  display: flex;
  align-items: center;
  gap: 10px;
  height: 23px;
  font-family: var(--font-mono);
  font-size: 9px;
  font-weight: 500;
  letter-spacing: 0.11em;
  color: #9bb0a2;
  animation: closingKickerIn 0.8s cubic-bezier(0.16, 1, 0.3, 1) 0.06s both;
}

.closing-kicker__index {
  display: inline-flex;
  align-items: center;
  height: 21px;
  padding: 0 8px 1px;
  border: 1px solid rgba(203, 255, 61, 0.4);
  border-radius: 4px;
  background: rgba(203, 255, 61, 0.07);
  font-size: 8px;
  color: var(--lime);
}

.closing-kicker__cn {
  font-family: var(--font-body);
  font-size: 13px;
  font-weight: 550;
  letter-spacing: 0.08em;
  color: #d1e0d4;
}

.closing-kicker__en {
  font-size: 8px;
  letter-spacing: 0.14em;
  color: #7c9585;
}

.closing-kicker__rule {
  width: 48px;
  height: 1px;
  margin-left: 1px;
  background: linear-gradient(90deg, rgba(203, 255, 61, 0.65), transparent);
}

.closing-title {
  position: absolute;
  z-index: 10;
  top: 155px;
  left: 60px;
  margin: 0;
  font-size: 108px;
  font-weight: 900;
  line-height: 1.09;
  letter-spacing: -0.045em;
  color: #f2f7ee;
  white-space: nowrap;
}

.closing-title__line {
  display: block;
  animation: closingTitleIn 0.95s cubic-bezier(0.16, 1, 0.3, 1) both;
}

.closing-title__line--one {
  animation-delay: 0.14s;
}

.closing-title__line--two {
  color: transparent;
  background: linear-gradient(110deg, #edffc1 0%, #d2ff59 27%, #8dff93 57%, #4ce3ff 100%);
  background-size: 215% auto;
  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  animation: closingTitleIn 0.95s cubic-bezier(0.16, 1, 0.3, 1) 0.31s both, closingShimmer 6s ease-in-out 1.3s infinite alternate;
}

.closing-title__caret {
  display: inline-block;
  width: 0.105em;
  height: 0.73em;
  margin-left: 0.08em;
  vertical-align: -0.03em;
  border-radius: 2px;
  background: var(--lime);
  box-shadow: 0 0 23px rgba(203, 255, 61, 0.4);
  animation: closingCaret 1.05s steps(1, end) 1.4s infinite;
}

.closing-lede {
  position: absolute;
  z-index: 10;
  top: 412px;
  left: 66px;
  margin: 0;
  font-size: 19px;
  font-weight: 450;
  line-height: 1.6;
  letter-spacing: 0.022em;
  color: #aec3b5;
  animation: closingLedeIn 0.9s cubic-bezier(0.16, 1, 0.3, 1) 0.74s both;
}

.closing-lede strong {
  font-weight: 600;
  color: #eaf5e8;
}

.turn-orb {
  position: absolute;
  z-index: 6;
  top: 111px;
  left: 898px;
  width: 318px;
  height: 318px;
  animation: orbIn 1s cubic-bezier(0.16, 1, 0.3, 1) 0.35s both;
}

.turn-orb__halo {
  position: absolute;
  inset: 18px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(203, 255, 61, 0.2) 0%, rgba(89, 229, 255, 0.075) 37%, transparent 70%);
  filter: blur(13px);
  animation: orbHalo 4.7s ease-in-out infinite alternate;
}

.turn-orb__ticks {
  position: absolute;
  inset: 0;
  border-radius: 50%;
  background: repeating-conic-gradient(from 0deg, rgba(203, 255, 61, 0.5) 0deg 0.56deg, transparent 0.56deg 7.5deg);
  -webkit-mask: radial-gradient(farthest-side, transparent calc(100% - 11px), #000 calc(100% - 10px));
  mask: radial-gradient(farthest-side, transparent calc(100% - 11px), #000 calc(100% - 10px));
  opacity: 0.55;
  animation: orbSpin 80s linear infinite reverse;
}

.turn-orb__orbit {
  position: absolute;
  border-radius: 50%;
}

.turn-orb__orbit--one {
  inset: 25px;
  border: 1px dashed rgba(89, 229, 255, 0.24);
  animation: orbSpin 37s linear infinite;
}

.turn-orb__orbit--two {
  inset: 57px;
  border: 1px solid rgba(203, 255, 61, 0.22);
}

.turn-orb__orbit--two::before {
  content: '';
  position: absolute;
  left: 13%;
  top: 17%;
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--cyan);
  box-shadow: 0 0 11px rgba(89, 229, 255, 0.8);
}

.turn-orb__sat {
  position: absolute;
  left: 50%;
  top: 50%;
  border-radius: 50%;
  pointer-events: none;
}

.turn-orb__sat--one {
  width: 266px;
  height: 266px;
  margin: -133px;
  animation: orbSpin 21s linear infinite;
}

.turn-orb__sat--one::before {
  content: '';
  position: absolute;
  left: 50%;
  top: -4px;
  width: 8px;
  height: 8px;
  margin-left: -4px;
  border-radius: 50%;
  background: var(--lime);
  box-shadow: 0 0 14px 2px rgba(203, 255, 61, 0.56);
}

.turn-orb__sat--two {
  width: 204px;
  height: 204px;
  margin: -102px;
  animation: orbSpin 27s linear infinite reverse;
}

.turn-orb__sat--two::before {
  content: '';
  position: absolute;
  right: 14%;
  top: 10%;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--cyan);
  box-shadow: 0 0 11px 1px rgba(89, 229, 255, 0.66);
}

.turn-orb__core {
  position: absolute;
  z-index: 3;
  left: 50%;
  top: 50%;
  width: 151px;
  height: 151px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 3px;
  margin: -75.5px;
  border: 1.5px solid rgba(203, 255, 61, 0.64);
  border-radius: 50%;
  background:
    radial-gradient(circle at 35% 27%, rgba(224, 255, 148, 0.2), rgba(14, 31, 21, 0.96) 48%, rgba(5, 12, 9, 0.99) 100%);
  box-shadow: 0 0 0 8px rgba(203, 255, 61, 0.04), 0 0 0 1px rgba(255, 255, 255, 0.055), 0 0 48px rgba(203, 255, 61, 0.22), inset 0 1px 0 rgba(255, 255, 255, 0.14);
  animation: orbCore 4.8s ease-in-out infinite;
}

.turn-orb__prompt {
  margin-top: -13px;
  font-family: var(--font-mono);
  font-size: 80px;
  font-weight: 500;
  line-height: 1;
  color: var(--lime);
  text-shadow: 0 0 25px rgba(203, 255, 61, 0.32);
}

.turn-orb__cursor {
  width: 13px;
  height: 42px;
  margin-top: 29px;
  border-radius: 2px;
  background: var(--cyan);
  box-shadow: 0 0 17px rgba(89, 229, 255, 0.4);
  animation: closingCaret 1s steps(1, end) infinite;
}

.turn-orb__tag {
  position: absolute;
  z-index: 4;
  font-family: var(--font-mono);
  font-size: 7px;
  font-weight: 500;
  letter-spacing: 0.1em;
  color: #91aa9b;
  white-space: nowrap;
}

.turn-orb__tag--top {
  top: 24px;
  left: 50%;
  padding: 4px 7px;
  border: 1px solid rgba(89, 229, 255, 0.27);
  border-radius: 4px;
  background: #08110e;
  color: #9beaf7;
  transform: translateX(-50%);
}

.turn-orb__tag--bottom {
  bottom: 21px;
  left: 50%;
  color: var(--lime);
  transform: translateX(-50%);
}

.closing-console {
  position: absolute;
  z-index: 10;
  top: 460px;
  left: 64px;
  width: 1152px;
  height: 166px;
  overflow: hidden;
  border: 1px solid rgba(203, 255, 61, 0.3);
  border-radius: 21px;
  background:
    radial-gradient(ellipse 46% 90% at 94% 0%, rgba(203, 255, 61, 0.085), transparent 72%),
    linear-gradient(150deg, rgba(19, 34, 26, 0.95), rgba(8, 15, 12, 0.96));
  box-shadow: 0 30px 68px rgba(0, 0, 0, 0.38), 0 0 53px rgba(203, 255, 61, 0.055), inset 0 1px 0 rgba(255, 255, 255, 0.07);
  backdrop-filter: blur(8px);
  animation: consoleRise 0.95s cubic-bezier(0.16, 1, 0.3, 1) 0.56s both;
}

.closing-console::before {
  content: '';
  position: absolute;
  left: 24px;
  top: 0;
  width: 66px;
  height: 2px;
  background: var(--lime);
  box-shadow: 0 0 14px rgba(203, 255, 61, 0.55);
}

.closing-console__top {
  height: 35px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 0 22px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.065);
  background: rgba(255, 255, 255, 0.022);
  font-family: var(--font-mono);
  font-size: 8px;
  letter-spacing: 0.09em;
  color: #9bb1a3;
}

.closing-console__top > span:first-child {
  display: flex;
  align-items: center;
  gap: 7px;
}

.closing-console__top i {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--lime);
  box-shadow: 0 0 7px rgba(203, 255, 61, 0.8);
  animation: closingBlink 1.45s ease-in-out infinite;
}

.closing-console__top em {
  color: #4f695a;
  font-style: normal;
}

.closing-console__state {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 7px;
  letter-spacing: 0.11em;
  color: #99bfa0;
}

.closing-console__state b {
  width: 25px;
  height: 8px;
  display: inline-block;
  background: linear-gradient(90deg, transparent 0 7%, var(--lime) 7% 19%, transparent 19% 29%, var(--cyan) 29% 44%, transparent 44% 54%, var(--lime) 54% 67%, transparent 67% 77%, var(--lime) 77% 90%, transparent 90%);
  opacity: 0.72;
  animation: closingMeter 1.3s steps(3, end) infinite alternate;
}

.closing-console__body {
  height: 76px;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 0 21px 0 24px;
  font-size: 23px;
  font-weight: 550;
  letter-spacing: 0.005em;
  white-space: nowrap;
}

.closing-console__prompt {
  flex: none;
  font-family: var(--font-mono);
  font-size: 21px;
  font-weight: 700;
  color: var(--lime);
  text-shadow: 0 0 13px rgba(203, 255, 61, 0.4);
}

.closing-console__prefix {
  flex: none;
  color: #e8f3e7;
}

.closing-reel {
  flex: 1;
  min-width: 0;
  height: 43px;
  overflow: hidden;
  display: block;
  font-weight: 450;
  color: #a8e9e8;
}

.closing-reel__track {
  display: flex;
  flex-direction: column;
  transform: translateY(0);
  animation: reelScroll 18s cubic-bezier(0.16, 1, 0.3, 1) infinite;
}

.closing-reel__track > span {
  display: block;
  flex: none;
  height: 43px;
  overflow: hidden;
  text-overflow: ellipsis;
  line-height: 43px;
  font-size: 21px;
  letter-spacing: 0.01em;
  color: #a9e8ec;
  white-space: nowrap;
}

.closing-send {
  flex: none;
  width: 102px;
  height: 43px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 7px;
  margin-left: 10px;
  border-radius: 10px;
  background: linear-gradient(135deg, #ddff85, #b9fb25);
  box-shadow: 0 0 26px rgba(203, 255, 61, 0.22), inset 0 1px 0 rgba(255, 255, 255, 0.5);
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 0.05em;
  color: #07110a;
  animation: sendBreathe 1.8s ease-in-out infinite;
}

.closing-send b {
  font-family: var(--font-mono);
  font-size: 13px;
  font-weight: 500;
}

.closing-starters {
  display: flex;
  align-items: center;
  gap: 7px;
  height: 54px;
  padding: 0 24px;
  border-top: 1px solid rgba(255, 255, 255, 0.06);
}

.closing-starters__label {
  margin-right: 3px;
  font-family: var(--font-mono);
  font-size: 7px;
  font-weight: 500;
  letter-spacing: 0.11em;
  color: #8da797;
}

.closing-starters > span:not(.closing-starters__label) {
  padding: 4px 9px;
  border: 1px solid rgba(255, 255, 255, 0.11);
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.03);
  font-size: 10px;
  letter-spacing: 0.035em;
  color: #aec5b5;
  white-space: nowrap;
  animation: starterGlow 5.4s ease-in-out infinite;
  animation-delay: calc(var(--i) * 0.42s);
}

.closing-starters small {
  margin-left: auto;
  font-size: 10px;
  letter-spacing: 0.03em;
  color: #738e7e;
}

.closing-console__scan {
  position: absolute;
  left: 0;
  right: 0;
  top: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(203, 255, 61, 0.8) 45%, rgba(89, 229, 255, 0.8), transparent);
  box-shadow: 0 0 15px 2px rgba(203, 255, 61, 0.17);
  opacity: 0;
  animation: closingScan 4.6s ease-in-out 1.6s infinite;
  pointer-events: none;
}

@keyframes closingKickerIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes closingTitleIn {
  from { opacity: 0; transform: translateY(37px) rotate(1.5deg); filter: blur(6px); }
  to { opacity: 1; transform: translateY(0) rotate(0); filter: blur(0); }
}

@keyframes closingShimmer {
  from { background-position: 0% 50%; }
  to { background-position: 100% 50%; }
}

@keyframes closingCaret {
  0%, 46% { opacity: 1; }
  47%, 100% { opacity: 0; }
}

@keyframes closingLedeIn {
  from { opacity: 0; transform: translateY(13px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes orbIn {
  from { opacity: 0; transform: scale(0.76) rotate(-11deg); filter: blur(5px); }
  to { opacity: 1; transform: scale(1) rotate(0); filter: blur(0); }
}

@keyframes orbHalo {
  from { opacity: 0.7; transform: scale(0.94); }
  to { opacity: 1; transform: scale(1.06); }
}

@keyframes orbSpin {
  to { transform: rotate(360deg); }
}

@keyframes orbCore {
  0%, 100% { box-shadow: 0 0 0 8px rgba(203, 255, 61, 0.04), 0 0 0 1px rgba(255, 255, 255, 0.055), 0 0 39px rgba(203, 255, 61, 0.17), inset 0 1px 0 rgba(255, 255, 255, 0.14); }
  50% { box-shadow: 0 0 0 11px rgba(203, 255, 61, 0.055), 0 0 0 1px rgba(255, 255, 255, 0.07), 0 0 58px rgba(203, 255, 61, 0.28), inset 0 1px 0 rgba(255, 255, 255, 0.17); }
}

@keyframes closingBlink {
  0%, 100% { opacity: 0.45; }
  50% { opacity: 1; }
}

@keyframes closingMeter {
  from { transform: scaleX(0.58); transform-origin: left; opacity: 0.45; }
  to { transform: scaleX(1); transform-origin: left; opacity: 0.9; }
}

@keyframes consoleRise {
  from { opacity: 0; transform: translateY(24px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes sendBreathe {
  0%, 100% { box-shadow: 0 0 20px rgba(203, 255, 61, 0.17), inset 0 1px 0 rgba(255, 255, 255, 0.5); }
  50% { box-shadow: 0 0 37px rgba(203, 255, 61, 0.35), inset 0 1px 0 rgba(255, 255, 255, 0.6); }
}

@keyframes starterGlow {
  0%, 75%, 100% { border-color: rgba(255, 255, 255, 0.11); background: rgba(255, 255, 255, 0.03); color: #aec5b5; }
  82%, 90% { border-color: rgba(203, 255, 61, 0.5); background: rgba(203, 255, 61, 0.09); color: #e6ffb6; }
}

@keyframes closingScan {
  0% { top: 0; opacity: 0; }
  9% { opacity: 0.52; }
  78% { top: 100%; opacity: 0.32; }
  92%, 100% { top: 100%; opacity: 0; }
}

@keyframes reelScroll {
  0%, 18% { transform: translateY(0); }
  25%, 43% { transform: translateY(-43px); }
  50%, 68% { transform: translateY(-86px); }
  75%, 93% { transform: translateY(-129px); }
  100% { transform: translateY(-172px); }
}

@media (prefers-reduced-motion: reduce) {
  .closing-scene *, .closing-scene *::before, .closing-scene *::after {
    animation: none !important;
  }
  .turn-orb__cursor, .closing-title__caret { opacity: 1; }
}
</style>
