<template>
  <div class="spaghetti">
    <h2>{{ name }}</h2>
    <p>{{ message }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      name: 'spaghettiiz',
      message: 'I LOVE SPAGHET'
    }
  }
}
</script>

<style scoped>
.spaghetti {
  display: inline-block;
  vertical-align: top;
  min-width: 180px;
  min-height: 140px;
  margin: 10px;
  padding: 14px;
  border: dashed black 1px;
  border-radius: 12px;
  background-color: #ffcccc;
  box-sizing: border-box;
}
</style>
