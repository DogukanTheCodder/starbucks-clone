<template>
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
          <img :src="slide.mainImage" :alt="`Slide ${slide.id}`" class="slide-image" />
        </div>
      </div>

      <button @click="manualNext" class="nav-arrow next">
        <BaseIcon name="chevron-right" />
      </button>
    </div>

    <div class="thumbnail-nav">
      <button
        v-for="(slide, index) in slides"
        :key="`thumb-${slide.id}`"
        class="thumb-item"
        :class="{ active: index === activeSlide }"
        @click="manualGoTo(index)"
      >
        <img :src="slide.thumbnailImage" :alt="`Thumb ${slide.id}`" class="thumb-image" />
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
// BaseIcon bileşenini import ediyoruz (yolunu projene göre ayarla)
import BaseIcon from '../atoms/BaseIcon.vue';

// --- GÖRSELLER ---
// Slider'da kullanılacak görsellerin listesi
const slides = ref([
  { id: 1, mainImage: '/images/slider-1-sonbahar.jpg', thumbnailImage: '/images/thumb-1.jpg' },
  { id: 2, mainImage: '/images/slider-2-kampanya.jpg', thumbnailImage: '/images/thumb-2.jpg' },
  { id: 3, mainImage: '/images/slider-3-kahvekeyfi.jpg', thumbnailImage: '/images/thumb-3.jpg' },
  { id: 4, mainImage: '/images/slider-4-reserve.jpg', thumbnailImage: '/images/thumb-4.jpg' },
  { id: 5, mainImage: '/images/slider-5-kahveyolculugu.jpg', thumbnailImage: '/images/thumb-5.jpg' },
]);

// --- AYARLAR ---
// Otomatik geçiş süresi (milisaniye cinsinden)
const SLIDE_DURATION = 2500; 

// --- STATE (DURUM) ---
// Aktif olan slaytın indeksi
const activeSlide = ref(0);
// Otomatik oynatma interval'ini tutacak değişken
let autoPlayInterval = null;

// --- MANTIK ---

// Bir sonraki slayta geç
const nextSlide = () => {
  // Modülo operatörü (%) ile döngüsel geçişi sağlıyoruz.
  // Son slayttan sonra başa dönmeyi garanti eder.
  activeSlide.value = (activeSlide.value + 1) % slides.value.length;
};

// Bir önceki slayta geç
const prevSlide = () => {
  // İlk slayttaysak (index 0), son slayta (length - 1) git.
  // Değilse bir önceki slayta git.
  activeSlide.value = activeSlide.value === 0 
    ? slides.value.length - 1 
    : activeSlide.value - 1;
};

// Manuel olarak sonraki slayta geç (Otomatik oynatmayı sıfırlar)
const manualNext = () => {
  stopAutoPlay();
  nextSlide();
  startAutoPlay();
};

// Manuel olarak önceki slayta geç (Otomatik oynatmayı sıfırlar)
const manualPrev = () => {
  stopAutoPlay();
  prevSlide();
  startAutoPlay();
};

// Belirli bir slayta git (Thumbnail'e tıklanınca)
const manualGoTo = (index) => {
  stopAutoPlay();
  activeSlide.value = index;
  startAutoPlay();
};

// Otomatik oynatmayı başlat
const startAutoPlay = () => {
  // Zaten çalışıyorsa tekrar başlatma
  if (autoPlayInterval) return;
  autoPlayInterval = setInterval(nextSlide, SLIDE_DURATION);
};

// Otomatik oynatmayı durdur
const stopAutoPlay = () => {
  // Interval varsa temizle
  if (autoPlayInterval) {
    clearInterval(autoPlayInterval);
    autoPlayInterval = null;
  }
};

// --- LIFECYCLE HOOKS (YAŞAM DÖNGÜSÜ KANCALARI) ---
// Bileşen DOM'a eklendiğinde otomatik oynatmayı başlat
onMounted(() => {
  startAutoPlay();
});

// Bileşen DOM'dan kaldırıldığında interval'i temizle (Performans için önemli)
onUnmounted(() => {
  stopAutoPlay();
});
</script>

<style scoped>
/* --- GENEL DÜZEN --- */
.slider-container {
  position: relative;
  width: 100%;
  max-width: 1200px;
  margin: 2rem auto;
  padding: 0 1rem;
}

