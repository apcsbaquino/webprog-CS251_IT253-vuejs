<template>
  <div class="pancake">
    <h2>{{ name }}</h2>
    <p>{{ message }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      name: 'pancakes',
      message: 'I LOVE pancakes 2 :3'
    }
  }
}
</script>

<style scoped>
.pancake {
  display: inline-block;
  vertical-align: top;
  min-width: 180px;
  min-height: 140px;
  margin: 10px;
  padding: 14px;
  border: dashed black 1px;
  border-radius: 12px;
  background-color: #d2b48c;
  box-sizing: border-box;
}
</style>
