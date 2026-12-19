---
title: "UD06 · Prácticas"
weight: 2
bookToc: true
---

# UD06 · Prácticas

{{< ra "RA5:a,b,c,d,e" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [6.1 Un documento para cada destinatario](#práctica-61--un-documento-para-cada-destinatario) | Guiada | ●○○ | 1 | RA5: a |
| [6.2 La ficha de cada componente](#práctica-62--la-ficha-de-cada-componente) | Guiada | ●●○ | 1 | RA5: b |
| [6.3 Revisión de nombres y comentarios](#práctica-63--revisión-de-nombres-y-comentarios) | Guiada | ●●○ | 1 | RA5: c |
| [6.4 Documentación generada](#práctica-64--documentación-generada) | Guiada | ●●○ | 1 | RA5: d |
| [6.5 Informe de pruebas](#práctica-65--informe-de-pruebas) | Guiada | ●●○ | 1 | RA5: e |
| [Tarea del proyecto · La documentación de la versión 1.0](#tarea-del-proyecto--la-documentación-de-la-versión-10) | Proyecto | ●●● | 1 | RA5: a, b, c, d, e |
| **Total** | | | **6 h** | |

---

## Práctica 6.1 · Un documento para cada destinatario

{{< practica num="6.1" tipo="Guiada" duracion="1 h" nivel="1" ra="RA5: a" teo="6.1" entorno="Markdown" entrega="docs/manual-uso.md, README.md y docs/arquitectura.md" >}}

{{< teoria "6.1" >}}

#### Objetivo

Elaborar la documentación de un sistema de IA adaptada a cada destinatario.

#### Desarrollo

{{% steps %}}

1. **Destinatarios.** Haz la tabla de destinatarios de la teoría para `bicituria`, con nombres reales de puestos (logística, taller, equipo de datos, dirección) y lo que necesita cada uno.
2. **Manual de uso.** Escribe `docs/manual-uso.md` para el personal de logística: cómo obtener el plan de reequilibrado del día con la orden `bicituria planificar`, cómo leerlo y qué hacer si una estación da error. Sin código Python.
3. **README.** Reescribe el `README.md` para desarrolladoras: qué es, cómo se instala, ejemplo mínimo, enlaces a la referencia y a la guía de contribución.
4. **Arquitectura.** Escribe `docs/arquitectura.md` para mantenedoras con el diagrama de subpaquetes (Mermaid) y la responsabilidad de cada uno.
5. **Prueba de lectura.** Pide a otra persona del grupo que siga tu manual de uso sin ayuda y anota dónde se atasca. Corrígelo.

{{% /steps %}}

#### Lista de comprobación

- [ ] Tabla de destinatarios.
- [ ] Manual de uso sin jerga técnica.
- [ ] README y documento de arquitectura.
- [ ] Prueba de lectura incorporada.

---

## Práctica 6.2 · La ficha de cada componente

{{< practica num="6.2" tipo="Guiada" duracion="1 h" nivel="2" ra="RA5: b" teo="6.2" entorno="Markdown" entrega="docs/componentes/" >}}

{{< teoria "6.2" >}}

#### Objetivo

Documentar cada componente del paquete según un modelo común, con la ficha de los modelos de aprendizaje automático.

#### Desarrollo

{{% steps %}}

1. **Plantilla.** Copia la plantilla de componente de la teoría en `docs/componentes/_plantilla.md` y añade los apartados que te parezcan necesarios.
2. **Componentes.** Rellena una ficha para cada subpaquete: `dominio`, `reequilibrado`, `datos`, `analisis` y `neuronal`.
3. **Ficha de modelo.** Para el clasificador de incidencias y la red de demanda, añade la ficha del modelo: uso previsto y no previsto, datos, métricas, limitaciones y reproducción.
4. **Coherencia.** Comprueba que los ejemplos de cada ficha funcionan copiándolos en un cuaderno limpio.
5. **Índice.** Crea `docs/componentes/index.md` con una tabla que enlace todas las fichas.

{{% /steps %}}

#### Lista de comprobación

- [ ] Plantilla común.
- [ ] Ficha de los cinco subpaquetes.
- [ ] Ficha de los dos modelos.
- [ ] Ejemplos comprobados e índice.

---

## Práctica 6.3 · Revisión de nombres y comentarios

{{< practica num="6.3" tipo="Guiada" duracion="1 h" nivel="2" ra="RA5: c" teo="6.3" entorno="Python 3.12 · ruff" entrega="pull request de revisión + docs/revision-codigo.md" >}}

{{< teoria "6.3" >}}

#### Objetivo

Mejorar la legibilidad del código con nombres mnemónicos y comentarios útiles.

#### Desarrollo

{{% steps %}}

1. **Código ajeno.** Intercambia con otra persona del grupo un módulo de su paquete y revísalo como en una *pull request*: marca nombres poco claros, funciones demasiado largas, comentarios que repiten el código y decisiones sin explicar.
2. **Lista.** Recoge en `docs/revision-codigo.md` al menos diez observaciones, clasificadas (nombres, funciones, comentarios, estilo).
3. **Tu código.** Aplica a tu propio paquete las observaciones que recibas. Renombra con la ayuda del editor (renombrar símbolo) para no romper nada, y comprueba que las pruebas siguen pasando.
4. **Constantes.** Sustituye los números mágicos (0.5, 10, 2026) por constantes con nombre y un comentario con su origen.
5. **ruff.** Activa en `pyproject.toml` las reglas de nombres (`N`) y de docstrings (`D`) de ruff y corrige los avisos.

{{% /steps %}}

#### Lista de comprobación

- [ ] Revisión del código de otra persona con diez observaciones.
- [ ] Observaciones recibidas aplicadas sin romper pruebas.
- [ ] Números mágicos sustituidos por constantes.
- [ ] ruff con reglas de nombres y docstrings en verde.

---

## Práctica 6.4 · Documentación generada

{{< practica num="6.4" tipo="Guiada" duracion="1 h" nivel="2" ra="RA5: d" teo="6.4 6.5" entorno="pdoc · pytest · GitHub Actions" entrega="docs/api/ + .github/workflows/docs.yml" >}}

{{< teoria "6.4" >}}

#### Objetivo

Escribir docstrings completas y generar y publicar la documentación técnica de forma automática.

#### Desarrollo

{{% steps %}}

1. **Docstrings.** Completa las docstrings de todas las clases y funciones públicas con el formato de Google: resumen, `Args`, `Returns`, `Raises` y al menos un ejemplo en las funciones principales.
2. **Doctests.** Ejecuta `uv run pytest --doctest-modules src` y corrige los ejemplos que fallen. Añade esta opción a la configuración de pytest.
3. **pdoc.** Genera la referencia con `uv run pdoc src/bicituria -o docs/api -d google` y revísala en el navegador: ¿falta algo?, ¿se ve algún elemento interno que no debería?
4. **`__all__`.** Define `__all__` en los módulos para controlar qué se documenta como público.
5. **Publicación.** Crea un flujo de GitHub Actions que, al crear una etiqueta `v*`, genere la documentación y la publique en GitHub Pages.

{{% /steps %}}

#### Lista de comprobación

- [ ] Docstrings completas en lo público.
- [ ] Doctests en verde.
- [ ] Referencia generada y revisada.
- [ ] Publicación automática con cada versión.

---

## Práctica 6.5 · Informe de pruebas

{{< practica num="6.5" tipo="Guiada" duracion="1 h" nivel="2" ra="RA5: e" teo="6.6" entorno="pytest · pytest-cov" entrega="docs/pruebas.md + informes/" >}}

{{< teoria "6.5" >}}

#### Objetivo

Documentar las pruebas unitarias y de regresión, cómo se ejecutan y sus resultados.

#### Desarrollo

{{% steps %}}

1. **Trazabilidad.** Añade a cada prueba una docstring con el caso del plan de pruebas que cubre y completa en el plan una columna con el nombre de la prueba.
2. **Ejecución.** Escribe en `docs/pruebas.md` cómo se ejecutan: todas, solo las rápidas (con una marca `@pytest.mark.lenta`), las de regresión, y cómo regenerar una referencia.
3. **Informes.** Genera `informes/pruebas.xml` con `--junitxml` y el informe de cobertura en HTML, y enlázalos desde `docs/pruebas.md`.
4. **Regresión.** Documenta cada referencia de regresión: datos, semilla, fecha y motivo de su última actualización.
5. **Resumen.** Escribe el informe de pruebas de la versión actual: número de pruebas por tipo, resultado, cobertura, fallos conocidos y cambios respecto a la versión anterior.

{{% /steps %}}

#### Lista de comprobación

- [ ] Pruebas enlazadas con el plan.
- [ ] Instrucciones de ejecución.
- [ ] Informes XML y HTML generados.
- [ ] Referencias de regresión documentadas e informe de la versión.

---

## Tarea del proyecto · La documentación de la versión 1.0

{{< practica etiqueta="Proyecto" num="UD06" tipo="Proyecto" duracion="1 h" nivel="3" ra="RA5: a, b, c, d, e" teo="6.7" entorno="Markdown · pdoc · pytest · Git" entrega="docs/ completa y la versión 1.0.0" >}}

{{< teoria "6.P" >}}

Cierra el módulo publicando la **versión 1.0.0** de `bicituria`. La carpeta `docs/` debe contener el manual de uso, el README y la arquitectura, las fichas de todos los componentes y modelos, la referencia de la API generada, el plan y el informe de pruebas y al menos dos registros de decisiones (ADR) sobre decisiones importantes que tomaste durante el curso (por ejemplo, la elección de la biblioteca de grafos o por qué PyTorch es una dependencia opcional). El CHANGELOG recoge la historia desde la 0.1.0. Todo pasa en la integración continua: ruff con reglas de docstrings, pytest con doctests, cobertura superior al 80 % y documentación publicada. Explica en el CHANGELOG por qué esta versión ya puede ser la 1.0.0 según el versionado semántico.

- [ ] Documentación para los cuatro destinatarios.
- [ ] Fichas, referencia y documentación de pruebas.
- [ ] Dos ADR y CHANGELOG completo.
- [ ] Versión 1.0.0 publicada con la integración continua en verde.
