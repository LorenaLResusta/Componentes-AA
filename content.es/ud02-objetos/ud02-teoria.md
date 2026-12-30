---
title: "UD02 · Teoría"
weight: 1
bookToc: true
---

# UD02 · Programación orientada a objetos en Python

## Resumen del tema

Los componentes de un sistema de IA no son un único guion de cien líneas: son **objetos** que colaboran, como estaciones, bicis, planificadores y modelos. En esta unidad programas en Python las clases de BiciTuria a partir del diseño de la UD01: con sus atributos, métodos y constructores, los tipos y estructuras de datos adecuados, el control de flujo, relaciones de herencia y composición, interfaces comunes, control de errores con excepciones y el depurador como herramienta diaria.

{{< ra "RA2:a,b,c,d,e,f,g" >}}

> [!TIP]
> **Desde cero.** Una **clase** es como el plano de una estación: dice que toda estación tiene un identificador, unos anclajes y unas bicis, y que se pueden anclar y sacar bicis. Cada estación real de la calle es un **objeto** construido con ese plano, con sus propios valores.

### Objetivos de aprendizaje

- Programar clases a partir de un diseño, con atributos, métodos y constructores.
- Elegir los tipos y estructuras de datos adecuados y anotarlos.
- Usar las estructuras de control de flujo de Python, incluidas comprensiones y generadores.
- Implementar herencia, composición e interfaces con clases abstractas y protocolos.
- Controlar los errores con excepciones propias.
- Usar el depurador, el intérprete interactivo y las herramientas de calidad para encontrar errores.

---

## 1. Del diseño a las clases

El documento de diseño de la UD01 habla de estaciones, movimientos, una red y un planificador. En orientación a objetos cada **sustantivo** importante suele convertirse en una **{{< g "clase" "clase" >}}** y cada **verbo**, en un método. El diseño se dibuja con un **diagrama de clases** (UML), que en Mermaid se escribe así:

```mermaid
classDiagram
    class Estacion {
        +str id
        +int capacidad
        -int _bicis
        +anclar(n)
        +sacar(n)
        +exceso(objetivo) int
    }
    class EstacionElectrica {
        +float potencia_kw
        +exceso(objetivo) int
    }
    class Red {
        +dict estaciones
        +añadir(e)
        +aplicar(m)
    }
    class Movimiento {
        +str origen
        +str destino
        +int bicis
    }
    class Planificador {
        <<abstract>>
        +planificar(red) list
    }
    class PlanificadorVoraz {
        +int carga_furgo
        +planificar(red) list
    }
    Estacion <|-- EstacionElectrica : herencia
    Red *-- Estacion : composición
    Planificador <|-- PlanificadorVoraz
    PlanificadorVoraz ..> Red : usa
    PlanificadorVoraz ..> Movimiento : crea
```

Los símbolos: `+` público, `-` privado; la flecha con triángulo es **herencia**; el rombo relleno es **composición** (la red contiene sus estaciones); la línea discontinua es **dependencia** (usa o crea).

{{< ilustra id="ud02-clase-objeto" alt="La clase Estación es el molde: dice que tendrá nombre y bicis y que sabe prestar. Los objetos son estaciones concretas: Puerto con 12 bicis y Norte con 7." pie="La clase es el molde; cada objeto tiene sus propios datos." >}}

{{< practicas "2.1" >}}

## 2. Atributos, métodos y constructores

Una clase define su estado (**atributos**) y su comportamiento (**métodos**). El **{{< g "constructor" "constructor" >}}** `__init__` recibe los valores iniciales, los **valida** y los guarda en `self`, que es el propio objeto:

```python
class Estacion:
    """Una estación de BiciTuria con un número fijo de anclajes."""

    def __init__(self, id: str, capacidad: int, bicis: int = 0) -> None:
        if capacidad <= 0:
            raise ValueError(f"capacidad debe ser positiva: {capacidad}")
        if not 0 <= bicis <= capacidad:
            raise ValueError(f"bicis fuera de rango: {bicis} de {capacidad}")
        self.id = id
        self.capacidad = capacidad
        self._bicis = bicis            # «privado» por convención

    @property
    def bicis(self) -> int:            # se lee como atributo, no se puede asignar
        return self._bicis

    @property
    def libres(self) -> int:           # atributo calculado
        return self.capacidad - self._bicis

    def exceso(self, objetivo: float = 0.5) -> int:
        return self._bicis - round(self.capacidad * objetivo)

    def __repr__(self) -> str:         # cómo se muestra al depurar
        return f"Estacion({self.id!r}, capacidad={self.capacidad}, bicis={self._bicis})"


e01 = Estacion("E01", capacidad=20, bicis=18)   # se crea un objeto (una instancia)
e01.exceso()                                    # 8
```

