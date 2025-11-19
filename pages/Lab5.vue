<template>
  <div class="container mx-auto px-4 py-8">
    <h1 class="text-4xl font-bold text-gray-800 mb-2">Температура воды</h1>
    <p class="text-gray-600 mb-8">Сезонный мониторинг термического режима</p>
    
    <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
      <div class="bg-white p-6 rounded-lg shadow-lg">
        <h3 class="text-2xl font-semibold mb-6">🌡️ Текущая температура</h3>
        <div class="space-y-6">
          <div v-for="water in temperatureData" :key="water.name" class="border-b pb-4">
            <div class="flex justify-between items-center mb-3">
              <span class="font-medium text-lg">{{ water.name }}</span>
              <span class="text-2xl font-bold" :class="getTemperatureClass(water.temperature)">
                {{ water.temperature }}°C
              </span>
            </div>
            <div class="flex items-center space-x-4">
              <div class="flex-1 bg-gray-200 rounded-full h-4">
                <div 
                  class="h-4 rounded-full transition-all duration-500" 
                  :class="getTemperatureColor(water.temperature)"
                  :style="{ width: ((water.temperature - 5) / 25 * 100) + '%' }"
                ></div>
              </div>
              <span class="text-sm text-gray-500 whitespace-nowrap">{{ getTemperatureStatus(water.temperature) }}</span>
            </div>
          </div>
        </div>
      </div>
      
      <div class="bg-orange-50 p-6 rounded-lg">
        <h3 class="text-2xl font-semibold mb-6">📊 Термический анализ</h3>
        
        <div class="space-y-4 mb-6">
          <div class="flex justify-between items-center p-3 bg-white rounded">
            <span>Средняя температура</span>
            <span class="text-orange-600 font-bold text-xl">15.3°C</span>
          </div>
          <div class="flex justify-between items-center p-3 bg-white rounded">
            <span>Диапазон колебаний</span>
            <span class="text-gray-600 font-bold">12.8°C - 18.1°C</span>
          </div>
          <div class="flex justify-between items-center p-3 bg-white rounded">
            <span>Сезонная тенденция</span>
            <span class="text-green-600 font-bold">↗ Постепенный нагрев</span>
          </div>
        </div>
        
        <div class="text-center py-4">
          <div class="text-6xl mb-4">🔥</div>
          <p class="text-lg">Оптимальная для рекреации</p>
          <p class="text-sm text-gray-600">Температурный режим благоприятный</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const temperatureData = ref([
  { name: "Озеро Пёстрое", temperature: 15.2 },
  { name: "Река Ишим", temperature: 16.8 },
  { name: "Водохранилище", temperature: 14.5 },
  { name: "Озеро Малое", temperature: 17.1 }
]);

const getTemperatureClass = (temp) => {
  if (temp > 20) return "text-red-600";
  if (temp > 15) return "text-orange-600";
  if (temp > 10) return "text-green-600";
  return "text-blue-600";
};

const getTemperatureColor = (temp) => {
  if (temp > 20) return "bg-red-500";
  if (temp > 15) return "bg-orange-500";
  if (temp > 10) return "bg-green-500";
  return "bg-blue-500";
};

const getTemperatureStatus = (temp) => {
  if (temp > 20) return "Теплая";
  if (temp > 15) return "Комфортная";
  if (temp > 10) return "Прохладная";
  return "Холодная";
};
</script>