<template>
  <div class="container mx-auto px-4 py-8">
    <h1 class="text-4xl font-bold text-gray-800 mb-2">Электропроводность воды</h1>
    <p class="text-gray-600 mb-8">Показатель минерализации и чистоты воды</p>
    
    <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
      <div class="bg-white p-6 rounded-lg shadow-lg">
        <h3 class="text-2xl font-semibold mb-6">⚡ Электропроводность (мкСм/см)</h3>
        <div class="space-y-6">
          <div v-for="water in conductivityData" :key="water.name" class="border-b pb-4">
            <div class="flex justify-between items-center mb-3">
              <span class="font-medium text-lg">{{ water.name }}</span>
              <span class="text-2xl font-bold" :class="getConductivityClass(water.conductivity)">
                {{ water.conductivity }}
              </span>
            </div>
            <div class="flex items-center space-x-4">
              <div class="flex-1 bg-gray-200 rounded-full h-4">
                <div 
                  class="h-4 rounded-full transition-all duration-500" 
                  :class="getConductivityColor(water.conductivity)"
                  :style="{ width: (water.conductivity / 800 * 100) + '%' }"
                ></div>
              </div>
              <span class="text-sm text-gray-500 whitespace-nowrap">{{ getConductivityQuality(water.conductivity) }}</span>
            </div>
            <p class="text-sm text-gray-500 mt-2">Минерализация: {{ water.mineralization }} мг/л</p>
          </div>
        </div>
      </div>
      
      <div class="bg-purple-50 p-6 rounded-lg">
        <h3 class="text-2xl font-semibold mb-6">🧪 Химический анализ</h3>
        
        <div class="space-y-4 mb-6">
          <div class="flex justify-between items-center p-3 bg-white rounded">
            <span>Средняя электропроводность</span>
            <span class="text-purple-600 font-bold text-xl">342 мкСм/см</span>
          </div>
          <div class="flex justify-between items-center p-3 bg-white rounded">
            <span>Общая минерализация</span>
            <span class="text-gray-600 font-bold">214 мг/л</span>
          </div>
          <div class="flex justify-between items-center p-3 bg-white rounded">
            <span>Качество воды</span>
            <span class="text-green-600 font-bold">Высокое</span>
          </div>
        </div>
        
        <div class="bg-white p-4 rounded-lg mb-4">
          <h4 class="font-semibold mb-2">📈 Шкала оценки:</h4>
          <ul class="text-sm space-y-1">
            <li>• 0-250 мкСм/см - Очень чистая</li>
            <li>• 250-500 мкСм/см - Чистая</li>
            <li>• 500-750 мкСм/см - Умеренная</li>
            <li>• 750+ мкСм/см - Загрязненная</li>
          </ul>
        </div>
        
        <div class="text-center py-4">
          <div class="text-6xl mb-4">💎</div>
          <p class="text-lg">Вода соответствует нормам</p>
          <p class="text-sm text-gray-600">Пригодна для рекреации</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const conductivityData = ref([
  { name: "Озеро Пёстрое", conductivity: 285, mineralization: 178 },
  { name: "Река Ишим", conductivity: 412, mineralization: 258 },
  { name: "Водохранилище", conductivity: 198, mineralization: 124 },
  { name: "Озеро Малое", conductivity: 356, mineralization: 223 }
]);

const getConductivityClass = (value) => {
  if (value < 250) return "text-green-600";
  if (value < 500) return "text-blue-600";
  if (value < 750) return "text-yellow-600";
  return "text-red-600";
};

const getConductivityColor = (value) => {
  if (value < 250) return "bg-green-500";
  if (value < 500) return "bg-blue-500";
  if (value < 750) return "bg-yellow-500";
  return "bg-red-500";
};

const getConductivityQuality = (value) => {
  if (value < 250) return "Очень чистая";
  if (value < 500) return "Чистая";
  if (value < 750) return "Умеренная";
  return "Загрязненная";
};
</script>