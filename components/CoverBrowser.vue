<script setup lang="ts">
const books = [
  {
    index: '01',
    title: 'A Light in the Attic',
    price: '£51.77',
    stock: 'In stock',
    cover: 'amber',
  },
  {
    index: '02',
    title: 'The Grand Design',
    price: '£21.06',
    stock: 'In stock',
    cover: 'cyan',
  },
  {
    index: '03',
    title: 'The Little Prince',
    price: '£19.95',
    stock: 'In stock',
    cover: 'lime',
  },
]
</script>

<template>
  <div class="cover-browser" aria-hidden="true">
    <div class="cover-browser__halo" />
    <span class="regmark regmark--a">+</span>
    <span class="regmark regmark--b">+</span>
    <span class="cover-browser__edge">AUTONOMOUS AGENT / SESSION 07</span>

    <div class="goal-bubble">
      <div class="goal-bubble__top">
        <span class="goal-bubble__dot" />
        <span>YOUR GOAL</span>
        <span class="goal-bubble__rule" />
        <span class="goal-bubble__id">TASK_07</span>
      </div>
      <div class="goal-bubble__line">
        <span class="goal-bubble__prompt">❯</span>
        <span class="goal-bubble__typed">采集前 2 页：书名、价格、库存、链接</span>
        <span class="goal-bubble__caret" />
      </div>
    </div>

    <div class="browser-rig">
      <div class="browser-float">
        <div class="browser-window">
          <div class="browser-chrome">
            <div class="browser-dots">
              <span />
              <span />
              <span />
            </div>
            <div class="browser-address">
              <svg viewBox="0 0 12 12" width="9" height="9" fill="none">
                <rect x="2.2" y="5.2" width="7.6" height="5.4" rx="1.4" stroke="currentColor" stroke-width="1.1" />
                <path d="M3.8 5.2V4A2.2 2.2 0 0 1 6 1.8 2.2 2.2 0 0 1 8.2 4v1.2" stroke="currentColor" stroke-width="1.1" stroke-linecap="round" />
              </svg>
              <span>books.toscrape.com</span>
            </div>
            <div class="browser-live">
              <span />
              AGENT
            </div>
          </div>

          <div class="browser-page">
            <div class="page-head">
              <div>
                <div class="page-eyebrow">
                  <span />
                  LIVE CATALOGUE · DEMO DATA
                </div>
                <div class="page-title">
                  Books to Scrape
                  <span class="page-title__mark">/</span>
                  <span class="page-title__light">catalogue</span>
                </div>
              </div>
              <div class="page-counter">
                <span>PAGE</span>
                <strong>01 <em>/ 02</em></strong>
              </div>
            </div>

            <div class="book-list">
              <div v-for="book in books" :key="book.index" class="book-row">
                <span class="book-index">{{ book.index }}</span>
                <span class="mini-cover" :class="`mini-cover--${book.cover}`"><i /></span>
                <span class="book-info">
                  <strong>{{ book.title }}</strong>
                  <small>paperback · fiction</small>
                </span>
                <span class="book-price">{{ book.price }}</span>
                <span class="book-stock"><i />{{ book.stock }}</span>
              </div>
            </div>

            <div class="page-foot">
              <div class="field-tags">
                <span>title</span>
                <span>price</span>
                <span>stock</span>
                <span>link</span>
              </div>
              <div class="next-button">
                Next
                <span>→</span>
              </div>
            </div>

            <div class="scan-beam" />
          </div>

          <div class="click-ring" />
          <div class="agent-cursor">
            <svg viewBox="0 0 28 28" width="27" height="27">
              <path
                d="M2.5 2.3 2.5 22.6 8.5 16.9 12.6 25.7 16.7 23.8 12.6 15.3 21 15.1Z"
                fill="#cbff3d"
                stroke="#06100a"
                stroke-width="1.6"
                stroke-linejoin="round"
              />
            </svg>
            <span class="agent-cursor__tag">AGENT</span>
          </div>
        </div>
      </div>
    </div>

    <div class="mission-log">
      <span class="mission-log__title"><i />AGENT TRACE</span>
      <span class="mission-log__sep" />
      <span class="mission-log__steps">
        <span>navigate</span>
        <b>→</b>
        <span>click</span>
        <b>→</b>
        <span>extract</span>
        <b>→</b>
        <span class="mission-log__result">{ 40 rows }</span>
      </span>
    </div>
  </div>
