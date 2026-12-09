
<template>
  <section id="servicios" class="servicios">

    <div class="servicios-encabezado">

      <div class="encabezado-titulo">
        <span class="etiqueta">QUÉ HACEMOS</span>

        <h2>
          Soluciones digitales
          <span>para necesidades reales.</span>
        </h2>
      </div>

      <div class="encabezado-descripcion">
        <span class="linea-decorativa"></span>

        <p>
          Acompañamos a personas y pequeños negocios
          con herramientas y servicios tecnológicos
          que facilitan su trabajo diario.
        </p>
      </div>

    </div>

    <div class="servicios-lista">

      <article class="servicio">
        <span class="servicio-numero">01</span>

        <div class="servicio-contenido">
          <h3>Desarrollo web</h3>
          <p>
            Creación de sitios web informativos para
            presentar proyectos, servicios y negocios.
          </p>
        </div>

        <span class="servicio-flecha">↗</span>
      </article>

      <article class="servicio">
        <span class="servicio-numero">02</span>

        <div class="servicio-contenido">
          <h3>Formateo de laptops</h3>
          <p>
            Preparación y configuración del sistema operativo
            para recuperar un entorno de trabajo funcional.
          </p>
        </div>

        <span class="servicio-flecha">↗</span>
      </article>

      <article class="servicio">
        <span class="servicio-numero">03</span>

        <div class="servicio-contenido">
          <h3>Instalación y configuración de programas</h3>
          <p>
            Instalación y preparación de herramientas
            digitales de acuerdo con tus necesidades.
          </p>
        </div>

        <span class="servicio-flecha">↗</span>
      </article>

      <article class="servicio">
        <span class="servicio-numero">04</span>

        <div class="servicio-contenido">
          <h3>Asesorías</h3>
          <p>
            Orientación y acompañamiento en herramientas digitales,
            matemáticas y otras áreas de conocimiento, de acuerdo con
            las necesidades académicas y profesionales de cada persona.
          </p>
        </div>

        <span class="servicio-flecha">↗</span>
      </article>

    </div>

  </section>
</template>

<style scoped>

/* =================================
   SECCIÓN
================================= */

.servicios {
  padding: 35px 8% 100px;
  background: var(--color-superficie-hover);
}

/* =================================
   ENCABEZADO
================================= */

.servicios-encabezado {
  display: grid;
  grid-template-columns: 1.1fr 0.9fr;
  align-items: end;
  gap: 70px;
  margin-bottom: 55px;
}

.encabezado-titulo {
  max-width: 650px;
}

.etiqueta {
  display: block;
  margin-bottom: 20px;
  color: var(--color-tecnologico);
  font-size: var(--tamano-etiqueta);
  font-weight: 700;
  letter-spacing: 2px;
}

.servicios h2 {
  font-family: var(--fuente-titulos);
  font-size: var(--tamano-h2);
  line-height: 1.2;
  letter-spacing: -1.5px;
  margin-bottom: 0;
}

.servicios h2 span {
  display: block;
  color: var(--color-tecnologico);
}

.encabezado-descripcion {
  display: flex;
  align-items: stretch;
  gap: 20px;
  padding-bottom: 7px;
}

.linea-decorativa {
  display: block;
  flex-shrink: 0;
  width: 3px;
  background: var(--color-azul);
  border-radius: 5px;
}

.encabezado-descripcion p {
  max-width: 430px;
  color: var(--color-texto-secundario);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-texto);
  line-height: 1.9;
}

/* =================================
   LISTA DE SERVICIOS
================================= */

.servicios-lista {
  border-top: 1px solid var(--color-borde);
}

.servicio {
  display: grid;
  grid-template-columns: 70px 1fr 35px;
  align-items: center;
  gap: 25px;
  padding: 30px 10px;
  border-bottom: 1px solid var(--color-borde);
  transition: padding 0.3s ease, background 0.3s ease;
}

.servicio:hover {
  padding-left: 22px;
  padding-right: 22px;
  background: rgba(255, 255, 255, 0.75);
}

.servicio-numero {
  color: var(--color-azul);
  font-family: var(--fuente-titulos);
  font-size: 17px;
  font-weight: 700;
}

.servicio-contenido h3 {
  font-family: var(--fuente-titulos);
  font-size: var(--tamano-h3);
  margin-bottom: 8px;
}

.servicio-contenido p {
  max-width: 650px;
  color: var(--color-texto-secundario);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-texto);
  line-height: 1.7;
  text-align: justify;
}

.servicio-flecha {
  color: var(--color-tecnologico);
  font-size: 25px;
  transition: transform 0.3s ease;
}

.servicio:hover .servicio-flecha {
  transform: translate(4px, -4px);
}

/* =================================
   TABLET
================================= */

@media (max-width: 850px) {

  .servicios-encabezado {
    grid-template-columns: 1fr 0.8fr;
    gap: 35px;
  }

}

/* =================================
   CELULAR
================================= */

@media (max-width: 600px) {

  .servicios {
    padding: 45px 7% 70px;
  }

  .servicios-encabezado {
    grid-template-columns: 1fr;
    gap: 25px;
    margin-bottom: 40px;
  }

  .encabezado-descripcion p {
    font-size: var(--tamano-texto);
  }

  .servicio {
    grid-template-columns: 35px 1fr;
    gap: 15px;
    padding: 25px 5px;
  }

  .servicio-flecha {
    display: none;
  }

}

</style>
