<template>
  <v-breadcrumbs :items="items" class="text-body-2" color="#6E6B7B">
    <template v-slot:divider>
      <v-img src="./../assets/right-arrow.svg" width="14"> </v-img>
    </template>
    <template v-slot:prepend>
      <v-img src="./../assets/home-icon.svg" width="14"> </v-img>
    </template>
  </v-breadcrumbs>
</template>

<script>
import { defineComponent } from "vue";

export default defineComponent({
  setup() {
    const items = [
      {
        title: "",
        disabled: false,
        href: "/",
      },
      {
        title: "Campaign",
        disabled: false,
        href: "/",
      },
    ];
    return { items };
  },
});
</script>
