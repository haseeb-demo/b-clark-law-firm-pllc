
<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Defensive helper functions
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

// Embedded static fallback data
const staticData = {
  title: "B. Clark Law Firm PLLC",
  category: "Law firm",
  categories: [
    "Law firm",
    "Divorce lawyer",
    "Estate planning attorney",
    "Family law attorney",
    "Legal services"
  ],
  address: "60 E Rio Salado Pkwy #900, Tempe, AZ 85281",
  complete_address: {
    street: "60 E Rio Salado Pkwy #900",
    city: "Tempe",
    state: "Arizona",
    postal_code: "85281",
    country: "US",
    borough: ""
  },
  phone: "(602) 418-0414",
  latitude: 33.431258,
  longitude: -111.939499,
  longtitude: -111.939499,
  link: "https://www.google.com/maps/place/B.+Clark+Law+Firm+PLLC/data=!4m7!3m6!1s0x872ba9539ca6bbf9:0x53c1388b31cbbe52!8m2!3d33.431258!4d-111.939499!16s%2Fg%2F11byw3j4bq!19sChIJ-bumnFOpK4cRUr7LMYs4wVM?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  open_hours: {
    Monday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Friday: ["Open 24 hours"],
    Saturday: ["Closed"],
    Sunday: ["Closed"]
  },
  timezone: "America/Phoenix",
  review_count: 2,
  review_rating: 2.5,
  reviews_per_rating: {
    "1": 1,
    "2": 0,
    "3": 0,
    "4": 1,
    "5": 0
  },
  thumbnail: "https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=yXF9SFQCSxOt3uCLrV5snQ&cb_client=search.gws-prod.grass&w=408&h=240&yaw=320.27625&pitch=0&thumbfov=100",
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible parking lot", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Germ",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWcIHjdUqWleYEGADoZmsOFgDr56rNdGSotVgN4HktjYjC4NeVo=s120-c-rp-mo-br100",
      Rating: 1,
      Description: "I was referred to Bernita Clark from a friend at church. I had just moved to Arizona with my daughter whom I’ve had custody of. I was told she would fight for me and understands my financial situation. I agreed to pay $200.00 a month until my case was complete. The case was simple, my daughters mom had been gone for two years with no contact with our child. Bernita was given emails with my stating she didn’t want the child and was on probation for a DUI. Before we went in front of the judge, Bernita meet with my daughters mom explaining what was going to happen in the court room giving her tips. When we appeared in front of the judge Bernita did not object or say any words but “I agree”. So the Jude ruled split custody’s and now we have to modify the order because law inforcment stated the order was not clear and there needs to be a modification. Feeling hopeless she took advantage of me knowing I was desperate and needed help. I have to hire another lawyer to fix my case. Currently my daughters step father emotionally abuses her daily and I can’t do anything. If only she had tried to present the evidence that was collected for her. Please seek other options. She’s not in it for the passion but just for the pay check.",
      Images: null,
      When: "8 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUNJOWFmNklREAE",
      source: "Google",
      rating_scale: 5,
      rating_float: 1,
      author_url: "https://www.google.com/maps/contrib/106271857903828932487/reviews?hl=en-US",
      published_at: "2018-11-30T08:32:01.312122Z",
      text_original: "I was referred to Bernita Clark from a friend at church. I had just moved to Arizona with my daughter whom I’ve had custody of. I was told she would fight for me and understands my financial situation. I agreed to pay $200.00 a month until my case was complete. The case was simple, my daughters mom had been gone for two years with no contact with our child. Bernita was given emails with my stating she didn’t want the child and was on probation for a DUI. Before we went in front of the judge, Bernita meet with my daughters mom explaining what was going to happen in the court room giving her tips. When we appeared in front of the judge Bernita did not object or say any words but “I agree”. So the Jude ruled split custody’s and now we have to modify the order because law inforcment stated the order was not clear and there needs to be a modification. Feeling hopeless she took advantage of me knowing I was desperate and needed help. I have to hire another lawyer to fix my case. Currently my daughters step father emotionally abuses her daily and I can’t do anything. If only she had tried to present the evidence that was collected for her. Please seek other options. She’s not in it for the passion but just for the pay check."
    },
    {
      Name: "Banin “Banin8khoramian” khoramian",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjV_Ka2thVBgFgni-T5qT6edrRXv4jBpwp3aT3r3rbwxGNoiQJHD=s120-c-rp-mo-ba12-br100",
      Rating: 4,
      Description: "",
      Images: null,
      When: "3 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUR4NFlQXzZBRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 4,
      author_url: "https://www.google.com/maps/contrib/100816835720522733654/reviews?hl=en-US",
      published_at: "2023-06-10T00:34:04.709789Z",
      text_original: ""
    }
  ]
}

// Data fetching setup
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => liveData.value || staticData)

// Computed facts & attributes
const businessTitle = computed(() => cleanString(b.value?.title) || 'B. Clark Law Firm PLLC')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Law firm')
const categoriesList = computed(() => {
  const cats = safeArray<string>(b.value?.categories).map(cleanString).filter(Boolean)
  return cats.length > 0 ? cats : ['Law firm', 'Divorce lawyer', 'Estate planning attorney', 'Family law attorney', 'Legal services']
})

const phoneNum = computed(() => cleanString(b.value?.phone))
const phoneTelLink = computed(() => phoneNum.value ? `tel:${phoneNum.value.replace(/[^0-9+]/g, '')}` : '')
const mapLink = computed(() => cleanString(b.value?.link))

const fullAddress = computed(() => {
  const addr = cleanString(b.value?.address)
  if (addr) return addr
  const comp = b.value?.complete_address
  if (!comp) return ''
  const parts = [comp.street, comp.city, comp.state, comp.postal_code].map(cleanString).filter(Boolean)
  return parts.join(', ')
})

const cityState = computed(() => {
  const comp = b.value?.complete_address
  const city = cleanString(comp?.city) || 'Tempe'
  const state = cleanString(comp?.state) || 'Arizona'
  return `${city}, ${state}`
})

