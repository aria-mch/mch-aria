
<script setup>
import { ref } from 'vue'

const preguntaActiva = ref(null)

const preguntas = [
  {
    pregunta: '¿Cómo puedo solicitar un servicio?',
    respuesta: 'Puedes contactarnos mediante el formulario de contacto. Cuéntanos qué necesitas y nos comunicaremos contigo para conocer más detalles.'
  },
  {
    pregunta: '¿Cómo se determina el costo de un servicio?',
    respuesta: 'El costo depende del tipo de servicio, sus características y el trabajo requerido. Primero revisamos tus necesidades y posteriormente te proporcionamos una cotización.'
  },
  {
    pregunta: '¿Puedo solicitar un servicio personalizado?',
    respuesta: 'Sí. Podemos revisar propuestas o necesidades específicas para determinar si están dentro de nuestras capacidades y cómo podríamos ayudarte.'
  },
  {
    pregunta: '¿Cuánto tiempo tarda un servicio?',
    respuesta: 'El tiempo depende de la complejidad del trabajo y de los requerimientos de cada proyecto. Te compartiremos una estimación antes de comenzar.'
  },
  {
    pregunta: '¿Cómo se protege mi información?',
    respuesta: 'Tratamos la información proporcionada y los datos a los que tengamos acceso durante un servicio con respeto, responsabilidad y privacidad.'
  },
  {
    pregunta: '¿Ofrecen soporte después de terminar un servicio?',
    respuesta: 'Dependerá del tipo de trabajo realizado y de las condiciones acordadas previamente. Estos detalles se establecerán antes de iniciar.'
  }
]

function cambiarPregunta(indice) {
  preguntaActiva.value =
    preguntaActiva.value === indice ? null : indice
}
</script>

<template>
  <section id="preguntas-frecuentes" class="faq">

    <div class="faq-encabezado">
      <span class="etiqueta">PREGUNTAS FRECUENTES</span>

      <h2>
        Resolvemos tus
        <span>dudas.</span>
      </h2>

      <p>
        Aquí encontrarás respuestas a algunas de las
        preguntas más comunes sobre nuestros servicios
        y nuestra forma de trabajar.
      </p>
    </div>

    <div class="faq-lista">

      <article
        v-for="(item, indice) in preguntas"
        :key="indice"
        class="faq-item"
        :class="{ activa: preguntaActiva === indice }"
      >
        <button
          class="faq-pregunta"
          type="button"
          :aria-expanded="preguntaActiva === indice"
          @click="cambiarPregunta(indice)"
        >
          <span class="faq-numero">
            0{{ indice + 1 }}
          </span>

          <span class="faq-texto">
            {{ item.pregunta }}
          </span>

          <span class="faq-icono">
            {{ preguntaActiva === indice ? '−' : '+' }}
          </span>
        </button>

        <div
          v-if="preguntaActiva === indice"
          class="faq-respuesta"
        >
          <p>{{ item.respuesta }}</p>
        </div>
      </article>

    </div>

    <div class="faq-pie">
      <p>¿Tienes alguna otra pregunta?</p>
      <a href="#contacto">Contáctanos →</a>
    </div>

  </section>
</template>

<style scoped>
.faq {
  padding: 110px 8%;
}

.faq-encabezado {
  max-width: 650px;
  margin-bottom: 60px;
}

.etiqueta {
  display: block;
  margin-bottom: 20px;
  color: var(--color-tecnologico);
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 2px;
}

.faq h2 {
  font-size: clamp(32px, 4vw, 48px);
  line-height: 1.2;
  letter-spacing: -1.5px;
  margin-bottom: 20px;
}

.faq h2 span {
  color: var(--color-tecnologico);
}

.faq-encabezado > p {
  max-width: 520px;
  color: var(--color-texto-secundario);
  font-size: 16px;
  line-height: 1.8;
}

.faq-lista {
  border-top: 1px solid var(--color-borde);
}

.faq-item {
  border-bottom: 1px solid var(--color-borde);
}

.faq-pregunta {
  width: 100%;
  display: grid;
  grid-template-columns: 55px 1fr 35px;
  align-items: center;
  gap: 20px;
  padding: 25px 10px;
  border: none;
  background: transparent;
  color: var(--color-marino);
  text-align: left;
  cursor: pointer;
  font-family: var(--fuente-texto);
}

.faq-pregunta:hover .faq-texto,
.faq-item.activa .faq-texto {
  color: var(--color-tecnologico);
}

.faq-numero {
  color: var(--color-azul);
  font-family: var(--fuente-titulos);
  font-size: 13px;
  font-weight: 700;
}

.faq-texto {
  font-size: 16px;
  font-weight: 600;
  transition: color 0.3s ease;
}

.faq-icono {
  color: var(--color-tecnologico);
  font-size: 25px;
  text-align: center;
}

.faq-respuesta {
  padding: 0 65px 25px 85px;
}

.faq-respuesta p {
  max-width: 650px;
  color: var(--color-texto-secundario);
  font-size: 14px;
  line-height: 1.9;
}

.faq-pie {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
  margin-top: 45px;
}

.faq-pie p {
  color: var(--color-marino);
  font-size: 15px;
  font-weight: 600;
}

.faq-pie a {
  color: var(--color-tecnologico);
  font-size: 14px;
  font-weight: 600;
}

.faq-pie a:hover {
  color: var(--color-azul);
}

@media (max-width: 600px) {
  .faq {
    padding: 80px 7%;
  }

  .faq-pregunta {
    grid-template-columns: 30px 1fr 25px;
    gap: 12px;
    padding: 22px 5px;
  }

  .faq-texto {
    font-size: 14px;
  }

  .faq-respuesta {
    padding: 0 35px 22px 47px;
  }

  .faq-pie {
    align-items: flex-start;
    flex-direction: column;
  }
}
</style>
