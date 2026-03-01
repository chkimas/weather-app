<template>
  <main class="container text-white">
    <div class="pt-4 mb-8 relative">
      <div
        class="flex items-center bg-transparent border-b border-gray-300 focus-within:border-weather-secondary px-3 py-2 gap-3"
      >
        <i class="fa-solid fa-magnifying-glass text-gray-400 flex-shrink-0"></i>
        <input
          v-model="searchQuery"
          @input="getSearchResults"
          type="text"
          class="flex-1 bg-transparent outline-none placeholder-gray-400 text-white"
          placeholder="Search for a city or state"
        />
      </div>

      <ul
        class="absolute bg-weather-secondary text-white w-full shadow-md py-2 px-1 top-[66px] z-10"
        v-if="inputSearchResults"
      >
        <template v-if="searchError && searchQuery">
          <p class="py-2 text-red-500">
            Sorry, something went wrong, please try again.
          </p>
        </template>
        <template v-else-if="inputSearchResults.length === 0 && !searchError">
          <p class="py-2">No results match your query, try a different term.</p>
        </template>
        <template v-else-if="!searchError">
          <li
            v-for="searchResult in inputSearchResults"
            :key="searchResult.place_id"
            class="py-2 cursor-pointer hover:bg-weather-primary transition-colors"
            @click="previewCity(searchResult)"
          >
            {{ searchResult.display_name }}
          </li>
        </template>
      </ul>
    </div>

    <div class="flex flex-col gap-4">
      <Suspense>
        <CityList />
        <template #fallback>
          <CityCardSkeleton />
        </template>
      </Suspense>
    </div>
  </main>
</template>

<script setup>
import { ref } from "vue";
import axios from "axios";
import { useRouter } from "vue-router";
import CityList from "@/components/CityList.vue";
import CityCardSkeleton from "@/components/CityCardSkeleton.vue";

const searchQuery = ref("");
const queryTimeout = ref(null);
const inputSearchResults = ref(null);
const searchError = ref(false);
const router = useRouter();

const previewCity = (searchResult) => {
  const locationParts = searchResult.display_name.split(",");
  const city = locationParts[0].trim();
  const state = locationParts[1]
    ? locationParts[1].trim().replace(/\s+/g, "")
    : "Unknown";

  router.push({
    name: "city",
    params: {
      state: state,
      city: city.replace(/\s+/g, ""),
    },
    query: {
      lat: searchResult.lat,
      lon: searchResult.lon,
      preview: true,
    },
  });

  inputSearchResults.value = null;
  searchQuery.value = "";
  searchError.value = false;
};

const getSearchResults = () => {
  clearTimeout(queryTimeout.value);
  queryTimeout.value = setTimeout(async () => {
    if (searchQuery.value !== "") {
      searchError.value = false;
      try {
        const result = await axios.get(
          `https://geocode.maps.co/search?q=${encodeURIComponent(
            searchQuery.value
          )}&api_key=6842a9b8f0554364047673xke3bd053`
        );
        inputSearchResults.value = result.data;
      } catch (error) {
        searchError.value = true;
        console.error("Error fetching geocode data:", error);
        inputSearchResults.value = [];
      }
      return;
    }
    inputSearchResults.value = null;
    searchError.value = false;
  }, 300);
};
</script>
