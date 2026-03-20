<script setup lang="ts">
import { ref } from 'vue'

const text = ref('page-b')
</script>

<template>
  <section class="page">
    <h2>Page B</h2>
    <input v-model="text" />
  </section>
</template>

<style scoped>
.page {
  border: 1px solid #d0d7de;
  border-radius: 12px;
  padding: 20px;
  background: #fff;
}

input {
  width: 100%;
  margin-top: 12px;
  padding: 8px 10px;
}
</style>
