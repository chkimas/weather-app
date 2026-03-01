<template>
  <header class="sticky top-0 bg-weather-primary shadow-lg z-50">
    <nav
      class="container flex flex-col sm:flex-row items-center gap-4 text-white py-6"
    >
      <RouterLink
        :to="{ name: 'home' }"
        class="hover:text-weather-secondary transition-colors"
      >
        <div class="flex items-center gap-3">
          <div
            class="w-10 h-10 relative flex items-center justify-center overflow-hidden"
          >
            <transition :name="currentIcon.transition" mode="out-in">
              <i
                :key="currentIcon.name"
                :class="['fa-solid', currentIcon.name, 'absolute', 'text-2xl']"
                :style="{ color: currentIcon.color }"
              ></i>
            </transition>
          </div>

          <p class="text-2xl font-semibold">The Local Weather</p>
        </div>
      </RouterLink>

      <div class="flex flex-1 gap-3 justify-end">
        <button
          @click="toggleModal"
          class="fa-solid fa-circle-info text-xl hover:text-weather-secondary duration-150 cursor-pointer focus:outline-none focus:ring-2 focus:ring-weather-secondary rounded"
          aria-label="About information"
        ></button>

        <button
          v-if="showAddButton"
          class="fa-solid fa-plus text-xl hover:text-weather-secondary duration-150 cursor-pointer focus:outline-none focus:ring-2 focus:ring-weather-secondary rounded"
          @click="addCity"
          :disabled="isAddingCity"
          aria-label="Add city to saved locations"
        ></button>
      </div>

      <BaseModal :modalActive="modalActive" @close-modal="toggleModal">
        <div class="text-black">
          <h1 class="text-2xl mb-1 font-semibold">About:</h1>
          <p class="mb-4">
            The Local Weather allows you to track the current and future weather
            of cities of your choosing.
          </p>
          <h2 class="text-2xl font-semibold">How it works:</h2>
          <ol class="list-decimal list-inside mb-4">
            <li>
              Search for your city by entering the name into the search bar.
            </li>
            <li>
              Select a city within the results, this will take you to the
              current weather for your selection.
            </li>
            <li>
              Track the city by clicking on the "+" icon in the top right. This
              will save the city to view at a later time on the home page.
            </li>
          </ol>

          <h2 class="text-2xl font-semibold">Removing a city</h2>
          <p>
            If you no longer wish to track a city, simply select the city within
            the home page. At the bottom of the page, there will be an option to
            delete the city.
          </p>
        </div>
      </BaseModal>
    </nav>
  </header>
</template>

<script setup>
import { RouterLink, useRoute, useRouter } from "vue-router";
import BaseModal from "./BaseModal.vue";
import { ref, computed, onMounted } from "vue";
import { uid } from "uid";

const route = useRoute();
const router = useRouter();

const modalActive = ref(false);
const isAddingCity = ref(false);
const iconIndex = ref(0);

const toggleModal = () => {
  modalActive.value = !modalActive.value;
};

const icons = [
  { name: "fa-sun", transition: "rotate" },
  { name: "fa-snowflake", transition: "sparkle" },
  { name: "fa-cloud", transition: "bounce" },
  { name: "fa-cloud-rain", transition: "bounce" },
  { name: "fa-wind", transition: "float" },
  { name: "fa-bolt", transition: "pulse" },
];
const currentIcon = computed(() => icons[iconIndex.value]);
onMounted(() => {
  setInterval(() => {
    iconIndex.value = (iconIndex.value + 1) % icons.length;
  }, 2500);
});

const showAddButton = computed(() => {
  return (
    route.query.preview === "true" &&
    route.params.city &&
    route.params.state &&
    route.query.lat &&
    route.query.lon
  );
});

const isCityAlreadySaved = computed(() => {
  if (!route.params.city || !route.params.state) return false;

  try {
    const savedCities = JSON.parse(localStorage.getItem("savedCities") || "[]");
    return savedCities.some(
      (city) =>
        city.city === route.params.city && city.state === route.params.state
    );
  } catch {
    return false;
  }
});

