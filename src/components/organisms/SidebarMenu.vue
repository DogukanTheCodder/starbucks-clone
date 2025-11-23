<template>
  <div class="sidebar-container">
    
    <div class="sidebar-header">
      
      <div v-if="activeMenu === 'main'" class="logo-area">
        <img src="https://upload.wikimedia.org/wikipedia/en/thumb/d/d3/Starbucks_Corporation_Logo_2011.svg/1200px-Starbucks_Corporation_Logo_2011.svg.png" alt="Logo" class="menu-logo" />
      </div>

      <div v-else class="sub-header">
        <button @click="goBack" class="back-btn">
          <i class="fa-solid fa-arrow-left"></i>
        </button>
        <span class="sub-title">{{ activeMenuTitle }}</span>
      </div>

    </div>

    <ul class="menu-list">
      <li 
        v-for="(item, index) in currentList" 
        :key="index" 
        class="menu-item"
        @click="handleClick(item)"
        :data-tooltip="item.label" 
      >
        <span class="item-text">{{ item.label }}</span>
        
        <i 
          v-if="item.children && item.children.length > 0" 
          class="fa-solid fa-arrow-right item-icon"
        ></i>
      </li>
    </ul>

  </div>
</template>

<script>
export default {
  data() {
    return {
      activeMenu: 'main',
      activeMenuTitle: '',
      
      menuData: [
        { 
          id: 'kahve', label: 'Kahve', 
          children: [ { label: 'Çekirdek Kahve' }, { label: 'Kapsül' }, { label: 'VIA' } ]
        },
        { id: 'kupa', label: 'Kupa & Termos' }, 
        { label: 'Aksesuar' },
        { label: 'Demleme & Öğütme' },
        { label: 'Son Kalanlar' },
        { label: 'Kurumsal Satış' }
      ]
    };
  },
  computed: {
    currentList() {
      if (this.activeMenu === 'main') {
        return this.menuData;
      } else {
        const parentItem = this.menuData.find(item => item.id === this.activeMenu);
        return parentItem ? parentItem.children : [];
      }
    }
  },
  methods: {
    handleClick(item) {
      if (item.children && item.children.length > 0) {
        this.activeMenu = item.id;
        this.activeMenuTitle = item.label;
      } else {
        console.log("Sayfaya gidiliyor:", item.label);
      }
    },
    goBack() {
      this.activeMenu = 'main';
      this.activeMenuTitle = '';
    }
  }
}
</script>

<style scoped>
.sidebar-container {
  width: 100%;
  max-width: 400px; 
  height: 100vh;
  background-color: #fff;
  border-right: 1px solid #ddd; 
  display: flex;
  flex-direction: column;
  margin: 0 auto;
  box-shadow: 5px 0 15px rgba(0,0,0,0.05);
}

.sidebar-header {
  height: 70px;
  display: flex;
  align-items: center;
  padding: 0 20px;
  border-bottom: 1px solid #f1f1f1;
}

.logo-area { width: 100%; display: flex; justify-content: center; }
.menu-logo { height: 40px; object-fit: cover; object-position: top; }

.sub-header { display: flex; align-items: center; gap: 20px; width: 100%; }
.back-btn { background: none; border: none; font-size: 20px; cursor: pointer; padding: 0; color: #000; }
.sub-title { font-size: 18px; font-weight: 600; color: #000; }

.menu-list { list-style: none; padding: 0; margin: 0; }

/* SATIR YAPISI */
.menu-item {
  position: relative; /* Tooltip buna göre konumlanacak */
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px;
  border-bottom: 1px solid #f1f1f1;
  cursor: pointer;
  transition: background 0.2s;
}

.menu-item:hover {
  background-color: #f9f9f9; /* Hover Rengi */
}

.item-text { font-size: 15px; color: #333; font-weight: 400; }
.item-icon { color: #999; font-size: 14px; }

/* --- TOOLTIP (BALONCUK) --- */
.menu-item::after {
  content: attr(data-tooltip); /* HTML'deki data-tooltip verisini al */
  position: absolute;
  right: 60px; /* Sağdan biraz içeride dursun */
  top: 50%;
  transform: translateY(-50%);
  
  /* Görseldeki gibi beyaz kutu, gri çerçeve */
  background-color: #fff; 
  color: #333;
  border: 1px solid #ccc;
  padding: 6px 12px;
  border-radius: 4px;
  font-size: 13px;
  white-space: nowrap;
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);
  z-index: 100;

  /* BAŞLANGIÇTA GİZLİ */
  opacity: 0;
  visibility: hidden;

  /* ANIMASYON: 2s GECİKME (delay) */
  transition: opacity 0.3s ease 2s, visibility 0.3s ease 2s;
}

/* --- FARE ÜZERİNE GELİNCE (HOVER) --- */
.menu-item:hover::after {
  opacity: 1;
  visibility: visible;
}
</style>