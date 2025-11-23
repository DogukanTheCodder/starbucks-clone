<template>
  <button class="flat-green-btn">
    {{ metin }}
  </button>
</template>

<script>
export default {
  props: ['metin']
}
</script>

<style scoped>
.flat-green-btn {
  background-color: #00704A; /* Starbucks Yeşili */
  color: white;
  border: none;
  padding: 10px 20px;
  font-weight: 700;
  font-size: 13px;
  cursor: pointer;
  transition: background 0.3s;
}
.flat-green-btn:hover { background-color: #00583a; }
</style>
/*bilgi toplum hizmetleri*/