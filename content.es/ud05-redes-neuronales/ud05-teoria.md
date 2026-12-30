---
title: "UD05 · Teoría"
weight: 1
bookToc: true
---

# UD05 · Programar redes neuronales

## Resumen del tema

En esta unidad programas redes neuronales **desde dentro**. Empiezas por la neurona artificial y el perceptrón, ves por qué no puede resolver problemas tan sencillos como el XOR y cómo lo resuelve el perceptrón multicapa. Después usas **PyTorch** para entrenar redes supervisadas que predicen la demanda de BiciTuria, programas redes no supervisadas (autocodificadores), cuantización vectorial con k-medias, mapas autoorganizados de Kohonen y redes de Hopfield, la memoria asociativa que le valió a su autor el Nobel de Física.

{{< ra "RA3:a,b,c,d,e,f" >}}

> [!TIP]
> **Desde cero.** Una neurona artificial es una **votación ponderada**: cada entrada vota con más o menos peso, se suman los votos y, si superan un umbral, la neurona «se enciende». Aprender es ajustar esos pesos a base de equivocarse y corregir, millones de veces.

### Objetivos de aprendizaje

- Programar una neurona y un perceptrón, y explicar sus límites con problemas no linealmente separables.
- Programar perceptrones multicapa que resuelven problemas no separables.
- Programar redes supervisadas con PyTorch para clasificar y predecir.
- Programar redes no supervisadas, como los autocodificadores.
- Aplicar la cuantización vectorial con k-medias.
- Programar mapas autoorganizados de Kohonen y redes de Hopfield.

---

## 1. La neurona artificial

Una **{{< g "neurona" "neurona artificial" >}}** recibe un vector de entradas **x**, las multiplica por unos **pesos** **w**, suma un **sesgo** *b* y aplica una **función de activación** *f*:

**salida = f(w · x + b)**

| Activación | Fórmula | Uso |
|---|---|---|
| Escalón | 1 si z > 0, si no 0 | El perceptrón original. |
| Sigmoide | 1 / (1 + e^−z) | Salida de clasificación binaria (probabilidad). |
| Tangente hiperbólica | tanh(z), entre −1 y 1 | Capas ocultas, redes recurrentes. |
| ReLU | máx(0, z) | Capas ocultas de casi todas las redes modernas. |
| Softmax | e^zᵢ / Σ e^zⱼ | Salida de clasificación con varias clases. |

Sin activación no lineal, apilar capas no sirve de nada: una combinación lineal de combinaciones lineales sigue siendo lineal. La no linealidad es lo que da a las redes su capacidad.

{{< ilustra id="ud05-neurona" alt="Una neurona artificial: cada entrada se multiplica por su peso, se suman todas con el sesgo y el resultado pasa por una función de activación. Uno por 0,5 más dos por 0,3 menos 0,1 da 1." pie="1 × 0,5 + 2 × 0,3 − 0,1 = 1, y ReLU lo deja en 1." >}}

{{< practicas "5.1" >}}

## 2. El perceptrón y los problemas no separables

El **{{< g "perceptron" "perceptrón" >}}** de Frank Rosenblatt (1958) es una sola neurona con activación escalón. Aprende con una regla muy sencilla: si se equivoca, mueve los pesos en la dirección del error.

```python
import numpy as np


class Perceptron:
    """Perceptrón de Rosenblatt con activación escalón."""

    def __init__(self, n_entradas: int, tasa: float = 0.1) -> None:
        self.w = np.zeros(n_entradas)
        self.b = 0.0
        self.tasa = tasa

    def predecir(self, X: np.ndarray) -> np.ndarray:
        return (X @ self.w + self.b > 0).astype(int)

    def entrenar(self, X: np.ndarray, y: np.ndarray, epocas: int = 100) -> "Perceptron":
        for _ in range(epocas):
            errores = 0
            for xi, yi in zip(X, y):
                error = yi - self.predecir(xi)       # 0 si acierta, ±1 si falla
                self.w += self.tasa * error * xi
                self.b += self.tasa * error
                errores += int(error != 0)
            if errores == 0:                          # ha aprendido todo el conjunto
                break
        return self


X = np.array([[0, 0], [0, 1], [1, 0], [1, 1]])
Perceptron(2).entrenar(X, np.array([0, 0, 0, 1])).predecir(X)   # AND: [0 0 0 1] ✓
Perceptron(2).entrenar(X, np.array([0, 1, 1, 0])).predecir(X)   # XOR: nunca acierta los cuatro
```

