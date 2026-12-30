---
title: "UD06 · Teoría"
weight: 1
bookToc: true
---

# UD06 · Documentar componentes de IA

## Resumen del tema

Un componente sin documentación es un componente que nadie más podrá usar ni mantener, y en un año eso incluye a quien lo escribió. En esta última unidad aprendes a escribir la documentación de un sistema de IA pensando en quién la va a leer, a documentar cada componente según un modelo común, a escribir código que se explica solo con buenos nombres y comentarios útiles, a generar la documentación técnica automáticamente desde las *docstrings* y a documentar las pruebas unitarias y de regresión y sus resultados.

{{< ra "RA5:a,b,c,d,e" >}}

> [!TIP]
> **Desde cero.** Piensa en las instrucciones de un mueble de montaje: quien lo compra necesita dibujos claros de los pasos; quien lo fabrica, los planos con medidas exactas; y quien lo repara, una lista de piezas. Es el mismo mueble y tres documentos distintos. Con el software pasa igual.

### Objetivos de aprendizaje

- Elaborar la documentación de un sistema de IA según los destinatarios.
- Documentar cada componente según un modelo común, incluida la ficha de los modelos.
- Escribir código autoexplicativo con nombres mnemónicos y comentarios útiles.
- Escribir *docstrings* y generar la documentación técnica de forma automática.
- Documentar las pruebas unitarias y de regresión y sus resultados.

---

## 1. Documentación según los destinatarios

Antes de escribir hay que preguntarse **quién va a leer** y **qué necesita hacer** con lo que lee. En un sistema como BiciTuria hay al menos cuatro públicos:

| Destinatario | Qué necesita | Documento |
|---|---|---|
| **Personas usuarias** (personal de logística, taller) | Usar el sistema sin saber cómo funciona por dentro | Manual de uso: tareas paso a paso, capturas, preguntas frecuentes. |
| **Desarrolladoras** que usan el paquete | Integrarlo en su código | README, guía de inicio, referencia de la API, ejemplos. |
| **Mantenedoras** del paquete | Cambiarlo sin romperlo | Arquitectura, decisiones de diseño, guía de contribución, cómo ejecutar las pruebas. |
| **Operación y dirección** | Desplegarlo, vigilarlo, decidir | Guía de instalación y despliegue, fichas de los modelos con sus límites, informe de pruebas. |

Un marco útil para ordenar la documentación técnica es **Diátaxis**, que distingue cuatro tipos según la necesidad: **tutoriales** (aprender haciendo), **guías prácticas** (resolver una tarea concreta), **referencia** (consultar datos exactos) y **explicación** (entender el porqué). Mezclarlos en un mismo texto es lo que hace que muchas documentaciones sean difíciles de usar.

{{< practicas "6.1" >}}

## 2. Documentar cada componente

Todos los componentes de un paquete se documentan con el **mismo modelo**, de modo que quien conoce uno sabe dónde buscar en los demás. Una plantilla para cada subpaquete de `bicituria`:

```markdown
# Componente: bicituria.analisis.incidencias

{{< practicas "6.2" >}}

## Propósito
Clasifica el texto de una incidencia en una categoría de avería.

## Interfaz
- `ClasificadorIncidencias.fit(textos, categorias)` → self
- `ClasificadorIncidencias.predict(textos)` → array de categorías
- `guardar(ruta)` / `cargar(ruta)`

## Entradas y salidas
Textos en castellano (str); categorías: anclaje, cadena, frenos, luces, rueda, sillín.

## Dependencias
scikit-learn ≥ 1.6, joblib.

## Errores
`DatosNoValidosError` si un texto no es una cadena.

## Ejemplo
(código de cinco líneas que funciona copiado tal cual)

## Pruebas
tests/analisis/test_incidencias.py: 6 pruebas unitarias y 1 de regresión.

## Limitaciones conocidas
Entrenado con textos sintéticos; con textos reales la precisión será menor.
```

