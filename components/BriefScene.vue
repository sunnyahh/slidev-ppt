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

const stage = computed(() => Math.max(0, Math.min(4, Number(props.step) || 0)))
const statusCopy = [
  'READY · 按 → 把需求写具体',
  '1 / 4 · 网址已明确',
  '2 / 4 · 范围已明确',
  '3 / 4 · 字段已明确',
  '4 / 4 · 可以执行 ✓',
]
</script>

<template>
  <div class="brief-scene scene" :class="`brief-scene--step-${stage}`">
    <AmbientBackdrop variant="bridge" />
    <DeckHeader />

    <SlideHeading index="CASE 03" eyebrow="网页信息批量搜集" latin="BOOKS TO SCRAPE / WRITE A REAL BRIEF" size="sm">
      别只说<span class="brief-bad">「帮我爬一下」</span>。
      <template #lede>
        把需求写成一张 Agent 能照着执行的<strong>任务单</strong>：网址、范围、字段，一个都别少。
      </template>
    </SlideHeading>

    <div class="brief-status">
      <span class="brief-status__bars" aria-hidden="true">
        <i :class="{ 'is-on': stage >= 1 }" />
        <i :class="{ 'is-on': stage >= 2 }" />
        <i :class="{ 'is-on': stage >= 3 }" />
        <i :class="{ 'is-on': stage >= 4 }" />
      </span>
      <span>{{ statusCopy[stage] }}</span>
    </div>

    <section class="brief-board">
      <div class="brief-board__top">
        <div class="brief-board__title">
          <span class="brief-board__led" />
          TASK BRIEF
          <i>/</i>
          给 Agent 的爬虫作业单
        </div>
        <span class="brief-board__sample">示例站点 · 价格与库存为演示数据</span>
      </div>

      <div class="brief-rows">
        <article class="brief-row brief-row--cyan" :class="{ 'is-on': stage >= 1 }">
          <span class="brief-row__no">01</span>
          <div class="brief-row__label"><small>URL</small><strong>网址</strong></div>
          <div class="brief-row__content">
            <span class="brief-token brief-token--code">https://books.toscrape.com/</span>
            <small>从首页开始</small>
          </div>
          <span class="brief-row__mark">✓</span>
          <span class="brief-row__sheen" />
        </article>

        <article class="brief-row brief-row--lime" :class="{ 'is-on': stage >= 2 }">
          <span class="brief-row__no">02</span>
          <div class="brief-row__label"><small>RANGE</small><strong>范围</strong></div>
          <div class="brief-row__content">
            <span class="brief-token">首页</span>
            <i class="brief-row__arrow">→</i>
            <span class="brief-token">前 2 页</span>
            <i class="brief-row__arrow">→</i>
            <span class="brief-token">共 40 本书</span>
            <small>每一本都进入详情页</small>
          </div>
          <span class="brief-row__mark">✓</span>
          <span class="brief-row__sheen" />
        </article>

        <article class="brief-row brief-row--amber" :class="{ 'is-on': stage >= 3 }">
          <span class="brief-row__no">03</span>
          <div class="brief-row__label"><small>FIELDS</small><strong>字段</strong></div>
          <div class="brief-row__content brief-row__content--chips">
            <span class="brief-token">完整书名</span>
            <span class="brief-token">价格（英镑）</span>
            <span class="brief-token">库存数量</span>
            <span class="brief-token">详情链接</span>
          </div>
          <span class="brief-row__mark">✓</span>
          <span class="brief-row__sheen" />
        </article>

        <article class="brief-row brief-row--coral" :class="{ 'is-on': stage >= 4 }">
          <span class="brief-row__no">04</span>
          <div class="brief-row__label"><small>OUTPUT</small><strong>交付</strong></div>
          <div class="brief-row__content">
            <span>整理成表格</span>
            <i class="brief-row__arrow">→</i>
            <span class="brief-file">
              <svg viewBox="0 0 24 24" width="13" height="13" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M6 2.8h8l4 4v14.4H6z" /><path d="M14 2.8v4h4M9 12h6M9 15.5h6" /></svg>
              书籍汇总.md
            </span>
            <small>保存到当前目录</small>
          </div>
          <span class="brief-row__mark">✓</span>
          <span class="brief-row__sheen" />
        </article>
      </div>

      <div class="brief-board__foot">
        <span><i />SPEC CHECK</span>
        <span>{{ stage >= 4 ? '四要素齐全 · Agent 可以开工' : '每补齐一项，任务就少一种歧义' }}</span>
        <b>{{ stage }} / 4</b>
      </div>
    </section>

    <DeckFooter page="12" section="案例三 / 网页信息批量搜集" meta="CLICK × 4 / 网址 → 范围 → 字段 → 交付" />
  </div>
</template>

<style scoped>
.brief-scene {
  font-family: var(--font-body);
}

.brief-bad {
  color: var(--coral);
  text-decoration: line-through;
  text-decoration-thickness: 3px;
  text-decoration-color: rgba(255, 139, 104, 0.62);
  text-decoration-skip-ink: none;
}

