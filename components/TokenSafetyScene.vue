<script setup lang="ts">
import AmbientBackdrop from './AmbientBackdrop.vue'
import DeckFooter from './DeckFooter.vue'
import DeckHeader from './DeckHeader.vue'
import SlideHeading from './SlideHeading.vue'

const rules = [
  {
    no: '01',
    tone: 'coral',
    title: '不进 Git',
    copy: '别 commit、别写进代码仓库，也别贴进要公开的文档或截图。',
  },
  {
    no: '02',
    tone: 'cyan',
    title: '不出屏',
    copy: '录屏、投屏、发截图之前，先把 Token 打码或替换成占位符。',
  },
  {
    no: '03',
    tone: 'lime',
    title: '只留在本机',
    copy: '真实值放环境变量或本机配置；怀疑泄露，就立刻轮换。',
  },
]
</script>

<template>
  <div class="secret-scene scene">
    <AmbientBackdrop variant="bridge" />
    <DeckHeader />

    <SlideHeading index="SAFE" eyebrow="配置前的一件小事" latin="KEEP THE TOKEN SECRET">
      <span class="hl-coral">Token</span> 是钥匙，<span class="hl-lime">别晒在明处。</span>
      <template #lede>
        配置示例里会出现 <strong>PLAYWRIGHT_MCP_EXTENSION_TOKEN</strong>；真实值只留在本机，演示与截图只用占位符。
      </template>
    </SlideHeading>

    <div class="secret-vault">
      <div class="secret-vault__halo" />
      <div class="secret-vault__orbit" />

      <div class="vault-terminal">
        <div class="vault-terminal__top">
          <span class="vault-terminal__dots"><i /><i /><i /></span>
          <span class="vault-terminal__file">~/.config / secret.env</span>
          <span class="vault-terminal__badge"><i /> CLASSIFIED</span>
        </div>
        <div class="vault-terminal__body">
          <div class="vault-terminal__meta">
            <span>// EXTENSION AUTH</span>
            <span>DEMO VALUE · 已脱敏</span>
          </div>
          <div class="secret-line">
            <span class="secret-line__key">PLAYWRIGHT_MCP_EXTENSION_TOKEN</span>
            <span class="secret-line__eq">=</span>
            <span class="secret-line__value">
              <i v-for="n in 22" :key="n" :style="{ '--n': n }" />
            </span>
          </div>
          <div class="secret-line secret-line--placeholder">
            <span class="secret-line__comment">#</span>
            <span>演示占位：&lt;YOUR_EXTENSION_TOKEN&gt;</span>
            <span class="secret-line__caret" />
          </div>
          <div class="secret-terminal__state">
            <span class="secret-terminal__shield">
              <svg viewBox="0 0 24 24" width="21" height="21" fill="none" stroke="currentColor" stroke-width="1.45" stroke-linecap="round" stroke-linejoin="round">
                <path d="M12 2.8 19.2 5.7v5.6c0 4.6-2.8 7.9-7.2 10.1-4.4-2.2-7.2-5.5-7.2-10.1V5.7z" />
                <path d="m8.5 12 2.3 2.3 4.7-4.8" />
              </svg>
            </span>
            <div>
              <small>REDACTION STATUS</small>
              <strong>脱敏完成 · 只展示掩码</strong>
            </div>
            <span class="secret-terminal__stamp">SAFE TO SHOW</span>
          </div>
          <div class="vault-terminal__scan" />
          <div class="vault-terminal__keymark" aria-hidden="true">
            <svg viewBox="0 0 64 64" width="50" height="50" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
              <circle cx="21" cy="32" r="10.5" />
              <circle cx="21" cy="32" r="3.5" />
              <path d="M31.5 32H58M51 32v8M42 32v5" />
            </svg>
          </div>
        </div>
      </div>

      <div class="secret-rules">
        <article
          v-for="(rule, index) in rules"
          :key="rule.no"
          class="secret-rule"
          :class="`secret-rule--${rule.tone}`"
          :style="{ '--i': index }"
        >
          <span class="secret-rule__no">{{ rule.no }}</span>
          <span class="secret-rule__icon">
            <template v-if="index === 0">
              <svg viewBox="0 0 24 24" width="24" height="24" fill="none" stroke="currentColor" stroke-width="1.45" stroke-linecap="round" stroke-linejoin="round">
                <circle cx="7" cy="6" r="2.5" />
                <circle cx="17" cy="6" r="2.5" />
                <circle cx="12" cy="18" r="2.5" />
                <path d="M7 8.5v2.2a3 3 0 0 0 3 3h.7M17 8.5v2.2a3 3 0 0 1-3 3h-.7M12 13.7v1.8" />
                <path d="m3 20 18-17" />
              </svg>
            </template>
            <template v-else-if="index === 1">
              <svg viewBox="0 0 24 24" width="24" height="24" fill="none" stroke="currentColor" stroke-width="1.45" stroke-linecap="round" stroke-linejoin="round">
                <path d="M2.8 12s3.3-6.2 9.2-6.2S21.2 12 21.2 12s-3.3 6.2-9.2 6.2S2.8 12 2.8 12Z" />
                <circle cx="12" cy="12" r="2.7" />
                <path d="m4 4 16 16" />
              </svg>
            </template>
            <template v-else>
              <svg viewBox="0 0 24 24" width="24" height="24" fill="none" stroke="currentColor" stroke-width="1.45" stroke-linecap="round" stroke-linejoin="round">
                <rect x="5" y="10.2" width="14" height="10.3" rx="2.5" />
                <path d="M8.2 10.2V7.8a3.8 3.8 0 0 1 7.6 0v2.4M12 14v2.8" />
              </svg>
            </template>
          </span>
          <div class="secret-rule__copy">
            <strong>{{ rule.title }}</strong>
            <p>{{ rule.copy }}</p>
          </div>
          <span class="secret-rule__tick">✓</span>
        </article>
      </div>
    </div>

    <div class="secret-footnote">
      <span><i />SOURCE NOTE</span>
      原 PDF 示例中的 Token 已在本稿中完全脱敏；请勿把真实凭据放进演示、录屏或仓库。
    </div>

    <DeckFooter page="06" section="配置安全 / Token 只留在本机" meta="SECURITY / 不硬编码 · 不截图外传 · 泄露即轮换" />
  </div>
