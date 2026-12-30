<script setup>
import { ref } from 'vue'
import librosData from './data/libros.json'
import TarjetaLibro from './components/TarjetaLibro.vue'

const libros = ref(librosData)
</script>

<template>
  <main class="container py-4">
    <h1 class="text-center mb-4">Librería BookNook</h1>

    <div class="row">
      <div v-for="libro in libros" :key="libro.id" class="col-md-4 mb-4">
        <TarjetaLibro :libro="libro" />
      </div>
    </div>
  </main>
</template>