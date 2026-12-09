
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

      <!-- GUÍAS PRÁCTICAS -->
      <a
        href="https://drive.google.com/drive/folders/11BygEZA_lg9ECl3FsSJuTBIpEmLkYNTT"
        target="_blank"
        rel="noopener noreferrer"
        class="recurso recurso-enlace"
        aria-label="Abrir guías prácticas en Google Drive"
      >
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

        <span class="recurso-estado">
          CONSULTAR GUÍAS ↗
        </span>
      </a>

      <!-- TUTORIALES -->
      <a
        href="https://www.youtube.com/channel/UC92CG5TTp0d36UIspfvGZ8A"
        target="_blank"
        rel="noopener noreferrer"
        class="recurso recurso-enlace"
        aria-label="Visitar el canal de tutoriales de MCH Aria en YouTube"
      >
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

        <span class="recurso-estado">
          VER TUTORIALES ↗
        </span>
      </a>

      <!-- RECOMENDACIONES -->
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

    <!-- NOVEDADES Y PUBLICACIONES -->
    <div class="novedades">

      <div class="novedades-encabezado">
        <div>
          <span class="etiqueta">MCH ARIA · ACTUALIDAD</span>
          <h3>Lo que está pasando en Aria</h3>
          <p>
            Noticias, actividades y proyectos que queremos
            compartir contigo.
          </p>
        </div>

        <span class="novedades-icono">
          <i></i>
          <i></i>
          <i></i>
        </span>
      </div>

      <div class="novedades-contenido">
        <span class="novedades-numero">01</span>

        <div>
          <span class="novedades-tipo">PRÓXIMAMENTE</span>
          <h4>Aquí encontrarás nuestras novedades</h4>
          <p>
            Estamos preparando este espacio para compartir
            próximas actividades, proyectos y noticias
            de MCH Aria.
          </p>
        </div>

        <span class="novedades-flecha">↗</span>
      </div>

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

/* ENCABEZADO */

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
  font-family: var(--fuente-texto);
  font-size: var(--tamano-texto);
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
  font-family: var(--fuente-texto);
  font-size: var(--tamano-etiqueta);
  font-weight: 700;
  letter-spacing: 2px;
}

.recursos h2 {
  margin: 0;
  color: var(--color-marino);
  font-family: var(--fuente-titulos);
  font-size: var(--tamano-h2);
  line-height: 1.2;
  letter-spacing: -1.5px;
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

/* ENLACES DE RECURSOS */

.recurso-enlace {
  color: inherit;
  text-decoration: none;
  cursor: pointer;
}

.recurso-enlace:focus-visible {
  outline: 2px solid var(--color-tecnologico);
  outline-offset: -2px;
  border-radius: 6px;
}

.recurso:hover {
  padding-left: 20px;
  padding-right: 20px;
  background: rgba(255, 255, 255, 0.75);
}

.recurso-enlace:hover .recurso-estado {
  color: var(--color-tecnologico);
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
  font-family: var(--fuente-texto);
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
  font-family: var(--fuente-texto);
  font-size: var(--tamano-etiqueta);
  font-weight: 700;
  letter-spacing: 1.5px;
}

.recurso h3 {
  margin: 7px 0;
  color: var(--color-marino);
  font-family: var(--fuente-titulos);
  font-size: var(--tamano-h3);
}

.recurso-contenido p {
  max-width: 550px;
  margin: 0;
  color: var(--color-texto-secundario);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-texto);
  line-height: 1.7;
}

.recurso-estado {
  color: var(--color-secundario);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-etiqueta);
  font-weight: 700;
  letter-spacing: 1px;
  white-space: nowrap;
  transition: color 0.3s ease;
}

/* NOVEDADES Y PUBLICACIONES */

.novedades {
  margin-top: 65px;
  padding: 38px 42px;
  background: #F8FAFC;
  border: 1px solid #E2E8F0;
  border-radius: 18px;
}

/* ENCABEZADO DE NOVEDADES */

.novedades-encabezado {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 30px;
  margin-bottom: 30px;
}

.novedades-encabezado h3 {
  margin: 12px 0 10px;
  color: var(--color-marino);
  font-family: var(--fuente-titulos);
  font-size: var(--tamano-h3);
  font-weight: 700;
  line-height: 1.3;
  letter-spacing: -0.6px;
}

.novedades-encabezado p {
  max-width: 570px;
  margin: 0;
  color: var(--color-texto-secundario);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-texto);
  line-height: 1.8;
}

/* ICONO DECORATIVO */

.novedades-icono {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-shrink: 0;
}

.novedades-icono i {
  display: block;
  width: 7px;
  height: 28px;
  border-radius: 5px;
  background: #4B83E8;
  opacity: 0.8;
}

.novedades-icono i:nth-child(2) {
  height: 42px;
  background: #3157A4;
}

.novedades-icono i:nth-child(3) {
  height: 19px;
  background: #94B5F0;
}

/* PUBLICACIÓN DESTACADA */

.novedades-contenido {
  display: flex;
  align-items: center;
  gap: 24px;
  padding: 25px 28px;
  background: #FFFFFF;
  border: 1px solid #E2E8F0;
  border-radius: 12px;
  transition:
    transform 0.3s ease,
    border-color 0.3s ease,
    box-shadow 0.3s ease;
}

.novedades-numero {
  color: #4B83E8;
  font-family: var(--fuente-texto);
  font-size: 30px;
  font-weight: 700;
  flex-shrink: 0;
}

.novedades-tipo {
  color: #3157A4;
  font-family: var(--fuente-texto);
  font-size: var(--tamano-etiqueta);
  font-weight: 700;
  letter-spacing: 1.5px;
}

.novedades-contenido h4 {
  margin: 7px 0;
  color: var(--color-marino);
  font-family: var(--fuente-titulos);
  font-size: var(--tamano-boton);
  font-weight: 600;
  line-height: 1.4;
}

.novedades-contenido p {
  margin: 0;
  color: var(--color-texto-secundario);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-texto);
  line-height: 1.7;
  text-align: justify;
}

.novedades-flecha {
  margin-left: auto;
  color: #3157A4;
  font-size: 23px;
  flex-shrink: 0;
  transition: transform 0.3s ease;
}

/* INTERACCIÓN */

@media (hover: hover) and (pointer: fine) {
  .novedades-contenido:hover {
    transform: translateY(-4px);
    border-color: #B8CCED;
    box-shadow: 0 10px 24px rgba(23, 37, 84, 0.07);
  }

  .novedades-contenido:hover .novedades-flecha {
    transform: translate(4px, -4px);
  }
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
  margin: 0;
  color: var(--color-marino);
  font-family: var(--fuente-titulos);
  font-size: var(--tamano-h3);
  font-weight: 600;
}

.recursos-pie a {
  color: var(--color-tecnologico);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-boton);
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
  }

  .etiqueta {
    margin-bottom: 15px;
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

/* RESPONSIVE DE NOVEDADES */

@media (max-width: 768px) {
  .novedades {
    margin-top: 45px;
    padding: 28px 22px;
  }

  .novedades-contenido {
    gap: 16px;
    padding: 22px 18px;
  }

  .novedades-numero {
    font-size: 25px;
  }
}

@media (max-width: 480px) {
  .novedades {
    padding: 24px 17px;
  }

  .novedades-icono {
    display: none;
  }

  .novedades-contenido {
    align-items: flex-start;
    gap: 13px;
    padding: 20px 15px;
  }

  .novedades-numero {
    font-size: 22px;
  }
}

</style>
