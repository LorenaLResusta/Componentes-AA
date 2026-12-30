---
title: "UD01 · Teoría"
weight: 1
bookToc: true
---

# UD01 · Del problema al algoritmo

## Resumen del tema

Antes de escribir una sola línea de Python hay que **entender el problema** y decidir cómo se va a resolver. En esta unidad aprendes a leer la documentación de análisis de un sistema de inteligencia artificial, a quedarte con lo esencial, a dividir el problema en partes manejables de arriba abajo y de abajo arriba, a modelizarlo con estructuras como los grafos y estrategias como la búsqueda, y a representar los algoritmos con pseudocódigo y diagramas de flujo. El ejemplo que recorre toda la unidad es el **reequilibrado** de BiciTuria: decidir cada mañana qué bicis mueve la furgoneta y entre qué estaciones.

{{< ra "RA1:a,b,c,d" >}}

> [!TIP]
> **Desde cero.** Una receta de cocina es un algoritmo: una lista de pasos ordenados (cortar, sofreír, añadir) con decisiones («si está muy espeso, añade agua») y repeticiones («remueve hasta que hierva»). Programar es escribir recetas tan precisas que las pueda seguir una máquina que no sabe cocinar.

### Objetivos de aprendizaje

- Interpretar la documentación de análisis de un problema de IA y extraer entradas, salidas, restricciones y criterios de éxito.
- Aplicar la abstracción y la descomposición descendente y ascendente.
- Modelizar un problema con estructuras de datos (listas, diccionarios, grafos) y estrategias de búsqueda y heurísticas.
- Representar algoritmos con pseudocódigo y diagramas de flujo.

---

## 1. Interpretar el problema

Los proyectos de IA empiezan con un **documento de análisis**: lo que se quiere conseguir, escrito por alguien que conoce el negocio, no la programación. Interpretarlo bien es la mitad del trabajo. De cada enunciado hay que sacar, por escrito:

| Pregunta | En el reequilibrado de BiciTuria |
|---|---|
| **Objetivo** | Que a las 7:30 ninguna estación esté vacía ni llena. |
| **Entradas** | Bicis y anclajes de cada estación a las 5:00, previsión de demanda, posición del almacén. |
| **Salidas** | Una lista ordenada de movimientos: «carga 6 en E01, descarga 6 en E02». |
| **Restricciones** | Una furgoneta de 10 plazas, 2 horas de ruta, no superar la capacidad de ninguna estación. |
| **Criterio de éxito** | Número de estaciones desequilibradas a las 7:30 y kilómetros recorridos. |
| **Supuestos** | Durante la ruta no hay viajes (de madrugada apenas los hay). |

Algunas preguntas que conviene hacer siempre al autor del análisis, porque los enunciados rara vez las responden:

- **¿Qué significa exactamente «equilibrada»?** ¿La mitad de los anclajes ocupados? ¿Depende de la demanda prevista de cada estación?
- **¿Qué es más importante** si no se puede todo: menos kilómetros o menos estaciones vacías?
- **¿Qué pasa en los casos raros**: una estación averiada, una furgoneta que no sale, más bicis que anclajes en total?
- **¿Qué tamaño tiene** el problema real: 5 estaciones o 300? Un algoritmo que prueba todas las combinaciones funciona con 5 y no termina nunca con 300.

