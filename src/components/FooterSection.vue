<script setup>
import { ref } from 'vue'
import { Camera, ArrowRight, Check } from 'lucide-vue-next'

const emit = defineEmits(['open-trial', 'open-cabinet'])

const emailSubscribe = ref('')
const isSubscribed = ref(false)

const handleSubscribe = () => {
  if (emailSubscribe.value) {
    isSubscribed.value = true
  }
}
</script>

<template>
  <footer class="bg-[#0E0E10] border-t border-white/[0.08] pt-16 sm:pt-20 pb-10">
    <div class="container">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-12 gap-10 lg:gap-12 pb-12 border-b border-white/[0.08]">
        
        <!-- Brand & Author Info (5 cols) -->
        <div class="md:col-span-2 lg:col-span-5 space-y-5">
          <div class="flex items-center gap-3">
            <div class="w-9 h-9 rounded-lg bg-[#18181B] border border-white/[0.08] flex items-center justify-center text-[#EDEDED]">
              <Camera class="w-4 h-4 text-[#E63946]" />
            </div>
            <div class="flex items-center gap-2.5">
              <span class="font-semibold text-base text-[#EDEDED]">Кадр</span>
              <span class="badge-status text-[11px] py-0.5 px-2">2026</span>
            </div>
          </div>

          <p class="text-xs sm:text-[13px] text-[#A1A1A6] leading-[1.65] max-w-sm">
            Образовательная платформа «Кадр». Обучение фотографии, коммерческой видеосъемке, свету и чистовому монтажу для авторов контента.
          </p>

          <div class="text-xs text-[#A1A1A6] bg-[#141416] border border-white/[0.06] p-4 rounded-xl max-w-sm space-y-1">
            <div class="text-[#EDEDED] font-medium">Разработка интернет-ресурса (Питч/Бриф)</div>
            <div class="text-[#71717A]">Выполнила: Полишкина София Сергеевна</div>
          </div>
        </div>

        <!-- Navigation (2 cols) -->
        <div class="lg:col-span-2 space-y-4">
          <div class="text-xs font-semibold text-[#EDEDED] uppercase tracking-wider">Разделы</div>
          <ul class="space-y-2.5 text-xs text-[#A1A1A6]">
            <li><a href="#courses" class="hover:text-[#EDEDED] transition-colors">Курсы и тарифы</a></li>
            <li><a href="#advantages" class="hover:text-[#EDEDED] transition-colors">Отличия школы</a></li>
            <li><a href="#audience" class="hover:text-[#EDEDED] transition-colors">Целевая аудитория</a></li>
            <li><a href="#before-after" class="hover:text-[#EDEDED] transition-colors">Примеры до и после</a></li>
            <li><a href="#blog" class="hover:text-[#EDEDED] transition-colors">База знаний</a></li>
          </ul>
        </div>

        <!-- Student Area (2 cols) -->
        <div class="lg:col-span-2 space-y-4">
          <div class="text-xs font-semibold text-[#EDEDED] uppercase tracking-wider">Обучение</div>
          <ul class="space-y-2.5 text-xs text-[#A1A1A6]">
            <li>
              <button @click="emit('open-cabinet')" class="hover:text-[#EDEDED] transition-colors text-left">
                Кабинет студента
              </button>
            </li>
            <li>
              <button @click="emit('open-trial')" class="hover:text-[#EDEDED] transition-colors text-left">
                Вводный вебинар
              </button>
            </li>
            <li><span class="text-[#71717A]">Биржа заказов</span></li>
            <li><span class="text-[#71717A]">Пакет LUTs</span></li>
          </ul>
        </div>

        <!-- Newsletter (3 cols) -->
        <div class="md:col-span-2 lg:col-span-3 space-y-4">
          <div class="text-xs font-semibold text-[#EDEDED] uppercase tracking-wider">Материалы и разборы</div>
          <p class="text-xs text-[#A1A1A6] leading-relaxed">
            Полезные статьи, схемы света и анонсы открытых практических вебинаров.
          </p>

          <form v-if="!isSubscribed" @submit.prevent="handleSubscribe" class="flex items-center gap-2 max-w-sm">
            <input 
              type="email" 
              required
              v-model="emailSubscribe"
              placeholder="Email для рассылки" 
              aria-label="Email для рассылки"
              class="field-input h-10 flex-1 min-w-0"
            />
            <button 
              type="submit"
              class="btn btn-primary h-10 w-10 px-0 flex-shrink-0"
              aria-label="Подписаться"
            >
              <ArrowRight class="w-4 h-4" />
            </button>
          </form>
          <div v-else class="text-xs text-[#4CC38A] bg-[#4CC38A]/10 px-3 py-2.5 rounded-lg flex items-center gap-2 max-w-sm">
            <Check class="w-4 h-4" />
            <span>Вы подписались на обновления</span>
          </div>
        </div>

      </div>

      <!-- Legal bar (32px top padding) -->
      <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-center sm:text-left text-xs text-[#71717A] gap-3 sm:gap-4">
        <div>
          © 2026 Онлайн-школа «Кадр». Все права защищены.
        </div>
        <div class="flex flex-wrap items-center justify-center gap-x-3 gap-y-1">
          <a href="#" class="hover:text-[#A1A1A6] transition-colors">Оферта</a>
          <span>•</span>
          <a href="#" class="hover:text-[#A1A1A6] transition-colors">Политика конфиденциальности</a>
        </div>
      </div>
    </div>
  </footer>
</template>
