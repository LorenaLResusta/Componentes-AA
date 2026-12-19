---
title: "UD03 · Prácticas"
weight: 2
bookToc: true
---

# UD03 · Prácticas

{{< ra "RA2:h,i,j,k" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [3.1 Elegir e integrar una biblioteca](#práctica-31--elegir-e-integrar-una-biblioteca) | Guiada | ●○○ | 1 | RA2: h |
| [3.2 Lectores de datos estructurados y no estructurados](#práctica-32--lectores-de-datos-estructurados-y-no-estructurados) | Guiada | ●●○ | 1,5 | RA2: i |
| [3.3 Plan de pruebas con pytest](#práctica-33--plan-de-pruebas-con-pytest) | Guiada | ●●○ | 1,5 | RA2: j |
| [3.4 Cobertura y pruebas de regresión](#práctica-34--cobertura-y-pruebas-de-regresión) | Guiada | ●●○ | 1 | RA2: j |
| [3.5 Empaquetar y publicar](#práctica-35--empaquetar-y-publicar) | Guiada | ●●○ | 1,5 | RA2: k |
| [Tarea del proyecto · La versión 0.1.0](#tarea-del-proyecto--la-versión-010) | Proyecto | ●●● | 1,5 | RA2: h, i, j, k |
| **Total** | | | **8 h** | |

---

## Práctica 3.1 · Elegir e integrar una biblioteca

{{< practica num="3.1" tipo="Guiada" duracion="1 h" nivel="1" ra="RA2: h" teo="3.1 3.2" entorno="Python 3.12 · uv" entrega="docs/eleccion-grafos.md + src/bicituria/grafo.py" >}}

{{< teoria "3.1" >}}

#### Objetivo

Elegir una biblioteca de terceros con criterios explícitos e integrarla en el proyecto a través de un envoltorio propio.

#### Desarrollo

{{% steps %}}

1. **Candidatas.** Para trabajar con el grafo de estaciones, compara **NetworkX**, **igraph** y tu implementación propia de la UD01 con la tabla de criterios de la teoría (mantenimiento, adopción, documentación, licencia, dependencias, seguridad). Busca los datos en PyPI y en la documentación oficial de cada una.
2. **Decisión.** Elige una y justifícala en `docs/eleccion-grafos.md`.
3. **Integración.** Añádela con `uv add` y escribe en `grafo.py` un envoltorio `GrafoEstaciones` con dos métodos: `desde_red(red, vecinos=4)` y `camino_mas_corto(origen, destino)`. El resto del paquete solo debe usar este envoltorio.
4. **Comprobación.** Verifica que el camino coincide con tu Dijkstra de la práctica 1.3 en tres pares de estaciones.
5. **Auditoría.** Ejecuta `uvx pip-audit` sobre el entorno y anota el resultado, y mira con `uv tree` cuántas dependencias nuevas ha traído.

{{% /steps %}}

#### Lista de comprobación

- [ ] Tabla comparativa con datos reales.
- [ ] Decisión justificada.
- [ ] Envoltorio propio que aísla la biblioteca.
- [ ] Resultados coincidentes y auditoría hecha.

---

## Práctica 3.2 · Lectores de datos estructurados y no estructurados

{{< practica num="3.2" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA2: i" teo="3.3 3.4" entorno="Python 3.12 · pandas · pyarrow" entrega="src/bicituria/datos/" >}}

{{< teoria "3.2" >}}

#### Objetivo

Programar el acceso a fuentes de datos externas, tanto estructuradas como no estructuradas, con una interfaz común.

#### Desarrollo

{{% steps %}}

1. **Tablas.** Programa `leer_tabla` de la teoría en `datos/tablas.py` y pruébala con `viajes.csv`, una copia en Parquet que generes tú y una base SQLite con la tabla de estaciones (créala con `DataFrame.to_sql`).
2. **API.** Añade `leer_api(url, parametros)` con `httpx`, tiempo de espera de 10 s y control de errores, y pruébala contra un servidor local: `uv run python -m http.server` sirviendo un fichero JSON.
3. **Textos.** Programa en `datos/textos.py` `normalizar` y un generador que recorra las incidencias de `incidencias.csv` y devuelva textos normalizados. Comprueba qué pasa con las líneas con caracteres mal codificados.
4. **Imágenes.** Programa `leer_imagen(ruta, tamaño=(64, 64))` con Pillow que devuelva un array de NumPy en [0, 1]. Pruébala con cualquier imagen PNG propia.
5. **Errores.** Haz que todos los lectores lancen `DatosNoValidosError` con un mensaje claro si el fichero no existe o el formato no se reconoce.

{{% /steps %}}

#### Lista de comprobación

- [ ] Lector de tablas para CSV, Parquet, JSON y SQLite.
- [ ] Acceso a una API con tiempo de espera y control de errores.
- [ ] Lectores de textos e imágenes.
- [ ] Errores propios en todos los lectores.

---

## Práctica 3.3 · Plan de pruebas con pytest

{{< practica num="3.3" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA2: j" teo="3.5 3.6" entorno="Python 3.12 · pytest" entrega="docs/plan-pruebas.md + tests/" >}}

{{< teoria "3.3" >}}

#### Objetivo

Diseñar un plan de pruebas y ejecutarlo con pytest usando fixtures, parametrización y dobles de prueba.

#### Desarrollo

{{% steps %}}

1. **Plan.** Escribe en `docs/plan-pruebas.md` una tabla con al menos **15 casos** (identificador, componente, caso, entrada, resultado esperado, nivel) para el dominio, el reequilibrado y los lectores de datos. Incluye casos normales, límite y erróneos.
2. **Fixtures.** Crea en `tests/conftest.py` las fixtures `red_pequeña` y `csv_viajes` (este último escribe un CSV pequeño en `tmp_path`).
3. **Parametrizar.** Convierte en una sola prueba parametrizada los casos de `exceso` y los de `normalizar`.
4. **Doble de prueba.** Prueba `leer_api` sin red: con `monkeypatch`, sustituye `httpx.get` por una función que devuelva una respuesta preparada, y otra que lance un error de tiempo de espera.
5. **Ejecución.** Ejecuta todo con `uv run pytest -v` y añade al plan una columna con el resultado de cada caso.

{{% /steps %}}

#### Lista de comprobación

- [ ] Plan de 15 casos de varios niveles.
- [ ] Fixtures reutilizadas en varias pruebas.
- [ ] Pruebas parametrizadas.
- [ ] La API probada sin conexión con un doble.

---

## Práctica 3.4 · Cobertura y pruebas de regresión

{{< practica num="3.4" tipo="Guiada" duracion="1 h" nivel="2" ra="RA2: j" teo="3.7" entorno="Python 3.12 · pytest-cov · GitHub Actions" entrega="tests/test_regresion.py + .github/workflows/pruebas.yml" >}}

{{< teoria "3.4" >}}

#### Objetivo

Medir la cobertura de las pruebas, añadir pruebas de regresión y ejecutarlas automáticamente en cada cambio.

#### Desarrollo

{{% steps %}}

1. **Cobertura.** Ejecuta `uv run pytest --cov=bicituria --cov-branch --cov-report=term-missing`. Anota el porcentaje y añade pruebas hasta superar el 80 %, empezando por las ramas de error que no se ejecutan.
2. **Referencia.** Guarda en `tests/referencias/plan_1_enero.json` el plan del `PlanificadorVoraz` con los datos del 1 de enero a las 5:00.
3. **Regresión.** Escribe una prueba que recalcule el plan y lo compare con la referencia. Cambia a propósito el orden de las receptoras en el planificador y comprueba que la prueba falla. Deshaz el cambio.
4. **Tolerancia.** Añade otra prueba de regresión para las predicciones de `MediaHistorica` con `numpy.testing.assert_allclose`.
5. **Integración continua.** Crea un flujo de GitHub Actions que, en cada *push*, instale uv, ejecute `uv sync`, `ruff check` y `pytest --cov` y falle si la cobertura baja del 80 % (`--cov-fail-under=80`).

{{% /steps %}}

#### Lista de comprobación

- [ ] Cobertura por encima del 80 %.
- [ ] Prueba de regresión que detecta un cambio de comportamiento.
- [ ] Comparación con tolerancia para números decimales.
- [ ] Flujo de integración continua en verde.

---

## Práctica 3.5 · Empaquetar y publicar

{{< practica num="3.5" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA2: k" teo="3.8" entorno="uv · Git · TestPyPI" entrega="pyproject.toml, CHANGELOG.md y dist/" >}}

{{< teoria "3.5" >}}

#### Objetivo

Empaquetar el componente con control de versiones y publicarlo para que otro proyecto lo pueda instalar.

#### Desarrollo

{{% steps %}}

1. **Metadatos.** Completa `pyproject.toml` como en la teoría: descripción, licencia, versión de Python, dependencias con rangos amplios, extra `neuronal` y una orden `bicituria` que imprima la versión.
2. **Construir.** Ejecuta `uv build` y abre el `.whl` (es un zip) para comprobar que solo lleva el código del paquete, sin pruebas ni datos.
3. **Instalar en otro proyecto.** Crea una carpeta nueva con `uv init`, instala el wheel con `uv add ../bicituria/dist/bicituria-0.1.0-py3-none-any.whl` y usa `Estacion` y `PlanificadorVoraz` desde allí.
4. **Versionar.** Escribe `CHANGELOG.md`, crea la etiqueta `v0.1.0` y súbela. Instala ahora el paquete desde Git con `uv add git+https://…@v0.1.0`.
5. **Publicar (opcional).** Crea una cuenta en TestPyPI, genera un *token* (guárdalo en una variable de entorno, nunca en el repositorio) y publica con `uv publish`. Si no se publica, adjunta el wheel a una *release* de GitHub.

{{% /steps %}}

#### Lista de comprobación

- [ ] `pyproject.toml` completo.
- [ ] Wheel construido y revisado.
- [ ] Paquete instalado y usado desde otro proyecto.
- [ ] Etiqueta de versión y CHANGELOG.

---

## Tarea del proyecto · La versión 0.1.0

{{< practica etiqueta="Proyecto" num="UD03" tipo="Proyecto" duracion="1,5 h" nivel="3" ra="RA2: h, i, j, k" teo="3.5 3.8" entorno="uv · pytest · Git · GitHub Actions" entrega="el paquete construido, probado y etiquetado" >}}

{{< teoria "3.P" >}}

Publica la **versión 0.1.0** de `bicituria` con todo lo hecho hasta ahora: dominio, reequilibrado, envoltorio de grafos y lectores de datos. El plan de pruebas de `docs/plan-pruebas.md` debe estar ejecutado y al día, la cobertura por encima del 80 %, las pruebas de regresión del planificador en verde y la integración continua pasando. El `README.md` explica cómo instalar el paquete (desde el wheel o desde Git con la etiqueta) y trae un ejemplo de uso de diez líneas que funciona copiado tal cual. Etiqueta `v0.1.0` y adjunta el wheel a una *release* de GitHub con el contenido del CHANGELOG.

- [ ] Plan de pruebas ejecutado y cobertura superior al 80 %.
- [ ] Integración continua en verde.
- [ ] README con instalación y ejemplo que funciona.
- [ ] Etiqueta `v0.1.0` y *release* con el wheel.
