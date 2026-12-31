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
  <div class="card h-100 p-3">
    <h5>{{ libro.titulo }}</h5>
    <p class="text-muted mb-1">{{ libro.autor }}</p>
    <p class="small">{{ libro.genero }}</p>
    <strong class="mt-auto">{{ libro.precio.toFixed(2) }} €</strong>
    <button
      class="btn btn-primary mt-3"
      @click="$emit('añadir-carrito', libro)"
    >
      Añadir al carrito
    </button>
  </div>
</template>
