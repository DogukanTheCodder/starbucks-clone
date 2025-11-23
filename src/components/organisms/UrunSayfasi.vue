<template>
  <div class="page-container">
    
    <div class="layout-wrapper">
      
      <div class="left-column">
        
        <div class="image-card">
           <img :src="resimYolu" alt="Ürün" class="main-img" />
        </div>

        <div class="thumb-card">
           <img :src="resimYolu" alt="Ürün Küçük" class="thumb-img selected" />
        </div>

      </div>

      <div class="details-card">
        
        <h1 class="product-title">Starbucks® Paslanmaz Çelik Şişe – Açık Mavi– 473 ml – 11167253</h1>
        <h2 class="brand-name">Starbucks®</h2>
        
        <div class="price">₺1.439,00</div>

        <div class="description">
          <p class="warning-text">Ürünlerin kullanım talimatları farklılık gösterebilmektedir. Lütfen ürünü kullanmadan önce, ürün içerisinde yer alan kullanım kılavuzunu okuyunuz.</p>
          
          <p class="small-desc">
            Şişe Menşei: Çin (Halk Cumhuriyeti) İthalatçı İsmi: SHAYA KAHVE SANAYİ VE TİCARET A.Ş. İthalatçı Ticari Unvanı: SHAYA KAHVE SANAYİ VE TİCARET A.Ş. İthalatçı Posta Adresi: Saray Mah. Site Yolu Sok. No:5/4 Anel Plaza, Zemin Kat 34768 Ümraniye İstanbul İthalatçı E-Posta Adresi: shayakahve@hs02.kep.tr Dikkat: Mikrodalga fırında kullanıma uygun değildir. Sıcak sıvıları taşırken her zaman dikkat ediniz. Gazlı içecekler için uygun değildir. Kapak sadece üründe kullanıma uygundur, farklı bir kapak kullanmayınız. Sıcak süt ürünlerini veya bebek mamalarını saklamayınız. Bakım ve Kullanım: Ürün sıcak ve soğuk içeceklerde kullanılabilir. Sadece elde yıkanır. Kullanımdan önce tüm parçaları ılık su ile temizleyiniz. Çamaşır suyuna ya da alkol içeren temizlik ürünleri ile temizlemeyiniz.
          </p>
        </div>

        <div class="actions-row">
          <div class="quantity-selector">
            <button @click="azalt" class="qty-btn">-</button>
            <span class="qty-val">{{ adet }}</span>
            <button @click="arttir" class="qty-btn">+</button>
          </div>
          <button class="add-to-cart-btn">Sepete Ekle</button>
          <button class="fav-btn">
            <i class="fa-regular fa-heart"></i>
          </button>
        </div>

        <div class="shipping-info">
          <i class="fa-solid fa-truck-fast"></i>
          <span>Kargo Bedava</span>
        </div>

      </div>

    </div>

  </div>
</template>

<script>
export default {
  data() {
    return {
      adet: 1,
      resimYolu: '/images/starbucks-plastik-sise-acik-mavi-473-m-4432-9.jpg'
    };
  },
  methods: {
    arttir() { this.adet++; },
    azalt() { if (this.adet > 1) this.adet--; }
  }
}
</script>

<style scoped>
/* SAYFA ARKAPLANI */
.page-container {
  display: flex;
  justify-content: center;
  padding: 60px 40px; /* Kenar boşlukları */
  background-color: #fcfcfc; 
  font-family: 'Inter', sans-serif;
  min-height: 100vh;
}

/* ANA YERLEŞİM */
.layout-wrapper {
  display: flex;
  align-items: flex-start; /* Yukarı hizalı */
  
  /* İŞTE BURASI: İki sütun arasındaki dev boşluk */
  gap: px; 
  
  max-width: 900px;
  width: 100%;
}

/* --- SOL SÜTUN --- */
.left-column {
  flex: 1; /* Kalan tüm boşluğu bu doldursun (Geniş alan) */
  display: flex;
  flex-direction: column;
  align-items: center;
}

/* Resim Kartı */
.image-card {
  background: white;
  padding: 0px;
  border-radius: 8px;
  border: 1px solid #f0f0f0;
  width: 40%;
  display: flex;
  justify-content: center;
  margin-bottom: 20px;
}

.main-img {
  width: 200%;
  max-width: 600px;
  height: auto;
  object-fit: contain;
}

.thumb-card {
  background: white;
  padding: 10px;
  border-radius: 8px;
  border: 1px solid #f0f0f0;
}

.thumb-img {
  width: 40px;
  height: auto;
  cursor: pointer;
}


/* --- SAĞ SÜTUN (DİKEY DİKDÖRTGEN GÖRÜNÜMÜ) --- */
.details-card {
  /* Genişliği sabitliyoruz ki dar ve uzun dursun */
  width: 400px; 
  flex-shrink: 0; /* Asla küçülmesin, 400px kalsın */
  
  background: white;
  padding: 20px;
  border-radius: 8px;
  border: 1px solid #f0f0f0;
  box-shadow: 0 4px 20px rgba(0,0,0,0.02);
}

/* Başlıklar */
.product-title {
  font-size: 20px; /* Biraz küçülttük ki kutuya sığsın */
  font-weight: 800;
  color: #000;
  margin-bottom: 5px;
  line-height: 1.4;
}

.brand-name {
  font-size: 13px;
  font-weight: 700;
  color: #000;
  margin-bottom: 20px;
}

.price {
  font-size: 24px;
  font-weight: 800;
  color: #000;
  margin-bottom: 30px;
}

.description {
  color: #666;
  font-size: 13px;
  line-height: 1.6;
  margin-bottom: 40px;
}

.warning-text { margin-bottom: 20px; color: #333; }
.small-desc { font-size: 12px; color: #777; text-align: left; }

/* Aksiyonlar */
.actions-row {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 30px;
}

.quantity-selector {
  display: flex;
  align-items: center;
  border: 1px solid #e6e6e6;
  border-radius: 30px;
  height: 48px;
}
.qty-btn { background: transparent; border: none; width: 35px; height: 100%; font-size: 18px; cursor: pointer; }
.qty-val { width: 30px; text-align: center; font-weight: 600; }

.add-to-cart-btn {
  background-color: #006241;
  color: white;
  border: none;
  height: 48px;
  padding: 0 20px;
  font-size: 14px;
  font-weight: 700;
  border-radius: 8px;
  cursor: pointer;
  flex: 1;
  transition: background 0.2s;
}
.add-to-cart-btn:hover { background-color: #004b32; }

.fav-btn {
  width: 48px;
  height: 48px;
  border: 1px solid #333;
  border-radius: 50%;
  background: white;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
}

.shipping-info {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 13px;
  color: #333;
  font-weight: 700;
}
</style>