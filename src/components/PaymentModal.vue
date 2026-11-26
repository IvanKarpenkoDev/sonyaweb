<script setup>
import { ref, computed, onUnmounted, watch } from 'vue'
import { 
  X, 
  QrCode, 
  CreditCard, 
  Clock, 
  Calendar, 
  Check, 
  ArrowRight, 
  Lock, 
  Zap
} from 'lucide-vue-next'
import confetti from 'canvas-confetti'

const props = defineProps({
  isOpen: Boolean,
  course: Object,
  initialMethod: {
    type: String,
    default: 'sbp'
  }
})

const emit = defineEmits(['close', 'open-cabinet'])

const currentMethod = ref('sbp')
const paymentState = ref('form') // 'form', 'processing', 'success'
const processingStep = ref('Связь с банком-эквайером...')
const receiptNumber = ref('')
const paymentTimestamp = ref('')

// SBP Timer
const sbpTimerSeconds = ref(899)
let timerInterval = null

// Card Fields
const cardNumber = ref('2200 4512 8901 3456')
const cardExpiry = ref('08/28')
const cardCvc = ref('782')
const cardName = ref('SOFIA POLISHKINA')
const cardEmail = ref('student@kadr-school.ru')
const selectedBank = ref('sber')

// Split provider
const splitProvider = ref('dolyame')

watch(() => props.isOpen, (newVal) => {
  if (newVal) {
    paymentState.value = 'form'
    currentMethod.value = props.initialMethod === 'split' ? 'split' : 'sbp'
    sbpTimerSeconds.value = 899
    startTimer()
  } else {
    stopTimer()
  }
})

const startTimer = () => {
  stopTimer()
  timerInterval = setInterval(() => {
    if (sbpTimerSeconds.value > 0) {
      sbpTimerSeconds.value--
    }
  }, 1000)
}

const stopTimer = () => {
  if (timerInterval) {
    clearInterval(timerInterval)
    timerInterval = null
  }
}

onUnmounted(() => {
  stopTimer()
})

