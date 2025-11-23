<template>
  <footer class="tum-footer">
    
    <div class="footer-wrapper">

      <div class="ust-grid">
        
        <div class="sutun sol-sutun-ozel">
          <FooterLinkList 
            baslik="Kullanım Koşulları ve Sözleşmeler" 
            :linkler="['Çerez Aydınlatma Metni', 'İnternet Sitesi Ziyaretçi Aydınlatma Metni', 'İade Şartları Hakkında Bilgilendirme']"
          />
        </div>

        <div class="sutun orta-sutun-ozel">
          <FooterLinkList 
            baslik="Müşteri Hizmetleri" 
            :linkler="['Sipariş Takip', 'Bize Ulaşın', 'Sıkça Sorulan Sorular']"
          />
          <div class="iletisim">
            <p class="tel">0850 800 0 729</p>
            <p class="mail">info@shayakahve.com.tr</p>
            <p class="not">Resmi tatiller hariç hafta içi<br>09:00 - 18:00 saatleri arası</p>
          </div>
        </div>

        <div class="sutun sag-sutun-ozel">
          <FooterSocialList />
        </div>
      </div>

      <div class="cizgi"></div>

      <div class="alt-bolum">
        <div class="alt-blok-hizalama">
          
          <div class="alt-satir-bir">
            <span class="copyright">2022 Copyright © Tüm hakları saklıdır.</span>
            <a href="#">İşlem Rehberi</a>
            <a href="#">Çerez Tercihleri</a>
            <img src="/images/footer-certs.png" class="visa-resmi" alt="Sertifikalar" />
          </div>

          <div class="alt-satir-iki">
            <FlatGreenButton metin="Bilgi Toplum Hizmetleri" />
          </div>

        </div>
      </div>

    </div>

    <ScrollTopButton />

  </footer>
</template>

<script>
import FooterLinkList from '../molecules/FooterLinkList.vue';
import FooterSocialList from '../molecules/FooterSocialList.vue';
import FlatGreenButton from '../atoms/FlatGreenButton.vue';
import ScrollTopButton from '../atoms/ScrollTopButton.vue';

export default {
  components: {
    FooterLinkList,
    FooterSocialList,
    FlatGreenButton,
    ScrollTopButton
  }
}
</script>

<style scoped>
.tum-footer {
  width: 100%;
  background: #fff;
  color: #000;
  padding: 60px 0;
  font-family: 'Inter', sans-serif;
}

.footer-wrapper {
  max-width: 1300px; /* Genişliği biraz artırdım ki öteleme payı olsun */
  margin: 0 auto;
  padding: 0 20px;
}

/* --- GRID VE ÖTELEME AYARLARI --- */
.ust-grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr; /* 3 Eşit Parça */
  margin-bottom: 40px;
}

/* 1. Sütun: Soldan 80px boşluk vererek içeri ittik */
.sol-sutun-ozel {
  padding-left: 80px; 
}

/* 2. Sütun: Tam ortada, içeriği de ortalar ama text sola yaslı kalır */
.orta-sutun-ozel {
  /* İçeriği kendi alanında ortalamak için margin auto verebiliriz 
     ama grid zaten ortalıyor. Sadece padding'i sıfırlıyoruz. */
  padding-left: 180px; /* Hafif bir ayar */
}

/* 3. Sütun: Sağdan 80px boşluk vererek içeri ittik */
.sag-sutun-ozel {
  display: flex;
  justify-content: flex-end; /* İkonları sağa yasla */
  padding-right: 80px;       /* Ama genel kutuyu sola it */
}

/* --- TELEFON NUMARASI FONTI DÜZELTME --- */
.iletisim .tel { 
  font-size: 14px;  /* Diğer yazılarla aynı boyut */
  font-weight: 400; /* Kalınlığı kaldırdık (Normal) */
  margin-bottom: 5px; 
  color: #333;      /* Standart siyah/gri */
  letter-spacing: normal;
}

.iletisim .mail { font-size: 14px; margin-bottom: 15px; }
.iletisim .not { font-size: 13px; line-height: 1.5; color: #444; }

/* ÇİZGİ */
.cizgi {
  border-top: 1px solid #e1e1e1;
  width: 100%;
  margin-bottom: 30px;
}

/* ALT BÖLÜM */
.alt-bolum { display: flex; justify-content: center; }
.alt-blok-hizalama { display: flex; flex-direction: column; align-items: flex-start; gap: 15px; }

.alt-satir-bir { display: flex; align-items: center; gap: 20px; flex-wrap: wrap; }
.copyright { font-size: 13px; color: #000; font-weight: 500; }
.alt-satir-bir a { text-decoration: none; color: #000; font-weight: 700; font-size: 13px; }

.visa-resmi {
  height: 30px;
  filter: grayscale(100%);
  opacity: 0.6;
  margin-left: 5px;
}

:deep(.baslik) { font-size: 16px !important; font-weight: 700 !important; margin-bottom: 25px !important; }
:deep(li) { margin-bottom: 10px !important; }
:deep(a) { color: #111 !important; }
</style>