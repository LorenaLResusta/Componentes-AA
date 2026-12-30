---
title: "UD03 · Teoría"
weight: 1
bookToc: true
---

# UD03 · Bibliotecas, datos, pruebas y paquetes

## Resumen del tema

Un componente de IA útil no se escribe desde cero: se apoya en **bibliotecas de terceros**, lee datos de fuera, está **probado** y se puede **instalar** en otros proyectos. En esta unidad aprendes a elegir e integrar bibliotecas con criterio, a programar el acceso a datos estructurados y no estructurados, a diseñar y ejecutar un plan de pruebas con pytest, a medir la cobertura y a empaquetar `bicituria` como una biblioteca con versión, lista para publicar.

{{< ra "RA2:h,i,j,k" >}}

> [!TIP]
> **Desde cero.** Usar una biblioteca es como contratar a un proveedor: ahorra mucho trabajo, pero hay que elegirlo bien (¿es fiable?, ¿seguirá existiendo?), firmar qué se le pide (la versión) y comprobar que cumple (las pruebas). Y si tú eres el proveedor, tu paquete tiene que ser fácil de instalar y no cambiar sin avisar.

### Objetivos de aprendizaje

- Elegir bibliotecas de terceros con criterios de calidad, licencia y seguridad, e integrarlas en el proyecto.
- Programar el acceso a fuentes de datos estructuradas y no estructuradas.
- Diseñar un plan de pruebas y ejecutarlo con pytest, con dobles de prueba, cobertura y pruebas de regresión.
- Empaquetar un componente, versionarlo con Git y publicarlo.

---

## 1. Elegir bibliotecas de terceros

El ecosistema de Python tiene más de medio millón de paquetes en PyPI. Antes de añadir una **{{< g "dependencia" "dependencia" >}}** conviene hacerse unas preguntas:

| Criterio | Qué mirar |
|---|---|
| **¿La necesito?** | Si son diez líneas o la biblioteca estándar ya lo hace, quizá no. |
| **Mantenimiento** | Fecha de la última versión, actividad del repositorio, número de personas que mantienen. |
| **Adopción** | Si la usan proyectos conocidos, sus errores se encuentran y se corrigen antes. |
| **Documentación** | Guía de inicio, referencia de la API, ejemplos. |
| **Licencia** | Compatible con el uso que se le va a dar (MIT, BSD y Apache 2.0 son permisivas; GPL obliga a compartir el código derivado). |
| **Dependencias propias** | Cada una arrastra otras: más superficie de ataque y más conflictos de versiones. |
| **Seguridad** | Avisos de vulnerabilidades conocidas (`pip-audit`), firma de las publicaciones. |

En los componentes de IA de este módulo la pila es conocida y muy usada: **NumPy** (cálculo con arrays), **pandas** (tablas), **matplotlib** y **seaborn** (gráficos), **scikit-learn** (aprendizaje automático clásico), **PyTorch** (redes neuronales), **NetworkX** (grafos) y **MiniSom** (mapas autoorganizados). Para integrar una biblioteca nueva, lo práctico es leer su guía de inicio, probarla en un cuaderno con un ejemplo pequeño y **envolverla** en una función o clase propia: si mañana se cambia por otra, solo hay que tocar ese envoltorio.

{{< practicas "3.1" >}}

## 2. Gestionar dependencias con uv

**uv** gestiona el entorno virtual, las dependencias y el empaquetado con un solo programa. Las dependencias se declaran en `pyproject.toml` y las versiones exactas instaladas quedan en `uv.lock`, que se sube a Git para que todo el equipo tenga **exactamente** el mismo entorno:

```bash
uv add pandas "scikit-learn>=1.6"     # dependencia del paquete
uv add --dev pytest pytest-cov ruff   # solo para desarrollar
uv lock --upgrade-package pandas      # actualizar una dependencia de forma controlada
uv sync                               # dejar el entorno igual que uv.lock
uv tree                               # ver el árbol de dependencias
```

Las restricciones de versión en `pyproject.toml` deben ser **amplias** en una biblioteca (`pandas>=2.2`) para no chocar con otros paquetes del proyecto que la use, y el fichero de bloqueo, **exacto**, para reproducir el entorno de desarrollo.

{{< practicas "3.2" >}}

## 3. Acceso a datos estructurados

Los datos **estructurados** tienen un esquema fijo: filas y columnas con tipo. Cada formato tiene su lector, y un componente bien diseñado ofrece una **interfaz común** para todos ellos:

