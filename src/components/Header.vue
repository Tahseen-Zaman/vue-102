<script setup>
import {ref} from 'vue'
const emoji = ref('👋')
</script>

<template>
  <header>
    <span>{{ emoji}}</span>
  </header>
</template>
<style scoped>
header {
  line-height: 1.5;
}

</style>
