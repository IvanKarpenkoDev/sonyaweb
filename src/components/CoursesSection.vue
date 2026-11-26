<script setup>
import { Check, ArrowRight } from 'lucide-vue-next'

const emit = defineEmits(['select-course'])

const courses = [
  {
    id: 'photo-base',
    badge: 'Базовый курс',
    isPopular: false,
    title: 'Фотография и свет',
    subtitle: 'Ручные настройки камеры и смартфона, основы композиции и цветокоррекция в Lightroom.',
    duration: '1.5 месяца • 6 модулей',
    price: 19900,
    oldPrice: 28500,
    installmentPrice: 1658,
    splitPrice: 4975,
    features: [
      '32 практических видеоурока в HD качестве',
      'Настройка камеры и телефона: ISO, выдержка, ГРИП',
      'Схемы естественного и студийного света',
      'Цветокоррекция в Adobe Lightroom',
      'Проверка практических заданий куратором',
      '2 законченных проекта в портфолио',
      'Доступ к материалам на 6 месяцев'
    ]
  },
  {
    id: 'pro-kadr',
    badge: 'Комплексная программа',
    isPopular: true,
    title: 'Кадр PRO: Полный цикл',
    subtitle: 'Сквозной курс 3 в 1: фотография, коммерческая видеосъемка, монтаж и работа с клиентами.',
    duration: '4 месяца • 16 модулей',
    price: 44900,
    oldPrice: 64000,
    installmentPrice: 3741,
    splitPrice: 11225,
    features: [
      'Все модули по фотографии, видео и свету',
      'Монтаж и грейдинг в DaVinci Resolve и Premiere Pro',
      'Саунд-дизайн, ритмика и динамические переходы',
      '5 готовых разноплановых кейсов в портфолио',
      'Еженедельные видеоразборы с наставником',
      'Блок коммерции: сметы, брифы и договоры',
      'Именной сертификат школы «Кадр»',
      'Бессрочный доступ к закрытому чату'
    ]
  },
  {
    id: 'video-maker',
    badge: 'Видеопроизводство',
    isPopular: false,
    title: 'Видеомейкер и монтаж',
    subtitle: 'Съемка рекламных роликов, Reels/Shorts, динамичный монтаж и кинематографичный цвет.',
    duration: '2.5 месяца • 10 модулей',
    price: 29900,
    oldPrice: 42000,
    installmentPrice: 2491,
    splitPrice: 7475,
    features: [
      '48 видеоуроков и подробных скринкастов',
      'Режиссура, сценарий и раскадровка',
      'Динамичные пролеты, свет и стабилизация',
      'Монтаж и саунд-дизайн в Premiere Pro',
      'Цветовые профили и работа с LUTs',
      '4 готовых коммерческих ролика в портфолио',
      'Доступ к материалам на 12 месяцев'
    ]
  }
]

const formatPrice = (num) => {
  return new Intl.NumberFormat('ru-RU').format(num) + ' ₽'
}
</script>

<template>
  <section id="courses" class="section-padding border-b border-white/[0.08]">
    <div class="container">
      <!-- Section Header (64-80px bottom margin) -->
      <div class="text-center max-w-2xl mx-auto mb-12 lg:mb-16">
        <div class="badge-status mb-4">
          <span>Программы и стоимость</span>
        </div>
        <h2 class="text-2xl sm:text-3xl lg:text-4xl font-semibold text-[#EDEDED] tracking-tight mb-4">
          Тарифы обучения
        </h2>
        <p class="text-[#A1A1A6] text-sm sm:text-base leading-relaxed">
          Выберите формат обучения. Доступна оплата через СБП, картами РФ, а также рассрочка 0% и оплата частями в Сплит и Долями.
        </p>
      </div>

      <!-- Course Cards (32px gap, 36px card padding) -->
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6 lg:gap-8 items-stretch">
        <div
          v-for="course in courses"
          :key="course.id"
          :class="[
            'card-unslop p-6 sm:p-8 flex flex-col justify-between relative transition-colors',
            course.isPopular 
              ? 'bg-[#1E1E22] border-white/20' 
              : 'bg-[#18181B] border-white/[0.08]'
          ]"
        >
          <div>
            <!-- Top Badge Row (16px bottom margin) -->
            <div class="flex items-center justify-between gap-3 mb-5">
              <span 
                :class="[
                  'text-[11px] font-medium px-2.5 py-1 rounded whitespace-nowrap',
                  course.isPopular ? 'bg-[#E63946] text-white' : 'bg-white/[0.06] text-[#A1A1A6]'
                ]"
              >
                {{ course.badge }}
              </span>
              <span class="text-xs text-[#71717A] text-right">{{ course.duration }}</span>
            </div>

            <!-- Title (12px bottom margin) -->
            <h3 class="text-xl sm:text-2xl font-semibold text-[#EDEDED] mb-3 leading-snug">
              {{ course.title }}
            </h3>

            <!-- Subtitle (24px bottom margin) -->
            <p class="text-xs sm:text-[13px] text-[#A1A1A6] leading-relaxed mb-6">
              {{ course.subtitle }}
            </p>

            <!-- Price Block (24px padding inside) -->
            <div class="py-5 sm:py-6 border-y border-white/[0.08] mb-6 sm:mb-8 space-y-2">
              <div class="flex flex-wrap items-baseline gap-x-3 gap-y-1 pb-1">
                <span class="text-2xl sm:text-3xl font-semibold text-[#EDEDED] tabular-nums">
                  {{ formatPrice(course.price) }}
                </span>
                <span class="text-xs text-[#71717A] line-through tabular-nums">
                  {{ formatPrice(course.oldPrice) }}
                </span>
              </div>
              
              <div class="text-xs text-[#A1A1A6] flex items-center justify-between gap-3">
                <span>Рассрочка 0%:</span>
                <span class="text-[#EDEDED] font-mono tabular-nums">от {{ formatPrice(course.installmentPrice) }} / мес</span>
              </div>
              <div class="text-xs text-[#71717A] flex items-center justify-between gap-3">
                <span>Долями / Сплит:</span>
                <span class="text-[#A1A1A6] font-mono tabular-nums">по {{ formatPrice(course.splitPrice) }} × 4</span>
              </div>
            </div>

            <!-- Features List (14px gap between items) -->
            <div class="space-y-3 mb-8">
              <div class="text-[11px] font-medium text-[#71717A] uppercase tracking-wider pb-1">Содержание программы:</div>
              <div 
                v-for="(f, fIdx) in course.features" 
                :key="fIdx"
                class="flex items-start gap-3 text-xs sm:text-[13px] text-[#A1A1A6] leading-relaxed"
              >
                <Check class="w-4 h-4 text-[#E63946] flex-shrink-0 mt-0.5" />
                <span>{{ f }}</span>
              </div>
            </div>
          </div>

          <!-- Actions (24px top padding, 44px button height) -->
          <div class="space-y-2 pt-6 border-t border-white/[0.08]">
            <button
              @click="emit('select-course', course, 'full')"
              :class="[
                'btn w-full text-[13px]',
                course.isPopular ? 'btn-primary' : 'btn-secondary'
              ]"
            >
              <span>Записаться (СБП, Карта)</span>
              <ArrowRight class="w-4 h-4" />
            </button>

            <button
              @click="emit('select-course', course, 'split')"
              class="w-full py-2.5 text-xs text-[#A1A1A6] hover:text-[#EDEDED] transition-colors text-center"
            >
              Оплата частями от {{ formatPrice(course.installmentPrice) }}/мес
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
