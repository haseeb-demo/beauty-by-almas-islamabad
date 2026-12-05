<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Embedded Business Data Fallback
const EMBEDDED_DATA = {
  longitude: 73.0449505,
  latitude: 33.6968792,
  longtitude: 73.0449505,
  title: 'Beauty by Almas Islamabad',
  category: 'Beauty salon',
  categories: [
    'Beauty salon',
    'Beautician',
    'Day spa',
    'Eyebrow bar',
    'Eyelash salon',
    'Facial spa',
    'Make-up artist',
    'Massage spa',
    'Nail salon',
    'Waxing hair removal service'
  ],
  address: 'House 117, 2 Street 38, G 8/2 G-8, Islamabad, 44080, Pakistan',
  complete_address: {
    borough: 'G-8/2 G 8/2 G-8',
    street: 'House 117, 2 Street 38',
    city: 'Islamabad',
    postal_code: '44080',
    state: '',
    country: 'PK'
  },
  phone: '+92 334 5393902',
  plus_code: 'M2WV+QX Islamabad, Pakistan',
  review_count: 140,
  review_rating: 4.8,
  reviews_per_rating: {
    '1': 6,
    '2': 0,
    '3': 1,
    '4': 5,
    '5': 128
  },
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLep-iZWe16TEuhNNo-Lda9eiCoakU806moB0dbCWT3vBC6TclkBx4phiQLzj_9eTu3mhMO0H5sAufCrItfxKjmJ2JSrCJj2yHrYATxJj2aXu_nNP-Qc3CoKsujNuQW7MC_4uHbk8RDIT10R=w408-h345-k-no',
  timezone: 'Asia/Karachi',
  link: 'https://www.google.com/maps/place/Beauty+by+Almas+Islamabad/data=!4m7!3m6!1s0x38dfbfdf8c0ea05f:0xa21cdd8f2a470303!8m2!3d33.6968792!4d73.0449505!16s%2Fg%2F11kf9vys4f!19sChIJX6AOjN-_3zgRAwNHKo_dHKI?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  open_hours: {
    Friday: ['12–8 AM', '10 AM–12 AM'],
    Monday: ['12–8 AM', '10 AM–12 AM'],
    Saturday: ['12–8 AM', '10 AM–12 AM'],
    Sunday: ['12–8 AM', '10 AM–12 AM'],
    Thursday: ['12–8 AM', '10 AM–12 AM'],
    Tuesday: ['12–8 AM', '10 AM–12 AM'],
    Wednesday: ['12–7 AM', '10 AM–12 AM']
  },
  about: [
    {
      id: 'accessibility',
      name: 'Accessibility',
      options: [
        { name: 'Wheelchair accessible entrance', enabled: true },
        { name: 'Wheelchair accessible parking lot', enabled: true },
        { name: 'Assistive hearing loop', enabled: false },
        { name: 'Wheelchair accessible restroom', enabled: false },
        { name: 'Wheelchair accessible seating', enabled: false }
      ]
    }
  ],
  user_reviews: [
    {
      Name: 'Loue Loue',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJiQYDHKlNNcFSpSKAz_GRvg5iNcYO7xkFggOYiYiRDawFOuA=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I went to beauty by almas today for my hair services. I took there services and was amazed by the results . The whole staff was so helpful and well trained. It was my first experience with them which I found totally enjoyed a lot.. definitely recommend them for best beauty experience.',
      When: '5 days ago',
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2t4WU1UUnlSRUZtYUZoSE5WZGhOMk5HVHkwd1lXYxAB',
      published_at: '2026-11-28T09:55:03.842007Z'
    },
    {
      Name: 'Arooj Noor',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjW_VMeQQwohHNTah0PzM3QYR5eritatQEi4DCVwTo2AA-Mo3k1x=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Absolute Perfection!\nI recently visited Beauty lounge by Almas and I am beyond impressed with the results!\nThe staff are true professionals who take the time to understand exactly what you want. From the incredible attention to detail to the top-tier products they use, every part of the experience felt luxurious and tailored. My hair and makeup turned out even better than I imagined. I received compliments all night!\nIf you are looking for a salon that delivers flawless results with top-notch customer service, this is the place to go. I will definitely be returning!',
      When: '4 months ago',
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2tobk1rdFJSelU1VUU5WmVsSllTa3BQZEVkTWIwRRAB',
      published_at: '2026-07-20T14:02:35.095177Z'
    },
    {
      Name: 'Sabahat Afsheen',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjU5zDmhzI64HGO2VD-HSu_VHlBT8nln94igFNFicfq3qv72D4-x=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I\'m a regular at this salon. N i absolutely recommend them. If you are looking for a salon with very well trained staff, cooperative management and where you feel that you are actually taken care of, then Beauty by Almas is for you. Iqra understands the customers n their needs and their staff including Komal n Izma are very cooperative, caring and skillful. As long as I\'m in Islamabad, I\'m not gonna change my salon. :)',
      When: '3 months ago',
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2tWSmRrTk9VbVZIVkU1cFpHRTJXVUZoVUV4aFFWRRAB',
      published_at: '2026-08-11T07:23:39.458264Z'
    },
    {
      Name: 'software link',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocLZ_Nvjt65yyvhss-REYiSuYl4sfBjnICo5h4EeJ4ohk2S8dQ=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'My family often visit this salon and very satisfied with there services',
      When: '5 days ago',
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2tWc09GRmthbWN3U0RkQlJqSmliVmhSZFMxRVpFRRAB',
      published_at: '2026-11-28T14:06:57.847384Z'
    },
    {
      Name: 'Nida ilyas',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUmDW5h7DzWmXbahGr4oRib71swm5lQRxj5EfG7yGMmzlee4i4=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'i had keratox hair tretmnt. from here\nit was reallly excelent expierince ever. i am vry much satisfied alhamfulilah',
      When: 'a month ago',
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2sxQmNFRk9iRzl4VkVwRVVFUkRNSFJ0WlZOMFdsRRAB',
      published_at: '2026-10-04T07:43:28.885534Z'
    }
  ]
}

// Single Data Source
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  return liveData.value || EMBEDDED_DATA
})

// SEO & Metadata
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: 'Beauty by Almas Islamabad | Beauty Salon & Day Spa in G-8/2',
  description: 'Premier beauty salon and day spa in G-8/2 Islamabad. Offering professional hair styling, facial treatments, bridal makeup, eyelashes, massage & nail care.',
  ogTitle: 'Beauty by Almas Islamabad | Luxury Salon & Spa',
  ogDescription: 'Premier beauty salon and day spa in G-8/2 Islamabad. Rated 4.8 stars by 140+ delighted clients.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Beauty by Almas Islamabad | Beauty Salon & Day Spa',
  twitterDescription: 'Premier beauty salon in G-8/2 Islamabad. Hair, makeup, facials, eyelashes & spa care.'
})

