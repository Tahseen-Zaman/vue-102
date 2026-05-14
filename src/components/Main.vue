<script setup>
import {ref} from 'vue'
const name = ref('Tahseen')
</script>

<template>
  <main>
    <h1 class="title">Hello, {{ name }}!</h1>
    <p>I'm about to learn <a href="http://vuejs.org/" target="_blank">Vue.js</a>! </p>
  </main>
</template>


<style scoped>
.main {
  padding: 20px;
}
</style>
