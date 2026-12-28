<script setup lang="ts">
import AmbientBackdrop from './AmbientBackdrop.vue'
import DeckFooter from './DeckFooter.vue'
import DeckHeader from './DeckHeader.vue'
import SlideHeading from './SlideHeading.vue'

const milestones = [
  { label: 'OPEN', cn: '打开题页', delay: '0.72s' },
  { label: 'READ', cn: '读懂题目', delay: '1.38s' },
  { label: 'CODE', cn: '编写解法', delay: '2.08s' },
  { label: 'RUN', cn: '运行测试', delay: '2.88s' },
  { label: 'SUBMIT', cn: '提交通过', delay: '3.72s' },
]
</script>

<template>
  <div class="leetcode-scene scene">
    <AmbientBackdrop variant="bridge" />
    <DeckHeader />

    <SlideHeading index="CASE 00" eyebrow="让 Agent 秒杀面试题" latin="LEETCODE / HOT 100 / QUESTION 02">
      不只写代码，还要<span class="hl-lime">帮我通过。</span>
      <template #lede>
        这一次，交付的不是一段代码，而是浏览器里那个亮起的 <strong>通过</strong> 状态。
      </template>
    </SlideHeading>

    <div class="lc-stage">
      <aside class="lc-prompt">
        <div class="lc-prompt__label">
          <span class="lc-prompt__led" />
          YOUR PROMPT
          <i />
          <span>任务原话</span>
        </div>
        <div class="lc-prompt__quote">
          <span class="lc-prompt__mark">“</span>
          帮我打开 LeetCode，<br>
          Hot 100 的第 2 题。<br>
          <strong>帮我通过！</strong>
          <span class="lc-prompt__mark lc-prompt__mark--end">”</span>
        </div>
        <div class="lc-prompt__foot">
          <span class="lc-prompt__tool"><i>❯</i> 用 playwright-mcp</span>
          <span class="lc-prompt__wave"><i /><i /><i /><i /><i /></span>
        </div>
        <div class="lc-prompt__orbit" aria-hidden="true" />
      </aside>

      <div class="lc-window">
        <div class="lc-chrome">
          <span class="lc-dots"><i /><i /><i /></span>
          <span class="lc-address">
            <svg viewBox="0 0 12 12" width="9" height="9" fill="none">
              <rect x="2.2" y="5.2" width="7.6" height="5.4" rx="1.4" stroke="currentColor" stroke-width="1.1" />
              <path d="M3.8 5.2V4A2.2 2.2 0 0 1 6 1.8 2.2 2.2 0 0 1 8.2 4v1.2" stroke="currentColor" stroke-width="1.1" stroke-linecap="round" />
            </svg>
            <span>leetcode.cn / Hot 100 / Problem 02</span>
          </span>
          <span class="lc-live"><i /> PLAYWRIGHT · LIVE</span>
        </div>

        <div class="lc-window__body">
          <section class="lc-challenge">
            <div class="lc-challenge__eyebrow">LEETCODE <i>/</i> HOT 100</div>
            <div class="lc-challenge__number">02<span>题</span></div>
            <div class="lc-challenge__title">Hot 100 · 第 2 题</div>
            <div class="lc-challenge__sub">目标不是“给思路”，是让它真的动手。</div>

            <ul class="lc-milestones">
              <li v-for="item in milestones" :key="item.label" :style="{ '--d': item.delay }">
                <span class="lc-milestone__dot" />
                <b>{{ item.label }}</b>
                <span>{{ item.cn }}</span>
                <i class="lc-milestone__tick">✓</i>
              </li>
            </ul>
          </section>

          <section class="lc-editor">
            <div class="lc-editor__top">
              <span class="lc-editor__file"><i>●</i> agent_solution.py</span>
              <span class="lc-editor__meta">AGENT IS DRIVING</span>
            </div>

            <div class="lc-code" aria-label="Agent 作答流程示意">
              <div class="lc-code__line" style="--l: 0"><em>01</em><code><span class="lc-comment"># Agent 的作答循环（示意）</span></code></div>
              <div class="lc-code__line" style="--l: 1"><em>02</em><code><span class="lc-fn">open_problem</span>(<span class="lc-str">"Hot 100 · 02"</span>)</code></div>
              <div class="lc-code__line" style="--l: 2"><em>03</em><code>solution = <span class="lc-fn">think</span>()</code></div>
              <div class="lc-code__line" style="--l: 3"><em>04</em><code><span class="lc-fn">write_solution</span>(solution)</code></div>
              <div class="lc-code__line" style="--l: 4"><em>05</em><code><span class="lc-kw">while</span> <span class="lc-kw">not</span> accepted:</code></div>
              <div class="lc-code__line" style="--l: 5"><em>06</em><code>    <span class="lc-fn">run_tests</span>()</code></div>
              <div class="lc-code__line" style="--l: 6"><em>07</em><code>    <span class="lc-fn">debug_and_retry</span>()</code></div>
              <div class="lc-code__line" style="--l: 7"><em>08</em><code><span class="lc-fn">submit</span>()  <span class="lc-comment"># 帮我通过！</span></code></div>
            </div>

            <div class="lc-editor__bottom">
              <span class="lc-run"><i>▶</i> Run</span>
              <span class="lc-submit" :class="{ 'is-pressed': true }">Submit</span>
              <span class="lc-status">
                <span class="lc-status__wait"><i /> executing…</span>
                <span class="lc-status__ok">✓ Accepted</span>
              </span>
            </div>

            <div class="lc-accepted">
              <span class="lc-accepted__tick">✓</span>
              <div>
                <small>RESULT</small>
                <strong>ACCEPTED</strong>
              </div>
              <span class="lc-accepted__spark lc-accepted__spark--one" />
              <span class="lc-accepted__spark lc-accepted__spark--two" />
              <span class="lc-accepted__spark lc-accepted__spark--three" />
            </div>

            <div class="lc-cursor" aria-hidden="true">
              <svg viewBox="0 0 28 28" width="29" height="29">
                <path d="M2.5 2.3 2.5 22.6 8.5 16.9 12.6 25.7 16.7 23.8 12.6 15.3 21 15.1Z" fill="#cbff3d" stroke="#06100a" stroke-width="1.6" stroke-linejoin="round" />
              </svg>
              <span>AGENT</span>
            </div>

            <div class="lc-editor__scan" />
          </section>
        </div>
      </div>
    </div>

    <DeckFooter page="08" section="案例零 / LeetCode Hot 100 第 2 题" meta="AUTO DEMO / 打开 → 作答 → 提交 → 通过" />
  </div>
