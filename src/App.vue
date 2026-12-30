<script setup>
import { ref } from 'vue'
import librosData from './data/libros.json'

const libros = ref(librosData)
</script>

<template>
  <main class="container py-4">
    <h1 class="text-center mb-4">Librería BookNook</h1>

    <div class="row">
      <div v-for="libro in libros" :key="libro.id" class="col-md-4 mb-4">
        <div class="card h-100 p-3">
          <h5>{{ libro.titulo }}</h5>
          <p>{{ libro.autor }}</p>
          <p>{{ libro.genero }}</p>
          <strong>{{ libro.precio.toFixed(2) }} €</strong>
        </div>
      </div>
    </div>
  </main>
</template>