El perceptrón dibuja una **recta** que separa las dos clases, y el teorema de convergencia garantiza que la encuentra si existe. Con AND existe; con **XOR** no: los puntos (0,1) y (1,0) están en diagonal frente a (0,0) y (1,1), y ninguna recta los separa. Un problema así **no es {{< g "separable" "linealmente separable" >}}**, y la mayoría de los problemas reales tampoco lo son.

{{< ilustra id="ud05-xor" alt="A la izquierda, la función O: una sola recta separa los puntos de 1 del punto de 0. A la derecha, XOR: los unos están en dos esquinas opuestas y ninguna recta los separa." pie="Con XOR ninguna recta sirve: hace falta otra capa." >}}

{{< practicas "5.2" >}}

## 3. El perceptrón multicapa

El **{{< g "mlp" "perceptrón multicapa" >}}** (MLP) añade una o más **capas ocultas** con activación no lineal. Cada neurona oculta dibuja su propia recta y la capa de salida las combina, así que la frontera de decisión puede tener cualquier forma: con dos neuronas ocultas ya se resuelve el XOR.

{{< animacion titulo="Por qué el perceptrón multicapa resuelve el XOR" alto="290" >}}
nodos:
  - {id: x1, x: 70, y: 90, t: "x₁", forma: circulo, r: 22, c: 3}
  - {id: x2, x: 70, y: 200, t: "x₂", forma: circulo, r: 22, c: 3}
  - {id: h1, x: 280, y: 90, t: "h₁: x₁ O x₂", forma: caja, w: 150, h: 46, c: 1}
  - {id: h2, x: 280, y: 200, t: "h₂: x₁ Y x₂", forma: caja, w: 150, h: 46, c: 1}
  - {id: o, x: 500, y: 145, t: "h₁ Y NO h₂", forma: caja, w: 150, h: 50, c: 2}
  - {id: m, x: 290, y: 270, t: "", forma: texto, w: 480, h: 20}
flechas:
  - {id: a1, de: x1, a: h1}
  - {id: a2, de: x2, a: h1}
  - {id: a3, de: x1, a: h2}
  - {id: a4, de: x2, a: h2}
  - {id: a5, de: h1, a: o}
  - {id: a6, de: h2, a: o}
pasos:
  - texto: "El XOR vale 1 cuando **solo una** de las entradas es 1. Ninguna recta separa esos dos puntos de los otros dos."
    mostrar: [x1, x2, m]
    cambiar: {m: "XOR: no linealmente separable"}
  - texto: "Una neurona oculta aprende el **O**: se enciende si al menos una entrada es 1. Eso sí es separable."
    mostrar: [h1, a1, a2]
    resaltar: [h1]
    cambiar: {m: "Primera recta: al menos una"}
  - texto: "Otra aprende el **Y**: se enciende solo si las dos son 1. También es separable."
    mostrar: [h2, a3, a4]
    resaltar: [h2]
    cambiar: {m: "Segunda recta: las dos"}
  - texto: "La neurona de salida combina las dos: «al menos una, pero no las dos». Eso es exactamente el XOR. Con capas ocultas, cada capa crea **nuevas variables** en las que el problema sí es separable."
    mostrar: [o, a5, a6]
    resaltar: [o]
    cambiar: {m: "Salida: O pero no Y = XOR"}
{{< /animacion >}}

Los pesos del MLP no se ajustan con la regla del perceptrón, sino con el **descenso por el gradiente**: se define una **{{< g "funcion_perdida" "función de pérdida" >}}** que mide el error, se calcula cuánto contribuye cada peso con la **{{< g "retropropagacion" "retropropagación" >}}** (la regla de la cadena aplicada de la salida hacia la entrada) y se mueve cada peso un poco en la dirección que reduce la pérdida. Se puede programar en NumPy en veinte líneas (lo harás en la práctica 5.1), pero en cuanto la red crece se usa una biblioteca que calcula los gradientes sola.

{{< practicas "5.3" >}}

## 4. PyTorch: tensores, módulos y entrenamiento

**PyTorch** es la biblioteca de redes neuronales más usada en investigación y cada vez más en la industria. Sus tres piezas:

