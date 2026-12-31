<script setup>
import { computed } from 'vue'

defineEmits([
  'incrementar',
  'decrementar',
  'eliminar'
])

const props = defineProps({
  carrito: {
    type: Array,
    required: true
  }
})

const total = computed(() => {
  return props.carrito.reduce((suma, item) => {
    return suma + item.precio * item.cantidad
  }, 0)
})
</script>

<template>
  <div
    class="offcanvas offcanvas-end"
    tabindex="-1"
    id="carritoOffcanvas"
    aria-labelledby="carritoTitulo"
  >
    <div class="offcanvas-header">
      <h5 id="carritoTitulo">Mi carrito</h5>

      <button
        type="button"
        class="btn-close"
        data-bs-dismiss="offcanvas"
        aria-label="Cerrar"
      ></button>
    </div>

    <div class="offcanvas-body">

      <p v-if="carrito.length === 0">
        Tu carrito está vacío.
      </p>

      <div
        v-for="item in carrito"
        :key="item.id"
        class="border-bottom py-3"
      >
        <h6>{{ item.titulo }}</h6>

        <p class="mb-2">
          {{ item.precio.toFixed(2) }} € / unidad
        </p>

        <div class="d-flex align-items-center gap-2">
          <button
            class="btn btn-sm btn-outline-secondary"
            @click="$emit('decrementar', item.id)"
          >
            -
          </button>

          <span>{{ item.cantidad }}</span>

          <button
            class="btn btn-sm btn-outline-secondary"
            @click="$emit('incrementar', item.id)"
          >
            +
          </button>

          <button
            class="btn btn-sm btn-outline-danger ms-auto"
            @click="$emit('eliminar', item.id)"
          >
            Eliminar
          </button>
        </div>

        <strong class="d-block mt-2">
          {{ (item.precio * item.cantidad).toFixed(2) }} €
        </strong>
      </div>

      <div class="border-top pt-3 mt-3">
        <h5 class="d-flex justify-content-between">
            Total:
            <strong>{{ total.toFixed(2) }} €</strong>
        </h5>
    </div>

    </div>
  </div>
</template>