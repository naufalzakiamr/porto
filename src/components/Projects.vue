<template>
  <section
    class="min-h-[70vh] flex flex-col justify-center items-center bg-gradient-to-b from-gray-900 via-gray-800 to-gray-900 text-white px-2 py-20 relative overflow-hidden"
  >
    <div class="relative z-10 text-center w-full max-w-6xl mx-auto animate-fade-in">
      <h2 class="text-5xl font-extrabold text-transparent bg-clip-text bg-gradient-to-r from-purple-400 to-blue-400 mb-12">
        🚀 Proyek Saya
      </h2>
      <!-- Carousel Project Card Landscape -->
      <div
        class="relative flex items-center justify-center w-[1100px] h-[420px] select-none overflow-x-visible mx-auto"
      >
        <button
          @click="prevProject"
          class="absolute left-0 top-1/2 -translate-y-1/2 bg-purple-500/40 hover:bg-purple-600 text-white rounded-full w-12 h-12 flex items-center justify-center text-2xl shadow-lg transition duration-500 z-30"
        >
          ‹
        </button>
        <div class="relative w-full h-full flex justify-center items-center">
          <div
            v-for="(project, idx) in projects"
            :key="project.id"
            class="absolute top-1/2 left-1/2 transition-all duration-500"
            :class="[
              idx === currentIndex && animate ? 'card-slide-in' : '',
              'animate-pop'
            ]"
            :style="cardStyle(idx)"
          >
            <div
              class="bg-gray-800/80 backdrop-blur-md border border-purple-400/30 rounded-2xl shadow-2xl p-8 w-[350px] h-[320px] flex flex-col items-center justify-center"
              :class="{
                'scale-100 z-20': idx === currentIndex,
                'scale-90 opacity-70 z-10': Math.abs(idx - currentIndex) === 1 || Math.abs(idx - currentIndex) === projects.length - 1,
                'scale-75 opacity-40 z-0 pointer-events-none': Math.abs(idx - currentIndex) > 1 && Math.abs(idx - currentIndex) < projects.length - 1
              }"
            >
              <div class="text-5xl mb-4">{{ project.icon }}</div>
              <h3 class="text-2xl font-bold text-purple-400 mb-3">{{ project.title }}</h3>
              <p class="text-gray-300 mb-4 leading-relaxed text-center">{{ project.description }}</p>
              <div class="flex flex-wrap gap-2 mb-4 justify-center">
                <span 
                  v-for="tech in project.tech" 
                  :key="tech"
                  class="px-3 py-1 bg-purple-500/20 text-purple-300 rounded-full text-sm"
                >
                  {{ tech }}
                </span>
              </div>
              <span 
                :class=" [
                  'px-3 py-1 rounded-full text-sm font-semibold',
                  project.status === 'Completed' ? 'bg-green-500/20 text-green-300' : 'bg-yellow-500/20 text-yellow-300'
                ]"
              >
                {{ project.status }}
              </span>
            </div>
          </div>
        </div>
        <button
          @click="nextProject"
          class="absolute right-0 top-1/2 -translate-y-1/2 bg-purple-500/40 hover:bg-purple-600 text-white rounded-full w-12 h-12 flex items-center justify-center text-2xl shadow-lg transition duration-500 z-30"
        >
          ›
        </button>
      </div>
      <!-- Indikator Carousel -->
      <div class="flex justify-center gap-2 mt-8">
        <span
          v-for="(p, idx) in projects"
          :key="p.id"
          :class=" [
            'w-4 h-4 rounded-full transition-all duration-500',
            idx === currentIndex ? 'bg-purple-400' : 'bg-gray-600'
          ]"
        ></span>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, watch } from 'vue'

const projects = ref([
  {
    id: 1,
    title: 'E-Commerce Platform',
    description: 'Platform e-commerce lengkap dengan sistem pembayaran, manajemen produk, dan dashboard admin.',
    icon: '🛒',
    tech: ['Vue.js', 'Laravel', 'MySQL', 'Stripe'],
    status: 'Completed'
  },
  {
    id: 2,
    title: 'Portfolio Website',
    description: 'Website portfolio interaktif dengan animasi dan efek visual modern menggunakan Vue.js.',
    icon: '💼',
    tech: ['Vue.js', 'Tailwind CSS', 'JavaScript'],
    status: 'Completed'
  },
  {
    id: 3,
    title: 'Task Management App',
    description: 'Aplikasi manajemen tugas dengan fitur kolaborasi tim dan notifikasi real-time.',
    icon: '📋',
    tech: ['Vue.js', 'Node.js', 'Socket.io', 'MongoDB'],
    status: 'In Progress'
  },
  {
    id: 4,
    title: 'Weather Dashboard',
    description: 'Dashboard cuaca dengan prediksi dan visualisasi data meteorologi interaktif.',
    icon: '🌤️',
    tech: ['JavaScript', 'Chart.js', 'API Integration'],
    status: 'Completed'
  },
  {
    id: 5,
    title: 'Social Media Analytics',
    description: 'Tool analisis media sosial dengan visualisasi data dan laporan otomatis.',
    icon: '📊',
    tech: ['PHP', 'MySQL', 'Chart.js', 'API'],
    status: 'In Progress'
  },
  {
    id: 6,
    title: 'Learning Management System',
    description: 'Sistem manajemen pembelajaran online dengan fitur video streaming dan quiz.',
    icon: '🎓',
    tech: ['Laravel', 'Vue.js', 'MySQL', 'FFmpeg'],
    status: 'In Progress'
  }
])



const currentIndex = ref(0)
const animate = ref(false)

function prevProject() {
  animate.value = false
  setTimeout(() => {
    currentIndex.value =
      currentIndex.value === 0 ? projects.value.length - 1 : currentIndex.value - 1
    animate.value = true
  }, 50)
}
function nextProject() {
  animate.value = false
  setTimeout(() => {
    currentIndex.value =
      currentIndex.value === projects.value.length - 1 ? 0 : currentIndex.value + 1
    animate.value = true
  }, 50)
}

// Card style for 3D effect
function cardStyle(idx) {
  let rel = idx - currentIndex.value
  if (rel > projects.value.length / 2) rel -= projects.value.length
  if (rel < -projects.value.length / 2) rel += projects.value.length
  const offset = rel * 370
  return {
    transform: `translate(-50%, -50%) translateX(${offset}px) scale(${rel === 0 ? 1 : Math.abs(rel) === 1 ? 0.9 : 0.75})`,
    opacity: rel === 0 ? 1 : Math.abs(rel) === 1 ? 0.7 : 0.4,
    zIndex: rel === 0 ? 20 : Math.abs(rel) === 1 ? 10 : 0,
    pointerEvents: rel === 0 ? 'auto' : 'none'
  }
}

// Trigger animasi saat pertama kali tampil
watch(currentIndex, () => {
  animate.value = true
})
</script>

<style scoped>
@keyframes pop {
  0% { opacity: 0; transform: scale(0.8);}
  100% { opacity: 1; transform: scale(1);}
}
.animate-pop {
  animation: pop 0.7s cubic-bezier(0.25,0.46,0.45,0.94);
}

/* Animasi kartu utama keluar dari kanan lalu ke tengah */
@keyframes card-slide-in {
  0% { opacity: 0; transform: translate(80%, -50%) scale(0.8);}
  100% { opacity: 1; transform: translate(-50%, -50%) scale(1);}
}
.card-slide-in {
  animation: card-slide-in 0.7s cubic-bezier(0.25,0.46,0.45,0.94);
}
</style>
