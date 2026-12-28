<script setup lang="ts">
defineProps<{
  page: string
  section: string
  meta?: string
}>()
</script>

<template>
  <footer class="deck-footer">
    <span class="deck-footer__number">{{ page }}</span>
    <span class="deck-footer__rule" aria-hidden="true" />
    <span class="deck-footer__section">{{ section }}</span>
    <span v-if="meta" class="deck-footer__meta">{{ meta }}</span>
  </footer>
</template>

<style scoped>
.deck-footer {
  position: absolute;
  z-index: 30;
  left: 56px;
  right: 56px;
  bottom: 19px;
  height: 25px;
  display: flex;
  align-items: center;
  gap: 11px;
  font-family: var(--font-mono);
  font-size: 9.5px;
  letter-spacing: 0.11em;
  color: #7f9487;
  animation: footerIn 0.8s ease 1.2s both;
}

.deck-footer__number {
  color: var(--lime);
  font-size: 10.5px;
  font-weight: 600;
}

.deck-footer__rule {
  width: 42px;
  height: 1px;
  background: linear-gradient(90deg, rgba(203, 255, 61, 0.8), rgba(203, 255, 61, 0.08));
}

.deck-footer__section {
  text-transform: uppercase;
}

.deck-footer__meta {
  margin-left: auto;
  color: #6f8578;
}

@keyframes footerIn {
  from { opacity: 0; transform: translateY(7px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
