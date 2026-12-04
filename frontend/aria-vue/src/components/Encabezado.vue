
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
  min-height: 88px;
  padding: 20px 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 30px;
  background: var(--color-blanco);
  border-bottom: 1px solid var(--color-borde);
}

.marca {
  position: relative;
  display: inline-flex;
  align-items: center;
  font-family: var(--fuente-titulos);
  font-size: 25px;
  font-weight: 800;
  letter-spacing: -1px;
  white-space: nowrap;
}

.marca-mch {
  color: var(--color-marino);
}

.marca-aria {
  color: var(--color-tecnologico);
  margin-left: 6px;
}

.marca-punto {
  width: 6px;
  height: 6px;
  margin: -20px 0 0 3px;
  border-radius: 50%;
  background: var(--color-azul);
}

.navegacion {
  display: flex;
  align-items: center;
  gap: 30px;
}

.navegacion a {
  position: relative;
  color: var(--color-secundario);
  font-size: 14px;
  font-weight: 500;
  transition: color 0.3s ease;
}

.navegacion a:hover {
  color: var(--color-tecnologico);
}

.navegacion .enlace-contacto {
  padding: 11px 20px;
  color: var(--color-blanco);
  background: var(--color-tecnologico);
  border-radius: 5px;
}

.navegacion .enlace-contacto:hover {
  background: var(--color-azul);
  color: var(--color-blanco);
}

@media (max-width: 850px) {
  .encabezado {
    flex-direction: column;
    gap: 20px;
  }

  .navegacion {
    flex-wrap: wrap;
    justify-content: center;
    gap: 16px 22px;
  }
}
</style>
