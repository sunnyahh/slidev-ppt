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
const resultCopy = computed(() => {
  if (stage.value === 0) return '按 → 发送这条配置需求'
  if (stage.value === 1) return 'Agent 正在读取约束，准备写入全局配置…'
  return '配置完成 · 重启 OpenCode 后生效'
})
</script>

<template>
  <div class="configure-scene scene" :class="`configure-scene--step-${stage}`">
    <AmbientBackdrop variant="bridge" />
    <DeckHeader />

    <SlideHeading index="STEP 02" eyebrow="配置 OpenCode" latin="LET THE AGENT CONFIGURE">
      配置，也让 <span class="hl-gradient">Agent</span> <span class="hl-lime">自己来。</span>
      <template #lede>
        一句自然语言，把「加什么、保留什么、我用的浏览器」交代清楚。
      </template>
    </SlideHeading>

    <div class="config-canvas">
      <div class="prompt-card">
        <div class="prompt-card__top">
          <span class="prompt-card__dots"><i /><i /><i /></span>
          <span class="prompt-card__label">OPENCODE / NEW TASK</span>
          <span class="prompt-card__mode"><i /> AGENT CONFIG</span>
        </div>
        <div class="prompt-card__body">
          <span class="prompt-card__mark">❯</span>
          <div class="prompt-card__text">
            <span>
              帮我在 <mark class="tok tok--lime">OpenCode 全局配置</mark> 中添加 <mark class="tok tok--lime">Playwright MCP</mark>，
            </span>
            <span>
              <mark class="tok tok--cyan">保留已有配置</mark>。我装的是 <mark class="tok tok--coral">edge 浏览器</mark>！<i class="prompt-card__caret" />
            </span>
          </div>
          <div class="send-button" :class="`send-button--${stage}`">
            <template v-if="stage === 0">
              发送
              <span>↵</span>
            </template>
            <template v-else-if="stage === 1">
              <i class="send-button__spinner" />
              处理中
            </template>
            <template v-else>
              <span class="send-button__check">✓</span>
              已完成
            </template>
          </div>
        </div>
      </div>

      <div class="constraint-row">
        <article class="constraint constraint--lime">
          <div class="constraint__head">
            <span>ADD</span>
            <i />
            <span class="constraint__check">✓</span>
          </div>
          <strong>Playwright MCP</strong>
          <small>加进 OpenCode 全局配置</small>
        </article>
        <article class="constraint constraint--cyan">
          <div class="constraint__head">
            <span>KEEP</span>
            <i />
            <span class="constraint__check">✓</span>
          </div>
          <strong>保留已有配置</strong>
          <small>不覆盖你原来的设置</small>
        </article>
        <article class="constraint constraint--coral">
          <div class="constraint__head">
            <span>MATCH</span>
            <i />
            <span class="constraint__check">✓</span>
          </div>
          <strong>Edge 浏览器</strong>
          <small>按你实际用的浏览器来</small>
        </article>
      </div>

      <div class="config-result" :class="`config-result--${stage}`" aria-live="polite">
        <span class="config-result__icon">
          <template v-if="stage === 2">✓</template>
          <template v-else>❯</template>
        </span>
        <span>{{ resultCopy }}</span>
        <template v-if="stage === 0">
          <i class="config-result__cursor" />
        </template>
      </div>
    </div>

    <DeckFooter page="05" section="配置 OpenCode / 让 Agent 自己来" meta="CONFIGURE / 保留已有配置 + 说明浏览器" />
  </div>
</template>

<style scoped>
.configure-scene {
  font-family: var(--font-body);
}

.config-canvas {
  position: absolute;
  z-index: 8;
  top: 298px;
  left: 64px;
  width: 1152px;
  height: 346px;
  animation: configCanvasIn 0.9s cubic-bezier(0.16, 1, 0.3, 1) 0.3s both;
}