// Mandatory OG Image Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

// Schema.org Structured Data
useSchemaOrg([
  defineWebSite({
    name: 'Beauty by Almas Islamabad'
  }),
  defineWebPage({
    name: 'Beauty by Almas Islamabad | Premier Beauty Lounge'
  })
])

// Helpers & Reactive State
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  if (!trimmed || trimmed.toLowerCase() === 'n/a') return ''
  return trimmed
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

const isMobileMenuOpen = ref(false)
const imageLoadError = ref(false)
const todayName = ref<string | null>(null)
const expandedReviews = ref<Record<string, boolean>>({})

onMounted(() => {
  try {
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    todayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayName.value = days[new Date().getDay()]
  }
})

function handleImageError() {
  imageLoadError.value = true
}

function toggleReview(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

// Service Icons mapping
const serviceIconMap: Record<string, string> = {
  'Beauty salon': 'i-lucide-sparkles',
  'Beautician': 'i-lucide-user-check',
  'Day spa': 'i-lucide-flower-2',
  'Eyebrow bar': 'i-lucide-eye',
  'Eyelash salon': 'i-lucide-sparkle',
  'Facial spa': 'i-lucide-smile',
  'Make-up artist': 'i-lucide-palette',
  'Massage spa': 'i-lucide-heart-handshake',
  'Nail salon': 'i-lucide-hand',
  'Waxing hair removal service': 'i-lucide-scissors'
}

// Form state & submission
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formErrors = ref<Record<string, string>>({})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function validateForm(): boolean {
  formErrors.value = {}

  const nameVal = cleanString(form.value.name)
  if (!nameVal) {
    formErrors.value.name = 'Please enter your full name.'
  } else if (nameVal.length > 100) {
    formErrors.value.name = 'Name must be 100 characters or less.'
  }

  const emailVal = cleanString(form.value.email)
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailVal) {
    formErrors.value.email = 'Please enter your email address.'
  } else if (!emailRegex.test(emailVal) || emailVal.length > 254) {
    formErrors.value.email = 'Please enter a valid email address.'
  }

  const phoneVal = cleanString(form.value.phone)
  if (phoneVal && phoneVal.length > 30) {
    formErrors.value.phone = 'Phone number must be 30 characters or less.'
  }

  const msgVal = cleanString(form.value.message)
  if (!msgVal) {
    formErrors.value.message = 'Please write a message describing your inquiry or appointment request.'
  } else if (msgVal.length > 2000) {
    formErrors.value.message = 'Message must be 2000 characters or less.'
  }

  return Object.keys(formErrors.value).length === 0
}

function handleSubmit() {
  if (formStatus.value === 'sending') return

  // Honeypot check
  if (form.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Thank you for reaching out! Your message has been received.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the highlighted errors before submitting.'
    return
  }

  formStatus.value = 'sending'

  const senderName = cleanString(form.value.name)
  const senderEmail = cleanString(form.value.email)
  const senderPhone = cleanString(form.value.phone)
  const senderMsg = form.value.message.trim()

  const subject = encodeURIComponent(`Enquiry from ${senderName} via website`)
  const bodyText = `Name: ${senderName}\nEmail: ${senderEmail}\n${senderPhone ? `Phone: ${senderPhone}\n` : ''}\nMessage:\n${senderMsg}`
  const body = encodeURIComponent(bodyText)

  // Construct mailto link
  const recipient = cleanString(b.value?.emails?.[0]) || 'info@beautybyalmas.com'
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    if (typeof window !== 'undefined') {
      window.location.href = mailtoUrl
    }
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your email application should have opened. If it did not, please call or message us directly at ' + (cleanString(b.value?.phone) || '+92 334 5393902') + '.'
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Unable to open email client automatically. Please contact us directly.'
  }
}

// Computed data helpers
const businessTitle = computed(() => cleanString(b.value?.title) || 'Beauty by Almas Islamabad')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Beauty salon')
const businessAddress = computed(() => cleanString(b.value?.address) || 'House 117, 2 Street 38, G 8/2 G-8, Islamabad, 44080, Pakistan')
const businessPhone = computed(() => cleanString(b.value?.phone) || '+92 334 5393902')
const businessRating = computed(() => safeNumber(b.value?.review_rating) || 4.8)
const businessReviewCount = computed(() => safeNumber(b.value?.review_count) || 140)

const mapCoordinates = computed(() => {
  const lat = safeNumber(b.value?.latitude) ?? 33.6968792
  const lng = safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude) ?? 73.0449505
  return { lat, lng }
})

const mapEmbedUrl = computed(() => {
  const { lat, lng } = mapCoordinates.value
  return `https://maps.google.com/maps?q=${lat},${lng}&z=16&output=embed`
})