Los componentes que contienen un **modelo** de aprendizaje automático llevan además su **{{< g "ficha_modelo" "ficha del modelo" >}}** (*model card*, propuesta por Mitchell y otros en 2019): uso previsto y usos no previstos, datos de entrenamiento, métricas en validación y test (también por grupos si afecta a personas), limitaciones y riesgos, y cómo reproducir el entrenamiento. Es la documentación que permite decidir si un modelo sirve para un uso concreto, y el [Reglamento europeo de IA](https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX:32024R1689) exige documentación técnica parecida para los sistemas de alto riesgo.

## 3. Código autoexplicativo

La mejor documentación del código es el **propio código**: nombres que dicen qué es cada cosa y funciones cortas que hacen una sola cosa. Compara:

```python
# Antes
def calc(d, c, o=0.5):
    r = []
    for k in d:
        x = d[k] - round(c[k] * o)
        if x > 0:
            r.append(k)
    return r

# Después
def estaciones_con_exceso(bicis_por_estacion: dict[str, int],
                          capacidad_por_estacion: dict[str, int],
                          objetivo: float = 0.5) -> list[str]:
    return [estacion for estacion, bicis in bicis_por_estacion.items()
            if bicis > round(capacidad_por_estacion[estacion] * objetivo)]
```

Reglas para los **nombres mnemónicos**: sustantivos para datos (`viajes_por_hora`), verbos para funciones (`calcular_exceso`), preguntas para booleanos (`esta_llena`), unidades en el nombre cuando no son obvias (`distancia_km`, `tiempo_s`), constantes en mayúsculas (`CARGA_MAXIMA_FURGONETA = 10`) y nada de abreviaturas que solo entiende quien las inventó. La guía de estilo **PEP 8** fija las convenciones de Python (`minusculas_con_guiones` para funciones y variables, `CamelCase` para clases), y **ruff** avisa cuando no se cumplen.

Los **comentarios** explican el **porqué**, no el qué, que ya lo dice el código:

```python
# Mal: repite el código
i += 1  # suma uno a i

# Bien: explica una decisión que el código no puede contar
# Las eléctricas se quieren al 60 % porque se cargan en la estación
# y el taller pidió tener siempre alguna disponible (reunión del 3 de marzo).
OBJETIVO_ELECTRICAS = 0.6
```

Otros comentarios útiles: advertencias (`# No cambiar el orden: la referencia de regresión depende de él`), referencias (un enlace al artículo del algoritmo) y `# TODO:` con lo pendiente, mejor si enlaza a una incidencia del repositorio.

{{< practicas "6.3" >}}

## 4. Docstrings

Una **{{< g "docstring" "docstring" >}}** es la cadena que va justo debajo de la definición de un módulo, una clase o una función. La leen `help()`, el editor al pasar el ratón y las herramientas de documentación automática. Se escriben con un formato común; el de **Google** es muy legible:

```python
def exceso(bicis: int, capacidad: int, objetivo: float = 0.5) -> int:
    """Calcula cuántas bicis sobran o faltan en una estación.

    Args:
        bicis: Bicis ancladas ahora.
        capacidad: Número total de anclajes.
        objetivo: Fracción de ocupación deseada, entre 0 y 1.

    Returns:
        Positivo si sobran bicis, negativo si faltan.

    Raises:
        ValueError: Si el objetivo no está entre 0 y 1.

    Examples:
        >>> exceso(18, 20)
        8
    """
```

- La **primera línea** es un resumen en una frase, en imperativo o en tercera persona, que termina en punto.
- Con anotaciones de tipo, no hace falta repetir los tipos en `Args`.
- Los **ejemplos** con `>>>` son también pruebas: `pytest --doctest-modules` los ejecuta y comprueba que el resultado coincide, así que la documentación no se queda desfasada sin que nadie lo note.
- Se documenta lo **público**; lo interno (`_auxiliar`) basta con un comentario si no es evidente.

