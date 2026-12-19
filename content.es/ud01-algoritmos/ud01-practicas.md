---
title: "UD01 · Prácticas"
weight: 2
bookToc: true
---

# UD01 · Prácticas

{{< ra "RA1:a,b,c,d" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [1.1 Leer un documento de análisis](#práctica-11--leer-un-documento-de-análisis) | Guiada | ●○○ | 1 | RA1: a |
| [1.2 Descomponer de arriba abajo y de abajo arriba](#práctica-12--descomponer-de-arriba-abajo-y-de-abajo-arriba) | Guiada | ●○○ | 1 | RA1: b |
| [1.3 Modelizar el reparto como un grafo](#práctica-13--modelizar-el-reparto-como-un-grafo) | Guiada | ●●○ | 1,5 | RA1: c |
| [1.4 Pseudocódigo y diagrama de flujo](#práctica-14--pseudocódigo-y-diagrama-de-flujo) | Guiada | ●●○ | 1 | RA1: d |
| [Tarea del proyecto · El diseño del reequilibrado](#tarea-del-proyecto--el-diseño-del-reequilibrado) | Proyecto | ●●● | 1,5 | RA1: a, b, c, d |
| **Total** | | | **6 h** | |

---

## Práctica 1.1 · Leer un documento de análisis

{{< practica num="1.1" tipo="Guiada" duracion="1 h" nivel="1" ra="RA1: a" teo="1.1 1.2" entorno="Editor de Markdown" entrega="docs/analisis-avisos.md" >}}

{{< teoria "1.1" >}}

#### Objetivo

Interpretar la documentación de análisis de un problema de IA y extraer de ella entradas, salidas, restricciones, criterios de éxito y preguntas abiertas.

#### Desarrollo

{{% steps %}}

1. **El enunciado.** El departamento de mantenimiento de BiciTuria entrega este análisis: «Queremos que, cuando una persona usuaria escriba una incidencia en la aplicación, el sistema la clasifique (freno, rueda, cadena, anclaje, otra) y avise al taller adecuado. Los avisos urgentes, como los frenos, deben llegar en menos de cinco minutos. Ahora lo hace a mano una persona que tarda una media de dos horas.»
2. **La tabla.** Copia la tabla del apartado 1 de la teoría y rellénala para este problema: objetivo, entradas, salidas, restricciones, criterio de éxito y supuestos.
3. **Huecos.** Escribe al menos **cinco preguntas** que harías al departamento antes de programar nada (por ejemplo: ¿qué pasa si una incidencia habla de dos averías?, ¿cuántas llegan al día?).
4. **Tipo de problema.** Indica qué partes se resuelven con aprendizaje automático (la clasificación del texto) y cuáles con algoritmos clásicos (enviar el aviso al taller correcto, controlar el plazo).
5. **Revisión cruzada.** Intercambia tu documento con otra persona del grupo y anota las diferencias de interpretación. Corrige el tuyo.

{{% /steps %}}

#### Lista de comprobación

- [ ] Tabla del análisis completa.
- [ ] Al menos cinco preguntas abiertas.
- [ ] Separación entre la parte de aprendizaje automático y la algorítmica.
- [ ] Revisión cruzada incorporada.

---

## Práctica 1.2 · Descomponer de arriba abajo y de abajo arriba

{{< practica num="1.2" tipo="Guiada" duracion="1 h" nivel="1" ra="RA1: b" teo="1.2 1.3" entorno="Mermaid · editor de Markdown" entrega="docs/descomposicion-avisos.md" >}}

{{< teoria "1.2" >}}

#### Objetivo

Aplicar la abstracción y la descomposición descendente y ascendente al sistema de avisos de averías.

#### Desarrollo

{{% steps %}}

1. **Abstracción.** Escribe qué datos de una incidencia son esenciales para el sistema (texto, estación, bici, hora) y cuáles descartas (el modelo de móvil, la foto en esta primera versión). Justifica cada decisión.
2. **Descendente.** Dibuja en Mermaid el árbol de descomposición del sistema hasta tres niveles, partiendo de «Gestionar incidencias». Cada hoja debe ser algo que se pueda programar en una función.
3. **Ascendente.** Haz una lista de las piezas básicas que ya existen o que se pueden reutilizar (leer un CSV, limpiar un texto, enviar un correo, el modelo de clasificación de la UD04) y explica cómo se combinan para formar los módulos del árbol.
4. **Responsabilidades.** Para cada módulo de segundo nivel, escribe en una línea su responsabilidad única, sus entradas y sus salidas.
5. **Comparación.** Señala dónde coinciden las dos descomposiciones y dónde la ascendente te hizo cambiar la descendente.

{{% /steps %}}

#### Lista de comprobación

- [ ] Abstracciones justificadas.
- [ ] Árbol descendente de tres niveles en Mermaid.
- [ ] Piezas ascendentes y cómo se combinan.
- [ ] Responsabilidad, entradas y salidas de cada módulo.

---

## Práctica 1.3 · Modelizar el reparto como un grafo

{{< practica num="1.3" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA1: c" teo="1.4 1.5" entorno="Python 3.12" entrega="cuadernos/p1_3-grafo.ipynb" >}}

{{< teoria "1.3" >}}

#### Objetivo

Modelizar un problema con estructuras de datos y estrategias de búsqueda, y comparar varias estrategias.

#### Desarrollo

{{% steps %}}

1. **El grafo.** A partir de `estaciones.csv` de los datos de BiciTuria, construye un grafo (diccionario de diccionarios) en el que cada estación esté unida a sus **cuatro más cercanas**, con la distancia en kilómetros (fórmula del semiverseno o, de forma aproximada, distancia euclídea sobre latitud y longitud multiplicada por 111). Añade el almacén como nodo `A` en el centro.
2. **Anchura.** Programa la búsqueda en anchura con `collections.deque` y obtén el camino con menos paradas entre el almacén y la estación más lejana.
3. **Dijkstra.** Usa la función de la teoría para obtener el camino de menor distancia entre los mismos nodos. Compara número de paradas y kilómetros con el de anchura.
4. **A\*.** Modifica Dijkstra para sumar a la prioridad la distancia en línea recta hasta el destino. Cuenta cuántos nodos saca de la cola cada algoritmo y comprueba que A\* encuentra el mismo coste explorando menos.
5. **Tabla.** Resume en una tabla los tres algoritmos: estructura que usan, si garantizan el óptimo, nodos explorados y tiempo.

{{% /steps %}}

#### Lista de comprobación

- [ ] Grafo de estaciones construido.
- [ ] Anchura, Dijkstra y A\* funcionando sobre el mismo par de nodos.
- [ ] Nodos explorados contados.
- [ ] Tabla comparativa.

---

## Práctica 1.4 · Pseudocódigo y diagrama de flujo

{{< practica num="1.4" tipo="Guiada" duracion="1 h" nivel="2" ra="RA1: d" teo="1.6 1.7" entorno="Mermaid · Python 3.12" entrega="docs/algoritmo-urgencia.md + src/urgencia.py" >}}

{{< teoria "1.4" >}}

#### Objetivo

Representar un algoritmo con pseudocódigo y diagrama de flujo y comprobar que la traducción a Python es fiel.

#### Desarrollo

{{% steps %}}

1. **El algoritmo.** El taller quiere ordenar las incidencias pendientes por urgencia: primero las de frenos; dentro de cada tipo, las de estaciones con más viajes; si una incidencia lleva más de 24 horas, sube al principio de su tipo.
2. **Pseudocódigo.** Escríbelo con las convenciones de la teoría (palabras clave en mayúsculas, `←`, sangría).
3. **Diagrama de flujo.** Dibújalo en Mermaid con los símbolos correctos: inicio y fin, entrada y salida, procesos y decisiones.
4. **Código.** Tradúcelo a una función `ordenar_por_urgencia(incidencias)` en Python, línea a línea con el pseudocódigo, y pruébala con un ejemplo de seis incidencias inventadas que cubra todos los casos.
5. **Prueba de escritorio.** Recorre a mano el pseudocódigo con el mismo ejemplo y comprueba que el orden coincide con el de Python.

{{% /steps %}}

#### Lista de comprobación

- [ ] Pseudocódigo con las convenciones.
- [ ] Diagrama de flujo con los símbolos correctos.
- [ ] Función fiel al pseudocódigo.
- [ ] Prueba de escritorio coincidente.

---

## Tarea del proyecto · El diseño del reequilibrado

{{< practica etiqueta="Proyecto" num="UD01" tipo="Proyecto" duracion="1,5 h" nivel="3" ra="RA1: a, b, c, d" teo="1.8" entorno="Markdown · Mermaid · Python 3.12" entrega="docs/diseno-reequilibrado.md" >}}

{{< teoria "1.P" >}}

Redacta `docs/diseno-reequilibrado.md`, el documento de diseño del reequilibrado de BiciTuria, siguiendo el esquema del apartado 8 de la teoría: el problema interpretado (con tus decisiones sobre qué significa «equilibrada»), las abstracciones, la **descomposición** en módulos con un diagrama, las **estructuras de datos** elegidas, el **algoritmo** voraz con pseudocódigo y diagrama de flujo, cómo se ordena la ruta de la furgoneta con el grafo de la práctica 1.3 y una lista de **casos de prueba** (normal, todo equilibrado, más bicis que anclajes en total, furgoneta de capacidad 1). Prueba el algoritmo con `plan_voraz` y los datos del día 1 de enero a las 5:00 de `ocupacion.jsonl`, e incluye el plan resultante. Este documento es la base de la UD02, donde lo programarás con clases.

- [ ] Documento con los siete apartados del esquema.
- [ ] Diagramas de descomposición y de flujo en Mermaid.
- [ ] Plan calculado con datos reales del proyecto.
- [ ] Casos de prueba pensados de antemano.
