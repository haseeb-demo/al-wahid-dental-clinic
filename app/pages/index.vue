<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

const { data: live } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => live.value)

definePageMeta({ colorMode: 'light' })

useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  description: `Professional dental care services at ${b.value?.title || 'Al Wahid Dental Clinic'} in Hijrat Colony, Karachi. Providing quality oral health care. Contact us today to book your appointment.`
})

// Mandatory OG
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMobileMenuOpen = ref(false)
const today = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

function cleanString(val: unknown) {
  return typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
}

// Contact Form State
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'success'>('idle')

function submitForm() {
  if (form.value.website) return // Honeypot
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@alwahiddental.pk'}?subject=${encodeURIComponent('Enquiry from ' + form.value.name)}&body=${encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)}`
  window.location.href = mailto
  status.value = 'success'
}

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Hours', href: '#hours' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #ecfeff; --brand-ink: #155e75;">
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <a href="#main" class="sr-only">Skip to content</a>
        <div class="font-bold text-xl tracking-tight text-(--brand)">{{ b?.title }}</div>
        
        <div class="hidden md:flex gap-6">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium hover:text-(--brand)">{{ link.name }}</a>
          <a href="#contact" class="bg-(--brand) text-white px-4 py-1.5 rounded-full text-sm font-medium hover:bg-(--brand-dark)">Book Appointment</a>
        </div>
        
        <button class="md:hidden" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Menu" :aria-expanded="isMobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <div v-if="isMobileMenuOpen" class="md:hidden absolute w-full bg-white border-b p-4 space-y-4">
        <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="isMobileMenuOpen = false" class="block font-medium">{{ link.name }}</a>
      </div>
    </header>

    <main id="main">
      <section class="max-w-7xl mx-auto px-4 py-16 sm:py-24 text-center">
        <h1 class="text-4xl sm:text-6xl font-extrabold tracking-tight mb-6">{{ b?.title }}</h1>
        <p class="text-xl text-slate-600 mb-10 max-w-2xl mx-auto">Providing professional dental care services in Hijrat Colony, Karachi. We are committed to your oral health and smile.</p>
        <div class="flex gap-4 justify-center">
          <a :href="`tel:${b?.phone}`" class="bg-(--brand) text-white px-8 py-3 rounded-xl font-semibold hover:bg-(--brand-dark)">Call Now</a>
          <a href="#contact" class="bg-slate-100 px-8 py-3 rounded-xl font-semibold hover:bg-slate-200">Enquire</a>
        </div>
      </section>

      <section id="about" class="bg-slate-50 py-16">
        <div class="max-w-3xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-6">Quality Dental Care</h2>
          <p class="text-lg text-slate-700 leading-relaxed">Al Wahid Dental Clinic is dedicated to providing high-quality dental treatments in a welcoming and comfortable environment. Our practice is conveniently located in Hijrat Colony, serving the local Karachi community with a focus on patient well-being and clinical excellence.</p>
        </div>
      </section>

      <section id="hours" class="py-16 max-w-3xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-8">Opening Hours</h2>
        <div class="grid sm:grid-cols-2 gap-4">
          <div v-for="(hours, day) in b?.open_hours" :key="day" :class="['p-4 rounded-xl border', day === today ? 'border-(--brand) bg-(--brand-soft)' : 'border-slate-100']">
            <span class="font-medium block">{{ day }}</span>
            <span class="text-(--brand-ink)">{{ hours.join(', ') }}</span>
          </div>
        </div>
      </section>

      <section id="contact" class="py-16 bg-white">
        <div class="max-w-4xl mx-auto px-4 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}</p>
            </div>
          </div>
          
          <form @submit.prevent="submitForm" class="space-y-4 bg-slate-50 p-6 rounded-2xl">
            <div v-if="status === 'success'" class="text-(--brand-ink) font-medium">Your email app should have opened. If it did not, please contact us directly.</div>
            <div v-else>
              <input type="hidden" name="website" v-model="form.website" tabindex="-1" aria-hidden="true" />
              <div>
                <label class="block text-sm font-medium mb-1">Name</label>
                <input v-model="form.name" required class="w-full p-2 border rounded-lg" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Email</label>
                <input v-model="form.email" type="email" required class="w-full p-2 border rounded-lg" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Message</label>
                <textarea v-model="form.message" required class="w-full p-2 border rounded-lg" rows="4"></textarea>
              </div>
              <button type="submit" class="w-full bg-(--brand) text-white p-3 rounded-lg font-semibold">Open in Email App</button>
            </div>
          </form>
        </div>
      </section>
    </main>

    <footer class="border-t py-8 text-center text-slate-500 text-sm">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 w-full bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 text-center bg-(--brand) text-white py-3 rounded-lg font-bold">Call</a>
      <a href="#contact" class="flex-1 text-center bg-slate-100 py-3 rounded-lg font-bold">Contact</a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
