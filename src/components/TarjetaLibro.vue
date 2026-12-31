<script setup>
defineProps({
  libro: {
    type: Object,
    required: true
  }
})

defineEmits(['añadir-carrito'])

import seisDeCuervos from '../assets/portadas/seis-de-cuervos.jpg'
import nosotrosDespues from '../assets/portadas/nosotros-despues.webp'
import amanecerRojo from '../assets/portadas/amanecer-rojo.jpg'
import orgulloPrejuicio from '../assets/portadas/orgullo-y-prejuicio.jpg'
import criaturasOscuras from '../assets/portadas/criaturas-oscuras.jpg'
import hobbit from '../assets/portadas/hobbit.jpg'
import libro1984 from '../assets/portadas/1984.webp'
import quimicaAmor from '../assets/portadas/quimica-amor.jpg'
import mintiendo from '../assets/portadas/mintiendo.jpg'
import historiaInterminable from '../assets/portadas/historia-interminable.webp'
import despierta from '../assets/portadas/despierta.jpg'
import evelynHugo from '../assets/portadas/evelyn-hugo.jpg'

const portadas = {
  1: seisDeCuervos,
  2: nosotrosDespues,
  3: amanecerRojo,
  4: orgulloPrejuicio,
  5: criaturasOscuras,
  6: hobbit,
  7: libro1984,
  8: quimicaAmor,
  9: mintiendo,
  10: historiaInterminable,
  11: despierta,
  12: evelynHugo
}
</script>

<template>
  <div class="card libro-card h-100 p-3">
    <div class="libro-portada">
      <img
        :src="portadas[libro.id]"
        :alt="`Portada de ${libro.titulo}`"
      />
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