Algunas reglas que conviene interiorizar:

- **El constructor deja el objeto en un estado válido**. Si los datos no lo permiten, lanza una excepción: es mejor fallar al crear que tener una estación con −3 bicis circulando por el programa.
- Python no tiene atributos privados de verdad: un guion bajo (`_bicis`) indica «no lo toques desde fuera». Las **propiedades** (`@property`) permiten leer un atributo controlando cómo se modifica.
- Los métodos especiales (`__repr__`, `__len__`, `__iter__`, `__eq__`…) hacen que tus objetos se comporten como los tipos de Python: `len(red)`, `for e in red`, `print(e)`.
- Los **métodos de clase** (`@classmethod`) sirven de constructores alternativos, como `Estacion.desde_fila(fila_csv)`; los **estáticos** (`@staticmethod`), para funciones auxiliares que no necesitan el objeto.

{{< practicas "2.2" >}}

## 3. Tipos y estructuras de datos

Python es de tipado dinámico, pero las **anotaciones de tipo** (`capacidad: int`, `-> list[Movimiento]`) documentan el código, permiten que el editor autocomplete y que **mypy** encuentre errores antes de ejecutar. Los tipos básicos y las estructuras de la UD01 se combinan:

| Tipo | Uso típico en los componentes |
|---|---|
| `int`, `float`, `bool`, `str` | Valores sueltos: bicis, potencia, nombres. |
| `list[T]` | Secuencias que cambian: el plan de movimientos. |
| `tuple[T, ...]` | Registros fijos o claves compuestas: `(estación, hora)`. |
| `dict[K, V]` | Acceso por clave: estaciones por identificador. |
| `set[T]` | Pertenencia rápida y sin duplicados. |
| `T \| None` | Valores opcionales (antes `Optional[T]`). |
| `enum.Enum` | Conjuntos cerrados de valores: tipos de avería. |

Para clases que son sobre todo **datos**, la biblioteca estándar ofrece las **{{< g "dataclass" "dataclasses" >}}**, que generan el constructor, `__repr__` y `__eq__` a partir de los atributos declarados:

```python
from dataclasses import dataclass, field
from enum import Enum


class TipoAveria(Enum):
    FRENO = "freno"
    RUEDA = "rueda"
    CADENA = "cadena"
    OTRA = "otra"


@dataclass(frozen=True)           # inmutable: no se puede modificar tras crearlo
class Movimiento:
    origen: str
    destino: str
    bicis: int


@dataclass
class Incidencia:
    bici: str
    tipo: TipoAveria
    texto: str = ""
    etiquetas: list[str] = field(default_factory=list)   # nunca una lista como valor por defecto


Movimiento("E01", "E02", 6) == Movimiento("E01", "E02", 6)   # True
```

> [!WARNING]
> Un valor por defecto mutable (`etiquetas: list = []`) se comparte entre **todos** los objetos: si uno añade una etiqueta, aparece en todos. En las dataclasses se usa `field(default_factory=list)`; en un `__init__` normal, `None` y crear la lista dentro.

{{< practicas "2.3" >}}

## 4. Control de flujo

Las estructuras de control son las mismas que en el pseudocódigo, con algunas formas propias de Python que hacen el código más claro:

