<script setup lang="ts">
/**
 * Islamabad Lights & Events - Landing Page
 * Archetype: Event Management / Professional Services
 * Accent: Amber/Golden (Event Lighting)
 */

definePageMeta({
  colorMode: 'light'
})

const business = {
  title: "Islamabad Lights & Events",
  category: "Event management company",
  categories: ["Event management company"],
  address: "Shop No 2, Islamabad Lights & Events, Mughal Plaza, Main Service Rd W, near Mirza Chock, G-11/1 G-12, Islamabad, 44000, Pakistan",
  complete_address: {
    borough: "G-11/1 G-12",
    street: "Shop No 2, Mughal Plaza, Main Service Rd W, near Mirza Chock",
    city: "Islamabad",
    postal_code: "44000",
    state: "",
    country: "PK"
  },
  phone: "+92 345 2343209",
  latitude: 33.6654469,
  longitude: 72.9895285,
  review_count: 22,
  review_rating: 4.9,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 2, "5": 20 },
  timezone: "Asia/Karachi",
  place_id: "ChIJ96q7e4OX3zgRzd7NG4vlmTU",
  link: "https://www.google.com/maps/place/Islamabad+Lights+%26+Events/data=!4m7!3m6!1s0x38df97837bbbaaf7:0x3599e58b1bcddecd!8m2!3d33.6654469!4d72.9895285!16s%2Fg%2F11sc45t5xz!19sChIJ96q7e4OX3zgRzd7NG4vlmTU",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLe5gXgCqh-wMsjEf9DGI3ETzoS_CDTV2Q4bPqNQ3wHZqrjfyB0v79g1j5dVpOxS0WK2sTilOXC7thLzNHbbPxQi6UnjUA7e8ugpdZKVszYDIGoyfSqUKzisfZkaeGdQi07mJbVl=w1200-k-no",
  open_hours: {
    "Monday": ["8 AM–10 PM"],
    "Tuesday": ["8 AM–10 PM"],
    "Wednesday": ["8 AM–10 PM"],
    "Thursday": ["8 AM–10 PM"],
    "Friday": ["8 AM–10 PM"],
    "Saturday": ["8 AM–10 PM"],
    "Sunday": ["8 AM–10 PM"]
  },
  about: [
    { id: "accessibility", name: "Accessibility", options: [{ name: "Wheelchair accessible parking lot", enabled: true }] }
  ],
  user_reviews: [
    {
      Name: "Honey Raj",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJ3CDXkd9UMJa0B2QUgOXvA5YNW32FpY_c6uQzCN7vdqOQXXg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Good experience overall. They listened to what we wanted and delivered exactly that. Simple, clean, and elegant lighting. Would recommend.",
      published_at: "2026-01-27T07:49:14.893111Z"
    },
    {
      Name: "Shehryar Abbas",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocI2fAx_SG1cH7uCMqDjnq0VC31HIBEF_bLGE92E00V3OYpQEQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Highly recommended. Very professional and very good at what they do! Great decor and perfect lighting. Everything executed to perfection and very nice bunch of people. Thank you!",
      published_at: "2023-12-28T12:42:24.889338Z"
    },
    {
      Name: "Sajjad Hassan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVYADbd8xEIkOMYsGkwgTFKGcIrI1a0zqhj7bD_CSLDv8_rjZLO=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "It was an amazing experience with them. Really recommended 👍🏻",
      Images: ["https://lh3.googleusercontent.com/grass-cs/AABkmLeAGdrls8WzhW0iLYnRoEKhZB7FAJrKwnAljGMr4yl-Nqt-0fp4FN3OI91-Z1vgdjiLj1NTwG-mKLmVirTYlU4wTpdTWtXbiRQ_zYQ3fx5Y-xFl42msuWRfzkDQOtGY4NEeNUt_=k-no"],
      published_at: "2024-01-06T19:23:51.625438Z"
    },
    {
      Name: "Muhammad Kundi Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocImcFF9aSDba2Q5JlazrvAU0Hfj-04pjlUhUSZ21xDNp17R6Q=s120-c-rp-mo-br100",
      Rating: 4,
      Description: "Their work is truly remarkable and they did an outstanding job at my event and the prices are pretty reasonable",
      published_at: "2025-01-22T11:23:47.68056Z"
    }
  ]
}

