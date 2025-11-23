<template>
  <div class="campaign-section">
    
    <div 
      class="slider-container" 
      @mouseenter="stopAutoPlay" 
      @mouseleave="startAutoPlay"
    >
      <div class="slide-window">
        
        <button @click="manualPrev" class="nav-arrow prev">
          <BaseIcon name="chevron-left" />
        </button>

        <div 
          class="slides-track"
          :style="{ transform: `translateX(-${activeSlide * 100}%)` }"
        >
          <div 
            v-for="slide in slides"
            :key="slide.id"
            class="slide-item"
          >
            <img :src="slide.image" :alt="`Kampanya ${slide.id}`" class="slide-image" />
          </div>
        </div>

        <button @click="manualNext" class="nav-arrow next">
          <BaseIcon name="chevron-right" />
        </button>
      </div>

      </div>

    <div class="static-banner">
      <img src="/images/banner-termos.jpg" alt="Termos Kampanyası" class="banner-img" />
    </div>

  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import BaseIcon from '../atoms/BaseIcon.vue';

// --- SLIDER GÖRSELLERİ ---
const slides = ref([
  { id: 1, image: '/images/slider-cay.jpg' },
  { id: 2, image: '/images/slider-kahve.jpg' }
]);

const SLIDE_WAIT_TIME = 2500; 
const activeSlide = ref(0);
let autoPlayInterval = null;

const nextSlide = () => {
  activeSlide.value = (activeSlide.value + 1) % slides.value.length;
};

const prevSlide = () => {
  activeSlide.value = activeSlide.value === 0 
    ? slides.value.length - 1 
    : activeSlide.value - 1;
};

const manualNext = () => {
  stopAutoPlay();
  nextSlide();
  startAutoPlay();
};

const manualPrev = () => {
  stopAutoPlay();
  prevSlide();
  startAutoPlay();
};

const startAutoPlay = () => {
  if (autoPlayInterval) return;
  autoPlayInterval = setInterval(nextSlide, SLIDE_WAIT_TIME);
};

const stopAutoPlay = () => {
  if (autoPlayInterval) {
    clearInterval(autoPlayInterval);
    autoPlayInterval = null;
  }
};

onMounted(() => startAutoPlay());
onUnmounted(() => stopAutoPlay());
</script>

<style scoped>
/* ANA KAPSAYICI */
.campaign-section {
  width: 100%;
  max-width: 1200px;
  margin: 2rem auto;
  padding: 0 1rem;
  display: flex;
  flex-direction: column;
  gap: 40px; /* Slider ile Banner Arası Boşluk */
}

/* --- SLIDER STİLLERİ --- */
.slider-container {
  position: relative;
  width: 100%;
}

.slide-window {
  position: relative;
  width: 100%;
  aspect-ratio: 16 / 6; 
  overflow: hidden;
  border-radius: 16px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
  background-color: #f4f4f4;
}

.slides-track {
  display: flex;
  width: 100%;
  height: 100%;
  transition: transform 0.8s ease-in-out;
}

.slide-item {
  width: 100%;
  min-width: 100%;
  flex: 0 0 100%;
  height: 100%;
}

.slide-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

/* Ok Butonları */
.nav-arrow {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  z-index: 10;
  background-color: rgba(255, 255, 255, 0.7);
  border: none;
  border-radius: 50%;
  width: 40px;
  height: 40px;
  cursor: pointer;
  display: flex; align-items: center; justify-content: center;
  transition: all 0.3s ease;
  backdrop-filter: blur(4px);
}
.nav-arrow:hover { background-color: rgba(255, 255, 255, 1); transform: translateY(-50%) scale(1.1); }
.nav-arrow.prev { left: 15px; }
.nav-arrow.next { right: 15px; }
.nav-arrow :deep(.base-icon) { font-size: 1.2rem; color: #333; }

/* --- SABİT BANNER (TERMOS) --- */
.static-banner {
  width: 100%;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
}

.banner-img {
  width: 100%;
  height: auto;
  display: block;
}

@media (max-width: 768px) {
  .slide-window { aspect-ratio: 16 / 8; }
}
</style>