</template>

<style scoped>
.secret-scene {
  font-family: var(--font-body);
}

.secret-vault {
  position: absolute;
  z-index: 9;
  top: 297px;
  left: 64px;
  width: 1152px;
  height: 315px;
}

.secret-vault__halo {
  position: absolute;
  left: 20px;
  top: 4px;
  width: 635px;
  height: 335px;
  border-radius: 50%;
  background: radial-gradient(ellipse at center, rgba(255, 139, 104, 0.12), rgba(89, 229, 255, 0.055) 42%, transparent 70%);
  filter: blur(30px);
  animation: vaultGlow 5.2s ease-in-out infinite alternate;
}

.secret-vault__orbit {
  position: absolute;
  left: -92px;
  top: -82px;
  width: 376px;
  height: 376px;
  border: 1px dashed rgba(255, 139, 104, 0.15);
  border-radius: 50%;
  animation: vaultSpin 48s linear infinite;
}

.secret-vault__orbit::before {
  content: '';
  position: absolute;
  top: 13%;
  right: 15%;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--coral);
  box-shadow: 0 0 13px rgba(255, 139, 104, 0.7);
}

.vault-terminal {
  position: relative;
  z-index: 3;
  width: 647px;
  height: 307px;
  overflow: hidden;
  border: 1px solid rgba(255, 139, 104, 0.31);
  border-radius: 19px;
  background:
    radial-gradient(ellipse 55% 75% at 100% 0%, rgba(255, 139, 104, 0.085), transparent 70%),
    linear-gradient(155deg, rgba(18, 28, 23, 0.95), rgba(7, 13, 11, 0.96));
  box-shadow:
    0 30px 65px rgba(0, 0, 0, 0.39),
    0 0 45px rgba(255, 139, 104, 0.055),
    inset 0 1px 0 rgba(255, 255, 255, 0.06);
  backdrop-filter: blur(8px);
  animation: vaultIn 1s cubic-bezier(0.16, 1, 0.3, 1) 0.2s both;
}

.vault-terminal::before {
  content: '';
  position: absolute;
  left: 24px;
  top: 0;
  width: 63px;
  height: 2px;
  background: var(--coral);
  box-shadow: 0 0 13px rgba(255, 139, 104, 0.53);
}

.vault-terminal__top {
  position: relative;
  z-index: 3;
  height: 39px;
  display: flex;
  align-items: center;
  gap: 13px;
  padding: 0 20px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.065);
  background: rgba(255, 255, 255, 0.026);
  font-family: var(--font-mono);
  font-size: 8px;
  letter-spacing: 0.08em;
  color: #82998a;
}

.vault-terminal__dots {
  display: flex;
  gap: 5px;
}

.vault-terminal__dots i {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--coral);
}

.vault-terminal__dots i:nth-child(2) { background: #f4c95d; }
.vault-terminal__dots i:nth-child(3) { background: var(--lime); }

.vault-terminal__file {
  color: #a5b9aa;
}

.vault-terminal__badge {
  display: flex;
  align-items: center;
  gap: 5px;
  margin-left: auto;
  color: #ffb8a5;
  font-weight: 600;
  letter-spacing: 0.12em;
}

.vault-terminal__badge i {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--coral);
  box-shadow: 0 0 7px rgba(255, 139, 104, 0.78);
  animation: vaultBlink 1.4s ease-in-out infinite;
}