// Accent variables
const brandStyles = {
  '--brand': '#d97706',      // amber-600
  '--brand-dark': '#b45309', // amber-700
  '--brand-soft': '#fffbeb', // amber-50
  '--brand-ink': '#92400e'   // amber-800
}

// Logic: Hydration-safe day highlight
const currentDay = ref<string | null>(null)
onMounted(() => {
  try {
    currentDay.value = new Intl.DateTimeFormat('en-US', { 
      weekday: 'long', 
      timeZone: business.timezone 
    }).format(new Date())
  } catch {
    currentDay.value = null
  }
})

// Mobile Menu
const isMenuOpen = ref(false)
const toggleMenu = () => isMenuOpen.value = !isMenuOpen.value
const closeMenu = () => isMenuOpen.value = false

// Derived Data
const phoneDigits = computed(() => business.phone.replace(/[^\d+]/g, ''))
const googleMapsDirections = computed(() => 
  `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`
)

const fullAddress = computed(() => {
  const c = business.complete_address
  return [c.street, c.borough, c.city, c.postal_code, 'Pakistan']
    .filter(Boolean)
    .join(', ')
})

const galleryImages = computed(() => {
  const images = []
  if (business.thumbnail) images.push({ url: business.thumbnail, alt: "Event lighting setup" })
  business.user_reviews.forEach(rev => {
    if (rev.Images) rev.Images.forEach(img => images.push({ url: img, alt: `Event setup photo shared by ${rev.Name}` }))
  })
  return images
})

// SEO
const seoTitle = `${business.title} | ${business.category} in ${business.complete_address.city}`
const seoDescription = `Professional event management in Islamabad. Specialized in elegant lighting and decor. Highly rated by clients for professional execution and reasonable prices.`

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: seoTitle,
  ogTitle: seoTitle,
  description: seoDescription,
  ogDescription: seoDescription,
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
      addressCountry: 'PK'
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

