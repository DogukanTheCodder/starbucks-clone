<template>
  <button class="auth-btn">
    {{ text }}
  </button>
</template>

<script>
export default {
  props: ['text']
}
</script>

<style scoped>
.auth-btn {
  width: 100%;
  background-color: #00704A; /* Starbucks Yeşili */
  color: white;
  padding: 15px;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  font-weight: 700;
  cursor: pointer;
  margin-top: 10px;
  transition: background 0.3s;
}

.auth-btn:hover {
  background-color: #00583a;
}
</style>