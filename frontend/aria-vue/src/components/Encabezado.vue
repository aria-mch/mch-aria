
<script setup>
import logoAria from '../assets/images/ari-inicio.jpg'
</script>

<template>
  <header class="encabezado">
    <a href="#inicio" class="marca">
      <img :src="logoAria" alt="MCH Aria - Tecnología y Soluciones Digitales" />
    </a>

    <nav class="navegacion">
      <a href="#inicio">Inicio</a>
      <a href="#servicios">Servicios</a>
      <a href="#nosotros">Nosotros</a>
      <a href="#portafolio">Portafolio</a>
      <a href="#recursos">Recursos</a>
      <a href="#contacto" class="enlace-contacto">Contacto</a>
    </nav>
  </header>
</template>

<style scoped>
/* ENCABEZADO */

.encabezado {
  width: 100%;
  min-height: 72px;
  padding: 12px 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 24px;
  background: var(--color-blanco);
  border-bottom: 1px solid var(--color-borde);
}

/* LOGO */

.marca {
  display: flex;
  align-items: center;
  flex-shrink: 0;
}

.marca img {
  display: block;
  width: 155px;
  height: 48px;
  object-fit: contain;
}

/* NAVEGACIÓN */

.navegacion {
  display: flex;
  align-items: center;
  gap: 25px;
}

.navegacion a {
  position: relative;
  color: var(--color-secundario);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-boton);
  font-weight: 500;
  transition: color 0.3s ease;
}

.navegacion a:hover {
  color: var(--color-tecnologico);
}

/* BOTÓN CONTACTO */

.navegacion .enlace-contacto {
  padding: 9px 17px;
  color: var(--color-blanco);
  background: var(--color-tecnologico);
  border-radius: 4px;
}

.navegacion .enlace-contacto:hover {
  background: var(--color-azul);
  color: var(--color-blanco);
}

/* TABLET */

@media (max-width: 850px) {
  .encabezado {
    min-height: auto;
    padding: 16px 5%;
    flex-direction: column;
    gap: 15px;
  }

  .navegacion {
    width: 100%;
    flex-wrap: wrap;
    justify-content: center;
    gap: 13px 20px;
  }
}

/* CELULAR */

@media (max-width: 480px) {
  .encabezado {
    padding: 14px 5%;
    gap: 13px;
  }

  .marca img {
    width: 145px;
    height: 44px;
  }

  .navegacion {
    gap: 12px 16px;
  }

  .navegacion .enlace-contacto {
    padding: 7px 12px;
  }
}
</style>
