<template>
  <div class="tum-header">
    <div class="yesil-serit">
      <img src="https://static.ticimax.cloud/56041/uploads/editoruploads/sbx-22136-e-comm-web-banner-1920x80-1.gif" alt="Kampanya Banner" />
    </div>

    <div class="alt-header">
      
      <div class="sol">
        <div class="hamburger-menu">
          <i class="fa-solid fa-bars"></i>
          <span>Menu</span>
        </div>
        <img src="https://upload.wikimedia.org/wikipedia/en/thumb/d/d3/Starbucks_Corporation_Logo_2011.svg/150px-Starbucks_Corporation_Logo_2011.svg.png" class="logo" />
      </div>

      <SearchBar />

      <div class="sag">
        
        <div class="dropdown-wrapper">
          <div class="link">
            <i class="fa-regular fa-user"></i> Üye Girişi
          </div>

          <div class="dropdown-menu">
            <div class="arrow-up"></div> <button class="drop-item">Giriş Yap</button>
            <button class="drop-item">Üye Ol</button>
          </div>
        </div>

        <div class="link"><i class="fa-regular fa-heart"></i> Favorilerim</div>
        
        <SepetButton />
      </div>

    </div>
  </div>
</template>

<script>
import SearchBar from '../molecules/SearchBar.vue';
import SepetButton from '../atoms/SepetButton.vue';

export default {
  components: {
    SearchBar,
    SepetButton
  }
}
</script>

<style scoped>
.tum-header { 
  font-family: 'Helvetica', sans-serif; 
  background: white; 
}

/* Banner Ayarları */
.yesil-serit { 
  background: #006241; 
  text-align: center;
  line-height: 0; 
}

.yesil-serit img {
  width: 100%;       
  height: auto;      
  max-height: 80px;  
  object-fit: cover;
}

.alt-header { 
  display: flex; 
  justify-content: space-between; 
  align-items: center; 
  padding: 15px 40px; 
  border-bottom: 1px solid #ddd;
  position: relative; /* Dropdown z-index için */
  z-index: 500;
}

.sol, .sag { display: flex; align-items: center; gap: 20px; }

.hamburger-menu { 
  display: flex; 
  flex-direction: column; 
  align-items: center; 
  font-size: 11px; 
  cursor: pointer; 
  color: #333;
}
.hamburger-menu i { font-size: 20px; margin-bottom: 3px;}

.logo { height: 50px; }

/* MEVCUT LINK STİLİ (Aynen Korundu) */
.link { 
  display: flex; 
  align-items: center; 
  gap: 5px; 
  font-weight: 600; 
  cursor: pointer; 
  font-size: 14px;
  transition: color 0.2s;
}
.link:hover { color: #008248; }

/* --- YENİ EKLENEN DROPDOWN STİLLERİ --- */

/* Kapsayıcı */
.dropdown-wrapper {
  position: relative; /* Menüyü buna göre hizalayacağız */
  padding-bottom: 10px; /* Hover alanını genişletmek için */
  margin-bottom: -10px; 
  display: flex;
  align-items: center;
}

/* Hover Olunca Menüyü Göster */
.dropdown-wrapper:hover .dropdown-menu {
  display: flex;
  opacity: 1;
  visibility: visible;
}

/* Menü Kutusu */
.dropdown-menu {
  /* Başlangıçta Gizli */
  display: none;
  opacity: 0;
  visibility: hidden;
  
  flex-direction: column;
  gap: 8px;
  
  position: absolute;
  top: 100%; /* Yazının tam altı */
  left: 50%;
  transform: translateX(-50%); /* Ortala */
  
  background-color: #fff;
  padding: 15px;
  border-radius: 8px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.15); /* Gölge */
  min-width: 160px;
  z-index: 999;
  
  transition: opacity 0.2s ease;
}

/* Üstteki Üçgen Ok */
.arrow-up {
  position: absolute;
  top: -6px;
  left: 50%;
  transform: translateX(-50%);
  width: 0; 
  height: 0; 
  border-left: 6px solid transparent;
  border-right: 6px solid transparent;
  border-bottom: 6px solid #fff;
}

/* Menü Butonları */
.drop-item {
  width: 100%;
  padding: 10px 0;
  border: 1px solid #ccc; /* İnce gri çerçeve */
  border-radius: 4px;
  background-color: #fff;
  color: #333;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.2s ease;
}

/* Buton Hover Efekti (Starbucks Yeşili) */
.drop-item:hover {
  background-color: #00704A;
  color: #fff;
  border-color: #00704A;
}
</style>