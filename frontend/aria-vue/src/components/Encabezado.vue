
<template>
  <header class="encabezado">
    <a href="#inicio" class="marca">
      <span class="marca-mch">MCH</span>
      <span class="marca-aria">ARIA</span>
      <span class="marca-punto"></span>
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
.encabezado {
  width: 100%;
  min-height: 72px;
  padding: 14px 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 24px;
  background: var(--color-blanco);
  border-bottom: 1px solid var(--color-borde);
}

.marca {
  position: relative;
  display: inline-flex;
  align-items: center;
  font-family: var(--fuente-titulos);
  font-size: 23px;
  font-weight: 700;
  letter-spacing: -0.8px;
  white-space: nowrap;
}

.marca-mch {
  color: var(--color-marino);
}

.marca-aria {
  color: var(--color-tecnologico);
  margin-left: 5px;
}

.marca-punto {
  width: 5px;
  height: 5px;
  margin: -17px 0 0 3px;
  border-radius: 50%;
  background: var(--color-azul);
}

.navegacion {
  display: flex;
  align-items: center;
  gap: 25px;
}

.navegacion a {
  position: relative;
  color: var(--color-secundario);
  font-size: 13px;
  font-weight: 500;
  transition: color 0.3s ease;
}

.navegacion a:hover {
  color: var(--color-tecnologico);
}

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

@media (max-width: 480px) {
  .encabezado {
    padding: 14px 5%;
    gap: 13px;
  }

  .marca {
    font-size: 21px;
  }

  .navegacion {
    gap: 12px 16px;
  }

  .navegacion a {
    font-size: 12px;
  }

  .navegacion .enlace-contacto {
    padding: 7px 12px;
  }
}
</style>