```python
# Condicional y bucles
for e in red:
    if e.libres == 0:
        print(f"{e.id} llena")
    elif e.bicis == 0:
        print(f"{e.id} vacía")

# Comprensiones: construir colecciones en una línea
vacias = [e.id for e in red if e.bicis == 0]
exceso = {e.id: e.exceso() for e in red}

# match: elegir según la forma o el valor de un dato (Python 3.10+)
def taller(incidencia: Incidencia) -> str:
    match incidencia.tipo:
        case TipoAveria.FRENO:
            return "urgente"
        case TipoAveria.RUEDA | TipoAveria.CADENA:
            return "mecanica"
        case _:
            return "revision"

# Generadores: producen valores de uno en uno, sin guardar toda la lista
def leer_lotes(ruta, tamaño=1000):
    lote = []
    with open(ruta, encoding="utf-8") as f:
        for linea in f:
            lote.append(linea.rstrip("\n"))
            if len(lote) == tamaño:
                yield lote
                lote = []
    if lote:
        yield lote
```

Los **generadores** son clave en IA: permiten procesar ficheros de millones de líneas o lotes de entrenamiento sin cargarlo todo en memoria. `break` sale del bucle, `continue` salta a la siguiente vuelta y la cláusula `else` de un `for` se ejecuta si el bucle termina sin `break` (útil en búsquedas).

{{< practicas "2.4" >}}

## 5. Herencia, composición e interfaces

La **{{< g "herencia" "herencia" >}}** expresa una relación «**es un**»: una estación eléctrica es una estación con algo más. La clase hija hereda todo y puede **ampliar** (nuevos atributos) o **redefinir** métodos. `super()` llama al método de la clase padre:

```python
class EstacionElectrica(Estacion):
    """Estación con cargadores: además de anclar, carga las baterías."""

    def __init__(self, id: str, capacidad: int, bicis: int = 0, potencia_kw: float = 3.7) -> None:
        super().__init__(id, capacidad, bicis)       # reutiliza la validación
        self.potencia_kw = potencia_kw

    def exceso(self, objetivo: float = 0.6) -> int:  # las eléctricas se quieren más llenas
        return super().exceso(objetivo)
```

La **{{< g "composicion" "composición" >}}** expresa «**tiene un**»: una red tiene estaciones. Es más flexible que la herencia y, ante la duda, es preferible: «favorece la composición sobre la herencia».

```python
@dataclass
class Red:
    estaciones: dict[str, Estacion] = field(default_factory=dict)

    def añadir(self, e: Estacion) -> None:
        self.estaciones[e.id] = e

    def __len__(self) -> int:
        return len(self.estaciones)

    def __iter__(self):
        return iter(self.estaciones.values())

    def aplicar(self, m: Movimiento) -> None:
        self.estaciones[m.origen].sacar(m.bicis)
        self.estaciones[m.destino].anclar(m.bicis)
```

Una **{{< g "interfaz" "interfaz" >}}** fija qué métodos debe ofrecer una familia de clases, sin decir cómo. Así el resto del programa trabaja con «cualquier planificador» o «cualquier modelo» y se pueden intercambiar. En Python hay dos formas:

```python
from abc import ABC, abstractmethod
from typing import Protocol


class Planificador(ABC):                 # clase abstracta: no se puede instanciar
    @abstractmethod
    def planificar(self, red: Red) -> list[Movimiento]: ...


class PlanificadorVoraz(Planificador):   # debe implementar planificar o dará error al crearlo
    def __init__(self, carga_furgo: int = 10) -> None:
        self.carga_furgo = carga_furgo

    def planificar(self, red: Red) -> list[Movimiento]:
        ...                              # el algoritmo de la UD01


class Predictor(Protocol):               # protocolo: basta con tener los métodos
    def fit(self, X, y) -> "Predictor": ...
    def predict(self, X): ...
```

La clase abstracta obliga a heredar explícitamente; el **protocolo** funciona por «tipado de pato» (si tiene `fit` y `predict`, es un `Predictor`), y por eso cualquier modelo de scikit-learn lo cumple sin saber que tu protocolo existe. Esta es la base del **polimorfismo**: el mismo código llama a `exceso()` y cada estación responde según su clase.

{{< animacion titulo="Polimorfismo: el mismo mensaje, distinta respuesta" alto="270" >}}
nodos:
  - {id: p, x: 300, y: 50, t: "Planificador", sub: "e.exceso()", forma: caja, w: 170, h: 54, c: 3}
  - {id: a, x: 140, y: 160, t: "Estacion E01", sub: "objetivo 50 %", forma: caja, w: 180, h: 54, c: 1}
  - {id: b, x: 460, y: 160, t: "EstacionElectrica E03", sub: "objetivo 60 %", forma: caja, w: 200, h: 54, c: 2}
  - {id: m, x: 300, y: 245, t: "", forma: texto, w: 460, h: 20}
