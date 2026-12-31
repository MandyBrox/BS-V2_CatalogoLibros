<script setup>
import TarjetaLibro from './TarjetaLibro.vue'

defineProps({
  libros: {
    type: Array,
    required: true
  }
})

defineEmits(['añadir-carrito'])
</script>

<template>
  <div class="row">
    <div
      v-for="libro in libros"
      :key="libro.id"
      class="col-12 col-sm-6 col-lg-3 mb-4"
    >
      <TarjetaLibro
        :libro="libro"
        @añadir-carrito="$emit('añadir-carrito', $event)"
      />
    </div>
  </div>
</template>