</template>

<style scoped>
.leetcode-scene {
  font-family: var(--font-body);
}

.lc-stage {
  position: absolute;
  z-index: 8;
  top: 299px;
  left: 64px;
  width: 1152px;
  height: 348px;
  display: flex;
  gap: 19px;
}

.lc-prompt {
  position: relative;
  flex: none;
  width: 345px;
  height: 348px;
  overflow: hidden;
  padding: 21px 22px 18px;
  border: 1px solid rgba(255, 200, 87, 0.3);
  border-radius: 20px;
  background:
    radial-gradient(ellipse 80% 70% at 10% 5%, rgba(255, 200, 87, 0.12), transparent 70%),
    linear-gradient(155deg, rgba(24, 33, 23, 0.95), rgba(8, 15, 12, 0.94));
  box-shadow: 0 27px 60px rgba(0, 0, 0, 0.32), inset 0 1px 0 rgba(255, 255, 255, 0.065);
  animation: lcPromptIn 0.95s cubic-bezier(0.16, 1, 0.3, 1) 0.25s both;
}

.lc-prompt::before {
  content: '';
  position: absolute;
  left: 22px;
  top: 0;
  width: 63px;
  height: 2px;
  background: #ffc857;
  box-shadow: 0 0 12px rgba(255, 200, 87, 0.48);
}

.lc-prompt__label {
  position: relative;
  z-index: 2;
  display: flex;
  align-items: center;
  gap: 8px;
  height: 18px;
  font-family: var(--font-mono);
  font-size: 8.5px;
  font-weight: 500;
  letter-spacing: 0.12em;
  color: #d1ae65;
}