- **{{< g "tensor" "Tensores" >}}**: arrays como los de NumPy que pueden ir a la GPU y que **registran las operaciones** para calcular gradientes (`requires_grad`).
- **Módulos** (`nn.Module`): las capas y las redes completas, que guardan sus parámetros.
- **Optimizadores** (`torch.optim`): aplican el descenso por el gradiente (SGD, Adam).

```python
import torch
from torch import nn

torch.manual_seed(2026)

X = torch.tensor([[0., 0.], [0., 1.], [1., 0.], [1., 1.]])
y = torch.tensor([[0.], [1.], [1.], [0.]])

red = nn.Sequential(
    nn.Linear(2, 4),      # capa oculta: 2 entradas → 4 neuronas
    nn.Tanh(),
    nn.Linear(4, 1),      # capa de salida
)
perdida = nn.BCEWithLogitsLoss()                 # sigmoide + entropía cruzada binaria
optimizador = torch.optim.Adam(red.parameters(), lr=0.05)

for epoca in range(1000):
    optimizador.zero_grad()                      # 1. borrar gradientes anteriores
    salida = red(X)                              # 2. pasada hacia delante
    error = perdida(salida, y)                   # 3. calcular la pérdida
    error.backward()                             # 4. retropropagación
    optimizador.step()                           # 5. ajustar los pesos

torch.sigmoid(red(X)).round()                    # tensor([[0.], [1.], [1.], [0.]])
```

Esos **cinco pasos** son el bucle de entrenamiento de cualquier red, desde este XOR hasta un modelo de lenguaje. Con datos reales se añaden los **lotes** (`DataLoader`), la separación en entrenamiento y validación, y la **parada temprana** cuando la pérdida de validación deja de bajar.

{{< ilustra id="ud05-descenso" alt="Descenso del gradiente: el error es un valle y la red está en una ladera. En cada paso baja un poco hacia el fondo. Si los pasos son demasiado grandes, salta de un lado a otro." pie="Cada paso baja un poco; con pasos demasiado grandes no llega." >}}

> [!TIP]
> **Prueba con diez ejemplos.** Una red sana los memoriza en segundos. Si no puede, el fallo está en el código, no en los datos.

{{< practicas "5.4" >}}

## 5. Redes supervisadas

