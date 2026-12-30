---
title: "UD04 · Teoría"
weight: 1
bookToc: true
---

# UD04 · NumPy, pandas y extracción de patrones

## Resumen del tema

Los componentes de IA trabajan con **datos en memoria**, y en Python eso significa NumPy y pandas. En esta unidad programas análisis con arrays multidimensionales en cuadernos Jupyter, manejas *Series* y *DataFrames*, representas los datos y las rectas y curvas de regresión con matplotlib y seaborn, integras y limpias fuentes distintas, sigues el proceso **KDD** de descubrimiento de conocimiento y aplicas algoritmos de clasificación y regresión, de procesamiento de texto y de análisis de redes a los datos de BiciTuria.

{{< ra "RA4:a,b,c,d,e,f" >}}

> [!TIP]
> **Desde cero.** Un bucle `for` que suma un millón de números en Python es como contar monedas una a una; NumPy es la máquina que las cuenta todas a la vez. Por eso en análisis de datos casi nunca se escriben bucles sobre los datos: se escriben **operaciones sobre arrays enteros**.

### Objetivos de aprendizaje

- Programar con arrays multidimensionales de NumPy en cuadernos Jupyter.
- Manejar Series y DataFrames de pandas para seleccionar, agrupar y unir datos.
- Representar datos y rectas o curvas de regresión con matplotlib y seaborn.
- Integrar y limpiar datos de fuentes distintas.
- Aplicar el proceso KDD para extraer patrones.
- Aplicar algoritmos de clasificación, regresión lineal y logística, árboles, regresión polinómica, procesamiento de texto y análisis de redes.

---

## 1. NumPy en cuadernos Jupyter

Un **cuaderno Jupyter** mezcla celdas de código, sus resultados (tablas, gráficos) y texto en Markdown: es la herramienta habitual para explorar datos y explicar un análisis. Se abre con `uv run jupyter lab` o directamente en VS Code con el núcleo del proyecto (`ipykernel`).

El **{{< g "array" "array" >}}** de NumPy (`ndarray`) es una rejilla de números del mismo tipo con una **forma** (`shape`): un vector tiene forma `(n,)`, una matriz `(filas, columnas)` y la ocupación de 40 estaciones durante 24 horas, `(40, 24)`.

```python
import numpy as np

rng = np.random.default_rng(2026)               # generador con semilla: resultados repetibles
ocupacion = rng.integers(0, 21, size=(40, 24))  # 40 estaciones × 24 horas
capacidad = rng.integers(12, 25, size=40)

ocupacion.shape            # (40, 24)
ocupacion.dtype            # int64
ocupacion[0]               # las 24 horas de la primera estación
ocupacion[:, 8]            # todas las estaciones a las 8:00
ocupacion[ocupacion == 0]  # selección booleana: las lecturas con la estación vacía
ocupacion.mean(axis=1)     # media de cada estación (recorre las columnas)
ocupacion.max(axis=0)      # máximo de cada hora (recorre las filas)
```

El parámetro **`axis`** confunde al principio: `axis=0` opera «hacia abajo» (resultado por columna) y `axis=1` «hacia la derecha» (resultado por fila). Otras operaciones habituales: `reshape` (cambiar la forma sin copiar), `concatenate` y `stack` (unir), `argmax` (posición del máximo), `np.where(cond, a, b)` (elegir elemento a elemento) y el álgebra lineal de `np.linalg`.

{{< practicas "4.1" >}}

## 2. Vectorización y difusión

**{{< g "vectorizar" "Vectorizar" >}}** es escribir la operación sobre todo el array: NumPy la ejecuta en código compilado, decenas o cientos de veces más rápido que un bucle de Python.

```python
# Con bucles (lento)
porcentaje = np.empty_like(ocupacion, dtype=float)
for i in range(ocupacion.shape[0]):
    for j in range(ocupacion.shape[1]):
        porcentaje[i, j] = ocupacion[i, j] / capacidad[i]

# Vectorizado con difusión (rápido y más claro)
porcentaje = ocupacion / capacidad[:, None]      # (40, 24) / (40, 1)
```

