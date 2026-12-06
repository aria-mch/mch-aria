
<script setup>
import { ref } from 'vue'

const nombre = ref('')
const correo = ref('')
const telefono = ref('')
const servicio = ref('')
const mensaje = ref('')

function enviarFormulario() {
  alert('Próximamente podrás enviar tu solicitud desde aquí.')
}
</script>

<template>
  <section id="contacto" class="contacto">

    <!-- PRESENTACIÓN -->
    <div class="contacto-encabezado">

      <span class="etiqueta">ESTAMOS PARA AYUDARTE</span>

      <h2>
        Hablemos de
        <span>tu próximo proyecto.</span>
      </h2>

      <p class="contacto-introduccion">
        Cada proyecto comienza con una idea.
        Cuéntanos qué necesitas y exploremos
        juntos una solución adecuada.
      </p>

      <div class="contacto-mensaje">
        <span class="mensaje-linea"></span>
        <p>
          Nos interesa conocer tus necesidades
          y encontrar una alternativa que tenga sentido
          para ti.
        </p>
      </div>

      <div class="contacto-detalle">
        <span class="detalle-linea"></span>
        <span class="detalle-linea"></span>
        <span class="detalle-linea"></span>
      </div>

    </div>

    <!-- FORMULARIO -->
    <div class="contacto-formulario">

      <div class="formulario-encabezado">
        <span class="formulario-etiqueta">CUÉNTANOS</span>
        <h3>Cuéntanos sobre tu proyecto</h3>

        <p class="formulario-descripcion">
          Completa los siguientes datos para conocer
          un poco más sobre lo que necesitas.
        </p>
      </div>

      <form id="formulario-solicitud" @submit.prevent="enviarFormulario">

        <div class="campos-principales">

          <div class="campo">
            <label for="nombre">Nombre</label>
            <input
              type="text"
              id="nombre"
              name="nombre"
              v-model="nombre"
              placeholder="¿Cómo te llamas?"
              required
            >
          </div>

          <div class="campo">
            <label for="correo">Correo electrónico</label>
            <input
              type="email"
              id="correo"
              name="correo"
              v-model="correo"
              placeholder="ejemplo@correo.com"
              required
            >
          </div>

        </div>

        <div class="campo">
          <label for="telefono">Teléfono</label>
          <input
            type="tel"
            id="telefono"
            name="telefono"
            v-model="telefono"
            placeholder="Tu número de contacto"
          >
        </div>

        <div class="campo">
          <label for="id_servicio">Servicio de interés</label>
          <select
            id="id_servicio"
            name="id_servicio"
            v-model="servicio"
            required
          >
            <option value="" disabled>Selecciona un servicio</option>
          </select>
        </div>

        <div class="campo">
          <label for="mensaje">Cuéntanos qué necesitas</label>
          <textarea
            id="mensaje"
            name="mensaje"
            v-model="mensaje"
            rows="5"
            placeholder="Describe brevemente qué necesitas..."
          ></textarea>
        </div>

        <button type="submit" class="boton-enviar">
          <span>Enviar solicitud</span>
          <span class="boton-flecha">→</span>
        </button>

        <p class="formulario-nota">
          Tus datos serán tratados con respeto y privacidad.
        </p>

      </form>

    </div>

  </section>
</template>

<style scoped>
/* SECCIÓN */

.contacto {
  position: relative;
  padding: 100px 8% 35px;
  display: grid;
  grid-template-columns: 0.9fr 1.1fr;
  align-items: center;
  gap: 85px;
  background: #F8FAFC;
}

/* PRESENTACIÓN */

.contacto-encabezado {
  position: relative;
  padding: 20px 0;
}

.etiqueta {
  display: block;
  margin-bottom: 22px;
  color: var(--color-tecnologico);
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 2px;
}

.contacto h2 {
  max-width: 520px;
  font-size: clamp(35px, 4vw, 52px);
  line-height: 1.2;
  letter-spacing: -1.5px;
  margin: 0 0 25px;
  color: var(--color-marino);
}

.contacto h2 span {
  display: block;
  color: var(--color-tecnologico);
}

.contacto-introduccion {
  max-width: 450px;
  color: var(--color-texto-secundario);
  font-size: 16px;
  line-height: 1.9;
}

.contacto-mensaje {
  display: flex;
  gap: 18px;
  align-items: stretch;
  max-width: 410px;
  margin-top: 40px;
  padding: 20px 22px;
  background: white;
  border: 1px solid #E2E8F0;
  border-radius: 5px;
}

