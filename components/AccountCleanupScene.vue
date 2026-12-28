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

const accounts = Array.from({ length: 20 }, (_, index) => ({
  no: String(index + 1).padStart(2, '0'),
  tone: [3, 10, 16].includes(index) ? 'stale' : index === 7 ? 'uncertain' : 'normal',
}))

const flagged = [
  { tag: 'A', name: 'UP 主 A', handle: '@creator_a', link: 'space.bilibili.com/…', update: '1 年以上未更新' },
  { tag: 'B', name: 'UP 主 B', handle: '@creator_b', link: 'space.bilibili.com/…', update: '1 年以上未更新' },
]

const uncertain = { tag: 'C', name: 'UP 主 C', handle: '@creator_c', link: 'space.bilibili.com/…', update: '无法确定' }

const scanStatus = computed(() => {
  if (stage.value === 0) return 'WAITING'
  if (stage.value === 1) return 'SCANNING 20'
  return 'TRIAGED'
})

const reportStatus = computed(() => {
  if (stage.value === 0) return 'WAITING FOR SCAN'
  if (stage.value === 1) return 'VISITING PROFILES…'
  if (stage.value === 2) return 'READY FOR YOUR REVIEW'
  return 'WAITING FOR YOUR CONFIRMATION'
})
</script>

<template>
  <div class="account-scene scene" :class="`account-scene--step-${stage}`">
    <AmbientBackdrop variant="bridge" />
    <DeckHeader />

    <SlideHeading index="CASE 02" eyebrow="账号清理 · B 站关注列表" latin="AUDIT BEFORE ACTION" size="lg">
      先审计，<span class="hl-lime">后取关。</span>
      <template #lede>
        关注时一时爽；几年过去，谁还在更新？先检查前 20 个账号，把名单交给<strong>你确认</strong>。
      </template>
    </SlideHeading>

    <div class="account-stage">
      <aside class="scan-panel">
        <div class="scan-panel__top">
          <span>SCAN SCOPE <i>/</i> 检查范围</span>
          <span class="scan-panel__status"><i />{{ scanStatus }}</span>
        </div>
        <div class="scan-panel__title">先查 <strong>20</strong> 个账号</div>

        <div class="account-grid">
          <div
            v-for="account in accounts"
            :key="account.no"
            class="account-dot"
            :class="[`account-dot--${account.tone}`, { 'is-scanned': stage >= 1 }]"
            :style="{ '--i': Number(account.no) - 1 }"
          >
            <span>{{ account.no }}</span>
            <i />
          </div>
          <div class="account-grid__scan" />
        </div>

        <div class="scan-legend">
          <span><i class="scan-legend__dot scan-legend__dot--normal" />其余：继续关注</span>
          <span><i class="scan-legend__dot scan-legend__dot--stale" />一年无公开更新</span>
          <span><i class="scan-legend__dot scan-legend__dot--uncertain" />无法确定</span>
        </div>
      </aside>

      <section class="report-panel">
        <div class="report-head">
          <div>
            <div class="report-head__label"><span /> FILTERED LIST <i>/</i> 待确认名单 <em>示意</em></div>
            <h2>把判断依据，列清楚。</h2>
          </div>
          <span class="report-head__status">{{ reportStatus }}</span>
        </div>

        <div class="report-group report-group--stale">
          <div class="report-group__head">
            <span><i />一年内没有公开更新</span>
            <small>先列出来，不直接取关</small>
          </div>
          <div v-for="(row, index) in flagged" :key="row.tag" class="report-row" :style="{ '--i': index }">
            <span class="report-avatar">{{ row.tag }}</span>
            <div class="report-name"><strong>{{ row.name }}</strong><small>{{ row.handle }}</small></div>
            <span class="report-link">{{ row.link }}</span>
            <span class="report-date">{{ row.update }}</span>
            <span class="report-chip">待你确认</span>
          </div>
        </div>

        <div class="report-group report-group--uncertain">
          <div class="report-group__head">
            <span><i />无法确定更新时间</span>
            <small>单独列出，不混进名单</small>
          </div>
          <div class="report-row report-row--uncertain">
            <span class="report-avatar">{{ uncertain.tag }}</span>
            <div class="report-name"><strong>{{ uncertain.name }}</strong><small>{{ uncertain.handle }}</small></div>
            <span class="report-link">{{ uncertain.link }}</span>
            <span class="report-date">{{ uncertain.update }}</span>
            <span class="report-chip report-chip--uncertain">单独列出</span>
          </div>
        </div>

        <div class="confirm-gate">
          <div class="confirm-gate__lock">
            <svg viewBox="0 0 24 24" width="19" height="19" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
              <rect x="5" y="10.2" width="14" height="10.3" rx="2.5" />
              <path d="M8.2 10.2V7.8a3.8 3.8 0 0 1 7.6 0v2.4M12 14v2.8" />
            </svg>
          </div>
          <div class="confirm-gate__copy">
            <small>HUMAN-IN-THE-LOOP</small>
            <strong>我确认后再取关 <span>· 取关动作已暂停</span></strong>
          </div>
          <div class="confirm-gate__status">
            <i />
            {{ stage >= 2 ? 'WAITING FOR YOUR CONFIRMATION' : 'LOCKED UNTIL YOU SAY GO' }}
          </div>
          <div class="confirm-gate__button">
            <svg viewBox="0 0 24 24" width="12" height="12" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><rect x="5" y="10.2" width="14" height="10.3" rx="2.5" /><path d="M8.2 10.2V7.8a3.8 3.8 0 0 1 7.6 0v2.4" /></svg>
            取关
          </div>
        </div>
      </section>
    </div>

    <DeckFooter page="10" section="案例二 / 账号清理 · 先审计，后取关" meta="CLICK × 3 / 扫描 → 名单 → 等你确认" />
  </div>
