<template>
  <header class="deck-header">
    <div class="deck-header__brand">
      <span class="deck-header__mark" aria-hidden="true"><i /></span>
      <span class="deck-header__latin">AGENT <b>×</b> BROWSER</span>
      <span class="deck-header__slash">/</span>
      <span class="deck-header__cn">AI 实战 · 第 07 期</span>
    </div>
    <div class="deck-header__right">
      <span aria-hidden="true" class="deck-header__signal" />
      <span>PLAYWRIGHT MCP</span>
      <span class="deck-header__sep" />
      <span class="deck-header__live">LIVE</span>
    </div>
  </header>
</template>

<style scoped>
.deck-header {
  position: absolute;
  z-index: 30;
  top: 25px;
  left: 56px;
  right: 56px;
  height: 26px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  color: #9aada0;
  animation: headerIn 0.8s cubic-bezier(0.16, 1, 0.3, 1) both;
}

.deck-header__brand,
.deck-header__right {
  display: flex;
  align-items: center;
}

.deck-header__brand {
  gap: 10px;
}

.deck-header__mark {
  width: 16px;
  height: 16px;
  display: grid;
  place-items: center;
  border: 1px solid rgba(203, 255, 61, 0.55);
  border-radius: 4px;
  transform: rotate(0deg);
  box-shadow: 0 0 15px rgba(203, 255, 61, 0.1);
}

.deck-header__mark i {
  width: 6px;
  height: 6px;
  background: var(--lime);
  transform: rotate(45deg);
  box-shadow: 0 0 7px rgba(203, 255, 61, 0.65);
}

.deck-header__latin {
  font-family: var(--font-display);
  font-size: 12px;
  font-weight: 650;
  letter-spacing: 0.105em;
  color: #e8f2e6;
}

.deck-header__latin b {
  padding: 0 1px;
  color: var(--lime);
  font-weight: 500;
}

.deck-header__slash {
  color: #42594e;
  font-family: var(--font-mono);
  font-size: 10px;
}

.deck-header__cn {
  font-size: 10.5px;
  font-weight: 500;
  letter-spacing: 0.11em;
  color: #8fa398;
}

.deck-header__right {
  gap: 9px;
  font-family: var(--font-mono);
  font-size: 9.5px;
  letter-spacing: 0.13em;
  color: #a5b6a9;
}

.deck-header__signal {
  position: relative;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--lime);
  box-shadow: 0 0 9px rgba(203, 255, 61, 0.8);
}

.deck-header__signal::after {
  content: '';
  position: absolute;
  inset: -4px;
  border-radius: 50%;
  border: 1px solid rgba(203, 255, 61, 0.42);
  animation: headerPing 2.3s ease-out infinite;
}

.deck-header__sep {
  width: 1px;
  height: 10px;
  background: rgba(255, 255, 255, 0.15);
}

.deck-header__live {
  color: var(--lime);
  font-weight: 600;
}

@keyframes headerIn {
  from { opacity: 0; transform: translateY(-10px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes headerPing {
  0% { transform: scale(0.5); opacity: 0.85; }
  75%, 100% { transform: scale(1.55); opacity: 0; }
}
</style>
