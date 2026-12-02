<script setup lang="ts">
import SearchingForm from "@/components/SearchingForm.vue";
import CardComponent from "@/components/CardComponent.vue";
import CityCardComponent from "@/components/CityCardComponent.vue";
import { ref, onMounted, onUnmounted, computed } from "vue";
import { getTrips } from "@/api";
import { useLangStore } from "@/stores/langStore";
import { useTripStore } from "@/stores/tripStore";
const tripStore = useTripStore();
const langStore = useLangStore();
const slider = ref<HTMLElement | null>(null);
const canScrollLeft = ref(false);
const canScrollRight = ref(true);

onMounted(() => {
  tripStore.fetchTrips();
});

const updateScrollButtons = () => {
  if (!slider.value) return;

  const el = slider.value;
  canScrollLeft.value = el.scrollLeft > 0;
  canScrollRight.value = el.scrollLeft + el.clientWidth < el.scrollWidth - 1;
};

const scrollLeft = () => {
  slider.value?.scrollBy({ left: -350, behavior: "smooth" });
};

const scrollRight = () => {
  slider.value?.scrollBy({ left: 350, behavior: "smooth" });
};

onMounted(() => {
  if (!slider.value) return;
  updateScrollButtons();
  slider.value.addEventListener("scroll", updateScrollButtons, {
    passive: true,
  });
});

onUnmounted(() => {
  slider.value?.removeEventListener("scroll", updateScrollButtons);
});
const data = computed(() => [
  {
    destination: `${langStore.с("namangan")} → ${langStore.с("andijon")}`,
    price: 730,
    currency: "UZS",
    img: "images/Andijan.jpg",
    filters: { from: "namangan", to: "andijon" },
  },
  {
    destination: `${langStore.с("namangan")} → ${langStore.с("toshkent")}`,
    price: 730,
    currency: "UZS",
    img: "images/toshkent.jpg",
    filters: { from: "namangan", to: "toshkent" },
  },
  {
    destination: `${langStore.с("andijon")} → ${langStore.с("toshkent")}`,
    price: 730,
    currency: "UZS",
    img: "images/toshkent_2.jpg",
    filters: { from: "andijon", to: "toshkent" },
  },
  {
    destination: `${langStore.с("samarqand")} → ${langStore.с("toshkent")}`,
    price: 730,
    currency: "UZS",
    img: "images/toshkent_3.jpeg",
    filters: { from: "samarqand", to: "toshkent" },
  },
  {
    destination: `${langStore.с("namangan")} → ${langStore.с("andijon")}`,
    price: 730,
    currency: "UZS",
    img: "images/andijon.jpg",
    filters: { from: "namangan", to: "andijon" },
  },
  {
    destination: `${langStore.с("samarqand")} → ${langStore.с("farg'ona")}`,
    price: 941,
    currency: "UZS",
    img: "images/Bukhara.jpeg",
    filters: { from: "samarqand", to: "farg'ona" },
  },
]);

const today = new Date().toISOString().split("T")[0];

// Для телефона: те же направления, но без повторов
const popularRoutes = computed(() => {
  const seen = new Set<string>();
  return data.value
    .filter((item) => {
      const key = `${item.filters.from}-${item.filters.to}`;
      if (seen.has(key)) return false;
      seen.add(key);
      return true;
    })
    .map((item) => ({
      key: `${item.filters.from}-${item.filters.to}`,
      from: langStore.с(item.filters.from),
      to: langStore.с(item.filters.to),
      img: `/${item.img}`,
      filters: item.filters,
    }));
});
</script>

<template>
  <div class="homePage">
    <section class="hero">
      <div class="description">
        <div class="hero__head">
          <h1 class="mainContent">
            <span class="mainContent__lead">{{ langStore.t("for_those") }}</span>
            <span class="duckWrap">
              <img
                class="duckImage"
                src="/images/duckDrive.png"
                alt="Duck drive a taxi"
              />
            </span>
            <span class="mainContent__accent">{{ langStore.t("same_way") }}</span>
          </h1>
          <p class="hero__subtitle">{{ langStore.t("hero_subtitle") }}</p>
        </div>
      </div>
      <SearchingForm card />
    </section>
    <section class="container">
      <div
        :class="tripStore.trips.length > 0 ? 'hitchhikers' : 'hitchhikers non'"
      >
        <CardComponent v-for="value in tripStore.trips" :trip="value" />
      </div>
    </section>

    <section class="home__slider">
      <div class="home__button">
        <v-btn
          v-if="canScrollLeft"
          @click="scrollLeft"
          :icon="'mdi-chevron-left'"
        ></v-btn>
      </div>
      <div ref="slider" class="slider__container">
        <CityCardComponent
          v-for="(item, index) in data"
          :key="index"
          :destination="item.destination"
          :price="item.price"
          :currency="item.currency"
          :img="item.img"
          :filters="item.filters"
        />
      </div>
      <div class="home__button">
        <v-btn
          v-if="canScrollRight"
          @click="scrollRight"
          :icon="'mdi-chevron-right'"
        ></v-btn>
      </div>
    </section>

    <!-- Популярные направления: только телефон (на десктопе — слайдер выше) -->
    <section class="popular">
      <div class="popular__head">
        <h2 class="popular__title">{{ langStore.t("popular_routes") }}</h2>
        <RouterLink class="popular__all" :to="`/search?departureAt=${today}`">
          {{ langStore.t("see_all") }}
          <v-icon size="18">mdi-arrow-right</v-icon>
        </RouterLink>
      </div>
      <div class="popular__list">
        <RouterLink
          v-for="item in popularRoutes"
          :key="item.key"
          class="route-card"
          :to="{ path: '/search', query: { ...item.filters } }"
        >
          <img class="route-card__img" :src="item.img" alt="" loading="lazy" />
          <span class="route-card__body">
            <span class="route-card__text">
              <span class="route-card__from">{{ item.from }}</span>
              <span class="route-card__to">→ {{ item.to }}</span>
            </span>
            <v-icon size="20" class="route-card__arrow">mdi-arrow-right</v-icon>
          </span>
        </RouterLink>
      </div>
    </section>
  </div>
