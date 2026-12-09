
<script setup>
import { ref } from 'vue'

const preguntaActiva = ref(null)

const preguntas = [
  {
    pregunta: '¿Cómo puedo solicitar un servicio?',
    respuesta: 'Puedes contactarnos a través de nuestras redes sociales. Cuéntanos qué necesitas y nos comunicaremos contigo para revisar los detalles.'
  },
  {
    pregunta: '¿En qué lugares ofrecen atención?',
    respuesta: 'Brindamos atención presencial en Jerez, Zacatecas y Calera, previa coordinación. También ofrecemos asesorías y atención en línea para los servicios que lo permiten.'
  },
  {
    pregunta: '¿Cómo puedo conocer el costo de un servicio?',
    respuesta: 'Cada solicitud se revisa de acuerdo con sus características y alcance. Después de conocer lo que necesitas, te proporcionaremos una cotización.'
  },
  {
    pregunta: '¿Puedo solicitar un servicio que no aparece en la página?',
    respuesta: '¡Claro! Puedes contarnos qué necesitas a través de nuestras redes sociales. Revisaremos tu solicitud para determinar si podemos ayudarte.'
  },
  {
    pregunta: '¿Cómo manejan mi información y mis equipos?',
    respuesta: 'Trabajamos con responsabilidad y respeto por la privacidad de nuestros clientes y la información a la que podamos tener acceso durante la prestación de un servicio.'
  }
]

function cambiarPregunta(indice) {
  preguntaActiva.value =
    preguntaActiva.value === indice ? null : indice
}
</script>

<template>
  <section id="preguntas-frecuentes" class="faq">

    <!-- ENCABEZADO -->
    <div class="faq-encabezado">

      <div>
        <span class="etiqueta">PREGUNTAS FRECUENTES</span>

        <h2>
          Resolvemos tus
          <span>dudas.</span>
        </h2>
      </div>

      <p>
        Información útil para conocer nuestra atención,
        resolver tus dudas y dar el primer paso.
      </p>

    </div>

    <!-- TARJETA DE PREGUNTAS -->
    <div class="faq-contenedor">

      <div class="faq-tarjeta">

        <div class="faq-tarjeta-encabezado">
          <div>
            <span class="faq-subtitulo">INFORMACIÓN GENERAL</span>
            <h3>Lo que necesitas saber</h3>
          </div>
        </div>

        <div class="faq-lista">

          <div
            v-for="(item, indice) in preguntas"
            :key="indice"
            class="faq-item"
            :class="{ activa: preguntaActiva === indice }"
          >

            <button
              class="faq-pregunta"
              type="button"
              :aria-expanded="preguntaActiva === indice"
              :aria-controls="`respuesta-${indice}`"
              @click="cambiarPregunta(indice)"
            >

              <span class="faq-texto">
                {{ item.pregunta }}
              </span>

              <span class="faq-icono">
                {{ preguntaActiva === indice ? '−' : '+' }}
              </span>

            </button>

            <div
              v-if="preguntaActiva === indice"
              :id="`respuesta-${indice}`"
              class="faq-respuesta"
            >
              <p>{{ item.respuesta }}</p>
            </div>

          </div>

        </div>

      </div>

    </div>

    <!-- CIERRE -->
    <div class="faq-pie">
      <div>
        <p>¿Tienes alguna otra pregunta?</p>
        <span>Estamos para ayudarte.</span>
      </div>

      <a
        href="https://www.instagram.com/mch.aria.dig/"
        target="_blank"
        rel="noopener noreferrer"
      >
        Escríbenos por Instagram
        <span>↗</span>
      </a>
    </div>

  </section>
</template>

<style scoped>

/* =================================
   SECCIÓN
================================= */

.faq {
  padding: 55px 8% 100px;
  background: #F8FAFC;
}

/* =================================
   ENCABEZADO
================================= */

.faq-encabezado {
  display: grid;
  grid-template-columns: 1fr 0.8fr;
  align-items: end;
  gap: 70px;
  margin-bottom: 50px;
}

.etiqueta {
  display: block;
  margin-bottom: 20px;
  color: var(--color-tecnologico);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-etiqueta);
  font-weight: 700;
  letter-spacing: 2px;
}

.faq h2 {
  margin: 0;
  color: var(--color-marino);
  font-family: var(--fuente-titulos);
  font-size: var(--tamano-h2);
  line-height: 1.2;
  letter-spacing: -1.5px;
}

