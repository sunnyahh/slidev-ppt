<script setup lang="ts">
import { computed } from 'vue'

const props = withDefaults(defineProps<{
  step?: number
}>(), {
  step: 0,
})

const plan = ['打开目录页', '逐本读详情', '汇总成表格']
const actions = ['打开网页', '点击按钮', '填写内容', '上传图片']
const statusCopy = [
  'READY · 点击 / 空格，逐步点亮',
  '01 / 目标已发出',
  '02 / 步骤已生成',
  '03 / 执行完成',
]
const statusTone = ['idle', 'coral', 'cyan', 'lime']

const stage = computed(() => Math.max(0, Math.min(3, Number(props.step) || 0)))
const status = computed(() => statusCopy[stage.value])
const tone = computed(() => statusTone[stage.value])
</script>

<template>
  <section
    class="flow"
    :class="[`flow--step-${stage}`, `flow--${tone}`]"
    aria-label="Playwright MCP 工作流程：你说目标，Agent 决定步骤，Playwright 负责执行"
  >
    <div class="flow__header">
      <div class="flow__legend">
        <span class="flow__legend-dot" />
        <span class="flow__legend-main">EXECUTION FLOW</span>
        <span class="flow__legend-slash">/</span>
        <span class="flow__legend-cn">从一句话，到一次点击</span>
      </div>
      <div class="flow__status" :class="`flow__status--${tone}`">
        <span class="flow__meter" aria-hidden="true">
          <i :class="{ 'is-on': stage >= 1 }" />
          <i :class="{ 'is-on': stage >= 2 }" />
          <i :class="{ 'is-on': stage >= 3 }" />
        </span>
        <span class="flow__status-text">{{ status }}<b v-if="stage === 3">✓</b></span>
      </div>
    </div>

    <div class="flow__track">
      <article class="role role--user" :class="{ 'is-active': stage >= 1 }">
        <span class="role__sheen" />
        <div class="role__top">
          <span class="role__no">01</span>
          <span class="role__name">YOU</span>
          <span class="role__icon" aria-hidden="true">
            <svg viewBox="0 0 18 18" width="17" height="17" fill="none" stroke="currentColor" stroke-width="1.3" stroke-linecap="round" stroke-linejoin="round">
              <path d="M3 3.6h12v8.2H9.1L5.8 14.5v-2.7H3z" />
              <path d="M6 7h6M6 9.3h3.6" />
            </svg>
          </span>
        </div>
        <div class="role__body">
          <h3>说目标</h3>
          <div class="user-utterance">
            <span>“</span>整理前 2 页，做成表格。<span>”</span>
          </div>
        </div>
      </article>

      <div
        class="connector connector--goal"
        :class="{ 'is-live': stage >= 1, 'is-flowing': stage >= 1 }"
        aria-hidden="true"
      >
        <span class="connector__label">你的目标</span>
        <div class="connector__rail">
          <span class="connector__fill" />
          <i class="packet packet--one" />
          <i class="packet packet--two" />
        </div>
        <span class="connector__arrow" />
      </div>

      <article class="role role--agent" :class="{ 'is-active': stage >= 2 }">
        <span class="role__sheen" />
        <div class="role__top">
          <span class="role__no">02</span>
          <span class="role__name">AGENT</span>
          <span class="role__icon" aria-hidden="true">
            <svg viewBox="0 0 18 18" width="17" height="17" fill="none" stroke="currentColor" stroke-width="1.1" stroke-linecap="round">
              <circle cx="9" cy="9" r="2.2" fill="currentColor" stroke="none" />
              <circle cx="14.4" cy="3.7" r="1.2" fill="currentColor" stroke="none" />
              <circle cx="14.4" cy="14.3" r="1.2" fill="currentColor" stroke="none" />
              <circle cx="3.6" cy="3.7" r="1.2" fill="currentColor" stroke="none" />
              <circle cx="3.6" cy="14.3" r="1.2" fill="currentColor" stroke="none" />
              <path d="M10.8 7.4 13.2 4.8M10.8 10.6 13.2 13.2M7.2 7.4 4.8 4.8M7.2 10.6 4.8 13.2" />
            </svg>
          </span>
        </div>
        <div class="role__body">
          <h3>决定步骤</h3>
          <ol class="plan">
            <li v-for="(item, index) in plan" :key="item" :style="{ '--i': index }">
              <span class="plan__mark" />
              <span>{{ item }}</span>
              <em>0{{ index + 1 }}</em>
            </li>
          </ol>
        </div>
      </article>

      <div
        class="connector connector--mcp"
        :class="{ 'is-live': stage >= 2, 'is-flowing': stage >= 2 }"
        aria-hidden="true"
      >
        <div class="connector__rail">
          <span class="connector__fill" />
          <i class="packet packet--one" />
          <i class="packet packet--two" />
        </div>
        <div class="mcp-chip">
          <span class="mcp-chip__port"><i /><i /><i /></span>
          <span>MCP</span>
          <span class="mcp-chip__status" />
        </div>
        <span class="mcp-note">AI 的 “USB 接口”</span>
      </div>

      <article class="role role--playwright" :class="{ 'is-active': stage >= 3 }">
        <span class="role__sheen" />
        <div class="role__top">
          <span class="role__no">03</span>
          <span class="role__name">PLAYWRIGHT</span>
          <span class="role__icon" aria-hidden="true">
            <svg viewBox="0 0 18 18" width="17" height="17" fill="currentColor">
              <path d="M4 2.4v13l3.3-3 2.2 3.9 2.2-1.2-2.2-3.8h4.4z" />
            </svg>
          </span>
        </div>
        <div class="role__body">
          <h3>负责执行</h3>
          <div class="actions">
            <span v-for="(action, index) in actions" :key="action" :style="{ '--i': index }">
              <i />{{ action }}
            </span>
          </div>
        </div>
      </article>
    </div>
  </section>
