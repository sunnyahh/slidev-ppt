<script setup lang="ts">
import AmbientBackdrop from './AmbientBackdrop.vue'
import DeckFooter from './DeckFooter.vue'
import DeckHeader from './DeckHeader.vue'
</script>

<template>
  <div class="principle-scene scene">
    <AmbientBackdrop variant="bridge" />
    <DeckHeader />

    <div class="principle-kicker">
      <span class="principle-kicker__index">PRINCIPLE</span>
      <span class="principle-kicker__cn">自动化心法</span>
      <span class="principle-kicker__en">START SMALL, THEN SCALE</span>
      <span class="principle-kicker__rule" />
    </div>

    <h1 class="principle-title" aria-label="先跑通少量，再扩大范围">
      <span class="principle-title__line"><span>先跑通</span><span class="principle-title__lime">少量。</span></span>
      <span class="principle-title__line"><span>再扩大</span><span class="principle-title__cyan">范围。</span></span>
    </h1>

    <p class="principle-lede">
      不是一上来就全量托管，<br>
      而是让每一步都<strong>可验证、可停止、可确认</strong>。
    </p>

    <div class="principle-steps">
      <span><i>01</i>先做小范围</span>
      <b>→</b>
      <span><i>02</i>看真实结果</span>
      <b>→</b>
      <span><i>03</i>再逐步放大</span>
    </div>

    <div class="scale-visual" aria-hidden="true">
      <div class="scale-visual__aura" />
      <div class="scale-orbit scale-orbit--ticks" />
      <div class="scale-orbit scale-orbit--dash" />
      <div class="scale-orbit scale-orbit--inner" />

      <span class="scale-ripple scale-ripple--one" />
      <span class="scale-ripple scale-ripple--two" />
      <span class="scale-ripple scale-ripple--three" />

      <span class="scale-dot scale-dot--lime" />
      <span class="scale-dot scale-dot--cyan" />

      <div class="scale-core">
        <small>START SMALL</small>
        <strong>少量</strong>
        <span>先跑通</span>
      </div>

      <span class="scale-coordinate scale-coordinate--a">+</span>
      <span class="scale-coordinate scale-coordinate--b">+</span>
      <span class="scale-coordinate scale-coordinate--c">+</span>
      <span class="scale-coordinate scale-coordinate--d">+</span>

      <div class="scale-readout">
        <span>SMALL SCOPE</span>
        <i>→</i>
        <span>VERIFY</span>
        <i>→</i>
        <span class="scale-readout__hot">SCALE</span>
      </div>
    </div>

    <DeckFooter page="11" section="自动化心法 / 先跑通，再放大" meta="ONE PRINCIPLE / 小步验证，是效率也是安全边界" />
  </div>
</template>

<style scoped>
.principle-scene {
  font-family: var(--font-body);
}

.principle-kicker {
  position: absolute;
  z-index: 10;
  top: 103px;
  left: 64px;
  display: flex;
  align-items: center;
  gap: 10px;
  height: 23px;
  font-family: var(--font-mono);
  font-size: 9.5px;
  font-weight: 500;
  letter-spacing: 0.12em;
  color: #9bb0a2;
  animation: principleKickerIn 0.8s cubic-bezier(0.16, 1, 0.3, 1) 0.05s both;
}

.principle-kicker__index {
  display: inline-flex;
  align-items: center;
  height: 21px;
  padding: 0 8px 1px;
  border: 1px solid rgba(203, 255, 61, 0.4);
  border-radius: 4px;
  background: rgba(203, 255, 61, 0.07);
  font-size: 8.5px;
  color: var(--lime);
}

.principle-kicker__cn {
  font-family: var(--font-body);
  font-size: 13px;
  font-weight: 550;
  letter-spacing: 0.08em;
  color: #d1e0d4;
}

.principle-kicker__en {
  font-size: 8.5px;
  letter-spacing: 0.14em;
  color: #7c9585;
}

.principle-kicker__rule {
  width: 48px;
  height: 1px;
  margin-left: 1px;
  background: linear-gradient(90deg, rgba(203, 255, 61, 0.65), transparent);
}

.principle-title {
  position: absolute;
  z-index: 10;
  top: 159px;
  left: 60px;
  margin: 0;
  font-size: 108px;
  font-weight: 900;
  line-height: 1.12;
  letter-spacing: -0.048em;
  color: #f2f7ee;
  white-space: nowrap;
}

.principle-title__line {
  display: block;
  animation: principleLineIn 1s cubic-bezier(0.16, 1, 0.3, 1) both;
}

.principle-title__line:nth-child(1) {
  animation-delay: 0.13s;
}

.principle-title__line:nth-child(2) {
  animation-delay: 0.3s;
}

.principle-title__line > span {
  display: inline-block;
}

.principle-title__lime {
  color: var(--lime);
  text-shadow: 0 0 38px rgba(203, 255, 61, 0.18);
}

.principle-title__cyan {
  color: var(--cyan);
  text-shadow: 0 0 38px rgba(89, 229, 255, 0.17);
}