const mapsExternalUrl = computed(() => {
  return cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${mapCoordinates.value.lat},${mapCoordinates.value.lng}`
})

const categoriesList = computed(() => {
  const cats = safeArray<string>(b.value?.categories)
  if (cats.length > 0) return cats
  return [
    'Beauty salon',
    'Beautician',
    'Day spa',
    'Eyebrow bar',
    'Eyelash salon',
    'Facial spa',
    'Make-up artist',
    'Massage spa',
    'Nail salon',
    'Waxing hair removal service'
  ]
})

const enabledAttributes = computed(() => {
  const results: string[] = []
  const aboutGroups = safeArray<any>(b.value?.about)
  for (const group of aboutGroups) {
    const options = safeArray<any>(group?.options)
    for (const opt of options) {
      if (opt?.enabled && opt?.name) {
        results.push(cleanString(opt.name))
      }
    }
  }
  return results
})

const openHoursList = computed(() => {
  const hoursObj = b.value?.open_hours || {}
  const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  
  return days.map(day => {
    const rawSlots = safeArray<string>(hoursObj[day])
    const cleanSlots = rawSlots.map(s => cleanString(s)).filter(Boolean)
    return {
      day,
      slots: cleanSlots.length > 0 ? cleanSlots : ['Closed'],
      isToday: todayName.value === day
    }
  })
})

const reviewsList = computed(() => {
  const list = safeArray<any>(b.value?.user_reviews)
  return list.filter(r => cleanString(r?.Description) || cleanString(r?.text_original) || cleanString(r?.text_translated))
})

const ratingStats = computed(() => {
  const rObj = b.value?.reviews_per_rating || { '5': 128, '4': 5, '3': 1, '2': 0, '1': 6 }
  const total = businessReviewCount.value || 140
  return [5, 4, 3, 2, 1].map(stars => {
    const count = safeNumber(rObj[String(stars)]) || 0
    const percent = total > 0 ? Math.round((count / total) * 100) : 0
    return { stars, count, percent }
  })
})

const faqList = computed(() => [
  {
    q: 'What beauty and spa services do you offer?',
    a: `We offer a full suite of luxury beauty services in Islamabad including ${categoriesList.value.slice(0, 6).join(', ')}, and Keratox hair treatments.`
  },
  {
    q: 'Where is Beauty by Almas located?',
    a: `Our lounge is conveniently located at ${businessAddress.value}. Parking is available on-site.`
  },
  {
    q: 'How can I make an appointment?',
    a: `You can reach out directly by phone at ${businessPhone.value} or send us a message using our online enquiry form below.`
  },
  {
    q: 'What are your operating hours?',
    a: 'We are open 7 days a week, offering morning to late evening sessions. Monday through Sunday sessions include 12:00 AM – 8:00 AM and 10:00 AM – 12:00 AM (Wednesday morning slot 12:00 AM – 7:00 AM).'
  },
  {
    q: 'Is the salon accessible for individuals with disabilities?',
    a: 'Yes, our facility features a wheelchair-accessible entrance and wheelchair-accessible parking.'
  }
])
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-800 font-sans antialiased selection:bg-pink-100 selection:text-pink-900"
    :style="{
      '--brand': '#be185d',
      '--brand-dark': '#9d174d',
      '--brand-soft': '#fdf2f8',
      '--brand-ink': '#831843'
    }"
  >
    <!-- Accessibility Skip Link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-pink-700 focus:text-white focus:rounded-lg focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Top Announcement Bar -->
    <div class="bg-pink-950 text-pink-100 text-xs sm:text-sm py-2 px-4 text-center tracking-wide font-medium">
      <div class="max-w-7xl mx-auto flex items-center justify-center gap-2">
        <UIcon name="i-lucide-sparkles" class="w-4 h-4 text-pink-300 shrink-0" />
        <span> Islamabad's Trusted Beauty Lounge &amp; Day Spa &bull; Rated 4.8★ by 140+ Happy Clients</span>
      </div>
    </div>

    <!-- Sticky Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Business Logo / Name -->
        <a href="#" class="group flex items-center gap-3 text-left focus:outline-hidden">
          <div class="w-10 h-10 rounded-full bg-pink-700 text-white flex items-center justify-center font-serif text-xl font-bold shadow-sm group-hover:bg-pink-800 transition-colors">
            B
          </div>
          <div>
            <span class="block font-serif text-lg sm:text-xl font-bold text-slate-900 leading-tight group-hover:text-pink-800 transition-colors">
              {{ businessTitle }}
            </span>
            <span class="block text-xs text-slate-500 font-medium">G-8/2, Islamabad</span>
          </div>
        </a>

        <!-- Desktop Navigation Anchor Links -->
        <nav class="hidden lg:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-pink-700 transition-colors">About</a>
          <a href="#services" class="hover:text-pink-700 transition-colors">Services</a>
          <a href="#highlights" class="hover:text-pink-700 transition-colors">Highlights</a>
          <a href="#reviews" class="hover:text-pink-700 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-pink-700 transition-colors">Hours</a>
          <a href="#location" class="hover:text-pink-700 transition-colors">Location</a>
          <a href="#faq" class="hover:text-pink-700 transition-colors">FAQ</a>
        </nav>

        <!-- Desktop Action Buttons -->
        <div class="hidden lg:flex items-center gap-3">
          <a
            :href="`tel:${businessPhone.replace(/\s+/g, '')}`"
            class="inline-flex items-center gap-2 text-sm font-semibold text-pink-700 hover:text-pink-800 px-4 py-2.5 rounded-full hover:bg-pink-50 transition-colors"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4" />
            <span>{{ businessPhone }}</span>
          </a>
          <a
            href="#contact"
            class="inline-flex items-center gap-2 text-sm font-semibold text-white bg-pink-700 hover:bg-pink-800 px-5 py-2.5 rounded-full shadow-sm hover:shadow-md transition-all"
          >
            <span>Book Appointment</span>
            <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
          </a>
        </div>

        <!-- Mobile Menu Hamburger Button -->
        <button
          type="button"
          class="lg:hidden p-2 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle Navigation Menu"
          @click="isMobileMenuOpen = !isMobileMenuOpen"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="lg:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 space-y-3"
      >
        <nav class="flex flex-col space-y-2 text-base font-medium text-slate-700">
          <a href="#about" class="px-3 py-2 rounded-md hover:bg-pink-50 hover:text-pink-700" @click="isMobileMenuOpen = false">About Salon</a>
          <a href="#services" class="px-3 py-2 rounded-md hover:bg-pink-50 hover:text-pink-700" @click="isMobileMenuOpen = false">Our Services</a>
          <a href="#highlights" class="px-3 py-2 rounded-md hover:bg-pink-50 hover:text-pink-700" @click="isMobileMenuOpen = false">Why Choose Us</a>
          <a href="#reviews" class="px-3 py-2 rounded-md hover:bg-pink-50 hover:text-pink-700" @click="isMobileMenuOpen = false">Client Reviews</a>
          <a href="#hours" class="px-3 py-2 rounded-md hover:bg-pink-50 hover:text-pink-700" @click="isMobileMenuOpen = false">Opening Hours</a>
          <a href="#location" class="px-3 py-2 rounded-md hover:bg-pink-50 hover:text-pink-700" @click="isMobileMenuOpen = false">Location &amp; Directions</a>
          <a href="#faq" class="px-3 py-2 rounded-md hover:bg-pink-50 hover:text-pink-700" @click="isMobileMenuOpen = false">Frequently Asked Questions</a>
          <a href="#contact" class="px-3 py-2 rounded-md hover:bg-pink-50 hover:text-pink-700" @click="isMobileMenuOpen = false">Contact &amp; Enquiry</a>
        </nav>
        <div class="pt-2 flex flex-col gap-2">
          <a
            :href="`tel:${businessPhone.replace(/\s+/g, '')}`"
            class="w-full flex items-center justify-center gap-2 font-semibold text-pink-700 bg-pink-50 border border-pink-200 py-2.5 rounded-lg text-center"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4" />
            <span>Call {{ businessPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative overflow-hidden bg-linear-to-b from-pink-50/70 via-white to-slate-50 pt-12 sm:pt-16 pb-16 sm:pb-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Hero Content -->
            <div class="lg:col-span-7 space-y-6 sm:space-y-8 text-left">
              <!-- Rating Pill -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-pink-100/80 border border-pink-200/60 text-xs sm:text-sm font-semibold text-pink-900 shadow-2xs">
                <div class="flex items-center text-amber-500">
                  <UIcon name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                </div>
                <span>{{ businessRating }} Rating ({{ businessReviewCount }} Reviews on Google)</span>
              </div>

              <!-- Main Heading -->
              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight leading-[1.15] text-balance">
                Refine Your Beauty at <span class="text-pink-700 underline decoration-pink-300 decoration-wavy decoration-2">Beauty by Almas</span>
              </h1>

              <!-- Subheading -->
              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl text-pretty leading-relaxed">
                Islamabad's premier beauty lounge and day spa. Specializing in flawless hair transformations, luxury facial treatments, professional makeup, eyelashes, and rejuvenating pampering tailored just for you.
              </p>

              <!-- Location & Attribute Badges -->
              <div class="flex flex-wrap items-center gap-y-2 gap-x-4 text-xs sm:text-sm text-slate-500 font-medium">
                <span class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-pink-700 shrink-0" />
                  House 117, Street 38, G-8/2, Islamabad
                </span>
                <span class="hidden sm:inline text-slate-300">&bull;</span>
                <span class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-check-circle-2" class="w-4 h-4 text-emerald-600 shrink-0" />
                  Wheelchair Accessible Entrance &amp; Parking
                </span>
              </div>

              <!-- CTA Group -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2.5 px-7 py-4 text-base font-semibold text-white bg-pink-700 hover:bg-pink-800 rounded-full shadow-md hover:shadow-lg transition-all transform hover:-translate-y-0.5"
                >
                  <UIcon name="i-lucide-calendar" class="w-5 h-5" />
                  <span>Send Booking Enquiry</span>
                </a>

                <a
                  :href="`tel:${businessPhone.replace(/\s+/g, '')}`"
                  class="inline-flex items-center justify-center gap-2.5 px-7 py-4 text-base font-semibold text-slate-800 bg-white hover:bg-slate-100 border border-slate-200 rounded-full shadow-xs transition-all"
                >
                  <UIcon name="i-lucide-phone-call" class="w-5 h-5 text-pink-700" />
                  <span>Call {{ businessPhone }}</span>
                </a>
              </div>

              <!-- Quick Attributes Bar -->
              <div class="pt-4 border-t border-slate-200/60 grid grid-cols-2 sm:grid-cols-3 gap-4 text-slate-600 text-xs sm:text-sm">
                <div>
                  <span class="block font-bold text-slate-900 text-base">4.8 / 5.0</span>
                  <span>Google Client Rating</span>
                </div>
                <div>
                  <span class="block font-bold text-slate-900 text-base">Expert Staff</span>
                  <span>Skilled &amp; Caring Beauticians</span>
                </div>
                <div class="col-span-2 sm:col-span-1">
                  <span class="block font-bold text-slate-900 text-base">7 Days Open</span>
                  <span>Morning to Late Night</span>
                </div>
              </div>

            </div>

            <!-- Hero Visual Frame -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <!-- Decorative Blur Glow -->
                <div class="absolute -inset-4 rounded-3xl bg-linear-to-r from-pink-300 to-rose-200 opacity-50 blur-2xl -z-10"></div>
                
                <div class="relative bg-white p-3 sm:p-4 rounded-3xl shadow-xl border border-pink-100/80">
                  <div class="relative aspect-4/5 rounded-2xl overflow-hidden bg-pink-50">
                    <img
                      v-if="!imageLoadError && b?.thumbnail"
                      :src="b.thumbnail"
                      alt="Beauty by Almas Islamabad Salon Interior"
                      class="w-full h-full object-cover object-center"
                      loading="eager"
                      fetchpriority="high"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      @error="handleImageError"
                    />
                    <!-- Fallback Luxury Illustration when image unavailable -->
                    <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center bg-linear-to-br from-pink-100 via-rose-50 to-pink-200 text-pink-900">
                      <UIcon name="i-lucide-sparkles" class="w-16 h-16 text-pink-700 mb-4" />
                      <h3 class="font-serif text-2xl font-bold text-slate-900">Beauty by Almas</h3>
                      <p class="text-sm text-slate-600 mt-2 max-w-xs">Experience luxury, comfort &amp; expert care in Islamabad.</p>
                    </div>

                    <!-- Overlay Floating Card -->
                    <div class="absolute bottom-4 left-4 right-4 bg-white/95 backdrop-blur-sm p-4 rounded-xl shadow-lg border border-white/60">
                      <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-full bg-pink-100 text-pink-700 flex items-center justify-center shrink-0">
                          <UIcon name="i-lucide-award" class="w-5 h-5" />
                        </div>
                        <div>
                          <p class="text-xs text-slate-500 font-medium">Customer Favorite</p>
                          <p class="text-sm font-bold text-slate-900 leading-tight">Keratox Treatments &amp; Bridal Hair</p>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>

              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SECTION 2: HIGHLIGHTS & KEY STATS -->
      <section id="highlights" class="scroll-mt-24 py-12 bg-white border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 rounded-2xl bg-pink-50/50 border border-pink-100/60">
              <div class="inline-flex items-center justify-center w-10 h-10 mb-2 rounded-full bg-pink-100 text-pink-700">
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-pink-700" />
              </div>
              <p class="font-serif text-2xl sm:text-3xl font-bold text-slate-900">{{ businessRating }} / 5.0</p>
              <p class="text-xs sm:text-sm text-slate-500 font-medium mt-1">140 Verified Reviews</p>
            </div>

            <div class="p-4 rounded-2xl bg-pink-50/50 border border-pink-100/60">
              <div class="inline-flex items-center justify-center w-10 h-10 mb-2 rounded-full bg-pink-100 text-pink-700">
                <UIcon name="i-lucide-scissors" class="w-5 h-5" />
              </div>
              <p class="font-serif text-2xl sm:text-3xl font-bold text-slate-900">10 Services</p>
              <p class="text-xs sm:text-sm text-slate-500 font-medium mt-1">Full Hair, Facial &amp; Spa Care</p>
            </div>

            <div class="p-4 rounded-2xl bg-pink-50/50 border border-pink-100/60">
              <div class="inline-flex items-center justify-center w-10 h-10 mb-2 rounded-full bg-pink-100 text-pink-700">
                <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
              </div>
              <p class="font-serif text-2xl sm:text-3xl font-bold text-slate-900">G-8/2</p>
              <p class="text-xs sm:text-sm text-slate-500 font-medium mt-1">Islamabad City Center</p>
            </div>

            <div class="p-4 rounded-2xl bg-pink-50/50 border border-pink-100/60">
              <div class="inline-flex items-center justify-center w-10 h-10 mb-2 rounded-full bg-pink-100 text-pink-700">
                <UIcon name="i-lucide-check-circle" class="w-5 h-5" />
              </div>
              <p class="font-serif text-2xl sm:text-3xl font-bold text-slate-900">Accessible</p>
              <p class="text-xs sm:text-sm text-slate-500 font-medium mt-1">Wheelchair Ramp &amp; Parking</p>
            </div>

          </div>
        </div>
      </section>

      <!-- SECTION 3: ABOUT US -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-pink-100 text-pink-800 text-xs font-bold uppercase tracking-wider">
                <UIcon name="i-lucide-heart" class="w-3.5 h-3.5 text-pink-700" />
                <span>About Our Salon</span>
              </div>

              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 text-balance">
                A Luxurious Beauty Sanctuary Tailored to Your Unique Style
              </h2>

              <div class="space-y-4 text-slate-600 leading-relaxed text-pretty">
                <p>
                  At <strong class="text-slate-900">Beauty by Almas Islamabad</strong>, we believe every client deserves an exceptional beauty experience. Located in Sector G-8/2, our salon combines skilled beauticians, cooperative management, and top-tier products to deliver results that exceed expectations.
                </p>
                <p>
                  Whether you are looking for a specialized Keratox hair treatment, precision makeup for an event, relaxing facial spa therapy, or regular grooming, our attentive team takes the time to listen to your preferences and deliver flawless outcomes.
                </p>
              </div>

              <!-- Enabled Amenities List -->
              <div v-if="enabledAttributes.length > 0" class="pt-2">
                <h3 class="text-sm font-bold text-slate-900 uppercase tracking-wider mb-3">Facility Amenities</h3>
                <ul class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-sm text-slate-700">
                  <li v-for="(attr, idx) in enabledAttributes" :key="idx" class="flex items-center gap-2">
                    <UIcon name="i-lucide-check" class="w-4 h-4 text-emerald-600 shrink-0" />
                    <span>{{ attr }}</span>
                  </li>
                </ul>
              </div>

              <div class="pt-4 flex items-center gap-4">
                <a
                  href="#contact"
                  class="inline-flex items-center gap-2 px-6 py-3 text-sm font-semibold text-white bg-pink-700 hover:bg-pink-800 rounded-full shadow-xs transition-colors"
                >
                  <span>Book Your Visit</span>
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                </a>
              </div>
            </div>

            <!-- Highlights Box Column -->
            <div class="lg:col-span-6">
              <div class="bg-white p-8 rounded-3xl border border-slate-200/80 shadow-sm space-y-6">
                <h3 class="font-serif text-2xl font-bold text-slate-900">What Our Clients Appreciate</h3>

                <div class="space-y-4">
                  <div class="flex gap-4 items-start">
                    <div class="w-10 h-10 rounded-xl bg-pink-100 text-pink-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-user-check" class="w-5 h-5" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900 text-base">Well-Trained &amp; Skillful Staff</h4>
                      <p class="text-sm text-slate-600 mt-1">Clients consistently praise our team's cooperative nature, attention to detail, and professional expertise.</p>
                    </div>
                  </div>

                  <div class="flex gap-4 items-start border-t border-slate-100 pt-4">
                    <div class="w-10 h-10 rounded-xl bg-pink-100 text-pink-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-sparkles" class="w-5 h-5" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900 text-base">Top-Tier Products &amp; Results</h4>
                      <p class="text-sm text-slate-600 mt-1">We use premium hair and skincare formulations that keep your hair shiny, healthy, and vibrant long after your visit.</p>
                    </div>
                  </div>

                  <div class="flex gap-4 items-start border-t border-slate-100 pt-4">
                    <div class="w-10 h-10 rounded-xl bg-pink-100 text-pink-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-smile" class="w-5 h-5" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900 text-base">Tailored Personal Care</h4>
                      <p class="text-sm text-slate-600 mt-1">Every appointment is crafted around your individual needs, ensuring a relaxing, welcoming salon atmosphere.</p>
                    </div>
                  </div>
                </div>

                <div class="p-4 bg-pink-50 rounded-xl border border-pink-100 text-xs sm:text-sm text-pink-950 italic">
                  &ldquo;If you are looking for a salon with very well-trained staff and cooperative management where you feel genuinely taken care of, Beauty by Almas is for you.&rdquo;
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SECTION 4: SERVICES OFFERED -->
      <section id="services" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-pink-100 text-pink-800 text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-sparkles" class="w-3.5 h-3.5 text-pink-700" />
              <span>Services &amp; Specialties</span>
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">
              Comprehensive Beauty &amp; Spa Treatments
            </h2>
            <p class="text-slate-600 text-base sm:text-lg text-pretty">
              Discover our wide selection of beauty services performed by dedicated specialists in Islamabad.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div
              v-for="(cat, idx) in categoriesList"
              :key="idx"
              class="group relative bg-slate-50 hover:bg-pink-50/40 p-8 rounded-3xl border border-slate-200/80 hover:border-pink-200 transition-all duration-300 shadow-2xs hover:shadow-md flex flex-col justify-between"
            >
              <div>
                <div class="w-12 h-12 rounded-2xl bg-white shadow-xs border border-slate-100 text-pink-700 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                  <UIcon :name="serviceIconMap[cat] || 'i-lucide-sparkles'" class="w-6 h-6" />
                </div>
                <h3 class="font-serif text-xl font-bold text-slate-900 group-hover:text-pink-800 transition-colors">
                  {{ cat }}
                </h3>
                <p class="text-sm text-slate-600 mt-2 leading-relaxed">
                  Professional {{ cat.toLowerCase() }} services tailored to enhance your natural grace using premium products.
                </p>
              </div>

              <div class="mt-6 pt-4 border-t border-slate-200/60 flex items-center justify-between text-xs font-semibold text-pink-700">
                <span>Available at G-8/2 Lounge</span>
                <UIcon name="i-lucide-arrow-right" class="w-4 h-4 group-hover:translate-x-1 transition-transform" />
              </div>
            </div>
          </div>

          <!-- Special Treatment Banner -->
          <div class="mt-12 bg-linear-to-r from-pink-900 to-rose-900 text-white rounded-3xl p-8 sm:p-10 shadow-lg relative overflow-hidden">
            <div class="relative z-10 flex flex-col lg:flex-row items-center justify-between gap-6">
              <div class="space-y-2 text-center lg:text-left">
                <span class="inline-block px-3 py-1 bg-pink-700/80 rounded-full text-xs font-semibold text-pink-100">Featured Special</span>
                <h3 class="font-serif text-2xl sm:text-3xl font-bold">Keratox Hair Treatments &amp; Hair Transformation</h3>
                <p class="text-pink-100 text-sm sm:text-base max-w-2xl">
                  Restore smoothness, shine, and strength with our specialized hair treatment formulas. Highly praised by regular clients across Islamabad.
                </p>
              </div>
              <a
                href="#contact"
                class="shrink-0 px-6 py-3.5 bg-white text-pink-900 font-semibold rounded-full hover:bg-pink-50 transition-colors shadow-sm"
              >
                Inquire About Keratox
              </a>
            </div>
          </div>

        </div>
      </section>

      <!-- SECTION 5: MID-PAGE CTA -->
      <section class="py-16 bg-pink-50 border-y border-pink-100">
        <div class="max-w-5xl mx-auto px-4 text-center space-y-6">
          <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">Ready for Your Next Pampering Session?</h2>
          <p class="text-slate-600 text-base sm:text-lg max-w-2xl mx-auto">
            Book your haircut, facial, makeup session, or spa treatment at Beauty by Almas Islamabad today.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a
              href="#contact"
              class="w-full sm:w-auto px-8 py-3.5 bg-pink-700 hover:bg-pink-800 text-white font-semibold rounded-full shadow-sm hover:shadow-md transition-all"
            >
              Send Online Inquiry
            </a>
            <a
              :href="`tel:${businessPhone.replace(/\s+/g, '')}`"
              class="w-full sm:w-auto px-8 py-3.5 bg-white hover:bg-slate-100 text-slate-800 font-semibold rounded-full border border-slate-200 shadow-2xs transition-all"
            >
              Call {{ businessPhone }}
            </a>
          </div>
        </div>
      </section>

      <!-- SECTION 6: CLIENT REVIEWS -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start mb-16">
            <!-- Review Overview Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-pink-100 text-pink-800 text-xs font-bold uppercase tracking-wider">
                <UIcon name="i-lucide-star" class="w-3.5 h-3.5 text-pink-700" />
                <span>Selected Customer Reviews</span>
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">
                Loved by Hundreds of Clients in Islamabad
              </h2>
              <p class="text-slate-600 text-base">
                Read authentic feedback from regular guests and first-time visitors describing their results and experiences.
              </p>

              <!-- Overall Score Box -->
              <div class="bg-slate-50 p-6 rounded-2xl border border-slate-200/80 flex items-center gap-6">
                <div class="text-center shrink-0 border-r border-slate-200 pr-6">
                  <span class="block font-serif text-4xl font-bold text-slate-900">{{ businessRating }}</span>
                  <div class="flex items-center justify-center text-amber-400 my-1">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                  </div>
                  <span class="text-xs text-slate-500 font-medium">{{ businessReviewCount }} Google Reviews</span>
                </div>

                <!-- Rating Bars -->
                <div class="grow space-y-1.5">
                  <div v-for="stat in ratingStats" :key="stat.stars" class="flex items-center gap-2 text-xs">
                    <span class="w-3 font-medium text-slate-600 text-right">{{ stat.stars }}</span>
                    <UIcon name="i-lucide-star" class="w-3 h-3 text-amber-400 fill-amber-400 shrink-0" />
                    <div class="grow h-2 bg-slate-200 rounded-full overflow-hidden">
                      <div class="h-full bg-pink-700 rounded-full" :style="{ width: `${stat.percent}%` }"></div>
                    </div>
                    <span class="w-8 text-right text-slate-500">{{ stat.count }}</span>
                  </div>
                </div>
              </div>

              <div class="text-xs text-slate-500">
                <a :href="mapsExternalUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-pink-700 font-medium hover:underline">
                  <span>View all verified reviews on Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="w-3.5 h-3.5" />
                </a>
              </div>
            </div>

            <!-- Review Cards Grid -->
            <div class="lg:col-span-7 space-y-6">
              <div
                v-for="rev in reviewsList"
                :key="rev.review_id || rev.Name"
                class="bg-slate-50 p-6 rounded-2xl border border-slate-200/80 space-y-4 hover:border-pink-200 transition-colors"
              >
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-full bg-pink-200 text-pink-900 font-bold flex items-center justify-center text-sm overflow-hidden shrink-0">
                      <img
                        v-if="rev.ProfilePicture"
                        :src="rev.ProfilePicture"
                        :alt="rev.Name"
                        class="w-full h-full object-cover"
                        loading="lazy"
                        decoding="async"
                        referrerpolicy="no-referrer"
                      />
                      <span v-else>{{ (rev.Name || 'C')[0] }}</span>
                    </div>
                    <div>
                      <h3 class="font-bold text-slate-900 text-sm sm:text-base leading-snug">{{ rev.Name || 'Verified Client' }}</h3>
                      <p class="text-xs text-slate-500">{{ rev.When || 'Verified Customer' }}</p>
                    </div>
                  </div>

                  <!-- Stars -->
                  <div class="flex items-center text-amber-400">
                    <UIcon v-for="s in (rev.Rating || 5)" :key="s" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                  </div>
                </div>

                <div class="text-sm text-slate-700 leading-relaxed font-normal">
                  <p :class="{'line-clamp-3': !expandedReviews[rev.review_id]}">
                    &ldquo;{{ rev.Description || rev.text_original || rev.text_translated }}&rdquo;
                  </p>
                  <button
                    v-if="(rev.Description || '').length > 180"
                    type="button"
                    class="mt-2 text-xs font-semibold text-pink-700 hover:text-pink-800 underline focus:outline-hidden"
                    @click="toggleReview(rev.review_id)"
                  >
                    {{ expandedReviews[rev.review_id] ? 'Show less' : 'Read full review' }}
                  </button>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SECTION 7: OPENING HOURS -->
      <section id="hours" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-t border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-pink-100 text-pink-800 text-xs font-bold uppercase tracking-wider">
                <UIcon name="i-lucide-clock" class="w-3.5 h-3.5 text-pink-700" />
                <span>Operating Hours</span>
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">
                Open 7 Days a Week
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                We accommodate early morning as well as late evening beauty appointments for your ultimate convenience.
              </p>
              <div class="p-4 bg-white rounded-2xl border border-slate-200 text-xs sm:text-sm text-slate-600 space-y-2">
                <div class="flex items-center gap-2 text-slate-900 font-bold">
                  <UIcon name="i-lucide-info" class="w-4 h-4 text-pink-700" />
                  <span>Timezone: Asia/Karachi (PKT)</span>
                </div>
                <p>Sessions run in two main shifts daily to serve busy schedules across Islamabad.</p>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white rounded-3xl border border-slate-200/80 shadow-xs overflow-hidden">
                <div class="bg-pink-900 text-white p-6">
                  <h3 class="font-serif text-xl font-bold">Weekly Schedule</h3>
                  <p class="text-xs text-pink-200 mt-1">Highlighted day reflects your current local standard day</p>
                </div>

                <div class="divide-y divide-slate-100">
                  <div
                    v-for="item in openHoursList"
                    :key="item.day"
                    class="p-4 sm:p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-2 transition-colors"
                    :class="item.isToday ? 'bg-pink-50/70 font-semibold text-pink-950' : 'hover:bg-slate-50 text-slate-700'"
                  >
                    <div class="flex items-center gap-3">
                      <span class="w-28 text-sm font-bold">{{ item.day }}</span>
                      <span v-if="item.isToday" class="px-2 py-0.5 rounded-full bg-pink-700 text-white text-xs font-bold uppercase tracking-wide">Today</span>
                    </div>

                    <div class="text-xs sm:text-sm font-medium text-slate-600 space-y-0.5">
                      <div v-for="(slot, sIdx) in item.slots" :key="sIdx" class="flex items-center gap-1.5">
                        <UIcon name="i-lucide-clock" class="w-3.5 h-3.5 text-pink-700 shrink-0" />
                        <span>{{ slot }}</span>
                      </div>
                    </div>
                  </div>
                </div>

              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SECTION 8: LOCATION & MAP -->
      <section id="location" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-12 space-y-4">
            <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-pink-100 text-pink-800 text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-map-pin" class="w-3.5 h-3.5 text-pink-700" />
              <span>Location &amp; Access</span>
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">
              Visit Us in Sector G-8/2, Islamabad
            </h2>
            <p class="text-slate-600 text-base">
              Easy to reach with dedicated parking and accessible facilities.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
            
            <!-- Address Details Card -->
            <div class="lg:col-span-5 bg-slate-50 p-8 rounded-3xl border border-slate-200/80 flex flex-col justify-between space-y-6">
              <div class="space-y-6">
                <div class="space-y-2">
                  <h3 class="font-serif text-2xl font-bold text-slate-900">Beauty by Almas</h3>
                  <p class="text-sm text-slate-600 font-medium">Beauty Salon &amp; Day Spa</p>
                </div>

                <div class="space-y-4 text-sm text-slate-700">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-pink-700 shrink-0 mt-0.5" />
                    <div>
                      <strong class="block text-slate-900">Address:</strong>
                      <span>{{ businessAddress }}</span>
                      <span class="block text-xs text-slate-500 mt-1">Plus Code: {{ b?.plus_code || 'M2WV+QX Islamabad' }}</span>
                    </div>
                  </div>

                  <div class="flex items-center gap-3">
                    <UIcon name="i-lucide-phone" class="w-5 h-5 text-pink-700 shrink-0" />
                    <div>
                      <strong class="block text-slate-900">Phone:</strong>
                      <a :href="`tel:${businessPhone.replace(/\s+/g, '')}`" class="text-pink-700 font-semibold hover:underline">
                        {{ businessPhone }}
                      </a>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-accessibility" class="w-5 h-5 text-pink-700 shrink-0 mt-0.5" />
                    <div>
                      <strong class="block text-slate-900">Accessibility:</strong>
                      <span>Wheelchair accessible entrance &amp; parking lot available.</span>
                    </div>
                  </div>
                </div>
              </div>

              <div class="pt-6 border-t border-slate-200 space-y-3">
                <a
                  :href="mapsExternalUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 px-6 py-3.5 text-sm font-semibold text-white bg-pink-700 hover:bg-pink-800 rounded-full shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="w-4 h-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7 bg-slate-100 rounded-3xl overflow-hidden border border-slate-200/80 min-h-[350px] relative">
              <iframe
                title="Beauty by Almas Islamabad Location Map"
                :src="mapEmbedUrl"
                width="100%"
                height="100%"
                style="border: 0; min-height: 380px;"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                class="w-full h-full"
              ></iframe>
            </div>

          </div>
        </div>
      </section>

      <!-- SECTION 9: FAQ -->
      <section id="faq" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-t border-slate-200/60">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center mb-12 space-y-4">
            <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-pink-100 text-pink-800 text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-help-circle" class="w-3.5 h-3.5 text-pink-700" />
              <span>Got Questions?</span>
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-base">
              Find quick answers about our salon, services, and appointment bookings.
            </p>
          </div>

          <!-- FAQ Native Details Accordion -->
          <div class="space-y-4">
            <details
              v-for="(item, idx) in faqList"
              :key="idx"
              class="group bg-white rounded-2xl border border-slate-200/80 p-6 [&_summary::-webkit-details-marker]:hidden cursor-pointer"
            >
              <summary class="flex items-center justify-between gap-4 font-serif text-lg font-bold text-slate-900 select-none">
                <span>{{ item.q }}</span>
                <span class="w-8 h-8 rounded-full bg-pink-50 text-pink-700 flex items-center justify-center shrink-0 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed text-pretty">
                {{ item.a }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- SECTION 10: CONTACT & ENQUIRY FORM -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <!-- Left Info Column -->
            <div class="lg:col-span-5 space-y-8">
              <div>
                <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-pink-100 text-pink-800 text-xs font-bold uppercase tracking-wider mb-4">
                  <UIcon name="i-lucide-send" class="w-3.5 h-3.5 text-pink-700" />
                  <span>Get in Touch</span>
                </div>
                <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">
                  Book an Appointment or Send an Enquiry
                </h2>
                <p class="text-slate-600 text-base mt-3 leading-relaxed">
                  Have a question about our hair treatments, bridal makeup, or availability? Fill out the form or call us directly.
                </p>
              </div>

              <div class="space-y-4 text-slate-700 text-sm">
                <div class="flex items-center gap-3 p-4 rounded-2xl bg-slate-50 border border-slate-100">
                  <div class="w-10 h-10 rounded-full bg-pink-100 text-pink-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-500 font-medium">Direct Phone / WhatsApp</span>
                    <a :href="`tel:${businessPhone.replace(/\s+/g, '')}`" class="font-bold text-slate-900 hover:text-pink-700 text-base">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-center gap-3 p-4 rounded-2xl bg-slate-50 border border-slate-100">
                  <div class="w-10 h-10 rounded-full bg-pink-100 text-pink-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-500 font-medium">Address</span>
                    <span class="font-bold text-slate-900 text-sm block">G-8/2, Islamabad</span>
                    <span class="text-xs text-slate-500">{{ businessAddress }}</span>
                  </div>
                </div>
              </div>

              <div class="p-4 bg-pink-50 rounded-2xl border border-pink-100 text-xs text-pink-900 leading-relaxed">
                <strong class="block mb-1 font-bold">Booking Note:</strong>
                Submitting this form prepares your message directly in your default email application for instant sending.
              </div>
            </div>

            <!-- Right Contact Form Column -->
            <div class="lg:col-span-7 bg-slate-50 p-8 sm:p-10 rounded-3xl border border-slate-200/80 shadow-xs">
              <h3 class="font-serif text-2xl font-bold text-slate-900 mb-2">Send Message</h3>
              <p class="text-xs text-slate-500 mb-6">Required fields are marked with an asterisk (*)</p>

              <!-- Feedback Banner -->
              <div
                v-if="formFeedbackMessage"
                class="mb-6 p-4 rounded-xl text-sm"
                :class="formStatus === 'success' ? 'bg-emerald-50 border border-emerald-200 text-emerald-900' : 'bg-rose-50 border border-rose-200 text-rose-900'"
                aria-live="polite"
              >
                <div class="flex items-center gap-2 font-medium">
                  <UIcon :name="formStatus === 'success' ? 'i-lucide-check-circle' : 'i-lucide-alert-circle'" class="w-5 h-5 shrink-0" />
                  <span>{{ formFeedbackMessage }}</span>
                </div>
              </div>

              <!-- Native Form -->
              <form @submit.prevent="handleSubmit" class="space-y-5" novalidate>
                <!-- Honeypot Input -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <!-- Name Input -->
                <div>
                  <label for="form-name" class="block text-sm font-bold text-slate-900 mb-1">
                    Full Name <span class="text-rose-600">*</span>
                  </label>
                  <input
                    id="form-name"
                    v-model="form.name"
                    type="text"
                    required
                    maxlength="100"
                    autocomplete="name"
                    placeholder="e.g. Sara Ahmed"
                    class="w-full px-4 py-3 bg-white border rounded-xl text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-pink-700"
                    :class="formErrors.name ? 'border-rose-500' : 'border-slate-300'"
                    :aria-invalid="!!formErrors.name"
                    :aria-describedby="formErrors.name ? 'err-name' : undefined"
                  />
                  <p v-if="formErrors.name" id="err-name" class="text-xs text-rose-600 mt-1 font-medium">{{ formErrors.name }}</p>
                </div>

                <!-- Email & Phone Grid -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                  <div>
                    <label for="form-email" class="block text-sm font-bold text-slate-900 mb-1">
                      Email Address <span class="text-rose-600">*</span>
                    </label>
                    <input
                      id="form-email"
                      v-model="form.email"
                      type="email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="name@example.com"
                      class="w-full px-4 py-3 bg-white border rounded-xl text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-pink-700"
                      :class="formErrors.email ? 'border-rose-500' : 'border-slate-300'"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'err-email' : undefined"
                    />
                    <p v-if="formErrors.email" id="err-email" class="text-xs text-rose-600 mt-1 font-medium">{{ formErrors.email }}</p>
                  </div>

                  <div>
                    <label for="form-phone" class="block text-sm font-bold text-slate-900 mb-1">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input
                      id="form-phone"
                      v-model="form.phone"
                      type="tel"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 300 1234567"
                      class="w-full px-4 py-3 bg-white border rounded-xl text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-pink-700 border-slate-300"
                    />
                    <p v-if="formErrors.phone" class="text-xs text-rose-600 mt-1 font-medium">{{ formErrors.phone }}</p>
                  </div>
                </div>

                <!-- Message Textarea -->
                <div>
                  <label for="form-message" class="block text-sm font-bold text-slate-900 mb-1">
                    Your Message / Desired Service <span class="text-rose-600">*</span>
                  </label>
                  <textarea
                    id="form-message"
                    v-model="form.message"
                    required
                    rows="4"
                    maxlength="2000"
                    placeholder="Describe the services you'd like to book or questions you have..."
                    class="w-full px-4 py-3 bg-white border rounded-xl text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-pink-700"
                    :class="formErrors.message ? 'border-rose-500' : 'border-slate-300'"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'err-msg' : undefined"
                  ></textarea>
                  <p v-if="formErrors.message" id="err-msg" class="text-xs text-rose-600 mt-1 font-medium">{{ formErrors.message }}</p>
                </div>

                <div class="text-xs text-slate-500">
                  This form opens your default email client with your message prepared to send.
                </div>

                <button
                  type="submit"
                  :disabled="formStatus === 'sending'"
                  class="w-full min-h-[44px] px-8 py-3.5 bg-pink-700 hover:bg-pink-800 text-white font-semibold rounded-xl shadow-xs transition-colors flex items-center justify-center gap-2 disabled:opacity-50"
                >
                  <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="w-5 h-5 animate-spin" />
                  <UIcon v-else name="i-lucide-send" class="w-4 h-4" />
                  <span>{{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Enquiry' }}</span>
                </button>
              </form>

            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-400 py-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="space-y-3">
            <h3 class="font-serif text-xl font-bold text-white">{{ businessTitle }}</h3>
            <p class="text-xs text-slate-400 leading-relaxed">
              Premier beauty salon and day spa in G-8/2, Islamabad. Providing high-quality hair, skincare, and beauty treatments.
            </p>
          </div>

          <div>
            <h4 class="font-bold text-white text-sm mb-3">Quick Links</h4>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-pink-400 transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-pink-400 transition-colors">Our Services</a></li>
              <li><a href="#reviews" class="hover:text-pink-400 transition-colors">Client Reviews</a></li>
              <li><a href="#hours" class="hover:text-pink-400 transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-pink-400 transition-colors">Location &amp; Map</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-white text-sm mb-3">Contact Info</h4>
            <ul class="space-y-2 text-xs">
              <li>Phone: <a :href="`tel:${businessPhone.replace(/\s+/g, '')}`" class="text-pink-400 hover:underline">{{ businessPhone }}</a></li>
              <li>Sector G-8/2, Islamabad</li>
              <li>Plus Code: {{ b?.plus_code || 'M2WV+QX' }}</li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-white text-sm mb-3">Customer Rating</h4>
            <div class="flex items-center gap-1 text-amber-400 mb-1">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
            </div>
            <p class="text-xs text-slate-400">4.8 out of 5 stars based on 140 client reviews.</p>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex items-center gap-4">
            <a :href="mapsExternalUrl" target="_blank" rel="noopener noreferrer" class="hover:text-slate-300">Google Maps Page</a>
          </div>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR (md:hidden) -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 shadow-lg pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-3">
        <a
          :href="`tel:${businessPhone.replace(/\s+/g, '')}`"
          class="flex items-center justify-center gap-2 py-3 px-4 bg-slate-100 hover:bg-slate-200 text-slate-900 font-bold text-xs rounded-xl shadow-2xs border border-slate-200"
        >
          <UIcon name="i-lucide-phone" class="w-4 h-4 text-pink-700" />
          <span>Call Salon</span>
        </a>

        <a
          href="#contact"
          class="flex items-center justify-center gap-2 py-3 px-4 bg-pink-700 hover:bg-pink-800 text-white font-bold text-xs rounded-xl shadow-2xs"
        >
          <UIcon name="i-lucide-calendar" class="w-4 h-4" />
          <span>Book Enquiry</span>
        </a>
      </div>
    </div>

  </div>
</template>
