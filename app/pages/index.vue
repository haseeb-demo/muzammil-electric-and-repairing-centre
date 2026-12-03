<script setup lang="ts">
import { ref } from 'vue'

const businessInfo = {
  name: 'Muzammil Electric and Repairing Centre',
  phone: '+92 303 5951419',
  phoneRaw: '+923035951419',
  category: 'Professional Electrician & AC Repairing',
  address: 'Mini Market, 3 Khan St, Jammu & Kashmir Housing Society G-15/3, Islamabad',
  rating: 5.0,
  reviewCount: 31,
  plusCode: 'JWPF+P7 Islamabad, Pakistan',
  mapsUrl: 'https://www.google.com/maps/place/Muzammil+Electric+and+Repairing+Centre/data=!4m7!3m6!1s0x38df97a02449a4dd:0xb5208e954a465646!8m2!3d33.6367528!4d72.9231712!16s%2Fg%2F11yxbl2jm0',
  hours: 'Open 24 Hours / 7 Days a Week'
}

const services = [
  {
    id: 'emergency',
    title: '24/7 Emergency Repairs',
    icon: '⚡',
    description: 'Available late night and weekends. Rapid dispatch for short circuits, power failures, burnt breakers, and emergency electrical hazards across Islamabad.',
    tag: '24/7 Immediate Response'
  },
  {
    id: 'ac-repair',
    title: 'AC Service & Gas Filling',
    icon: '❄️',
    description: 'Complete AC cooling repair, refrigerant gas refill, compressor troubleshooting, indoor/outdoor maintenance, and seasonal servicing.',
    tag: 'Cooling Specialists'
  },
  {
    id: 'ev-charger',
    title: 'Home EV Charger Installation',
    icon: '🔌',
    description: 'Certified, safe installation for electric vehicle home charging stations with heavy-duty line setup and load-tested safety breakers.',
    tag: 'Verified Setup'
  },
  {
    id: 'wiring',
    title: 'Wiring & DB Box Solutions',
    icon: '🛠️',
    description: 'Complete house and commercial wiring, distribution box overhaul, surge protection, safety grounding, and short-circuit diagnostics.',
    tag: 'Neat & Reliable'
  },
  {
    id: 'appliance',
    title: 'Electric Appliance Repairing',
    icon: '⚙️',
    description: 'Expert repair of home appliances, water pump motors, ceiling fans, switches, socket replacements, and custom electrical fixtures.',
    tag: 'Guaranteed Repair'
  }
]

const reviews = [
  {
    name: 'Haroon Afridi',
    time: '5 months ago',
    rating: 5,
    text: 'Called him at the dead of night, he responded and came, resolved the issue in a short time.',
    highlight: true
  },
  {
    name: 'Eraj Khan',
    time: '4 weeks ago',
    rating: 5,
    text: 'Very professional and honest electrician. He did the work very neatly, on time and at a reasonable price. I am fully satisfied with his work. Highly recommended😊'
  },
  {
    name: 'Zain Khan',
    time: '7 months ago',
    rating: 5,
    text: 'Excellent service! Installed my home EV charger perfectly, on time, and very professional. Highly recommended!'
  },
  {
    name: 'M Usman Khan',
    time: '7 months ago',
    rating: 5,
    text: 'Professional AC and electric repair shop with fast service, reasonable prices, and experienced technicians. Reliable for AC cooling issues, gas filling, wiring, and general electrical repairs.'
  },
  {
    name: 'Abdul Rehman',
    time: '9 months ago',
    rating: 5,
    text: 'He is very good person. Good working skills and honest man. All electrical solutions done right.'
  }
]

const mobileMenuOpen = ref(false)
</script>