.principle-lede {
  position: absolute;
  z-index: 10;
  top: 440px;
  left: 66px;
  margin: 0;
  font-size: 22px;
  font-weight: 450;
  line-height: 1.75;
  letter-spacing: 0.022em;
  color: #b8cbbd;
  animation: principleLedeIn 0.9s cubic-bezier(0.16, 1, 0.3, 1) 0.58s both;
}

.principle-lede strong {
  font-weight: 600;
  color: #eff8e8;
}

.principle-steps {
  position: absolute;
  z-index: 10;
  top: 552px;
  left: 66px;
  display: flex;
  align-items: center;
  gap: 10px;
  height: 34px;
  animation: principleLedeIn 0.9s cubic-bezier(0.16, 1, 0.3, 1) 0.75s both;
}

.principle-steps span {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  height: 31px;
  padding: 0 11px 0 7px;
  border: 1px solid rgba(232, 250, 225, 0.12);
  border-radius: 999px;
  background: rgba(12, 22, 17, 0.56);
  font-size: 11px;
  font-weight: 500;
  letter-spacing: 0.035em;
  color: #b3c8b9;
  white-space: nowrap;
}

.principle-steps span i {
  display: inline-grid;
  place-items: center;
  width: 19px;
  height: 19px;
  border-radius: 50%;
  background: rgba(203, 255, 61, 0.1);
  font-family: var(--font-mono);
  font-size: 7px;
  font-style: normal;
  color: var(--lime);
}

.principle-steps b {
  font-family: var(--font-mono);
  font-size: 11px;
  font-weight: 400;
  color: #506c5d;
}

.scale-visual {
  position: absolute;
  z-index: 6;
  top: 100px;
  left: 714px;
  width: 520px;
  height: 548px;
}

.scale-visual__aura {
  position: absolute;
  left: 35px;
  top: 34px;
  width: 450px;
  height: 450px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(203, 255, 61, 0.1) 0%, rgba(89, 229, 255, 0.055) 34%, transparent 68%);
  filter: blur(15px);
  animation: scaleAura 5.8s ease-in-out infinite alternate;
}

.scale-orbit {
  position: absolute;
  left: 50%;
  top: 261px;
  border-radius: 50%;
  transform: translate(-50%, -50%);
  pointer-events: none;
}

.scale-orbit--ticks {
  width: 438px;
  height: 438px;
  background: repeating-conic-gradient(from 0deg, rgba(203, 255, 61, 0.55) 0deg 0.55deg, transparent 0.55deg 7.5deg);
  -webkit-mask: radial-gradient(farthest-side, transparent calc(100% - 12px), #000 calc(100% - 11px));
  mask: radial-gradient(farthest-side, transparent calc(100% - 12px), #000 calc(100% - 11px));
  opacity: 0.53;
  animation: scaleSpin 95s linear infinite reverse;
}

.scale-orbit--dash {
  width: 352px;
  height: 352px;
  border: 1px dashed rgba(89, 229, 255, 0.23);
  animation: scaleSpin 52s linear infinite;
}

.scale-orbit--inner {
  width: 242px;
  height: 242px;
  border: 1px solid rgba(255, 255, 255, 0.095);
}

.scale-orbit--inner::before,
.scale-orbit--inner::after {
  content: '';
  position: absolute;
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--cyan);
  box-shadow: 0 0 9px rgba(89, 229, 255, 0.8);
}

.scale-orbit--inner::before {
  right: 17%;
  top: 8%;
}

.scale-orbit--inner::after {
  left: 6%;
  bottom: 26%;
  background: var(--lime);
  box-shadow: 0 0 9px rgba(203, 255, 61, 0.8);
}

.scale-ripple {
  position: absolute;
  left: 50%;
  top: 261px;
  width: 174px;
  height: 174px;
  border: 1px solid rgba(203, 255, 61, 0.43);
  border-radius: 50%;
  transform: translate(-50%, -50%) scale(0.7);
  opacity: 0;
  animation: scaleRipple 4.8s cubic-bezier(0.18, 0.55, 0.35, 1) infinite;
}

.scale-ripple--two {
  border-color: rgba(89, 229, 255, 0.36);
  animation-delay: 1.6s;
}

.scale-ripple--three {
  border-color: rgba(203, 255, 61, 0.24);
  animation-delay: 3.2s;
}

.scale-dot {
  position: absolute;
  left: 50%;
  top: 261px;
  border-radius: 50%;
}

.scale-dot--lime {
  width: 432px;
  height: 432px;
  margin: -216px 0 0 -216px;
  animation: scaleDotSpin 22s linear infinite;
}

.scale-dot--lime::before {
  content: '';
  position: absolute;
  left: 50%;
  top: -4px;
  width: 9px;
  height: 9px;
  margin-left: -4px;
  border-radius: 50%;
  background: var(--lime);
  box-shadow: 0 0 15px 2px rgba(203, 255, 61, 0.55);
}

.scale-dot--cyan {
  width: 305px;
  height: 305px;
  margin: -152.5px 0 0 -152.5px;
  animation: scaleDotSpin 31s linear infinite reverse;
}

.scale-dot--cyan::before {
  content: '';
  position: absolute;
  right: 8%;
  top: 12%;
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--cyan);
  box-shadow: 0 0 13px 2px rgba(89, 229, 255, 0.5);
}

