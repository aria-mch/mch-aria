
<template>
  <section id="servicios" class="servicios">

    <div class="servicios-encabezado">
      <span class="etiqueta">QUÉ HACEMOS</span>

      <h2>
        Soluciones digitales
        <span>para necesidades reales.</span>
      </h2>

      <p>
        Acompañamos a personas y pequeños negocios
        con herramientas y servicios tecnológicos
        que facilitan su trabajo diario.
      </p>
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
          <h3>Asesorías digitales</h3>
          <p>
            Orientación práctica para aprovechar herramientas
            como Word y Excel en tus actividades.
          </p>
        </div>

        <span class="servicio-flecha">↗</span>
      </article>

    </div>

  </section>
</template>

<style scoped>
.servicios {
  padding: 110px 8%;
  background: var(--color-superficie-hover);
}

.servicios-encabezado {
  max-width: 650px;
  margin-bottom: 65px;
}

.etiqueta {
  display: block;
  margin-bottom: 20px;
  color: var(--color-tecnologico);
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 2px;
}

.servicios h2 {
  font-size: clamp(32px, 4vw, 48px);
  line-height: 1.2;
  letter-spacing: -1.5px;
  margin-bottom: 20px;
}

.servicios h2 span {
  display: block;
  color: var(--color-tecnologico);
}

.servicios-encabezado p {
  max-width: 520px;
  color: var(--color-texto-secundario);
  font-size: 16px;
  line-height: 1.8;
}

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
  font-size: 20px;
  margin-bottom: 8px;
}

.servicio-contenido p {
  max-width: 650px;
  color: var(--color-texto-secundario);
  font-size: 14px;
  line-height: 1.7;
}

.servicio-flecha {
  color: var(--color-tecnologico);
  font-size: 25px;
  transition: transform 0.3s ease;
}

.servicio:hover .servicio-flecha {
  transform: translate(4px, -4px);
}

@media (max-width: 600px) {
  .servicios {
    padding: 75px 7%;
  }

  .servicio {
    grid-template-columns: 35px 1fr;
    gap: 15px;
  }

  .servicio-flecha {
    display: none;
  }

  .servicio-contenido h3 {
    font-size: 17px;
  }
}
</style>