</template>

<style scoped>
.flow {
  position: absolute;
  z-index: 8;
  top: 312px;
  left: 48px;
  width: 1184px;
  height: 294px;
  overflow: hidden;
  border: 1px solid rgba(232, 250, 225, 0.095);
  border-radius: 25px;
  background:
    radial-gradient(ellipse 31% 90% at 67% 56%, rgba(203, 255, 61, 0.065), transparent 70%),
    radial-gradient(ellipse 24% 82% at 35% 48%, rgba(89, 229, 255, 0.055), transparent 76%),
    linear-gradient(180deg, rgba(16, 28, 22, 0.88), rgba(7, 13, 10, 0.87));
  box-shadow:
    0 28px 70px rgba(0, 0, 0, 0.38),
    inset 0 1px 0 rgba(255, 255, 255, 0.055);
  backdrop-filter: blur(8px);
  animation: flowIn 0.95s cubic-bezier(0.16, 1, 0.3, 1) 0.3s both;
}

.flow::before {
  content: '';
  position: absolute;
  inset: 0;
  pointer-events: none;
  background-image: radial-gradient(rgba(214, 245, 205, 0.2) 0.7px, transparent 0.7px);
  background-size: 20px 20px;
  opacity: 0.25;
  mask-image: linear-gradient(90deg, transparent, #000 24%, #000 78%, transparent);
}

.flow::after {
  content: '';
  position: absolute;
  top: 0;
  left: 32px;
  width: 170px;
  height: 1px;
  background: linear-gradient(90deg, rgba(203, 255, 61, 0.86), transparent);
  box-shadow: 0 0 14px rgba(203, 255, 61, 0.42);
}

.flow__header {
  position: absolute;
  z-index: 3;
  top: 16px;
  left: 26px;
  right: 26px;
  height: 21px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-family: var(--font-mono);
}

.flow__legend {
  display: flex;
  align-items: center;
  gap: 7px;
  font-size: 9px;
  letter-spacing: 0.12em;
  color: #899f91;
  white-space: nowrap;
}

.flow__legend-dot {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--lime);
  box-shadow: 0 0 7px rgba(203, 255, 61, 0.8);
}

.flow__legend-main {
  color: #c8d9cc;
  font-weight: 600;
}

.flow__legend-slash {
  margin: 0 1px;
  color: #486153;
}

.flow__legend-cn {
  font-family: var(--font-body);
  font-size: 10px;
  letter-spacing: 0.06em;
  color: #819789;
}

.flow__status {
  display: flex;
  align-items: center;
  gap: 11px;
  color: #c7d7cb;
  font-family: var(--font-body);
  font-size: 10.5px;
  font-weight: 500;
  letter-spacing: 0.045em;
  white-space: nowrap;
}

