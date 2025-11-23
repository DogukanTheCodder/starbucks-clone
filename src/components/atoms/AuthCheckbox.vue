<template>
  <label class="checkbox-container">
    <input type="checkbox" />
    <span class="checkmark"></span>
    <span class="text">{{ text }}</span>
  </label>
</template>

<script>
export default {
  props: ['text']
}
</script>

<style scoped>
.checkbox-container {
  display: flex;
  align-items: center;
  position: relative;
  padding-left: 35px; /* Kutunun ve boşluğun toplam genişliği */
  margin-bottom: 12px;
  cursor: pointer;
  font-size: 13px;
  color: #444;
  user-select: none;
  font-weight: 500;
  text-align: left;
}

/* Varsayılan input'u gizle */
.checkbox-container input {
  position: absolute;
  opacity: 0;
  cursor: pointer;
  height: 0;
  width: 0;
}

/* KUTUNUN KENDİSİ */
.checkmark {
  position: absolute;
  top: 0;
  left: 0;
  height: 20px;
  width: 20px;
  background-color: #fff; /* İçi hep beyaz */
  border: 1px solid #ccc; /* Varsayılan ince gri çerçeve */
  border-radius: 4px;
  transition: all 0.2s;
  box-sizing: border-box; /* Çerçeve kalınlaşınca boyut değişmesin */
}

/* --- SEÇİLİNCEKİ DURUM (Kritik Yer Burası) --- */
.checkbox-container input:checked ~ .checkmark {
  background-color: #fff; /* Arka plan hala BEYAZ */
  border: 2px solid #00704A; /* Çerçeve kalınlaşsın ve MAVİ olsun */
}

/* --- TİK İŞARETİ --- */
.checkmark:after {
  content: "";
  position: absolute;
  display: none;
}

/* Seçilince tiki göster */
.checkbox-container input:checked ~ .checkmark:after {
  display: block;
}

/* Tikin Şekli ve Rengi */
.checkbox-container .checkmark:after {
  left: 5px;
  top: 1px;
  width: 5px;
  height: 10px;
  border: solid #00704A; /* Tik rengi de aynı MAVİ */
  border-width: 0 2px 2px 0; /* Tikin kalınlığı */
  transform: rotate(45deg);
}
</style>