</template>

<style scoped>
.account-scene {
  font-family: var(--font-body);
}

.account-stage {
  position: absolute;
  z-index: 8;
  top: 306px;
  left: 64px;
  width: 1152px;
  height: 335px;
  display: grid;
  grid-template-columns: 334px minmax(0, 1fr);
  gap: 17px;
  animation: accountStageIn 0.95s cubic-bezier(0.16, 1, 0.3, 1) 0.25s both;
}

.scan-panel,
.report-panel {
  position: relative;
  height: 335px;
  overflow: hidden;
  border: 1px solid rgba(232, 250, 225, 0.095);
  border-radius: 19px;
  background:
    radial-gradient(ellipse 80% 75% at 0% 0%, rgba(89, 229, 255, 0.06), transparent 70%),
    linear-gradient(155deg, rgba(16, 29, 22, 0.9), rgba(7, 14, 11, 0.9));
  box-shadow: 0 28px 58px rgba(0, 0, 0, 0.31), inset 0 1px 0 rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(8px);
}

.scan-panel {
  padding: 16px 19px 13px;
  border-color: rgba(89, 229, 255, 0.21);
}

.scan-panel::before,
.report-panel::before {
  content: '';
  position: absolute;
  left: 20px;
  top: 0;
  width: 54px;
  height: 2px;
  background: var(--cyan);
  box-shadow: 0 0 12px rgba(89, 229, 255, 0.48);
}

.report-panel {
  padding: 15px 18px 13px;
  border-color: rgba(203, 255, 61, 0.19);
}

.report-panel::before {
  background: var(--lime);
  box-shadow: 0 0 12px rgba(203, 255, 61, 0.45);
}

.scan-panel__top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-family: var(--font-mono);
  font-size: 7.5px;
  letter-spacing: 0.1em;
  color: #8ca899;
}

.scan-panel__top i {
  color: #496556;
  font-style: normal;
}

.scan-panel__status {
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 6.5px;
  color: #87dbea;
}

.scan-panel__status i {
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: #5f8e96;
  transition: background 0.35s ease, box-shadow 0.35s ease;
}

.account-scene:not(.account-scene--step-0) .scan-panel__status i {
  background: var(--cyan);
  box-shadow: 0 0 7px rgba(89, 229, 255, 0.8);
  animation: accountBlink 1.35s ease-in-out infinite;
}

.scan-panel__title {
  margin-top: 9px;
  font-size: 25px;
  font-weight: 750;
  line-height: 1.18;
  letter-spacing: 0.01em;
  color: #edf5ea;
}

.scan-panel__title strong {
  font-family: var(--font-display);
  font-size: 33px;
  font-weight: 700;
  letter-spacing: -0.04em;
  color: var(--cyan);
}

