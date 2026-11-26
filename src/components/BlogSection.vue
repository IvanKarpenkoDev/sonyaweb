<script setup>
import { ref, watch } from 'vue'
import { Clock, ArrowRight, X } from 'lucide-vue-next'

const selectedArticle = ref(null)

watch(selectedArticle, (article) => {
  document.body.style.overflow = article ? 'hidden' : ''
})

const articles = [
  {
    id: 1,
    title: 'Топ-5 ошибок начинающего фотографа при съемке',
    tag: 'Съемка',
    readTime: '4 мин',
    image: '/assets/image11.jpeg',
    summary: 'Почему снимки получаются нерезкими, как не задирать ISO и почему авто-баланс белого искажает тон кожи.',
    fullContent: `
      <h3>1. Съемка в автоматическом режиме</h3>
      <p>Автоматика камеры усредняет экспозицию сцены до 18% серого. Из-за этого яркий белый фон становится грязно-серым, а ночные кадры зашумляются. Полный ручной режим (M) дает предсказуемый результат в серии кадров.</p>
      
      <h3>2. Завышение ISO вместо настройки экспозиции</h3>
      <p>Компенсировать нехватку света высоким ISO (3200+) стоит только в крайнем случае. Сначала проверьте возможность открыть диафрагму или увеличить выдержку со штативом.</p>

      <h3>3. Неверная точка фокусировки</h3>
      <p>При портретной съемке на открытой диафрагме (F/1.4–F/2.0) фокусная точка должна находиться строго на ближнем глазе модели.</p>

      <h3>4. Прямой жесткий свет встроенной вспышки</h3>
      <p>Вспышка «в лоб» уплощает рельеф лица. Используйте боковой свет от окна или отражатель для формирования объема.</p>
    `
  },
  {
    id: 2,
    title: 'Схема объемного света из одного источника и окна',
    tag: 'Свет',
    readTime: '5 мин',
    image: '/assets/image2.jpeg',
    summary: 'Пошаговый алгоритм: как сформировать светотеневой рисунок Рембрандта без аренды студийного павильона.',
    fullContent: `
      <h3>Классический светотеневой рисунок</h3>
      <p>Свет Рембрандта характеризуется аккуратным световым треугольником на теневой стороне лица. Источник света размещается под углом 45 градусов относительно оси съемки и слегка сверху.</p>

      <h3>Естественный свет из окна</h3>
      <p>Окно работает как софтбокс большой площади. Тонкий белый тюль рассеивает прямые солнечные лучи и создает мягкие полутона на коже.</p>

      <h3>Отражатель из подручных материалов</h3>
      <p>Лист белого матового пенопласта со стороны теней подсвечивает темные участки без появления паразитных бликов.</p>
    `
  },
  {
    id: 3,
    title: 'DaVinci Resolve vs Premiere Pro в 2026 году',
    tag: 'Монтаж',
    readTime: '6 мин',
    image: '/assets/image12.jpeg',
    summary: 'Практическое сравнение инструментов для монтажа, цветокоррекции, саунд-дизайна и стабильности работы.',
    fullContent: `
      <h3>Преимущества DaVinci Resolve</h3>
      <p>Узловая система (Nodes) в DaVinci остается мировым индустриальным стандартом киногрейдинга. Встроенный звуковой модуль Fairlight закрывает задачи сведения звука без экспорта в сторонний софт.</p>

      <h3>Когда оптимален Adobe Premiere Pro</h3>
      <p>Premiere Pro удобен для потокового монтажа коротких вертикальных видео благодаря оперативной синхронизации с Photoshop и After Effects.</p>

      <h3>Подход в курсе «Кадр»</h3>
      <p>Студенты осваивают обе программы: быструю сборку и склейку проекта в Premiere и чистовую цветокоррекцию в DaVinci.</p>
    `
  }
]
</script>

