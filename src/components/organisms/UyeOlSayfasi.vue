<template>
  <div class="page-container">
    
    <div class="login-wrapper">
      
      <div class="tabs">
        <div class="tab">Giriş Yap</div>
        <div class="tab active">Üye Ol</div>
      </div>

      <div class="smoke-box">
        
        <AuthInput placeholder="Adınız" type="text" />
        <AuthInput placeholder="Soyadınız" type="text" />
        <AuthInput placeholder="E-posta" type="text" />
        <AuthInput placeholder="Şifre" type="password" />
        
        <AuthInput placeholder="gg.aa.yyyy" type="date" />

        <AuthInput 
          placeholder="501 234 56 78" 
          type="text" 
          isPhone 
        />

        <div class="checkbox-area">
          <AuthCheckbox text="Kampanya, duyuru, bilgilendirmelerden e-posta ile haberdar olmak istiyorum." />
          <AuthCheckbox text="Kampanya, duyuru, bilgilendirmelerden sms ile haberdar olmak istiyorum." />
          <AuthCheckbox text="Üyelik Koşullarını kabul ediyorum." />
        </div>

      </div> <div class="action-area">
        <AuthButton text="Üye Ol" />
      </div>

    </div>

  </div>
</template>

<script>
import AuthInput from '../atoms/AuthInput.vue';
import AuthButton from '../atoms/AuthButton.vue';
import AuthCheckbox from '../atoms/AuthCheckbox.vue';

export default {
  components: {
    AuthInput,
    AuthButton,
    AuthCheckbox
  }
}
</script>

<style scoped>
/* Sayfa Genel Yapısı */
.page-container {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 50px 20px;
  background-color: #fff;
  min-height: 80vh;
}

.login-wrapper {
  width: 100%;
  max-width: 550px;
}

/* TABS */
.tabs {
  display: flex;
  border-bottom: 1px solid #e6e6e6;
  margin-bottom: 0;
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

.tab.active::after {
  content: '';
  position: absolute;
  bottom: -1px;
  left: 0;
  width: 100%;
  height: 2px;
  background-color: #002d58;
}

/* DUMAN RENGİ KUTU */
.smoke-box {
  background-color: #f7f9fa; /* Gri Arka Plan */
  padding: 30px;
  border: 1px solid #eee;
  border-top: none;
}

/* CHECKBOX ALANI */
.checkbox-area {
  margin-top: 25px; /* Inputlardan biraz ayrıl */
  padding-top: 10px;
}

/* BUTON ALANI */
.action-area {
  margin-top: 20px;
}
</style>