.vault-terminal__body {
  position: relative;
  z-index: 2;
  padding: 17px 23px 17px;
}

.vault-terminal__meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-family: var(--font-mono);
  font-size: 8px;
  letter-spacing: 0.12em;
  color: #7f9788;
}

.vault-terminal__meta span:last-child {
  color: #ffb59f;
}

.secret-line {
  display: flex;
  align-items: center;
  flex-wrap: nowrap;
  margin-top: 17px;
  font-family: var(--font-mono);
  font-size: 15.5px;
  line-height: 1.5;
  letter-spacing: -0.025em;
  white-space: nowrap;
}

.secret-line__key {
  color: #8cefff;
  font-weight: 500;
  text-shadow: 0 0 18px rgba(89, 229, 255, 0.18);
}

.secret-line__eq {
  margin: 0 8px;
  color: #6d8779;
}

.secret-line__value {
  display: inline-flex;
  gap: 4px;
  align-items: center;
  height: 27px;
  padding: 0 9px;
  border: 1px solid rgba(255, 139, 104, 0.22);
  border-radius: 6px;
  background:
    repeating-linear-gradient(135deg, rgba(255, 139, 104, 0.075) 0 4px, transparent 4px 8px),
    rgba(255, 139, 104, 0.055);
}

.secret-line__value i {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #ff9c83;
  opacity: 0.82;
  box-shadow: 0 0 5px rgba(255, 139, 104, 0.28);
  animation: secretDot 2.8s ease-in-out infinite;
  animation-delay: calc(var(--n) * 34ms);
}

.secret-line--placeholder {
  margin-top: 9px;
  font-size: 11px;
  letter-spacing: 0.005em;
  color: #8ca598;
}

.secret-line__comment {
  margin-right: 8px;
  color: #6f897a;
}

.secret-line__caret {
  width: 6px;
  height: 13px;
  margin-left: 6px;
  background: var(--lime);
  animation: vaultCaret 1.05s steps(1, end) infinite;
}

.secret-terminal__state {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-top: 20px;
  padding-top: 14px;
  border-top: 1px solid rgba(255, 255, 255, 0.075);
}

.secret-terminal__shield {
  flex: none;
  width: 36px;
  height: 36px;
  display: grid;
  place-items: center;
  border: 1px solid rgba(203, 255, 61, 0.28);
  border-radius: 9px;
  background: rgba(203, 255, 61, 0.075);
  color: var(--lime);
  box-shadow: 0 0 17px rgba(203, 255, 61, 0.09);
}

.secret-terminal__state > div {
  display: flex;
  flex-direction: column;
  gap: 1px;
}

.secret-terminal__state small {
  font-family: var(--font-mono);
  font-size: 6.5px;
  letter-spacing: 0.13em;
  color: #7a9484;
}

.secret-terminal__state strong {
  font-size: 13.5px;
  font-weight: 600;
  letter-spacing: 0.025em;
  color: #e5f4df;
}

.secret-terminal__stamp {
  margin-left: auto;
  padding: 5px 8px;
  border: 1px solid rgba(203, 255, 61, 0.3);
  border-radius: 5px;
  font-family: var(--font-mono);
  font-size: 7px;
  letter-spacing: 0.1em;
  color: var(--lime);
  transform: rotate(-3deg);
}

