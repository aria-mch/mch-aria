
<script setup>
import logoAria from '../assets/images/aria-pie.png'
</script>

<template>
  <footer class="pie-pagina">

    <div class="pie-contenido">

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

      <div class="pie-enlaces">
        <h3>Explora</h3>
        <a href="#inicio">Inicio</a>
        <a href="#servicios">Servicios</a>
        <a href="#nosotros">Nosotros</a>
        <a href="#portafolio">Portafolio</a>
      </div>

      <div class="pie-enlaces">
        <h3>Conoce más</h3>
        <a href="#recursos">Recursos</a>
        <a href="#preguntas-frecuentes">Preguntas frecuentes</a>
        <a href="#contacto">Contacto</a>
      </div>

    </div>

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
.pie-pagina {
  padding: 65px 8% 25px;
  background: var(--color-marino);
  color: white;
}

.pie-contenido {
  display: grid;
  grid-template-columns: 1.5fr 1fr 1fr;
  gap: 60px;
  padding-bottom: 50px;
}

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
  font-size: 14px;
  line-height: 1.8;
}

.pie-enlaces {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 13px;
}

.pie-enlaces h3 {
  margin-bottom: 8px;
  color: white;
  font-size: 15px;
}

.pie-enlaces a {
  color: #CBD5E1;
  font-size: 13px;
  transition: color 0.3s ease;
}

.pie-enlaces a:hover {
  color: #80A9FF;
}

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
  font-size: 12px;
}

.pie-inferior a:hover {
  color: white;
}

@media (max-width: 700px) {
  .pie-pagina {
    padding: 50px 7% 25px;
  }

  .pie-contenido {
    grid-template-columns: 1fr 1fr;
    gap: 35px;
  }

  .pie-marca {
    grid-column: 1 / -1;
  }

  .marca img {
    width: 145px;
    height: 50px;
  }

  .pie-inferior {
    align-items: flex-start;
    flex-direction: column;
  }
}
</style>
