<script setup lang="ts">
/**
 * Senior Nuxt 4 Engineer & Conversion Copywriter
 * Business: Beauty by Almas Islamabad
 * Archetype: Beauty Salon / Spa
 */

definePageMeta({ colorMode: 'light' })

const business = {
  title: "Beauty by Almas Islamabad",
  category: "Beauty salon",
  categories: [
    "Beauty salon",
    "Beautician",
    "Day spa",
    "Eyebrow bar",
    "Eyelash salon",
    "Facial spa",
    "Make-up artist",
    "Massage spa",
    "Nail salon",
    "Waxing hair removal service"
  ],
  address: "House 117, 2 Street 38, G 8/2 G-8, Islamabad, 44080, Pakistan",
  complete_address: {
    borough: "G-8/2 G 8/2 G-8",
    street: "House 117, 2 Street 38",
    city: "Islamabad",
    postal_code: "44080",
    state: "",
    country: "PK"
  },
  phone: "+92 334 5393902",
  review_count: 140,
  review_rating: 4.8,
  reviews_per_rating: { "1": 6, "2": 0, "3": 1, "4": 5, "5": 128 },
  latitude: 33.6968792,
  longitude: 73.0449505,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLep-iZWe16TEuhNNo-Lda9eiCoakU806moB0dbCWT3vBC6TclkBx4phiQLzj_9eTu3mhMO0H5sAufCrItfxKjmJ2JSrCJj2yHrYATxJj2aXu_nNP-Qc3CoKsujNuQW7MC_4uHbk8RDIT10R=w1200-k-no",
  timezone: "Asia/Karachi",
  place_id: "ChIJX6AOjN-_3zgRAwNHKo_dHKI",
  link: "https://www.google.com/maps/place/Beauty+by+Almas+Islamabad/data=!4m7!3m6!1s0x38dfbfdf8c0ea05f:0xa21cdd8f2a470303!8m2!3d33.6968792!4d73.0449505!16s%2Fg%2F11kf9vys4f!19sChIJX6AOjN-_3zgRAwNHKo_dHKI?authuser=0&hl=en",
  open_hours: {
    "Monday": ["12–8 AM", "10 AM–12 AM"],
    "Tuesday": ["12–8 AM", "10 AM–12 AM"],
    "Wednesday": ["12–7 AM", "10 AM–12 AM"],
    "Thursday": ["12–8 AM", "10 AM–12 AM"],
    "Friday": ["12–8 AM", "10 AM–12 AM"],
    "Saturday": ["12–8 AM", "10 AM–12 AM"],
    "Sunday": ["12–8 AM", "10 AM–12 AM"]
  },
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
      Name: "Loue Loue",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJiQYDHKlNNcFSpSKAz_GRvg5iNcYO7xkFggOYiYiRDawFOuA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I went to beauty by almas today for my hair services. I took there services and was amazed by the results . The whole staff was so helpful and well trained. It was my first experience with them which I found totally enjoyed a lot.. definitely recommend them for best beauty experience.",
      When: "5 days ago",
      published_at: "2026-11-28T09:55:03.842007Z"
    },
    {
      Name: "Arooj Noor",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjW_VMeQQwohHNTah0PzM3QYR5eritatQEi4DCVwTo2AA-Mo3k1x=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Absolute Perfection!\nI recently visited Beauty lounge by Almas and I am beyond impressed with the results!\nThe staff are true professionals who take the time to understand exactly what you want. From the incredible attention to detail to the top-tier products they use, every part of the experience felt luxurious and tailored. My hair and makeup turned out even better than I imagined. I received compliments all night!",
      When: "4 months ago",
      published_at: "2026-07-20T14:02:35.095177Z"
    },
    {
      Name: "Sabahat Afsheen",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjU5zDmhzI64HGO2VD-HSu_VHlBT8nln94igFNFicfq3qv72D4-x=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I'm a regular at this salon. N i absolutely recommend them. If you are looking for a salon with very well trained staff, cooperative management and where you feel that you are actually taken care of, then Beauty by Almas is for you. Iqra understands the customers n their needs and their staff including Komal n Izma are very cooperative, caring and skillful.",
      When: "3 months ago",
      published_at: "2026-08-11T07:23:39.458264Z"
    },
    {
      Name: "Nida ilyas",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUmDW5h7DzWmXbahGr4oRib71swm5lQRxj5EfG7yGMmzlee4i4=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "i had keratox hair tretmnt. from here\nit was reallly excelent expierince ever. i am vry much satisfied alhamfulilah",
      When: "a month ago",
      published_at: "2026-10-04T07:43:28.885534Z"
    }
  ]
}

