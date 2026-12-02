<script setup lang="ts">
import HeaderComponent from "./components/HeaderComponent.vue";
import FooterComponent from "./components/FooterComponent.vue";
import Chat from "./components/Chat.vue";
import { RouterView, useRoute } from "vue-router";
import { watch } from "vue";
import "./utils/main.scss";
import MobileBottomMenu from "./components/MobileBottomMenu.vue";
const route = useRoute();
import { useSnackbarStore } from "@/stores/snackbarStore";
const snackbar = useSnackbarStore();
// Цвет панелей браузера: на логине — как светлый верх картинки
const themeMeta = document.querySelector<HTMLMetaElement>(
  'meta[name="theme-color"]',
);
const defaultTheme = themeMeta?.content;
const setBodyClass = () => {
  const isLogin = route.path === "/login";
  document.body.classList.toggle("login-page", isLogin);
  document.body.classList.toggle("default-page", !isLogin);
  if (themeMeta && defaultTheme)
    themeMeta.content = isLogin ? "#c1e8ff" : defaultTheme;
};
// при инициализации
setBodyClass();

// следим за изменением маршрута
watch(route, setBodyClass);
</script>

<template>
  <v-app>
    <HeaderComponent v-if="route.path !== '/login'" />
    <v-main
      class="app-main"
      :class="{ 'app-main--with-menu': route.path !== '/login' }"
      style="background-color: rgb(238, 238, 238)"
    >
      <RouterView />
    </v-main>
    <v-snackbar v-model="snackbar.show" :timeout="3000" :color="snackbar.color">
      {{ snackbar.message }}
    </v-snackbar>

    <FooterComponent v-if="route.path !== '/login'" />
  </v-app>

  <MobileBottomMenu v-if="route.path !== '/login'" />
  <!-- Светлая полоса у верхнего края: по ней Safari красит панель сверху (см. main.scss) -->
  <div v-if="route.path === '/login'" class="login-top-edge" aria-hidden="true"></div>
</template>

<style scoped>
/* На телефоне снизу висит плавающее меню — контент не должен прятаться под ним.
   Только там, где меню показывается (на логине его нет) */
@media (max-width: 768px) {
  .app-main--with-menu {
    /* высота меню (70) + его отступ снизу + немного воздуха */
    padding-bottom: calc(
      86px + max(8px, calc(env(safe-area-inset-bottom) - 14px))
    ) !important;
  }
  /* У главной низ белый, без серой полосы под меню */
  .app-main:has(.homePage) {
    background-color: #fff !important;
  }
}
</style>