> [!NOTE]
> Un problema de IA no siempre se resuelve con aprendizaje automático. El reequilibrado es sobre todo un problema de **búsqueda y optimización**; el aprendizaje automático solo entra para **prever** cuántas bicis hará falta en cada estación (lo hiciste en [Diseño y evaluación de modelos](https://lorenalresusta.github.io/Modelos-AA/)).

{{< practicas "1.1" >}}

## 2. Abstracción

La **{{< g "abstraccion" "abstracción" >}}** consiste en quedarse con lo que influye en la solución y descartar lo demás. Para el reequilibrado, una estación es:

```text
Estación: identificador, bicis, capacidad, posición
```

No importan su color, su dirección postal ni el modelo de sus anclajes. Las calles de Valencia se reducen a **distancias entre estaciones**. La furgoneta, a una **capacidad** y una posición. Cada abstracción es una decisión de diseño que debe quedar escrita, porque si cambia el problema (por ejemplo, si hay estaciones solo para bicis eléctricas) habrá que revisarla.

La abstracción tiene **niveles**: en el nivel más alto, el sistema es «planificador de rutas»; un nivel más abajo, «calcula desequilibrios», «empareja estaciones», «ordena la ruta»; y en el más bajo, cada una de esas piezas es una función con sus datos. Pasar de un nivel a otro es precisamente la descomposición.

{{< practicas "1.2" >}}

## 3. Descomposición descendente y ascendente

En el **{{< g "top_down" "diseño descendente" >}}** (*top-down*) se parte del problema completo y se divide en subproblemas, y estos en otros más pequeños, hasta que cada uno se puede programar sin dificultad:

```mermaid
flowchart TD
    R[Planificar el reequilibrado] --> A[Calcular desequilibrios]
    R --> B[Emparejar donantes y receptoras]
    R --> C[Ordenar la ruta de la furgoneta]
    A --> A1[Leer el estado de las estaciones]
    A --> A2[Calcular el objetivo de cada estación]
    B --> B1[Ordenar por desequilibrio]
    B --> B2[Asignar bicis respetando la carga]
    C --> C1[Calcular distancias]
    C --> C2[Buscar el camino más corto]
```

En el **diseño ascendente** (*bottom-up*) se programan y prueban primero las piezas pequeñas y reutilizables (una función de distancia, una que lee el estado de una estación) y después se combinan. En la práctica se mezclan: se diseña de arriba abajo para no perder de vista el objetivo y se construye de abajo arriba para tener pronto piezas que funcionan y se pueden probar.

| | Descendente | Ascendente |
|---|---|---|
| **Empieza por** | El problema completo | Las piezas básicas |
| **Ventaja** | Nunca se pierde el objetivo | Piezas probadas y reutilizables desde el principio |
| **Riesgo** | Descubrir tarde que una pieza es imposible | Construir piezas que luego no encajan |
| **Encaja con** | El análisis y el diseño | Las bibliotecas y las pruebas unitarias |

Una buena descomposición produce módulos con **una sola responsabilidad**, con entradas y salidas claras y que dependen poco unos de otros: así se pueden programar, probar y cambiar por separado. Ese es el germen de los **componentes** de este módulo.

> [!TIP]
> **Resuélvelo primero a mano.** Hazlo con tres estaciones y un papel. Los pasos que has seguido son casi el algoritmo.

{{< practicas "1.3" >}}

## 4. Modelizar con estructuras de datos

Modelizar es elegir **cómo se representa** el problema en el ordenador. La estructura adecuada simplifica el algoritmo:

| Necesidad | Estructura de Python | Ejemplo |
|---|---|---|
| Secuencia ordenada | `list` | La ruta: `["A", "E02", "E04"]` |
| Buscar por clave | `dict` | Bicis por estación: `{"E01": 18}` |
| Elementos únicos | `set` | Estaciones ya visitadas |
| Registro inmutable | `tuple` | Un movimiento: `("E01", "E02", 6)` |
| Cola (primero en entrar, primero en salir) | `collections.deque` | Estaciones pendientes en una búsqueda en anchura |
| Cola de prioridad | `heapq` | Siguiente nodo más cercano en Dijkstra |
| Red de relaciones | **grafo** (dict de dicts) | Distancias entre estaciones |

Un **{{< g "grafo" "grafo" >}}** es la estructura estrella de los problemas de IA: nodos unidos por aristas, que pueden tener un **peso** (distancia, tiempo, número de viajes). Se representa a menudo con un diccionario de diccionarios (lista de adyacencia):

```python
# Minutos en furgoneta entre el almacén (A) y algunas estaciones
grafo = {
    "A":   {"E01": 4, "E02": 6},
    "E01": {"A": 4, "E02": 3, "E03": 5},
    "E02": {"A": 6, "E01": 3, "E04": 4},
    "E03": {"E01": 5, "E04": 2},
    "E04": {"E02": 4, "E03": 2},
}
```

{{< ilustra id="ud01-estructuras" alt="Tres estructuras y cuándo usarlas. Lista: elementos en orden, se busca por posición. Diccionario: se busca por nombre. Conjunto: sin repetidos, para saber si algo está." pie="¿Cómo lo vas a buscar? Eso decide la estructura." >}}

{{< practicas "1.4" >}}

## 5. Estrategias: búsqueda y heurísticas

Muchos problemas de IA se modelizan como una **búsqueda en un espacio de estados**: un estado inicial, unas acciones que pasan de un estado a otro, un estado objetivo y, a veces, un coste. Encontrar la ruta de la furgoneta es buscar un camino en el grafo.

- **Búsqueda en anchura** (BFS): explora primero los vecinos más cercanos en número de pasos. Encuentra el camino con menos aristas. Usa una cola.
- **Búsqueda en profundidad** (DFS): sigue un camino hasta el final antes de volver atrás. Usa una pila (o recursión). Gasta poca memoria, pero no garantiza el camino más corto.
- **Dijkstra**: encuentra el camino de **menor coste** cuando las aristas tienen pesos positivos, expandiendo siempre el nodo pendiente más cercano. Usa una cola de prioridad.
- **A\***: como Dijkstra, pero suma al coste una **{{< g "heuristica" "heurística" >}}** que estima lo que falta (por ejemplo, la distancia en línea recta). Si la heurística nunca sobreestima, sigue encontrando el óptimo explorando menos nodos.

```python
import heapq

def camino_mas_corto(grafo, origen, destino):
    """Dijkstra: devuelve el camino de menor coste y su coste."""
    dist = {origen: 0}
    previo = {}
    cola = [(0, origen)]                      # (coste acumulado, nodo)
    while cola:
        d, nodo = heapq.heappop(cola)         # el pendiente más cercano
        if nodo == destino:
            break
        if d > dist[nodo]:                    # entrada antigua de la cola
            continue
        for vecino, coste in grafo[nodo].items():
            nd = d + coste
            if nd < dist.get(vecino, float("inf")):
                dist[vecino] = nd
                previo[vecino] = nodo
                heapq.heappush(cola, (nd, vecino))
    camino = [destino]
    while camino[-1] != origen:
        camino.append(previo[camino[-1]])
    return camino[::-1], dist[destino]

camino_mas_corto(grafo, "A", "E04")           # (['A', 'E02', 'E04'], 10)
```

Cuando el espacio de soluciones es enorme (con 300 estaciones, el número de rutas posibles tiene cientos de cifras), no se busca el óptimo: se usa una **heurística voraz**, que en cada paso toma la decisión que parece mejor en ese momento. Para el reequilibrado: emparejar primero la estación con más exceso con la que tiene más falta. No garantiza la mejor solución, pero da una buena en milisegundos.

{{< animacion titulo="Heurística voraz del reequilibrado" alto="290" >}}
nodos:
  - {id: e1, x: 90, y: 70, t: "E01 · sobran 8", forma: caja, w: 160, h: 46, c: 1}
  - {id: e5, x: 90, y: 160, t: "E05 · sobran 6", forma: caja, w: 160, h: 46, c: 1}
  - {id: e2, x: 470, y: 70, t: "E02 · faltan 6", forma: caja, w: 160, h: 46, c: 3}
  - {id: e4, x: 470, y: 160, t: "E04 · faltan 6", forma: caja, w: 160, h: 46, c: 3}
  - {id: m, x: 280, y: 250, t: "", forma: texto, w: 460, h: 20}
flechas:
  - {id: f1, de: e1, a: e2}
  - {id: f2, de: e1, a: e4}
  - {id: f3, de: e5, a: e4}
pasos:
  - texto: "Se calcula el **desequilibrio** de cada estación respecto a su objetivo (la mitad de la capacidad). Las que tienen bicis de más son **donantes**."
    mostrar: [e1, e5, m]
    cambiar: {m: "Donantes ordenadas: más exceso primero"}
  - texto: "Las que tienen bicis de menos son **receptoras**, ordenadas de mayor a menor falta."
    mostrar: [e2, e4]
    cambiar: {m: "Receptoras ordenadas: más falta primero"}
  - texto: "La donante con más exceso (E01) cubre por completo a la primera receptora: **6 bicis** de E01 a E02."
    mostrar: [f1]
    resaltar: [e1, e2]
    cambiar: {m: "E01 → E02: 6 bicis", e1: "E01 · sobran 2", e2: "E02 · equilibrada"}
  - texto: "A E01 le quedan 2 de sobra, que van a la siguiente receptora: **2 bicis** de E01 a E04."
    mostrar: [f2]
    resaltar: [e1, e4]
    cambiar: {m: "E01 → E04: 2 bicis", e1: "E01 · equilibrada", e4: "E04 · faltan 4"}
  - texto: "E05 completa E04 con **4 bicis**. Todas las receptoras quedan cubiertas: tres movimientos, decididos en un solo recorrido."
    mostrar: [f3]
    resaltar: [e5, e4]
    cambiar: {m: "E05 → E04: 4 bicis · plan terminado", e5: "E05 · sobran 2", e4: "E04 · equilibrada"}
{{< /animacion >}}

{{< practicas "1.5" >}}

## 6. Pseudocódigo

El **{{< g "pseudocodigo" "pseudocódigo" >}}** describe un **{{< g "algoritmo" "algoritmo" >}}** con palabras y estructuras de programación pero sin la sintaxis de un lenguaje. Sirve para pensar y para que lo revise alguien que no programa en Python. Unas convenciones sencillas:

- Palabras clave en mayúsculas: `SI … ENTONCES … SI NO … FIN SI`, `PARA CADA … HACER … FIN PARA`, `MIENTRAS … HACER … FIN MIENTRAS`, `DEVOLVER`.
- Sangría para los bloques y `←` para la asignación.
- Un paso por línea, sin detalles de bajo nivel (cómo se ordena una lista no hace falta escribirlo).

```text
ALGORITMO plan_voraz(bicis, capacidad, objetivo, carga_furgoneta)
    PARA CADA estación e HACER
        exceso[e] ← bicis[e] − redondear(capacidad[e] × objetivo)
    FIN PARA
    donantes ← estaciones con exceso > 0, de mayor a menor exceso
    receptoras ← estaciones con exceso < 0, de mayor a menor falta
    plan ← lista vacía
    PARA CADA d EN donantes HACER
        PARA CADA r EN receptoras HACER
            n ← mínimo(exceso[d], −exceso[r], carga_furgoneta)
            SI n > 0 ENTONCES
                añadir (d, r, n) a plan
                exceso[d] ← exceso[d] − n
                exceso[r] ← exceso[r] + n
            FIN SI
        FIN PARA
    FIN PARA
    DEVOLVER plan
FIN ALGORITMO
```

El paso a Python es casi directo, y precisamente por eso el pseudocódigo es útil: los errores de lógica se encuentran antes, cuando corregirlos es barato.

```python
def plan_voraz(bicis, capacidad, objetivo=0.5, carga_furgo=10):
    """Empareja estaciones con exceso y con falta, empezando por las más desequilibradas."""
    exceso = {e: b - round(capacidad[e] * objetivo) for e, b in bicis.items()}
    donantes = sorted((e for e in exceso if exceso[e] > 0), key=lambda e: -exceso[e])
    receptoras = sorted((e for e in exceso if exceso[e] < 0), key=lambda e: exceso[e])
    plan = []
    for d in donantes:
        for r in receptoras:
            n = min(exceso[d], -exceso[r], carga_furgo)
            if n > 0:
                plan.append((d, r, n))
                exceso[d] -= n
                exceso[r] += n
    return plan
```

{{< practicas "1.6" >}}

## 7. Diagramas de flujo

Un **diagrama de flujo** representa el algoritmo con símbolos normalizados (ISO 5807): óvalos para el inicio y el fin, rectángulos para los procesos, rombos para las decisiones, paralelogramos para la entrada y salida, y flechas para el orden. Es más visual que el pseudocódigo y se entiende bien en una reunión con quien no programa. Se puede dibujar a mano, con draw.io o escribirlo como texto con **Mermaid**, que GitHub y esta web dibujan directamente:

````text
```mermaid
flowchart TD
    I([Inicio]) --> L[/Leer estado de las estaciones/]
    ...
```
````

```mermaid
flowchart TD
    I([Inicio]) --> L[/Leer bicis y capacidad/]
    L --> C[Calcular el exceso de cada estación]
    C --> O[Ordenar donantes y receptoras]
    O --> D{¿Quedan donantes<br>con exceso?}
    D -- No --> S[/Devolver el plan/]
    D -- Sí --> R{¿Queda alguna<br>receptora con falta?}
    R -- No --> S
    R -- Sí --> M[n = mínimo de exceso, falta y carga]
    M --> A[Añadir el movimiento y actualizar excesos]
    A --> D
    S --> F([Fin])
```

| Herramienta | Cuándo usarla |
|---|---|
| **Pseudocódigo** | Algoritmos con mucha lógica o bucles anidados; para pasar luego a código. |
| **Diagrama de flujo** | Explicar el control (decisiones y bucles) a personas no técnicas. |
| **Diagrama de descomposición** | Mostrar los módulos y cómo se reparte el trabajo. |
| **Diagrama de clases** | El diseño orientado a objetos (lo verás en la UD02). |

Los diagramas en Mermaid tienen una ventaja importante: son **texto**, así que se guardan en Git junto al código, se revisan en las *pull requests* y se mantienen al día con el mismo esfuerzo que un comentario.

{{< practicas "1.7" >}}

## 8. Del diseño al documento

El resultado de esta fase es un **documento de diseño** que cualquier persona del equipo pueda usar para programar. Un esquema que funciona:

1. **Problema**: objetivo, entradas, salidas, restricciones y criterio de éxito (la tabla del apartado 1).
2. **Abstracciones** y supuestos, cada uno con su justificación.
3. **Descomposición** en módulos, con un diagrama y la responsabilidad de cada módulo.
4. **Modelización**: estructuras de datos elegidas y por qué.
5. **Algoritmos**: estrategia, pseudocódigo y diagrama de flujo de los principales.
6. **Casos de prueba** pensados de antemano: el caso normal, los límites (todo equilibrado, todo vacío) y los erróneos.
7. **Preguntas abiertas** para el autor del análisis.

{{< practicas "1.8" >}}

## Autoevaluación

{{< quiz >}}
- q: "En el análisis del reequilibrado, «una furgoneta de 10 plazas» es…"
  options: ["Una entrada", "Una salida", "Una restricción", "Un criterio de éxito"]
  answer: 2
  explain: "Limita las soluciones posibles: no se pueden mover más de 10 bicis a la vez."
- q: "Representar las calles de Valencia solo como minutos entre estaciones es un ejemplo de…"
  options: ["Abstracción", "Herencia", "Depuración", "Heurística"]
  answer: 0
  explain: "Se descartan los detalles que no influyen en la solución."
- q: "¿Qué caracteriza al diseño ascendente?"
  options: ["Empieza por el problema completo", "Programa y prueba primero las piezas pequeñas y luego las combina", "No usa funciones", "Solo sirve para interfaces gráficas"]
  answer: 1
  explain: "Bottom-up: de las piezas al todo."
- q: "¿Qué algoritmo de búsqueda encuentra el camino de menor coste en un grafo con pesos positivos?"
  options: ["Búsqueda en profundidad", "Búsqueda en anchura", "Dijkstra", "Ordenación por burbuja"]
  answer: 2
  explain: "La anchura minimiza el número de aristas, no su coste."
- q: "La heurística voraz del reequilibrado…"
  options: ["Siempre da el plan óptimo", "Da un plan bueno muy rápido, sin garantizar que sea el mejor", "Prueba todas las combinaciones", "Necesita aprendizaje automático"]
  answer: 1
  explain: "Elige en cada paso lo que parece mejor en ese momento."
- q: "En un diagrama de flujo, ¿qué símbolo representa una decisión?"
  options: ["Un óvalo", "Un rectángulo", "Un rombo", "Un paralelogramo"]
  answer: 2
  explain: "El rombo tiene una salida para cada respuesta posible."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud01-algoritmos/ud01-juego/): quiz, parejas y caza de errores.
