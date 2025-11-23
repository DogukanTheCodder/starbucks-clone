<template>
  <i :class="`fa-solid fa-${name}`" class="base-icon"></i>
</template>

<script>
export default {
  name: 'BaseIcon',
  props: {
    name: {
      type: String,
      required: true
    }
  }
}
</script>

<style scoped>
.base-icon {
  /* Varsayılan ikon ayarları */
  display: inline-block;
  font-style: normal;
  font-variant: normal;
  text-rendering: auto;
  line-height: 1;
}
</style>