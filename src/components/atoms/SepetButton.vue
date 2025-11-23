<template>
  <button class="yesil-buton">
    <i class="fa-solid fa-bag-shopping"></i> Sepetim (0)
  </button>
</template>

<style scoped>
.yesil-buton {
  background-color: #00704A; /* Orijinal Starbucks Yeşili */
  color: white;
  border: none;
  border-radius: 50px; /* Kenarları tam oval yapar */
  padding: 10px 24px;  /* Biraz daha dolgun görünmesi için */
  font-weight: 700;    /* Yazı kalınlığı */
  font-size: 14px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;            /* İkon ile yazı arası boşluk */
  transition: background-color 0.3s;
}

.yesil-buton:hover {
  background-color: #00583a; /* Üzerine gelince hafif koyulaşma efekti */
}
</style>