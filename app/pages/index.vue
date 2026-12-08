<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', { default: () => null })

const navOpen = ref(false)
const today = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

const cleanString = (val: unknown): string => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
const safeArray = <T = unknown>(val: unknown): T[] => (Array.isArray(val) ? (val as T[]) : [])

const businessName = computed(() => cleanString(b.value?.title) || 'Dental Clinic')
const address = computed(() => cleanString(b.value?.address))
const phone = computed(() => cleanString(b.value?.phone))

const reviews = computed(() => {
  const all = safeArray(b.value?.user_reviews)
  const map = new Map()
  for (const r of all) if (r?.review_id) map.set(r.review_id, r)
  return Array.from(map.values()).slice(0, 6)
})

const schemaOrg = computed(() => ({
  '@context': 'https://schema.org',
  '@type': 'Dentist',
  name: businessName.value,
  address: {
    '@type': 'PostalAddress',
    streetAddress: b.value?.complete_address?.street,
    addressLocality: b.value?.complete_address?.city,
    postalCode: b.value?.complete_address?.postal_code,
    addressCountry: 'PK'
  },
  telephone: phone.value,
  aggregateRating: {
    '@type': 'AggregateRating',
    ratingValue: b.value?.review_rating || 0,
    reviewCount: b.value?.review_count || 0
  }
}))

useHead({
  title: `${businessName.value} | Dental Clinic in Karachi`,
  meta: [
    { name: 'description', content: `Professional dental services in Clifton, Karachi. Dr. Sana Mateen offers implants, fillings, and comprehensive oral care. ${b.value?.review_rating || 5} star rating.` }
  ],
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSchemaOrg([
  defineWebPage({ name: businessName.value }),
  defineLocalBusiness(schemaOrg.value as any)
])

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })
</script>

<template>
  <div class="bg-white text-gray-900 font-sans" style="--brand: #0f766e; --brand-dark: #0f5e55; --brand-soft: #f0fdfa; --brand-ink: #064e3b;">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <a href="#main" class="sr-only">Skip to content</a>
        <div class="text-xl font-bold text-(--brand-ink) truncate">{{ businessName }}</div>
        
        <div class="hidden md:flex gap-8 font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        
        <UButton :to="`tel:${phone}`" icon="i-lucide-phone" color="teal" variant="solid">Call Now</UButton>
      </nav>
    </header>

    <main id="main">
      <section class="max-w-7xl mx-auto px-4 py-20 md:py-32">
        <h1 class="text-5xl md:text-7xl font-extrabold tracking-tight mb-6 text-balance">{{ businessName }}</h1>
        <p class="text-xl text-gray-600 mb-10 max-w-2xl">Specialist dental care and implant centre in Clifton, Karachi. Dedicated to patient comfort and oral health excellence.</p>
        <div class="flex gap-4">
          <UButton href="#contact" variant="solid" size="lg">Book Appointment</UButton>
          <UButton href="#location" variant="outline" size="lg">Get Directions</UButton>
        </div>
      </section>

      <section id="about" class="bg-(--brand-soft) py-20">
        <div class="max-w-4xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-8">Professional Dental Care</h2>
          <p class="text-lg leading-relaxed mb-6">Our clinic offers a wide range of dental services, including dental implants, fillings, scaling, and polishing, performed with high standards of hygiene and patient care.</p>
          <p class="text-lg leading-relaxed">Located at The Doctors Plaza, Clifton, we aim to provide a comfortable and professional environment for all your dental needs.</p>
        </div>
      </section>

      <section id="reviews" class="max-w-7xl mx-auto px-4 py-20">
        <h2 class="text-3xl font-bold mb-12">Selected Reviews</h2>
        <div class="grid md:grid-cols-2 gap-8">
          <div v-for="rev in reviews" :key="rev.review_id" class="border border-gray-200 rounded-xl p-6 shadow-sm">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="md" />
              <div>
                <div class="font-bold">{{ rev.Name }}</div>
                <div class="text-sm text-gray-500">{{ rev.When }}</div>
              </div>
            </div>
            <p class="text-gray-700 line-clamp-4">{{ rev.text_original || rev.Description }}</p>
          </div>
        </div>
      </section>

      <section id="contact" class="max-w-7xl mx-auto px-4 py-20">
        <h2 class="text-3xl font-bold mb-12">Contact Us</h2>
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <div class="space-y-6">
              <div class="flex items-center gap-4">
                <UIcon name="i-lucide-map-pin" class="text-(--brand) size-6" />
                <span>{{ address }}</span>
              </div>
              <div class="flex items-center gap-4">
                <UIcon name="i-lucide-phone" class="text-(--brand) size-6" />
                <span>{{ phone }}</span>
              </div>
            </div>
          </div>
          <form class="space-y-4">
            <input type="hidden" name="website" tabindex="-1" autocomplete="off" aria-hidden="true" />
            <label class="block font-medium">Name</label>
            <input required type="text" class="w-full p-3 border rounded-lg" name="name" />
            
            <label class="block font-medium">Email</label>
            <input required type="email" class="w-full p-3 border rounded-lg" name="email" />
            
            <label class="block font-medium">Message</label>
            <textarea required rows="4" class="w-full p-3 border rounded-lg" name="message"></textarea>
            
            <button type="submit" class="bg-(--brand) text-white px-6 py-3 rounded-lg w-full font-bold">Send Enquiry</button>
            <p class="text-xs text-gray-500">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="border-t py-10 text-center text-sm text-gray-500">
      &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
    </footer>

    <div class="md:hidden fixed bottom-0 w-full bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${phone}`" class="flex-1 justify-center">Call</UButton>
      <UButton href="#contact" class="flex-1 justify-center" variant="outline">Message</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
