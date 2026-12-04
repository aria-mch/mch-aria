
<script setup>
import Encabezado from './components/Encabezado.vue'
import PiePagina from './components/PiePagina.vue'

import Inicio from './views/Inicio.vue'
import Servicios from './views/Servicios.vue'
import Nosotros from './views/Nosotros.vue'
import Portafolio from './views/Portafolio.vue'
import Recursos from './views/Recursos.vue'
import Contacto from './views/Contacto.vue'
import Preguntas from './views/PreguntasFrecuentes.vue'


</script>

<template>
  <div class="sitio-aria">

    <Encabezado />

    <main>
      <Inicio />
      <Servicios />
      <Nosotros />
      <Portafolio />
      <Recursos />
      <Contacto />
      <Preguntas />
    </main>

    <PiePagina />
  </div>
</template>
