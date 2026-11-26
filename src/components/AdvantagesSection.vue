<script setup>
import { 
  Layers, 
  Workflow, 
  Camera, 
  Briefcase, 
  Award, 
  Sparkles
} from 'lucide-vue-next'

const advantages = [
  {
    num: '01',
    icon: Layers,
    title: 'Единая программа 3 в 1',
    desc: 'Фотография, видеосъемка и монтаж объединены в последовательный курс. Вам не потребуется докупать отдельные материалы по смежным темам.',
    tag: 'Сквозная программа'
  },
  {
    num: '02',
    icon: Workflow,
    title: 'Полный цикл производства',
    desc: 'От идеи, сценария и настройки света на локации — до цветокоррекции, саунд-дизайна и подготовки материалов к передаче заказчику.',
    tag: 'От идеи к сдаче'
  },
  {
    num: '03',
    icon: Camera,
    title: 'Практика на камере и смартфоне',
    desc: 'Задания рассчитаны на реальную технику. Учим получать кинематографичное изображение как на смартфоне, так и на профессиональных камерах.',
    tag: 'Реальные съемки'
  },
  {
    num: '04',
    icon: Briefcase,
    title: 'Собственное портфолио',
    desc: 'За время обучения вы снимете и смонтируете 5 законченных кейсов: студийный портрет, предметную съемку, динамичный ролик и промо-видео.',
    tag: '5 готовых проектов'
  },
  {
    num: '05',
    icon: Award,
    title: 'Официальный сертификат',
    desc: 'Именной сертификат школы «Кадр» с подтверждением освоенных навыков и доступом в закрытый чат выпускников и биржу съемок.',
    tag: 'Подтверждение квалификации'
  },
  {
    num: '06',
    icon: Sparkles,
    title: 'Коммерческий старт',
    desc: 'Практические модули по работе с клиентами: расчет сметы, составление брифа, оформление договора и ценообразование услуг.',
    tag: 'Первый доход'
  }
]
</script>

<template>
  <section id="advantages" class="section-padding border-b border-white/[0.08]">
    <div class="container">
      <!-- Section Header -->
      <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 lg:mb-20 gap-8">
        <div>
          <div class="badge-status mb-4">
            <span>Преимущества школы</span>
          </div>
          <h2 class="text-2xl sm:text-3xl lg:text-4xl font-semibold text-[#EDEDED] tracking-tight leading-tight">
            Чем программа «Кадр» <br class="hidden sm:inline" />
            отличается от типовых курсов
          </h2>
        </div>
        <p class="text-[#A1A1A6] text-sm sm:text-base max-w-md leading-relaxed">
          Практический подход без воды: системное обучение полному циклу производства контента для работы на реальном рынке.
        </p>
      </div>

      <!-- 6 Advantages Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 lg:gap-8">
        <div 
          v-for="item in advantages" 
          :key="item.num"
          class="card-unslop p-7 sm:p-8 flex flex-col justify-between group hover:border-white/20 transition-colors"
        >
          <div>
            <!-- Top Row: Icon + Meta Number -->
            <div class="flex items-center justify-between mb-5">
              <div class="w-11 h-11 rounded-lg bg-[#242429] border border-white/[0.08] flex items-center justify-center text-[#E63946] group-hover:scale-105 transition-transform">
                <component :is="item.icon" class="w-5 h-5" />
              </div>
              <span class="font-mono text-xs text-[#71717A] tabular-nums">{{ item.num }}</span>
            </div>

            <!-- Tag -->
            <div class="text-[12px] font-medium text-[#E63946] mb-2.5">
              {{ item.tag }}
            </div>

            <!-- Title -->
            <h3 class="text-lg font-semibold text-[#EDEDED] mb-3 leading-snug">
              {{ item.title }}
            </h3>

            <!-- Description -->
            <p class="text-[#A1A1A6] text-xs sm:text-[13px] leading-[1.65]">
              {{ item.desc }}
            </p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
