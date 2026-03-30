<template>
  <v-app class="bg-body">
    <v-main>
      <navbar-view />
      <router-view />
    </v-main>
  </v-app>
</template>

<script>
import NavbarView from "./components/NavbarView.vue";

export default {
  name: "App",
  components: { NavbarView },

  data: () => ({
    //
  }),
};
</script>
<style scoped>
.v-theme--light.bg-body {
  background-color: #f8f8f8;
}
.v-theme--dark.bg-body {
  background-color: #2b2b2b;
}

</style>