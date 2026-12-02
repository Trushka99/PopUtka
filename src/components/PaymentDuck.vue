<script setup lang="ts">
// Сцена для экранов результата оплаты: уточка в машинке с главной страницы.
// happy — машинка въезжает и едет дальше; sad — машинка заглохла, из-под капота пар.
defineProps<{ mood: "happy" | "sad" }>();
</script>

<template>
  <div class="car" :class="`car--${mood}`" aria-hidden="true">
    <!-- Линии скорости позади машинки -->
    <template v-if="mood === 'happy'">
      <span class="car__speed car__speed--1"></span>
      <span class="car__speed car__speed--2"></span>
      <span class="car__speed car__speed--3"></span>
    </template>

    <!-- Пар из-под капота -->
    <template v-else>
      <span class="car__steam car__steam--1"></span>
      <span class="car__steam car__steam--2"></span>
      <span class="car__steam car__steam--3"></span>
    </template>

    <!-- Облака из той же картинки — стоят на месте, едет только машинка -->
    <img
      class="car__cloud car__cloud--left"
      src="/images/duckDrive.png"
      alt=""
      draggable="false"
    />
    <img
      class="car__cloud car__cloud--right"
      src="/images/duckDrive.png"
      alt=""
      draggable="false"
    />

    <span class="car__shadow"></span>
    <img class="car__img" src="/images/duckDrive.png" alt="" draggable="false" />
  </div>
</template>

<style scoped>
.car {
  position: relative;
  width: 100%;
  height: 100%;
}

.car__img {
  position: relative;
  z-index: 1;
  display: block;
  width: 100%;
  height: 100%;
  object-fit: contain;
  user-select: none;
}

/* Сама машинка без облаков: вырезаем углы, где на картинке облака */
.car__img {
  clip-path: polygon(
    26% 0,
    70% 0,
    70% 40%,
    100% 40%,
    100% 100%,
    0 100%,
    0 57%,
    26% 57%
  );
}

/* Облака — та же картинка, обрезанная до одного облака */
.car__cloud {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: contain;
  user-select: none;
  pointer-events: none;
}

.car__cloud--left {
  clip-path: inset(42% 74% 42% 11%);
}

.car__cloud--right {
  clip-path: inset(22% 14% 61% 70%);
}

/* Тень под колёсами */
.car__shadow {
  position: absolute;
  left: 22%;
  right: 20%;
  bottom: 5%;
  height: 7%;
  border-radius: 50%;
  background: radial-gradient(closest-side, rgba(0, 20, 60, 0.35), transparent);
}

/* ---------- Успех: въезжает и едет ---------- */
.car--happy .car__img {
  animation:
    car-drive-in 0.9s cubic-bezier(0.22, 1, 0.36, 1) both,
    car-ride 1.2s ease-in-out 0.9s infinite;
}

.car--happy .car__shadow {
  animation:
    car-drive-in 0.9s cubic-bezier(0.22, 1, 0.36, 1) both,
    car-shadow 1.2s ease-in-out 0.9s infinite;
}

.car__speed {
  position: absolute;
  left: 2%;
  height: 4px;
  border-radius: 999px;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.85));
  opacity: 0;
  animation: car-speed 1.1s linear 0.9s infinite;
}

.car__speed--1 {
  top: 52%;
  width: 22%;
}

.car__speed--2 {
  top: 64%;
  width: 30%;
  animation-delay: 1.25s;
}

.car__speed--3 {
  top: 76%;
  width: 18%;
  animation-delay: 1.55s;
}

@keyframes car-drive-in {
  from {
    transform: translateX(-120%);
  }
  to {
    transform: translateX(0);
  }
}

/* Мягко покачивается на ходу */
@keyframes car-ride {
  0%,
  100% {
    transform: translateY(0) rotate(0deg);
  }
  50% {
    transform: translateY(-3px) rotate(-0.6deg);
  }
}

@keyframes car-shadow {
  0%,
  100% {
    transform: scaleX(1);
    opacity: 1;
  }
  50% {
    transform: scaleX(0.94);
    opacity: 0.8;
  }
}

@keyframes car-speed {
  from {
    transform: translateX(40%);
    opacity: 0;
  }
  25% {
    opacity: 1;
  }
  to {
    transform: translateX(-60%);
    opacity: 0;
  }
}

/* ---------- Неудача: заглохла ---------- */
.car--sad .car__img {
  filter: saturate(0.75) brightness(0.95);
  transform-origin: 60% 90%;
  animation: car-stall 3s ease-in-out infinite;
}

/* Пар поднимается из-под капота (капот — справа) */
.car__steam {
  position: absolute;
  z-index: 2;
  left: 74%;
  top: 58%;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: radial-gradient(
    circle at 40% 40%,
    rgba(255, 255, 255, 0.95),
    rgba(230, 238, 248, 0.6) 60%,
    transparent 72%
  );
  opacity: 0;
  animation: car-steam 2.4s ease-out infinite;
}

.car__steam--2 {
  left: 78%;
  animation-delay: 0.8s;
}

.car__steam--3 {
  left: 71%;
  animation-delay: 1.6s;
}

/* Двигатель пытается завестись и глохнет */
@keyframes car-stall {
  0%,
  70%,
  100% {
    transform: none;
  }
  73% {
    transform: translateX(-2px) rotate(-0.8deg);
  }
  76% {
    transform: translateX(2px) rotate(0.6deg);
  }
  79% {
    transform: translateX(-1px) rotate(-0.4deg);
  }
  82% {
    transform: none;
  }
}

@keyframes car-steam {
  0% {
    transform: translate(0, 0) scale(0.4);
    opacity: 0;
  }
  15% {
    opacity: 0.95;
  }
  100% {
    transform: translate(10px, -48px) scale(2);
    opacity: 0;
  }
}

@media (prefers-reduced-motion: reduce) {
  .car *,
  .car {
    animation: none !important;
  }

  .car__speed,
  .car__steam {
    display: none;
  }
}
</style>
