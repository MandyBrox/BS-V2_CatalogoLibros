<script setup>
import { ref, computed } from 'vue'
import librosData from './data/libros.json'
import ListaLibros from './components/ListaLibros.vue'
import Buscador from './components/Buscador.vue'

const libros = ref(librosData)
const busqueda = ref('')
const generoSeleccionado = ref('')
const ordenPrecio = ref('')

const generos = computed(() => {
  return [...new Set(libros.value.map(libro => libro.genero))]
})

const librosFiltrados = computed(() => {
  let resultado = libros.value.filter(libro => {
    const texto = busqueda.value.toLowerCase()

    const coincideBusqueda =
      libro.titulo.toLowerCase().includes(texto) ||
      libro.autor.toLowerCase().includes(texto)

    const coincideGenero =
      generoSeleccionado.value === '' ||
      libro.genero === generoSeleccionado.value

    return coincideBusqueda && coincideGenero
  })

  if (ordenPrecio.value === 'menor') {
    resultado.sort((a, b) => a.precio - b.precio)
  }

  if (ordenPrecio.value === 'mayor') {
    resultado.sort((a, b) => b.precio - a.precio)
  }

  return resultado
})
</script>

<template>
  <main class="container py-4">
    <h1 class="text-center mb-4">Librería BookNook</h1>

    <Buscador
      v-model:busqueda="busqueda"
      v-model:generoSeleccionado="generoSeleccionado"
      v-model:ordenPrecio="ordenPrecio"
      :generos="generos"
    />

    <ListaLibros :libros="librosFiltrados" />

    <p v-if="librosFiltrados.length === 0" class="text-center mt-4">
      No hay resultados.
    </p>
  </main>
</template>