```python
from pathlib import Path
import json
import sqlite3

import pandas as pd


def leer_tabla(origen: str | Path, **opciones) -> pd.DataFrame:
    """Lee una tabla de CSV, Parquet, JSON o una base de datos SQLite."""
    origen = str(origen)
    if origen.endswith(".csv"):
        return pd.read_csv(origen, **opciones)
    if origen.endswith(".parquet"):
        return pd.read_parquet(origen, **opciones)
    if origen.endswith(".json"):
        with open(origen, encoding="utf-8") as f:
            return pd.json_normalize(json.load(f))
    if origen.endswith((".db", ".sqlite")):
        consulta = opciones.pop("consulta")
        with sqlite3.connect(origen) as con:
            return pd.read_sql(consulta, con, **opciones)
    raise ValueError(f"formato no reconocido: {origen}")
```

Para APIs web se usa `httpx` o `requests`, siempre con un tiempo máximo de espera y comprobando el código de respuesta (`r.raise_for_status()`). Las credenciales, si las hay, se leen de variables de entorno o de un fichero `.env` que **nunca** se sube al repositorio.

{{< practicas "3.3" >}}

## 4. Acceso a datos no estructurados

Los datos **no estructurados** no tienen un esquema de filas y columnas: textos libres, imágenes, audio. El componente debe convertirlos en algo que un modelo pueda usar:

- **Texto**: leer con la codificación correcta, normalizar (minúsculas, quitar tildes si conviene, espacios), dividir en palabras o frases y convertir en números (bolsa de palabras, {{< g "tfidf" "TF-IDF" >}}, *embeddings*). Las incidencias de BiciTuria son texto libre.
- **Imágenes**: leer con Pillow, redimensionar a un tamaño fijo, convertir a array de NumPy (alto × ancho × canales) y escalar a [0, 1].
- **Documentos** (PDF, HTML): extraer el texto con bibliotecas como `pypdf` o `beautifulsoup4` y tratarlo como texto.

```python
import unicodedata
from collections.abc import Iterator


def normalizar(texto: str) -> str:
    """Minúsculas, sin tildes y sin espacios repetidos."""
    texto = unicodedata.normalize("NFKD", texto.lower())
    texto = "".join(c for c in texto if not unicodedata.combining(c))
    return " ".join(texto.split())


def leer_textos(carpeta: Path) -> Iterator[tuple[str, str]]:
    """Recorre los .txt de una carpeta y produce (nombre, texto normalizado)."""
    for ruta in sorted(carpeta.glob("*.txt")):
        yield ruta.stem, normalizar(ruta.read_text(encoding="utf-8", errors="replace"))
```

{{< practicas "3.4" >}}

## 5. El plan de pruebas

Un **plan de pruebas** dice qué se va a probar, cómo y con qué criterio se da por bueno. No se improvisa al final: se piensa a la vez que el diseño (ya escribiste casos de prueba en la UD01). Niveles:

| Nivel | Qué comprueba | Ejemplo en BiciTuria |
|---|---|---|
| **{{< g "prueba_unitaria" "Unitarias" >}}** | Una función o método, aislado | `Estacion.anclar` lanza error si está llena. |
| **De integración** | Varios componentes juntos | Leer el CSV, crear la red y planificar. |
| **De sistema** | El programa completo | La orden `bicituria planificar datos/` genera el plan. |
| **{{< g "regresion_pruebas" "De regresión" >}}** | Que lo que funcionaba sigue funcionando | El planificador da el mismo plan que la versión 0.1.0 con los mismos datos. |

Para cada función se buscan los casos **normales**, los **límites** (0, 1, el máximo, una lista vacía) y los **erróneos** (tipos equivocados, valores imposibles). Un plan sencillo se escribe como tabla: identificador, componente, caso, entrada, resultado esperado y nivel.

> [!TIP]
> **Tres pruebas por función:** un caso normal, un caso límite y uno que deba fallar. Con eso encuentras la mayoría de los errores.

{{< practicas "3.5" >}}

## 6. pytest

**pytest** encuentra las funciones que empiezan por `test_` en los ficheros `tests/test_*.py` y las ejecuta. Sus herramientas principales:

