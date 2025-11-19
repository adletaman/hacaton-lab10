<template>
  <div class="min-h-screen bg-gray-50">
    <!-- Navbar -->
    <nav class="bg-blue-600 text-white shadow-lg">
      <div class="container mx-auto px-4">
        <div class="flex justify-between items-center py-4">
          <div class="flex items-center space-x-4">
            <h1 class="text-xl font-bold">Гидромониторинг СКО</h1>
          </div>
          
          <!-- Desktop Menu -->
          <div class="hidden md:flex space-x-6">
            <NuxtLink to="/" class="hover:text-blue-200 transition">Главная</NuxtLink>
            <NuxtLink to="/inform" class="hover:text-blue-200 transition">Патогены</NuxtLink>
            <NuxtLink to="/lab3" class="hover:text-blue-200 transition">Уровень воды</NuxtLink>
            <NuxtLink to="/lab4" class="hover:text-blue-200 transition">Прозрачность</NuxtLink>
            <NuxtLink to="/lab5" class="hover:text-blue-200 transition">Температура</NuxtLink>
            <NuxtLink to="/lab6" class="hover:text-blue-200 transition">Электропроводность</NuxtLink>
          </div>

          <!-- Mobile Burger Button -->
          <button class="md:hidden" @click="isMobileMenuOpen = !isMobileMenuOpen">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" 
                    :d="isMobileMenuOpen ? 'M6 18L18 6M6 6l12 12' : 'M4 6h16M4 12h16M4 18h16'"/>
            </svg>
          </button>
        </div>

        <!-- Mobile Menu -->
        <div v-if="isMobileMenuOpen" class="md:hidden py-4 border-t border-blue-500">
          <div class="flex flex-col space-y-4">
            <NuxtLink to="/" class="hover:text-blue-200 transition">Главная</NuxtLink>
            <NuxtLink to="/inform" class="hover:text-blue-200 transition">Патогены</NuxtLink>
            <NuxtLink to="/lab3" class="hover:text-blue-200 transition">Уровень воды</NuxtLink>
            <NuxtLink to="/lab4" class="hover:text-blue-200 transition">Прозрачность</NuxtLink>
            <NuxtLink to="/lab5" class="hover:text-blue-200 transition">Температура</NuxtLink>
            <NuxtLink to="/lab6" class="hover:text-blue-200 transition">Электропроводность</NuxtLink>
          </div>
        </div>
      </div>
    </nav>

    <!-- Main Content -->
    <main>
      <slot />
    </main>

    <!-- Footer -->
    <footer class="bg-gray-800 text-white py-8 mt-12">
      <div class="container mx-auto px-4">
        <div class="text-center">
          <h3 class="text-lg font-semibold mb-2">Гидрологический мониторинг</h3>
          <p class="text-gray-400">Водоемы Северо-Казахстанской области</p>
          <p class="text-gray-400 mt-2">© 2024 Все права защищены</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
const isMobileMenuOpen = ref(false);
</script>

<style scoped>
.router-link-active {
  @apply text-blue-200 font-semibold;
}
</style>