La **{{< g "difusion" "difusión" >}}** (*broadcasting*) permite operar arrays de formas distintas: NumPy compara las formas desde la derecha y «estira» las dimensiones de tamaño 1. `capacidad[:, None]` convierte el vector `(40,)` en una columna `(40, 1)` que se estira a las 24 horas. Así se estandariza cada hora restando su media y dividiendo por su desviación en una línea: `(ocupacion - ocupacion.mean(axis=0)) / ocupacion.std(axis=0)`.

{{< animacion titulo="Difusión: dividir cada fila por su capacidad" alto="250" >}}
nodos:
  - {id: a, x: 110, y: 100, t: "ocupación", sub: "forma (40, 24)", forma: caja, w: 150, h: 70, c: 1}
  - {id: b, x: 300, y: 100, t: "capacidad[:, None]", sub: "forma (40, 1)", forma: caja, w: 170, h: 70, c: 3}
  - {id: b2, x: 300, y: 100, t: "estirada", sub: "forma (40, 24)", forma: caja, w: 170, h: 70, c: 3}
  - {id: r, x: 500, y: 100, t: "porcentaje", sub: "forma (40, 24)", forma: caja, w: 150, h: 70, c: 2}
  - {id: m, x: 300, y: 205, t: "", forma: texto, w: 460, h: 20}
flechas: []
pasos:
  - texto: "Queremos dividir las 24 lecturas de cada estación por **su** capacidad. Los datos tienen forma (40, 24)."
    mostrar: [a, m]
    cambiar: {m: "40 estaciones × 24 horas"}
  - texto: "La capacidad es un vector de 40. Con `[:, None]` se convierte en una **columna** de forma (40, 1)."
    mostrar: [b]
    cambiar: {m: "Una columna: un valor por estación"}
  - texto: "NumPy compara las formas desde la derecha: 24 y 1 son compatibles, así que **estira** la columna a las 24 horas, sin copiar datos."
    ocultar: [b]
    mostrar: [b2]
    resaltar: [b2]
    cambiar: {m: "La dimensión de tamaño 1 se estira"}
  - texto: "La división se hace elemento a elemento en código compilado: el resultado tiene forma (40, 24) y no hemos escrito ningún bucle."
    mostrar: [r]
    resaltar: [r]
    cambiar: {m: "Resultado sin bucles"}
{{< /animacion >}}

{{< ilustra id="ud04-difusion" alt="Difusión de NumPy: a una tabla de 2 filas por 3 columnas se le suma una fila de 3. NumPy repite la fila en cada fila de la tabla y suma sin bucles." pie="La fila se repite en todas las filas de la tabla." >}}

{{< practicas "4.2" >}}

## 3. pandas: Series y DataFrames

pandas añade **etiquetas** a los arrays. Una **Series** es una columna con índice; un **{{< g "dataframe" "DataFrame" >}}**, una tabla de Series que comparten índice. Por dentro, cada columna sigue siendo un array, así que las operaciones vectorizadas funcionan igual.

```python
import pandas as pd

viajes = pd.read_csv("datos/viajes.csv", parse_dates=["inicio", "fin"])
estaciones = pd.read_csv("datos/estaciones.csv")

viajes.info()                                   # columnas, tipos y nulos
viajes.describe()                               # resumen estadístico
viajes.loc[viajes["minutos"] > 60, ["usuario", "origen", "minutos"]]   # filtrar por etiquetas
viajes.iloc[:5]                                 # por posición

viajes["hora"] = viajes["inicio"].dt.hour       # nueva columna vectorizada
por_hora = viajes.groupby("hora").size()        # Series: viajes por hora
resumen = (viajes.groupby("origen")
           .agg(viajes=("id", "size"), km_medios=("km", "mean"))
           .sort_values("viajes", ascending=False))

con_barrio = viajes.merge(estaciones[["id", "barrio"]],
                          left_on="origen", right_on="id", suffixes=("", "_est"))
tabla = con_barrio.pivot_table(index="barrio", columns="hora", values="id", aggfunc="count")
```

