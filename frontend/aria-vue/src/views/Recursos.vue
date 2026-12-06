
<template>
  <section id="recursos" class="recursos">

    <!-- ENCABEZADO -->
    <div class="recursos-encabezado">

      <div class="recursos-titulo">
        <span class="etiqueta">APRENDE Y EXPLORA</span>

        <h2>
          Conocimiento que
          <span>impulsa nuevas ideas.</span>
        </h2>
      </div>

      <p class="recursos-descripcion">
        Compartimos contenido y herramientas que
        te ayudarán a descubrir nuevas posibilidades
        y aprovechar mejor la tecnología.
      </p>

    </div>

    <!-- LISTA DE RECURSOS -->
    <div class="recursos-lista">

      <article class="recurso">
        <div class="recurso-icono">
          <span>01</span>
          <div class="icono-documento">
            <i></i>
            <i></i>
            <i></i>
          </div>
        </div>

        <div class="recurso-contenido">
          <span class="recurso-tipo">GUÍAS PRÁCTICAS</span>
          <h3>Aprende paso a paso</h3>
          <p>
            Materiales sencillos para conocer y utilizar
            distintas herramientas digitales.
          </p>
        </div>

        <span class="recurso-estado">PRÓXIMAMENTE</span>
      </article>

      <article class="recurso">
        <div class="recurso-icono">
          <span>02</span>
          <div class="icono-play">
            <i></i>
          </div>
        </div>

        <div class="recurso-contenido">
          <span class="recurso-tipo">TUTORIALES</span>
          <h3>Explora nuevas herramientas</h3>
          <p>
            Contenido visual para comprender procesos,
            funciones y soluciones tecnológicas.
          </p>
        </div>

        <span class="recurso-estado">PRÓXIMAMENTE</span>
      </article>

      <article class="recurso">
        <div class="recurso-icono">
          <span>03</span>
          <div class="icono-ideas">
            <i></i>
            <i></i>
            <i></i>
          </div>
        </div>

        <div class="recurso-contenido">
          <span class="recurso-tipo">RECOMENDACIONES</span>
          <h3>Recursos para tu día a día</h3>
          <p>
            Aplicaciones, herramientas y consejos
            para facilitar tus actividades digitales.
          </p>
        </div>

        <span class="recurso-estado">PRÓXIMAMENTE</span>
      </article>

    </div>

    <!-- CIERRE -->
    <div class="recursos-pie">
      <p>
        ¿Hay algún tema que te gustaría aprender?
      </p>
      <a href="#contacto">Compártelo con nosotros →</a>
    </div>

  </section>
</template>

<style scoped>
/* SECCIÓN */

.recursos {
  padding: 75px 8% 90px;
  background: var(--color-superficie-hover);
}

/* ENCABEZADO: TÍTULO IZQUIERDA Y DESCRIPCIÓN DERECHA */

.recursos-encabezado {
  display: grid;
  grid-template-columns: 0.9fr 1.1fr;
  gap: 100px;
  align-items: end;
  margin-bottom: 55px;
}

.recursos-descripcion {
  max-width: 520px;
  margin: 0;
  color: var(--color-texto-secundario);
  font-size: 16px;
  line-height: 1.9;
}

.recursos-titulo {
  max-width: 550px;
  text-align: left;
}

.etiqueta {
  display: block;
  margin-bottom: 20px;
  color: var(--color-tecnologico);
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 2px;
}

.recursos h2 {
  font-size: clamp(32px, 4vw, 48px);
  line-height: 1.2;
  letter-spacing: -1.5px;
  margin: 0;
}

.recursos h2 span {
  display: block;
  color: var(--color-tecnologico);
}

/* LISTA DE RECURSOS */

.recursos-lista {
  border-top: 1px solid var(--color-borde);
}

.recurso {
  display: grid;
  grid-template-columns: 110px 1fr auto;
  align-items: center;
  gap: 30px;
  padding: 30px 10px;
  border-bottom: 1px solid var(--color-borde);
  transition: background 0.3s ease, padding 0.3s ease;
}

.recurso:hover {
  padding-left: 20px;
  padding-right: 20px;
  background: rgba(255, 255, 255, 0.75);
}

/* ICONOS */

.recurso-icono {
  position: relative;
  height: 80px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: white;
}

.recurso-icono > span {
  position: absolute;
  top: 5px;
  left: 8px;
  color: var(--color-azul);
  font-size: 10px;
  font-weight: 700;
}

.icono-documento {
  width: 35px;
  padding: 10px 7px;
  border: 1px solid var(--color-tecnologico);
}

.icono-documento i {
  display: block;
  height: 3px;
  margin: 5px 0;
  background: var(--color-azul);
}

.icono-play {
  width: 38px;
  height: 38px;
  display: grid;
  place-items: center;
  border: 2px solid var(--color-tecnologico);
  border-radius: 50%;
}

.icono-play i {
  width: 0;
  height: 0;
  margin-left: 4px;
  border-top: 7px solid transparent;
  border-bottom: 7px solid transparent;
  border-left: 10px solid var(--color-tecnologico);
}

.icono-ideas {
  display: flex;
  align-items: end;
  gap: 5px;
  height: 35px;
}

.icono-ideas i {
  width: 8px;
  background: var(--color-azul);
}

.icono-ideas i:nth-child(1) {
  height: 45%;
}

.icono-ideas i:nth-child(2) {
  height: 75%;
}

.icono-ideas i:nth-child(3) {
  height: 100%;
}

/* CONTENIDO */

.recurso-tipo {
  color: var(--color-tecnologico);
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 1.5px;
}

.recurso h3 {
  margin: 7px 0;
  font-size: 19px;
}

.recurso-contenido p {
  max-width: 550px;
  margin: 0;
  color: var(--color-texto-secundario);
  font-size: 14px;
  line-height: 1.7;
}

.recurso-estado {
  color: var(--color-secundario);
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 1px;
  white-space: nowrap;
}

/* CIERRE */

.recursos-pie {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
  margin-top: 35px;
}

.recursos-pie p {
  color: var(--color-marino);
  font-size: 15px;
  font-weight: 600;
}

.recursos-pie a {
  color: var(--color-tecnologico);
  font-size: 14px;
  font-weight: 600;
  text-decoration: none;
}

.recursos-pie a:hover {
  color: var(--color-azul);
}

/* TABLET */

@media (max-width: 900px) {
  .recursos-encabezado {
    gap: 45px;
  }

  .recurso {
    grid-template-columns: 90px 1fr auto;
    gap: 20px;
  }
}

/* CELULAR */

@media (max-width: 700px) {
  .recursos {
    padding: 60px 7% 70px;
  }

  .recursos-encabezado {
    grid-template-columns: 1fr;
    gap: 18px;
    margin-bottom: 40px;
  }

  .recursos-titulo {
    grid-row: 1;
  }

  .recursos-descripcion {
    grid-row: 2;
    font-size: 14px;
    line-height: 1.8;
  }

  .etiqueta {
    margin-bottom: 15px;
  }

  .recursos h2 {
    font-size: 34px;
  }

  .recurso {
    grid-template-columns: 75px 1fr;
    gap: 18px;
    padding: 25px 5px;
  }

  .recurso-icono {
    height: 70px;
  }

  .recurso-estado {
    grid-column: 2;
    margin-top: -10px;
  }

  .recursos-pie {
    align-items: flex-start;
    flex-direction: column;
    gap: 12px;
  }
}
</style>