.faq h2 span {
  color: var(--color-tecnologico);
}

.faq-encabezado > p {
  max-width: 430px;
  margin: 0 0 5px;
  color: var(--color-texto-secundario);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-texto);
  line-height: 1.9;
}

/* =================================
   CONTENEDOR
================================= */

.faq-contenedor {
  max-width: 950px;
  margin: 0 auto;
}

.faq-tarjeta {
  padding: 30px;
  background: white;
  border: 1px solid #E2E8F0;
  border-radius: 7px;
  transition: box-shadow 0.3s ease;
}

.faq-tarjeta:hover {
  box-shadow: 0 10px 30px rgba(23, 37, 84, 0.05);
}

/* =================================
   ENCABEZADO DE TARJETA
================================= */

.faq-tarjeta-encabezado {
  display: flex;
  align-items: center;
  padding-bottom: 25px;
  border-bottom: 1px solid #E8EDF4;
}

.faq-subtitulo {
  color: var(--color-tecnologico);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-etiqueta);
  font-weight: 700;
  letter-spacing: 1.5px;
}

.faq-tarjeta-encabezado h3 {
  margin: 7px 0 0;
  color: var(--color-marino);
  font-family: var(--fuente-titulos);
  font-size: var(--tamano-h3);
}

/* =================================
   PREGUNTAS
================================= */

.faq-lista {
  padding-top: 8px;
}

.faq-item {
  border-bottom: 1px solid #E8EDF4;
}

.faq-item:last-child {
  border-bottom: none;
}

.faq-pregunta {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
  padding: 20px 2px;
  border: none;
  background: transparent;
  color: var(--color-marino);
  font-family: var(--fuente-texto);
  text-align: left;
  cursor: pointer;
}

.faq-texto {
  font-size: var(--tamano-texto);
  font-weight: 600;
  line-height: 1.6;
  transition: color 0.3s ease;
}

.faq-pregunta:hover .faq-texto,
.faq-item.activa .faq-texto {
  color: var(--color-tecnologico);
}

.faq-icono {
  width: 27px;
  height: 27px;
  flex-shrink: 0;
  display: grid;
  place-items: center;
  color: var(--color-tecnologico);
  background: #EFF5FF;
  border-radius: 50%;
  font-size: 19px;
  line-height: 1;
}

/* =================================
   RESPUESTAS
================================= */

.faq-respuesta {
  padding: 0 35px 20px 2px;
  animation: aparecer 0.25s ease;
}

.faq-respuesta p {
  margin: 0;
  color: var(--color-texto-secundario);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-texto);
  line-height: 1.9;
  text-align: justify;
}

@keyframes aparecer {
  from {
    opacity: 0;
    transform: translateY(-5px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* =================================
   CIERRE
================================= */

.faq-pie {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 25px;
  max-width: 950px;
  margin: 35px auto 0;
  padding: 28px 32px;
  background: white;
  border: 1px solid #E2E8F0;
  border-radius: 7px;
}

.faq-pie p {
  margin: 0 0 5px;
  color: var(--color-marino);
  font-family: var(--fuente-titulos);
  font-size: var(--tamano-h3);
  font-weight: 700;
}

.faq-pie > div > span {
  color: var(--color-texto-secundario);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-texto);
}

.faq-pie a {
  display: flex;
  align-items: center;
  gap: 15px;
  color: var(--color-tecnologico);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-boton);
  font-weight: 600;
  text-decoration: none;
  transition: color 0.3s ease;
}

.faq-pie a:hover {
  color: var(--color-azul);
}

.faq-pie a span {
  font-size: 21px;
}

/* =================================
   TABLET
================================= */

@media (max-width: 850px) {
  .faq {
    padding: 80px 6%;
  }

  .faq-encabezado {
    gap: 35px;
  }
}

/* =================================
   CELULAR
================================= */

@media (max-width: 600px) {
  .faq {
    padding: 70px 7%;
  }

  .faq-encabezado {
    grid-template-columns: 1fr;
    gap: 15px;
    margin-bottom: 40px;
  }

  .faq-tarjeta {
    padding: 22px 18px;
  }

  .faq-pregunta {
    gap: 12px;
    padding: 18px 2px;
  }

  .faq-respuesta {
    padding-right: 20px;
  }

  .faq-respuesta p {
    text-align: left;
  }

  .faq-pie {
    align-items: flex-start;
    flex-direction: column;
    padding: 23px;
  }
}

</style>
