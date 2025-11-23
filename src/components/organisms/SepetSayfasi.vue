<template>
  <div class="page-container">
    
    <div class="cart-wrapper">
      
      <div class="cart-items-section">
        
        <div class="cart-header">
          <h2 class="cart-title">Sepet ({{ totalItemsCount }})</h2>
          <button class="clear-cart-btn" @click="clearCart">
             Sepeti Temizle <i class="fa-solid fa-trash-can"></i>
          </button>
        </div>

        <div class="promo-container">
          <div class="promo-text">Tebrikler, Ücretsiz kargo hakkınız sepetinize uygulandı 👏</div>
          <div class="progress-bar"><div class="progress-fill" style="width: 100%"></div></div>
        </div>

        <div class="promo-container">
          <div class="promo-text">Tebrikler, ikram içecek kazandın! <span class="link">Detaylı Bilgi</span></div>
          <div class="progress-bar"><div class="progress-fill" style="width: 100%"></div></div>
        </div>

        <div v-for="(item, index) in cartItems" :key="item.id" class="cart-item-card">
          <div class="item-img-box">
            <img :src="item.image" :alt="item.title" />
          </div>
          
          <div class="item-details">
            <h3 class="item-name">{{ item.title }}</h3>
            <div class="item-code">Stok Kodu: {{ item.sku }}</div>
            
            <div class="item-bottom-row">
              
              <template v-if="item.qty === 1">
                <div class="qty-control">
                  <button class="icon-btn delete-inside" @click="removeItem(index)">
                    <i class="fa-regular fa-trash-can"></i>
                  </button>
                  <span class="qty-text">{{ item.qty }} adet</span>
                  <button class="icon-btn plus" @click="increaseQty(index)">
                    <i class="fa-solid fa-plus"></i>
                  </button>
                </div>
                <div class="item-price single-price">₺{{ formatPrice(item.price) }}</div>
              </template>


              <template v-else>
                <div class="qty-control">
                  <button class="icon-btn minus" @click="decreaseQty(index)">
                    <i class="fa-solid fa-minus"></i>
                  </button>
                  <span class="qty-text">{{ item.qty }} adet</span>
                  <button class="icon-btn plus" @click="increaseQty(index)">
                    <i class="fa-solid fa-plus"></i>
                  </button>
                </div>

                <button class="icon-btn trash-btn-outside" @click="removeItem(index)">
                   <i class="fa-regular fa-trash-can"></i>
                </button>

                <div class="unit-price-stack">
                    <span class="unit-label">Birim Fiyat</span>
                    <span class="unit-val">₺{{ formatPrice(item.price) }}</span>
                </div>

                <div class="item-total-price-large">₺{{ formatPrice(item.price * item.qty) }}</div>
              </template>

            </div>
          </div>
        </div>

        <div class="continue-link">
          <a href="#">Alışverişe Devam Et</a>
        </div>

      </div>

      <div class="summary-section">
        <div class="gray-summary-wrapper">
          <div class="white-summary-card">
            <h3 class="summary-title">Sipariş Özeti</h3>
            <hr class="divider" /> 
            <div class="summary-row">
              <span>Sepet Tutarı</span>
              <span class="val">₺{{ formatPrice(cartTotal) }}</span>
            </div>
            <hr class="divider" /> 
            <div class="summary-row">
              <span>Kargo Ücreti</span>
              <span class="val free">Ücretsiz</span>
            </div>
            <hr class="divider" /> 
            <div class="summary-row total">
              <span>Toplam Tutar</span>
              <span class="val">₺{{ formatPrice(cartTotal) }}</span>
            </div>
          </div>

          <button class="checkout-btn">Alışverişi Tamamla</button>

          <div class="white-gift-card">
            <div class="gift-content">
              <i class="fa-solid fa-gift gift-icon"></i>
              <span>Hediye Çeki Kullan</span>
            </div>
            <i class="fa-solid fa-chevron-right arrow-icon"></i>
          </div>
        </div>
      </div>

    </div>

  </div>
</template>

