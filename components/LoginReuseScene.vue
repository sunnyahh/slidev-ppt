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
const consoleTitle = computed(() => {
  if (stage.value === 0) return '等待接入你的浏览器'
  if (stage.value === 1) return '登录态复用已开启'
  return 'Agent 接着干活'
})
const consoleSub = computed(() => {
  if (stage.value === 0) return '按 → 连接官方扩展'
  if (stage.value === 1) return '官方 Playwright Extension · 已连接'
  return '不用重新登录 · 直接继续任务'
})
</script>

<template>
  <div class="login-scene scene" :class="`login-scene--step-${stage}`">
    <AmbientBackdrop variant="bridge" />

    <DeckHeader />

    <SlideHeading index="WHY" eyebrow="为什么这套方案值得试" latin="REUSE YOUR LOGIN">
      一次登录，<span class="hl-lime">接着干活。</span>
      <template #lede>
        官方浏览器扩展直连已登录的 <strong>Chrome / Edge</strong>，
        <em>复用你的登录态</em>。
      </template>
    </SlideHeading>

    <aside class="login-note">
      <div class="login-note__label">
        <span class="login-note__dot" />
        THE BOTTLENECK
        <i />
        <span>为什么是它</span>
      </div>
      <p>
        很多方案的卡点不是“不会点”，<br>
        而是<span class="login-note__strike">每次都要重新登录</span>。
      </p>
      <div class="login-note__foot">
        <span>01&nbsp;&nbsp;扫码一次</span>
        <b>→</b>
        <span>02&nbsp;&nbsp;持续复用</span>
        <b>→</b>
        <span>03&nbsp;&nbsp;接着干活</span>
      </div>
    </aside>

    <div class="reuse-rig">
      <div class="reuse-rig__halo" />
      <div class="reuse-rig__ring reuse-rig__ring--one" />
      <div class="reuse-rig__ring reuse-rig__ring--two" />

      <div class="extension-card">
        <div class="extension-card__icon">
          <svg viewBox="0 0 24 24" width="25" height="25" fill="none" stroke="currentColor" stroke-width="1.45" stroke-linecap="round" stroke-linejoin="round">
            <path d="M9 3.5h6v3.1a2.4 2.4 0 0 0 4.8 0V6.6H22v5.7h-2.2a2.4 2.4 0 0 0 0 4.8H22v5.3H9v-5.3" />
            <path d="M9 16.8H6.2a2.4 2.4 0 1 1 0-4.8H9V5.6a2.1 2.1 0 0 1 0-4.2" />
            <path d="M2 14.2v3.2h4" />
            <circle cx="15.4" cy="12.2" r="1.1" fill="currentColor" stroke="none" />
          </svg>
        </div>
        <div class="extension-card__copy">
          <small>OFFICIAL EXTENSION</small>
          <strong>Playwright Extension</strong>
        </div>
        <div class="extension-card__state">
          <i />
          {{ stage === 0 ? '待接入' : 'CONNECTED' }}
        </div>
      </div>

      <div class="session-browser">
        <div class="session-chrome">
          <div class="session-dots"><i /><i /><i /></div>
          <div class="session-address">
            <svg viewBox="0 0 12 12" width="9" height="9" fill="none">
              <rect x="2.2" y="5.2" width="7.6" height="5.4" rx="1.4" stroke="currentColor" stroke-width="1.1" />
              <path d="M3.8 5.2V4A2.2 2.2 0 0 1 6 1.8 2.2 2.2 0 0 1 8.2 4v1.2" stroke="currentColor" stroke-width="1.1" stroke-linecap="round" />
            </svg>
            <span>你的 Chrome / Edge</span>
          </div>
          <div class="session-live"><i /> ACTIVE</div>
        </div>

        <div class="session-page">
          <div class="session-profile">
            <div class="session-avatar">你</div>
            <div class="session-identity">
              <small>LOGIN STATE / 登录状态</small>
              <strong>已登录 <span class="tick">✓</span></strong>
            </div>
            <div class="session-badge">SESSION <b>#07</b></div>
          </div>

          <div class="session-site-grid">
            <div class="session-site">
              <span class="site-icon site-icon--coral">B</span>
              <div><strong>Bilibili</strong><small>保持登录</small></div>
              <i />
            </div>
            <div class="session-site">
              <span class="site-icon site-icon--amber">LC</span>
              <div><strong>LeetCode</strong><small>保持登录</small></div>
              <i />
            </div>
            <div class="session-site">
              <span class="site-icon site-icon--cyan">BT</span>
              <div><strong>Books</strong><small>无需重登</small></div>
              <i />
            </div>
          </div>

          <div class="session-foot">
            <span><i />COOKIES</span>
            <span><i />SESSIONS</span>
            <span><i />YOUR TABS</span>
            <b>全部沿用</b>
          </div>

          <div class="session-scan" />
          <div class="session-reused">
            <span class="session-reused__check">✓</span>
            <div><small>LOGIN STATE</small><strong>登录态已复用</strong></div>
          </div>
        </div>
      </div>

      <div class="agent-console">
        <div class="agent-console__icon">
          <span>AGENT</span>
        </div>
        <div class="agent-console__copy">
          <small>PLAYWRIGHT MCP</small>
          <strong>{{ consoleTitle }}</strong>
        </div>
        <div class="agent-console__right">
          <span class="agent-console__pulse"><i /><i /><i /></span>
          <small>{{ consoleSub }}</small>
        </div>
      </div>

      <div class="agent-cursor" aria-hidden="true">
        <svg viewBox="0 0 28 28" width="30" height="30">
          <path d="M2.5 2.3 2.5 22.6 8.5 16.9 12.6 25.7 16.7 23.8 12.6 15.3 21 15.1Z" fill="#cbff3d" stroke="#06100a" stroke-width="1.6" stroke-linejoin="round" />
        </svg>
        <span>AGENT</span>
      </div>
    </div>

    <DeckFooter page="03" section="为什么是它 / 复用登录态" meta="REUSE YOUR LOGIN / 一次登录，接着干活" />
  </div>
