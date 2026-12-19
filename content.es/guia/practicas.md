---
title: "Prácticas y evaluación"
weight: 7
bookToc: true
---

# Cómo son las prácticas y la evaluación

## Tipos de práctica

| Tipo | Cómo es | Qué se valora |
|---|---|---|
| **Guiada** | pasos detallados; aprendes la técnica | que funcione y que entiendas lo que has hecho |
| **Autónoma** | un enunciado y unos requisitos; decides tú cómo | diseño, código limpio y conclusiones |
| **Reto** | un problema abierto, a veces con trampas escondidas en los datos | razonamiento y explicación de la solución |
| **Proyecto** | la tarea de BiciTuria de cada unidad | integración con lo anterior y documentación |

Cada práctica tiene una ficha con su duración, dificultad (●○○ a ●●●), los criterios de evaluación que trabaja y qué se entrega. Al principio de cada práctica tienes los apartados de teoría que necesitas, y al final de cada apartado de teoría, las prácticas donde se aplica.

## Qué debe tener una entrega

- El código en el paquete `src/bicituria/` del repositorio, con **nombres autoexplicativos**, comentarios donde haga falta y *docstrings* en clases y funciones.
- **Pruebas** en `tests/` que pasan con `uv run pytest`, y el código revisado con `uv run ruff check`.
- Un cuaderno Jupyter (`cuadernos/...ipynb`) cuando la práctica es de análisis, que se ejecuta de principio a fin sin errores.
- Un *commit* por paso significativo, con mensajes claros, y el `README.md` al día con cómo se instala y se usa lo nuevo.

> [!CAUTION]
> Nunca subas a un repositorio datos personales reales, claves de API ni contraseñas. Los datos de BiciTuria son sintéticos precisamente para que puedas compartirlos sin riesgo. Las credenciales van en un fichero `.env` que está en `.gitignore`.

## Evaluación

La nota de cada RA sale de las prácticas, de la tarea del proyecto y de una prueba práctica. El peso de cada RA es proporcional a las horas en que se trabaja:

| RA | Peso |
|---|--:|
| RA1 · Modelizar algoritmos | 11 % |
| RA2 · Programar con objetos | 36 % |
| RA3 · Redes neuronales | 22 % |
| RA4 · Análisis de datos y patrones | 20 % |
| RA5 · Documentación | 11 % |

Dentro de cada RA: **prácticas 40 %**, **tarea del proyecto 20 %** y **prueba práctica 40 %**. Para superar el módulo hay que tener aprobados todos los RA.

> [!NOTE]
> El uso de asistentes de IA (que, al fin y al cabo, son el objeto de estudio de este curso) está permitido si se declara en el `README.md` qué se les pidió y se sabe explicar cada línea en la revisión. Un cuaderno que funciona pero que no sabes defender no se da por bueno.
