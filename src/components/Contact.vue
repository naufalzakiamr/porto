<template>
  <section
    class="min-h-screen flex justify-center items-center bg-gradient-to-b from-gray-900 via-gray-800 to-gray-900 text-white px-6 py-24 relative overflow-hidden"
  >
    <!-- Background Effects -->
    <div class="absolute inset-0 pointer-events-none">
      <div
        v-for="i in 20"
        :key="i"
        class="absolute w-2 h-2 bg-green-400/40 rounded-full animate-pulse"
        :style="{
          left: Math.random() * 100 + '%',
          top: Math.random() * 100 + '%',
          animationDelay: Math.random() * 3 + 's',
          animationDuration: (Math.random() * 3 + 2) + 's'
        }"
      ></div>
    </div>

    <div class="relative z-10 w-full max-w-7xl flex flex-col lg:flex-row gap-12 animate-fade-in">
      <!-- Contact Form -->
      <div class="flex-1 bg-gray-800/80 backdrop-blur-md border border-green-400/30 rounded-2xl shadow-xl p-10 flex flex-col justify-center">
        <h2 class="text-4xl font-extrabold text-green-400 mb-6 text-center lg:text-left">📧 Hubungi Saya</h2>
        <form @submit.prevent="submitForm" class="space-y-6">
          <input v-model="form.name" type="text" placeholder="Nama Lengkap" class="w-full p-4 rounded-xl bg-gray-700/50 border border-gray-600 text-white placeholder-gray-400 focus:border-green-400 focus:outline-none transition-colors" required />
          <input v-model="form.email" type="email" placeholder="Email" class="w-full p-4 rounded-xl bg-gray-700/50 border border-gray-600 text-white placeholder-gray-400 focus:border-green-400 focus:outline-none transition-colors" required />
          <input v-model="form.subject" type="text" placeholder="Subjek" class="w-full p-4 rounded-xl bg-gray-700/50 border border-gray-600 text-white placeholder-gray-400 focus:border-green-400 focus:outline-none transition-colors" required />
          <textarea v-model="form.message" placeholder="Pesan Anda" rows="5" class="w-full p-4 rounded-xl bg-gray-700/50 border border-gray-600 text-white placeholder-gray-400 focus:border-green-400 focus:outline-none transition-colors resize-none" required></textarea>
          <button type="submit" :disabled="isSubmitting" class="w-full bg-gradient-to-r from-green-500 to-green-600 hover:from-green-600 hover:to-green-700 disabled:opacity-50 text-white px-8 py-4 rounded-xl font-semibold transition-all duration-300 shadow-lg hover:shadow-green-400/50 hover:scale-105 hover:animate-shake">
            {{ isSubmitting ? 'Mengirim...' : '🚀 Kirim Pesan' }}
          </button>
        </form>
      </div>

      <!-- Contact Info & Social Media -->
      <div class="flex-1 flex flex-col gap-8">
        <!-- Contact Cards -->
        <div class="grid grid-cols-1 gap-6">
          <div 
            v-for="contact in contactMethods" 
            :key="contact.type"
            class="bg-gray-800/80 backdrop-blur-md border border-green-400/30 rounded-2xl shadow-xl p-6 hover:scale-105 transition-all duration-300 cursor-pointer group"
            @click="openContact(contact.type)"
          >
            <div class="flex items-center space-x-4">
              <div class="text-4xl group-hover:scale-110 transition-transform duration-300">
                {{ contact.icon }}
              </div>
              <div>
                <h3 class="text-xl font-bold text-green-400 mb-1">{{ contact.title }}</h3>
                <p class="text-gray-300">{{ contact.value }}</p>
              </div>
            </div>
          </div>
        </div>

        <!-- Social Media -->
        <div class="bg-gray-800/80 backdrop-blur-md border border-green-400/30 rounded-2xl shadow-xl p-8">
          <h3 class="text-2xl font-bold text-green-400 mb-6 text-center">Ikuti Saya</h3>
          <div class="flex justify-center space-x-6">
            <a 
              v-for="social in socialMedia" 
              :key="social.name"
              :href="social.url"
              target="_blank"
              class="text-4xl hover:scale-110 transition-transform duration-300"
              :title="social.name"
            >
              {{ social.icon }}
            </a>
          </div>
        </div>

        <!-- Response Time -->
        <div class="bg-gray-800/80 backdrop-blur-md border border-green-400/30 rounded-2xl shadow-xl p-6 text-center">
          <div class="text-3xl font-bold text-green-400 mb-2">⚡</div>
          <h3 class="text-xl font-bold text-green-400 mb-2">Waktu Respons</h3>
          <p class="text-gray-300">Biasanya merespons dalam 24 jam</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, reactive } from 'vue'

const isSubmitting = ref(false)

const form = reactive({
  name: '',
  email: '',
  subject: '',
  message: ''
})

const contactMethods = ref([
  { type: 'email', icon: '📧', title: 'Email', value: 'naufalzakiamr@gmail.com' },
  { type: 'phone', icon: '📱', title: 'Telepon', value: '+62 896-789-9156' },
  { type: 'location', icon: '📍', title: 'Lokasi', value: 'Yogyakarta, Indonesia' },
  { type: 'linkedin', icon: '💼', title: 'LinkedIn', value: 'linkedin.com/in/naufal' }
])

const socialMedia = ref([
  { name: 'GitHub', icon: '🐙', url: 'https://github.com/naufalzakiamr' },
  { name: 'Twitter', icon: '🐦', url: 'https://twitter.com/naufal' },
  { name: 'Instagram', icon: '📷', url: 'https://instagram.com/naufalzakiamrr' },
  { name: 'LinkedIn', icon: '💼', url: 'https://linkedin.com/in/naufal' }
])

const submitForm = async () => {
  isSubmitting.value = true
  setTimeout(() => {
    alert('Pesan berhasil dikirim! Terima kasih.')
    Object.keys(form).forEach(key => form[key] = '')
    isSubmitting.value = false
  }, 2000)
}

const openContact = (type) => {
  switch(type) {
    case 'email': window.location.href = 'mailto:naufal@example.com'; break;
    case 'phone': window.location.href = '089678999156'; break;
    case 'location': window.open('https://maps.google.com/?q=Jakarta,Indonesia', '_blank'); break;
    case 'linkedin': window.open('https://linkedin.com/in/naufal', '_blank'); break;
  }
}
</script>

<style scoped>
@keyframes shake {
  0%,100% { transform: translateX(0);}
  20% { transform: translateX(-5px);}
  40% { transform: translateX(5px);}
  60% { transform: translateX(-5px);}
  80% { transform: translateX(5px);}
}
.hover\:animate-shake:hover {
  animation: shake 0.5s;
}
</style>