.lc-prompt__led {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: #ffc857;
  box-shadow: 0 0 8px rgba(255, 200, 87, 0.72);
  animation: lcBlink 1.5s ease-in-out infinite;
}

.lc-prompt__label i {
  width: 18px;
  height: 1px;
  background: rgba(255, 200, 87, 0.31);
}

.lc-prompt__label span:last-child {
  font-family: var(--font-body);
  letter-spacing: 0.08em;
  color: #8b9f90;
}

.lc-prompt__quote {
  position: relative;
  z-index: 2;
  margin-top: 27px;
  font-size: 24px;
  font-weight: 550;
  line-height: 1.54;
  letter-spacing: 0.01em;
  color: #e9f0e6;
  white-space: nowrap;
}

.lc-prompt__quote strong {
  display: inline-block;
  margin-top: 7px;
  font-size: 46px;
  font-weight: 900;
  line-height: 1.2;
  letter-spacing: 0.015em;
  color: var(--lime);
  text-shadow: 0 0 32px rgba(203, 255, 61, 0.22);
  animation: lcDemandPulse 2.4s ease-in-out 1.4s infinite;
}

.lc-prompt__mark {
  position: absolute;
  left: -9px;
  top: -18px;
  font-family: Georgia, serif;
  font-size: 52px;
  line-height: 1;
  color: rgba(255, 200, 87, 0.36);
  pointer-events: none;
}

.lc-prompt__mark--end {
  position: static;
  display: inline;
  margin-left: 2px;
  font-size: inherit;
  color: rgba(255, 200, 87, 0.45);
  vertical-align: -0.12em;
}

.lc-prompt__foot {
  position: absolute;
  z-index: 3;
  left: 22px;
  right: 22px;
  bottom: 18px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-top: 12px;
  border-top: 1px solid rgba(255, 255, 255, 0.08);
}

.lc-prompt__tool {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  padding: 5px 8px;
  border: 1px solid rgba(203, 255, 61, 0.25);
  border-radius: 6px;
  background: rgba(203, 255, 61, 0.06);
  font-family: var(--font-mono);
  font-size: 8.5px;
  letter-spacing: 0.015em;
  color: #d7f5a8;
}

.lc-prompt__tool i {
  font-style: normal;
  font-weight: 700;
  color: var(--lime);
}

.lc-prompt__wave {
  display: flex;
  align-items: center;
  gap: 3px;
  height: 20px;
}

.lc-prompt__wave i {
  width: 2px;
  height: 4px;
  border-radius: 2px;
  background: var(--lime);
  animation: lcWave 0.95s ease-in-out infinite alternate;
  animation-delay: calc(var(--n, 0) * 100ms);
}

.lc-prompt__wave i:nth-child(2) { animation-delay: 0.12s; }
.lc-prompt__wave i:nth-child(3) { animation-delay: 0.24s; }
.lc-prompt__wave i:nth-child(4) { animation-delay: 0.36s; }
.lc-prompt__wave i:nth-child(5) { animation-delay: 0.48s; }

.lc-prompt__orbit {
  position: absolute;
  right: -110px;
  bottom: -138px;
  width: 320px;
  height: 320px;
  border: 1px dashed rgba(255, 200, 87, 0.14);
  border-radius: 50%;
  animation: lcOrbit 30s linear infinite;
}

.lc-prompt__orbit::after {
  content: '';
  position: absolute;
  left: 20px;
  top: 84px;
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #ffc857;
  box-shadow: 0 0 12px rgba(255, 200, 87, 0.65);
}

.lc-window {
  position: relative;
  flex: 1;
  min-width: 0;
  height: 348px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  border: 1px solid rgba(203, 255, 61, 0.23);
  border-radius: 20px;
  background: #09110e;
  box-shadow: 0 30px 65px rgba(0, 0, 0, 0.44), 0 0 55px rgba(255, 200, 87, 0.045), inset 0 0 0 1px rgba(255, 255, 255, 0.025);
  animation: lcWindowIn 1s cubic-bezier(0.16, 1, 0.3, 1) 0.16s both;
}