const latVal = computed(() => safeNumber(b.value?.latitude))
const lngVal = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude))
const hasCoords = computed(() => latVal.value !== null && lngVal.value !== null)

const mapsEmbedUrl = computed(() => {
  if (hasCoords.value) {
    return `https://maps.google.com/maps?q=${latVal.value},${lngVal.value}&z=15&output=embed`
  }
  if (fullAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(fullAddress.value)}&z=15&output=embed`
  }
  return ''
})

const directionsUrl = computed(() => {
  if (mapLink.value) return mapLink.value
  if (hasCoords.value) {
    return `https://www.google.com/maps/dir/?api=1&destination=${latVal.value},${lngVal.value}`
  }
  if (fullAddress.value) {
    return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(fullAddress.value)}`
  }
  return ''
})

// Enabled accessibility features
const enabledAccessibility = computed(() => {
  const aboutGroups = safeArray<{ options?: { name?: string; enabled?: boolean }[] }>(b.value?.about)
  const results: string[] = []
  aboutGroups.forEach(group => {
    safeArray(group?.options).forEach(opt => {
      if (opt?.enabled && opt?.name) {
        const cleaned = cleanString(opt.name)
        if (cleaned) results.push(cleaned)
      }
    })
  })
  return results
})

// Rating & Reviews logic
const ratingVal = computed(() => safeNumber(b.value?.review_rating))
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 0)

const validReviews = computed(() => {
  const rawList = safeArray<Record<string, unknown>>(b.value?.user_reviews)
  const extendedList = safeArray<Record<string, unknown>>(b.value?.user_reviews_extended)
  const combined = [...rawList, ...extendedList]
  
  const seenIds = new Set<string>()
  const list: Array<{
    id: string
    name: string
    rating: number
    text: string
    date: string
    profilePic: string
  }> = []

  combined.forEach((item, index) => {
    const id = cleanString(item?.review_id) || `review-${index}`
    if (seenIds.has(id)) return
    seenIds.add(id)

    const text = cleanString(item?.text_original) || cleanString(item?.text_translated) || cleanString(item?.Description)
    if (!text) return // Skip empty review text

    const name = cleanString(item?.Name) || 'Verified Client'
    const rating = safeNumber(item?.rating_float ?? item?.Rating) || 5
    const profilePic = cleanString(item?.ProfilePicture)
    
    let date = ''
    const pubAt = cleanString(item?.published_at)
    if (pubAt) {
      try {
        date = new Date(pubAt).toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' })
      } catch {
        date = cleanString(item?.When)
      }
    } else {
      date = cleanString(item?.When)
    }

    list.push({ id, name, rating, text, date, profilePic })
  })

  return list.slice(0, 6)
})

// Hours calculations
const daysOfWeek = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const openHoursObj = computed(() => b.value?.open_hours || {})
const currentDayName = ref<string | null>(null)

onMounted(() => {
  try {
    const now = new Date()
    const dayIndex = now.getDay()
    const mapDay = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDayName.value = mapDay[dayIndex]
  } catch {
    currentDayName.value = null
  }
})

// Mobile Menu State
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeyDown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
})
onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown)
})

// Contact Form State & Logic
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})
const formFeedback = ref('')

function validateForm() {
  const errors: Record<string, string> = {}
  
  const nameClean = cleanString(formState.value.name)
  if (!nameClean) {
    errors.name = 'Full name is required.'
  } else if (nameClean.length > 100) {
    errors.name = 'Name must be 100 characters or fewer.'
  }

  const emailClean = cleanString(formState.value.email)
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailClean) {
    errors.email = 'Email address is required.'
  } else if (!emailRegex.test(emailClean)) {
    errors.email = 'Please enter a valid email address.'
  } else if (emailClean.length > 254) {
    errors.email = 'Email must be 254 characters or fewer.'
  }

  if (formState.value.phone && formState.value.phone.length > 30) {
    errors.phone = 'Phone number must be 30 characters or fewer.'
  }

  const msgClean = formState.value.message.trim()
  if (!msgClean) {
    errors.message = 'Please enter your message.'
  } else if (msgClean.length > 2000) {
    errors.message = 'Message must be 2000 characters or fewer.'
  }

  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function submitContactForm() {
  formFeedback.value = ''
  
  // Check Honeypot
  if (formState.value.website) {
    formStatus.value = 'success'
    formFeedback.value = 'Your message has been processed. We will get in touch shortly.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedback.value = 'Please correct the errors in the form before submitting.'
    return
  }

  formStatus.value = 'sending'

  const nameVal = cleanString(formState.value.name)
  const emailVal = cleanString(formState.value.email)
  const phoneVal = cleanString(formState.value.phone)
  const msgVal = formState.value.message.trim()

  const subject = `Legal Enquiry from ${nameVal} via Website`
  let body = `Name: ${nameVal}\nEmail: ${emailVal}\n`
  if (phoneVal) body += `Phone: ${phoneVal}\n`
  body += `\nMessage:\n${msgVal}`

  const mailtoUrl = `mailto:?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedback.value = 'Your email application should have opened with your message ready to send. If it did not open automatically, please contact us directly by phone.'
  } catch {
    formStatus.value = 'error'
    formFeedback.value = 'Could not open your default email application. Please call us directly at (602) 418-0414.'
  }
}

// SEO & Metadata setup
const pageTitle = `${businessTitle.value} | Legal Services & Family Law in ${cityState.value}`
const pageDescription = `B. Clark Law Firm PLLC provides dedicated legal services in Tempe, Arizona, specializing in family law, divorce proceedings, estate planning, and legal representation.`

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: pageTitle,
  description: pageDescription,
  ogTitle: pageTitle,
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDescription
})

// Mandatory Open Graph Declarations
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

