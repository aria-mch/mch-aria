
<template>
  <section id="nosotros" class="nosotros">

    <div class="nosotros-introduccion">
      <span class="etiqueta">SOBRE MCH ARIA</span>

      <h2>
        Tecnología que responde
        <span>a necesidades reales.</span>
      </h2>

      <p>
        MCH Aria es un proyecto enfocado en ofrecer
        soluciones tecnológicas y digitales para personas
        y pequeños negocios.

        Buscamos comprender cada necesidad para proponer
        alternativas útiles, funcionales y adecuadas
        a cada situación.
      </p>
    </div>

    <div class="nosotros-principios">

      <article class="principio">
        <span>01</span>
        <div>
          <h3>Honestidad</h3>
          <p>
            Ofrecemos soluciones de acuerdo con nuestras
            capacidades y comunicamos con claridad
            lo que podemos realizar.
          </p>
        </div>
      </article>

      <article class="principio">
        <span>02</span>
        <div>
          <h3>Compromiso</h3>
          <p>
            Buscamos realizar cada trabajo con atención,
            responsabilidad y cuidado en los detalles.
          </p>
        </div>
      </article>

      <article class="principio">
        <span>03</span>
        <div>
          <h3>Atención personalizada</h3>
          <p>
            Escuchamos las necesidades de cada cliente
            para encontrar una solución adecuada,
            sin ofrecer herramientas innecesarias.
          </p>
        </div>
      </article>

      <article class="principio">
        <span>04</span>
        <div>
          <h3>Confianza y privacidad</h3>
          <p>
            Tratamos la información y los equipos
            de nuestros clientes con respeto
            y responsabilidad.
          </p>
        </div>
      </article>

    </div>

  </section>
</template>

<style scoped>
.nosotros {
  padding: 110px 8%;
  display: grid;
  grid-template-columns: 0.9fr 1.1fr;
  gap: 100px;
  align-items: start;
}

.nosotros-introduccion {
  position: sticky;
  top: 40px;
}

.etiqueta {
  display: block;
  margin-bottom: 20px;
  color: var(--color-tecnologico);
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 2px;
}

.nosotros h2 {
  font-size: clamp(32px, 4vw, 48px);
  line-height: 1.2;
  letter-spacing: -1.5px;
  margin-bottom: 25px;
}

.nosotros h2 span {
  display: block;
  color: var(--color-tecnologico);
}

.nosotros-introduccion > p {
  color: var(--color-texto-secundario);
  font-size: 16px;
  line-height: 1.9;
  white-space: pre-line;
}

.nosotros-principios {
  border-top: 1px solid var(--color-borde);
}

.principio {
  display: grid;
  grid-template-columns: 45px 1fr;
  gap: 20px;
  padding: 27px 5px;
  border-bottom: 1px solid var(--color-borde);
}

.principio > span {
  color: var(--color-azul);
  font-family: var(--fuente-titulos);
  font-size: 15px;
  font-weight: 700;
}

.principio h3 {
  font-size: 19px;
  margin-bottom: 9px;
}

.principio p {
  color: var(--color-texto-secundario);
  font-size: 14px;
  line-height: 1.8;
}

@media (max-width: 850px) {
  .nosotros {
    grid-template-columns: 1fr;
    gap: 50px;
    padding: 80px 7%;
  }

  .nosotros-introduccion {
    position: static;
  }
}
</style>
