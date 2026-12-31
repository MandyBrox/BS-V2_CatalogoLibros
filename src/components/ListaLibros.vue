<script setup>
import TarjetaLibro from './TarjetaLibro.vue'

defineProps({
  libros: {
    type: Array,
    required: true
  }
})
</script>

<template>
  <div class="row">
    <div
      v-for="libro in libros"
      :key="libro.id"
      class="col-md-4 mb-4"
    >
      <TarjetaLibro :libro="libro" />
    </div>
  </div>
</template>