const addCity = async () => {
  if (isAddingCity.value || isCityAlreadySaved.value) return;

  try {
    isAddingCity.value = true;

    const savedCities = JSON.parse(localStorage.getItem("savedCities") || "[]");

    const locationObj = {
      id: uid(),
      state: route.params.state,
      city: route.params.city,
      coords: {
        lat: parseFloat(route.query.lat),
        lon: parseFloat(route.query.lon),
      },
      dateAdded: new Date().toISOString(),
    };

    savedCities.push(locationObj);
    localStorage.setItem("savedCities", JSON.stringify(savedCities));

    const newQuery = { ...route.query };
    delete newQuery.preview;
    newQuery.id = locationObj.id;

    await router.replace({
      name: route.name,
      params: route.params,
      query: newQuery,
    });
  } catch (err) {
    console.error("Failed to add city:", err);
  } finally {
    isAddingCity.value = false;
  }
};
</script>

<style scoped>
/* Smooth rotation with scaling */
.rotate-enter-active,
.rotate-leave-active {
  transition: all 0.5s cubic-bezier(0.68, -0.55, 0.265, 1.55);
}
.rotate-enter-from {
  transform: rotate(-90deg) scale(0.5);
  opacity: 0;
}
.rotate-leave-to {
  transform: rotate(90deg) scale(0.5);
  opacity: 0;
}

/* Bounce effect for clouds */
.bounce-enter-active {
  animation: bounceIn 0.6s cubic-bezier(0.68, -0.55, 0.265, 1.55);
}
.bounce-leave-active {
  animation: bounceOut 0.4s ease-in;
}

@keyframes bounceIn {
  0% {
    opacity: 0;
    transform: scale(0.3) translateY(-30px);
  }
  50% {
    opacity: 1;
    transform: scale(1.1) translateY(-5px);
  }
  100% {
    opacity: 1;
    transform: scale(1) translateY(0);
  }
}

@keyframes bounceOut {
  0% {
    opacity: 1;
    transform: scale(1) translateY(0);
  }
  100% {
    opacity: 0;
    transform: scale(0.3) translateY(30px);
  }
}

/* Smooth slide with fade */
.slide-enter-active,
.slide-leave-active {
  transition: all 0.4s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}
.slide-enter-from {
  opacity: 0;
  transform: translateX(-30px) scale(0.8);
}
.slide-leave-to {
  opacity: 0;
  transform: translateX(30px) scale(0.8);
}

/* Pulsing effect for lightning */
.pulse-enter-active {
  animation: pulseIn 0.5s ease-out;
}
.pulse-leave-active {
  animation: pulseOut 0.3s ease-in;
}

@keyframes pulseIn {
  0% {
    opacity: 0;
    transform: scale(0.5);
  }
  50% {
    opacity: 1;
    transform: scale(1.2);
    filter: brightness(1.5) drop-shadow(0 0 10px currentColor);
  }
  100% {
    opacity: 1;
    transform: scale(1);
    filter: brightness(1) drop-shadow(0 0 0 currentColor);
  }
}

@keyframes pulseOut {
  0% {
    opacity: 1;
    transform: scale(1);
  }
  100% {
    opacity: 0;
    transform: scale(0.5);
    filter: brightness(0.5);
  }
}

/* Floating effect for wind */
.float-enter-active,
.float-leave-active {
  transition: all 0.6s ease-in-out;
}
.float-enter-from {
  opacity: 0;
  transform: translateY(20px) translateX(-20px) rotate(-10deg);
}
.float-leave-to {
  opacity: 0;
  transform: translateY(-20px) translateX(20px) rotate(10deg);
}

/* Sparkle effect for snow */
.sparkle-enter-active {
  animation: sparkleIn 0.7s ease-out;
}
.sparkle-leave-active {
  animation: sparkleOut 0.4s ease-in;
}

@keyframes sparkleIn {
  0% {
    opacity: 0;
    transform: scale(0) rotate(0deg);
    filter: brightness(0.5);
  }
  50% {
    opacity: 1;
    transform: scale(1.1) rotate(180deg);
    filter: brightness(1.3) drop-shadow(0 0 8px rgba(255, 255, 255, 0.8));
  }
  100% {
    opacity: 1;
    transform: scale(1) rotate(360deg);
    filter: brightness(1);
  }
}

@keyframes sparkleOut {
  0% {
    opacity: 1;
    transform: scale(1) rotate(0deg);
  }
  100% {
    opacity: 0;
    transform: scale(0) rotate(-180deg);
    filter: brightness(0);
  }
}
</style>