</template>
<style lang="scss" scoped>
@use "../styles/mixins" as *;
@use "../styles/variables" as var;
.home__slider {
  position: relative;
  width: 100%;
  margin: 0 auto;
  display: flex;
  align-items: center;
  gap: 15px;
  @media (max-width: 920px) {
    display: none;
  }
}
.home__button {
  min-width: 48px;
}
.slider__container {
  display: flex;
  padding-top: 3rem;
  gap: 20px;
  overflow-x: auto;
  scroll-behavior: smooth;
  scrollbar-width: none;
  flex: 1;
  padding-bottom: 1rem;
}
.slider__container::-webkit-scrollbar {
  display: none;
}

.slider__arrow {
  position: absolute;
  top: 40%;
  transform: translateY(-50%);
  background: white;
  border: none;
  font-size: 2rem;
  padding: 5px 10px;
  border-radius: 50%;
  height: 50px;
  width: 50px;
  cursor: pointer;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.2);
  z-index: 10;
}
.slider__arrow.left {
  left: -40px;
}
.slider__arrow.right {
  right: -40px;
}

.container {
  background-color: white;
  border-top-right-radius: 45px;
  border-top-left-radius: 45px;
  margin-top: -3rem;
  .hitchhikers {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-template-rows: auto;
    width: 90%;
    margin: 0 auto;
    padding-top: 1rem;
    padding-bottom: 1rem;
    gap: 20px;
    margin-bottom: 50px;
    position: relative;
    z-index: 2;
    @media (max-width: 920px) {
      width: 90%;
      padding-top: 25px;
      grid-template-columns: repeat(2, 1fr);
      top: 0;
    }
    @media (max-width: 768px) {
      width: 98%;
      grid-template-columns: 1fr;
    }
  }
  .non {
    padding-top: 0;
    padding-bottom: 0;
  }
}
.homePage {
  .hero {
    @include flex(column, center, center, clamp(2rem, 5vw, 5rem));
    padding: clamp(
        5rem,
        calc(20px + (36 - 20) * ((100vw - 360px) / (1440 - 360))),
        4rem
      )
      1rem;
    background: var.$main-bg;

    .description {
      max-width: 1200px;
      width: 100%;
      position: relative;
      --sub-fs: clamp(16px, calc(0.641dvw + 13.69px), 26px);
      /* Высота утки (то же, что clampProp(height, 80px, 200px)) */
      --duck-h: clamp(80px, calc(7.692dvw + 52.31px), 200px);

      /* Дорога привязана к колёсам утки, а не к низу блока:
         верх пунктирной дуги (67.5% высоты картинки) встаёт
         на уровень колёс (~90% высоты утки) на любой ширине */
      &::before {
        content: "";
        position: absolute;
        left: 0;
        right: 0;
        top: calc(var(--duck-h) * 0.9);
        aspect-ratio: 6 / 1;
        transform: translateY(-67.5%);
        background: url("/images/traceLine.svg?inline") center / 100% 100%
          no-repeat;
        pointer-events: none;
      }

      .hero__head {
        display: grid;
        grid-template-columns: 1fr auto 1fr;
        grid-template-areas:
          "lead duck accent"
          "sub sub sub";
        align-items: center;
        column-gap: clamp(8px, 1.5vw, 24px);
        position: relative;
        z-index: 1;
      }

      .mainContent {
        /* Сам заголовок не рисует коробку — его части встают в сетку */
        display: contents;
        @include heading700(48px);
        @include clampProp(font-size, 16px, 48px);
        color: white;
      }

      .mainContent__lead {
        grid-area: lead;
        justify-self: end;
        letter-spacing: -0.01em;
        text-shadow: 0 3px 16px rgba(0, 20, 80, 0.4);
      }

      .duckWrap {
        grid-area: duck;
        display: flex;
      }

      /* «кому по пути» — жёлтая наклейка, слегка наклонённая */
      .mainContent__accent {
        grid-area: accent;
        justify-self: start;
        position: relative;
        display: inline-block;
        padding: 0.08em 0.36em 0.14em;
        border-radius: 0.3em;
        background: linear-gradient(100deg, #ffe55c 0%, #ffc61a 55%, #ffa400 100%);
        color: #0a2a6e;
        transform: rotate(-2.5deg);
        box-shadow:
          0 0.1em 0 #e07800,
          0 0.35em 0.8em rgba(255, 140, 0, 0.4),
          inset 0 1px 0 rgba(255, 255, 255, 0.6);

        /* Блик на наклейке */
        &::before {
          content: "";
          position: absolute;
          top: 0.12em;
          left: 0.22em;
          width: 0.5em;
          height: 0.16em;
          border-radius: 999px;
          background: rgba(255, 255, 255, 0.7);
          transform: rotate(-8deg);
        }
      }

      .duckImage {
        @include clampProp(width, 120px, 260px);
        height: var(--duck-h);
      }

      .hero__subtitle {
        grid-area: sub;
        justify-self: center;
        /* Ниже дороги */
        margin: 2.8em 0 1.1em;
        font-size: var(--sub-fs);
        font-weight: 600;
        line-height: 1.3;
        color: rgba(255, 255, 255, 0.94);
        text-shadow: 0 2px 10px rgba(0, 20, 80, 0.35);
        text-align: center;
      }
    }
  }
}

/* ---------- Телефон: текст слева, утка справа ---------- */
@media (max-width: 768px) {
  .homePage {
    .hero {
      gap: 22px;
      padding: 30px 14px 12px;

      .description {
        /* Дорога на всю ширину экрана, текст остаётся выше неё */
        background-image: url("/images/traceLine.svg?inline");
        background-repeat: no-repeat;
        width: calc(100% + 28px);
        margin: 0 -14px;
        padding: 0 14px 34px;
        background-size: 100% 70px;
        background-position: center bottom;

        /* На телефоне дорога — обычный фон блока, а не привязка к утке */
        &::before {
          display: none;
        }

        .hero__head {
          grid-template-columns: minmax(0, 1fr) auto;
          grid-template-areas:
            "lead lead"
            "accent accent"
            "sub duck";
          align-items: start;
          column-gap: 6px;
          padding-left: 6px;
        }

        .mainContent {
          font-size: clamp(26px, 8.2vw, 34px);
          line-height: 1.08;
        }

        .mainContent__lead {
          justify-self: start;
        }

        .mainContent__accent {
          justify-self: start;
          margin-top: 8px;
          margin-left: 2px;
        }

        /* Утка заезжает вверх, на свободное место справа от заголовка */
        .duckWrap {
          align-self: end;
          margin-top: -44px;
          /* Колёса встают на пунктир */
          margin-bottom: -26px;
        }

        .duckImage {
          width: clamp(128px, 40vw, 170px);
          height: auto;
        }

        .hero__subtitle {
          justify-self: start;
          max-width: 210px;
          margin: 16px 0 0;
          font-size: 17px;
          line-height: 1.3;
          text-align: left;
        }
      }
    }
  }
}

/* ---------- Популярные направления (телефон) ---------- */
.popular {
  display: none;

  @media (max-width: 920px) {
    display: block;
    padding: 4px 0 8px;
    background: #fff;
  }
}

.popular__head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 0 16px;
  margin-bottom: 12px;
}

