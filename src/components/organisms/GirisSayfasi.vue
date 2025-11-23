<template>
  <div class="page-container">
    
    <div class="login-wrapper">
      
      <div class="tabs">
        <div class="tab active">Giriş Yap</div>
        <div class="tab">Üye Ol</div>
      </div>

      <div class="smoke-box">
        <AuthInput placeholder="E-posta" type="text" />
        <AuthInput placeholder="Şifre" type="password" />
      </div>

      <div class="action-area">
        <AuthButton text="Giriş Yap" />
      </div>

      <div class="forgot-password">
        <a href="#">Şifremi Unuttum</a>
      </div>

    </div>

  </div>
</template>

<script>
import AuthInput from '../atoms/AuthInput.vue';
import AuthButton from '../atoms/AuthButton.vue';

export default {
  components: {
    AuthInput,
    AuthButton
  }
}
</script>

<style scoped>
/* Sayfa Genel Yapısı */
.page-container {
  display: flex;
  justify-content: center;
  align-items: center; /* Dikey ortalama */
  padding: 50px 20px;
  background-color: #fff; /* Sayfa arka planı beyaz olsun */
  min-height: 80vh;
}

/* İçeriği tutan ve genişliğini sınırlayan yapı */
.login-wrapper {
  width: 100%;
  max-width: 550px; /* Görseldeki gibi geniş bir alan */
}

/* --- SEKMELER --- */
.tabs {
  display: flex;
  border-bottom: 1px solid #e6e6e6;
  margin-bottom: 0; /* Gri kutuyla birleşik dursun diye boşluğu sıfırladık */
}

.tab {
  flex: 1;
  text-align: center;
  padding-bottom: 15px;
  font-size: 16px;
  font-weight: 600;
  color: #999;
  cursor: pointer;
  position: relative;
}

.tab.active {
  color: #1f1f1f;
  font-weight: 700;
}

/* Aktif tabın altındaki siyah çizgi */
.tab.active::after {
  content: '';
  position: absolute;
  bottom: -1px;
  left: 0;
  width: 100%;
  height: 2px;
  background-color: #002d58; /* Görseldeki lacivert/siyah ton */
}

/* --- DUMAN RENGİ KUTU (YENİ EKLENDİ) --- */
.smoke-box {
  background-color: #f7f9fa; /* İşte o duman rengi */
  padding: 30px; /* Inputlar kenarlara yapışmasın */
  border: 1px solid #eee; /* Çok hafif sınır çizgisi */
  /* Üst kenar çizgisini kaldırıyoruz çünkü tab çizgisiyle birleşsin */
  border-top: none; 
}

/* --- BUTON ALANI --- */
.action-area {
  margin-top: 20px; /* Gri kutudan uzaklaşsın */
}

/* --- ŞİFREMI UNUTTUM --- */
.forgot-password {
  text-align: right;
  margin-top: 15px;
}

.forgot-password a {
  text-decoration: none;
  color: #555;
  font-size: 14px;
  font-weight: 500;
  transition: color 0.2s;
}

.forgot-password a:hover {
  color: #00704A;
}
</style>