// Schema.org Structured Data
useSchemaOrg([
  defineWebPage({
    name: pageTitle
  }),
  defineWebSite({
    name: businessTitle.value
  }),
  defineLocalBusiness({
    '@type': 'LegalService',
    name: businessTitle.value,
    description: pageDescription,
    telephone: phoneNum.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || '60 E Rio Salado Pkwy #900',
      addressLocality: cleanString(b.value?.complete_address?.city) || 'Tempe',
      addressRegion: cleanString(b.value?.complete_address?.state) || 'AZ',
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '85281',
      addressCountry: 'US'
    },
    geo: hasCoords.value ? {
      '@type': 'GeoCoordinates',
      latitude: latVal.value,
      longitude: lngVal.value
    } : undefined,
    url: directionsUrl.value || undefined
  })
])

// Frequently Asked Questions
const faqList = [
  {
    question: `What legal services does ${businessTitle.value} offer?`,
    answer: `${businessTitle.value} provides services in Family Law, Divorce Representation, Estate Planning, and general legal consultation in Tempe, Arizona.`
  },
  {
    question: `Where is your office located in Tempe?`,
    answer: `Our office is located at 60 E Rio Salado Pkwy #900, Tempe, AZ 85281, near the Rio Salado Parkway corridor.`
  },
  {
    question: `What are your business operating hours?`,
    answer: `Our office responds to legal inquiries 24 hours a day, Monday through Friday. We are closed on Saturdays and Sundays.`
  },
  {
    question: `Is the office facility wheelchair accessible?`,
    answer: `Yes, our facility features a wheelchair accessible entrance and a wheelchair accessible parking lot.`
  },
  {
    question: `How can I schedule a legal consultation?`,
    answer: `You can reach us directly by calling (602) 418-0414 or by submitting an inquiry using the online contact form on this page.`
  }
]
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-blue-100 selection:text-blue-900"
    style="--brand: #1e3a8a; --brand-dark: #1e293b; --brand-soft: #eff6ff; --brand-ink: #1e40af;"
  >
    <!-- Accessibility Skip Link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-blue-900 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          
          <!-- Brand Logo / Title -->
          <a href="#" class="flex items-center gap-3 text-slate-900 hover:text-blue-900 transition-colors">
            <div class="size-10 rounded-lg bg-blue-950 flex items-center justify-center text-white shrink-0 shadow-sm">
              <UIcon name="i-lucide-scale" class="size-5" aria-hidden="true" />
            </div>
            <div class="flex flex-col">
              <span class="font-serif text-lg font-bold tracking-tight text-slate-900 leading-tight">
                {{ businessTitle }}
              </span>
              <span class="text-xs text-slate-500 font-medium tracking-wide uppercase">
                Tempe, Arizona
              </span>
            </div>
          </a>

          <!-- Desktop Navigation Anchors -->
          <nav class="hidden md:flex items-center gap-8" aria-label="Main Navigation">
            <a href="#about" class="text-sm font-medium text-slate-600 hover:text-blue-900 transition-colors">About Firm</a>
            <a href="#services" class="text-sm font-medium text-slate-600 hover:text-blue-900 transition-colors">Practice Areas</a>
            <a href="#hours" class="text-sm font-medium text-slate-600 hover:text-blue-900 transition-colors">Hours</a>
            <a href="#location" class="text-sm font-medium text-slate-600 hover:text-blue-900 transition-colors">Location</a>
            <a href="#faq" class="text-sm font-medium text-slate-600 hover:text-blue-900 transition-colors">FAQ</a>
            <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-blue-900 transition-colors">Contact</a>
          </nav>

          <!-- Desktop CTA -->
          <div class="hidden md:flex items-center gap-4">
            <a 
              v-if="phoneNum"
              :href="phoneTelLink" 
              class="inline-flex items-center justify-center gap-2 px-5 py-2.5 text-sm font-semibold text-white bg-blue-900 hover:bg-slate-900 rounded-lg shadow-sm transition-all focus:outline-hidden focus:ring-2 focus:ring-blue-800 focus:ring-offset-2 min-h-[44px]"
            >
              <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
              <span>{{ phoneNum }}</span>
            </a>
          </div>

          <!-- Mobile Hamburger Toggle -->
          <div class="flex md:hidden">
            <button
              type="button"
              @click="toggleMobileMenu"
              class="inline-flex items-center justify-center p-2 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-blue-800 min-h-[44px] min-w-[44px]"
              :aria-expanded="isMobileMenuOpen"
              aria-controls="mobile-menu"
              aria-label="Toggle Navigation Menu"
            >
              <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
            </button>
          </div>

        </div>
      </div>

      <!-- Mobile Dropdown Menu -->
      <div 
        v-show="isMobileMenuOpen" 
        id="mobile-menu"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 shadow-xl"
      >
        <div class="flex flex-col gap-3">
          <a href="#about" @click="closeMobileMenu" class="px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-blue-900">About Firm</a>
          <a href="#services" @click="closeMobileMenu" class="px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-blue-900">Practice Areas</a>
          <a href="#hours" @click="closeMobileMenu" class="px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-blue-900">Hours</a>
          <a href="#location" @click="closeMobileMenu" class="px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-blue-900">Location</a>
          <a href="#faq" @click="closeMobileMenu" class="px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-blue-900">FAQ</a>
          <a href="#contact" @click="closeMobileMenu" class="px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-blue-900">Contact Us</a>
          
          <div class="mt-4 pt-4 border-t border-slate-100 flex flex-col gap-3">
            <a 
              v-if="phoneNum"
              :href="phoneTelLink" 
              class="flex items-center justify-center gap-2 w-full py-3 px-4 rounded-lg bg-blue-900 text-white font-semibold text-center text-sm shadow-sm"
            >
              <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
              <span>Call {{ phoneNum }}</span>
            </a>
            <a 
              v-if="directionsUrl"
              :href="directionsUrl" 
              target="_blank"
              rel="noopener noreferrer"
              class="flex items-center justify-center gap-2 w-full py-3 px-4 rounded-lg bg-slate-100 text-slate-800 font-semibold text-center text-sm"
            >
              <UIcon name="i-lucide-map-pin" class="size-4" aria-hidden="true" />
              <span>Get Directions</span>
            </a>
          </div>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- HERO SECTION -->
      <section class="relative bg-slate-900 text-white py-20 lg:py-28 overflow-hidden">
        <!-- Subtle Pattern Overlay -->
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#ffffff_1px,transparent_1px)] [background-size:16px_16px]" aria-hidden="true"></div>

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-balance">
              <!-- Location & Category Badge -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-blue-900/60 border border-blue-700/50 text-blue-200 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-map-pin" class="size-3.5" aria-hidden="true" />
                <span>{{ businessCategory }} &bull; {{ cityState }}</span>
              </div>

              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-white leading-[1.15]">
                {{ businessTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-300 leading-relaxed font-normal max-w-2xl">
                Dedicated legal representation in family law, divorce proceedings, estate planning, and legal advocacy in Tempe and surrounding Maricopa County.
              </p>

              <!-- CTAs -->
              <div class="pt-4 flex flex-wrap items-center gap-4">
                <a 
                  v-if="phoneNum"
                  :href="phoneTelLink" 
                  class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 text-base font-semibold text-white bg-blue-700 hover:bg-blue-600 rounded-lg shadow-md transition-all focus:outline-hidden focus:ring-2 focus:ring-blue-400 focus:ring-offset-2 focus:ring-offset-slate-900 min-h-[44px]"
                >
                  <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  <span>Call {{ phoneNum }}</span>
                </a>

                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 text-base font-semibold text-slate-100 bg-slate-800 hover:bg-slate-700 border border-slate-700 rounded-lg transition-all focus:outline-hidden focus:ring-2 focus:ring-slate-400 focus:ring-offset-2 focus:ring-offset-slate-900 min-h-[44px]"
                >
                  <UIcon name="i-lucide-mail" class="size-5" aria-hidden="true" />
                  <span>Send Legal Inquiry</span>
                </a>
              </div>

              <!-- Rating / Trust Indicator -->
              <div class="pt-6 border-t border-slate-800 flex flex-wrap items-center gap-6 text-sm text-slate-400">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-shield-check" class="size-5 text-blue-400" aria-hidden="true" />
                  <span>Licensed Arizona Practice</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-5 text-blue-400" aria-hidden="true" />
                  <span>24/7 Weekday Availability</span>
                </div>
              </div>
            </div>

            <!-- Hero Image / Office Snapshot Card -->
            <div class="lg:col-span-5">
              <div class="bg-slate-800/90 border border-slate-700 rounded-2xl p-6 shadow-2xl space-y-6">
                <div class="space-y-2">
                  <span class="text-xs font-semibold text-blue-400 tracking-wider uppercase">Office Location</span>
                  <h2 class="font-serif text-xl font-bold text-white">Rio Salado Parkway Office</h2>
                  <p class="text-sm text-slate-300 leading-relaxed">
                    Located on E Rio Salado Parkway in Tempe, offering accessible legal consultations.
                  </p>
                </div>

                <div class="rounded-xl overflow-hidden border border-slate-700 bg-slate-950 aspect-video relative">
                  <img 
                    v-if="b?.thumbnail"
                    :src="b.thumbnail" 
                    alt="B. Clark Law Firm PLLC Office Location in Tempe" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex items-center justify-center bg-slate-900 text-slate-600">
                    <UIcon name="i-lucide-building-2" class="size-12" aria-hidden="true" />
                  </div>
                </div>

                <div class="pt-2 flex flex-col gap-3">
                  <div class="flex items-start gap-3 text-sm text-slate-300">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-blue-400 shrink-0 mt-0.5" aria-hidden="true" />
                    <span>{{ fullAddress }}</span>
                  </div>
                  <div class="flex items-center gap-3 text-sm text-slate-300">
                    <UIcon name="i-lucide-accessibility" class="size-5 text-blue-400 shrink-0" aria-hidden="true" />
                    <span>Wheelchair Accessible Entrance &amp; Parking</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="bg-white border-b border-slate-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-slate-100">
            
            <div class="p-3">
              <div class="text-xs font-semibold uppercase tracking-wider text-slate-500">Practice Type</div>
              <div class="mt-1 font-serif text-lg font-bold text-slate-900">{{ businessCategory }}</div>
            </div>

            <div class="p-3">
              <div class="text-xs font-semibold uppercase tracking-wider text-slate-500">Service Area</div>
              <div class="mt-1 font-serif text-lg font-bold text-slate-900">{{ cityState }}</div>
            </div>

            <div class="p-3">
              <div class="text-xs font-semibold uppercase tracking-wider text-slate-500">Weekday Hours</div>
              <div class="mt-1 font-serif text-lg font-bold text-blue-900">Open 24 Hours</div>
            </div>

            <div class="p-3">
              <div class="text-xs font-semibold uppercase tracking-wider text-slate-500">Accessibility</div>
              <div class="mt-1 font-serif text-lg font-bold text-slate-900">Wheelchair Access</div>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-sm font-semibold text-blue-900 uppercase tracking-wider">
                <UIcon name="i-lucide-bookmark" class="size-4" aria-hidden="true" />
                <span>About The Law Firm</span>
              </div>

              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 leading-tight">
                Dedicated Legal Counsel for Family Law &amp; Estate Matters
              </h2>

              <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
                {{ businessTitle }} provides legal services in Tempe, Arizona. The practice assists clients navigating complex legal situations including divorce, family law disputes, custody arrangements, and estate planning attorney services.
              </p>

              <p class="text-base text-slate-600 leading-relaxed">
                Located conveniently at 60 E Rio Salado Pkwy, our office ensures accessible legal support for individuals and families in the Phoenix metropolitan area.
              </p>

              <!-- Key Features / Attributes List -->
              <div class="pt-4 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div v-for="(attr, idx) in enabledAccessibility" :key="idx" class="flex items-center gap-3 p-3 rounded-lg bg-white border border-slate-200 shadow-2xs">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-blue-800 shrink-0" aria-hidden="true" />
                  <span class="text-sm font-medium text-slate-800">{{ attr }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-white rounded-2xl border border-slate-200 p-8 shadow-sm space-y-6">
                <h3 class="font-serif text-xl font-bold text-slate-900 border-b border-slate-100 pb-4">
                  Why Work With Us
                </h3>

                <ul class="space-y-4" role="list">
                  <li class="flex gap-4">
                    <div class="size-8 rounded-full bg-blue-50 text-blue-900 flex items-center justify-center font-bold text-sm shrink-0">1</div>
                    <div>
                      <h4 class="font-semibold text-slate-900 text-sm">Comprehensive Family Law Support</h4>
                      <p class="text-xs text-slate-600 mt-1">Assisting with divorce legal proceedings, child custody modifications, and domestic legal agreements.</p>
                    </div>
                  </li>

                  <li class="flex gap-4">
                    <div class="size-8 rounded-full bg-blue-50 text-blue-900 flex items-center justify-center font-bold text-sm shrink-0">2</div>
                    <div>
                      <h4 class="font-semibold text-slate-900 text-sm">Estate Planning Services</h4>
                      <p class="text-xs text-slate-600 mt-1">Helping individuals establish clear legal directives, wills, and estate asset structures.</p>
                    </div>
                  </li>

                  <li class="flex gap-4">
                    <div class="size-8 rounded-full bg-blue-50 text-blue-900 flex items-center justify-center font-bold text-sm shrink-0">3</div>
                    <div>
                      <h4 class="font-semibold text-slate-900 text-sm">Responsive Weekday Availability</h4>
                      <p class="text-xs text-slate-600 mt-1">Providing 24-hour availability Monday through Friday for urgent legal inquiries.</p>
                    </div>
                  </li>
                </ul>

                <div class="pt-4 border-t border-slate-100">
                  <a href="#contact" class="inline-flex items-center justify-center w-full py-3 px-4 rounded-lg bg-slate-900 hover:bg-blue-900 text-white font-semibold text-sm transition-colors text-center">
                    Request a Legal Consultation
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES / PRACTICE AREAS SECTION -->
      <section id="services" class="py-16 sm:py-24 bg-white border-t border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <span class="text-xs font-semibold text-blue-900 uppercase tracking-widest">Legal Offerings</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">
              Primary Practice Areas
            </h2>
            <p class="text-base text-slate-600">
              Legal representation tailored to family law, divorce proceedings, estate planning, and civil legal matters.
            </p>
          </div>

          <div class="mt-16 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            
            <!-- Family Law Card -->
            <div class="bg-slate-50 border border-slate-200 rounded-xl p-6 hover:shadow-md transition-shadow flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-lg bg-blue-900 text-white flex items-center justify-center shadow-2xs">
                  <UIcon name="i-lucide-users" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="font-serif text-xl font-bold text-slate-900">Family Law</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Navigating legal matters affecting families, including parental rights, legal decision-making, and family modifications under Arizona law.
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-slate-200 flex items-center justify-between text-xs font-semibold text-blue-900">
                <span>Family Attorney</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" aria-hidden="true" />
              </div>
            </div>

            <!-- Divorce Lawyer Card -->
            <div class="bg-slate-50 border border-slate-200 rounded-xl p-6 hover:shadow-md transition-shadow flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-lg bg-blue-900 text-white flex items-center justify-center shadow-2xs">
                  <UIcon name="i-lucide-file-text" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="font-serif text-xl font-bold text-slate-900">Divorce &amp; Dissolution</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Providing counsel through marital dissolution proceedings, asset division, and legal separation filings in court.
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-slate-200 flex items-center justify-between text-xs font-semibold text-blue-900">
                <span>Divorce Representation</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" aria-hidden="true" />
              </div>
            </div>

            <!-- Estate Planning Card -->
            <div class="bg-slate-50 border border-slate-200 rounded-xl p-6 hover:shadow-md transition-shadow flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-lg bg-blue-900 text-white flex items-center justify-center shadow-2xs">
                  <UIcon name="i-lucide-landmark" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="font-serif text-xl font-bold text-slate-900">Estate Planning</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Assisting clients with estate planning documents, legal directives, and asset protection planning.
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-slate-200 flex items-center justify-between text-xs font-semibold text-blue-900">
                <span>Estate Attorney</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" aria-hidden="true" />
              </div>
            </div>

          </div>

          <!-- Bottom Banner inside Services -->
          <div class="mt-12 bg-blue-950 rounded-2xl p-8 text-white flex flex-col md:flex-row items-center justify-between gap-6">
            <div class="space-y-2 text-center md:text-left">
              <h3 class="font-serif text-2xl font-bold">Require Legal Assistance in Tempe?</h3>
              <p class="text-sm text-slate-300">Contact our legal team to discuss your case details and options.</p>
            </div>
            <a 
              href="#contact" 
              class="px-6 py-3 rounded-lg bg-white text-blue-950 font-semibold text-sm hover:bg-slate-100 transition-colors shrink-0"
            >
              Contact Office
            </a>
          </div>

        </div>
      </section>

      <!-- MID-PAGE CTA BAND -->
      <section class="py-16 bg-slate-900 text-white border-b border-slate-800">
        <div class="max-w-5xl mx-auto px-4 text-center space-y-6">
          <h2 class="font-serif text-3xl sm:text-4xl font-bold">
            Schedule a Case Evaluation
          </h2>
          <p class="text-slate-300 max-w-2xl mx-auto text-base sm:text-lg">
            Reach out to {{ businessTitle }} directly at (602) 418-0414 or submit your inquiry online.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <a 
              v-if="phoneNum"
              :href="phoneTelLink" 
              class="px-6 py-3.5 rounded-lg bg-blue-700 hover:bg-blue-600 text-white font-semibold text-sm shadow-md transition-colors min-h-[44px] flex items-center gap-2"
            >
              <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
              <span>Call {{ phoneNum }}</span>
            </a>
            <a 
              href="#contact" 
              class="px-6 py-3.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-700 text-white font-semibold text-sm transition-colors min-h-[44px] flex items-center gap-2"
            >
              <UIcon name="i-lucide-send" class="size-4" aria-hidden="true" />
              <span>Online Inquiry Form</span>
            </a>
          </div>
        </div>
      </section>

      <!-- SELECTED REVIEWS SECTION -->
      <section v-if="validReviews.length > 0" id="reviews" class="py-16 sm:py-24 bg-slate-50 border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <span class="text-xs font-semibold text-blue-900 uppercase tracking-widest">Feedback</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">
              Selected Client Reviews
            </h2>
            <p class="text-sm text-slate-600">
              Preserved feedback and client submissions regarding legal counsel.
            </p>
          </div>

          <!-- Overall Rating Summary -->
          <div class="mt-8 max-w-md mx-auto bg-white rounded-xl border border-slate-200 p-6 text-center shadow-2xs space-y-3">
            <div class="text-4xl font-extrabold text-slate-900 font-serif">
              {{ ratingVal ? ratingVal.toFixed(1) : '2.5' }} <span class="text-lg text-slate-500 font-normal">/ 5.0</span>
            </div>
            <div class="flex justify-center gap-1 text-amber-400">
              <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
              <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
              <UIcon name="i-lucide-star-half" class="size-5 fill-amber-400" aria-hidden="true" />
              <UIcon name="i-lucide-star" class="size-5 text-slate-200" aria-hidden="true" />
              <UIcon name="i-lucide-star" class="size-5 text-slate-200" aria-hidden="true" />
            </div>
            <p class="text-xs text-slate-500">Based on {{ reviewCount }} public customer reviews</p>
          </div>

          <!-- Reviews Cards Grid -->
          <div class="mt-12 grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div 
              v-for="rev in validReviews" 
              :key="rev.id"
              class="bg-white border border-slate-200 rounded-xl p-6 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <div class="size-10 rounded-full bg-slate-200 text-slate-700 font-bold flex items-center justify-center text-sm overflow-hidden">
                      <img 
                        v-if="rev.profilePic" 
                        :src="rev.profilePic" 
                        :alt="rev.name" 
                        class="w-full h-full object-cover"
                        loading="lazy"
                        decoding="async"
                        referrerpolicy="no-referrer"
                        @error="($event.target as HTMLElement).style.display = 'none'"
                      />
                      <span v-else>{{ rev.name.charAt(0) }}</span>
                    </div>
                    <div>
                      <h3 class="text-sm font-semibold text-slate-900">{{ rev.name }}</h3>
                      <span class="text-xs text-slate-400">{{ rev.date }}</span>
                    </div>
                  </div>

                  <!-- Rating Stars -->
                  <div class="flex gap-0.5 text-amber-400 text-xs">
                    <UIcon 
                      v-for="star in 5" 
                      :key="star" 
                      name="i-lucide-star" 
                      :class="star <= rev.rating ? 'fill-amber-400 text-amber-400' : 'text-slate-200'"
                      class="size-4"
                      aria-hidden="true"
                    />
                  </div>
                </div>

                <p class="text-sm text-slate-700 leading-relaxed italic">
                  &ldquo;{{ rev.text }}&rdquo;
                </p>
              </div>

              <div class="text-xs text-slate-400 border-t border-slate-100 pt-3 flex justify-between items-center">
                <span>Public Review</span>
                <UIcon name="i-lucide-quote" class="size-4 text-slate-300" aria-hidden="true" />
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 sm:py-24 bg-white border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-sm font-semibold text-blue-900 uppercase tracking-wider">
                <UIcon name="i-lucide-clock" class="size-4" aria-hidden="true" />
                <span>Operating Hours</span>
              </div>

              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">
                Office Hours &amp; Legal Availability
              </h2>

              <p class="text-base text-slate-600 leading-relaxed">
                {{ businessTitle }} offers 24-hour availability on weekdays to assist clients with urgent legal concerns in Tempe and Maricopa County.
              </p>

              <div class="p-4 rounded-xl bg-blue-50 border border-blue-100 space-y-2">
                <div class="flex items-center gap-2 text-blue-950 font-semibold text-sm">
                  <UIcon name="i-lucide-info" class="size-4" aria-hidden="true" />
                  <span>Timezone Information</span>
                </div>
                <p class="text-xs text-blue-900">
                  Hours are displayed in Mountain Standard Time (America/Phoenix).
                </p>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-slate-50 border border-slate-200 rounded-2xl p-6 sm:p-8 shadow-xs">
                
                <h3 class="font-serif text-lg font-bold text-slate-900 border-b border-slate-200 pb-4 mb-4 flex items-center justify-between">
                  <span>Weekly Schedule</span>
                  <span class="text-xs font-sans font-normal text-slate-500">Tempe Office</span>
                </h3>

                <div class="divide-y divide-slate-200" role="list">
                  <div 
                    v-for="day in daysOfWeek" 
                    :key="day"
                    class="py-3.5 flex items-center justify-between text-sm transition-colors"
                    :class="currentDayName === day ? 'font-bold text-blue-950 bg-blue-50/70 -mx-3 px-3 rounded-lg' : 'text-slate-700'"
                  >
                    <div class="flex items-center gap-3">
                      <span class="w-24 font-medium">{{ day }}</span>
                      <span v-if="currentDayName === day" class="text-xs px-2 py-0.5 rounded-full bg-blue-900 text-white font-semibold">Today</span>
                    </div>

                    <div class="text-right">
                      <template v-if="openHoursObj[day] && openHoursObj[day].length > 0">
                        <span 
                          v-for="(timeStr, tIdx) in openHoursObj[day]" 
                          :key="tIdx"
                          :class="timeStr === 'Closed' ? 'text-rose-700 font-semibold' : 'text-slate-900'"
                        >
                          {{ timeStr }}
                        </span>
                      </template>
                      <template v-else>
                        <span class="text-slate-400 italic">Unspecified</span>
                      </template>
                    </div>
                  </div>
                </div>

              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="py-16 sm:py-24 bg-slate-50 border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-12">
            <span class="text-xs font-semibold text-blue-900 uppercase tracking-widest">Office Location</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">
              Visit Our Tempe Office
            </h2>
            <p class="text-base text-slate-600">
              Conveniently located at 60 E Rio Salado Pkwy #900, Tempe, AZ 85281.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            
            <!-- Address & Directions Info Card -->
            <div class="lg:col-span-5 bg-white border border-slate-200 rounded-2xl p-6 sm:p-8 shadow-xs space-y-6">
              <h3 class="font-serif text-xl font-bold text-slate-900 border-b border-slate-100 pb-4">
                Address &amp; Contact Details
              </h3>

              <div class="space-y-4">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-blue-50 text-blue-900 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h4 class="text-xs font-semibold text-slate-400 uppercase tracking-wider">Street Address</h4>
                    <p class="text-sm font-semibold text-slate-900 mt-0.5">{{ fullAddress }}</p>
                    <p class="text-xs text-slate-500 mt-0.5">Plus Code: {{ b?.plus_code }}</p>
                  </div>
                </div>

                <div v-if="phoneNum" class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-blue-50 text-blue-900 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h4 class="text-xs font-semibold text-slate-400 uppercase tracking-wider">Telephone</h4>
                    <a :href="phoneTelLink" class="text-sm font-semibold text-blue-900 hover:underline mt-0.5 inline-block">
                      {{ phoneNum }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-blue-50 text-blue-900 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-accessibility" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h4 class="text-xs font-semibold text-slate-400 uppercase tracking-wider">Facility Accessibility</h4>
                    <p class="text-sm text-slate-700 mt-0.5">Wheelchair accessible entrance &amp; parking lot</p>
                  </div>
                </div>
              </div>

              <div class="pt-4 border-t border-slate-100 flex flex-col gap-3">
                <a 
                  v-if="directionsUrl"
                  :href="directionsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 w-full py-3 px-4 rounded-lg bg-blue-900 hover:bg-slate-900 text-white font-semibold text-sm transition-colors text-center"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
                  <span>Get Driving Directions</span>
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7 bg-slate-200 border border-slate-300 rounded-2xl overflow-hidden h-[400px] shadow-xs relative">
              <iframe 
                v-if="mapsEmbedUrl"
                :src="mapsEmbedUrl" 
                width="100%" 
                height="100%" 
                style="border:0;" 
                allowfullscreen 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="Google Map of B. Clark Law Firm PLLC Location"
                class="w-full h-full"
              ></iframe>
              <div v-else class="w-full h-full flex flex-col items-center justify-center p-6 text-center bg-slate-100 text-slate-600">
                <UIcon name="i-lucide-map-off" class="size-10 mb-2 text-slate-400" aria-hidden="true" />
                <p class="text-sm font-semibold">Map unavailable</p>
                <p class="text-xs text-slate-500 mt-1">{{ fullAddress }}</p>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FREQUENTLY ASKED QUESTIONS SECTION -->
      <section id="faq" class="py-16 sm:py-24 bg-white border-b border-slate-200 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-4 mb-12">
            <span class="text-xs font-semibold text-blue-900 uppercase tracking-widest">Questions &amp; Answers</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">
              Frequently Asked Questions
            </h2>
            <p class="text-base text-slate-600">
              Key details regarding legal services, office hours, and client consultations.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(item, idx) in faqList" 
              :key="idx" 
              class="group bg-slate-50 border border-slate-200 rounded-xl p-5 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between font-serif font-bold text-lg text-slate-900 cursor-pointer list-none focus:outline-hidden focus:text-blue-900">
                <span>{{ item.question }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 transition-transform duration-200 group-open:rotate-180 shrink-0" aria-hidden="true" />
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed border-t border-slate-200/60 pt-3">
                {{ item.answer }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <!-- Left Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-sm font-semibold text-blue-900 uppercase tracking-wider">
                <UIcon name="i-lucide-mail" class="size-4" aria-hidden="true" />
                <span>Get In Touch</span>
              </div>

              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">
                Contact Legal Counsel
              </h2>

              <p class="text-base text-slate-600 leading-relaxed">
                Have a legal question regarding family law, divorce, or estate planning in Arizona? Fill out the contact inquiry form or reach our office directly by phone.
              </p>

              <div class="bg-white border border-slate-200 rounded-xl p-6 space-y-4 shadow-2xs">
                <h3 class="font-serif text-base font-bold text-slate-900">Direct Contact Methods</h3>
                
                <div v-if="phoneNum" class="flex items-center gap-3 text-sm text-slate-700">
                  <UIcon name="i-lucide-phone" class="size-4 text-blue-900" aria-hidden="true" />
                  <span>Call: <a :href="phoneTelLink" class="font-semibold text-blue-900 hover:underline">{{ phoneNum }}</a></span>
                </div>

                <div class="flex items-start gap-3 text-sm text-slate-700">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-blue-900 shrink-0 mt-0.5" aria-hidden="true" />
                  <span>Address: {{ fullAddress }}</span>
                </div>
              </div>
            </div>

            <!-- Right Column Form -->
            <div class="lg:col-span-7 bg-white border border-slate-200 rounded-2xl p-6 sm:p-10 shadow-sm">
              <h3 class="font-serif text-2xl font-bold text-slate-900 mb-2">Send an Inquiry</h3>
              <p class="text-sm text-slate-600 mb-6">
                Complete the form below. Submitting will open your default email application with your message prepared.
              </p>

              <!-- Feedback message area -->
              <div 
                v-if="formFeedback" 
                class="mb-6 p-4 rounded-lg text-sm border"
                :class="formStatus === 'success' ? 'bg-emerald-50 border-emerald-200 text-emerald-900' : 'bg-rose-50 border-rose-200 text-rose-900'"
                aria-live="polite"
              >
                {{ formFeedback }}
              </div>

              <form @submit.prevent="submitContactForm" class="space-y-5" novalidate>
                
                <!-- Honeypot Input -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-field">Website</label>
                  <input 
                    type="text" 
                    id="website-field" 
                    v-model="formState.website" 
                    tabindex="-1" 
                    autocomplete="off" 
                  />
                </div>

                <!-- Name Field -->
                <div>
                  <label for="form-name" class="block text-sm font-semibold text-slate-900 mb-1">
                    Full Name <span class="text-rose-600">*</span>
                  </label>
                  <input 
                    type="text" 
                    id="form-name" 
                    v-model="formState.name"
                    required
                    maxlength="100"
                    autocomplete="name"
                    class="w-full px-4 py-2.5 rounded-lg border border-slate-300 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-blue-800 focus:border-blue-800 transition-colors"
                    :aria-invalid="!!formErrors.name"
                    :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    placeholder="Jane Doe"
                  />
                  <p v-if="formErrors.name" id="name-error" class="mt-1 text-xs text-rose-600 font-medium">
                    {{ formErrors.name }}
                  </p>
                </div>

                <!-- Email Field -->
                <div>
                  <label for="form-email" class="block text-sm font-semibold text-slate-900 mb-1">
                    Email Address <span class="text-rose-600">*</span>
                  </label>
                  <input 
                    type="email" 
                    id="form-email" 
                    v-model="formState.email"
                    required
                    maxlength="254"
                    autocomplete="email"
                    class="w-full px-4 py-2.5 rounded-lg border border-slate-300 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-blue-800 focus:border-blue-800 transition-colors"
                    :aria-invalid="!!formErrors.email"
                    :aria-describedby="formErrors.email ? 'email-error' : undefined"
                    placeholder="jane@example.com"
                  />
                  <p v-if="formErrors.email" id="email-error" class="mt-1 text-xs text-rose-600 font-medium">
                    {{ formErrors.email }}
                  </p>
                </div>

                <!-- Phone Field -->
                <div>
                  <label for="form-phone" class="block text-sm font-semibold text-slate-900 mb-1">
                    Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                  </label>
                  <input 
                    type="tel" 
                    id="form-phone" 
                    v-model="formState.phone"
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-2.5 rounded-lg border border-slate-300 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-blue-800 focus:border-blue-800 transition-colors"
                    :aria-invalid="!!formErrors.phone"
                    :aria-describedby="formErrors.phone ? 'phone-error' : undefined"
                    placeholder="(602) 000-0000"
                  />
                  <p v-if="formErrors.phone" id="phone-error" class="mt-1 text-xs text-rose-600 font-medium">
                    {{ formErrors.phone }}
                  </p>
                </div>

                <!-- Message Field -->
                <div>
                  <label for="form-message" class="block text-sm font-semibold text-slate-900 mb-1">
                    Message / Case Overview <span class="text-rose-600">*</span>
                  </label>
                  <textarea 
                    id="form-message" 
                    v-model="formState.message"
                    required
                    rows="4"
                    maxlength="2000"
                    class="w-full px-4 py-2.5 rounded-lg border border-slate-300 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-blue-800 focus:border-blue-800 transition-colors"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'message-error' : undefined"
                    placeholder="Briefly describe your legal inquiry..."
                  ></textarea>
                  <p v-if="formErrors.message" id="message-error" class="mt-1 text-xs text-rose-600 font-medium">
                    {{ formErrors.message }}
                  </p>
                </div>

                <div class="pt-2">
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full py-3.5 px-6 rounded-lg bg-blue-900 hover:bg-slate-900 disabled:bg-slate-400 text-white font-semibold text-sm shadow-sm transition-all focus:outline-hidden focus:ring-2 focus:ring-blue-800 focus:ring-offset-2 min-h-[44px]"
                  >
                    <span>{{ formStatus === 'sending' ? 'Preparing Email...' : 'Prepare Email Message' }}</span>
                  </button>
                  <p class="text-xs text-slate-500 text-center mt-2">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

              </form>
            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 border-t border-slate-800 pt-16 pb-24 md:pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-12 gap-10 pb-12 border-b border-slate-800">
          
          <!-- Column 1: Brand -->
          <div class="lg:col-span-5 space-y-4">
            <div class="flex items-center gap-3 text-white">
              <div class="size-8 rounded-md bg-blue-700 flex items-center justify-center text-white">
                <UIcon name="i-lucide-scale" class="size-4" aria-hidden="true" />
              </div>
              <span class="font-serif text-lg font-bold">{{ businessTitle }}</span>
            </div>
            <p class="text-xs text-slate-400 leading-relaxed max-w-sm">
              Providing family law representation, divorce legal services, and estate planning legal counsel in Tempe, Arizona.
            </p>
          </div>

          <!-- Column 2: Anchors -->
          <div class="lg:col-span-3 space-y-3">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-slate-200">Navigation</h4>
            <ul class="space-y-2 text-xs" role="list">
              <li><a href="#about" class="hover:text-white transition-colors">About Law Firm</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Practice Areas</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Operating Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Office Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Us</a></li>
            </ul>
          </div>

          <!-- Column 3: Legal Info -->
          <div class="lg:col-span-4 space-y-3">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-slate-200">Office Information</h4>
            <p class="text-xs leading-relaxed text-slate-400">
              {{ fullAddress }}
            </p>
            <p v-if="phoneNum" class="text-xs">
              Phone: <a :href="phoneTelLink" class="text-blue-400 hover:underline">{{ phoneNum }}</a>
            </p>
            <p class="text-xs text-slate-500">
              Mon–Fri: Open 24 Hours &bull; Sat–Sun: Closed
            </p>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>Tempe, Arizona Practice &bull; Legal Services</p>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg">
      <div class="grid grid-cols-2 gap-3">
        <a 
          v-if="phoneNum"
          :href="phoneTelLink" 
          class="flex items-center justify-center gap-2 py-3 px-3 rounded-lg bg-blue-900 text-white font-semibold text-xs text-center min-h-[44px]"
        >
          <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
          <span>Call Now</span>
        </a>
        <a 
          v-if="directionsUrl"
          :href="directionsUrl" 
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 px-3 rounded-lg bg-slate-100 text-slate-900 font-semibold text-xs text-center border border-slate-300 min-h-[44px]"
        >
          <UIcon name="i-lucide-map-pin" class="size-4" aria-hidden="true" />
          <span>Directions</span>
        </a>
      </div>
    </div>

  </div>
</template>