</template>

<style scoped>
.cover-browser {
  position: relative;
  width: 600px;
  height: 552px;
  font-family: var(--font-body);
  color: var(--paper);
}

.cover-browser__halo {
  position: absolute;
  z-index: 0;
  top: 104px;
  left: 4px;
  width: 548px;
  height: 426px;
  border-radius: 50%;
  background: radial-gradient(ellipse at center, rgba(184, 255, 79, 0.19), rgba(89, 229, 255, 0.055) 44%, transparent 71%);
  filter: blur(28px);
  animation: haloBreathe 5.5s ease-in-out infinite alternate;
}

.regmark {
  position: absolute;
  z-index: 2;
  font-family: var(--font-mono);
  font-size: 15px;
  font-weight: 300;
  line-height: 1;
  color: rgba(203, 255, 61, 0.6);
}

.regmark--a {
  top: 112px;
  left: 3px;
}

.regmark--b {
  top: 86px;
  right: 24px;
}

.cover-browser__edge {
  position: absolute;
  z-index: 2;
  top: 142px;
  right: -17px;
  writing-mode: vertical-rl;
  font-family: var(--font-mono);
  font-size: 8px;
  letter-spacing: 0.24em;
  color: rgba(181, 202, 185, 0.38);
  white-space: nowrap;
}

.goal-bubble {
  position: absolute;
  z-index: 9;
  top: 2px;
  left: 2px;
  padding: 11px 15px 11px;
  border: 1px solid rgba(203, 255, 61, 0.34);
  border-radius: 14px;
  background: linear-gradient(132deg, rgba(20, 34, 25, 0.97), rgba(8, 15, 12, 0.98));
  box-shadow:
    0 18px 46px rgba(0, 0, 0, 0.5),
    0 0 32px rgba(203, 255, 61, 0.07),
    inset 0 1px 0 rgba(255, 255, 255, 0.09);
  transform-origin: 25% 100%;
  animation: goalIn 0.85s cubic-bezier(0.16, 1, 0.3, 1) 0.65s both;
}

.goal-bubble::after {
  content: '';
  position: absolute;
  left: 34px;
  bottom: -6px;
  width: 10px;
  height: 10px;
  background: #0c1711;
  border-right: 1px solid rgba(203, 255, 61, 0.34);
  border-bottom: 1px solid rgba(203, 255, 61, 0.34);
  transform: rotate(45deg);
}

.goal-bubble__top {
  display: flex;
  align-items: center;
  gap: 7px;
  margin-bottom: 5px;
  font-family: var(--font-mono);
  font-size: 8px;
  font-weight: 500;
  letter-spacing: 0.14em;
  color: var(--lime);
}

.goal-bubble__dot {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--lime);
  box-shadow: 0 0 8px rgba(203, 255, 61, 0.9);
  animation: smallPulse 1.5s ease-in-out infinite;
}

.goal-bubble__rule {
  width: 24px;
  height: 1px;
  background: rgba(203, 255, 61, 0.28);
}

.goal-bubble__id {
  color: #718a7a;
  letter-spacing: 0.1em;
}

.goal-bubble__line {
  display: flex;
  align-items: center;
  white-space: nowrap;
  font-size: 16.5px;
  font-weight: 550;
  line-height: 1.45;
  letter-spacing: 0.01em;
  color: #edf7e7;
}

.goal-bubble__prompt {
  margin-right: 8px;
  font-family: var(--font-mono);
  font-size: 14px;
  font-weight: 700;
  color: var(--lime);
}

.goal-bubble__typed {
  display: inline-block;
  clip-path: inset(0 100% 0 0);
  animation: goalType 1.5s steps(22, end) 1.08s forwards;
}