.brief-status {
  position: absolute;
  z-index: 12;
  top: 252px;
  right: 64px;
  display: flex;
  align-items: center;
  gap: 9px;
  font-family: var(--font-mono);
  font-size: 8.5px;
  letter-spacing: 0.045em;
  color: #a7bbae;
  white-space: nowrap;
}

.brief-status__bars {
  display: flex;
  gap: 3px;
}

.brief-status__bars i {
  width: 17px;
  height: 3px;
  border-radius: 2px;
  background: rgba(255, 255, 255, 0.12);
  transition: background 0.35s ease, box-shadow 0.35s ease;
}

.brief-status__bars i:nth-child(1).is-on { background: var(--cyan); box-shadow: 0 0 7px rgba(89, 229, 255, 0.45); }
.brief-status__bars i:nth-child(2).is-on { background: var(--lime); box-shadow: 0 0 7px rgba(203, 255, 61, 0.45); }
.brief-status__bars i:nth-child(3).is-on { background: #ffc857; box-shadow: 0 0 7px rgba(255, 200, 87, 0.45); }
.brief-status__bars i:nth-child(4).is-on { background: var(--coral); box-shadow: 0 0 7px rgba(255, 139, 104, 0.45); }

.brief-scene--step-4 .brief-status {
  color: var(--lime);
}

.brief-board {
  position: absolute;
  z-index: 8;
  top: 284px;
  left: 64px;
  width: 1152px;
  height: 356px;
  padding: 14px 20px 12px;
  overflow: hidden;
  border: 1px solid rgba(232, 250, 225, 0.1);
  border-radius: 22px;
  background:
    radial-gradient(ellipse 65% 80% at 94% 0%, rgba(203, 255, 61, 0.06), transparent 70%),
    linear-gradient(155deg, rgba(16, 29, 22, 0.9), rgba(7, 14, 11, 0.91));
  box-shadow: 0 30px 64px rgba(0, 0, 0, 0.35), inset 0 1px 0 rgba(255, 255, 255, 0.055);
  backdrop-filter: blur(8px);
  animation: briefBoardIn 0.95s cubic-bezier(0.16, 1, 0.3, 1) 0.26s both;
}

.brief-board::before {
  content: '';
  position: absolute;
  inset: 0;
  pointer-events: none;
  background-image: radial-gradient(rgba(214, 245, 205, 0.17) 0.7px, transparent 0.7px);
  background-size: 21px 21px;
  opacity: 0.22;
  mask-image: linear-gradient(90deg, transparent, #000 25%, #000 78%, transparent);
}

.brief-board::after {
  content: '';
  position: absolute;
  left: 24px;
  top: 0;
  width: 60px;
  height: 2px;
  background: var(--lime);
  box-shadow: 0 0 12px rgba(203, 255, 61, 0.49);
}

.brief-board__top {
  position: relative;
  z-index: 2;
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 24px;
  font-family: var(--font-mono);
  font-size: 8.5px;
  letter-spacing: 0.1em;
  color: #95af9e;
}

.brief-board__title {
  display: flex;
  align-items: center;
  gap: 7px;
  font-weight: 500;
}

.brief-board__led {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--lime);
  box-shadow: 0 0 7px rgba(203, 255, 61, 0.8);
}

.brief-board__title i {
  color: #4b6757;
  font-style: normal;
}

.brief-board__sample {
  font-family: var(--font-body);
  font-size: 9px;
  letter-spacing: 0.045em;
  color: #748e7d;
}

.brief-rows {
  position: relative;
  z-index: 2;
  display: flex;
  flex-direction: column;
  gap: 5px;
  margin-top: 6px;
}

.brief-row {
  --accent: var(--lime);
  --accent-rgb: 203, 255, 61;
  position: relative;
  height: 52px;
  display: grid;
  grid-template-columns: 29px 105px minmax(0, 1fr) 22px;
  align-items: center;
  gap: 11px;
  padding: 0 13px 0 11px;
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.07);
  border-radius: 11px;
  background: rgba(255, 255, 255, 0.024);
  opacity: 0.26;
  transition:
    opacity 0.5s ease,
    border-color 0.45s ease,
    background 0.45s ease,
    box-shadow 0.45s ease;
}

.brief-row--cyan {
  --accent: var(--cyan);
  --accent-rgb: 89, 229, 255;
}

.brief-row--amber {
  --accent: #ffc857;
  --accent-rgb: 255, 200, 87;
}

.brief-row--coral {
  --accent: var(--coral);
  --accent-rgb: 255, 139, 104;
}

.brief-row.is-on {
  opacity: 1;
  border-color: rgba(var(--accent-rgb), 0.37);
  background:
    linear-gradient(90deg, rgba(var(--accent-rgb), 0.08), rgba(255, 255, 255, 0.027) 35%, rgba(255, 255, 255, 0.018));
  box-shadow: 0 0 22px rgba(var(--accent-rgb), 0.045), inset 0 1px 0 rgba(255, 255, 255, 0.035);
}

