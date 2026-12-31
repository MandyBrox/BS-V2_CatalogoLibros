<script setup>
defineProps({
  libro: {
    type: Object,
    required: true
  }
})

defineEmits(['añadir-carrito'])
</script>

<template>
  <div class="card libro-card h-100 p-3">
    <div class="libro-portada">
      <span>Portada del libro</span>
    </div>
    
    <h5 class="libro-titulo">{{ libro.titulo }}</h5>

    <p class="libro-autor">{{ libro.autor }}</p>

    <span class="libro-genero">
      {{ libro.genero }}
    </span>

    <strong class="libro-precio mt-auto">
      {{ libro.precio.toFixed(2) }} €
    </strong>

    <button
      class="btn btn-primary mt-3"
      @click="$emit('añadir-carrito', libro)"
    >
      Añadir al carrito
    </button>
  </div>
</template>