.goal-bubble__caret {
  display: inline-block;
  width: 2px;
  height: 18px;
  margin-left: 4px;
  background: var(--lime);
  box-shadow: 0 0 8px rgba(203, 255, 61, 0.6);
  opacity: 0;
  animation: goalCaret 0.95s steps(1, end) 2.45s infinite;
}

.browser-rig {
  position: absolute;
  z-index: 4;
  top: 82px;
  left: 32px;
  width: 528px;
  height: 416px;
  perspective: 1200px;
}

.browser-float {
  animation: browserFloat 6.8s ease-in-out 1.5s infinite;
}

.browser-window {
  position: relative;
  width: 528px;
  height: 416px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  border: 1px solid rgba(203, 255, 61, 0.25);
  border-radius: 16px;
  background: #09110e;
  box-shadow:
    0 38px 86px rgba(0, 0, 0, 0.62),
    0 0 0 1px rgba(255, 255, 255, 0.035),
    0 0 70px rgba(173, 255, 75, 0.1);
  transform-origin: 50% 62%;
  animation: browserIn 1.1s cubic-bezier(0.16, 1, 0.3, 1) 0.22s both;
}

.browser-chrome {
  flex: none;
  height: 42px;
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 0 14px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.065);
  background: linear-gradient(180deg, rgba(23, 36, 29, 0.99), rgba(14, 23, 18, 0.99));
}

.browser-dots {
  flex: none;
  width: 40px;
  display: flex;
  gap: 6px;
}

.browser-dots span {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #ff7e67;
  box-shadow: 0 0 7px rgba(255, 126, 103, 0.34);
}

.browser-dots span:nth-child(2) {
  background: #f4c95d;
  box-shadow: 0 0 7px rgba(244, 201, 93, 0.25);
}

.browser-dots span:nth-child(3) {
  background: var(--lime);
  box-shadow: 0 0 7px rgba(203, 255, 61, 0.3);
}

.browser-address {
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
  letter-spacing: 0.015em;
  color: #b9cbbd;
}

.browser-address svg {
  color: var(--lime);
}

.browser-live {
  flex: none;
  width: 53px;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 5px;
  font-family: var(--font-mono);
  font-size: 7.5px;
  font-weight: 600;
  letter-spacing: 0.12em;
  color: var(--lime);
}

.browser-live span {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--lime);
  box-shadow: 0 0 7px rgba(203, 255, 61, 0.8);
  animation: smallPulse 1.5s ease-in-out infinite;
}

