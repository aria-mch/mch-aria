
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

  </section>
</template>

<style scoped>
.inicio {
  min-height: 650px;
  padding: 100px 8%;
  display: flex;
  align-items: center;
  position: relative;
  overflow: hidden;

  background-image:
    linear-gradient(
      rgba(255, 255, 255, 0.01),
      rgba(255, 255, 255, 0.01)
    ),
    url('/src/assets/images/hero-aria.png');

  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}

.inicio-contenido {
  position: relative;
  z-index: 1;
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
  font-size: clamp(35px, 4.5vw, 58px);
  line-height: 1.18;
  letter-spacing: -1.5px;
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

/* Integración inferior */
.inicio::after {
  content: "";
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 150px;
  pointer-events: none;
  background: linear-gradient(
    to bottom,
    transparent,
    #f1f5f9
  );
}

@media (max-width: 850px) {
  .inicio {
    min-height: 600px;
    padding: 80px 7%;
    background-position: 60% center;
  }
}

@media (max-width: 480px) {
  .inicio {
    min-height: 580px;
    padding: 65px 7%;
    background-position: 65% center;
  }

  .inicio h1 {
    letter-spacing: -1px;
  }

  .inicio-acciones {
    align-items: flex-start;
    flex-direction: column;
  }
}
@media (max-width: 480px) {
  .inicio {
    min-height: 620px;
    padding: 75px 7% 110px;
    background-position: 96% center;
  }

  .inicio-contenido {
    max-width: 100%;
  }

  .etiqueta {
    font-size: 10px;
    letter-spacing: 1.5px;
    margin-bottom: 20px;
  }

  .inicio h1 {
    font-size: clamp(34px, 9vw, 42px);
    line-height: 1.15;
    letter-spacing: -1px;
    margin-bottom: 20px;
  }

  .inicio-contenido p {
    font-size: 15px;
    line-height: 1.7;
  }

  .inicio-acciones {
    align-items: flex-start;
    flex-direction: column;
    gap: 20px;
    margin-top: 28px;
  }

  .boton-principal {
    padding: 13px 18px;
  }
  .inicio-contenido {
  background: rgba(255, 255, 255, 0.78);
  padding: 20px;
  border-radius: 8px;
}

.inicio-contenido p {
  color: var(--color-marino);
}
}
</style>