.flow__meter {
  display: flex;
  align-items: center;
  gap: 4px;
}

.flow__meter i {
  width: 19px;
  height: 3px;
  border-radius: 2px;
  background: rgba(255, 255, 255, 0.12);
  transition: background 0.35s ease, box-shadow 0.35s ease;
}

.flow__meter i:nth-child(1).is-on {
  background: var(--coral);
  box-shadow: 0 0 8px rgba(255, 139, 104, 0.48);
}

.flow__meter i:nth-child(2).is-on {
  background: var(--cyan);
  box-shadow: 0 0 8px rgba(89, 229, 255, 0.48);
}

.flow__meter i:nth-child(3).is-on {
  background: var(--lime);
  box-shadow: 0 0 8px rgba(203, 255, 61, 0.48);
}

.flow__status--idle .flow__status-text {
  color: #a8bbad;
  animation: readyPulse 2.1s ease-in-out infinite;
}

.flow__status--coral .flow__status-text {
  color: #ffb8a2;
}

.flow__status--cyan .flow__status-text {
  color: #8eeeff;
}

.flow__status--lime .flow__status-text {
  color: var(--lime);
}

.flow__status-text b {
  display: inline-grid;
  place-items: center;
  width: 14px;
  height: 14px;
  margin-left: 5px;
  border-radius: 50%;
  background: var(--lime);
  color: #0a130a;
  font-family: var(--font-mono);
  font-size: 9px;
  font-weight: 700;
  line-height: 1;
  vertical-align: -2px;
  box-shadow: 0 0 12px rgba(203, 255, 61, 0.38);
  animation: successPop 0.55s cubic-bezier(0.2, 1.4, 0.35, 1) both;
}

.flow__track {
  position: absolute;
  z-index: 2;
  top: 57px;
  left: 28px;
  right: 28px;
  height: 202px;
  display: grid;
  grid-template-columns: 222px minmax(0, 1fr) 262px minmax(0, 1fr) 292px;
  align-items: stretch;
}

.role {
  --accent: var(--lime);
  --accent-rgb: 203, 255, 61;
  position: relative;
  height: 100%;
  overflow: hidden;
  padding: 14px 17px 14px;
  border: 1px solid rgba(232, 250, 225, 0.085);
  border-radius: 16px;
  background: linear-gradient(155deg, rgba(255, 255, 255, 0.052), rgba(255, 255, 255, 0.018));
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.035);
  opacity: 0.8;
  transition:
    opacity 0.45s ease,
    border-color 0.45s ease,
    box-shadow 0.45s ease,
    background 0.45s ease,
    transform 0.45s cubic-bezier(0.16, 1, 0.3, 1);
}

.role::before {
  content: '';
  position: absolute;
  z-index: 2;
  top: -1px;
  left: 17px;
  width: 38px;
  height: 2px;
  border-radius: 0 0 2px 2px;
  background: var(--accent);
  opacity: 0.62;
  transition: width 0.55s cubic-bezier(0.16, 1, 0.3, 1), opacity 0.35s ease, box-shadow 0.35s ease;
}

.role.is-active {
  opacity: 1;
  transform: translateY(-2px);
  border-color: rgba(var(--accent-rgb), 0.5);
  background:
    radial-gradient(ellipse 75% 80% at 12% 0%, rgba(var(--accent-rgb), 0.13), transparent 70%),
    linear-gradient(155deg, rgba(var(--accent-rgb), 0.07), rgba(255, 255, 255, 0.025) 58%);
  box-shadow:
    0 0 0 1px rgba(var(--accent-rgb), 0.08),
    0 0 36px rgba(var(--accent-rgb), 0.105),
    inset 0 1px 0 rgba(255, 255, 255, 0.065);
}

.role.is-active::before {
  width: calc(100% - 34px);
  opacity: 1;
  box-shadow: 0 0 13px rgba(var(--accent-rgb), 0.58);
}

.role--user {
  --accent: var(--coral);
  --accent-rgb: 255, 139, 104;
}

.role--agent {
  --accent: var(--cyan);
  --accent-rgb: 89, 229, 255;
}

.role--playwright {
  --accent: var(--lime);
  --accent-rgb: 203, 255, 61;
}

