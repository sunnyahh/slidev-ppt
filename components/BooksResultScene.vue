<script setup lang="ts">
import AmbientBackdrop from './AmbientBackdrop.vue'
import DeckFooter from './DeckFooter.vue'
import DeckHeader from './DeckHeader.vue'
import SlideHeading from './SlideHeading.vue'

const rows = [
  { index: '01', title: 'A Light in the Attic', price: '£51.77', stock: 'In stock', link: 'books.toscrape.com/…', tone: 'amber' },
  { index: '02', title: 'The Grand Design', price: '£21.06', stock: 'In stock', link: 'books.toscrape.com/…', tone: 'cyan' },
  { index: '03', title: 'The Little Prince', price: '£19.95', stock: 'In stock', link: 'books.toscrape.com/…', tone: 'lime' },
]
</script>

<template>
  <div class="result-scene scene">
    <AmbientBackdrop variant="bridge" />
    <DeckHeader />

    <SlideHeading index="CASE 03" eyebrow="从动作，到交付物" latin="BOOKS TO SCRAPE / 40 BOOKS → ONE FILE">
      最后，交到你手里的<span class="hl-lime">是一张表。</span>
      <template #lede>
        打开 <strong>2 页</strong>，进入 <strong>40 个详情页</strong>，把每本书的字段沉到同一个文件里。
      </template>
    </SlideHeading>

    <div class="result-stage">
      <aside class="run-summary">
        <div class="run-summary__top">
          <span class="run-summary__label"><i /> RUN COMPLETE</span>
          <span class="run-summary__tag">采集完成</span>
        </div>

        <div class="run-summary__count">
          <strong>40</strong>
          <span>/ 40 本</span>
        </div>

        <div class="run-summary__meta">
          <span>2 页</span>
          <i />
          <span>40 个详情页</span>
          <i />
          <span>4 个字段</span>
        </div>

        <div class="run-books" aria-hidden="true">
          <span
            v-for="n in 40"
            :key="n"
            :style="{ '--n': n - 1 }"
          >{{ String(n).padStart(2, '0') }}</span>
        </div>

        <div class="run-summary__file">
          <span class="run-summary__file-icon">
            <svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="1.45" stroke-linecap="round" stroke-linejoin="round"><path d="M6 2.8h8l4 4v14.4H6z" /><path d="M14 2.8v4h4M9 12h6M9 15.5h6" /></svg>
          </span>
          <div>
            <small>SAVED TO CURRENT DIR</small>
            <strong>书籍汇总.md</strong>
          </div>
          <span class="run-summary__saved">✓</span>
        </div>

        <div class="run-summary__sweep" />
      </aside>

      <section class="result-file">
        <div class="result-file__head">
          <div>
            <div class="result-file__eyebrow">
              <span /> OUTPUT / 交付物预览
              <em>示例三行 · 价格与库存为演示数据</em>
            </div>
            <h2>
              <svg viewBox="0 0 24 24" width="21" height="21" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M6 2.8h8l4 4v14.4H6z" /><path d="M14 2.8v4h4M9 12h6M9 15.5h6" /></svg>
              书籍汇总.md
              <small>Markdown · Table</small>
            </h2>
          </div>
          <span class="saved-badge"><i>✓</i> 已保存</span>
        </div>

        <div class="result-table">
          <div class="result-table__head">
            <span>书名</span>
            <span>价格（英镑）</span>
            <span>库存数量</span>
            <span>详情链接</span>
          </div>
          <div v-for="(row, i) in rows" :key="row.index" class="result-row" :style="{ '--i': i }">
            <span class="result-book">
              <i class="result-book__cover" :class="`result-book__cover--${row.tone}`" />
              <b>{{ row.title }}</b>
            </span>
            <span class="result-price">{{ row.price }}</span>
            <span class="result-stock"><i />{{ row.stock }}</span>
            <span class="result-link">{{ row.link }}</span>
          </div>
          <div class="result-table__more">
            <span>···</span>
            <span>其余 37 条已写入同一张表</span>
            <span>···</span>
          </div>
          <div class="result-table__scan" />
        </div>

        <div class="result-file__foot">
          <span><i /> 40 / 40 rows written</span>
          <span>字段：完整书名 · 价格 · 库存数量 · 详情链接</span>
          <strong>DONE ✓</strong>
        </div>
      </section>
    </div>

    <DeckFooter page="13" section="案例三 / 交付《书籍汇总.md》" meta="AUTO DEMO / 40 本书，一张表，一个文件" />
  </div>
</template>

<style scoped>
.result-scene {
  font-family: var(--font-body);
}

