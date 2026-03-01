<template>
  <div class="flex flex-col flex-1 items-center">
    <div
      v-if="route.query.preview"
      class="text-white p-4 bg-weather-secondary w-full text-center"
    >
      <p>
        You are currently previewing this city, click the "+" icon to start
        tracking this city.
      </p>
    </div>

    <template v-if="weather">
      <div class="flex flex-col items-center text-white py-12">
        <h1 class="text-4xl mb-2">{{ route.params.city }}</h1>
        <p class="text-sm mb-12">{{ formattedDate }} {{ formattedTime }}</p>
        <p class="text-8xl mb-8">{{ Math.round(weather.current.temp) }}&deg;</p>
        <p>Feels like {{ Math.round(weather.current.feels_like) }}&deg;</p>
        <p class="capitalize">{{ weather.current.weather[0].description }}</p>
        <img
          class="w-[150px] h-auto"
          :src="getIconUrl(weather.current.weather[0].icon)"
          :alt="weather.current.weather[0].description"
        />
      </div>

      <hr class="border-white border-opacity-10 border w-full" />

      <div class="max-w-screen-md w-full py-12">
        <div class="mx-8 text-white">
          <h2 class="mb-4 text-xl font-semibold">Hourly Weather</h2>
          <div class="flex gap-6 overflow-x-auto pb-4">
            <div
              v-for="hour in weather.hourly"
              :key="hour.dt"
              class="flex flex-col gap-3 items-center min-w-[80px]"
            >
              <p class="text-sm font-medium whitespace-nowrap">
                {{ formatHour(hour.currentTime) }}
              </p>
              <img
                class="w-[50px] h-[50px] object-cover"
                :src="getIconUrl(hour.weather[0].icon)"
                :alt="hour.weather[0].description"
              />
              <p class="text-lg font-semibold">
                {{ Math.round(hour.temp) }}&deg;
              </p>
            </div>
          </div>
        </div>
      </div>

      <hr class="border-white border-opacity-10 border w-full" />

      <div class="max-w-screen-md w-full py-12">
        <div class="mx-8 text-white">
          <h2 class="mb-6 text-xl font-semibold">7 Day Forecast</h2>
          <div class="space-y-4">
            <div
              v-for="day in weather.daily"
              :key="day.dt"
              class="flex items-center py-3 border-b border-white border-opacity-10 last:border-b-0"
            >
              <p class="flex-1 font-medium">{{ formatWeekday(day.dt) }}</p>
              <img
                class="w-[50px] h-[50px] object-cover mx-4"
                :src="getIconUrl(day.weather[0].icon)"
                :alt="day.weather[0].description"
              />
              <div class="flex gap-4 flex-1 justify-end">
                <p class="font-semibold">
                  H: {{ Math.round(day.temp.max) }}&deg;
                </p>
                <p class="text-gray-300">
                  L: {{ Math.round(day.temp.min) }}&deg;
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </template>

    <div
      v-if="!route.query.preview && isCitySaved"
      class="flex items-center gap-2 py-12 text-white cursor-pointer duration-150 hover:text-red-500"
      @click="removeCity"
    >
      <i class="fa-solid fa-trash"></i>
      <p>Remove City</p>
    </div>
  </div>
</template>

<script setup>
import { onMounted, ref, computed } from "vue";
import { useRoute, useRouter } from "vue-router";
import axios from "axios";

const route = useRoute();
const router = useRouter();
const weather = ref(null);

const API_KEY = "5P7UhCbSG391IHD0clgMaP462xYq2Pkd";
const API_BASE = "https://api.tomorrow.io/v4/weather/forecast";