</template>

<style scoped>
.login-scene {
  font-family: var(--font-body);
}

.login-note {
  position: absolute;
  z-index: 10;
  top: 345px;
  left: 64px;
  width: 572px;
  padding: 21px 24px 20px;
  border: 1px solid rgba(232, 250, 225, 0.095);
  border-radius: 18px;
  background:
    radial-gradient(ellipse 64% 120% at 0% 0%, rgba(89, 229, 255, 0.07), transparent 70%),
    linear-gradient(145deg, rgba(15, 28, 22, 0.83), rgba(7, 13, 11, 0.75));
  box-shadow: 0 24px 55px rgba(0, 0, 0, 0.25), inset 0 1px 0 rgba(255, 255, 255, 0.045);
  backdrop-filter: blur(8px);
  animation: noteSlideIn 0.9s cubic-bezier(0.16, 1, 0.3, 1) 0.48s both;
}

.login-note::before {
  content: '';
  position: absolute;
  left: 24px;
  top: 0;
  width: 54px;
  height: 2px;
  background: var(--cyan);
  box-shadow: 0 0 13px rgba(89, 229, 255, 0.55);
  opacity: 0.9;
}

.login-note__label {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 13px;
  font-family: var(--font-mono);
  font-size: 8.5px;
  font-weight: 500;
  letter-spacing: 0.13em;
  color: #839b8c;
}

.login-note__dot {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--cyan);
  box-shadow: 0 0 8px rgba(89, 229, 255, 0.7);
}

.login-note__label i {
  width: 19px;
  height: 1px;
  background: rgba(89, 229, 255, 0.35);
}

.login-note__label span:last-child {
  font-family: var(--font-body);
  letter-spacing: 0.09em;
}