{{< ilustra id="ud06-docstring" alt="Una función con su docstring. Dice qué hace en una línea, qué recibe cada parámetro y qué devuelve. Con eso se generan la ayuda y la web de documentación." pie="Qué hace, qué recibe y qué devuelve." >}}

{{< practicas "6.4" >}}

## 5. Generación automática

Con las docstrings escritas, una herramienta genera la **referencia de la API** en HTML: cada módulo, clase y función con su firma, sus tipos y su documentación, enlazados entre sí y con buscador.

| Herramienta | Características |
|---|---|
| **pdoc** | Sin configuración: `pdoc src/bicituria -o docs/api -d google`. Ideal para paquetes pequeños. |
| **MkDocs + mkdocstrings** | Web de documentación en Markdown (manuales, guías) con la referencia de la API integrada. |
| **Sphinx** | El estándar histórico (documentación de Python, NumPy, scikit-learn); muy potente, más complejo. |

```bash
uv add --dev pdoc
uv run pdoc src/bicituria -o docs/api -d google     # genera docs/api/index.html
uv run pdoc src/bicituria -d google                 # servidor local con recarga automática
```

La documentación generada se publica con cada versión, por ejemplo con GitHub Pages desde un flujo de GitHub Actions, para que siempre corresponda al código publicado. Este modo de trabajar se llama **documentación como código** (*docs as code*): la documentación vive en el repositorio, en texto plano, se revisa en las *pull requests* y se construye automáticamente.

{{< animacion titulo="Documentación como código" alto="250" >}}
nodos:
  - {id: c, x: 90, y: 100, t: "Código", sub: "docstrings", forma: caja, w: 140, h: 56, c: 1}
  - {id: t, x: 260, y: 50, t: "pytest", sub: "--doctest-modules", forma: caja, w: 150, h: 50, c: 3}
  - {id: g, x: 260, y: 150, t: "pdoc", sub: "genera HTML", forma: caja, w: 150, h: 50, c: 3}
  - {id: w, x: 470, y: 150, t: "Web de la API", sub: "en cada versión", forma: caja, w: 160, h: 56, c: 2}
  - {id: ok, x: 470, y: 50, t: "Ejemplos verificados", forma: caja, w: 180, h: 46, c: 2}
  - {id: m, x: 280, y: 225, t: "", forma: texto, w: 460, h: 20}
flechas:
  - {id: f1, de: c, a: t}
  - {id: f2, de: t, a: ok}
  - {id: f3, de: c, a: g}
  - {id: f4, de: g, a: w}
pasos:
  - texto: "La documentación técnica nace **en el código**: cada función pública tiene su docstring con argumentos, resultado y un ejemplo."
    mostrar: [c, m]
    cambiar: {m: "Se escribe junto al código"}
  - texto: "En cada *push*, pytest ejecuta los ejemplos de las docstrings: si el código cambia y el ejemplo ya no es cierto, la integración continua falla."
    mostrar: [t, f1, ok, f2]
    resaltar: [t]
    cambiar: {m: "Los ejemplos se prueban"}
  - texto: "Al publicar una versión, pdoc lee las docstrings y las anotaciones de tipo y genera la referencia en HTML."
    mostrar: [g, f3]
    resaltar: [g]
    cambiar: {m: "Se genera sin copiar nada a mano"}
  - texto: "La web se publica con la versión: la documentación **siempre** corresponde al código que se instala."
    mostrar: [w, f4]
    resaltar: [w]
    cambiar: {m: "Documentación y código, siempre a la par"}
{{< /animacion >}}

{{< practicas "6.5" >}}

## 6. Documentar las pruebas

Las pruebas también se documentan, para que cualquiera sepa **qué se prueba, cómo se ejecuta y qué resultado dio**:

- **Cada prueba se explica sola**: nombre que describe el comportamiento (`test_anclar_en_estacion_llena_lanza_error`) y, si no basta, una docstring con el caso del plan de pruebas que cubre (`"""Caso P-07: …"""`).
- **El plan de pruebas** (UD03) enlaza cada caso con la prueba que lo implementa.
- **Cómo ejecutarlas**: en el `README.md` o en `CONTRIBUTING.md`, las órdenes exactas (`uv run pytest`, cómo pasar solo las rápidas, cómo regenerar una referencia de regresión).
- **Resultados**: pytest genera informes que se guardan con cada versión: `--junitxml=informes/pruebas.xml` (lo leen GitHub Actions y otras herramientas) y `--cov-report=html:informes/cobertura` (página navegable con las líneas cubiertas).
- **Pruebas de regresión**: qué referencia usan, con qué datos y semilla se generó, cuándo y por qué se actualizó por última vez. Un cambio de referencia sin explicación es una señal de alarma en una revisión.

Un **informe de pruebas** de una versión resume: número de pruebas por tipo, resultado, cobertura, fallos conocidos y su motivo, y diferencias con la versión anterior.

{{< practicas "6.6" >}}

## 7. Mantener la documentación viva

La documentación desfasada es peor que no tener documentación, porque engaña. Prácticas que ayudan a mantenerla:

- **Revisarla en cada *pull request***: si el cambio afecta a la interfaz, la plantilla de la PR pregunta «¿has actualizado la documentación?».
- **CHANGELOG** con lo nuevo, lo cambiado y lo eliminado en cada versión.
- **Ejemplos ejecutables** (doctests, cuadernos que se ejecutan en la integración continua).
- **Registro de decisiones** (ADR, *Architecture Decision Records*): una nota corta por cada decisión importante, con el contexto, las alternativas y el porqué. Responde a la pregunta «¿por qué está hecho así?» años después.
- **Comprobaciones automáticas**: ruff puede exigir docstrings en lo público (reglas `D`), y enlaces rotos y ortografía también se pueden revisar en la integración continua.

{{< practicas "6.7" >}}

## Autoevaluación

{{< quiz >}}
- q: "El personal de logística necesita saber cómo pedir el plan de reequilibrado. ¿Qué documento le sirve?"
  options: ["La referencia de la API", "El manual de uso con las tareas paso a paso", "El registro de decisiones", "El informe de cobertura"]
  answer: 1
  explain: "Cada destinatario necesita un documento distinto."
- q: "¿Qué debe recoger la ficha de un modelo?"
  options: ["Solo el código", "Uso previsto, datos, métricas, limitaciones y cómo reproducirlo", "La lista de autores", "Las capturas de pantalla"]
  answer: 1
  explain: "Es lo que permite decidir si un modelo sirve para un uso."
- q: "¿Cuál es un buen comentario?"
  options: ["# suma uno a i", "# Las eléctricas se quieren al 60 % porque se cargan en la estación", "# variable x", "# función"]
  answer: 1
  explain: "Los comentarios explican el porqué, no el qué."
- q: "¿Qué hace pytest --doctest-modules?"
  options: ["Genera HTML", "Ejecuta los ejemplos >>> de las docstrings y comprueba sus resultados", "Formatea el código", "Publica el paquete"]
  answer: 1
  explain: "Así los ejemplos de la documentación no se quedan desfasados."
- q: "¿Qué herramienta genera la referencia de la API sin configuración a partir de las docstrings?"
  options: ["ruff", "pdoc", "uv build", "pytest-cov"]
  answer: 1
  explain: "MkDocs y Sphinx también lo hacen, con más configuración."
- q: "Una prueba de regresión cambió su referencia sin explicación en una pull request. ¿Qué indica?"
  options: ["Nada importante", "Una señal de alarma: puede ocultar un cambio de comportamiento no deseado", "Que la cobertura ha subido", "Que la documentación está al día"]
  answer: 1
  explain: "Cada cambio de referencia debe documentarse con su motivo."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud06-documentacion/ud06-juego/): quiz, parejas y caza de errores.
