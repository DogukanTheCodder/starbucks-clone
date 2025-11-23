<template>
  <div class="footer-column">
    <h4 class="baslik">Bizi Takip Edin</h4>
    <ul class="social-list">
      <li><a href="#"><i class="fa-brands fa-facebook-f"></i> Facebook</a></li>
      <li><a href="#"><i class="fa-brands fa-instagram"></i> Instagram</a></li>
      <li><a href="#"><i class="fa-brands fa-youtube"></i> Youtube</a></li>
      <li><a href="#"><i class="fa-brands fa-x"></i> Twitter</a></li>
      <li><a href="#"><i class="fa-brands fa-tiktok"></i> TikTok</a></li>
    </ul>
  </div>
</template>

<style scoped>
.baslik { font-size: 16px; font-weight: 700; margin-bottom: 20px; color: #000; }
ul { list-style: none; padding: 0; margin: 0; }
li { margin-bottom: 12px; }
a { 
  text-decoration: none; color: #333; font-size: 14px; 
  display: flex; align-items: center; gap: 10px; 
}
a:hover { color: #00704A; }
/* İkonları siyah daire içine al */
a i {
  background: #000; color: #fff;
  width: 28px; height: 28px;
  border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  font-size: 14px;
}
</style>