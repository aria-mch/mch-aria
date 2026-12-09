
<script setup>
import { ref } from 'vue'

const preguntaActiva = ref(null)

const categorias = [
  {
    numero: '01',
    titulo: 'Desarrollo web',
    descripcion: 'Sitios y soluciones digitales',
    icono: '01',
    preguntas: [
      {
        pregunta: '¿Qué tipo de sitios web desarrolla MCH Aria?',
        respuesta: 'Desarrollamos sitios web informativos para presentar negocios, servicios, proyectos e información en internet. Cada propuesta se revisa de acuerdo con las necesidades y características del cliente.'
      },
      {
        pregunta: '¿Puedo solicitar un sitio web para mi negocio?',
        respuesta: 'Sí. Podemos desarrollar un sitio web que ayude a presentar tu negocio, mostrar tus servicios y fortalecer tu presencia en internet. Revisaremos tus necesidades para definir una propuesta adecuada.'
      }
    ]
  },
  {
    numero: '02',
    titulo: 'Servicios tecnológicos',
    descripcion: 'Software y asesorías digitales',
    icono: '02',
    preguntas: [
      {
        pregunta: '¿Qué otros servicios ofrece MCH Aria?',
        respuesta: 'Ofrecemos formateo de laptops, instalación y configuración de programas y asesorías digitales en herramientas como Word y Excel. Buscamos soluciones de acuerdo con las necesidades de cada persona.'
      },
      {
        pregunta: '¿MCH realiza reparación física de laptops?',
        respuesta: 'No. MCH Aria se especializa en servicios de software, configuración de programas y asesorías digitales. No ofrecemos reparación física de componentes.'
      }
    ]
  },
  {
    numero: '03',
    titulo: 'Atención y cotizaciones',
    descripcion: 'Proceso, costos y confianza',
    icono: '03',
    preguntas: [
      {
        pregunta: '¿Cómo puedo solicitar un servicio y conocer su costo?',
        respuesta: 'Puedes contactarnos mediante el formulario del sitio web. Cuéntanos qué necesitas y revisaremos los detalles para proporcionarte una cotización. El costo y el tiempo de trabajo dependerán de las características de cada solicitud.'
      },
      {
        pregunta: '¿Cómo se protege mi información?',
        respuesta: 'Tratamos la información proporcionada y los datos a los que tengamos acceso durante un servicio con respeto, responsabilidad y privacidad. Antes de comenzar, podemos aclarar los aspectos relacionados con el manejo de tu información.'
      }
    ]
  }
]

function cambiarPregunta(categoria, indice) {
  const identificador = `${categoria}-${indice}`

  preguntaActiva.value =
    preguntaActiva.value === identificador ? null : identificador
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
        Información útil para conocer nuestros servicios,
        resolver tus dudas y dar el primer paso.
      </p>

    </div>

    <!-- CATEGORÍAS -->
    <div class="faq-categorias">

      <article
        v-for="(categoria, indiceCategoria) in categorias"
        :key="categoria.numero"
        class="faq-categoria"
      >

        <!-- ENCABEZADO DE CATEGORÍA -->
        <div class="categoria-encabezado">

          <div class="categoria-icono">
            <span>{{ categoria.numero }}</span>
          </div>

          <div class="categoria-titulo">
            <span class="categoria-numero">
              CATEGORÍA {{ categoria.numero }}
            </span>

            <h3>{{ categoria.titulo }}</h3>

            <p>{{ categoria.descripcion }}</p>
          </div>

          <div class="categoria-lineas">
            <span></span>
            <span></span>
            <span></span>
          </div>

        </div>

        <!-- PREGUNTAS -->
        <div class="faq-lista">

          <div
            v-for="(item, indicePregunta) in categoria.preguntas"
            :key="indicePregunta"
            class="faq-item"
            :class="{
              activa: preguntaActiva === `${indiceCategoria}-${indicePregunta}`
            }"
          >

            <button
              class="faq-pregunta"
              type="button"
              :aria-expanded="
                preguntaActiva === `${indiceCategoria}-${indicePregunta}`
              "
              @click="cambiarPregunta(indiceCategoria, indicePregunta)"
            >

              <span class="faq-texto">
                {{ item.pregunta }}
              </span>

              <span class="faq-icono">
                {{
                  preguntaActiva === `${indiceCategoria}-${indicePregunta}`
                    ? '−'
                    : '+'
                }}
              </span>

            </button>

            <div
              v-if="preguntaActiva === `${indiceCategoria}-${indicePregunta}`"
              class="faq-respuesta"
            >
              <p>{{ item.respuesta }}</p>
            </div>

          </div>

        </div>

      </article>

    </div>

    <!-- CIERRE -->
    <div class="faq-pie">
      <div>
        <p>¿Tienes alguna otra pregunta?</p>
        <span>Estamos para ayudarte.</span>
      </div>

      <a href="#contacto">
        Hablemos de tu proyecto
        <span>→</span>
      </a>
    </div>

  </section>
