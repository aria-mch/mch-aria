
<template>
  <section id="nosotros" class="nosotros">

    <div class="nosotros-introduccion">
      <span class="etiqueta">SOBRE MCH ARIA</span>

      <h2>
        Tecnología con propósito y
        <span>compromiso.</span>
      </h2>

      <p>
        MCH Aria es un proyecto enfocado en ofrecer
        soluciones tecnológicas y digitales para personas
        y pequeños negocios.

        Nos interesa comprender cada situación,
        escuchar lo que nuestros clientes necesitan
        y encontrar alternativas prácticas que aporten
        valor a su día a día.
      </p>
    </div>

    <div class="nosotros-principios">

      <article class="principio">
        <span>01</span>
        <div>
          <h3>Honestidad e integridad</h3>
          <p>
            Trabajamos con transparencia y claridad
            sobre lo que podemos ofrecer y realizar.
          </p>
        </div>
      </article>

      <article class="principio">
        <span>02</span>
        <div>
          <h3>Compromiso y responsabilidad</h3>
          <p>
            Realizamos cada trabajo con cuidado,
            dedicación y responsabilidad.
          </p>
        </div>
      </article>

      <article class="principio">
        <span>03</span>
        <div>
          <h3>Atención personalizada</h3>
          <p>
            Escuchamos a cada cliente para comprender
            lo que necesita y ofrecerle una solución adecuada.
          </p>
        </div>
      </article>

      <article class="principio">
        <span>04</span>
        <div>
          <h3>Confianza y privacidad</h3>
          <p>
            Respetamos la información y los equipos
            de nuestros clientes, procurando mantener
            su privacidad.
          </p>
        </div>
      </article>

    </div>

  </section>
</template>

<style scoped>
.nosotros {
  padding: 80px 8% 45px;
  display: grid;
  grid-template-columns: 0.9fr 1.1fr;
  gap: 100px;
  align-items: start;
}

.nosotros-introduccion {
  position: sticky;
  top: 40px;
}

/* ETIQUETA */

.etiqueta {
  display: block;
  margin-bottom: 20px;
  color: var(--color-tecnologico);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-etiqueta);
  font-weight: 700;
  letter-spacing: 2px;
}

/* TÍTULO PRINCIPAL */

.nosotros h2 {
  font-family: var(--fuente-titulos);
  font-size: var(--tamano-h2);
  line-height: 1.2;
  letter-spacing: -1.5px;
  margin-bottom: 25px;
}

.nosotros h2 span {
  display: block;
  color: var(--color-tecnologico);
}

/* DESCRIPCIÓN */

.nosotros-introduccion > p {
  color: var(--color-texto-secundario);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-texto);
  line-height: 1.9;
  white-space: pre-line;
  text-align: justify;
}

/* PRINCIPIOS */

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
  font-size: var(--tamano-boton);
  font-weight: 700;
  text-align: justify;
}

.principio h3 {
  font-family: var(--fuente-titulos);
  font-size: var(--tamano-h3);
  margin-bottom: 9px;
  text-align: justify;
}

.principio p {
  color: var(--color-texto-secundario);
  font-family: var(--fuente-texto);
  font-size: var(--tamano-texto);
  line-height: 1.8;
  text-align: justify;
}

/* RESPONSIVE */

@media (max-width: 850px) {
  .nosotros {
    grid-template-columns: 1fr;
    gap: 40px;
    padding: 60px 7% 35px;
  }

  .nosotros-introduccion {
    position: static;
  }
}
</style>
