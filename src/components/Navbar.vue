<script setup>
import { ref } from 'vue'
import { Camera, User, Menu, X } from 'lucide-vue-next'

const emit = defineEmits(['open-trial', 'open-cabinet'])

const mobileMenuOpen = ref(false)

const scrollToSection = (id) => {
  mobileMenuOpen.value = false
  const el = document.getElementById(id)
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
  }
}
</script>

<template>
  <header class="sticky top-0 z-50 h-20 bg-[#121214] border-b border-white/[0.08] flex items-center shadow-md">
    <div class="container flex items-center justify-between w-full">
      <!-- Logo -->
      <a href="#" class="flex items-center gap-3 text-decoration-none group flex-shrink-0">
        <div class="w-9 h-9 rounded-lg bg-[#18181B] border border-white/[0.08] flex items-center justify-center text-[#EDEDED] group-hover:border-white/20 transition-colors">
          <Camera class="w-4 h-4 text-[#E63946]" />
        </div>
        <div class="flex items-center gap-2.5">
          <span class="font-semibold text-base tracking-tight text-[#EDEDED]">Кадр</span>
          <span class="badge-rec text-[11px] py-0.5 px-2">● REC</span>
        </div>
      </a>

      <!-- Desktop Nav Links -->
      <nav class="hidden lg:flex items-center gap-8 text-[13px] font-medium text-[#A1A1A6]">
        <button @click="scrollToSection('courses')" class="nav-item">Курсы</button>
        <button @click="scrollToSection('advantages')" class="nav-item">Преимущества</button>
        <button @click="scrollToSection('audience')" class="nav-item">Для кого</button>
        <button @click="scrollToSection('before-after')" class="nav-item">До и после</button>
        <button @click="scrollToSection('blog')" class="nav-item">База знаний</button>
      </nav>

      <!-- Desktop CTA Buttons -->
      <div class="hidden sm:flex items-center gap-3 flex-shrink-0">
        <button 
          @click="emit('open-cabinet')"
          class="btn btn-secondary text-[13px] h-10 px-4"
        >
          <User class="w-3.5 h-3.5 text-[#A1A1A6]" />
          <span>Кабинет студента</span>
        </button>

        <button 
          @click="emit('open-trial')"
          class="btn btn-primary text-[13px] h-10 px-4"
        >
          <span>Пробный урок</span>
        </button>
      </div>

      <!-- Mobile Menu Button -->
      <button 
        @click="mobileMenuOpen = !mobileMenuOpen"
        class="lg:hidden p-2 rounded-lg bg-[#18181B] border border-white/[0.08] text-[#EDEDED] hover:bg-[#242429] transition-colors"
        aria-label="Меню навигации"
      >
        <component :is="mobileMenuOpen ? X : Menu" class="w-5 h-5" />
      </button>
    </div>

    <!-- Mobile Dropdown -->
    <div 
      v-show="mobileMenuOpen"
      class="lg:hidden absolute top-20 left-0 right-0 bg-[#18181B] border-b border-white/[0.08] px-6 py-6 space-y-4 shadow-2xl fade-in"
    >
      <div class="flex flex-col space-y-3 text-sm font-medium">
        <button @click="scrollToSection('courses')" class="text-left text-[#EDEDED] hover:text-[#E63946] py-1">Курсы и тарифы</button>
        <button @click="scrollToSection('advantages')" class="text-left text-[#EDEDED] hover:text-[#E63946] py-1">Отличия школы</button>
        <button @click="scrollToSection('audience')" class="text-left text-[#EDEDED] hover:text-[#E63946] py-1">Кому подойдет</button>
        <button @click="scrollToSection('before-after')" class="text-left text-[#EDEDED] hover:text-[#E63946] py-1">Примеры до и после</button>
        <button @click="scrollToSection('blog')" class="text-left text-[#EDEDED] hover:text-[#E63946] py-1">База знаний</button>
      </div>

      <div class="pt-4 border-t border-white/[0.08] flex flex-col gap-2.5">
        <button 
          @click="emit('open-cabinet'); mobileMenuOpen = false"
          class="btn btn-secondary w-full justify-center text-sm h-11"
        >
          <User class="w-4 h-4 text-[#A1A1A6]" />
          <span>Кабинет студента</span>
        </button>
        <button 
          @click="emit('open-trial'); mobileMenuOpen = false"
          class="btn btn-primary w-full justify-center text-sm h-11"
        >
          <span>Бесплатный пробный урок</span>
        </button>
      </div>
    </div>
  </header>
</template>

<style scoped>
.nav-item {
  background: none;
  border: none;
  color: #A1A1A6;
  cursor: pointer;
  padding: 8px 0;
  transition: color 150ms cubic-bezier(0.22, 1, 0.36, 1);
}

.nav-item:hover {
  color: #EDEDED;
}
</style>