.vault-terminal__scan {
  position: absolute;
  z-index: 4;
  left: 0;
  right: 0;
  top: 0;
  height: 2px;
  pointer-events: none;
  background: linear-gradient(90deg, transparent, rgba(255, 139, 104, 0.85) 34%, #ffe5d9 52%, rgba(255, 139, 104, 0.77) 66%, transparent);
  box-shadow: 0 0 20px 3px rgba(255, 139, 104, 0.17);
  opacity: 0;
  animation: vaultScan 5.6s ease-in-out 1.2s infinite;
}

.vault-terminal__keymark {
  position: absolute;
  right: 19px;
  top: 52px;
  color: rgba(255, 139, 104, 0.15);
  transform: rotate(-23deg);
  pointer-events: none;
  animation: keyMarkFloat 5s ease-in-out infinite alternate;
}

.secret-rules {
  position: absolute;
  z-index: 4;
  top: 0;
  right: 0;
  width: 469px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.secret-rule {
  --accent: var(--coral);
  --accent-rgb: 255, 139, 104;
  position: relative;
  height: 94px;
  display: flex;
  align-items: center;
  gap: 13px;
  padding: 13px 16px 13px 15px;
  border: 1px solid rgba(232, 250, 225, 0.085);
  border-radius: 15px;
  background:
    radial-gradient(ellipse 70% 90% at 0% 0%, rgba(var(--accent-rgb), 0.075), transparent 70%),
    linear-gradient(140deg, rgba(16, 28, 22, 0.83), rgba(8, 14, 11, 0.8));
  box-shadow: 0 18px 34px rgba(0, 0, 0, 0.22), inset 0 1px 0 rgba(255, 255, 255, 0.04);
  animation: ruleIn 0.8s cubic-bezier(0.16, 1, 0.3, 1) both;
  animation-delay: calc(0.42s + var(--i) * 0.11s);
}

.secret-rule--cyan {
  --accent: var(--cyan);
  --accent-rgb: 89, 229, 255;
}

.secret-rule--lime {
  --accent: var(--lime);
  --accent-rgb: 203, 255, 61;
}

.secret-rule__no {
  position: absolute;
  right: 15px;
  top: 10px;
  font-family: var(--font-mono);
  font-size: 8px;
  letter-spacing: 0.06em;
  color: var(--accent);
  opacity: 0.74;
}

.secret-rule__icon {
  flex: none;
  width: 47px;
  height: 47px;
  display: grid;
  place-items: center;
  border: 1px solid rgba(var(--accent-rgb), 0.28);
  border-radius: 13px;
  background: rgba(var(--accent-rgb), 0.075);
  color: var(--accent);
}

.secret-rule__copy {
  min-width: 0;
  padding-right: 17px;
}

.secret-rule__copy strong {
  display: block;
  font-size: 20px;
  font-weight: 750;
  line-height: 1.25;
  letter-spacing: 0.015em;
  color: #eef5ea;
}

.secret-rule__copy p {
  margin: 4px 0 0;
  font-size: 11.5px;
  line-height: 1.5;
  letter-spacing: 0.005em;
  color: #94ab9c;
}

.secret-rule__tick {
  position: absolute;
  right: 15px;
  bottom: 13px;
  display: grid;
  place-items: center;
  width: 15px;
  height: 15px;
  border: 1px solid rgba(var(--accent-rgb), 0.3);
  border-radius: 50%;
  color: var(--accent);
  font-family: var(--font-mono);
  font-size: 9px;
  line-height: 1;
}

.secret-footnote {
  position: absolute;
  z-index: 10;
  left: 64px;
  top: 625px;
  display: flex;
  align-items: center;
  gap: 10px;
  font-family: var(--font-body);
  font-size: 10.5px;
  letter-spacing: 0.015em;
  color: #819789;
  animation: footnoteIn 0.85s ease 1.05s both;
}

.secret-footnote span {
  display: flex;
  align-items: center;
  gap: 5px;
  font-family: var(--font-mono);
  font-size: 8px;
  letter-spacing: 0.11em;
  color: var(--coral);
}

.secret-footnote i {
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: var(--coral);
  box-shadow: 0 0 6px rgba(255, 139, 104, 0.7);
}

@keyframes vaultIn {
  from { opacity: 0; transform: translateY(28px) scale(0.975); filter: blur(4px); }
  to { opacity: 1; transform: translateY(0) scale(1); filter: blur(0); }
}

@keyframes vaultGlow {
  from { opacity: 0.72; transform: scale(0.96); }
  to { opacity: 1; transform: scale(1.04); }
}

@keyframes vaultSpin {
  to { transform: rotate(360deg); }
}

@keyframes vaultBlink {
  0%, 100% { opacity: 0.42; }
  50% { opacity: 1; }
}

@keyframes secretDot {
  0%, 100% { opacity: 0.35; transform: scale(0.75); }
  50% { opacity: 0.95; transform: scale(1); }
}

@keyframes vaultCaret {
  0%, 46% { opacity: 1; }
  47%, 100% { opacity: 0; }
}

@keyframes vaultScan {
  0% { top: 44px; opacity: 0; }
  8% { opacity: 1; }
  70% { top: 290px; opacity: 0.85; }
  82%, 100% { top: 290px; opacity: 0; }
}

@keyframes keyMarkFloat {
  from { transform: translateY(0) rotate(-23deg); }
  to { transform: translateY(6px) rotate(-18deg); }
}

@keyframes ruleIn {
  from { opacity: 0; transform: translateX(23px); }
  to { opacity: 1; transform: translateX(0); }
}

@keyframes footnoteIn {
  from { opacity: 0; transform: translateY(7px); }
  to { opacity: 1; transform: translateY(0); }
}

@media (prefers-reduced-motion: reduce) {
  .secret-scene *, .secret-scene *::before, .secret-scene *::after {
    animation: none !important;
  }
}
</style>