.role__sheen {
  position: absolute;
  z-index: 4;
  inset: -20%;
  pointer-events: none;
  background: linear-gradient(115deg, transparent 37%, rgba(var(--accent-rgb), 0.17) 50%, transparent 63%);
  transform: translateX(-120%);
  opacity: 0;
}

.role.is-active .role__sheen {
  animation: roleSheen 1.05s cubic-bezier(0.16, 1, 0.3, 1) both;
}

.role__top,
.role__body {
  position: relative;
  z-index: 3;
}

.role__top {
  height: 19px;
  display: flex;
  align-items: center;
  gap: 8px;
  font-family: var(--font-mono);
  font-size: 9px;
  font-weight: 600;
  letter-spacing: 0.13em;
  color: var(--accent);
}

.role:not(.is-active) .role__top {
  opacity: 0.77;
}

.role__no {
  opacity: 0.68;
  font-size: 8.5px;
  font-weight: 500;
}

.role__name {
  padding-top: 1px;
}

.role__icon {
  display: inline-flex;
  margin-left: auto;
  align-items: center;
  justify-content: center;
  color: var(--accent);
  opacity: 0.8;
}

.role--agent.is-active .role__icon {
  animation: iconTurn 9s linear infinite;
  opacity: 1;
}

.role--user.is-active .role__icon {
  animation: iconNudge 2.1s ease-in-out infinite;
  opacity: 1;
}

.role--playwright.is-active .role__icon {
  animation: iconTap 2.1s ease-in-out infinite;
  opacity: 1;
}

.role h3 {
  margin: 9px 0 0;
  font-family: var(--font-body);
  font-size: 28px;
  font-weight: 800;
  line-height: 1.16;
  letter-spacing: 0.012em;
  color: #f0f6ec;
}

.role.is-active h3 {
  text-shadow: 0 0 24px rgba(var(--accent-rgb), 0.14);
}

.user-utterance {
  display: inline-flex;
  align-items: center;
  margin-top: 16px;
  padding: 7px 10px 7px 8px;
  border: 1px solid rgba(255, 139, 104, 0.21);
  border-radius: 10px 10px 10px 3px;
  background: rgba(255, 139, 104, 0.07);
  font-family: var(--font-body);
  font-size: 13.5px;
  font-weight: 500;
  line-height: 1.4;
  letter-spacing: 0.005em;
  color: #f0e6df;
  white-space: nowrap;
  transition: background 0.4s ease, border-color 0.4s ease, box-shadow 0.4s ease;
}

.user-utterance > span {
  font-family: Georgia, serif;
  font-size: 17px;
  line-height: 0.8;
  color: var(--coral);
}

.user-utterance > span:first-child {
  margin-right: 2px;
  transform: translateY(2px);
}

.user-utterance > span:last-child {
  margin-left: 1px;
  transform: translateY(3px);
}

.role--user.is-active .user-utterance {
  border-color: rgba(255, 139, 104, 0.46);
  background: rgba(255, 139, 104, 0.11);
  box-shadow: 0 0 24px rgba(255, 139, 104, 0.08);
}

.plan {
  display: flex;
  flex-direction: column;
  gap: 3px;
  margin: 9px 0 0;
  padding: 0;
  list-style: none;
}

.plan li {
  display: flex;
  align-items: center;
  gap: 8px;
  font-family: var(--font-body);
  font-size: 12.3px;
  font-weight: 500;
  line-height: 1.55;
  color: #a8bbad;
  transition: color 0.35s ease;
  transition-delay: calc(var(--i) * 80ms);
}

.plan__mark {
  position: relative;
  flex: none;
  width: 13px;
  height: 13px;
  border: 1px solid rgba(89, 229, 255, 0.36);
  border-radius: 50%;
  background: rgba(89, 229, 255, 0.035);
  transition: background 0.35s ease, border-color 0.35s ease, box-shadow 0.35s ease;
  transition-delay: calc(var(--i) * 80ms);
}

.plan__mark::after {
  content: '';
  position: absolute;
  left: 4px;
  top: 2px;
  width: 3px;
  height: 6px;
  border-right: 1.7px solid #061316;
  border-bottom: 1.7px solid #061316;
  transform: rotate(40deg) scale(0);
  transition: transform 0.32s cubic-bezier(0.2, 1.4, 0.3, 1);
  transition-delay: calc(var(--i) * 80ms + 80ms);
}