.account-grid {
  position: relative;
  width: 275px;
  display: grid;
  grid-template-columns: repeat(5, 44px);
  gap: 8px;
  margin: 11px auto 0;
  overflow: hidden;
}

.account-dot {
  position: relative;
  width: 44px;
  height: 44px;
  display: grid;
  place-items: center;
  border: 1px solid rgba(255, 255, 255, 0.085);
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.025);
  font-family: var(--font-mono);
  font-size: 8px;
  font-weight: 500;
  color: #688174;
  opacity: 0.35;
  transform: scale(0.86);
  transition:
    opacity 0.46s ease,
    transform 0.46s cubic-bezier(0.2, 1.4, 0.3, 1),
    color 0.46s ease,
    border-color 0.46s ease,
    background 0.46s ease,
    box-shadow 0.46s ease;
  transition-delay: calc(var(--i) * 30ms);
}

.account-dot > span {
  position: relative;
  z-index: 2;
}

.account-dot > i {
  position: absolute;
  right: 3px;
  bottom: 3px;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #6b8f82;
  box-shadow: 0 0 0 2px #0e1b15;
  opacity: 0;
  transition: opacity 0.3s ease;
  transition-delay: calc(var(--i) * 30ms + 150ms);
}

.account-dot.is-scanned {
  opacity: 1;
  transform: scale(1);
  border-color: rgba(89, 229, 255, 0.26);
  background: rgba(89, 229, 255, 0.06);
  color: #a8ced1;
  box-shadow: 0 0 13px rgba(89, 229, 255, 0.045);
}

.account-dot.is-scanned > i {
  opacity: 1;
}

.account-dot--stale.is-scanned {
  border-color: rgba(255, 139, 104, 0.73);
  background: rgba(255, 139, 104, 0.12);
  color: #ffc1ad;
  box-shadow: 0 0 0 1px rgba(255, 139, 104, 0.1), 0 0 16px rgba(255, 139, 104, 0.13);
}

.account-dot--stale.is-scanned > i {
  background: var(--coral);
  box-shadow: 0 0 0 2px #151610, 0 0 7px rgba(255, 139, 104, 0.8);
}

.account-dot--uncertain.is-scanned {
  border-color: rgba(255, 200, 87, 0.66);
  background: rgba(255, 200, 87, 0.09);
  color: #ffe0a0;
}

.account-dot--uncertain.is-scanned > i {
  background: #ffc857;
  box-shadow: 0 0 0 2px #15160f, 0 0 7px rgba(255, 200, 87, 0.76);
}

