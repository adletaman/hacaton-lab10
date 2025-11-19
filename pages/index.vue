<template>
  <div class="container mx-auto px-4 py-8">
    <h1 class="text-4xl font-bold text-gray-800 mb-2">Гидрологический мониторинг</h1>
    <p class="text-gray-600 mb-8">Водоемы Северо-Казахстанской области</p>
    
    
    <div class="bg-white rounded-lg shadow-lg p-6 mb-8">
      <div class="h-96 w-full rounded-lg overflow-hidden">
        <div v-if="!mapLoaded" class="h-full w-full flex items-center justify-center bg-gray-100">
          <div class="text-center">
            <div class="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600 mx-auto mb-4"></div>
            <p class="text-gray-500">Загрузка карты...</p>
          </div>
        </div>
        
        <l-map 
          v-else
          ref="map"
          :zoom="zoom"
          :center="center"
          :use-global-leaflet="false"
          class="h-full w-full"
        >
          <l-tile-layer
            url="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png"
            layer-type="base"
            name="OpenStreetMap"
            attribution='&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors'
          ></l-tile-layer>
          
          
          <l-marker
            v-for="(water, index) in waterBodies"
            :key="index"
            :lat-lng="water.coords"
          >
            <l-popup>
              <div class="p-2 min-w-[200px]">
                <strong class="text-lg block mb-2">{{ water.name }}</strong>
                <div class="space-y-1 text-sm">
                  <p class="flex justify-between">
                    <span class="text-gray-600">Тип:</span>
                    <span class="font-medium">{{ getWaterType(water.type) }}</span>
                  </p>
                  <p class="flex justify-between">
                    <span class="text-gray-600">Температура:</span>
                    <span class="font-medium text-blue-600">{{ water.temperature }}°C</span>
                  </p>
                  <p class="flex justify-between">
                    <span class="text-gray-600">Уровень:</span>
                    <span class="font-medium text-green-600">{{ water.waterLevel }} м</span>
                  </p>
                  <p class="flex justify-between">
                    <span class="text-gray-600">Прозрачность:</span>
                    <span class="font-medium text-purple-600">{{ water.transparency }} м</span>
                  </p>
                  <p class="flex justify-between">
                    <span class="text-gray-600">Электропроводность:</span>
                    <span class="font-medium text-orange-600">{{ water.conductivity }} мкСм/см</span>
                  </p>
                </div>
              </div>
            </l-popup>
            <l-tooltip :options="{ permanent: false, direction: 'top' }">
              {{ water.name }}
            </l-tooltip>
          </l-marker>
        </l-map>
      </div>
    </div>

    <!-- Статистика -->
    <div class="grid grid-cols-1 md:grid-cols-4 gap-6 mb-8">
      <div class="bg-blue-50 p-6 rounded-lg border-l-4 border-blue-500">
        <h3 class="text-xl font-semibold mb-2">🌡️ Температура</h3>
        <p class="text-3xl font-bold text-blue-600">{{ averageTemperature }}°C</p>
        <p class="text-sm text-gray-600 mt-1">Средняя по региону</p>
      </div>
      <div class="bg-green-50 p-6 rounded-lg border-l-4 border-green-500">
        <h3 class="text-xl font-semibold mb-2">💧 Уровень воды</h3>
        <p class="text-3xl font-bold text-green-600">{{ averageWaterLevel }} м</p>
        <p class="text-sm text-gray-600 mt-1">Средний показатель</p>
      </div>
      <div class="bg-purple-50 p-6 rounded-lg border-l-4 border-purple-500">
        <h3 class="text-xl font-semibold mb-2">🔬 Прозрачность</h3>
        <p class="text-3xl font-bold text-purple-600">{{ averageTransparency }} м</p>
        <p class="text-sm text-gray-600 mt-1">Средняя видимость</p>
      </div>
      <div class="bg-orange-50 p-6 rounded-lg border-l-4 border-orange-500">
        <h3 class="text-xl font-semibold mb-2">⚡ Электропроводность</h3>
        <p class="text-3xl font-bold text-orange-600">{{ averageConductivity }} мкСм/см</p>
        <p class="text-sm text-gray-600 mt-1">Среднее значение</p>
      </div>
    </div>

    <!-- Таблица данных -->
    <div class="bg-white rounded-lg shadow-lg p-6">
      <h2 class="text-2xl font-bold text-gray-800 mb-4">Данные по водоемам региона</h2>
      <div class="overflow-x-auto">
        <table class="min-w-full table-auto border-collapse">
          <thead>
            <tr class="bg-gray-100">
              <th class="px-4 py-3 text-left font-semibold text-gray-700 border">Название</th>
              <th class="px-4 py-3 text-left font-semibold text-gray-700 border">Тип</th>
              <th class="px-4 py-3 text-left font-semibold text-gray-700 border">Температура</th>
              <th class="px-4 py-3 text-left font-semibold text-gray-700 border">Уровень</th>
              <th class="px-4 py-3 text-left font-semibold text-gray-700 border">Прозрачность</th>
              <th class="px-4 py-3 text-left font-semibold text-gray-700 border">Электропроводность</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(water, index) in waterBodies" :key="index" 
                class="border-b hover:bg-gray-50 cursor-pointer transition"
                @click="flyToWaterBody(water.coords)">
              <td class="px-4 py-3 font-medium border">{{ water.name }}</td>
              <td class="px-4 py-3 border">
                <span class="inline-flex items-center px-2 py-1 rounded-full text-xs font-medium"
                      :class="getTypeBadgeClass(water.type)">
                  {{ getWaterType(water.type) }}
                </span>
              </td>
              <td class="px-4 py-3 border">
                <span class="font-semibold" :class="getTemperatureColor(water.temperature)">
                  {{ water.temperature }}°C
                </span>
              </td>
              <td class="px-4 py-3 border">
                <span class="font-semibold text-green-600">{{ water.waterLevel }} м</span>
              </td>
              <td class="px-4 py-3 border">
                <span class="font-semibold text-purple-600">{{ water.transparency }} м</span>
              </td>
              <td class="px-4 py-3 border">
                <span class="font-semibold text-orange-600">{{ water.conductivity }} мкСм/см</span>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script setup>