.prompt-card {
  position: relative;
  height: 156px;
  overflow: hidden;
  border: 1px solid rgba(203, 255, 61, 0.27);
  border-radius: 20px;
  background:
    radial-gradient(ellipse 45% 90% at 94% 0%, rgba(203, 255, 61, 0.085), transparent 70%),
    linear-gradient(150deg, rgba(19, 34, 26, 0.94), rgba(8, 15, 12, 0.94));
  box-shadow:
    0 29px 64px rgba(0, 0, 0, 0.35),
    0 0 47px rgba(203, 255, 61, 0.055),
    inset 0 1px 0 rgba(255, 255, 255, 0.065);
  backdrop-filter: blur(7px);
  transition: border-color 0.4s ease, box-shadow 0.4s ease;
}

.configure-scene:not(.configure-scene--step-0) .prompt-card {
  border-color: rgba(203, 255, 61, 0.46);
  box-shadow:
    0 29px 64px rgba(0, 0, 0, 0.35),
    0 0 56px rgba(203, 255, 61, 0.095),
    inset 0 1px 0 rgba(255, 255, 255, 0.085);
}

.prompt-card::before {
  content: '';
  position: absolute;
  left: 25px;
  top: 0;
  width: 64px;
  height: 2px;
  background: var(--lime);
  box-shadow: 0 0 13px rgba(203, 255, 61, 0.55);
}

.prompt-card__top {
  height: 38px;
  display: flex;
  align-items: center;
  gap: 11px;
  padding: 0 23px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.065);
  background: rgba(255, 255, 255, 0.024);
  font-family: var(--font-mono);
  font-size: 8px;
  letter-spacing: 0.1em;
  color: #8da496;
}

.prompt-card__dots {
  display: flex;
  gap: 5px;
  margin-right: 3px;
}

.prompt-card__dots i {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--coral);
}

.prompt-card__dots i:nth-child(2) { background: #f4c95d; }
.prompt-card__dots i:nth-child(3) { background: var(--lime); }

.prompt-card__label {
  color: #b0c5b5;
  font-weight: 500;
}

.prompt-card__mode {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-left: auto;
  color: var(--lime);
}

.prompt-card__mode i {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--lime);
  box-shadow: 0 0 7px rgba(203, 255, 61, 0.8);
  animation: configBlink 1.5s ease-in-out infinite;
}

.prompt-card__body {
  display: flex;
  align-items: flex-start;
  gap: 15px;
  padding: 15px 23px 13px 24px;
}

.prompt-card__mark {
  flex: none;
  margin-top: 2px;
  font-family: var(--font-mono);
  font-size: 22px;
  font-weight: 700;
  line-height: 1.35;
  color: var(--lime);
  text-shadow: 0 0 13px rgba(203, 255, 61, 0.45);
}

.prompt-card__text {
  flex: 1;
  min-width: 0;
  font-size: 26px;
  font-weight: 550;
  line-height: 1.57;
  letter-spacing: 0.008em;
  color: #e7f1e6;
}

.prompt-card__text > span {
  display: block;
  white-space: nowrap;
}

.tok {
  border-radius: 4px;
  padding: 0 2px;
  background: transparent;
  color: inherit;
  transition: color 0.4s ease, text-shadow 0.4s ease, background 0.4s ease;
}

.configure-scene:not(.configure-scene--step-0) .tok--lime {
  color: #dcff8e;
  text-shadow: 0 0 18px rgba(203, 255, 61, 0.22);
}

.configure-scene:not(.configure-scene--step-0) .tok--cyan {
  color: #94f0ff;
  text-shadow: 0 0 18px rgba(89, 229, 255, 0.2);
}

.configure-scene:not(.configure-scene--step-0) .tok--coral {
  color: #ffb49f;
  text-shadow: 0 0 18px rgba(255, 139, 104, 0.17);
}

.prompt-card__caret {
  display: inline-block;
  width: 2px;
  height: 25px;
  margin-left: 5px;
  border-radius: 1px;
  background: var(--lime);
  box-shadow: 0 0 8px rgba(203, 255, 61, 0.46);
  vertical-align: -4px;
  animation: configCaret 1s steps(1, end) infinite;
}