.account-grid__scan {
  position: absolute;
  z-index: 4;
  left: 0;
  right: 0;
  top: 0;
  height: 2px;
  background: linear-gradient(90deg, transparent, #c1f8ff 30%, var(--cyan) 52%, transparent);
  box-shadow: 0 0 16px 2px rgba(89, 229, 255, 0.24);
  opacity: 0;
  pointer-events: none;
}

.account-scene--step-1 .account-grid__scan {
  animation: accountGridScan 1.55s ease-in-out 0.2s infinite;
}

.scan-legend {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-top: 10px;
  font-size: 8.5px;
  color: #869e8f;
  white-space: nowrap;
}

.scan-legend span {
  display: flex;
  align-items: center;
  gap: 4px;
}

.scan-legend__dot {
  width: 5px;
  height: 5px;
  border-radius: 50%;
}

.scan-legend__dot--normal { background: #6aa8b0; }
.scan-legend__dot--stale { background: var(--coral); }
.scan-legend__dot--uncertain { background: #ffc857; }

.report-head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 10px;
}

.report-head__label {
  display: flex;
  align-items: center;
  gap: 6px;
  font-family: var(--font-mono);
  font-size: 7.5px;
  letter-spacing: 0.1em;
  color: var(--lime);
}

.report-head__label > span {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--lime);
  box-shadow: 0 0 7px rgba(203, 255, 61, 0.74);
}

.report-head__label i {
  color: #4f6a58;
  font-style: normal;
}

.report-head__label em {
  padding: 2px 4px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 3px;
  font-family: var(--font-body);
  font-size: 7px;
  font-style: normal;
  letter-spacing: 0.04em;
  color: #7d9687;
}

.report-head h2 {
  margin: 3px 0 0;
  font-size: 23px;
  font-weight: 800;
  line-height: 1.15;
  letter-spacing: 0.012em;
  color: #f0f6ec;
}

.report-head__status {
  flex: none;
  margin-top: 3px;
  padding: 5px 8px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 5px;
  font-family: var(--font-mono);
  font-size: 6.5px;
  letter-spacing: 0.075em;
  color: #839b8b;
  white-space: nowrap;
  transition: all 0.4s ease;
}

.account-scene--step-2 .report-head__status {
  border-color: rgba(203, 255, 61, 0.31);
  color: var(--lime);
}

.account-scene--step-3 .report-head__status {
  border-color: rgba(255, 139, 104, 0.42);
  background: rgba(255, 139, 104, 0.07);
  color: #ffbeaa;
}

.report-group {
  margin-top: 9px;
}

.report-group__head {
  display: flex;
  align-items: center;
  gap: 8px;
  height: 17px;
  margin-bottom: 4px;
  font-size: 10.5px;
  font-weight: 600;
  letter-spacing: 0.02em;
  color: #d2e2d5;
}

.report-group__head > span {
  display: flex;
  align-items: center;
  gap: 6px;
}

.report-group__head i {
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: var(--coral);
  box-shadow: 0 0 6px rgba(255, 139, 104, 0.7);
}

.report-group__head small {
  margin-left: auto;
  font-size: 8.5px;
  font-weight: 400;
  color: #7b9284;
}

.report-group--uncertain {
  margin-top: 7px;
}

.report-group--uncertain .report-group__head i {
  background: #ffc857;
  box-shadow: 0 0 6px rgba(255, 200, 87, 0.65);
}

.report-row {
  position: relative;
  height: 36px;
  display: grid;
  grid-template-columns: 28px 146px minmax(0, 1fr) 131px auto;
  align-items: center;
  gap: 9px;
  margin-top: 4px;
  padding: 0 8px;
  border: 1px solid rgba(255, 255, 255, 0.065);
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.026);
  opacity: 0.25;
  transform: translateY(5px);
  transition:
    opacity 0.5s ease,
    transform 0.5s cubic-bezier(0.16, 1, 0.3, 1),
    border-color 0.4s ease,
    background 0.4s ease;
  transition-delay: calc(var(--i, 0) * 90ms);
}

.account-scene:not(.account-scene--step-0):not(.account-scene--step-1) .report-row {
  opacity: 1;
  transform: translateY(0);
  border-color: rgba(255, 139, 104, 0.19);
  background: rgba(255, 139, 104, 0.037);
}

.account-scene--step-2 .report-row--uncertain,
.account-scene--step-3 .report-row--uncertain {
  border-color: rgba(255, 200, 87, 0.21);
  background: rgba(255, 200, 87, 0.037);
}

.report-avatar {
  width: 26px;
  height: 26px;
  display: grid;
  place-items: center;
  border-radius: 50%;
  background: linear-gradient(145deg, rgba(255, 139, 104, 0.33), rgba(255, 139, 104, 0.11));
  border: 1px solid rgba(255, 139, 104, 0.36);
  font-family: var(--font-display);
  font-size: 11px;
  font-weight: 650;
  color: #ffd0c1;
}

.report-row--uncertain .report-avatar {
  border-color: rgba(255, 200, 87, 0.36);
  background: linear-gradient(145deg, rgba(255, 200, 87, 0.28), rgba(255, 200, 87, 0.08));
  color: #ffe4a7;
}

.report-name {
  min-width: 0;
  display: flex;
  align-items: baseline;
  gap: 6px;
  white-space: nowrap;
}

.report-name strong {
  font-size: 11.5px;
  font-weight: 600;
  color: #dce8dd;
}

.report-name small {
  font-family: var(--font-mono);
  font-size: 7px;
  color: #708c7c;
}

.report-link {
  font-family: var(--font-mono);
  font-size: 8.5px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  color: #86a698;
}

.report-date {
  font-size: 10px;
  font-weight: 500;
  white-space: nowrap;
  color: #ffc1ad;
}

.report-row--uncertain .report-date {
  color: #ffe0a0;
}

.report-chip {
  padding: 4px 6px;
  border: 1px solid rgba(255, 139, 104, 0.29);
  border-radius: 4px;
  background: rgba(255, 139, 104, 0.065);
  font-size: 8px;
  font-weight: 500;
  color: #ffb9a4;
  white-space: nowrap;
}

