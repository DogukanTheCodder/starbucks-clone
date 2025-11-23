<template>
  <div class="product-wrapper">
    
    <div class="card">
      
      <span class="badge">Fırsat Ürün</span>
      
      <div class="image-container">
        <img :src="product.image" :alt="product.title" />
      </div>

      <div class="info">
        <h3 class="title">{{ product.title }}</h3>
        <div class="price">{{ product.price }}</div>
      </div>
      
    </div> 

    <button class="add-btn">Sepete Ekle</button>

  </div>
</template>

<script>
export default {
  props: {
    product: Object
  }
}
</script>

<style scoped>
/* Kapsayıcı: Grid hücresini tamamen doldurur */
.product-wrapper {
  display: flex;
  flex-direction: column;
  height: 100%; 
}

/* --- BEYAZ KART --- */
.card {
  background: #fff;
  border: 1px solid #f1f1f1;
  border-radius: 8px;
  padding: 15px;
  position: relative;
  
  /* ESNEK YAPI: İçindekileri yaymak için */
  display: flex;
  flex-direction: column;
  
  /* Kalan tüm boşluğu doldursun (Butonu aşağı iter) */
  flex: 1; 
  
  /* Buton ile arasında boşluk */
  margin-bottom: 15px;
  
  transition: box-shadow 0.2s;
}

.card:hover {
  box-shadow: 0 5px 15px rgba(0,0,0,0.05);
}

/* Etiket */
.badge {
  position: absolute;
  top: 15px;
  left: 0;
  background-color: #006241;
  color: white;
  font-size: 11px;
  font-weight: 700;
  padding: 4px 10px;
  border-top-right-radius: 4px;
  border-bottom-right-radius: 4px;
  z-index: 2;
}

/* Resim Alanı */
.image-container {
  display: flex;
  justify-content: center;
  align-items: center; /* Dikey ortalama */
  padding: 20px 0;
  
  /* Resim alanına sabit/minimum bir yükseklik verelim ki hizalar şaşmasın */
  min-height: 200px; 
}

.image-container img {
  width: 100%;
  max-width: 140px; /* Resim boyutunu biraz büyüttük */
  max-height: 180px;
  object-fit: contain;
}

/* --- BİLGİ ALANI (SİHİRLİ KISIM) --- */
.info {
  /* Üstteki boşluğu doldurarak kendini en alta iter */
  margin-top: auto; 
  width: 100%;
}

.title {
  font-size: 13px;
  font-weight: 400;
  color: #444;
  margin-bottom: 15px;
  line-height: 1.4;
  
  /* Başlıkları 2 satıra sabitleyelim */
  display: -webkit-box;
  -webkit-line-lamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  height: 36px; /* Sabit yükseklik */
}

.price {
  font-size: 16px;
  font-weight: 700;
  color: #002d58;
}

/* --- BUTON --- */
.add-btn {
  width: 100%;
  background-color: #006241;
  color: white;
  border: none;
  padding: 12px;
  border-radius: 4px;
  font-weight: 700;
  font-size: 13px;
  cursor: pointer;
  transition: background 0.2s;
}

.add-btn:hover {
  background-color: #004b32;
}
</style>