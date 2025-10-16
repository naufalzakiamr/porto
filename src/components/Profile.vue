<template>
  <section
    class="relative min-h-screen bg-gradient-to-b from-gray-900 via-gray-800 to-gray-900 text-white overflow-hidden"
  >

    <!-- Robot Character -->
    <div
      ref="robot"
      class="fixed left-8 top-1/2 transform -translate-y-1/2 z-20 transition-all duration-500 ease-out animate-float"
      :style="{
        transform: `translateY(-50%) translateX(${robotOffset.x}px) translateY(${robotOffset.y}px) rotate(${robotRotation}deg) scale(${robotScale})`
      }"
    >
      <div class="text-8xl animate-bounce cursor-pointer hover:scale-110 transition-transform duration-300" @click="makeRobotHappy">
        🤖
      </div>
      <!-- Robot speech bubble -->
      <div
        v-if="robotMessage"
        class="absolute -top-16 left-1/2 transform -translate-x-1/2 bg-gray-800/90 backdrop-blur-sm border border-blue-400/50 rounded-lg px-3 py-2 text-sm whitespace-nowrap"
      >
        {{ robotMessage }}
      </div>
    </div>

    <!-- Profile Card Container -->
    <div class="relative z-10 w-full h-screen flex items-center justify-center">
      <!-- Initial Card (before click) -->
      <div
        v-if="!cardClicked"
        ref="initialCard"
        class="relative bg-gray-800/80 backdrop-blur-md border border-blue-400/40 rounded-3xl shadow-2xl p-8 max-w-lg w-full cursor-pointer transition-all duration-300 hover:scale-105 hover:shadow-blue-400/50 animate-fade-in"
        @click="dropCard"
        @mouseenter="addHoverEffect"
        @mouseleave="removeHoverEffect"
      >
        <!-- Card Shadow -->
        <div class="absolute -inset-1 bg-gradient-to-r from-blue-500/20 to-purple-500/20 rounded-3xl blur opacity-75"></div>
        
        <!-- Click instruction -->
        <div class="absolute -top-12 left-1/2 transform -translate-x-1/2 bg-blue-500/90 backdrop-blur-sm border border-blue-400/50 rounded-lg px-4 py-2 text-sm animate-pulse">
          👆 Klik untuk menjatuhkan kartu!
        </div>
        
        <!-- Profile Image -->
        <div class="relative mb-6">
    <img
      src="/profile.jpg"
      alt="Foto Profil"
            class="w-32 h-32 mx-auto rounded-full border-4 border-blue-400 shadow-xl hover:scale-110 transition-transform duration-500 object-cover"
          />
          <!-- Glow effect around image -->
          <div class="absolute inset-0 rounded-full bg-blue-400/20 blur-xl scale-110"></div>
        </div>

        <!-- Name -->
        <h2 class="text-4xl font-extrabold text-center mb-4 tracking-wide">
          Halo, Saya <span class="text-transparent bg-clip-text bg-gradient-to-r from-blue-400 to-purple-400">Naufal</span>
    </h2>

        <!-- Description -->
        <p class="text-gray-300 text-center text-lg leading-relaxed mb-8">
          Mahasiswa <span class="text-blue-400 font-semibold">Teknologi Informasi</span> yang antusias di bidang
          <span class="text-blue-400 font-semibold">Web Development</span>,
          <span class="text-blue-400 font-semibold">Database</span>, dan
          <span class="text-blue-400 font-semibold">Networking</span>.
        </p>

        <!-- Action Buttons -->
        <div class="flex flex-col sm:flex-row gap-4 justify-center">
          <button
            @click="$emit('navigate', 'projects')"
            class="bg-gradient-to-r from-blue-500 to-blue-600 hover:from-blue-600 hover:to-blue-700 text-white px-8 py-3 rounded-xl font-semibold transition-all duration-300 shadow-lg hover:shadow-blue-400/50 hover:scale-105"
          >
            🚀 Lihat Proyek
          </button>
          <button
            @click="$emit('navigate', 'contact')"
            class="border-2 border-blue-400 text-blue-400 hover:bg-blue-400 hover:text-white px-8 py-3 rounded-xl font-semibold transition-all duration-300 shadow-lg hover:shadow-blue-400/50 hover:scale-105"
          >
            📧 Hubungi Saya
          </button>
        </div>

        <!-- Decorative elements -->
        <div class="absolute top-4 right-4 w-8 h-8 border-t-2 border-r-2 border-blue-400/50 rounded-tr-lg"></div>
        <div class="absolute bottom-4 left-4 w-8 h-8 border-b-2 border-l-2 border-blue-400/50 rounded-bl-lg"></div>
      </div>

      <!-- Dropped Card (after click) -->
      <div
        v-if="cardClicked"
        ref="droppedCard"
        class="fixed bg-gray-800/80 backdrop-blur-md border border-blue-400/40 rounded-3xl shadow-2xl p-8 max-w-lg w-full cursor-grab active:cursor-grabbing transition-all duration-300"
        :style="{
          transform: `translate(${cardPosition.x}px, ${cardPosition.y}px) rotate(${cardRotation}deg) scale(${cardScale})`,
          filter: isDragging ? 'drop-shadow(0 20px 40px rgba(59, 130, 246, 0.4)) brightness(1.1)' : 'none'
        }"
        @mousedown="startDrag"
        @touchstart="startDrag"
        @mousemove="handleCardMove"
        @touchmove="handleCardMove"
        @mouseup="endDrag"
        @touchend="endDrag"
        @mouseleave="endDrag"
        @click="returnToCenter"
      >
        <!-- Card Shadow -->
        <div class="absolute -inset-1 bg-gradient-to-r from-blue-500/20 to-purple-500/20 rounded-3xl blur opacity-75"></div>
        
        <!-- Drag instruction -->
        <div class="absolute -top-12 left-1/2 transform -translate-x-1/2 bg-green-500/90 backdrop-blur-sm border border-green-400/50 rounded-lg px-4 py-2 text-sm">
          ✋ Drag untuk menggerakkan kartu! | 👆 Klik untuk kembali ke tengah
        </div>
        
        <!-- Profile Image -->
        <div class="relative mb-6">
          <img
            src="/profile.jpg"
            alt="Foto Profil"
            class="w-32 h-32 mx-auto rounded-full border-4 border-blue-400 shadow-xl hover:scale-110 transition-transform duration-500 object-cover"
          />
          <!-- Glow effect around image -->
          <div class="absolute inset-0 rounded-full bg-blue-400/20 blur-xl scale-110"></div>
        </div>

        <!-- Name -->
        <h2 class="text-4xl font-extrabold text-center mb-4 tracking-wide">
          Halo, Saya <span class="text-transparent bg-clip-text bg-gradient-to-r from-blue-400 to-purple-400">Naufal</span>
        </h2>

        <!-- Description -->
        <p class="text-gray-300 text-center text-lg leading-relaxed mb-8">
          Mahasiswa <span class="text-blue-400 font-semibold">Teknologi Informasi</span> yang antusias di bidang
          <span class="text-blue-400 font-semibold">Web Development</span>,
          <span class="text-blue-400 font-semibold">Database</span>, dan
          <span class="text-blue-400 font-semibold">Networking</span>.
        </p>

        <!-- Action Buttons -->
        <div class="flex flex-col sm:flex-row gap-4 justify-center">
          <button
            @click="$emit('navigate', 'projects')"
            class="bg-gradient-to-r from-blue-500 to-blue-600 hover:from-blue-600 hover:to-blue-700 text-white px-8 py-3 rounded-xl font-semibold transition-all duration-300 shadow-lg hover:shadow-blue-400/50 hover:scale-105"
          >
            🚀 Lihat Proyek
          </button>
          <button
            @click="$emit('navigate', 'contact')"
            class="border-2 border-blue-400 text-blue-400 hover:bg-blue-400 hover:text-white px-8 py-3 rounded-xl font-semibold transition-all duration-300 shadow-lg hover:shadow-blue-400/50 hover:scale-105"
          >
            📧 Hubungi Saya
          </button>
        </div>

        <!-- Decorative elements -->
        <div class="absolute top-4 right-4 w-8 h-8 border-t-2 border-r-2 border-blue-400/50 rounded-tr-lg"></div>
        <div class="absolute bottom-4 left-4 w-8 h-8 border-b-2 border-l-2 border-blue-400/50 rounded-bl-lg"></div>
      </div>
    </div>

    <!-- Control Buttons -->
    <div
      v-if="cardClicked"
      class="fixed bottom-8 right-8 z-30 flex gap-4"
    >
      <button
        @click="returnToCenter"
        class="bg-blue-500/90 hover:bg-blue-600 text-white px-6 py-3 rounded-xl font-semibold transition-all duration-300 shadow-lg hover:shadow-blue-400/50 hover:scale-105 backdrop-blur-sm border border-blue-400/50"
      >
        🎯 Ke Tengah
      </button>
      <button
        @click="resetCard"
        class="bg-red-500/90 hover:bg-red-600 text-white px-6 py-3 rounded-xl font-semibold transition-all duration-300 shadow-lg hover:shadow-red-400/50 hover:scale-105 backdrop-blur-sm border border-red-400/50"
      >
        🔄 Reset Kartu
      </button>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, reactive } from "vue";