Las operaciones clave son **seleccionar** (`loc`, `iloc`, máscaras booleanas), **transformar** (columnas nuevas, `map`, `apply` solo cuando no hay alternativa vectorizada), **agrupar** (`groupby` + `agg`), **unir** (`merge`, `concat`) y **reorganizar** (`pivot_table`, `melt`). Encadenarlas entre paréntesis, como arriba, deja el análisis legible de arriba abajo.

{{< practicas "4.3" >}}

## 4. Representar datos y rectas de regresión

**matplotlib** es la base de los gráficos en Python; **seaborn** se apoya en ella y dibuja gráficos estadísticos directamente desde un DataFrame, incluidas las **rectas y curvas de regresión** con su banda de confianza:

```python
import matplotlib.pyplot as plt
import seaborn as sns

muestra = viajes.sample(3000, random_state=2026)
fig, ejes = plt.subplots(1, 2, figsize=(11, 4))

sns.regplot(data=muestra, x="km", y="minutos", ax=ejes[0],
            scatter_kws={"alpha": 0.2, "s": 8})              # recta de regresión lineal
ejes[0].set(title="Duración frente a distancia", xlabel="km", ylabel="minutos")

por_hora = viajes.groupby("hora").size().reset_index(name="viajes")
sns.regplot(data=por_hora, x="hora", y="viajes", order=3, ax=ejes[1])   # curva polinómica de grado 3
ejes[1].set(title="Viajes por hora y curva de grado 3")

fig.tight_layout()
fig.savefig("informes/figuras/regresion.png", dpi=150)
```

`regplot` admite `order=n` para curvas polinómicas, `logistic=True` para una variable objetivo binaria y `lowess=True` para una curva suavizada sin forma fija. `lmplot` repite el gráfico por grupos (`hue="barrio"`, `col="abono"`). Para cada gráfico: título, ejes con unidades, transparencia cuando hay muchos puntos y una frase que diga qué se ve.

{{< practicas "4.4" >}}

## 5. Integrar y limpiar fuentes

Los datos útiles casi nunca están en un solo fichero. **Integrar** es unir fuentes distintas en una tabla coherente, y casi siempre obliga a **limpiar** por el camino:

| Problema al integrar | Ejemplo en BiciTuria | Solución |
|---|---|---|
| Claves con formato distinto | `"1"` en un fichero y `1` en otro | Convertir al mismo tipo antes de unir. |
| Granularidad distinta | Viajes por segundo, tiempo por hora | Redondear o agregar a la misma unidad (`dt.floor("h")`). |
| Claves que no casan | Viajes a la estación 999 | `merge(..., indicator=True)` y revisar `left_only`. |
| Duplicados | La misma lectura dos veces | `drop_duplicates` tras decidir qué columnas la identifican. |
| Unidades distintas | Céntimos frente a euros | Convertir a una sola unidad y anotarla. |
| Formatos de fecha mezclados | `2026-03-01` y `01/03/2026` | `pd.to_datetime(..., format="mixed", dayfirst=True)` y revisar. |

```python
import json

ocupacion = pd.read_json("datos/ocupacion.jsonl", lines=True)
ocupacion["ts"] = pd.to_datetime(ocupacion["ts"])
with open("datos/tiempo.json", encoding="utf-8") as f:
    tiempo = pd.json_normalize(json.load(f), record_path="datos")   # la lista anidada «datos»
tiempo["hora"] = pd.to_datetime(tiempo["hora"])

viajes["hora_ts"] = viajes["inicio"].dt.floor("h")
salidas = viajes.groupby(["origen", "hora_ts"]).size().rename("salidas").reset_index()

integrado = (ocupacion
             .merge(salidas, left_on=["estacion", "ts"], right_on=["origen", "hora_ts"],
                    how="left", validate="one_to_one")
             .fillna({"salidas": 0})
             .merge(tiempo, left_on="ts", right_on="hora", how="left"))
```

El parámetro `validate` hace que pandas lance un error si la unión no es del tipo esperado (por ejemplo, si hay duplicados que multiplicarían filas sin avisar). Tras cada unión, **comprueba** el número de filas.

