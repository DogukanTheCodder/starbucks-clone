<template>
  <div class="section-container">
    
    <h2 class="section-title">Kasa Önü Fırsatlar</h2>

    <div class="product-grid">
      <ProductCard 
        v-for="(item, index) in products" 
        :key="index" 
        :product="item" 
      />
    </div>

  </div>
</template>

<script>
import ProductCard from '../molecules/ProductCard.vue';

export default {
  components: {
    ProductCard
  },
  data() {
    return {
      // Ürün Verileri (Senin verdiğin dosya isimleri)
      products: [
        {
          title: 'Starbucks® 100. Yıl Özel Seri Anahtarlık - Kırmızı',
          price: '₺359,00',
          image: '/images/starbucks-100.-yil-ozel-seri-anahtarli-e-4812.jpg'
        },
        {
          title: 'Starbucks® Anahtarlık - Altın Renkli Desenli',
          price: '₺239,00',
          image: '/images/starbucks-anahtarlik-altin-renkli-dese-9340f-.jpg'
        },
        {
          title: 'Starbucks® Anahtarlık - Parlak Sarı - 11151823',
          price: '₺419,00',
          image: '/images/starbucks-anahtarlik-parlak-sari-11151-8ea-8c.jpg'
        },
        {
          title: 'Starbucks® Anahtarlık - Lacivert - 11153452',
          price: '₺419,00',
          image: '/images/starbucks-anahtarlik-lacivert-11153452-1-4c56.jpg'
        }
      ]
    };
  }
}
</script>

<style scoped>
.section-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 40px 20px;
  font-family: 'Inter', sans-serif;
}

.section-title {
  font-size: 20px;
  font-weight: 700;
  color: #002d58; /* Koyu Lacivert Başlık */
  margin-bottom: 20px;
}

.product-grid {
  display: grid;
  /* 4 Sütunlu Grid, Mobilde 1, Tablette 2 sütuna düşer */
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
}
</style>aa