Una red **supervisada** aprende a partir de ejemplos con la respuesta correcta: clasificación (¿se vaciará la estación?) o regresión (¿cuántos viajes habrá?). Una red para predecir la demanda de la próxima hora con las variables que preparaste en [Diseño y evaluación de modelos](https://lorenalresusta.github.io/Modelos-AA/):

```python
from torch.utils.data import DataLoader, TensorDataset


class RedDemanda(nn.Module):
    """Perceptrón multicapa para la demanda de la próxima hora."""

    def __init__(self, n_entradas: int, ocultas: int = 64) -> None:
        super().__init__()
        self.capas = nn.Sequential(
            nn.Linear(n_entradas, ocultas), nn.ReLU(), nn.Dropout(0.1),
            nn.Linear(ocultas, ocultas), nn.ReLU(),
            nn.Linear(ocultas, 1),
        )

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        return self.capas(x)


def entrenar(red, X_tr, y_tr, X_va, y_va, epocas=100, paciencia=10):
    lotes = DataLoader(TensorDataset(X_tr, y_tr), batch_size=256, shuffle=True)
    opt = torch.optim.Adam(red.parameters(), lr=1e-3)
    perdida = nn.MSELoss()
    mejor, sin_mejorar = float("inf"), 0
    for epoca in range(epocas):
        red.train()
        for xb, yb in lotes:
            opt.zero_grad()
            perdida(red(xb), yb).backward()
            opt.step()
        red.eval()
        with torch.no_grad():                    # en validación no se calculan gradientes
            val = perdida(red(X_va), y_va).item()
        if val < mejor:
            mejor, sin_mejorar = val, 0
            torch.save(red.state_dict(), "modelos/red_demanda.pt")   # guardar la mejor
        else:
            sin_mejorar += 1
            if sin_mejorar >= paciencia:         # parada temprana
                break
    red.load_state_dict(torch.load("modelos/red_demanda.pt"))
    return red
```

Detalles que marcan la diferencia: **escalar** las entradas (una red con variables en escalas muy distintas aprende mal), usar `train()` y `eval()` (cambian el comportamiento del *dropout*), y comparar siempre con un modelo sencillo: en datos tabulares, un bosque de árboles suele igualar o superar a una red, y es más barato.

{{< practicas "5.5" >}}

## 6. Redes no supervisadas: autocodificadores

Una red **no supervisada** aprende sin respuestas, descubriendo estructura en los datos. El ejemplo clásico es el **{{< g "autocodificador" "autocodificador" >}}**: una red que aprende a **reconstruir su entrada** pasando por una capa estrecha (el *cuello de botella*). Para reconstruir bien, esa capa tiene que guardar lo esencial de los datos.

```python
class Autocodificador(nn.Module):
    def __init__(self, n_entradas: int, n_codigo: int = 3) -> None:
        super().__init__()
        self.codificador = nn.Sequential(nn.Linear(n_entradas, 16), nn.ReLU(), nn.Linear(16, n_codigo))
        self.decodificador = nn.Sequential(nn.Linear(n_codigo, 16), nn.ReLU(), nn.Linear(16, n_entradas))

    def forward(self, x):
        return self.decodificador(self.codificador(x))

# Se entrena con perdida(red(x), x): la «etiqueta» es la propia entrada
```

Usos: **reducir la dimensión** (el código de 3 números resume las 24 horas de ocupación de una estación-día), **detectar anomalías** (un día que se reconstruye mal es un día raro: ¿un sensor averiado? ¿un evento?) y **eliminar ruido**. Es la versión no lineal del PCA que viste en Modelos.

{{< ilustra id="ud05-autocodificador" alt="Autocodificador: entran 8 números, se estrechan a 2 en el centro y se reconstruyen los 8. Si la copia sale parecida, esos 2 números resumen bien los datos." pie="Si con 2 números se reconstruyen los 8, esos 2 son un buen resumen." >}}

{{< practicas "5.6" >}}

## 7. Cuantización vectorial con k-medias

La **{{< g "cuantizacion" "cuantización vectorial" >}}** representa cada vector de datos por el más cercano de un pequeño **libro de códigos** de vectores prototipo. Es una forma de compresión con pérdida: en lugar de guardar las 24 lecturas de cada estación-día, se guarda el número del prototipo más parecido.

**k-medias** es el algoritmo clásico para construir ese libro: elige *k* centroides, asigna cada vector al más cercano, mueve cada centroide a la media de sus vectores y repite hasta que no cambian. Puede verse como una red de *k* neuronas que compiten: gana la más cercana y solo ella aprende (**aprendizaje competitivo**).

```python
from sklearn.cluster import KMeans

perfiles = porcentaje_por_dia.reshape(-1, 24)       # cada fila: un día de una estación
km = KMeans(n_clusters=8, n_init=10, random_state=2026).fit(perfiles)

codigos = km.predict(perfiles)                      # un número de 0 a 7 por fila
reconstruido = km.cluster_centers_[codigos]         # cada fila sustituida por su prototipo
error = ((perfiles - reconstruido) ** 2).sum(axis=1).mean()   # error de cuantización
```

El **error de cuantización** (la distancia media de cada vector a su prototipo) baja al aumentar *k*; el número de prototipos se elige buscando el punto en el que añadir más apenas mejora, o según cuánto se quiere comprimir.

{{< practicas "5.7" >}}

## 8. Mapas autoorganizados de Kohonen

Un **{{< g "som" "mapa autoorganizado" >}}** (SOM, Teuvo Kohonen, 1982) también es aprendizaje competitivo, pero sus neuronas están colocadas en una **rejilla** y, cuando una gana, aprenden también sus **vecinas**. El resultado es un mapa en dos dimensiones en el que los datos parecidos caen en neuronas cercanas: una forma de **ver** datos de muchas dimensiones.

```python
from minisom import MiniSom

som = MiniSom(8, 8, 24, sigma=1.5, learning_rate=0.5, random_seed=2026)   # rejilla 8×8, vectores de 24
som.random_weights_init(perfiles)
som.train_random(perfiles, 5000)

som.winner(perfiles[0])          # (fila, columna) de la neurona ganadora
som.quantization_error(perfiles) # error medio de cuantización
som.distance_map()               # matriz U: distancia de cada neurona a sus vecinas
```

El entrenamiento empieza con un **radio de vecindad** (`sigma`) y una tasa de aprendizaje grandes, que se reducen con el tiempo: primero se ordena el mapa a grandes rasgos y después se afina. La **matriz U** (`distance_map`) dibujada como imagen muestra fronteras claras (neuronas muy distintas de sus vecinas) que separan grupos de datos.

{{< practicas "5.8" >}}

## 9. Redes recurrentes y de Hopfield

Una **{{< g "recurrente" "red recurrente" >}}** tiene conexiones que vuelven hacia atrás: su salida depende de su estado anterior, lo que le da memoria. Las recurrentes modernas (LSTM, GRU, en `nn.LSTM`) procesan secuencias como series temporales o texto. La más sencilla y elegante es la **{{< g "hopfield" "red de Hopfield" >}}** (John Hopfield, 1982), una **memoria asociativa**: guarda patrones y, a partir de una versión incompleta o con ruido, **recupera** el más parecido.

```python
def entrenar_hopfield(patrones: np.ndarray) -> np.ndarray:
    """Regla de Hebb: las neuronas que se activan juntas refuerzan su conexión."""
    n = patrones.shape[1]
    W = patrones.T @ patrones / n
    np.fill_diagonal(W, 0)                     # ninguna neurona se conecta consigo misma
    return W


def recordar(x: np.ndarray, W: np.ndarray, pasos: int = 5, semilla: int = 2026) -> np.ndarray:
    """Actualiza las neuronas una a una (en orden aleatorio) hasta estabilizarse."""
    x = x.copy()
    rng = np.random.default_rng(semilla)
    for _ in range(pasos):
        for i in rng.permutation(len(x)):
            x[i] = 1 if W[i] @ x >= 0 else -1
    return x


def energia(x: np.ndarray, W: np.ndarray) -> float:
    return -0.5 * x @ W @ x                    # baja en cada actualización
```

Los patrones son vectores de +1 y −1 (por ejemplo, el perfil de ocupación de una estación convertido en «por encima o por debajo de la media» en cada hora). Cada actualización **reduce una energía**, así que la red baja como una bola por una ladera hasta el fondo de un valle: un patrón guardado. Su capacidad es limitada: con *n* neuronas recuerda bien unos 0,14·*n* patrones; con más, aparecen recuerdos falsos.

{{< practicas "5.9" >}}

## Autoevaluación

{{< quiz >}}
- q: "¿Por qué un perceptrón de una capa no aprende el XOR?"
  options: ["Porque le faltan épocas", "Porque el XOR no es linealmente separable", "Porque la tasa de aprendizaje es baja", "Sí lo aprende"]
  answer: 1
  explain: "Un perceptrón solo dibuja una recta, y ninguna separa las clases del XOR."
- q: "¿Qué aporta la función de activación no lineal en un perceptrón multicapa?"
  options: ["Nada, es decorativa", "Permite fronteras de decisión no lineales; sin ella, las capas equivalen a una sola", "Acelera la GPU", "Evita el sobreajuste"]
  answer: 1
  explain: "Una composición de funciones lineales es lineal."
- q: "En el bucle de entrenamiento de PyTorch, ¿qué hace error.backward()?"
  options: ["Ajusta los pesos", "Calcula los gradientes con la retropropagación", "Borra los gradientes", "Carga los datos"]
  answer: 1
  explain: "Los pesos los ajusta optimizador.step()."
- q: "Un autocodificador se entrena con…"
  options: ["Etiquetas de clase", "La propia entrada como objetivo", "Los centroides de k-medias", "Ninguna función de pérdida"]
  answer: 1
  explain: "Aprende a reconstruir su entrada; por eso es no supervisado."
- q: "¿Qué diferencia un mapa de Kohonen de k-medias?"
  options: ["El SOM no usa distancias", "En el SOM las neuronas están en una rejilla y aprenden también las vecinas de la ganadora", "k-medias es supervisado", "No hay diferencia"]
  answer: 1
  explain: "Por eso el SOM conserva la topología y se puede visualizar."
- q: "Una red de Hopfield recibe un patrón guardado con tres valores cambiados. ¿Qué hace?"
  options: ["Lo clasifica en una categoría", "Converge al patrón guardado más parecido", "Lo borra", "Aprende un patrón nuevo"]
  answer: 1
  explain: "Es una memoria asociativa: recupera a partir de una versión con ruido."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud05-redes-neuronales/ud05-juego/): quiz, parejas y caza de errores.
