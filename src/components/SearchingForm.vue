<script setup lang="ts">
import { ref, computed, watch, onMounted, onBeforeUnmount } from "vue";
import { useRoute, useRouter } from "vue-router";
import { useLangStore } from "@/stores/langStore";
import cities from "../utils/dictionary.json";
import { PASSENGER_FORMS, pluralize } from "@/utils/tripFormat";
const route = useRoute();

const router = useRouter();
const langStore = useLangStore();
// card — на телефоне форма собрана в одну белую карточку (главная страница)
const props = defineProps<{ card?: boolean }>();
const emit = defineEmits<{
  (
    e: "search",
    filters: {
      from?: string;
      to?: string;
      departureAt?: string;
      seats?: number;
    },
  ): void;
}>();

const cityList = computed(() => {
  return Object.values(
    cities[langStore.currentLang as keyof typeof cities] || {},
  );
});
const from = ref(null);
const to = ref(null);
const dateMenu = ref(false);
const fromMenu = ref(false);
const toMenu = ref(false);
const searchBar = ref<HTMLElement | null>(null);

// Выпадающий список городов: скруглённый и с небольшим отступом от поля
const cityMenuProps = { contentClass: "search-bar__menu", offset: 8 };

// На телефоне клавиатуру можно спрятать, не снимая фокус с поля
// (например, кнопкой «назад» на Android). Vuetify закрывает список только
// при потере фокуса, поэтому ловим момент, когда клавиатура исчезла,
// и сами закрываем список и снимаем фокус.
const KEYBOARD_MIN_HEIGHT = 150;
let viewportWidth = 0;
let fullViewportHeight = 0;
let keyboardOpen = false;

const closeCityMenus = () => {
  fromMenu.value = false;
  toMenu.value = false;
  const active = document.activeElement;
  if (active instanceof HTMLElement && searchBar.value?.contains(active)) {
    active.blur();
  }
};

const onViewportResize = () => {
  const vv = window.visualViewport;
  // При зуме пальцами высота тоже меняется — это не клавиатура
  if (!vv || vv.scale > 1.01) return;

  // Повернули экран — начинаем замер заново
  if (vv.width !== viewportWidth) {
    viewportWidth = vv.width;
    fullViewportHeight = vv.height;
    keyboardOpen = false;
    return;
  }

  fullViewportHeight = Math.max(fullViewportHeight, vv.height);
  const isOpen = fullViewportHeight - vv.height > KEYBOARD_MIN_HEIGHT;
  if (keyboardOpen && !isOpen) closeCityMenus();
  keyboardOpen = isOpen;
};

onMounted(() => {
  const vv = window.visualViewport;
  if (!vv) return;
  viewportWidth = vv.width;
  fullViewportHeight = vv.height;
  vv.addEventListener("resize", onViewportResize);
});

onBeforeUnmount(() => {
  window.visualViewport?.removeEventListener("resize", onViewportResize);
});

const today = new Date();

const date = ref(
  route.query.departureAt
    ? String(route.query.departureAt)
    : `${today.getFullYear()}-${String(today.getMonth() + 1).padStart(
        2,
        "0",
      )}-${String(today.getDate()).padStart(2, "0")}`,
);

const displayDate = ref(date.value.split("-").reverse().join("."));
watch(
  () => route.query.departureAt,
  (newDate) => {
    if (!newDate) return;
    date.value = String(newDate);
    // Обновляем и подпись в поле — иначе после смены дня чипами там старая дата
    displayDate.value = date.value.split("-").reverse().join(".");
  },
);

const passengers = ref(1);
// «1 пассажир», «3 пассажира», «5 пассажиров»
const passengersLabel = computed(
  () =>
    `${passengers.value} ${pluralize(langStore.currentLang, passengers.value, PASSENGER_FORMS)}`,
);
const increase = () => {
  if (passengers.value < 8) {
    passengers.value++;
  }
};
const decrease = () => {
  if (passengers.value > 1) {
    passengers.value--;
  }
};

const loadTrips = async () => {
  if (from.value && to.value) {
    emit("search", {
      from: langStore.cKeyByValue(from.value),
      to: langStore.cKeyByValue(to.value),
      departureAt: date.value,
      seats: passengers.value,
    });
    await router.push({
      path: "/search",
      query: {
        from: langStore.cKeyByValue(from.value),
        to: langStore.cKeyByValue(to.value),
        departureAt: date.value,
        seats: passengers.value.toString(),
      },
    });
  }
};

