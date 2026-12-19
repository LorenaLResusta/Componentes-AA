---
title: "UD02 · Prácticas"
weight: 2
bookToc: true
---

# UD02 · Prácticas

{{< ra "RA2:a,b,c,d,e,f,g" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [2.1 Clases a partir de un diagrama](#práctica-21--clases-a-partir-de-un-diagrama) | Guiada | ●○○ | 2 | RA2: a, e |
| [2.2 Tipos, estructuras y control de flujo](#práctica-22--tipos-estructuras-y-control-de-flujo) | Guiada | ●○○ | 1,5 | RA2: b, c |
| [2.3 Herencia, composición e interfaces](#práctica-23--herencia-composición-e-interfaces) | Guiada | ●●○ | 2 | RA2: d |
| [2.4 Excepciones propias](#práctica-24--excepciones-propias) | Guiada | ●●○ | 1,5 | RA2: f |
| [2.5 Cazar errores con el depurador](#práctica-25--cazar-errores-con-el-depurador) | Guiada | ●●○ | 1,5 | RA2: g |
| [Tarea del proyecto · El dominio y el reequilibrado en clases](#tarea-del-proyecto--el-dominio-y-el-reequilibrado-en-clases) | Proyecto | ●●● | 2,5 | RA2: a, b, c, d, e, f, g |
| **Total** | | | **11 h** | |

---

## Práctica 2.1 · Clases a partir de un diagrama

{{< practica num="2.1" tipo="Guiada" duracion="2 h" nivel="1" ra="RA2: a, e" teo="2.1 2.2" entorno="Python 3.12 · uv · pytest" entrega="src/bicituria/dominio.py + tests/test_dominio.py" >}}

{{< teoria "2.1" >}}

#### Objetivo

Programar clases a partir de un diagrama de clases, con atributos, métodos y constructores que dejan los objetos en un estado válido.

#### Desarrollo

{{% steps %}}

1. **Proyecto.** Crea el proyecto con `uv init --package bicituria` (si no lo tienes ya) y el fichero `src/bicituria/dominio.py`.
2. **Estacion.** Programa la clase `Estacion` del diagrama de la teoría: constructor que valida capacidad y bicis, propiedades `bicis` y `libres`, métodos `anclar`, `sacar` y `exceso`, y `__repr__`. Por ahora, si algo falla lanza `ValueError`.
3. **Bici.** Añade una clase `Bici` con identificador, tipo (mecánica o eléctrica), kilómetros acumulados y un método `registrar_viaje(km)` que rechace kilómetros negativos.
4. **Constructor alternativo.** Añade `Estacion.desde_fila(fila: dict)` como `@classmethod`, que cree una estación a partir de una fila de `estaciones.csv` leída con `csv.DictReader`. Crea todas las estaciones del fichero.
5. **Pruebas.** Escribe en `tests/test_dominio.py` al menos cinco pruebas con `pytest`: creación correcta, capacidad no válida, anclar hasta llenar, sacar de una vacía y `exceso`. Usa `pytest.raises` para las de error.

{{% /steps %}}

#### Lista de comprobación

- [ ] `Estacion` y `Bici` como en el diagrama, con constructores que validan.
- [ ] Propiedades y `__repr__` útiles.
- [ ] Constructor alternativo que carga el fichero real.
- [ ] Cinco pruebas que pasan.

---

## Práctica 2.2 · Tipos, estructuras y control de flujo

{{< practica num="2.2" tipo="Guiada" duracion="1,5 h" nivel="1" ra="RA2: b, c" teo="2.3 2.4" entorno="Python 3.12 · mypy" entrega="src/bicituria/incidencias.py" >}}

{{< teoria "2.2" >}}

#### Objetivo

Usar los tipos y las estructuras de datos adecuados, anotarlos y combinarlos con las estructuras de control de Python.

#### Desarrollo

{{% steps %}}

1. **Enumeración y dataclass.** Define `TipoAveria` como `Enum` y la dataclass `Incidencia` de la teoría, añadiendo la fecha (`datetime`) y la estación.
2. **Lectura con generador.** Programa `leer_incidencias(ruta)` como **generador** que lea `incidencias.csv` y produzca objetos `Incidencia`, saltándose (y contando) las líneas con el texto vacío.
3. **Clasificar con match.** Programa `taller(incidencia)` con `match` según el tipo. Como los datos traen el texto libre, deduce el tipo buscando palabras clave (`"freno"`, `"rueda"`, `"pinchazo"`, `"cadena"`) en el texto en minúsculas.
4. **Comprensiones.** Con comprensiones, obtén: las incidencias de frenos, un diccionario con el número de incidencias por estación y el conjunto de bicis con más de una incidencia.
5. **Tipos.** Anota todas las funciones y pasa `uv run mypy src/`. Corrige los avisos.

{{% /steps %}}

#### Lista de comprobación

- [ ] `Enum` y dataclass con valores por defecto correctos.
- [ ] Generador que no carga todo el fichero en memoria.
- [ ] `match` y comprensiones usados donde tocan.
- [ ] mypy sin errores.

---

## Práctica 2.3 · Herencia, composición e interfaces

{{< practica num="2.3" tipo="Guiada" duracion="2 h" nivel="2" ra="RA2: d" teo="2.5 2.8" entorno="Python 3.12 · pytest" entrega="src/bicituria/dominio.py + src/bicituria/modelos/base.py" >}}

{{< teoria "2.3" >}}

#### Objetivo

Implementar herencia, composición y una interfaz común para los planificadores y los modelos de predicción.

#### Desarrollo

{{% steps %}}

1. **Herencia.** Programa `EstacionElectrica(Estacion)` con potencia y objetivo del 60 %, reutilizando el constructor del padre con `super()`. Comprueba con una prueba que `isinstance(e, Estacion)` es cierto.
2. **Composición.** Programa la clase `Red` con `añadir`, `__len__`, `__iter__`, `aplicar(movimiento)` y un método `desequilibradas(umbral)` que devuelva las estaciones con exceso o falta mayor que el umbral.
3. **Interfaz de planificadores.** Crea la clase abstracta `Planificador` y dos implementaciones: `PlanificadorVoraz` y `PlanificadorNulo` (que no mueve nada, útil como referencia). Comprueba que `Planificador()` da error.
4. **Interfaz de modelos.** En `modelos/base.py` define un `Protocol` `Predictor` con `fit` y `predict` y una función `evaluar(modelo: Predictor, X, y)` que devuelva el MAE. Pásale un `LinearRegression` de scikit-learn y una clase propia `MediaHistorica` que prediga la media del entrenamiento.
5. **Polimorfismo.** Escribe una función que reciba una lista de planificadores, los aplique a copias de la misma red y muestre cuántas estaciones quedan desequilibradas con cada uno.

{{% /steps %}}

#### Lista de comprobación

- [ ] Herencia con `super()` y método redefinido.
- [ ] `Red` compuesta de estaciones, iterable.
- [ ] Clase abstracta y protocolo, cada uno con dos implementaciones.
- [ ] Comparación polimórfica de planificadores.

---

## Práctica 2.4 · Excepciones propias

{{< practica num="2.4" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA2: f" teo="2.6" entorno="Python 3.12 · pytest · logging" entrega="src/bicituria/errores.py + cambios en dominio.py" >}}

{{< teoria "2.4" >}}

#### Objetivo

Implementar un control de errores con excepciones propias, capturando solo lo que se sabe tratar y registrando lo ocurrido.

#### Desarrollo

{{% steps %}}

1. **Jerarquía.** Crea en `errores.py` la clase base `BiciTuriaError` y al menos tres hijas: `EstacionLlenaError`, `EstacionVaciaError` y `DatosNoValidosError`. Sustituye los `ValueError` de la práctica 2.1 por las tuyas.
2. **Aplicar un plan robusto.** Programa `aplicar_plan(red, plan)` que intente cada movimiento; si una estación se llena, ancla las que quepan, registra un aviso con `logging` y sigue; si la estación no existe, relanza un `BiciTuriaError` encadenado con `from`.
3. **Lectura tolerante.** Haz que `Estacion.desde_fila` lance `DatosNoValidosError` con la fila problemática en el mensaje. Al cargar el fichero, captura ese error, guarda las filas rechazadas en una lista y sigue.
4. **Registro.** Configura `logging` para que los avisos vayan a `logs/bicituria.log` con fecha y nivel, y los mensajes de depuración solo aparezcan con una variable de entorno `BICITURIA_DEBUG=1`.
5. **Pruebas.** Añade pruebas de cada excepción con `pytest.raises(..., match="...")` que comprueben también el mensaje.

{{% /steps %}}

#### Lista de comprobación

- [ ] Jerarquía de excepciones con una base común.
- [ ] Ningún `except:` desnudo; cada captura sabe qué hacer.
- [ ] Registro en fichero con niveles.
- [ ] Pruebas de excepciones y mensajes.

---

## Práctica 2.5 · Cazar errores con el depurador

{{< practica num="2.5" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA2: g" teo="2.7" entorno="VS Code o PyCharm · pdb · ruff" entrega="docs/depuracion.md" >}}

{{< teoria "2.5" >}}

#### Objetivo

Usar el depurador y las herramientas de desarrollo para localizar y corregir errores.

#### Desarrollo

{{% steps %}}

1. **El código con errores.** Copia esta función, que debería devolver la estación más cercana con bicis, y que tiene **tres** errores:

   ```python
   def mas_cercana_con_bicis(red, lat, lon, minimo=1):
       mejor, mejor_dist = None, 0
       for e in red:
           d = ((e.lat - lat) ** 2 + (e.lon - lon) ** 2) ** 0.5
           if e.bicis > minimo and d < mejor_dist:
               mejor, mejor_dist = e, d
           return mejor
   ```

2. **Punto de ruptura.** Pon un punto de ruptura en el `if`, ejecuta paso a paso con una red de cuatro estaciones y vigila `d`, `mejor_dist` y `mejor`. Anota en `docs/depuracion.md` qué valor delata cada error.
3. **Condicional y pila.** Pon un punto de ruptura **condicional** que solo pare en la estación `E04` y mira la pila de llamadas desde una prueba de pytest con `pytest --pdb`.
4. **pdb.** Repite la depuración sin editor, con `breakpoint()` y las órdenes `n`, `s`, `p` y `c` de pdb.
5. **Herramientas.** Pasa `uv run ruff check` y `uv run mypy` al código corregido y anota qué detectan (y qué no) de los errores anteriores. Añade una prueba que habría detectado cada uno.

{{% /steps %}}

#### Lista de comprobación

- [ ] Los tres errores localizados con el depurador y explicados.
- [ ] Punto de ruptura condicional y pila de llamadas usados.
- [ ] Depuración con pdb en la terminal.
- [ ] Pruebas de regresión para cada error.

---

## Tarea del proyecto · El dominio y el reequilibrado en clases

{{< practica etiqueta="Proyecto" num="UD02" tipo="Proyecto" duracion="2,5 h" nivel="3" ra="RA2: a, b, c, d, e, f, g" teo="2.1 2.8" entorno="Python 3.12 · uv · pytest · ruff · mypy" entrega="src/bicituria/dominio.py, reequilibrado.py y tests/" >}}

{{< teoria "2.P" >}}

Programa el diseño de la UD01 con clases: `dominio.py` con `Estacion`, `EstacionElectrica`, `Bici`, `Movimiento` y `Red`, y `reequilibrado.py` con la interfaz `Planificador`, el `PlanificadorVoraz` y un `PlanificadorPorRuta` que, además de emparejar, ordene los movimientos con el camino más corto desde el almacén (reutiliza tu Dijkstra de la práctica 1.3). Añade la clase `Furgoneta` (capacidad, posición, carga actual) y comprueba que un plan nunca supera su carga. Actualiza el diagrama de clases de `docs/diseno-reequilibrado.md` con lo que hayas cambiado. Todo debe pasar `pytest`, `ruff check` y `mypy`, y una prueba debe reproducir el plan que calculaste a mano en la tarea de la UD01.

- [ ] Clases del dominio con constructores válidos, propiedades y excepciones propias.
- [ ] Interfaz de planificadores con dos implementaciones intercambiables.
- [ ] Diagrama de clases actualizado.
- [ ] Pruebas, ruff y mypy en verde.
