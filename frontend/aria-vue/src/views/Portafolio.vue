
<template>
  <section id="portafolio" class="portafolio">

    <div class="portafolio-encabezado">
      <div>
        <span class="etiqueta">NUESTRO TRABAJO</span>
        <h2>
          Ideas en proceso,
          <span>soluciones en construcción.</span>
        </h2>
      </div>

      <p>
        Cada proyecto representa una oportunidad para
        aplicar la tecnología de forma práctica,
        creativa y funcional.
      </p>
    </div>

    <div class="portafolio-contenido">

      <!-- PROYECTO 1 -->
      <article class="proyecto proyecto-principal">
        <div class="proyecto-visual visual-web">
          <span class="visual-etiqueta">01 / DESARROLLO WEB</span>

          <div class="web-concepto">
            <div class="web-barra"></div>
            <div class="web-bloque"></div>
            <div class="web-lineas">
              <span></span>
              <span></span>
              <span></span>
            </div>
          </div>
        </div>

        <div class="proyecto-informacion">
          <div>
            <span class="proyecto-categoria">PROYECTO PROPIO</span>
            <h3>Sitio web MCH Aria</h3>
            <p>
              Desarrollo de una plataforma digital para
              presentar servicios, compartir recursos
              y establecer contacto con clientes.
            </p>
          </div>
          <span class="proyecto-numero">01</span>
        </div>
      </article>

      <!-- PROYECTO 2 -->
      <article class="proyecto proyecto-secundario">
        <div class="proyecto-visual visual-digital">
          <span class="visual-etiqueta">02 / SOLUCIONES DIGITALES</span>

          <div class="digital-concepto">
            <div class="digital-circulo"></div>
            <div class="digital-linea"></div>
            <div class="digital-cuadro"></div>
          </div>
        </div>

        <div class="proyecto-informacion">
          <div>
            <span class="proyecto-categoria">EN DESARROLLO</span>
            <h3>Recursos y herramientas digitales</h3>
            <p>
              Exploración de recursos tecnológicos
              para facilitar actividades y procesos
              cotidianos.
            </p>
          </div>
          <span class="proyecto-numero">02</span>
        </div>
      </article>

      <!-- PROYECTO 3 -->
      <article class="proyecto">
        <div class="proyecto-visual visual-asesoria">
          <span class="visual-etiqueta">03 / ASESORÍA DIGITAL</span>

          <div class="asesoria-concepto">
            <div class="asesoria-hoja">
              <span></span>
              <span></span>
              <span></span>
              <span></span>
            </div>

            <div class="asesoria-grafica">
              <i></i>
              <i></i>
              <i></i>
              <i></i>
            </div>
          </div>
        </div>

        <div class="proyecto-informacion">
          <div>
            <span class="proyecto-categoria">CONCEPTO DE SERVICIO</span>
            <h3>Asesorías en herramientas digitales</h3>
            <p>
              Propuesta de acompañamiento para aprovechar
              herramientas como Word y Excel en actividades
              académicas y profesionales.
            </p>
          </div>
          <span class="proyecto-numero">03</span>
        </div>
      </article>

      <!-- PROYECTO 4 -->
      <article class="proyecto proyecto-secundario">
        <div class="proyecto-visual visual-herramientas">
          <span class="visual-etiqueta">04 / ORGANIZACIÓN DIGITAL</span>

          <div class="herramientas-concepto">
            <div class="herramienta herramienta-uno">A</div>
            <div class="herramienta herramienta-dos">B</div>
            <div class="herramienta herramienta-tres">C</div>
          </div>
        </div>

        <div class="proyecto-informacion">
          <div>
            <span class="proyecto-categoria">CONCEPTO DE SOLUCIÓN</span>
            <h3>Herramientas para pequeños negocios</h3>
            <p>
              Exploración de soluciones digitales sencillas
              para organizar información y facilitar
              actividades de trabajo.
            </p>
          </div>
          <span class="proyecto-numero">04</span>
        </div>
      </article>

    </div>

  </section>
</template>

<style scoped>
.portafolio {
  padding: 110px 8%;
}

.portafolio-encabezado {
  display: flex;
  justify-content: space-between;
  align-items: end;
  gap: 50px;
  margin-bottom: 60px;
}

.etiqueta {
  display: block;
  margin-bottom: 20px;
  color: var(--color-tecnologico);
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 2px;
}

.portafolio h2 {
  max-width: 650px;
  font-size: clamp(32px, 4vw, 48px);
  line-height: 1.2;
  letter-spacing: -1.5px;
}

.portafolio h2 span {
  display: block;
  color: var(--color-tecnologico);
}