.configure-scene:not(.configure-scene--step-0) .prompt-card__caret {
  opacity: 0.4;
}

.send-button {
  flex: none;
  width: 123px;
  height: 46px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 7px;
  padding: 0 10px;
  border-radius: 11px;
  background: linear-gradient(135deg, #ddff85, #b9fb25);
  box-shadow: 0 0 25px rgba(203, 255, 61, 0.2), inset 0 1px 0 rgba(255, 255, 255, 0.5);
  font-family: var(--font-body);
  font-size: 14px;
  font-weight: 700;
  letter-spacing: 0.04em;
  color: #07110a;
  white-space: nowrap;
  transition: all 0.4s ease;
  animation: sendPulse 1.8s ease-in-out infinite;
}

.send-button > span {
  font-family: var(--font-mono);
  font-size: 13px;
}

.send-button--1,
.send-button--2 {
  animation: none;
}

.send-button--1 {
  border: 1px solid rgba(89, 229, 255, 0.38);
  background: rgba(89, 229, 255, 0.09);
  box-shadow: 0 0 21px rgba(89, 229, 255, 0.1);
  color: var(--cyan);
}

.send-button--2 {
  border: 1px solid rgba(203, 255, 61, 0.4);
  background: rgba(203, 255, 61, 0.1);
  box-shadow: 0 0 21px rgba(203, 255, 61, 0.1);
  color: var(--lime);
}

.send-button__spinner {
  width: 11px;
  height: 11px;
  border: 2px solid rgba(89, 229, 255, 0.26);
  border-top-color: var(--cyan);
  border-radius: 50%;
  animation: configSpin 0.8s linear infinite;
}

.send-button__check {
  display: inline-grid;
  place-items: center;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: var(--lime);
  color: #07110a;
  font-family: var(--font-mono) !important;
  font-size: 10px !important;
  font-weight: 700;
}

.constraint-row {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
  margin-top: 24px;
}

.constraint {
  --accent: var(--lime);
  --accent-rgb: 203, 255, 61;
  position: relative;
  height: 96px;
  padding: 13px 16px 12px;
  border: 1px solid rgba(var(--accent-rgb), 0.22);
  border-radius: 14px;
  background:
    radial-gradient(ellipse 75% 120% at 100% 0%, rgba(var(--accent-rgb), 0.085), transparent 68%),
    rgba(14, 26, 20, 0.75);
  box-shadow: 0 18px 35px rgba(0, 0, 0, 0.2);
  opacity: 0.34;
  transform: translateY(10px);
  transition: opacity 0.55s ease, transform 0.55s cubic-bezier(0.16, 1, 0.3, 1), border-color 0.45s ease, box-shadow 0.45s ease;
}

.constraint::before {
  content: '';
  position: absolute;
  left: 50%;
  top: -25px;
  width: 1px;
  height: 25px;
  background: linear-gradient(to bottom, transparent, rgba(var(--accent-rgb), 0.5));
  opacity: 0.7;
}

.constraint::after {
  content: '';
  position: absolute;
  left: 50%;
  top: -27px;
  width: 5px;
  height: 5px;
  margin-left: -2px;
  border-radius: 50%;
  background: var(--accent);
  box-shadow: 0 0 9px rgba(var(--accent-rgb), 0.65);
  opacity: 0.7;
}

.constraint--cyan {
  --accent: var(--cyan);
  --accent-rgb: 89, 229, 255;
  transition-delay: 0.08s;
}

.constraint--coral {
  --accent: var(--coral);
  --accent-rgb: 255, 139, 104;
  transition-delay: 0.16s;
}

.configure-scene:not(.configure-scene--step-0) .constraint {
  opacity: 1;
  transform: translateY(0);
  border-color: rgba(var(--accent-rgb), 0.36);
  box-shadow: 0 18px 35px rgba(0, 0, 0, 0.2), 0 0 23px rgba(var(--accent-rgb), 0.055);
}

.configure-scene--step-2 .constraint {
  border-color: rgba(var(--accent-rgb), 0.52);
  box-shadow: 0 18px 35px rgba(0, 0, 0, 0.2), 0 0 26px rgba(var(--accent-rgb), 0.095);
}

.constraint__head {
  display: flex;
  align-items: center;
  gap: 7px;
  height: 15px;
  font-family: var(--font-mono);
  font-size: 8px;
  font-weight: 500;
  letter-spacing: 0.12em;
  color: var(--accent);
}

.constraint__head > i {
  flex: 1;
  height: 1px;
  background: linear-gradient(90deg, rgba(var(--accent-rgb), 0.26), transparent);
}

.constraint__check {
  display: grid;
  place-items: center;
  width: 14px;
  height: 14px;
  border: 1px solid rgba(var(--accent-rgb), 0.32);
  border-radius: 50%;
  font-family: var(--font-mono);
  font-size: 9px;
  line-height: 1;
  opacity: 0.45;
  transition: opacity 0.4s ease, background 0.4s ease, color 0.4s ease, transform 0.45s cubic-bezier(0.2, 1.4, 0.3, 1);
}

.configure-scene--step-2 .constraint__check {
  opacity: 1;
  background: var(--accent);
  color: #07110a;
  transform: scale(1.08);
}

.constraint strong {
  display: block;
  margin-top: 4px;
  font-size: 18px;
  font-weight: 650;
  line-height: 1.35;
  letter-spacing: 0.01em;
  color: #e6f1e4;
}

.constraint small {
  display: block;
  margin-top: 1px;
  font-size: 11px;
  color: #8da596;
}

.config-result {
  display: flex;
  align-items: center;
  gap: 9px;
  height: 36px;
  margin-top: 12px;
  padding: 0 12px;
  border: 1px solid rgba(255, 255, 255, 0.075);
  border-radius: 10px;
  background: rgba(9, 17, 13, 0.64);
  font-family: var(--font-mono);
  font-size: 9.5px;
  letter-spacing: 0.035em;
  color: #9ab1a2;
  transition: all 0.4s ease;
}

.config-result__icon {
  display: grid;
  place-items: center;
  width: 19px;
  height: 19px;
  border-radius: 5px;
  background: rgba(203, 255, 61, 0.08);
  font-family: var(--font-mono);
  font-size: 10px;
  color: var(--lime);
}

.config-result__cursor {
  width: 5px;
  height: 12px;
  background: var(--lime);
  animation: configCaret 1s steps(1, end) infinite;
}

.config-result--1 {
  border-color: rgba(89, 229, 255, 0.22);
  color: #a4d8e1;
}

.config-result--1 .config-result__icon {
  background: rgba(89, 229, 255, 0.1);
  color: var(--cyan);
}

.config-result--2 {
  border-color: rgba(203, 255, 61, 0.32);
  background: rgba(23, 40, 19, 0.68);
  color: #dcf7b1;
  box-shadow: 0 0 25px rgba(203, 255, 61, 0.055);
}

.config-result--2 .config-result__icon {
  background: var(--lime);
  color: #07110a;
  box-shadow: 0 0 12px rgba(203, 255, 61, 0.3);
}

@keyframes configCanvasIn {
  from { opacity: 0; transform: translateY(25px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes configBlink {
  0%, 100% { opacity: 0.45; }
  50% { opacity: 1; }
}

@keyframes configCaret {
  0%, 45% { opacity: 1; }
  46%, 100% { opacity: 0; }
}

@keyframes sendPulse {
  0%, 100% { box-shadow: 0 0 20px rgba(203, 255, 61, 0.16), inset 0 1px 0 rgba(255, 255, 255, 0.5); }
  50% { box-shadow: 0 0 34px rgba(203, 255, 61, 0.3), inset 0 1px 0 rgba(255, 255, 255, 0.55); }
}

@keyframes configSpin {
  to { transform: rotate(360deg); }
}

@media (prefers-reduced-motion: reduce) {
  .configure-scene *, .configure-scene *::before, .configure-scene *::after {
    animation: none !important;
  }
}
</style>