defineEmits(['navigate'])

const initialCard = ref(null);
const droppedCard = ref(null);
const robot = ref(null);
const cardClicked = ref(false);
const isDragging = ref(false);
const hasDragged = ref(false); // Track if user has dragged
const dragStart = ref({ x: 0, y: 0 });
const cardPosition = reactive({ x: 0, y: 0 });
const cardRotation = ref(0);
const cardScale = ref(1);
const robotOffset = reactive({ x: 0, y: 0 });
const robotRotation = ref(0);
const robotScale = ref(1);
const robotMessage = ref('');

// Robot interaction
const makeRobotHappy = () => {
  robotScale.value = 1.5;
  robotMessage.value = 'Halo! Saya robot! 🤖';
  
  setTimeout(() => {
    robotScale.value = 1;
    robotMessage.value = '';
  }, 2000);
};

// Card drop animation
const dropCard = () => {
  cardClicked.value = true;
  
  // Set initial position to center of screen
  cardPosition.x = window.innerWidth / 2 - 200; // Center horizontally
  cardPosition.y = window.innerHeight / 2 - 300; // Center vertically
  
  // Add falling animation
  setTimeout(() => {
    if (droppedCard.value) {
      droppedCard.value.style.transition = 'all 2s cubic-bezier(0.25, 0.46, 0.45, 0.94)';
      droppedCard.value.style.transform = `translate(${cardPosition.x}px, ${cardPosition.y + 200}px) rotate(360deg) scale(1.1)`;
      
      setTimeout(() => {
        cardPosition.y = cardPosition.y + 200;
        droppedCard.value.style.transition = 'all 0.5s ease-out';
        droppedCard.value.style.transform = `translate(${cardPosition.x}px, ${cardPosition.y}px) rotate(0deg) scale(1)`;
        droppedCard.value.style.animation = 'swing 3s ease-in-out infinite';
      }, 2000);
    }
  }, 100);
  
  // Robot reaction
  robotMessage.value = 'Wah! Kartu jatuh! 🤯';
  setTimeout(() => {
    robotMessage.value = '';
  }, 3000);
};