// Helpers
const formatDate = (iso: string) => {
  const date = new Date(iso)
  return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(date)
}
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh font-sans text-gray-900 antialiased bg-white">
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:ring-2 focus:ring-(--brand) focus:rounded-sm">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <a href="#" class="text-xl font-serif font-bold text-gray-900 tracking-tight shrink-0">
          Islamabad Lights <span class="text-(--brand-ink)">&amp; Events</span>
        </a>

        <nav class="hidden md:flex items-center gap-8">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item" 
             :href="`#${item.toLowerCase()}`" 
             class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">
            {{ item }}
          </a>
          <a :href="`tel:${phoneDigits}`" class="inline-flex items-center justify-center px-5 py-2.5 rounded-full bg-(--brand) hover:bg-(--brand-dark) text-white text-sm font-semibold shadow-xs transition-all active:scale-95">
            Call Now
          </a>
        </nav>

        <button @click="toggleMenu" class="md:hidden p-2 -mr-2 text-gray-600 focus-visible:ring-2 focus-visible:ring-(--brand) rounded-md" :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <span class="sr-only">Toggle menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <transition enter-active-class="transition duration-150 ease-out" enter-from-class="opacity-0 -translate-y-2" enter-to-class="opacity-100 translate-y-0" leave-active-class="transition duration-100 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-2">
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute top-full left-0 w-full bg-white border-b border-gray-100 shadow-xl md:hidden">
          <div class="px-4 py-6 space-y-4">
            <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item"
               :href="`#${item.toLowerCase()}`"
               @click="closeMenu"
               class="block text-base font-medium text-gray-900 px-2 py-1">
              {{ item }}
            </a>
            <div class="pt-4 flex flex-col gap-3">
              <a :href="`tel:${phoneDigits}`" class="flex items-center justify-center w-full px-6 py-3 rounded-xl bg-(--brand) text-white font-semibold shadow-sm">
                Call Now
              </a>
              <a :href="googleMapsDirections" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center w-full px-6 py-3 rounded-xl bg-gray-100 text-gray-900 font-semibold">
                Get Directions
              </a>
            </div>
          </div>
        </div>
      </transition>
    </header>

    <main id="main">
      <!-- Hero -->
      <section id="home" class="relative overflow-hidden pt-12 md:pt-20 pb-16 md:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid lg:grid-cols-2 gap-12 lg:gap-16 items-center">
            <div class="relative z-10 text-center lg:text-left">
              <UBadge variant="subtle" class="mb-6 bg-(--brand-soft) text-(--brand-ink) border-(--brand-ink)/10 px-3 py-1 font-semibold tracking-wide uppercase text-[10px]">
                {{ business.category }}
              </UBadge>
              <h1 class="text-4xl md:text-6xl font-serif font-black text-gray-900 mb-6 leading-tight">
                {{ business.title }}
              </h1>
              <p class="text-lg md:text-xl text-gray-600 mb-10 text-pretty leading-relaxed">
                Transforming your special moments with elegant lighting and professional event decor in {{ business.complete_address.city }}. Clients appreciate our professional execution and reasonable prices.
              </p>
              
              <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
                <a :href="`tel:${phoneDigits}`" class="inline-flex items-center justify-center px-8 py-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-bold shadow-lg shadow-amber-600/20 transition-all active:scale-95 group">
                  Call for Inquiry
                  <UIcon name="i-lucide-arrow-right" class="ml-2 size-5 transition-transform group-hover:translate-x-1" />
                </a>
                <a :href="googleMapsDirections" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-8 py-4 rounded-xl bg-white border-2 border-gray-200 hover:border-gray-300 text-gray-900 font-bold transition-all active:scale-95">
                  Visit Our Shop
                </a>
              </div>

              <div class="mt-10 flex items-center justify-center lg:justify-start gap-4">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5" :class="i <= 5 ? 'fill-current' : ''" />
                </div>
                <span class="text-sm font-semibold text-gray-900">{{ business.review_rating }} on Google</span>
                <span class="text-gray-300">|</span>
                <span class="text-sm text-gray-500">{{ business.review_count }} Reviews</span>
              </div>
            </div>

            <div class="relative">
              <div class="absolute -top-12 -left-12 size-64 bg-(--brand-soft) rounded-full blur-3xl opacity-60"></div>
              <div class="relative aspect-[4/3] rounded-3xl overflow-hidden shadow-2xl bg-gray-100 ring-1 ring-black/5">
                <img :src="business.thumbnail" :alt="business.title" class="w-full h-full object-cover" loading="eager" fetchpriority="high" @error="(e) => (e.target as HTMLElement).parentElement?.classList.add('hidden')" />
                <div class="absolute inset-0 bg-linear-to-t from-black/20 to-transparent"></div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-gray-50 border-y border-gray-100">
        <div class="max-w-7xl mx-auto px-4 py-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center md:text-left">
              <div class="text-xs font-bold text-gray-400 uppercase tracking-widest mb-1">Service area</div>
              <div class="text-lg font-semibold text-gray-900">{{ business.complete_address.city }}</div>
            </div>
            <div class="text-center md:text-left">
              <div class="text-xs font-bold text-gray-400 uppercase tracking-widest mb-1">Expertise</div>
              <div class="text-lg font-semibold text-gray-900">Lighting &amp; Decor</div>
            </div>
            <div class="text-center md:text-left">
              <div class="text-xs font-bold text-gray-400 uppercase tracking-widest mb-1">Client Rating</div>
              <div class="text-lg font-semibold text-gray-900">{{ business.review_rating }}/5.0 Stars</div>
            </div>
            <div class="text-center md:text-left">
              <div class="text-xs font-bold text-gray-400 uppercase tracking-widest mb-1">Accessibility</div>
              <div class="text-lg font-semibold text-gray-900">Wheelchair Accessible</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About & Services -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid md:grid-cols-2 gap-16 items-start">
            <div class="space-y-8">
              <h2 class="text-3xl font-serif font-bold text-gray-900 tracking-tight">Elegance and Perfection for Your Events</h2>
              <p class="text-lg text-gray-600 leading-relaxed">
                Islamabad Lights &amp; Events is a premier event management company dedicated to bringing your vision to life. Based at Mughal Plaza, we specialize in high-quality lighting and decor that transforms any space into an elegant venue.
              </p>
              <p class="text-lg text-gray-600 leading-relaxed">
                Reviewers mention our team's professional approach and ability to listen to specific client needs, delivering "exactly what was wanted" with "executed to perfection" results. Whether it's a simple, clean lighting setup or grand event decor, we offer outstanding work at reasonable prices.
              </p>
              
              <ul class="space-y-4 pt-4 border-t border-gray-100">
                <li class="flex gap-3 text-gray-700">
                  <UIcon name="i-lucide-check-circle" class="size-6 text-amber-500 shrink-0" />
                  <span><strong>Professional Decor:</strong> Remarkable execution according to client requests.</span>
                </li>
                <li class="flex gap-3 text-gray-700">
                  <UIcon name="i-lucide-check-circle" class="size-6 text-amber-500 shrink-0" />
                  <span><strong>Elegant Lighting:</strong> Creating the perfect ambiance for every occasion.</span>
                </li>
                <li class="flex gap-3 text-gray-700">
                  <UIcon name="i-lucide-check-circle" class="size-6 text-amber-500 shrink-0" />
                  <span><strong>Accessible Location:</strong> Conveniently located in G-11/G-12 with accessible parking.</span>
                </li>
              </ul>
            </div>

            <div id="services" class="bg-(--brand-soft) rounded-3xl p-8 md:p-12 scroll-mt-24">
              <h3 class="text-2xl font-serif font-bold text-(--brand-ink) mb-8">Our Services</h3>
              <div class="grid gap-6">
                <div v-for="service in ['Event Management', 'Decorative Lighting', 'Event Decor', 'Professional Planning']" :key="service" class="bg-white p-6 rounded-2xl shadow-xs border border-amber-200/50 flex items-center justify-between group">
                  <span class="font-bold text-gray-900 text-lg">{{ service }}</span>
                  <UIcon name="i-lucide-arrow-right" class="size-5 text-amber-400 group-hover:translate-x-1 transition-transform" />
                </div>
              </div>
              <div class="mt-12 text-center">
                <p class="text-sm font-medium text-(--brand-ink) mb-4">Planning an event?</p>
                <a :href="`tel:${phoneDigits}`" class="inline-block px-8 py-3 bg-(--brand) text-white rounded-xl font-bold hover:bg-(--brand-dark) transition-colors">
                  Get a Free Quote
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="py-24 bg-gray-50 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="mb-12 text-center">
            <h2 class="text-3xl font-serif font-bold text-gray-900">Portfolio Highlights</h2>
            <p class="text-gray-500 mt-2">Real moments from our recent event setups</p>
          </div>
          
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in galleryImages.slice(0, 6)" :key="idx" class="group relative aspect-square rounded-2xl overflow-hidden bg-white ring-1 ring-black/5 shadow-sm">
              <img :src="img.url" :alt="img.alt" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110" loading="lazy" decoding="async" />
              <div class="absolute inset-0 bg-linear-to-t from-black/40 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
                <span class="text-white text-xs font-medium">{{ img.alt }}</span>
              </div>
            </div>
          </div>
          <div class="mt-8 text-center">
            <p class="text-xs text-gray-400 italic">Photos shared by clients and guests on Google</p>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid lg:grid-cols-12 gap-16 items-start">
            <!-- Review Summary -->
            <div class="lg:col-span-4 sticky top-24">
              <h2 class="text-3xl font-serif font-bold text-gray-900 mb-8 tracking-tight">Client Feedback</h2>
              <div class="bg-gray-50 rounded-3xl p-8 border border-gray-100">
                <div class="text-6xl font-serif font-bold text-gray-900 mb-2">{{ business.review_rating }}</div>
                <div class="flex items-center text-amber-500 mb-4">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6" :class="i <= Math.floor(business.review_rating) ? 'fill-current' : ''" />
                </div>
                <p class="text-sm font-medium text-gray-500 uppercase tracking-widest mb-8">Based on {{ business.review_count }} reviews</p>
                
                <div class="space-y-3">
                  <div v-for="rating in ['5', '4', '3', '2', '1']" :key="rating" class="flex items-center gap-3">
                    <span class="text-sm font-bold text-gray-600 w-3">{{ rating }}</span>
                    <div class="flex-1 h-2 bg-gray-200 rounded-full overflow-hidden">
                      <div class="h-full bg-amber-500 rounded-full" :style="{ width: `${(business.reviews_per_rating[rating as keyof typeof business.reviews_per_rating] / business.review_count) * 100}%` }"></div>
                    </div>
                  </div>
                </div>
                
                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="mt-10 flex items-center justify-center gap-2 text-sm font-bold text-(--brand-ink) hover:underline">
                  Read all reviews on Google
                  <UIcon name="i-lucide-globe" class="size-4" />
                </a>
              </div>
            </div>

            <!-- Review Cards -->
            <div class="lg:col-span-8">
              <div class="grid gap-8">
                <div v-for="rev in business.user_reviews" :key="rev.Name" class="p-8 rounded-3xl border border-gray-100 bg-white shadow-xs">
                  <div class="flex items-start justify-between mb-6">
                    <div class="flex items-center gap-4">
                      <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="lg" class="bg-gray-100 ring-1 ring-gray-200" />
                      <div>
                        <div class="font-bold text-gray-900">{{ rev.Name }}</div>
                        <div class="text-xs text-gray-400 font-medium">{{ formatDate(rev.published_at) }}</div>
                      </div>
                    </div>
                    <div class="flex items-center text-amber-500">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" :class="i <= rev.Rating ? 'fill-current' : ''" />
                    </div>
                  </div>
                  <p class="text-gray-600 leading-relaxed whitespace-pre-line text-pretty italic">
                    "{{ rev.Description }}"
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location -->
      <section id="contact" class="py-24 bg-gray-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Location Map -->
            <div class="space-y-8">
              <div class="flex items-center gap-4 mb-4">
                <div class="size-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink)">
                  <UIcon name="i-lucide-map-pin" class="size-6" />
                </div>
                <div>
                  <h2 class="text-2xl font-serif font-bold text-gray-900 tracking-tight">Visit Our Showroom</h2>
                  <p class="text-gray-500 text-sm">G-11/G-12, Islamabad</p>
                </div>
              </div>
              
              <div class="aspect-video rounded-3xl overflow-hidden ring-1 ring-black/5 shadow-lg bg-gray-200">
                <iframe 
                  :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
                  class="w-full h-full border-none grayscale" 
                  loading="lazy"
                  title="Map showing Islamabad Lights & Events"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
              
              <div class="bg-white p-8 rounded-3xl border border-gray-100 shadow-xs">
                <p class="text-gray-900 font-semibold mb-4">{{ fullAddress }}</p>
                <div class="flex flex-wrap gap-4">
                  <a :href="googleMapsDirections" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-gray-900 text-white font-bold text-sm shadow-sm hover:bg-gray-800 transition-colors">
                    <UIcon name="i-lucide-map-pin" class="size-4" />
                    Get Directions
                  </a>
                  <a :href="`tel:${phoneDigits}`" class="inline-flex items-center gap-2 px-6 py-3 rounded-xl border border-gray-200 text-gray-900 font-bold text-sm hover:bg-gray-100 transition-colors">
                    <UIcon name="i-lucide-phone" class="size-4" />
                    Call Shop
                  </a>
                </div>
              </div>
            </div>

            <!-- Opening Hours -->
            <div>
              <div class="flex items-center gap-4 mb-8">
                <div class="size-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink)">
                  <UIcon name="i-lucide-clock" class="size-6" />
                </div>
                <h2 class="text-2xl font-serif font-bold text-gray-900 tracking-tight">Showroom Hours</h2>
              </div>
              
              <div class="bg-white rounded-3xl border border-gray-100 shadow-sm overflow-hidden">
                <table class="w-full text-left">
                  <thead>
                    <tr class="bg-gray-50 border-b border-gray-100">
                      <th class="px-8 py-4 text-xs font-bold text-gray-400 uppercase tracking-widest">Day</th>
                      <th class="px-8 py-4 text-xs font-bold text-gray-400 uppercase tracking-widest text-right">Timing</th>
                    </tr>
                  </thead>
                  <tbody class="divide-y divide-gray-50">
                    <tr v-for="(hours, day) in business.open_hours" :key="day" 
                        :class="{ 'bg-(--brand-soft)/50 font-bold': currentDay === day }">
                      <td class="px-8 py-5 text-gray-900 flex items-center gap-2">
                        {{ day }}
                        <span v-if="currentDay === day" class="size-2 bg-green-500 rounded-full"></span>
                      </td>
                      <td class="px-8 py-5 text-gray-600 text-right">{{ hours[0] }}</td>
                    </tr>
                  </tbody>
                </table>
              </div>
              
              <div class="mt-8 p-6 bg-amber-50 rounded-2xl border border-amber-100 text-sm text-(--brand-ink)">
                <p><strong>Note:</strong> We recommend calling ahead to schedule a free consultation with our event planners.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Final CTA -->
      <section class="py-24 bg-(--brand) relative overflow-hidden">
        <div class="absolute inset-0 bg-[radial-gradient(circle_at_top_right,rgba(255,255,255,0.1),transparent)]"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 relative z-10 text-center">
          <h2 class="text-4xl md:text-5xl font-serif font-black text-white mb-8">Ready to brighten your next event?</h2>
          <p class="text-xl text-white/90 mb-12 max-w-2xl mx-auto">
            Professional planning, perfect decor, and elegant lighting tailored to your vision.
          </p>
          <div class="flex flex-col sm:flex-row gap-6 justify-center items-center">
            <a :href="`tel:${phoneDigits}`" class="px-10 py-5 bg-white text-(--brand-ink) font-black text-xl rounded-2xl shadow-2xl transition-transform active:scale-95">
              Call {{ business.phone }}
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-16">
          <div class="col-span-1 md:col-span-2">
            <div class="text-2xl font-serif font-bold mb-6">
              Islamabad Lights <span class="text-amber-500">&amp; Events</span>
            </div>
            <p class="text-gray-400 max-w-sm mb-8 leading-relaxed">
              Elegant lighting and professional decor for weddings, corporate events, and special occasions in Islamabad. Remarkable execution at reasonable prices.
            </p>
            <div class="flex gap-4">
              <a v-for="social in ['facebook', 'instagram', 'twitter']" :key="social" href="#" class="size-10 rounded-full bg-white/5 flex items-center justify-center hover:bg-white/10 transition-colors">
                <UIcon :name="`i-lucide-${social}`" class="size-5 text-gray-400" />
              </a>
            </div>
          </div>

          <div>
            <div class="text-xs font-bold text-amber-500 uppercase tracking-widest mb-6">Explore</div>
            <ul class="space-y-4">
              <li v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item">
                <a :href="`#${item.toLowerCase()}`" class="text-gray-400 hover:text-white transition-colors">{{ item }}</a>
              </li>
            </ul>
          </div>

          <div>
            <div class="text-xs font-bold text-amber-500 uppercase tracking-widest mb-6">Location</div>
            <address class="not-italic text-gray-400 space-y-4">
              <p>{{ business.complete_address.street }}</p>
              <p>{{ business.complete_address.city }}, Pakistan</p>
              <p class="pt-4">
                <a :href="`tel:${phoneDigits}`" class="text-white font-bold hover:text-amber-500">{{ business.phone }}</a>
              </p>
            </address>
          </div>
        </div>

        <div class="pt-8 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-6 text-xs text-gray-500">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <div class="flex gap-8">
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:text-white">View on Google Maps</a>
            <span class="text-gray-800">|</span>
            <span>Handcrafted Event Excellence</span>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
/* Custom Serif: EB Garamond for elegance, Inter for clean UI */
@import url('https://fonts.googleapis.com/css2?family=EB+Garamond:ital,wght@0,400;0,800;1,400&family=Inter:wght@400;500;600;700;800&display=swap');

.font-serif {
  font-family: 'EB Garamond', serif;
}

.font-sans {
  font-family: 'Inter', sans-serif;
}

::selection {
  background-color: var(--brand);
  color: white;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto !important;
  }
}
</style>