// Импорты для карты
import { LMap, LTileLayer, LMarker, LPopup, LTooltip } from '@vue-leaflet/vue-leaflet';

// Данные карты
const map = ref(null);
const mapLoaded = ref(false);
const zoom = ref(10);
const center = ref([54.87, 69.15]); // Петропавловск

// Данные водоемов (случайные данные как требуется в хакатоне)
const waterBodies = ref([
  { 
    name: "Озеро Пёстрое", 
    coords: [54.92, 69.12], 
    type: "lake",
    temperature: 16.5,
    waterLevel: 2.4,
    transparency: 1.8,
    conductivity: 245
  },
  { 
    name: "Река Ишим", 
    coords: [54.85, 69.18], 
    type: "river",
    temperature: 14.8,
    waterLevel: 3.2,
    transparency: 0.9,
    conductivity: 320
  },
  { 
    name: "Водохранилище Петропавловское", 
    coords: [54.80, 69.22], 
    type: "reservoir",
    temperature: 15.1,
    waterLevel: 4.1,
    transparency: 1.2,
    conductivity: 280
  },
  { 
    name: "Озеро Малое", 
    coords: [54.88, 69.08], 
    type: "lake",
    temperature: 17.2,
    waterLevel: 1.9,
    transparency: 2.1,
    conductivity: 195
  },
  { 
    name: "Озеро Большое", 
    coords: [54.83, 69.05], 
    type: "lake",
    temperature: 16.8,
    waterLevel: 2.7,
    transparency: 1.6,
    conductivity: 210
  },
  { 
    name: "Озеро Солёное", 
    coords: [54.90, 69.25], 
    type: "lake",
    temperature: 18.5,
    waterLevel: 1.5,
    transparency: 0.8,
    conductivity: 850
  }
]);

// Вычисляемые свойства для статистики
const averageTemperature = computed(() => {
  const avg = waterBodies.value.reduce((sum, water) => sum + water.temperature, 0) / waterBodies.value.length;
  return avg.toFixed(1);
});

const averageWaterLevel = computed(() => {
  const avg = waterBodies.value.reduce((sum, water) => sum + water.waterLevel, 0) / waterBodies.value.length;
  return avg.toFixed(1);
});

const averageTransparency = computed(() => {
  const avg = waterBodies.value.reduce((sum, water) => sum + water.transparency, 0) / waterBodies.value.length;
  return avg.toFixed(1);
});

const averageConductivity = computed(() => {
  const avg = waterBodies.value.reduce((sum, water) => sum + water.conductivity, 0) / waterBodies.value.length;
  return Math.round(avg);
});

// Функции
const getWaterType = (type) => {
  const types = {
    lake: "Озеро",
    river: "Река", 
    reservoir: "Водохранилище"
  };
  return types[type] || "Водоем";
};

const getTypeBadgeClass = (type) => {
  const classes = {
    lake: "bg-blue-100 text-blue-800",
    river: "bg-green-100 text-green-800",
    reservoir: "bg-purple-100 text-purple-800"
  };
  return classes[type] || "bg-gray-100 text-gray-800";
};

const getTemperatureColor = (temp) => {
  if (temp < 15) return "text-blue-600";
  if (temp < 18) return "text-green-600";
  return "text-orange-600";
};

const flyToWaterBody = (coords) => {
  if (map.value) {
    map.value.leafletObject.flyTo(coords, 13);
  }
};

onMounted(() => {
  mapLoaded.value = true;
});
</script>

<style>
.leaflet-container {
  height: 100%;
  width: 100%;
  border-radius: 0.5rem;
}
</style>