<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

// --- Types & Interfaces ---
interface Review {
  review_id: string;
  Name?: string;
  ProfilePicture?: string;
  Rating: number;
  Description?: string;
  text_original?: string;
  published_at?: string;
  author_url?: string;
}

// --- Setup ---
definePageMeta({ colorMode: 'light' })

// Branding
const cssVars = {
  '--brand': '#0ea5e9',
  '--brand-dark': '#0284c7',
  '--brand-soft': '#f0f9ff',
  '--brand-ink': '#075985'
}

// Data Fetching
const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Metadata
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: computed(() => `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`),
  description: computed(() => b.value?.description || 'Professional dental care and treatment services by Dr. Jehan Alam in Karachi. Book your appointment today.')
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// State
const mobileMenuOpen = ref(false)
const contactForm = ref({ name: '', email: '', phone: '', message: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

// Helpers
const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim() : '')
const getReviews = computed<Review[]>(() => Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : [])

// Contact logic
function submitForm() {
  if (!contactForm.value.name || !contactForm.value.email || !contactForm.value.message) return
  formStatus.value = 'sending'
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@zahdental.com'}?subject=${encodeURIComponent('Enquiry from ' + contactForm.value.name + ' via website')}&body=${encodeURIComponent(`Name: ${contactForm.value.name}\nEmail: ${contactForm.value.email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${contactForm.value.message}`)}`
  window.location.href = mailto
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900" :style="cssVars">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-slate-100">
      <nav class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 flex items-center justify-between h-20">
        <a href="#skip" class="sr-only">Skip to content</a>
        <div class="text-xl font-bold text-(--brand-ink)">{{ b?.title }}</div>
        
        <div class="hidden md:flex gap-8 items-center">
          <a href="#about" class="text-sm hover:text-(--brand)">About</a>
          <a href="#reviews" class="text-sm hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="px-4 py-2 bg-(--brand) text-white rounded-md text-sm font-medium hover:bg-(--brand-dark)">Contact</a>
        </div>
        
        <button class="md:hidden p-2" @click="mobileMenuOpen = !mobileMenuOpen" aria-label="Menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <!-- Mobile Menu -->
    <div v-if="mobileMenuOpen" class="md:hidden bg-slate-50 p-4 border-b">
      <div class="flex flex-col gap-4">
        <a href="#about" @click="mobileMenuOpen = false">About</a>
        <a href="#reviews" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#contact" @click="mobileMenuOpen = false">Contact</a>
      </div>
    </div>

    <main id="skip" class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-12">
      <!-- Hero -->
      <section class="grid md:grid-cols-2 gap-12 items-center mb-24">
        <div>
          <h1 class="text-5xl font-bold tracking-tight mb-6">{{ b?.title }}</h1>
          <p class="text-xl text-slate-600 mb-8">Professional dental care services providing quality treatments in a comfortable and professional environment.</p>
          <div class="flex gap-4">
            <a href="#contact" class="px-6 py-3 bg-(--brand) text-white rounded-lg font-medium hover:bg-(--brand-dark)">Book Appointment</a>
            <a :href="`tel:${b?.phone}`" class="px-6 py-3 border border-slate-200 rounded-lg font-medium hover:bg-slate-50">Call Now</a>
          </div>
        </div>
        <div class="bg-slate-100 rounded-2xl aspect-square flex items-center justify-center">
          <UIcon name="i-lucide-smile" class="size-24 text-slate-400" />
        </div>
      </section>

      <!-- Highlights -->
      <section class="grid grid-cols-2 md:grid-cols-4 gap-6 mb-24">
        <div class="p-6 rounded-xl bg-(--brand-soft) border border-slate-100">
          <div class="text-3xl font-bold text-(--brand-ink)">{{ b?.review_rating || 0 }}</div>
          <div class="text-sm text-slate-600">Rating ({{ b?.review_count }} reviews)</div>
        </div>
        <div class="p-6 rounded-xl bg-slate-50 border border-slate-100">
          <div class="text-3xl font-bold text-slate-900">Dental</div>
          <div class="text-sm text-slate-600">Clinic</div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="mb-24">
        <h2 class="text-3xl font-bold mb-12">Selected reviews</h2>
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div v-for="rev in getReviews.slice(0, 3)" :key="rev.review_id" class="p-6 border border-slate-100 rounded-xl">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" />
              <div>
                <div class="font-bold text-sm">{{ rev.Name }}</div>
                <div class="text-yellow-500 text-xs">{{ '★'.repeat(rev.Rating) }}</div>
              </div>
            </div>
            <p class="text-slate-600 text-sm line-clamp-4">{{ rev.Description || rev.text_original }}</p>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="grid md:grid-cols-2 gap-12 bg-slate-50 p-12 rounded-2xl">
        <div>
          <h2 class="text-3xl font-bold mb-6">Get in touch</h2>
          <p class="mb-8">Need professional care? Send us a message and we'll get back to you shortly.</p>
          <div class="flex flex-col gap-4 text-sm">
            <div class="flex items-center gap-2"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</div>
            <div class="flex items-center gap-2"><UIcon name="i-lucide-map-pin" /> {{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}</div>
          </div>
        </div>
        <form @submit.prevent="submitForm" class="flex flex-col gap-4">
          <input v-model="contactForm.name" type="text" placeholder="Name" required class="p-3 border rounded-md" />
          <input v-model="contactForm.email" type="email" placeholder="Email" required class="p-3 border rounded-md" />
          <textarea v-model="contactForm.message" placeholder="Your message" required class="p-3 border rounded-md min-h-32"></textarea>
          <input type="text" name="website" tabindex="-1" class="hidden" aria-hidden="true" />
          <button type="submit" :disabled="formStatus === 'sending'" class="px-6 py-3 bg-(--brand) text-white rounded-md hover:bg-(--brand-dark) disabled:opacity-50">
            {{ formStatus === 'sending' ? 'Opening email...' : 'Send Message' }}
          </button>
          <p class="text-xs text-slate-500 italic">This form opens your email app with your message ready to send.</p>
          <div v-if="formStatus === 'success'" class="text-sm text-green-700 bg-green-50 p-4 rounded-md">Your email app should have opened. If not, contact us directly.</div>
        </form>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t mt-12 py-12 text-center text-slate-500 text-sm">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>

    <!-- Mobile Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 text-center py-3 bg-(--brand) text-white rounded-lg font-bold">Call Now</a>
      <a :href="`https://www.google.com/maps/search/?api=1&query=${b?.latitude},${b?.longitude}`" class="flex-1 text-center py-3 border rounded-lg font-bold">Directions</a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
