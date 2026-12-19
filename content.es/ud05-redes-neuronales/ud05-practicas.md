---
title: "UD05 · Prácticas"
weight: 2
bookToc: true
---

# UD05 · Prácticas

{{< ra "RA3:a,b,c,d,e,f" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [5.1 El perceptrón y el XOR](#práctica-51--el-perceptrón-y-el-xor) | Guiada | ●○○ | 1,5 | RA3: f |
| [5.2 Primera red en PyTorch](#práctica-52--primera-red-en-pytorch) | Guiada | ●○○ | 1,5 | RA3: a, f |
| [5.3 Una red para predecir la demanda](#práctica-53--una-red-para-predecir-la-demanda) | Guiada | ●●○ | 2 | RA3: a |
| [5.4 Un autocodificador para días raros](#práctica-54--un-autocodificador-para-días-raros) | Guiada | ●●○ | 1,5 | RA3: b |
| [5.5 Cuantización vectorial con k-medias](#práctica-55--cuantización-vectorial-con-k-medias) | Guiada | ●●○ | 1,5 | RA3: c |
| [5.6 Un mapa de Kohonen de las estaciones](#práctica-56--un-mapa-de-kohonen-de-las-estaciones) | Guiada | ●●○ | 1,5 | RA3: d |
| [5.7 Una memoria de Hopfield](#práctica-57--una-memoria-de-hopfield) | Guiada | ●●○ | 1,5 | RA3: e |
| [Tarea del proyecto · El componente neuronal](#tarea-del-proyecto--el-componente-neuronal) | Proyecto | ●●● | 1 | RA3: a, b, c, d, e, f |
| **Total** | | | **12 h** | |

---

## Práctica 5.1 · El perceptrón y el XOR

{{< practica num="5.1" tipo="Guiada" duracion="1,5 h" nivel="1" ra="RA3: f" teo="5.1 5.2 5.3" entorno="Jupyter · NumPy · matplotlib" entrega="src/bicituria/neuronal/perceptron.py + cuadernos/p5_1-xor.ipynb" >}}

{{< teoria "5.1" >}}

#### Objetivo

Programar el perceptrón, comprobar que no resuelve un problema no linealmente separable y resolverlo con un perceptrón multicapa programado en NumPy.

#### Desarrollo

{{% steps %}}

1. **Perceptrón.** Programa la clase `Perceptron` de la teoría en `neuronal/perceptron.py`. Entrénala con AND, OR y XOR y anota cuántas épocas necesita cada una (o si no termina).
2. **Fronteras.** Dibuja los cuatro puntos y la recta que aprende el perceptrón (`w₁x₁ + w₂x₂ + b = 0`) para AND y OR, y explica con el dibujo por qué no existe para XOR.
3. **MLP a mano.** Programa en NumPy un perceptrón multicapa con una capa oculta de 4 neuronas `tanh` y salida sigmoide. Escribe la pasada hacia delante, la pérdida de entropía cruzada y la retropropagación (gradientes de cada matriz) y entrénalo con descenso por el gradiente.
4. **Comprobación.** Verifica que acierta los cuatro casos del XOR y dibuja la frontera de decisión sobre una rejilla de puntos con `contourf`.
5. **Un caso de BiciTuria.** Crea un problema no separable con los datos: ¿una estación se vacía? en función de la hora y del día laborable o festivo (se vacía por la mañana los laborables y por la tarde los festivos). Compara perceptrón y MLP.

{{% /steps %}}

#### Lista de comprobación

- [ ] Perceptrón probado con AND, OR y XOR.
- [ ] Fronteras dibujadas y explicadas.
- [ ] MLP con retropropagación escrita a mano que resuelve el XOR.
- [ ] Caso de BiciTuria no separable resuelto con el MLP.

---

## Práctica 5.2 · Primera red en PyTorch

{{< practica num="5.2" tipo="Guiada" duracion="1,5 h" nivel="1" ra="RA3: a, f" teo="5.3 5.4" entorno="Jupyter · PyTorch (CPU)" entrega="cuadernos/p5_2-pytorch.ipynb" >}}

{{< teoria "5.2" >}}

#### Objetivo

Programar una red supervisada con PyTorch y entender el bucle de entrenamiento.

#### Desarrollo

{{% steps %}}

1. **Tensores.** Crea tensores, conviértelos desde y hacia NumPy, y comprueba cómo `requires_grad` y `backward()` calculan la derivada de `y = x² + 3x` en `x = 2`.
2. **XOR.** Reproduce la red de la teoría que resuelve el XOR. Dibuja la pérdida en cada época.
3. **Los cinco pasos.** Quita a propósito `zero_grad()` y observa qué pasa con la pérdida. Explica por qué.
4. **Comparación.** Compara los pesos que aprende PyTorch con los de tu MLP de NumPy: ¿son iguales?, ¿por qué no tienen que serlo?
5. **Activaciones.** Repite con `ReLU` y con `Sigmoid` en la capa oculta y con 2, 4 y 8 neuronas. Haz una tabla con las épocas que necesita cada configuración.

{{% /steps %}}

#### Lista de comprobación

- [ ] Gradiente calculado automáticamente y comprobado a mano.
- [ ] Red del XOR entrenada con su curva de pérdida.
- [ ] Efecto de olvidar `zero_grad()` explicado.
- [ ] Tabla de configuraciones.

---

## Práctica 5.3 · Una red para predecir la demanda

{{< practica num="5.3" tipo="Guiada" duracion="2 h" nivel="2" ra="RA3: a" teo="5.4 5.5" entorno="Python 3.12 · PyTorch · scikit-learn" entrega="src/bicituria/neuronal/demanda.py + cuadernos/p5_3-demanda.ipynb" >}}

{{< teoria "5.3" >}}

#### Objetivo

Programar y entrenar una red neuronal supervisada para un problema de regresión real, con lotes, validación y parada temprana.

#### Desarrollo

{{% steps %}}

1. **Datos.** Usa los conjuntos de demanda de [Diseño y evaluación de modelos](https://lorenalresusta.github.io/Modelos-AA/) (`preparar.py`): entrenamiento, validación y test. Codifica las categóricas, escala las numéricas con un `StandardScaler` ajustado solo con el entrenamiento y convierte a tensores.
2. **La red.** Programa `RedDemanda` y la función `entrenar` de la teoría, con lotes de 256, Adam y parada temprana con paciencia 10. Guarda las curvas de pérdida de entrenamiento y validación y dibújalas.
3. **Evaluación.** Calcula el MAE en validación y compáralo con una referencia (el valor de la misma hora de la semana anterior) y con un `HistGradientBoostingRegressor`.
4. **Ajustes.** Prueba tres variantes (más neuronas, menos capas, sin *dropout*) y anota sus resultados en una tabla. Elige la mejor con la validación y solo entonces evalúala con el test.
5. **Clasificación.** Adapta la red para predecir si la estación estará vacía la próxima hora (`BCEWithLogitsLoss`, una salida) y mide la AUC.

{{% /steps %}}

#### Lista de comprobación

- [ ] Datos escalados sin fuga y convertidos a tensores.
- [ ] Entrenamiento por lotes con parada temprana y curvas.
- [ ] Comparación con la referencia y con un modelo de árboles.
- [ ] Versión de clasificación evaluada.

---

## Práctica 5.4 · Un autocodificador para días raros

{{< practica num="5.4" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA3: b" teo="5.6" entorno="Jupyter · PyTorch" entrega="cuadernos/p5_4-autocodificador.ipynb" >}}

{{< teoria "5.4" >}}

#### Objetivo

Programar una red neuronal no supervisada que comprime los perfiles de ocupación y detecta días anómalos.

#### Desarrollo

{{% steps %}}

1. **Perfiles.** Construye una matriz con una fila por estación y día y 24 columnas con el porcentaje de ocupación de cada hora.
2. **Autocodificador.** Programa el `Autocodificador` de la teoría con un código de 3 números y entrénalo para reconstruir los perfiles (la pérdida compara la salida con la propia entrada).
3. **Código.** Representa los códigos de 3 números en un gráfico de dispersión 3D (o tres gráficos 2D) coloreados por día laborable o festivo. ¿Se separan?
4. **Anomalías.** Calcula el error de reconstrucción de cada perfil y muestra los cinco peores. Dibuja cada uno junto a su reconstrucción y explica qué tienen de raro.
5. **Datos con errores.** Pasa por el autocodificador los perfiles de los datos con errores (con lecturas negativas y duplicadas) y comprueba si los detecta.

{{% /steps %}}

#### Lista de comprobación

- [ ] Matriz de perfiles construida.
- [ ] Autocodificador entrenado con su curva de pérdida.
- [ ] Códigos representados e interpretados.
- [ ] Anomalías detectadas y explicadas.

---

## Práctica 5.5 · Cuantización vectorial con k-medias

{{< practica num="5.5" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA3: c" teo="5.7" entorno="Jupyter · scikit-learn · NumPy" entrega="src/bicituria/neuronal/cuantizacion.py + cuadernos/p5_5-kmedias.ipynb" >}}

{{< teoria "5.5" >}}

#### Objetivo

Aplicar la cuantización vectorial con k-medias para comprimir y agrupar los perfiles de ocupación.

#### Desarrollo

{{% steps %}}

1. **k-medias a mano.** Programa k-medias en NumPy (inicialización aleatoria, asignación, actualización, parada) en `cuantizacion.py`, vectorizado con difusión para calcular las distancias.
2. **Comparación.** Compara tus centroides y tu inercia con los de `sklearn.cluster.KMeans` sobre los mismos perfiles y semilla.
3. **Libro de códigos.** Con *k* = 4, 8, 16 y 32, calcula el error de cuantización y el **factor de compresión** (bytes de los perfiles originales frente a bytes de los códigos más el libro). Dibuja error frente a *k*.
4. **Prototipos.** Dibuja los 8 prototipos como curvas de 24 horas y ponles nombre («estación de oficinas», «residencial»…).
5. **Competitivo en línea.** Programa la versión en línea: por cada vector, solo el centroide ganador se mueve un poco hacia él (`c += η (x − c)`). Compárala con k-medias por lotes.

{{% /steps %}}

#### Lista de comprobación

- [ ] k-medias propio vectorizado y comparado con scikit-learn.
- [ ] Error y compresión para varios *k*.
- [ ] Prototipos dibujados e interpretados.
- [ ] Versión competitiva en línea.

---

## Práctica 5.6 · Un mapa de Kohonen de las estaciones

{{< practica num="5.6" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA3: d" teo="5.8" entorno="Jupyter · MiniSom · matplotlib" entrega="cuadernos/p5_6-som.ipynb" >}}

{{< teoria "5.6" >}}

#### Objetivo

Programar un mapa autoorganizado de Kohonen para representar el espacio de entrada en dos dimensiones.

#### Desarrollo

{{% steps %}}

1. **Entrenar.** Entrena un `MiniSom` de 8 × 8 con los perfiles de ocupación como en la teoría. Registra el error de cuantización cada 500 iteraciones y dibújalo.
2. **Matriz U.** Dibuja `distance_map()` como imagen y marca encima la neurona ganadora de cada perfil, con un color por barrio o por tipo de día.
3. **Pesos.** Dibuja el vector de pesos de cada neurona como una pequeña curva de 24 horas en su posición de la rejilla y comprueba que las vecinas se parecen.
4. **Parámetros.** Repite con `sigma` 0,5 y 3 y explica el efecto en el mapa.
5. **SOM propio.** Programa en NumPy una iteración del algoritmo (ganadora, vecindad gaussiana, actualización) y comprueba que, con los mismos pesos iniciales y el mismo dato, obtienes lo mismo que MiniSom con `update`.

{{% /steps %}}

#### Lista de comprobación

- [ ] SOM entrenado con su curva de error.
- [ ] Matriz U con los datos superpuestos.
- [ ] Pesos de las neuronas dibujados.
- [ ] Efecto de `sigma` y paso de actualización propio.

---

## Práctica 5.7 · Una memoria de Hopfield

{{< practica num="5.7" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA3: e" teo="5.9" entorno="Jupyter · NumPy" entrega="src/bicituria/neuronal/hopfield.py + cuadernos/p5_7-hopfield.ipynb" >}}

{{< teoria "5.7" >}}

#### Objetivo

Programar una red recurrente de Hopfield como memoria asociativa y estudiar su capacidad.

#### Desarrollo

{{% steps %}}

1. **Patrones.** Dibuja en rejillas de 8 × 8 tres iconos sencillos (una bici, una llave, una gota) como vectores de +1 y −1 de 64 valores.
2. **Red.** Programa `entrenar_hopfield`, `recordar` y `energia` en `hopfield.py`. Guarda los tres patrones.
3. **Recuerdo.** Cambia al azar el 10 %, 20 % y 30 % de los valores de cada icono y comprueba si la red los recupera. Dibuja el antes y el después, y la energía en cada paso.
4. **Capacidad.** Guarda cada vez más patrones aleatorios en una red de 64 neuronas y mide qué porcentaje se recuperan sin ruido. ¿A partir de cuántos falla? Compáralo con 0,14·*n*.
5. **Perfiles.** Convierte los 8 prototipos de k-medias en patrones (+1 si la hora está por encima de la media, −1 si no) y usa la red para completar el perfil de un día del que solo se conocen las primeras 12 horas.

{{% /steps %}}

#### Lista de comprobación

- [ ] Red de Hopfield programada con la regla de Hebb.
- [ ] Recuperación con ruido y energía decreciente.
- [ ] Capacidad medida y comparada con la teoría.
- [ ] Perfiles incompletos completados.

---

## Tarea del proyecto · El componente neuronal

{{< practica etiqueta="Proyecto" num="UD05" tipo="Proyecto" duracion="1 h" nivel="3" ra="RA3: a, b, c, d, e, f" teo="5.4 5.9" entorno="Python 3.12 · PyTorch · MiniSom · pytest" entrega="src/bicituria/neuronal/" >}}

{{< teoria "5.P" >}}

Reúne en el subpaquete `bicituria.neuronal` los componentes de la unidad con una interfaz común: todas las clases tienen `fit(X)` o `fit(X, y)` y, según su tipo, `predict`, `transform` (autocodificador, cuantizador, SOM) o `recordar` (Hopfield), además de `guardar(ruta)` y `cargar(ruta)`. Las dependencias pesadas (PyTorch, MiniSom) van en el extra `neuronal` de `pyproject.toml` y se importan dentro del subpaquete, de modo que `import bicituria` funciona sin ellas. Añade pruebas rápidas (menos de 10 s en total) que comprueben que el perceptrón aprende AND, el MLP aprende XOR, el autocodificador reduce su pérdida, el cuantizador devuelve códigos en `range(k)` y Hopfield recupera un patrón con un 10 % de ruido. Publica la versión 0.3.0.

- [ ] Interfaz común en todas las clases.
- [ ] PyTorch y MiniSom como dependencias opcionales.
- [ ] Pruebas rápidas de cada componente.
- [ ] Versión 0.3.0 etiquetada.