{{< ilustra id="ud04-integrar" alt="Dos tablas se unen por la estación. Viajes tiene Puerto, Norte y Sur; estaciones tiene Puerto, Norte y Centro. Con un cruce por la izquierda, Sur se queda sin barrio, con un hueco." pie="Lo que no encuentra pareja queda como NaN: hay que mirarlo." >}}

> [!TIP]
> **Cuenta las filas antes y después de cada unión.** Si han crecido sin esperarlo, la clave está repetida.

{{< practicas "4.5" >}}

## 6. El proceso KDD

El **{{< g "kdd" "KDD" >}}** (*Knowledge Discovery in Databases*, Fayyad y otros, 1996) describe el descubrimiento de conocimiento como un proceso de cinco fases, con vueltas atrás cuando algo no encaja:

```mermaid
flowchart LR
    D[(Datos)] --> S[Selección]
    S --> P[Preprocesado]
    P --> T[Transformación]
    T --> M[Minería de datos]
    M --> I[Interpretación<br>y evaluación]
    I --> C([Conocimiento])
    I -.-> S
```

| Fase | Qué se hace | En el análisis de incidencias |
|---|---|---|
| **Selección** | Elegir los datos relevantes para el objetivo | Incidencias del año con estación y bici. |
| **Preprocesado** | Limpiar errores, nulos, duplicados | Quitar textos vacíos y corregir caracteres mal codificados. |
| **Transformación** | Crear y reducir variables | Texto normalizado → TF-IDF; hora y día de la semana. |
| **Minería** | Aplicar algoritmos que extraen patrones | Clasificar el tipo de avería; agrupar estaciones con averías parecidas. |
| **Interpretación** | Validar y explicar los patrones | ¿Las averías de frenos se concentran en ciertas bicis? ¿Es útil para el taller? |

La minería es solo una fase: la mayor parte del trabajo está en las anteriores. Y un patrón solo es **conocimiento** si es válido con datos nuevos, novedoso, útil para alguien y comprensible.

{{< practicas "4.6" >}}

## 7. Clasificación y regresión

Los algoritmos clásicos de scikit-learn comparten la misma interfaz (`fit`, `predict`), la del `Predictor` de la UD02:

| Algoritmo | Tipo | Cuándo |
|---|---|---|
| **Regresión lineal** | Regresión | Relación aproximadamente lineal; muy interpretable (coeficientes). |
| **Regresión polinómica** | Regresión | Relación curva: `PolynomialFeatures(grado)` + regresión lineal. |
| **Regresión logística** | Clasificación | Clases a partir de una combinación lineal; da probabilidades. |
| **Árbol de decisión** | Ambos | Reglas «si… entonces» legibles; captura interacciones. |

```python
from sklearn.linear_model import LinearRegression, LogisticRegression
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import PolynomialFeatures
from sklearn.tree import DecisionTreeClassifier, export_text

lineal = LinearRegression().fit(viajes[["km"]], viajes["minutos"])
lineal.coef_, lineal.intercept_          # minutos por km y minutos fijos

polinomica = make_pipeline(PolynomialFeatures(3), LinearRegression())
polinomica.fit(por_hora[["hora"]], por_hora["viajes"])

arbol = DecisionTreeClassifier(max_depth=3, random_state=2026).fit(X, y)
print(export_text(arbol, feature_names=list(X.columns)))   # las reglas, en texto
```

