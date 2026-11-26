<script setup>
import { ref } from 'vue'
import { Check, X, Users, Compass, Briefcase } from 'lucide-vue-next'

const activeTab = ref(0)

const segments = [
  {
    id: 'beginners',
    name: 'Новички и любители',
    age: '18–25 лет',
    icon: Compass,
    subtitle: 'Красивая съемка для личного блога и соцсетей',
    badge: 'С нуля без опыта',
    pains: [
      'Сложная терминология: экспотройка, битрейт, глубина резкости и цветовые профили',
      'Ощущение, что качественный кадр невозможен без дорогой студийной техники',
      'Плоская картинка без объема и пересвеченные кадры при ярком дневном свете'
    ],
    solutions: [
      'Пошаговые уроки на простых примерах и наглядных схемах',
      'Навыки работы с естественным светом и подручными отражателями',
      'Готовые пресеты для быстрой цветокоррекции на телефоне и компьютере'
    ],
    result: 'Уверенная съемка в ручном режиме, кинематографичный свет и стабильное качество кадров.'
  },
  {
    id: 'junior-pros',
    name: 'Начинающие авторы',
    age: '25–35 лет',
    icon: Users,
    subtitle: 'Выход на стабильный коммерческий доход и портфолио',
    badge: 'Первые заказы',
    pains: [
      'Разрозненные знания из бесплатных видеоуроков без четкой системы',
      'Сложности с ценообразованием и уверенностью при общении с заказчиками',
      'Отсутствие структурированного портфолио для демонстрации клиентам'
    ],
    solutions: [
      'Полный пайплайн: от предпродакшена до финального монтажа в DaVinci и Premiere',
      'Разбор реальных клиентских съемок, типовых смет и договоров',
      '5 разноплановых работ в портфолио, созданных под кураторством наставника'
    ],
    result: 'Готовое портфолио и системный навык выполнения коммерческих заказов от 30 000 ₽.'
  },
  {
    id: 'smm-marketing',
    name: 'Смежные специалисты',
    age: '30–45 лет',
    icon: Briefcase,
    subtitle: 'SMM-специалисты, продюсеры и маркетологи',
    badge: 'Рост чека',
    pains: [
      'Зависимость от сторонних операторов и постоянные срывы дедлайнов',
      'Потребность в быстром производстве качественного вертикального контента',
      'Необходимость повысить средний чек на ведение проектов'
    ],
    solutions: [
      'Техники оперативной съемки и быстрого монтажа Reels и промо-роликов',
      'Понимание визуальных трендов, работы со светом и динамики монтажа',
      'Отработанные сценарии съемки типового контента для брендов'
    ],
    result: 'Расширение перечня услуг и увеличение среднего чека за счет собственного видеопродакшена.'
  }
]
</script>

<template>
  <section id="audience" class="section-padding border-b border-white/[0.08]">
    <div class="container">
      <!-- Section Header (56px bottom margin) -->
      <div class="text-center max-w-2xl mx-auto mb-10 sm:mb-12">
        <div class="badge-status mb-4">
          <span>Целевая аудитория</span>
        </div>
        <h2 class="text-2xl sm:text-3xl lg:text-4xl font-semibold text-[#EDEDED] tracking-tight mb-4">
          Для кого разработана программа
        </h2>
        <p class="text-[#A1A1A6] text-sm sm:text-base leading-relaxed">
          Программа адаптирована под разные уровни стартовой подготовки и практические цели.
        </p>
      </div>

      <!-- Segment Selector Tabs (48px bottom margin) -->
      <div class="flex items-stretch justify-center gap-1.5 p-1.5 bg-[#18181B] border border-white/[0.08] rounded-xl max-w-2xl mx-auto mb-8 sm:mb-10">
        <button
          v-for="(seg, idx) in segments"
          :key="seg.id"
          @click="activeTab = idx"
          :class="[
            'flex-1 min-w-0 py-2.5 px-2 sm:px-4 rounded-lg text-xs sm:text-[13px] font-medium leading-tight text-center transition-colors flex items-center justify-center gap-2',
            activeTab === idx 
              ? 'bg-[#242429] text-[#EDEDED] shadow-sm' 
              : 'text-[#A1A1A6] hover:text-[#EDEDED]'
          ]"
        >
          <component :is="seg.icon" class="hidden sm:block w-4 h-4 flex-shrink-0" />
          <span>{{ seg.name }}</span>
        </button>
      </div>

      <!-- Active Segment Card (Generous 48px padding) -->
      <div class="card-unslop p-5 sm:p-8 lg:p-10 max-w-4xl mx-auto">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between pb-6 sm:pb-8 border-b border-white/[0.08] gap-4">
          <div>
            <div class="flex items-center gap-2.5 mb-3">
              <span class="badge-status text-[11px] py-0.5 px-2.5">{{ segments[activeTab].badge }}</span>
              <span class="text-xs text-[#71717A] font-mono">{{ segments[activeTab].age }}</span>
            </div>
            <h3 class="text-xl sm:text-2xl font-semibold text-[#EDEDED]">
              {{ segments[activeTab].name }}
            </h3>
            <p class="text-xs sm:text-sm text-[#A1A1A6] mt-2">
              {{ segments[activeTab].subtitle }}
            </p>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 sm:gap-6 my-6 sm:my-8">
          <!-- Pains -->
          <div class="bg-[#121214] p-5 sm:p-6 rounded-xl border border-white/[0.06]">
            <div class="text-xs font-medium text-[#E5484D] uppercase tracking-wider mb-4">
              Трудности на старте:
            </div>
            <ul class="space-y-3.5">
              <li 
                v-for="(pain, pIdx) in segments[activeTab].pains" 
                :key="pIdx"
                class="flex items-start gap-2.5 text-xs sm:text-[13px] text-[#A1A1A6] leading-relaxed"
              >
                <X class="w-4 h-4 text-[#E5484D] flex-shrink-0 mt-0.5" />
                <span>{{ pain }}</span>
              </li>
            </ul>
          </div>

          <!-- Solutions -->
          <div class="bg-[#121214] p-5 sm:p-6 rounded-xl border border-white/[0.06]">
            <div class="text-xs font-medium text-[#4CC38A] uppercase tracking-wider mb-4">
              Решение на курсе:
            </div>
            <ul class="space-y-3.5">
              <li 
                v-for="(sol, sIdx) in segments[activeTab].solutions" 
                :key="sIdx"
                class="flex items-start gap-2.5 text-xs sm:text-[13px] text-[#A1A1A6] leading-relaxed"
              >
                <Check class="w-4 h-4 text-[#4CC38A] flex-shrink-0 mt-0.5" />
                <span>{{ sol }}</span>
              </li>
            </ul>
          </div>
        </div>

        <!-- Outcome Banner (Generous padding) -->
        <div class="p-5 sm:p-6 rounded-xl bg-[#242429] border border-white/[0.08] flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
          <div>
            <div class="text-xs font-medium text-[#A1A1A6]">Практический результат модуля:</div>
            <div class="text-sm sm:text-base font-medium text-[#EDEDED] mt-1.5 leading-relaxed">
              {{ segments[activeTab].result }}
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
