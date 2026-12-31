<script setup>
import { ref } from 'vue'
import librosData from './data/libros.json'
import ListaLibros from './components/ListaLibros.vue'

const libros = ref(librosData)
</script>

<template>
  <main class="container py-4">
    <h1 class="text-center mb-4">Librería BookNook</h1>

    <ListaLibros :libros="libros" />
  </main>
</template>