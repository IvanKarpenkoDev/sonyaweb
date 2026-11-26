<script setup>
import { ref } from 'vue'
import { 
  X, 
  Play, 
  Pause, 
  Volume2, 
  Maximize, 
  Check, 
  FileText, 
  Download, 
  Upload, 
  Lock,
  BookOpen
} from 'lucide-vue-next'

const props = defineProps({
  isOpen: Boolean
})

const emit = defineEmits(['close'])

const isPlaying = ref(false)
const progress = ref(35)
const playbackSpeed = ref('1.0x')
const homeworkText = ref('')
const homeworkFiles = ref([])
const isSubmitted = ref(false)

const lessons = [
  { id: 1, title: '1. Экспотройка: ISO, выдержка, диафрагма и ГРИП', duration: '24:15', isCompleted: true, isCurrent: true, isLocked: false },
  { id: 2, title: '2. Схемы естественного света: золотой и синий час', duration: '31:40', isCompleted: false, isCurrent: false, isLocked: false },
  { id: 3, title: '3. Композиция кадра: золотое сечение и фрейминг', duration: '28:10', isCompleted: false, isCurrent: false, isLocked: false },
  { id: 4, title: '4. Цветокоррекция в Lightroom и DaVinci с нуля', duration: '45:00', isCompleted: false, isCurrent: false, isLocked: true },
  { id: 5, title: '5. Съемка динамичных видео и стабилизация', duration: '38:20', isCompleted: false, isCurrent: false, isLocked: true },
  { id: 6, title: '6. Монтаж, склейки и саунд-дизайн', duration: '52:10', isCompleted: false, isCurrent: false, isLocked: true }
]

const togglePlay = () => {
  isPlaying.value = !isPlaying.value
}

const changeSpeed = () => {
  if (playbackSpeed.value === '1.0x') playbackSpeed.value = '1.25x'
  else if (playbackSpeed.value === '1.25x') playbackSpeed.value = '1.5x'
  else playbackSpeed.value = '1.0x'
}

const submitHomework = () => {
  if (!homeworkText.value && homeworkFiles.value.length === 0) {
    homeworkText.value = 'Выполнил задание по настройке экспозиции: выдержка 1/250s, ISO 200, F/2.0. Снимки прикреплены.'
  }
  isSubmitted.value = true
}

const addMockFile = () => {
  homeworkFiles.value.push({
    name: `Снимок_экспозиция_${homeworkFiles.value.length + 1}.RAW`,
    size: '24.5 МБ'
  })
}
</script>