// Обновляем displayDate при выборе новой даты
const onDateSelected = (val: string | Date) => {
  if (val instanceof Date) {
    const y = val.getFullYear();
    const m = String(val.getMonth() + 1).padStart(2, "0");
    const d = String(val.getDate()).padStart(2, "0");
    date.value = `${y}-${m}-${d}`;
  } else {
    date.value = val;
  }
  const [y, m, d] = date.value.split("-");
  displayDate.value = `${d}.${m}.${y}`;
  dateMenu.value = false;
};
</script>

<template>
  <div
    ref="searchBar"
    class="search-bar"
    :class="{ 'search-bar--card': props.card }"
  >
    <v-autocomplete
      v-model="from"
      v-model:menu="fromMenu"
      :items="cityList"
      :label="langStore.t('from')"
      :menu-props="cityMenuProps"
      density="compact"
      hide-details
      variant="solo"
      class="autocompl autocompl--city"
    >
      <template #prepend-inner>
        <v-icon size="30" class="my-icon">mdi-map-marker</v-icon>
      </template>
    </v-autocomplete>
    <v-autocomplete
      v-model="to"
      v-model:menu="toMenu"
      :items="cityList"
      :label="langStore.t('to')"
      :menu-props="cityMenuProps"
      :prepend-inner-icon="
        props.card ? 'mdi-map-marker' : 'mdi-map-marker-outline'
      "
      density="compact"
      hide-details
      variant="solo"
      class="autocompl autocompl--city"
    />

    <v-menu
      v-model="dateMenu"
      transition="scale-transition"
      :close-on-content-click="false"
      offset-y
    >
      <template #activator="{ props }">
        <v-text-field
          v-bind="props"
          v-model="displayDate"
          prepend-inner-icon="mdi-calendar"
          readonly
          hide-details
          density="compact"
          variant="solo"
          class="autocompl autocompl--date"
        />
      </template>
      <v-date-picker
        :min="new Date()"
        v-model="date"
        @update:model-value="onDateSelected"
      />
    </v-menu>

    <v-text-field
      v-model="passengersLabel"
      prepend-inner-icon="mdi-account"
      readonly
      density="compact"
      hide-details
      variant="solo"
      class="autocompl autocompl--seats"
    >
      <template #append-inner>
        <v-btn icon :disabled="passengers === 1" @click="decrease" small>
          <v-icon>mdi-minus</v-icon>
        </v-btn>
        <v-btn icon :disabled="passengers === 8" @click="increase" small>
          <v-icon>mdi-plus</v-icon>
        </v-btn>
      </template>
    </v-text-field>

    <v-btn class="search_btn" @click="loadTrips">
      <v-icon class="search_btn__icon" size="24">mdi-magnify</v-icon>
      {{ langStore.t("search") }}
    </v-btn>
  </div>
</template>