.mensaje-linea {
  width: 3px;
  flex-shrink: 0;
  background: var(--color-azul);
  border-radius: 5px;
}

.contacto-mensaje p {
  margin: 0;
  color: var(--color-secundario);
  font-size: 14px;
  line-height: 1.8;
}

/* DETALLE GRÁFICO */

.contacto-detalle {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-top: 45px;
}

.detalle-linea {
  display: block;
  height: 3px;
  border-radius: 5px;
  background: var(--color-azul);
}

.detalle-linea:nth-child(1) {
  width: 48px;
}

.detalle-linea:nth-child(2) {
  width: 25px;
  opacity: 0.55;
}

.detalle-linea:nth-child(3) {
  width: 12px;
  opacity: 0.3;
}

/* TARJETA DEL FORMULARIO */

.contacto-formulario {
  padding: 42px;
  background:white;
  border: 1px solid #E2E8F0;
  border-radius: 8px;
  box-shadow: 0 12px 35px rgba(23, 37, 84, 0.06);
}

.formulario-encabezado {
  margin-bottom: 30px;
}

.formulario-etiqueta {
  display: block;
  margin-bottom: 12px;
  color: var(--color-tecnologico);
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 1.8px;
}

.contacto-formulario h3 {
  margin: 0 0 10px;
  color: var(--color-marino);
  font-size: 24px;
  line-height: 1.3;
}

.formulario-descripcion {
  margin: 0;
  color: var(--color-texto-secundario);
  font-size: 14px;
  line-height: 1.7;
}

/* CAMPOS */

.campos-principales {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 18px;
}

.campo {
  display: flex;
  flex-direction: column;
  gap: 9px;
  margin-bottom: 22px;
  min-width: 0;
}

.campo label {
  color: var(--color-marino);
  font-size: 13px;
  font-weight: 600;
}

.campo input,
.campo select,
.campo textarea {
  width: 100%;
  box-sizing: border-box;
  padding: 14px 15px;
  border: 1px solid #DCE3ED;
  border-radius: 5px;
  outline: none;
  color: var(--color-texto);
  background: #FAFCFF;
  font-family: var(--fuente-texto);
  font-size: 14px;
  transition: border-color 0.25s ease, background 0.25s ease,
    box-shadow 0.25s ease;
}

.campo input,
.campo select {
  min-height: 48px;
}

.campo input:focus,
.campo select:focus,
.campo textarea:focus {
  border-color: var(--color-tecnologico);
  background: white;
  box-shadow: 0 0 0 3px rgba(75, 131, 232, 0.10);
}

.campo textarea {
  resize: vertical;
  min-height: 125px;
  line-height: 1.6;
}

.campo input::placeholder,
.campo textarea::placeholder {
  color: #94A3B8;
}

/* BOTÓN */

.boton-enviar {
  width: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 20px;
  border: none;
  border-radius: 5px;
  background: var(--color-tecnologico);
  color: white;
  font-family: var(--fuente-texto);
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.3s ease, transform 0.3s ease;
}

.boton-enviar:hover {
  background: var(--color-azul);
  transform: translateY(-2px);
}

.boton-flecha {
  font-size: 21px;
  transition: transform 0.3s ease;
}

.boton-enviar:hover .boton-flecha {
  transform: translateX(4px);
}

/* NOTA */

.formulario-nota {
  margin: 18px 0 0;
  color: var(--color-secundario);
  font-size: 11px;
  text-align: center;
}

/* TABLET */

@media (max-width: 1000px) {
  .contacto {
    grid-template-columns: 1fr 1.2fr;
    gap: 45px;
    padding: 80px 6%;
  }

  .contacto-formulario {
    padding: 32px;
  }

  .campos-principales {
    grid-template-columns: 1fr;
    gap: 0;
  }
}

/* CELULAR */

@media (max-width: 750px) {
  .contacto {
    grid-template-columns: 1fr;
    gap: 40px;
    padding: 70px 7%;
  }

  .contacto-encabezado {
    padding: 0;
  }

  .contacto h2 {
    font-size: 38px;
  }

  .contacto-introduccion {
    font-size: 15px;
  }

  .contacto-mensaje {
    margin-top: 28px;
  }

  .contacto-detalle {
    margin-top: 25px;
  }

  .contacto-formulario {
    padding: 28px 22px;
  }

  .campos-principales {
    grid-template-columns: 1fr;
    gap: 0;
  }
}

@media (max-width: 400px) {
  .contacto h2 {
    font-size: 33px;
  }

  .contacto-formulario {
    padding: 24px 17px;
  }
}
</style>