.login-note p {
  margin: 0;
  font-size: 23px;
  font-weight: 550;
  line-height: 1.68;
  letter-spacing: 0.015em;
  color: #d6e3d8;
}

.login-note__strike {
  position: relative;
  display: inline-block;
  color: #ffb29d;
}

.login-note__strike::after {
  content: '';
  position: absolute;
  left: -2px;
  right: -2px;
  top: 53%;
  height: 2px;
  border-radius: 2px;
  background: var(--coral);
  box-shadow: 0 0 8px rgba(255, 139, 104, 0.4);
  transform-origin: left;
  animation: strikeThrough 0.75s cubic-bezier(0.16, 1, 0.3, 1) 1.38s both;
}

.login-note__foot {
  display: flex;
  align-items: center;
  gap: 9px;
  margin-top: 17px;
  padding-top: 14px;
  border-top: 1px solid rgba(255, 255, 255, 0.075);
  font-family: var(--font-mono);
  font-size: 9px;
  letter-spacing: 0.055em;
  color: #96ad9e;
  white-space: nowrap;
}

.login-note__foot b {
  font-weight: 400;
  color: #486155;
}

.reuse-rig {
  position: absolute;
  z-index: 9;
  top: 96px;
  left: 688px;
  width: 548px;
  height: 570px;
}

.reuse-rig__halo {
  position: absolute;
  top: 94px;
  left: 5px;
  width: 530px;
  height: 455px;
  border-radius: 50%;
  background: radial-gradient(ellipse at center, rgba(109, 240, 216, 0.16), rgba(203, 255, 61, 0.065) 42%, transparent 70%);
  filter: blur(32px);
  animation: reuseGlow 5.5s ease-in-out infinite alternate;
}

.reuse-rig__ring {
  position: absolute;
  left: 46px;
  top: 62px;
  width: 480px;
  height: 480px;
  border-radius: 50%;
  border: 1px dashed rgba(89, 229, 255, 0.11);
  transform: rotate(-14deg);
  animation: rigSpin 42s linear infinite;
}

.reuse-rig__ring--two {
  left: 112px;
  top: 128px;
  width: 348px;
  height: 348px;
  border-color: rgba(203, 255, 61, 0.1);
  animation-direction: reverse;
  animation-duration: 55s;
}

.session-browser {
  position: absolute;
  z-index: 4;
  top: 88px;
  left: 4px;
  width: 522px;
  height: 382px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  border: 1px solid rgba(203, 255, 61, 0.24);
  border-radius: 17px;
  background: #09110e;
  box-shadow:
    0 34px 76px rgba(0, 0, 0, 0.6),
    0 0 0 1px rgba(255, 255, 255, 0.035),
    0 0 64px rgba(137, 240, 183, 0.085);
  transform: rotate(0.9deg);
  animation: sessionBrowserIn 1.05s cubic-bezier(0.16, 1, 0.3, 1) 0.16s both;
}

.session-chrome {
  flex: none;
  height: 42px;
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 0 14px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.065);
  background: linear-gradient(180deg, rgba(23, 36, 29, 0.99), rgba(14, 23, 18, 0.99));
}

.session-dots {
  flex: none;
  display: flex;
  gap: 6px;
  width: 39px;
}

.session-dots i {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #ff7e67;
}

.session-dots i:nth-child(2) { background: #f4c95d; }
.session-dots i:nth-child(3) { background: var(--lime); }

.session-address {
  flex: 1;
  height: 25px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  border: 1px solid rgba(255, 255, 255, 0.05);
  border-radius: 7px;
  background: rgba(1, 5, 3, 0.36);
  font-family: var(--font-mono);
  font-size: 9.5px;
  color: #b9cbbd;
}

.session-address svg { color: var(--lime); }

.session-live {
  flex: none;
  width: 59px;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 5px;
  font-family: var(--font-mono);
  font-size: 7.5px;
  font-weight: 600;
  letter-spacing: 0.11em;
  color: var(--lime);
}

.session-live i {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--lime);
  box-shadow: 0 0 7px rgba(203, 255, 61, 0.8);
}