// Accent: Rose-themed for beauty/spa
const brandStyles = {
  '--brand': '#e11d48',
  '--brand-dark': '#be123c',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#9f1239'
}

// State
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const expandedReviews = ref<Set<number>>(new Set())

onMounted(() => {
  try {
    todayDay.value = new Intl.DateTimeFormat('en-US', { 
      weekday: 'long', 
      timeZone: business.timezone 
    }).format(new Date())
  } catch {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

// Derived
const cleanAddress = computed(() => {
  const { street, city, postal_code, country } = business.complete_address
  return [street, city, postal_code, country].filter(Boolean).join(', ')
})

const telLink = computed(() => `tel:${business.phone.replace(/[^\d+]/g, '')}`)

const googleMapsDir = computed(() => 
  `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`
)

const navLinks = [
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Hours', to: '#hours' },
  { label: 'Contact', to: '#contact' }
]

const primaryServices = computed(() => 
  business.categories.filter(c => c !== business.category).slice(0, 8)
)

const sortedReviews = computed(() => 
  [...business.user_reviews].sort((a, b) => b.Rating - a.Rating).slice(0, 6)
)

const ratingPercentage = (stars: string) => {
  const count = (business.reviews_per_rating as any)[stars] || 0
  return (count / business.review_count) * 100
}

const formatDate = (iso: string) => {
  const d = new Date(iso)
  return d.toLocaleDateString('en-US', { month: 'long', year: 'numeric' })
}

const toggleReview = (idx: number) => {
  if (expandedReviews.value.has(idx)) {
    expandedReviews.value.delete(idx)
  } else {
    expandedReviews.value.add(idx)
  }
}

// SEO
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${business.title} | Premium ${business.category} in Islamabad`,
  description: `Discover Absolute Perfection at ${business.title}. Highly-rated beauty services including hair treatments, makeup, and skin care in G-8, Islamabad.`,
  ogTitle: `${business.title} | ${business.category} in Islamabad`,
  ogDescription: `Luxurious beauty experience in Islamabad. ${business.review_rating} rating from ${business.review_count} clients.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh bg-white font-sans text-stone-900 antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:ring-2 focus:ring-(--brand) focus:ring-offset-2">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 border-b border-stone-100 bg-white/90 backdrop-blur-md">
      <nav class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <a href="#" class="font-serif text-xl font-bold tracking-tight text-stone-950 sm:text-2xl">
            Almas <span class="text-(--brand-ink)">Beauty</span>
          </a>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex md:items-center md:gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-medium text-stone-600 transition-colors hover:text-(--brand-ink)">
            {{ link.label }}
          </a>
          <a :href="telLink" class="inline-flex items-center justify-center rounded-full bg-(--brand) px-5 py-2 text-sm font-semibold text-white shadow-sm transition-all hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 active:scale-95">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="inline-flex h-10 w-10 items-center justify-center rounded-md text-stone-600 md:hidden"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <div 
        v-if="isMenuOpen"
        id="mobile-menu"
        class="border-b border-stone-100 bg-white md:hidden"
        v-on-click-outside="() => isMenuOpen = false"
      >
        <div class="space-y-1 px-4 pt-2 pb-6">
          <a 
            v-for="link in navLinks" 
            :key="link.to" 
            :href="link.to"
            @click="isMenuOpen = false"
            class="block rounded-md px-3 py-3 text-base font-medium text-stone-600 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
          >
            {{ link.label }}
          </a>
          <div class="mt-4 px-3">
            <a :href="telLink" class="flex w-full items-center justify-center rounded-lg bg-(--brand) py-4 text-center text-lg font-bold text-white shadow-md">
              Call to Book Now
            </a>
          </div>
        </div>
      </div>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-stone-50 pt-16 pb-20 sm:pt-24 sm:pb-32 lg:pt-32 lg:pb-40">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-16">
            <div class="lg:col-span-7">
              <div class="inline-flex items-center gap-2 rounded-full bg-(--brand-soft) px-3 py-1 text-xs font-bold tracking-wider text-(--brand-ink) uppercase sm:text-sm">
                <UIcon name="i-lucide-sparkles" class="size-4" />
                Top-Rated Beauty Lounge in Islamabad
              </div>
              <h1 class="mt-6 font-serif text-4xl font-bold tracking-tight text-stone-950 sm:text-6xl xl:text-7xl">
                {{ business.title }}
              </h1>
              <p class="mt-6 max-w-2xl text-lg leading-relaxed text-stone-600 sm:text-xl">
                Experience luxury and perfection in G-8 Islamabad. From transformative hair treatments to expert makeup, our well-trained professionals deliver flawless results tailored to your unique beauty.
              </p>
              
              <div class="mt-4 flex items-center gap-4">
                <div class="flex items-center">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-(--brand) text-(--brand)" />
                </div>
                <span class="text-sm font-bold text-stone-900">
                  {{ business.review_rating }} Rating
                </span>
                <span class="text-stone-300">•</span>
                <span class="text-sm text-stone-600">{{ business.review_count }} Reviews on Google</span>
              </div>

              <div class="mt-10 flex flex-col gap-4 sm:flex-row">
                <a :href="telLink" class="inline-flex h-14 items-center justify-center rounded-full bg-(--brand) px-8 text-lg font-bold text-white shadow-lg transition-all hover:bg-(--brand-dark) hover:shadow-xl focus-visible:ring-2 focus-visible:ring-(--brand) active:scale-95">
                  Book an Appointment
                </a>
                <a :href="googleMapsDir" target="_blank" rel="noopener noreferrer" class="inline-flex h-14 items-center justify-center rounded-full border border-stone-200 bg-white px-8 text-lg font-bold text-stone-900 shadow-sm transition-all hover:bg-stone-50 active:scale-95">
                  Get Directions
                </a>
              </div>
            </div>
            
            <div class="mt-16 lg:col-span-5 lg:mt-0">
              <div class="relative aspect-3/4 overflow-hidden rounded-2xl bg-stone-200 shadow-2xl">
                <img 
                  :src="business.thumbnail" 
                  :alt="`${business.title} – ${business.category}`"
                  class="h-full w-full object-cover transition-transform duration-700 hover:scale-105"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  @error="(e) => (e.target as HTMLElement).parentElement?.classList.add('hidden')"
                />
                <div class="absolute inset-0 bg-linear-to-t from-black/20 to-transparent"></div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="border-y border-stone-100 bg-white py-8">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-4 md:grid-cols-4 lg:gap-8">
            <div class="flex items-center gap-3">
              <div class="flex size-10 shrink-0 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <div class="min-w-0">
                <p class="text-xs font-bold text-stone-400 uppercase tracking-wide">Location</p>
                <p class="truncate text-sm font-medium text-stone-900">Islamabad G-8</p>
              </div>
            </div>
            <div class="flex items-center gap-3">
              <div class="flex size-10 shrink-0 items-center justify-center rounded-full bg-emerald-50 text-emerald-700">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <div class="min-w-0">
                <p class="text-xs font-bold text-stone-400 uppercase tracking-wide">Today</p>
                <p v-if="todayDay && business.open_hours[todayDay]" class="truncate text-sm font-medium text-stone-900">
                  {{ business.open_hours[todayDay][0] }}
                </p>
                <p v-else class="truncate text-sm font-medium text-stone-900">Open Daily</p>
              </div>
            </div>
            <div class="flex items-center gap-3">
              <div class="flex size-10 shrink-0 items-center justify-center rounded-full bg-blue-50 text-blue-700">
                <UIcon name="i-lucide-shield-check" class="size-5" />
              </div>
              <div class="min-w-0">
                <p class="text-xs font-bold text-stone-400 uppercase tracking-wide">Staff</p>
                <p class="truncate text-sm font-medium text-stone-900">Highly Trained</p>
              </div>
            </div>
            <div class="flex items-center gap-3">
              <div class="flex size-10 shrink-0 items-center justify-center rounded-full bg-amber-50 text-amber-700">
                <UIcon name="i-lucide-thumbs-up" class="size-5" />
              </div>
              <div class="min-w-0">
                <p class="text-xs font-bold text-stone-400 uppercase tracking-wide">Satisfaction</p>
                <p class="truncate text-sm font-medium text-stone-900">Top-Tier Results</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-20 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:items-center lg:gap-24">
            <div>
              <h2 class="font-serif text-3xl font-bold tracking-tight text-stone-950 sm:text-4xl">
                Personalized Care & Professional Excellence
              </h2>
              <div class="mt-8 space-y-6 text-lg leading-relaxed text-stone-600">
                <p>
                  At {{ business.title }}, we believe in results that speak for themselves. Our management and skilled staff, including Iqra, Komal, and Izma, are dedicated to understanding your specific beauty needs and providing a luxurious, tailored experience.
                </p>
                <p>
                  Whether you are visiting for a transformative hair treatment or detailed makeup, our team uses top-tier products to ensure perfection. Our regular clients value the cooperative management and the skillful attention we bring to every appointment.
                </p>
              </div>
              
              <ul class="mt-10 grid grid-cols-1 gap-4 sm:grid-cols-2">
                <li v-for="opt in business.about[0].options.filter(o => o.enabled)" :key="opt.name" class="flex items-center gap-3 text-sm font-medium text-stone-700">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-emerald-600" />
                  {{ opt.name }}
                </li>
              </ul>
            </div>
            <div class="mt-16 lg:mt-0">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4 pt-12">
                  <div class="aspect-square rounded-2xl bg-stone-100 p-8 flex flex-col justify-end ring-1 ring-stone-200">
                    <p class="text-4xl font-serif font-bold text-(--brand-ink)">140+</p>
                    <p class="mt-1 text-sm text-stone-500 font-medium">Happy Clients</p>
                  </div>
                  <div class="aspect-3/4 rounded-2xl bg-stone-200 overflow-hidden">
                    <div class="h-full w-full bg-stone-300 animate-pulse"></div>
                  </div>
                </div>
                <div class="space-y-4">
                  <div class="aspect-3/4 rounded-2xl bg-stone-200 overflow-hidden">
                    <div class="h-full w-full bg-stone-400 animate-pulse"></div>
                  </div>
                  <div class="aspect-square rounded-2xl bg-(--brand-soft) p-8 flex flex-col justify-end ring-1 ring-(--brand-soft)">
                    <p class="text-4xl font-serif font-bold text-(--brand-ink)">4.8</p>
                    <p class="mt-1 text-sm text-stone-500 font-medium">Star Rating</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 bg-stone-50 py-20 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="font-serif text-3xl font-bold tracking-tight text-stone-950 sm:text-4xl">Our Expert Services</h2>
            <p class="mx-auto mt-4 max-w-2xl text-lg text-stone-600">
              From hair artistry to relaxing spa treatments, we offer a comprehensive range of beauty solutions.
            </p>
          </div>

          <div class="mt-16 grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-4">
            <div v-for="service in primaryServices" :key="service" class="group relative rounded-2xl bg-white p-8 shadow-sm transition-all hover:shadow-md hover:-translate-y-1 ring-1 ring-stone-200/50">
              <div class="flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink) transition-colors group-hover:bg-(--brand) group-hover:text-white">
                <UIcon name="i-lucide-scissors" class="size-6" />
              </div>
              <h3 class="mt-6 text-lg font-bold text-stone-950">{{ service }}</h3>
              <p class="mt-2 text-sm text-stone-500 leading-relaxed">
                Professional services tailored to your style, delivered with precision and care.
              </p>
              <div class="mt-6 flex items-center text-sm font-bold text-(--brand-ink)">
                Book Now <UIcon name="i-lucide-arrow-right" class="ml-1 size-4" />
              </div>
              <a :href="telLink" class="absolute inset-0" aria-label="Book {{ service }}"></a>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-20 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 gap-16 lg:grid-cols-12">
            <!-- Stats -->
            <div class="lg:col-span-4">
              <h2 class="font-serif text-3xl font-bold tracking-tight text-stone-950">Trusted by the Community</h2>
              <p class="mt-4 text-stone-600">
                What our regular clients and guests have to say about their experience at our Islamabad lounge.
              </p>
              
              <div class="mt-10 rounded-2xl bg-stone-50 p-8 ring-1 ring-stone-100">
                <div class="flex items-end gap-3">
                  <span class="text-5xl font-serif font-bold text-stone-950">{{ business.review_rating }}</span>
                  <div class="pb-1">
                    <div class="flex gap-0.5">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-(--brand) text-(--brand)" />
                    </div>
                    <p class="mt-1 text-sm font-medium text-stone-500">{{ business.review_count }} total reviews</p>
                  </div>
                </div>

                <div class="mt-8 space-y-3">
                  <div v-for="star in ['5', '4', '3', '2', '1']" :key="star" class="flex items-center gap-3">
                    <span class="w-2 text-xs font-bold text-stone-400">{{ star }}</span>
                    <div class="h-2 flex-1 overflow-hidden rounded-full bg-stone-200">
                      <div class="h-full bg-(--brand) transition-all duration-1000" :style="{ width: `${ratingPercentage(star)}%` }"></div>
                    </div>
                    <span class="w-8 text-right text-xs font-medium text-stone-400">{{ Math.round(ratingPercentage(star)) }}%</span>
                  </div>
                </div>
                
                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="mt-10 flex items-center justify-center gap-2 rounded-lg bg-white px-4 py-3 text-sm font-bold text-stone-900 shadow-sm ring-1 ring-stone-200 transition-colors hover:bg-stone-50">
                  <UIcon name="i-lucide-external-link" class="size-4" />
                  Read all Google Reviews
                </a>
              </div>
            </div>

            <!-- Review Cards -->
            <div class="lg:col-span-8">
              <div class="grid grid-cols-1 gap-6 sm:grid-cols-2">
                <div v-for="(review, idx) in sortedReviews" :key="idx" class="flex flex-col rounded-2xl bg-white p-6 shadow-sm ring-1 ring-stone-100 transition-all hover:shadow-md">
                  <div class="flex items-center gap-3">
                    <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                    <div>
                      <p class="text-sm font-bold text-stone-950">{{ review.Name }}</p>
                      <p class="text-xs text-stone-500">{{ formatDate(review.published_at) }}</p>
                    </div>
                  </div>
                  <div class="mt-4 flex gap-0.5">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="['size-4', i <= review.Rating ? 'fill-amber-400 text-amber-400' : 'text-stone-200']" />
                  </div>
                  <blockquote class="mt-4 flex-1">
                    <p :class="['text-sm leading-relaxed text-stone-600 whitespace-pre-line', expandedReviews.has(idx) ? '' : 'line-clamp-4']">
                      {{ review.Description }}
                    </p>
                    <button 
                      v-if="review.Description.length > 180"
                      @click="toggleReview(idx)"
                      class="mt-2 text-xs font-bold text-(--brand-ink) hover:underline"
                    >
                      {{ expandedReviews.has(idx) ? 'Show less' : 'Read more' }}
                    </button>
                  </blockquote>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Visit -->
      <section id="hours" class="scroll-mt-24 border-t border-stone-100 bg-stone-50 py-20 sm:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-16">
            <div class="lg:col-span-5">
              <h2 class="font-serif text-3xl font-bold tracking-tight text-stone-950">Opening Hours</h2>
              <p class="mt-4 text-stone-600">We are open daily to accommodate your busy schedule.</p>
              
              <div class="mt-10 overflow-hidden rounded-2xl bg-white shadow-sm ring-1 ring-stone-200/50">
                <table class="w-full text-left text-sm">
                  <tbody class="divide-y divide-stone-100">
                    <tr 
                      v-for="(ranges, day) in business.open_hours" 
                      :key="day"
                      :class="[day === todayDay ? 'bg-(--brand-soft) text-(--brand-ink)' : 'text-stone-600']"
                    >
                      <td class="px-6 py-4 font-bold">{{ day }}</td>
                      <td class="px-6 py-4 font-medium">{{ ranges.join(' · ') }}</td>
                    </tr>
                  </tbody>
                </table>
              </div>
              <p class="mt-4 text-xs text-stone-400 px-2 italic">Note: Hours may vary on public holidays.</p>
            </div>

            <div id="contact" class="mt-20 scroll-mt-24 lg:col-span-7 lg:mt-0">
              <h2 class="font-serif text-3xl font-bold tracking-tight text-stone-950">Visit Our Lounge</h2>
              <p class="mt-4 text-stone-600">Located in the heart of G-8 Islamabad, we provide a peaceful escape for your beauty needs.</p>
              
              <div class="mt-10 grid gap-8 sm:grid-cols-2">
                <div class="space-y-6">
                  <div class="flex gap-4">
                    <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-stone-100 text-stone-600">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-stone-950">Address</p>
                      <p class="mt-1 text-sm leading-relaxed text-stone-600">{{ cleanAddress }}</p>
                      <a :href="googleMapsDir" target="_blank" rel="noopener noreferrer" class="mt-2 inline-flex items-center text-sm font-bold text-(--brand-ink) hover:underline">
                        Get Directions <UIcon name="i-lucide-external-link" class="ml-1 size-3" />
                      </a>
                    </div>
                  </div>
                  <div class="flex gap-4">
                    <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-stone-100 text-stone-600">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-stone-950">Phone</p>
                      <p class="mt-1 text-sm text-stone-600">{{ business.phone }}</p>
                      <a :href="telLink" class="mt-2 inline-flex items-center text-sm font-bold text-(--brand-ink) hover:underline">
                        Call to Book
                      </a>
                    </div>
                  </div>
                </div>

                <div class="overflow-hidden rounded-2xl bg-stone-200 ring-1 ring-stone-200 h-64 sm:h-auto">
                  <iframe 
                    :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
                    class="h-full w-full grayscale contrast-125"
                    loading="lazy"
                    :title="`Map showing ${business.title}`"
                    referrerpolicy="no-referrer-when-downgrade"
                  ></iframe>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CTA Band -->
      <section class="relative isolate overflow-hidden bg-stone-950 py-16 sm:py-24">
        <div class="absolute inset-0 -z-10 opacity-20 bg-[radial-gradient(45%_45%_at_50%_50%,var(--brand)_0%,transparent_100%)]"></div>
        <div class="mx-auto max-w-7xl px-4 text-center sm:px-6 lg:px-8">
          <h2 class="font-serif text-3xl font-bold tracking-tight text-white sm:text-4xl">Ready for a Best Beauty Experience?</h2>
          <p class="mx-auto mt-6 max-w-xl text-lg text-stone-400">
            Book your appointment today and let our expert staff take care of your beauty needs with top-tier professional results.
          </p>
          <div class="mt-10 flex flex-col items-center justify-center gap-4 sm:flex-row">
            <a :href="telLink" class="inline-flex h-14 items-center justify-center rounded-full bg-(--brand) px-10 text-lg font-bold text-white shadow-lg transition-all hover:bg-(--brand-dark) hover:scale-105 active:scale-95">
              Call {{ business.phone }}
            </a>
            <a :href="googleMapsDir" target="_blank" rel="noopener noreferrer" class="inline-flex h-14 items-center justify-center rounded-full border border-stone-700 bg-transparent px-10 text-lg font-bold text-white transition-all hover:bg-stone-900">
              Visit Our Salon
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-stone-100 bg-white py-12 sm:py-16">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 gap-12 sm:grid-cols-2 lg:grid-cols-4">
          <div class="col-span-1 lg:col-span-1">
            <a href="#" class="font-serif text-xl font-bold text-stone-950">
              Almas <span class="text-(--brand-ink)">Beauty</span>
            </a>
            <p class="mt-6 text-sm leading-relaxed text-stone-500">
              Islamabad's premier beauty destination for well-trained professional care, luxury products, and flawless results.
            </p>
          </div>
          
          <div>
            <h3 class="text-sm font-bold text-stone-950 uppercase tracking-wider">Quick Links</h3>
            <ul class="mt-6 space-y-4">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="text-sm text-stone-500 hover:text-(--brand-ink)">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h3 class="text-sm font-bold text-stone-950 uppercase tracking-wider">Contact</h3>
            <ul class="mt-6 space-y-4 text-sm text-stone-500">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="mt-0.5 size-4 shrink-0 text-stone-400" />
                {{ cleanAddress }}
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0 text-stone-400" />
                {{ business.phone }}
              </li>
            </ul>
          </div>

          <div>
            <h3 class="text-sm font-bold text-stone-950 uppercase tracking-wider">Stay Connected</h3>
            <p class="mt-6 text-sm text-stone-500">
              Find us on Google Maps for latest updates and shared customer photos.
            </p>
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="mt-6 inline-flex items-center gap-2 text-sm font-bold text-(--brand-ink) hover:underline">
              View Google Listing <UIcon name="i-lucide-arrow-right" class="size-4" />
            </a>
          </div>
        </div>
        
        <div class="mt-12 border-t border-stone-100 pt-8 text-center text-xs text-stone-400 sm:flex sm:items-center sm:justify-between sm:text-left">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p class="mt-2 sm:mt-0">Photos provided by Google Business Listing and verified customers.</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
@import "tailwindcss";
@import "@nuxt/ui";

:root {
  --brand: v-bind('brandStyles["--brand"]');
  --brand-dark: v-bind('brandStyles["--brand-dark"]');
  --brand-soft: v-bind('brandStyles["--brand-soft"]');
  --brand-ink: v-bind('brandStyles["--brand-ink"]');
}

/* Custom Serif font stack for that premium spa feel */
.font-serif {
  font-family: "Playfair Display", "Georgia", "Times New Roman", serif;
}

/* Hide scrollbar for clean appearance */
.no-scrollbar::-webkit-scrollbar {
  display: none;
}
.no-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}

/* Performance optimizations */
img {
  content-visibility: auto;
}
</style>