.scale-core {
  position: absolute;
  z-index: 4;
  left: 50%;
  top: 261px;
  width: 166px;
  height: 166px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  margin: -83px 0 0 -83px;
  border: 1.5px solid rgba(203, 255, 61, 0.62);
  border-radius: 50%;
  background:
    radial-gradient(circle at 35% 26%, rgba(222, 255, 147, 0.22), rgba(14, 32, 22, 0.97) 48%, rgba(5, 12, 9, 0.99) 100%);
  box-shadow:
    0 0 0 8px rgba(203, 255, 61, 0.04),
    0 0 0 1px rgba(255, 255, 255, 0.05),
    0 0 46px rgba(203, 255, 61, 0.2),
    inset 0 1px 0 rgba(255, 255, 255, 0.14);
  animation: scaleCoreIn 1s cubic-bezier(0.16, 1, 0.3, 1) 0.35s both, scaleCoreBreath 4.8s ease-in-out 1.4s infinite;
}

.scale-core::before {
  content: '';
  position: absolute;
  inset: 9px;
  border: 1px dashed rgba(203, 255, 61, 0.24);
  border-radius: 50%;
  animation: scaleDotSpin 35s linear infinite reverse;
}

.scale-core small {
  position: relative;
  z-index: 2;
  margin-bottom: 3px;
  font-family: var(--font-mono);
  font-size: 7px;
  font-weight: 500;
  letter-spacing: 0.15em;
  color: #9dbf83;
}

.scale-core strong {
  position: relative;
  z-index: 2;
  font-size: 47px;
  font-weight: 900;
  line-height: 1.1;
  letter-spacing: 0.04em;
  color: #e7ffa6;
  text-shadow: 0 0 26px rgba(203, 255, 61, 0.24);
}

.scale-core span {
  position: relative;
  z-index: 2;
  margin-top: 2px;
  font-size: 11px;
  font-weight: 500;
  letter-spacing: 0.16em;
  color: #b7d6b4;
}

.scale-coordinate {
  position: absolute;
  font-family: var(--font-mono);
  font-size: 15px;
  font-weight: 300;
  line-height: 1;
  color: rgba(203, 255, 61, 0.56);
}

.scale-coordinate--a { left: 17px; top: 172px; }
.scale-coordinate--b { right: 2px; top: 96px; color: rgba(89, 229, 255, 0.6); }
.scale-coordinate--c { left: 45px; bottom: 59px; color: rgba(89, 229, 255, 0.52); }
.scale-coordinate--d { right: 31px; bottom: 36px; }

.scale-readout {
  position: absolute;
  left: 50%;
  bottom: -3px;
  display: flex;
  align-items: center;
  gap: 8px;
  transform: translateX(-50%);
  font-family: var(--font-mono);
  font-size: 8px;
  font-weight: 500;
  letter-spacing: 0.1em;
  color: #829c8b;
  white-space: nowrap;
}

.scale-readout i {
  font-style: normal;
  color: #4c6859;
}

.scale-readout__hot {
  color: var(--lime);
}

@keyframes principleKickerIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes principleLineIn {
  from { opacity: 0; transform: translateY(38px) skewX(-3deg); filter: blur(5px); }
  to { opacity: 1; transform: translateY(0) skewX(0); filter: blur(0); }
}

@keyframes principleLedeIn {
  from { opacity: 0; transform: translateY(14px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes scaleAura {
  from { opacity: 0.76; transform: scale(0.95); }
  to { opacity: 1; transform: scale(1.06); }
}

@keyframes scaleSpin {
  to { transform: translate(-50%, -50%) rotate(360deg); }
}

@keyframes scaleDotSpin {
  to { transform: rotate(360deg); }
}

@keyframes scaleRipple {
  0% { transform: translate(-50%, -50%) scale(0.8); opacity: 0; }
  10% { opacity: 0.83; }
  75% { opacity: 0.35; }
  100% { transform: translate(-50%, -50%) scale(2.65); opacity: 0; }
}

@keyframes scaleCoreIn {
  from { opacity: 0; transform: scale(0.5); filter: blur(5px); }
  to { opacity: 1; transform: scale(1); filter: blur(0); }
}

@keyframes scaleCoreBreath {
  0%, 100% { box-shadow: 0 0 0 8px rgba(203, 255, 61, 0.04), 0 0 0 1px rgba(255, 255, 255, 0.05), 0 0 36px rgba(203, 255, 61, 0.15), inset 0 1px 0 rgba(255, 255, 255, 0.14); }
  50% { box-shadow: 0 0 0 11px rgba(203, 255, 61, 0.055), 0 0 0 1px rgba(255, 255, 255, 0.07), 0 0 56px rgba(203, 255, 61, 0.26), inset 0 1px 0 rgba(255, 255, 255, 0.17); }
}

@media (prefers-reduced-motion: reduce) {
  .principle-scene *, .principle-scene *::before, .principle-scene *::after {
    animation: none !important;
  }
}
</style>