// Reset card
const resetCard = () => {
  cardClicked.value = false;
  cardPosition.x = 0;
  cardPosition.y = 0;
  cardRotation.value = 0;
  cardScale.value = 1;
  hasDragged.value = false; // Reset drag state
  
  // Robot reaction
  robotMessage.value = 'Kartu direset! 🔄';
  setTimeout(() => {
    robotMessage.value = '';
  }, 2000);
};

// Hover effects
const addHoverEffect = () => {
  if (initialCard.value) {
    initialCard.value.style.transform = 'scale(1.05) rotateY(5deg)';
  }
};

const removeHoverEffect = () => {
  if (initialCard.value) {
    initialCard.value.style.transform = 'scale(1) rotateY(0deg)';
  }
};

// Drag functionality
const startDrag = (e) => {
  isDragging.value = true;
  const clientX = e.clientX || e.touches?.[0].clientX;
  const clientY = e.clientY || e.touches?.[0].clientY;
  
  dragStart.value = {
    x: clientX - cardPosition.x,
    y: clientY - cardPosition.y
  };
  
  cardScale.value = 1.1;
  
  e.preventDefault();
  e.stopPropagation(); // Prevent click event when dragging
};

const handleCardMove = (e) => {
  if (!isDragging.value) return;
  
  hasDragged.value = true; // Mark that user has dragged
  
  const clientX = e.clientX || e.touches?.[0].clientX;
  const clientY = e.clientY || e.touches?.[0].clientY;
  
  // Calculate new position
  let newX = clientX - dragStart.value.x;
  let newY = clientY - dragStart.value.y;
  
  // Get card dimensions for boundary checking
  const cardWidth = 400; // Approximate card width
  const cardHeight = 600; // Approximate card height
  
  // Keep card within screen bounds
  newX = Math.max(0, Math.min(window.innerWidth - cardWidth, newX));
  newY = Math.max(0, Math.min(window.innerHeight - cardHeight, newY));
  
  cardPosition.x = newX;
  cardPosition.y = newY;
  
  // Add rotation based on movement
  cardRotation.value = (cardPosition.x - 0) * 0.02;
  
  e.preventDefault();
};

