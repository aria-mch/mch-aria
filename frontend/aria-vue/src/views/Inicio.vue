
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

/* =================================
   INICIO - COMPUTADORA
================================= */

.inicio {
  min-height: 680px;
  padding: 100px 8%;

  display: flex;
  align-items: center;

  position: relative;
  overflow: hidden;

  background-image:
    linear-gradient(
      90deg,
      rgba(23, 37, 84, 0.62) 0%,
      rgba(23, 37, 84, 0.57) 50%,
      rgba(23, 37, 84, 0.52) 100%
    ),
    url('../assets/images/inicio2.png');

  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}

/* CONTENIDO */

.inicio-contenido {
  position: relative;
  z-index: 1;

  width: 100%;
  max-width: 700px;
}

.etiqueta {
  display: inline-block;
  margin-bottom: 24px;

  color: white;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 2px;
}

/* TÍTULO PRINCIPAL */

.inicio h1 {
  max-width: 700px;

  font-family: 'Playfair Display', serif;
  font-weight: 600;

  color: white;
  font-size: clamp(40px, 3.7vw, 64px);
  line-height: 1.12;
  letter-spacing: -1.2px;

  margin-bottom: 25px;

  text-shadow: 0 2px 15px rgba(0, 0, 0, 0.18);
}

.inicio h1 span {
  display: block;
  color: var(--color-azul);
}

.inicio-contenido p {
  max-width: 540px;

  color: white;
  font-size: 17px;
  line-height: 1.8;

  text-shadow: 0 1px 8px rgba(0, 0, 0, 0.2);
}

/* BOTONES */

.inicio-acciones {
  display: flex;
  align-items: center;
  flex-wrap: wrap;

  gap: 28px;
  margin-top: 35px;
}

.boton-principal {
  display: inline-flex;
  align-items: center;
  justify-content: center;

  padding: 15px 25px;

  background: var(--color-tecnologico);
  color: white;

  border: 1px solid transparent;
  border-radius: 5px;

  font-size: 14px;
  font-weight: 600;
  text-decoration: none;

  transition: background 0.3s ease, transform 0.3s ease;
}

.boton-principal:hover {
  background: var(--color-azul);
  transform: translateY(-2px);
}

.boton-secundario {
  color: white;

  font-size: 14px;
  font-weight: 600;
  text-decoration: none;

  transition: color 0.3s ease;
}

.boton-secundario:hover {
  color: var(--color-azul);
}

/* TRANSICIÓN INFERIOR */

.inicio::after {
  content: "";

  position: absolute;
  bottom: 0;
  left: 0;

  width: 100%;
  height: 100px;

  pointer-events: none;

  background: linear-gradient(
    to bottom,
    transparent,
    #f1f5f9
  );
}

/* =================================
   TABLET
================================= */

@media (max-width: 850px) {

  .inicio {
    min-height: 640px;
    padding: 85px 7%;

    background-image:
      linear-gradient(
        90deg,
        rgba(23, 37, 84, 0.68) 0%,
        rgba(23, 37, 84, 0.63) 55%,
        rgba(23, 37, 84, 0.58) 100%
      ),
      url('../assets/images/inicio2.png');

    background-position: 65% center;
  }

  .inicio-contenido {
    max-width: 590px;
  }

  .inicio h1 {
    font-size: clamp(40px, 6vw, 54px);
  }

  .inicio-contenido p {
    max-width: 480px;
    font-size: 16px;
  }

}

/* =================================
   CELULAR
================================= */

@media (max-width: 480px) {

  .inicio {
    min-height: 680px;
    padding: 75px 7% 115px;

    align-items: center;

    background-image:
      linear-gradient(
        90deg,
        rgba(23, 37, 84, 0.78) 0%,
        rgba(23, 37, 84, 0.72) 55%,
        rgba(23, 37, 84, 0.65) 100%
      ),
      url('../assets/images/inicio2.png');

    background-size: cover;
    background-position: 85% center;
    background-repeat: no-repeat;
  }

  /* CONTENIDO REDONDEADO */

  .inicio-contenido {
    width: 100%;
    max-width: 100%;

    padding: 24px 20px;
    box-sizing: border-box;

    background: rgba(23, 37, 84, 0.72);
    border: 1px solid rgba(255, 255, 255, 0.16);
    border-radius: 20px;
  }

  .etiqueta {
    font-size: 10px;
    letter-spacing: 1.4px;
    line-height: 1.7;

    margin-bottom: 20px;
  }

  .inicio h1 {
    max-width: 100%;

    font-family: 'Playfair Display', serif;
    font-weight: 600;

    font-size: clamp(34px, 9vw, 42px);
    line-height: 1.15;
    letter-spacing: -1px;

    margin-bottom: 22px;
  }

  .inicio h1 span {
    margin-top: 5px;
  }

  .inicio-contenido p {
    max-width: 100%;

    font-size: 15px;
    line-height: 1.7;

    color: white;
  }

  /* BOTONES */

  .inicio-acciones {
    width: 100%;

    align-items: stretch;
    flex-direction: column;

    gap: 20px;
    margin-top: 30px;
  }

  .boton-principal {
    width: 100%;

    padding: 15px 18px;

    text-align: center;
    box-sizing: border-box;
  }

  .boton-secundario {
    align-self: flex-start;

    font-size: 14px;
    color: white;
  }

  .inicio::after {
    height: 75px;
  }

}

/* =================================
   CELULARES MUY PEQUEÑOS
================================= */

@media (max-width: 360px) {

  .inicio {
    padding-left: 6%;
    padding-right: 6%;
  }

  .inicio-contenido {
    padding: 20px 16px;
    border-radius: 17px;
  }

  .inicio h1 {
    font-size: 33px;
  }

  .inicio-contenido p {
    font-size: 14px;
  }

}

</style>
