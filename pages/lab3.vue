<template>
  <div class="container mx-auto px-4 py-8">
    <h1 class="text-4xl font-bold text-gray-800 mb-2">Уровень воды в водоемах</h1>
    <p class="text-gray-600 mb-8">Мониторинг гидрологического режима</p>
    
    <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
      <div class="bg-white p-6 rounded-lg shadow-lg">
        <h3 class="text-2xl font-semibold mb-4">📊 Текущие показатели</h3>
        <div class="space-y-4">
          <div v-for="water in waterLevels" :key="water.name" class="border-b pb-3">
            <div class="flex justify-between mb-1">
              <span class="font-medium">{{ water.name }}</span>
              <span class="font-bold" :class="getLevelClass(water.level)">{{ water.level }} м</span>
            </div>
            <div class="w-full bg-gray-200 rounded-full h-2">
              <div class="bg-blue-600 h-2 rounded-full" :style="{ width: water.percentage + '%' }"></div>
            </div>
            <p class="text-sm text-gray-500 mt-1">{{ water.trend }}</p>
          </div>
        </div>
      </div>
      
      <div class="bg-blue-50 p-6 rounded-lg">
        <h3 class="text-2xl font-semibold mb-4">📈 Динамика изменений</h3>
        <div class="text-center py-8">
          <div class="text-6xl mb-4">💧</div>
          <p class="text-lg">Средний уровень: <span class="font-bold text-blue-600">2.45 м</span></p>
          <p class="text-sm text-gray-600 mt-2">+0.12 м за последнюю неделю</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const waterLevels = ref([
  { name: "Озеро Пёстрое", level: 2.8, percentage: 70, trend: "Стабильный" },
  { name: "Река Ишим", level: 3.2, percentage: 80, trend: "Небольшой рост" },
  { name: "Водохранилище", level: 1.9, percentage: 48, trend: "Понижение" },
  { name: "Озеро Малое", level: 2.1, percentage: 53, trend: "Стабильный" }
]);

const getLevelClass = (level) => {
  if (level > 3) return "text-green-600";
  if (level > 2) return "text-blue-600";
  return "text-yellow-600";
};
</script>