<template>
  <section id="blog" class="section-padding border-b border-white/[0.08]">
    <div class="container">
      <!-- Section Header (64-80px bottom margin) -->
      <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 lg:mb-16 gap-6">
        <div>
          <div class="badge-status mb-4">
            <span>База знаний</span>
          </div>
          <h2 class="text-2xl sm:text-3xl lg:text-4xl font-semibold text-[#EDEDED] tracking-tight leading-tight">
            Практические статьи и разборы
          </h2>
        </div>
        <p class="text-[#A1A1A6] text-sm sm:text-base max-w-md leading-relaxed">
          Методические материалы от преподавателей школы по технике съемки, экспозиции и монтажу.
        </p>
      </div>

      <!-- Articles Grid (32px gap, 28px card padding) -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 lg:gap-8">
        <div 
          v-for="post in articles" 
          :key="post.id"
          class="card-unslop flex flex-col justify-between overflow-hidden group cursor-pointer"
          @click="selectedArticle = post"
        >
          <!-- Image Banner -->
          <div class="relative w-full aspect-[16/10] overflow-hidden bg-[#121214]">
            <img 
              :src="post.image" 
              :alt="post.title"
              class="w-full h-full object-cover filter contrast-105"
            />
            
            <div class="absolute bottom-3 left-3 right-3 flex items-center justify-between text-[11px] text-[#EDEDED]">
              <span class="bg-black/75 backdrop-blur-sm px-2.5 py-1 rounded text-[11px] text-[#EDEDED] border border-white/[0.08]">
                {{ post.tag }}
              </span>
              <span class="bg-black/75 backdrop-blur-sm px-2.5 py-1 rounded text-[11px] font-mono text-[#A1A1A6] border border-white/[0.08] flex items-center gap-1.5">
                <Clock class="w-3 h-3" />
                {{ post.readTime }}
              </span>
            </div>
          </div>

          <!-- Body (28px padding) -->
          <div class="p-6 sm:p-7 flex-1 flex flex-col justify-between">
            <div>
              <h3 class="text-base sm:text-lg font-semibold text-[#EDEDED] mb-3 leading-snug group-hover:text-white transition-colors">
                {{ post.title }}
              </h3>
              <p class="text-xs sm:text-[13px] text-[#A1A1A6] leading-[1.65] mb-6">
                {{ post.summary }}
              </p>
            </div>

            <div class="pt-4 border-t border-white/[0.06] flex items-center justify-between text-xs text-[#A1A1A6] group-hover:text-[#EDEDED] transition-colors">
              <span>Читать материал</span>
              <ArrowRight class="w-3.5 h-3.5" />
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Article Reader Modal (Quiet chrome, generous padding) -->
    <div v-if="selectedArticle" class="modal-overlay fade-in">
      <div class="modal-wrapper" @click.self="selectedArticle = null">
        <div class="modal-panel max-w-xl max-h-[calc(100dvh-32px)] sm:max-h-[85vh] flex flex-col">
          <div class="modal-header flex-shrink-0">
            <div class="flex items-center gap-2">
              <span class="badge-status">{{ selectedArticle.tag }}</span>
              <span class="text-xs font-mono text-[#71717A] flex items-center gap-1.5">
                <Clock class="w-3 h-3" />
                {{ selectedArticle.readTime }}
              </span>
            </div>
            <button @click="selectedArticle = null" class="modal-close" aria-label="Закрыть">
              <X class="w-4 h-4" />
            </button>
          </div>

          <div class="modal-body sm:px-8 sm:py-7 overflow-y-auto">
            <h2 class="text-xl sm:text-2xl font-semibold text-[#EDEDED] leading-snug mb-2">{{ selectedArticle.title }}</h2>
            <div v-html="selectedArticle.fullContent" class="article-content"></div>
          </div>

          <div class="modal-footer flex-shrink-0 flex justify-end">
            <button @click="selectedArticle = null" class="btn btn-secondary h-10 px-5 text-[13px]">
              Закрыть
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.article-content :deep(h3) {
  color: #EDEDED;
  font-size: 1rem;
  font-weight: 600;
  margin-top: 1.5rem;
  margin-bottom: 0.5rem;
}
.article-content :deep(p) {
  color: #A1A1A6;
  font-size: 0.875rem;
  line-height: 1.7;
}
</style>
