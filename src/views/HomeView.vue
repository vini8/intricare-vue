<template>
  <div
    class="home mx-6 rounded-lg mt-2"
    style="background-color: rgb(var(--v-theme-surface))"
  >
    <div class="pa-4">
      <v-form>
        <v-row no-gutters>
          <v-col cols="3">
            <v-sheet class="pa-2">
              <v-select
                :items="items"
                label="All"
                density="compact"
                required
              ></v-select>
            </v-sheet>
          </v-col>
          <v-col cols="4">
            <v-sheet class="pa-2">
              <v-text-field
                :loading="loading"
                append-inner-icon="mdi-magnify"
                density="compact"
                label="Search"
                variant="solo"
                hide-details
                single-line
                @click:append-inner="onClick"
              ></v-text-field>
            </v-sheet>
          </v-col>
        </v-row>
        <div class="text-center py-5">
          <v-img src="./../assets/no-data.svg" width="354" class="ma-auto py-8">
          </v-img>
          <v-dialog max-width="500">
            <template v-slot:activator="{ props: activatorProps }">
              <v-btn
                v-bind="activatorProps"
                variant="tonal"
                class="primary-btn text-capitalize"
              >
                New Campaign
              </v-btn>
            </template>
            <template v-slot:default="{ isActive }">
              <v-card title="Dialog">
                <v-card-text>
                  Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed
                  do eiusmod tempor incididunt ut labore et dolore magna aliqua.
                </v-card-text>

                <v-card-actions>
                  <v-spacer></v-spacer>

                  <v-btn
                    text="Close Dialog"
                    @click="isActive.value = false"
                  ></v-btn>
                </v-card-actions>
              </v-card>
            </template>
          </v-dialog>
        </div>
      </v-form>
    </div>
  </div>
</template>

<script>
import { defineComponent, ref } from "vue";

// Components

export default defineComponent({
  name: "HomeView",

  components: {
    // HelloWorld,
  },
  setup() {
    const loading = ref(false);

    return {
      loading,
    };
  },
});
</script>

<style scoped>
.primary-btn {
  background: linear-gradient(239.27deg, #8ba6ff -27.06%, #3762ee 83.4%);
  color: #ffffff;
}
</style>