.brief-row__no {
  width: 27px;
  height: 27px;
  display: inline-grid;
  place-items: center;
  border: 1px solid rgba(var(--accent-rgb), 0.3);
  border-radius: 8px;
  font-family: var(--font-mono);
  font-size: 8.5px;
  font-weight: 500;
  color: var(--accent);
  transition: all 0.4s ease;
}

.brief-row.is-on .brief-row__no {
  border-color: rgba(var(--accent-rgb), 0.78);
  background: rgba(var(--accent-rgb), 0.16);
  box-shadow: 0 0 14px rgba(var(--accent-rgb), 0.18);
}

.brief-row__label {
  display: flex;
  flex-direction: column;
  gap: 2px;
  line-height: 1;
  white-space: nowrap;
}

.brief-row__label small {
  font-family: var(--font-mono);
  font-size: 6.5px;
  font-weight: 500;
  letter-spacing: 0.12em;
  color: var(--accent);
  opacity: 0.8;
}

.brief-row__label strong {
  font-size: 13px;
  font-weight: 600;
  letter-spacing: 0.07em;
  color: #d5e7d8;
}

.brief-row__content {
  min-width: 0;
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 17px;
  font-weight: 550;
  letter-spacing: 0.015em;
  color: #e9f3e8;
  white-space: nowrap;
}

.brief-row__content small {
  margin-left: 2px;
  font-size: 10.5px;
  font-weight: 400;
  letter-spacing: 0.035em;
  color: #849d8e;
}

.brief-token {
  padding: 2px 7px 3px;
  border: 1px solid rgba(var(--accent-rgb), 0.22);
  border-radius: 6px;
  background: rgba(var(--accent-rgb), 0.055);
  font-weight: 550;
  color: #edf8eb;
}

.brief-token--code {
  font-family: var(--font-mono);
  font-size: 14px;
  font-weight: 450;
  letter-spacing: -0.015em;
  color: #9deeff;
}

.brief-row__arrow {
  font-family: var(--font-mono);
  font-size: 12px;
  font-style: normal;
  font-weight: 300;
  color: #678171;
}

.brief-row__mark {
  width: 21px;
  height: 21px;
  display: grid;
  place-items: center;
  border: 1px solid rgba(var(--accent-rgb), 0.35);
  border-radius: 50%;
  font-family: var(--font-mono);
  font-size: 11px;
  font-weight: 600;
  color: var(--accent);
  opacity: 0.35;
  transform: scale(0.8);
  transition: all 0.42s cubic-bezier(0.2, 1.4, 0.3, 1);
}

.brief-row.is-on .brief-row__mark {
  border-color: var(--accent);
  background: var(--accent);
  color: #07110a;
  opacity: 1;
  transform: scale(1);
  box-shadow: 0 0 12px rgba(var(--accent-rgb), 0.28);
}

.brief-file {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 3px 8px 3px 6px;
  border: 1px solid rgba(255, 139, 104, 0.33);
  border-radius: 6px;
  background: rgba(255, 139, 104, 0.085);
  font-family: var(--font-mono);
  font-size: 12px;
  font-weight: 500;
  color: #ffd4c8;
}

.brief-file svg { color: var(--coral); }

.brief-row__sheen {
  position: absolute;
  z-index: 3;
  inset: 0;
  pointer-events: none;
  background: linear-gradient(110deg, transparent 34%, rgba(var(--accent-rgb), 0.15) 50%, transparent 64%);
  opacity: 0;
  transform: translateX(-110%);
}

.brief-row.is-on .brief-row__sheen {
  animation: briefSheen 0.8s cubic-bezier(0.16, 1, 0.3, 1) both;
}

.brief-board__foot {
  position: relative;
  z-index: 2;
  height: 24px;
  display: flex;
  align-items: center;
  gap: 8px;
  margin-top: 5px;
  font-size: 9.5px;
  letter-spacing: 0.03em;
  color: #80998a;
}

.brief-board__foot span:first-child {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  font-family: var(--font-mono);
  font-size: 7.5px;
  font-weight: 500;
  letter-spacing: 0.11em;
  color: var(--lime);
}

.brief-board__foot i {
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: var(--lime);
  box-shadow: 0 0 6px rgba(203, 255, 61, 0.75);
}

.brief-board__foot b {
  margin-left: auto;
  font-family: var(--font-mono);
  font-size: 9px;
  font-weight: 500;
  letter-spacing: 0.05em;
  color: #a7bcae;
}

.brief-scene--step-4 .brief-board__foot b {
  color: var(--lime);
}

@keyframes briefBoardIn {
  from { opacity: 0; transform: translateY(23px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes briefSheen {
  0% { transform: translateX(-110%); opacity: 0; }
  25% { opacity: 1; }
  100% { transform: translateX(110%); opacity: 0; }
}

@media (prefers-reduced-motion: reduce) {
  .brief-scene *, .brief-scene *::before, .brief-scene *::after {
    animation: none !important;
  }
}
</style>
