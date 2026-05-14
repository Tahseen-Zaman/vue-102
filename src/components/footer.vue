<script setup>
import {ref} from 'vue'
const year = ref(new Date().getFullYear())
</script>

<template>
    <footer>
        <p >&copy; {{ year }}</p>
    </footer>
</template>


<style scoped>
  footer p{
    color:blue
  }
</style>