.result-stage {
  position: absolute;
  z-index: 8;
  top: 298px;
  left: 64px;
  width: 1152px;
  height: 345px;
  display: grid;
  grid-template-columns: 372px minmax(0, 1fr);
  gap: 17px;
  animation: resultStageIn 0.95s cubic-bezier(0.16, 1, 0.3, 1) 0.25s both;
}

.run-summary,
.result-file {
  position: relative;
  height: 345px;
  overflow: hidden;
  border: 1px solid rgba(232, 250, 225, 0.1);
  border-radius: 20px;
  background:
    radial-gradient(ellipse 90% 80% at 0% 0%, rgba(203, 255, 61, 0.08), transparent 71%),
    linear-gradient(155deg, rgba(17, 31, 23, 0.92), rgba(7, 14, 11, 0.92));
  box-shadow: 0 28px 60px rgba(0, 0, 0, 0.33), inset 0 1px 0 rgba(255, 255, 255, 0.055);
  backdrop-filter: blur(8px);
}

.run-summary {
  padding: 18px 20px 15px;
  border-color: rgba(203, 255, 61, 0.25);
}

.result-file {
  padding: 15px 18px 12px;
  border-color: rgba(89, 229, 255, 0.18);
}

.run-summary::before,
.result-file::before {
  content: '';
  position: absolute;
  left: 20px;
  top: 0;
  width: 57px;
  height: 2px;
  background: var(--lime);
  box-shadow: 0 0 13px rgba(203, 255, 61, 0.55);
}

.result-file::before {
  background: var(--cyan);
  box-shadow: 0 0 13px rgba(89, 229, 255, 0.52);
}

.run-summary__top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-family: var(--font-mono);
  font-size: 8px;
  letter-spacing: 0.1em;
  color: var(--lime);
}

.run-summary__label {
  display: flex;
  align-items: center;
  gap: 6px;
  font-weight: 600;
}

.run-summary__label i {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--lime);
  box-shadow: 0 0 8px rgba(203, 255, 61, 0.82);
  animation: resultBlink 1.5s ease-in-out infinite;
}

.run-summary__tag {
  padding: 4px 7px;
  border: 1px solid rgba(203, 255, 61, 0.28);
  border-radius: 4px;
  background: rgba(203, 255, 61, 0.06);
  font-family: var(--font-body);
  font-size: 9px;
  letter-spacing: 0.07em;
  color: #dcf6ac;
}

.run-summary__count {
  display: flex;
  align-items: baseline;
  gap: 10px;
  margin-top: 9px;
  line-height: 0.95;
}

.run-summary__count strong {
  font-family: var(--font-display);
  font-size: 120px;
  font-weight: 700;
  line-height: 0.86;
  letter-spacing: -0.085em;
  color: #e6ff9e;
  text-shadow: 0 0 36px rgba(203, 255, 61, 0.2);
  animation: countIn 0.95s cubic-bezier(0.16, 1, 0.3, 1) 0.42s both;
}

.run-summary__count > span {
  font-family: var(--font-body);
  font-size: 17px;
  font-weight: 550;
  letter-spacing: 0.025em;
  color: #b4ccb8;
}

.run-summary__meta {
  display: flex;
  align-items: center;
  gap: 7px;
  margin-top: 12px;
  font-size: 11.5px;
  font-weight: 500;
  letter-spacing: 0.03em;
  color: #a8c0b1;
  white-space: nowrap;
}

.run-summary__meta i {
  width: 3px;
  height: 3px;
  border-radius: 50%;
  background: #688575;
}

.run-books {
  display: grid;
  grid-template-columns: repeat(10, 1fr);
  gap: 6px 7px;
  width: 276px;
  margin-top: 14px;
}

.run-books span {
  position: relative;
  height: 12px;
  display: grid;
  place-items: center;
  border: 1px solid rgba(203, 255, 61, 0.23);
  border-radius: 3px;
  background: rgba(203, 255, 61, 0.035);
  font-family: var(--font-mono);
  font-size: 5.5px;
  line-height: 1;
  color: #58705c;
  opacity: 0;
  transform: scale(0.6);
  animation: bookDotOn 0.35s cubic-bezier(0.2, 1.4, 0.3, 1) both;
  animation-delay: calc(0.65s + var(--n) * 52ms);
}

.run-summary__file {
  position: absolute;
  left: 20px;
  right: 20px;
  bottom: 14px;
  height: 48px;
  display: flex;
  align-items: center;
  gap: 9px;
  padding: 0 10px 0 8px;
  border: 1px solid rgba(203, 255, 61, 0.32);
  border-radius: 10px;
  background: rgba(203, 255, 61, 0.065);
  box-shadow: 0 0 23px rgba(203, 255, 61, 0.05);
  opacity: 0;
  transform: translateY(8px);
  animation: fileSavedIn 0.55s cubic-bezier(0.2, 1.3, 0.3, 1) 3.32s both;
}