.lc-window::before {
  content: '';
  position: absolute;
  z-index: 4;
  left: 22px;
  top: 0;
  width: 62px;
  height: 2px;
  background: #ffc857;
  box-shadow: 0 0 12px rgba(255, 200, 87, 0.5);
}

.lc-chrome {
  flex: none;
  height: 36px;
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 0 15px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.065);
  background: linear-gradient(180deg, rgba(23, 36, 29, 0.99), rgba(14, 23, 18, 0.99));
}

.lc-dots {
  display: flex;
  gap: 5px;
  width: 31px;
}

.lc-dots i {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #ff7e67;
}

.lc-dots i:nth-child(2) { background: #f4c95d; }
.lc-dots i:nth-child(3) { background: var(--lime); }

.lc-address {
  flex: 1;
  height: 23px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  border: 1px solid rgba(255, 255, 255, 0.05);
  border-radius: 6px;
  background: rgba(1, 5, 3, 0.36);
  font-family: var(--font-mono);
  font-size: 8px;
  color: #b9cbbd;
}

.lc-address svg { color: var(--lime); }

.lc-live {
  width: 117px;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 5px;
  font-family: var(--font-mono);
  font-size: 7.5px;
  font-weight: 500;
  letter-spacing: 0.06em;
  color: var(--lime);
  white-space: nowrap;
}

.lc-live i {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--lime);
  box-shadow: 0 0 7px rgba(203, 255, 61, 0.76);
  animation: lcBlink 1.5s ease-in-out infinite;
}

