
<script setup>
import { ref } from 'vue'

const nombre = ref('')
const correo = ref('')
const servicio = ref('')
const mensaje = ref('')

function enviarFormulario() {
  alert('Próximamente podrás enviar tu solicitud desde aquí.')
}
</script>

<template>
  <section id="contacto" class="contacto">

    <div class="contacto-encabezado">
      <span class="etiqueta">ESTAMOS PARA AYUDARTE</span>

      <h2>
        Hablemos de
        <span>tu próximo proyecto.</span>
      </h2>

      <p>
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
    </div>

    <div class="contacto-formulario">
      <h3>Cuéntanos sobre tu proyecto</h3>

      <p class="formulario-descripcion">
        Completa los siguientes datos para conocer
        un poco más sobre lo que necesitas.
      </p>

      <form @submit.prevent="enviarFormulario">

        <div class="campo">
          <label for="nombre">Nombre</label>
          <input
            id="nombre"
            v-model="nombre"
            type="text"
            placeholder="¿Cómo te llamas?"
            required
          >
        </div>

        <div class="campo">
          <label for="correo">Correo electrónico</label>
          <input
            id="correo"
            v-model="correo"
            type="email"
            placeholder="ejemplo@correo.com"
            required
          >
        </div>

        <div class="campo">
          <label for="servicio">¿Qué servicio te interesa?</label>
          <select id="servicio" v-model="servicio" required>
            <option value="" disabled>Selecciona una opción</option>
            <option value="Desarrollo web">Desarrollo web</option>
            <option value="Formateo de laptops">Formateo de laptops</option>
            <option value="Instalación de programas">Instalación de programas</option>
            <option value="Asesorías digitales">Asesorías digitales</option>
            <option value="Otro">Otro / No estoy seguro</option>
          </select>
        </div>

        <div class="campo">
          <label for="mensaje">Cuéntanos un poco más</label>
          <textarea
            id="mensaje"
            v-model="mensaje"
            rows="5"
            placeholder="Describe brevemente qué necesitas..."
            required
          ></textarea>
        </div>

        <button type="submit" class="boton-enviar">
          Enviar mensaje
          <span>→</span>
        </button>

        <p class="formulario-nota">
          Tus datos serán tratados con respeto y privacidad.
        </p>

      </form>
    </div>

  </section>
</template>

<style scoped>
.contacto {
  padding: 110px 8%;
  display: grid;
  grid-template-columns: 0.9fr 1.1fr;
  align-items: start;
  gap: 100px;
}

.contacto-encabezado {
  position: sticky;
  top: 40px;
}

.etiqueta {
  display: block;
  margin-bottom: 20px;
  color: var(--color-tecnologico);
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 2px;
}

.contacto h2 {
  font-size: clamp(35px, 4vw, 52px);
  line-height: 1.2;
  letter-spacing: -1.5px;
  margin-bottom: 25px;
}

.contacto h2 span {
  display: block;
  color: var(--color-tecnologico);
}

.contacto-encabezado > p {
  color: var(--color-texto-secundario);
  font-size: 16px;
  line-height: 1.9;
}

.contacto-mensaje {
  display: flex;
  gap: 18px;
  align-items: stretch;
  margin-top: 45px;
}

.mensaje-linea {
  width: 3px;
  flex-shrink: 0;
  background: var(--gradiente);
}

.contacto-mensaje p {
  color: var(--color-secundario);
  font-size: 14px;
  line-height: 1.8;
}

.contacto-formulario {
  padding: 40px;
  background: var(--color-superficie-hover);
}

.contacto-formulario h3 {
  font-size: 23px;
  margin-bottom: 10px;
}

.formulario-descripcion {
  color: var(--color-texto-secundario);
  font-size: 14px;
  line-height: 1.7;
  margin-bottom: 30px;
}

.campo {
  display: flex;
  flex-direction: column;
  gap: 9px;
  margin-bottom: 22px;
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
  padding: 13px 15px;
  border: 1px solid var(--color-borde);
  border-radius: 3px;
  outline: none;
  color: var(--color-texto);
  background: white;
  font-family: var(--fuente-texto);
  font-size: 14px;
  transition: border-color 0.3s ease;
}

.campo input:focus,
.campo select:focus,
.campo textarea:focus {
  border-color: var(--color-tecnologico);
}

.campo textarea {
  resize: vertical;
  min-height: 120px;
}

.campo input::placeholder,
.campo textarea::placeholder {
  color: #94A3B8;
}

.boton-enviar {
  width: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 20px;
  border: none;
  border-radius: 3px;
  background: var(--color-tecnologico);
  color: white;
  font-family: var(--fuente-texto);
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.3s ease;
}

.boton-enviar:hover {
  background: var(--color-azul);
}

.boton-enviar span {
  font-size: 20px;
}

.formulario-nota {
  margin-top: 18px;
  color: var(--color-secundario);
  font-size: 11px;
  text-align: center;
}

@media (max-width: 850px) {
  .contacto {
    grid-template-columns: 1fr;
    gap: 50px;
    padding: 80px 7%;
  }

  .contacto-encabezado {
    position: static;
  }
}

@media (max-width: 500px) {
  .contacto-formulario {
    padding: 25px 20px;
  }
}
</style>
