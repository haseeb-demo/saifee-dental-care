<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', {
  default: () => null
})

useSeoMeta({
  title: `${b.value?.title || 'Saifee Dental Care'} | Dental Clinic in Karachi`,
  description: 'Saifee Dental Care is a professional dental clinic in Karachi offering expert treatments. Book your visit for quality and painless dental care.',
  ogTitle: b.value?.title || 'Saifee Dental Care',
  ogDescription: 'Professional, painless, and expert dental care in Karachi. Dedicated to patient comfort and excellent service.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: b.value?.title || 'Saifee Dental Care',
  twitterDescription: 'Professional, painless, and expert dental care in Karachi.'
})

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

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return result.toLowerCase() === 'n/a' ? '' : result
}

const navOpen = ref(false)
const todayHours = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const today = days[new Date().getDay()]
  const hours = b.value?.open_hours?.[today]
  if (Array.isArray(hours) && hours.length > 0) {
    todayHours.value = hours[0]
  }
})

const sections = [
  { id: 'about', name: 'About' },
  { id: 'reviews', name: 'Reviews' },
  { id: 'contact', name: 'Contact' }
]

const contactForm = ref({ name: '', email: '', phone: '', message: '', website: '' })
const formStatus = ref<'idle' | 'success'>('idle')

const submitForm = () => {
  if (contactForm.value.website) return
  
  const recipient = b.value?.emails?.[0] || 'info@saifeedental.com'
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.value.name}\nEmail: ${contactForm.value.email}\nPhone: ${contactForm.value.phone || 'N/A'}\n\nMessage:\n${contactForm.value.message}`
  )
  
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #ecfeff; --brand-ink: #155e75;">
    <header class="sticky top-0 z-50 border-b border-slate-100 bg-white/95 backdrop-blur-sm">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4" aria-label="Main">
        <a href="#main" class="sr-only">Skip to content</a>
        <div class="font-bold text-lg text-(--brand)">{{ b?.title || 'Saifee Dental Care' }}</div>
        
        <div class="hidden md:flex gap-6">
          <a v-for="s in sections" :key="s.id" :href="`#${s.id}`" class="text-sm font-medium hover:text-(--brand)">{{ s.name }}</a>
        </div>

        <UButton :to="`tel:${b?.phone || ''}`" color="cyan" variant="solid" class="hidden md:flex">Call Now</UButton>
        <button class="md:hidden" @click="navOpen = !navOpen" aria-label="Menu" :aria-expanded="navOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <div v-if="navOpen" class="md:hidden border-t p-4 flex flex-col gap-4 bg-white">
        <a v-for="s in sections" :key="s.id" :href="`#${s.id}`" @click="navOpen = false" class="text-lg">{{ s.name }}</a>
      </div>
    </header>

    <main id="main">
      <section class="mx-auto max-w-7xl px-4 py-20 text-center">
        <h1 class="text-5xl font-extrabold tracking-tight mb-6">{{ b?.title || 'Saifee Dental Care' }}</h1>
        <p class="text-xl text-slate-600 mb-8 max-w-2xl mx-auto">Expert dental care in Karachi, dedicated to painless treatments and patient comfort.</p>
        <div class="flex gap-4 justify-center">
          <UButton :to="`tel:${b?.phone || ''}`" size="xl">Call +92 341 1129523</UButton>
        </div>
      </section>

      <section id="about" class="bg-(--brand-soft) py-20">
        <div class="mx-auto max-w-4xl px-4">
          <h2 class="text-3xl font-bold mb-8 text-(--brand-ink)">About Our Clinic</h2>
          <div class="prose prose-lg">
            <p>Welcome to Saifee Dental Care, conveniently located in Clifton, Karachi. Our clinic provides professional, pain-free dental treatments in a clean and comfortable environment.</p>
            <p>Patients appreciate our commitment to high standards of care and our compassionate approach to dental health.</p>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-20 mx-auto max-w-7xl px-4">
        <h2 class="text-3xl font-bold mb-10">Selected Reviews ({{ b?.review_count || 0 }}+)</h2>
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
          <div v-for="rev in b?.user_reviews?.slice(0, 6)" :key="rev.review_id" class="border border-slate-200 p-6 rounded-xl">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" />
              <div>
                <div class="font-bold">{{ rev.Name }}</div>
                <div class="flex text-amber-400">
                  <UIcon v-for="n in 5" :key="n" name="i-lucide-star" class="size-4" />
                </div>
              </div>
            </div>
            <p class="text-slate-600 line-clamp-4">{{ rev.Description || rev.text_original }}</p>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 bg-slate-50">
        <div class="mx-auto max-w-7xl px-4 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <div class="space-y-4">
              <p><UIcon name="i-lucide-map-pin" class="mr-2" /> {{ b?.address }}</p>
              <p><UIcon name="i-lucide-phone" class="mr-2" /> {{ b?.phone }}</p>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-xl border">
            <div v-if="formStatus === 'success'" class="text-(--brand-ink) font-medium">Your email app should have opened. If it did not, contact us directly.</div>
            <div v-else class="space-y-4">
              <input type="text" v-model="contactForm.website" tabindex="-1" class="hidden" autocomplete="off" />
              <div>
                <label class="block text-sm font-medium mb-1">Name</label>
                <input v-model="contactForm.name" required class="w-full border p-2 rounded" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Email</label>
                <input v-model="contactForm.email" type="email" required class="w-full border p-2 rounded" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Message</label>
                <textarea v-model="contactForm.message" required class="w-full border p-2 rounded h-32"></textarea>
              </div>
              <UButton type="submit" size="lg" class="w-full">Open Email App</UButton>
            </div>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-slate-900 text-white py-12 px-4">
      <div class="mx-auto max-w-7xl text-center">
        <p>&copy; {{ new Date().getFullYear() }} Saifee Dental Care. All rights reserved.</p>
      </div>
    </footer>

    <div class="md:hidden fixed bottom-0 w-full p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone || ''}`" class="flex-1" variant="outline">Call</UButton>
      <UButton to="#contact" class="flex-1">Book Visit</UButton>
    </div>
  </div>
</template>

<style>
.prose { max-width: 65ch; }
</style>
