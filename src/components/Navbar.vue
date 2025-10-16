<template>
  <nav
    class="fixed top-0 left-0 w-full bg-gray-900/90 backdrop-blur-md text-white flex justify-between items-center px-16 py-4 z-50"
  >
    <!-- Logo / Judul -->
    <h1 class="text-xl font-bold text-blue-400 ml-2">Portofolio TI</h1>

    <!-- Menu Navigasi -->
    <ul class="flex gap-8 mr-2">
      <li>
        <button 
          @click="$emit('navigate', 'profile')"
          :class="[
            'hover:text-blue-400 transition-colors duration-300 px-3 py-2 rounded-lg',
            currentSection === 'profile' ? 'text-blue-400 bg-blue-400/20' : 'text-white'
          ]"
        >
          👤 Profile
        </button>
      </li>
      <li>
        <button 
          @click="$emit('navigate', 'skills')"
          :class="[
            'hover:text-blue-400 transition-colors duration-300 px-3 py-2 rounded-lg',
            currentSection === 'skills' ? 'text-blue-400 bg-blue-400/20' : 'text-white'
          ]"
        >
          💻 Skills
        </button>
      </li>
      <li>
        <button 
          @click="$emit('navigate', 'projects')"
          :class="[
            'hover:text-blue-400 transition-colors duration-300 px-3 py-2 rounded-lg',
            currentSection === 'projects' ? 'text-blue-400 bg-blue-400/20' : 'text-white'
          ]"
        >
          🚀 Projects
        </button>
      </li>
      <li>
        <button 
          @click="$emit('navigate', 'contact')"
          :class="[
            'hover:text-blue-400 transition-colors duration-300 px-3 py-2 rounded-lg',
            currentSection === 'contact' ? 'text-blue-400 bg-blue-400/20' : 'text-white'
          ]"
        >
          📧 Contact
        </button>
      </li>
    </ul>
  </nav>
</template>

<script setup>
defineProps({
  currentSection: {
    type: String,
    default: 'profile'
  }
})

defineEmits(['navigate'])
</script>

<style scoped>
nav {
  margin: 0;
  padding: 0;
  width: 100%;
  /* Shadow supaya navbar terlihat floating */
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.3);
  /* Membuat navbar sedikit lebih tinggi untuk ruang lega */
  min-height: 64px;
  /* Rounded sedikit untuk smooth look */
  border-bottom-left-radius: 8px;
  border-bottom-right-radius: 8px;
}
</style>