.popular__title {
  margin: 0;
  font-size: 18px;
  font-weight: 700;
  color: #0f1d33;
}

.popular__all {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  flex: none;
  font-size: 15px;
  font-weight: 600;
  color: #1a73e8;
  text-decoration: none;
}

.popular__list {
  display: flex;
  gap: 10px;
  padding: 2px 16px 14px;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  scroll-padding: 0 16px;
  scrollbar-width: none;

  &::-webkit-scrollbar {
    display: none;
  }
}

.route-card {
  flex: none;
  width: 152px;
  scroll-snap-align: start;
  border-radius: 18px;
  overflow: hidden;
  background: #eef4fb;
  color: #0f1d33;
  text-decoration: none;
  box-shadow: 0 6px 16px rgba(20, 60, 120, 0.1);
  transition: transform 0.15s ease;

  &:active {
    transform: scale(0.97);
  }
}

.route-card__img {
  display: block;
  width: 100%;
  height: 84px;
  object-fit: cover;
}

.route-card__body {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 6px;
  padding: 8px 10px 10px 12px;
}

.route-card__text {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.route-card__from,
.route-card__to {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.route-card__from {
  font-size: 14px;
  font-weight: 700;
}

.route-card__to {
  font-size: 12px;
  color: #4a5b72;
}

.route-card__arrow {
  flex: none;
  color: #1a73e8;
}

@keyframes moveLine {
  from {
    background-position: 0 100%;
  }
  to {
    background-position: -1200px 100%;
  }
}
</style>