Siempre se evalúa con datos que el modelo no ha visto (partición de entrenamiento y prueba) y se compara con una referencia sencilla. El diseño y la evaluación a fondo los viste en [Diseño y evaluación de modelos](https://lorenalresusta.github.io/Modelos-AA/); aquí lo importante es **integrarlos en componentes**.

{{< ilustra id="ud05-clasificar-predecir" alt="Regresión: predecir un número, la recta que pasa entre los puntos. Clasificación: predecir una clase, la línea que separa dos grupos." pie="¿La respuesta es un número o una categoría?" >}}

{{< practicas "4.7" >}}

## 8. Texto y redes sociales

**Procesamiento del lenguaje natural.** Para clasificar incidencias, el texto se convierte en números con TF-IDF y se entrena un clasificador. Una canalización (*pipeline*) une los dos pasos, de modo que el componente recibe texto y devuelve la categoría:

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.model_selection import train_test_split

inc = pd.read_csv("datos/incidencias.csv")
etiquetadas = inc.dropna(subset=["categoria"])
X_tr, X_te, y_tr, y_te = train_test_split(etiquetadas["texto"], etiquetadas["categoria"],
                                          test_size=0.25, stratify=etiquetadas["categoria"],
                                          random_state=2026)
clasificador = make_pipeline(TfidfVectorizer(ngram_range=(1, 2), min_df=2),
                             LogisticRegression(max_iter=1000))
clasificador.fit(X_tr, y_tr)
sin_categoria = inc.loc[inc["categoria"].isna(), "texto"]
clasificador.predict(sin_categoria)       # propone la categoría de las que no la tienen
```

> [!NOTE]
> Los textos sintéticos de BiciTuria son muy regulares y el clasificador acierta casi siempre. Con incidencias reales, escritas con prisa y faltas de ortografía, la tarea es mucho más difícil: por eso en las prácticas añadirás ruido y frases ambiguas.

**Análisis de redes.** Una red social es un grafo de personas y relaciones; la red de BiciTuria es un grafo **dirigido** y **ponderado** de estaciones unidas por viajes. **NetworkX** calcula sus propiedades:

```python
import networkx as nx
from networkx.algorithms.community import louvain_communities

pares = viajes.groupby(["origen", "destino"]).size().reset_index(name="viajes")
G = nx.DiGraph()
G.add_weighted_edges_from(pares.itertuples(index=False, name=None))

pagerank = nx.pagerank(G, weight="weight")                 # estaciones más «centrales»
grado = dict(G.in_degree(weight="weight"))                 # viajes que llegan a cada una
comunidades = louvain_communities(G.to_undirected(), weight="weight", seed=2026)
```

- **Centralidad** (grado, intermediación, PageRank): qué nodos son más importantes. En redes sociales, quién influye; en BiciTuria, qué estaciones conviene vigilar.
- **Comunidades**: grupos de nodos muy conectados entre sí. ¿Coinciden con los barrios?
- **Caminos y conectividad**: estaciones aisladas, distancias en saltos.

{{< practicas "4.8" >}}

## Autoevaluación

{{< quiz >}}
- q: "Un array tiene forma (40, 24). ¿Qué forma tiene el resultado de .mean(axis=0)?"
  options: ["(40,)", "(24,)", "(40, 24)", "Un número"]
  answer: 1
  explain: "axis=0 recorre las filas: queda un valor por columna (por hora)."
- q: "¿Por qué funciona ocupacion / capacidad[:, None] con formas (40, 24) y (40, 1)?"
  options: ["Por la difusión, que estira la dimensión de tamaño 1", "Porque NumPy ignora las formas", "Porque es un bucle oculto de Python", "No funciona"]
  answer: 0
  explain: "Las dimensiones se comparan desde la derecha; 1 es compatible con cualquier tamaño."
- q: "¿Qué parámetro de seaborn.regplot dibuja una curva polinómica de grado 3?"
  options: ["degree=3", "order=3", "poly=True", "lowess=3"]
  answer: 1
  explain: "order fija el grado del polinomio."
- q: "¿Para qué sirve validate='one_to_one' en un merge?"
  options: ["Para que sea más rápido", "Para que pandas avise si hay duplicados que multiplicarían filas", "Para ordenar el resultado", "Para borrar nulos"]
  answer: 1
  explain: "Comprueba el tipo de unión esperado."
- q: "¿En qué fase del KDD se convierte el texto de las incidencias en TF-IDF?"
  options: ["Selección", "Preprocesado", "Transformación", "Interpretación"]
  answer: 2
  explain: "Crear y reducir variables es la transformación."
- q: "En el grafo de viajes, ¿qué mide PageRank?"
  options: ["La distancia entre estaciones", "La importancia de cada estación según los viajes que recibe y de dónde vienen", "El número de bicis", "El tiempo de cada viaje"]
  answer: 1
  explain: "Es una medida de centralidad."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud04-analisis-datos/ud04-juego/): quiz, parejas y caza de errores.