const formattedTimer = computed(() => {
  const m = Math.floor(sbpTimerSeconds.value / 60)
  const s = sbpTimerSeconds.value % 60
  return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`
})

const cardBrand = computed(() => {
  const clean = cardNumber.value.replace(/\s+/g, '')
  if (clean.startsWith('2')) return 'МИР'
  if (clean.startsWith('4')) return 'Visa'
  if (clean.startsWith('5')) return 'Mastercard'
  return 'Карта'
})

const formatPrice = (num) => {
  return new Intl.NumberFormat('ru-RU').format(num || 0) + ' ₽'
}

const currentCoursePrice = computed(() => props.course?.price || 19900)
const splitQuarterPrice = computed(() => Math.round(currentCoursePrice.value / 4))

const triggerMockPayment = (methodName) => {
  paymentState.value = 'processing'
  processingStep.value = 'Подключение к шлюзу эквайринга...'

  setTimeout(() => {
    processingStep.value = 'Проверка и авторизация транзакции...'
  }, 800)

  setTimeout(() => {
    processingStep.value = 'Формирование электронного чека...'
  }, 1500)

  setTimeout(() => {
    paymentState.value = 'success'
    receiptNumber.value = `KADR-2026-${Math.floor(100000 + Math.random() * 900000)}`
    paymentTimestamp.value = new Date().toLocaleString('ru-RU', {
      day: '2-digit',
      month: '2-digit',
      year: 'numeric',
      hour: '2-digit',
      minute: '2-digit'
    })

    try {
      confetti({
        particleCount: 60,
        spread: 60,
        origin: { y: 0.6 }
      })
    } catch (e) {
      // fallback
    }
  }, 2200)
}

const handleGoToCabinet = () => {
  emit('close')
  emit('open-cabinet')
}

const formatCardInput = (e) => {
  let val = e.target.value.replace(/\D/g, '').substring(0, 16)
  val = val.replace(/(.{4})/g, '$1 ').trim()
  cardNumber.value = val
}

const formatExpiryInput = (e) => {
  let val = e.target.value.replace(/\D/g, '').substring(0, 4)
  if (val.length >= 2) {
    val = val.substring(0, 2) + '/' + val.substring(2)
  }
  cardExpiry.value = val
}
</script>

<template>
  <div v-if="isOpen" class="modal-overlay fade-in">
    <div class="modal-wrapper" @click.self="emit('close')">
      <div class="modal-panel max-w-xl">
      
        <!-- Modal Header -->
        <div class="modal-header">
          <div class="flex items-center gap-3 min-w-0">
            <div class="w-9 h-9 flex-shrink-0 rounded-lg bg-[#242429] border border-white/[0.08] flex items-center justify-center text-[#EDEDED]">
              <Lock class="w-4 h-4 text-[#E63946]" />
            </div>
            <div class="min-w-0">
              <h3 class="text-sm font-semibold text-[#EDEDED] flex items-center gap-2 flex-wrap">
                Оформление курса
                <span class="text-[11px] font-mono font-normal text-[#A1A1A6] bg-white/[0.06] px-2 py-0.5 rounded">
                  256-bit SSL
                </span>
              </h3>
              <p class="text-xs text-[#71717A] mt-1">Школа «Кадр» • Тестовый платежный шлюз</p>
            </div>
          </div>

          <button @click="emit('close')" class="modal-close" aria-label="Закрыть">
            <X class="w-4 h-4" />
          </button>
        </div>

        <!-- Course Summary Strip -->
        <div class="px-5 sm:px-6 py-4 border-b border-white/[0.08] flex items-start sm:items-center justify-between gap-4">
          <div class="min-w-0">
            <div class="text-[11px] text-[#71717A]">Выбранный курс</div>
            <div class="text-sm sm:text-base font-semibold text-[#EDEDED] mt-1 leading-snug">{{ course?.title || 'Кадр PRO: Полный цикл' }}</div>
            <div class="text-xs text-[#71717A] mt-1">{{ course?.duration || '4 месяца' }} • Проверка домашних заданий</div>
          </div>
          <div class="text-right flex-shrink-0">
            <div class="text-xs text-[#71717A] line-through tabular-nums">{{ formatPrice(course?.oldPrice || 64000) }}</div>
            <div class="text-lg sm:text-xl font-semibold text-[#EDEDED] tabular-nums mt-1 whitespace-nowrap">{{ formatPrice(currentCoursePrice) }}</div>
          </div>
        </div>

        <!-- State: Form -->
        <div v-if="paymentState === 'form'" class="modal-body">
        
          <!-- Payment Methods Tabs -->
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 mb-6">
            <button
              @click="currentMethod = 'sbp'"
              :class="[
                'p-3 rounded-lg border text-center transition-colors flex flex-col items-center justify-center gap-1.5',
                currentMethod === 'sbp' 
                  ? 'bg-[#242429] border-white/20 text-[#EDEDED]' 
                  : 'bg-[#141416] border-white/[0.08] text-[#A1A1A6] hover:text-[#EDEDED]'
              ]"
            >
              <QrCode class="w-4 h-4 text-[#E63946]" />
              <span class="text-xs font-medium">СБП (QR)</span>
              <span class="text-[10px] text-[#71717A]">0% комиссии</span>
            </button>

            <button
              @click="currentMethod = 'card'"
              :class="[
                'p-3 rounded-lg border text-center transition-colors flex flex-col items-center justify-center gap-1.5',
                currentMethod === 'card' 
                  ? 'bg-[#242429] border-white/20 text-[#EDEDED]' 
                  : 'bg-[#141416] border-white/[0.08] text-[#A1A1A6] hover:text-[#EDEDED]'
              ]"
            >
              <CreditCard class="w-4 h-4 text-[#EDEDED]" />
              <span class="text-xs font-medium">Карта РФ</span>
              <span class="text-[10px] text-[#71717A]">МИР, Visa, MC</span>
            </button>

            <button
              @click="currentMethod = 'split'"
              :class="[
                'p-3 rounded-lg border text-center transition-colors flex flex-col items-center justify-center gap-1.5',
                currentMethod === 'split' 
                  ? 'bg-[#242429] border-white/20 text-[#EDEDED]' 
                  : 'bg-[#141416] border-white/[0.08] text-[#A1A1A6] hover:text-[#EDEDED]'
              ]"
            >
              <Calendar class="w-4 h-4 text-[#A1A1A6]" />
              <span class="text-xs font-medium">Оплата частями</span>
              <span class="text-[10px] text-[#71717A]">4 платежа</span>
            </button>

            <button
              @click="currentMethod = 'fast'"
              :class="[
                'p-3 rounded-lg border text-center transition-colors flex flex-col items-center justify-center gap-1.5',
                currentMethod === 'fast' 
                  ? 'bg-[#242429] border-white/20 text-[#EDEDED]' 
                  : 'bg-[#141416] border-white/[0.08] text-[#A1A1A6] hover:text-[#EDEDED]'
              ]"
            >
              <Zap class="w-4 h-4 text-[#A1A1A6]" />
              <span class="text-xs font-medium">T-Pay / Sber</span>
              <span class="text-[10px] text-[#71717A]">В 1 клик</span>
            </button>
          </div>

          <!-- 1. SBP Flow -->
          <div v-if="currentMethod === 'sbp'" class="space-y-6">
            <div class="bg-[#141416] border border-white/[0.08] rounded-xl p-5 flex flex-col sm:flex-row items-center gap-5">
              <!-- Simulated QR code -->
              <div class="w-40 h-40 bg-white p-3 rounded-lg flex-shrink-0 flex items-center justify-center">
                <svg viewBox="0 0 100 100" class="w-full h-full text-black" fill="currentColor">
                  <rect x="5" y="5" width="25" height="25" rx="2" fill="#000" />
                  <rect x="9" y="9" width="17" height="17" fill="#fff" />
                  <rect x="13" y="13" width="9" height="9" fill="#000" />

                  <rect x="70" y="5" width="25" height="25" rx="2" fill="#000" />
                  <rect x="74" y="9" width="17" height="17" fill="#fff" />
                  <rect x="78" y="13" width="9" height="9" fill="#000" />

                  <rect x="5" y="70" width="25" height="25" rx="2" fill="#000" />
                  <rect x="9" y="74" width="17" height="17" fill="#fff" />
                  <rect x="13" y="78" width="9" height="9" fill="#000" />

                  <circle cx="45" cy="15" r="3" />
                  <circle cx="55" cy="15" r="3" />
                  <circle cx="45" cy="25" r="3" />
                  <circle cx="35" cy="40" r="3" />
                  <circle cx="45" cy="40" r="3" />
                  <circle cx="55" cy="40" r="3" />
                  <circle cx="65" cy="40" r="3" />
                  <circle cx="40" cy="55" r="3" />
                  <circle cx="60" cy="55" r="3" />
                  <circle cx="75" cy="55" r="3" />
                  <circle cx="85" cy="45" r="3" />
                  <circle cx="85" cy="65" r="3" />
                  <circle cx="45" cy="70" r="3" />
                  <circle cx="55" cy="75" r="3" />
                  <circle cx="45" cy="85" r="3" />
                  <circle cx="65" cy="85" r="3" />
                  <circle cx="75" cy="75" r="3" />
                </svg>
              </div>

              <!-- SBP Text -->
              <div class="flex-1 space-y-3 text-center sm:text-left">
                <div class="flex items-center justify-center sm:justify-start gap-2 text-xs text-[#A1A1A6]">
                  <Clock class="w-3.5 h-3.5 text-[#E63946]" />
                  <span>Действителен: </span>
                  <span class="font-mono text-[#EDEDED] font-medium">{{ formattedTimer }}</span>
                </div>
                <h4 class="text-sm font-semibold text-[#EDEDED]">Сканируйте приложением любого банка</h4>
                <p class="text-xs text-[#A1A1A6] leading-relaxed">
                  Наведите камеру смартфона или выберите банк из списка для имитации оплаты.
                </p>

                <!-- Bank switcher -->
                <div class="pt-2 flex items-center justify-center sm:justify-start gap-2 flex-wrap">
                  <button 
                    @click="selectedBank = 'sber'"
                    :class="['px-2.5 py-1 rounded text-xs border transition-colors', selectedBank === 'sber' ? 'border-white/30 bg-[#242429] text-[#EDEDED]' : 'border-white/[0.08] text-[#71717A]']"
                  >
                    Сбербанк
                  </button>
                  <button 
                    @click="selectedBank = 'tinkoff'"
                    :class="['px-2.5 py-1 rounded text-xs border transition-colors', selectedBank === 'tinkoff' ? 'border-white/30 bg-[#242429] text-[#EDEDED]' : 'border-white/[0.08] text-[#71717A]']"
                  >
                    Т-Банк
                  </button>
                  <button 
                    @click="selectedBank = 'alpha'"
                    :class="['px-2.5 py-1 rounded text-xs border transition-colors', selectedBank === 'alpha' ? 'border-white/30 bg-[#242429] text-[#EDEDED]' : 'border-white/[0.08] text-[#71717A]']"
                  >
                    Альфа-Банк
                  </button>
                  <button 
                    @click="selectedBank = 'vtb'"
                    :class="['px-2.5 py-1 rounded text-xs border transition-colors', selectedBank === 'vtb' ? 'border-white/30 bg-[#242429] text-[#EDEDED]' : 'border-white/[0.08] text-[#71717A]']"
                  >
                    ВТБ
                  </button>
                </div>
              </div>
            </div>

            <button 
              @click="triggerMockPayment('СБП')"
              class="btn btn-primary w-full text-[13px]"
            >
              <span>Подтвердить оплату через СБП</span>
            </button>
          </div>

          <!-- 2. Card Flow -->
          <div v-if="currentMethod === 'card'" class="space-y-6">
            <!-- Card Preview (Spacious) -->
            <div class="w-full max-w-sm mx-auto aspect-[1.58/1] rounded-xl p-5 sm:p-6 bg-[#141416] border border-white/[0.08] flex flex-col justify-between text-[#EDEDED]">
              <div class="flex items-center justify-between">
                <div class="w-9 h-7 rounded bg-neutral-700/60 border border-white/10"></div>
                <span class="text-xs font-mono text-[#A1A1A6]">{{ cardBrand }}</span>
              </div>

              <div class="font-mono text-lg tracking-wider text-[#EDEDED] tabular-nums">
                {{ cardNumber || '•••• •••• •••• ••••' }}
              </div>

              <div class="flex items-center justify-between text-xs font-mono text-[#A1A1A6]">
                <span>{{ cardName || 'STUDENT NAME' }}</span>
                <span>{{ cardExpiry || 'MM/YY' }}</span>
              </div>
            </div>

            <!-- Inputs -->
            <div class="space-y-4">
              <div>
                <label for="pay-card-number" class="field-label">Номер карты</label>
                <input 
                  id="pay-card-number"
                  type="text" 
                  inputmode="numeric"
                  v-model="cardNumber"
                  @input="formatCardInput"
                  placeholder="2200 0000 0000 0000"
                  class="field-input font-mono"
                />
              </div>

              <div class="grid grid-cols-2 gap-4">
                <div>
                  <label for="pay-card-expiry" class="field-label">Срок действия</label>
                  <input 
                    id="pay-card-expiry"
                    type="text" 
                    inputmode="numeric"
                    v-model="cardExpiry"
                    @input="formatExpiryInput"
                    placeholder="ММ/ГГ"
                    maxlength="5"
                    class="field-input font-mono"
                  />
                </div>

                <div>
                  <label for="pay-card-cvc" class="field-label">Код CVC</label>
                  <input 
                    id="pay-card-cvc"
                    type="password" 
                    inputmode="numeric"
                    v-model="cardCvc"
                    maxlength="3"
                    placeholder="•••"
                    class="field-input font-mono"
                  />
                </div>
              </div>

              <div>
                <label for="pay-card-email" class="field-label">Email для электронного чека</label>
                <input 
                  id="pay-card-email"
                  type="email" 
                  v-model="cardEmail"
                  placeholder="student@example.ru"
                  class="field-input"
                />
              </div>
            </div>

            <button 
              @click="triggerMockPayment('Банковская карта')"
              class="btn btn-primary w-full text-[13px]"
            >
              <span>Оплатить {{ formatPrice(currentCoursePrice) }}</span>
            </button>
          </div>

          <!-- 3. Split Flow -->
          <div v-if="currentMethod === 'split'" class="space-y-6">
            <div class="grid grid-cols-3 gap-2">
              <button 
                @click="splitProvider = 'dolyame'"
                :class="['min-h-10 py-2 px-2 rounded-lg text-xs font-medium leading-tight border text-center transition-colors', splitProvider === 'dolyame' ? 'bg-[#242429] border-white/20 text-[#EDEDED]' : 'bg-[#141416] border-white/[0.08] text-[#71717A]']"
              >
                Долями (Т-Банк)
              </button>
              <button 
                @click="splitProvider = 'yandex'"
                :class="['min-h-10 py-2 px-2 rounded-lg text-xs font-medium leading-tight border text-center transition-colors', splitProvider === 'yandex' ? 'bg-[#242429] border-white/20 text-[#EDEDED]' : 'bg-[#141416] border-white/[0.08] text-[#71717A]']"
              >
                Яндекс Сплит
              </button>
              <button 
                @click="splitProvider = 'tinkoff'"
                :class="['min-h-10 py-2 px-2 rounded-lg text-xs font-medium leading-tight border text-center transition-colors', splitProvider === 'tinkoff' ? 'bg-[#242429] border-white/20 text-[#EDEDED]' : 'bg-[#141416] border-white/[0.08] text-[#71717A]']"
              >
                Рассрочка 0-0-12
              </button>
            </div>

            <!-- Schedule of 4 payments -->
            <div class="bg-[#141416] border border-white/[0.08] rounded-xl p-4 sm:p-5 space-y-3">
              <div class="flex items-center justify-between text-xs text-[#A1A1A6]">
                <span>График 4 платежей:</span>
                <span class="text-[#4CC38A]">0% переплат</span>
              </div>

              <div class="space-y-2 text-xs">
                <div class="flex items-center justify-between p-3 rounded-lg bg-[#242429] border border-white/[0.08]">
                  <div class="flex items-center gap-2.5">
                    <span class="w-5 h-5 rounded bg-[#E63946] text-white flex items-center justify-center font-mono text-[11px]">1</span>
                    <span class="text-[#EDEDED]">Сегодня при оформлении</span>
                  </div>
                  <span class="font-mono text-[#EDEDED] font-medium tabular-nums">{{ formatPrice(splitQuarterPrice) }}</span>
                </div>

                <div class="flex items-center justify-between p-3 rounded-lg bg-[#18181B] text-[#71717A]">
                  <div class="flex items-center gap-2.5">
                    <span class="w-5 h-5 rounded bg-white/[0.06] text-[#71717A] flex items-center justify-center font-mono text-[11px]">2</span>
                    <span>Через 2 недели</span>
                  </div>
                  <span class="font-mono tabular-nums">{{ formatPrice(splitQuarterPrice) }}</span>
                </div>

                <div class="flex items-center justify-between p-3 rounded-lg bg-[#18181B] text-[#71717A]">
                  <div class="flex items-center gap-2.5">
                    <span class="w-5 h-5 rounded bg-white/[0.06] text-[#71717A] flex items-center justify-center font-mono text-[11px]">3</span>
                    <span>Через 4 недели</span>
                  </div>
                  <span class="font-mono tabular-nums">{{ formatPrice(splitQuarterPrice) }}</span>
                </div>

                <div class="flex items-center justify-between p-3 rounded-lg bg-[#18181B] text-[#71717A]">
                  <div class="flex items-center gap-2.5">
                    <span class="w-5 h-5 rounded bg-white/[0.06] text-[#71717A] flex items-center justify-center font-mono text-[11px]">4</span>
                    <span>Через 6 недель</span>
                  </div>
                  <span class="font-mono tabular-nums">{{ formatPrice(splitQuarterPrice) }}</span>
                </div>
              </div>
            </div>

            <button 
              @click="triggerMockPayment('Оплата частями')"
              class="btn btn-primary w-full text-[13px]"
            >
              <span>Оплатить первый взнос: {{ formatPrice(splitQuarterPrice) }}</span>
              <ArrowRight class="w-3.5 h-3.5" />
            </button>
          </div>

          <!-- 4. Express Flow -->
          <div v-if="currentMethod === 'fast'" class="space-y-3">
            <p class="text-[13px] text-[#A1A1A6] text-center leading-relaxed pb-2">
              Авторизация платежа через мобильное банковское приложение.
            </p>

            <button 
              @click="triggerMockPayment('T-Pay')"
              class="w-full h-11 px-4 rounded-lg bg-[#FFDD2D] text-black font-medium text-[13px] flex items-center justify-center gap-2 hover:bg-[#F2D122] transition-colors"
            >
              <span>Оплатить через T-Pay ({{ formatPrice(currentCoursePrice) }})</span>
            </button>

            <button 
              @click="triggerMockPayment('SberPay')"
              class="w-full h-11 px-4 rounded-lg bg-[#08A652] text-white font-medium text-[13px] flex items-center justify-center gap-2 hover:bg-[#079549] transition-colors"
            >
              <span>Оплатить через SberPay ({{ formatPrice(currentCoursePrice) }})</span>
            </button>
          </div>

        </div>

        <!-- State: Processing -->
        <div v-else-if="paymentState === 'processing'" class="modal-body py-14 text-center space-y-6">
          <div class="w-10 h-10 border-2 border-white/10 border-t-[#E63946] rounded-full animate-spin mx-auto"></div>
          <div>
            <h3 class="text-sm font-semibold text-[#EDEDED] mb-2">Обработка транзакции</h3>
            <p class="text-xs text-[#71717A] font-mono">{{ processingStep }}</p>
          </div>
        </div>

        <!-- State: Success -->
        <div v-else-if="paymentState === 'success'" class="modal-body py-8 sm:py-10 text-center space-y-6">
          <div class="w-12 h-12 rounded-full bg-[#242429] border border-white/10 text-[#4CC38A] flex items-center justify-center mx-auto">
            <Check class="w-6 h-6" />
          </div>

          <div>
            <h3 class="text-lg font-semibold text-[#EDEDED] mb-2">
              Оплата подтверждена
            </h3>
            <p class="text-[13px] text-[#A1A1A6] max-w-sm mx-auto leading-relaxed">
              Доступ к курсу и материалам активирован. Чек сформирован и отправлен на ваш email.
            </p>
          </div>

          <!-- Receipt Card -->
          <div class="bg-[#141416] border border-white/[0.08] rounded-xl p-4 sm:p-5 max-w-sm mx-auto text-left text-xs space-y-3">
            <div class="flex justify-between gap-4 border-b border-white/[0.06] pb-3">
              <span class="text-[#71717A]">Чек №</span>
              <span class="text-[#EDEDED] font-mono">{{ receiptNumber }}</span>
            </div>
            <div class="flex justify-between gap-4 border-b border-white/[0.06] pb-3">
              <span class="text-[#71717A]">Тариф</span>
              <span class="text-[#EDEDED] text-right">{{ course?.title }}</span>
            </div>
            <div class="flex justify-between gap-4 border-b border-white/[0.06] pb-3">
              <span class="text-[#71717A]">Сумма</span>
              <span class="text-[#EDEDED] font-mono tabular-nums">{{ formatPrice(currentCoursePrice) }}</span>
            </div>
            <div class="flex justify-between gap-4">
              <span class="text-[#71717A]">Дата</span>
              <span class="text-[#A1A1A6] font-mono">{{ paymentTimestamp }}</span>
            </div>
          </div>

          <div class="flex flex-col sm:flex-row items-stretch sm:items-center justify-center gap-3 pt-2">
            <button 
              @click="handleGoToCabinet"
              class="btn btn-primary w-full sm:w-auto px-6 text-[13px]"
            >
              <span>Перейти в кабинет студента</span>
              <ArrowRight class="w-3.5 h-3.5" />
            </button>

            <button 
              @click="emit('close')"
              class="btn btn-secondary w-full sm:w-auto px-6 text-[13px]"
            >
              Закрыть
            </button>
          </div>
        </div>

        <!-- Footer Disclaimer -->
        <div class="modal-footer text-center text-[11px] leading-relaxed text-[#71717A]">
          Демонстрационная модель онлайн-оплаты. Реальные списания не производятся.
        </div>

      </div>
    </div>
  </div>
</template>
