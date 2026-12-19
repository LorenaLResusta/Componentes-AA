---
title: "UD04 · Prácticas"
weight: 2
bookToc: true
---

# UD04 · Prácticas

{{< ra "RA4:a,b,c,d,e,f" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [4.1 Ocupación con NumPy](#práctica-41--ocupación-con-numpy) | Guiada | ●○○ | 1,5 | RA4: a |
| [4.2 Viajes con pandas](#práctica-42--viajes-con-pandas) | Guiada | ●○○ | 1,5 | RA4: b |
| [4.3 Gráficos y regresión](#práctica-43--gráficos-y-regresión) | Guiada | ●●○ | 1,5 | RA4: c |
| [4.4 Integrar tres fuentes](#práctica-44--integrar-tres-fuentes) | Guiada | ●●○ | 1,5 | RA4: d |
| [4.5 KDD sobre las incidencias](#práctica-45--kdd-sobre-las-incidencias) | Guiada | ●●○ | 1,5 | RA4: e, f |
| [4.6 Clasificar avisos y analizar la red](#práctica-46--clasificar-avisos-y-analizar-la-red) | Guiada | ●●● | 2 | RA4: f |
| [Tarea del proyecto · El componente de análisis](#tarea-del-proyecto--el-componente-de-análisis) | Proyecto | ●●● | 1,5 | RA4: a, b, c, d, e, f |
| **Total** | | | **11 h** | |

---

## Práctica 4.1 · Ocupación con NumPy

{{< practica num="4.1" tipo="Guiada" duracion="1,5 h" nivel="1" ra="RA4: a" teo="4.1 4.2" entorno="Jupyter · NumPy" entrega="cuadernos/p4_1-numpy.ipynb" >}}

{{< teoria "4.1" >}}

#### Objetivo

Programar análisis con arrays multidimensionales de NumPy en un cuaderno Jupyter, sin bucles sobre los datos.

#### Desarrollo

{{% steps %}}

1. **El array.** Lee `ocupacion.jsonl` con la biblioteca estándar (`json`, línea a línea) y construye un array de forma `(estaciones, horas)` con las bicis de cada estación en cada hora del año. Comprueba su forma y su tipo.
2. **Selección.** Obtén con indexación y máscaras: la ocupación de una estación el 15 de marzo, todas las estaciones a las 8:00 de cada día (con `reshape` a `(estaciones, días, 24)`) y cuántas lecturas tienen la estación vacía.
3. **Agregados.** Calcula con `axis` la media por estación, la media por hora del día y la hora más vacía de cada estación con `argmin`.
4. **Difusión.** Divide por la capacidad de cada estación para obtener el porcentaje de ocupación y estandariza cada hora. Comprueba con `np.allclose` que obtienes lo mismo que con un bucle, y mide los dos tiempos con `%timeit`.
5. **Texto.** Añade celdas de Markdown que expliquen cada paso y una conclusión: ¿qué estaciones pasan más horas vacías?

{{% /steps %}}

#### Lista de comprobación

- [ ] Array con la forma correcta.
- [ ] Selecciones con índices, cortes y máscaras.
- [ ] Agregados por eje y difusión.
- [ ] Comparación de tiempos con el bucle y conclusiones en Markdown.

---

## Práctica 4.2 · Viajes con pandas

{{< practica num="4.2" tipo="Guiada" duracion="1,5 h" nivel="1" ra="RA4: b" teo="4.3" entorno="Jupyter · pandas" entrega="cuadernos/p4_2-pandas.ipynb" >}}

{{< teoria "4.2" >}}

#### Objetivo

Usar Series y DataFrames de pandas para seleccionar, transformar, agrupar, unir y reorganizar datos.

#### Desarrollo

{{% steps %}}

1. **Carga.** Lee `viajes.csv`, `estaciones.csv` y `usuarios.csv` (de la versión limpia) con los tipos correctos y revisa `info()` y `describe()`.
2. **Selección y transformación.** Filtra los viajes de más de 30 minutos en fin de semana y crea columnas de hora, día de la semana y velocidad media.
3. **Agrupar.** Calcula por estación de origen el número de viajes, los km medios y el porcentaje de viajes en fin de semana, ordenado de mayor a menor.
4. **Unir y reorganizar.** Une viajes con estaciones (origen y destino, con sufijos) y con usuarios, y construye una tabla dinámica de viajes por barrio de origen y tipo de abono.
5. **Series.** Extrae la serie diaria de viajes con `resample("D")` y calcula su media móvil de 7 días.

{{% /steps %}}

#### Lista de comprobación

- [ ] Carga con tipos correctos.
- [ ] Filtros y columnas nuevas vectorizadas.
- [ ] Agregaciones con nombre.
- [ ] Uniones, tabla dinámica y serie temporal.

---

## Práctica 4.3 · Gráficos y regresión

{{< practica num="4.3" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA4: c" teo="4.4" entorno="Jupyter · matplotlib · seaborn" entrega="cuadernos/p4_3-graficos.ipynb + informes/figuras/" >}}

{{< teoria "4.3" >}}

#### Objetivo

Representar los datos y las rectas y curvas de regresión con matplotlib y seaborn.

#### Desarrollo

{{% steps %}}

1. **Distribuciones.** Dibuja el histograma de la duración de los viajes y un diagrama de cajas por tipo de abono. Comenta lo que se ve.
2. **Recta.** Con `regplot`, dibuja la recta de regresión de minutos frente a km sobre una muestra. Calcula la misma recta con `LinearRegression` y escribe la ecuación en el título.
3. **Curva.** Dibuja los viajes por hora del día con curvas de grado 1, 2 y 3 en tres paneles y elige la que mejor describe los datos, justificándolo.
4. **Logística.** Crea una variable binaria «viaje largo» (más de 30 minutos) y dibuja con `regplot(logistic=True)` su probabilidad frente a los km.
5. **Por grupos.** Usa `lmplot` con `col="abono"` para comparar la relación minutos-km entre tipos de abono. Guarda todas las figuras en PNG con `dpi=150`.

{{% /steps %}}

#### Lista de comprobación

- [ ] Gráficos de distribución comentados.
- [ ] Recta de regresión con su ecuación.
- [ ] Curvas polinómicas comparadas y logística.
- [ ] Comparación por grupos y figuras guardadas.

---

## Práctica 4.4 · Integrar tres fuentes

{{< practica num="4.4" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA4: d" teo="4.5" entorno="Jupyter · pandas" entrega="src/bicituria/analisis/integrar.py + cuadernos/p4_4-integrar.ipynb" >}}

{{< teoria "4.4" >}}

#### Objetivo

Integrar y limpiar datos de fuentes distintas en una tabla coherente, comprobando cada unión.

#### Desarrollo

{{% steps %}}

1. **Datos con errores.** Genera los datos **con errores** (sin `--limpio`) en otra carpeta y lee viajes, ocupación y tiempo.
2. **Problemas.** Haz una tabla con los problemas que impiden unirlos: fechas en dos formatos, estaciones de destino inexistentes, lecturas de ocupación duplicadas o negativas.
3. **Limpieza.** Resuélvelos en funciones pequeñas (`normalizar_fechas`, `quitar_duplicados`, `validar_estaciones`) que devuelvan los datos limpios y cuántas filas han cambiado.
4. **Integración.** Programa `integrar(viajes, ocupacion, tiempo)` que produzca una fila por estación y hora con bicis, salidas, llegadas y tiempo, usando `validate` en cada `merge`. Comprueba el número de filas tras cada paso.
5. **Comparación.** Compara tu tabla integrada con la que sale de los datos limpios: ¿cuántas filas o valores difieren y por qué?

{{% /steps %}}

#### Lista de comprobación

- [ ] Problemas de integración identificados.
- [ ] Funciones de limpieza que informan de los cambios.
- [ ] Integración validada fila a fila.
- [ ] Comparación con la versión limpia.

---

## Práctica 4.5 · KDD sobre las incidencias

{{< practica num="4.5" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA4: e, f" teo="4.6 4.7" entorno="Jupyter · pandas · scikit-learn" entrega="cuadernos/p4_5-kdd.ipynb" >}}

{{< teoria "4.5" >}}

#### Objetivo

Seguir las fases del proceso KDD para extraer patrones de las incidencias, aplicando regresión y árboles de decisión.

#### Desarrollo

{{% steps %}}

1. **Objetivo.** Formula una pregunta: «¿qué bicis y estaciones acumulan más averías y se puede prever cuántas habrá cada semana?».
2. **Selección y preprocesado.** Une incidencias con viajes (kilómetros acumulados por bici) y estaciones. Limpia los textos mal codificados y los vacíos. Documenta cada decisión en Markdown, indicando la fase KDD.
3. **Transformación.** Construye una tabla por bici con km totales, número de viajes, antigüedad y número de incidencias.
4. **Minería.** Ajusta una regresión lineal y una polinómica de grado 2 del número de incidencias frente a los km y compáralas con datos de prueba. Entrena un árbol de decisión de profundidad 3 que prediga si una bici tendrá más de una incidencia e imprime sus reglas con `export_text`.
5. **Interpretación.** Explica las reglas del árbol en lenguaje del taller y valora si el patrón es válido, útil y comprensible.

{{% /steps %}}

#### Lista de comprobación

- [ ] Las cinco fases de KDD identificadas en el cuaderno.
- [ ] Tabla por bici construida.
- [ ] Regresiones y árbol evaluados con datos de prueba.
- [ ] Interpretación para el taller.

---

## Práctica 4.6 · Clasificar avisos y analizar la red

{{< practica num="4.6" tipo="Guiada" duracion="2 h" nivel="3" ra="RA4: f" teo="4.7 4.8" entorno="Jupyter · scikit-learn · NetworkX" entrega="cuadernos/p4_6-texto-y-red.ipynb" >}}

{{< teoria "4.6" >}}

#### Objetivo

Aplicar algoritmos de clasificación de texto (procesamiento del lenguaje natural) y de análisis de redes.

#### Desarrollo

{{% steps %}}

1. **Clasificador.** Entrena la canalización TF-IDF + regresión logística de la teoría con las incidencias etiquetadas y muestra el informe de clasificación y la matriz de confusión.
2. **Más difícil.** Crea una versión «realista» del texto: quita tildes al azar, cambia letras en el 10 % de las palabras y añade frases sin relación. Vuelve a entrenar y evaluar. Prueba también un árbol de decisión y compara.
3. **Etiquetar.** Usa el mejor clasificador para proponer la categoría de las incidencias sin etiquetar y revisa a mano 20 de ellas.
4. **La red.** Construye el grafo dirigido y ponderado de viajes con NetworkX. Calcula grado de entrada y salida, PageRank e intermediación y muestra las cinco estaciones más centrales con cada medida.
5. **Comunidades.** Detecta comunidades con Louvain y compáralas con los barrios: ¿qué porcentaje de estaciones cae en la comunidad mayoritaria de su barrio? Dibuja el grafo con las estaciones en su posición (latitud y longitud) y coloreadas por comunidad.

{{% /steps %}}

#### Lista de comprobación

- [ ] Clasificador de texto evaluado.
- [ ] Efecto del ruido medido y modelos comparados.
- [ ] Medidas de centralidad calculadas.
- [ ] Comunidades comparadas con los barrios y dibujadas.

---

## Tarea del proyecto · El componente de análisis

{{< practica etiqueta="Proyecto" num="UD04" tipo="Proyecto" duracion="1,5 h" nivel="3" ra="RA4: a, b, c, d, e, f" teo="4.5 4.8" entorno="Python 3.12 · pandas · scikit-learn · NetworkX · pytest" entrega="src/bicituria/analisis/" >}}

{{< teoria "4.P" >}}

Convierte los cuadernos de la unidad en el subpaquete `bicituria.analisis`: `integrar.py` (limpieza e integración de la práctica 4.4), `ocupacion.py` (estadísticos con NumPy de la práctica 4.1), `incidencias.py` (una clase `ClasificadorIncidencias` con `fit`, `predict` y métodos para guardar y cargar el modelo con `joblib`), `red.py` (centralidades y comunidades) y `graficos.py` (funciones que devuelven figuras de matplotlib). Cada función tiene anotaciones de tipo y al menos una prueba; las del clasificador comprueban que predice una de las categorías conocidas y que, con semilla fija, da siempre lo mismo. Un cuaderno `cuadernos/demo-analisis.ipynb` usa solo el paquete (sin copiar código) y reproduce los resultados principales. Publica la versión 0.2.0.

- [ ] Subpaquete con los cinco módulos.
- [ ] Clasificador guardable y probado.
- [ ] Cuaderno de demostración que solo usa el paquete.
- [ ] Versión 0.2.0 etiquetada.