/* --- SLAYT PENCERESİ (ÇERÇEVE) --- */
.slide-window {
  position: relative;
  width: 100%;
  /* Starbucks bannerlarına uygun geniş/ince oran */
  aspect-ratio: 16 / 6; 
  overflow: hidden; /* Taşmaları kesinlikle gizle */
  border-radius: 16px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
  background-color: #f4f4f4; /* Resim yüklenirken gri görünür */
}

/* --- SLAYT ŞERİDİ (TRACK) --- */
.slides-track {
  display: flex;
  width: 100%;
  height: 100%;
  transition: transform 1.5s ease-in-out;
}

/* --- TEKİL SLAYT ÖĞESİ (DÜZELTİLEN KISIM) --- */
.slide-item {
  /* Bu ayarlar resmin taşmasını engeller */
  width: 100%;       
  min-width: 100%;   
  flex: 0 0 100%;    /* Asla küçülme, asla büyüme, tam %100 yer kapla */
  height: 100%;
  position: relative;
}

/* --- ANA GÖRSEL --- */
.slide-image {
  width: 100%;
  height: 100%;
  /* 'cover': Resmi keserek kutuyu doldurur (Boşluk kalmaz) */
  /* 'contain': Resmin tamamını gösterir (Kenarlarda boşluk kalabilir) */
  object-fit: cover; 
  display: block;
}

/* --- OK BUTONLARI --- */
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
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  backdrop-filter: blur(4px);
}

.nav-arrow:hover {
  background-color: rgba(255, 255, 255, 1);
  transform: translateY(-50%) scale(1.1);
}

.nav-arrow.prev { left: 15px; }
.nav-arrow.next { right: 15px; }

.nav-arrow :deep(.base-icon) {
  font-size: 1.2rem;
  color: #333;
}

/* --- THUMBNAIL NAVİGASYONU --- */
.thumbnail-nav {
  display: flex;
  justify-content: center;
  gap: 15px; /* Thumbnailler arası boşluk */
  margin-top: 25px;
  padding-bottom: 20px; /* Gölgenin kesilmemesi için alt boşluk */
}

/* --- THUMBNAIL KUTUSU (Dış) --- */
.thumb-item {
  position: relative;
  width: 90px;  /* Genişlik */
  height: 55px; /* Yükseklik */
  border: none;
  padding: 0;
  cursor: pointer;
  background: transparent;
  transition: transform 0.3s cubic-bezier(0.25, 0.8, 0.25, 1); /* Yumuşak büyüme efekti */
  z-index: 1;
}

/* --- THUMBNAIL İÇİ (Resim ve Çerçeve) --- */
.thumb-inner {
  width: 100%;
  height: 100%;
  border-radius: 8px; /* Köşeleri yumuşat */
  overflow: hidden;
  opacity: 0.5; /* Pasifken soluk olsun */
  
  /* Varsayılan çerçeve (Şeffaf - yer kaplasın diye) */
  border: 3px solid transparent; 
  box-sizing: border-box;
  
  transition: all 0.3s ease;
}

/* --- RESİM --- */
.thumb-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  border-radius: 5px; /* İç resim de hafif oval olsun */
}

/* --- HOVER DURUMU (Üzerine gelince) --- */
.thumb-item:hover .thumb-inner {
  opacity: 0.8;
}

/* --- AKTİF DURUM (Seçili Olan) --- */
.thumb-item.active {
  transform: scale(1.2); /* Kutuyu %20 büyüt */
  z-index: 2; /* Diğerlerinin üzerine çıksın */
}

.thumb-item.active .thumb-inner {
  opacity: 1; /* Tam parlak */
  border-color: #ffffff; /* BEYAZ ÇERÇEVE */
  
  /* GÖLGE EFEKTİ (Pop-up hissi verir) */
  box-shadow: 0 8px 15px rgba(0, 0, 0, 0.3); 
}

/* --- MOBİL AYARLARI --- */
@media (max-width: 768px) {
  .slide-window { aspect-ratio: 16 / 9; }
  .nav-arrow { width: 36px; height: 36px; }
  
  /* Mobilde thumbnailler daha küçük olsun */
  .thumbnail-nav { 
    gap: 10px; 
    overflow-x: auto; 
    justify-content: flex-start; 
    padding-left: 10px;
  }
  .thumb-item { width: 70px; height: 45px; flex-shrink: 0; }
}
</style>