```python
import pytest

from bicituria.dominio import Estacion, Red
from bicituria.errores import EstacionLlenaError
from bicituria.reequilibrado import PlanificadorVoraz


@pytest.fixture
def red_pequeña() -> Red:
    """Red de ejemplo que se crea de nuevo para cada prueba que la pida."""
    red = Red()
    for id_, cap, bicis in [("E01", 20, 18), ("E02", 16, 2), ("E04", 12, 0), ("E05", 18, 15)]:
        red.añadir(Estacion(id_, cap, bicis))
    return red


def test_anclar_en_estacion_llena_lanza_error():
    e = Estacion("E09", capacidad=2, bicis=2)
    with pytest.raises(EstacionLlenaError, match="E09"):
        e.anclar()


@pytest.mark.parametrize("bicis, esperado", [(0, -10), (10, 0), (20, 10)])
def test_exceso(bicis, esperado):
    assert Estacion("E01", 20, bicis).exceso() == esperado


def test_plan_no_supera_la_carga(red_pequeña):
    plan = PlanificadorVoraz(carga_furgo=5).planificar(red_pequeña)
    assert all(m.bicis <= 5 for m in plan)


def test_plan_deja_la_red_equilibrada(red_pequeña):
    for m in PlanificadorVoraz().planificar(red_pequeña):
        red_pequeña.aplicar(m)
    assert all(abs(e.exceso()) <= 2 for e in red_pequeña)
```

- Las **fixtures** preparan datos o recursos y se inyectan por nombre; `tmp_path` da una carpeta temporal y `monkeypatch` cambia variables de entorno o funciones durante una prueba.
- **`parametrize`** repite la misma prueba con varios casos.
- Los **dobles de prueba** (*mocks*, *stubs*) sustituyen lo que es lento o externo, como una API o un modelo grande, por algo controlado. `unittest.mock` o `monkeypatch` lo permiten: una prueba unitaria no debería depender de internet.
- Con modelos de aprendizaje automático, se prueba lo **determinista**: formas de los arrays, que no haya valores nulos, que con una semilla fija se obtenga lo mismo, que el modelo mejore a una referencia trivial.

{{< animacion titulo="Ciclo de una prueba de regresión" alto="260" >}}
nodos:
  - {id: v1, x: 90, y: 90, t: "Versión 0.1.0", sub: "plan correcto", forma: caja, w: 150, h: 56, c: 2}
  - {id: ref, x: 290, y: 90, t: "Referencia", sub: "plan_referencia.json", forma: caja, w: 170, h: 56, c: 3}
  - {id: v2, x: 490, y: 90, t: "Versión 0.2.0", sub: "código cambiado", forma: caja, w: 150, h: 56, c: 1}
  - {id: cmp, x: 490, y: 190, t: "¿Igual?", forma: circulo, r: 38, c: 1}
  - {id: m, x: 230, y: 210, t: "", forma: texto, w: 380, h: 20}
flechas:
  - {id: f1, de: v1, a: ref}
  - {id: f2, de: ref, a: v2}
  - {id: f3, de: v2, a: cmp}
pasos:
  - texto: "Con una versión que se sabe correcta, se ejecuta el planificador con unos datos fijos."
    mostrar: [v1, m]
    cambiar: {m: "Partimos de algo que funciona"}
  - texto: "Su salida se guarda como **referencia** en el repositorio, junto a las pruebas."
    mostrar: [ref, f1]
    cambiar: {m: "Se guarda el resultado esperado"}
  - texto: "Tras cualquier cambio (optimizar, actualizar una biblioteca), la prueba vuelve a ejecutar el planificador con los mismos datos."
    mostrar: [v2, f2]
    cambiar: {m: "Se repite con el código nuevo"}
  - texto: "Si el resultado coincide, la prueba pasa. Si no, o hay una **regresión** o el cambio era intencionado y hay que actualizar la referencia de forma consciente."
    mostrar: [cmp, f3]
    resaltar: [cmp]
    cambiar: {m: "Diferencia = regresión o cambio deliberado"}
{{< /animacion >}}

{{< practicas "3.6" >}}

## 7. Cobertura y regresión

La **{{< g "cobertura" "cobertura" >}}** dice qué líneas (y ramas de los `if`) se ejecutan al pasar las pruebas:

```bash
uv run pytest --cov=bicituria --cov-report=term-missing --cov-branch
```

La columna `Missing` indica las líneas que ninguna prueba ejecuta. Una cobertura alta no garantiza que las pruebas sean buenas (se puede ejecutar una línea sin comprobar su resultado), pero una baja sí garantiza que hay código **sin probar**. Un objetivo razonable para una biblioteca es superar el 80 % y que lo no cubierto sea intencionado.