<style scoped>
.search_btn {
  width: 151px !important;
  border-radius: 24px;
  background: linear-gradient(285.68deg, #ff8000 0%, #ffd900 100%);
  color: black;
  font-weight: 600;
  text-transform: none;
  font-size: 18px;
  height: 80px !important;
}
.autocompl {
  max-height: 80px;
  /* Ширина поля не зависит от того, что в нём написано:
     все делят строку по заданным долям, длинный текст обрезается */
  flex: 1 1 0;
  min-width: 0;
}

/* У даты и пассажиров длина текста известна — даём им постоянную ширину,
   а города делят оставшееся место поровну */
.autocompl--date {
  flex: 0 0 160px;
}

.autocompl--seats {
  flex: 0 0 286px;
}

.search-bar :deep(.v-field__input) {
  min-width: 0;
  flex-wrap: nowrap;
  overflow: hidden;
}

.search-bar :deep(.v-field__input input) {
  min-width: 0;
  text-overflow: ellipsis;
}

.search-bar :deep(.v-autocomplete__selection) {
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.search_btn {
  flex: none;
}
/* Лупа в кнопке видна только в мобильной карточке */
.search_btn__icon {
  display: none;
}
.search-bar {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  width: 80%;
  margin: 0 auto;
}

.search-bar :deep(.v-field) {
  border-radius: 24px !important;
  background-color: white !important;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.08);
  display: flex;
  padding-left: 25px;
  align-items: center;
  height: 80px;
}
.search-bar :deep(.v-icon) {
  color: rgba(0, 128, 255, 1) !important;
  opacity: 1;
}
.search-bar :deep(.my-icon) {
  color: rgb(255, 0, 0) !important;
  opacity: 1;
}

.search-bar :deep(.v-input__control) {
  padding: 0 !important;
}

/* Список городов рендерится в body (телепорт), поэтому стиль глобальный */
:global(.v-menu > .v-overlay__content.search-bar__menu) {
  border-radius: 20px;
}

:global(.v-menu > .v-overlay__content.search-bar__menu > .v-list) {
  padding: 6px 0;
}

.search-bar :deep(.v-field__input) {
  align-items: center !important;
}

.passengers-modal {
  display: flex;
  margin-top: 20px;
  background-color: white;
  justify-content: space-between;
  border: 1px solid black;
  border-radius: 15px;
  padding: 20px;
  width: 370px;
  margin-left: -120px;
}
.passengers-button {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  border: 1px solid blue;
  font-size: 25px;
  color: blue;
  display: flex;
  justify-content: center;
  align-items: center;
  &:disabled {
    border-color: grey;
    color: grey;
  }
}
.search-bar .v-text-field {
  min-width: 0;
}

.swap-icon {
  color: #007bff;
}

@media (max-width: 920px) {
  .search-bar {
    flex-direction: column;
    width: 90%;
  }

  .search-bar .v-text-field,
  .autocompl {
    flex: none;
    width: 100%;
    min-width: 0;
  }

  .search_btn {
    width: 100% !important;
  }
  .passengers-modal {
    margin-left: 0;
  }
}

/* ---------- Мобильная карточка поиска (главная) ---------- */
@media (max-width: 920px) {
  .search-bar--card {
    position: relative;
    z-index: 3;
    width: 100%;
    max-width: 560px;
    gap: 10px;
    padding: 14px;
    border-radius: 28px;
    background: #fff;
    box-shadow:
      0 18px 40px rgba(0, 30, 110, 0.28),
      0 2px 6px rgba(0, 30, 110, 0.12);
  }

  .search-bar--card :deep(.v-field) {
    height: 58px;
    padding-left: 12px;
    border-radius: 18px !important;
    box-shadow: none;
    font-size: 16px;
  }

  /* Города — отдельные поля с рамкой и мягкой тенью */
  .search-bar--card .autocompl--city :deep(.v-field) {
    border: 1px solid #e3ebf5;
    box-shadow: 0 4px 12px rgba(20, 60, 120, 0.07);
  }

  /* Дата и пассажиры — строки списка с разделителем */
  .search-bar--card .autocompl--date :deep(.v-field),
  .search-bar--card .autocompl--seats :deep(.v-field) {
    border-radius: 0 !important;
    background: transparent !important;
    border-bottom: 1px solid #e8eef5;
  }

  .search-bar--card .autocompl--date :deep(input),
  .search-bar--card .autocompl--seats :deep(input) {
    font-weight: 600;
    color: #0f1d33;
  }

  .search-bar--card :deep(.v-field__prepend-inner .v-icon) {
    font-size: 26px;
  }

  /* Кнопки «− / +» — светло-голубые кружки */
  .search-bar--card .autocompl--seats :deep(.v-field__append-inner) {
    gap: 8px;
    padding-right: 4px;
  }

  .search-bar--card .autocompl--seats :deep(.v-field__append-inner .v-btn) {
    width: 38px;
    height: 38px;
    background: #e8f1fd;
    box-shadow: none;
  }

  .search-bar--card .autocompl--seats :deep(.v-field__append-inner .v-btn--disabled) {
    background: #f1f4f8;
    opacity: 1;
  }

  .search-bar--card .search_btn {
    height: 56px !important;
    margin-top: 4px;
    border-radius: 999px;
    background: linear-gradient(90deg, #ffc400 0%, #ff9800 55%, #ff7a00 100%);
    color: #fff;
    font-size: 18px;
    font-weight: 700;
    letter-spacing: 0.01em;
    box-shadow: 0 10px 22px rgba(255, 128, 0, 0.35);
  }

  .search-bar--card .search_btn__icon {
    display: inline-flex;
    margin-right: 8px;
    color: #fff !important;
  }
}
</style>
