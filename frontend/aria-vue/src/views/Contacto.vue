
<script setup>
const instagram = 'https://www.instagram.com/mch.aria.dig/'
</script>

<template>
  <section id="contacto" class="contacto">

    <!-- PRESENTACIÓN -->
    <div class="contacto-encabezado">

      <span class="etiqueta">ESTAMOS PARA AYUDARTE</span>

      <h2>
        Hablemos de
        <span>lo que necesitas.</span>
      </h2>

      <p class="contacto-introduccion">
        Cada necesidad es diferente.
        Cuéntanos qué buscas y exploremos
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

    <!-- TARJETA DE CONTACTO -->
    <div class="contacto-tarjeta">

      <div class="tarjeta-encabezado">
        <span class="tarjeta-etiqueta">CONTACTO</span>

        <h3>¿En qué podemos ayudarte?</h3>

        <p>
          Ya sea que tengas un proyecto digital, necesites
          apoyo con tu computadora o quieras una asesoría,
          estamos para orientarte.
        </p>
      </div>

      <!-- INSTAGRAM -->
      <a
        :href="instagram"
        target="_blank"
        rel="noopener noreferrer"
        class="contacto-enlace"
        aria-label="Visitar Instagram de MCH Aria"
      >
        <span class="contacto-icono">
          <svg
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="1.7"
            stroke-linecap="round"
            stroke-linejoin="round"
            aria-hidden="true"
          >
            <rect x="3" y="3" width="18" height="18" rx="5" />
            <circle cx="12" cy="12" r="4" />
            <circle cx="18" cy="6" r="0.8" fill="currentColor" />
          </svg>
        </span>

        <span class="contacto-enlace-texto">
          <strong>MCH Aria en Instagram</strong>
          <small>@mch.aria.dig</small>
        </span>

        <span class="contacto-flecha">↗</span>
      </a>

      <!-- UBICACIÓN -->
      <div class="contacto-ubicacion">

        <span class="contacto-icono">
          <svg
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="1.7"
            stroke-linecap="round"
            stroke-linejoin="round"
            aria-hidden="true"
          >
            <path d="M20 10c0 5-8 12-8 12S4 15 4 10a8 8 0 1 1 16 0Z" />
            <circle cx="12" cy="10" r="2.5" />
          </svg>
        </span>

        <span class="contacto-enlace-texto">
          <strong>Ubicación</strong>
          <small>Jerez, Zacatecas, México</small>
        </span>

      </div>

      <p class="tarjeta-nota">
        Escríbenos para conocer nuestros servicios
        y compartirnos tus necesidades.
      </p>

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
  font-family: var(--fuente-texto);
  font-size: var(--tamano-etiqueta);
  font-weight: 700;
  letter-spacing: 2px;
}

.contacto h2 {
  max-width: 520px;
  font-family: var(--fuente-titulos);
  font-size: var(--tamano-h2);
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
  font-family: var(--fuente-texto);
  font-size: var(--tamano-texto);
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
  color: var(--color-texto-secundario);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-texto);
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

/* TARJETA DE CONTACTO */

.contacto-tarjeta {
  padding: 45px 42px;
  background: white;
  border: 1px solid #E2E8F0;
  border-radius: 8px;
  box-shadow: 0 12px 35px rgba(23, 37, 84, 0.06);
}

.tarjeta-encabezado {
  margin-bottom: 32px;
}

.tarjeta-etiqueta {
  display: block;
  margin-bottom: 14px;
  color: var(--color-tecnologico);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-etiqueta);
  font-weight: 700;
  letter-spacing: 1.8px;
}

.contacto-tarjeta h3 {
  margin: 0 0 12px;
  color: var(--color-marino);
  font-family: var(--fuente-titulos);
  font-size: var(--tamano-h3);
  line-height: 1.4;
}

.tarjeta-encabezado p {
  margin: 0;
  color: var(--color-texto-secundario);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-texto);
  line-height: 1.8;
}

/* ENLACES Y UBICACIÓN */

.contacto-enlace,
.contacto-ubicacion {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 19px 20px;
  background: #F8FAFC;
  border: 1px solid #E2E8F0;
  border-radius: 6px;
}

.contacto-enlace {
  color: inherit;
  text-decoration: none;
  transition:
    transform 0.3s ease,
    border-color 0.3s ease,
    box-shadow 0.3s ease;
}

.contacto-ubicacion {
  margin-top: 14px;
}

.contacto-icono {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 48px;
  height: 48px;
  flex-shrink: 0;
  color: var(--color-tecnologico);
  background: white;
  border: 1px solid #E2E8F0;
  border-radius: 6px;
}

.contacto-icono svg {
  width: 25px;
  height: 25px;
}

.contacto-enlace-texto {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.contacto-enlace-texto strong {
  color: var(--color-marino);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-boton);
  font-weight: 600;
}

.contacto-enlace-texto small {
  color: var(--color-texto-secundario);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-etiqueta);
}

.contacto-flecha {
  margin-left: auto;
  color: var(--color-tecnologico);
  font-size: 22px;
  transition: transform 0.3s ease;
}

@media (hover: hover) and (pointer: fine) {
  .contacto-enlace:hover {
    transform: translateY(-3px);
    border-color: #B8CCED;
    box-shadow: 0 10px 24px rgba(23, 37, 84, 0.07);
  }

  .contacto-enlace:hover .contacto-flecha {
    transform: translate(3px, -3px);
  }
}

.contacto-enlace:focus-visible {
  outline: 3px solid rgba(75, 131, 232, 0.35);
  outline-offset: 4px;
}

/* NOTA */

.tarjeta-nota {
  margin: 22px 0 0;
  color: var(--color-texto-secundario);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-etiqueta);
  line-height: 1.7;
  text-align: center;
}

/* TABLET */

@media (max-width: 1000px) {
  .contacto {
    grid-template-columns: 1fr 1.2fr;
    gap: 45px;
    padding: 80px 6%;
  }

  .contacto-tarjeta {
    padding: 32px;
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

  .contacto-mensaje {
    margin-top: 28px;
  }

  .contacto-detalle {
    margin-top: 25px;
  }

  .contacto-tarjeta {
    padding: 28px 22px;
  }
}

@media (max-width: 400px) {
  .contacto-tarjeta {
    padding: 24px 17px;
  }

  .contacto-enlace,
  .contacto-ubicacion {
    gap: 11px;
    padding: 15px;
  }
}
</style>
