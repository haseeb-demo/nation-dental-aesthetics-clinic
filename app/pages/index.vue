<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {})

// Mandatory Open Graph Images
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

const title = computed(() => {
  const t = cleanString(b.value?.title) || 'Nation Dental Aesthetics Clinic'
  const c = cleanString(b.value?.complete_address?.city) || 'Karachi'
  const cat = cleanString(b.value?.category) || 'Dental Clinic'
  return `${t} | ${cat} in ${c}`
})

const description = computed(() => {
  return cleanString(b.value?.description) || 'Nation Dental Aesthetics Clinic in Mehmoodabad, Karachi offers exceptional dental care, professional treatments, and a comfortable patient experience with top-rated experts.'
})

useSeoMeta({
  title: title,
  description: description,
  ogTitle: title,
  ogDescription: description,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: title,
  twitterDescription: description,
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'Nation Dental Aesthetics Clinic')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const bizPhone = computed(() => cleanString(b.value?.phone) || '+92 371 2499889')
const bizRating = computed(() => safeNumber(b.value?.review_rating) || 4.9)
const bizReviewCount = computed(() => safeNumber(b.value?.review_count) || 33)

const addressObj = computed(() => b.value?.complete_address || {})
const fullAddressStr = computed(() => {
  const addr = addressObj.value
  const parts = [
    cleanString(addr.street),
    cleanString(addr.borough),
    cleanString(addr.city),
    cleanString(addr.postal_code),
    cleanString(addr.country)
  ].filter(Boolean)
  return parts.length > 0 ? parts.join(', ') : cleanString(b.value?.address) || 'Mehmoodabad, Karachi, Pakistan'
})

const mapSrc = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lon = safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude)
  if (lat !== null && lon !== null) {
    return `https://maps.google.com/maps?q=${lat},${lon}&z=16&output=embed`
  }
  const encoded = encodeURIComponent(fullAddressStr.value)
  return `https://maps.google.com/maps?q=${encoded}&z=16&output=embed`
})

const mapDirectionsUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lon = safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude)
  if (lat !== null && lon !== null) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lon}`
  }
  const encoded = encodeURIComponent(fullAddressStr.value)
  return `https://www.google.com/maps/dir/?api=1&destination=${encoded}`
})

const thumbnail = computed(() => cleanString(b.value?.thumbnail))
const images = computed(() => safeArray<string>(b.value?.images))

const userReviews = computed(() => {
  const reviews = safeArray<any>(b.value?.user_reviews)
  const extended = safeArray<any>(b.value?.user_reviews_extended)
  const merged = [...reviews, ...extended]
  const seen = new Set()
  return merged.filter(r => {
    const id = r?.review_id || r?.Name
    if (!id || seen.has(id)) return false
    seen.add(id)
    const text = cleanString(r?.text_original || r?.text_translated || r?.Description)
    return text.length > 0
  }).slice(0, 6)
})

const openHours = computed(() => b.value?.open_hours || {})
const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const currentDayName = ref('')
onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || undefined
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    currentDayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDayName.value = days[new Date().getDay()]
  }
})

// Mobile menu state
const mobileMenuOpen = ref(false)
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Contact form state
const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // honeypot
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

