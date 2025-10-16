<template>
  <section
    class="min-h-screen flex flex-col justify-center items-center bg-gradient-to-b from-gray-900 via-gray-800 to-gray-900 text-white px-6 py-24 relative overflow-hidden"
  >
    <!-- Background Effects -->
    <div class="absolute inset-0 pointer-events-none">
      <!-- Floating particles -->
      <div
        v-for="i in 25"
        :key="i"
        class="absolute w-2 h-2 bg-blue-400/40 rounded-full animate-pulse"
        :style="{
          left: Math.random() * 100 + '%',
          top: Math.random() * 100 + '%',
          animationDelay: Math.random() * 3 + 's',
          animationDuration: (Math.random() * 3 + 2) + 's'
        }"
      ></div>
    </div>

    <div class="relative z-10 text-center w-full max-w-6xl animate-fade-in">
      <h2 class="text-5xl font-extrabold text-transparent bg-clip-text bg-gradient-to-r from-blue-400 to-purple-400 mb-12">
        💻 Keahlian Saya
      </h2>
      <div
        class="flex overflow-x-auto gap-8 pb-4"
        style="scroll-snap-type: x mandatory;"
      >
        <div
          v-for="skill in skills"
          :key="skill.name"
          class="min-w-[220px] max-w-xs bg-gray-800/80 backdrop-blur-md border border-blue-400/30 rounded-xl p-6 text-center hover:scale-105 hover:shadow-blue-400/50 transition-all duration-300 cursor-pointer group hover:animate-pulse-card scroll-snap-align-start"
          @click="animateSkill(skill.name)"
        >
          <div class="text-4xl mb-3 group-hover:scale-110 transition-transform duration-300">
            {{ skill.icon }}
          </div>
          <h3 class="text-lg font-semibold text-blue-400 mb-2">{{ skill.name }}</h3>
          <div class="w-full bg-gray-700 rounded-full h-2">
            <div
              class="bg-gradient-to-r from-blue-500 to-purple-500 h-2 rounded-full transition-all duration-1000"
              :style="{ width: skill.level + '%' }"
            ></div>
          </div>
          <p class="text-sm text-gray-400 mt-2">{{ skill.level }}%</p>
        </div>
      </div>
      <div class="max-w-4xl mx-auto mt-12">
        <div class="bg-gray-800/60 backdrop-blur-md border border-blue-400/30 rounded-2xl p-8">
          <h3 class="text-2xl font-bold text-blue-400 mb-4">🚀 Pengalaman Teknologi</h3>
          <p class="text-gray-300 leading-relaxed text-lg">
            Sebagai mahasiswa Teknologi Informasi, saya telah mengembangkan keahlian dalam berbagai bidang teknologi modern. 
            Fokus utama saya adalah pengembangan web dengan framework modern, manajemen database, dan keamanan jaringan.
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const skills = ref([
  { name: 'HTML', icon: '🌐', level: 95 },
  { name: 'CSS', icon: '🎨', level: 90 },
  { name: 'JavaScript', icon: '⚡', level: 85 },
  { name: 'Vue.js', icon: '💚', level: 80 },
  { name: 'PHP', icon: '🐘', level: 75 },
  { name: 'Laravel', icon: '🔧', level: 70 },
  { name: 'MySQL', icon: '🗄️', level: 85 },
  { name: 'Networking', icon: '🌐', level: 80 }
])

const animateSkill = (skillName) => {
  console.log(`Skill clicked: ${skillName}`)
  // Add animation effect here if needed
}
</script>

<style scoped>
@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.animate-fade-in {
  animation: fadeIn 1s ease-out forwards;
}

@keyframes pulse-card {
  0%,100% { box-shadow: 0 0 0px #6366f1; }
  50% { box-shadow: 0 0 24px #6366f1; }
}
.hover\:animate-pulse-card:hover {
  animation: pulse-card 1s;
}
</style>
