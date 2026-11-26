<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { Play, Check, ArrowRight } from 'lucide-vue-next'

const emit = defineEmits(['open-trial', 'scroll-to-courses'])

const timecode = ref('00:01:24:18')
let frame = 18
let seconds = 24
let minutes = 1
let interval = null

onMounted(() => {
  interval = setInterval(() => {
    frame++
    if (frame >= 25) {
      frame = 0
      seconds++
      if (seconds >= 60) {
        seconds = 0
        minutes++
      }
    }
    const mm = String(minutes).padStart(2, '0')
    const ss = String(seconds).padStart(2, '0')
    const ff = String(frame).padStart(2, '0')
    timecode.value = `00:${mm}:${ss}:${ff}`
  }, 40)
})

onUnmounted(() => {
  if (interval) clearInterval(interval)
})
</script>

<template>
  <section class="relative pt-16 sm:pt-20 lg:pt-24 pb-20 lg:pb-28 border-b border-white/[0.08]">
    <div class="container">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
        <!-- Left Column: Content & Pitch (7 cols) -->
        <div class="lg:col-span-7 flex flex-col items-start">
          
          <!-- Badges (28px bottom margin) -->
          <div class="flex items-center gap-3 mb-7 flex-wrap">
            <div class="badge-rec">
              <span class="rec-dot"></span>
              <span>REC {{ timecode }}</span>
            </div>
            <span class="badge-status">
              Поток #12 • Старт 1 декабря
            </span>
          </div>

          <!-- Main Title (24px bottom margin, 1.2 line height) -->
          <h1 class="text-3xl sm:text-4xl lg:text-[42px] font-semibold text-[#EDEDED] leading-[1.22] mb-6 tracking-tight">
            Обучение фото- и видеопроизводству от базовых настроек до коммерческих съемок
          </h1>

          <!-- Subtitle (28px bottom margin) -->
          <p class="text-base text-[#A1A1A6] max-w-xl leading-[1.65] mb-8">
            Онлайн-школа «Кадр». Единая программа объединяет композицию, работу со светом, съемку на камеру или смартфон и чистовой монтаж в DaVinci Resolve и Premiere Pro.
          </p>

          <!-- 4 Bullet points (32px bottom margin) -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-x-8 gap-y-3.5 w-full mb-10 text-[13px] text-[#EDEDED]">
            <div class="flex items-center gap-3">
              <Check class="w-4 h-4 text-[#E63946] flex-shrink-0" />
              <span>Фотография, видео и монтаж в одном курсе</span>
            </div>
            <div class="flex items-center gap-3">
              <Check class="w-4 h-4 text-[#E63946] flex-shrink-0" />
              <span>Съемка на беззеркалку или смартфон</span>
            </div>
            <div class="flex items-center gap-3">
              <Check class="w-4 h-4 text-[#E63946] flex-shrink-0" />
              <span>5 законченных работ в портфолио</span>
            </div>
            <div class="flex items-center gap-3">
              <Check class="w-4 h-4 text-[#E63946] flex-shrink-0" />
              <span>Оплата частями без переплат и скрытых комиссий</span>
            </div>
          </div>

          <!-- Action Buttons (36px bottom margin) -->
          <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-3.5 w-full sm:w-auto mb-10">
            <button 
              @click="emit('scroll-to-courses')"
              class="btn btn-primary h-11 px-7 text-sm font-medium"
            >
              <span>Выбрать программу</span>
              <ArrowRight class="w-4 h-4 ml-1" />
            </button>

            <button 
              @click="emit('open-trial')"
              class="btn btn-secondary h-11 px-6 text-sm font-medium"
            >
              <span>Бесплатный вводный урок</span>
            </button>
          </div>

          <!-- Structured Stats Card Box -->
          <div class="w-full bg-[#18181B] border border-white/[0.08] rounded-xl p-5 sm:p-6 grid grid-cols-3 gap-6 text-left">
            <div>
              <div class="font-mono text-2xl sm:text-3xl font-semibold text-[#EDEDED] tabular-nums mb-1">1 240</div>
              <div class="text-xs text-[#A1A1A6]">Выпускников школы</div>
            </div>
            <div>
              <div class="font-mono text-2xl sm:text-3xl font-semibold text-[#EDEDED] tabular-nums mb-1">94%</div>
              <div class="text-xs text-[#A1A1A6]">Взяли первые заказы</div>
            </div>
            <div>
              <div class="font-mono text-2xl sm:text-3xl font-semibold text-[#EDEDED] tabular-nums mb-1">16</div>
              <div class="text-xs text-[#A1A1A6]">Практических модулей</div>
            </div>
          </div>

        </div>

        <!-- Right Column: Visual Moment (5 cols) -->
        <div class="lg:col-span-5 w-full flex justify-center lg:justify-end">
          <div class="card-unslop p-3 bg-[#18181B] border border-white/[0.08] rounded-[14px] w-full max-w-[460px] shadow-xl">
            
            <div class="relative w-full aspect-[4/5] rounded-[10px] overflow-hidden bg-[#121214]">
              
              <!-- Camera HUD Overlays -->
              <div class="absolute inset-3 pointer-events-none z-20 flex flex-col justify-between text-[11px] font-mono text-[#EDEDED]">
                <!-- Top HUD -->
                <div class="flex items-center justify-between bg-black/60 backdrop-blur-sm px-3 py-1.5 rounded-md border border-white/[0.08]">
                  <div class="flex items-center gap-2">
                    <span class="w-1.5 h-1.5 rounded-full bg-[#E63946]"></span>
                    <span>4K 60FPS</span>
                  </div>
                  <span class="text-[#A1A1A6]">ISO 400</span>
                  <span class="text-[#A1A1A6]">F/1.8</span>
                  <span class="text-[#A1A1A6]">1/250s</span>
                  <span class="text-[#EDEDED]">S-LOG3</span>
                </div>

                <!-- Center Crosshairs -->
                <div class="self-center flex items-center justify-center relative w-12 h-12 opacity-80">
                  <div class="w-8 h-8 border border-white/40 rounded-full flex items-center justify-center">
                    <div class="w-1.5 h-1.5 bg-[#E63946] rounded-full"></div>
                  </div>
                  <div class="absolute w-full h-[1px] bg-white/30"></div>
                  <div class="absolute h-full w-[1px] bg-white/30"></div>
                </div>

                <!-- Bottom HUD -->
                <div class="flex items-center justify-between bg-black/60 backdrop-blur-sm px-3 py-1.5 rounded-md border border-white/[0.08]">
                  <span class="text-[#E63946]">● REC {{ timecode }}</span>
                  <span class="text-[#A1A1A6]">LUT: KADR-CINEMA</span>
                  <span class="text-[#A1A1A6]">BAT 98%</span>
                </div>
              </div>

              <!-- Real Photo Asset from Presentation -->
              <img 
                src="/assets/image1.jpeg" 
                alt="Практика на курсе фото и видеосъемки"
                class="w-full h-full object-cover filter contrast-105"
              />

              <!-- Bottom caption overlay -->
              <div class="absolute bottom-3 left-3 right-3 z-20 bg-black/75 backdrop-blur-sm p-3 rounded-md border border-white/[0.08] flex items-center justify-between">
                <div>
                  <div class="text-[11px] text-[#A1A1A6]">Учебный проект модуля:</div>
                  <div class="text-[13px] font-medium text-[#EDEDED]">Студийный свет и цветокоррекция</div>
                </div>
                <button 
                  @click="emit('open-trial')" 
                  class="w-8 h-8 rounded-md bg-[#242429] border border-white/[0.08] flex items-center justify-center text-[#EDEDED] hover:bg-[#E63946] hover:text-white transition-colors"
                  title="Смотреть фрагмент урока"
                >
                  <Play class="w-3.5 h-3.5 fill-current ml-0.5" />
                </button>
              </div>

            </div>

          </div>
        </div>
      </div>
    </div>
  </section>
</template>
