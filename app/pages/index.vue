<script setup lang="ts">
const business = {
  name: "Beauty by Almas Islamabad",
  category: "Beauty Salon",
  address: "House 117, 2 Street 38, G 8/2 G-8, Islamabad, 44080, Pakistan",
  phone: "+92 334 5393902",
  rating: 4.8,
  reviewCount: 140,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLep-iZWe16TEuhNNo-Lda9eiCoakU806moB0dbCWT3vBC6TclkBx4phiQLzj_9eTu3mhMO0H5sAufCrItfxKjmJ2JSrCJj2yHrYATxJj2aXu_nNP-Qc3CoKsujNuQW7MC_4uHbk8RDIT10R=w408-h345-k-no",
  hours: {
    Monday: ["12:00 AM - 8:00 AM", "10:00 AM - 12:00 AM"],
    Tuesday: ["12:00 AM - 8:00 AM", "10:00 AM - 12:00 AM"],
    Wednesday: ["12:00 AM - 7:00 AM", "10:00 AM - 12:00 AM"],
    Thursday: ["12:00 AM - 8:00 AM", "10:00 AM - 12:00 AM"],
    Friday: ["12:00 AM - 8:00 AM", "10:00 AM - 12:00 AM"],
    Saturday: ["12:00 AM - 8:00 AM", "10:00 AM - 12:00 AM"],
    Sunday: ["12:00 AM - 8:00 AM", "10:00 AM - 12:00 AM"],
  },
  reviews: [
    { name: "Loue Loue", rating: 5, text: "I went to beauty by almas today for my hair services. I took there services and was amazed by the results." },
    { name: "Arooj Noor", rating: 5, text: "Absolute Perfection! I recently visited Beauty lounge by Almas and I am beyond impressed with the results!" },
    { name: "Sabahat Afsheen", rating: 5, text: "I'm a regular at this salon. If you are looking for a salon with very well trained staff, Beauty by Almas is for you." }
  ]
}

useSeoMeta({
  title: `${business.name} | ${business.category}`,
  description: `Professional beauty services and spa treatments at ${business.name} in Islamabad. Experience top-tier hair care, makeup, and relaxation.`,
  ogTitle: business.name,
  ogDescription: `Visit ${business.name} for expert beauty care in G-8, Islamabad.`
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
        <span class="text-xl font-bold tracking-tight text-gray-900">{{ business.name }}</span>
        <div class="hidden md:flex gap-6 text-sm font-medium text-gray-600">
          <a href="#about" class="hover:text-pink-600 transition">About</a>
          <a href="#services" class="hover:text-pink-600 transition">Services</a>
          <a href="#reviews" class="hover:text-pink-600 transition">Reviews</a>
        </div>
        <UButton to="tel:+923345393902" color="pink" variant="solid" size="sm">Call Now</UButton>
      </nav>
    </header>

    <!-- Hero -->
    <section class="max-w-7xl mx-auto px-6 py-16 md:py-24 grid md:grid-cols-2 gap-12 items-center">
      <div>
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-pink-50 text-pink-700 text-xs font-semibold mb-6">
          <UIcon name="i-lucide-star" class="w-3 h-3" />
          {{ business.rating }} Rating ({{ business.reviewCount }}+ Reviews)
        </div>
        <h1 class="text-5xl md:text-6xl font-extrabold tracking-tight text-gray-900 mb-6">Experience Premium Beauty Care</h1>
        <p class="text-lg text-gray-600 mb-8 max-w-lg">Indulge in expert hair services, rejuvenating spa treatments, and flawless makeup artistry at Beauty by Almas. Located in the heart of G-8, Islamabad.</p>
        <div class="flex gap-4">
          <UButton to="tel:+923345393902" size="lg" color="pink">Book Appointment</UButton>
        </div>
      </div>
      <div class="relative">
        <img :src="business.thumbnail" alt="Beauty by Almas Salon" class="rounded-3xl shadow-xl w-full h-auto object-cover aspect-square" />
      </div>
    </section>

    <!-- Services -->
    <section id="services" class="bg-gray-50 py-20">
      <div class="max-w-7xl mx-auto px-6">
        <h2 class="text-3xl font-bold text-center mb-12">Our Services</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <UCard v-for="service in ['Hair Styling', 'Skincare & Facials', 'Nail & Waxing']" :key="service" class="bg-white">
            <template #header>
              <h3 class="font-semibold text-lg">{{ service }}</h3>
            </template>
            <p class="text-gray-600 text-sm">Professional care tailored to your needs by our highly trained beauty experts.</p>
          </UCard>
        </div>
      </div>
    </section>

    <!-- Reviews -->
    <section id="reviews" class="py-20">
      <div class="max-w-7xl mx-auto px-6">
        <h2 class="text-3xl font-bold text-center mb-12">What Our Clients Say</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="review in business.reviews" :key="review.name" class="p-6 rounded-2xl border border-gray-100 bg-white shadow-sm">
            <div class="flex gap-1 text-pink-500 mb-4">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4" />
            </div>
            <p class="text-gray-700 text-sm mb-6">"{{ review.text }}"</p>
            <p class="font-semibold text-sm">— {{ review.name }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Location & Footer -->
    <footer class="bg-gray-900 text-gray-300 py-16">
      <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-3 gap-12">
        <div>
          <h4 class="text-white font-bold mb-4">{{ business.name }}</h4>
          <p class="text-sm">{{ business.address }}</p>
        </div>
        <div>
          <h4 class="text-white font-bold mb-4">Contact</h4>
          <a :href="`tel:${business.phone}`" class="block text-sm hover:text-white mb-2">{{ business.phone }}</a>
        </div>
        <div>
          <h4 class="text-white font-bold mb-4">Hours</h4>
          <p class="text-sm">Mon-Sun: 10:00 AM - 12:00 AM</p>
        </div>
      </div>
      <div class="max-w-7xl mx-auto px-6 mt-12 pt-8 border-t border-gray-800 text-center text-xs">
        &copy; {{ new Date().getFullYear() }} {{ business.name }}. All rights reserved.
      </div>
    </footer>
  </div>
</template>
</template>
