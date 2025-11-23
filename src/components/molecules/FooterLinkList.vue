<template>
  <div class="footer-column">
    <h4 class="baslik">{{ baslik }}</h4>
    <ul>
      <li v-for="(link, index) in linkler" :key="index">
        <a href="#">{{ link }}</a>
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  props: {
    baslik: String,
    linkler: Array
  }
}
</script>

<style scoped>
.baslik { font-size: 16px; font-weight: 700; margin-bottom: 20px; color: #000; }
ul { list-style: none; padding: 0; margin: 0; }
li { margin-bottom: 12px; }
a { text-decoration: none; color: #333; font-size: 14px; }
a:hover { color: #00704A; }
</style>