const handleContactSubmit = () => {
  formErrorMessage.value = ''
  
  if (formWebsite.value) {
    // Honeypot triggered, silently fail with success appearance
    formStatus.value = 'success'
    return
  }

  const name = cleanString(formName.value)
  const email = cleanString(formEmail.value)
  const message = cleanString(formMessage.value)

  if (!name) {
    formErrorMessage.value = 'Please enter your name.'
    formStatus.value = 'error'
    return
  }
  if (!email || !email.includes('@') || !email.includes('.')) {
    formErrorMessage.value = 'Please enter a valid email address.'
    formStatus.value = 'error'
    return
  }
  if (!message) {
    formErrorMessage.value = 'Please enter your message.'
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  const recipient = cleanString(b.value?.emails?.[0]) || 'info@nationdental.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(formPhone.value) || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formErrorMessage.value = 'Could not open your email application automatically. Please reach us directly.'
  }
}
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 font-sans antialiased selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-neutral-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg shadow-xs group-hover:scale-105 transition-transform">
            {{ bizTitle.charAt(0) }}
          </div>
          <div>
            <span class="font-semibold text-base sm:text-lg tracking-tight text-neutral-900 block leading-snug">
              {{ bizTitle }}
            </span>
            <span class="text-xs text-neutral-500 font-medium block">
              {{ bizCategory }}
            </span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-neutral-900 hover:text-(--brand) transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ bizPhone }}</span>
          </a>
          <UButton to="#contact" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-4 py-2.5 rounded-xl shadow-xs transition-all">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          type="button" 
          class="md:hidden p-2 rounded-lg text-neutral-700 hover:bg-neutral-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Nav Drawer -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu"
        class="md:hidden absolute top-full left-0 w-full bg-white border-b border-neutral-100 shadow-lg px-6 py-6 flex flex-col gap-4 animate-in fade-in slide-in-from-top-2 duration-200"
      >
        <a href="#about" class="text-base font-medium text-neutral-800 py-2 border-b border-neutral-50" @click="closeMobileMenu">About</a>
        <a href="#services" class="text-base font-medium text-neutral-800 py-2 border-b border-neutral-50" @click="closeMobileMenu">Services</a>
        <a href="#reviews" class="text-base font-medium text-neutral-800 py-2 border-b border-neutral-50" @click="closeMobileMenu">Reviews</a>
        <a href="#hours" class="text-base font-medium text-neutral-800 py-2 border-b border-neutral-50" @click="closeMobileMenu">Hours</a>
        <a href="#location" class="text-base font-medium text-neutral-800 py-2 border-b border-neutral-50" @click="closeMobileMenu">Location</a>
        <a href="#faq" class="text-base font-medium text-neutral-800 py-2 border-b border-neutral-50" @click="closeMobileMenu">FAQ</a>
        
        <div class="pt-4 flex flex-col gap-3">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="flex items-center justify-center gap-2 py-3 rounded-xl bg-neutral-50 font-semibold text-neutral-900 border border-neutral-200">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>Call {{ bizPhone }}</span>
          </a>
          <UButton to="#contact" block class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-xl shadow-xs" @click="closeMobileMenu">
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 md:pt-20 md:pb-32 overflow-hidden bg-gradient-to-b from-(--brand-soft)/40 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 flex flex-col items-start text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white border border-neutral-200 text-xs font-semibold text-(--brand-ink) shadow-2xs mb-6">
                <UIcon name="i-lucide-star" class="size-3.5 text-amber-500 fill-amber-500" />
                <span>{{ bizRating }} Rating from {{ bizReviewCount }} Verified Patients</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 text-balance mb-6">
                {{ bizTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-neutral-600 text-pretty mb-8 max-w-2xl leading-relaxed">
                Experience exceptional dental care and modern aesthetic treatments in {{ addressObj.city || 'Karachi' }}. Professional care focused on your oral health, comfort, and radiant smile.
              </p>

              <div class="flex flex-wrap items-center gap-4 w-full sm:w-auto">
                <UButton to="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-8 py-4 rounded-xl shadow-md transition-all">
                  Book an Appointment
                </UButton>
                <UButton v-if="bizPhone" :to="`tel:${bizPhone}`" color="neutral" variant="outline" size="xl" class="border-neutral-300 text-neutral-800 hover:bg-neutral-50 font-semibold px-6 py-4 rounded-xl">
                  <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
                  <span>Call Us Now</span>
                </UButton>
              </div>

              <div class="mt-12 grid grid-cols-2 sm:grid-cols-3 gap-6 pt-8 border-t border-neutral-200/60 w-full">
                <div>
                  <div class="text-2xl font-bold text-neutral-900">{{ bizRating }}/5</div>
                  <div class="text-xs text-neutral-500 mt-0.5">Google Patient Score</div>
                </div>
                <div>
                  <div class="text-2xl font-bold text-neutral-900">{{ bizReviewCount }}+</div>
                  <div class="text-xs text-neutral-500 mt-0.5">Satisfied Reviews</div>
                </div>
                <div class="col-span-2 sm:col-span-1">
                  <div class="text-2xl font-bold text-neutral-900">Expert</div>
                  <div class="text-xs text-neutral-500 mt-0.5">Dental Care Team</div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/5 rounded-3xl overflow-hidden shadow-2xl bg-neutral-100 border border-neutral-200 relative">
                  <img 
                    v-if="thumbnail" 
                    :src="thumbnail" 
                    :alt="bizTitle" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-heart-pulse" class="size-16 mb-4 opacity-80" />
                    <span class="font-semibold text-lg text-center">{{ bizTitle }}</span>
                  </div>
                  <div class="absolute inset-0 bg-gradient-to-t from-black/40 via-transparent to-transparent pointer-events-none"></div>
                  
                  <div class="absolute bottom-6 left-6 right-6 p-4 rounded-2xl bg-white/90 backdrop-blur-md border border-white/20 shadow-lg">
                    <div class="flex items-center gap-3">
                      <div class="size-10 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0">
                        <UIcon name="i-lucide-shield-check" class="size-5" />
                      </div>
                      <div>
                        <div class="text-sm font-semibold text-neutral-900">Hygienic & Professional Care</div>
                        <div class="text-xs text-neutral-500">Thorough explanations & gentle treatments</div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-neutral-900 text-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center md:text-left">
            <div class="flex items-center gap-4 justify-center md:justify-start">
              <div class="size-12 rounded-2xl bg-white/10 flex items-center justify-center shrink-0 text-cyan-400">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <div class="text-xs text-neutral-400 uppercase tracking-wider font-semibold">Location</div>
                <div class="text-sm font-medium text-white truncate max-w-[200px]">{{ addressObj.city || 'Karachi' }}, {{ addressObj.borough || 'Mehmoodabad' }}</div>
              </div>
            </div>

            <div class="flex items-center gap-4 justify-center md:justify-start">
              <div class="size-12 rounded-2xl bg-white/10 flex items-center justify-center shrink-0 text-cyan-400">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div>
                <div class="text-xs text-neutral-400 uppercase tracking-wider font-semibold">Hours</div>
                <div class="text-sm font-medium text-white">Open Daily (3 PM onwards)</div>
              </div>
            </div>

            <div class="flex items-center gap-4 justify-center md:justify-start">
              <div class="size-12 rounded-2xl bg-white/10 flex items-center justify-center shrink-0 text-cyan-400">
                <UIcon name="i-lucide-phone-call" class="size-6" />
              </div>
              <div>
                <div class="text-xs text-neutral-400 uppercase tracking-wider font-semibold">Direct Contact</div>
                <div class="text-sm font-medium text-white">{{ bizPhone || 'Available' }}</div>
              </div>
            </div>

            <div class="flex items-center gap-4 justify-center md:justify-start">
              <div class="size-12 rounded-2xl bg-white/10 flex items-center justify-center shrink-0 text-cyan-400">
                <UIcon name="i-lucide-award" class="size-6" />
              </div>
              <div>
                <div class="text-xs text-neutral-400 uppercase tracking-wider font-semibold">Patient Trust</div>
                <div class="text-sm font-medium text-white">4.9 / 5.0 Rating</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) mb-3 block">About Our Practice</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-6 text-balance">
                Committed to Gentle, Patient-Centred Dental Aesthetics
              </h2>
              <p class="text-neutral-600 text-lg mb-6 leading-relaxed">
                At {{ bizTitle }}, we believe everyone deserves a healthy, confident smile. Located in {{ addressObj.borough || 'Mehmoodabad' }}, {{ addressObj.city || 'Karachi' }}, our clinic is equipped for complete oral health maintenance and aesthetic enhancements.
              </p>
              <p class="text-neutral-600 text-base mb-8 leading-relaxed">
                Patients consistently highlight our calm, patient atmosphere, thorough explanations during procedures, and meticulous hygiene standards. Whether you require routine scaling and polishing, restorative treatments, or complex dental care, our experienced practitioners ensure a smooth and comfortable experience.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex items-start gap-3 p-4 rounded-2xl bg-neutral-50 border border-neutral-100">
                  <div class="size-8 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <div class="font-semibold text-neutral-900 text-sm">Clean & Hygienic</div>
                    <div class="text-xs text-neutral-500 mt-0.5">Strict sterilization protocols</div>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-4 rounded-2xl bg-neutral-50 border border-neutral-100">
                  <div class="size-8 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <div class="font-semibold text-neutral-900 text-sm">Patient Education</div>
                    <div class="text-xs text-neutral-500 mt-0.5">Clear explanations before every step</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-200/80 relative overflow-hidden">
                <div class="absolute -right-10 -bottom-10 size-60 rounded-full bg-(--brand-soft) opacity-60 pointer-events-none blur-2xl"></div>
                
                <h3 class="text-2xl font-bold text-neutral-900 mb-6">Patient Feedback Highlights</h3>
                
                <div class="space-y-6">
                  <div class="p-5 rounded-2xl bg-white border border-neutral-200/60 shadow-2xs">
                    <div class="flex items-center gap-1 mb-2 text-amber-500">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                    </div>
                    <p class="text-neutral-700 text-sm italic mb-3">
                      "Dr. Asif is calm, patient, and takes the time to explain everything clearly which really helps patients feel comfortable and make informed decisions."
                    </p>
                    <div class="text-xs font-semibold text-neutral-900">— Nabeel Ahmed Khan</div>
                  </div>

                  <div class="p-5 rounded-2xl bg-white border border-neutral-200/60 shadow-2xs">
                    <div class="flex items-center gap-1 mb-2 text-amber-500">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                    </div>
                    <p class="text-neutral-700 text-sm italic mb-3">
                      "Visited from England for my dental treatment... looked after me like family, made me so comfortable throughout the treatment."
                    </p>
                    <div class="text-xs font-semibold text-neutral-900">— Shazad Wahab</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 md:py-28 bg-neutral-50 border-y border-neutral-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) mb-3 block">Professional Dental Services</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-4 text-balance">
              Comprehensive Dental & Aesthetic Care
            </h2>
            <p class="text-neutral-600 text-lg text-pretty">
              Our clinical practice provides specialized dental treatments designed to restore oral health, enhance your smile, and ensure long-term comfort.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl border border-neutral-200/80 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="size-14 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-sparkles" class="size-7" />
                </div>
                <h3 class="text-xl font-bold text-neutral-900 mb-3">Scaling & Polishing</h3>
                <p class="text-neutral-600 text-sm leading-relaxed mb-6">
                  Professional teeth cleaning to remove stubborn plaque, tartar, and surface stains, restoring your teeth's natural shine and maintaining gum health.
                </p>
              </div>
              <div class="pt-4 border-t border-neutral-100 flex items-center justify-between text-sm font-semibold text-(--brand-ink)">
                <span>Gentle Procedure</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-neutral-200/80 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="size-14 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-activity" class="size-7" />
                </div>
                <h3 class="text-xl font-bold text-neutral-900 mb-3">Root Canal Treatment (RCT)</h3>
                <p class="text-neutral-600 text-sm leading-relaxed mb-6">
                  Painless and thorough endodontic treatments performed with utmost precision to save damaged teeth, alleviate pain, and restore full function.
                </p>
              </div>
              <div class="pt-4 border-t border-neutral-100 flex items-center justify-between text-sm font-semibold text-(--brand-ink)">
                <span>Expert Care</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-neutral-200/80 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="size-14 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-smile" class="size-7" />
                </div>
                <h3 class="text-xl font-bold text-neutral-900 mb-3">Dental Aesthetics</h3>
                <p class="text-neutral-600 text-sm leading-relaxed mb-6">
                  Enhance the appearance of your smile with professional cosmetic dental solutions tailored to your unique facial features and personal preferences.
                </p>
              </div>
              <div class="pt-4 border-t border-neutral-100 flex items-center justify-between text-sm font-semibold text-(--brand-ink)">
                <span>Customized Plans</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5">
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) mb-3 block">Why Patients Choose Us</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-6 text-balance">
                Dedicated to Your Comfort and Smile
              </h2>
              <p class="text-neutral-600 text-lg mb-8 leading-relaxed">
                Our patients appreciate our commitment to transparency, professional care, and welcoming environment in Karachi.
              </p>
              <UButton to="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-6 py-3.5 rounded-xl shadow-xs">
                Schedule Your Visit
              </UButton>
            </div>

            <div class="lg:col-span-7">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                <div class="p-6 rounded-3xl bg-neutral-50 border border-neutral-200/80">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-4 font-bold">01</div>
                  <h3 class="text-lg font-bold text-neutral-900 mb-2">Patient-Focused Doctors</h3>
                  <p class="text-neutral-600 text-sm">
                    Practitioners like Dr. Asif and Dr. Taha take time to explain every step, ensuring you feel comfortable and informed.
                  </p>
                </div>

                <div class="p-6 rounded-3xl bg-neutral-50 border border-neutral-200/80">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-4 font-bold">02</div>
                  <h3 class="text-lg font-bold text-neutral-900 mb-2">Hygienic Environment</h3>
                  <p class="text-neutral-600 text-sm">
                    Our clinic is meticulously maintained with strict hygiene and sanitation standards for patient safety.
                  </p>
                </div>

                <div class="p-6 rounded-3xl bg-neutral-50 border border-neutral-200/80">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-4 font-bold">03</div>
                  <h3 class="text-lg font-bold text-neutral-900 mb-2">Affordable Care</h3>
                  <p class="text-neutral-600 text-sm">
                    High-quality dental treatments delivered at fair and accessible rates without compromising on clinical standards.
                  </p>
                </div>

                <div class="p-6 rounded-3xl bg-neutral-50 border border-neutral-200/80">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-4 font-bold">04</div>
                  <h3 class="text-lg font-bold text-neutral-900 mb-2">Convenient Schedule</h3>
                  <p class="text-neutral-600 text-sm">
                    Open afternoon and evening hours daily from 3 PM onwards to fit easily into your busy routine.
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-neutral-900 text-white relative overflow-hidden">
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#fff_1px,transparent_1px)] [background-size:16px_16px] pointer-events-none"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 text-center max-w-3xl">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight mb-4 text-balance">
            Ready for a Brighter, Healthier Smile?
          </h2>
          <p class="text-neutral-300 text-lg mb-8 text-pretty">
            Book your appointment today at Nation Dental Aesthetics Clinic in Mehmoodabad, Karachi.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4">
            <UButton to="#contact" size="xl" class="bg-white text-neutral-900 hover:bg-neutral-100 font-semibold px-8 py-4 rounded-xl shadow-md">
              Book Appointment Now
            </UButton>
            <UButton v-if="bizPhone" :to="`tel:${bizPhone}`" color="neutral" variant="outline" size="xl" class="border-neutral-700 text-white hover:bg-white/10 font-semibold px-6 py-4 rounded-xl">
              Call {{ bizPhone }}
            </UButton>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div>
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) mb-3 block">Patient Testimonials</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 text-balance">
                Selected Reviews from Our Patients
              </h2>
            </div>
            <div class="flex items-center gap-3 bg-neutral-50 px-5 py-3 rounded-2xl border border-neutral-200">
              <div class="text-3xl font-bold text-neutral-900">{{ bizRating }}</div>
              <div>
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                </div>
                <div class="text-xs text-neutral-500 mt-0.5">Based on {{ bizReviewCount }} Google reviews</div>
              </div>
            </div>
          </div>

          <div v-if="userReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(review, index) in userReviews" 
              :key="review.review_id || index"
              class="bg-neutral-50 p-8 rounded-3xl border border-neutral-200/80 flex flex-col justify-between shadow-2xs hover:shadow-md transition-shadow"
            >
              <div>
                <div class="flex items-center justify-between mb-4">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-3.5 fill-amber-500" />
                  </div>
                  <span class="text-xs text-neutral-400 font-medium">{{ review.When || 'Recent' }}</span>
                </div>

                <p class="text-neutral-700 text-sm leading-relaxed mb-6 line-clamp-6">
                  "{{ review.text_original || review.text_translated || review.Description }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-neutral-200/60">
                <div v-if="review.ProfilePicture" class="size-10 rounded-full overflow-hidden bg-neutral-200 shrink-0">
                  <img :src="review.ProfilePicture" :alt="review.Name || 'Patient'" class="w-full h-full object-cover" referrerpolicy="no-referrer" @error="($event.target as HTMLElement).style.display = 'none'" />
                </div>
                <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-sm shrink-0">
                  {{ (review.Name || 'P').charAt(0) }}
                </div>
                <div>
                  <div class="font-semibold text-neutral-900 text-sm">{{ review.Name || 'Verified Patient' }}</div>
                  <div class="text-xs text-neutral-500">Google Review</div>
                </div>
              </div>
            </div>
          </div>

          <div v-else class="text-center py-12 text-neutral-500">
            Reviews are currently being updated. Visit our Google Maps listing for more patient feedback.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 md:py-28 bg-neutral-50 border-y border-neutral-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5">
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) mb-3 block">Clinic Timings</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-6 text-balance">
                Opening Hours
              </h2>
              <p class="text-neutral-600 text-lg mb-8 leading-relaxed">
                We are open daily during afternoon and evening hours to accommodate your schedule. Plan your visit accordingly.
              </p>
              <div class="p-6 rounded-3xl bg-(--brand-soft) border border-sky-100 flex items-start gap-4">
                <div class="size-10 rounded-xl bg-(--brand) text-white flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-calendar-days" class="size-5" />
                </div>
                <div>
                  <div class="font-semibold text-(--brand-ink) text-sm">Daily Service</div>
                  <div class="text-xs text-neutral-600 mt-1">Appointments and walk-ins welcome during operational hours.</div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white rounded-3xl border border-neutral-200/80 overflow-hidden shadow-xs">
                <div class="divide-y divide-neutral-100">
                  <div 
                    v-for="day in daysOrder" 
                    :key="day"
                    class="px-6 py-4 flex items-center justify-between text-sm transition-colors"
                    :class="[currentDayName === day ? 'bg-(--brand-soft)/50 font-semibold' : 'hover:bg-neutral-50/50']"
                  >
                    <div class="flex items-center gap-3">
                      <span class="text-neutral-900 w-28">{{ day }}</span>
                      <span v-if="currentDayName === day" class="inline-flex items-center px-2 py-0.5 rounded-full text-[10px] font-bold bg-(--brand) text-white">Today</span>
                    </div>
                    <div class="text-neutral-600 font-medium">
                      <template v-if="openHours[day] && openHours[day].length > 0">
                        {{ openHours[day].join(', ') }}
                      </template>
                      <template v-else>
                        Closed
                      </template>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) mb-3 block">Find Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-4 text-balance">
              Clinic Location & Directions
            </h2>
            <p class="text-neutral-600 text-lg text-pretty">
              Conveniently located in Mehmoodabad, Karachi, opposite Sindh Bank.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-200/80 flex flex-col justify-between">
              <div>
                <h3 class="text-xl font-bold text-neutral-900 mb-6">Contact & Address</h3>
                
                <div class="space-y-6">
                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs text-neutral-500 font-medium uppercase tracking-wider mb-1">Address</div>
                      <div class="text-sm font-semibold text-neutral-900 leading-snug">{{ fullAddressStr }}</div>
                    </div>
                  </div>

                  <div v-if="bizPhone" class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs text-neutral-500 font-medium uppercase tracking-wider mb-1">Phone</div>
                      <a :href="`tel:${bizPhone}`" class="text-sm font-semibold text-(--brand) hover:underline">{{ bizPhone }}</a>
                    </div>
                  </div>
                </div>
              </div>

              <div class="mt-8 pt-6 border-t border-neutral-200/60">
                <UButton 
                  :to="mapDirectionsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  block 
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3.5 rounded-xl shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions in Google Maps</span>
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-16/10 rounded-3xl overflow-hidden border border-neutral-200 shadow-lg bg-neutral-100">
                <iframe 
                  :src="mapSrc" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 md:py-28 bg-neutral-50 border-y border-neutral-200/60">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) mb-3 block">Common Questions</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-4 text-balance">
              Frequently Asked Questions
            </h2>
            <p class="text-neutral-600 text-lg text-pretty">
              Find answers to common inquiries about our clinic, appointments, and services.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-neutral-200/80 p-6 shadow-2xs open:shadow-md transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-base list-none">
                <span>What are the clinic opening hours?</span>
                <span class="size-8 rounded-full bg-neutral-100 flex items-center justify-center text-neutral-500 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-4" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                We are open daily. Monday through Saturday our hours are 3:00 PM to 10:30 PM, and on Sunday from 5:00 PM to 10:30 PM.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-neutral-200/80 p-6 shadow-2xs open:shadow-md transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-base list-none">
                <span>Where is the clinic located?</span>
                <span class="size-8 rounded-full bg-neutral-100 flex items-center justify-center text-neutral-500 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-4" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                Our clinic is located at Plot no. 259, Mehmoodabad Number 3, opposite Sindh Bank, Mehmoodabad, Karachi, 75460, Pakistan.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-neutral-200/80 p-6 shadow-2xs open:shadow-md transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-base list-none">
                <span>How can I book an appointment?</span>
                <span class="size-8 rounded-full bg-neutral-100 flex items-center justify-center text-neutral-500 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-4" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                You can easily book an appointment by calling us directly at {{ bizPhone }} or by filling out the contact form on our website.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-neutral-200/80 p-6 shadow-2xs open:shadow-md transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-base list-none">
                <span>What dental services do you offer?</span>
                <span class="size-8 rounded-full bg-neutral-100 flex items-center justify-center text-neutral-500 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-4" />
                </span>
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                We offer professional dental cleaning (scaling and polishing), root canal treatments (RCT), general oral health evaluations, and specialized dental aesthetics.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact & Contact Form Section -->
      <section id="contact" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 flex flex-col justify-between">
              <div>
                <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) mb-3 block">Get In Touch</span>
                <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-6 text-balance">
                  Schedule Your Visit or Send an Enquiry
                </h2>
                <p class="text-neutral-600 text-base mb-8 leading-relaxed">
                  Have questions about our treatments or want to book an appointment? Contact us directly or use the form to prepare your message.
                </p>

                <div class="space-y-6">
                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs text-neutral-500 font-medium uppercase tracking-wider mb-1">Phone</div>
                      <a :href="`tel:${bizPhone}`" class="text-sm font-semibold text-neutral-900 hover:text-(--brand)">{{ bizPhone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <div class="text-xs text-neutral-500 font-medium uppercase tracking-wider mb-1">Location</div>
                      <div class="text-sm font-semibold text-neutral-900 leading-snug">{{ fullAddressStr }}</div>
                    </div>
                  </div>
                </div>
              </div>

              <div class="mt-12 p-6 rounded-3xl bg-(--brand-soft) border border-sky-100">
                <div class="text-sm font-semibold text-(--brand-ink) mb-1">Friendly Patient Care</div>
                <p class="text-xs text-neutral-600">Our team is ready to answer your questions and provide comfortable treatment.</p>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-200/80 shadow-xs">
                <h3 class="text-xl font-bold text-neutral-900 mb-2">Send Us a Message</h3>
                <p class="text-sm text-neutral-600 mb-6">Fill out the details below to prepare your message.</p>

                <form @submit.prevent="handleContactSubmit" class="space-y-5" novalidate>
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                  </div>

                  <div>
                    <label for="name" class="block text-xs font-semibold uppercase tracking-wider text-neutral-700 mb-2">Your Name <span class="text-red-500">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="formName" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Enter your full name" 
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <div>
                      <label for="email" class="block text-xs font-semibold uppercase tracking-wider text-neutral-700 mb-2">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="formEmail" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        placeholder="your.email@example.com" 
                        class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      />
                    </div>
                    <div>
                      <label for="phone" class="block text-xs font-semibold uppercase tracking-wider text-neutral-700 mb-2">Phone Number (Optional)</label>
                      <input 
                        type="tel" 
                        id="phone" 
                        v-model="formPhone" 
                        maxlength="30"
                        autocomplete="tel"
                        placeholder="+92 ..." 
                        class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      />
                    </div>
                  </div>

                  <div>
                    <label for="message" class="block text-xs font-semibold uppercase tracking-wider text-neutral-700 mb-2">Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="message" 
                      v-model="formMessage" 
                      required 
                      maxlength="2000" 
                      rows="4" 
                      placeholder="How can we help you with your dental care?"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 border border-red-200 text-red-700 text-sm" aria-live="polite">
                    {{ formErrorMessage }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-sm" aria-live="polite">
                    Your email application should have opened with your message ready. If it did not, please contact us directly at {{ bizPhone }}.
                  </div>

                  <div class="pt-2">
                    <button 
                      type="submit" 
                      :disabled="formStatus === 'sending'"
                      class="w-full sm:w-auto px-8 py-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm shadow-md transition-all disabled:opacity-50 flex items-center justify-center gap-2"
                    >
                      <span>Send Message</span>
                      <UIcon name="i-lucide-send" class="size-4" />
                    </button>
                    <p class="text-xs text-neutral-500 mt-3">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-white pt-16 pb-24 md:pb-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 mb-12">
          <div>
            <div class="font-bold text-lg mb-3 text-white">{{ bizTitle }}</div>
            <p class="text-sm text-neutral-400 leading-relaxed mb-4">
              Professional dental aesthetics and clinical care in {{ addressObj.city || 'Karachi' }}.
            </p>
            <div class="text-xs text-neutral-500">
              © {{ new Date().getFullYear() }} {{ bizTitle }}. All rights reserved.
            </div>
          </div>

          <div>
            <div class="font-semibold text-sm text-white uppercase tracking-wider mb-4">Quick Links</div>
            <ul class="space-y-2.5 text-sm text-neutral-400">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div>
            <div class="font-semibold text-sm text-white uppercase tracking-wider mb-4">Contact Info</div>
            <ul class="space-y-2.5 text-sm text-neutral-400">
              <li v-if="bizPhone"><a :href="`tel:${bizPhone}`" class="hover:text-white transition-colors">{{ bizPhone }}</a></li>
              <li class="leading-snug">{{ fullAddressStr }}</li>
            </ul>
          </div>

          <div>
            <div class="font-semibold text-sm text-white uppercase tracking-wider mb-4">Operating Hours</div>
            <div class="text-sm text-neutral-400 space-y-1">
              <div>Mon - Sat: 3:00 PM – 10:30 PM</div>
              <div>Sun: 5:00 PM – 10:30 PM</div>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500 gap-4">
          <div>Professional Healthcare Services</div>
          <div class="flex items-center gap-6">
            <a href="#main-content" class="hover:text-neutral-300">Back to top ↑</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-neutral-100 text-neutral-900 font-semibold text-sm border border-neutral-200">
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <UButton to="#contact" class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold py-3 rounded-xl shadow-xs justify-center">
        Book Visit
      </UButton>
    </div>
  </div>
</template>
