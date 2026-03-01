<template>
  <div>
    <Suspense>
      <AsyncCityView />
      <template #fallback>
        <CityViewSkeleton />
      </template>
    </Suspense>
  </div>
</template>

<script setup>
import { defineAsyncComponent } from "vue";
// import AsyncCityView from "@/components/AsyncCityView.vue";
import CityViewSkeleton from "@/components/CityViewSkeleton.vue";

const AsyncCityView = defineAsyncComponent({
  loader: () => import("@/components/AsyncCityView.vue"),
  delay: 200, // Optional: slight delay to avoid flickering
  timeout: 10000000,
});
</script>