.lc-window__body {
  flex: 1;
  min-height: 0;
  display: flex;
  background:
    radial-gradient(ellipse 62% 85% at 90% 30%, rgba(255, 200, 87, 0.06), transparent 68%),
    linear-gradient(180deg, #0c1612 0%, #080e0c 100%);
}

.lc-challenge {
  position: relative;
  flex: none;
  width: 278px;
  padding: 17px 17px 15px;
  border-right: 1px solid rgba(255, 255, 255, 0.07);
  background: rgba(255, 255, 255, 0.018);
}

.lc-challenge__eyebrow {
  display: flex;
  align-items: center;
  gap: 6px;
  font-family: var(--font-mono);
  font-size: 7.5px;
  letter-spacing: 0.11em;
  color: #d8b972;
}

.lc-challenge__eyebrow i {
  color: #776237;
  font-style: normal;
}

.lc-challenge__number {
  margin-top: 7px;
  font-family: var(--font-display);
  font-size: 86px;
  font-weight: 700;
  line-height: 0.95;
  letter-spacing: -0.075em;
  color: #ffc857;
  text-shadow: 0 0 32px rgba(255, 200, 87, 0.12);
}

.lc-challenge__number span {
  margin-left: 9px;
  font-family: var(--font-body);
  font-size: 18px;
  font-weight: 600;
  letter-spacing: 0.06em;
  color: #d4e4d5;
  vertical-align: 15px;
}

.lc-challenge__title {
  margin-top: 4px;
  font-size: 18px;
  font-weight: 700;
  letter-spacing: 0.015em;
  color: #edf5e9;
}

.lc-challenge__sub {
  margin-top: 3px;
  font-size: 10px;
  color: #869d8f;
  white-space: nowrap;
}

.lc-milestones {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 3px;
  margin: 13px 0 0;
  padding: 0;
  list-style: none;
}

.lc-milestones::before {
  content: '';
  position: absolute;
  left: 5px;
  top: 9px;
  bottom: 9px;
  width: 1px;
  background: linear-gradient(to bottom, rgba(255, 200, 87, 0.45), rgba(203, 255, 61, 0.5));
  opacity: 0.44;
}

.lc-milestones li {
  position: relative;
  display: flex;
  align-items: center;
  gap: 7px;
  height: 19px;
  font-family: var(--font-mono);
  font-size: 8px;
  color: #d2e3d4;
  opacity: 0.32;
  animation: lcStepOn 0.46s ease var(--d) both;
}

.lc-milestone__dot {
  position: relative;
  z-index: 2;
  width: 11px;
  height: 11px;
  border: 1px solid rgba(255, 255, 255, 0.22);
  border-radius: 50%;
  background: #0a120e;
  box-shadow: 0 0 0 2px #0b1511;
  animation: lcDotOn 0.46s ease var(--d) both;
}

.lc-milestone__dot::after {
  content: '';
  position: absolute;
  left: 3px;
  top: 2px;
  width: 3px;
  height: 5px;
  border-right: 1.6px solid #06110a;
  border-bottom: 1.6px solid #06110a;
  transform: rotate(40deg) scale(0);
  animation: lcTickOn 0.3s cubic-bezier(0.2, 1.4, 0.3, 1) both;
  animation-delay: calc(var(--d) + 0.18s);
}

.lc-milestones li b {
  width: 43px;
  font-size: 7.5px;
  font-weight: 600;
  letter-spacing: 0.09em;
  color: #d9b868;
}

.lc-milestones li > span:not(.lc-milestone__dot) {
  font-family: var(--font-body);
  font-size: 11px;
  color: #b3c9b9;
}

.lc-milestone__tick {
  margin-left: auto;
  font-family: var(--font-mono);
  font-size: 10px;
  font-style: normal;
  color: var(--lime);
  opacity: 0;
  transform: scale(0.3);
  animation: lcSideTick 0.35s cubic-bezier(0.2, 1.4, 0.3, 1) both;
  animation-delay: calc(var(--d) + 0.2s);
}

.lc-milestones li:last-child b,
.lc-milestones li:last-child .lc-milestone__tick {
  color: var(--lime);
}

.lc-editor {
  position: relative;
  flex: 1;
  min-width: 0;
  padding: 12px 15px 10px;
  overflow: hidden;
}

.lc-editor__top {
  display: flex;
  align-items: center;
  gap: 8px;
  height: 19px;
  font-family: var(--font-mono);
  font-size: 7.5px;
  letter-spacing: 0.06em;
  color: #809c8d;
}

.lc-editor__file {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 3px 7px;
  border: 1px solid rgba(255, 255, 255, 0.07);
  border-radius: 4px 4px 0 0;
  background: rgba(255, 255, 255, 0.04);
  color: #c0d3c4;
}

.lc-editor__file i {
  font-size: 6px;
  font-style: normal;
  color: var(--lime);
}

.lc-editor__meta {
  margin-left: auto;
  font-size: 6.5px;
  letter-spacing: 0.1em;
  color: #6e8978;
}

.lc-code {
  margin-top: 7px;
  padding: 8px 0 7px;
  border-top: 1px solid rgba(255, 255, 255, 0.065);
  border-bottom: 1px solid rgba(255, 255, 255, 0.065);
  font-family: var(--font-mono);
  font-size: 11.5px;
  line-height: 1.58;
  letter-spacing: -0.02em;
  white-space: nowrap;
}

.lc-code__line {
  display: flex;
  align-items: baseline;
  gap: 10px;
  color: #d4e1d4;
  opacity: 0;
  transform: translateX(9px);
  animation: lcCodeIn 0.42s cubic-bezier(0.16, 1, 0.3, 1) both;
  animation-delay: calc(0.7s + var(--l) * 0.145s);
}

.lc-code__line em {
  flex: none;
  width: 17px;
  font-size: 9px;
  font-style: normal;
  text-align: right;
  color: #50685b;
  user-select: none;
}

.lc-code__line code {
  font: inherit;
}

.lc-comment { color: #657e70; }
.lc-fn { color: #8feaff; }
.lc-str { color: #ffd26f; }
.lc-kw { color: #ffa48a; }

.lc-editor__bottom {
  display: flex;
  align-items: center;
  gap: 7px;
  margin-top: 8px;
}

.lc-run,
.lc-submit {
  height: 25px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 5px;
  padding: 0 10px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 6px;
  font-family: var(--font-mono);
  font-size: 8px;
  color: #b9cebe;
}

.lc-run i {
  color: var(--cyan);
  font-size: 7px;
  font-style: normal;
}

.lc-submit {
  border-color: rgba(203, 255, 61, 0.38);
  background: rgba(203, 255, 61, 0.11);
  color: #e0ffa6;
  animation: lcSubmitPress 0.52s ease 3.42s both;
}

.lc-status {
  position: relative;
  margin-left: auto;
  width: 128px;
  height: 25px;
  font-family: var(--font-mono);
  font-size: 8px;
}

.lc-status__wait,
.lc-status__ok {
  position: absolute;
  right: 0;
  top: 0;
  height: 25px;
  display: flex;
  align-items: center;
  gap: 5px;
  white-space: nowrap;
}

.lc-status__wait {
  color: #8dcbd3;
  opacity: 0;
  animation: lcStatusWait 1.02s ease 2.9s both;
}

.lc-status__wait i {
  width: 8px;
  height: 8px;
  border: 1.5px solid rgba(89, 229, 255, 0.25);
  border-top-color: var(--cyan);
  border-radius: 50%;
  animation: lcSpin 0.75s linear infinite;
}

.lc-status__ok {
  color: var(--lime);
  font-weight: 600;
  opacity: 0;
  animation: lcStatusOk 0.45s ease 3.76s both;
}

.lc-accepted {
  position: absolute;
  z-index: 8;
  right: 21px;
  top: 76px;
  display: flex;
  align-items: center;
  gap: 11px;
  padding: 10px 15px 10px 11px;
  border: 1.5px solid rgba(203, 255, 61, 0.75);
  border-radius: 12px;
  background: rgba(10, 25, 14, 0.96);
  box-shadow: 0 0 0 1px rgba(203, 255, 61, 0.12), 0 0 36px rgba(203, 255, 61, 0.2), inset 0 1px 0 rgba(255, 255, 255, 0.09);
  transform-origin: 50% 50%;
  opacity: 0;
  animation: lcAcceptedPop 0.72s cubic-bezier(0.2, 1.45, 0.3, 1) 3.94s both;
}

.lc-accepted__tick {
  width: 39px;
  height: 39px;
  display: grid;
  place-items: center;
  border-radius: 50%;
  background: var(--lime);
  color: #07110a;
  font-family: var(--font-mono);
  font-size: 24px;
  font-weight: 800;
  box-shadow: 0 0 22px rgba(203, 255, 61, 0.32);
}

.lc-accepted > div {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.lc-accepted small {
  font-family: var(--font-mono);
  font-size: 6.5px;
  letter-spacing: 0.14em;
  color: #98b980;
}

.lc-accepted strong {
  font-family: var(--font-display);
  font-size: 25px;
  font-weight: 700;
  line-height: 1;
  letter-spacing: 0.015em;
  color: var(--lime);
  text-shadow: 0 0 18px rgba(203, 255, 61, 0.26);
}

.lc-accepted__spark {
  position: absolute;
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: var(--lime);
  box-shadow: 0 0 8px rgba(203, 255, 61, 0.8);
  opacity: 0;
  animation: lcSpark 1.1s ease-out 4.16s both;
}

.lc-accepted__spark--one { left: 15px; top: 8px; --sx: -22px; --sy: -18px; }
.lc-accepted__spark--two { right: 16px; top: 6px; --sx: 27px; --sy: -19px; animation-delay: 4.22s; }
.lc-accepted__spark--three { right: 26px; bottom: 7px; --sx: 22px; --sy: 15px; animation-delay: 4.29s; }

.lc-cursor {
  position: absolute;
  z-index: 9;
  left: 93px;
  top: 221px;
  display: flex;
  align-items: flex-start;
  opacity: 0;
  pointer-events: none;
  filter: drop-shadow(0 5px 8px rgba(0, 0, 0, 0.55)) drop-shadow(0 0 9px rgba(203, 255, 61, 0.23));
  animation: lcCursorTap 0.78s cubic-bezier(0.3, 1.05, 0.35, 1) 2.98s both;
}

.lc-cursor span {
  margin-top: 19px;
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

.lc-editor__scan {
  position: absolute;
  z-index: 3;
  left: 0;
  right: 0;
  top: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(203, 255, 61, 0.65), transparent);
  opacity: 0;
  animation: lcScan 3.4s ease-in-out 1.3s both;
  pointer-events: none;
}

@keyframes lcPromptIn {
  from { opacity: 0; transform: translateX(-22px); }
  to { opacity: 1; transform: translateX(0); }
}

@keyframes lcWindowIn {
  from { opacity: 0; transform: translateY(28px) scale(0.98); filter: blur(4px); }
  to { opacity: 1; transform: translateY(0) scale(1); filter: blur(0); }
}

@keyframes lcBlink {
  0%, 100% { opacity: 0.42; }
  50% { opacity: 1; }
}

@keyframes lcDemandPulse {
  0%, 100% { text-shadow: 0 0 26px rgba(203, 255, 61, 0.16); }
  50% { text-shadow: 0 0 40px rgba(203, 255, 61, 0.38); }
}

@keyframes lcWave {
  from { height: 4px; opacity: 0.45; }
  to { height: 17px; opacity: 1; }
}

@keyframes lcOrbit {
  to { transform: rotate(360deg); }
}

@keyframes lcStepOn {
  from { opacity: 0.28; }
  to { opacity: 1; }
}

@keyframes lcDotOn {
  from { background: #0a120e; border-color: rgba(255, 255, 255, 0.2); }
  to { background: var(--lime); border-color: var(--lime); box-shadow: 0 0 0 2px #0b1511, 0 0 10px rgba(203, 255, 61, 0.4); }
}

@keyframes lcTickOn {
  from { transform: rotate(40deg) scale(0); opacity: 0; }
  to { transform: rotate(40deg) scale(1); opacity: 1; }
}

@keyframes lcSideTick {
  from { transform: scale(0.3); opacity: 0; }
  to { transform: scale(1); opacity: 1; }
}

@keyframes lcCodeIn {
  from { opacity: 0; transform: translateX(9px); }
  to { opacity: 1; transform: translateX(0); }
}

@keyframes lcSubmitPress {
  0%, 100% { transform: scale(1); filter: brightness(1); }
  45% { transform: scale(0.9); filter: brightness(1.3); }
}

@keyframes lcStatusWait {
  0% { opacity: 0; }
  10% { opacity: 1; }
  82% { opacity: 1; }
  95%, 100% { opacity: 0; }
}

@keyframes lcSpin {
  to { transform: rotate(360deg); }
}

@keyframes lcStatusOk {
  from { opacity: 0; transform: translateY(4px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes lcAcceptedPop {
  0% { opacity: 0; transform: scale(0.55) rotate(-9deg); }
  62% { opacity: 1; transform: scale(1.08) rotate(1.5deg); }
  100% { opacity: 1; transform: scale(1) rotate(-1.5deg); }
}

@keyframes lcSpark {
  0% { opacity: 0; transform: translate(0, 0) scale(0.4); }
  18% { opacity: 1; }
  100% { opacity: 0; transform: translate(var(--sx), var(--sy)) scale(1.1); }
}

@keyframes lcCursorTap {
  0% { opacity: 0; transform: translate(60px, 38px); }
  30% { opacity: 1; }
  60% { opacity: 1; transform: translate(0, 0); }
  68% { transform: translate(0, 0) scale(0.82); }
  78%, 100% { opacity: 1; transform: translate(0, 0) scale(1); }
}

@keyframes lcScan {
  0% { top: 58px; opacity: 0; }
  25% { opacity: 0.75; }
  70% { top: 258px; opacity: 0.5; }
  100% { top: 258px; opacity: 0; }
}

@media (prefers-reduced-motion: reduce) {
  .leetcode-scene *, .leetcode-scene *::before, .leetcode-scene *::after {
    animation: none !important;
  }
  .lc-code__line { opacity: 1; transform: none; }
  .lc-accepted { opacity: 1; transform: rotate(-1.5deg); }
  .lc-status__ok { opacity: 1; }
}
</style>
