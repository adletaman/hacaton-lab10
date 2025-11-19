<template>
  <div class="container mx-auto px-4 py-8">
    <h1 class="text-4xl font-bold text-gray-800 mb-2">Риск патогенного заражения</h1>
    <p class="text-gray-600 mb-8">Мониторинг бактериологического состояния водоемов</p>
    
    <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
      <div class="bg-red-50 p-6 rounded-lg">
        <h3 class="text-2xl font-semibold mb-4">🦠 Бактериологические показатели</h3>
        <div class="space-y-4">
          <div v-for="item in pathogenData" :key="item.name" class="flex justify-between items-center">
            <span>{{ item.name }}</span>
            <span :class="getRiskClass(item.risk)">{{ item.value }}</span>
          </div>
        </div>
      </div>
      
      <div class="bg-yellow-50 p-6 rounded-lg">
        <h3 class="text-2xl font-semibold mb-4">⚠️ Уровень риска</h3>
        <div class="text-center">
          <div class="text-6xl mb-4">{{ overallRisk.emoji }}</div>
          <p class="text-2xl font-bold mb-2">{{ overallRisk.level }}</p>
          <p class="text-gray-600">{{ overallRisk.description }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const pathogenData = ref([
  { name: "E.coli", value: "12 КОЕ/100мл", risk: "low" },
  { name: "Сальмонелла", value: "не обнаружено", risk: "none" },
  { name: "Легионелла", value: "3 КОЕ/100мл", risk: "medium" },
  { name: "Колифаги", value: "8 БОЕ/100мл", risk: "medium" }
]);

const overallRisk = ref({
  level: "УМЕРЕННЫЙ",
  emoji: "⚠️",
  description: "Рекомендуется ограниченное использование для рекреации"
});

const getRiskClass = (risk) => {
  const classes = {
    none: "text-green-600 font-bold",
    low: "text-green-500 font-bold", 
    medium: "text-yellow-600 font-bold",
    high: "text-red-600 font-bold"
  };
  return classes[risk] || "text-gray-600";
};
</script>