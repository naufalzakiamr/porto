<template>
  <div class="bg-gray-900 text-white min-h-screen">
    <Navbar :current-section="currentSection" @navigate="navigateToSection" />
    
    <!-- Profile Section -->
    <Profile v-show="currentSection === 'profile'" @navigate="navigateToSection" />
    
    <!-- Skills Section -->
    <Skills v-show="currentSection === 'skills'" />
    
    <!-- Projects Section -->
    <Projects v-show="currentSection === 'projects'" />
    
    <!-- Contact Section -->
    <Contact v-show="currentSection === 'contact'" />
    
    <!-- Navigation Buttons -->
    <div class="fixed bottom-8 left-1/2 transform -translate-x-1/2 z-50 flex gap-4">
      <button
        v-for="section in sections"
        :key="section.id"
        @click="navigateToSection(section.id)"
        :class="[
          'px-6 py-3 rounded-xl font-semibold transition-all duration-300 shadow-lg hover:scale-105 backdrop-blur-sm border',
          currentSection === section.id
            ? 'bg-blue-500 text-white border-blue-400 shadow-blue-400/50'
            : 'bg-gray-800/80 text-gray-300 border-gray-600 hover:bg-gray-700 hover:text-white'
        ]"
      >
        {{ section.icon }} {{ section.name }}
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import Navbar from './components/Navbar.vue'
import Hero from './components/Hero.vue'
import Profile from './components/Profile.vue'
import Skills from './components/Skills.vue'
import Projects from './components/Projects.vue'
import Contact from './components/Contact.vue'

const currentSection = ref('profile')

const sections = [
  { id: 'profile', name: 'Profile', icon: '👤' },
  { id: 'skills', name: 'Skills', icon: '💻' },
  { id: 'projects', name: 'Projects', icon: '🚀' },
  { id: 'contact', name: 'Contact', icon: '📧' }
]

const navigateToSection = (sectionId) => {
  currentSection.value = sectionId
}

onMounted(() => {
  // Start with profile section
  currentSection.value = 'profile'
})
</script>
