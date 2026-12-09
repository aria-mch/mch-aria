
<script setup>
import { ref } from 'vue'

const servicioAbierto = ref(null)

const alternarServicio = (numero) => {
  servicioAbierto.value =
    servicioAbierto.value === numero ? null : numero
}
</script>

<template>
  <section id="servicios" class="servicios">

    <!-- ENCABEZADO -->
    <div class="servicios-encabezado">

      <div class="encabezado-titulo">
        <span class="etiqueta">QUÉ HACEMOS</span>

        <h2>
          Soluciones digitales
          <span>para necesidades reales.</span>
        </h2>
      </div>

      <div class="encabezado-descripcion">
        <span class="linea-decorativa"></span>

        <p>
          Acompañamos a personas y pequeños negocios
          con herramientas y servicios tecnológicos
          que facilitan su trabajo diario.
        </p>
      </div>

    </div>

    <!-- LISTA DESPLEGABLE -->
    <div class="servicios-lista">

      <!-- SERVICIO 01 -->
      <article
        class="servicio"
        :class="{ activo: servicioAbierto === 1 }"
      >
        <button
          class="servicio-boton"
          :aria-expanded="servicioAbierto === 1"
          aria-controls="detalle-servicio-1"
          @click="alternarServicio(1)"
        >
          <span class="servicio-numero">01</span>

          <span class="servicio-titulo">
            Desarrollo web
          </span>

          <span class="servicio-flecha">
            {{ servicioAbierto === 1 ? '−' : '+' }}
          </span>
        </button>

        <div
          v-if="servicioAbierto === 1"
          id="detalle-servicio-1"
          class="servicio-detalle"
        >
          <p>
            Creación de sitios web informativos para presentar
            proyectos, servicios y negocios mediante espacios
            digitales claros y funcionales.
          </p>

          <p>
            <strong>Modalidad:</strong> Atención en línea y
            presencial según las características del proyecto.
          </p>
        </div>
      </article>

      <!-- SERVICIO 02 -->
      <article
        class="servicio"
        :class="{ activo: servicioAbierto === 2 }"
      >
        <button
          class="servicio-boton"
          :aria-expanded="servicioAbierto === 2"
          aria-controls="detalle-servicio-2"
          @click="alternarServicio(2)"
        >
          <span class="servicio-numero">02</span>

          <span class="servicio-titulo">
            Formateo y preparación de laptops
          </span>

          <span class="servicio-flecha">
            {{ servicioAbierto === 2 ? '−' : '+' }}
          </span>
        </button>

        <div
          v-if="servicioAbierto === 2"
          id="detalle-servicio-2"
          class="servicio-detalle"
        >
          <p>
            Restablecemos y preparamos tu laptop para que puedas
            volver a utilizarla. El servicio contempla la instalación
            del sistema operativo, controladores, programas básicos
            y configuración inicial del equipo.
          </p>
          <h4>Consideraciones:</h4>

          <p>
            El alcance del servicio se determina de acuerdo con
            las características y condiciones del equipo.
            El respaldo de información, los programas adicionales
            y las licencias se revisan y acuerdan previamente.
          </p>

          <p>
            <strong>Modalidad:</strong> Atención presencial en Jerez,
  Zacatecas, Calera y localidades cercanas, previa coordinación.
          </p>
        </div>
      </article>

      <!-- SERVICIO 03 -->
      <article
        class="servicio"
        :class="{ activo: servicioAbierto === 3 }"
      >
        <button
          class="servicio-boton"
          :aria-expanded="servicioAbierto === 3"
          aria-controls="detalle-servicio-3"
          @click="alternarServicio(3)"
        >
          <span class="servicio-numero">03</span>

          <span class="servicio-titulo">
            Instalación y configuración de programas
          </span>

          <span class="servicio-flecha">
            {{ servicioAbierto === 3 ? '−' : '+' }}
          </span>
        </button>

        <div
          v-if="servicioAbierto === 3"
          id="detalle-servicio-3"
          class="servicio-detalle"
        >
          <p>
            Instalación, configuración y preparación de herramientas
            digitales de acuerdo con las necesidades de cada persona.
          </p>

          <p>
            <strong>Modalidad:</strong> Atención presencial
            en Jerez, Zacatecas, y en línea cuando sea posible.
          </p>
        </div>
      </article>

      <!-- SERVICIO 04 -->
      <article
        class="servicio"
        :class="{ activo: servicioAbierto === 4 }"
      >
        <button
          class="servicio-boton"
          :aria-expanded="servicioAbierto === 4"
          aria-controls="detalle-servicio-4"
          @click="alternarServicio(4)"
        >
          <span class="servicio-numero">04</span>

          <span class="servicio-titulo">
            Asesorías
          </span>

          <span class="servicio-flecha">
            {{ servicioAbierto === 4 ? '−' : '+' }}
          </span>
        </button>

        <div
          v-if="servicioAbierto === 4"
          id="detalle-servicio-4"
          class="servicio-detalle"
        >
          <p>
            Orientación y acompañamiento en herramientas digitales,
            matemáticas y otras áreas de conocimiento, de acuerdo con
            las necesidades académicas y profesionales de cada persona.
          </p>

          <h4>Áreas de asesoría:</h4>

          <ul>
            <li>Herramientas digitales y ofimática.</li>
            <li>Matemáticas.</li>
            <li>Tecnologías de la Información y Comunicación.</li>
          </ul>

          <p>
            <strong>Modalidad:</strong> Atención presencial
            en Jerez, Zacatecas, y en línea.
          </p>
        </div>
      </article>

    </div>

    <!-- CIERRE -->
    <div class="servicios-pie">
      <p>
        ¿Necesitas una solución específica?
      </p>

      <span>
        Cuéntanos qué necesitas y solicita información sobre
        el servicio, su alcance y cotización.
      </span>

      <a href="#contacto">
        Solicitar información ↗
      </a>
    </div>

  </section>
