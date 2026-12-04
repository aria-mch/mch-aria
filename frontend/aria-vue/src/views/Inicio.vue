
<template>
  <section id="inicio" class="inicio">

    <div class="inicio-contenido">
      <span class="etiqueta">
        TECNOLOGÍA Y SOLUCIONES DIGITALES
      </span>

      <h1>
        Ideas que se convierten en
        <span>soluciones digitales.</span>
      </h1>

      <p>
        Impulsamos a personas y pequeños negocios mediante
        soluciones tecnológicas diseñadas para sus necesidades.
      </p>

      <div class="inicio-acciones">
        <a href="#servicios" class="boton-principal">
          Conoce nuestros servicios
        </a>

        <a href="#contacto" class="boton-secundario">
          Hablemos de tu proyecto →
        </a>
      </div>
    </div>

    <div class="inicio-visual">
      <div class="visual-linea"></div>
      <div class="visual-circulo"></div>
      <span class="visual-texto">MCH ARIA</span>
      <span class="visual-numero">01 / 06</span>
    </div>

  </section>
</template>

<style scoped>
.inicio {
  min-height: 620px;
  padding: 100px 8%;
  display: grid;
  grid-template-columns: 1.1fr 0.9fr;
  align-items: center;
  gap: 60px;
  overflow: hidden;
}

.inicio-contenido {
  max-width: 650px;
}

.etiqueta {
  display: inline-block;
  margin-bottom: 25px;
  color: var(--color-tecnologico);
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 2px;
}

.inicio h1 {
  font-size: clamp(38px, 5vw, 65px);
  line-height: 1.12;
  letter-spacing: -2px;
  margin-bottom: 25px;
}

.inicio h1 span {
  display: block;
  color: var(--color-tecnologico);
}

.inicio-contenido p {
  max-width: 500px;
  color: var(--color-texto-secundario);
  font-size: 17px;
  line-height: 1.8;
}

.inicio-acciones {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 25px;
  margin-top: 35px;
}

.boton-principal {
  padding: 14px 23px;
  background: var(--color-tecnologico);
  color: white;
  border-radius: 4px;
  font-size: 14px;
  transition: background 0.3s ease;
}

.boton-principal:hover {
  background: var(--color-azul);
}

.boton-secundario {
  color: var(--color-marino);
  font-size: 14px;
  font-weight: 600;
}

.inicio-visual {
  min-height: 360px;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--color-superficie-hover);
  overflow: hidden;
}

.visual-linea {
  position: absolute;
  width: 75%;
  height: 75%;
  border: 1px solid rgba(49, 87, 164, 0.25);
  transform: rotate(45deg);
}

.visual-circulo {
  width: 180px;
  height: 180px;
  border: 2px solid var(--color-azul);
  border-radius: 50%;
  position: relative;
}

.visual-texto {
  position: absolute;
  font-family: var(--fuente-titulos);
  font-size: 25px;
  font-weight: 800;
  color: var(--color-marino);
  letter-spacing: 3px;
}

.visual-numero {
  position: absolute;
  right: 20px;
  bottom: 20px;
  color: var(--color-secundario);
  font-size: 11px;
  letter-spacing: 2px;
}

@media (max-width: 850px) {
  .inicio {
    grid-template-columns: 1fr;
    padding: 70px 7%;
    gap: 45px;
  }

  .inicio-visual {
    min-height: 280px;
  }
}

@media (max-width: 480px) {
  .inicio h1 {
    letter-spacing: -1px;
  }

  .inicio-acciones {
    align-items: flex-start;
    flex-direction: column;
  }
}
</style>