.portafolio-encabezado > p {
  max-width: 350px;
  color: var(--color-texto-secundario);
  font-size: 15px;
  line-height: 1.8;
}

.portafolio-contenido {
  display: grid;
  grid-template-columns: 1.2fr 0.8fr;
  gap: 35px;
  align-items: start;
}

.proyecto {
  min-width: 0;
}

.proyecto-secundario {
  margin-top: 90px;
}

.proyecto-visual {
  position: relative;
  min-height: 300px;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  background: var(--color-superficie-hover);
}

.proyecto-secundario .proyecto-visual {
  min-height: 250px;
}

.visual-etiqueta {
  position: absolute;
  top: 20px;
  left: 20px;
  color: var(--color-secundario);
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 1.5px;
}

.web-concepto {
  width: 65%;
  height: 170px;
  padding: 15px;
  background: white;
  border: 1px solid var(--color-borde);
  box-shadow: 0 15px 40px rgba(23, 37, 84, 0.08);
}

.web-barra {
  height: 10px;
  width: 35%;
  margin-bottom: 20px;
  background: var(--color-tecnologico);
}

.web-bloque {
  height: 65px;
  background: linear-gradient(110deg, #3157A4, #4B83E8);
}

.web-lineas {
  display: flex;
  gap: 8px;
  margin-top: 12px;
}

.web-lineas span {
  height: 5px;
  flex: 1;
  background: #DCE5F5;
}

.digital-concepto {
  position: relative;
  width: 180px;
  height: 150px;
}

.digital-circulo {
  position: absolute;
  width: 110px;
  height: 110px;
  top: 15px;
  left: 25px;
  border: 2px solid var(--color-azul);
  border-radius: 50%;
}

.digital-linea {
  position: absolute;
  width: 150px;
  height: 1px;
  top: 75px;
  left: 10px;
  background: var(--color-tecnologico);
  transform: rotate(-35deg);
}

.digital-cuadro {
  position: absolute;
  width: 45px;
  height: 45px;
  right: 0;
  bottom: 5px;
  border: 2px solid var(--color-tecnologico);
  background: var(--color-superficie-hover);
}

.proyecto-informacion {
  display: flex;
  justify-content: space-between;
  gap: 20px;
  padding: 25px 5px;
}

.proyecto-categoria {
  color: var(--color-tecnologico);
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 1.5px;
}

.proyecto h3 {
  margin: 10px 0;
  font-size: 21px;
}

.proyecto-informacion p {
  max-width: 480px;
  color: var(--color-texto-secundario);
  font-size: 14px;
  line-height: 1.8;
}

.proyecto-numero {
  color: var(--color-azul);
  font-family: var(--fuente-titulos);
  font-size: 20px;
  font-weight: 700;
}

/* PROYECTO 3 */
.asesoria-concepto {
  display: flex;
  align-items: center;
  gap: 20px;
}

.asesoria-hoja {
  width: 95px;
  height: 125px;
  padding: 20px 12px;
  background: white;
  box-shadow: 0 12px 30px rgba(23, 37, 84, 0.08);
}

.asesoria-hoja span {
  display: block;
  height: 5px;
  margin-bottom: 12px;
  background: #DCE5F5;
}

.asesoria-grafica {
  height: 100px;
  display: flex;
  align-items: end;
  gap: 8px;
}

.asesoria-grafica i {
  width: 15px;
  background: var(--color-azul);
}

.asesoria-grafica i:nth-child(1) { height: 35%; }
.asesoria-grafica i:nth-child(2) { height: 65%; }
.asesoria-grafica i:nth-child(3) { height: 45%; }
.asesoria-grafica i:nth-child(4) { height: 90%; }

/* PROYECTO 4 */
.herramientas-concepto {
  display: flex;
  gap: 15px;
  transform: rotate(-8deg);
}

.herramienta {
  width: 65px;
  height: 75px;
  display: grid;
  place-items: center;
  background: white;
  color: var(--color-tecnologico);
  font-family: var(--fuente-titulos);
  font-size: 25px;
  font-weight: 700;
  box-shadow: 0 12px 30px rgba(23, 37, 84, 0.08);
}

.herramienta-dos {
  transform: translateY(-20px);
  background: var(--color-tecnologico);
  color: white;
}

.herramienta-tres {
  transform: translateY(12px);
}

@media (max-width: 850px) {
  .portafolio {
    padding: 80px 7%;
  }

  .portafolio-encabezado {
    flex-direction: column;
    align-items: flex-start;
  }

  .portafolio-contenido {
    grid-template-columns: 1fr;
    gap: 25px;
  }

  .proyecto-secundario {
    margin-top: 0;
  }
}
</style>