</template>

<style scoped>

/* =================================
   SECCIÓN
================================= */

.servicios {
  padding: 35px 8% 100px;
  background: var(--color-superficie-hover);
}

/* =================================
   ENCABEZADO
================================= */

.servicios-encabezado {
  display: grid;
  grid-template-columns: 1.1fr 0.9fr;
  align-items: end;
  gap: 70px;
  margin-bottom: 55px;
}

.encabezado-titulo {
  max-width: 650px;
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

.servicios h2 {
  font-family: var(--fuente-titulos);
  font-size: var(--tamano-h2);
  line-height: 1.2;
  letter-spacing: -1.5px;
  margin-bottom: 0;
}

.servicios h2 span {
  display: block;
  color: var(--color-tecnologico);
}

.encabezado-descripcion {
  display: flex;
  align-items: stretch;
  gap: 20px;
  padding-bottom: 7px;
}

.linea-decorativa {
  display: block;
  flex-shrink: 0;
  width: 3px;
  background: var(--color-azul);
  border-radius: 5px;
}

.encabezado-descripcion p {
  max-width: 430px;
  color: var(--color-texto-secundario);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-texto);
  line-height: 1.9;
}

/* =================================
   LISTA DE SERVICIOS
================================= */

.servicios-lista {
  border-top: 1px solid var(--color-borde);
}

.servicio {
  border-bottom: 1px solid var(--color-borde);
  transition: background 0.3s ease;
}

.servicio.activo {
  background: rgba(255, 255, 255, 0.65);
}

/* =================================
   BOTÓN DEL ACORDEÓN
================================= */

.servicio-boton {
  display: grid;
  grid-template-columns: 70px 1fr 35px;
  align-items: center;
  gap: 25px;
  width: 100%;
  padding: 30px 10px;
  border: none;
  background: transparent;
  text-align: left;
  cursor: pointer;
  transition: padding 0.3s ease;
}

.servicio-boton:hover {
  padding-left: 22px;
  padding-right: 22px;
}

.servicio-numero {
  color: var(--color-azul);
  font-family: var(--fuente-titulos);
  font-size: 17px;
  font-weight: 700;
}

.servicio-titulo {
  color: var(--color-marino);
  font-family: var(--fuente-titulos);
  font-size: var(--tamano-h3);
  font-weight: 600;
}

.servicio-flecha {
  display: flex;
  justify-content: center;
  align-items: center;
  color: var(--color-tecnologico);
  font-family: var(--fuente-texto);
  font-size: 25px;
  transition: transform 0.3s ease;
}

/* =================================
   DETALLE DESPLEGABLE
================================= */

.servicio-detalle {
  padding: 0 70px 30px 105px;
  max-width: 850px;
  animation: aparecer 0.25s ease;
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

.servicio-detalle p {
  color: var(--color-texto-secundario);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-texto);
  line-height: 1.8;
  text-align: justify;
  margin-bottom: 18px;
}

.servicio-detalle h4 {
  color: var(--color-marino);
  font-family: var(--fuente-titulos);
  font-size: var(--tamano-boton);
  font-weight: 700;
  margin: 22px 0 12px;
}

.servicio-detalle ul {
  padding-left: 20px;
  margin: 0 0 20px;
}

.servicio-detalle li {
  color: var(--color-texto-secundario);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-texto);
  line-height: 1.9;
  margin-bottom: 5px;
}

.servicio-detalle strong {
  color: var(--color-marino);
  font-weight: 600;
}

/* =================================
   CIERRE
================================= */

.servicios-pie {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 12px;
  margin: 55px auto 0;
  max-width: 650px;
}

.servicios-pie p {
  color: var(--color-marino);
  font-family: var(--fuente-titulos);
  font-size: var(--tamano-h3);
  font-weight: 600;
}

.servicios-pie span {
  color: var(--color-texto-secundario);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-texto);
  line-height: 1.7;
}

.servicios-pie a {
  display: inline-block;
  margin-top: 10px;
  padding: 12px 22px;
  background: var(--color-tecnologico);
  color: white;
  border-radius: 5px;
  font-family: var(--fuente-texto);
  font-size: var(--tamano-boton);
  font-weight: 600;
  text-decoration: none;
  transition: background 0.3s ease, transform 0.3s ease;
}

.servicios-pie a:hover {
  background: var(--color-marino);
  transform: translateY(-2px);
}

/* =================================
   TABLET
================================= */

@media (max-width: 850px) {

  .servicios-encabezado {
    grid-template-columns: 1fr 0.8fr;
    gap: 35px;
  }

  .servicio-detalle {
    padding-left: 95px;
  }

}

/* =================================
   CELULAR
================================= */

@media (max-width: 600px) {

  .servicios {
    padding: 45px 7% 70px;
  }

  .servicios-encabezado {
    grid-template-columns: 1fr;
    gap: 25px;
    margin-bottom: 40px;
  }

  .servicio-boton {
    grid-template-columns: 35px 1fr 25px;
    gap: 15px;
    padding: 25px 5px;
  }

  .servicio-boton:hover {
    padding-left: 10px;
    padding-right: 10px;
  }

  .servicio-titulo {
    line-height: 1.4;
  }

  .servicio-detalle {
    padding: 0 5px 25px 55px;
  }

  .servicio-detalle p {
    text-align: left;
  }

  .servicios-pie {
    margin-top: 40px;
  }

}

</style>