const endDrag = () => {
  isDragging.value = false;
  cardScale.value = 1;
  
  // Add swinging animation
  setTimeout(() => {
    cardRotation.value = 0;
  }, 300);
};

// Return to center function
const returnToCenter = () => {
  if (isDragging.value || hasDragged.value) return; // Don't return to center if currently dragging or has dragged
  
  // Calculate center position
  const centerX = window.innerWidth / 2 - 200; // Center horizontally
  const centerY = window.innerHeight / 2 - 300; // Center vertically
  
  // Smooth animation to center
  if (droppedCard.value) {
    droppedCard.value.style.transition = 'all 1s cubic-bezier(0.25, 0.46, 0.45, 0.94)';
    droppedCard.value.style.transform = `translate(${centerX}px, ${centerY}px) rotate(0deg) scale(1)`;
    
    // Update position values
    cardPosition.x = centerX;
    cardPosition.y = centerY;
    cardRotation.value = 0;
    cardScale.value = 1;
    
    // Robot reaction
    robotMessage.value = 'Kartu kembali ke tengah! 🎯';
    setTimeout(() => {
      robotMessage.value = '';
    }, 2000);
  }
};

onMounted(() => {
  // Initial card animation
  if (initialCard.value) {
    initialCard.value.style.opacity = "0";
    initialCard.value.style.transform = "translateY(-50px) scale(0.9)";
    
    setTimeout(() => {
      initialCard.value.style.transition = "all 1s ease-out";
      initialCard.value.style.opacity = "1";
      initialCard.value.style.transform = "translateY(0) scale(1)";
    }, 300);
  }
  
  // Handle window resize
  const handleResize = () => {
    if (cardClicked.value) {
      // Keep card within bounds when window resizes
      const cardWidth = 400;
      const cardHeight = 600;
      cardPosition.x = Math.max(-cardWidth/2, Math.min(window.innerWidth - cardWidth/2, cardPosition.x));
      cardPosition.y = Math.max(-cardHeight/2, Math.min(window.innerHeight - cardHeight/2, cardPosition.y));
    }
  };
  
  window.addEventListener('resize', handleResize);
  
  onBeforeUnmount(() => {
    window.removeEventListener('resize', handleResize);
  });
});
</script>

<style scoped>
@keyframes swing {
  0%, 100% { transform: rotate(0deg); }
  25% { transform: rotate(3deg); }
  75% { transform: rotate(-3deg); }
}

@keyframes fade-in {
  from { opacity: 0; transform: scale(0.95) translateY(30px);}
  to { opacity: 1; transform: scale(1) translateY(0);}
}

@keyframes float {
  0%,100% { transform: translateY(0);}
  50% { transform: translateY(-15px);}
}

@keyframes glow {
  0%, 100% { box-shadow: 0 0 20px rgba(59, 130, 246, 0.3); }
  50% { box-shadow: 0 0 40px rgba(59, 130, 246, 0.6); }
}

.animate-float {
  animation: float 3s ease-in-out infinite;
}

.animate-fade-in {
  animation: fade-in 1s cubic-bezier(0.25,0.46,0.45,0.94);
}

/* Custom scrollbar */
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: #1f2937;
}

::-webkit-scrollbar-thumb {
  background: #3b82f6;
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: #2563eb;
}

/* Enhanced animations */
.card-fall {
  animation: fall 1.5s cubic-bezier(0.25, 0.46, 0.45, 0.94) forwards;
}

@keyframes fall {
  0% {
    transform: translateY(-100px) rotate(0deg) scale(1);
  }
  50% {
    transform: translateY(100px) rotate(180deg) scale(1.1);
  }
  100% {
    transform: translateY(0) rotate(360deg) scale(1);
  }
}

/* Fade in animation for initial card */
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>