<template>
  <div v-if="isOpen" class="modal-overlay fade-in">
    <div class="modal-wrapper" @click.self="emit('close')">
      <div class="modal-panel max-w-4xl max-h-[calc(100dvh-32px)] sm:max-h-[90vh] flex flex-col">
      
        <!-- LMS Top Bar -->
        <div class="modal-header flex-shrink-0">
          <div class="flex items-center gap-3 min-w-0">
            <div class="w-9 h-9 flex-shrink-0 rounded-lg bg-[#242429] border border-white/[0.08] text-[#EDEDED] flex items-center justify-center font-medium text-xs">
              К
            </div>
            <div class="min-w-0">
              <div class="flex items-center gap-2 flex-wrap">
                <h3 class="text-sm font-semibold text-[#EDEDED]">Кабинет студента</h3>
                <span class="badge-status text-[11px] py-0.5 px-2">Поток #12</span>
              </div>
              <p class="text-xs text-[#71717A] mt-1 truncate">Курс: «Кадр PRO: Полный цикл производства»</p>
            </div>
          </div>

          <button @click="emit('close')" class="modal-close" aria-label="Закрыть">
            <X class="w-4 h-4" />
          </button>
        </div>

        <!-- LMS Body: Scrollable -->
        <div class="modal-body flex-1 overflow-y-auto space-y-6 sm:space-y-8">
        
          <!-- Video & Modules Grid -->
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          
            <!-- Left: Video Player (8 cols) -->
            <div class="lg:col-span-8 space-y-4">
              <div class="relative aspect-video rounded-xl overflow-hidden bg-black border border-white/[0.08] flex flex-col justify-between">
              
                <img 
                  src="/assets/image1.jpeg" 
                  alt="Урок 1" 
                  class="absolute inset-0 w-full h-full object-cover opacity-80"
                />

                <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-transparent to-black/40 pointer-events-none"></div>

                <!-- Top Bar -->
                <div class="relative z-10 p-3.5 flex items-center justify-between text-xs text-[#EDEDED]">
                  <span class="font-mono text-xs">Урок 1: Экспозиция и ГРИП</span>
                  <span class="bg-black/60 px-2 py-0.5 rounded text-[11px] text-[#A1A1A6] font-mono">1080p 60fps</span>
                </div>

                <!-- Play Button -->
                <div class="relative z-10 self-center">
                  <button 
                    @click="togglePlay"
                    class="w-12 h-12 rounded-full bg-[#18181B]/90 border border-white/20 text-[#EDEDED] flex items-center justify-center hover:bg-[#242429] transition-colors"
                  >
                    <component :is="isPlaying ? Pause : Play" class="w-5 h-5 fill-current ml-0.5" />
                  </button>
                </div>

                <!-- Bottom Bar Controls -->
                <div class="relative z-10 p-3.5 space-y-2">
                  <div class="w-full bg-white/20 h-1.5 rounded-full overflow-hidden cursor-pointer">
                    <div 
                      class="bg-[#E63946] h-full rounded-full"
                      :style="{ width: `${progress}%` }"
                    ></div>
                  </div>

                  <div class="flex items-center justify-between text-xs text-[#EDEDED]">
                    <div class="flex items-center gap-3">
                      <button @click="togglePlay" class="text-[#A1A1A6] hover:text-[#EDEDED]">
                        <component :is="isPlaying ? Pause : Play" class="w-4 h-4" />
                      </button>
                      <span class="font-mono text-[11px] text-[#A1A1A6]">08:42 / 24:15</span>
                      <button class="text-[#A1A1A6] hover:text-[#EDEDED]">
                        <Volume2 class="w-4 h-4" />
                      </button>
                    </div>

                    <div class="flex items-center gap-2">
                      <button 
                        @click="changeSpeed" 
                        class="px-2 py-0.5 rounded bg-white/[0.08] font-mono text-[11px]"
                      >
                        {{ playbackSpeed }}
                      </button>
                      <button class="text-[#A1A1A6] hover:text-[#EDEDED]">
                        <Maximize class="w-4 h-4" />
                      </button>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Lesson Info Card -->
              <div class="bg-[#141416] border border-white/[0.08] rounded-xl p-4 sm:p-5 space-y-2">
                <div class="flex flex-wrap items-center justify-between gap-x-4 gap-y-1 text-xs text-[#71717A] pb-1">
                  <span>Модуль 1. Основы камеры</span>
                  <span>Куратор: София Полишкина</span>
                </div>
                <h4 class="text-sm sm:text-base font-semibold text-[#EDEDED]">
                  Урок 1: Треугольник экспозиции и глубина резкости
                </h4>
                <p class="text-xs sm:text-[13px] text-[#A1A1A6] leading-relaxed">
                  Разбираем физику формирования кадра: светочувствительность матрицы (ISO), выдержку и диафрагму. Как контролировать резкость и боке без паразитных шумов.
                </p>

                <!-- Downloadable Materials -->
                <div class="mt-4! pt-4 border-t border-white/[0.06] flex items-center gap-2 flex-wrap">
                  <span class="text-xs text-[#71717A] flex items-center gap-1.5 mr-1">
                    <BookOpen class="w-3.5 h-3.5 text-[#E63946]" />
                    <span>Материалы:</span>
                  </span>
                  <button class="bg-[#242429] hover:bg-[#2A2A30] text-[#EDEDED] border border-white/[0.08] px-3 py-1.5 rounded-lg text-xs flex items-center gap-2 transition-colors">
                    <FileText class="w-3.5 h-3.5 text-[#A1A1A6]" />
                    <span>Экспотройка.pdf (3.4 MB)</span>
                    <Download class="w-3.5 h-3.5 text-[#71717A]" />
                  </button>
                  <button class="bg-[#242429] hover:bg-[#2A2A30] text-[#EDEDED] border border-white/[0.08] px-3 py-1.5 rounded-lg text-xs flex items-center gap-2 transition-colors">
                    <Download class="w-3.5 h-3.5 text-[#A1A1A6]" />
                    <span>Пакет_LUTs_KADR.zip (14.2 MB)</span>
                  </button>
                </div>
              </div>
            </div>

            <!-- Right: Playlist (4 cols) -->
            <div class="lg:col-span-4">
              <div class="bg-[#141416] border border-white/[0.08] rounded-xl p-4 sm:p-5">
                <div class="flex items-center justify-between text-xs text-[#EDEDED] mb-3 font-medium">
                  <span>Уроки модуля</span>
                  <span class="font-mono text-[#71717A]">1 / 6</span>
                </div>

                <!-- Progress bar -->
                <div class="w-full bg-white/[0.08] h-1.5 rounded-full overflow-hidden mb-4">
                  <div class="bg-[#E63946] h-full rounded-full w-[16%]"></div>
                </div>

                <!-- Lesson list -->
                <div class="space-y-1.5">
                  <div 
                    v-for="item in lessons"
                    :key="item.id"
                    :class="[
                      'p-2.5 rounded-lg text-xs flex items-center justify-between transition-colors cursor-pointer',
                      item.isCurrent 
                        ? 'bg-[#242429] text-[#EDEDED] font-medium' 
                        : item.isLocked 
                          ? 'text-[#71717A] opacity-60' 
                          : 'text-[#A1A1A6] hover:bg-white/[0.04]'
                    ]"
                  >
                    <div class="flex items-center gap-2.5 truncate pr-2">
                      <component 
                        :is="item.isCompleted ? Check : (item.isLocked ? Lock : Play)" 
                        :class="['w-3.5 h-3.5 flex-shrink-0', item.isCompleted ? 'text-[#4CC38A]' : (item.isCurrent ? 'text-[#E63946]' : 'text-[#71717A]')]" 
                      />
                      <span class="truncate">{{ item.title }}</span>
                    </div>
                    <span class="text-[10px] font-mono text-[#71717A] flex-shrink-0">{{ item.duration }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Homework Module (Spacious padding) -->
          <div class="bg-[#141416] border border-white/[0.08] rounded-xl p-4 sm:p-6 space-y-4">
            <div class="flex items-start justify-between gap-4">
              <div>
                <h4 class="text-sm sm:text-base font-semibold text-[#EDEDED]">Практическое задание №1</h4>
                <p class="text-xs text-[#71717A] mt-1">Срок проверки куратором: до 24 часов</p>
              </div>

              <span 
                :class="[
                  'text-xs px-2.5 py-1 rounded-md font-mono whitespace-nowrap flex-shrink-0',
                  isSubmitted ? 'bg-[#4CC38A]/10 text-[#4CC38A]' : 'bg-white/[0.06] text-[#A1A1A6]'
                ]"
              >
                {{ isSubmitted ? 'На проверке' : 'Требует сдачи' }}
              </span>
            </div>

            <div class="p-4 rounded-lg bg-[#18181B] border border-white/[0.06] text-xs text-[#A1A1A6] space-y-1.5 leading-relaxed">
              <div class="text-[#EDEDED] font-medium">ТЗ к заданию:</div>
              <p>1. Сделайте 3 снимка одного объекта на открытой, средней и закрытой диафрагме.</p>
              <p>2. Укажите в комментарии: ISO, выдержку, диафрагму и фокусное расстояние.</p>
            </div>

            <div v-if="isSubmitted" class="p-4 rounded-lg bg-[#18181B] border border-[#4CC38A]/30 text-xs text-[#4CC38A] flex items-center gap-2.5">
              <Check class="w-4 h-4 flex-shrink-0" />
              <span>Работа отправлена куратору. Ответ и видеоразбор появятся в этом блоке.</span>
            </div>

            <div v-if="!isSubmitted" class="space-y-4">
              <textarea 
                v-model="homeworkText"
                rows="3"
                placeholder="Параметры съемки: Sony A7 IV, 35mm F/1.8. Снимок 1: F/1.8, ISO 100, 1/400s..."
                class="field-input bg-[#18181B]"
              ></textarea>

              <div v-if="homeworkFiles.length > 0" class="flex flex-wrap gap-2">
                <div 
                  v-for="(f, i) in homeworkFiles" 
                  :key="i"
                  class="bg-[#242429] border border-white/[0.08] px-3 py-1.5 rounded-lg text-xs text-[#A1A1A6] flex items-center gap-2"
                >
                  <span>{{ f.name }}</span>
                  <button @click="homeworkFiles.splice(i, 1)" class="text-[#71717A] hover:text-white">×</button>
                </div>
              </div>

              <div class="flex flex-col sm:flex-row gap-3">
                <button 
                  @click="addMockFile"
                  class="btn btn-secondary h-10 px-4 text-[13px]"
                >
                  <Upload class="w-3.5 h-3.5 text-[#A1A1A6]" />
                  <span>Прикрепить файл</span>
                </button>

                <button 
                  @click="submitHomework"
                  class="btn btn-primary h-10 px-5 text-[13px]"
                >
                  <span>Отправить куратору</span>
                </button>
              </div>
            </div>
          </div>

        </div>

        <!-- Footer -->
        <div class="modal-footer flex-shrink-0 flex items-center justify-between gap-4 text-xs text-[#71717A]">
          <span>Школа «Кадр» • Учебный интерфейс</span>
          <button @click="emit('close')" class="hover:text-[#EDEDED] transition-colors">Закрыть кабинет</button>
        </div>

      </div>
    </div>
  </div>
</template>