const weatherCodeMap = {
  0: { icon: "01d", description: "Unknown" },
  1000: { icon: "01d", description: "Clear" },
  1001: { icon: "04d", description: "Cloudy" },
  1100: { icon: "02d", description: "Mostly Clear" },
  1101: { icon: "03d", description: "Partly Cloudy" },
  1102: { icon: "04d", description: "Mostly Cloudy" },
  2000: { icon: "50d", description: "Fog" },
  4000: { icon: "09d", description: "Drizzle" },
  4001: { icon: "10d", description: "Rain" },
  4200: { icon: "09d", description: "Light Rain" },
  4201: { icon: "10d", description: "Heavy Rain" },
  5000: { icon: "13d", description: "Snow" },
  5100: { icon: "13d", description: "Light Snow" },
  5101: { icon: "13d", description: "Heavy Snow" },
  6000: { icon: "09d", description: "Freezing Drizzle" },
  6001: { icon: "10d", description: "Freezing Rain" },
  6200: { icon: "09d", description: "Light Freezing Rain" },
  6201: { icon: "10d", description: "Heavy Freezing Rain" },
  7000: { icon: "13d", description: "Ice Pellets" },
  7101: { icon: "13d", description: "Heavy Ice Pellets" },
  8000: { icon: "11d", description: "Thunderstorm" },
};

const mapWeather = (code) =>
  weatherCodeMap[code] || { icon: "01d", description: "Clear" };

const getWeatherData = async () => {
  try {
    const { lat, lon } = route.query;
    if (!lat || !lon) return;

    const response = await axios.get(API_BASE, {
      params: {
        location: `${lat},${lon}`,
        apikey: API_KEY,
        timesteps: ["current", "1h", "1d"],
        units: "imperial",
      },
    });

    const data = response.data.timelines;
    const currentData = data.minutely?.[0];
    const hourlyData = data.hourly?.slice(0, 24) || [];
    const dailyData =
      data.hourly
        ?.slice(0, 168)
        ?.filter((_, index) => index % 24 === 0)
        ?.slice(0, 7) || [];

    if (!currentData) {
      throw new Error("No weather data available");
    }

    weather.value = {
      currentTime: new Date(currentData.time).getTime(),
      current: {
        temp: currentData.values.temperature,
        feels_like: currentData.values.temperatureApparent,
        weather: [mapWeather(currentData.values.weatherCode)],
      },
      hourly: hourlyData.map((item) => ({
        dt: new Date(item.time).getTime() / 1000,
        temp: item.values.temperature,
        weather: [mapWeather(item.values.weatherCode)],
        currentTime: new Date(item.time).getTime(),
      })),
      daily: dailyData.map((item, index) => {
        const dayStart = index * 24;
        const dayEnd = Math.min((index + 1) * 24, data.hourly?.length || 0);
        const dayHours = data.hourly?.slice(dayStart, dayEnd) || [];
        const temps = dayHours.map((h) => h.values.temperature).filter(Boolean);

        return {
          dt: new Date(item.time).getTime() / 1000,
          temp: {
            max: temps.length ? Math.max(...temps) : 0,
            min: temps.length ? Math.min(...temps) : 0,
          },
          weather: [mapWeather(item.values.weatherCode)],
        };
      }),
    };
  } catch (err) {
    console.error("Failed to fetch weather data:", err);
    throw err;
  }
};

const isCitySaved = computed(() => {
  if (!route.query.id) return false;

  try {
    const savedCities = JSON.parse(localStorage.getItem("savedCities") || "[]");
    return savedCities.some((city) => city.id === route.query.id);
  } catch {
    return false;
  }
});

const formattedDate = computed(() =>
  weather.value
    ? new Date(weather.value.currentTime).toLocaleDateString("en-us", {
        weekday: "short",
        day: "2-digit",
        month: "long",
      })
    : ""
);

const formattedTime = computed(() =>
  weather.value
    ? new Date(weather.value.currentTime).toLocaleTimeString("en-us", {
        timeStyle: "short",
      })
    : ""
);

const getIconUrl = (icon) => `https://openweathermap.org/img/wn/${icon}@2x.png`;

const formatHour = (timestamp) =>
  new Date(timestamp).toLocaleTimeString("en-us", { hour: "numeric" });

const formatWeekday = (timestamp) =>
  new Date(timestamp * 1000).toLocaleDateString("en-us", {
    weekday: "long",
  });

const removeCity = () => {
  if (!route.query.id) return;

  try {
    const cities = JSON.parse(localStorage.getItem("savedCities") || "[]");
    const updatedCities = cities.filter((city) => city.id !== route.query.id);
    localStorage.setItem("savedCities", JSON.stringify(updatedCities));
    router.push({ name: "home" });
  } catch (err) {
    console.error("Failed to remove city:", err);
  }
};

onMounted(() => {
  getWeatherData();
});
</script>