Las pruebas de **regresión** de los componentes de IA guardan una **referencia**: el plan de reequilibrado o las predicciones de un modelo con unos datos y una semilla fijos. Si un cambio altera el resultado, la prueba falla y obliga a decidir si es un error o una mejora. Con números decimales se compara con tolerancia: `numpy.testing.assert_allclose(pred, referencia, rtol=1e-6)`. Toda la batería se ejecuta en cada *push* con integración continua (GitHub Actions), de modo que nadie fusiona código que rompe lo que funcionaba.

{{< practicas "3.7" >}}

## 8. Empaquetar y versionar

Un **{{< g "paquete" "paquete" >}}** de Python se describe en `pyproject.toml`:

```toml
[project]
name = "bicituria"
version = "0.1.0"
description = "Componentes de aprendizaje automático para la bicicleta compartida BiciTuria"
readme = "README.md"
requires-python = ">=3.12"
license = "MIT"
dependencies = ["numpy>=2.0", "pandas>=2.2", "scikit-learn>=1.6"]

[project.optional-dependencies]
neuronal = ["torch>=2.5", "minisom>=2.3"]      # pip install bicituria[neuronal]

[project.scripts]
bicituria = "bicituria.cli:main"                # orden de terminal

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
```

La versión sigue el **{{< g "semver" "versionado semántico" >}}** (`MAYOR.MENOR.PARCHE`): un cambio que rompe la compatibilidad sube el mayor, una funcionalidad nueva el menor y una corrección el parche. Mientras el mayor es 0, la API aún puede cambiar. El ciclo de publicación:

```bash
uv version --bump minor                 # 0.1.0 → 0.2.0 en pyproject.toml
uv run pytest && uv run ruff check      # todo en verde antes de publicar
git commit -am "Versión 0.2.0" && git tag v0.2.0 && git push --tags
uv build                                # crea dist/*.whl y dist/*.tar.gz
uv publish --publish-url https://test.pypi.org/legacy/   # primero en TestPyPI
```

El fichero **wheel** (`.whl`) es el que se instala; también se puede adjuntar a una *release* de GitHub o instalar desde el repositorio con `uv add git+https://…@v0.2.0`. Un **CHANGELOG.md** resume qué cambia en cada versión, y la etiqueta de Git deja marcado exactamente qué código corresponde a cada número.

{{< ilustra id="ud08-semver" alt="La versión 2.4.1 por partes. 2 es la mayor: sube si algo deja de ser compatible. 4 es la menor: sube si se añade algo. 1 es el parche: sube si solo se arreglan fallos." pie="Qué número sube según el cambio." >}}

{{< practicas "3.8" >}}

## Autoevaluación

{{< quiz >}}
- q: "¿Qué fichero se sube a Git para que todo el equipo instale exactamente las mismas versiones?"
  options: ["requirements.txt vacío", "uv.lock", ".env", "dist/"]
  answer: 1
  explain: "pyproject.toml declara rangos; uv.lock fija las versiones exactas."
- q: "Un texto libre de una incidencia es un dato…"
  options: ["Estructurado", "No estructurado", "Binario", "Inexistente"]
  answer: 1
  explain: "No tiene un esquema de filas y columnas: hay que transformarlo."
- q: "¿Qué hace @pytest.mark.parametrize?"
  options: ["Ejecuta la misma prueba con varios casos", "Mide la cobertura", "Publica el paquete", "Crea una fixture"]
  answer: 0
  explain: "Cada tupla de parámetros es un caso distinto."
- q: "Una cobertura del 100 % significa…"
  options: ["Que el código no tiene errores", "Que todas las líneas se ejecutan en alguna prueba", "Que las pruebas son buenas", "Que el paquete está publicado"]
  answer: 1
  explain: "Ejecutar no es comprobar: la cobertura mide lo que se ejecuta, no si se verifica."
- q: "El paquete pasa de 1.4.2 a una versión que elimina una función pública. ¿Qué versión toca?"
  options: ["1.4.3", "1.5.0", "2.0.0", "1.4.2b"]
  answer: 2
  explain: "Romper la compatibilidad sube el número mayor."
- q: "¿Para qué sirve un doble de prueba (mock)?"
  options: ["Para duplicar el número de pruebas", "Para sustituir algo lento o externo, como una API, por algo controlado", "Para publicar en PyPI", "Para formatear el código"]
  answer: 1
  explain: "Las pruebas unitarias deben ser rápidas y no depender de internet."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud03-bibliotecas-y-paquetes/ud03-juego/): quiz, parejas y caza de errores.