flechas:
  - {id: f1, de: p, a: a}
  - {id: f2, de: p, a: b}
pasos:
  - texto: "El planificador recorre la red y pide a cada estación su **exceso**, sin preguntar de qué clase es."
    mostrar: [p, m]
    cambiar: {m: "Un solo mensaje: exceso()"}
  - texto: "Una estación normal usa el método de `Estacion`: 11 bicis menos la mitad de 20 da **+1**."
    mostrar: [a, f1]
    resaltar: [a]
    cambiar: {m: "Estacion: 11 − 10 = +1"}
  - texto: "Una eléctrica con las mismas 11 bicis usa su versión redefinida, con objetivo del 60 %: **−1**, así que recibirá una bici."
    mostrar: [b, f2]
    resaltar: [b]
    cambiar: {m: "EstacionElectrica: 11 − 12 = −1"}
  - texto: "El planificador no cambia si mañana aparece otra clase de estación: basta con que tenga `exceso()`. Eso es el **polimorfismo**."
    resaltar: [p]
    cambiar: {m: "Añadir clases sin tocar el planificador"}
{{< /animacion >}}

{{< practicas "2.5" >}}

## 6. Control de errores con excepciones

Cuando algo sale mal, Python lanza una **{{< g "excepcion" "excepción" >}}**. Un componente bien hecho **lanza** excepciones claras cuando lo usan mal y **captura** solo las que sabe tratar:

```python
class BiciTuriaError(Exception):
    """Base de todos los errores del paquete."""


class EstacionLlenaError(BiciTuriaError):
    """Se intenta anclar una bici en una estación sin anclajes libres."""


class EstacionVaciaError(BiciTuriaError):
    """Se intenta sacar una bici de una estación sin bicis."""


# dentro de Estacion
def anclar(self, n: int = 1) -> None:
    if n > self.libres:
        raise EstacionLlenaError(f"{self.id}: solo hay {self.libres} anclajes libres")
    self._bicis += n
```

Y quien usa el componente decide qué hacer:

```python
import logging

registro = logging.getLogger(__name__)

try:
    red.aplicar(movimiento)
except EstacionLlenaError as err:
    registro.warning("Movimiento parcial: %s", err)     # se sabe tratar: se avisa y se sigue
except KeyError as err:
    raise BiciTuriaError(f"estación desconocida: {err}") from err   # se traduce y se relanza
else:
    registro.info("Aplicado %s", movimiento)             # solo si no hubo error
finally:
    registro.debug("Fin de aplicar")                     # siempre
```

Buenas prácticas:

- Captura excepciones **concretas**, nunca un `except:` desnudo que esconde todos los errores (incluso Ctrl+C).
- Crea una **jerarquía propia** con una clase base: quien use tu paquete puede capturar `BiciTuriaError` y tratar todos tus errores a la vez.
- Mensajes que digan **qué** falló y **con qué valor**.
- Usa `with` para recursos (ficheros, conexiones): se cierran aunque haya una excepción.
- Registra con `logging`, no con `print`: se puede filtrar por nivel y llevar a un fichero.

> [!WARNING]
> **Error típico:** `except: pass`. El programa sigue como si nada con datos malos. Captura solo el error que sabes tratar.

{{< ilustra id="ud02-excepcion" alt="La función leer falla y lanza una excepción. La función del medio no la captura y la deja pasar. La de arriba la captura con except, avisa y sigue. Si nadie la captura, el programa se para." pie="La excepción sube de función en función hasta que alguien la captura." >}}

{{< practicas "2.6" >}}

## 7. Depuración y herramientas

Un **{{< g "depurador" "depurador" >}}** permite detener el programa en un **punto de ruptura**, ejecutar línea a línea y ver el valor de cada variable. Es mucho más rápido que llenar el código de `print`. Las operaciones básicas son las mismas en cualquier editor:

| Acción | Para qué |
|---|---|
| **Punto de ruptura** (clic junto al número de línea) | Detener la ejecución justo ahí. |
| **Punto de ruptura condicional** | Detener solo si `e.id == "E04"`, por ejemplo. |
| **Paso por encima** (*step over*) | Ejecutar la línea sin entrar en las funciones que llama. |
| **Paso a paso** (*step into*) | Entrar en la función de la línea actual. |
| **Salir** (*step out*) | Terminar la función actual y volver a quien la llamó. |
| **Variables y expresiones vigiladas** | Ver valores y evaluar expresiones en el punto actual. |
| **Pila de llamadas** | Saber qué funciones han llevado hasta aquí. |

Sin editor, `breakpoint()` en el código abre **pdb** en la terminal (`n` siguiente, `s` entrar, `c` continuar, `p variable` mostrar, `q` salir). Para leer un error, la **traza** (*traceback*) se lee **de abajo arriba**: la última línea dice el tipo de excepción y el mensaje; las de encima, la cadena de llamadas hasta tu código.

Junto al depurador, el equipo de herramientas de desarrollo del módulo:

- **El intérprete interactivo** (`uv run python` o un cuaderno Jupyter) para probar trozos de código.
- **ruff**: revisa el estilo y errores típicos (variables sin usar, importaciones que sobran) y formatea el código.
- **mypy**: comprueba las anotaciones de tipo sin ejecutar.
- **pytest**: ejecuta las pruebas (lo verás a fondo en la UD03); `pytest --pdb` abre el depurador en la prueba que falla.

{{< practicas "2.7" >}}

## 8. Buenas prácticas de diseño

Las clases de los componentes de IA viven años y las tocan muchas personas. Algunos principios que evitan problemas:

- **Una responsabilidad por clase**: `Estacion` no lee ficheros ni dibuja gráficos; para eso hay otras clases.
- **Encapsular**: el estado interno solo cambia a través de métodos que mantienen el objeto válido (nadie hace `e._bicis = -3`).
- **Programar contra interfaces**: el resto del código depende de `Planificador` o de `Predictor`, no de una implementación concreta.
- **Inyectar dependencias**: pasar al constructor los objetos que una clase necesita (el modelo, el registro) en lugar de crearlos dentro, para poder cambiarlos y probarlos.
- **Nombres del dominio**: `Estacion`, `anclar`, `exceso`, en el idioma del problema, no `Obj1` ni `procesar`.

{{< practicas "2.8" >}}

## Autoevaluación

{{< quiz >}}
- q: "¿Qué hace el constructor __init__?"
  options: ["Destruye el objeto", "Prepara el estado inicial del objeto al crearlo", "Imprime el objeto", "Compara dos objetos"]
  answer: 1
  explain: "Recibe los valores, los valida y los guarda en self."
- q: "¿Qué relación hay entre Red y Estacion?"
  options: ["Herencia: una red es una estación", "Composición: una red tiene estaciones", "Ninguna", "Una red es una excepción"]
  answer: 1
  explain: "«Tiene un» es composición; «es un», herencia."
- q: "¿Por qué no se escribe etiquetas: list = [] en una dataclass?"
  options: ["Porque no compila", "Porque la lista se compartiría entre todos los objetos", "Porque las listas no se pueden anotar", "Porque es lento"]
  answer: 1
  explain: "Se usa field(default_factory=list)."
- q: "Cualquier modelo de scikit-learn cumple un Protocol con fit y predict aunque no herede de él. ¿Por qué?"
  options: ["Porque los protocolos comprueban los métodos que tiene, no la herencia", "Porque scikit-learn lo importa", "Porque Python ignora los tipos", "No lo cumple"]
  answer: 0
  explain: "Es el tipado estructural o «de pato»."
- q: "¿Qué es lo más adecuado al capturar errores?"
  options: ["except: sin tipo para que nunca falle", "Capturar excepciones concretas que se saben tratar", "No usar nunca excepciones", "Usar print en lugar de raise"]
  answer: 1
  explain: "Un except desnudo esconde errores que deberían verse."
- q: "En una traza de error de Python, ¿dónde está el tipo de excepción y su mensaje?"
  options: ["En la primera línea", "En la última línea", "No aparece", "En el medio"]
  answer: 1
  explain: "La traza se lee de abajo arriba."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud02-objetos/ud02-juego/): quiz, parejas y caza de errores.
