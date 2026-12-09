
<script setup>
import logoAria from '../assets/images/aria-pie.png'
</script>

<template>
  <footer class="pie-pagina">

    <div class="pie-contenido">

      <!-- MARCA -->
      <div class="pie-marca">
        <a href="#inicio" class="marca">
          <img
            :src="logoAria"
            alt="MCH Aria - Tecnología y Soluciones Digitales"
          />
        </a>

        <p>
          Tecnología y soluciones digitales
          para personas y pequeños negocios.
        </p>
      </div>

      <!-- NAVEGACIÓN -->
      <div class="pie-enlaces">
        <h3>Explora</h3>
        <a href="#inicio">Inicio</a>
        <a href="#servicios">Servicios</a>
        <a href="#nosotros">Nosotros</a>
        <a href="#portafolio">Portafolio</a>
      </div>

      <!-- INFORMACIÓN -->
      <div class="pie-enlaces">
        <h3>Conoce más</h3>
        <a href="#recursos">Recursos</a>
        <a href="#preguntas-frecuentes">Preguntas frecuentes</a>
        <a href="#contacto">Contacto</a>
      </div>

      <!-- REDES SOCIALES -->
      <div class="pie-redes">
        <h3>Síguenos</h3>

        <a
          href="https://www.instagram.com/mch.aria.dig/"
          target="_blank"
          rel="noopener noreferrer"
          class="red-social"
          aria-label="Visitar Instagram de MCH Aria"
        >
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="19"
            height="19"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="1.8"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <rect x="3" y="3" width="18" height="18" rx="5"/>
            <circle cx="12" cy="12" r="4"/>
            <circle cx="17.5" cy="6.5" r="0.8" fill="currentColor"/>
          </svg>

          <span>@mch.aria.dig</span>
          <span class="red-social-flecha">↗</span>
        </a>

        <p class="pie-redes-descripcion">
          Conoce nuestros proyectos y novedades.
        </p>
      </div>

    </div>

    <!-- PIE INFERIOR -->
    <div class="pie-inferior">
      <p>
        © {{ new Date().getFullYear() }} MCH Aria.
        Todos los derechos reservados.
      </p>

      <a href="#inicio">Volver al inicio ↑</a>
    </div>

  </footer>
</template>

<style scoped>
/* FOOTER */

.pie-pagina {
  padding: 65px 8% 25px;
  background: var(--color-marino);
  color: white;
}

/* CONTENIDO PRINCIPAL */

.pie-contenido {
  display: grid;
  grid-template-columns: 1.5fr 1fr 1fr 1fr;
  gap: 45px;
  padding-bottom: 50px;
}

/* MARCA */

.marca {
  display: inline-flex;
  align-items: center;
}

.marca img {
  display: block;
  width: 155px;
  height: 55px;
  object-fit: contain;
  object-position: left center;
}

.pie-marca p {
  max-width: 300px;
  margin-top: 18px;
  color: #CBD5E1;
  font-family: var(--fuente-texto);
  font-size: var(--tamano-texto);
  line-height: 1.8;
}

/* ENLACES */

.pie-enlaces {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 13px;
}

.pie-enlaces h3,
.pie-redes h3 {
  margin: 0 0 8px;
  color: white;
  font-family: var(--fuente-titulos);
  font-size: var(--tamano-h3);
  font-weight: 600;
}

.pie-enlaces a {
  color: #CBD5E1;
  font-family: var(--fuente-texto);
  font-size: var(--tamano-boton);
  text-decoration: none;
  transition: color 0.3s ease;
}

.pie-enlaces a:hover {
  color: #80A9FF;
}

/* REDES SOCIALES */

.pie-redes {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
}

.red-social {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 10px 12px;
  margin-top: 5px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 8px;
  color: #CBD5E1;
  font-family: var(--fuente-texto);
  font-size: var(--tamano-boton);
  text-decoration: none;
  transition:
    color 0.3s ease,
    border-color 0.3s ease,
    background 0.3s ease,
    transform 0.3s ease;
}

.red-social-flecha {
  margin-left: 5px;
  color: #80A9FF;
  transition: transform 0.3s ease;
}

.red-social:hover {
  color: white;
  border-color: #80A9FF;
  background: rgba(255, 255, 255, 0.07);
  transform: translateY(-3px);
}

.red-social:hover .red-social-flecha {
  transform: translate(2px, -2px);
}

.pie-redes-descripcion {
  max-width: 200px;
  margin-top: 14px;
  color: #CBD5E1;
  font-family: var(--fuente-texto);
  font-size: var(--tamano-texto);
  line-height: 1.7;
}

/* PIE INFERIOR */

.pie-inferior {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
  padding-top: 22px;
  border-top: 1px solid rgba(255, 255, 255, 0.2);
}

.pie-inferior p,
.pie-inferior a {
  color: #CBD5E1;
  font-family: var(--fuente-texto);
  font-size: var(--tamano-etiqueta);
}

.pie-inferior p {
  margin: 0;
}

.pie-inferior a {
  text-decoration: none;
  transition: color 0.3s ease;
}

.pie-inferior a:hover {
  color: white;
}

/* TABLET */

@media (max-width: 1000px) {
  .pie-contenido {
    grid-template-columns: 1.5fr 1fr 1fr;
    gap: 35px;
  }

  .pie-redes {
    grid-column: 2 / -1;
  }
}

/* CELULAR */

@media (max-width: 700px) {
  .pie-pagina {
    padding: 50px 7% 25px;
  }

  .pie-contenido {
    grid-template-columns: 1fr 1fr;
    gap: 35px 25px;
  }

  .pie-marca {
    grid-column: 1 / -1;
  }

  .marca img {
    width: 145px;
    height: 50px;
  }

  .pie-redes {
    grid-column: 1 / -1;
  }

  .pie-inferior {
    align-items: flex-start;
    flex-direction: column;
  }
}
</style>
