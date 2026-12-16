<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

// --- Data Fetching ---
const { data: b } = await useFetch('/api/info.json', { default: () => null })

// --- SEO & Schema ---
useSeoMeta({
  title: `${b.value?.title || 'Crown Law Chambers'} | Law Firm in Lahore`,
  description: 'Crown Law Chambers provides professional legal and corporate counsel services in Lahore, Pakistan. Dedicated advocacy and expert corporate legal advice.',
  ogTitle: `${b.value?.title || 'Crown Law Chambers'} | Law Firm in Lahore`,
  ogDescription: 'Crown Law Chambers provides professional legal and corporate counsel services in Lahore, Pakistan. Dedicated advocacy and expert corporate legal advice.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Crown Law Chambers'} | Law Firm in Lahore`,
  twitterDescription: 'Crown Law Chambers provides professional legal and corporate counsel services in Lahore, Pakistan. Dedicated advocacy and expert corporate legal advice.'
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

definePageMeta({ colorMode: 'light' })

// --- Helpers ---
const cleanString = (value: unknown): string => (typeof value === 'string' ? value.trim() : '')
const isReady = computed(() => !!b.value)

// --- Navigation State ---
const mobileMenuOpen = ref(false)
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' },
]

// --- Contact Form ---
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)
  window.location.href = `mailto:${b.value?.phone ? b.value.phone.replace(/ /g, '') : ''}?subject=${subject}&body=${body}`
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900" style="--brand: #1e293b; --brand-dark: #0f172a; --brand-soft: #f1f5f9; --brand-ink: #1e293b;">
    <!-- Navigation -->
    <header class="sticky top-0 z-50 border-b border-slate-200 bg-white/90 backdrop-blur-sm">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4" aria-label="Global">
        <a href="#hero" class="text-xl font-bold text-(--brand)">Crown Law Chambers</a>
        <div class="hidden md:flex gap-6">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium hover:text-(--brand)">{{ link.name }}</a>
        </div>
        <UButton href="#contact" class="hidden md:flex bg-(--brand)">Contact Us</UButton>
        <button class="md:hidden" @click="mobileMenuOpen = !mobileMenuOpen" aria-label="Menu" aria-controls="mobile-menu" :aria-expanded="mobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-t border-slate-200 p-4 bg-white">
        <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="mobileMenuOpen = false" class="block py-2 text-lg">{{ link.name }}</a>
      </div>
    </header>

    <main>
      <!-- Hero -->
      <section id="hero" class="relative py-20 px-4 text-center">
        <h1 class="text-5xl font-extrabold tracking-tight text-slate-900 mb-6">Advocates & Corporate Counsels</h1>
        <p class="mx-auto max-w-2xl text-lg text-slate-600 mb-10">Professional legal representation and corporate advisory services in Lahore, Pakistan. Dedicated to protecting your interests with integrity and expertise.</p>
        <div class="flex justify-center gap-4">
          <UButton href="#contact" class="bg-(--brand)">Get Legal Advice</UButton>
          <UButton href="tel:+924235750778" variant="outline" class="border-(--brand) text-(--brand)">Call {{ b?.phone }}</UButton>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 bg-(--brand-soft)">
        <div class="mx-auto max-w-4xl px-4">
          <h2 class="text-3xl font-bold mb-6">About Crown Law Chambers</h2>
          <p class="text-lg text-slate-700 mb-4">Crown Law Chambers is a premier law firm based in the heart of Lahore, dedicated to providing comprehensive legal and corporate counsel. We specialize in navigating complex legal landscapes to deliver solutions tailored to your unique requirements.</p>
          <p class="text-lg text-slate-700">Our firm is built on a foundation of professional excellence and deep local legal knowledge. Whether you are an individual seeking advocacy or a business requiring corporate guidance, our experienced team is committed to the highest standards of professional conduct.</p>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20">
        <div class="mx-auto max-w-6xl px-4">
          <div class="flex items-center justify-between mb-10">
            <h2 class="text-3xl font-bold">Client Feedback</h2>
            <div class="flex items-center gap-2">
              <span class="text-2xl font-bold">{{ b?.review_rating || 0 }}</span>
              <UIcon name="i-lucide-star" class="text-yellow-400 size-6" />
              <span class="text-slate-500">({{ b?.review_count || 0 }} reviews)</span>
            </div>
          </div>
          <div class="grid md:grid-cols-2 gap-6">
            <div v-for="review in b?.user_reviews?.slice(0, 4)" :key="review.review_id" class="p-6 border border-slate-200 rounded-xl bg-white shadow-sm">
              <div class="flex items-center gap-4 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <p class="font-bold">{{ review.Name }}</p>
                  <p class="text-sm text-slate-500">{{ review.When }}</p>
                </div>
              </div>
              <p class="text-slate-700">{{ review.Description || review.text_original }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 border-t border-slate-200">
        <div class="mx-auto max-w-5xl px-4 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
            <p class="mb-8 text-slate-600">Contact us for professional legal counsel. We are here to guide you through your legal matters with clarity and care.</p>
            <div class="space-y-4">
              <div class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ b?.phone }}</div>
              <div class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ b?.address }}</div>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-(--brand-soft) p-6 rounded-xl">
            <div class="space-y-4">
              <div>
                <label class="block text-sm font-medium mb-1">Name</label>
                <input v-model="form.name" required type="text" class="w-full p-2 border border-slate-300 rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Email</label>
                <input v-model="form.email" required type="email" class="w-full p-2 border border-slate-300 rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Message</label>
                <textarea v-model="form.message" required rows="4" class="w-full p-2 border border-slate-300 rounded-md"></textarea>
              </div>
              <input v-model="form.website" type="text" class="hidden" tabindex="-1" aria-hidden="true" />
              <UButton type="submit" :disabled="status === 'sending'" class="w-full bg-(--brand)">Send Enquiry</UButton>
              <p v-if="status === 'success'" class="text-sm text-green-600">This form opens your email app with your message ready to send. If it did not, contact us directly at our phone number.</p>
            </div>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-slate-900 text-white py-12 px-4 text-center">
      <p class="font-bold text-lg mb-2">Crown Law Chambers</p>
      <p class="text-slate-400 mb-4 text-sm max-w-md mx-auto">Providing expert advocacy and corporate counsel services in Lahore since 2022.</p>
      <p class="text-slate-500 text-xs">© {{ new Date().getFullYear() }} Crown Law Chambers. All rights reserved.</p>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-0 w-full bg-white border-t border-slate-200 p-3 flex gap-2 pb-[env(safe-area-inset-bottom)]">
      <UButton href="tel:+924235750778" class="flex-1 bg-(--brand)">Call Now</UButton>
      <UButton href="#contact" variant="outline" class="flex-1 border-(--brand) text-(--brand)">Enquire</UButton>
    </div>
  </div>
</template>

<style>
html { scroll-behavior: smooth; }
</style>