<template>
  <div class="min-h-screen bg-slate-950 text-slate-100 font-sans selection:bg-amber-500 selection:text-slate-950">
    <!-- Top Emergency Bar -->
    <div class="bg-amber-500 text-slate-950 px-4 py-2 text-xs md:text-sm font-semibold tracking-wide flex justify-between items-center">
      <div class="container mx-auto flex justify-between items-center">
        <div class="flex items-center space-x-2">
          <span class="inline-block w-2 h-2 rounded-full bg-slate-950 animate-ping"></span>
          <span>EMERGENCY ELECTRICIAN IN ISLAMABAD — OPEN 24/7 FOR NIGHT CALLS</span>
        </div>
        <a 
          :href="`tel:${businessInfo.phoneRaw}`"
          class="hidden sm:inline-flex items-center space-x-1 font-bold underline hover:opacity-80 transition"
        >
          <span>Direct Call: {{ businessInfo.phone }}</span>
        </a>
      </div>
    </div>

    <!-- Main Navigation Header -->
    <header class="sticky top-0 z-40 bg-slate-900/90 backdrop-blur-md border-b border-slate-800">
      <div class="container mx-auto px-4 py-4 flex items-center justify-between">
        <div class="flex items-center space-x-3">
          <div class="w-10 h-10 rounded-lg bg-amber-500 flex items-center justify-center text-slate-950 font-black text-xl shadow-lg shadow-amber-500/20">
            ⚡
          </div>
          <div>
            <h1 class="text-base sm:text-lg font-bold leading-tight text-white tracking-tight">
              Muzammil Electric
            </h1>
            <p class="text-xs text-slate-400 font-medium">G-15, Islamabad • 24/7 Repair Centre</p>
          </div>
        </div>

        <!-- Desktop Links & Call CTA -->
        <nav class="hidden md:flex items-center space-x-6 text-sm font-medium">
          <a href="#services" class="text-slate-300 hover:text-amber-400 transition">Services</a>
          <a href="#why-us" class="text-slate-300 hover:text-amber-400 transition">Why Us</a>
          <a href="#reviews" class="text-slate-300 hover:text-amber-400 transition">Reviews</a>
          <a href="#contact" class="text-slate-300 hover:text-amber-400 transition">Location</a>
          <a 
            :href="`tel:${businessInfo.phoneRaw}`" 
            class="bg-amber-500 hover:bg-amber-400 text-slate-950 font-bold px-4 py-2.5 rounded-lg transition shadow-lg shadow-amber-500/20 flex items-center space-x-2"
          >
            <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24">
              <path d="M6.62 10.79a15.053 15.053 0 006.59 6.59l2.2-2.2a1 1 0 011.11-.27c1.21.49 2.53.76 3.88.76a1 1 0 011 1v3.5a1 1 0 01-1 1A17.93 17.93 0 013 4a1 1 0 011-1h3.5a1 1 0 011 1c0 1.35.27 2.67.76 3.88a1 1 0 01-.27 1.11l-2.2 2.2z"/>
            </svg>
            <span>Call Now</span>
          </a>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 text-slate-300 hover:text-white focus:outline-none"
          aria-label="Toggle Menu"
        >
          <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path v-if="!mobileMenuOpen" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
            <path v-else stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
          </svg>
        </button>
      </div>

      <!-- Mobile Dropdown -->
      <div v-if="mobileMenuOpen" class="md:hidden bg-slate-900 border-b border-slate-800 px-4 py-4 space-y-3">
        <a @click="mobileMenuOpen = false" href="#services" class="block text-slate-300 hover:text-amber-400 py-1">Services</a>
        <a @click="mobileMenuOpen = false" href="#why-us" class="block text-slate-300 hover:text-amber-400 py-1">Why Choose Us</a>
        <a @click="mobileMenuOpen = false" href="#reviews" class="block text-slate-300 hover:text-amber-400 py-1">Customer Reviews</a>
        <a @click="mobileMenuOpen = false" href="#contact" class="block text-slate-300 hover:text-amber-400 py-1">Location & Hours</a>
        <a 
          :href="`tel:${businessInfo.phoneRaw}`" 
          class="w-full bg-amber-500 text-slate-950 font-bold py-3 rounded-lg text-center block shadow-md"
        >
          Call {{ businessInfo.phone }}
        </a>
      </div>
    </header>

    <!-- Hero Section -->
    <section class="relative py-16 md:py-24 bg-gradient-to-b from-slate-900 via-slate-950 to-slate-950 overflow-hidden">
      <!-- Glow Background Elements -->
      <div class="absolute top-1/4 left-1/2 -translate-x-1/2 -translate-y-1/2 w-96 h-96 bg-amber-500/10 rounded-full blur-3xl pointer-events-none"></div>

      <div class="container mx-auto px-4 relative z-10">
        <div class="max-w-3xl mx-auto text-center space-y-6">
          
          <!-- Rating Badge -->
          <div class="inline-flex items-center space-x-2 bg-slate-900/90 border border-slate-800 px-3.5 py-1.5 rounded-full text-xs md:text-sm text-slate-300 shadow-sm">
            <span class="text-amber-400 flex text-base">★★★★★</span>
            <span class="font-bold text-white">5.0 Rating</span>
            <span class="text-slate-500">•</span>
            <span>31 Verified Google Reviews</span>
          </div>

          <!-- Main Title -->
          <h1 class="text-3xl sm:text-5xl md:text-6xl font-black tracking-tight text-white leading-tight">
            24/7 Fast & Honest <br/>
            <span class="text-transparent bg-clip-text bg-gradient-to-r from-amber-400 via-amber-300 to-yellow-500">
              Electrical Repairs
            </span>
            in Islamabad
          </h1>

          <p class="text-base sm:text-lg md:text-xl text-slate-400 leading-relaxed max-w-2xl mx-auto font-normal">
            Specializing in immediate emergency power fixes, AC cooling repairs, house wiring, and EV charger installations. Serving G-15, Mini Market, and surrounding areas anytime day or night.
          </p>

          <!-- Action Buttons -->
          <div class="pt-4 flex flex-col sm:flex-row items-center justify-center gap-4">
            <a 
              :href="`tel:${businessInfo.phoneRaw}`"
              class="w-full sm:w-auto px-8 py-4 bg-amber-500 hover:bg-amber-400 text-slate-950 text-base font-extrabold rounded-xl shadow-xl shadow-amber-500/25 transition transform hover:-translate-y-0.5 flex items-center justify-center space-x-3"
            >
              <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24">
                <path d="M6.62 10.79a15.053 15.053 0 006.59 6.59l2.2-2.2a1 1 0 011.11-.27c1.21.49 2.53.76 3.88.76a1 1 0 011 1v3.5a1 1 0 01-1 1A17.93 17.93 0 013 4a1 1 0 011-1h3.5a1 1 0 011 1c0 1.35.27 2.67.76 3.88a1 1 0 01-.27 1.11l-2.2 2.2z"/>
              </svg>
              <span>Call Electrician Now</span>
            </a>

            <a 
              :href="`https://wa.me/${businessInfo.phoneRaw.replace('+', '')}?text=Hi%20Muzammil%20Electric,%20I%20need%20electrical%20assistance.`"
              target="_blank"
              class="w-full sm:w-auto px-8 py-4 bg-slate-900 hover:bg-slate-800 text-slate-200 border border-slate-700 text-base font-bold rounded-xl transition flex items-center justify-center space-x-2"
            >
              <span>💬 WhatsApp Message</span>
            </a>
          </div>

          <!-- Feature Highlights Bar -->
          <div class="pt-8 grid grid-cols-2 md:grid-cols-4 gap-3 text-left">
            <div class="bg-slate-900/60 border border-slate-800/80 p-3.5 rounded-xl">
              <div class="text-amber-400 font-bold text-sm">🌙 Late Night Response</div>
              <div class="text-xs text-slate-400 mt-1">Ready for midnight callouts</div>
            </div>
            <div class="bg-slate-900/60 border border-slate-800/80 p-3.5 rounded-xl">
              <div class="text-amber-400 font-bold text-sm">💰 Honest Pricing</div>
              <div class="text-xs text-slate-400 mt-1">Reasonable & transparent rates</div>
            </div>
            <div class="bg-slate-900/60 border border-slate-800/80 p-3.5 rounded-xl">
              <div class="text-amber-400 font-bold text-sm">⚡ Fast Arrival</div>
              <div class="text-xs text-slate-400 mt-1">Quick technician dispatch</div>
            </div>
            <div class="bg-slate-900/60 border border-slate-800/80 p-3.5 rounded-xl">
              <div class="text-amber-400 font-bold text-sm">✅ 100% 5-Star Reviews</div>
              <div class="text-xs text-slate-400 mt-1">Fully satisfied clients</div>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- Emergency Midnight Proof Callout -->
    <section class="py-10 bg-gradient-to-r from-amber-500/10 via-amber-500/5 to-transparent border-y border-amber-500/20">
      <div class="container mx-auto px-4">
        <div class="max-w-4xl mx-auto flex flex-col md:flex-row items-center justify-between gap-6">
          <div class="space-y-2 text-center md:text-left">
            <div class="inline-block bg-amber-500/20 text-amber-300 font-bold text-xs uppercase px-2.5 py-1 rounded">
              Verified Midnight Emergency Service
            </div>
            <h3 class="text-xl md:text-2xl font-bold text-white">"Called him at the dead of night, he responded and came..."</h3>
            <p class="text-sm text-slate-400">— Haroon Afridi (Verified Customer Review)</p>
          </div>
          <a 
            :href="`tel:${businessInfo.phoneRaw}`" 
            class="whitespace-nowrap px-6 py-3 bg-amber-500 hover:bg-amber-400 text-slate-950 font-bold text-sm rounded-lg shadow"
          >
            Get Immediate Help
          </a>
        </div>
      </div>
    </section>

    <!-- Services Section -->
    <section id="services" class="py-20 bg-slate-950">
      <div class="container mx-auto px-4">
        <div class="text-center max-w-2xl mx-auto mb-14 space-y-3">
          <h2 class="text-xs font-bold uppercase tracking-wider text-amber-400">Our Services</h2>
          <p class="text-3xl md:text-4xl font-extrabold text-white">Complete Electrical & Cooling Solutions</p>
          <p class="text-slate-400 text-sm md:text-base">From quick home fixes to complex high-voltage installations, all work is done with maximum safety and cleanliness.</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
          <div 
            v-for="service in services" 
            :key="service.id"
            class="bg-slate-900 border border-slate-800 rounded-2xl p-6 hover:border-amber-500/50 transition duration-300 group flex flex-col justify-between"
          >
            <div class="space-y-4">
              <div class="flex items-center justify-between">
                <span class="text-3xl p-3 bg-slate-950 rounded-xl border border-slate-800 group-hover:scale-110 transition">
                  {{ service.icon }}
                </span>
                <span class="text-xs font-semibold px-2.5 py-1 bg-amber-500/10 text-amber-400 border border-amber-500/20 rounded-full">
                  {{ service.tag }}
                </span>
              </div>
              <h3 class="text-xl font-bold text-white group-hover:text-amber-400 transition">
                {{ service.title }}
              </h3>
              <p class="text-sm text-slate-400 leading-relaxed">
                {{ service.description }}
              </p>
            </div>

            <div class="pt-6 mt-6 border-t border-slate-800/80">
              <a 
                :href="`tel:${businessInfo.phoneRaw}`"
                class="text-xs font-bold text-amber-400 hover:text-amber-300 flex items-center space-x-1"
              >
                <span>Request Service</span>
                <span>→</span>
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Why Choose Us / Trust Factors -->
    <section id="why-us" class="py-20 bg-slate-900/50 border-y border-slate-800">
      <div class="container mx-auto px-4">
        <div class="max-w-4xl mx-auto grid grid-cols-1 md:grid-cols-2 gap-12 items-center">
          
          <div class="space-y-6">
            <div class="inline-block text-xs font-bold uppercase tracking-wider text-amber-400">
              Why Customers Prefer Us
            </div>
            <h2 class="text-3xl md:text-4xl font-extrabold text-white leading-tight">
              Experienced, Punctual & Fully Honest Technicians
            </h2>
            <p class="text-slate-400 text-sm leading-relaxed">
              We take pride in building long-term trust across Islamabad. Whether it's an urgent nighttime short-circuit or a planned AC service, we guarantee neat work, proper safety standards, and honest pricing with zero hidden costs.
            </p>

            <ul class="space-y-3 pt-2 text-sm text-slate-300">
              <li class="flex items-start space-x-3">
                <span class="text-amber-400 font-bold">✓</span>
                <span><strong>24/7 Availability:</strong> Always reachable even late at night or on holidays.</span>
              </li>
              <li class="flex items-start space-x-3">
                <span class="text-amber-400 font-bold">✓</span>
                <span><strong>Reasonable Rates:</strong> Fair, transparent pricing with no overpriced quotes.</span>
              </li>
              <li class="flex items-start space-x-3">
                <span class="text-amber-400 font-bold">✓</span>
                <span><strong>Clean & Neat Work:</strong> Every wire safely organized and tested before we finish.</span>
              </li>
              <li class="flex items-start space-x-3">
                <span class="text-amber-400 font-bold">✓</span>
                <span><strong>Experienced Specialists:</strong> Skilled in modern inverter ACs, EV chargers, and main lines.</span>
              </li>
            </ul>
          </div>

          <!-- Highlight Card -->
          <div class="bg-gradient-to-b from-slate-900 to-slate-950 p-8 rounded-3xl border border-slate-800 shadow-2xl relative">
            <div class="absolute -top-4 -right-4 bg-amber-500 text-slate-950 text-xs font-black px-3 py-1.5 rounded-full shadow-lg">
              5.0 ⭐ RATED
            </div>
            <div class="space-y-6">
              <div class="text-4xl font-black text-white">31 / 31</div>
              <div class="text-slate-400 text-sm">Perfect 5-Star Reviews on Google Maps</div>
              
              <div class="space-y-3 pt-4 border-t border-slate-800">
                <div class="text-xs text-slate-400 font-semibold uppercase tracking-wider">Primary Service Location</div>
                <div class="text-white font-medium text-sm flex items-center space-x-2">
                  <span>📍 Mini Market, G-15/3, Islamabad</span>
                </div>
                <div class="text-xs text-amber-400 font-medium">Serving G-15, G-14, F-15, Jammu & Kashmir Housing Society, and nearby Islamabad sectors.</div>
              </div>

              <a 
                :href="businessInfo.mapsUrl" 
                target="_blank"
                class="w-full inline-block text-center py-3 bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs font-bold rounded-xl transition"
              >
                View Google Maps Listing
              </a>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- Customer Reviews Section -->
    <section id="reviews" class="py-20 bg-slate-950">
      <div class="container mx-auto px-4">
        <div class="text-center max-w-2xl mx-auto mb-14 space-y-3">
          <h2 class="text-xs font-bold uppercase tracking-wider text-amber-400">Customer Feedback</h2>
          <p class="text-3xl md:text-4xl font-extrabold text-white">What Local Clients Say</p>
          <p class="text-slate-400 text-sm">Read authentic reviews from homeowners and residents in Islamabad.</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
          <div 
            v-for="(rev, idx) in reviews" 
            :key="idx"
            class="bg-slate-900 border border-slate-800 p-6 rounded-2xl flex flex-col justify-between space-y-4"
          >
            <div class="space-y-3">
              <div class="flex items-center justify-between">
                <div class="text-amber-400 text-sm">★★★★★</div>
                <span class="text-xs text-slate-500">{{ rev.time }}</span>
              </div>
              <p class="text-slate-300 text-sm leading-relaxed italic">
                "{{ rev.text }}"
              </p>
            </div>

            <div class="pt-4 border-t border-slate-800/80 flex items-center space-x-3">
              <div class="w-8 h-8 rounded-full bg-amber-500/20 text-amber-400 font-bold text-xs flex items-center justify-center">
                {{ rev.name.charAt(0) }}
              </div>
              <div>
                <div class="text-xs font-bold text-white">{{ rev.name }}</div>
                <div class="text-[10px] text-slate-500">Verified Google Review</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Location & Contact Section -->
    <section id="contact" class="py-20 bg-slate-900 border-t border-slate-800">
      <div class="container mx-auto px-4">
        <div class="max-w-4xl mx-auto bg-slate-950 border border-slate-800 rounded-3xl overflow-hidden shadow-2xl grid grid-cols-1 md:grid-cols-2">
          
          <div class="p-8 md:p-10 space-y-6 flex flex-col justify-between">
            <div class="space-y-4">
              <span class="inline-block text-xs font-bold uppercase tracking-wider text-amber-400">Contact & Hours</span>
              <h3 class="text-2xl md:text-3xl font-extrabold text-white">Ready for Fast Service?</h3>
              <p class="text-slate-400 text-sm">Call us directly for emergency repairs or to schedule an AC / EV charger setup.</p>
              
              <div class="space-y-4 pt-4">
                <div class="flex items-start space-x-3 text-sm">
                  <span class="text-amber-400 text-lg">📞</span>
                  <div>
                    <div class="text-xs text-slate-500 font-medium">Phone & Emergency Line</div>
                    <a :href="`tel:${businessInfo.phoneRaw}`" class="text-white font-bold hover:text-amber-400 text-base">
                      {{ businessInfo.phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start space-x-3 text-sm">
                  <span class="text-amber-400 text-lg">⏰</span>
                  <div>
                    <div class="text-xs text-slate-500 font-medium">Operating Hours</div>
                    <div class="text-emerald-400 font-bold text-sm">Open 24 Hours / 7 Days</div>
                  </div>
                </div>

                <div class="flex items-start space-x-3 text-sm">
                  <span class="text-amber-400 text-lg">📍</span>
                  <div>
                    <div class="text-xs text-slate-500 font-medium">Shop Address</div>
                    <div class="text-slate-300 text-xs leading-relaxed">
                      {{ businessInfo.address }}
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="pt-6">
              <a 
                :href="`tel:${businessInfo.phoneRaw}`"
                class="w-full block text-center py-3.5 bg-amber-500 hover:bg-amber-400 text-slate-950 font-extrabold rounded-xl shadow-lg transition"
              >
                Call {{ businessInfo.phone }}
              </a>
            </div>
          </div>

          <!-- Maps Embed / Action Box -->
          <div class="bg-slate-900 p-8 flex flex-col justify-center items-center text-center space-y-6 border-t md:border-t-0 md:border-l border-slate-800">
            <div class="w-16 h-16 rounded-full bg-amber-500/10 border border-amber-500/20 flex items-center justify-center text-3xl">
              🗺️
            </div>
            <div class="space-y-2">
              <h4 class="text-lg font-bold text-white">Visit Our Repair Centre</h4>
              <p class="text-xs text-slate-400 max-w-xs">Located at Mini Market in Jammu & Kashmir Housing Society G-15/3, Islamabad.</p>
            </div>

            <a 
              :href="businessInfo.mapsUrl" 
              target="_blank"
              class="px-6 py-3 bg-slate-800 hover:bg-slate-700 text-amber-400 text-xs font-bold rounded-xl transition border border-slate-700 flex items-center space-x-2"
            >
              <span>Get Directions on Google Maps</span>
              <span>↗</span>
            </a>
          </div>

        </div>
      </div>
    </section>

    <!-- Simple Footer -->
    <footer class="py-8 bg-slate-950 border-t border-slate-900 text-center text-xs text-slate-500">
      <div class="container mx-auto px-4 space-y-2">
        <p>© {{ new Date().getFullYear() }} {{ businessInfo.name }}. All rights reserved.</p>
        <p>G-15, Islamabad, Pakistan • Emergency Electrician & Repair Services</p>
      </div>
    </footer>

    <!-- Fixed Bottom Call Bar for Mobile -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 p-3 bg-slate-900/95 backdrop-blur-md border-t border-slate-800 flex gap-2">
      <a 
        :href="`tel:${businessInfo.phoneRaw}`"
        class="flex-1 py-3 bg-amber-500 text-slate-950 text-center font-extrabold text-sm rounded-xl shadow-lg flex items-center justify-center space-x-2"
      >
        <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24">
          <path d="M6.62 10.79a15.053 15.053 0 006.59 6.59l2.2-2.2a1 1 0 011.11-.27c1.21.49 2.53.76 3.88.76a1 1 0 011 1v3.5a1 1 0 01-1 1A17.93 17.93 0 013 4a1 1 0 011-1h3.5a1 1 0 011 1c0 1.35.27 2.67.76 3.88a1 1 0 01-.27 1.11l-2.2 2.2z"/>
        </svg>
        <span>Call 24/7 Electrician</span>
      </a>
      <a 
        :href="`https://wa.me/${businessInfo.phoneRaw.replace('+', '')}`"
        target="_blank"
        class="px-4 py-3 bg-emerald-600 text-white font-bold text-sm rounded-xl flex items-center justify-center"
        aria-label="WhatsApp"
      >
        💬
      </a>
    </div>
  </div>
</template>

<style scoped>
/* Smooth scrolling for anchor navigation */
html {
  scroll-behavior: smooth;
}
</style>
