<template>
  <div class="container mx-auto px-4 py-8">
    <h1 class="text-4xl font-bold text-gray-800 mb-2">Прозрачность воды</h1>
    <p class="text-gray-600 mb-8">Измерение по диску Секки</p>
    
    <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
      <div class="bg-white p-6 rounded-lg shadow-lg">
        <h3 class="text-2xl font-semibold mb-4">👁️ Показатели прозрачности</h3>
        <div class="space-y-6">
          <div v-for="water in transparencyData" :key="water.name" class="border-b pb-4">
            <div class="flex justify-between items-center mb-2">
              <span class="font-medium text-lg">{{ water.name }}</span>
              <span class="text-2xl font-bold" :class="getTransparencyClass(water.value)">
                {{ water.value }} м
              </span>
            </div>
            <div class="flex items-center space-x-2">
              <div class="w-full bg-gray-200 rounded-full h-3">
                <div 
                  class="h-3 rounded-full transition-all duration-500" 
                  :class="getTransparencyColor(water.value)"
                  :style="{ width: (water.value / 3 * 100) + '%' }"
                ></div>
              </div>
              <span class="text-sm text-gray-500 whitespace-nowrap">{{ getQuality(water.value) }}</span>
            </div>
          </div>
        </div>
      </div>
      
      <div class="bg-cyan-50 p-6 rounded-lg">
        <h3 class="text-2xl font-semibold mb-4">💎 Шкала прозрачности</h3>
        <div class="space-y-4">
          <div class="flex items-center justify-between p-3 bg-white rounded">
            <span>Высокая прозрачность</span>
            <span class="text-green-600 font-bold">2.0+ м</span>
          </div>
          <div class="flex items-center justify-between p-3 bg-white rounded">
            <span>Средняя прозрачность</span>
            <span class="text-yellow-600 font-bold">1.0-2.0 м</span>
          </div>
          <div class="flex items-center justify-between p-3 bg-white rounded">
            <span>Низкая прозрачность</span>
            <span class="text-red-600 font-bold">до 1.0 м</span>
          </div>
        </div>
        
        <div class="mt-8 text-center">
          <div class="text-6xl mb-4">🔍</div>
          <p class="text-lg font-semibold">Средняя прозрачность: <span class="text-cyan-600">1.65 м</span></p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const transparencyData = ref([
  { name: "Озеро Пёстрое", value: 1.8 },
  { name: "Река Ишим", value: 1.2 },
  { name: "Водохранилище", value: 2.1 },
  { name: "Озеро Малое", value: 1.5 }
]);

const getTransparencyClass = (value) => {
  if (value >= 2.0) return "text-green-600";
  if (value >= 1.0) return "text-yellow-600";
  return "text-red-600";
};

const getTransparencyColor = (value) => {
  if (value >= 2.0) return "bg-green-500";
  if (value >= 1.0) return "bg-yellow-500";
  return "bg-red-500";
};

const getQuality = (value) => {
  if (value >= 2.0) return "Отличная";
  if (value >= 1.5) return "Хорошая";
  if (value >= 1.0) return "Удовлетворительная";
  return "Низкая";
};
</script>