.run-summary__file-icon {
  flex: none;
  width: 31px;
  height: 31px;
  display: grid;
  place-items: center;
  border: 1px solid rgba(203, 255, 61, 0.29);
  border-radius: 8px;
  color: var(--lime);
  background: rgba(203, 255, 61, 0.075);
}

.run-summary__file > div {
  display: flex;
  flex-direction: column;
  gap: 1px;
}

.run-summary__file small {
  font-family: var(--font-mono);
  font-size: 6.5px;
  letter-spacing: 0.09em;
  color: #8eaa96;
}

.run-summary__file strong {
  font-family: var(--font-mono);
  font-size: 13px;
  font-weight: 500;
  letter-spacing: 0.01em;
  color: #e9ffc3;
}

.run-summary__saved {
  width: 21px;
  height: 21px;
  display: grid;
  place-items: center;
  margin-left: auto;
  border-radius: 50%;
  background: var(--lime);
  color: #07110a;
  font-family: var(--font-mono);
  font-size: 12px;
  font-weight: 800;
  box-shadow: 0 0 13px rgba(203, 255, 61, 0.3);
}

.run-summary__sweep {
  position: absolute;
  left: 0;
  right: 0;
  top: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(203, 255, 61, 0.86), transparent);
  box-shadow: 0 0 16px 2px rgba(203, 255, 61, 0.19);
  opacity: 0;
  animation: resultSweep 3.6s ease-in-out 1.2s infinite;
}

.result-file__head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 10px;
}

.result-file__eyebrow {
  display: flex;
  align-items: center;
  gap: 7px;
  font-family: var(--font-mono);
  font-size: 7.5px;
  letter-spacing: 0.09em;
  color: var(--cyan);
}

.result-file__eyebrow > span {
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: var(--cyan);
  box-shadow: 0 0 7px rgba(89, 229, 255, 0.75);
}

.result-file__eyebrow em {
  margin-left: 2px;
  font-family: var(--font-body);
  font-size: 8.5px;
  font-style: normal;
  letter-spacing: 0.04em;
  color: #789486;
}

.result-file h2 {
  display: flex;
  align-items: center;
  gap: 7px;
  margin: 5px 0 0;
  font-family: var(--font-body);
  font-size: 23px;
  font-weight: 800;
  line-height: 1.2;
  letter-spacing: 0.01em;
  color: #f0f6ec;
}

.result-file h2 svg {
  color: var(--cyan);
}

.result-file h2 small {
  margin-left: 3px;
  font-family: var(--font-mono);
  font-size: 8px;
  font-weight: 400;
  letter-spacing: 0.035em;
  color: #7d9989;
}

.saved-badge {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  margin-top: 5px;
  padding: 5px 8px;
  border: 1px solid rgba(203, 255, 61, 0.33);
  border-radius: 6px;
  background: rgba(203, 255, 61, 0.07);
  font-size: 9.5px;
  font-weight: 500;
  color: #dff8af;
  white-space: nowrap;
  opacity: 0;
  transform: scale(0.85);
  animation: savedBadgeIn 0.45s cubic-bezier(0.2, 1.4, 0.3, 1) 3.36s both;
}

.saved-badge i {
  display: grid;
  place-items: center;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--lime);
  color: #07110a;
  font-family: var(--font-mono);
  font-size: 8px;
  font-weight: 700;
}

.result-table {
  position: relative;
  margin-top: 8px;
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.07);
  border-radius: 11px;
  background: rgba(5, 12, 9, 0.38);
}

.result-table__head,
.result-row {
  display: grid;
  grid-template-columns: minmax(0, 1.62fr) 96px 80px minmax(0, 1.05fr);
  align-items: center;
  column-gap: 10px;
  padding: 0 12px;
}

.result-table__head {
  height: 27px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.07);
  background: rgba(255, 255, 255, 0.035);
  font-family: var(--font-mono);
  font-size: 7.5px;
  letter-spacing: 0.045em;
  color: #8ea899;
}

.result-row {
  height: 45px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.055);
  font-size: 11px;
  color: #dbe8da;
  opacity: 0;
  transform: translateY(7px);
  animation: resultRowIn 0.5s cubic-bezier(0.16, 1, 0.3, 1) both;
  animation-delay: calc(0.7s + var(--i) * 140ms);
}

.result-book {
  display: flex;
  align-items: center;
  gap: 8px;
  min-width: 0;
}

