<script setup>
import { ref } from 'vue'
import { SlidersHorizontal } from 'lucide-vue-next'

const sliderPosition = ref(50)
const isDragging = ref(false)
const containerRef = ref(null)

const activePreset = ref(0)
const presets = [
  {
    name: 'Киногрейдинг DaVinci',
    beforeLabel: 'S-Log3 исходник',
    afterLabel: 'Цветокоррекция',
    image: '/assets/image13.jpg',
    filterBefore: 'grayscale(35%) contrast(80%) brightness(105%) saturate(65%)',
    filterAfter: 'contrast(120%) saturate(125%) brightness(100%)'
  },
  {
    name: 'Студийный портрет',
    beforeLabel: 'Сырой RAW',
    afterLabel: 'Ретушь и свет',
    image: '/assets/image2.jpeg',
    filterBefore: 'contrast(85%) brightness(110%) saturate(75%)',
    filterAfter: 'contrast(125%) saturate(115%) brightness(95%)'
  },
  {
    name: 'Реклама и глянец',
    beforeLabel: 'Без обработки',
    afterLabel: 'Чистовой кадр',
    image: '/assets/image9.jpeg',
    filterBefore: 'contrast(85%) saturate(75%) brightness(105%)',
    filterAfter: 'contrast(135%) saturate(130%) brightness(100%)'
  }
]

const updateSlider = (clientX) => {
  if (!containerRef.value) return
  const rect = containerRef.value.getBoundingClientRect()
  const x = clientX - rect.left
  let percentage = (x / rect.width) * 100
  if (percentage < 0) percentage = 0
  if (percentage > 100) percentage = 100
  sliderPosition.value = percentage
}

const onMouseDown = (e) => {
  isDragging.value = true
  updateSlider(e.clientX)
  window.addEventListener('mousemove', onMouseMove)
  window.addEventListener('mouseup', onMouseUp)
}

const onMouseMove = (e) => {
  if (!isDragging.value) return
  updateSlider(e.clientX)
}

const onMouseUp = () => {
  isDragging.value = false
  window.removeEventListener('mousemove', onMouseMove)
  window.removeEventListener('mouseup', onMouseUp)
}

const onTouchMove = (e) => {
  if (e.touches && e.touches[0]) {
    updateSlider(e.touches[0].clientX)
  }
}
</script>

<template>
  <section id="before-after" class="section-padding border-b border-white/[0.08]">
    <div class="container">
      <!-- Section Header (48px bottom margin) -->
      <div class="text-center max-w-2xl mx-auto mb-10 sm:mb-12">
        <div class="badge-status mb-4">
          <span>Практика обработки</span>
        </div>
        <h2 class="text-2xl sm:text-3xl lg:text-4xl font-semibold text-[#EDEDED] tracking-tight mb-4">
          Примеры работы с цветом и светом
        </h2>
        <p class="text-[#A1A1A6] text-sm sm:text-base leading-relaxed">
          Перемещайте разделитель для сравнения сырого материала с камеры и результата чистовой обработки.
        </p>
      </div>

      <!-- Presets Selector (48px bottom margin) -->
      <div class="flex items-center justify-center gap-2 sm:gap-3 mb-8 sm:mb-10 flex-wrap">
        <button
          v-for="(p, idx) in presets"
          :key="idx"
          @click="activePreset = idx; sliderPosition = 50"
          :class="[
            'px-4 sm:px-5 py-2.5 rounded-lg text-xs sm:text-[13px] font-medium transition-colors border',
            activePreset === idx
              ? 'bg-[#242429] text-[#EDEDED] border-white/20'
              : 'bg-[#18181B] text-[#A1A1A6] border-white/[0.08] hover:text-[#EDEDED]'
          ]"
        >
          {{ p.name }}
        </button>
      </div>

      <!-- Interactive Slider Box (Spacious 16px radius, calm spacing) -->
      <div class="max-w-4xl mx-auto">
        <div 
          ref="containerRef"
          class="relative w-full aspect-[16/10] sm:aspect-[16/9] rounded-xl sm:rounded-2xl overflow-hidden border border-white/[0.08] select-none cursor-ew-resize bg-[#121214]"
          @mousedown="onMouseDown"
          @touchstart="onTouchMove"
          @touchmove="onTouchMove"
        >
          <!-- "AFTER" Image -->
          <img 
            :src="presets[activePreset].image" 
            alt="После обработки"
            class="absolute inset-0 w-full h-full object-cover pointer-events-none"
            :style="{ filter: presets[activePreset].filterAfter }"
          />

          <!-- "BEFORE" Image (Clipped overlay) -->
          <div 
            class="absolute inset-0 overflow-hidden pointer-events-none"
            :style="{ width: `${sliderPosition}%` }"
          >
            <img 
              :src="presets[activePreset].image" 
              alt="До обработки"
              class="absolute inset-0 max-w-none w-full h-full object-cover"
              :style="{ 
                width: containerRef ? `${containerRef.clientWidth}px` : '100%', 
                filter: presets[activePreset].filterBefore 
              }"
            />
          </div>

          <!-- Divider Bar with tactile handle -->
          <div 
            class="absolute top-0 bottom-0 z-30 pointer-events-none"
            :style="{ left: `${sliderPosition}%` }"
          >
            <div class="w-[1px] h-full bg-white/70 -translate-x-1/2"></div>
            <!-- Tactile thumb -->
            <div class="absolute top-1/2 -translate-y-1/2 -translate-x-1/2 w-9 h-9 rounded-full bg-[#18181B] border border-white/30 text-[#EDEDED] flex items-center justify-center pointer-events-auto shadow-md">
              <SlidersHorizontal class="w-3.5 h-3.5 rotate-90 text-[#EDEDED]" />
            </div>
          </div>

          <!-- Quiet Badges (24px from corners) -->
          <div class="absolute top-3 left-3 sm:top-6 sm:left-6 z-20 pointer-events-none bg-black/75 backdrop-blur-sm px-2.5 sm:px-3.5 py-1 sm:py-1.5 rounded-md border border-white/[0.08] text-[11px] sm:text-xs text-[#A1A1A6]">
            {{ presets[activePreset].beforeLabel }}
          </div>
          <div class="absolute top-3 right-3 sm:top-6 sm:right-6 z-20 pointer-events-none bg-black/75 backdrop-blur-sm px-2.5 sm:px-3.5 py-1 sm:py-1.5 rounded-md border border-white/[0.08] text-[11px] sm:text-xs text-[#EDEDED]">
            {{ presets[activePreset].afterLabel }}
          </div>

          <!-- Bottom hint (24px from bottom) -->
          <div class="absolute bottom-3 sm:bottom-6 left-1/2 -translate-x-1/2 z-20 pointer-events-none whitespace-nowrap bg-black/80 backdrop-blur-sm px-3 sm:px-4 py-1.5 sm:py-2 rounded-md border border-white/[0.08] text-[11px] sm:text-xs text-[#A1A1A6]">
            Потяните влево или вправо для сравнения
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
