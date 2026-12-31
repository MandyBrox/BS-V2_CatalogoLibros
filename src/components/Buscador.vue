<script setup>
defineProps({
  busqueda: String,
  generoSeleccionado: String,
  ordenPrecio: String,
  generos: Array
})

defineEmits([
  'update:busqueda',
  'update:generoSeleccionado',
  'update:ordenPrecio'
])
</script>

<template>
  <div class="row g-3 mb-4 buscador-panel">

    <!-- Buscador -->
    <div class="col-md-4">
      <label for="busqueda" class="form-label">Buscar libro</label>
      <input
        id="busqueda"
        type="text"
        class="form-control"
        :value="busqueda"
        @input="$emit('update:busqueda', $event.target.value)"
        placeholder="Título o autor..."
      >
    </div>

    <!-- Filtro por género -->
    <div class="col-md-4">
      <label for="genero" class="form-label">Género</label>
      <select
        id="genero"
        class="form-select"
        :value="generoSeleccionado"
        @change="$emit('update:generoSeleccionado', $event.target.value)"
      >
        <option value="">Todos los géneros</option>
        <option v-for="genero in generos" :key="genero" :value="genero">
          {{ genero }}
        </option>
      </select>
    </div>

    <!-- Orden por precio -->
    <div class="col-md-4">
      <label for="orden" class="form-label">Ordenar por precio</label>
      <select
        id="orden"
        class="form-select"
        :value="ordenPrecio"
        @change="$emit('update:ordenPrecio', $event.target.value)"
      >
        <option value="">Sin ordenar</option>
        <option value="menor">Menor precio</option>
        <option value="mayor">Mayor precio</option>
      </select>
    </div>

  </div>
</template>