<script setup lang="ts">
const business = {
  name: "Muzammil Electric and Repairing Centre",
  category: "Electrician",
  phone: "+92 303 5951419",
  address: "Mini Market, 3 Khan St, Jammu & Kashmir Housing Society G 15/3 G-15, Islamabad, Pakistan",
  coords: { lat: 33.6367528, lng: 72.9231712 },
  rating: 5,
  reviewCount: 31,
  openHours: {
    "Monday": ["Open 24 hours"],
    "Tuesday": ["Open 24 hours"],
    "Wednesday": ["Open 24 hours"],
    "Thursday": ["Open 24 hours"],
    "Friday": ["Open 24 hours"],
    "Saturday": ["Open 24 hours"],
    "Sunday": ["Open 24 hours"]
  },
  images: [
    { title: "Exterior", image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9RoNmj8LVfPWbk7xQwYtmihyNTKmVrEsu_EzAIyD58ZadohW5WQlqrd4Ixe5vdQuU3Wxou7ShkkgwPoUqVP49lXyADjmepB8nt6t9xnzlvkIFkJ4aYV1BMJ21XqS-ZqfyiU47tMH3W9QHg=w397-h298-k-no" },
    { title: "Service", image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9S7BmQ8R0CZgVBt3PW7heGoL2XQjt6U9kaIxCjmRlU1KAfVhhg_D1nMmweS4lzC8r36XNQOn-47sDrLwLmiYMc-GHZWxQ-20UabHUOh3ciNHkwBCpH1doacMuhUbJmRw3LyJOiREDG7JGk=w224-h504-k-no" }
  ],
  reviews: [
    { Name: "Eraj Khan", Rating: 5, Description: "Very professional and honest electrician. He did the work very neatly, on time and at a reasonable price.", When: "4 weeks ago" },
    { Name: "M Usman Khan", Rating: 5, Description: "Professional AC and electric repair shop with fast service, reasonable prices, and experienced technicians.", When: "7 months ago" },
    { Name: "Zain Khan", Rating: 5, Description: "Excellent service! Installed my home EV charger perfectly, on time, and very professional.", When: "7 months ago" }
  ]
}

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]

const isOpen = ref(false)

useSeoMeta({
  title: `${business.name} - Professional Electrician in Islamabad`,
  description: `Looking for a reliable electrician in Islamabad? Muzammil Electric and Repairing Centre offers professional, fast, and honest electrical and AC repair services.`
})
</script>

<template>
  <UApp>
    <div class="min-h-screen bg-white text-gray-900">
      <!-- Header -->
      <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-gray-100">
        <nav class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
          <div class="font-bold text-xl tracking-tight text-blue-700">{{ business.name }}</div>
          
          <div class="hidden md:flex items-center gap-8">
            <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium text-gray-600 hover:text-blue-700 transition">
              {{ link.name }}
            </a>
            <UButton :to="`tel:${business.phone}`" color="blue" variant="solid">Call Now</UButton>
          </div>

          <button class="md:hidden" @click="isOpen = !isOpen">
            <UIcon name="i-lucide-menu" class="w-6 h-6" />
          </button>
        </nav>
        
        <div v-if="isOpen" class="md:hidden p-6 border-t bg-white grid gap-4">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="isOpen = false" class="block font-medium">{{ link.name }}</a>
        </div>
      </header>

      <!-- Hero -->
      <section class="max-w-7xl mx-auto px-6 py-16 md:py-24 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <span class="text-blue-700 font-semibold tracking-wide uppercase text-sm">Professional Electrician</span>
          <h1 class="text-5xl md:text-6xl font-extrabold mt-4 mb-6 leading-tight">{{ business.name }}</h1>
          <p class="text-xl text-gray-600 mb-8 leading-relaxed">Honest, fast, and professional electrical and AC repair services in Islamabad. Serving the community with expertise and reliability.</p>
          <div class="flex gap-4">
            <UButton :to="`tel:${business.phone}`" size="xl" color="blue">Call {{ business.phone }}</UButton>
            <UButton href="#contact" size="xl" variant="outline" color="gray">Get Directions</UButton>
          </div>
        </div>
        <div class="relative rounded-2xl overflow-hidden shadow-2xl">
          <img :src="business.images[0].image" :alt="business.name" class="w-full h-auto object-cover" />
        </div>
      </section>

      <!-- About -->
      <section id="about" class="bg-gray-50 py-20">
        <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-2 gap-12 items-center">
          <img :src="business.images[1].image" alt="Our Work" class="rounded-2xl shadow-lg w-full h-full object-cover" />
          <div>
            <h2 class="text-4xl font-bold mb-6">Expertise You Can Trust</h2>
            <p class="text-lg text-gray-600 mb-6 leading-relaxed">With years of experience, we provide a full range of electrical and AC maintenance services. Whether it's wiring, AC cooling issues, gas filling, or emergency repairs, our team is committed to providing efficient and affordable solutions.</p>
            <ul class="space-y-4">
              <li class="flex items-center gap-3"><UIcon name="i-lucide-check-circle" class="text-blue-700 w-6 h-6" /> 24/7 Professional Service</li>
              <li class="flex items-center gap-3"><UIcon name="i-lucide-check-circle" class="text-blue-700 w-6 h-6" /> Reliable AC & Electric Repairs</li>
              <li class="flex items-center gap-3"><UIcon name="i-lucide-check-circle" class="text-blue-700 w-6 h-6" /> Transparent Pricing</li>
            </ul>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 max-w-7xl mx-auto px-6">
        <h2 class="text-4xl font-bold mb-12 text-center">Customer Testimonials</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="review in business.reviews" :key="review.Name" class="bg-white border border-gray-100 p-8 rounded-2xl shadow-sm hover:shadow-md transition">
            <div class="flex gap-1 mb-4">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 text-yellow-400 fill-yellow-400" />
            </div>
            <p class="text-gray-600 italic mb-6">"{{ review.Description }}"</p>
            <div class="font-bold text-gray-900">{{ review.Name }}</div>
            <div class="text-sm text-gray-400">{{ review.When }}</div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="bg-blue-900 text-white py-20">
        <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-4xl font-bold mb-6">Get In Touch</h2>
            <p class="mb-8 text-blue-100">We are available 24 hours a day to assist you with your electrical and repair needs.</p>
            <div class="space-y-4">
              <div class="flex items-center gap-4">
                <UIcon name="i-lucide-phone" class="w-6 h-6" />
                <a :href="`tel:${business.phone}`" class="text-xl font-medium">{{ business.phone }}</a>
              </div>
              <div class="flex items-center gap-4">
                <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                <span>{{ business.address }}</span>
              </div>
            </div>
          </div>
          <div>
            <h3 class="text-2xl font-bold mb-6">Opening Hours</h3>
            <div class="grid grid-cols-2 gap-4">
              <div v-for="(hours, day) in business.openHours" :key="day" class="flex justify-between border-b border-blue-800 pb-2">
                <span class="font-medium text-blue-200">{{ day }}</span>
                <span>{{ hours[0] }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <footer class="py-12 text-center text-gray-500 border-t">
        <p>&copy; {{ new Date().getFullYear() }} {{ business.name }}. All rights reserved.</p>
      </footer>
    </div>
  </UApp>
</template>