.report-chip--uncertain {
  border-color: rgba(255, 200, 87, 0.28);
  background: rgba(255, 200, 87, 0.055);
  color: #ffe0a0;
}

.confirm-gate {
  position: absolute;
  left: 18px;
  right: 18px;
  bottom: 13px;
  height: 44px;
  display: flex;
  align-items: center;
  gap: 9px;
  padding: 0 10px 0 8px;
  border: 1px solid rgba(255, 255, 255, 0.085);
  border-radius: 10px;
  background: rgba(7, 13, 10, 0.72);
  transition: border-color 0.4s ease, box-shadow 0.4s ease, background 0.4s ease;
}

.confirm-gate__lock {
  flex: none;
  width: 28px;
  height: 28px;
  display: grid;
  place-items: center;
  border: 1px solid rgba(255, 255, 255, 0.11);
  border-radius: 7px;
  background: rgba(255, 255, 255, 0.03);
  color: #7f9a8a;
  transition: all 0.4s ease;
}

.confirm-gate__copy {
  display: flex;
  flex-direction: column;
  gap: 1px;
}

.confirm-gate__copy small {
  font-family: var(--font-mono);
  font-size: 6px;
  letter-spacing: 0.11em;
  color: #7c9485;
}

.confirm-gate__copy strong {
  font-size: 12px;
  font-weight: 550;
  letter-spacing: 0.02em;
  color: #d7e5d8;
  white-space: nowrap;
}

.confirm-gate__copy span {
  color: #8da596;
  font-weight: 400;
}

.confirm-gate__status {
  display: flex;
  align-items: center;
  gap: 5px;
  margin-left: auto;
  font-family: var(--font-mono);
  font-size: 6.5px;
  font-weight: 500;
  letter-spacing: 0.055em;
  color: #7e9788;
  white-space: nowrap;
}

.confirm-gate__status i {
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: #657f70;
}

.confirm-gate__button {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  height: 26px;
  padding: 0 8px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 5px;
  background: rgba(255, 255, 255, 0.04);
  font-size: 9.5px;
  color: #95ad9d;
  white-space: nowrap;
}

.account-scene:not(.account-scene--step-0):not(.account-scene--step-1) .confirm-gate {
  border-color: rgba(255, 139, 104, 0.44);
  background: rgba(35, 24, 18, 0.62);
  box-shadow: 0 0 22px rgba(255, 139, 104, 0.08);
}

.account-scene:not(.account-scene--step-0):not(.account-scene--step-1) .confirm-gate__lock {
  border-color: rgba(255, 139, 104, 0.44);
  background: rgba(255, 139, 104, 0.1);
  color: #ffb09b;
}

.account-scene:not(.account-scene--step-0):not(.account-scene--step-1) .confirm-gate__status {
  color: #ffbba8;
}

.account-scene:not(.account-scene--step-0):not(.account-scene--step-1) .confirm-gate__status i {
  background: var(--coral);
  box-shadow: 0 0 7px rgba(255, 139, 104, 0.8);
}

.account-scene--step-3 .confirm-gate {
  animation: gatePulse 2.25s ease-in-out infinite;
}

.account-scene:not(.account-scene--step-0):not(.account-scene--step-1) .confirm-gate__button {
  border-color: rgba(255, 139, 104, 0.42);
  background: rgba(255, 139, 104, 0.13);
  color: #ffd1c5;
}

@keyframes accountStageIn {
  from { opacity: 0; transform: translateY(24px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes accountBlink {
  0%, 100% { opacity: 0.45; }
  50% { opacity: 1; }
}

@keyframes accountGridScan {
  0% { top: 0; opacity: 0; }
  12% { opacity: 0.95; }
  78% { top: 100%; opacity: 0.8; }
  92%, 100% { top: 100%; opacity: 0; }
}

@keyframes gatePulse {
  0%, 100% { box-shadow: 0 0 20px rgba(255, 139, 104, 0.06); border-color: rgba(255, 139, 104, 0.38); }
  50% { box-shadow: 0 0 33px rgba(255, 139, 104, 0.15); border-color: rgba(255, 139, 104, 0.63); }
}

@media (prefers-reduced-motion: reduce) {
  .account-scene *, .account-scene *::before, .account-scene *::after {
    animation: none !important;
  }
}
</style>
