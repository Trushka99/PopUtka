<script setup lang="ts">
import { computed, ref } from "vue";
import { useRoute } from "vue-router";
import { useLangStore } from "@/stores/langStore";
import CreateTrip from "@/pages/CreateTrip.vue";

// Нижнее меню для телефона: плавающая «стеклянная» плашка с подписями.
const langStore = useLangStore();
const route = useRoute();
const tripDialog = ref(false);

const today = () => new Date().toISOString().split("T")[0];

type Item = {
  key: string;
  icon: string;
  label: string;
  to?: string;
};

const items = computed<Item[]>(() => [
  { key: "search", icon: "mdi-magnify", label: langStore.t("search"), to: "/" },
  {
    key: "rides",
    icon: "mdi-car-outline",
    label: langStore.t("rides"),
    to: `/search?departureAt=${today()}`,
  },
  { key: "create", icon: "mdi-plus-circle-outline", label: langStore.t("create") },
  {
    key: "chats",
    icon: "mdi-forum-outline",
    label: langStore.t("chats_title"),
    to: "/chats",
  },
  {
    key: "profile",
    icon: "mdi-account-circle-outline",
    label: langStore.t("profile"),
    to: "/users/me",
  },
]);

// Какой пункт подсвечен. Открытое окно создания поездки важнее адреса.
const activeKey = computed(() => {
  if (tripDialog.value) return "create";
  const p = route.path;
  if (p === "/") return "search";
  if (p.startsWith("/search")) return "rides";
  if (p.startsWith("/chats")) return "chats";
  if (p === "/users/me") return "profile";
  return null;
});

const activeIndex = computed(() =>
  items.value.findIndex((i) => i.key === activeKey.value),
);
</script>

<template>
  <nav class="bottom-bar" :aria-label="langStore.t('menu')">
    <div class="bottom-bar__inner">
      <!-- Тёмная «линза» под активным пунктом, переезжает между пунктами -->
      <span
        class="bottom-bar__lens"
        :class="{ 'bottom-bar__lens--hidden': activeIndex < 0 }"
        :style="{ '--i': Math.max(activeIndex, 0) }"
        aria-hidden="true"
      ></span>

      <template v-for="item in items" :key="item.key">
        <RouterLink
          v-if="item.to"
          :to="item.to"
          class="bottom-bar__item"
          :class="{ 'bottom-bar__item--active': activeKey === item.key }"
          :aria-current="activeKey === item.key ? 'page' : undefined"
        >
          <v-icon size="26" class="bottom-bar__icon">{{ item.icon }}</v-icon>
          <span class="bottom-bar__label">{{ item.label }}</span>
        </RouterLink>

        <v-dialog v-else v-model="tripDialog" max-width="940">
          <template #activator="{ props: activatorProps }">
            <button
              v-bind="activatorProps"
              type="button"
              class="bottom-bar__item"
              :class="{ 'bottom-bar__item--active': activeKey === item.key }"
            >
              <v-icon size="26" class="bottom-bar__icon">{{ item.icon }}</v-icon>
              <span class="bottom-bar__label">{{ item.label }}</span>
            </button>
          </template>

          <template #default>
            <CreateTrip :closeDialog="() => (tripDialog = false)" />
          </template>
        </v-dialog>
      </template>
    </div>
  </nav>
</template>

<style lang="scss" scoped>
$accent: #ff7a00;

.bottom-bar {
  display: none;

  @media (max-width: 768px) {
    display: block;
    position: fixed;
    left: 10px;
    right: 10px;
    /* Полоска жестов iPhone занимает только низ безопасной зоны (34px),
       поэтому весь отступ не нужен: меню стоит чуть выше полоски (~20px).
       На телефонах без полоски — 8px от края */
    bottom: max(8px, calc(env(safe-area-inset-bottom) - 14px));
    z-index: 2000;
  }
}

.bottom-bar__inner {
  position: relative;
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  height: 70px;
  padding: 5px;
  border-radius: 999px;
  /* Светлое матовое стекло: сквозь него размыто видно страницу */
  background: linear-gradient(
    180deg,
    rgba(255, 255, 255, 0.55) 0%,
    rgba(235, 243, 255, 0.4) 100%
  );
  backdrop-filter: blur(22px) saturate(180%);
  -webkit-backdrop-filter: blur(22px) saturate(180%);
  /* Тонкий край, чтобы стекло читалось и на белом фоне без тени */
  border: 1px solid rgba(150, 175, 210, 0.45);
  /* Без внешней тени — только внутренние блики стекла */
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 0.9),
    inset 0 -1px 0 rgba(160, 190, 230, 0.25);
  /* Размытие фона в мобильных браузерах игнорирует скругление и
     рисуется прямоугольником — обрезаем плашку строго по её форме */
  clip-path: inset(0 round 999px);
  isolation: isolate;
}

/* Более плотная стеклянная «линза» под активным пунктом */
.bottom-bar__lens {
  position: absolute;
  top: 5px;
  bottom: 5px;
  left: 5px;
  width: calc((100% - 10px) / 5);
  border-radius: 999px;
  background: linear-gradient(
    180deg,
    rgba(255, 255, 255, 0.95) 0%,
    rgba(255, 244, 232, 0.85) 100%
  );
  border: 1px solid rgba(255, 255, 255, 0.9);
  box-shadow:
    0 4px 12px rgba(255, 128, 0, 0.18),
    inset 0 1px 0 #fff;
  transform: translateX(calc(var(--i) * 100%));
  transition:
    transform 0.35s cubic-bezier(0.22, 1, 0.36, 1),
    opacity 0.2s ease;

  &--hidden {
    opacity: 0;
  }
}

.bottom-bar__item {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 3px;
  min-width: 0;
  padding: 0 2px;
  border: none;
  border-radius: 999px;
  background: transparent;
  color: #22344f;
  font: inherit;
  text-decoration: none;
  cursor: pointer;
  -webkit-tap-highlight-color: transparent;
  transition: color 0.2s ease;

  &:focus-visible {
    outline: 2px solid $accent;
    outline-offset: -2px;
  }

  &:active .bottom-bar__icon {
    transform: scale(0.9);
  }

  &--active {
    color: $accent;
  }
}

.bottom-bar__icon {
  color: inherit;
  transition: transform 0.15s ease;
}

.bottom-bar__label {
  max-width: 100%;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  font-size: 12px;
  font-weight: 600;
  line-height: 1.1;
  letter-spacing: 0.01em;
}

@media (prefers-reduced-motion: reduce) {
  .bottom-bar__lens {
    transition: none;
  }
}
</style>