.plan em {
  margin-left: auto;
  font-family: var(--font-mono);
  font-size: 7.5px;
  font-style: normal;
  font-weight: 400;
  letter-spacing: 0.03em;
  color: #506b5c;
}

.role--agent.is-active .plan li {
  color: #d8e9e8;
}

.role--agent.is-active .plan__mark {
  border-color: var(--cyan);
  background: var(--cyan);
  box-shadow: 0 0 9px rgba(89, 229, 255, 0.3);
}

.role--agent.is-active .plan__mark::after {
  transform: rotate(40deg) scale(1);
}

.actions {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 6px;
  margin-top: 12px;
}

.actions > span {
  display: flex;
  align-items: center;
  gap: 6px;
  height: 29px;
  padding: 0 9px;
  border: 1px solid rgba(232, 250, 225, 0.09);
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.028);
  font-family: var(--font-body);
  font-size: 12px;
  font-weight: 500;
  letter-spacing: 0.015em;
  color: #9fb4a5;
  white-space: nowrap;
  transition: border-color 0.4s ease, background 0.4s ease, color 0.4s ease;
  transition-delay: calc(var(--i) * 55ms);
}

.actions > span i {
  flex: none;
  width: 4px;
  height: 4px;
  border: 1px solid rgba(203, 255, 61, 0.42);
  border-radius: 1px;
  background: transparent;
  transition: background 0.4s ease, box-shadow 0.4s ease;
  transition-delay: calc(var(--i) * 55ms);
}

.role--playwright.is-active .actions > span {
  border-color: rgba(203, 255, 61, 0.31);
  background: rgba(203, 255, 61, 0.075);
  color: #e7f7cd;
  animation: actionPulse 2.8s ease-in-out infinite;
  animation-delay: calc(var(--i) * 220ms);
}

.role--playwright.is-active .actions > span i {
  background: var(--lime);
  box-shadow: 0 0 7px rgba(203, 255, 61, 0.68);
}

.connector {
  position: relative;
  height: 100%;
  pointer-events: none;
}

.connector--goal {
  --from: #ff8b68;
  --to: #59e5ff;
  --glow: rgba(89, 229, 255, 0.56);
}

.connector--mcp {
  --from: #59e5ff;
  --to: #cbff3d;
  --glow: rgba(203, 255, 61, 0.6);
}

.connector__label {
  position: absolute;
  top: 65px;
  width: 100%;
  text-align: center;
  font-family: var(--font-body);
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.12em;
  color: #768d7f;
  transition: color 0.4s ease;
}

.connector--goal.is-live .connector__label {
  color: #ffc0ab;
}

.connector__rail {
  position: absolute;
  top: 97px;
  left: 0;
  right: 0;
  height: 2px;
  border-radius: 99px;
  background: rgba(255, 255, 255, 0.115);
}

.connector__fill {
  position: absolute;
  inset: 0;
  border-radius: inherit;
  background: linear-gradient(90deg, var(--from), var(--to));
  transform: scaleX(0);
  transform-origin: 0 50%;
  transition: transform 0.75s cubic-bezier(0.16, 1, 0.3, 1), box-shadow 0.4s ease;
}

.connector.is-live .connector__fill {
  transform: scaleX(1);
  box-shadow: 0 0 11px var(--glow);
}

.connector__arrow {
  position: absolute;
  top: 97px;
  right: 0;
  width: 7px;
  height: 7px;
  border-top: 2px solid var(--to);
  border-right: 2px solid var(--to);
  transform: translateY(-50%) rotate(45deg);
  opacity: 0.3;
  transition: opacity 0.4s ease, filter 0.4s ease;
}

.connector.is-live .connector__arrow {
  opacity: 1;
  filter: drop-shadow(0 0 4px var(--glow));
}

.packet {
  position: absolute;
  top: 50%;
  left: 0;
  width: 6px;
  height: 6px;
  margin-top: -3px;
  border-radius: 50%;
  background: var(--to);
  box-shadow: 0 0 11px 3px var(--glow);
  opacity: 0;
}

.connector.is-flowing .packet {
  animation: packetTravel 1.9s linear infinite;
  animation-delay: 0.42s;
}

.connector.is-flowing .packet--two {
  animation-delay: 1.37s;
}

.connector--mcp .connector__rail {
  top: 98px;
}

