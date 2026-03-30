<template>
  <nav class="px-6 py-4 rounded-sm">
    <v-toolbar title="" class="rounded-lg shadow-custom" style="background-color: rgb(var(--v-theme-surface))">
      <v-app-bar-nav-icon @click="drawer = !drawer">
        <v-btn density="compact" icon="mdi-menu" class="ms-2"></v-btn>
      </v-app-bar-nav-icon>
      <v-toolbar-title>
        <BreadcrumbsView />
      </v-toolbar-title>
      <v-list class="bg-transparent text-body-2">
        <v-list-item
          class="text-right"
          v-for="n in 1"
          :key="n"
          :append-avatar="'./../assets/avatar-1.png'"
        >
          <v-list-item-title> John Doe </v-list-item-title>
          <v-list-item-subtitle> Admin </v-list-item-subtitle>
          <template v-slot:append>
            <v-avatar color="grey-lighten-1" size="38">
              <v-img src="./../assets/avatar-1.png"></v-img>
            </v-avatar>
          </template>
        </v-list-item>
      </v-list>
    </v-toolbar>

    <v-navigation-drawer
      v-model="drawer"
      expand-on-hover
      width="260"
      class="pb-4"
    >
      <div>
        <v-card class="px-2 py-4 d-flex align-center mx-3 bg-card elevation-0 my-4">
          <v-img src="./../assets/intricare-logo.svg" width="145" height="26">
          </v-img>
          <v-img
            src="./../assets/panel-right-close.svg"
            width="18"
            height="18"
          ></v-img>
        </v-card>
        <div class="mx-auto pa-2" max-width="300">
          <v-list
            nav
            density="compact"
            active-class="nav-active"
            list-item-action-spacer-width
          >
            <v-list-item v-for="(item, i) in Navitems" :key="i" :value="item">
              <template v-slot:prepend>
                <v-icon :icon="item.icon"></v-icon>
              </template>

              <v-list-item-title
                ><span>{{ item.text }}</span></v-list-item-title
              >
            </v-list-item>
          </v-list>
        </div>
      </div>
      <div>
        <v-card class="mx-4 px-2 py-3 elevation-0 bg-card">
          <v-list density="comfortable">
            <v-list-item v-for="n in 1" :key="n" subtitle="Admin">
              <template v-slot:append>
                <v-avatar
                  size="21"
                  class="rounded-0 pa-1 rounded-sm"
                  color="#E1E7F1"
                >
                  <v-img src="./../assets/logout-square.svg"></v-img>
                </v-avatar>
              </template>
              <template v-slot:prepend>
                <v-avatar color="grey-lighten-1" size="46">
                  <v-img src="./../assets/avatar-1.png"></v-img>
                </v-avatar>
              </template>
              <v-list-item-title>John Doe</v-list-item-title>
            </v-list-item>
          </v-list>
          <div class="px-2">
            <p class="v-list-item-subtitle">Email</p>
            <p class="v-list-item-title pb-2">johndoe@gmail.com</p>
          </div>
        </v-card>

        <v-card class="mx-4 my-2 elevation-0 rounded-xl body-text-2 bg-card">
          <v-btn-toggle class="py-2 px-2 d-flex gap-2">
            <v-btn
              prepend-icon="mdi-white-balance-sunny"
              @click="setTheme('light')"
              rounded="xl"
              class="text-capitalize flex-fill"
            >
              Light
            </v-btn>
            <v-btn
              prepend-icon="mdi-weather-night"
              @click="setTheme('dark')"
              rounded="xl"
              class="text-capitalize flex-fill"
            >
              Dark
            </v-btn>
          </v-btn-toggle>
        </v-card>
      </div>
    </v-navigation-drawer>
  </nav>
</template>

<script>
import { defineComponent } from "vue";
import { useTheme } from "vuetify";
import BreadcrumbsView from "./BreadcrumbsView.vue";
// import { useTheme } from "vuetify";

export default defineComponent({
  name: "NavbarView",

  data() {
    const Navitems = [
      { text: "Campaign", icon: "mdi-clock" },
      { text: "Lorem ipsum", icon: "mdi-account" },
      { text: "Lorem ipsum", icon: "mdi-flag" },
    ];
    return {
      drawer: true,
      Navitems,
    };
  },

  setup() {
    const theme = useTheme();

    const toggleTheme = () => {
      theme.global.name.value = theme.global.current.value.dark
        ? "light"
        : "dark";
    };
    const setTheme = (mode) => {
      theme.global.name.value = mode;
    };
    return { toggleTheme, setTheme };
  },

  components: {
    BreadcrumbsView,
  },
});
</script>

<style scoped>
.nav-active {
  background: linear-gradient(239.27deg, #8ba6ff -27.06%, #3762ee 83.4%);
  color: #ffffff;
}
:deep(.v-list-item__spacer) {
  width: 10px !important;
}
.shadow-custom {
  box-shadow: 0px 4px 24px 0px #0000001f;
}
:deep(.v-list-item-title) {
  font-weight: 400;
  font-size: 14px;
  line-height: 21px;
  letter-spacing: 0px;
}
:deep(.v-list-item-subtitle) {
  font-weight: 400;
  font-size: 12px;
  line-height: 18px;
  letter-spacing: 0px;
  color: #b9b9c3;
}
body {
  color: #6e6b7b;
}
:deep(.v-navigation-drawer__content) {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}
.v-theme--light.bg-card{
  background-color: #F4F5F8;
}
.v-theme--dark.bg-card{
  background-color: #2b2b2b;
}
</style>