</template>

<style scoped>
/* SECCIÓN */

.faq {
  padding: 55px 8% 100px;
  background: #F8FAFC;
}

/* ENCABEZADO */

.faq-encabezado {
  display: grid;
  grid-template-columns: 1fr 0.8fr;
  align-items: end;
  gap: 70px;
  margin-bottom: 65px;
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

/* CATEGORÍAS */

.faq-categorias {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 28px;
  align-items: start;
}

.faq-categoria {
  padding: 30px;
  background: white;
  border: 1px solid #E2E8F0;
  border-radius: 7px;
  transition: box-shadow 0.3s ease, transform 0.3s ease;
}

.faq-categoria:hover {
  box-shadow: 0 10px 30px rgba(23, 37, 84, 0.05);
}

/* CATEGORÍA DESTACADA */

.faq-categoria:first-child {
  grid-column: 1 / -1;
}

/* ENCABEZADO DE CATEGORÍA */

.categoria-encabezado {
  display: flex;
  align-items: center;
  gap: 18px;
  padding-bottom: 25px;
  border-bottom: 1px solid #E8EDF4;
}

.categoria-icono {
  width: 55px;
  height: 55px;
  flex-shrink: 0;
  display: grid;
  place-items: center;
  background: #EFF5FF;
  border-radius: 6px;
}

.categoria-icono span {
  color: var(--color-tecnologico);
  font-family: var(--fuente-texto);
  font-size: 16px;
  font-weight: 700;
}

.categoria-titulo {
  min-width: 0;
}

.categoria-numero {
  color: var(--color-tecnologico);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-etiqueta);
  font-weight: 700;
  letter-spacing: 1.5px;
}

.categoria-titulo h3 {
  margin: 5px 0;
  color: var(--color-marino);
  font-family: var(--fuente-titulos);
  font-size: var(--tamano-h3);
}

.categoria-titulo p {
  margin: 0;
  color: var(--color-texto-secundario);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-texto);
}

/* PREGUNTAS */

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

.faq-respuesta {
  padding: 0 35px 20px 2px;
}

.faq-respuesta p {
  margin: 0;
  color: var(--color-texto-secundario);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-texto);
  line-height: 1.9;
  text-align: justify;
}

/* CIERRE */

.faq-pie {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 25px;
  margin-top: 50px;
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

/* TABLET */

@media (max-width: 850px) {
  .faq {
    padding: 80px 6%;
  }

  .faq-encabezado {
    gap: 35px;
  }

  .faq-categorias {
    grid-template-columns: 1fr;
  }

  .faq-categoria:first-child {
    grid-column: auto;
  }
}

/* CELULAR */

@media (max-width: 600px) {
  .faq {
    padding: 70px 7%;
  }

  .faq-encabezado {
    grid-template-columns: 1fr;
    gap: 15px;
    margin-bottom: 40px;
  }

  .faq-categorias {
    gap: 18px;
  }

  .faq-categoria {
    padding: 22px 18px;
  }

  .categoria-icono {
    width: 45px;
    height: 45px;
  }

  .categoria-lineas {
    display: none;
  }

  .faq-pregunta {
    gap: 12px;
    padding: 18px 2px;
  }

  .faq-respuesta {
    padding-right: 20px;
  }

  .faq-pie {
    align-items: flex-start;
    flex-direction: column;
    padding: 23px;
  }
}
</style>