.session-page {
  position: relative;
  flex: 1;
  display: flex;
  flex-direction: column;
  padding: 19px 20px 16px;
  overflow: hidden;
  background:
    radial-gradient(ellipse 65% 65% at 100% 0%, rgba(89, 229, 255, 0.07), transparent 66%),
    linear-gradient(180deg, #0c1713 0%, #080e0c 100%);
}

.session-page::before {
  content: '';
  position: absolute;
  inset: 0;
  background-image: radial-gradient(rgba(218, 255, 199, 0.14) 0.7px, transparent 0.7px);
  background-size: 17px 17px;
  opacity: 0.25;
  mask-image: linear-gradient(130deg, #000, transparent 68%);
  pointer-events: none;
}

.session-profile {
  position: relative;
  z-index: 2;
  flex: none;
  display: flex;
  align-items: center;
  gap: 13px;
}

.session-avatar {
  flex: none;
  width: 55px;
  height: 55px;
  display: grid;
  place-items: center;
  border-radius: 17px;
  background: linear-gradient(145deg, #d6ff66, #80e8b7 55%, #51dceb);
  box-shadow: 0 0 26px rgba(170, 255, 133, 0.16), inset 0 1px 0 rgba(255, 255, 255, 0.5);
  font-size: 25px;
  font-weight: 900;
  color: #06100a;
}

.session-identity {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.session-identity small {
  font-family: var(--font-mono);
  font-size: 8px;
  letter-spacing: 0.14em;
  color: #7f9889;
}

.session-identity strong {
  font-size: 34px;
  font-weight: 850;
  line-height: 1.25;
  letter-spacing: 0.02em;
  color: #f0f6ec;
}

.tick {
  display: inline-grid;
  place-items: center;
  width: 25px;
  height: 25px;
  margin-left: 4px;
  border-radius: 50%;
  background: var(--lime);
  color: #07110a;
  font-family: var(--font-mono);
  font-size: 16px;
  font-weight: 800;
  vertical-align: 4px;
  box-shadow: 0 0 17px rgba(203, 255, 61, 0.38);
}

.session-badge {
  align-self: flex-start;
  margin-left: auto;
  padding: 6px 9px;
  border: 1px solid rgba(255, 255, 255, 0.09);
  border-radius: 6px;
  font-family: var(--font-mono);
  font-size: 8px;
  letter-spacing: 0.08em;
  color: #829b8b;
  white-space: nowrap;
}

.session-badge b { color: var(--lime); font-weight: 500; }

.session-site-grid {
  position: relative;
  z-index: 2;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
  margin-top: 20px;
}

.session-site {
  display: flex;
  align-items: center;
  gap: 8px;
  height: 58px;
  padding: 8px 9px;
  border: 1px solid rgba(255, 255, 255, 0.078);
  border-radius: 11px;
  background: rgba(255, 255, 255, 0.032);
}

.site-icon {
  flex: none;
  width: 29px;
  height: 29px;
  display: grid;
  place-items: center;
  border-radius: 8px;
  font-family: var(--font-display);
  font-size: 11px;
  font-weight: 700;
  line-height: 1;
  color: #06100a;
}

.site-icon--coral { background: linear-gradient(145deg, #ffc4ae, #ff8967); }
.site-icon--amber { background: linear-gradient(145deg, #ffe38a, #d5b039); }
.site-icon--cyan { background: linear-gradient(145deg, #9cf1ff, #47ceec); }

.session-site > div {
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 1px;
}

.session-site strong {
  font-family: var(--font-display);
  font-size: 11.5px;
  font-weight: 600;
  white-space: nowrap;
  color: #e2eee2;
}

.session-site small {
  font-size: 8.5px;
  white-space: nowrap;
  color: #7c9586;
}

.session-site > i {
  width: 4px;
  height: 4px;
  margin-left: auto;
  border-radius: 50%;
  background: var(--lime);
  box-shadow: 0 0 6px rgba(203, 255, 61, 0.6);
}

.session-foot {
  position: relative;
  z-index: 2;
  display: flex;
  align-items: center;
  gap: 13px;
  margin-top: auto;
  padding-top: 13px;
  border-top: 1px solid rgba(255, 255, 255, 0.07);
  font-family: var(--font-mono);
  font-size: 7.5px;
  letter-spacing: 0.05em;
  color: #819a8b;
}

.session-foot span {
  display: flex;
  align-items: center;
  gap: 4px;
}

.session-foot i {
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: var(--cyan);
}

.session-foot b {
  margin-left: auto;
  font-family: var(--font-body);
  font-size: 9.5px;
  font-weight: 500;
  letter-spacing: 0.07em;
  color: #b8ceb8;
}

.extension-card {
  position: absolute;
  z-index: 8;
  top: 44px;
  right: 0;
  width: 227px;
  min-height: 77px;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 11px 10px 10px;
  border: 1px solid rgba(232, 250, 225, 0.12);
  border-radius: 14px;
  background: linear-gradient(145deg, rgba(19, 31, 25, 0.98), rgba(9, 16, 13, 0.98));
  box-shadow: 0 20px 42px rgba(0, 0, 0, 0.42), inset 0 1px 0 rgba(255, 255, 255, 0.06);
  transform: rotate(1.5deg);
  transition: border-color 0.45s ease, box-shadow 0.45s ease, background 0.45s ease;
  animation: extensionIn 0.9s cubic-bezier(0.16, 1, 0.3, 1) 0.5s both;
}

.extension-card__icon {
  flex: none;
  width: 37px;
  height: 37px;
  display: grid;
  place-items: center;
  border: 1px solid rgba(89, 229, 255, 0.29);
  border-radius: 9px;
  background: rgba(89, 229, 255, 0.075);
  color: #a2f0ff;
  transition: border-color 0.45s, background 0.45s, color 0.45s, box-shadow 0.45s;
}

.extension-card__copy {
  display: flex;
  flex-direction: column;
  gap: 3px;
  min-width: 0;
}

.extension-card__copy small {
  font-family: var(--font-mono);
  font-size: 6.5px;
  letter-spacing: 0.11em;
  color: #7d9687;
  white-space: nowrap;
}

.extension-card__copy strong {
  font-family: var(--font-display);
  font-size: 13.5px;
  font-weight: 600;
  letter-spacing: -0.01em;
  color: #e7f2e6;
  white-space: nowrap;
}

.extension-card__state {
  position: absolute;
  right: 9px;
  bottom: -17px;
  display: flex;
  align-items: center;
  gap: 4px;
  padding: 4px 6px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 5px;
  background: #0b1510;
  font-family: var(--font-mono);
  font-size: 6.5px;
  letter-spacing: 0.1em;
  color: #7e9588;
  transition: color 0.4s, border-color 0.4s, box-shadow 0.4s;
}

.extension-card__state i {
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: #60776a;
  transition: background 0.4s, box-shadow 0.4s;
}

.login-scene:not(.login-scene--step-0) .extension-card {
  border-color: rgba(89, 229, 255, 0.55);
  background: linear-gradient(145deg, rgba(18, 44, 39, 0.98), rgba(9, 20, 16, 0.98));
  box-shadow:
    0 20px 42px rgba(0, 0, 0, 0.42),
    0 0 29px rgba(89, 229, 255, 0.17),
    inset 0 1px 0 rgba(255, 255, 255, 0.08);
}

.login-scene:not(.login-scene--step-0) .extension-card__icon {
  border-color: rgba(89, 229, 255, 0.76);
  background: rgba(89, 229, 255, 0.16);
  color: var(--cyan);
  box-shadow: 0 0 19px rgba(89, 229, 255, 0.24);
}

.login-scene:not(.login-scene--step-0) .extension-card__state {
  border-color: rgba(203, 255, 61, 0.36);
  color: var(--lime);
  box-shadow: 0 0 13px rgba(203, 255, 61, 0.1);
}

.login-scene:not(.login-scene--step-0) .extension-card__state i {
  background: var(--lime);
  box-shadow: 0 0 7px rgba(203, 255, 61, 0.85);
}

.agent-console {
  position: absolute;
  z-index: 8;
  top: 493px;
  left: 28px;
  width: 492px;
  min-height: 60px;
  display: flex;
  align-items: center;
  gap: 11px;
  padding: 9px 12px;
  border: 1px solid rgba(232, 250, 225, 0.11);
  border-radius: 13px;
  background: linear-gradient(100deg, rgba(14, 25, 19, 0.95), rgba(7, 14, 11, 0.92));
  box-shadow: 0 17px 35px rgba(0, 0, 0, 0.33), inset 0 1px 0 rgba(255, 255, 255, 0.04);
  backdrop-filter: blur(8px);
  transition: border-color 0.4s ease, box-shadow 0.4s ease, transform 0.45s cubic-bezier(0.16, 1, 0.3, 1);
  animation: consoleIn 0.9s cubic-bezier(0.16, 1, 0.3, 1) 0.65s both;
}

.agent-console__icon {
  flex: none;
  width: 39px;
  height: 39px;
  display: grid;
  place-items: center;
  border: 1px solid rgba(203, 255, 61, 0.28);
  border-radius: 10px;
  background: rgba(203, 255, 61, 0.075);
  color: var(--lime);
  font-family: var(--font-mono);
  font-size: 7px;
  font-weight: 600;
  letter-spacing: 0.07em;
}

.agent-console__copy {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.agent-console__copy small {
  font-family: var(--font-mono);
  font-size: 7px;
  letter-spacing: 0.13em;
  color: #7f9688;
}

.agent-console__copy strong {
  font-size: 16px;
  font-weight: 600;
  letter-spacing: 0.03em;
  color: #eaf4e8;
}

.agent-console__right {
  margin-left: auto;
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 5px;
}

.agent-console__right small {
  font-family: var(--font-mono);
  font-size: 6.5px;
  letter-spacing: 0.02em;
  color: #728a7c;
  white-space: nowrap;
}

.agent-console__pulse {
  display: flex;
  gap: 3px;
}

.agent-console__pulse i {
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: #5c7566;
  transition: background 0.35s ease, box-shadow 0.35s ease;
}

.login-scene:not(.login-scene--step-0) .agent-console {
  border-color: rgba(203, 255, 61, 0.27);
  box-shadow: 0 17px 35px rgba(0, 0, 0, 0.33), 0 0 25px rgba(203, 255, 61, 0.065), inset 0 1px 0 rgba(255, 255, 255, 0.055);
}

.login-scene:not(.login-scene--step-0) .agent-console__pulse i {
  background: var(--lime);
  box-shadow: 0 0 6px rgba(203, 255, 61, 0.8);
  animation: consoleDot 1.4s ease-in-out infinite;
}

.login-scene:not(.login-scene--step-0) .agent-console__pulse i:nth-child(2) { animation-delay: 0.2s; }
.login-scene:not(.login-scene--step-0) .agent-console__pulse i:nth-child(3) { animation-delay: 0.4s; }

.login-scene--step-2 .agent-console {
  transform: translateY(-3px);
  border-color: rgba(203, 255, 61, 0.46);
  box-shadow: 0 17px 35px rgba(0, 0, 0, 0.33), 0 0 37px rgba(203, 255, 61, 0.12), inset 0 1px 0 rgba(255, 255, 255, 0.075);
}

.session-scan {
  position: absolute;
  z-index: 3;
  left: 0;
  right: 0;
  top: 56px;
  height: 2px;
  opacity: 0;
  background: linear-gradient(90deg, transparent, rgba(203, 255, 61, 0.9), transparent);
  box-shadow: 0 0 20px 3px rgba(203, 255, 61, 0.25);
}

.login-scene:not(.login-scene--step-0) .session-scan {
  animation: sessionScan 2.8s ease-in-out 0.15s infinite;
}

.session-reused {
  position: absolute;
  z-index: 6;
  right: 19px;
  bottom: 60px;
  display: flex;
  align-items: center;
  gap: 9px;
  padding: 9px 12px 9px 9px;
  border: 1px solid rgba(203, 255, 61, 0.42);
  border-radius: 10px;
  background: rgba(10, 24, 14, 0.95);
  box-shadow: 0 0 24px rgba(203, 255, 61, 0.14);
  opacity: 0;
  transform: translateY(10px) scale(0.92);
  transition: opacity 0.4s ease, transform 0.5s cubic-bezier(0.2, 1.4, 0.3, 1);
}

.session-reused__check {
  width: 24px;
  height: 24px;
  display: grid;
  place-items: center;
  border-radius: 50%;
  background: var(--lime);
  font-family: var(--font-mono);
  font-size: 15px;
  font-weight: 800;
  color: #07110a;
}

.session-reused div {
  display: flex;
  flex-direction: column;
  gap: 1px;
}

.session-reused small {
  font-family: var(--font-mono);
  font-size: 6.5px;
  letter-spacing: 0.12em;
  color: #8ba592;
}

.session-reused strong {
  font-size: 14px;
  font-weight: 650;
  letter-spacing: 0.025em;
  color: #ecffd1;
}

.login-scene:not(.login-scene--step-0) .session-reused {
  opacity: 1;
  transform: translateY(0) scale(1);
}

.agent-cursor {
  position: absolute;
  z-index: 10;
  left: 420px;
  top: 514px;
  display: flex;
  align-items: flex-start;
  opacity: 0;
  pointer-events: none;
  filter: drop-shadow(0 5px 8px rgba(0, 0, 0, 0.55)) drop-shadow(0 0 9px rgba(203, 255, 61, 0.2));
  transition: opacity 0.35s ease, transform 0.75s cubic-bezier(0.3, 1.25, 0.4, 1);
}

.agent-cursor span {
  margin-top: 22px;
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

.login-scene--step-2 .agent-cursor {
  opacity: 1;
  transform: translate(-148px, 10px) rotate(-6deg);
}

@keyframes noteSlideIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes strikeThrough {
  from { transform: scaleX(0); }
  to { transform: scaleX(1); }
}

@keyframes reuseGlow {
  from { opacity: 0.76; transform: scale(0.96); }
  to { opacity: 1; transform: scale(1.04); }
}

@keyframes rigSpin {
  to { transform: rotate(346deg); }
}

@keyframes sessionBrowserIn {
  from { opacity: 0; transform: translateY(38px) rotate(3.5deg) scale(0.94); filter: blur(5px); }
  to { opacity: 1; transform: translateY(0) rotate(0.9deg) scale(1); filter: blur(0); }
}

@keyframes extensionIn {
  from { opacity: 0; transform: translateY(-16px) rotate(4deg) scale(0.9); }
  to { opacity: 1; transform: translateY(0) rotate(1.5deg) scale(1); }
}

@keyframes consoleIn {
  from { opacity: 0; transform: translateY(16px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes consoleDot {
  0%, 100% { opacity: 0.3; transform: scale(0.8); }
  50% { opacity: 1; transform: scale(1.1); }
}

@keyframes sessionScan {
  0% { top: 58px; opacity: 0; }
  10% { opacity: 1; }
  75% { top: 278px; opacity: 0.9; }
  90%, 100% { top: 278px; opacity: 0; }
}

@media (prefers-reduced-motion: reduce) {
  .login-scene *, .login-scene *::before, .login-scene *::after {
    animation: none !important;
  }
  .login-note__strike::after { transform: scaleX(1); }
}
</style>
