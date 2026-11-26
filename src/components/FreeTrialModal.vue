<script setup>
import { ref } from 'vue'
import { X, Check } from 'lucide-vue-next'

const props = defineProps({
  isOpen: Boolean
})

const emit = defineEmits(['close'])

const name = ref('')
const contact = ref('')
const email = ref('')
const direction = ref('all')
const isSubmitted = ref(false)

const directions = [
  { id: 'photo', label: 'Фото' },
  { id: 'video', label: 'Видео' },
  { id: 'all', label: 'Всё вместе' }
]

const handleSubmit = () => {
  isSubmitted.value = true
}

const handleReset = () => {
  isSubmitted.value = false
  emit('close')
}
</script>

<template>
  <div v-if="isOpen" class="modal-overlay fade-in">
    <div class="modal-wrapper" @click.self="emit('close')">
      <div class="modal-panel max-w-md">

        <!-- Modal Header -->
        <div class="modal-header">
          <div class="min-w-0">
            <h3 class="text-sm font-semibold text-[#EDEDED]">Вводный мастер-класс</h3>
            <p class="text-xs text-[#71717A] mt-1">Бесплатный разбор типичных ошибок в кадре</p>
          </div>

          <button @click="emit('close')" class="modal-close" aria-label="Закрыть">
            <X class="w-4 h-4" />
          </button>
        </div>

        <!-- State: Form -->
        <div v-if="!isSubmitted" class="modal-body space-y-6">
          <div>
            <h4 class="text-base font-semibold text-[#EDEDED] mb-2 leading-snug">
              5 типичных ошибок новичков и настройка света
            </h4>
            <p class="text-[13px] text-[#A1A1A6] leading-relaxed">
              45-минутный вебинар с основателем школы и PDF-конспект по схемам естественного света.
            </p>
          </div>

          <form @submit.prevent="handleSubmit" class="space-y-4">
            <div>
              <label for="trial-name" class="field-label">Ваше имя</label>
              <input
                id="trial-name"
                type="text"
                required
                v-model="name"
                placeholder="Имя"
                class="field-input"
              />
            </div>

            <div>
              <label for="trial-contact" class="field-label">Телефон или Telegram</label>
              <input
                id="trial-contact"
                type="text"
                required
                v-model="contact"
                placeholder="+7 (999) 000-00-00 или @username"
                class="field-input"
              />
            </div>

            <div>
              <label for="trial-email" class="field-label">Email</label>
              <input
                id="trial-email"
                type="email"
                required
                v-model="email"
                placeholder="example@mail.ru"
                class="field-input"
              />
            </div>

            <div>
              <span class="field-label">Интересующее направление</span>
              <div class="grid grid-cols-3 gap-2">
                <button
                  v-for="d in directions"
                  :key="d.id"
                  type="button"
                  @click="direction = d.id"
                  :class="[
                    'h-10 px-2 rounded-lg text-xs font-medium border text-center transition-colors',
                    direction === d.id
                      ? 'bg-[#242429] border-white/20 text-[#EDEDED]'
                      : 'bg-[#141416] border-white/[0.08] text-[#71717A] hover:text-[#EDEDED]'
                  ]"
                >
                  {{ d.label }}
                </button>
              </div>
            </div>

            <div class="pt-2">
              <button type="submit" class="btn btn-primary w-full">
                Зарегистрироваться на вебинар
              </button>
            </div>
          </form>

          <p class="text-[11px] text-[#71717A] text-center leading-relaxed">
            Данные защищены. Ссылка на трансляцию поступит за 1 час до начала.
          </p>
        </div>

        <!-- State: Success -->
        <div v-else class="modal-body py-10 text-center">
          <div class="w-12 h-12 rounded-full bg-[#242429] border border-white/10 text-[#4CC38A] flex items-center justify-center mx-auto mb-5">
            <Check class="w-5 h-5" />
          </div>

          <h4 class="text-base font-semibold text-[#EDEDED] mb-2">Заявка принята</h4>
          <p class="text-[13px] text-[#A1A1A6] max-w-xs mx-auto leading-relaxed mb-8">
            Ссылка на вебинар и конспект по схемам света отправлены на указанный контакт.
          </p>

          <button @click="handleReset" class="btn btn-secondary w-full">
            Вернуться на сайт
          </button>
        </div>

      </div>
    </div>
  </div>
</template>
