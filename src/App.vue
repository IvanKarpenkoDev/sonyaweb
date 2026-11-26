<script setup>
import { ref, watchEffect } from 'vue'
import Navbar from './components/Navbar.vue'
import HeroSection from './components/HeroSection.vue'
import AdvantagesSection from './components/AdvantagesSection.vue'
import AudienceSection from './components/AudienceSection.vue'
import BeforeAfterSection from './components/BeforeAfterSection.vue'
import CoursesSection from './components/CoursesSection.vue'
import BlogSection from './components/BlogSection.vue'
import FooterSection from './components/FooterSection.vue'
import PaymentModal from './components/PaymentModal.vue'
import StudentCabinetModal from './components/StudentCabinetModal.vue'
import FreeTrialModal from './components/FreeTrialModal.vue'

// Modal states
const isPaymentOpen = ref(false)
const selectedCourse = ref(null)
const paymentMethod = ref('sbp')

const isCabinetOpen = ref(false)
const isTrialOpen = ref(false)

watchEffect(() => {
  const anyOpen = isPaymentOpen.value || isCabinetOpen.value || isTrialOpen.value
  document.body.style.overflow = anyOpen ? 'hidden' : ''
})

const handleSelectCourse = (course, mode = 'full') => {
  selectedCourse.value = course
  paymentMethod.value = mode === 'split' ? 'split' : 'sbp'
  isPaymentOpen.value = true
}

const handleOpenCabinet = () => {
  isCabinetOpen.value = true
}

const handleOpenTrial = () => {
  isTrialOpen.value = true
}

const handleScrollToCourses = () => {
  const el = document.getElementById('courses')
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
  }
}
</script>

<template>
  <div class="min-h-screen bg-[#121214] text-[#EDEDED] flex flex-col selection:bg-[#E63946] selection:text-white">
    <!-- Navbar -->
    <Navbar 
      @open-trial="handleOpenTrial"
      @open-cabinet="handleOpenCabinet"
    />

    <!-- Main Content -->
    <main class="flex-1">
      <HeroSection 
        @open-trial="handleOpenTrial"
        @scroll-to-courses="handleScrollToCourses"
      />

      <AdvantagesSection />

      <AudienceSection />

      <BeforeAfterSection />

      <CoursesSection 
        @select-course="handleSelectCourse"
      />

      <BlogSection />
    </main>

    <!-- Footer -->
    <FooterSection 
      @open-trial="handleOpenTrial"
      @open-cabinet="handleOpenCabinet"
    />

    <!-- Interactive Payment Modal (SBP, Cards, Split/Dolyame, T-Pay) -->
    <PaymentModal 
      :is-open="isPaymentOpen"
      :course="selectedCourse"
      :initial-method="paymentMethod"
      @close="isPaymentOpen = false"
      @open-cabinet="handleOpenCabinet"
    />

    <!-- Interactive Student Cabinet (LMS Video & Homework Demo) -->
    <StudentCabinetModal 
      :is-open="isCabinetOpen"
      @close="isCabinetOpen = false"
    />

    <!-- Free Trial / Webinar Registration Modal -->
    <FreeTrialModal 
      :is-open="isTrialOpen"
      @close="isTrialOpen = false"
    />
  </div>
</template>

<style>
/* App Root Styles */
</style>
