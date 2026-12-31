<script setup>
import { ref, computed, watch } from 'vue'
import librosData from './data/libros.json'
import ListaLibros from './components/ListaLibros.vue'
import Buscador from './components/Buscador.vue'
import Carrito from './components/Carrito.vue'

const libros = ref(librosData)
const busqueda = ref('')
const generoSeleccionado = ref('')
const ordenPrecio = ref('')
const carrito = ref([])
const paginaActual = ref(1)
const librosPorPagina = 8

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

const totalPaginas = computed(() => {
  return Math.ceil(librosFiltrados.value.length / librosPorPagina)
})

const librosPaginados = computed(() => {
  const inicio = (paginaActual.value - 1) * librosPorPagina

  return librosFiltrados.value.slice(
    inicio,
    inicio + librosPorPagina
  )
})

const añadirAlCarrito = (libro) => {
  const libroExistente = carrito.value.find(
    item => item.id === libro.id
  )

  if (libroExistente) {
    libroExistente.cantidad++
  } else {
    carrito.value.push({
      ...libro,
      cantidad: 1
    })
  }
}

const incrementarCantidad = (id) => {
  const libro = carrito.value.find(item => item.id === id)

  if (libro) {
    libro.cantidad++
  }
}

const decrementarCantidad = (id) => {
  const libro = carrito.value.find(item => item.id === id)

  if (libro) {
    if (libro.cantidad > 1) {
      libro.cantidad--
    } else {
      carrito.value = carrito.value.filter(item => item.id !== id)
    }
  }
}

const eliminarDelCarrito = (id) => {
  carrito.value = carrito.value.filter(item => item.id !== id)
}

const totalCarrito = computed(() => {
  return carrito.value.reduce((total, item) => {
    return total + item.precio * item.cantidad
  }, 0)
})

watch([busqueda, generoSeleccionado, ordenPrecio], () => {
  paginaActual.value = 1
})
</script>

<template>
  <header class="py-4 px-3 mb-4">
    <div class="container d-flex justify-content-between align-items-center">

      <div>
        <h1 class="mb-1">BookNook</h1>
        <p class="mb-0">Librerías para dejar volar la imaginación</p>
      </div>

      <button
        class="btn btn-dark"
        type="button"
        data-bs-toggle="offcanvas"
        data-bs-target="#carritoOffcanvas"
      >
        Mi carrito ({{ carrito.length }})
      </button>

    </div>
  </header>

  <main class="container py-4">

    <div class="catalogo-heading mt-3 mb-4">
      <h2>Explora nuestros libros</h2>
    </div>

    <Buscador
      v-model:busqueda="busqueda"
      v-model:generoSeleccionado="generoSeleccionado"
      v-model:ordenPrecio="ordenPrecio"
      :generos="generos"
    />

    <ListaLibros
      :libros="librosPaginados"
      @añadir-carrito="añadirAlCarrito"
    />

    <nav v-if="totalPaginas > 1" class="mt-4">
      <ul class="pagination justify-content-center">

        <li class="page-item" :class="{ disabled: paginaActual === 1 }">
          <button
            class="page-link"
            @click="paginaActual--"
            :disabled="paginaActual === 1"
          >
            Anterior
          </button>
        </li>

        <li
          v-for="pagina in totalPaginas"
          :key="pagina"
          class="page-item"
          :class="{ active: paginaActual === pagina }"
        >
          <button
            class="page-link"
            @click="paginaActual = pagina"
          >
            {{ pagina }}
          </button>
        </li>

        <li class="page-item" :class="{ disabled: paginaActual === totalPaginas }">
          <button
            class="page-link"
            @click="paginaActual++"
            :disabled="paginaActual === totalPaginas"
          >
            Siguiente
          </button>
        </li>

      </ul>
    </nav>

    <p v-if="librosFiltrados.length === 0" class="text-center mt-4">
      No hay resultados.
    </p>

  </main>

  <Carrito
    :carrito="carrito"
    @incrementar="incrementarCantidad"
    @decrementar="decrementarCantidad"
    @eliminar="eliminarDelCarrito"
  />
</template>