<template>
  <div class="odev-paneli">
    <div class="sidebar">
      <h3>Bileşen Kataloğu</h3>
      <p class="bilgi">Görüntülemek istediğiniz parçayı seçin:</p>
      <ul>
        <li :class="{ secili: aktifBilesen === 'HeaderOrg' }" @click="aktifBilesen = 'HeaderOrg'">
          1. Header (Üst Menü)
        </li>
        <li :class="{ secili: aktifBilesen === 'FooterOrg' }" @click="aktifBilesen = 'FooterOrg'">
          2. Footer (Alt Bilgi)
        </li>
        <li :class="{ secili: aktifBilesen === 'GirisSayfasi' }" @click="aktifBilesen = 'GirisSayfasi'">
          3. Giriş Yap Sayfası
        </li>
        <li :class="{ secili: aktifBilesen === 'UyeOlSayfasi' }" @click="aktifBilesen = 'UyeOlSayfasi'">
          4. Üye Ol Sayfası
        </li>
        <li :class="{ secili: aktifBilesen === 'UrunSayfasi' }" @click="aktifBilesen = 'UrunSayfasi'">
        5. Ürün Sayfası
        </li>
        <li :class="{ secili: aktifBilesen === 'SepetSayfasi' }" @click="aktifBilesen = 'SepetSayfasi'">
        6. Sepet Sayfası
        </li>
        <li :class="{ secili: aktifBilesen === 'KasaOnu' }" @click="aktifBilesen = 'KasaOnu'">
        7. Kasa Önü Fırsatlar
        </li>
        <li :class="{ secili: aktifBilesen === 'HeroSlider' }" @click="aktifBilesen = 'HeroSlider'">
        8. Slider (Ana Sayfa)
        </li>
        <li :class="{ secili: aktifBilesen === 'KampanyaSlider' }" @click="aktifBilesen = 'KampanyaSlider'">
        9. Kampanyalar (Slider)
        </li>
        <li :class="{ secili: aktifBilesen === 'SidebarMenu' }" @click="aktifBilesen = 'SidebarMenu'">
        10. Sidebar Menü (Modal)
        </li>
      
      </ul>
    </div>

    <div class="preview-alani">
      <div v-if="!aktifBilesen" class="bos-uyari">
        <p>👈 Sol menüden bir bileşen seçiniz.</p>
      </div>
      <component :is="aktifBilesen"></component>
    </div>
  </div>
</template>

<script>
import HeaderOrg from './components/organisms/HeaderOrg.vue';
import FooterOrg from './components/organisms/FooterOrg.vue';
import GirisSayfasi from './components/organisms/GirisSayfasi.vue';
import UyeOlSayfasi from './components/organisms/UyeOlSayfasi.vue'; // Import Et
import UrunSayfasi from './components/organisms/UrunSayfasi.vue';
import SepetSayfasi from './components/organisms/SepetSayfasi.vue';
import KasaOnu from './components/organisms/KasaOnu.vue';
import HeroSlider from './components/organisms/HeroSlider.vue';
import KampanyaSlider from './components/organisms/KampanyaSlider.vue';
import SidebarMenu from './components/organisms/SidebarMenu.vue';

export default {
  components: {
    HeaderOrg,
    FooterOrg,
    GirisSayfasi,
    UyeOlSayfasi, // Kaydet
    UrunSayfasi, // Ekle
    SepetSayfasi, // Ekle
    KasaOnu, // Ekle
    HeroSlider,
    KampanyaSlider, // Yeni eklediğimiz
    SidebarMenu // Ekle
  },
  data() {
    return {
      aktifBilesen: null
    };
  }
};
</script>

<style>
body { margin: 0; font-family: 'Segoe UI', sans-serif; background: #f4f4f4; }
.odev-paneli { display: flex; height: 100vh; }
.sidebar { width: 260px; background: #2c3e50; color: white; padding: 20px; display: flex; flex-direction: column; }
.sidebar h3 { margin-top: 0; color: #42b983; }
.bilgi { font-size: 12px; color: #bbb; margin-bottom: 15px; }
.sidebar ul { list-style: none; padding: 0; }
.sidebar li { cursor: pointer; padding: 12px; border-bottom: 1px solid #34495e; transition: background 0.3s; font-size: 14px; }
.sidebar li:hover { background: #3e5871; }
.sidebar li.secili { background: #42b983; color: white; font-weight: bold; }
.preview-alani { flex: 1; background: #fff; overflow: auto; }
.bos-uyari { display: flex; align-items: center; justify-content: center; height: 100%; font-size: 18px; color: #7f8c8d; }
</style>