.mcp-chip {
  position: absolute;
  z-index: 2;
  top: 80px;
  left: 50%;
  height: 36px;
  display: flex;
  align-items: center;
  gap: 7px;
  padding: 0 12px 0 10px;
  border: 1px solid rgba(203, 255, 61, 0.32);
  border-radius: 10px;
  background: #0a1510;
  box-shadow: 0 0 0 4px rgba(7, 13, 10, 0.97);
  transform: translateX(-50%);
  font-family: var(--font-display);
  font-size: 14.5px;
  font-weight: 700;
  line-height: 1;
  letter-spacing: 0.085em;
  color: #ddffa3;
  transition: border-color 0.4s ease, color 0.4s ease, box-shadow 0.4s ease;
}

.mcp-chip__port {
  display: inline-flex;
  align-items: center;
  gap: 2px;
  width: 18px;
  height: 10px;
  padding: 0 3px;
  border: 1.3px solid currentColor;
  border-radius: 5px;
}

.mcp-chip__port i {
  width: 2px;
  height: 2px;
  border-radius: 50%;
  background: currentColor;
}

.mcp-chip__status {
  width: 5px;
  height: 5px;
  margin-left: 1px;
  border-radius: 50%;
  background: #526c5b;
  transition: background 0.4s ease, box-shadow 0.4s ease;
}

.connector--mcp.is-live .mcp-chip {
  border-color: var(--lime);
  color: var(--lime);
  box-shadow:
    0 0 0 4px rgba(7, 13, 10, 0.97),
    0 0 25px rgba(203, 255, 61, 0.27),
    inset 0 0 15px rgba(203, 255, 61, 0.085);
  animation: chipGlow 2.4s ease-in-out infinite;
}

.connector--mcp.is-live .mcp-chip__status {
  background: var(--lime);
  box-shadow: 0 0 8px rgba(203, 255, 61, 0.85);
}

.mcp-note {
  position: absolute;
  top: 128px;
  left: 50%;
  width: 190px;
  transform: translateX(-50%);
  text-align: center;
  font-family: var(--font-body);
  font-size: 10.5px;
  font-weight: 500;
  letter-spacing: 0.045em;
  color: #8ba393;
  white-space: nowrap;
  transition: color 0.4s ease;
}

.connector--mcp.is-live .mcp-note {
  color: #cde2b5;
}

@keyframes flowIn {
  from { opacity: 0; transform: translateY(30px) scale(0.985); }
  to { opacity: 1; transform: translateY(0) scale(1); }
}

@keyframes readyPulse {
  0%, 100% { opacity: 0.62; }
  50% { opacity: 1; }
}

@keyframes roleSheen {
  0% { transform: translateX(-120%); opacity: 0; }
  22% { opacity: 1; }
  100% { transform: translateX(120%); opacity: 0; }
}

@keyframes iconTurn {
  to { transform: rotate(360deg); }
}

@keyframes iconNudge {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-2px); }
}

@keyframes iconTap {
  0%, 100% { transform: translate(0, 0) scale(1); }
  50% { transform: translate(-1px, 1px) scale(0.9); }
}

@keyframes actionPulse {
  0%, 100% { border-color: rgba(203, 255, 61, 0.26); }
  50% { border-color: rgba(203, 255, 61, 0.54); box-shadow: 0 0 12px rgba(203, 255, 61, 0.055); }
}

@keyframes packetTravel {
  0% { left: 0%; opacity: 0; }
  10% { opacity: 1; }
  87% { left: calc(100% - 6px); opacity: 1; }
  100% { left: calc(100% - 6px); opacity: 0; }
}

@keyframes chipGlow {
  0%, 100% { box-shadow: 0 0 0 4px rgba(7, 13, 10, 0.97), 0 0 20px rgba(203, 255, 61, 0.2), inset 0 0 15px rgba(203, 255, 61, 0.075); }
  50% { box-shadow: 0 0 0 4px rgba(7, 13, 10, 0.97), 0 0 31px rgba(203, 255, 61, 0.34), inset 0 0 15px rgba(203, 255, 61, 0.12); }
}

@keyframes successPop {
  from { transform: scale(0.2) rotate(-25deg); opacity: 0; }
  to { transform: scale(1) rotate(0); opacity: 1; }
}

@media (prefers-reduced-motion: reduce) {
  .flow,
  .flow *,
  .flow *::before,
  .flow *::after {
    animation: none !important;
  }
}
</style>