<script>
export default {
  data() {
    return {
      // DÜZELTİLDİ: Uygulama default olarak 1 ürün ile başlar
      cartItems: [
        {
          id: 1,
          title: 'Starbucks® Paslanmaz Çelik Şişe – Açık Mavi– 473 ml – 11167253',
          sku: '11167253',
          price: 1439.00,
          image: '/images/starbucks-plastik-sise-acik-mavi-473-m-4432-9.jpg',
          qty: 1 // Varsayılan adet 1
        }
      ]
    };
  },
  computed: {
    cartTotal() {
      // Toplam tutar
      return this.cartItems.reduce((total, item) => total + (item.price * item.qty), 0);
    },
    totalItemsCount() {
      // Sepet başlığındaki toplam adet (1 şişe bile olsa 1 yazar, 2 adet ise 2 yazar)
      return this.cartItems.reduce((count, item) => count + item.qty, 0);
    }
  },
  methods: {
    increaseQty(index) {
      this.cartItems[index].qty++;
    },
    decreaseQty(index) {
      if (this.cartItems[index].qty > 1) {
        this.cartItems[index].qty--;
      }
    },
    removeItem(index) {
      // Ürünü silince sepet boşalabilir, o yüzden splice kullanıyoruz
      this.cartItems.splice(index, 1);
    },
    clearCart() {
      // Sepeti boşaltınca boş ekran gelecek
      this.cartItems = [];
    },
    formatPrice(value) {
      return value.toLocaleString('tr-TR', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
    }
  }
}
</script>

<style scoped>
/* SAYFA GENELİ */
.page-container { display: flex; justify-content: center; padding: 50px 20px; background-color: #fff; font-family: 'Inter', sans-serif; min-height: 100vh; }
.cart-wrapper { display: flex; align-items: flex-start; gap: 40px; max-width: 1200px; width: 100%; }
.cart-items-section { flex: 1.6; }
.cart-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; }
.cart-title { font-size: 22px; font-weight: 800; color: #002d58; }
.clear-cart-btn { background: none; border: none; color: #e74c3c; font-weight: 600; font-size: 13px; cursor: pointer; }
.promo-container { margin-bottom: 20px; text-align: center; }
.promo-text { font-size: 13px; margin-bottom: 5px; color: #333; }
.promo-text .link { text-decoration: underline; cursor: pointer; }
.progress-bar { height: 10px; background-color: #e0e0e0; border-radius: 10px; overflow: hidden; }
.progress-fill { height: 100%; background-color: #006241; border-radius: 10px; }
.cart-item-card { background: white; border: 1px solid #e0e0e0; padding: 20px; display: flex; gap: 20px; border-radius: 8px; margin-bottom: 20px; }
.item-img-box img { width: 80px; height: auto; object-fit: contain; }
.item-details { flex: 1; }
.item-name { font-size: 14px; font-weight: 700; color: #333; margin-bottom: 5px; line-height: 1.4; }
.item-code { font-size: 12px; color: #777; margin-bottom: 20px; }
.item-bottom-row { display: flex; align-items: center; gap: 15px; height: 40px; }

/* ADET KONTROL KUTUSU */
.qty-control { display: flex; align-items: center; background-color: #f4f8fb; border-radius: 20px; padding: 5px 10px; gap: 10px; }
.icon-btn { border: none; background: transparent; cursor: pointer; display: flex; align-items: center; font-size: 14px; }
.icon-btn.plus, .icon-btn.minus { color: #333; font-size: 12px;}
.qty-text { font-size: 14px; font-weight: 700; color: #000; }
.delete-inside { color: #e74c3c; font-size: 14px; }
.trash-btn-outside { color: #e74c3c; background-color: #f4f8fb; width: 30px; height: 30px; border-radius: 50%; justify-content: center; } /* margin-right: auto kaldırıldı */

/* --- YENİ DÜZEN: BİRİM FİYAT ORTADA, TOPLAM SAĞDA --- */

.unit-price-stack {
  display: flex;
  flex-direction: column; 
  align-items: flex-end; /* İçindeki öğeleri sağa yasla */
  line-height: 1.1;
  text-align: right; 
  margin-left: auto;/* Sayaca yakın dursun diye margin-left: auto'yu kaldırdık */
}

/* Toplam Fiyatı En Sağa İtme */
.item-total-price-large {
  margin-left: auto; /* Bu özellik, yanındaki tüm boşluğu doldurur */
  font-size: 16px; 
  font-weight: 800; 
  color: #32a90e; 
}

/* Birim Fiyat Etiketi */
.unit-label {
  font-size: 13px;
  color: #999;
  font-weight: 500;
}

/* Birim Fiyat Değeri */
.unit-val {
  font-size: 14px;
  color: #999; 
  font-weight: 600;
  margin-top: 2px;
}

/* Tek Fiyat (qty=1) */
.item-price.single-price {
  margin-left: auto;
  font-size: 16px; 
  font-weight: 800; 
  color: #32a90e;
}
.continue-link { 
  text-align: right; 
  margin-top: 10px; /* Karttan 10px aşağı insin */
  margin-bottom: 25px;
}

/* SAĞ SÜTUN (SİPARİŞ ÖZETİ) */
.summary-section { flex: 1; max-width: 380px; }
.gray-summary-wrapper { background-color: #f7f7f7; padding: 20px; border-radius: 8px; display: flex; flex-direction: column; gap: 15px; }
.white-summary-card { background-color: #fff; padding: 20px 25px; border-radius: 6px; border: 1px solid #e5e5e5; box-shadow: none; }
.summary-title { font-size: 16px; font-weight: 800; margin-bottom: 15px; color: #002d58; }
.summary-row { display: flex; justify-content: space-between; align-items: center; font-size: 14px; color: #333; padding: 12px 0; }
.summary-row .val { font-weight: 700; }
.summary-row .val.free { color: #32a90e; }
.divider { border: 0; border-top: 1px solid #e6e6e6; margin: 0; }
.summary-row.total { font-size: 18px; font-weight: 800; color: #002d58; padding-top: 15px; padding-bottom: 0; }
.checkout-btn { width: 100%; background-color: #006241; color: white; border: none; padding: 15px; border-radius: 4px; font-weight: 700; font-size: 14px; cursor: pointer; }
.checkout-btn:hover { background-color: #004b32; }
.white-gift-card { background-color: #fff; padding: 15px 20px; border-radius: 6px; display: flex; justify-content: space-between; align-items: center; cursor: pointer; border: 1px solid #e5e5e5; box-shadow: none; }
.gift-content { display: flex; align-items: center; gap: 10px; font-size: 14px; font-weight: 600; color: #333; }
.gift-icon { color: #006241; font-size: 18px; }
.arrow-icon { font-size: 12px; color: #ccc; }
</style>