<template>
  <div class="arama-kutusu">
    <input type="text" placeholder="Arama" />
    <i class="fa-solid fa-magnifying-glass ikon"></i>
  </div>
</template>

<style scoped>
.arama-kutusu {
  position: relative;
  width: 300px;
  border-bottom: 1px solid #ccc; /* Sadece alt çizgi */
}
input {
  width: 100%;
  border: none;
  padding: 8px;
  outline: none;
}
.ikon {
  position: absolute;
  right: 0;
  top: 8px;
  color: #555;
}
</style>