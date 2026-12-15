<script setup lang="ts">
/**
 * B. Clark Law Firm PLLC - Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

import { computed, ref, onMounted } from 'vue'
import { 
  defineLocalBusiness, 
  useSchemaOrg, 
  defineWebPage, 
  defineWebSite,
  defineQuestion,
  defineFAQPage
} from '#imports'

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// --- Business Data Mapping & Normalization ---
const b = computed(() => {
  const data = live.value || {}
  
  // Clean coordinates
  const lat = typeof data.latitude === 'number' ? data.latitude : null
  const lng = typeof data.longitude === 'number' ? data.longitude : (typeof data.longtitude === 'number' ? data.longtitude : null)

  // Merge and deduplicate reviews
  const reviews = [
    ...(Array.isArray(data.user_reviews) ? data.user_reviews : []),
    ...(Array.isArray(data.user_reviews_extended) ? data.user_reviews_extended : [])
  ].filter((r, index, self) => 
    r && (r.review_id ? self.findIndex(s => s.review_id === r.review_id) === index : true)
  )

  return {
    ...data,
    latitude: lat,
    longitude: lng,
    reviews: reviews.filter(r => (r?.Description || r?.text_original || r?.text_translated)),
    categories: Array.isArray(data.categories) ? data.categories : [],
    about: Array.isArray(data.about) ? data.about : []
  }
})

// --- SEO & Metadata ---
const businessTitle = computed(() => b.value?.title || 'B. Clark Law Firm PLLC')
const city = computed(() => b.value?.complete_address?.city || 'Tempe')
const category = computed(() => b.value?.category || 'Law Firm')

useSeoMeta({
  title: `${businessTitle.value} | ${category.value} in ${city.value}, AZ`,
  description: `B. Clark Law Firm PLLC offers professional legal services including Divorce, Family Law, and Estate Planning in Tempe, Arizona. Available 24 hours on weekdays.`,
  ogTitle: `${businessTitle.value} | Legal Services in Tempe`,
  ogDescription: `Professional legal representation for Arizona families. Specialized in Divorce and Estate Planning.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// Mandatory OG Images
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

// --- Structured Data ---
useSchemaOrg([
  defineWebSite({
    name: businessTitle.value,
  }),
  defineWebPage(),
  defineLocalBusiness({
    name: businessTitle.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country,
    },
    geo: b.value?.latitude && b.value?.longitude ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude,
    } : undefined,
    telephone: b.value?.phone,
    openingHoursSpecification: [
      { dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday'], opens: '00:00', closes: '23:59' }
    ],
    image: b.value?.thumbnail,
    priceRange: '$$',
  })
])

// --- State & Interaction ---
const mobileMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
  
  // Close menu on ESC
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') mobileMenuOpen.value = false
  })
})

const toggleMenu = () => mobileMenuOpen.value = !mobileMenuOpen.value
const closeMenu = () => mobileMenuOpen.value = false

// --- Contact Form Logic ---
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleFormSubmit = () => {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  // Basic validation
  if (!form.value.name.trim() || !form.value.email.trim() || !form.value.message.trim()) {
    return
  }

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const mailtoUrl = `mailto:bernitaclark@gmail.com?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  // Reset after short delay to show "Check your email app"
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// --- Helpers ---
const formatDay = (day: string) => {
  const hours = b.value?.open_hours?.[day]
  if (!hours || (Array.isArray(hours) && hours[0] === 'Closed')) return 'Closed'
  return Array.isArray(hours) ? hours.join(', ') : hours
}

const navLinks = [
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Location', to: '#location' },
  { label: 'Contact', to: '#contact' },
]

// Professional Stock Image Fallbacks (Unsplash IDs)
const stockImages = {
  hero: 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=1200', // Courtroom/Books
  divorce: 'https://images.unsplash.com/photo-1507679799987-c73779587ccf?auto=format&fit=crop&q=80&w=600', // Handshake/Agreement
  estate: 'https://images.unsplash.com/photo-1450101499163-c8848c66ca85?auto=format&fit=crop&q=80&w=600', // Signing documents
  family: 'https://images.unsplash.com/photo-1591115765373-520b7a21769b?auto=format&fit=crop&q=80&w=600'  // Family/Home
}

definePageMeta({
  colorMode: 'light'
})
</script>

<template>
  <div class="min-h-dvh bg-white font-sans text-slate-900 scroll-smooth selection:bg-blue-100">
    <!-- Skip to Content -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:bg-white focus:px-4 focus:py-2 focus:shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <a href="#" class="text-xl font-bold tracking-tight text-slate-900">
            {{ businessTitle }}
          </a>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden items-center gap-8 md:flex">
          <template v-for="link in navLinks" :key="link.to">
            <a :href="link.to" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">
              {{ link.label }}
            </a>
          </template>
          <UButton 
            :to="`tel:${b?.phone}`" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6"
            size="md"
          >
            Call Us
          </UButton>
        </div>

        <!-- Mobile Nav Toggle -->
        <button 
          @click="toggleMenu"
          class="md:hidden p-2 text-slate-600 outline-hidden"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <span class="sr-only">Open menu</span>
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu"
        class="fixed inset-x-0 top-[65px] bottom-0 z-50 bg-white md:hidden"
      >
        <div class="flex flex-col gap-4 p-6">
          <template v-for="link in navLinks" :key="link.to">
            <a 
              :href="link.to" 
              @click="closeMenu"
              class="text-lg font-medium text-slate-900 border-b border-slate-50 pb-2"
            >
              {{ link.label }}
            </a>
          </template>
          <UButton 
            :to="`tel:${b?.phone}`"
            block
            class="mt-4 bg-(--brand) text-white py-4"
          >
            Call {{ b?.phone }}
          </UButton>
        </div>
      </div>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-slate-50 py-16 lg:py-24">
        <div class="mx-auto grid max-w-7xl gap-12 px-4 sm:px-6 lg:grid-cols-2 lg:items-center lg:px-8">
          <div class="max-w-2xl">
            <UBadge v-if="b?.category" variant="soft" class="mb-4 bg-blue-50 text-blue-700">
              {{ b.category }}
            </UBadge>
            <h1 class="text-4xl font-extrabold tracking-tight text-slate-900 sm:text-6xl text-balance">
              Dedicated Legal Advocacy for <span class="text-(--brand-ink)">Arizona Families</span>.
            </h1>
            <p class="mt-6 text-lg leading-8 text-slate-600 text-pretty">
              Navigating family law transitions requires compassion and precision. B. Clark Law Firm PLLC provides 
              steadfast representation in Tempe, specializing in divorce, estate planning, and family law matters 
              to secure your future.
            </p>
            <div class="mt-10 flex flex-wrap gap-4">
              <UButton 
                to="#contact" 
                class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-3 rounded-lg text-lg font-semibold shadow-lg"
              >
                Schedule Consultation
              </UButton>
              <UButton 
                v-if="b?.phone"
                variant="outline" 
                :to="`tel:${b.phone}`"
                class="border-slate-200 text-slate-700 hover:bg-slate-100 px-8 py-3 rounded-lg text-lg"
              >
                Call (602) 418-0414
              </UButton>
            </div>
            
            <div v-if="b?.review_rating" class="mt-8 flex items-center gap-4">
              <div class="flex text-amber-400">
                <UIcon name="i-lucide-star" v-for="i in 5" :key="i" :class="i <= Math.round(b.review_rating) ? 'fill-amber-400' : 'text-slate-200'" />
              </div>
              <span class="text-sm font-medium text-slate-600">
                {{ b.review_rating }} Rating based on {{ b.review_count }} reviews
              </span>
            </div>
          </div>
          
          <div class="relative aspect-4/3 overflow-hidden rounded-2xl shadow-2xl lg:aspect-square">
            <img 
              :src="stockImages.hero"
              alt="Professional legal consultation environment"
              class="size-full object-cover"
              loading="eager"
              fetchpriority="high"
              referrerpolicy="no-referrer"
              decoding="async"
            />
            <div class="absolute inset-0 bg-linear-to-t from-slate-900/40 via-transparent"></div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-slate-100 bg-white py-8">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-clock" class="mb-2 size-6 text-(--brand-ink)" />
              <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Available</span>
              <span class="mt-1 font-bold text-slate-900">24/5 Service</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-map-pin" class="mb-2 size-6 text-(--brand-ink)" />
              <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Located in</span>
              <span class="mt-1 font-bold text-slate-900">{{ b?.complete_address?.city || 'Tempe' }}</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-accessibility" class="mb-2 size-6 text-(--brand-ink)" />
              <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Facility</span>
              <span class="mt-1 font-bold text-slate-900">Accessible Entry</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-briefcase" class="mb-2 size-6 text-(--brand-ink)" />
              <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Specialty</span>
              <span class="mt-1 font-bold text-slate-900">Family Law</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-20 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2 lg:items-center">
            <div class="order-2 lg:order-1">
              <div class="relative aspect-square max-w-md mx-auto lg:max-w-none overflow-hidden rounded-2xl">
                <img 
                  :src="stockImages.estate" 
                  alt="Legal documentation preparation" 
                  class="size-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
              </div>
            </div>
            <div class="order-1 lg:order-2">
              <h2 class="text-3xl font-bold text-slate-900 sm:text-4xl">About the Firm</h2>
              <div class="mt-6 space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  B. Clark Law Firm PLLC, led by experienced legal counsel, is a cornerstone of the Tempe community, 
                  providing comprehensive legal support for families navigating the complexities of Arizona law. 
                  Our office is conveniently located at the Rio Salado Parkway, serving the greater Phoenix area.
                </p>
                <p>
                  We understand that legal matters involving family and estate planning are deeply personal. 
                  That's why we focus on delivering a professional environment that is both accessible and 
                  resourceful. With a wheelchair-accessible facility and flexible weekday availability, 
                  we strive to make legal counsel reachable for all members of our community.
                </p>
              </div>
              
              <div class="mt-10 grid grid-cols-1 gap-6 sm:grid-cols-2">
                <div v-for="group in b.about" :key="group.id" class="space-y-3">
                  <h3 class="font-bold text-slate-900">{{ group.name }}</h3>
                  <ul class="space-y-2">
                    <li v-for="opt in group.options.filter(o => o.enabled)" :key="opt.name" class="flex items-center gap-2 text-sm text-slate-600">
                      <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-500" />
                      {{ opt.name }}
                    </li>
                  </ul>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 bg-slate-50 py-20 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Comprehensive Legal Expertise</h2>
            <p class="mt-4 text-lg text-slate-600">
              Specialized representation tailored to the unique needs of families and individuals in Arizona.
            </p>
          </div>

          <div class="mt-16 grid gap-8 md:grid-cols-3">
            <!-- Divorce Law -->
            <div class="group relative flex flex-col overflow-hidden rounded-2xl bg-white shadow-sm transition-all hover:-translate-y-1 hover:shadow-xl">
              <div class="aspect-video overflow-hidden">
                <img :src="stockImages.divorce" alt="Divorce Law Representation" class="size-full object-cover transition-transform duration-500 group-hover:scale-110" loading="lazy" />
              </div>
              <div class="flex grow flex-col p-8">
                <h3 class="text-xl font-bold text-slate-900">Divorce & Separation</h3>
                <p class="mt-4 text-slate-600 leading-relaxed">
                  Navigating the dissolution of a marriage requires both legal acumen and empathy. We assist clients in managing asset division, mediation, and legal filings with professional care.
                </p>
              </div>
            </div>

            <!-- Estate Planning -->
            <div class="group relative flex flex-col overflow-hidden rounded-2xl bg-white shadow-sm transition-all hover:-translate-y-1 hover:shadow-xl">
              <div class="aspect-video overflow-hidden">
                <img :src="stockImages.estate" alt="Estate Planning Attorney" class="size-full object-cover transition-transform duration-500 group-hover:scale-110" loading="lazy" />
              </div>
              <div class="flex grow flex-col p-8">
                <h3 class="text-xl font-bold text-slate-900">Estate Planning</h3>
                <p class="mt-4 text-slate-600 leading-relaxed">
                  Secure your legacy and your family's future through detailed wills, trusts, and healthcare directives tailored to Arizona's specific probate laws.
                </p>
              </div>
            </div>

            <!-- Family Law -->
            <div class="group relative flex flex-col overflow-hidden rounded-2xl bg-white shadow-sm transition-all hover:-translate-y-1 hover:shadow-xl">
              <div class="aspect-video overflow-hidden">
                <img :src="stockImages.family" alt="Family Law Services" class="size-full object-cover transition-transform duration-500 group-hover:scale-110" loading="lazy" />
              </div>
              <div class="flex grow flex-col p-8">
                <h3 class="text-xl font-bold text-slate-900">Family Law</h3>
                <p class="mt-4 text-slate-600 leading-relaxed">
                  From child custody matters to legal name changes and domestic partnerships, our firm provides the guidance needed to protect your most valuable relationships.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row gap-16">
            <div class="lg:w-1/3">
              <h2 class="text-3xl font-bold text-slate-900">Why Arizona Families Trust Us</h2>
              <p class="mt-4 text-lg text-slate-600">
                Professionalism, accessibility, and a commitment to clear communication define our approach to every case.
              </p>
              <div class="mt-8 flex flex-col gap-6">
                <div class="flex items-start gap-4">
                  <div class="rounded-lg bg-blue-50 p-3">
                    <UIcon name="i-lucide-shield-check" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Specialized Counsel</h4>
                    <p class="text-sm text-slate-600">Focus on family-centric legal matters.</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="rounded-lg bg-blue-50 p-3">
                    <UIcon name="i-lucide-users-2" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Local Knowledge</h4>
                    <p class="text-sm text-slate-600">Deep understanding of Maricopa County courts.</p>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="lg:w-2/3 grid gap-8 sm:grid-cols-2">
              <div class="rounded-2xl border border-slate-100 p-8">
                <h3 class="text-xl font-bold text-slate-900">Weekday Availability</h3>
                <p class="mt-4 text-slate-600">
                  Legal crises don't always happen during standard office hours. Our firm maintains 24-hour availability from Monday through Friday to support our clients when they need it most.
                </p>
              </div>
              <div class="rounded-2xl border border-slate-100 p-8">
                <h3 class="text-xl font-bold text-slate-900">Accessible Offices</h3>
                <p class="mt-4 text-slate-600">
                  Our Tempe office is fully wheelchair accessible, including parking and entrance, ensuring a comfortable visit for all clients.
                </p>
              </div>
              <div class="rounded-2xl border border-slate-100 p-8">
                <h3 class="text-xl font-bold text-slate-900">Personalized Service</h3>
                <p class="mt-4 text-slate-600">
                  We treat every case with the individual attention it deserves, recognizing the sensitive nature of family legal matters.
                </p>
              </div>
              <div class="rounded-2xl border border-slate-100 p-8">
                <h3 class="text-xl font-bold text-slate-900">Professional Location</h3>
                <p class="mt-4 text-slate-600">
                  Located in the professional hub of Tempe at 60 E Rio Salado Pkwy, we provide a sophisticated environment for sensitive legal discussions.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 bg-slate-50 py-20">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-12 text-center">
            <h2 class="text-3xl font-bold text-slate-900">Selected Reviews</h2>
            <p class="mt-2 text-slate-600">Feedback from our community in Arizona.</p>
          </div>
          
          <div v-if="b.reviews.length" class="mx-auto grid max-w-2xl gap-6">
            <div v-for="review in b.reviews" :key="review.review_id" class="rounded-2xl bg-white p-8 shadow-sm">
              <div class="flex items-center gap-4">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="lg"
                  class="bg-slate-100"
                />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="text-sm text-slate-400">{{ review.When }}</div>
                </div>
              </div>
              <div class="mt-4 flex text-amber-400">
                <UIcon name="i-lucide-star" v-for="i in 5" :key="i" :class="i <= Math.round(review.Rating) ? 'fill-amber-400' : 'text-slate-100'" />
              </div>
              <p class="mt-4 text-slate-600 italic leading-relaxed">
                "{{ review.Description || review.text_original }}"
              </p>
            </div>
          </div>
          <div v-else class="text-center text-slate-500 italic">
            No reviews with comments available at this time.
          </div>
        </div>
      </section>

      <!-- Contact & Hours Section -->
      <section id="contact" class="scroll-mt-24 py-20 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            <div>
              <h2 class="text-3xl font-bold text-slate-900">Get in Touch</h2>
              <p class="mt-6 text-lg text-slate-600">
                Contact our office to discuss your case or schedule a professional legal consultation. 
                Our team is available to assist you throughout the business week.
              </p>
              
              <div class="mt-10 space-y-8">
                <div class="flex items-start gap-4">
                  <div class="rounded-full bg-blue-50 p-3">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <div class="text-sm font-semibold text-slate-400 uppercase tracking-widest">Call Now</div>
                    <a :href="`tel:${b?.phone}`" class="text-xl font-bold text-slate-900 hover:text-(--brand-ink)">
                      {{ b?.phone }}
                    </a>
                  </div>
                </div>
                
                <div class="flex items-start gap-4">
                  <div class="rounded-full bg-blue-50 p-3">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <div class="text-sm font-semibold text-slate-400 uppercase tracking-widest">Office Location</div>
                    <address class="not-italic text-lg text-slate-900 font-medium leading-relaxed">
                      {{ b?.address }}
                    </address>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="rounded-full bg-blue-50 p-3">
                    <UIcon name="i-lucide-calendar" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div class="grow">
                    <div class="text-sm font-semibold text-slate-400 uppercase tracking-widest mb-2">Firm Availability</div>
                    <ul class="space-y-2 text-sm">
                      <li v-for="(hours, day) in b.open_hours" :key="day" 
                          class="flex justify-between py-1 border-b border-slate-50 last:border-0"
                          :class="{ 'font-bold text-(--brand-ink)': todayDay === day }"
                      >
                        <span class="w-24">{{ day }}</span>
                        <span class="text-slate-600">{{ formatDay(day as string) }}</span>
                      </li>
                    </ul>
                  </div>
                </div>
              </div>
            </div>

            <!-- Form -->
            <div class="rounded-3xl border border-slate-100 bg-white p-8 shadow-sm lg:p-12">
              <h3 class="text-2xl font-bold text-slate-900">Send an Enquiry</h3>
              <p class="mt-2 text-slate-600">Please provide details about your situation.</p>
              
              <form @submit.prevent="handleFormSubmit" class="mt-8 space-y-6">
                <!-- Honeypot -->
                <div class="sr-only">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true" />
                </div>

                <div class="grid gap-6 sm:grid-cols-2">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-medium text-slate-700">Full Name *</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      class="w-full rounded-lg border border-slate-200 px-4 py-3 outline-hidden focus:ring-2 focus:ring-blue-500/20 focus:border-blue-500 transition-all"
                      placeholder="Jane Doe"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-medium text-slate-700">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      class="w-full rounded-lg border border-slate-200 px-4 py-3 outline-hidden focus:ring-2 focus:ring-blue-500/20 focus:border-blue-500 transition-all"
                      placeholder="jane@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-medium text-slate-700">Phone Number (Optional)</label>
                  <input 
                    id="phone" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    class="w-full rounded-lg border border-slate-200 px-4 py-3 outline-hidden focus:ring-2 focus:ring-blue-500/20 focus:border-blue-500 transition-all"
                    placeholder="(602) 000-0000"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-medium text-slate-700">Briefly explain your legal needs *</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full rounded-lg border border-slate-200 px-4 py-3 outline-hidden focus:ring-2 focus:ring-blue-500/20 focus:border-blue-500 transition-all"
                    placeholder="Describe your enquiry..."
                  ></textarea>
                </div>

                <div class="flex flex-col gap-4">
                  <UButton 
                    type="submit" 
                    block
                    size="xl"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-14"
                    :loading="formStatus === 'sending'"
                    :disabled="formStatus === 'sending'"
                  >
                    Open Email Application
                  </UButton>
                  <p class="text-xs text-slate-500 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div 
                  v-if="formStatus === 'success'" 
                  role="alert" 
                  aria-live="polite"
                  class="rounded-lg bg-emerald-50 p-4 text-emerald-800 text-sm"
                >
                  Your email app should have opened. If it did not, please contact us directly at bernitaclark@gmail.com.
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- Map Section -->
      <section id="location" class="scroll-mt-24 h-[500px] w-full bg-slate-200">
        <iframe
          v-if="b.latitude && b.longitude"
          width="100%"
          height="100%"
          frameborder="0"
          style="border:0"
          :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_VALID_KEY&q=${encodeURIComponent(b.address)}&center=${b.latitude},${b.longitude}&zoom=15`"
          allowfullscreen
          loading="lazy"
          title="Map of B. Clark Law Firm PLLC Location"
        ></iframe>
        <!-- Fallback if iframe key logic not available or preferred simple embed -->
        <iframe
          v-else-if="b.address"
          width="100%"
          height="100%"
          frameborder="0"
          style="border:0"
          :src="`https://maps.google.com/maps?q=${encodeURIComponent(b.address)}&t=&z=15&ie=UTF8&iwloc=&output=embed`"
          allowfullscreen
          loading="lazy"
        ></iframe>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 bg-slate-50">
        <div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12">
            <h2 class="text-3xl font-bold text-slate-900">Frequently Asked Questions</h2>
          </div>
          
          <div class="space-y-4">
            <details class="group rounded-xl border border-slate-200 bg-white p-6 shadow-sm">
              <summary class="flex cursor-pointer list-none items-center justify-between font-bold text-slate-900">
                What are your office hours?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-slate-600">
                B. Clark Law Firm PLLC provides 24-hour availability on weekdays (Monday through Friday). We are closed on Saturdays and Sundays.
              </p>
            </details>
            
            <details class="group rounded-xl border border-slate-200 bg-white p-6 shadow-sm">
              <summary class="flex cursor-pointer list-none items-center justify-between font-bold text-slate-900">
                Where is the firm located?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-slate-600">
                Our offices are situated at 60 E Rio Salado Pkwy, Suite 900, in Tempe, Arizona, 85281. We are in a professional building that is fully wheelchair accessible.
              </p>
            </details>

            <details class="group rounded-xl border border-slate-200 bg-white p-6 shadow-sm">
              <summary class="flex cursor-pointer list-none items-center justify-between font-bold text-slate-900">
                What legal areas do you specialize in?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-slate-600">
                We primarily focus on family-related legal matters, including Divorce, Child Custody, and Family Law, as well as comprehensive Estate Planning.
              </p>
            </details>

            <details class="group rounded-xl border border-slate-200 bg-white p-6 shadow-sm">
              <summary class="flex cursor-pointer list-none items-center justify-between font-bold text-slate-900">
                Is the office accessible for clients with mobility issues?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-slate-600">
                Yes, our firm is committed to accessibility. We feature a wheelchair-accessible entrance and parking lot to accommodate all our clients.
              </p>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 py-16 text-slate-400">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 lg:grid-cols-4">
          <div class="lg:col-span-1">
            <div class="text-xl font-bold text-white">{{ businessTitle }}</div>
            <p class="mt-4 text-sm leading-relaxed">
              Professional legal representation serving Tempe and the Phoenix metropolitan area. 
              Specializing in the protection of Arizona families through expert counsel in family law and estate planning.
            </p>
          </div>
          
          <div>
            <h4 class="text-sm font-bold uppercase tracking-wider text-white">Quick Links</h4>
            <ul class="mt-4 space-y-2">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="text-sm transition-colors hover:text-white">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          
          <div>
            <h4 class="text-sm font-bold uppercase tracking-wider text-white">Contact Us</h4>
            <ul class="mt-4 space-y-3">
              <li class="flex items-start gap-2 text-sm">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-slate-500" />
                <span>{{ b?.address }}</span>
              </li>
              <li class="flex items-center gap-2 text-sm">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0 text-slate-500" />
                <a :href="`tel:${b?.phone}`" class="hover:text-white">{{ b?.phone }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-sm font-bold uppercase tracking-wider text-white">Availability</h4>
            <p class="mt-4 text-sm">
              Mon – Fri: 24 Hours<br />
              Sat – Sun: Closed
            </p>
          </div>
        </div>
        
        <div class="mt-16 border-t border-slate-800 pt-8 text-center text-xs">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved. | Legal Disclaimer: Information on this site is not legal advice and does not create an attorney-client relationship.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed bottom-0 left-0 right-0 z-50 border-t border-slate-200 bg-white/95 p-4 backdrop-blur-sm md:hidden pb-[env(safe-area-inset-bottom)]">
      <div class="flex gap-4">
        <UButton 
          v-if="b?.phone" 
          :to="`tel:${b.phone}`" 
          block 
          class="grow bg-(--brand) text-white font-bold"
          size="xl"
        >
          <UIcon name="i-lucide-phone" class="mr-2 size-5" />
          Call
        </UButton>
        <UButton 
          v-if="b?.address" 
          :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" 
          target="_blank"
          variant="outline"
          block 
          class="grow border-slate-200 text-slate-700"
          size="xl"
        >
          <UIcon name="i-lucide-navigation" class="mr-2 size-5" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #1e293b;       /* Slate 800 - Professional Law Palette */
  --brand-dark: #0f172a;  /* Slate 900 */
  --brand-soft: #f8fafc;  /* Slate 50 */
  --brand-ink: #2563eb;   /* Blue 600 - Action Link Color */
}

/* Custom styles for utility classes used with CSS variables */
.bg-\(--brand\) { background-color: var(--brand); }
.hover\:bg-\(--brand-dark\):hover { background-color: var(--brand-dark); }
.bg-\(--brand-soft\) { background-color: var(--brand-soft); }
.text-\(--brand-ink\) { color: var(--brand-ink); }

html {
  scroll-behavior: smooth;
}

@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }
}

/* Prevent layout shift during font load */
.font-sans {
  font-family: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans", sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji";
}

/* Utility to ensure consistent touch targets */
.min-h-11 {
  min-height: 2.75rem;
}
</style>
