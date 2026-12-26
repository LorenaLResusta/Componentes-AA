---
title: "Desarrollo de componentes software para aprendizaje automático"
weight: 1
bookToc: true
---

# Desarrollo de componentes software para aprendizaje automático

> [!NOTE]
> **Este módulo pertenece al curso de especialización** **Aprendizaje automático: gestión de datos y entrenamiento** ([RD 183/2026](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-5869)). No confundir con los otros dos cursos de IA: los tienes [más abajo](#los-cursos-de-especialización).

Apuntes y prácticas del módulo **5149 · Desarrollo de componentes software para sistemas de aprendizaje automático**, del curso de especialización de grado superior **Aprendizaje automático: gestión de datos y entrenamiento** (familia profesional Inteligencia Artificial y Data), establecido por el [Real Decreto 183/2026](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-5869). 90 horas, 11 ECTS. Curso **2026/27**.

Un modelo en un cuaderno de Jupyter no es todavía un sistema de inteligencia artificial. Para que otras personas lo usen, lo mantengan y lo mejoren, hay que convertirlo en **componentes software**: código bien diseñado, organizado en clases, apoyado en bibliotecas fiables, probado, empaquetado y documentado. En este módulo aprendes a modelizar algoritmos, a programar con objetos en Python, a analizar datos con NumPy y pandas, a programar redes neuronales (desde el perceptrón hasta los mapas de Kohonen y las redes de Hopfield) y a documentarlo todo para que dure.

| Característica | Valor |
|---|---|
| **Duración** | **90 horas** · 36 h de teoría y 54 h de prácticas |
| **Resultados de aprendizaje** | 5 (RA1 a RA5). Consulta la [guía](/guia/ra-ce/) |
| **Acceso al curso** | Técnico Superior en ASIR, DAM o DAW |
| **Profesorado** | Informática |
| **Lenguajes y herramientas** | Python 3.12 · uv · Git · pytest · ruff · NumPy · pandas · scikit-learn · PyTorch (CPU) · MiniSom |
| **Proyecto común** | [BiciTuria](/guia/proyecto/): el paquete de Python `bicituria`, con sus componentes probados y documentados |

> [!NOTE]
> Si vienes de DAM o DAW ya sabes programar con objetos en otro lenguaje: la UD02 te servirá para pasarlo a Python. Si vienes de ASIR, tómate con calma la UD02 y apóyate en los apuntes de [Programación](https://lorenalresusta.github.io/Programacion/).

## El hilo del módulo

```mermaid
flowchart LR
    A[Modelizar<br/>algoritmos · UD01] --> B[Programar<br/>con objetos · UD02]
    B --> C[Bibliotecas,<br/>pruebas y<br/>paquetes · UD03]
    C --> D[NumPy, pandas<br/>y patrones · UD04]
    D --> E[Redes<br/>neuronales · UD05]
    C --> F[Documentar · UD06]
    E --> F
```

## Unidades didácticas

<div class="sad-cards">
  <div class="sad-card"><span class="sad-card-ra">RA1 · 10 h</span><h3>UD01 · Del problema al algoritmo</h3><p>Interpretar un problema de IA, abstraer, descomponer de arriba abajo y de abajo arriba, modelizar con estructuras y estrategias de búsqueda, y representar con pseudocódigo y diagramas de flujo.</p><div class="sad-card-links"><a href="ud01-algoritmos/ud01-teoria/">Teoría</a> · <a href="ud01-algoritmos/ud01-practicas/">Prácticas</a> · <a href="ud01-algoritmos/ud01-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA2 · 18 h</span><h3>UD02 · Programación orientada a objetos en Python</h3><p>Clases, atributos, métodos y constructores, tipos y estructuras de datos, control de flujo, herencia, composición, interfaces con clases abstractas y protocolos, excepciones y depuración.</p><div class="sad-card-links"><a href="ud02-objetos/ud02-teoria/">Teoría</a> · <a href="ud02-objetos/ud02-practicas/">Prácticas</a> · <a href="ud02-objetos/ud02-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA2 · 14 h</span><h3>UD03 · Bibliotecas, datos, pruebas y paquetes</h3><p>Elegir bibliotecas de terceros, acceder a datos estructurados y no estructurados, plan de pruebas con pytest, cobertura, pruebas de regresión, y empaquetar y versionar con uv y Git.</p><div class="sad-card-links"><a href="ud03-bibliotecas-y-paquetes/ud03-teoria/">Teoría</a> · <a href="ud03-bibliotecas-y-paquetes/ud03-practicas/">Prácticas</a> · <a href="ud03-bibliotecas-y-paquetes/ud03-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA4 · 18 h</span><h3>UD04 · NumPy, pandas y extracción de patrones</h3><p>Arrays multidimensionales con NumPy en Jupyter, Series y DataFrames con pandas, gráficos y rectas de regresión, integración de fuentes, proceso KDD y algoritmos de clasificación, regresión, árboles, texto y redes.</p><div class="sad-card-links"><a href="ud04-analisis-datos/ud04-teoria/">Teoría</a> · <a href="ud04-analisis-datos/ud04-practicas/">Prácticas</a> · <a href="ud04-analisis-datos/ud04-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA3 · 20 h</span><h3>UD05 · Programar redes neuronales</h3><p>Perceptrón y problemas no separables, perceptrón multicapa con PyTorch, redes supervisadas, autocodificadores, cuantización vectorial con k-medias, mapas autoorganizados de Kohonen y redes de Hopfield.</p><div class="sad-card-links"><a href="ud05-redes-neuronales/ud05-teoria/">Teoría</a> · <a href="ud05-redes-neuronales/ud05-practicas/">Prácticas</a> · <a href="ud05-redes-neuronales/ud05-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA5 · 10 h</span><h3>UD06 · Documentar componentes de IA</h3><p>Documentación según destinatarios, documentación de cada componente, código autoexplicativo, docstrings y generación automática de documentación, y documentación de pruebas unitarias y de regresión.</p><div class="sad-card-links"><a href="ud06-documentacion/ud06-teoria/">Teoría</a> · <a href="ud06-documentacion/ud06-practicas/">Prácticas</a> · <a href="ud06-documentacion/ud06-juego/">Juego</a></div></div>
</div>

## Tu progreso

Cada unidad tiene un **juego** con tres retos: quiz, parejas y caza de errores. Complétalos para ganar su medalla y subir de nivel. Las marcas se guardan solo en este navegador.

{{< progreso >}}

## Relación entre unidades y resultados de aprendizaje

| Unidad | RA1 | RA2 | RA3 | RA4 | RA5 | Horas |
|---|:-:|:-:|:-:|:-:|:-:|--:|
| UD01 · Del problema al algoritmo | ● |  |  |  |  | 10 |
| UD02 · Programación orientada a objetos en Python |  | ● |  |  |  | 18 |
| UD03 · Bibliotecas, datos, pruebas y paquetes |  | ● |  |  |  | 14 |
| UD04 · NumPy, pandas y extracción de patrones |  |  |  | ● |  | 18 |
| UD05 · Programar redes neuronales |  |  | ● |  |  | 20 |
| UD06 · Documentar componentes de IA |  |  |  |  | ● | 10 |

## Los cursos de especialización

Este módulo cierra el curso de **gestión de datos y entrenamiento**: los datos que reuniste en [Extracción, transformación y carga](https://lorenalresusta.github.io/ETL-Datos/), limpiaste en [Depuración](https://lorenalresusta.github.io/Depuracion-Datos/) y modelaste en [Diseño y evaluación de modelos](https://lorenalresusta.github.io/Modelos-AA/) se convierten aquí en componentes software reutilizables, probados y documentados.

Hay **tres cursos de especialización** relacionados con la inteligencia artificial. Son títulos distintos, cada uno con su real decreto, y se pueden cursar por separado. Este sitio forma parte de una serie de apuntes que cubre **solo los módulos que imparte el profesorado de Informática**.

| Curso de especialización | Real decreto | Familia profesional | Horas | ¿Incluye este módulo? |
|---|---|---|--:|:-:|
| Aprendizaje automático: gestión de datos y entrenamiento | [RD 183/2026](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-5869) | Inteligencia Artificial y Data | 800 | **Sí** |
| Aprendizaje automático: instalación, despliegue y explotación de sistemas | [RD 184/2026](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-5870) | Inteligencia Artificial y Data | 540 | No |
| Inteligencia artificial y big data | [RD 279/2021](https://www.boe.es/buscar/act.php?id=BOE-A-2021-7686) | Informática y Comunicaciones | 600 | No |

Las horas son las del real decreto, con la formación en empresa incluida.

### Aprendizaje automático: gestión de datos y entrenamiento

[RD 183/2026](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-5869), 800 h en total.

| Código | Módulo | Horas | Apuntes |
|---|---|--:|---|
| 5144 | Inteligencia artificial y aprendizaje automático | 45 | [abrir](https://lorenalresusta.github.io/IA-Aprendizaje-Automatico/) |
| 5104 | Extracción, transformación y carga de datos desde fuentes múltiples | 115 | [abrir](https://lorenalresusta.github.io/ETL-Datos/) |
| 5109 | Depuración, limpieza y clasificación de datos | 75 | [abrir](https://lorenalresusta.github.io/Depuracion-Datos/) |
| 5134 | Diseño y evaluación de modelos basados en aprendizaje automático | 75 | [abrir](https://lorenalresusta.github.io/Modelos-AA/) |
| 5149 | Desarrollo de componentes software para sistemas de aprendizaje automático | 90 | **estás aquí** |

### Aprendizaje automático: instalación, despliegue y explotación de sistemas

[RD 184/2026](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-5870), 540 h en total.

| Código | Módulo | Horas | Apuntes |
|---|---|--:|---|
| 5144 | Inteligencia artificial y aprendizaje automático | 45 | [abrir](https://lorenalresusta.github.io/IA-Aprendizaje-Automatico/) |
| 5170 | Instalación y mantenimiento de sistemas de aprendizaje automático | 65 | sin apuntes (Sistemas y Aplicaciones Informáticas) |
| 5171 | Despliegue de sistemas de aprendizaje automático | 70 | sin apuntes (Sistemas y Aplicaciones Informáticas) |
| 5172 | Explotación de servicios de procesamiento y analítica de datos | 90 | [abrir](https://lorenalresusta.github.io/Analitica-Datos/) |

### Inteligencia artificial y big data

[RD 279/2021](https://www.boe.es/buscar/act.php?id=BOE-A-2021-7686), 600 h en total (en la Comunitat Valenciana, el Decreto 95/2026 amplía los módulos a 90, 90, 210, 90 y 120 horas).

| Código | Módulo | Horas | Apuntes |
|---|---|--:|---|
| 5071 | Modelos de inteligencia artificial | 40 | [abrir](https://lorenalresusta.github.io/Modelos-IA/) |
| 5072 | Sistemas de aprendizaje automático | 50 | [abrir](https://lorenalresusta.github.io/Sistemas-AA/) |
| 5073 | Programación de inteligencia artificial | 110 | [abrir](https://lorenalresusta.github.io/Programacion-IA/) |
| 5074 | Sistemas de big data | 55 | sin apuntes (Sistemas y Aplicaciones Informáticas) |
| 5075 | Big data aplicado | 75 | sin apuntes (Sistemas y Aplicaciones Informáticas) |