.browser-page {
  position: relative;
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  padding: 15px 18px 13px;
  overflow: hidden;
  background:
    radial-gradient(ellipse 68% 65% at 86% 0%, rgba(89, 229, 255, 0.055), transparent 65%),
    linear-gradient(180deg, #0c1612 0%, #080e0c 100%);
}

.browser-page::before {
  content: '';
  position: absolute;
  inset: 0;
  pointer-events: none;
  background-image: radial-gradient(rgba(218, 255, 199, 0.13) 0.7px, transparent 0.7px);
  background-size: 15px 15px;
  opacity: 0.24;
  mask-image: linear-gradient(110deg, #000, transparent 70%);
}

.page-head {
  position: relative;
  z-index: 2;
  flex: none;
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  margin-bottom: 9px;
}

.page-eyebrow {
  display: flex;
  align-items: center;
  gap: 5px;
  margin-bottom: 3px;
  font-family: var(--font-mono);
  font-size: 7.5px;
  font-weight: 500;
  letter-spacing: 0.13em;
  color: #81978a;
}

.page-eyebrow span {
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: var(--cyan);
  box-shadow: 0 0 6px rgba(89, 229, 255, 0.7);
}

.page-title {
  font-family: var(--font-display);
  font-size: 21px;
  font-weight: 650;
  line-height: 1.18;
  letter-spacing: -0.018em;
  color: #f1f7ed;
}

.page-title__mark {
  padding: 0 4px;
  color: var(--lime);
  font-weight: 400;
}

.page-title__light {
  font-weight: 400;
  color: #93a99b;
}

.page-counter {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 2px;
  padding-top: 2px;
  font-family: var(--font-mono);
  color: #7e9588;
}

.page-counter > span {
  font-size: 7px;
  letter-spacing: 0.16em;
}

.page-counter strong {
  font-size: 16px;
  font-weight: 600;
  letter-spacing: 0.02em;
  color: var(--lime-soft);
}

.page-counter em {
  font-size: 9px;
  font-style: normal;
  font-weight: 400;
  color: #6d8275;
}

.book-list {
  position: relative;
  z-index: 2;
  flex: none;
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.book-row {
  height: 55px;
  display: grid;
  grid-template-columns: 19px 27px minmax(0, 1fr) 58px 59px;
  align-items: center;
  gap: 9px;
  padding: 0 10px 0 8px;
  border: 1px solid rgba(255, 255, 255, 0.062);
  border-radius: 9px;
  background: rgba(255, 255, 255, 0.027);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.026);
  animation: rowFlash 6.4s ease-in-out 1.4s infinite;
}

.book-index {
  font-family: var(--font-mono);
  font-size: 8px;
  color: #62796c;
}

.mini-cover {
  position: relative;
  width: 25px;
  height: 36px;
  display: block;
  overflow: hidden;
  border-radius: 2px 4px 4px 2px;
  box-shadow: 0 5px 10px rgba(0, 0, 0, 0.3);
}

.mini-cover::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0;
  bottom: 0;
  width: 3px;
  background: rgba(0, 0, 0, 0.25);
}

.mini-cover::after {
  content: '';
  position: absolute;
  left: 6px;
  right: 4px;
  top: 10px;
  height: 2px;
  background: rgba(255, 255, 255, 0.78);
  box-shadow: 0 5px 0 rgba(255, 255, 255, 0.34), 0 10px 0 rgba(255, 255, 255, 0.22);
}

.mini-cover--amber {
  background: linear-gradient(145deg, #ffbc66, #ff6f59 54%, #8f3a37);
}

.mini-cover--cyan {
  background: linear-gradient(145deg, #76f1ff, #2b9ac1 58%, #173e66);
}

.mini-cover--lime {
  background: linear-gradient(145deg, #e0ff7a, #7edb54 55%, #245b3b);
}

.book-info {
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.book-info strong {
  overflow: hidden;
  font-family: var(--font-display);
  font-size: 12.8px;
  font-weight: 600;
  line-height: 1.25;
  letter-spacing: -0.005em;
  text-overflow: ellipsis;
  white-space: nowrap;
  color: #e4eee2;
}

.book-info small {
  font-family: var(--font-mono);
  font-size: 7px;
  letter-spacing: 0.02em;
  color: #687f72;
}

.book-price {
  font-family: var(--font-mono);
  font-size: 11.5px;
  font-weight: 600;
  color: var(--lime-soft);
  white-space: nowrap;
}

.book-stock {
  display: flex;
  align-items: center;
  gap: 4px;
  font-family: var(--font-body);
  font-size: 9.5px;
  color: #a2b9a8;
  white-space: nowrap;
}

.book-stock i {
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: #8ce56e;
  box-shadow: 0 0 5px rgba(140, 229, 110, 0.5);
}

.page-foot {
  position: relative;
  z-index: 3;
  flex: none;
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: auto;
  padding-top: 9px;
}

.field-tags {
  display: flex;
  gap: 6px;
}

.field-tags span {
  position: relative;
  padding: 4px 6px 4px 13px;
  border: 1px solid rgba(255, 255, 255, 0.065);
  border-radius: 5px;
  font-family: var(--font-mono);
  font-size: 7px;
  line-height: 1;
  letter-spacing: 0.02em;
  color: #819889;
}

.field-tags span::before {
  content: '';
  position: absolute;
  left: 5px;
  top: 50%;
  width: 3px;
  height: 3px;
  border-radius: 50%;
  background: rgba(203, 255, 61, 0.65);
  transform: translateY(-50%);
}

.next-button {
  display: inline-flex;
  align-items: center;
  gap: 9px;
  padding: 8px 12px 8px 13px;
  border-radius: 8px;
  background: linear-gradient(135deg, #ddff85, #b9fb25);
  box-shadow: 0 0 24px rgba(203, 255, 61, 0.23), inset 0 1px 0 rgba(255, 255, 255, 0.55);
  font-family: var(--font-display);
  font-size: 10.5px;
  font-weight: 700;
  line-height: 1;
  letter-spacing: 0.02em;
  color: #07110a;
  transform-origin: center;
  animation: nextPress 6.4s ease 1.4s infinite;
}

.next-button span {
  font-size: 12px;
  line-height: 0.8;
}

.scan-beam {
  position: absolute;
  z-index: 6;
  left: 0;
  right: 0;
  top: 60px;
  height: 2px;
  pointer-events: none;
  background: linear-gradient(90deg, transparent 2%, rgba(203, 255, 61, 0.8) 30%, #f1ffca 51%, rgba(203, 255, 61, 0.74) 70%, transparent 98%);
  box-shadow: 0 0 18px 3px rgba(203, 255, 61, 0.2);
  opacity: 0;
  animation: scanBeam 6.4s ease-in-out 1.4s infinite;
}

.click-ring {
  position: absolute;
  z-index: 11;
  top: 388px;
  left: 474px;
  width: 12px;
  height: 12px;
  margin: -6px 0 0 -6px;
  pointer-events: none;
}

.click-ring::before,
.click-ring::after {
  content: '';
  position: absolute;
  inset: 0;
  border: 1.5px solid var(--lime);
  border-radius: 50%;
  opacity: 0;
  animation: clickRipple 6.4s ease-out 1.4s infinite;
}

.click-ring::after {
  animation-delay: 1.52s;
}

.agent-cursor {
  position: absolute;
  z-index: 12;
  top: 0;
  left: 0;
  display: flex;
  align-items: flex-start;
  opacity: 0;
  pointer-events: none;
  filter: drop-shadow(0 5px 8px rgba(0, 0, 0, 0.55)) drop-shadow(0 0 9px rgba(203, 255, 61, 0.2));
  will-change: transform, opacity;
  animation: cursorTravel 6.4s cubic-bezier(0.42, 0, 0.2, 1) 1.4s infinite;
}

.agent-cursor svg {
  display: block;
  flex: none;
}

.agent-cursor__tag {
  position: absolute;
  top: -27px;
  left: 9px;
  padding: 4px 6px 3px;
  border-radius: 5px 5px 5px 1px;
  background: var(--lime);
  box-shadow: 0 0 16px rgba(203, 255, 61, 0.24);
  font-family: var(--font-mono);
  font-size: 7.5px;
  font-weight: 700;
  line-height: 1;
  letter-spacing: 0.08em;
  color: #08110a;
  white-space: nowrap;
}

.mission-log {
  position: absolute;
  z-index: 6;
  top: 510px;
  left: 45px;
  width: 514px;
  height: 36px;
  display: flex;
  align-items: center;
  padding: 0 13px;
  border: 1px solid rgba(255, 255, 255, 0.075);
  border-radius: 11px;
  background: linear-gradient(100deg, rgba(12, 22, 17, 0.86), rgba(7, 13, 10, 0.7));
  box-shadow: 0 16px 32px rgba(0, 0, 0, 0.28), inset 0 1px 0 rgba(255, 255, 255, 0.035);
  backdrop-filter: blur(8px);
  font-family: var(--font-mono);
  font-size: 8.5px;
  letter-spacing: 0.035em;
  color: #93a99b;
  animation: logIn 0.9s cubic-bezier(0.16, 1, 0.3, 1) 0.9s both;
}

.mission-log__title {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 7.5px;
  font-weight: 600;
  letter-spacing: 0.15em;
  color: var(--lime);
  white-space: nowrap;
}

.mission-log__title i {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--lime);
  box-shadow: 0 0 7px rgba(203, 255, 61, 0.8);
  animation: smallPulse 1.5s ease-in-out infinite;
}

.mission-log__sep {
  width: 1px;
  height: 13px;
  margin: 0 11px;
  background: rgba(255, 255, 255, 0.12);
}

.mission-log__steps {
  display: flex;
  align-items: center;
  gap: 7px;
  white-space: nowrap;
}

.mission-log__steps b {
  font-weight: 300;
  color: #4e6758;
}

.mission-log__result {
  padding: 4px 7px;
  border: 1px solid rgba(203, 255, 61, 0.24);
  border-radius: 5px;
  background: rgba(203, 255, 61, 0.075);
  color: var(--lime-soft);
  white-space: nowrap;
}

@keyframes smallPulse {
  0%, 100% { opacity: 0.45; transform: scale(0.86); }
  50% { opacity: 1; transform: scale(1); }
}

@keyframes haloBreathe {
  from { opacity: 0.76; transform: scale(0.96); }
  to { opacity: 1; transform: scale(1.04); }
}

@keyframes goalIn {
  from { opacity: 0; transform: translateY(-18px) scale(0.9) rotate(-3deg); }
  to { opacity: 1; transform: translateY(0) scale(1) rotate(-1.3deg); }
}

@keyframes goalType {
  to { clip-path: inset(0 0 0 0); }
}

@keyframes goalCaret {
  0%, 45% { opacity: 1; }
  46%, 100% { opacity: 0; }
}

@keyframes browserIn {
  from { opacity: 0; transform: translateY(46px) rotate(3.5deg) scale(0.93); filter: blur(5px); }
  to { opacity: 1; transform: translateY(0) rotate(0.8deg) scale(1); filter: blur(0); }
}

@keyframes browserFloat {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-7px); }
}

@keyframes cursorTravel {
  0% { transform: translate(316px, 140px) scale(1); opacity: 0; }
  7% { opacity: 1; }
  29% { transform: translate(393px, 209px) scale(1); opacity: 1; }
  47% { transform: translate(474px, 388px) scale(1); opacity: 1; }
  50% { transform: translate(474px, 388px) scale(0.82); }
  55% { transform: translate(474px, 388px) scale(1); }
  76% { transform: translate(474px, 388px) scale(1); opacity: 1; }
  92% { transform: translate(372px, 286px) scale(1); opacity: 1; }
  100% { transform: translate(298px, 128px) scale(1); opacity: 0; }
}

@keyframes clickRipple {
  0%, 44% { transform: scale(0.3); opacity: 0; }
  47% { opacity: 0.95; }
  60%, 100% { transform: scale(4.4); opacity: 0; }
}

@keyframes nextPress {
  0%, 46%, 56%, 100% { transform: scale(1); filter: brightness(1); }
  50% { transform: scale(0.92); filter: brightness(1.22); }
}

@keyframes scanBeam {
  0%, 48% { top: 58px; opacity: 0; }
  51% { opacity: 1; }
  74% { top: 296px; opacity: 0.95; }
  79%, 100% { top: 296px; opacity: 0; }
}

@keyframes rowFlash {
  0%, 51%, 85%, 100% { border-color: rgba(255, 255, 255, 0.062); background: rgba(255, 255, 255, 0.027); }
  63%, 75% { border-color: rgba(203, 255, 61, 0.31); background: rgba(203, 255, 61, 0.07); }
}

@keyframes logIn {
  from { opacity: 0; transform: translateY(15px); }
  to { opacity: 1; transform: translateY(0); }
}

@media (prefers-reduced-motion: reduce) {
  .cover-browser *,
  .cover-browser *::before,
  .cover-browser *::after {
    animation: none !important;
  }

  .goal-bubble { opacity: 1; transform: rotate(-1.3deg); }
  .goal-bubble__typed { clip-path: none; }
  .browser-window { opacity: 1; transform: rotate(0.8deg); }
  .agent-cursor { display: none; }
}
</style>
