<script setup lang="ts">
import PaymentDuck from "./PaymentDuck.vue";

// Общий макет окна результата оплаты: сцена с уточкой в машинке,
// заголовок и «билетик» с деталями платежа.
defineProps<{
  variant: "ok" | "fail";
  badge: string;
  title: string;
  text: string;
  rows: { label: string; value: string; accent?: boolean }[];
}>();
</script>

<template>
  <div class="result" :class="`result--${variant}`">
    <!-- Сцена -->
    <div class="result__stage">
      <template v-if="variant === 'ok'">
        <span
          v-for="n in 14"
          :key="n"
          class="result__confetti"
          :style="{ '--n': n }"
          aria-hidden="true"
        ></span>
      </template>

      <div class="result__duck">
        <PaymentDuck :mood="variant === 'ok' ? 'happy' : 'sad'" />
      </div>
    </div>

    <!-- Текст -->
    <div class="result__body">
      <span class="result__badge">
        <v-icon size="16">{{
          variant === "ok" ? "mdi-check-decagram" : "mdi-alert-circle-outline"
        }}</v-icon>
        {{ badge }}
      </span>
      <h2 class="result__title">{{ title }}</h2>
      <p class="result__text">{{ text }}</p>

      <!-- Билетик -->
      <div class="ticket">
        <div v-for="row in rows" :key="row.label" class="ticket__row">
          <span class="ticket__label">{{ row.label }}</span>
          <b
            class="ticket__value"
            :class="{ 'ticket__value--accent': row.accent }"
            >{{ row.value }}</b
          >
        </div>
      </div>

      <div class="result__actions">
        <slot name="actions" />
      </div>
    </div>
  </div>
</template>

<style scoped lang="scss">
/* Модалка оплаты даёт padding 20px — сцену растягиваем до краёв */
.result {
  margin: -20px;
  overflow: hidden;
  border-radius: 20px;
  text-align: center;
}

/* ---------- Сцена ---------- */
.result__stage {
  position: relative;
  height: 236px;
  overflow: hidden;
  background: linear-gradient(180deg, #2b9bff 0%, #0080ff 40%, #0a3fae 100%);
}

.result--fail .result__stage {
  background: linear-gradient(180deg, #8fa3c2 0%, #5f7397 45%, #34446a 100%);
}

.result__duck {
  position: absolute;
  left: 50%;
  /* Колёса с тенью не должны заезжать под белую часть карточки */
  bottom: 30px;
  z-index: 2;
  width: 290px;
  height: 192px;
  transform: translateX(-50%);
}

/* Конфетти */
.result__confetti {
  position: absolute;
  top: -12px;
  left: calc(var(--n) * 7% - 3%);
  width: 8px;
  height: 12px;
  border-radius: 2px;
  background: #ffd21f;
  opacity: 0;
  animation: confetti 2.8s linear infinite;
  animation-delay: calc(var(--n) * -0.21s);

  &:nth-child(3n) {
    background: #ff8a1f;
    width: 6px;
    height: 6px;
    border-radius: 50%;
  }

  &:nth-child(3n + 1) {
    background: #ffffff;
  }

  &:nth-child(4n) {
    background: #7ee0ff;
  }
}

@keyframes confetti {
  0% {
    transform: translateY(0) rotate(0deg);
    opacity: 0;
  }
  10% {
    opacity: 1;
  }
  100% {
    transform: translateY(230px) rotate(540deg);
    opacity: 0;
  }
}

/* ---------- Текст ---------- */
.result__body {
  position: relative;
  margin-top: -18px;
  padding: 22px 22px 22px;
  border-radius: 22px 22px 0 0;
  background: #fff;
}

.result__badge {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 5px 12px;
  border-radius: 999px;
  font-size: 13px;
  font-weight: 700;
  background: #e6f8ef;
  color: #0c9a5c;
}

.result--fail .result__badge {
  background: #fdecec;
  color: #d63031;
}

.result__title {
  margin: 12px 0 6px;
  font-size: 25px;
  font-weight: 800;
  line-height: 1.15;
  color: #0f1d33;
}

.result__text {
  margin: 0;
  font-size: 15px;
  line-height: 1.45;
  color: #4a5b72;
}

/* ---------- Билетик с перфорацией ---------- */
.ticket {
  position: relative;
  margin: 18px 0;
  padding: 6px 16px;
  border-radius: 16px;
  background: #f3f7fc;
  border: 1.5px dashed #cddbec;
  text-align: left;

  /* Вырезы по бокам, как у билета */
  &::before,
  &::after {
    content: "";
    position: absolute;
    top: 50%;
    width: 16px;
    height: 16px;
    margin-top: -8px;
    border-radius: 50%;
    background: #fff;
    border: 1.5px dashed #cddbec;
  }

  &::before {
    left: -9px;
    clip-path: inset(0 0 0 50%);
  }

  &::after {
    right: -9px;
    clip-path: inset(0 50% 0 0);
  }
}

.ticket__row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 10px 0;
  font-size: 14px;

  &:not(:last-child) {
    border-bottom: 1px solid #e3ebf5;
  }
}

.ticket__label {
  color: #5a6b82;
}

.ticket__value {
  color: #0f1d33;
  font-weight: 700;

  &--accent {
    color: #0c9a5c;
  }
}

.result--fail .ticket__value--accent {
  color: #d63031;
}

/* ---------- Кнопки ---------- */
.result__actions {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.result__actions :slotted(.result-btn) {
  width: 100%;
  height: 52px;
  border: none;
  border-radius: 999px;
  font: inherit;
  font-size: 16px;
  font-weight: 700;
  cursor: pointer;
  transition:
    transform 0.15s ease,
    box-shadow 0.15s ease;
}

.result__actions :slotted(.result-btn:active) {
  transform: scale(0.98);
}

.result__actions :slotted(.result-btn:focus-visible) {
  outline: 2px solid #1a73e8;
  outline-offset: 2px;
}

.result__actions :slotted(.result-btn--primary) {
  background: linear-gradient(90deg, #ffc400 0%, #ff9800 55%, #ff7a00 100%);
  color: #fff;
  box-shadow: 0 10px 22px rgba(255, 128, 0, 0.3);
}

.result__actions :slotted(.result-btn--ghost) {
  background: #eef3f9;
  color: #22344f;
}

@media (prefers-reduced-motion: reduce) {
  .result__confetti {
    animation: none;
  }
}
</style>