.result-book__cover {
  flex: none;
  width: 18px;
  height: 26px;
  border-radius: 2px 3px 3px 2px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
  background: linear-gradient(145deg, #ffbc66, #ff6f59 54%, #8f3a37);
}

.result-book__cover--cyan { background: linear-gradient(145deg, #76f1ff, #2b9ac1 58%, #173e66); }
.result-book__cover--lime { background: linear-gradient(145deg, #e0ff7a, #7edb54 55%, #245b3b); }

.result-book b {
  overflow: hidden;
  font-family: var(--font-display);
  font-size: 12.5px;
  font-weight: 600;
  letter-spacing: -0.005em;
  text-overflow: ellipsis;
  white-space: nowrap;
  color: #e5f0e3;
}

.result-price {
  font-family: var(--font-mono);
  font-size: 11.5px;
  font-weight: 600;
  color: var(--lime-soft);
  white-space: nowrap;
}

.result-stock {
  display: flex;
  align-items: center;
  gap: 4px;
  font-size: 10px;
  color: #b4cab8;
  white-space: nowrap;
}

.result-stock i {
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: #88e368;
  box-shadow: 0 0 6px rgba(136, 227, 104, 0.5);
}

.result-link {
  overflow: hidden;
  font-family: var(--font-mono);
  font-size: 8.5px;
  text-overflow: ellipsis;
  white-space: nowrap;
  color: #8aacab;
}

.result-table__more {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  height: 25px;
  font-family: var(--font-body);
  font-size: 8.5px;
  letter-spacing: 0.035em;
  color: #728e80;
}

.result-table__more span:first-child,
.result-table__more span:last-child {
  font-family: var(--font-mono);
  letter-spacing: 0.08em;
  color: #6a8a7b;
}

.result-table__scan {
  position: absolute;
  left: 0;
  right: 0;
  top: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(89, 229, 255, 0.82) 30%, rgba(203, 255, 61, 0.82) 65%, transparent);
  box-shadow: 0 0 14px 2px rgba(89, 229, 255, 0.15);
  opacity: 0;
  animation: tableScan 4.2s ease-in-out 1.8s infinite;
  pointer-events: none;
}

.result-file__foot {
  display: flex;
  align-items: center;
  gap: 15px;
  height: 26px;
  margin-top: 3px;
  font-size: 8.5px;
  letter-spacing: 0.025em;
  color: #7f9c8c;
  white-space: nowrap;
}

.result-file__foot span:first-child {
  display: flex;
  align-items: center;
  gap: 5px;
  font-family: var(--font-mono);
  font-size: 7.5px;
  letter-spacing: 0.035em;
  color: #a8c5ab;
}

.result-file__foot i {
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: var(--lime);
  box-shadow: 0 0 6px rgba(203, 255, 61, 0.7);
}

.result-file__foot strong {
  margin-left: auto;
  font-family: var(--font-mono);
  font-size: 7.5px;
  font-weight: 600;
  letter-spacing: 0.08em;
  color: var(--lime);
}

@keyframes resultStageIn {
  from { opacity: 0; transform: translateY(24px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes resultBlink {
  0%, 100% { opacity: 0.45; }
  50% { opacity: 1; }
}

@keyframes countIn {
  from { opacity: 0; transform: translateY(22px) scale(0.85); filter: blur(4px); }
  to { opacity: 1; transform: translateY(0) scale(1); filter: blur(0); }
}

@keyframes bookDotOn {
  from { opacity: 0; transform: scale(0.6); color: #58705c; border-color: rgba(203, 255, 61, 0.23); background: rgba(203, 255, 61, 0.035); }
  to { opacity: 1; transform: scale(1); color: #0c160b; border-color: var(--lime); background: var(--lime); }
}

@keyframes fileSavedIn {
  from { opacity: 0; transform: translateY(8px) scale(0.95); }
  to { opacity: 1; transform: translateY(0) scale(1); }
}

@keyframes savedBadgeIn {
  from { opacity: 0; transform: scale(0.85); }
  to { opacity: 1; transform: scale(1); }
}

@keyframes resultRowIn {
  from { opacity: 0; transform: translateY(7px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes resultSweep {
  0% { top: 0; opacity: 0; }
  10% { opacity: 0.72; }
  75% { top: 100%; opacity: 0.55; }
  90%, 100% { top: 100%; opacity: 0; }
}

@keyframes tableScan {
  0% { top: 0; opacity: 0; }
  8% { opacity: 0.65; }
  65% { top: 100%; opacity: 0.4; }
  80%, 100% { top: 100%; opacity: 0; }
}

@media (prefers-reduced-motion: reduce) {
  .result-scene *, .result-scene *::before, .result-scene *::after {
    animation: none !important;
  }
  .run-books span, .run-summary__file, .saved-badge, .result-row {
    opacity: 1;
    transform: none;
  }
}
</style>
