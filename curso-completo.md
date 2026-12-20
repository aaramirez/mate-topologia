# Topología

> Espacios métricos y topológicos, de la topología de Rⁿ a los axiomas de separación, la conexidad, la compacidad, los grupos topológicos y los espacios de funciones, con las demostraciones completas de los teoremas centrales.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-topologia/

---

# Tabla de contenido

*Los 10 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-topologia/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Espacios métricos

Rⁿ con sus distancias es el modelo: abiertos, convergencia, completitud y compacidad se definen con bolas.

### 01. Distancias: Rⁿ y los espacios métricos

Qué es una métrica, qué es una bola y cómo con ellas se definen abiertos, cerrados, interior, clausura y frontera.

- Rⁿ como espacio métrico: la distancia euclídea, la del taxista y la del máximo
- La definición de métrica y sus ejemplos: la discreta, la de las funciones acotadas, la de Hamming
- Bolas, esferas, diámetro y distancia entre conjuntos
- Abiertos, vecindades y cerrados; interior, clausura y frontera
- Métricas equivalentes: mismas bolas a otra escala
- Conjuntos densos y espacios separables
- Espacios euclídeos: la métrica que viene de un producto interno (la ortogonalidad y Gram-Schmidt están en Álgebra lineal avanzada)

**Laboratorios**

- La bola unitaria de la métrica p: mueve p de 1 a ∞ y mira cómo el rombo se infla hasta el cuadrado pasando por el círculo
- Dibuja un conjunto en el plano y la página colorea su interior, su frontera y los puntos de su clausura
- Métricas equivalentes lado a lado: elige dos métricas del plano (euclídea, taxista, del máximo o discreta) y mira la bola de una encajada entre dos copias escaladas de la otra; con la discreta la página no encuentra la escala y explica por qué
- Predice y comprueba: la página propone un conjunto (los racionales de (0, 1), una sucesión con su límite, un disco sin el centro); apuesta su interior, su clausura y su frontera, y el zoom te muestra dónde acertaste

**Prácticas**

- En Python con NumPy y Matplotlib, muestrea 10 000 puntos al azar en [−2, 2]² y pinta los que caen en la bola unitaria para p = 1, 2, 3 y ∞. Qué observar: que cada bola contiene a la anterior y que todas están entre dos múltiplos de la euclídea, que es lo que hace a las métricas equivalentes

**La idea clave:** Una métrica basta para hablar de cerca y lejos; lo que se define con bolas se llama topología.

### 02. Convergencia, continuidad y completitud

Sucesiones que convergen, sucesiones de Cauchy, espacios completos, la completación y el principio de la contracción.

- Convergencia de sucesiones en un espacio métrico: lo que se generaliza de la recta (está en Análisis real)
- Continuidad con bolas y con sucesiones: las dos definiciones coinciden
- Continuidad uniforme y funciones de Lipschitz
- Sucesiones de Cauchy y espacios completos: Rⁿ sí, Q y (0, 1) no
- Subespacios completos y cerrados
- La completación de un espacio métrico, demostrada
- El teorema del punto fijo de Banach: contracciones que convergen solas

**Laboratorios**

- Una contracción del plano: elige un punto inicial y mira cómo la órbita cae al único punto fijo, con la distancia que se reduce a cada paso
- Una sucesión de Cauchy de racionales que se acerca a √2: el espacio Q tiene un agujero donde debería estar el límite
- Continuidad uniforme: mueve ε y mira el δ que sirve en cada punto para 1/x en (0, 1) y para una función de Lipschitz; cerca de 0 el δ de 1/x se encoge hasta cero y no hay uno común
- La completación paso a paso: elige dos sucesiones de Cauchy de racionales y la calculadora muestra la distancia entre sus términos, su límite y si representan el mismo punto nuevo

**Prácticas**

- En Python, itera x ↦ cos x desde diez puntos iniciales distintos y grafica |xₙ − xₙ₋₁|. Qué observar: que todas las órbitas llegan al mismo punto fijo y que el error baja como una geométrica de razón menor que 1, como dice el teorema de Banach

**La idea clave:** Completo quiere decir que toda sucesión que debería converger, converge: sin completitud no hay punto fijo garantizado.

### 03. Compacidad en Rⁿ y en los espacios métricos

Heine-Borel, Bolzano-Weierstrass y el número de Lebesgue: por qué en un compacto las funciones continuas alcanzan su máximo.

- Cubrimientos por abiertos y subcubrimientos finitos
- Heine-Borel en Rⁿ: cerrado y acotado, con la demostración de los cubos que se parten (el caso de la recta está en Análisis real)
- Compacidad secuencial y Bolzano-Weierstrass
- Totalmente acotado y completo: la caracterización en espacios métricos
- El lema del número de Lebesgue
- Funciones continuas en compactos: máximo, mínimo y continuidad uniforme
- Por qué en dimensión infinita la bola cerrada deja de ser compacta (se demuestra en Análisis funcional)

**Laboratorios**

- Cubre un cuadrado cerrado con bolas que tú pones y la página busca un subcubrimiento finito; prueba lo mismo con el cuadrado abierto
- El número de Lebesgue: mueve un cubrimiento y mira el radio más grande con el que toda bola cabe en un abierto
- Totalmente acotado y completo: baja ε y cuenta las bolas que cubren un disco cerrado y los racionales de [0, 1]; las dos cuentas son finitas, pero en los racionales una sucesión de Cauchy se queda sin límite
- ¿Alcanza su máximo? Cambia el dominio de una función continua entre [0, 1], (0, 1] y [0, ∞), predice si hay máximo y mira a la página buscarlo y señalar la hipótesis que falta cuando no existe

**Prácticas**

- En Python, genera una sucesión acotada en el plano (por ejemplo, (cos n, sin 2n)) y extrae a mano una subsucesión convergente bisecando el cuadrado. Qué observar: que siempre queda una mitad con infinitos términos, que es la demostración de Bolzano-Weierstrass

**La idea clave:** Compacto es lo que se puede cubrir con un número finito de piezas, y esa finitud convierte lo local en global.

## Parte 2 · Espacios topológicos

Se olvida la distancia y se conservan los abiertos: definiciones, construcciones y cuánto se pueden separar los puntos.

### 04. Espacios topológicos y funciones continuas

La definición por abiertos, los ejemplos que rompen la intuición y la continuidad sin distancias.

- Los axiomas de los abiertos y por qué son esos
- Ejemplos: la discreta, la indiscreta, la cofinita, la recta de Sorgenfrey y la topología de Zariski
- Puntos de acumulación, cerrados, interior, exterior y frontera
- Los operadores de clausura e interior y los axiomas de Kuratowski
- Bases y subbases: generar una topología con pocos abiertos
- La topología relativa de un subconjunto
- Funciones continuas, abiertas y homeomorfismos: cuándo dos espacios son el mismo

**Laboratorios**

- Un espacio finito de cuatro puntos: marca los abiertos y la página dice si cumplen los axiomas, y calcula la clausura de cualquier conjunto
- La taza y la rosquilla: deforma una en la otra paso a paso, y prueba que el círculo no se deforma en un segmento sin romperlo
- Bases y subbases: elige unos intervalos de la recta como subbase y mira cómo las intersecciones finitas y las uniones generan la topología; cambia a intervalos [a, b) y mira aparecer la recta de Sorgenfrey
- Continuidad según la topología: elige una función de la recta en sí misma y la topología del dominio y del codominio (usual, discreta, cofinita o Sorgenfrey), y la página busca un abierto cuya preimagen no sea abierta

**Prácticas**

- En Python, enumera todas las topologías sobre un conjunto de 3 puntos revisando las 256 familias de subconjuntos. Qué observar: que son 29 y cuántas quedan si se cuentan solo hasta homeomorfismo

**La idea clave:** La continuidad solo necesita saber qué conjuntos son abiertos: la preimagen de un abierto es abierta.

### 05. Productos, cocientes y axiomas de numerabilidad

Construir espacios nuevos: multiplicarlos, pegarlos e identificar puntos, y contar cuántos abiertos hacen falta.

- La topología producto y la topología de cajas: coinciden con finitos factores
- La propiedad universal del producto: una función al producto es continua si lo es cada coordenada
- La topología cociente: identificar puntos con una relación de equivalencia (las relaciones están en Lógica y conjuntos)
- Pegar los lados de un cuadrado: cilindro, banda de Möbius, toro, botella de Klein y plano proyectivo
- Primer y segundo axioma de numerabilidad
- Separabilidad y su relación con el segundo axioma en los espacios métricos

**Laboratorios**

- Pega los lados de un cuadrado: elige la orientación de cada flecha y mira cómo se arma el toro, la banda de Möbius o la botella de Klein en 3D
- Camina por el toro plano: sal por un lado y entra por el opuesto, y mira el mismo recorrido sobre la rosquilla
- Cajas contra producto en R^ω: mira la sucesión (1/n, 1/n, 1/n, …) acercarse a 0 en la topología producto y el abierto de cajas ∏(−1/k, 1/k) que la deja siempre afuera
- Contar abiertos: elige la recta usual, la de Sorgenfrey o un conjunto no numerable con la discreta, y mira a la página intentar armar una base numerable y un denso numerable, y dónde se queda sin abiertos

**Prácticas**

- Con Matplotlib en 3D, parametriza el toro y la banda de Möbius a partir del cuadrado [0, 1]² y colorea los lados que se identifican. Qué observar: que en la banda de Möbius los lados se pegan con la orientación invertida y por eso tiene un solo borde

**La idea clave:** Los espacios nuevos se fabrican multiplicando y pegando: la topología producto y la cociente son las mínimas que hacen continuas a las proyecciones.

### 06. Axiomas de separación: Hausdorff, regulares y normales

Cuánto se pueden separar los puntos y los cerrados con abiertos, y los teoremas de Urysohn y Tietze.

- T₀, T₁ y Hausdorff: separar puntos con abiertos
- En un Hausdorff los límites son únicos; en la cofinita no
- Espacios regulares y normales: separar cerrados
- Todo espacio métrico es normal
- El lema de Urysohn, con la demostración por los racionales diádicos
- El teorema de extensión de Tietze
- Hacia la metrización: cuándo una topología viene de una métrica (el teorema de Urysohn, enunciado)

**Laboratorios**

- La función de Urysohn construida paso a paso: dos cerrados en el plano y los abiertos de cada racional diádico que se van anidando hasta dar una función continua de 0 a 1
- Una sucesión en la topología cofinita que converge a todos los puntos a la vez
- La escalera de separación: elige un espacio (cofinita, Sorgenfrey, la recta con dos orígenes, un métrico), predice qué axiomas cumple de T₀ a normal y mira la página mostrar el par de puntos o de cerrados que no se separa
- Tietze en acción: define una función continua en un cerrado del plano (unos puntos y un segmento) y mira la extensión continua a todo el plano que construye la página, sin rebasar la cota original

**Prácticas**

- En Python, para dos cerrados disjuntos A y B del plano, grafica la función d(x, A) / (d(x, A) + d(x, B)). Qué observar: que vale 0 en A, 1 en B y es continua, que es Urysohn en un espacio métrico sin necesidad de la construcción general

**La idea clave:** Separar cerrados con abiertos equivale a separarlos con una función continua: esa es la fuerza de la normalidad.

## Parte 3 · Conexidad y compacidad

Las dos propiedades que pasan por las funciones continuas y que demuestran los teoremas de existencia del cálculo.

### 07. Espacios conexos

Espacios de una sola pieza, componentes y caminos, y por qué el teorema del valor intermedio es un teorema de topología.

- Conexo: no se parte en dos abiertos disjuntos
- Los conexos de la recta son los intervalos
- La imagen continua de un conexo es conexa: el teorema del valor intermedio generalizado
- Componentes conexas
- Conexidad por caminos y el seno del topólogo: conexo pero no por caminos
- Conexidad local y local por caminos
- Una aplicación: R y R² no son homeomorfos

**Laboratorios**

- El seno del topólogo: acércate al eje vertical y mira por qué ningún camino llega desde la curva hasta el segmento
- Quita un punto: de la recta, del plano y del círculo, y cuenta las componentes que quedan
- Los conexos de la recta: marca un subconjunto de R con intervalos y puntos sueltos, y la página busca dos abiertos disjuntos que lo partan o te dice que es un intervalo y la partición no existe
- El peine del topólogo: acércate a un punto del borde y mira cómo sus vecindades pequeñas se rompen en infinitos trozos, aunque el espacio sea conexo por caminos: falla la conexidad local

**Prácticas**

- En Python, aproxima por bisección un punto fijo de una función continua f: [0, 1] → [0, 1] aplicando el valor intermedio a f(x) − x. Qué observar: que siempre hay un cambio de signo, y que en dos dimensiones el argumento ya no sirve (el teorema de Brouwer necesita otras herramientas)

**La idea clave:** Lo conexo se conserva por funciones continuas: si una función continua toma dos valores, toma todos los de en medio.

### 08. Espacios compactos y el teorema de Tijonov

La compacidad sin métrica, sus propiedades, el producto de compactos y la compactificación por un punto.

- Compacidad por cubrimientos y por la propiedad de la intersección finita
- Cerrado en compacto es compacto; compacto en Hausdorff es cerrado
- Una biyección continua de un compacto en un Hausdorff es un homeomorfismo
- El lema del tubo y el producto de dos compactos
- El teorema de Tijonov: el enunciado general y por qué necesita el axioma de elección
- Compacidad local y la compactificación de Alexandroff: la esfera como el plano más un punto

**Laboratorios**

- La proyección estereográfica: mueve un punto en el plano y mira dónde cae en la esfera, y qué le pasa al llevarlo al infinito
- El lema del tubo: un abierto que contiene a una fibra {x} × K y el tubo que cabe dentro
- Intersección finita: elige una familia de cerrados encajados en [0, 1] o en (0, 1) y mira si su intersección queda vacía; en (0, 1) la familia (0, 1/n] lo consigue y muestra que el espacio no es compacto
- Biyección continua que no es homeomorfismo: enrolla [0, 2π) sobre el círculo con t ↦ (cos t, sen t) y mira la vecindad de 0 cuya imagen no es abierta; usa el compacto [0, 2π] con los extremos pegados y mira que el problema desaparece

**Prácticas**

- En Python, implementa la proyección estereográfica y su inversa y grafica la imagen de una cuadrícula del plano sobre la esfera. Qué observar: que las rectas se vuelven circunferencias que pasan por el polo norte, el punto que se añade al compactificar

**La idea clave:** Compacto en Hausdorff es la combinación que hace todo fácil: cerrado, normal y con inversas continuas gratis.

## Parte 4 · Estructuras sobre la topología

La topología se combina con el álgebra y con el análisis: grupos que son espacios y espacios cuyos puntos son funciones.

### 09. Grupos topológicos

Grupos donde operar es continuo: los números, el círculo y las matrices, con sus subgrupos cerrados y sus componentes.

- Lo mínimo de grupos para este capítulo (la teoría completa está en Álgebra abstracta)
- Definición y ejemplos: (R, +), el círculo S¹, GL(n, R), O(n) y SO(n)
- Las traslaciones son homeomorfismos: basta mirar cerca del neutro
- Subgrupos abiertos y subgrupos cerrados
- La componente conexa del neutro es un subgrupo normal
- Compacidad y conexidad: O(n) es compacto con dos componentes y SO(n) es conexo
- El cociente de un grupo topológico por un subgrupo cerrado

**Laboratorios**

- Rotaciones del plano como puntos del círculo: compón dos y mira cómo se suman los ángulos
- GL(2, R) partido en dos por el signo del determinante: mueve una matriz y mira que no puedes cruzar de un lado al otro sin pasar por det = 0
- Basta mirar cerca del neutro: dibuja una vecindad de la identidad en el círculo o en GL(2, R) y mira cómo las traslaciones la llevan a una vecindad de cada punto del grupo
- Subgrupos de la recta: elige a y b y mira el subgrupo aZ + bZ; si a/b es racional sale discreto y cerrado, y si es irracional sus puntos llenan la recta
- El cociente R/Z: enrolla la recta sobre el círculo y mira cada clase como una fila de puntos separados por enteros que caen en el mismo lugar

**Prácticas**

- Con NumPy, genera matrices ortogonales 3×3 al azar (con `scipy.stats.ortho_group`) y cuenta cuántas tienen determinante 1 y cuántas −1. Qué observar: que salen mitad y mitad, las dos componentes de O(3), y que ninguna tiene otro determinante

**La idea clave:** En un grupo topológico todos los puntos se ven iguales: lo que pasa cerca del neutro pasa en todas partes.

### 10. Espacios de funciones y el teorema de aproximación de Weierstrass

Funciones como puntos de un espacio: convergencia puntual y uniforme, C[a, b] completo y los polinomios que aproximan a cualquier continua.

- Convergencia puntual y convergencia uniforme: la topología importa (las series de funciones están en Sucesiones y series)
- La métrica del supremo y la completitud de C[a, b]
- La topología de la convergencia puntual como topología producto
- El teorema de aproximación de Weierstrass: los polinomios son densos en C[a, b] (la demostración con los polinomios de Bernstein está en Sucesiones y series)
- La topología compacto-abierta, en una sección
- Lo que sigue: Arzelà-Ascoli, Stone-Weierstrass y el teorema de Baire están en Análisis funcional

**Laboratorios**

- Densidad en C[a, b]: dibuja una función continua con el dedo, achica el radio ε de su bola en la métrica del supremo y mira que siempre cabe un polinomio dentro
- La sucesión xⁿ en [0, 1]: converge puntualmente a una función discontinua; mira la franja del supremo que nunca se cierra
- La convergencia puntual como producto: elige finitos puntos x₁, …, xₖ y mira el abierto básico, una franja solo sobre esos puntos, y las funciones muy distintas que caben dentro
- Puntual o uniforme: para xⁿ en [0, 1/2], n·x·e^(−nx) y sen(x/n), predice el tipo de convergencia y luego mira la franja del supremo cerrarse o no

**Prácticas**

- Con NumPy, ajusta a |x − 1/2| en [0, 1] polinomios de grado n con `numpy.polynomial.Chebyshev.fit` y mide su distancia del supremo para n = 5, 20 y 80; repite con sen x en [0, 100]. Qué observar: que en [0, 1] la distancia baja hacia cero, como dice la densidad, y que con sen x en [0, 100] los grados 5 y 20 no bajan del error 1 y el 80 ya la copia: cuanto más largo el intervalo, más grado hace falta, y en ℝ entero ningún polinomio no constante queda a distancia finita de sen x

**La idea clave:** Las funciones también son puntos: con la métrica del supremo, C[a, b] es un espacio completo donde los polinomios son densos.

---

# Distancias: Rⁿ y los espacios métricos

*Entre dos esquinas de una ciudad hay varias distancias: la del pájaro que vuela en línea recta, la del taxi que sigue las calles y la del rey de ajedrez que avanza en diagonal. Las tres cumplen las mismas tres reglas. Este capítulo toma esas reglas como definición de **espacio métrico** y, con solo ellas, define bolas, abiertos, cerrados, interior, clausura, frontera y densos. Aparecen los primeros habitantes del zoológico de espacios: los racionales, la métrica discreta y la distancia de Hamming.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html.

El material de Matemática está en proceso de curado: puede tener errores.

Para un topólogo, una taza y una rosquilla son el mismo objeto: importa qué puntos están cerca de qué puntos, no la forma exacta. Este curso llega a esa idea en el [cap. 4](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html), donde se olvidan las distancias y quedan solo los conjuntos abiertos. Antes hace falta un modelo donde todo se pueda dibujar: el plano, el espacio y, en general, $\mathbb R^n$ con sus distancias.

El curso supone lo que ya viste en [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html): los abiertos y cerrados de la recta ([cap. 3](https://aaramirez.github.io/mate-analisis-real/03-abiertos-y-cerrados.html)) y la continuidad con $\varepsilon$ y $\delta$. Y lo de [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html), con las bolas de $\mathbb R^n$ euclídeo. Aquí se cambia la distancia y se mira qué sobrevive.

## Rⁿ como espacio métrico: la distancia euclídea, la del taxista y la del máximo

> **Imagínalo así.** Piensa en una ciudad de calles en cuadrícula. Un pájaro va de una esquina a otra en línea recta. Un taxi tiene que seguir las calles: suma lo que avanza hacia el este y lo que avanza hacia el norte. Y un rey de ajedrez, que en cada jugada se mueve una casilla en cualquier dirección, incluida la diagonal, necesita tantas jugadas como la mayor de las dos diferencias. Tres maneras honestas de medir, con tres números distintos.

Los puntos de $\mathbb R^n$ son listas $x=(x_1,\dots,x_n)$. Las tres distancias de la analogía son estas.

$$
d_2(x,y)=\Bigl(\sum_{i=1}^n (x_i-y_i)^2\Bigr)^{1/2},\qquad
d_1(x,y)=\sum_{i=1}^n |x_i-y_i|,\qquad
d_\infty(x,y)=\max_{1\le i\le n}|x_i-y_i|.\tag{1.1}
$$

La primera es la **distancia euclídea** (*Euclidean distance*), la del teorema de Pitágoras. La segunda es la **distancia del taxista** (*taxicab* o *Manhattan distance*). La tercera es la **distancia del máximo** (*maximum* o *Chebyshev distance*).

**Ejemplo 1.1** (tres distancias entre dos esquinas). Entre $x=(0,0)$ e $y=(3,4)$ en el plano: $d_2(x,y)=\sqrt{9+16}=5$, $d_1(x,y)=3+4=7$ y $d_\infty(x,y)=\max(3,4)=4$. El pájaro recorre 5 cuadras, el taxi 7 y el rey necesita 4 jugadas: 3 en diagonal y 1 hacia el norte.

*Diagrama: **Tres distancias entre las mismas dos esquinas.** La cuadrícula de calles con $x=(0,0)$ abajo a la izquierda e $y=(3,4)$ arriba. En azul, el segmento recto del pájaro, de largo $d_2=5$. En naranja, un recorrido del taxi por las calles, de largo $d_1=7$ (cualquier recorrido que solo avance hacia el este y hacia el norte mide lo mismo). En verde, las jugadas del rey: tres diagonales y una vertical, $d_\infty=4$.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#01-diagrama-1))

Las tres son casos de una familia. Para $1\le p<\infty$, la **distancia $p$** (*p-distance* o distancia de Minkowski) es

$$
d_p(x,y)=\Bigl(\sum_{i=1}^n |x_i-y_i|^p\Bigr)^{1/p}.\tag{1.2}
$$

Con $p=1$ es la del taxista y con $p=2$ la euclídea. La del máximo es el caso límite.

**Proposición 1.2** (la distancia del máximo es el límite de las distancias p). Para $x,y\in\mathbb R^n$ fijos, $d_p(x,y)\to d_\infty(x,y)$ cuando $p\to\infty$.

La idea: el término más grande de la suma manda, y los otros $n-1$ a lo sumo la multiplican por $n$, que al sacar la raíz $p$-ésima se vuelve $n^{1/p}\to1$.

**Demostración · [Proposición 1.2](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#top01-p-infinito).** Sea $M=d_\infty(x,y)=\max_i|x_i-y_i|$. La suma $\sum_i|x_i-y_i|^p$ contiene el término $M^p$ y cada uno de sus $n$ términos es a lo sumo $M^p$, así que

$$
M^p\le\sum_{i=1}^n|x_i-y_i|^p\le nM^p,\qquad\text{y}\qquad M\le d_p(x,y)\le n^{1/p}M.
$$

Como $n^{1/p}=e^{(\ln n)/p}\to1$, el teorema del sándwich da $d_p(x,y)\to M$. $\blacksquare$

∎

Cada distancia dibuja su propia «bola»: los puntos a distancia menor que 1 del origen. Con $d_1$ es un rombo, con $d_2$ un círculo y con $d_\infty$ un cuadrado. El laboratorio deja mover $p$ y ver la transición.

> **Laboratorio interactivo: La bola unitaria de la métrica p: mueve p de 1 a ∞ y mira cómo el rombo se infla hasta el cuadrado pasando por el círculo**
>
> Mueve $p$ con el deslizador o con los botones. La curva gruesa es la esfera unitaria $\{v:\ d_p(0,v)=1\}$ y el relleno, la bola abierta. Las tres curvas finas de referencia son el rombo de $d_1$, el círculo de $d_2$ y el cuadrado de $d_\infty$. Arrastra el punto $v$ y la lectura da su distancia al origen en las cuatro métricas, el área de la bola y el punto donde la esfera corta la diagonal, $(2^{-1/p},\,2^{-1/p})$. Prueba también $p<1$: la figura deja de ser convexa y la lectura muestra por qué eso ya no es una distancia.
>
> Arrastra el punto v (o toca el plano para llevarlo ahí). El deslizador recorre p = 0,5; 0,6; …; 1; 1,25; 1,5; 2; 2,5; 3; 4; 5; 6; 8; 10; 16 y ∞.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#01-lab-1

*Diagrama: **Las bolas unitarias de $d_1$, $d_2$, $d_3$ y $d_\infty$, encajadas.** Cuatro curvas alrededor del origen: el rombo de $d_1$ (vértices en $(\pm1,0)$ y $(0,\pm1)$), el círculo de $d_2$, la curva de $d_3$ y el cuadrado de $d_\infty$. Cada una contiene a la anterior: si $p<q$, entonces $d_q\le d_p$, y una distancia más chica deja entrar más puntos a la bola. Sobre la diagonal, los cortes $2^{-1}$, $2^{-1/2}$, $2^{-1/3}$ y $1$ marcan cuánto se infla la bola.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#01-diagrama-2))

## La definición de métrica y sus ejemplos: la discreta, la de las funciones acotadas, la de Hamming

Las tres distancias de $\mathbb R^n$ comparten tres propiedades, y esas tres propiedades son todo lo que se usa en el resto del capítulo. Por eso se toman como definición.

**Definición 1.3** (métrica y espacio métrico). Una **métrica** o **distancia** (*metric*) en un conjunto $X$ es una función $d:X\times X\to[0,\infty)$ tal que, para todos $x,y,z\in X$:

- (M1) $d(x,y)=0$ si y solo si $x=y$;
- (M2) $d(x,y)=d(y,x)$ (**simetría**, *symmetry*);
- (M3) $d(x,z)\le d(x,y)+d(y,z)$ (**desigualdad triangular**, *triangle inequality*).

El par $(X,d)$ es un **espacio métrico** (*metric space*).

La desigualdad triangular dice que desviarse por $y$ nunca acorta el camino. Que $d\ge0$ no hace falta pedirlo: de (M1), (M3) y (M2), $0=d(x,x)\le d(x,y)+d(y,x)=2\,d(x,y)$.

**Ejemplo 1.4** (el cuadrado de la distancia no es una distancia). En $\mathbb R$, la función $e(x,y)=(x-y)^2$ cumple (M1) y (M2), pero no (M3): $e(0,2)=4$ y $e(0,1)+e(1,2)=2$. Un salto grande cuesta más que dos medianos.

**Proposición 1.5** (d₁ y d∞ son métricas). $d_1$ y $d_\infty$ son métricas en $\mathbb R^n$.

**Demostración · [Proposición 1.5](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#top01-d1-dinf).** (M1) y (M2) son inmediatas. Para (M3), en cada coordenada $|x_i-z_i|\le|x_i-y_i|+|y_i-z_i|$; sumando en $i$ sale la de $d_1$. Para $d_\infty$, cada término de la derecha es a lo sumo el máximo: $|x_i-z_i|\le d_\infty(x,y)+d_\infty(y,z)$ para todo $i$, y entonces también el máximo de la izquierda. $\blacksquare$

∎

Para $d_2$, (M3) sale de Cauchy-Schwarz, en la última sección ([Teorema 1.35](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#top01-cs)). Para $d_p$ es la **desigualdad de Minkowski** (*Minkowski inequality*), demostrada en [Teoría de la medida, cap. 8](https://aaramirez.github.io/medida/08-espacios-lp.html); aquí se usa sin demostración.

Un subconjunto de un espacio métrico hereda la distancia, y con ella es otro espacio métrico.

**Definición 1.6** (subespacio métrico). Si $(X,d)$ es un espacio métrico y $A\subseteq X$, la restricción de $d$ a $A\times A$ es una métrica en $A$. Con ella, $A$ es un **subespacio** (*subspace*) de $X$.

Así nace el primer habitante del zoológico.

**Observación 1.7** (Zoológico de espacios, cap. 1: ℚ dentro de ℝ). El conjunto $\mathbb Q$ de los racionales, con la distancia usual $|x-y|$, es un subespacio de $\mathbb R$. Le falta $\sqrt2$, y no lo sabe: la métrica solo compara racionales. En este capítulo ilustra la **densidad**: en toda bola de $\mathbb R$ hay racionales. Vuelve en el [cap. 2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html) como el ejemplo de espacio no completo, en el [cap. 3](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html) con $\mathbb Q\cap[0,1]$, totalmente acotado y no compacto, y en el [cap. 7](https://aaramirez.github.io/mate-topologia/07-conexidad.html) como espacio totalmente disconexo.

Los tres ejemplos que siguen ya no son subconjuntos de $\mathbb R^n$ con la distancia usual, y cada uno rompe alguna intuición.

**Ejemplo 1.8** (la métrica discreta). En cualquier conjunto $X$, la **métrica discreta** (*discrete metric*) es

$$
d(x,y)=\begin{cases}0 & \text{si } x=y,\\ 1 & \text{si } x\neq y.\end{cases}
$$

(M1) y (M2) son claras. Para (M3): si $x=z$, la izquierda vale $0$. Si $x\ne z$, la izquierda vale $1$, y $y$ no puede ser igual a $x$ y a $z$ a la vez, así que alguno de los términos de la derecha vale $1$.

**Observación 1.9** (Zoológico de espacios, cap. 1: la métrica discreta). En la métrica discreta, todo punto está a distancia 1 de todos los demás. Las bolas de radio $r\le1$ tienen un solo punto, y las de radio $r>1$ son todo el espacio. Aquí ilustra que $B[x,r]$ puede no ser la clausura de $B(x,r)$, y que la discreta en $\mathbb R$ **no es equivalente** a la usual. Vuelve en el [cap. 3](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html), donde un discreto infinito es cerrado y acotado sin ser compacto, y en el [cap. 4](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html) como la topología discreta.

**Ejemplo 1.10** (la métrica del supremo en las funciones acotadas). Sea $B(X)$ el conjunto de las funciones $f:X\to\mathbb R$ **acotadas** (*bounded*): existe $M$ con $|f(t)|\le M$ para todo $t$. La **métrica del supremo** (*supremum metric*) es

$$
d_\infty(f,g)=\sup_{t\in X}|f(t)-g(t)|.\tag{1.3}
$$

El supremo es finito porque $|f-g|\le|f|+|g|$. (M1) y (M2) son claras; para (M3), $|f(t)-h(t)|\le d_\infty(f,g)+d_\infty(g,h)$ en cada $t$, y la cota pasa al supremo. Cuando $X=\{1,\dots,n\}$, una función es una lista de $n$ números y esta es la $d_\infty$ de $\mathbb R^n$: por eso comparten el nombre.

En $B(X)$ cada punto es una función, y $d_\infty(f,g)<r$ dice que la gráfica de $g$ cabe en la franja de ancho $r$ alrededor de la de $f$. El subespacio $C[a,b]$ de las funciones continuas en $[a,b]$, con esta métrica, es el protagonista del [cap. 10](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html), donde se demuestra que es completo.

*Diagrama: **Una bola en el espacio de funciones.** La gráfica de $f(t)=\operatorname{sen}t$ en $[0,2\pi]$ y la franja de alto $r=0{,}4$ por encima y por debajo. La función $g$, en verde, cabe entera en la franja: está en la bola $B(f,0{,}4)$. La función $h$, en naranja, se sale cerca de $t=\pi$ por un pico angosto: su distancia del supremo a $f$ es la altura de ese pico, aunque en casi todo el intervalo esté pegada a $f$.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#01-diagrama-3))

**Ejemplo 1.11** (la distancia de Hamming). En el conjunto $\{0,1\}^n$ de las palabras de $n$ bits, la **distancia de Hamming** (*Hamming distance*) $d_H(x,y)$ es el número de posiciones en que $x$ e $y$ difieren. Por ejemplo, $d_H(10110,\,11100)=2$. (M1) y (M2) son claras. Para (M3): si $x_i\ne z_i$, entonces $x_i\ne y_i$ o $y_i\ne z_i$, así que cada posición que cuenta a la izquierda cuenta al menos una vez a la derecha.

**Observación 1.12** (Zoológico de espacios, cap. 1: Hamming). Con la distancia de Hamming, $\{0,1\}^3$ son los 8 vértices de un cubo y la distancia entre dos palabras es el número de aristas del camino más corto entre ellas. La bola cerrada de radio 1 alrededor de $000$ tiene 4 palabras: $000$, $100$, $010$ y $001$. Ilustra un espacio finito donde las bolas se cuentan, y la idea de los códigos que corrigen errores: si las palabras válidas distan al menos 3 entre sí, sus bolas de radio 1 no se tocan, y una palabra con un bit cambiado cae en la bola de una sola válida.

*Diagrama: **El cubo de Hamming $\{0,1\}^3$.** Los ocho vértices con sus palabras, de $000$ a $111$, unidos por las aristas que cambian un solo bit. En verde, la bola cerrada $B[000,1]$: el vértice $000$ y sus tres vecinos. En naranja, la esfera $S(000,2)$: $110$, $101$ y $011$. El vértice opuesto, $111$, está a distancia 3, el diámetro del cubo.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#01-diagrama-4))

## Bolas, esferas, diámetro y distancia entre conjuntos

Con una distancia se pueden definir las piezas con las que se arma todo lo demás.

**Definición 1.13** (bola abierta, bola cerrada y esfera). Sea $(X,d)$ un espacio métrico, $x\in X$ y $r>0$. La **bola abierta** (*open ball*), la **bola cerrada** (*closed ball*) y la **esfera** (*sphere*) de centro $x$ y radio $r$ son

$$
B(x,r)=\{y:\ d(x,y)<r\},\qquad B[x,r]=\{y:\ d(x,y)\le r\},\qquad S(x,r)=\{y:\ d(x,y)=r\}.
$$

En $\mathbb R$ con la distancia usual, $B(x,r)$ es el intervalo $(x-r,\,x+r)$, el **entorno** del curso de Análisis real. En el plano, la forma depende de la métrica; en otros espacios, las bolas son más raras.

**Ejemplo 1.14** (bolas en la discreta y en el espacio de funciones). (a) En la métrica discreta, $B(x,r)=\{x\}$ si $r\le1$ y $B(x,r)=X$ si $r>1$. La bola cerrada de radio 1 es $B[x,1]=X$ y la esfera $S(x,1)$ es $X\setminus\{x\}$.

(b) En $B([0,1])$, la bola $B(0,1)$ alrededor de la función nula contiene a las funciones con $\sup|f|<1$. La función $f(t)=t$ no está en ella ($\sup|f|=1$), aunque $|f(t)|<1$ en cada $t<1$.

Dos números más miden conjuntos enteros.

**Definición 1.15** (diámetro y distancia a un conjunto). Sea $A\subseteq X$ no vacío. El **diámetro** (*diameter*) de $A$ es $\operatorname{diam}A=\sup\{d(x,y):\ x,y\in A\}$, y $A$ es **acotado** (*bounded*) si su diámetro es finito. La **distancia de un punto a un conjunto** es $d(x,A)=\inf\{d(x,a):\ a\in A\}$, y la **distancia entre dos conjuntos** no vacíos es $d(A,B)=\inf\{d(a,b):\ a\in A,\ b\in B\}$.

En la métrica discreta todo conjunto con dos puntos o más tiene diámetro 1, así que **todo** conjunto es acotado, incluso uno infinito. En el cubo de Hamming, $\operatorname{diam}\{0,1\}^3=3$.

Un ínfimo puede no alcanzarse: la rama de hipérbola $A=\{(x,1/x):\ x>0\}$ y el semieje $B=\{(x,0):\ x>0\}$ no se tocan, y sin embargo $d(A,B)=0$, porque $(x,1/x)$ dista $1/x$ de $(x,0)$.

La función $x\mapsto d(x,A)$ no cambia más rápido que la distancia. Vuelve en el [cap. 2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html), donde se le llama Lipschitz, y en el [cap. 6](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html), para separar cerrados.

**Proposición 1.16** (la distancia a un conjunto cambia despacio). Para todo $A\ne\varnothing$ y todos $x,y\in X$, $|d(x,A)-d(y,A)|\le d(x,y)$.

**Demostración · [Proposición 1.16](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#top01-dist-lip).** Para cada $a\in A$, la desigualdad triangular da $d(x,A)\le d(x,a)\le d(x,y)+d(y,a)$. Así $d(x,A)-d(x,y)$ es una cota inferior de los números $d(y,a)$, y por lo tanto es menor o igual que su ínfimo: $d(x,A)-d(x,y)\le d(y,A)$. Intercambiando $x$ e $y$ sale la otra desigualdad, y juntas dan la del enunciado. $\blacksquare$

∎

## Abiertos, vecindades y cerrados; interior, clausura y frontera

> **Imagínalo así.** Una persona parada en medio de una habitación puede dar un paso corto en cualquier dirección sin salir de ella. Una persona parada justo en el marco de la puerta no: cualquier paso hacia afuera la deja en el pasillo. Los puntos del primer tipo son interiores. Un conjunto abierto es una habitación sin marco de puerta: todos sus puntos tienen espacio para moverse.

**Definición 1.17** (conjunto abierto y vecindad). Un conjunto $U\subseteq X$ es **abierto** (*open*) si para cada $x\in U$ existe $r>0$ con $B(x,r)\subseteq U$. Una **vecindad** (*neighborhood*) de $x$ es un conjunto que contiene algún abierto que contiene a $x$; por ejemplo, cualquier bola $B(x,r)$.

El radio puede depender del punto: cerca del borde, más chico. Y el nombre «bola abierta» cumple lo que promete.

**Proposición 1.18** (las bolas abiertas son abiertas). En todo espacio métrico, $B(x,r)$ es un conjunto abierto.

La idea: un punto $y$ de la bola está a distancia $d(x,y)<r$ del centro, y le queda un margen $r-d(x,y)$ hasta el borde.

**Demostración · [Proposición 1.18](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#top01-bola-abierta).** Sea $y\in B(x,r)$ y $s=r-d(x,y)>0$. Si $z\in B(y,s)$, la desigualdad triangular da $d(x,z)\le d(x,y)+d(y,z)<d(x,y)+s=r$, así que $z\in B(x,r)$. Luego $B(y,s)\subseteq B(x,r)$. $\blacksquare$

∎

*Diagrama: **Por qué una bola abierta es abierta.** Un disco $B(x,r)$ con su borde punteado, un punto $y$ adentro y el segmento de $x$ a $y$, de largo $d(x,y)$. Alrededor de $y$, un disco más chico de radio $s=r-d(x,y)$, que toca el borde por dentro en un solo punto. Un punto $z$ del disco chico y la cadena de la desigualdad triangular: $d(x,z)\le d(x,y)+d(y,z)<d(x,y)+s=r$. A la derecha, la misma figura con la métrica $d_\infty$: los discos son cuadrados y el argumento no cambia, porque solo usa (M3).* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#01-diagrama-5))

**Teorema 1.19** (las propiedades de los abiertos). En un espacio métrico $(X,d)$:

(a) $\varnothing$ y $X$ son abiertos;

(b) la unión de cualquier familia de abiertos es abierta;

(c) la intersección de una cantidad finita de abiertos es abierta.

**Demostración · [Teorema 1.19](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#top01-abiertos).** (a) $\varnothing$ no tiene puntos que revisar, y para $X$ cualquier radio sirve.

(b) Si $x\in\bigcup_iU_i$, entonces $x\in U_j$ para algún $j$, y una bola $B(x,r)\subseteq U_j$ está también en la unión.

(c) Si $x\in U_1\cap\dots\cap U_m$, cada $U_k$ da un $r_k>0$ con $B(x,r_k)\subseteq U_k$. Con $r=\min(r_1,\dots,r_m)>0$, la bola $B(x,r)$ está dentro de todas. $\blacksquare$

∎

En (c), «finita» hace falta: en $\mathbb R^2$, las bolas $B(0,1/n)$ son abiertas y su intersección es $\{0\}$, que no lo es. Estas tres propiedades son exactamente los axiomas que el [cap. 4](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html) toma como definición de topología.

**Definición 1.20** (conjunto cerrado). Un conjunto $F\subseteq X$ es **cerrado** (*closed*) si su complemento $X\setminus F$ es abierto.

Por las leyes de De Morgan, el [Teorema 1.19](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#top01-abiertos) se traduce a los cerrados: $\varnothing$ y $X$ son cerrados, las intersecciones de cualquier familia de cerrados son cerradas, y las uniones finitas también. «Cerrado» no es lo contrario de «abierto»: $\varnothing$ y $X$ son las dos cosas, y $[0,1)$ no es ninguna.

**Ejemplo 1.21** (bolas cerradas, esferas y puntos). (a) $B[x,r]$ es cerrada. Si $d(x,y)>r$, la bola $B(y,\,d(x,y)-r)$ no toca a $B[x,r]$: si $z$ estuviera en las dos, $d(x,y)\le d(x,z)+d(z,y)<r+(d(x,y)-r)$, absurdo. Así el complemento es abierto.

(b) $S(x,r)=B[x,r]\cap(X\setminus B(x,r))$ es cerrada.

(c) Un punto $\{x\}$ es cerrado: cada $y\ne x$ tiene la bola $B(y,d(x,y))$, que no contiene a $x$, así que el complemento es abierto. Y todo conjunto finito es cerrado.

(d) En la métrica discreta, cada $\{x\}=B(x,1)$ es abierto, y todo conjunto es unión de sus puntos: **todo conjunto es abierto y cerrado**.

Cada conjunto $A$ reparte los puntos del espacio según lo que ven sus bolas.

**Definición 1.22** (interior, clausura, frontera y puntos de acumulación). Sea $A\subseteq X$.

- El **interior** (*interior*) $A^\circ$ es el conjunto de los $x$ con alguna bola $B(x,r)\subseteq A$.
- La **clausura** (*closure*) $\overline A$ es el conjunto de los $x$ tales que toda bola $B(x,r)$ corta a $A$.
- La **frontera** (*boundary*) $\partial A$ es el conjunto de los $x$ tales que toda bola $B(x,r)$ corta a $A$ y a $X\setminus A$.
- Un **punto de acumulación** (*accumulation point*) de $A$ es un $x$ tal que toda bola $B(x,r)$ contiene algún punto de $A$ distinto de $x$; forman el **derivado** $A'$. Un punto de $A$ que no es de acumulación es **aislado** (*isolated*).

El **exterior** (*exterior*) es el interior del complemento.

Cada punto cae en una sola de tres zonas: interior, exterior o frontera. La clausura es el interior junto con la frontera, y también $A\cup A'$.

**Proposición 1.23** (el interior es el mayor abierto y la clausura el menor cerrado). Para todo $A\subseteq X$:

(a) $A^\circ$ es abierto, $A^\circ\subseteq A$, y todo abierto $U\subseteq A$ cumple $U\subseteq A^\circ$;

(b) $X\setminus\overline A=(X\setminus A)^\circ$; en consecuencia $\overline A$ es cerrado, $A\subseteq\overline A$, y todo cerrado $F\supseteq A$ cumple $\overline A\subseteq F$;

(c) $\partial A=\overline A\setminus A^\circ$, y es cerrado.

La idea: si una bola cabe en $A$, cada punto de ella tiene una bola más chica dentro, como en la [Proposición 1.18](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#top01-bola-abierta); la clausura es el complemento del interior del complemento.

**Demostración · [Proposición 1.23](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#top01-int-clau-prop).** (a) Si $x\in A^\circ$, hay $B(x,r)\subseteq A$. Por la [Proposición 1.18](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#top01-bola-abierta), cada $y\in B(x,r)$ tiene una bola $B(y,s)\subseteq B(x,r)\subseteq A$, así que $y\in A^\circ$. Luego $B(x,r)\subseteq A^\circ$, y $A^\circ$ es abierto. Como $x\in B(x,r)$, $A^\circ\subseteq A$. Si $U\subseteq A$ es abierto y $x\in U$, alguna $B(x,r)\subseteq U\subseteq A$, y $x\in A^\circ$.

(b) $x\notin\overline A$ quiere decir que alguna bola $B(x,r)$ no corta a $A$, es decir, que $B(x,r)\subseteq X\setminus A$: eso es $x\in(X\setminus A)^\circ$. Por (a), ese conjunto es abierto, así que $\overline A$ es cerrado. Cada $a\in A$ está en todas sus bolas, así que $A\subseteq\overline A$. Si $F\supseteq A$ es cerrado, $X\setminus F$ es un abierto contenido en $X\setminus A$; por (a), $X\setminus F\subseteq(X\setminus A)^\circ=X\setminus\overline A$, y tomando complementos, $\overline A\subseteq F$.

(c) Un punto de $\overline A$ que no está en $A^\circ$ tiene todas sus bolas cortando a $A$ y ninguna contenida en $A$, así que todas cortan también a $X\setminus A$; y al revés. Luego $\partial A=\overline A\cap(X\setminus A^\circ)$, intersección de dos cerrados. $\blacksquare$

∎

**Ejemplo 1.24** (un conjunto del plano con sus tres zonas). Sea $A\subseteq\mathbb R^2$ formado por el disco abierto de radio 1 centrado en el origen, la mitad superior de su borde, el segmento de $(2,-1)$ a $(2,1)$ y el punto suelto $(3,0)$. Su interior es el disco abierto; su frontera, la circunferencia completa, el segmento y el punto $(3,0)$; su clausura, el disco cerrado, el segmento y el punto. El punto $(3,0)$ es aislado. Y $A$ no es abierto ni cerrado: tiene puntos del borde que no son interiores, y le faltan los del borde inferior.

*Diagrama: **Interior, frontera y exterior de un conjunto del plano.** El conjunto del ejemplo: el disco con la mitad de arriba de su borde en línea continua (pertenece) y la de abajo punteada (no pertenece), el segmento vertical en $x=2$ y el punto suelto $(3,0)$. En verde, el interior: el disco abierto. En naranja, la frontera: la circunferencia completa, el segmento y el punto. Tres bolas de muestra: una dentro del disco (cabe), una centrada en el borde de abajo (toca adentro y afuera, aunque su centro no pertenece) y una alrededor de $(3,0)$ (contiene al punto y a puntos de afuera).* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#01-diagrama-6))

> **Laboratorio interactivo: Dibuja un conjunto en el plano y la página colorea su interior, su frontera y los puntos de su clausura**
>
> Pinta celdas de la cuadrícula arrastrando (o tocando) para armar un conjunto, o carga uno de los ejemplos. La página trabaja con una aproximación: cada celda hace de punto, y su «bola» de radio $r$ son las celdas a distancia del máximo $\le r$. Una celda es interior si su bola cabe en el conjunto, exterior si no lo toca y de frontera si toca las dos cosas. Cambia el radio, cambia la vista entre interior, frontera y clausura, y toca una celda para leer qué ve su bola. Fíjate en las celdas sueltas y en los agujeros de una celda.
>
> Con «Pintar» o «Borrar», arrastra sobre la cuadrícula. Con «Tocar para leer», toca una celda: su bola (las celdas a distancia del máximo ≤ r) se marca con un recuadro y la lectura dice qué ve. Las celdas fuera de la cuadrícula cuentan como afuera del conjunto.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#01-lab-2

Para clasificar un punto a mano, basta seguir las mismas preguntas.

*Diagrama: **Cómo clasificar un punto $x$ respecto de un conjunto $A$.** Un diagrama de flujo. Primera pregunta: ¿hay una bola $B(x,r)$ contenida en $A$? Si sí, $x$ es interior. Si no, segunda pregunta: ¿hay una bola que no toque $A$? Si sí, $x$ es exterior. Si no, $x$ es de frontera, y está en la clausura. Para los puntos de la clausura, una tercera pregunta: ¿alguna bola de $x$ solo contiene a $x$ de entre los puntos de $A$? Si sí, $x$ es aislado (y pertenece a $A$); si no, es punto de acumulación.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#01-diagrama-7))

Una última sorpresa: en $\mathbb R^n$, la clausura de $B(x,r)$ es $B[x,r]$. En la métrica discreta, $B(x,1)=\{x\}$ es cerrada, así que su clausura es $\{x\}$, mientras que $B[x,1]=X$. La bola cerrada contiene siempre a la clausura de la abierta, pero puede ser mucho más grande.

## Métricas equivalentes: mismas bolas a otra escala

> **Imagínalo así.** Un mapa de la ciudad en kilómetros y otro en millas dicen lo mismo sobre qué está cerca de qué: solo cambia la escala. Dos métricas que se controlan una a la otra con constantes fijas son como esos dos mapas. Aunque sus bolas tengan formas distintas, toda bola de una contiene una bola de la otra, y por eso tienen los mismos abiertos.

**Definición 1.25** (métricas equivalentes). Dos métricas $d$ y $d'$ en el mismo conjunto $X$ son **equivalentes** (*equivalent metrics*, también *strongly* o *Lipschitz equivalent*) si existen constantes $c,C>0$ tales que

$$
c\,d(x,y)\le d'(x,y)\le C\,d(x,y)\qquad\text{para todos }x,y\in X.\tag{1.4}
$$

Son **topológicamente equivalentes** (*topologically equivalent*) si tienen los mismos conjuntos abiertos.

**Proposición 1.26** (las equivalentes tienen los mismos abiertos). Si $d$ y $d'$ cumplen [(1.4)](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#eq:top01-equiv), entonces $B_{d'}(x,cr)\subseteq B_d(x,r)\subseteq B_{d'}(x,Cr)$ para todo $x$ y todo $r>0$, y $d$ y $d'$ tienen los mismos abiertos.

**Demostración · [Proposición 1.26](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#top01-equiv-abiertos).** Si $d'(x,y)<cr$, entonces $d(x,y)\le d'(x,y)/c<r$: es la primera inclusión. Si $d(x,y)<r$, entonces $d'(x,y)\le C\,d(x,y)<Cr$: es la segunda. Sea $U$ abierto para $d$ y $x\in U$: hay $B_d(x,r)\subseteq U$, y entonces $B_{d'}(x,cr)\subseteq U$, así que $U$ es abierto para $d'$. Con los papeles cambiados (de [(1.4)](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#eq:top01-equiv) sale $\tfrac1C d'\le d\le\tfrac1c d'$), todo abierto para $d'$ lo es para $d$. $\blacksquare$

∎

**Teorema 1.27** (las métricas de Rⁿ son equivalentes). En $\mathbb R^n$,

$$
d_\infty\le d_2\le d_1\le n\,d_\infty,\qquad d_2\le\sqrt n\,d_\infty .\tag{1.5}
$$

En particular, $d_1$, $d_2$ y $d_\infty$ son equivalentes, y también lo son todas las $d_p$, porque $d_\infty\le d_p\le n^{1/p}d_\infty$.

**Demostración · [Teorema 1.27](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#top01-rn-equiv).** Sean $a_i=|x_i-y_i|$ y $M=\max_ia_i$. Como la suma de los $a_i^2$ contiene a $M^2$, $d_2\ge M=d_\infty$. Como $\bigl(\sum a_i\bigr)^2=\sum a_i^2+\sum_{i\ne j}a_ia_j\ge\sum a_i^2$, $d_1\ge d_2$. Como cada $a_i\le M$, $d_1=\sum a_i\le nM$ y $d_2=\bigl(\sum a_i^2\bigr)^{1/2}\le(nM^2)^{1/2}=\sqrt n\,M$. La afirmación sobre $d_p$ es la desigualdad de la demostración de la [Proposición 1.2](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#top01-p-infinito). $\blacksquare$

∎

En el plano, [(1.5)](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#eq:top01-cadena) dice que el cuadrado de lado $2r/\sqrt2$ cabe en el disco de radio $r$, que a su vez cabe en el cuadrado de lado $2r$. En $\mathbb R^n$, «abierto» no exige aclarar la métrica. De hecho, **todas** las normas de $\mathbb R^n$ son equivalentes; la demostración usa la compacidad de la esfera unitaria, del [cap. 3](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html).

*Diagrama: **Una bola encajada entre dos copias de la otra.** A la izquierda, el disco euclídeo de radio $r$ con el cuadrado de $d_\infty$ de radio $r/\sqrt2$ adentro (sus esquinas tocan la circunferencia) y el de radio $r$ afuera (sus lados son tangentes). A la derecha, la métrica discreta frente a la usual en la recta: la bola discreta de radio $1/2$ es el punto $\{0\}$, y ningún intervalo $(-s,s)$, por chico que sea, cabe dentro de un punto. Ahí no hay constante $c$ que sirva.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#01-diagrama-8))

No toda pareja de métricas es equivalente.

**Ejemplo 1.28** (la discreta no es equivalente a la usual). En $\mathbb R$, sean $d(x,y)=|x-y|$ y $\delta$ la discreta. El conjunto $\{0\}=B_\delta(0,1)$ es abierto para $\delta$, pero no para $d$: todo intervalo $(-r,r)$ contiene puntos distintos de $0$. Ni siquiera son topológicamente equivalentes: $\delta(x,y)\le C\,|x-y|$ falla para $x$ e $y$ muy cerca.

**Ejemplo 1.29** (mismos abiertos sin ser equivalentes). En $\mathbb R$, sea $d'(x,y)=\min(|x-y|,1)$. Es una métrica (ejercicio 3), y sus bolas de radio $r\le1$ son los intervalos de siempre; como un abierto solo necesita bolas pequeñas, tiene los mismos abiertos que la usual. Pero no hay $c>0$ con $c\,|x-y|\le d'(x,y)$: ser topológicamente equivalentes es más débil.

> **Laboratorio interactivo: Métricas equivalentes lado a lado: elige dos métricas del plano (euclídea, taxista, del máximo o discreta) y mira la bola de una encajada entre dos copias escaladas de la otra; con la discreta la página no encuentra la escala y explica por qué**
>
> Elige la métrica de la bola central y la métrica de comparación, y mueve el radio $r$. La página dibuja la bola $B(x,r)$ de la primera, la mayor bola de la segunda que cabe adentro y la menor que la contiene, con sus radios $a\,r$ y $b\,r$. La lectura da las constantes $a$ y $b$, que no dependen de $r$: son las de [(1.4)](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#eq:top01-equiv). Elige la discreta en cualquiera de los dos lados y mira qué inclusión deja de existir.
>
> El radio va de 0,1 a 3. Las bolas de la discreta tienen un punto (si r ≤ 1) o son todo el plano (si r > 1): pruébalo cruzando r = 1.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#01-lab-3

### Práctica (en la terminal): Las bolas de d₁, d₂, d₃ y d∞ con diez mil puntos al azar

Vas a crear la carpeta de prácticas del curso, `topologia`, con su entorno virtual, y a dibujar las cuatro bolas unitarias con puntos al azar. Necesitas Python 3.10 o más reciente. Todas las prácticas del curso usan esta misma carpeta; estos comandos la crean e instalan NumPy, SciPy y Matplotlib.

```
# Windows
mkdir $HOME\topologia
cd $HOME\topologia
python -m venv .venv
.venv\Scripts\activate
pip install numpy scipy matplotlib

# macOS y Linux
mkdir -p ~/topologia
cd ~/topologia
python3 -m venv .venv
source .venv/bin/activate
pip install numpy scipy matplotlib
```

1. Guarda este programa como `bolas_p.py` dentro de `topologia`.

```
"""Bolas unitarias de las métricas p en el plano, con puntos al azar.

Uso: python bolas_p.py
"""
import numpy as np
import matplotlib.pyplot as plt

rng = np.random.default_rng(2026)
puntos = rng.uniform(-2, 2, size=(10_000, 2))   # 10 000 puntos en [-2, 2]²

def norma(v, p):
    """d_p(0, v) para cada fila de v; p = np.inf es la del máximo."""
    if p == np.inf:
        return np.max(np.abs(v), axis=1)
    return np.sum(np.abs(v) ** p, axis=1) ** (1 / p)

valores_p = [1, 2, 3, np.inf]
fig, ejes = plt.subplots(1, 4, figsize=(14, 3.8))
print("p     puntos en la bola   área estimada")
for eje, p in zip(ejes, valores_p):
    dentro = norma(puntos, p) < 1
    area = dentro.mean() * 16                  # el cuadrado [-2, 2]² mide 16
    print(f"{p!s:5} {dentro.sum():8d}            {area:.3f}")
    eje.scatter(*puntos[~dentro].T, s=1, color="lightgray")
    eje.scatter(*puntos[dentro].T, s=1, color="tab:blue")
    eje.set_title(f"p = {'∞' if p == np.inf else p}")
    eje.set_aspect("equal")

# ¿cada bola contiene a la anterior?
for p, q in zip(valores_p, valores_p[1:]):
    a, b = norma(puntos, p) < 1, norma(puntos, q) < 1
    print(f"bola p={p!s} dentro de bola p={q!s}:", bool(np.all(b[a])))

# constantes de equivalencia con la euclídea: d_inf <= d_2 <= sqrt(2) d_inf
d2, dinf = norma(puntos, 2), norma(puntos, np.inf)
print("min d2/dinf =", round(float(np.min(d2 / dinf)), 4),
      " max d2/dinf =", round(float(np.max(d2 / dinf)), 4), " sqrt(2) =", round(2 ** 0.5, 4))
plt.tight_layout()
plt.savefig("bolas_p.png", dpi=120)
plt.show()
```

2. Ejecútalo con el entorno activado:

```
python bolas_p.py
```

3. Mira la figura `bolas_p.png` y la tabla de la terminal. Si cambias la semilla `2026`, cambian un poco las cuentas.

**Qué observar:** con la semilla 2026 caen 1.236 puntos en la bola de $p=1$, 1.993 en la de $p=2$, 2.232 en la de $p=3$ y 2.535 en la de $p=\infty$, y las áreas estimadas (1,978; 3,189; 3,571 y 4,056) se acercan a las exactas, $2$, $\pi\approx3{,}142$, $3{,}533$ y $4$. Las tres líneas siguientes dicen `True`: cada bola contiene a la anterior, porque $d_q\le d_p$ cuando $p<q$. La última línea da un cociente $d_2/d_\infty$ que va de 1 a $1{,}4142\approx\sqrt2$: todas las bolas están entre dos múltiplos de la euclídea, y eso es lo que hace a las métricas equivalentes.

## Conjuntos densos y espacios separables

Los racionales no llenan la recta, pero están en todas partes. Esa propiedad tiene nombre.

**Definición 1.30** (conjunto denso y espacio separable). Un conjunto $D\subseteq X$ es **denso** (*dense*) si $\overline D=X$, es decir, si toda bola de $X$ contiene algún punto de $D$. Un espacio métrico es **separable** (*separable*) si tiene un subconjunto denso y numerable.

**Proposición 1.31** (ℝⁿ es separable). $\mathbb Q^n$ es denso en $\mathbb R^n$ y es numerable. Por lo tanto $\mathbb R^n$ es separable.

La idea: una bola de $d_\infty$ es un producto de intervalos, y en cada intervalo hay un racional.

**Demostración · [Proposición 1.31](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#top01-rn-separable).** Como las métricas de $\mathbb R^n$ son equivalentes ([Teorema 1.27](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#top01-rn-equiv)), basta probarlo con $d_\infty$. La bola $B_\infty(x,r)$ es el producto $\prod_i(x_i-r,\,x_i+r)$. Por la densidad de $\mathbb Q$ en $\mathbb R$ ([Análisis real, cap. 1](https://aaramirez.github.io/mate-analisis-real/01-completitud.html)), cada intervalo contiene un racional $q_i$, y $q=(q_1,\dots,q_n)\in\mathbb Q^n$ está en la bola. Y $\mathbb Q^n$ es numerable porque un producto finito de conjuntos numerables lo es ([Análisis real, cap. 2](https://aaramirez.github.io/mate-analisis-real/02-numerabilidad.html)). $\blacksquare$

∎

*Diagrama: **Los puntos racionales están en toda bola.** A la izquierda, la cuadrícula de los puntos del plano con coordenadas de denominador hasta 4, cada vez más apretada, y tres bolas de radios distintos, cada una con un punto racional marcado adentro. A la derecha, la contracara: en $B(\mathbb N)$, las sucesiones de ceros y unos están todas a distancia 1 entre sí, y las bolas de radio $1/2$ a su alrededor son disjuntas; como hay una cantidad no numerable, ningún conjunto numerable puede tocarlas todas.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#01-diagrama-9))

No todo espacio es separable, y las dos maneras de fallar son instructivas.

**Ejemplo 1.32** (un discreto no numerable no es separable). Con la métrica discreta, cada punto es la bola $B(x,1)$. Un conjunto denso tiene que cortar a cada una de esas bolas, así que contiene a todos los puntos: el único denso es $X$. Si $X$ no es numerable (por ejemplo, $\mathbb R$ con la discreta), no hay denso numerable.

**Proposición 1.33** (las sucesiones acotadas no forman un espacio separable). El espacio $B(\mathbb N)$ de las sucesiones acotadas, con la métrica del supremo, no es separable.

**Demostración · [Proposición 1.33](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#top01-linf).** Para cada $S\subseteq\mathbb N$, sea $\chi_S$ la sucesión que vale 1 en los índices de $S$ y 0 en los demás. Si $S\ne T$, hay un índice en uno y no en el otro, así que $d_\infty(\chi_S,\chi_T)=1$. Las bolas $B(\chi_S,1/2)$ son entonces disjuntas dos a dos: un punto común estaría a menos de $1/2$ de las dos, y ellas a menos de 1. Si $D$ es denso, contiene un punto en cada una de esas bolas, puntos distintos para bolas distintas, así que $D$ tiene al menos tantos elementos como subconjuntos tiene $\mathbb N$. Por el teorema de Cantor ([Lógica y conjuntos, cap. 9](https://aaramirez.github.io/mate-logica-y-conjuntos/09-cardinalidad.html)) esa cantidad no es numerable. $\blacksquare$

∎

En cambio, $C[a,b]$ con la métrica del supremo sí es separable: los polinomios con coeficientes racionales son densos, por el teorema de aproximación de Weierstrass del [cap. 10](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html). En un espacio métrico, ser separable equivale a tener una base numerable de abiertos ([cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html)).

> **Laboratorio interactivo: Predice y comprueba: la página propone un conjunto (los racionales de (0, 1), una sucesión con su límite, un disco sin el centro); apuesta su interior, su clausura y su frontera, y el zoom te muestra dónde acertaste**
>
> Elige un conjunto y, antes de mirar, apuesta en las tres listas. Pulsa «Comprobar»: cada apuesta se marca como acierto o error, con la razón. Luego elige un punto de prueba y sube el zoom: la bola alrededor del punto se encoge y se ve si sigue tocando el conjunto y su complemento. Con los racionales, el zoom muestra racionales de denominadores cada vez más grandes en cualquier ventana; con la sucesión, que alrededor de $1/3$ la bola termina por contener solo a $1/3$ y puntos de afuera; con el disco, que el centro es de frontera.
>
> Apuesta primero y después comprueba. El zoom divide el radio a la mitad en cada paso: si la bola sigue tocando el conjunto y su complemento con todos los radios, el punto es de frontera.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#01-lab-4

## Espacios euclídeos: la métrica que viene de un producto interno

La distancia euclídea es especial entre las $d_p$: viene de un producto que permite hablar de ángulos.

**Definición 1.34** (producto interno y norma). Un **producto interno** (*inner product*) en un espacio vectorial real $V$ es una función $\langle\cdot,\cdot\rangle:V\times V\to\mathbb R$ simétrica, lineal en cada variable y **definida positiva**: $\langle v,v\rangle>0$ si $v\ne0$. Define la **norma** (*norm*) $\|v\|=\sqrt{\langle v,v\rangle}$ y la métrica $d(u,v)=\|u-v\|$. Un espacio vectorial con producto interno se llama **euclídeo** o **prehilbertiano** (*inner product space*).

En $\mathbb R^n$, el producto escalar $\sum_ix_iy_i$ da la norma $\|x\|_2$ y la métrica $d_2$. Falta probar la desigualdad triangular.

**Teorema 1.35** (desigualdad de Cauchy-Schwarz). En un espacio con producto interno, $|\langle u,v\rangle|\le\|u\|\,\|v\|$ para todos $u,v$.

La idea: la norma al cuadrado de $u+tv$ es un polinomio de grado 2 en $t$ que nunca es negativo, así que su discriminante no puede ser positivo.

**Demostración · [Teorema 1.35](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#top01-cs).** Si $v=0$, los dos lados valen $0$. Si no, para todo $t\in\mathbb R$,

$$
0\le\langle u+tv,\,u+tv\rangle=\|u\|^2+2t\langle u,v\rangle+t^2\|v\|^2 .
$$

Un polinomio $at^2+bt+c$ con $a>0$ que nunca es negativo tiene discriminante $b^2-4ac\le0$. Aquí eso es $4\langle u,v\rangle^2-4\|u\|^2\|v\|^2\le0$, que es la desigualdad. $\blacksquare$

∎

**Corolario 1.36** (la norma de un producto interno cumple la desigualdad triangular). $\|u+v\|\le\|u\|+\|v\|$, y por lo tanto $d(u,v)=\|u-v\|$ es una métrica. En particular, $d_2$ es una métrica en $\mathbb R^n$.

**Demostración · [Corolario 1.36](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#top01-triangular-norma).** $\|u+v\|^2=\|u\|^2+2\langle u,v\rangle+\|v\|^2\le\|u\|^2+2\|u\|\|v\|+\|v\|^2=(\|u\|+\|v\|)^2$, por [Teorema 1.35](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#top01-cs). Con $u=x-y$ y $v=y-z$ sale $d(x,z)\le d(x,y)+d(y,z)$; (M1) es que el producto sea definido positivo y (M2) que $\|-v\|=\|v\|$. $\blacksquare$

∎

Las métricas que vienen de una norma son invariantes por traslación y homogéneas, $d(tx,ty)=|t|\,d(x,y)$; la discreta no lo es. Las $d_p$ vienen de normas, pero solo una viene de un producto interno, y hay un criterio que lo decide.

**Proposición 1.37** (la ley del paralelogramo). Si la norma viene de un producto interno, $\|u+v\|^2+\|u-v\|^2=2\|u\|^2+2\|v\|^2$ para todos $u,v$.

**Demostración · [Proposición 1.37](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#top01-paralelogramo).** Al desarrollar, $\|u\pm v\|^2=\|u\|^2\pm2\langle u,v\rangle+\|v\|^2$. Al sumar, los términos con $\langle u,v\rangle$ se cancelan. $\blacksquare$

∎

Con $u=(1,0)$ y $v=(0,1)$ en la norma $\|\cdot\|_1$: $\|u+v\|_1^2+\|u-v\|_1^2=4+4=8$, pero $2\|u\|_1^2+2\|v\|_1^2=4$. Con $\|\cdot\|_\infty$: $1+1=2\ne4$. Ninguna de las dos viene de un producto interno. El recíproco es el teorema de Jordan y von Neumann (1935): si la norma cumple la ley, el producto se recupera con $\langle u,v\rangle=\tfrac14\bigl(\|u+v\|^2-\|u-v\|^2\bigr)$.

*Diagrama: **La ley del paralelogramo separa a $d_2$ de $d_1$.** El paralelogramo de lados $u=(1,0)$ y $v=(0,1)$, un cuadrado, con sus dos diagonales $u+v$ y $u-v$. Debajo, dos cuentas en columnas. Con $d_2$: diagonales al cuadrado $2+2=4$ y lados al cuadrado $2\cdot1+2\cdot1=4$, iguales. Con $d_1$: las diagonales miden 2 cada una y $4+4=8$, frente a $4$ de los lados. La norma del taxista mide las diagonales demasiado largas para venir de un producto interno.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#01-diagrama-10))

Un producto interno trae los ángulos ($\cos\theta=\langle u,v\rangle/\|u\|\|v\|$), la ortogonalidad y las proyecciones. Se desarrollan en [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/07-producto-interno.html), con el método de [Gram-Schmidt](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html) y los [espacios de Hilbert](https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html). En $C[a,b]$, $\langle f,g\rangle=\int_a^bfg$ es un producto interno cuya distancia mide el error cuadrático medio, distinta de la del supremo.

> **En la práctica.** **Las distancias en el software.** `scipy.spatial.distance` trae `minkowski` (con el parámetro `p`), `cityblock` (la del taxista), `euclidean`, `chebyshev` (la del máximo) y `hamming`, que devuelve la **proporción** de posiciones distintas, no su número. En scikit-learn, los $k$ vecinos más cercanos (`KNeighborsClassifier`) reciben la métrica como parámetro: con `p=1` los vecinos cambian, porque cambia la forma de la bola. La **distancia de edición** o de Levenshtein (*edit distance*) cuenta inserciones, borrados y sustituciones, y la usan los correctores ortográficos. En Lean, mathlib define `MetricSpace`, `dist` y `Metric.ball`.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Calcula $d_1$, $d_2$ y $d_\infty$ entre $x=(1,-2,3)$ e $y=(4,2,3)$ en $\mathbb R^3$, y comprueba la cadena [(1.5)](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html#eq:top01-cadena).

**Pista.** Las diferencias son $3$, $4$ y $0$.

**Solución.** $d_1=3+4+0=7$, $d_2=\sqrt{9+16}=5$ y $d_\infty=4$. La cadena: $4\le5\le7\le3\cdot4=12$, y $d_2=5\le\sqrt3\cdot4\approx6{,}93$.

**Ejercicio 1.2** ★☆☆. En $\{0,1\}^4$ con la distancia de Hamming, ¿cuántas palabras tiene la bola cerrada $B[0000,1]$? ¿Y $B[0000,2]$? ¿Cuál es el diámetro del espacio?

**Pista.** Una palabra a distancia $k$ de $0000$ tiene exactamente $k$ unos.

**Solución.** $B[0000,1]$ tiene $1+4=5$ palabras y $B[0000,2]$ tiene $1+4+6=11$ (los coeficientes binomiales $\binom4k$). El diámetro es 4, la distancia de $0000$ a $1111$. En general, $B[x,r]$ en $\{0,1\}^n$ tiene $\sum_{k\le r}\binom nk$ palabras.

**Ejercicio 1.3** ★★☆. Demuestra que si $d$ es una métrica, también lo son $d'=\min(d,1)$ y $d''=d/(1+d)$, y que las tres tienen los mismos abiertos.

**Pista.** Para $d''$, usa que $t\mapsto t/(1+t)$ es creciente y que $\frac{a+b}{1+a+b}\le\frac a{1+a}+\frac b{1+b}$.

**Solución.** (M1) y (M2) son claras. Para $d'$: si $d(x,y)\ge1$ o $d(y,z)\ge1$, la derecha de (M3) vale al menos 1, que es cota de $d'(x,z)$; si no, $d'(x,z)\le d(x,z)\le d(x,y)+d(y,z)=d'(x,y)+d'(y,z)$. Para $d''$: con $\varphi(t)=t/(1+t)$ creciente, $d''(x,z)=\varphi(d(x,z))\le\varphi(a+b)$ con $a=d(x,y)$, $b=d(y,z)$, y $\varphi(a+b)=\frac a{1+a+b}+\frac b{1+a+b}\le\varphi(a)+\varphi(b)$. Los abiertos: $B_{d'}(x,r)=B_d(x,r)$ para $r\le1$, y $B_{d''}(x,r)=B_d\bigl(x,\tfrac r{1-r}\bigr)$ para $r<1$; un abierto solo necesita bolas pequeñas, así que los abiertos coinciden.

**Ejercicio 1.4** ★★☆. En $\mathbb R^2$, calcula el interior, la clausura y la frontera de $A=\{(x,y):\ x\in\mathbb Q,\ 0<y<1\}$.

**Pista.** Toda bola contiene puntos con primera coordenada irracional.

**Solución.** $A^\circ=\varnothing$: toda bola tiene puntos con $x$ irracional, que no están en $A$. $\overline A=\mathbb R\times[0,1]$: si $0\le y\le1$, toda bola de $(x,y)$ contiene puntos con primera coordenada racional y segunda en $(0,1)$; si $y>1$ o $y<0$, una bola chica no corta a $A$. Así $\partial A=\overline A\setminus A^\circ=\mathbb R\times[0,1]$.

**Ejercicio 1.5** ★★☆. Demuestra que $\overline{A\cup B}=\overline A\cup\overline B$, y da un ejemplo en $\mathbb R$ con $\overline{A\cap B}\ne\overline A\cap\overline B$.

**Pista.** Usa que la clausura es el menor cerrado que contiene al conjunto. Para el ejemplo, piensa en $\mathbb Q$ y los irracionales.

**Solución.** $\overline A\cup\overline B$ es cerrado (unión finita de cerrados) y contiene a $A\cup B$, así que contiene a $\overline{A\cup B}$. Y como $A\subseteq A\cup B$, $\overline A\subseteq\overline{A\cup B}$; lo mismo con $B$. Para la intersección: $A=\mathbb Q$ y $B=\mathbb R\setminus\mathbb Q$ tienen $A\cap B=\varnothing$, con clausura vacía, pero $\overline A\cap\overline B=\mathbb R$.

**Ejercicio 1.6** ★★☆. Demuestra que $d(x,A)=0$ si y solo si $x\in\overline A$.

**Pista.** $d(x,A)<r$ quiere decir que hay un $a\in A$ con $d(x,a)<r$.

**Solución.** $d(x,A)=0$ si y solo si para cada $r>0$ hay $a\in A$ con $d(x,a)<r$ (por la definición de ínfimo), es decir, si y solo si toda bola $B(x,r)$ corta a $A$. Eso es $x\in\overline A$.

**Ejercicio 1.7** ★★★. Demuestra que en un espacio con una norma (por ejemplo, $\mathbb R^n$ con cualquier $d_p$) la clausura de $B(x,r)$ es $B[x,r]$, y que esto falla en la métrica discreta.

**Pista.** Si $\|y-x\|=r$, los puntos $x+t(y-x)$ con $t<1$ están en la bola abierta y se acercan a $y$.

**Solución.** $B[x,r]$ es cerrada y contiene a $B(x,r)$, así que $\overline{B(x,r)}\subseteq B[x,r]$. Si $\|y-x\|=r$, sea $z_t=x+t(y-x)$ con $0<t<1$: $\|z_t-x\|=tr<r$ y $\|z_t-y\|=(1-t)r$, que se hace tan chico como se quiera. Así toda bola de $y$ corta a $B(x,r)$, y $y\in\overline{B(x,r)}$. En la discreta, $B(x,1)=\{x\}$ es cerrada y $B[x,1]=X$.

**Ejercicio 1.8** ★★★. Demuestra que un subespacio de un espacio métrico separable es separable. (Cuidado: el denso del espacio puede no tener ningún punto en el subespacio.)

**Pista.** Sea $D=\{d_1,d_2,\dots\}$ denso en $X$. Para cada par $(n,k)$ con $B(d_n,1/k)\cap A\ne\varnothing$, elige un punto $a_{n,k}$ de esa intersección.

**Solución.** Los $a_{n,k}$ forman un conjunto numerable $E\subseteq A$. Sea $a\in A$ y $r>0$; toma $k$ con $2/k<r$ y $d_n\in D$ con $d(d_n,a)<1/k$. Entonces $a\in B(d_n,1/k)\cap A$, así que $a_{n,k}$ existe, y $d(a,a_{n,k})\le d(a,d_n)+d(d_n,a_{n,k})<2/k<r$. Luego $E$ es denso en $A$. Así, los irracionales son separables.

## Con la IA

### Prompt para la IA: Inventa una métrica y la reviso

```
Proponme cinco funciones $d(x,y)$ en conjuntos distintos (números, palabras, funciones, puntos del plano), algunas que sean métricas y otras que no, sin decirme cuáles. Yo diré cuáles cumplen los axiomas y daré los puntos que rompen el que falla. Corrígeme con un contraejemplo.
```

### Prompt para la IA: Revisa mi demostración de que un conjunto es abierto

```
Te voy a pasar una demostración de que un conjunto de un espacio métrico es abierto o cerrado. Revisa que el radio se elija después del punto y sea positivo, que la desigualdad triangular se use en la dirección correcta y que no se tome el mínimo de infinitos radios. Señala el primer paso equivocado sin darme la correcta.
```

## La idea clave

Una métrica son tres reglas: distancia cero solo entre un punto y sí mismo, simetría y la desigualdad triangular. Con ellas se definen las bolas, y con las bolas los abiertos, los cerrados, el interior, la clausura, la frontera y los densos, sin volver a mirar la fórmula de la distancia. Métricas distintas pueden dar los mismos abiertos, como las de $\mathbb R^n$, o abiertos muy distintos, como la discreta. **Una métrica basta para hablar de cerca y lejos; lo que se define con bolas se llama topología.**

## Pruébate

### Pruébate

- **¿Cuánto valen $d_1$, $d_2$ y $d_\infty$ entre $(0,0)$ y $(3,4)$?**
  Respuesta: 7, 5 y 4.
- **¿Qué forma tiene la bola unitaria de $d_1$ en el plano, y la de $d_\infty$?**
  Respuesta: Un rombo con vértices en los ejes y un cuadrado con lados paralelos a los ejes.
- **En la métrica discreta, ¿qué es $B(x,1)$ y qué es $B[x,1]$?**
  Respuesta: $B(x,1)=\{x\}$ y $B[x,1]$ es todo el espacio.
- **¿Por qué la intersección de infinitos abiertos puede no ser abierta?**
  Respuesta: Porque los radios que sirven para cada uno pueden encogerse hasta cero; con finitos, el menor sigue siendo positivo.
- **¿Qué quiere decir que dos métricas sean equivalentes, y qué ganan con eso?**
  Respuesta: Que cada una es a lo sumo una constante por la otra; entonces toda bola de una contiene una bola de la otra, y tienen los mismos abiertos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una ultramétrica, en la que $d(x,z)\le\max(d(x,y),d(y,z))$, y por qué en la métrica $p$-ádica de $\mathbb Q$ todo punto de una bola es su centro?
   Pista: busca «ultrametric space p-adic ball every point is a center».
2. ¿Qué es una pseudométrica y cómo se obtiene un espacio métrico identificando los puntos a distancia cero?
   Pista: busca «pseudometric quotient metric identification».
3. ¿Qué es la distancia de Hausdorff entre dos conjuntos compactos y para qué se usa al comparar formas en visión por computadora?
   Pista: busca «Hausdorff distance shape matching».
4. ¿Cómo se usa la distancia de Hamming para construir el código de Hamming (7, 4) y por qué corrige un error por palabra?
   Pista: busca «Hamming(7,4) code minimum distance 3».
5. ¿Qué es la desigualdad de Hölder y cómo se deduce de ella la de Minkowski para las $d_p$?
   Pista: busca «Hölder inequality implies Minkowski inequality».

## Para saber más

### Para saber más

- [Metric space](https://en.wikipedia.org/wiki/Metric_space) · definición, ejemplos y construcciones, en inglés
- [Topology without tears](https://www.topologywithouttears.net/) · libro libre de Sidney Morris; el capítulo 6 trata los espacios métricos, en inglés
- [scipy.spatial.distance](https://docs.scipy.org/doc/scipy/reference/spatial.distance.html) · las métricas de Minkowski, Chebyshev, Hamming y otras en Python, en inglés
- [Nearest Neighbors en scikit-learn](https://scikit-learn.org/stable/modules/neighbors.html) · cómo cambia la métrica en los métodos de vecinos más cercanos, en inglés
- [mathlib: Topology.MetricSpace.Basic](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Topology/MetricSpace/Basic.html) · los espacios métricos en el asistente de demostración Lean, en inglés
- [Maurice Fréchet en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Frechet/) · quien definió los espacios métricos en su tesis de 1906, en inglés

---

# Convergencia, continuidad y completitud

*Escribe un número en una calculadora y aprieta la tecla del coseno una y otra vez. Empieces donde empieces, la pantalla termina en 0,739085… y no se mueve más. No es casualidad: en un espacio sin agujeros, una función que acerca los puntos tiene un único punto fijo, al que llega sola. Este capítulo lleva a los espacios métricos la convergencia de sucesiones, la continuidad y las sucesiones de Cauchy, define los espacios **completos**, muestra cómo tapar los agujeros de cualquier espacio con la **completación** y demuestra el teorema del punto fijo de Banach, que está detrás de los métodos iterativos con que se calculan raíces, soluciones de ecuaciones diferenciales y el PageRank.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html), una métrica bastó para definir bolas, abiertos y clausuras. Ahora las bolas se ponen en movimiento: una sucesión que converge es una que termina por entrar en cualquier bola alrededor de su límite, y una función continua es una que lleva bolas chicas dentro de bolas chicas. Las conoces en la recta, por [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html) y por [Análisis real](https://aaramirez.github.io/mate-analisis-real/05-continuidad.html). Lo nuevo es que en un espacio métrico cualquiera los teoremas se demuestran igual, con la desigualdad triangular en lugar del valor absoluto, y que aparece una propiedad que la recta tiene y otros espacios no: la completitud.

## Convergencia de sucesiones en un espacio métrico

> **Imagínalo así.** Piensa en un dron que vuelve a su base. Le pides que se mantenga a menos de un metro y, desde cierto momento, ya no sale de ese radio. Le pides diez centímetros y, un poco después, tampoco sale de esos diez centímetros. Converger es eso: para cualquier radio, desde algún momento la sucesión se queda dentro de la bola.

**Definición 2.1** (sucesión convergente). Una sucesión $(x_n)$ de un espacio métrico $(X,d)$ **converge** (*converges*) a $x\in X$ si para cada $\varepsilon>0$ existe $N$ tal que $d(x_n,x)<\varepsilon$ para todo $n\ge N$. Se escribe $x_n\to x$, y $x$ es el **límite** (*limit*). Equivale a que $d(x_n,x)\to0$, o a que cada bola $B(x,\varepsilon)$ contenga a todos los términos salvo finitos.

*Diagrama: **Una sucesión que entra en todas las bolas.** Una sucesión del plano que gira en espiral hacia el punto $x$. Tres bolas alrededor de $x$, de radios $\varepsilon_1>\varepsilon_2>\varepsilon_3$, cada una con su índice: desde $N_1$ todos los términos están en la primera bola, desde $N_2$ en la segunda y desde $N_3$ en la tercera. Cuanto más chica la bola, más tarde llega el índice, pero siempre llega.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#02-diagrama-1))

Como en la recta, el límite es único; en el [cap. 6](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html) se verá que lo que hace falta es separar dos puntos con abiertos disjuntos.

**Proposición 2.2** (el límite es único). Si $x_n\to x$ y $x_n\to y$, entonces $x=y$.

**Demostración · [Proposición 2.2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#top02-unico).** Para cada $n$, $d(x,y)\le d(x,x_n)+d(x_n,y)$, y los dos términos de la derecha tienden a $0$. Un número fijo $d(x,y)\ge0$ que es menor que cualquier número positivo vale $0$, y por (M1) $x=y$. $\blacksquare$

∎

**Ejemplo 2.3** (qué es converger en cada espacio del zoológico). (a) En $\mathbb R^n$, $x_k\to x$ si y solo si cada coordenada converge: $|x_{k,i}-x_i|\le d_\infty(x_k,x)\le d_2(x_k,x)$, y al revés $d_2(x_k,x)\le\sqrt n\,d_\infty(x_k,x)$, por las desigualdades del [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html). Así $\bigl(1/k,\ (1+1/k)^k\bigr)\to(0,e)$.

(b) En la métrica discreta, $d(x_n,x)<1$ quiere decir $x_n=x$. Una sucesión converge si y solo si es **finalmente constante** (*eventually constant*): desde algún índice todos sus términos son iguales.

(c) En $B(X)$ con la métrica del supremo, $f_n\to f$ quiere decir que $\sup_t|f_n(t)-f(t)|\to0$: la **convergencia uniforme** (*uniform convergence*), $f_n\rightrightarrows f$. Es más exigente que converger en cada punto ([Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html)), y es el tema del [cap. 10](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html).

Las sucesiones dan una tercera manera de describir la clausura, además de las bolas del [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html).

**Proposición 2.4** (clausura y cerrados con sucesiones). Sea $A\subseteq X$. Un punto $x$ está en $\overline A$ si y solo si hay una sucesión de puntos de $A$ que converge a $x$. En consecuencia, $A$ es cerrado si y solo si contiene los límites de todas sus sucesiones convergentes.

**Demostración · [Proposición 2.4](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#top02-clausura-suc).** Si $x\in\overline A$, cada bola $B(x,1/n)$ corta a $A$; elige $a_n$ en esa intersección. Entonces $d(a_n,x)<1/n$, y $a_n\to x$. Al revés, si $a_n\in A$ y $a_n\to x$, cada bola $B(x,\varepsilon)$ contiene algún $a_n$, así que corta a $A$, y $x\in\overline A$. Para la segunda parte: $A$ es cerrado si y solo si $\overline A=A$, porque la clausura es el menor cerrado que contiene a $A$; y la primera parte dice que $\overline A$ es el conjunto de los límites de sucesiones de $A$. $\blacksquare$

∎

Para ver que un conjunto **no** es cerrado basta entonces una sucesión del conjunto que converja afuera: $1/n\to0$ muestra que $(0,1]$ no es cerrado en $\mathbb R$.

## Continuidad con bolas y con sucesiones: las dos definiciones coinciden

En una variable hay dos maneras de decir que una función es continua: con $\varepsilon$ y $\delta$, o con sucesiones. En un espacio métrico las dos se escriben igual, con bolas, y a ellas se suma una tercera que no menciona puntos sino conjuntos.

**Definición 2.5** (función continua). Sean $(X,d)$ y $(Y,\rho)$ espacios métricos. Una función $f:X\to Y$ es **continua en** $x$ (*continuous at* $x$) si para cada $\varepsilon>0$ existe $\delta>0$ tal que $d(x,y)<\delta$ implica $\rho(f(x),f(y))<\varepsilon$; dicho con bolas, $f\bigl(B(x,\delta)\bigr)\subseteq B\bigl(f(x),\varepsilon\bigr)$. Es **continua** si lo es en cada punto de $X$.

**Teorema 2.6** (tres caras de la continuidad). Para $f:X\to Y$ entre espacios métricos:

(a) $f$ es continua en $x$ si y solo si para toda sucesión $x_n\to x$ se cumple $f(x_n)\to f(x)$ (**continuidad por sucesiones**, *sequential continuity*);

(b) $f$ es continua si y solo si la preimagen $f^{-1}(V)$ de todo abierto $V\subseteq Y$ es abierta en $X$;

(c) $f$ es continua si y solo si la preimagen de todo cerrado de $Y$ es cerrada en $X$.

La idea de (a): si $f$ no fuera continua en $x$, para algún $\varepsilon$ cada radio $\delta=1/n$ fallaría con un punto $x_n$, y esos puntos testigos forman una sucesión que converge a $x$ sin que sus imágenes converjan a $f(x)$.

**Demostración · [Teorema 2.6](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#top02-continuidad).** (a) Supón $f$ continua en $x$ y $x_n\to x$. Dado $\varepsilon>0$, sea $\delta$ el de la definición y $N$ tal que $d(x_n,x)<\delta$ para $n\ge N$. Entonces $\rho(f(x_n),f(x))<\varepsilon$ para $n\ge N$, y $f(x_n)\to f(x)$.

Al revés, supón que $f$ no es continua en $x$: hay un $\varepsilon>0$ para el que ningún $\delta$ sirve. Con $\delta=1/n$, existe $x_n$ con $d(x_n,x)<1/n$ y $\rho(f(x_n),f(x))\ge\varepsilon$. Entonces $x_n\to x$ y ningún $f(x_n)$ entra en $B(f(x),\varepsilon)$, así que $f(x_n)\not\to f(x)$.

(b) Supón $f$ continua y $V\subseteq Y$ abierto. Sea $x\in f^{-1}(V)$. Como $f(x)\in V$ y $V$ es abierto, hay $\varepsilon$ con $B(f(x),\varepsilon)\subseteq V$, y la continuidad da $\delta$ con $f(B(x,\delta))\subseteq B(f(x),\varepsilon)\subseteq V$. Luego $B(x,\delta)\subseteq f^{-1}(V)$, y la preimagen es abierta.

Al revés, sea $x\in X$ y $\varepsilon>0$. La bola $B(f(x),\varepsilon)$ es abierta ([cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html)), así que $U=f^{-1}\bigl(B(f(x),\varepsilon)\bigr)$ es abierto, y contiene a $x$. Hay entonces $\delta$ con $B(x,\delta)\subseteq U$, es decir, $f(B(x,\delta))\subseteq B(f(x),\varepsilon)$.

(c) Las preimágenes respetan complementos: $f^{-1}(Y\setminus F)=X\setminus f^{-1}(F)$. Así, las preimágenes de los cerrados son cerradas si y solo si las de los abiertos son abiertas, y (c) sale de (b). $\blacksquare$

∎

*Diagrama: **Qué implica qué en las tres caras de la continuidad.** Tres cajas: «$\varepsilon$-$\delta$ con bolas», «por sucesiones» y «preimagen de abierto es abierta», con una cuarta, «preimagen de cerrado es cerrada», unida a la tercera por los complementos. Cada flecha lleva el argumento: elegir $N$ con el $\delta$; los testigos $x_n$ con $\delta=1/n$; las bolas son abiertas; toda preimagen de una bola contiene una bola. Una nota al pie: la tercera caja no menciona la distancia, y es la que el cap. 4 toma como definición.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#02-diagrama-2))

La cara (b) tiene una consecuencia inmediata: la composición de continuas es continua, porque $(g\circ f)^{-1}(W)=f^{-1}\bigl(g^{-1}(W)\bigr)$ es la preimagen por $f$ de un abierto. Y es la que sobrevive cuando se olvida la distancia: el [cap. 4](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html) la toma como **definición** de continuidad.

**Ejemplo 2.7** (continuas y discontinuas). (a) La función $f(x,y)=\dfrac{xy}{x^2+y^2}$, con $f(0,0)=0$, no es continua en el origen: $(1/n,0)\to(0,0)$ con $f=0$, pero $(1/n,1/n)\to(0,0)$ con $f=1/2$. Es el criterio de las dos trayectorias de [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/02-campos-escalares.html), ahora como caso de la cara (a).

(b) Toda función que **sale** de un espacio discreto es continua: todo subconjunto del dominio es abierto, así que toda preimagen lo es.

(c) La identidad de $(\mathbb R,|\cdot|)$ en $(\mathbb R,\text{discreta})$ no es continua: $\{0\}$ es abierto en la llegada y su preimagen $\{0\}$ no lo es en la salida. La identidad al revés, de la discreta a la usual, sí lo es, por (b).

## Continuidad uniforme y funciones de Lipschitz

En la definición de continuidad, el $\delta$ se elige después del punto: puede cambiar de un punto a otro. Cuando un mismo $\delta$ sirve en todas partes, la continuidad es uniforme, y cuando $\delta$ se puede tomar proporcional a $\varepsilon$, la función es de Lipschitz.

**Definición 2.8** (continuidad uniforme y funciones de Lipschitz). Una función $f:X\to Y$ es **uniformemente continua** (*uniformly continuous*) si para cada $\varepsilon>0$ existe $\delta>0$ tal que, para **todos** $x,y\in X$, $d(x,y)<\delta$ implica $\rho(f(x),f(y))<\varepsilon$. Es **de Lipschitz** (*Lipschitz*) con constante $L\ge0$ si $\rho(f(x),f(y))\le L\,d(x,y)$ para todos $x,y$.

**Proposición 2.9** (Lipschitz implica uniformemente continua). Toda función de Lipschitz es uniformemente continua, y toda función uniformemente continua es continua.

**Demostración · [Proposición 2.9](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#top02-lip-unif).** Si $f$ es de Lipschitz con $L>0$, dado $\varepsilon$ sirve $\delta=\varepsilon/L$ en todas partes: $d(x,y)<\varepsilon/L$ implica $\rho(f(x),f(y))\le L\,d(x,y)<\varepsilon$ (si $L=0$, $f$ es constante y cualquier $\delta$ sirve). La segunda afirmación es inmediata. $\blacksquare$

∎

La distancia a un conjunto, $x\mapsto d(x,A)$, lo es con $L=1$, por la proposición de la distancia a un conjunto del [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html). También la métrica misma: $|d(x,y)-d(x',y')|\le d(x,x')+d(y,y')$. Y toda función lineal $x\mapsto Ax$ de $\mathbb R^n$ en $\mathbb R^m$, con $L=\bigl(\sum_{i,j}a_{ij}^2\bigr)^{1/2}$: por Cauchy-Schwarz, cada coordenada cumple $|(Ax)_i|\le\|a_i\|_2\,\|x\|_2$, donde $a_i$ es la fila $i$, y al sumar los cuadrados sale $\|Ax\|_2\le L\|x\|_2$.

Los recíprocos son falsos, y los contraejemplos son los que el laboratorio pone lado a lado.

**Ejemplo 2.10** (1/x en (0, 1): continua, no uniformemente). $f(x)=1/x$ es continua en $(0,1)$, pero no uniformemente. Los puntos $x_n=1/n$ e $y_n=1/(n+1)$ están a distancia $\frac1{n(n+1)}\to0$, y sus imágenes, $n$ y $n+1$, siguen a distancia 1. Cerca de $x_0$, el mayor $\delta$ que sirve con un $\varepsilon$ dado es $\delta(x_0)=\dfrac{\varepsilon x_0^2}{1+\varepsilon x_0}$, que tiende a $0$ cuando $x_0\to0$.

**Ejemplo 2.11** (√x en [0, 1]: uniformemente continua, no Lipschitz). Para $0\le y\le x$, $\sqrt x-\sqrt y\le\sqrt{x-y}$ (eleva al cuadrado: $x-2\sqrt{xy}+y\le x-y$ equivale a $y\le\sqrt{xy}$). Así $\delta=\varepsilon^2$ sirve en todas partes, y $\sqrt x$ es uniformemente continua. Pero no es de Lipschitz: $\frac{\sqrt x-\sqrt0}{x-0}=\frac1{\sqrt x}$ crece sin cota cuando $x\to0$, así que ninguna $L$ sirve.

*Diagrama: **El δ que sirve en cada punto.** Arriba, la gráfica de $1/x$ en $(0,1)$ con la franja de alto $2\varepsilon$ alrededor del valor en tres puntos, $x_0=0{,}6$, $0{,}3$ y $0{,}12$, y debajo el intervalo $(x_0-\delta,x_0+\delta)$ que cabe: cada vez más angosto. Abajo, la misma construcción para $2x$, una función de Lipschitz con $L=2$: el intervalo mide siempre $2\delta=\varepsilon$, el mismo en todas partes.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#02-diagrama-3))

> **Laboratorio interactivo: Continuidad uniforme: mueve ε y mira el δ que sirve en cada punto para 1/x en (0, 1) y para una función de Lipschitz; cerca de 0 el δ de 1/x se encoge hasta cero y no hay uno común**
>
> Elige la función y mueve $\varepsilon$ y el punto $x_0$. Arriba, la gráfica con la franja $(f(x_0)-\varepsilon,\,f(x_0)+\varepsilon)$ y el mayor intervalo $(x_0-\delta,\,x_0+\delta)$ cuyos puntos caen en la franja. Abajo, la curva $\delta(x_0)$ para todos los $x_0$ del dominio, con su ínfimo marcado. La lectura dice si ese ínfimo es positivo, que es lo que pide la continuidad uniforme, y compara con la cota $\varepsilon/L$ cuando la función es de Lipschitz.
>
> δ(x₀) es el mayor radio con el que todo x de (0, 1) a menos de δ de x₀ cumple |f(x) − f(x₀)| < ε. Si hacia un lado se puede ir hasta el borde del dominio sin salir de la franja, ese lado no pone límite.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#02-lab-3

*Diagrama: **La escalera de la continuidad.** Tres regiones encajadas: continuas, dentro de ellas uniformemente continuas, y dentro de estas las de Lipschitz. En cada anillo, el ejemplo que lo separa del de adentro: $1/x$ en $(0,1)$ es continua sin ser uniformemente continua; $\sqrt x$ en $[0,1]$ es uniformemente continua sin ser de Lipschitz; $2x$ y la distancia a un conjunto son de Lipschitz. Una nota: en un compacto, continua y uniformemente continua son lo mismo (cap. 3).* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#02-diagrama-4))

En la recta, la continuidad uniforme se estudió en [Análisis real, cap. 6](https://aaramirez.github.io/mate-analisis-real/06-continuidad-uniforme.html). En el [cap. 3](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html) se demuestra que en un espacio métrico compacto toda función continua es uniformemente continua: el $1/x$ falla porque $(0,1)$ no es compacto.

## Sucesiones de Cauchy y espacios completos: Rⁿ sí, Q y (0, 1) no

> **Imagínalo así.** Una fila de excursionistas que se juntan cada vez más apretados debería llegar a algún lugar. Pero si ese lugar es un pozo tapado, el mapa tiene un agujero justo ahí. Una sucesión de Cauchy es una que se aprieta; un espacio completo es un mapa sin agujeros, donde toda sucesión que se aprieta tiene a dónde llegar.

**Definición 2.12** (sucesión de Cauchy y espacio completo). Una sucesión $(x_n)$ es **de Cauchy** (*Cauchy sequence*) si para cada $\varepsilon>0$ existe $N$ tal que $d(x_n,x_m)<\varepsilon$ para todos $n,m\ge N$. Un espacio métrico es **completo** (*complete*) si toda sucesión de Cauchy converge a un punto del espacio.

La definición de Cauchy no menciona ningún límite: solo compara los términos entre sí. Por eso se puede verificar desde adentro del espacio, aunque el límite falte.

**Proposición 2.13** (toda convergente es de Cauchy). Si $x_n\to x$, la sucesión $(x_n)$ es de Cauchy. Toda sucesión de Cauchy es acotada.

**Demostración · [Proposición 2.13](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#top02-conv-cauchy).** Dado $\varepsilon$, sea $N$ con $d(x_n,x)<\varepsilon/2$ para $n\ge N$. Para $n,m\ge N$, $d(x_n,x_m)\le d(x_n,x)+d(x,x_m)<\varepsilon$. Si $(x_n)$ es de Cauchy, con $\varepsilon=1$ hay $N$ tal que todos los $x_n$ con $n\ge N$ están en $B(x_N,1)$; los finitos términos anteriores están a distancia finita de $x_N$, y todos caben en una bola de radio $1+\max_{n<N}d(x_n,x_N)$. $\blacksquare$

∎

**Teorema 2.14** (ℝⁿ es completo). $\mathbb R^n$, con cualquiera de las métricas $d_1$, $d_2$ o $d_\infty$, es completo.

**Demostración · [Teorema 2.14](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#top02-rn-completo).** Sea $(x_k)$ de Cauchy en $\mathbb R^n$. Como $|x_{k,i}-x_{m,i}|\le d_\infty(x_k,x_m)\le d_2(x_k,x_m)\le d_1(x_k,x_m)$, cada coordenada $(x_{k,i})_k$ es de Cauchy en $\mathbb R$, y converge a un $x_i$ por la completitud de la recta ([Sucesiones y series, cap. 3](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html)). Por el ejemplo de la primera sección, convergencia en cada coordenada es convergencia en $\mathbb R^n$: $x_k\to(x_1,\dots,x_n)$. $\blacksquare$

∎

El segundo habitante del zoológico vuelve aquí para mostrar lo contrario.

**Observación 2.15** (Zoológico de espacios, ℚ vuelve: no es completo). El método de Herón para $\sqrt2$ itera $x_{n+1}=\tfrac12\bigl(x_n+\tfrac2{x_n}\bigr)$ desde $x_0=1$, y produce los racionales

$$
\tfrac32=1{,}5,\qquad \tfrac{17}{12}=1{,}41\overline6,\qquad \tfrac{577}{408}=1{,}4142156\ldots,\qquad \tfrac{665857}{470832}=1{,}41421356237\ldots\tag{2.1}
$$

En $\mathbb R$ converge a $\sqrt2=1{,}41421356\ldots$ (el error es $0{,}086$; $0{,}0025$; $2{,}1\cdot10^{-6}$ y $1{,}6\cdot10^{-12}$: se eleva al cuadrado en cada paso), así que es de Cauchy, y lo es también vista dentro de $\mathbb Q$, porque las distancias son las mismas. Pero en $\mathbb Q$ no converge: si convergiera a un racional $q$, convergería a $q$ en $\mathbb R$, y por la unicidad del límite $q=\sqrt2$, que no es racional. **$\mathbb Q$ no es completo**: tiene un agujero donde debería estar $\sqrt2$. Ilustra la hipótesis «completo» del teorema de Banach; el hueco de $\sqrt2$ en la recta está en [Análisis real, cap. 1](https://aaramirez.github.io/mate-analisis-real/01-completitud.html).

*Diagrama: **Una sucesión de Cauchy de racionales con el límite afuera.** La recta de 1 a 1,6 con los términos de Herón $1$, $3/2$, $17/12$ y $577/408$, cada uno más cerca del anterior. Una ampliación alrededor de $1{,}4142$ muestra los últimos términos apiñados y, en el lugar de $\sqrt2$, un círculo vacío: el punto al que se acercan no está en $\mathbb Q$. Al costado, la tabla de las distancias $|x_{n+1}-x_n|$: $0{,}5$; $0{,}083$; $0{,}0025$; $2{,}1\cdot10^{-6}$.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#02-diagrama-5))

> **Laboratorio interactivo: Una sucesión de Cauchy de racionales que se acerca a √2: el espacio Q tiene un agujero donde debería estar el límite**
>
> Elige la sucesión (Herón, los cortes decimales de $\sqrt2$ o las fracciones continuas $1,\ 3/2,\ 7/5,\ 17/12,\dots$) y avanza término a término. Cada término se muestra como fracción exacta y como decimal. Sube el zoom alrededor de $\sqrt2$: los términos se apiñan cada vez más cerca y el punto al que se acercan aparece siempre como un hueco. La lectura da la distancia entre los últimos dos términos, que baja como pide Cauchy, y la distancia a $\sqrt2$, que en $\mathbb Q$ no es la distancia a ningún punto del espacio.
>
> Cada paso del zoom divide la ventana por 4. El círculo vacío marca dónde estaría el límite: en ℚ ese punto no existe, por mucho que se amplíe.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#02-lab-2

**Ejemplo 2.16** (más espacios completos e incompletos). (a) $(0,1)$ con la distancia usual no es completo: $1/n$ es de Cauchy y su límite, $0$, no está en el espacio.

(b) Todo espacio discreto es completo: con $\varepsilon=1$, una sucesión de Cauchy es finalmente constante, y entonces converge.

(c) En $\mathbb R$, $\rho(x,y)=|\arctan x-\arctan y|$ es una métrica con los mismos abiertos que la usual, porque $\arctan$ es continua con inversa continua. Pero $x_n=n$ es de Cauchy para $\rho$ (los $\arctan n$ se acercan a $\pi/2$) y no converge. **Ser completo depende de la métrica, no solo de los abiertos**: la completitud no es una propiedad topológica.

Que la imagen de una sucesión de Cauchy sea de Cauchy no lo garantiza la continuidad, pero sí la continuidad uniforme.

**Proposición 2.17** (las uniformemente continuas respetan Cauchy). Si $f$ es uniformemente continua y $(x_n)$ es de Cauchy, entonces $(f(x_n))$ es de Cauchy.

**Demostración · [Proposición 2.17](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#top02-unif-cauchy).** Dado $\varepsilon$, sea $\delta$ el de la continuidad uniforme y $N$ con $d(x_n,x_m)<\delta$ para $n,m\ge N$. Entonces $\rho(f(x_n),f(x_m))<\varepsilon$ para $n,m\ge N$. $\blacksquare$

∎

Con $1/x$ en $(0,1)$ falla: $1/n$ es de Cauchy y su imagen, $n$, no lo es. Es otra manera de ver que $1/x$ no es uniformemente continua.

## Subespacios completos y cerrados

Dentro de un espacio completo, los subespacios completos son fáciles de reconocer: son los cerrados.

**Teorema 2.18** (completo es cerrado, y cerrado en completo es completo). Sea $(X,d)$ un espacio métrico y $A\subseteq X$.

(a) Si $A$, como subespacio, es completo, entonces $A$ es cerrado en $X$.

(b) Si $X$ es completo y $A$ es cerrado en $X$, entonces $A$ es completo.

La idea: una sucesión de $A$ que converge en $X$ es de Cauchy en $A$; si $A$ es completo, su límite está en $A$, y si $A$ es cerrado, también.

**Demostración · [Teorema 2.18](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#top02-cerrado-completo).** (a) Sea $x\in\overline A$. Por la [Proposición 2.4](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#top02-clausura-suc), hay $a_n\in A$ con $a_n\to x$. La sucesión es de Cauchy ([Proposición 2.13](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#top02-conv-cauchy)), y como las distancias en $A$ son las de $X$, también lo es en $A$. Por ser $A$ completo, converge a un $a\in A$. Por la unicidad del límite en $X$, $x=a\in A$. Luego $\overline A=A$.

(b) Sea $(a_n)$ de Cauchy en $A$. Es de Cauchy en $X$, que es completo, así que $a_n\to x$ para algún $x\in X$. Como $A$ es cerrado, la [Proposición 2.4](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#top02-clausura-suc) da $x\in A$, y la sucesión converge en $A$. $\blacksquare$

∎

**Corolario 2.19** (los completos de ℝⁿ). Un subconjunto de $\mathbb R^n$ es completo, con la métrica heredada, si y solo si es cerrado.

Así son completos $[0,1]$, $\mathbb Z$, la esfera $S^1$ y el conjunto $\{1/n\}\cup\{0\}$, y no lo son $(0,1]$, $\mathbb Q\cap[0,1]$ ni $\{1/n\}$. El mismo teorema, aplicado a $C[a,b]$ dentro de $B([a,b])$, es la manera en que el [cap. 10](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html) demuestra que $C[a,b]$ es completo.

*Diagrama: **Completos e incompletos del zoológico.** Una tabla con una fila por espacio y tres columnas: ¿completo?, una sucesión de Cauchy que lo prueba o lo refuta, y por qué. $\mathbb R^n$: sí, coordenada a coordenada. $\mathbb Q$: no, Herón hacia $\sqrt2$. $(0,1)$: no, $1/n\to0$. $[0,1]$: sí, cerrado en $\mathbb R$. Discreto: sí, Cauchy es finalmente constante. $\mathbb R$ con $|\arctan x-\arctan y|$: no, $x_n=n$. $C[a,b]$ con el supremo: sí, en el cap. 10.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#02-diagrama-6))

*Diagrama: **Cerrado y completo dentro de un espacio completo.** Un rectángulo $X$, completo, con dos subconjuntos. A la izquierda, un cerrado $A$ con su borde continuo: una sucesión de Cauchy de $A$ converge en $X$ y su límite cae en el borde, dentro de $A$. A la derecha, un conjunto $B$ con parte del borde punteado: una sucesión de Cauchy de $B$ converge a un punto del borde que no es de $B$, y $B$ no es completo. Debajo, las dos flechas del teorema: completo ⇒ cerrado (siempre) y cerrado ⇒ completo (si $X$ es completo).* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#02-diagrama-7))

## La completación de un espacio métrico, demostrada

$\mathbb Q$ tiene agujeros, y $\mathbb R$ es $\mathbb Q$ con los agujeros tapados. La pregunta es si se puede hacer lo mismo con cualquier espacio métrico, y la respuesta es sí: cada agujero se describe por las sucesiones de Cauchy que lo rodean.

> **Imagínalo así.** Si en un mapa falta un pueblo, todavía puedes señalarlo: es adonde llegan los caminos que se aprietan hacia allí. Dos caminos llegan al mismo pueblo si la distancia entre ellos se va a cero. La completación toma como puntos nuevos precisamente esos «lugares a los que se llega», y los define como grupos de caminos que llegan juntos.

**Definición 2.20** (isometría y completación). Una **isometría** (*isometry*) es una función $\iota:(X,d)\to(Y,\rho)$ con $\rho(\iota(x),\iota(y))=d(x,y)$ para todos $x,y$; es inyectiva por (M1). Una **completación** (*completion*) de $X$ es un espacio métrico completo $\widehat X$ junto con una isometría $\iota:X\to\widehat X$ cuya imagen es densa.

**Teorema 2.21** (existencia y unicidad de la completación). Todo espacio métrico $(X,d)$ tiene una completación $(\widehat X,\iota)$. Si $(Y,j)$ es otra, existe una isometría biyectiva $\varphi:\widehat X\to Y$ con $\varphi\circ\iota=j$.

La idea: los puntos de $\widehat X$ son clases de sucesiones de Cauchy que «deberían tener el mismo límite», la distancia entre dos clases es el límite de las distancias entre sus términos, y cada punto viejo $x$ es la clase de la sucesión constante $x,x,x,\dots$

**Demostración · [Teorema 2.21](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#top02-existe-completacion).** **Paso 1: la distancia entre dos sucesiones de Cauchy existe.** Sean $(x_n)$ e $(y_n)$ de Cauchy en $X$. Por la desigualdad triangular, aplicada dos veces,

$$
|d(x_n,y_n)-d(x_m,y_m)|\le d(x_n,x_m)+d(y_n,y_m),
$$

así que los números $d(x_n,y_n)$ forman una sucesión de Cauchy en $\mathbb R$, que converge porque $\mathbb R$ es completo. Sea $D\bigl((x_n),(y_n)\bigr)=\lim_n d(x_n,y_n)$.

**Paso 2: las clases.** En el conjunto $\mathcal C$ de las sucesiones de Cauchy de $X$, sea $(x_n)\sim(y_n)$ si $D\bigl((x_n),(y_n)\bigr)=0$. Es una relación de equivalencia ([Lógica y conjuntos, cap. 6](https://aaramirez.github.io/mate-logica-y-conjuntos/06-relaciones-de-equivalencia.html)): reflexiva y simétrica por ser $d$ una métrica, y transitiva porque $d(x_n,z_n)\le d(x_n,y_n)+d(y_n,z_n)$ y al pasar al límite $D(x,z)\le D(x,y)+D(y,z)$. Sea $\widehat X=\mathcal C/{\sim}$, y escribe $[x_n]$ para la clase de $(x_n)$.

**Paso 3: la métrica.** Sea $\hat d\bigl([x_n],[y_n]\bigr)=D\bigl((x_n),(y_n)\bigr)$. No depende de los representantes: si $(x_n)\sim(x_n')$ e $(y_n)\sim(y_n')$, entonces $|d(x_n,y_n)-d(x_n',y_n')|\le d(x_n,x_n')+d(y_n,y_n')\to0$. La simetría y la desigualdad triangular pasan al límite desde $d$, y $\hat d=0$ es exactamente estar en la misma clase: $\hat d$ es una métrica.

**Paso 4: la isometría densa.** Sea $\iota(x)=[x,x,x,\dots]$. Entonces $\hat d(\iota(x),\iota(y))=\lim d(x,y)=d(x,y)$: es una isometría. Es densa: dado $\xi=[x_n]$ y $\varepsilon>0$, sea $N$ con $d(x_n,x_m)<\varepsilon$ para $n,m\ge N$. Entonces $\hat d\bigl(\iota(x_N),\xi\bigr)=\lim_n d(x_N,x_n)\le\varepsilon$. Además, esta cuenta dice que $\iota(x_N)\to\xi$ cuando $N\to\infty$: **cada punto nuevo es el límite de sus propios términos.**

**Paso 5: $\widehat X$ es completo.** Sea $(\xi_k)$ de Cauchy en $\widehat X$. Por la densidad, para cada $k$ hay un $z_k\in X$ con $\hat d(\iota(z_k),\xi_k)<1/k$. Entonces

$$
d(z_k,z_m)=\hat d(\iota(z_k),\iota(z_m))<\tfrac1k+\hat d(\xi_k,\xi_m)+\tfrac1m,
$$

así que $(z_k)$ es de Cauchy en $X$. Sea $\xi=[z_k]\in\widehat X$. Por el paso 4, $\iota(z_k)\to\xi$, y entonces $\hat d(\xi_k,\xi)\le\hat d(\xi_k,\iota(z_k))+\hat d(\iota(z_k),\xi)<\tfrac1k+\hat d(\iota(z_k),\xi)\to0$.

**Paso 6: unicidad.** Sea $(Y,j)$ otra completación y $\xi\in\widehat X$. Elige $x_n\in X$ con $\iota(x_n)\to\xi$. Las $j(x_n)$ forman una sucesión de Cauchy en $Y$, porque $\rho(j(x_n),j(x_m))=d(x_n,x_m)=\hat d(\iota(x_n),\iota(x_m))$, y convergen, porque $Y$ es completo; sea $\varphi(\xi)$ su límite. No depende de la sucesión elegida: si también $\iota(x_n')\to\xi$, entonces $\rho(j(x_n),j(x_n'))=\hat d(\iota(x_n),\iota(x_n'))\to0$. Pasando al límite en $\rho(j(x_n),j(y_n))=\hat d(\iota(x_n),\iota(y_n))$ sale que $\varphi$ es una isometría, y con sucesiones constantes, que $\varphi\circ\iota=j$. Su imagen es completa (una isometría lleva sucesiones de Cauchy en sucesiones de Cauchy y límites en límites), luego cerrada en $Y$ por el [Teorema 2.18](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#top02-cerrado-completo), y contiene al denso $j(X)$: es todo $Y$. $\blacksquare$

∎

*Diagrama: **La construcción de la completación, paso a paso.** Un diagrama de flujo de arriba abajo. Las sucesiones de Cauchy de $X$; la relación «$d(x_n,y_n)\to0$» las agrupa en clases; la distancia entre clases es $\lim d(x_n,y_n)$; cada punto $x$ entra como la clase de la sucesión constante; las sucesiones que no convergían en $X$ se vuelven puntos nuevos. A la salida, $\widehat X$: completo, con $X$ adentro como un denso. A un costado, el ejemplo: con $X=\mathbb Q$, la clase de Herón y la de los cortes decimales de $\sqrt2$ son la misma, el punto nuevo $\sqrt2$.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#02-diagrama-8))

> **Laboratorio interactivo: La completación paso a paso: elige dos sucesiones de Cauchy de racionales y la calculadora muestra la distancia entre sus términos, su límite y si representan el mismo punto nuevo**
>
> Elige dos sucesiones de racionales de la lista y mueve $n$. La tabla da los términos $x_n$ e $y_n$, como fracción y como decimal, y la distancia $|x_n-y_n|$; la gráfica muestra esa distancia en escala logarítmica. La lectura dice a qué tiende la distancia, si las dos sucesiones están en la misma clase (el mismo punto de la completación) y si ese punto ya estaba en $\mathbb Q$ o es uno nuevo, como $\sqrt2$, $e$ o el número de oro.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#02-lab-4

Con $X=\mathbb Q$, la completación es $\mathbb R$, y la clase de Herón es el número $\sqrt2$. Es la construcción de los reales de Cantor (1872); para usarla como **definición** de $\mathbb R$ hay que evitar el paso 1 y definir el orden y las operaciones entre clases. Otros ejemplos: los espacios $L^p$ de [Teoría de la medida](https://aaramirez.github.io/medida/08-espacios-lp.html) son la completación de las funciones continuas con la distancia $\bigl(\int|f-g|^p\bigr)^{1/p}$, y los números $p$-ádicos son la completación de $\mathbb Q$ con otra métrica.

## El teorema del punto fijo de Banach: contracciones que convergen solas

Volvamos a la tecla del coseno.

**Definición 2.22** (contracción y punto fijo). Una **contracción** (*contraction*) de un espacio métrico $X$ es una función $f:X\to X$ de Lipschitz con constante $k<1$: $d(f(x),f(y))\le k\,d(x,y)$ para todos $x,y$. Un **punto fijo** (*fixed point*) de $f$ es un $x^*$ con $f(x^*)=x^*$.

**Teorema 2.23** (teorema del punto fijo de Banach). Sea $(X,d)$ un espacio métrico completo, no vacío, y $f:X\to X$ una contracción con constante $k<1$. Entonces $f$ tiene un único punto fijo $x^*$, y para todo $x_0\in X$ la sucesión $x_{n+1}=f(x_n)$ converge a $x^*$, con

$$
d(x_n,x^*)\le\frac{k^n}{1-k}\,d(x_0,x_1)\qquad\text{y}\qquad d(x_n,x^*)\le\frac{k}{1-k}\,d(x_n,x_{n-1}).\tag{2.2}
$$

La idea: cada paso achica la distancia entre pasos consecutivos por $k$, así que los pasos suman menos que una serie geométrica. La órbita es de Cauchy; la completitud le da un límite, y la continuidad de $f$ dice que ese límite es fijo.

**Demostración · [Teorema 2.23](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#top02-banach).** **Unicidad.** Si $f(x^*)=x^*$ y $f(y^*)=y^*$, entonces $d(x^*,y^*)=d(f(x^*),f(y^*))\le k\,d(x^*,y^*)$, y como $k<1$, $d(x^*,y^*)=0$.

**La órbita es de Cauchy.** Por inducción, $d(x_{n+1},x_n)=d(f(x_n),f(x_{n-1}))\le k\,d(x_n,x_{n-1})\le\dots\le k^n\,d(x_1,x_0)$. Para $m>n$, la desigualdad triangular y la suma geométrica dan

$$
d(x_n,x_m)\le\sum_{i=n}^{m-1}d(x_i,x_{i+1})\le d(x_0,x_1)\sum_{i=n}^{\infty}k^i=\frac{k^n}{1-k}\,d(x_0,x_1),
$$

que tiende a $0$ cuando $n\to\infty$. Así $(x_n)$ es de Cauchy.

**El límite es fijo.** Como $X$ es completo, $x_n\to x^*$ para algún $x^*$. Una contracción es continua ([Proposición 2.9](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#top02-lip-unif)), así que $f(x_n)\to f(x^*)$ por el [Teorema 2.6](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#top02-continuidad). Pero $f(x_n)=x_{n+1}\to x^*$, y por la unicidad del límite, $f(x^*)=x^*$.

**Las cotas.** En $d(x_n,x_m)\le\frac{k^n}{1-k}d(x_0,x_1)$, haz $m\to\infty$: como $d(x_n,\cdot)$ es continua, sale la primera cota de [(2.2)](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#eq:top02-cotas). La segunda es la primera aplicada a la órbita que empieza en $x_{n-1}$, con un paso: $d(x_n,x^*)\le\frac{k}{1-k}d(x_{n-1},x_n)$. $\blacksquare$

∎

Las dos hipótesis hacen falta, y $k<1$ tiene que ser una constante fija.

**Ejemplo 2.24** (sin completitud o sin k fijo, no hay punto fijo). (a) En $X=(0,1]$, $f(x)=x/2$ es una contracción con $k=1/2$ y no tiene punto fijo: su candidato, $0$, es justo el agujero de $X$.

(b) En $X=[1,\infty)$, que es completo, $f(x)=x+1/x$ cumple $|f(x)-f(y)|=|x-y|\bigl(1-\tfrac1{xy}\bigr)<|x-y|$ si $x\ne y$: acerca los puntos, pero sin una constante $k<1$ común, porque $1-\tfrac1{xy}\to1$. Y no tiene punto fijo: $f(x)-x=1/x>0$.

**Ejemplo 2.25** (el punto fijo del coseno). En $X=[0,1]$, que es completo por ser cerrado en $\mathbb R$, el coseno lleva $X$ en $[\cos1,\,1]\subseteq X$, y por el teorema del valor medio $|\cos x-\cos y|\le\sup_{[0,1]}|\operatorname{sen}|\cdot|x-y|=\operatorname{sen}1\cdot|x-y|$, con $\operatorname{sen}1\approx0{,}8415<1$. Banach da un único punto fijo, $x^*=0{,}739085\ldots$, el **número de Dottie** (*Dottie number*). Desde $x_0=1$ salen $0{,}5403$; $0{,}8576$; $0{,}6543$; $0{,}7935$; $0{,}7014$, que saltan de un lado al otro de $x^*$. La primera cota de [(2.2)](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#eq:top02-cotas) garantiza un error menor que $10^{-6}$ a los 87 pasos; en la práctica bastan 32, porque cerca de $x^*$ la contracción es más fuerte, con razón $\operatorname{sen}x^*\approx0{,}674$. Y como todo real cae en $[-1,1]$ al aplicar el coseno, y en $[\cos 1,1]\subseteq[0,1]$ al aplicarlo dos veces, cualquier punto inicial de la recta termina en el mismo $x^*$. El número de Dottie y su convergencia en la recta aparecen también en [Sucesiones y series, cap. 3](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html).

*Diagrama: **La telaraña del coseno.** La gráfica de $\cos x$ en $[0,1]$ y la recta $y=x$, que se cortan en $x^*\approx0{,}739$. Desde $x_0=1$, la órbita se dibuja como una telaraña: vertical hasta la curva, horizontal hasta la diagonal, otra vez vertical. Los escalones dan vueltas cada vez más chicas, porque la pendiente del coseno allí es negativa y de valor absoluto menor que 1.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#02-diagrama-9))

*Diagrama: **El método de punto fijo como algoritmo.** Un diagrama de flujo: elegir $x_0$; calcular $x_{n+1}=f(x_n)$; preguntar si $d(x_{n+1},x_n)\le\text{tol}\cdot\frac{1-k}{k}$; si no, volver a calcular; si sí, devolver $x_{n+1}$ con error garantizado menor que tol, por la segunda cota de Banach. Al costado, las dos hipótesis que hacen funcionar el ciclo: el espacio es completo y la constante $k<1$ es la misma para todos los puntos.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#02-diagrama-10))

> **Laboratorio interactivo: Una contracción del plano: elige un punto inicial y mira cómo la órbita cae al único punto fijo, con la distancia que se reduce a cada paso**
>
> La función es $f(p)=k\,R_\theta\,p+b$: gira el plano un ángulo $\theta$, lo encoge por $k$ y lo traslada por $b$. Toca el plano para elegir el punto inicial $x_0$ y pulsa «Iterar» o «Un paso». La órbita se dibuja con flechas y cae en espiral al punto fijo $x^*$, que la página calcula aparte. La lectura da $d(x_n,x^*)$ y $d(x_{n+1},x_n)$, que se multiplican por $k$ en cada paso, y la cota de Banach. Lleva $k$ a 1 o más y mira qué hipótesis se pierde.
>
> Toca el plano para poner el punto inicial. La traslación es fija, b = (1; 0,5). Con k < 1 la órbita cae al punto fijo; con k = 1 gira a distancia constante; con k > 1 se escapa.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#02-lab-1

### Práctica (en la terminal): Diez órbitas del coseno que llegan al mismo punto

Vas a iterar $x\mapsto\cos x$ desde diez puntos iniciales y a graficar los saltos $|x_n-x_{n-1}|$ en escala logarítmica. Trabaja en la carpeta `topologia` del [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html), con el entorno activado:

```
# Windows
cd $HOME\topologia
.venv\Scripts\activate

# macOS y Linux
cd ~/topologia
source .venv/bin/activate
```

1. Guarda este programa como `punto_fijo_cos.py` dentro de `topologia`.

```
"""Iteración de x -> cos x desde diez puntos iniciales: todas llegan al mismo punto fijo.

Uso: python punto_fijo_cos.py
"""
import numpy as np
import matplotlib.pyplot as plt

iniciales = [-10, -5, -2, -1, 0, 0.5, 1, 2, 5, 10]
pasos = 60

fig, eje = plt.subplots(figsize=(8, 4.5))
print("x0      x60          pasos hasta |x_n - x_(n-1)| < 1e-10")
for x0 in iniciales:
    xs = [float(x0)]
    for _ in range(pasos):
        xs.append(np.cos(xs[-1]))
    xs = np.array(xs)
    saltos = np.abs(np.diff(xs))              # |x_n - x_(n-1)|, n = 1, ..., 60
    llega = int(np.argmax(saltos < 1e-10)) + 1
    print(f"{x0:5}   {xs[-1]:.9f}  {llega}")
    eje.semilogy(range(1, pasos + 1), saltos, marker=".", label=f"x0 = {x0}")

# razón entre saltos consecutivos al final de una órbita
xs = [1.0]
for _ in range(pasos):
    xs.append(np.cos(xs[-1]))
s = np.abs(np.diff(xs))
print("razón |x_n - x_(n-1)| / |x_(n-1) - x_(n-2)| cerca del final:", round(s[40] / s[39], 4))
print("|sen(punto fijo)| =", round(abs(np.sin(xs[-1])), 4), "  sen(1) =", round(np.sin(1), 4))

eje.set_xlabel("n")
eje.set_ylabel("|x_n − x_(n−1)|")
eje.set_title("x ↦ cos x: diez órbitas, una sola recta en escala logarítmica")
eje.legend(fontsize=7, ncol=2)
plt.tight_layout()
plt.savefig("punto_fijo_cos.png", dpi=120)
plt.show()
```

2. Ejecútalo:

```
python punto_fijo_cos.py
```

3. Mira la tabla de la terminal y la figura `punto_fijo_cos.png`.

**Qué observar:** las diez órbitas terminan en $0{,}739085133$, el mismo punto fijo, como dice la unicidad del teorema de Banach, y todas necesitan entre 56 y 59 pasos para que los saltos bajen de $10^{-10}$. Su razón, que la terminal da como $0{,}6736$, es $|\operatorname{sen}x^*|$, menor que la constante $\operatorname{sen}1=0{,}8415$ que usa la demostración: la cota del teorema es pesimista, pero la convergencia geométrica es la que promete.

El teorema de Banach está detrás de muchos métodos numéricos. El **método de Newton** (*Newton's method*) para resolver $g(x)=0$ itera $x\mapsto x-g(x)/g'(x)$, que cerca de una raíz simple es una contracción con constante tan chica como se quiera. El **algoritmo de Picard** (*Picard iteration*) para una ecuación diferencial $y'=F(t,y)$ itera el operador $y\mapsto y_0+\int_{t_0}^tF(s,y(s))\,ds$, que en $C[a,b]$ con la métrica del supremo es una contracción si el intervalo es corto; de ahí sale el teorema de existencia y unicidad de Picard-Lindelöf, y por eso importa que $C[a,b]$ sea completo ([cap. 10](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html)). La demostración del teorema de la función inversa también usa una contracción ([Cálculo en varias variables, cap. 6](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html)).

> **En la práctica.** **PageRank como contracción.** El algoritmo con que Google ordenaba páginas web, PageRank (Brin y Page, 1998), asigna a cada página la probabilidad de que un navegante al azar esté en ella. Ese vector de probabilidades es el punto fijo de $f(v)=\alpha Pv+(1-\alpha)\tfrac1N\mathbf 1$, donde $P$ es la matriz de los enlaces y $\alpha=0{,}85$ es la probabilidad de seguir un enlace en vez de saltar a una página cualquiera. En la métrica $d_1$ sobre los vectores de probabilidad, $f$ es una contracción con constante $\alpha$, así que Banach garantiza un único ranking y el **método de las potencias** (*power iteration*) lo calcula iterando: cada vuelta reduce el error al menos en un 15 %. Las bibliotecas de grafos, como `networkx.pagerank` en Python, hacen exactamente esa iteración, con una tolerancia como criterio de parada. Los métodos iterativos de los sistemas lineales grandes (Jacobi, Gauss-Seidel) y la iteración de valores del aprendizaje por refuerzo se justifican del mismo modo, y en Lean la biblioteca mathlib tiene el teorema como `ContractingWith.fixedPoint`.

## Ejercicios

**Ejercicio 2.1** ★☆☆. En $\mathbb R$ con la métrica discreta, ¿qué sucesiones son de Cauchy? ¿Es un espacio completo? ¿Es continua la función $x\mapsto x^2$ de la discreta en la usual? ¿Y de la usual en la discreta?

**Pista.** Con $\varepsilon=1$, ser de Cauchy obliga a que los términos sean iguales desde algún índice.

**Solución.** Las de Cauchy son las finalmente constantes, que convergen: el espacio es completo. Desde la discreta, toda función es continua. De la usual en la discreta, $x^2$ no es continua: la preimagen del abierto $\{1\}$ es $\{-1,1\}$, que no es abierto en la usual.

**Ejercicio 2.2** ★☆☆. Demuestra que $f(x)=x^2$ es de Lipschitz en $[0,1]$ con $L=2$ y que no es uniformemente continua en $\mathbb R$.

**Pista.** $x^2-y^2=(x+y)(x-y)$. Para la segunda parte, mira $x_n=n+1/n$ e $y_n=n$.

**Solución.** En $[0,1]$, $|x^2-y^2|=|x+y|\,|x-y|\le2|x-y|$. En $\mathbb R$, $|x_n-y_n|=1/n\to0$ y $x_n^2-y_n^2=2+1/n^2>2$: con $\varepsilon=2$ ningún $\delta$ sirve en todas partes.

**Ejercicio 2.3** ★★☆. Demuestra que $f:X\to Y$ es continua si y solo si $f\bigl(\overline A\bigr)\subseteq\overline{f(A)}$ para todo $A\subseteq X$.

**Pista.** Una dirección con sucesiones. Para la otra, toma un cerrado $F$ y aplica la condición a $A=f^{-1}(F)$.

**Solución.** Si $f$ es continua y $x\in\overline A$, hay $a_n\in A$ con $a_n\to x$; entonces $f(a_n)\to f(x)$ y $f(x)\in\overline{f(A)}$. Al revés, sea $F$ cerrado y $A=f^{-1}(F)$. Entonces $f(\overline A)\subseteq\overline{f(A)}\subseteq\overline F=F$, así que $\overline A\subseteq f^{-1}(F)=A$: $A$ es cerrado, y por la cara (c) $f$ es continua.

**Ejercicio 2.4** ★★☆. Aplica el teorema de Banach a $g(x)=\tfrac12\bigl(x+\tfrac2x\bigr)$ en $[1,2]$: comprueba que $g$ lleva $[1,2]$ en sí mismo y que es una contracción. ¿Qué falla si se trabaja en $\mathbb Q\cap[1,2]$?

**Pista.** $g'(x)=\tfrac12-\tfrac1{x^2}$. Busca el mínimo de $g$.

**Solución.** $g(1)=g(2)=3/2$ y el mínimo de $g$ en $[1,2]$ está en $\sqrt2$, donde vale $\sqrt2$; así $g([1,2])=[\sqrt2,3/2]\subseteq[1,2]$. En $[1,2]$, $g'$ va de $-1/2$ a $1/4$, así que $|g'|\le1/2$ y, por el valor medio, $g$ es una contracción con $k=1/2$. Banach da el punto fijo $\sqrt2$, que es la iteración de Herón. En $\mathbb Q\cap[1,2]$, $g$ sigue siendo una contracción que lleva racionales en racionales, pero el espacio no es completo y no hay punto fijo: falta justo $\sqrt2$.

**Ejercicio 2.5** ★★☆. Demuestra que $\rho(x,y)=|\arctan x-\arctan y|$ es una métrica en $\mathbb R$, que $x_n=n$ es de Cauchy para $\rho$ y que no converge.

**Pista.** $\arctan$ es inyectiva. Para la convergencia, si $n\to a$ para $\rho$, entonces $\arctan n\to\arctan a$ en la usual.

**Solución.** (M1) vale porque $\arctan$ es inyectiva; (M2) y (M3) se heredan del valor absoluto. Como $\arctan n\to\pi/2$, los números $\arctan n$ forman una sucesión de Cauchy en $\mathbb R$, y $\rho(n,m)=|\arctan n-\arctan m|$: $(n)$ es de Cauchy para $\rho$. Si convergiera a $a$, tendríamos $\arctan n\to\arctan a<\pi/2$, en contra de $\arctan n\to\pi/2$.

**Ejercicio 2.6** ★★☆. Demuestra que si una sucesión de Cauchy tiene una subsucesión convergente, la sucesión entera converge al mismo límite.

**Pista.** Junta la condición de Cauchy con la convergencia de la subsucesión, cada una con $\varepsilon/2$.

**Solución.** Sea $x_{n_j}\to x$. Dado $\varepsilon$, sea $N$ con $d(x_n,x_m)<\varepsilon/2$ para $n,m\ge N$, y $j$ con $n_j\ge N$ y $d(x_{n_j},x)<\varepsilon/2$. Para $n\ge N$, $d(x_n,x)\le d(x_n,x_{n_j})+d(x_{n_j},x)<\varepsilon$.

**Ejercicio 2.7** ★★★. Sea $X$ completo y $f:X\to X$ tal que alguna iterada $f^m=f\circ\dots\circ f$ es una contracción. Demuestra que $f$ tiene un único punto fijo.

**Pista.** El punto fijo $x^*$ de $f^m$ cumple que $f(x^*)$ también es fijo para $f^m$.

**Solución.** Por Banach, $f^m$ tiene un único punto fijo $x^*$. Como $f^m(f(x^*))=f(f^m(x^*))=f(x^*)$, el punto $f(x^*)$ también es fijo para $f^m$, y por la unicidad $f(x^*)=x^*$. Si $y$ es fijo para $f$, también lo es para $f^m$, así que $y=x^*$. Con este argumento, cuando $F$ es de Lipschitz en $y$, el algoritmo de Picard funciona en cualquier intervalo, no solo en uno corto.

**Ejercicio 2.8** ★★★. Sea $A$ denso en $X$, $Y$ completo y $f:A\to Y$ uniformemente continua. Demuestra que existe una única $F:X\to Y$ continua con $F=f$ en $A$, y que $F$ es uniformemente continua.

**Pista.** Para $x\in X$, toma $a_n\in A$ con $a_n\to x$; la [Proposición 2.17](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html#top02-unif-cauchy) dice que $(f(a_n))$ es de Cauchy.

**Solución.** Si $a_n\to x$ con $a_n\in A$, $(a_n)$ es de Cauchy, $(f(a_n))$ también, y converge en $Y$; define $F(x)$ como su límite. Si $a_n'\to x$ es otra, la sucesión mezclada $a_1,a_1',a_2,a_2',\dots$ también converge a $x$, y sus imágenes convergen, así que los dos límites coinciden. Si $x\in A$, la sucesión constante da $F(x)=f(x)$. Para la continuidad uniforme: dado $\varepsilon$, sea $\delta$ el de $f$ para $\varepsilon$; si $d(x,y)<\delta$, con $a_n\to x$ y $b_n\to y$ se tiene $d(a_n,b_n)<\delta$ desde algún $n$, así que $\rho(f(a_n),f(b_n))<\varepsilon$, y en el límite $\rho(F(x),F(y))\le\varepsilon$. La unicidad: dos continuas que coinciden en un denso coinciden en todo $X$, por la cara (a) de la continuidad.

## Con la IA

### Prompt para la IA: ¿Es una contracción?

```
Dame cinco funciones de un espacio métrico en sí mismo (en la recta, en el plano, en un espacio de funciones), sin decirme cuáles son contracciones. Para cada una yo diré si lo es, con qué constante y si el espacio es completo, y si el teorema de Banach se aplica. Corrígeme con un par de puntos concreto cuando diga una constante que no sirve.
```

### Prompt para la IA: Revisa mi demostración de completitud

```
Te voy a pasar una demostración de que un espacio métrico es completo o de que no lo es. Revisa que la sucesión de Cauchy sea arbitraria y no un ejemplo, que el límite propuesto esté en el espacio y que la convergencia se pruebe con la métrica del espacio y no con otra. Señala el primer paso equivocado sin darme la demostración correcta.
```

## La idea clave

Las sucesiones que convergen entran en todas las bolas del límite, y las funciones continuas llevan bolas chicas dentro de bolas chicas; las dos ideas son la misma, y una tercera cara, la de las preimágenes de abiertos, ya no menciona la distancia. Una sucesión de Cauchy es una que se aprieta, y un espacio es completo cuando todas las que se aprietan llegan a algún lugar. $\mathbb R^n$ lo es, $\mathbb Q$ no, y todo espacio tiene una completación que tapa sus agujeros. En un completo, una contracción tiene un único punto fijo y la iteración lo encuentra sola. **Completo quiere decir que toda sucesión que debería converger, converge: sin completitud no hay punto fijo garantizado.**

## Pruébate

### Pruébate

- **¿Qué sucesiones convergen en la métrica discreta?**
  Respuesta: Solo las finalmente constantes.
- **¿Cómo se ve con una sucesión que $(0,1]$ no es cerrado en $\mathbb R$?**
  Respuesta: $1/n$ está en $(0,1]$ y converge a $0$, que no está.
- **¿Por qué $1/x$ no es uniformemente continua en $(0,1)$?**
  Respuesta: Porque $1/n$ y $1/(n+1)$ se acercan tanto como se quiera y sus imágenes siguen a distancia 1; el $\delta$ que sirve cerca de $x_0$ tiende a $0$.
- **¿Por qué $\mathbb Q$ no es completo?**
  Respuesta: Porque la sucesión de Herón $3/2,\ 17/12,\ 577/408,\dots$ es de Cauchy y su único límite posible, $\sqrt2$, no es racional.
- **¿Qué subconjuntos de $\mathbb R^n$ son completos?**
  Respuesta: Exactamente los cerrados.
- **¿Qué son los puntos nuevos de la completación?**
  Respuesta: Clases de sucesiones de Cauchy, donde dos son equivalentes si la distancia entre sus términos tiende a 0.
- **¿Qué dos hipótesis pide el teorema de Banach y qué ejemplo muestra que cada una hace falta?**
  Respuesta: Espacio completo ($x/2$ en $(0,1]$ no tiene punto fijo) y constante $k<1$ fija ($x+1/x$ en $[1,\infty)$ acerca los puntos y no tiene punto fijo).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de categoría de Baire sobre los espacios métricos completos y por qué implica que $\mathbb R$ no es numerable?
   Pista: busca «Baire category theorem complete metric space consequences».
2. ¿Qué es un espacio de Banach y por qué los espacios de dimensión finita con cualquier norma son todos de Banach?
   Pista: busca «Banach space finite dimensional normed space complete».
3. ¿Cómo se construyen los números $p$-ádicos como completación de $\mathbb Q$ y qué tiene de raro su métrica?
   Pista: busca «p-adic numbers completion of rationals p-adic absolute value».
4. ¿Qué es el teorema de Picard-Lindelöf y qué condición de Lipschitz pide a la ecuación diferencial?
   Pista: busca «Picard–Lindelöf theorem Lipschitz condition proof contraction».
5. ¿Qué dice el teorema del punto fijo de Brouwer y por qué no necesita que la función sea una contracción?
   Pista: busca «Brouwer fixed point theorem vs Banach fixed point».
6. ¿Por qué el método de Newton converge cuadráticamente cerca de una raíz simple, más rápido que la geométrica de Banach?
   Pista: busca «Newton's method quadratic convergence fixed point iteration».

## Para saber más

### Para saber más

- [Complete metric space](https://en.wikipedia.org/wiki/Complete_metric_space) · completitud, ejemplos y la completación, en inglés
- [Banach fixed-point theorem](https://en.wikipedia.org/wiki/Banach_fixed-point_theorem) · el enunciado, la demostración y sus aplicaciones, en inglés
- [Dottie number en MathWorld](https://mathworld.wolfram.com/DottieNumber.html) · el punto fijo del coseno y su historia, en inglés
- [networkx.pagerank](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.link_analysis.pagerank_alg.pagerank.html) · PageRank como iteración con tolerancia en Python, en inglés
- [Stefan Banach en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Banach/) · el matemático que publicó el principio de la contracción en su tesis de 1922, en inglés
- [Topology without tears](https://www.topologywithouttears.net/) · libro libre de Sidney Morris; el capítulo 6 trata los espacios métricos completos y el punto fijo, en inglés

---

# Compacidad en Rⁿ y en los espacios métricos

*Una función continua en el cuadrado cerrado [0, 1]² alcanza su máximo; en el cuadrado abierto puede no hacerlo, y en la bola cerrada del espacio de funciones C[0, 1] tampoco hay garantía. Lo que separa a los tres casos es la compacidad: poder cubrir el conjunto con un número finito de bolas, por chicas que sean, sin que se escape ningún límite. Este capítulo demuestra el teorema de Heine-Borel en Rⁿ partiendo cubos, la compacidad por sucesiones con Bolzano-Weierstrass, la caracterización de los compactos métricos como los completos y totalmente acotados, y el lema del número de Lebesgue, que convierte lo local en global.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html.

El material de Matemática está en proceso de curado: puede tener errores.

Con las bolas del [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html) y la completitud del [cap. 2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html) se define la propiedad que hace funcionar los teoremas de existencia del análisis: la **compacidad**. En la recta ya se conoce el teorema de Heine-Borel ([Análisis real, cap. 4](https://aaramirez.github.io/mate-analisis-real/04-compactos-y-conexos.html)); aquí se lleva a $\mathbb R^n$ y a cualquier espacio métrico. El [cap. 8](https://aaramirez.github.io/mate-topologia/08-compacidad.html) quitará también la métrica.

## Cubrimientos por abiertos y subcubrimientos finitos

> **Imagínalo así.** Una plaza cuadrada está vigilada por infinitas cámaras; cada una ve un disco abierto y entre todas ven la plaza entera. Si la plaza incluye su borde, siempre se pueden apagar todas menos finitas sin dejar un rincón ciego. Si no lo incluye, las cámaras pueden ser cada vez más miopes, apiñadas contra la orilla que falta, y ninguna cantidad finita alcanza.

En todo el capítulo, $(X,d)$ es un espacio métrico y $K\subseteq X$.

**Definición 3.1** (cubrimiento abierto). Un **cubrimiento abierto** (*open cover*) de $K$ es una familia $\mathcal U=\{U_i\}_{i\in I}$ de abiertos de $X$ con $K\subseteq\bigcup_{i\in I}U_i$. Un **subcubrimiento** (*subcover*) es una subfamilia que todavía cubre a $K$; es **finito** si tiene finitos conjuntos.

**Definición 3.2** (compacto). $K$ es **compacto** (*compact*) si todo cubrimiento abierto de $K$ tiene un subcubrimiento finito. El espacio $(X,d)$ es compacto si $X$ lo es.

Para probar que $K$ es compacto hay que ganarle a **todo** cubrimiento; para probar que no lo es basta uno sin subcubrimiento finito.

**Ejemplo 3.3** (lo finito es compacto). Si $K=\{x_1,\dots,x_m\}$, cada $x_k$ está en algún $U_{i_k}$ del cubrimiento, y $U_{i_1},\dots,U_{i_m}$ bastan.

**Ejemplo 3.4** (el disco abierto no es compacto). Sea $D=B(0,1)\subseteq\mathbb R^2$. Las bolas $U_n=B(0,1-1/n)$, $n\ge2$, cubren $D$: si $\|x\|<1$, hay un $n$ con $\|x\|<1-1/n$. Las $U_n$ crecen, así que una subfamilia finita tiene por unión la de índice mayor $N$, y el punto $(1-\tfrac1{2N},0)\in D$ queda fuera.

*Diagrama: **Un cubrimiento del cuadrado cerrado y un subcubrimiento finito.** El cuadrado $[0,1]^2$ con el borde marcado. Sobre él, unas veinte bolas abiertas de radios distintos, semitransparentes y superpuestas. Nueve de ellas, en verde, ya cubren todo el cuadrado, incluidas las cuatro esquinas; las demás, en gris punteado, sobran. Las bolas de las esquinas sobresalen del cuadrado: un abierto del cubrimiento puede tener puntos fuera de $K$.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-diagrama-1))

> **Laboratorio interactivo: Cubre un cuadrado cerrado con bolas que tú pones y la página busca un subcubrimiento finito; prueba lo mismo con el cuadrado abierto**
>
> Toca el plano para poner bolas con el radio del deslizador (o pulsa «Al azar»). La página marca en naranja los puntos del cuadrado que todavía nadie cubre. Cuando todo está cubierto, «Buscar subcubrimiento» elige bolas una a una, siempre la que cubre más puntos descubiertos, y pinta de verde las que se quedan. En el modo «cuadrado abierto» la familia es infinita: cada punto $x$ del interior tiene su bola de radio igual a la mitad de su distancia al borde; mueve cuántas generaciones de esa familia se dibujan y mira la franja junto al borde que siempre queda sin cubrir.
>
> Modo cerrado: toca el plano para poner una bola (también fuera del cuadrado, para cubrir el borde). Modo abierto: toca un punto para ver qué generación de la familia lo cubre.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-lab-1

Un primer hecho, válido en cualquier espacio métrico, explica por qué el cuadrado abierto perdió.

**Proposición 3.5** (compacto implica cerrado y acotado). Si $K\subseteq X$ es compacto, entonces $K$ es cerrado y acotado.

La idea: bolas que crecen obligan a $K$ a caber en una sola, y abiertos que se acercan a un punto de afuera lo obligan a quedar lejos de él.

**Demostración · [Proposición 3.5](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-compacto-cerrado-acotado).** **Acotado.** Si $K=\varnothing$ no hay nada que probar. Si no, fija $x_0\in X$. Las bolas $B(x_0,n)$, $n\in\mathbb N$, cubren $X$ y por tanto a $K$. Un subcubrimiento finito tiene un índice mayor $N$, y como las bolas crecen, $K\subseteq B(x_0,N)$.

**Cerrado.** Sea $x\notin K$. Para cada $n$, el conjunto $U_n=X\setminus B[x,1/n]$ es abierto, porque la bola cerrada es cerrada ([cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html)). Si $y\in K$, entonces $d(y,x)>0$ y $y\in U_n$ para $n>1/d(y,x)$: los $U_n$ cubren $K$. Un subcubrimiento finito tiene un índice mayor $N$, y como los $U_n$ crecen, $K\subseteq U_N$. Entonces $B(x,1/N)\subseteq B[x,1/N]$ no toca a $K$: el complemento de $K$ es abierto. $\blacksquare$

∎

*Diagrama: **El cuadrado abierto se escapa por el borde.** El cuadrado $(0,1)^2$ con el borde punteado. Dentro, las bolas de la familia $B\bigl(x,\tfrac12 d(x,\partial Q)\bigr)$ en tres generaciones: unas pocas grandes en el centro, más pequeñas hacia afuera y muchas diminutas contra la orilla. Una franja naranja junto al borde queda sin cubrir con las cuatro primeras generaciones. A la derecha, la cuenta: con $k$ generaciones queda descubierta una franja de ancho del orden de $2^{-k}$, nunca cero.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-diagrama-2))

La recíproca de [Proposición 3.5](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-compacto-cerrado-acotado) es falsa en general. El primer contraejemplo ya estaba en el zoológico.

**Observación 3.6** (Zoológico de espacios: la métrica discreta (vuelve del cap. 1)). Sea $X$ un conjunto infinito con la **métrica discreta** $d(x,y)=1$ si $x\neq y$. Todo subconjunto es abierto y cerrado, y $X$ es acotado: $\operatorname{diam}X=1$. Pero $X$ no es compacto: las bolas $B(x,\tfrac12)=\{x\}$ forman un cubrimiento en el que cada bola es la única que cubre a su centro, así que ninguna sobra y no hay subcubrimiento finito. Esta visita ilustra la hipótesis que falta en un espacio métrico general: **cerrado y acotado no basta**. En el [cap. 4](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html) el mismo conjunto vuelve como topología discreta.

## Heine-Borel en Rⁿ: cerrado y acotado

En $\mathbb R^n$, en cambio, la recíproca vale, y es lo que hace útil la compacidad: se reconoce a simple vista. La demostración en la recta parte intervalos por la mitad ([Análisis real, cap. 4](https://aaramirez.github.io/mate-analisis-real/04-compactos-y-conexos.html)); en $\mathbb R^n$ se parten cajas en $2^n$ subcajas.

**Teorema 3.7** (Heine-Borel en ℝⁿ). Un subconjunto $K\subseteq\mathbb R^n$, con la métrica euclídea, es compacto si y solo si es cerrado y acotado.

Hacen falta dos lemas: que las cajas cerradas son compactas, y que un cerrado dentro de un compacto es compacto.

**Lema 3.8** (las cajas cerradas son compactas). Toda caja $Q=[a_1,b_1]\times\cdots\times[a_n,b_n]\subseteq\mathbb R^n$ es compacta.

La idea: si un cubrimiento no tuviera subcubrimiento finito, partir la caja en $2^n$ pedazos dejaría siempre un pedazo «malo»; los pedazos malos se encogen sobre un punto, y el abierto que contiene a ese punto se traga un pedazo entero.

**Demostración · [Lema 3.8](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-caja).** Sea $\mathcal U$ un cubrimiento abierto de $Q$ y supón que ninguna subfamilia finita cubre a $Q$. Sea $Q_0=Q$ y $\delta=\operatorname{diam}Q_0=\bigl(\sum_i(b_i-a_i)^2\bigr)^{1/2}$.

Si $Q_k=\prod_i[a_i^{(k)},b_i^{(k)}]$ no se cubre con finitos conjuntos de $\mathcal U$, parte cada lado en sus dos mitades cerradas. Salen $2^n$ subcajas cerradas cuya unión es $Q_k$. Si cada una se cubriera con una familia finita, la unión de esas $2^n$ familias, finita, cubriría $Q_k$. Así que alguna subcaja tampoco se cubre con finitos: esa es $Q_{k+1}$. Por construcción, $Q_0\supseteq Q_1\supseteq\cdots$ y $\operatorname{diam}Q_k=\delta/2^k$.

Para cada coordenada $i$, los intervalos $[a_i^{(k)},b_i^{(k)}]$ son cerrados, encajados y de largo $(b_i-a_i)/2^k$. Por el principio de los intervalos encajados de la recta ([Análisis real, cap. 1](https://aaramirez.github.io/mate-analisis-real/01-completitud.html)) tienen un punto común $c_i$. El punto $c=(c_1,\dots,c_n)$ está en todas las $Q_k$.

Como $c\in Q$, hay un $U\in\mathcal U$ con $c\in U$, y como $U$ es abierto, $B(c,\varepsilon)\subseteq U$ para algún $\varepsilon>0$. Elige $k$ con $\delta/2^k<\varepsilon$. Si $x\in Q_k$, entonces $d(x,c)\le\operatorname{diam}Q_k<\varepsilon$, porque $c$ también está en $Q_k$. Así $Q_k\subseteq B(c,\varepsilon)\subseteq U$, y el solo conjunto $U$ cubre a $Q_k$. Contradicción. $\blacksquare$

∎

*Diagrama: **Partir la caja: por qué el cuadrado cerrado es compacto.** A la izquierda, $Q_0=[0,1]^2$ partido en cuatro; el cuarto que «no se cubre con finitos» se sombrea. Ese cuarto se parte otra vez y se sombrea uno de sus cuatro, y así cuatro veces, con las cajas $Q_1$, $Q_2$, $Q_3$, $Q_4$ cada vez más oscuras. Todas se cierran sobre un punto $c$. A la derecha, el acercamiento: la bola $B(c,\varepsilon)$ de un abierto $U$ contiene a $Q_4$ entera, y una flecha roja marca la contradicción: $Q_4$ se cubre con un solo abierto.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-diagrama-3))

**Lema 3.9** (cerrado dentro de compacto). Si $K\subseteq X$ es compacto y $F\subseteq K$ es cerrado en $X$, entonces $F$ es compacto.

**Demostración · [Lema 3.9](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-cerrado-en-compacto).** Sea $\mathcal U$ un cubrimiento abierto de $F$. Como $X\setminus F$ es abierto, $\mathcal U\cup\{X\setminus F\}$ es un cubrimiento abierto de $K$. Finitos de sus conjuntos cubren $K$; al quitar $X\setminus F$, que no tiene puntos de $F$, los que quedan son finitos conjuntos de $\mathcal U$ que cubren $F$. $\blacksquare$

∎

**Demostración · [Teorema 3.7](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-heine-borel).** Si $K$ es compacto, es cerrado y acotado por [Proposición 3.5](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-compacto-cerrado-acotado). Si $K$ es cerrado y acotado, está dentro de una bola $B(0,M)$ y por tanto dentro de la caja $[-M,M]^n$, que es compacta por [Lema 3.8](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-caja). Como $K$ es cerrado en $\mathbb R^n$, el [Lema 3.9](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-cerrado-en-compacto) dice que es compacto. $\blacksquare$

∎

*Diagrama: **El mapa de la demostración de Heine-Borel en $\mathbb R^n$.** A la izquierda, «compacto»; a la derecha, «cerrado y acotado». La flecha de ida, arriba, vale en cualquier espacio métrico: bolas que crecen dan «acotado» y complementos de bolas cerradas dan «cerrado». La flecha de vuelta, abajo, es propia de $\mathbb R^n$ y pasa por tres cajas: «dentro de $[-M,M]^n$», «las cajas son compactas (partir en $2^n$)», que usa la completitud de $\mathbb R$, y «cerrado en compacto es compacto».* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-diagrama-4))

Las dos hipótesis son necesarias: el semiplano $\{y\ge0\}$ es cerrado y no acotado; el disco abierto, acotado y no cerrado. Y «euclídea» se puede cambiar por cualquier $d_p$: son equivalentes ([cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html)) y tienen los mismos abiertos y acotados.

**Ejemplo 3.10** (compactos del plano a la vista). El círculo $S^1=\{x^2+y^2=1\}$ es compacto: es acotado y cerrado, como preimagen de $\{1\}$ por la continua $x^2+y^2$; la esfera $S^2$ y la bola $\{|x|+|y|\le1\}$, igual. La hipérbola $\{xy=1\}$ es cerrada y no acotada; la gráfica de $\operatorname{sen}(1/x)$ en $(0,1]$ es acotada y no cerrada: le faltan los puntos del segmento $\{0\}\times[-1,1]$, que es el seno del topólogo del [cap. 7](https://aaramirez.github.io/mate-topologia/07-conexidad.html).

## Compacidad secuencial y Bolzano-Weierstrass

La definición por cubrimientos es la que generaliza; la que más se usa en las demostraciones del análisis es otra, con sucesiones.

**Definición 3.11** (secuencialmente compacto). $K$ es **secuencialmente compacto** (*sequentially compact*) si toda sucesión de puntos de $K$ tiene una subsucesión que converge a un punto de $K$.

En $\mathbb R^n$, la herramienta es el teorema de Bolzano-Weierstrass, que en la recta está en [Sucesiones y series, cap. 2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html). Su demostración en el plano es la misma partición de cajas de Heine-Borel, ahora contando términos.

**Teorema 3.12** (Bolzano-Weierstrass en ℝⁿ). Toda sucesión acotada de $\mathbb R^n$ tiene una subsucesión convergente.

**Demostración · [Teorema 3.12](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-bw).** Sea $(x_m)$ acotada, dentro de una caja $Q_0$. Llama $N_0=\mathbb N$. Si $N_k$ es un conjunto infinito de índices con $x_m\in Q_k$ para $m\in N_k$, parte $Q_k$ en $2^n$ subcajas cerradas: como los índices de $N_k$ son infinitos y las subcajas finitas, alguna subcaja contiene a $x_m$ para infinitos $m\in N_k$. Esa subcaja es $Q_{k+1}$ y esos índices forman $N_{k+1}$.

Elige $m_1\in N_1$ y, ya elegido $m_k$, un $m_{k+1}\in N_{k+1}$ con $m_{k+1}>m_k$: existe porque $N_{k+1}$ es infinito. Como en [Lema 3.8](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-caja), las cajas encajadas tienen un punto común $c$, y $d(x_{m_k},c)\le\operatorname{diam}Q_k=\operatorname{diam}Q_0/2^k\to0$. Así $x_{m_k}\to c$. $\blacksquare$

∎

*Diagrama: **Bolzano-Weierstrass por bisección.** Los primeros cientos de términos de una sucesión acotada del plano como puntos grises en $[-1,1]^2$. El cuadrado se parte en cuatro y se resalta un cuarto con infinitos términos; dentro, otro cuarto; y otro. En cada cuadro resaltado, un punto naranja: el término elegido $x_{m_k}$, con índice mayor que el anterior. Una línea naranja une $x_{m_1}$, $x_{m_2}$, $x_{m_3}$, $x_{m_4}$, que se acercan al punto $c$ común a los cuadros.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-diagrama-5))

### Práctica (en la terminal): Extraer a mano una subsucesión convergente

Vas a seguir la demostración de Bolzano-Weierstrass con la sucesión acotada $x_n=(\cos n,\ \operatorname{sen}2n)$: partir el cuadrado en cuatro, quedarte con el cuarto que tiene más términos y elegir en él un término de índice mayor que el anterior. Trabaja en la carpeta `topologia` del [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html), con el entorno activado:

```
# Windows
cd $HOME\topologia
.venv\Scripts\activate

# macOS y Linux
cd ~/topologia
source .venv/bin/activate
```

1. Guarda este programa como `bisecar_subsucesion.py` y ejecútalo con `python bisecar_subsucesion.py`.

```
"""Bolzano-Weierstrass a mano: extraer una subsucesión convergente de (cos n, sen 2n) bisecando el cuadrado.

Uso: python bisecar_subsucesion.py
"""
import numpy as np
import matplotlib.pyplot as plt

N = 200_000                       # términos que miramos (en la teoría son infinitos)
n = np.arange(1, N + 1)
x, y = np.cos(n), np.sin(2 * n)   # la sucesión está en el cuadrado [-1, 1]²

a, b, c, d = -1.0, 1.0, -1.0, 1.0  # el cuadrado actual [a, b] × [c, d]
dentro = np.ones(N, dtype=bool)    # términos que caen en el cuadrado actual
ultimo = 0                         # índice del último término elegido
elegidos = []
cuadrados = [(a, b, c, d)]

for paso in range(1, 13):
    mx, my = (a + b) / 2, (c + d) / 2
    cuartos = [(a, mx, c, my), (mx, b, c, my), (a, mx, my, d), (mx, b, my, d)]
    cuentas = [int(np.sum(dentro & (x >= p) & (x <= q) & (y >= r) & (y <= s)))
               for p, q, r, s in cuartos]
    k = int(np.argmax(cuentas))            # el cuarto con más términos
    a, b, c, d = cuartos[k]
    dentro &= (x >= a) & (x <= b) & (y >= c) & (y <= d)
    siguiente = int(n[dentro & (n > ultimo)][0])   # el primer índice mayor que el anterior
    ultimo = siguiente
    elegidos.append(siguiente)
    cuadrados.append((a, b, c, d))
    print(f"paso {paso:2d}: lado {b - a:.6f}  cuartos {cuentas}  "
          f"n = {siguiente:5d}  ({np.cos(siguiente):+.5f}, {np.sin(2 * siguiente):+.5f})")

print(f"\nLímite aproximado: ({(a + b) / 2:+.5f}, {(c + d) / 2:+.5f})")
print("Índices elegidos:", elegidos)

fig, ax = plt.subplots(figsize=(6, 6))
ax.scatter(x[:3000], y[:3000], s=2, color="0.7", label="primeros 3000 términos")
for p, q, r, s in cuadrados:
    ax.add_patch(plt.Rectangle((p, r), q - p, s - r, fill=False, lw=1))
ex = np.array(elegidos)
ax.plot(np.cos(ex), np.sin(2 * ex), "o-", color="tab:orange", ms=4, label="subsucesión elegida")
ax.set_aspect("equal")
ax.set_title("Bisección del cuadrado y una subsucesión de (cos n, sen 2n)")
ax.legend(loc="lower left")
plt.savefig("bisecar_subsucesion.png", dpi=120)
plt.show()
```

2. En esta máquina, la salida fue (se recortan los pasos del 4 al 9):

```
paso  1: lado 1.000000  cuartos [49994, 49995, 50006, 50005]  n =     4  (-0.65364, +0.98936)
paso  2: lado 0.500000  cuartos [8341, 8328, 24998, 8339]  n =    10  (-0.83907, +0.91295)
paso  3: lado 0.250000  cuartos [5168, 0, 9505, 10325]  n =    23  (-0.53283, +0.90179)
...
paso 10: lado 0.001953  cuartos [0, 0, 96, 97]  n = 33776  (-0.74023, +0.99539)
paso 11: lado 0.000977  cuartos [0, 0, 49, 48]  n = 34486  (-0.74019, +0.99540)
paso 12: lado 0.000488  cuartos [24, 13, 0, 12]  n = 35196  (-0.74015, +0.99542)

Límite aproximado: (-0.73999, +0.99536)
Índices elegidos: [4, 10, 23, 29, 73, 117, 406, 783, 1116, 33776, 34486, 35196]
```

3. Abre `bisecar_subsucesion.png`: la sucesión dibuja un ocho y los cuadros se cierran sobre un punto de él. Prueba con otra sucesión acotada, como $(\cos n,\ \operatorname{sen}n)$.

**Qué observar:** en cada paso, alguno de los cuatro cuartos conserva una buena parte de los términos (con infinitos términos, siempre queda una mitad o un cuarto con infinitos), y el lado del cuadrado se divide entre dos: la subsucesión elegida tiene que converger. Los índices crecen cada vez más rápido, porque cada cuadro es más chico. Varios cuartos tienen 0 términos: como $\operatorname{sen}2n=2\operatorname{sen}n\cos n$, la sucesión vive sobre la curva $y=\pm2x\sqrt{1-x^2}$, y el límite está sobre ella. Con 200 000 términos la cuenta es finita; la demostración necesita los infinitos para que el cuarto elegido nunca se vacíe.

La compacidad por cubrimientos implica la secuencial en todo espacio métrico; la demostración es un buen ejemplo de cómo se usa un subcubrimiento finito.

**Proposición 3.13** (compacto implica secuencialmente compacto). Si $K\subseteq X$ es compacto, entonces es secuencialmente compacto.

La idea: si una sucesión no tuviera subsucesiones que convergen en $K$, cada punto de $K$ tendría una bola que la sucesión visita finitas veces; finitas bolas cubren $K$, y la sucesión, que tiene infinitos índices, no cabría.

**Demostración · [Proposición 3.13](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-compacto-secuencial).** Sea $(x_m)$ una sucesión en $K$ sin subsucesiones que convergen a puntos de $K$. Fija $y\in K$. Si toda bola $B(y,1/k)$ contuviera $x_m$ para infinitos $m$, se podrían elegir $m_1<m_2<\cdots$ con $x_{m_k}\in B(y,1/k)$, y esa subsucesión convergería a $y$. Así que hay un $r_y>0$ tal que $\{m: x_m\in B(y,r_y)\}$ es finito.

Las bolas $B(y,r_y)$, $y\in K$, cubren $K$. Finitas de ellas, $B(y_1,r_{y_1}),\dots,B(y_p,r_{y_p})$, bastan. Cada índice $m$ cumple $x_m\in K$, luego $x_m$ está en alguna de esas $p$ bolas. Entonces $\mathbb N$ es una unión de $p$ conjuntos finitos, lo cual es absurdo. $\blacksquare$

∎

## Totalmente acotado y completo: la caracterización en espacios métricos

Heine-Borel no se traslada a un espacio métrico cualquiera porque «acotado» dice que $K$ cabe en una bola, no que se cubra con finitas bolas chicas. La versión fuerte es esta.

**Definición 3.14** (totalmente acotado). $K$ es **totalmente acotado** (*totally bounded*) si para todo $\varepsilon>0$ hay finitos puntos $x_1,\dots,x_m\in K$ con $K\subseteq B(x_1,\varepsilon)\cup\cdots\cup B(x_m,\varepsilon)$. Esos puntos forman una **$\varepsilon$-red** (*ε-net*).

**Ejemplo 3.15** (en ℝⁿ, acotado es totalmente acotado). Si $K\subseteq[-M,M]^n$ y $\varepsilon>0$, parte la caja en cubitos de lado $\ell<\varepsilon/\sqrt n$, de modo que cada cubito tenga diámetro menor que $\varepsilon$. Son finitos. En cada cubito que toca a $K$ elige un punto de $K$: la bola de radio $\varepsilon$ con ese centro contiene al cubito entero. Todo totalmente acotado es acotado, pero no al revés: en la métrica discreta de un conjunto infinito, cada bola de radio $\tfrac12$ es un punto.

El teorema central del capítulo dice que las tres maneras de ser compacto coinciden en un espacio métrico.

**Teorema 3.16** (los compactos métricos). Para un espacio métrico $(X,d)$ son equivalentes:

(a) $X$ es compacto;

(b) $X$ es secuencialmente compacto;

(c) $X$ es completo y totalmente acotado.

Aplicado al subespacio $K$ con la métrica restringida, el teorema caracteriza los subconjuntos compactos. El plan de la demostración es un ciclo: (a) ⇒ (b) es [Proposición 3.13](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-compacto-secuencial); aquí se prueban (b) ⇒ (c) y (c) ⇒ (b), y la sección siguiente cierra con (b) ⇒ (a), que necesita el número de Lebesgue.

*Diagrama: **El ciclo de la caracterización.** Tres cajas en triángulo: «compacto (cubrimientos)», «secuencialmente compacto» y «completo y totalmente acotado». Flechas: de compacto a secuencial, «finitas bolas visitadas finitas veces»; de secuencial a completo y totalmente acotado, «Cauchy con subsucesión convergente» y «puntos a distancia ≥ ε»; de completo y totalmente acotado a secuencial, «bolas de radio 1/k y extracción diagonal»; y de secuencial a compacto, la flecha más gruesa, «número de Lebesgue + ε-red». Debajo, en gris: en $\mathbb R^n$, «completo» es gratis para los cerrados y «totalmente acotado» es lo mismo que «acotado».* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-diagrama-6))

**Demostración · [Teorema 3.16](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-caracterizacion).** **(b) ⇒ (c).** *Completo:* sea $(x_m)$ de Cauchy. Por (b), una subsucesión $x_{m_k}\to x$. Dado $\varepsilon>0$, hay $N$ con $d(x_m,x_j)<\varepsilon/2$ si $m,j\ge N$, y hay $k$ con $m_k\ge N$ y $d(x_{m_k},x)<\varepsilon/2$. Para $m\ge N$, $d(x_m,x)\le d(x_m,x_{m_k})+d(x_{m_k},x)<\varepsilon$: la sucesión entera converge a $x$.

*Totalmente acotado:* si no lo fuera, habría un $\varepsilon>0$ tal que ninguna familia finita de bolas de radio $\varepsilon$ cubre $X$. Elige $x_1\in X$ y, ya elegidos $x_1,\dots,x_m$, un $x_{m+1}\notin B(x_1,\varepsilon)\cup\cdots\cup B(x_m,\varepsilon)$, que existe por la hipótesis. Entonces $d(x_j,x_m)\ge\varepsilon$ para $j\neq m$, ninguna subsucesión es de Cauchy y, por tanto, ninguna converge. Contradice (b).

**(c) ⇒ (b).** Sea $(x_m)$ una sucesión en $X$. Cubre $X$ con finitas bolas de radio $1$: alguna contiene a $x_m$ para un conjunto infinito de índices $N_1$. Cubre $X$ con finitas bolas de radio $\tfrac12$: alguna contiene a $x_m$ para infinitos $m\in N_1$; llama $N_2$ a esos índices. En general, $N_{k+1}\subseteq N_k$ es infinito y todos los $x_m$ con $m\in N_k$ están en una misma bola de radio $1/k$. Elige $m_1<m_2<\cdots$ con $m_k\in N_k$. Si $j,k\ge p$, entonces $m_j,m_k\in N_p$, así que $x_{m_j}$ y $x_{m_k}$ están en una bola de radio $1/p$ y $d(x_{m_j},x_{m_k})<2/p$. La subsucesión es de Cauchy y, como $X$ es completo, converge.

**(b) ⇒ (a)** se demuestra en la sección siguiente, después de [Lema 3.19](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-lebesgue). $\blacksquare$

∎

**Corolario 3.17** (en un completo, compacto es cerrado y totalmente acotado). Si $(X,d)$ es completo, un subconjunto $K$ es compacto si y solo si es cerrado y totalmente acotado.

**Demostración · [Corolario 3.17](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-cerrado-completo).** Un subconjunto cerrado de un completo es completo ([cap. 2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html)), y un compacto es cerrado ([Proposición 3.5](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-compacto-cerrado-acotado)) y completo. Así, para $K$ cerrado, «completo y totalmente acotado» es lo mismo que «totalmente acotado», y el teorema concluye. Heine-Borel en $\mathbb R^n$ es el caso en que, además, acotado equivale a totalmente acotado. $\blacksquare$

∎

**Observación 3.18** (Zoológico de espacios: ℚ ∩ [0, 1] (vuelve de los cap. 1 y 2)). El espacio $\mathbb Q\cap[0,1]$ con la métrica usual es **totalmente acotado**: para $\varepsilon>0$, los racionales $k/m$ con $m>1/\varepsilon$ y $0\le k\le m$ forman una $\varepsilon$-red. Pero **no es completo**: con el método de Herón del [cap. 2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html), $\tfrac32,\tfrac{17}{12},\tfrac{577}{408}$ se acercan a $\sqrt2$, y sus mitades

$$
\tfrac34=0{,}75,\qquad \tfrac{17}{24}=0{,}708\overline{3},\qquad \tfrac{577}{816}=0{,}7071078\ldots\tag{3.1}
$$

son racionales de $[0,1]$ que forman una sucesión de Cauchy con límite $\sqrt2/2=0{,}7071067\ldots\notin\mathbb Q$. Por el [Teorema 3.16](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-caracterizacion), $\mathbb Q\cap[0,1]$ no es compacto. Esta visita ilustra la hipótesis «completo». Como subconjunto de $\mathbb R$ no es cerrado y Heine-Borel lo descarta; como espacio en sí mismo es cerrado y acotado, y la compacidad igual falla.

> **Laboratorio interactivo: Totalmente acotado y completo: baja ε y cuenta las bolas que cubren un disco cerrado y los racionales de [0, 1]**
>
> Mueve $\varepsilon$ (en escala logarítmica). A la izquierda, la página cubre el disco cerrado de radio 1 con bolas de radio $\varepsilon$ centradas en una cuadrícula y cuenta cuántas hacen falta. A la derecha, cubre $\mathbb Q\cap[0,1]$ con intervalos de radio $\varepsilon$ centrados en racionales. Las dos cuentas crecen, pero siempre son finitas: los dos conjuntos son totalmente acotados. Pulsa «Siguiente término» para avanzar la sucesión de Herón $\tfrac34,\tfrac{17}{24},\tfrac{577}{816},\dots$ y mira el acercamiento al punto $\sqrt2/2$, que no es racional.
>
> ε baja de 0,5 a 0,02 en escala logarítmica. El acercamiento de abajo a la derecha cambia de escala con cada término: la etiqueta dice cuánto mide la ventana.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-lab-3

*Diagrama: **Seis espacios frente a la caracterización.** Una tabla con columnas «cerrado», «acotado», «completo», «totalmente acotado» y «compacto», y una fila por espacio: $[0,1]^2$, el disco abierto $B(0,1)$, el semiplano $\{y\ge0\}$, $\mathbb Q\cap[0,1]$, un conjunto infinito con la métrica discreta y la bola cerrada $B[0,1]$ de $C[0,1]$. Cada celda tiene un sí verde o un no naranja. «Compacto» es sí solo en la fila de $[0,1]^2$, la única con «completo» y «totalmente acotado» a la vez.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-diagrama-7))

## El lema del número de Lebesgue

> **Imagínalo así.** Un país está cubierto por las hojas superpuestas de un atlas. Si el país es compacto, hay un tamaño de lupa tal que, la pongas donde la pongas, lo que ves cabe en una sola hoja. Ese tamaño es el número de Lebesgue: una tolerancia que sirve en todo el país a la vez.

**Lema 3.19** (número de Lebesgue). Sea $(X,d)$ secuencialmente compacto y $\mathcal U$ un cubrimiento abierto de $X$. Existe $\delta>0$, un **número de Lebesgue** (*Lebesgue number*) de $\mathcal U$, tal que todo subconjunto $A\subseteq X$ con $\operatorname{diam}A<\delta$ está contenido en algún $U\in\mathcal U$.

La idea: si no hubiera tal $\delta$, habría conjuntos cada vez más chicos que no caben en ningún abierto; se acumulan en un punto, ese punto está en un abierto, y el abierto se los traga.

**Demostración · [Lema 3.19](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-lebesgue).** Si no, para cada $m\in\mathbb N$ hay un $A_m\subseteq X$ con $\operatorname{diam}A_m<1/m$ que no está contenido en ningún $U\in\mathcal U$; en particular $A_m\neq\varnothing$. Elige $x_m\in A_m$. Por la compacidad secuencial, una subsucesión $x_{m_k}\to x\in X$. Sea $U\in\mathcal U$ con $x\in U$ y $\varepsilon>0$ con $B(x,\varepsilon)\subseteq U$. Elige $k$ con $d(x_{m_k},x)<\varepsilon/2$ y $1/m_k<\varepsilon/2$. Para $y\in A_{m_k}$,

$$
d(y,x)\le d(y,x_{m_k})+d(x_{m_k},x)<\tfrac1{m_k}+\tfrac\varepsilon2<\varepsilon ,\tag{3.2}
$$

así que $A_{m_k}\subseteq B(x,\varepsilon)\subseteq U$. Contradicción. $\blacksquare$

∎

En particular, toda bola $B(x,r)$ con $r\le\delta/3$ cabe en un abierto del cubrimiento, porque su diámetro es a lo sumo $2r<\delta$. El laboratorio mide el mejor radio de ese tipo.

*Diagrama: **El número de Lebesgue de tres discos.** El cuadrado $[0,1]^2$ cubierto por tres discos abiertos de colores distintos que se superponen. En el punto $x^*$ donde la cobertura es más justa (aquí, la esquina superior izquierda), una bolita naranja de radio $\lambda\approx0{,}078$: es la más grande que, centrada en ese punto, cabe entera en uno de los discos. En cualquier otro punto, una bola del mismo radio, en gris, cabe con holgura en algún disco.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-diagrama-8))

> **Laboratorio interactivo: El número de Lebesgue: mueve un cubrimiento y mira el radio más grande con el que toda bola cabe en un abierto**
>
> Arrastra los centros de los discos (o elige uno con el selector y muévelo con los deslizadores) y cambia su radio. Mientras cubran el cuadrado $[0,1]^2$, la página calcula $\lambda=\min_x\max_U d(x,X\setminus U)$, el radio más grande tal que toda bola $B(x,\lambda)$ con centro en el cuadrado cabe en un disco, y dibuja la bola crítica en el punto donde se alcanza. Achica un disco hasta que deje un hueco: $\lambda$ baja a cero justo cuando el cubrimiento deja de cubrir.
>
> Arrastra el centro de un disco (también con el dedo) o usa los deslizadores. λ se calcula sobre una cuadrícula de 81 × 81 puntos del cuadrado.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-lab-2

Con el lema se cierra el ciclo de la caracterización.

**Proposición 3.20** (secuencialmente compacto implica compacto). Todo espacio métrico secuencialmente compacto es compacto.

**Demostración · [Proposición 3.20](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-secuencial-compacto).** Sea $\mathcal U$ un cubrimiento abierto de $X$ y $\delta$ un número de Lebesgue ([Lema 3.19](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-lebesgue)). Por la parte (b) ⇒ (c) del [Teorema 3.16](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-caracterizacion), $X$ es totalmente acotado: hay $x_1,\dots,x_m$ con $X=\bigcup_jB(x_j,\delta/3)$. Cada $B(x_j,\delta/3)$ tiene diámetro a lo sumo $2\delta/3<\delta$, así que está dentro de algún $U_j\in\mathcal U$. Entonces $U_1,\dots,U_m$ cubren $X$. $\blacksquare$

∎

Sin compacidad el lema falla: los intervalos $\bigl(\tfrac1{n+2},\tfrac1n\bigr)$, $n\ge1$, cubren $(0,1)$, pero cerca de $0$ son cada vez más cortos y ningún $\delta>0$ sirve para todos los puntos.

*Diagrama: **¿Es compacto este conjunto?** Un diagrama de flujo de decisión. Primera pregunta: ¿está en $\mathbb R^n$ con una métrica $d_p$? Rama sí: ¿es cerrado y acotado? Si las dos, compacto (Heine-Borel); si falla una, no. Rama no: ¿es completo (o cerrado dentro de un completo)? Si no, no es compacto. Si sí: ¿es totalmente acotado, se cubre con finitas bolas de cada radio? Si sí, compacto; si no, no. Una rama lateral, para mostrar que no lo es: exhibir una sucesión sin subsucesión convergente, o un cubrimiento sin subcubrimiento finito.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-diagrama-9))

## Funciones continuas en compactos: máximo, mínimo y continuidad uniforme

La compacidad pasa a través de las funciones continuas, y de ahí salen dos teoremas que el análisis usa a diario.

**Teorema 3.21** (la imagen continua de un compacto es compacta). Si $f:(X,d)\to(Y,\rho)$ es continua y $K\subseteq X$ es compacto, entonces $f(K)$ es compacto.

**Demostración · [Teorema 3.21](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-imagen-compacta).** Sea $\{V_i\}$ un cubrimiento abierto de $f(K)$. Como $f$ es continua, cada $f^{-1}(V_i)$ es abierto ([cap. 2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html)), y estos conjuntos cubren $K$: si $x\in K$, $f(x)$ está en algún $V_i$. Finitos de ellos, $f^{-1}(V_{i_1}),\dots,f^{-1}(V_{i_p})$, cubren $K$, y entonces $V_{i_1},\dots,V_{i_p}$ cubren $f(K)$. $\blacksquare$

∎

**Corolario 3.22** (valores extremos). Si $K$ es compacto y no vacío y $f:K\to\mathbb R$ es continua, $f$ alcanza un máximo y un mínimo en $K$.

**Demostración · [Corolario 3.22](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-weierstrass).** $f(K)$ es un compacto no vacío de $\mathbb R$: por Heine-Borel es cerrado y acotado, así que $s=\sup f(K)$ existe y es límite de puntos de $f(K)$; como $f(K)$ es cerrado, $s\in f(K)$, es decir, $s=f(x^*)$ para algún $x^*\in K$. El mínimo es igual con el ínfimo. $\blacksquare$

∎

Los contraejemplos muestran qué hipótesis hace el trabajo: $f(x)=1-x$ en $(0,1]$ se acerca a $1$ sin alcanzarlo, porque le falta el punto $0$ (no es cerrado), y $f(x)=x/(1+x)$ en $[0,\infty)$ se acerca a $1$ escapándose al infinito (no es acotado). La compacidad es suficiente, no necesaria: $x\,e^{-x}$ alcanza su máximo $1/e$ en $x=1$ incluso en $[0,\infty)$.

> **Laboratorio interactivo: ¿Alcanza su máximo? Cambia el dominio de una función continua entre [0, 1], (0, 1] y [0, ∞), predice si hay máximo y mira a la página buscarlo**
>
> Elige la función y el dominio y apuesta con los botones «Sí alcanza» o «No alcanza» antes de mirar. La página recorre el dominio, marca el mejor valor encontrado y, si el supremo no se alcanza, dibuja una sucesión $x_k$ cuyos valores $f(x_k)$ se acercan al supremo y dice a dónde se escapa: hacia un punto que le falta al dominio (falta «cerrado») o hacia el infinito (falta «acotado»).
>
> Primero apuesta, después busca. En [0, ∞) la gráfica muestra hasta x = 12; la búsqueda mira mucho más lejos.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-lab-4

La segunda consecuencia es la continuidad uniforme. En la recta está en [Análisis real, cap. 6](https://aaramirez.github.io/mate-analisis-real/06-continuidad-uniforme.html); con el número de Lebesgue sale en cualquier espacio métrico.

**Teorema 3.23** (Heine). Si $K$ es compacto y $f:K\to(Y,\rho)$ es continua, entonces $f$ es uniformemente continua.

**Demostración · [Teorema 3.23](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-heine).** Sea $\varepsilon>0$. Para cada $x\in K$, el conjunto $U_x=\{y\in K:\ \rho(f(y),f(x))<\varepsilon/2\}$ es abierto en $K$ (es la preimagen de una bola) y contiene a $x$: los $U_x$ cubren $K$. Sea $\delta$ un número de Lebesgue de ese cubrimiento ([Lema 3.19](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-lebesgue), que vale porque $K$ es secuencialmente compacto). Si $d(y,z)<\delta$, el conjunto $\{y,z\}$ tiene diámetro menor que $\delta$ y cabe en algún $U_x$, de modo que

$$
\rho(f(y),f(z))\le\rho(f(y),f(x))+\rho(f(x),f(z))<\varepsilon .\tag{3.3}
$$

El mismo $\delta$ sirve para todos los puntos. $\blacksquare$

∎

Otra consecuencia: si $K$ es compacto y $x\notin K$, la continua $y\mapsto d(x,y)$ alcanza su mínimo en $K$, y $d(x,K)>0$ se realiza en un punto (el ejercicio 4 lo extiende).

## Por qué en dimensión infinita la bola cerrada deja de ser compacta

Heine-Borel funciona en $\mathbb R^n$ porque una caja se parte en finitos cubitos chicos: acotado implica totalmente acotado. En un espacio de funciones eso deja de ser cierto, y el ejemplo se ve en un dibujo.

**Ejemplo 3.24** (la bola de C[0, 1] no es compacta). En $C[0,1]$ con la métrica del supremo $d_\infty(f,g)=\|f-g\|_\infty$ del [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html), sea $f_n$ la **carpa** que vale $0$ fuera de $\bigl[\tfrac1{n+1},\tfrac1n\bigr]$, sube linealmente hasta $1$ en el punto medio de ese intervalo y vuelve a bajar. Cada $f_n$ es continua y está en la bola cerrada $B[0,1]$. Como los soportes son disjuntos (salvo extremos donde las dos valen $0$), en el pico de $f_n$ la función $f_m$ vale $0$, y $\|f_n-f_m\|_\infty=1$ si $n\neq m$. Ninguna subsucesión es de Cauchy, así que la bola $B[0,1]$, que es cerrada y acotada, no es secuencialmente compacta ni, por el [Teorema 3.16](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-caracterizacion), compacta. Tampoco es totalmente acotada: ninguna bola de radio $\tfrac12$ contiene dos carpas.

*Diagrama: **Carpas en $C[0,1]$: puntos de la bola unitaria a distancia 1 entre sí.** Arriba, el intervalo $[0,1]$ con cinco carpas de altura 1 sobre los intervalos $[\tfrac12,1]$, $[\tfrac13,\tfrac12]$, $[\tfrac14,\tfrac13]$, $[\tfrac15,\tfrac14]$ y $[\tfrac16,\tfrac15]$, de colores alternados, cada vez más angostas hacia el $0$. Abajo, el contraste: en $\mathbb R^2$ el disco unitario se cubre con finitas bolas de radio $\tfrac12$ (siete círculos pequeños), mientras que las carpas necesitarían una bola de radio $\tfrac12$ para cada una.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-diagrama-10))

El fenómeno es general: por el **teorema de Riesz**, en un espacio normado la bola cerrada unitaria es compacta si y solo si la dimensión es finita. Se demuestra en [Análisis funcional](https://aaramirez.github.io/mate-analisis-funcional/temario.html), junto con el teorema de Arzelà-Ascoli, que pide a los compactos de $C[a,b]$ ser equicontinuos: justo lo que les falta a las carpas. La completitud de $C[a,b]$ se demuestra en el [cap. 10](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html).

> **En la práctica.** **La compacidad en el cómputo.** `scipy.optimize.minimize` con cotas (*bounds*) y `scipy.optimize.differential_evolution` buscan en una caja cerrada y acotada, donde el [Corolario 3.22](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-weierstrass) garantiza que el óptimo existe. La **optimización global con aritmética de intervalos** (por ejemplo `mpmath.iv`) hace literalmente la demostración de [Lema 3.8](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-caja): parte la caja en subcajas, descarta las que no pueden contener el mínimo y refina las demás. Las **ε-redes** son ingeniería: el muestreo del punto más lejano (*farthest point sampling*) de las redes de nubes de puntos como PointNet++ elige una ε-red de la nube. En el asistente de demostración Lean, la biblioteca mathlib tiene `IsCompact`, `TotallyBounded`, `isCompact_iff_totallyBounded_isComplete` (el [Teorema 3.16](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-caracterizacion)), `Metric.isCompact_iff_isClosed_bounded` (Heine-Borel en espacios como $\mathbb R^n$) y `lebesgue_number_lemma_of_metric`.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Decide cuáles son compactos en $\mathbb R^2$: el círculo $S^1$; el semiplano $\{y\ge0\}$; la hipérbola $\{xy=1\}$; $\{(1/n,\,0):n\in\mathbb N\}\cup\{(0,0)\}$; $(\mathbb Q\cap[0,1])^2$; el triángulo cerrado de vértices $(0,0)$, $(1,0)$, $(0,1)$.

**Pista.** Heine-Borel: ¿cerrado?, ¿acotado? Para $(\mathbb Q\cap[0,1])^2$, busca un punto de acumulación que no esté.

**Solución.** $S^1$: compacto (cerrado y acotado). Semiplano: no, no es acotado. Hipérbola: no, es cerrada pero no acotada. $\{(1/n,0)\}\cup\{(0,0)\}$: compacto; es acotado, y su único punto de acumulación, el origen, pertenece. $(\mathbb Q\cap[0,1])^2$: no, porque $(\sqrt2/2,0)$ es de acumulación y no pertenece. El triángulo: compacto, es intersección de tres semiplanos cerrados y está dentro de $[0,1]^2$.

**Ejercicio 3.2** ★☆☆. En un conjunto $X$ con la métrica discreta, ¿qué subconjuntos son compactos? ¿Cuáles son totalmente acotados?

**Pista.** Mira el cubrimiento por bolas de radio $\tfrac12$.

**Solución.** Los compactos son exactamente los finitos: lo finito siempre es compacto, y un $K$ infinito tiene el cubrimiento $\{B(x,\tfrac12)\}_{x\in K}=\{\{x\}\}_{x\in K}$ sin subcubrimiento finito. Los totalmente acotados también son los finitos: con $\varepsilon=\tfrac12$ cada bola es un punto. Todo subconjunto es completo, así que la caracterización se cumple.

**Ejercicio 3.3** ★★☆. Demuestra que en un espacio métrico la unión de finitos compactos es compacta y que la intersección de cualquier familia no vacía de compactos es compacta.

**Pista.** Para la intersección: es un cerrado dentro de uno de los compactos.

**Solución.** Unión: un cubrimiento de $K_1\cup\cdots\cup K_p$ cubre cada $K_j$; tomando un subcubrimiento finito de cada uno y juntándolos queda uno finito. Intersección: cada $K_\alpha$ es cerrado ([Proposición 3.5](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-compacto-cerrado-acotado)), así que $\bigcap_\alpha K_\alpha$ es cerrado y está dentro de un $K_{\alpha_0}$ compacto; por [Lema 3.9](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-cerrado-en-compacto) es compacto.

**Ejercicio 3.4** ★★☆. Sean $K\subseteq\mathbb R^n$ compacto y $F\subseteq\mathbb R^n$ cerrado, disjuntos. Demuestra que $d(K,F)>0$. Muestra con dos cerrados disjuntos del plano que la hipótesis «compacto» no se puede quitar.

**Pista.** La función $x\mapsto d(x,F)$ es continua (de Lipschitz con constante 1) y positiva en $K$.

**Solución.** $g(x)=d(x,F)$ es continua y, como $F$ es cerrado, $g(x)>0$ si $x\notin F$. En el compacto $K$ alcanza un mínimo $g(x^*)>0$, y $d(K,F)=\min_Kg>0$. Sin compacidad: la hipérbola $\{xy=1,\ x>0\}$ y el eje $\{y=0\}$ son cerrados y disjuntos, y $d\bigl((t,1/t),(t,0)\bigr)=1/t\to0$.

**Ejercicio 3.5** ★★☆. Demuestra que todo espacio métrico compacto es separable.

**Pista.** Una $\tfrac1k$-red para cada $k$.

**Solución.** Por el [Teorema 3.16](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-caracterizacion), $X$ es totalmente acotado: para cada $k$ hay una $\tfrac1k$-red finita $R_k$. La unión $R=\bigcup_kR_k$ es numerable, y es densa: dado $x$ y $\varepsilon>0$, con $1/k<\varepsilon$ algún punto de $R_k$ está a distancia menor que $1/k$ de $x$.

**Ejercicio 3.6** ★★☆. Muestra que el cubrimiento $\bigl\{\bigl(\tfrac1{n+2},\tfrac1n\bigr)\bigr\}_{n\ge1}$ de $(0,1)$ no tiene número de Lebesgue.

**Pista.** ¿Qué intervalos del cubrimiento contienen al punto $\tfrac1m$? Mira el conjunto de dos puntos $\{\tfrac1m,\tfrac1{m-1}\}$.

**Solución.** El punto $\tfrac1m$, con $m\ge2$, está en $\bigl(\tfrac1{k+2},\tfrac1k\bigr)$ si y solo si $k<m<k+2$, es decir, solo en el intervalo de índice $k=m-1$, que es $\bigl(\tfrac1{m+1},\tfrac1{m-1}\bigr)$ y no contiene a $\tfrac1{m-1}$. Así, el conjunto $A_m=\{\tfrac1m,\tfrac1{m-1}\}$ ($m\ge3$) no cabe en ningún intervalo del cubrimiento, y su diámetro es $\tfrac1{m(m-1)}$. Dado $\delta>0$, para $m$ grande ese diámetro es menor que $\delta$: ningún $\delta$ es número de Lebesgue.

**Ejercicio 3.7** ★★★. Demuestra que $K$ es totalmente acotado si y solo si toda sucesión de $K$ tiene una subsucesión de Cauchy.

**Pista.** La ida es la extracción diagonal de (c) ⇒ (b); la vuelta, la construcción de puntos a distancia $\ge\varepsilon$ de (b) ⇒ (c).

**Solución.** (⇒) Es la parte (c) ⇒ (b) del [Teorema 3.16](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-caracterizacion) sin el último paso: la subsucesión diagonal es de Cauchy usando solo las redes finitas. (⇐) Si $K$ no fuera totalmente acotado, habría $\varepsilon>0$ y una sucesión con $d(x_j,x_m)\ge\varepsilon$ para $j\ne m$, sin subsucesiones de Cauchy.

**Ejercicio 3.8** ★★★. Sea $(X,d)$ compacto y $f:X\to X$ una isometría, $d(f(x),f(y))=d(x,y)$. Demuestra que $f$ es sobreyectiva. ¿Vale si $X$ no es compacto?

**Pista.** Si $x\notin f(X)$, que es compacto, $\varepsilon=d(x,f(X))>0$. Mira la órbita $x,f(x),f(f(x)),\dots$

**Solución.** $f(X)$ es compacto ([Teorema 3.21](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-imagen-compacta)), luego cerrado, y si $x\notin f(X)$ entonces $\varepsilon=d(x,f(X))>0$. Sea $x_m=f^m(x)$. Para $j<m$, $d(x_j,x_m)=d(x,x_{m-j})\ge\varepsilon$, porque $x_{m-j}\in f(X)$ y $f^j$ es isometría. La sucesión no tiene subsucesiones de Cauchy, contra la compacidad. Sin compacidad falla: $f(n)=n+1$ en $\mathbb N$ con la métrica usual es una isometría no sobreyectiva.

**Ejercicio 3.9** ★★★. Demuestra el teorema de Cantor de los compactos encajados en un espacio métrico: si $K_1\supseteq K_2\supseteq\cdots$ son compactos no vacíos, $\bigcap_mK_m\ne\varnothing$. Da un ejemplo en $\mathbb Q\cap[0,1]$ de cerrados (del espacio) no vacíos y encajados con intersección vacía.

**Pista.** Si la intersección fuera vacía, los complementos $X\setminus K_m$ cubrirían $K_1$.

**Solución.** Cada $K_m$ es cerrado ([Proposición 3.5](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-compacto-cerrado-acotado)). Si $\bigcap K_m=\varnothing$, los abiertos $X\setminus K_m$ cubren $X$ y, en particular, $K_1$. Finitos bastan y, como crecen con $m$, basta uno solo: $K_1\subseteq X\setminus K_N$. Pero $K_N\subseteq K_1$, así que $K_N=\varnothing$, contra la hipótesis. En $\mathbb Q\cap[0,1]$: $F_m=\{q:\ |q-\sqrt2/2|\le1/m\}$ son cerrados en el espacio, no vacíos y encajados, y su intersección es vacía porque $\sqrt2/2\notin\mathbb Q$.

## Con la IA

### Prompt para la IA: Ponme a prueba con compactos

```
Dame un subconjunto de $\mathbb R^n$ o de un espacio métrico menos común (la métrica discreta, $\mathbb Q$, $C[0,1]$ con el supremo). Yo diré si es compacto y por qué. Si digo que sí, pídeme qué criterio uso (Heine-Borel o completo y totalmente acotado) y verifica que el criterio se aplique en ese espacio. Si digo que no, pídeme un cubrimiento sin subcubrimiento finito o una sucesión sin subsucesión convergente.
```

### Prompt para la IA: Revisa mi demostración del número de Lebesgue

```
Te paso una demostración del lema del número de Lebesgue o de una aplicación (por ejemplo, el teorema de Heine). Revisa dónde se usa la compacidad, que la desigualdad triangular esté bien aplicada y que el δ no dependa del punto. Señala el primer error sin darme la demostración correcta.
```

## La idea clave

Un conjunto es compacto si de todo cubrimiento abierto se extrae uno finito. En un espacio métrico eso equivale a que toda sucesión tenga una subsucesión convergente dentro y a ser completo y totalmente acotado; en $\mathbb R^n$, donde acotado ya es totalmente acotado, se reduce a cerrado y acotado (Heine-Borel). El número de Lebesgue es la forma más útil de la finitud: una sola tolerancia que sirve en todo el espacio, y con ella las continuas alcanzan su máximo y son uniformemente continuas. **Compacto es lo que se puede cubrir con un número finito de piezas, y esa finitud convierte lo local en global.**

## Pruébate

### Pruébate

- **¿Qué hay que mostrar para probar que un conjunto **no** es compacto?**
  Respuesta: Un cubrimiento abierto sin subcubrimiento finito, o una sucesión sin subsucesiones que converjan a un punto del conjunto.
- **¿Por qué un conjunto infinito con la métrica discreta no es compacto, si es cerrado y acotado?**
  Respuesta: Porque no es totalmente acotado: las bolas de radio 1/2 son puntos y ninguna sobra en el cubrimiento.
- **¿Qué hipótesis de la caracterización falla en $\mathbb Q\cap[0,1]$?**
  Respuesta: La completitud: es totalmente acotado, pero las mitades de las aproximaciones de Herón son de Cauchy y tienden a $\sqrt2/2$, que no es racional.
- **¿Qué usa la demostración de que las cajas cerradas son compactas?**
  Respuesta: La partición en $2^n$ subcajas y la completitud de $\mathbb R$ en cada coordenada (intervalos encajados).
- **¿Para qué sirve el número de Lebesgue en el teorema de Heine?**
  Respuesta: Da un único δ tal que todo par de puntos a distancia menor que δ cabe en un mismo abierto donde f varía poco.
- **¿Por qué la bola cerrada de $C[0,1]$ no es compacta?**
  Respuesta: Porque contiene infinitas carpas a distancia 1 entre sí: no es totalmente acotada.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la distancia de Hausdorff entre dos compactos y por qué el espacio de los compactos de $\mathbb R^n$ con esa distancia es completo?
   Pista: busca «Hausdorff distance Blaschke selection theorem».
2. ¿Qué es un número de recubrimiento (*covering number*) y cómo aparece en las cotas de generalización del aprendizaje automático?
   Pista: busca «covering number generalization bound».
3. ¿Quién introdujo la palabra «compacto» y qué significaba al principio?
   Pista: busca «Fréchet compact 1906 history of compactness».
4. ¿Cómo encuentra un algoritmo de ramificación y acotación con aritmética de intervalos el mínimo global de una función en una caja?
   Pista: busca «interval branch and bound global optimization».
5. ¿Por qué el cubo de Hilbert $\prod_n[0,1/n]$ es compacto con la métrica de $\ell^2$, aunque esté en dimensión infinita?
   Pista: busca «Hilbert cube compact».

## Para saber más

### Para saber más

- [Heine–Borel theorem](https://en.wikipedia.org/wiki/Heine%E2%80%93Borel_theorem) · el teorema en ℝⁿ, su historia y por qué falla en otros espacios métricos, en inglés
- [Compact space](https://en.wikipedia.org/wiki/Compact_space) · las definiciones equivalentes de compacidad y sus ejemplos, en inglés
- [Totally bounded space](https://en.wikipedia.org/wiki/Totally_bounded_space) · las ε-redes y la caracterización de los compactos métricos, en inglés
- [Lebesgue's number lemma](https://en.wikipedia.org/wiki/Lebesgue%27s_number_lemma) · el enunciado, la demostración y sus aplicaciones, en inglés
- [Bolzano–Weierstrass theorem](https://en.wikipedia.org/wiki/Bolzano%E2%80%93Weierstrass_theorem) · la versión en ℝⁿ y la compacidad secuencial, en inglés
- [mathlib: Topology.MetricSpace.Bounded](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Topology/MetricSpace/Bounded.html) · Heine-Borel en espacios métricos, en el asistente de demostración Lean, en inglés
- [Henri Lebesgue en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Lebesgue/) · el matemático del número que lleva su nombre, en inglés

---

# Espacios topológicos y funciones continuas

*En los tres primeros capítulos todo se definió con bolas: abiertos, convergencia, continuidad, compacidad. Pero las demostraciones casi nunca usaron el número d(x, y); usaron qué conjuntos eran abiertos. Este capítulo se queda solo con eso: una familia de abiertos que cumple tres axiomas. Con ella vuelven la clausura, el interior y la frontera, aparecen topologías que ninguna métrica produce (la cofinita, la de Sorgenfrey, la de Zariski, el espacio de Sierpinski) y la continuidad se define sin ε ni δ: la preimagen de un abierto es abierta. Al final, el homeomorfismo dice cuándo dos espacios son el mismo, y por qué la taza y la rosquilla lo son y el círculo y el segmento no.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html) definió los abiertos de un espacio métrico con bolas, el [cap. 2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html) la continuidad con ε y δ, y el [cap. 3](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html) la compacidad con cubrimientos por abiertos. La distancia sirvió para decidir qué es abierto y después casi no se usó: este capítulo se queda solo con los abiertos.

## Los axiomas de los abiertos y por qué son esos

> **Imagínalo así.** Un mapa sin escala no sirve para medir distancias, pero dice qué calle está junto a qué plaza. La topología es ese mapa: dice qué está **cerca** de qué, sin decir a cuántos metros, y lo que guarda son las «zonas», los abiertos.

En un espacio métrico $(X,d)$, los abiertos del [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html) cumplen tres propiedades: $\varnothing$ y $X$ son abiertos; la unión de cualquier familia de abiertos es abierta; la intersección de dos abiertos (y por inducción, de finitos) es abierta. La tercera exige finitos: los intervalos $(-1/n,1/n)$ son abiertos de $\mathbb R$ y su intersección es $\{0\}$, que no lo es.

*Diagrama: **Por qué solo intersecciones finitas.** Los intervalos $(-1/n,1/n)$ para $n=1,\dots,6$, apilados y cada vez más cortos alrededor de $0$. Su intersección, abajo en naranja, es el punto $0$: no contiene ningún $(-\varepsilon,\varepsilon)$, así que no es abierto.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#04-diagrama-1))

**Definición 4.1** (espacio topológico). Una **topología** (*topology*) sobre un conjunto $X$ es una familia $\mathcal T$ de subconjuntos de $X$ tal que

1. $\varnothing\in\mathcal T$ y $X\in\mathcal T$;
2. si $U_i\in\mathcal T$ para todo $i$ de un conjunto de índices $I$ cualquiera, entonces $\bigcup_{i\in I}U_i\in\mathcal T$;
3. si $U,V\in\mathcal T$, entonces $U\cap V\in\mathcal T$.

El par $(X,\mathcal T)$ es un **espacio topológico** (*topological space*), y los elementos de $\mathcal T$ son sus **abiertos** (*open sets*). Una **vecindad** (*neighborhood*) de $x$ es un abierto que contiene a $x$.

Son los axiomas que usan las demostraciones del análisis. La unión arbitraria permite decir «es abierto si cada punto tiene una vecindad adentro»: el conjunto es la unión de esas vecindades. La intersección finita es el «tomar el menor de dos δ» de las pruebas con ε.

**Proposición 4.2** (la topología de una métrica). Si $(X,d)$ es un espacio métrico, la familia $\mathcal T_d$ de los $U\subseteq X$ tales que para cada $x\in U$ hay $r>0$ con $B(x,r)\subseteq U$ es una topología, la **topología métrica** (*metric topology*).

**Demostración · [Proposición 4.2](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#top04-metrica).** $\varnothing$ cumple la condición porque no tiene puntos, y $X$ porque toda bola está en $X$. Si $x\in\bigcup_iU_i$, entonces $x\in U_j$ para algún $j$ y hay $B(x,r)\subseteq U_j\subseteq\bigcup_iU_i$. Si $x\in U\cap V$, hay $B(x,r_1)\subseteq U$ y $B(x,r_2)\subseteq V$, y con $r=\min(r_1,r_2)$ se tiene $B(x,r)\subseteq U\cap V$. $\blacksquare$

∎

Dos métricas equivalentes ([cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html)) dan la misma topología. Un espacio topológico es **metrizable** (*metrizable*) si su topología es $\mathcal T_d$ para alguna métrica $d$; cuándo pasa eso es una pregunta del [cap. 6](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html).

**Definición 4.3** (más fina y más gruesa). Si $\mathcal T_1\subseteq\mathcal T_2$ son topologías sobre $X$, se dice que $\mathcal T_2$ es **más fina** (*finer*) que $\mathcal T_1$, y $\mathcal T_1$ **más gruesa** (*coarser*) que $\mathcal T_2$.

**Observación 4.4** (Zoológico de espacios (entra en el cap. 4): el espacio de Sierpinski). Sobre $X=\{0,1\}$, la familia $\mathcal T=\{\varnothing,\{1\},\{0,1\}\}$ es una topología: es el **espacio de Sierpinski** (*Sierpiński space*). No viene de ninguna métrica: en un métrico, si $d(0,1)=r$, la bola $B(0,r)=\{0\}$ sería abierta. Aquí toda vecindad de $0$ contiene a $1$, pero $1$ tiene una vecindad sin $0$: la cercanía no es simétrica. Vuelve en el [cap. 6](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html) (cumple el axioma T₀ y no el T₁), en el [cap. 7](https://aaramirez.github.io/mate-topologia/07-conexidad.html) (es conexo) y en el [cap. 8](https://aaramirez.github.io/mate-topologia/08-compacidad.html) (es compacto, como todo espacio finito).

**Observación 4.5** (Zoológico de espacios (entra en el cap. 4): el espacio de cuatro puntos). Sobre $X=\{a,b,c,d\}$ tomamos

$$
\mathcal T=\{\varnothing,\{a\},\{a,b\},\{c\},\{a,c\},\{a,b,c\},X\}.\tag{4.1}
$$

Es una topología: las uniones de dos abiertos que no dan uno de los dos son $\{a,c\}$ y $\{a,b,c\}$, que están; las intersecciones, $\{a\}$ y $\varnothing$. El punto $d$ solo está en $X$. Es el ejemplo de partida del laboratorio de abajo y vuelve en el [cap. 6](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html), donde no es T₁.

*Diagrama: **El espacio de cuatro puntos.** Los puntos $b$, $a$, $c$ y $d$ dentro del rectángulo punteado $X$. Los abiertos son óvalos: $\{a,b\}$ y $\{a,c\}$ se cruzan en $\{a\}$, y $d$ no está en ninguno. Abajo, los siete abiertos y sus complementos, los siete cerrados.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#04-diagrama-2))

> **Laboratorio interactivo: Un espacio finito de cuatro puntos: marca los abiertos y la página dice si cumplen los axiomas, y calcula la clausura de cualquier conjunto**
>
> Los 16 subconjuntos de $X=\{a,b,c,d\}$, ordenados por tamaño, con el espacio de cuatro puntos marcado. Toca nodos para agregar o quitar abiertos: la unión o intersección que falte se marca en naranja. Cuando es topología, elige $A$ y mira su clausura (anillo verde), su interior (anillo azul) y su frontera, que se definen en la sección 3.
>
> Toca un nodo para marcarlo o desmarcarlo como abierto. Elige A con las casillas. «Completar» agrega las uniones e intersecciones que falten hasta que la familia sea una topología.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#04-lab-1

## Ejemplos: la discreta, la indiscreta, la cofinita, la recta de Sorgenfrey y la topología de Zariski

**Ejemplo 4.6** (la discreta y la indiscreta). La **topología discreta** (*discrete topology*) es $\mathcal P(X)$: todo subconjunto es abierto. La **indiscreta** (*indiscrete* o *trivial topology*) es $\{\varnothing,X\}$. Toda topología está entre las dos.

**Observación 4.7** (Zoológico de espacios (vuelve en el cap. 4): la métrica discreta da la topología discreta). La métrica discreta del [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html), $d(x,y)=1$ si $x\ne y$, tiene $B(x,1/2)=\{x\}$: cada punto es abierto, y todo conjunto, unión de sus puntos, también. La indiscreta, con dos puntos o más, no es metrizable: $B(x,d(x,y))$ sería un abierto con $x$ y sin $y$.

**Proposición 4.8** (la topología cofinita). Sobre un conjunto $X$, la familia $\mathcal T_{cf}=\{\varnothing\}\cup\{U\subseteq X:\ X\setminus U\text{ es finito}\}$ es una topología, la **topología cofinita** (*cofinite topology*). Sus cerrados son $X$ y los conjuntos finitos.

**Demostración · [Proposición 4.8](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#top04-cofinita).** $X\setminus X=\varnothing$ es finito. Si algún $U_j\ne\varnothing$, entonces $X\setminus\bigcup_iU_i\subseteq X\setminus U_j$ es finito (si todos son vacíos, la unión es $\varnothing$). Si $U,V\in\mathcal T_{cf}$ y uno es vacío, $U\cap V=\varnothing$; si no, $X\setminus(U\cap V)=(X\setminus U)\cup(X\setminus V)$ es unión de dos finitos, finito. $\blacksquare$

∎

**Observación 4.9** (Zoológico de espacios (entra en el cap. 4): la topología cofinita en ℝ). En $\mathbb R$ con la cofinita, dos abiertos no vacíos siempre se cortan, porque $\mathbb R$ no es unión de dos finitos; es más gruesa que la usual y no es metrizable. Vuelve en el [cap. 6](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html), donde es T₁ y no Hausdorff y la sucesión $x_n=n$ converge a todos los puntos a la vez; en el [cap. 7](https://aaramirez.github.io/mate-topologia/07-conexidad.html), donde es conexa, y en el [cap. 8](https://aaramirez.github.io/mate-topologia/08-compacidad.html), donde es compacta.

**Definición 4.10** (la recta de Sorgenfrey). La **recta de Sorgenfrey** $\mathbb R_\ell$ (*Sorgenfrey line* o *lower limit topology*) es $\mathbb R$ con la topología cuyos abiertos son las uniones de intervalos $[a,b)$, con $a<b$.

Que sea una topología lo da el [Teorema 4.23](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#top04-criterio-base) de la sección 5.

**Proposición 4.11** (Sorgenfrey es más fina que la usual). Todo abierto usual de $\mathbb R$ es abierto en $\mathbb R_\ell$, pero $[a,b)$ es abierto en $\mathbb R_\ell$ y no en la usual. Además, $[a,b)$ es cerrado en $\mathbb R_\ell$.

**Demostración · [Proposición 4.11](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#top04-sorg-fina).** Cada intervalo abierto es unión de intervalos de Sorgenfrey:

$$
(a,b)=\bigcup_{n\ge n_0}\Big[a+\tfrac1n,\ b\Big),\tag{4.2}
$$

con $n_0$ tal que $1/n_0<b-a$. El intervalo $[a,b)$ no es abierto usual porque ningún $(a-\varepsilon,a+\varepsilon)$ cabe en él. Por último, el complemento de $[a,b)$ es

$$
(-\infty,a)\cup[b,\infty)=\bigcup_{n\ge1}[a-n,\ a-n+1)\ \cup\ \bigcup_{n\ge0}[b+n,\ b+n+1),
$$

una unión de abiertos de $\mathbb R_\ell$; así $[a,b)$ es cerrado. $\blacksquare$

∎

*Diagrama: **Los intervalos $[a,b)$ son abiertos y cerrados en $\mathbb R_\ell$.** Arriba, $[a,b)$, un básico. En medio, su complemento cubierto por básicos verdes. Abajo, $(a,b)$ como unión de los $[a+1/n,b)$.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#04-diagrama-4))

**Observación 4.12** (Zoológico de espacios (entra en el cap. 4): la recta de Sorgenfrey). En $\mathbb R_\ell$ hay abiertos y cerrados distintos de $\varnothing$ y $\mathbb R$, cosa que en la recta usual no pasa ([Análisis real, cap. 4](https://aaramirez.github.io/mate-analisis-real/04-compactos-y-conexos.html)). La sucesión $1/n$ converge a $0$, pero $-1/n$ no: $[0,1)$ no contiene ningún término. Vuelve en el [cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html) (primer numerable y separable, no segundo numerable), en el [cap. 6](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html) (normal, aunque su cuadrado no), en el [cap. 7](https://aaramirez.github.io/mate-topologia/07-conexidad.html) (totalmente disconexa) y en el [cap. 8](https://aaramirez.github.io/mate-topologia/08-compacidad.html) ($[0,1]$ no es compacto en $\mathbb R_\ell$).

**Definición 4.13** (la topología de Zariski). En $\mathbb R^n$, un conjunto es **cerrado de Zariski** (*Zariski closed*) si es el conjunto de ceros comunes $Z(S)=\{x\in\mathbb R^n:\ p(x)=0\ \text{para todo }p\in S\}$ de alguna familia $S$ de polinomios en $n$ variables. La **topología de Zariski** (*Zariski topology*) tiene por abiertos los complementos de esos conjuntos.

Es una topología: $Z(\{1\})=\varnothing$, $Z(\{0\})=\mathbb R^n$, $\bigcap_iZ(S_i)=Z(\bigcup_iS_i)$ y $Z(S)\cup Z(S')=Z(\{pq:\ p\in S,\ q\in S'\})$, porque $p(x)q(x)=0$ si y solo si alguno se anula.

**Proposición 4.14** (Zariski en ℝ y en ℝ²). En $\mathbb R$ la topología de Zariski coincide con la cofinita. En $\mathbb R^2$ no: hay cerrados de Zariski infinitos y distintos de $\mathbb R^2$.

**Demostración · [Proposición 4.14](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#top04-zariski-r).** En $\mathbb R$, un polinomio no nulo de grado $m$ tiene a lo sumo $m$ raíces. Si $S$ tiene algún polinomio no nulo, $Z(S)$ está dentro de sus raíces y es finito; si no, $Z(S)=\mathbb R$. Recíprocamente, un finito $\{a_1,\dots,a_k\}$ es $Z(\{(x-a_1)\cdots(x-a_k)\})$, y $\varnothing=Z(\{1\})$. Los cerrados de Zariski son, entonces, $\mathbb R$ y los finitos: los de la cofinita. En $\mathbb R^2$, el eje $\{y=0\}=Z(\{y\})$ es cerrado de Zariski, infinito y distinto de $\mathbb R^2$; en la cofinita de $\mathbb R^2$ no sería cerrado. $\blacksquare$

∎

**Observación 4.15** (Zoológico de espacios (entra en el cap. 4): la topología de Zariski). En $\mathbb R$ hereda las rarezas de la cofinita. Vuelve en el [cap. 6](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html) como ejemplo, nacido de la geometría algebraica, de un espacio que no es Hausdorff.

*Diagrama: **Cinco topologías sobre ℝ, de la más fina a la más gruesa.** Filas: discreta, Sorgenfrey, usual, cofinita (que en ℝ es la de Zariski) e indiscreta. Columnas: si $(0,1)$, $[0,1)$ y $\{0\}$ son abiertos y si $\{0\}$ es cerrado. La flecha marca el orden de finura.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#04-diagrama-3))

## Puntos de acumulación, cerrados, interior, exterior y frontera

El vocabulario del [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html) se traslada palabra por palabra si «bola alrededor de $x$» se cambia por «vecindad de $x$».

**Definición 4.16** (cerrado, interior, clausura, frontera). Sea $(X,\mathcal T)$ un espacio topológico y $A\subseteq X$.

- $A$ es **cerrado** (*closed*) si $X\setminus A$ es abierto.
- El **interior** $A^\circ$ (*interior*) es la unión de todos los abiertos contenidos en $A$; el **exterior** (*exterior*) es el interior de $X\setminus A$.
- La **clausura** $\overline A$ (*closure*) es la intersección de todos los cerrados que contienen a $A$.
- La **frontera** $\partial A$ (*boundary*) es $\overline A\setminus A^\circ$.
- $x$ es **punto de acumulación** (*limit point*) de $A$ si toda vecindad de $x$ contiene un punto de $A$ distinto de $x$; $A'$ es el conjunto de esos puntos.

$A^\circ$ es el mayor abierto dentro de $A$, y $\overline A$, el menor cerrado que contiene a $A$ (los cerrados son estables por intersecciones arbitrarias).

**Proposición 4.17** (la clausura con vecindades). Para $A\subseteq X$ y $x\in X$:

1. $x\in\overline A$ si y solo si toda vecindad de $x$ corta a $A$;
2. $\overline A=A\cup A'$, y $A$ es cerrado si y solo si $A'\subseteq A$;
3. $A^\circ=X\setminus\overline{X\setminus A}$, y $\partial A=\overline A\cap\overline{X\setminus A}$.

**Demostración · [Proposición 4.17](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#top04-clausura-vecindades).** (1) Si una vecindad $U$ de $x$ no corta a $A$, entonces $X\setminus U$ es un cerrado que contiene a $A$ y no a $x$, así que $x\notin\overline A$. Recíprocamente, si $x\notin\overline A$, hay un cerrado $F\supseteq A$ con $x\notin F$, y $X\setminus F$ es una vecindad de $x$ que no corta a $A$.

(2) Si $x\in\overline A\setminus A$, toda vecindad de $x$ corta a $A$ por (1), y el punto de corte no es $x$, porque $x\notin A$: $x\in A'$. Así $\overline A\subseteq A\cup A'$. Al revés, $A\subseteq\overline A$, y si $x\in A'$ toda vecindad corta a $A$, así que $x\in\overline A$ por (1). Entonces $A$ es cerrado si y solo si $A=\overline A=A\cup A'$, es decir, si $A'\subseteq A$.

(3) $x\in A^\circ$ si y solo si alguna vecindad de $x$ está dentro de $A$, es decir, alguna vecindad no corta a $X\setminus A$, que por (1) es $x\notin\overline{X\setminus A}$. Luego $\partial A=\overline A\setminus A^\circ=\overline A\cap\overline{X\setminus A}$. $\blacksquare$

∎

*Diagrama: **Interior, frontera y exterior.** Un conjunto $A$ del plano; el borde continuo pertenece a $A$ y el punteado no. El punto $p$ tiene una vecindad dentro de $A$; toda vecindad de $q$ toca a $A$ y a su complemento; $r$ tiene una vecindad fuera de $A$. Los tres pedazos reparten el plano.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#04-diagrama-5))

**Ejemplo 4.18** (la misma A en tres topologías). Sea $A=(0,1)\subseteq\mathbb R$.

- En la usual, $\overline A=[0,1]$, $A^\circ=(0,1)$ y $\partial A=\{0,1\}$.
- En $\mathbb R_\ell$, la vecindad $[1,2)$ de $1$ no corta a $A$, así que $1\notin\overline A$; en cambio, todo $[0,\varepsilon)$ corta a $(0,1)$, así que $0\in\overline A$. Como $A$ es abierto, $A^\circ=A$. Resulta $\overline A=[0,1)$ y $\partial A=\{0\}$.
- En la cofinita, todo abierto no vacío es complemento de un finito y corta al infinito $A$: $\overline A=\mathbb R$. Y $A$ no contiene ningún abierto no vacío: $A^\circ=\varnothing$ y $\partial A=\mathbb R$.

En el espacio de cuatro puntos [(4.1)](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#eq:top04-cuatro), la clausura de $\{a\}$ es $\{a,b,d\}$, el menor cerrado que contiene a $a$, y $d$ está en la clausura de todo conjunto no vacío. En los métricos la clausura se describe con sucesiones ([cap. 2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html)); en general no alcanzan, como muestra la cofinita en el [cap. 6](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html).

## Los operadores de clausura e interior y los axiomas de Kuratowski

Una topología también se puede dar por su operador de clausura, como observó Kazimierz Kuratowski en 1922.

**Teorema 4.19** (propiedades de la clausura). En todo espacio topológico, la clausura cumple, para $A,B\subseteq X$:

- (K1) $\overline\varnothing=\varnothing$;
- (K2) $A\subseteq\overline A$;
- (K3) $\overline{\overline A}=\overline A$;
- (K4) $\overline{A\cup B}=\overline A\cup\overline B$.

**Demostración · [Teorema 4.19](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#top04-kuratowski-1).** (K1) $\varnothing$ es cerrado, porque su complemento $X$ es abierto, y es el menor cerrado que contiene a $\varnothing$. (K2) $\overline A$ es intersección de conjuntos que contienen a $A$. (K3) $\overline A$ es cerrado, así que es el menor cerrado que lo contiene: $\overline{\overline A}=\overline A$.

(K4) Si $A\subseteq B$, todo cerrado que contiene a $B$ contiene a $A$, así que $\overline A\subseteq\overline B$: la clausura es monótona. Como $A$ y $B$ están en $A\cup B$, la monotonía da $\overline A\cup\overline B\subseteq\overline{A\cup B}$. Al revés, $\overline A\cup\overline B$ es cerrado (unión de dos cerrados: su complemento es la intersección de dos abiertos) y contiene a $A\cup B$; como $\overline{A\cup B}$ es el menor cerrado con esa propiedad, $\overline{A\cup B}\subseteq\overline A\cup\overline B$. $\blacksquare$

∎

Y vale la vuelta: cuatro propiedades así determinan una única topología.

**Definición 4.20** (operador de clausura de Kuratowski). Un **operador de clausura de Kuratowski** (*Kuratowski closure operator*) sobre $X$ es una función $c:\mathcal P(X)\to\mathcal P(X)$ que cumple (K1)–(K4) con $c(A)$ en lugar de $\overline A$.

**Teorema 4.21** (Kuratowski). Sea $c$ un operador de clausura de Kuratowski sobre $X$. Entonces

$$
\mathcal T_c=\{X\setminus A:\ A\subseteq X,\ c(A)=A\}\tag{4.3}
$$

es una topología sobre $X$, y la clausura de cada $A$ en $(X,\mathcal T_c)$ es $c(A)$. Además, si se parte de una topología $\mathcal T$ y $c$ es su clausura, entonces $\mathcal T_c=\mathcal T$.

La idea: los conjuntos con $c(A)=A$ hacen de cerrados; K4 da las uniones finitas, la monotonía las intersecciones, y K2 y K3 que $c(A)$ es el menor que contiene a $A$.

**Demostración · [Teorema 4.21](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#top04-kuratowski-2).** Llamemos **$c$-cerrados** a los $A$ con $c(A)=A$; $\mathcal T_c$ es la familia de sus complementos.

*Monotonía.* Si $A\subseteq B$, entonces $B=A\cup B$ y por (K4) $c(B)=c(A)\cup c(B)\supseteq c(A)$.

*Los extremos.* Por (K1), $\varnothing$ es $c$-cerrado, así que $X\in\mathcal T_c$. Por (K2), $X\subseteq c(X)\subseteq X$, así que $X$ es $c$-cerrado y $\varnothing\in\mathcal T_c$.

*Uniones finitas de $c$-cerrados.* Si $A$ y $B$ son $c$-cerrados, (K4) da $c(A\cup B)=c(A)\cup c(B)=A\cup B$. Pasando a complementos, la intersección de dos elementos de $\mathcal T_c$ está en $\mathcal T_c$.

*Intersecciones arbitrarias de $c$-cerrados.* Sean $A_i$ $c$-cerrados y $A=\bigcap_iA_i$. Para cada $i$, $A\subseteq A_i$, y por monotonía $c(A)\subseteq c(A_i)=A_i$. Entonces $c(A)\subseteq\bigcap_iA_i=A$, y por (K2) $c(A)=A$. Pasando a complementos, la unión de cualquier familia de $\mathcal T_c$ está en $\mathcal T_c$. Así $\mathcal T_c$ es una topología, y sus cerrados son los $c$-cerrados.

*La clausura es $c$.* Por (K3), $c(A)$ es $c$-cerrado, y por (K2) contiene a $A$: es un cerrado de $\mathcal T_c$ que contiene a $A$, así que $\overline A\subseteq c(A)$. Si $F$ es cualquier cerrado de $\mathcal T_c$ con $A\subseteq F$, la monotonía da $c(A)\subseteq c(F)=F$. Luego $c(A)$ está en todos los cerrados que contienen a $A$, y $c(A)\subseteq\overline A$.

*De ida y vuelta.* Si $c$ es la clausura de $\mathcal T$, los $c$-cerrados son los $A$ con $\overline A=A$, que son exactamente los cerrados de $\mathcal T$ por la [Proposición 4.17](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#top04-clausura-vecindades). Sus complementos son los abiertos de $\mathcal T$: $\mathcal T_c=\mathcal T$. $\blacksquare$

∎

*Diagrama: **Dar los abiertos o dar la clausura es lo mismo.** La flecha de arriba lleva la topología $\mathcal T$ a su clausura; la de abajo lleva el operador $c$ a los complementos de los conjuntos con $c(A)=A$. En el centro, los axiomas (K1)–(K4), que hacen inversas a las dos flechas.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#04-diagrama-6))

Con el interior pasa lo mismo, cambiando uniones por intersecciones, y $A^\circ=X\setminus\overline{X\setminus A}$ traduce un sistema en el otro. En el espacio de Sierpinski, $c(\{1\})=\{0,1\}$ y $c(\{0\})=\{0\}$ lo dicen todo.

## Bases y subbases: generar una topología con pocos abiertos

La topología de $\mathbb R^2$ se describe como «las uniones de bolas». Esa es la idea de base.

**Definición 4.22** (base de una topología). Una **base** (*basis*) de una topología $\mathcal T$ es una familia $\mathcal B\subseteq\mathcal T$ tal que todo abierto es una unión de elementos de $\mathcal B$. Sus elementos se llaman **básicos**.

Equivalentemente, para cada abierto $U$ y cada $x\in U$ hay un básico $B$ con $x\in B\subseteq U$.

No toda familia es base de alguna topología: los $(n,n+2)$ con $n$ entero cubren $\mathbb R$, pero $(0,2)\cap(1,3)=(1,2)$ no es unión de ellos.

**Teorema 4.23** (criterio de base). Sea $\mathcal B$ una familia de subconjuntos de $X$ tal que

- (B1) todo $x\in X$ está en algún $B\in\mathcal B$;
- (B2) si $x\in B_1\cap B_2$ con $B_1,B_2\in\mathcal B$, hay un $B_3\in\mathcal B$ con $x\in B_3\subseteq B_1\cap B_2$.

Entonces la familia $\mathcal T_{\mathcal B}$ de las uniones de elementos de $\mathcal B$ (incluida la unión vacía) es una topología, y $\mathcal B$ es una base de ella. Es la menor topología que contiene a $\mathcal B$.

**Demostración · [Teorema 4.23](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#top04-criterio-base).** La unión vacía da $\varnothing\in\mathcal T_{\mathcal B}$, y por (B1) $X$ es la unión de todos los básicos. Una unión de uniones de básicos es una unión de básicos. Queda la intersección: sean $U=\bigcup_iB_i$ y $V=\bigcup_jB'_j$ en $\mathcal T_{\mathcal B}$ y $x\in U\cap V$. Entonces $x\in B_i\cap B'_j$ para algún $i$ y algún $j$, y (B2) da un $B_x\in\mathcal B$ con $x\in B_x\subseteq B_i\cap B'_j\subseteq U\cap V$. Así $U\cap V=\bigcup_{x\in U\cap V}B_x$ es una unión de básicos. Por último, toda topología que contiene a $\mathcal B$ contiene sus uniones, es decir, contiene a $\mathcal T_{\mathcal B}$. $\blacksquare$

∎

*Diagrama: **La condición (B2) del criterio de base.** En la zona común de dos básicos $B_1$ y $B_2$, el punto $x$ tiene un básico $B_3$ (naranja) que cabe en $B_1\cap B_2$.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#04-diagrama-7))

**Ejemplo 4.24** (tres bases conocidas). (a) Los intervalos $(a,b)$ cumplen (B1) y (B2) y generan la usual. (b) Los $[a,b)$ también, porque $[a,b)\cap[c,d)$ es vacío o es $[\max(a,c),\min(b,d))$: generan $\mathbb R_\ell$, y queda justificada la [Definición 4.10](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#top04-sorgenfrey). (c) Los $(p,q)$ con $p,q\in\mathbb Q$ son una base numerable de la usual, punto de partida del [cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html).

**Proposición 4.25** (comparar topologías con bases). Sean $\mathcal B$ y $\mathcal B'$ bases de $\mathcal T$ y $\mathcal T'$ sobre $X$. Entonces $\mathcal T\subseteq\mathcal T'$ si y solo si para cada $B\in\mathcal B$ y cada $x\in B$ hay un $B'\in\mathcal B'$ con $x\in B'\subseteq B$.

**Demostración · [Proposición 4.25](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#top04-comparar).** Si $\mathcal T\subseteq\mathcal T'$, cada $B\in\mathcal B$ es abierto de $\mathcal T'$, y como $\mathcal B'$ es base de $\mathcal T'$, hay $B'$ con $x\in B'\subseteq B$. Recíprocamente, si $U\in\mathcal T$ y $x\in U$, hay $B\in\mathcal B$ con $x\in B\subseteq U$ y, por hipótesis, $B'\in\mathcal B'$ con $x\in B'\subseteq B\subseteq U$. Entonces $U$ es unión de elementos de $\mathcal B'$ y está en $\mathcal T'$. $\blacksquare$

∎

Con ella, la [Proposición 4.11](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#top04-sorg-fina) se lee en una línea: en $(a,b)$ y alrededor de $x$ cabe $[x,b)$, pero en $[0,1)$ alrededor de $0$ no cabe ningún $(c,d)$.

**Definición 4.26** (subbase). Una **subbase** (*subbasis*) sobre $X$ es una familia $\mathcal S$ de subconjuntos cuya unión es $X$. La topología **generada** por $\mathcal S$ es la formada por las uniones de intersecciones finitas de elementos de $\mathcal S$.

**Proposición 4.27** (de la subbase a la base). Si $\mathcal S$ es una subbase, la familia $\mathcal B$ de las intersecciones finitas $S_1\cap\cdots\cap S_k$ de elementos de $\mathcal S$ es base de una topología, la menor que contiene a $\mathcal S$.

**Demostración · [Proposición 4.27](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#top04-subbase-base).** (B1): todo $x$ está en algún $S\in\mathcal S$, que es una intersección de un solo elemento. (B2): la intersección de dos intersecciones finitas, $(S_1\cap\cdots\cap S_k)\cap(S'_1\cap\cdots\cap S'_m)$, es otra intersección finita, así que se puede tomar $B_3=B_1\cap B_2$. Por el [Teorema 4.23](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#top04-criterio-base), las uniones de elementos de $\mathcal B$ forman una topología. Toda topología que contiene a $\mathcal S$ contiene sus intersecciones finitas y las uniones de estas: es la menor. $\blacksquare$

∎

*Diagrama: **De la subbase a la topología, en dos pasos.** Subbase, intersecciones finitas (base), uniones (topología), con tres ejemplos: las semirrectas abiertas dan la usual, las semirrectas $(-\infty,b)$ y $[a,\infty)$ dan $\mathbb R_\ell$, y las bolas ya son base.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#04-diagrama-8))

> **Laboratorio interactivo: Bases y subbases: elige unos intervalos de la recta como subbase y mira cómo las intersecciones finitas y las uniones generan la topología; cambia a intervalos [a, b) y mira aparecer la recta de Sorgenfrey**
>
> La subbase son semirrectas, $(a,\infty)$ o $[a,\infty)$, y $(-\infty,b)$; su intersección es un básico alrededor de $x$. Elige $U$, mueve $x$ dentro de él y achica $\delta$: $U$ es abierto si en cada punto cabe un básico. Con la primera subbase, $[0,1)$ falla en $0$; con la segunda pasa.
>
> Mueve x por la recta y achica δ. Para que U sea abierto, en cada punto x de U tiene que caber un básico que contenga a x. Cambia la subbase y mira qué conjuntos pasan a ser abiertos.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#04-lab-3

## La topología relativa de un subconjunto

Los abiertos del círculo $S^1$ son sus cortes con los abiertos del plano. Así hereda su topología todo subconjunto.

**Definición 4.28** (topología relativa). Si $(X,\mathcal T)$ es un espacio topológico e $Y\subseteq X$, la **topología relativa** (*subspace topology*) es

$$
\mathcal T_Y=\{U\cap Y:\ U\in\mathcal T\}.\tag{4.4}
$$

Con ella, $Y$ es un **subespacio** (*subspace*) de $X$.

**Proposición 4.29** (propiedades de la topología relativa). Sea $Y\subseteq X$.

1. $\mathcal T_Y$ es una topología sobre $Y$.
2. Los cerrados de $Y$ son los $F\cap Y$ con $F$ cerrado en $X$.
3. Si $Y$ es abierto en $X$, todo abierto de $Y$ es abierto de $X$; si $Y$ es cerrado en $X$, todo cerrado de $Y$ es cerrado de $X$.

**Demostración · [Proposición 4.29](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#top04-relativa-prop).** (1) $\varnothing=\varnothing\cap Y$ e $Y=X\cap Y$. Las operaciones se distribuyen: $\bigcup_i(U_i\cap Y)=(\bigcup_iU_i)\cap Y$ y $(U\cap Y)\cap(V\cap Y)=(U\cap V)\cap Y$.

(2) $A\subseteq Y$ es cerrado en $Y$ si y solo si $Y\setminus A=U\cap Y$ con $U$ abierto en $X$, si y solo si $A=Y\setminus(U\cap Y)=(X\setminus U)\cap Y$, con $X\setminus U$ cerrado en $X$.

(3) Si $Y$ es abierto, $U\cap Y$ es intersección de dos abiertos de $X$. Si $Y$ es cerrado, $F\cap Y$ es intersección de dos cerrados de $X$. $\blacksquare$

∎

**Ejemplo 4.30** (abiertos y cerrados relativos). (a) En $Y=[0,1)\subseteq\mathbb R$, el conjunto $[0,1/2)=(-1,1/2)\cap Y$ es abierto en $Y$ aunque no en $\mathbb R$, y $[1/2,1)=[1/2,2]\cap Y$ es cerrado en $Y$ aunque no en $\mathbb R$. (b) En $\mathbb Z\subseteq\mathbb R$, cada punto es $\{n\}=(n-\tfrac12,n+\tfrac12)\cap\mathbb Z$: la topología relativa es la discreta. (c) En $\mathbb Q$, $(-\sqrt2,\sqrt2)\cap\mathbb Q=[-\sqrt2,\sqrt2]\cap\mathbb Q$ es abierto y cerrado: el hueco de $\sqrt2$ del [cap. 2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html) otra vez.

*Diagrama: **Lo abierto depende de dónde se mire.** El subespacio $Y=[0,1)$; $(-1,1/2)\cap Y=[0,1/2)$ es abierto en $Y$, y $[1/2,2]\cap Y=[1/2,1)$ es cerrado en $Y$; ninguno de los dos lo es en ℝ.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#04-diagrama-9))

En un métrico, la topología relativa es la de la métrica restringida, porque $B_Y(y,r)=B(y,r)\cap Y$: por eso el [cap. 3](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html) trató los subconjuntos de $\mathbb R^n$ como métricos.

## Funciones continuas, abiertas y homeomorfismos: cuándo dos espacios son el mismo

El [cap. 2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html) demostró que, en los métricos, continua con ε y δ equivale a que la preimagen de cada abierto sea abierta. Esa forma no usa la distancia y se vuelve la definición.

**Definición 4.31** (función continua). Una función $f:(X,\mathcal T_X)\to(Y,\mathcal T_Y)$ es **continua** (*continuous*) si $f^{-1}(V)\in\mathcal T_X$ para todo $V\in\mathcal T_Y$. Es **continua en $x$** si para cada vecindad $V$ de $f(x)$ hay una vecindad $U$ de $x$ con $f(U)\subseteq V$.

Basta revisar los abiertos de una subbase del codominio, porque la preimagen respeta uniones e intersecciones.

**Teorema 4.32** (cuatro caras de la continuidad). Para $f:X\to Y$ entre espacios topológicos son equivalentes:

1. $f$ es continua: la preimagen de cada abierto es abierta;
2. la preimagen de cada cerrado es cerrada;
3. $f(\overline A)\subseteq\overline{f(A)}$ para todo $A\subseteq X$;
4. $f$ es continua en cada punto de $X$.

La idea: (1) y (2) se pasan por complementos; (3) dice que los puntos pegados a $A$ van a puntos pegados a $f(A)$; (4) es la versión local, la de ε y δ en un métrico.

**Demostración · [Teorema 4.32](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#top04-continuidad-equiv).** (1 ⇔ 2) $f^{-1}(Y\setminus F)=X\setminus f^{-1}(F)$: la preimagen de un complemento es el complemento de la preimagen.

(2 ⇒ 3) El conjunto $f^{-1}\big(\overline{f(A)}\big)$ es cerrado por (2) y contiene a $A$, porque $f(A)\subseteq\overline{f(A)}$. Como $\overline A$ es el menor cerrado que contiene a $A$, $\overline A\subseteq f^{-1}\big(\overline{f(A)}\big)$, es decir, $f(\overline A)\subseteq\overline{f(A)}$.

(3 ⇒ 2) Sea $F$ cerrado en $Y$ y $A=f^{-1}(F)$. Por (3), $f(\overline A)\subseteq\overline{f(A)}\subseteq\overline F=F$, así que $\overline A\subseteq f^{-1}(F)=A$. Luego $A=\overline A$ es cerrado.

(1 ⇒ 4) Dados $x$ y una vecindad $V$ de $f(x)$, el conjunto $U=f^{-1}(V)$ es abierto por (1), contiene a $x$ y cumple $f(U)\subseteq V$.

(4 ⇒ 1) Sea $V$ abierto en $Y$. Para cada $x\in f^{-1}(V)$, $V$ es vecindad de $f(x)$, y (4) da una vecindad $U_x$ de $x$ con $f(U_x)\subseteq V$, es decir, $U_x\subseteq f^{-1}(V)$. Entonces $f^{-1}(V)=\bigcup_xU_x$ es abierto. $\blacksquare$

∎

*Diagrama: **Las cuatro caras de la continuidad y cómo se pasa de una a otra.** Cada flecha dice qué se usa: complementos entre (i) y (ii), un cerrado que contiene a $A$ de (ii) a (iii), $A=f^{-1}(F)$ de vuelta, y $U=f^{-1}(V)$ entre (i) y (iv).* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#04-diagrama-10))

**Corolario 4.33** (composición). Si $f:X\to Y$ y $g:Y\to Z$ son continuas, $g\circ f$ es continua; y la restricción de una continua a un subespacio, con la topología relativa, es continua.

**Demostración · [Corolario 4.33](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#top04-composicion).** $(g\circ f)^{-1}(W)=f^{-1}(g^{-1}(W))$ es abierto si $W$ lo es. Para $Y'\subseteq X$, $(f|_{Y'})^{-1}(V)=f^{-1}(V)\cap Y'$, abierto en $Y'$ por [(4.4)](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#eq:top04-relativa). $\blacksquare$

∎

La continuidad depende de las dos topologías: con dominio discreto o codominio indiscreto toda función es continua. La identidad de $(\mathbb R,\mathcal T_2)$ en $(\mathbb R,\mathcal T_1)$ es continua si y solo si $\mathcal T_2$ es más fina que $\mathcal T_1$: así, $\mathrm{id}:\mathbb R_\ell\to\mathbb R$ es continua y $\mathrm{id}:\mathbb R\to\mathbb R_\ell$ no lo es, porque la preimagen de $[0,1)$ es $[0,1)$.

> **Laboratorio interactivo: Continuidad según la topología: elige una función de la recta en sí misma y la topología del dominio y del codominio (usual, discreta, cofinita o Sorgenfrey), y la página busca un abierto cuya preimagen no sea abierta**
>
> Elige $f$ (identidad, $-x$, $x^2$, un escalón o una constante) y las dos topologías. La página prueba abiertos $U$ del codominio, dibuja $U$ en el eje vertical y $f^{-1}(U)$ en el horizontal, y se detiene en el primero con preimagen no abierta; si no hay, explica por qué $f$ es continua. Prueba el escalón de $\mathbb R_\ell$ en la usual.
>
> Elige la función y las dos topologías. La página prueba varios abiertos del codominio y muestra el primero cuya preimagen no es abierta; también puedes elegir U a mano.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#04-lab-4

**Definición 4.34** (función abierta y homeomorfismo). Una función es **abierta** (*open map*) si lleva abiertos en abiertos, y **cerrada** (*closed map*) si lleva cerrados en cerrados. Un **homeomorfismo** (*homeomorphism*) es una biyección continua con inversa continua. Si existe uno, $X$ e $Y$ son **homeomorfos** (*homeomorphic*), y se escribe $X\cong Y$.

Un homeomorfismo lleva abiertos en abiertos, $U\mapsto f(U)$: dos espacios homeomorfos son el mismo con los puntos renombrados. Lo que se define con abiertos (compacto, conexo, metrizable) se conserva: es una **propiedad topológica** (*topological property*).

**Proposición 4.35** (biyección continua y abierta). Para una biyección continua $f:X\to Y$ son equivalentes: $f$ es homeomorfismo; $f$ es abierta; $f$ es cerrada.

**Demostración · [Proposición 4.35](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#top04-homeo-abierta).** Sea $g=f^{-1}$. Para todo $U\subseteq X$, como $f$ es biyectiva, $g^{-1}(U)=f(U)$. Entonces $g$ es continua si y solo si $f(U)$ es abierto para todo abierto $U$, es decir, si $f$ es abierta. Con cerrados es igual, usando la [Teorema 4.32](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#top04-continuidad-equiv). $\blacksquare$

∎

La identidad de $\mathbb R$ discreta en $\mathbb R$ usual es una biyección continua que no es homeomorfismo; el [cap. 8](https://aaramirez.github.io/mate-topologia/08-compacidad.html) da un ejemplo más fino y la condición que lo evita.

**Ejemplo 4.36** (espacios que son el mismo). (a) $(-1,1)\cong\mathbb R$ por $f(x)=x/(1-|x|)$, con inversa continua $g(y)=y/(1+|y|)$. Ser acotado no es una propiedad topológica. (b) La taza y la rosquilla: el laboratorio de abajo deforma una en la otra. (c) En cambio, $\mathbb R_\ell\not\cong\mathbb R$: $[0,1)$ es abierto y cerrado en $\mathbb R_\ell$, y en $\mathbb R$ solo lo son $\varnothing$ y $\mathbb R$.

**Observación 4.37** (Zoológico de espacios (entra en el cap. 4): el círculo S¹). El círculo $S^1=\{(x,y):\ x^2+y^2=1\}$, con la topología relativa del plano, no es homeomorfo al segmento $[0,1]$. Si $f:[0,1]\to S^1$ fuera un homeomorfismo, restringido a $[0,1]\setminus\{1/2\}$ lo seguiría siendo sobre $S^1\setminus\{f(1/2)\}$. Pero el primero se parte en los abiertos disjuntos $[0,1/2)$ y $(1/2,1]$, y el segundo es un arco, imagen continua de un intervalo, que no se parte: la conexidad, demostrada en el [cap. 7](https://aaramirez.github.io/mate-topologia/07-conexidad.html). Vuelve allí (sin un punto queda una componente), en el [cap. 8](https://aaramirez.github.io/mate-topologia/08-compacidad.html) (una biyección continua desde $[0,2\pi)$ que no es homeomorfismo) y en el [cap. 9](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html) (las rotaciones, $\mathbb R/\mathbb Z$).

> **Laboratorio interactivo: La taza y la rosquilla: deforma una en la otra paso a paso, y prueba que el círculo no se deforma en un segmento sin romperlo**
>
> Mueve $t$: la taza se encoge hacia el asa hasta ser la rosquilla, y la lectura cuenta pedazos y agujeros, que no cambian. Con el círculo, aplastar pega puntos y abrir los separa. Marca «quitar un punto»: el círculo queda de una pieza y el segmento se parte en dos.
>
> Mueve t o pulsa «Animar». Marca «quitar un punto» y mueve s para ver cuántos pedazos quedan: es la prueba de que el círculo y el segmento no son el mismo espacio.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html#04-lab-2

En un espacio finito, un homeomorfismo es una permutación de los puntos que lleva una topología en otra, y se puede contar con un programa.

### Práctica (en la terminal): Contar las topologías sobre un conjunto de 3 puntos

Vas a revisar las $2^8=256$ familias de subconjuntos de $\{0,1,2\}$, quedarte con las topologías y agruparlas por homeomorfismo. Trabaja en la carpeta `topologia` del [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html), con el entorno activado:

```
# Windows
cd $HOME\topologia
.venv\Scripts\activate

# macOS y Linux
cd ~/topologia
source .venv/bin/activate
```

1. Guarda este programa como `topologias_3.py` y ejecútalo con `python topologias_3.py`.

```
"""Todas las topologías sobre X = {0, 1, 2}: se revisan las 256 familias de subconjuntos.

Uso: python topologias_3.py
"""
from itertools import combinations, permutations

X = frozenset({0, 1, 2})
subconjuntos = [frozenset(c) for r in range(len(X) + 1) for c in combinations(sorted(X), r)]  # los 8 subconjuntos

def es_topologia(familia):
    """Vacío y X adentro, cerrada por uniones y por intersecciones (en un conjunto finito, de a dos basta)."""
    if frozenset() not in familia or X not in familia:
        return False
    return all(A | B in familia and A & B in familia for A in familia for B in familia)

def nombre(A):
    return "{" + ",".join(str(x) for x in sorted(A)) + "}" if A else "{}"

topologias = []
for mascara in range(2 ** len(subconjuntos)):  # 256 familias
    familia = frozenset(S for i, S in enumerate(subconjuntos) if mascara >> i & 1)
    if es_topologia(familia):
        topologias.append(familia)

print(f"Familias revisadas: {2 ** len(subconjuntos)}")
print(f"Topologías: {len(topologias)}")

def renombrar(familia, p):
    """Aplica la biyección p (un diccionario: p[x] es la imagen de x) a cada abierto."""
    return frozenset(frozenset(p[x] for x in A) for A in familia)

biyecciones = [dict(zip(sorted(X), imagen)) for imagen in permutations(sorted(X))]

clases = []  # cada clase: las topologías que se obtienen una de otra permutando los puntos
for T in topologias:
    if not any(T in clase for clase in clases):
        clases.append({renombrar(T, p) for p in biyecciones})

print(f"Hasta homeomorfismo: {len(clases)}\n")
for k, clase in enumerate(sorted(clases, key=lambda c: (len(next(iter(c))), -len(c))), 1):
    rep = min(clase, key=lambda T: sorted(sorted(A) for A in T))
    abiertos = sorted(rep, key=lambda A: (len(A), sorted(A)))
    copias = "1 copia" if len(clase) == 1 else f"{len(clase)} copias"
    print(f"{k}. {len(rep)} abiertos, {copias}: " + ", ".join(nombre(A) for A in abiertos))
```

2. En esta máquina, la salida fue:

```
Familias revisadas: 256
Topologías: 29
Hasta homeomorfismo: 9

1. 2 abiertos, 1 copia: {}, {0,1,2}
2. 3 abiertos, 3 copias: {}, {0}, {0,1,2}
3. 3 abiertos, 3 copias: {}, {0,1}, {0,1,2}
4. 4 abiertos, 6 copias: {}, {0}, {0,1}, {0,1,2}
5. 4 abiertos, 3 copias: {}, {0}, {1,2}, {0,1,2}
6. 5 abiertos, 3 copias: {}, {0}, {1}, {0,1}, {0,1,2}
7. 5 abiertos, 3 copias: {}, {0}, {0,1}, {0,2}, {0,1,2}
8. 6 abiertos, 6 copias: {}, {0}, {1}, {0,1}, {0,2}, {0,1,2}
9. 8 abiertos, 1 copia: {}, {0}, {1}, {2}, {0,1}, {0,2}, {1,2}, {0,1,2}
```

3. Cambia `X` por `frozenset({0, 1, 2, 3})` y vuelve a correrlo: el programa revisa $2^{16}=65\,536$ familias en menos de un segundo.

**Qué observar:** de 256 familias solo 29 son topologías, y quedan 9 hasta homeomorfismo: las copias suman $1+3+3+6+3+3+3+6+1=29$. La indiscreta (clase 1) y la discreta (clase 9) tienen una sola copia, porque ninguna permutación las cambia. Con 4 puntos salen 355 topologías y 33 clases; no hay fórmula conocida para estas cuentas.

> **En la práctica.** **Topologías en el software.** En el asistente de demostración Lean, mathlib define `TopologicalSpace` con los axiomas de este capítulo (`IsOpen`, `isOpen_univ`, `isOpen_inter`, `isOpen_sUnion`) y construye encima `closure`, `interior` y `Continuous`; un `MetricSpace` trae su topología. SageMath y Macaulay2 calculan cerrados de Zariski con bases de Gröbner. En el procesamiento de imágenes, la **recta de Khalimsky** (*Khalimsky line*) da a los píxeles una topología finita con curvas y fronteras. Y el análisis topológico de datos (bibliotecas como GUDHI, *Geometry Understanding in Higher Dimensions*, y Ripser) describe la forma de una nube de puntos con invariantes por homeomorfismo.

## Ejercicios

**Ejercicio 4.1** ★☆☆. ¿Cuáles son topologías sobre $X=\{a,b,c\}$? (a) $\{\varnothing,\{a\},\{b\},X\}$; (b) $\{\varnothing,\{a\},\{a,b\},X\}$; (c) $\{\varnothing,\{a,b\},\{b,c\},X\}$; (d) $\{\varnothing,\{b\},\{a,b\},\{b,c\},X\}$.

**Pista.** Revisa las uniones y las intersecciones de cada par.

**Solución.** (a) No: falta $\{a\}\cup\{b\}=\{a,b\}$. (b) Sí: es una cadena. (c) No: falta $\{a,b\}\cap\{b,c\}=\{b\}$. (d) Sí: las uniones dan $\{a,b\}$, $\{b,c\}$ o $X$, y las intersecciones, $\{b\}$.

**Ejercicio 4.2** ★☆☆. Calcula la clausura y el interior de $\mathbb Z$ y de $[0,1]$ en $\mathbb R$ con la cofinita y con $\mathbb R_\ell$.

**Pista.** En la cofinita, un conjunto infinito corta a todo abierto no vacío. En $\mathbb R_\ell$, mira las vecindades $[x,x+\varepsilon)$.

**Solución.** Cofinita: los dos son infinitos, así que su clausura es $\mathbb R$, y su interior es $\varnothing$. Sorgenfrey: los dos son cerrados (lo son en la usual, y $\mathbb R_\ell$ es más fina); el interior de $\mathbb Z$ es $\varnothing$ y el de $[0,1]$ es $[0,1)$, porque todo $[1,1+\varepsilon)$ se sale.

**Ejercicio 4.3** ★★☆. Sea $\mathbb S=\{0,1\}$ el espacio de Sierpinski. Demuestra que una función $f:X\to\mathbb S$ es continua si y solo si $f^{-1}(1)$ es abierto en $X$. Concluye que hay una biyección entre los abiertos de $X$ y las funciones continuas $X\to\mathbb S$.

**Pista.** Los abiertos de $\mathbb S$ son tres; calcula sus preimágenes.

**Solución.** $f^{-1}(\varnothing)$ y $f^{-1}(\{0,1\})$ son $\varnothing$ y $X$; queda $f^{-1}(\{1\})$. La biyección lleva $U$ a la función que vale $1$ en $U$ y $0$ fuera, y $f$ a $f^{-1}(1)$.

**Ejercicio 4.4** ★★☆. Sea $Y\subseteq X$ y $A\subseteq Y$. Demuestra que la clausura de $A$ en el subespacio $Y$ es $\overline A\cap Y$, donde $\overline A$ es la clausura en $X$.

**Pista.** Usa que los cerrados de $Y$ son los $F\cap Y$ con $F$ cerrado en $X$.

**Solución.** $\overline A\cap Y$ es cerrado en $Y$ y contiene a $A$, así que contiene a la clausura relativa. Si $F\cap Y$ es un cerrado de $Y$ que contiene a $A$, con $F$ cerrado en $X$, entonces $F\supseteq A$, luego $F\supseteq\overline A$ y $F\cap Y\supseteq\overline A\cap Y$. Así $\overline A\cap Y$ está en todos los cerrados relativos que contienen a $A$, y es la clausura relativa.

**Ejercicio 4.5** ★★★. Sea $X$ un conjunto infinito con la cofinita. Demuestra que toda función inyectiva $f:X\to X$ es continua, y que una biyección de $X$ en sí mismo es siempre un homeomorfismo. ¿Es continua toda función $f:\mathbb R\to\mathbb R$ de la cofinita en la cofinita?

**Pista.** Los cerrados propios son los finitos. ¿Cuántos puntos tiene la preimagen de un finito por una inyectiva?

**Solución.** Si $f$ es inyectiva y $F$ es finito, $f^{-1}(F)$ es finito, luego cerrado, y $f^{-1}(X)=X$. Si $f$ es biyectiva, su inversa también es inyectiva y continua. No toda función es continua: el escalón tiene $f^{-1}(\{0\})=(-\infty,0)$, que no es cerrado.

**Ejercicio 4.6** ★★★. Demuestra con los axiomas de Kuratowski que el operador $c$ sobre $\mathbb R$ definido por $c(A)=A$ si $A$ es finito y $c(A)=\mathbb R$ si $A$ es infinito es un operador de clausura, e identifica la topología $\mathcal T_c$ que define.

**Pista.** Revisa (K4) en los casos: los dos finitos, alguno infinito.

**Solución.** (K1) $\varnothing$ es finito: $c(\varnothing)=\varnothing$. (K2) $A\subseteq A$ y $A\subseteq\mathbb R$. (K3) Si $A$ es finito, $c(c(A))=c(A)$; si es infinito, $c(\mathbb R)=\mathbb R$. (K4) Si $A$ y $B$ son finitos, $A\cup B$ es finito y $c(A\cup B)=A\cup B=c(A)\cup c(B)$; si alguno es infinito, $A\cup B$ también, y los dos lados valen $\mathbb R$. Los conjuntos con $c(A)=A$ son los finitos y $\mathbb R$: $\mathcal T_c$ es la cofinita.

## Con la IA

### Prompt para la IA: Ponme a prueba con topologías finitas

```
Dame una familia de subconjuntos de un conjunto de 3 o 4 puntos. Yo diré si es una topología; si no lo es, pídeme la unión o la intersección que falta; si lo es, pídeme la clausura y el interior de un subconjunto.
```

### Prompt para la IA: Revisa mi demostración de continuidad

```
Te paso una demostración de que una función entre espacios topológicos es continua o no. Revisa que use preimágenes de abiertos con las topologías correctas y que no confunda imagen con preimagen. Señala el primer error sin darme la demostración correcta.
```

## La idea clave

Una topología es una familia de abiertos con $\varnothing$ y $X$, estable por uniones cualesquiera y por intersecciones finitas. Con ella se definen clausura, interior y frontera, y la clausura basta para recuperarla (Kuratowski). La cofinita, la de Sorgenfrey, la de Zariski y el espacio de Sierpinski no vienen de ninguna distancia. Dos espacios son el mismo cuando un homeomorfismo los identifica. **La continuidad solo necesita saber qué conjuntos son abiertos: la preimagen de un abierto es abierta.**

## Pruébate

### Pruébate

- **¿Por qué los axiomas piden intersecciones finitas y no arbitrarias?**
  Respuesta: Porque la intersección de los abiertos $(-1/n,1/n)$ es $\{0\}$, que no es abierto en ℝ: con intersecciones arbitrarias todo punto sería abierto.
- **¿Qué topología da la métrica discreta?**
  Respuesta: La discreta: cada punto es la bola de radio 1/2 a su alrededor.
- **¿Cuál es la clausura de $(0,1)$ en la recta de Sorgenfrey?**
  Respuesta: $[0,1)$: toda vecindad $[0,\varepsilon)$ corta al intervalo, pero $[1,1+\varepsilon)$ no.
- **¿Es $[0,1/2)$ abierto en $[0,1)$?**
  Respuesta: Sí, en la topología relativa: es $(-1,1/2)\cap[0,1)$.
- **¿Por qué $\mathbb R_\ell$ no es homeomorfa a ℝ?**
  Respuesta: Porque tiene un conjunto abierto y cerrado distinto de ∅ y de ℝ, como $[0,1)$, y ℝ no.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el problema de los 14 conjuntos de Kuratowski: cuántos conjuntos distintos se obtienen de uno aplicando clausura y complemento?
   Pista: busca «Kuratowski closure-complement problem».
2. ¿Por qué no se conoce una fórmula para el número de topologías sobre $n$ puntos, y hasta qué $n$ se ha calculado?
   Pista: busca la sucesión A000798 en la OEIS (*On-Line Encyclopedia of Integer Sequences*, enciclopedia en línea de sucesiones de enteros).
3. ¿Por qué en geometría algebraica se usa la topología de Zariski aunque no sea Hausdorff, y qué es el espectro de un anillo?
   Pista: busca «Zariski topology spectrum of a ring».

## Para saber más

### Para saber más

- [Topological space](https://en.wikipedia.org/wiki/Topological_space) · las definiciones equivalentes de topología (abiertos, cerrados, vecindades, clausura) y sus ejemplos, en inglés
- [Kuratowski closure axioms](https://en.wikipedia.org/wiki/Kuratowski_closure_axioms) · los axiomas de la clausura y la equivalencia con los abiertos, en inglés
- [Lower limit topology](https://en.wikipedia.org/wiki/Lower_limit_topology) · la recta de Sorgenfrey y sus propiedades, en inglés
- [Zariski topology](https://en.wikipedia.org/wiki/Zariski_topology) · la topología de los ceros de polinomios, en inglés
- [OEIS A000798](https://oeis.org/A000798) · el número de topologías sobre n puntos: 1, 1, 4, 29, 355, …, en inglés
- [mathlib: Topology.Defs.Basic](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Topology/Defs/Basic.html) · la definición de TopologicalSpace, IsOpen y closure en el asistente de demostración Lean, en inglés

---

# Productos, cocientes y axiomas de numerabilidad

*El plano es una recta por otra recta; el círculo es un segmento con los extremos cosidos; el toro es un cuadrado con los lados pegados de dos en dos. Este capítulo construye espacios nuevos con dos operaciones, multiplicar y pegar, y les da la topología justa para que las proyecciones sean continuas. Con infinitos factores aparece una sorpresa: la topología natural no es la de las cajas, y la sucesión (1/n, 1/n, …) lo muestra. Al final se cuentan los abiertos: cuántos hacen falta para describir una topología, y por qué en los espacios métricos tener un denso numerable equivale a tener una base numerable, cosa que la recta de Sorgenfrey no cumple.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 4](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html) dio ejemplos sueltos de espacios topológicos. Este capítulo los fabrica a partir de otros, de dos maneras: **multiplicar** (el plano a partir de dos rectas) y **pegar** (el círculo a partir de un segmento). En los dos casos se busca la topología que hace continuas a las proyecciones sin sobrar abiertos. La última parte cuenta los abiertos: cuándo basta una lista numerable para describirlos.

## La topología producto y la topología de cajas: coinciden con finitos factores

> **Imagínalo así.** Estar cerca de la esquina de la calle 5 con la avenida 8 es estar cerca en las dos coordenadas: entre las calles 4 y 6 y entre las avenidas 7 y 9. La vecindad natural es un rectángulo. Con infinitas coordenadas, la pregunta es si hay que acotarlas todas o basta con unas pocas.

En $X\times Y$ los rectángulos $U\times V$ son el candidato obvio a abiertos; la unión de dos ya no es un rectángulo, pero se cortan bien:

$$
(U_1\times V_1)\cap(U_2\times V_2)=(U_1\cap U_2)\times(V_1\cap V_2),\tag{5.1}
$$

así que los rectángulos forman una base en el sentido del [cap. 4](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html).

**Definición 5.1** (producto de dos espacios). La **topología producto** (*product topology*) en $X\times Y$ es la generada por la base $\{U\times V:\ U\text{ abierto en }X,\ V\text{ abierto en }Y\}$. Las **proyecciones** (*projections*) son $\pi_1(x,y)=x$ y $\pi_2(x,y)=y$.

**Ejemplo 5.2** (ℝ × ℝ es el plano de siempre). La topología producto de $\mathbb R\times\mathbb R$ es la euclídea. Un rectángulo abierto es unión de cuadrados abiertos, que son las bolas de $d_\infty$, y $d_\infty$ es equivalente a $d_2$ ([cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html)): los rectángulos son abiertos euclídeos. Al revés, si $p\in B(x,r)$ y $s=r-d_2(x,p)$, el cuadrado de centro $p$ y lado $s\sqrt2$ cabe en $B(p,s)\subseteq B(x,r)$: todo abierto euclídeo es unión de rectángulos. Lo mismo vale en $\mathbb R^n$.

*Diagrama: **La base de la topología producto en el plano.** A la izquierda, un rectángulo abierto $U\times V$ dibujado sobre los ejes, con $U$ marcado en el eje horizontal y $V$ en el vertical. A la derecha, un disco abierto rellenado por rectángulos cada vez más pequeños cerca del borde: alrededor de cada punto del disco cabe un rectángulo, y el disco es la unión de todos ellos.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#05-diagrama-1))

Para una familia $\{X_\alpha\}_{\alpha\in J}$, el producto $\prod_{\alpha\in J}X_\alpha$ es el conjunto de las familias $x=(x_\alpha)$ con $x_\alpha\in X_\alpha$, y $\pi_\beta(x)=x_\beta$. Que no sea vacío si los factores no lo son es el axioma de elección ([Lógica y conjuntos, cap. 12](https://aaramirez.github.io/mate-logica-y-conjuntos/12-axioma-de-eleccion.html)). Hay dos maneras de generalizar los rectángulos.

**Definición 5.3** (topología producto y topología de cajas). La **topología de cajas** (*box topology*) en $\prod X_\alpha$ es la generada por las cajas $\prod_\alpha U_\alpha$, con cada $U_\alpha$ abierto en $X_\alpha$. La **topología producto** es la generada por la subbase

$$
\mathcal S=\{\pi_\beta^{-1}(U_\beta):\ \beta\in J,\ U_\beta\text{ abierto en }X_\beta\}.\tag{5.2}
$$

Un elemento de la subbase restringe **una** coordenada; una intersección finita, finitas.

**Proposición 5.4** (la base de la topología producto). Los conjuntos $\prod_\alpha U_\alpha$ con $U_\alpha$ abierto en $X_\alpha$ y $U_\alpha=X_\alpha$ salvo para finitos índices forman una base de la topología producto. En particular, si $J$ es finito, la topología producto y la de cajas coinciden, y siempre la de cajas es más fina que la producto.

**Demostración · [Proposición 5.4](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-base-producto).** Por el [cap. 4](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html), las intersecciones finitas de elementos de la subbase forman una base. Una intersección finita $\pi_{\beta_1}^{-1}(U_1)\cap\cdots\cap\pi_{\beta_n}^{-1}(U_n)$ es el conjunto de las $x$ con $x_{\beta_i}\in U_i$ para cada $i$, es decir $\prod_\alpha V_\alpha$, donde $V_\alpha$ es la intersección de los $U_i$ con $\beta_i=\alpha$ (abierto, por ser una intersección finita) y $V_\alpha=X_\alpha$ si $\alpha$ no es ningún $\beta_i$. Al revés, si $U_\alpha=X_\alpha$ salvo para $\alpha_1,\dots,\alpha_n$, entonces $\prod U_\alpha=\bigcap_{i}\pi_{\alpha_i}^{-1}(U_{\alpha_i})$. Con $J$ finito toda caja tiene finitas coordenadas restringidas, así que las dos bases coinciden. Y como todo abierto básico de la producto es una caja, todo abierto de la producto lo es de la de cajas. $\blacksquare$

∎

*Diagrama: **Un abierto básico de la producto y una caja en $\mathbb R^\omega$.** Dos paneles con las coordenadas $1,2,\dots,10$ en el eje horizontal y una barra vertical por coordenada. A la izquierda, en la producto, solo las coordenadas $2$, $3$ y $6$ tienen un intervalo acotado (azul); las demás son la recta entera (barra gris hasta los bordes). A la derecha, en la de cajas, cada coordenada tiene su intervalo $(-1/k,1/k)$, un embudo que se estrecha hacia la derecha.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#05-diagrama-2))

La diferencia se ve en $\mathbb R^\omega=\prod_{n\in\mathbb N}\mathbb R$, el espacio de las sucesiones reales. Primero una caracterización de la convergencia en la producto.

**Proposición 5.5** (convergencia coordenada a coordenada). En $\prod X_\alpha$ con la topología producto, una sucesión $x^{(n)}$ converge a $x$ si y solo si $\pi_\alpha(x^{(n)})\to\pi_\alpha(x)$ para todo $\alpha$.

**Demostración · [Proposición 5.5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-convergencia-coordenadas).** (⇒) Cada $\pi_\alpha$ es continua, porque la preimagen de un abierto $U_\alpha$ es un elemento de la subbase, y una función continua lleva sucesiones convergentes en convergentes: si $W$ es un abierto que contiene a $\pi_\alpha(x)$, entonces $\pi_\alpha^{-1}(W)$ es un abierto que contiene a $x$, la cola de la sucesión está en él, y la cola de las imágenes está en $W$.

(⇐) Sea $B=\prod U_\alpha$ un abierto básico que contiene a $x$, con $U_\alpha=X_\alpha$ salvo para $\alpha_1,\dots,\alpha_k$. Para cada $i$ hay un $N_i$ tal que $x^{(n)}_{\alpha_i}\in U_{\alpha_i}$ si $n\ge N_i$. Con $N=\max N_i$, para $n\ge N$ todas las coordenadas restringidas de $x^{(n)}$ están donde deben y las demás no tienen restricción: $x^{(n)}\in B$. Como todo abierto que contiene a $x$ contiene un básico, $x^{(n)}\to x$. $\blacksquare$

∎

**Ejemplo 5.6** (la sucesión (1/n, 1/n, …) en ℝ^ω). Sea $x^{(n)}=(\tfrac1n,\tfrac1n,\tfrac1n,\dots)$. Cada coordenada tiende a $0$, así que en la topología producto $x^{(n)}\to0$. En la de cajas, el abierto $U=\prod_{k}(-\tfrac1k,\tfrac1k)$ contiene a $0$, pero ningún $x^{(n)}$ está en él: su coordenada $n$ vale $\tfrac1n$, que no está en $(-\tfrac1n,\tfrac1n)$. La sucesión no converge a $0$ en la topología de cajas, y tampoco a otro punto, porque las proyecciones también son continuas para la de cajas y obligarían al límite a tener todas las coordenadas nulas.

**Observación 5.7** (Zoológico de espacios, cap. 5: ℝ^ω con cajas y con producto). Las sucesiones reales con dos topologías: con la producto, converger es converger en cada coordenada; con la de cajas, hay que entrar en embudos arbitrarios, y $(\tfrac1n,\tfrac1n,\dots)$ no entra. Ilustra que una topología más fina tiene menos sucesiones convergentes. Vuelve en el [cap. 6](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html): con la producto, $\mathbb R^\omega$ es metrizable.

> **Laboratorio interactivo: Cajas contra producto en $\mathbb R^\omega$: la sucesión (1/n, 1/n, …) entra en todo abierto básico de la producto y se queda afuera de la caja ∏(−1/k, 1/k)**
>
> Cada coordenada $k=1,\dots,40$ es una columna; el punto $x^{(n)}$ es una fila de puntos a la altura $1/n$. Elige el abierto: uno básico de la producto, que restringe solo las primeras $m$ coordenadas a $(-\varepsilon,\varepsilon)$, o la caja $\prod(-1/k,1/k)$. Mueve $n$ y mira la lectura: en la producto, desde un $N$ todos los términos están dentro; en la caja, siempre hay una coordenada que se sale, y es justamente la $n$.
>
> El eje vertical está en escala de raíz cuadrada para que se distingan los valores chicos. En la caja ∏(−1/k, 1/k) mira la columna k = n: el punto cae justo en el borde, que no es parte del intervalo abierto.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#05-lab-3

## La propiedad universal del producto: una función al producto es continua si lo es cada coordenada

Una función $f:Z\to\prod X_\alpha$ es una familia de coordenadas $f_\alpha=\pi_\alpha\circ f$, y la topología producto hace que su continuidad se lea en ellas.

**Teorema 5.8** (propiedad universal del producto). Sea $Z$ un espacio topológico y $f:Z\to\prod X_\alpha$, con $\prod X_\alpha$ en la topología producto. Entonces $f$ es continua si y solo si cada $f_\alpha=\pi_\alpha\circ f$ es continua. Además, la topología producto es la menos fina que hace continuas a todas las proyecciones.

La idea: la continuidad se comprueba en una subbase, y la preimagen de un elemento de la subbase por $f$ es la preimagen de un abierto por una sola coordenada.

**Demostración · [Teorema 5.8](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-universal).** (⇒) $\pi_\alpha$ es continua (la preimagen de $U_\alpha$ es un elemento de la subbase) y la composición de continuas es continua.

(⇐) Para ver que $f$ es continua basta que la preimagen de cada elemento de la subbase sea abierta: todo abierto del producto es unión de intersecciones finitas de elementos de la subbase, y la preimagen respeta uniones e intersecciones. Para un elemento $\pi_\beta^{-1}(U)$,

$$
f^{-1}\bigl(\pi_\beta^{-1}(U)\bigr)=(\pi_\beta\circ f)^{-1}(U)=f_\beta^{-1}(U),\tag{5.3}
$$

que es abierto porque $f_\beta$ es continua.

Para la última frase: si una topología $\mathcal T'$ en $\prod X_\alpha$ hace continuas a todas las $\pi_\beta$, contiene a cada $\pi_\beta^{-1}(U)$, es decir a la subbase $\mathcal S$, y por lo tanto a la topología que $\mathcal S$ genera. $\blacksquare$

∎

*Diagrama: **El triángulo de la propiedad universal.** Arriba a la izquierda, el espacio $Z$; a la derecha, el producto $\prod X_\alpha$; abajo, un factor $X_\beta$. La flecha horizontal es $f$, la vertical es la proyección $\pi_\beta$ y la diagonal es la coordenada $f_\beta=\pi_\beta\circ f$. Un recuadro dice: «$f$ continua ⇔ cada diagonal continua». Debajo, la subbase: la preimagen de $\pi_\beta^{-1}(U)$ por $f$ es $f_\beta^{-1}(U)$.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#05-diagrama-3))

**Ejemplo 5.9** (con cajas la propiedad universal falla). Sea $f:\mathbb R\to\mathbb R^\omega$, $f(t)=(t,t,t,\dots)$. Cada coordenada es la identidad, que es continua, así que $f$ es continua en la topología producto. En la de cajas no lo es: la caja $\prod_k(-\tfrac1k,\tfrac1k)$ es abierta, y su preimagen es $\{t:\ |t|<\tfrac1k\text{ para todo }k\}=\{0\}$, que no es abierta en $\mathbb R$. La de cajas tiene demasiados abiertos; por eso la producto es la «correcta».

**Corolario 5.10** (sumas y productos de funciones continuas). Si $f,g:Z\to\mathbb R$ son continuas, también lo son $f+g$, $fg$ y, donde $g\neq0$, $f/g$. Una función $Z\to\mathbb R^n$ es continua si y solo si lo son sus $n$ componentes.

**Demostración · [Corolario 5.10](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-operaciones).** La segunda frase es el [Teorema 5.8](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-universal) con $\mathbb R^n=\mathbb R\times\cdots\times\mathbb R$ (por el [Ejemplo 5.2](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-ej-r2), la producto es la euclídea). Para la primera, $z\mapsto(f(z),g(z))$ es continua de $Z$ en $\mathbb R^2$ por la propiedad universal, y $f+g$ es su composición con la suma $(a,b)\mapsto a+b$, que es continua en $\mathbb R^2$ (es de Lipschitz, [cap. 2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html)). Lo mismo con el producto $(a,b)\mapsto ab$ y el cociente $(a,b)\mapsto a/b$ en el abierto $b\neq0$, continuos por el álgebra de límites de sucesiones. $\blacksquare$

∎

## La topología cociente: identificar puntos con una relación de equivalencia (las relaciones están en Lógica y conjuntos)

> **Imagínalo así.** Una costurera cose el lado izquierdo de un rectángulo de tela con el derecho: sale un tubo. Cada punto de la costura era dos puntos y ahora es uno. La topología cociente formaliza la costura: un conjunto del tubo es abierto si, al descoserlo, es abierto en la tela.

Las relaciones de equivalencia y sus clases están en [Lógica y conjuntos, cap. 6](https://aaramirez.github.io/mate-logica-y-conjuntos/06-relaciones-de-equivalencia.html). Si $\sim$ es una relación de equivalencia en $X$, el conjunto de las clases es $X/{\sim}$ y la **proyección al cociente** es $q:X\to X/{\sim}$, $q(x)=[x]$.

**Definición 5.11** (topología cociente). Sea $X$ un espacio topológico y $\sim$ una relación de equivalencia en $X$. La **topología cociente** (*quotient topology*) en $X/{\sim}$ es

$$
\mathcal T_q=\{U\subseteq X/{\sim}:\ q^{-1}(U)\text{ es abierto en }X\}.\tag{5.4}
$$

Un conjunto $A\subseteq X$ es **saturado** (*saturated*) si es unión de clases, es decir, $A=q^{-1}(q(A))$. Más en general, una función sobreyectiva $p:X\to Y$ entre espacios es una **aplicación cociente** (*quotient map*) si $U\subseteq Y$ es abierto exactamente cuando $p^{-1}(U)$ lo es.

$\mathcal T_q$ es una topología porque la preimagen respeta uniones e intersecciones. Hace continua a $q$, y es la más fina que lo hace: si $q$ es continua para $\mathcal T'$ y $U\in\mathcal T'$, entonces $q^{-1}(U)$ es abierto y $U\in\mathcal T_q$. Es lo opuesto del producto, la **menos** fina que hace continuas a las proyecciones. Los abiertos del cociente corresponden a los abiertos saturados de $X$.

**Ejemplo 5.12** (el segmento con los extremos pegados). En $X=[0,1]$, sea $0\sim1$ y cada otro punto equivalente solo a sí mismo. Un abierto del cociente que contiene la clase $\{0,1\}$ tiene una preimagen abierta en $[0,1]$ que contiene a $0$ y a $1$, y por eso contiene un $[0,a)\cup(b,1]$: las vecindades del punto pegado juntan un trozo de cada extremo. Así se ve que el cociente es un círculo.

*Diagrama: **Pegar los extremos de $[0,1]$.** A la izquierda, el segmento $[0,1]$ con un trozo azul $[0,a)$ en el extremo izquierdo y otro $(b,1]$ en el derecho. Una flecha marcada $q$ lleva al círculo de la derecha, donde los dos trozos azules forman un solo arco abierto alrededor del punto pegado $q(0)=q(1)$. Debajo, en gris, un intervalo $[0,a)$ solo, sin su pareja: no es saturado y su imagen no es abierta en el círculo.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#05-diagrama-4))

**Teorema 5.13** (propiedad universal del cociente). Sea $X/{\sim}$ con la topología cociente y $g:X/{\sim}\to Y$. Entonces $g$ es continua si y solo si $g\circ q$ es continua. En particular, toda función continua $h:X\to Y$ constante en cada clase induce una función continua $\hat h:X/{\sim}\to Y$ con $\hat h\circ q=h$.

**Demostración · [Teorema 5.13](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-universal-cociente).** (⇒) Composición de continuas. (⇐) Si $V$ es abierto en $Y$, entonces $q^{-1}(g^{-1}(V))=(g\circ q)^{-1}(V)$ es abierto en $X$, y por la definición de $\mathcal T_q$, $g^{-1}(V)$ es abierto en $X/{\sim}$. Para la segunda frase, $\hat h([x])=h(x)$ está bien definida porque $h$ es constante en las clases, y $\hat h\circ q=h$ es continua. $\blacksquare$

∎

Para ver que un cociente **es** un espacio conocido, la propiedad universal da la continuidad de la función inducida; la de la inversa sale de la compacidad.

**Proposición 5.14** (el segmento pegado es el círculo). El cociente $[0,1]/(0\sim1)$ es homeomorfo al círculo $S^1$.

**Demostración · [Proposición 5.14](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-circulo).** Sea $h(t)=(\cos2\pi t,\operatorname{sen}2\pi t)$. Es continua (sus componentes lo son, [Corolario 5.10](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-operaciones)), sobreyectiva sobre $S^1$ y $h(t)=h(s)$ con $t\neq s$ solo si $\{t,s\}=\{0,1\}$. Por el [Teorema 5.13](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-universal-cociente) induce $\hat h:[0,1]/{\sim}\to S^1$ continua y biyectiva. Falta ver que $\hat h^{-1}$ es continua, o sea, que $\hat h$ lleva cerrados en cerrados. Si $C$ es cerrado en el cociente, $q^{-1}(C)$ es cerrado en $[0,1]$ (su complemento es $q^{-1}$ del complemento de $C$), luego compacto por Heine-Borel ([cap. 3](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html)). Entonces $\hat h(C)=h(q^{-1}(C))$ es la imagen continua de un compacto, que es compacta, y un compacto de un espacio métrico es cerrado ([cap. 3](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html)). $\blacksquare$

∎

El [cap. 8](https://aaramirez.github.io/mate-topologia/08-compacidad.html) generaliza el argumento: una biyección continua de un compacto en un Hausdorff es un homeomorfismo. Pero un cociente puede portarse mal:

**Observación 5.15** (Zoológico de espacios, cap. 5: la recta con dos orígenes). Sea $X=\mathbb R\times\{0,1\}$, dos copias de la recta (como subespacio de $\mathbb R^2$), y $(x,0)\sim(x,1)$ para todo $x\neq0$. El cociente $L=X/{\sim}$ es la **recta con dos orígenes** (*line with two origins*): las dos copias pegadas en todas partes menos en $0$, que queda duplicado en $0=[(0,0)]$ y $0'=[(0,1)]$.

$L$ es **localmente euclídea** (*locally Euclidean*): $q(\mathbb R\times\{0\})$ es abierta (su preimagen $\mathbb R\times\{0\}\cup(\mathbb R\setminus\{0\})\times\{1\}$ lo es) y $q$ la recibe homeomórficamente desde $\mathbb R\times\{0\}$; lo mismo con la otra copia. Pero si $U$ es un abierto que contiene a $0$, su preimagen contiene un $(-\varepsilon,\varepsilon)\times\{0\}$ y, por ser saturada, también $((-\varepsilon,0)\cup(0,\varepsilon))\times\{1\}$. Lo mismo para un abierto $V$ que contiene a $0'$, con un $\delta$. Entonces $U$ y $V$ comparten la imagen de $(-\min(\varepsilon,\delta),0)\times\{0\}$: **los dos orígenes no se pueden separar con abiertos disjuntos**. Vuelve en el [cap. 6](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html), donde ilustra un espacio T₁ que no es Hausdorff, y explica por qué la definición de variedad exige la propiedad de Hausdorff.

*Diagrama: **La recta con dos orígenes.** Dos rectas horizontales paralelas, la de arriba con el punto $0$ y la de abajo con $0'$, unidas por líneas verticales punteadas en todos los puntos menos en el origen, que indican que se identifican. A la derecha, el resultado: una sola recta con dos puntos encimados en el origen. Un intervalo azul alrededor de $0$ y uno verde alrededor de $0'$ se superponen en todo lo que no es el origen: no hay manera de que sean disjuntos.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#05-diagrama-5))

## Pegar los lados de un cuadrado: cilindro, banda de Möbius, toro, botella de Klein y plano proyectivo

Con la topología cociente se fabrican las superficies clásicas a partir de una sola pieza, el cuadrado $I^2=[0,1]^2$, pegando sus lados. Se dibuja una flecha en cada lado: dos lados con la misma letra se pegan haciendo coincidir sus flechas. Las relaciones de equivalencia son las generadas por estas identificaciones (las esquinas quedan identificadas según lo que obliguen):

| Superficie | Identificaciones en $I^2$ | Borde |
|---|---|---|
| **cilindro** (*cylinder*) | $(0,y)\sim(1,y)$ | dos circunferencias |
| **banda de Möbius** (*Möbius strip*) | $(0,y)\sim(1,1-y)$ | una circunferencia |
| **toro** (*torus*) | $(0,y)\sim(1,y)$, $(x,0)\sim(x,1)$ | ninguno |
| **botella de Klein** (*Klein bottle*) | $(0,y)\sim(1,y)$, $(x,0)\sim(1-x,1)$ | ninguno |
| **plano proyectivo** (*real projective plane*) | $(0,y)\sim(1,1-y)$, $(x,0)\sim(1-x,1)$ | ninguno |

*Diagrama: **Los cinco cuadrados con flechas.** Cinco cuadrados en fila: cilindro, banda de Möbius, toro, botella de Klein y plano proyectivo. En cada uno, los lados izquierdo y derecho llevan flechas azules simples y los de abajo y arriba, flechas verdes dobles; un lado sin pegar va en gris. En el cilindro y el toro las flechas de cada par apuntan igual; en la banda de Möbius, la flecha derecha apunta al revés; en la botella de Klein, el par verde está invertido; en el plano proyectivo, los dos pares.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#05-diagrama-6))

**Observación 5.16** (Zoológico de espacios, cap. 5: toro, banda de Möbius, botella de Klein y plano proyectivo). Las cuatro superficies de la tabla, con esas identificaciones, entran al zoológico. Ilustran que pegar, una operación local, cambia propiedades globales: los bordes y la orientabilidad. Vuelven en el [cap. 8](https://aaramirez.github.io/mate-topologia/08-compacidad.html), donde son compactas por ser cocientes del cuadrado compacto, y el toro vuelve en el [cap. 9](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html) como el grupo $S^1\times S^1$.

En la banda de Möbius, el borde son los lados de abajo y arriba, que no se pegan entre sí, pero sus extremos sí: $(0,0)\sim(1,1)$ y $(0,1)\sim(1,0)$. Cada uno termina donde empieza el otro, y juntos forman **una sola** circunferencia. En el cilindro, $(0,0)\sim(1,0)$ y $(0,1)\sim(1,1)$: cada lado se cierra solo y quedan dos.

**Proposición 5.17** (el toro es el producto de dos círculos). El toro $T=I^2/{\sim}$ es homeomorfo a $S^1\times S^1$ y a la superficie de revolución de $\mathbb R^3$

$$
\Phi(x,y)=\bigl((R+r\cos2\pi y)\cos2\pi x,\ (R+r\cos2\pi y)\operatorname{sen}2\pi x,\ r\operatorname{sen}2\pi y\bigr),\qquad 0<r<R.\tag{5.5}
$$

**Demostración · [Proposición 5.17](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-toro).** Sea $e(t)=(\cos2\pi t,\operatorname{sen}2\pi t)$ y $h(x,y)=(e(x),e(y))\in S^1\times S^1$. Por la propiedad universal del producto, $h$ es continua. Es sobreyectiva, y como $e(t)=e(s)$ con $t,s\in[0,1]$ solo si $t=s$ o $\{t,s\}=\{0,1\}$, se tiene $h(x,y)=h(x',y')$ exactamente cuando $(x,y)\sim(x',y')$. Por el [Teorema 5.13](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-universal-cociente), $h$ induce una biyección continua $\hat h:T\to S^1\times S^1$. Es cerrada por el mismo argumento de la [Proposición 5.14](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-circulo): un cerrado $C$ de $T$ tiene preimagen cerrada en $I^2$, compacta por Heine-Borel en $\mathbb R^2$, y su imagen por $h$ es compacta y por lo tanto cerrada en $S^1\times S^1\subseteq\mathbb R^4$. Para $\Phi$ es igual: es continua, $\Phi(x,y)=\Phi(x',y')$ exactamente cuando $(x,y)\sim(x',y')$ (porque $R+r\cos2\pi y>0$ determina $e(x)$, y la altura y el radio determinan $e(y)$), e induce una biyección continua y cerrada del toro en su imagen. $\blacksquare$

∎

La banda de Möbius también se mete en $\mathbb R^3$, con una media vuelta: con $s=(y-\tfrac12)\,w$ y $0<w<R$,

$$
M(x,y)=\bigl((R+s\cos\pi x)\cos2\pi x,\ (R+s\cos\pi x)\operatorname{sen}2\pi x,\ s\operatorname{sen}\pi x\bigr),\tag{5.6}
$$

y en $x=1$ el factor $\cos\pi x=-1$ manda $y$ al lugar de $1-y$, que es la identificación de la tabla. La botella de Klein y el plano proyectivo no caben en $\mathbb R^3$ sin cortarse: se dibujan como **inmersiones** (*immersions*), superficies que se atraviesan a sí mismas, y caben sin cortarse en $\mathbb R^4$ (la prueba usa la topología algebraica de [Teoría de categorías](https://aaramirez.github.io/mate-teoria-de-categorias/temario.html)). Las tres superficies con media vuelta contienen una banda de Möbius y son **no orientables** (*non-orientable*): un reloj que recorre la banda vuelve girando al revés.

El plano proyectivo es también la esfera $S^2$ con cada punto pegado a su antípoda, y el disco con los puntos opuestos del borde pegados; en el cuadrado se ve lo segundo: las dos identificaciones invertidas pegan cada punto del borde con su simétrico respecto del centro.

*Diagrama: **Del cuadrado a la rosquilla en dos costuras.** Tres dibujos unidos por flechas. Primero, el cuadrado con las flechas azules en los lados izquierdo y derecho y las verdes en los de abajo y arriba. Segundo, el cilindro que sale de pegar el par azul: un tubo cuya costura azul corre a lo largo, con las dos bocas verdes en los extremos. Tercero, el toro que sale de doblar el tubo y pegar sus dos bocas: la costura azul es ahora un paralelo que da la vuelta grande y la verde, un meridiano que rodea el tubo.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#05-diagrama-7))

> **Laboratorio interactivo: Pega los lados de un cuadrado: elige la orientación de cada flecha y mira cómo se arma el toro, la banda de Möbius o la botella de Klein en 3D**
>
> Para cada par de lados elige «sin pegar», «misma orientación» o «invertida», y mueve el deslizador «Pegar» de $0$ (el cuadrado plano) a $1$ (la superficie cerrada). El cuadrado chico de la esquina muestra las flechas; en la superficie, cada costura lleva el color de su par. Arrastra en el vacío o usa «Girar la vista» para rotarla. La lectura dice qué superficie es, cuántos bordes tiene, si es orientable y si cabe en $\mathbb R^3$ sin cortarse.
>
> Con «Pegar» en 0 ves el cuadrado plano; súbelo poco a poco para ver cómo se enrolla. Arrastra sobre el dibujo (también con el dedo) para girarlo.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#05-lab-1

> **Laboratorio interactivo: Camina por el toro plano: sal por un lado y entra por el opuesto, y mira el mismo recorrido sobre la rosquilla**
>
> Elige la pendiente del camino, el punto de partida y cuánto caminas. A la izquierda, el cuadrado: cuando el caminante sale por un lado, reaparece por el opuesto. A la derecha, el mismo recorrido sobre la rosquilla de la [Proposición 5.17](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-toro), que puedes girar. La lectura cuenta los cruces de cada costura y avisa cuando el camino se cierra: con pendiente racional $p/q$ se cierra, y con una irracional como $\sqrt2$ no se cierra nunca.
>
> Arrastra en el cuadrado para mover el punto de partida; arrastra sobre la rosquilla (también con el dedo) para girarla.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#05-lab-2

### Práctica (en la terminal): Armar el toro y la banda de Möbius desde el cuadrado

Vas a parametrizar las dos superficies a partir de $[0,1]^2$, comprobar con números que los lados identificados caen en el mismo punto y dibujarlas con las costuras coloreadas. Trabaja en la carpeta `topologia` del [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html), con el entorno activado:

```
# Windows
cd $HOME\topologia
.venv\Scripts\activate

# macOS y Linux
cd ~/topologia
source .venv/bin/activate
```

1. Guarda este programa como `pegar_cuadrado.py` y ejecútalo con `python pegar_cuadrado.py`.

```
"""El toro y la banda de Möbius como cuadrados con los lados pegados.

Uso: python pegar_cuadrado.py
"""
import numpy as np
import matplotlib.pyplot as plt

R, r, w = 2.0, 0.7, 1.2      # radio mayor y menor del toro; ancho de la banda

def toro(x, y):
    """(x, y) en [0, 1]^2 -> rosquilla: x da la vuelta grande, y la chica."""
    return ((R + r * np.cos(2 * np.pi * y)) * np.cos(2 * np.pi * x),
            (R + r * np.cos(2 * np.pi * y)) * np.sin(2 * np.pi * x),
            r * np.sin(2 * np.pi * y))

def mobius(x, y):
    """(x, y) en [0, 1]^2 -> banda con media vuelta: s es la distancia al alma."""
    s = (y - 0.5) * w
    return ((R + s * np.cos(np.pi * x)) * np.cos(2 * np.pi * x),
            (R + s * np.cos(np.pi * x)) * np.sin(2 * np.pi * x),
            s * np.sin(np.pi * x))

t = np.linspace(0, 1, 201)
distancia = lambda P, Q: np.max(np.linalg.norm(np.array(P) - np.array(Q), axis=0))
print("Toro:   lado izquierdo contra derecho  (0, y) ~ (1, y):    ", distancia(toro(0 * t, t), toro(1 + 0 * t, t)))
print("Toro:   lado de abajo contra arriba    (x, 0) ~ (x, 1):    ", distancia(toro(t, 0 * t), toro(t, 1 + 0 * t)))
print("Möbius: izquierdo contra derecho       (0, y) ~ (1, 1 - y):", distancia(mobius(0 * t, t), mobius(1 + 0 * t, 1 - t)))
print("Möbius: si se pegara sin invertir      (0, y) ~ (1, y):    ", distancia(mobius(0 * t, t), mobius(1 + 0 * t, t)))
# El borde de la banda: los lados y = 0 e y = 1 se encadenan en una sola curva
abajo_fin, arriba_ini = mobius(1.0, 0.0), mobius(0.0, 1.0)
print("Möbius: el lado de abajo termina donde empieza el de arriba:", np.allclose(abajo_fin, arriba_ini))

fig = plt.figure(figsize=(11, 5))
X, Y = np.meshgrid(np.linspace(0, 1, 60), np.linspace(0, 1, 30))
for k, (nombre, f) in enumerate([("toro", toro), ("banda de Möbius", mobius)]):
    ax = fig.add_subplot(1, 2, k + 1, projection="3d")
    ax.plot_surface(*f(X, Y), color="0.85", alpha=0.55, linewidth=0)
    ax.plot(*f(0 * t, t), color="tab:blue", lw=3, label="x = 0")
    ax.plot(*f(1 + 0 * t, t), color="tab:blue", lw=1.5, ls="--", label="x = 1")
    ax.plot(*f(t, 0 * t), color="tab:green", lw=3, label="y = 0")
    ax.plot(*f(t, 1 + 0 * t), color="tab:green", lw=1.5, ls="--", label="y = 1")
    ax.set_title(nombre)
    ax.set_box_aspect((1, 1, 0.45))
    ax.legend(loc="upper left", fontsize=8)
plt.tight_layout()
plt.savefig("pegar_cuadrado.png", dpi=120)
plt.show()
```

2. Gira las figuras con el ratón. En esta máquina, la salida fue:

```
Toro:   lado izquierdo contra derecho  (0, y) ~ (1, y):     6.613092715395707e-16
Toro:   lado de abajo contra arriba    (x, 0) ~ (x, 1):     1.7145055188062944e-16
Möbius: izquierdo contra derecho       (0, y) ~ (1, 1 - y): 6.410414810676054e-16
Möbius: si se pegara sin invertir      (0, y) ~ (1, y):     1.2000000000000002
Möbius: el lado de abajo termina donde empieza el de arriba: True
```

**Qué observar:** en el toro, la línea continua y la punteada de cada color caen una encima de la otra: los lados se pegan sin invertir, con distancias de $10^{-16}$, el error de redondeo. En la banda de Möbius, el lado izquierdo coincide con el derecho **recorrido al revés** ($6\times10^{-16}$ con $1-y$; $1{,}2$, el ancho entero, sin invertir). Los lados verdes forman el borde, y como el de abajo termina donde empieza el de arriba, se encadenan en una sola curva que da dos vueltas: el único borde de la banda.

> **En la práctica.** **El toro en el cómputo.** La pantalla de *Asteroids*, donde lo que sale por un lado entra por el opuesto, es un toro plano: en código, `np.mod(x, 1)`. En dinámica molecular (LAMMPS, GROMACS) la misma identificación se llama **condiciones de frontera periódicas** (*periodic boundary conditions*): la caja es un toro de tres dimensiones, sin paredes. `scipy.ndimage` con `mode="wrap"` y las convoluciones de PyTorch con `padding_mode="circular"` tratan la imagen como un toro. En robótica, el **espacio de configuraciones** (*configuration space*) de un brazo plano con dos articulaciones que giran libremente es el toro $S^1\times S^1$. En el asistente de demostración Lean, mathlib tiene la propiedad universal del producto como `continuous_pi_iff`, las aplicaciones cociente como `Topology.IsQuotientMap`, y los axiomas de la última parte del capítulo como `SecondCountableTopology` y `TopologicalSpace.SeparableSpace`.

## Primer y segundo axioma de numerabilidad

> **Imagínalo así.** Un archivo enorme es manejable si un catálogo numerable de fichas basta para encontrarlo todo. Una topología con base numerable es así: todo abierto es unión de abiertos de una lista. Que cada punto tenga su propia lista numerable de vecindades es más débil: un catálogo por punto.

**Definición 5.18** (axiomas de numerabilidad). Una **base local** (*local base*) en $x\in X$ es una familia $\mathcal B_x$ de abiertos que contienen a $x$ tal que todo abierto que contiene a $x$ contiene algún elemento de $\mathcal B_x$. El espacio $X$ cumple el **primer axioma de numerabilidad** (*first countable*) si cada punto tiene una base local numerable, y el **segundo axioma de numerabilidad** (*second countable*) si su topología tiene una base numerable.

Todo espacio métrico es primer numerable: las bolas $B(x,1/n)$ forman una base local en $x$. Todo segundo numerable es primer numerable: los elementos de la base que contienen a $x$ forman una base local numerable. La numerabilidad de $\mathbb Q$ y la no numerabilidad de $\mathbb R$ están en [Análisis real, cap. 2](https://aaramirez.github.io/mate-analisis-real/02-numerabilidad.html).

El primer axioma es el que hace que las sucesiones basten para describir la topología.

**Proposición 5.19** (en un primer numerable bastan las sucesiones). Sea $X$ primer numerable y $A\subseteq X$. Entonces $x\in\overline A$ si y solo si hay una sucesión de puntos de $A$ que converge a $x$.

**Demostración · [Proposición 5.19](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-sucesiones-bastan).** (⇐) Vale en cualquier espacio: si $a_n\to x$ con $a_n\in A$, todo abierto que contiene a $x$ contiene la cola de la sucesión, y por lo tanto puntos de $A$; eso es $x\in\overline A$ ([cap. 4](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html)).

(⇒) Sea $\{B_1,B_2,\dots\}$ una base local numerable en $x$ y $V_n=B_1\cap\cdots\cap B_n$, que son abiertos, contienen a $x$ y están encajados. Como $x\in\overline A$, cada $V_n$ corta a $A$: elige $a_n\in V_n\cap A$. Si $U$ es un abierto con $x\in U$, hay un $k$ con $B_k\subseteq U$, y para $n\ge k$ se tiene $a_n\in V_n\subseteq V_k\subseteq B_k\subseteq U$. Así $a_n\to x$. $\blacksquare$

∎

Sin el primer axioma esto puede fallar. Lo que da el segundo:

**Proposición 5.20** (lo que da una base numerable). Si $X$ es segundo numerable, entonces:

(a) $X$ es **separable** (*separable*): tiene un subconjunto denso numerable.

(b) $X$ es **de Lindelöf** (*Lindelöf*): todo cubrimiento por abiertos tiene un subcubrimiento numerable.

(c) Todo subespacio de $X$ es segundo numerable.

**Demostración · [Proposición 5.20](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-segundo-consecuencias).** Sea $\mathcal B=\{B_1,B_2,\dots\}$ una base numerable, sin el vacío.

(a) Elige $d_n\in B_n$. El conjunto $D=\{d_n\}$ es numerable, y todo abierto no vacío contiene algún $B_n$ y con él a $d_n$: $D$ es denso.

(b) Sea $\mathcal U$ un cubrimiento por abiertos. Sea $N$ el conjunto de los $n$ tales que $B_n$ está dentro de algún elemento de $\mathcal U$, y para cada $n\in N$ elige uno, $U_n\supseteq B_n$. La familia $\{U_n\}_{n\in N}$ es numerable y cubre: si $x\in X$, está en algún $U\in\mathcal U$ y hay un $B_n$ con $x\in B_n\subseteq U$; entonces $n\in N$ y $x\in B_n\subseteq U_n$.

(c) Si $A\subseteq X$, los conjuntos $B_n\cap A$ son abiertos de la topología relativa y forman una base de ella: un abierto relativo es $U\cap A$ con $U$ abierto, $U=\bigcup_{n\in N'}B_n$, y $U\cap A=\bigcup_{n\in N'}(B_n\cap A)$. $\blacksquare$

∎

**Ejemplo 5.21** (un discreto no numerable). Sea $X$ no numerable con la topología discreta. Es primer numerable ($\{\{x\}\}$ es una base local en $x$), pero no segundo numerable: toda base contiene a cada $\{x\}$, porque $\{x\}$ es abierto y el único abierto no vacío dentro de él es él mismo. Tampoco es separable: cada punto es un abierto, así que un denso tiene que contener a todos.

La recta de Sorgenfrey muestra que la separabilidad sola no da una base numerable.

**Observación 5.22** (Zoológico de espacios: vuelve la recta de Sorgenfrey). En $\mathbb R_\ell$, con la base $[a,b)$ del [cap. 4](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html), esta visita ilustra que «separable» y «primer numerable» juntos no implican «segundo numerable». Es **primer numerable**: $\{[x,x+\tfrac1n)\}_n$ es una base local en $x$. Es **separable**: todo $[a,b)$ contiene un racional, así que $\mathbb Q$ es denso. Y **no es segundo numerable**. Sea $\mathcal B$ una base cualquiera. Para cada $x$, el abierto $[x,x+1)$ contiene a $x$, así que hay un $B_x\in\mathcal B$ con $x\in B_x\subseteq[x,x+1)$; entonces $x=\min B_x$. Si $x\neq y$, los conjuntos $B_x$ y $B_y$ tienen mínimos distintos, luego son distintos: $x\mapsto B_x$ es inyectiva de $\mathbb R$ en $\mathcal B$, y $\mathcal B$ no es numerable.

> **Laboratorio interactivo: Contar abiertos: elige la recta usual, la de Sorgenfrey o un conjunto no numerable con la discreta, y mira a la página intentar armar una base numerable y un denso numerable**
>
> La página propone una base numerable candidata: los intervalos con extremos racionales de denominador hasta $N$ (o los $[a,b)$ con esos extremos en Sorgenfrey). Elige un punto $x$ y un abierto que lo contiene, y mira si algún elemento de la lista cabe entre los dos. En la recta usual, al subir $N$ siempre aparece uno. En Sorgenfrey, con $x$ irracional nunca: hace falta un básico que empiece exactamente en $x$. En el discreto, hace falta el punto solo. La lectura resume los tres axiomas para el espacio elegido.
>
> Sube N para tener más elementos en la lista (siempre es numerable) y achica r para pedir más precisión. La ampliación de abajo está centrada en x.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#05-lab-4

*Diagrama: **Quién implica a quién.** Cinco cajas: «métrico», «segundo numerable», «primer numerable», «separable» y «Lindelöf». Flechas verdes: segundo numerable ⇒ primer numerable, ⇒ separable y ⇒ Lindelöf; métrico ⇒ primer numerable. Una llave naranja reúne separable, segundo numerable y Lindelöf con el rótulo «en un métrico, las tres son lo mismo». Una flecha tachada de separable a segundo numerable lleva la etiqueta «$\mathbb R_\ell$: separable, no segundo numerable».* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#05-diagrama-8))

## Separabilidad y su relación con el segundo axioma en los espacios métricos

Los densos y los separables en espacios métricos son del [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html): $\mathbb R^n$ es separable porque $\mathbb Q^n$ es denso. En los métricos, la separabilidad, que es una condición sobre puntos, alcanza para controlar los abiertos.

**Teorema 5.23** (separable ⇔ segundo numerable en métricos). Un espacio métrico $(X,d)$ es separable si y solo si es segundo numerable.

La idea: con un denso numerable $D$, las bolas de centro en $D$ y radio $1/m$ son una base, porque cerca de cada punto hay un punto de $D$ y una bola chica centrada en él atrapa al punto sin salirse del abierto.

**Demostración · [Teorema 5.23](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-metrico-separable).** (⇐) Es la [Proposición 5.20](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-segundo-consecuencias).

(⇒) Sea $D=\{d_1,d_2,\dots\}$ denso. La familia $\mathcal B=\{B(d_k,\tfrac1m):\ k,m\in\mathbb N\}$ es numerable. Veamos que es una base: sea $U$ abierto y $x\in U$. Hay un $m$ con $B(x,\tfrac2m)\subseteq U$, y por la densidad hay un $d_k\in B(x,\tfrac1m)$. Entonces $x\in B(d_k,\tfrac1m)$, porque $d(x,d_k)<\tfrac1m$, y si $y\in B(d_k,\tfrac1m)$,

$$
d(y,x)\le d(y,d_k)+d(d_k,x)<\tfrac1m+\tfrac1m=\tfrac2m,\tag{5.7}
$$

así que $B(d_k,\tfrac1m)\subseteq B(x,\tfrac2m)\subseteq U$. $\blacksquare$

∎

*Diagrama: **Por qué las bolas con centro en el denso son una base.** Un abierto $U$ con forma de mancha, un punto $x$ adentro y la bola $B(x,2/m)$ dentro de $U$, en línea discontinua. Más cerca de $x$, a distancia menor que $1/m$, un punto $d_k$ del denso, y la bola $B(d_k,1/m)$ en azul: contiene a $x$ y queda dentro de $B(x,2/m)$. Un rótulo con la desigualdad triangular: $d(y,x)<1/m+1/m$.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#05-diagrama-9))

**Corolario 5.24** (la recta de Sorgenfrey no es metrizable). No hay ninguna métrica en $\mathbb R$ cuya topología sea la de $\mathbb R_\ell$.

**Demostración · [Corolario 5.24](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-sorgenfrey-no-metrizable).** $\mathbb R_\ell$ es separable y no es segundo numerable ([Observación 5.22](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-zoo-sorgenfrey)). Si viniera de una métrica, el [Teorema 5.23](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-metrico-separable) lo haría segundo numerable. $\blacksquare$

∎

Los métricos también son de Lindelöf exactamente cuando son separables: para la vuelta, se toma un subcubrimiento numerable de las bolas $B(x,\tfrac1m)$ para cada $m$ y se juntan sus centros. Otro corolario: un subespacio de un métrico separable es separable (es segundo numerable y métrico); fuera de los métricos falla, como muestra el ejercicio de la antidiagonal de Sorgenfrey. Hay métricos no separables, como $B(\mathbb N)$ con la métrica del supremo del [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html), mientras que $C[a,b]$ es separable por el teorema de Weierstrass del [cap. 10](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html).

*Diagrama: **¿Qué axiomas de numerabilidad cumple?** Un diagrama de flujo. Rombo inicial: ¿el espacio es métrico? Si sí: es primer numerable; rombo «¿tiene un denso numerable?»; si sí, es segundo numerable y de Lindelöf; si no, ninguno de los dos. Si no es métrico: rombo «¿cada punto tiene una base local numerable?» (primer numerable o no) y rombo «¿hay una base numerable?»; si no se encuentra, buscar una familia no numerable de abiertos que una base tenga que distinguir, como los $[x,x+1)$ de Sorgenfrey o los $\{x\}$ de un discreto. Una nota al pie: si es separable y no segundo numerable, no es metrizable.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#05-diagrama-10))

## Ejercicios

**Ejercicio 5.1** ★☆☆. En el toro $I^2/{\sim}$, ¿cuántos puntos del cuadrado hay en la clase de $(0,0)$? ¿Y en la de $(0,\tfrac12)$? ¿Y en la de $(\tfrac13,\tfrac12)$? Responde lo mismo para la botella de Klein.

**Pista.** Aplica las dos identificaciones una tras otra a cada esquina.

**Solución.** Toro: $(0,0)\sim(1,0)\sim(1,1)\sim(0,1)$, cuatro puntos; $(0,\tfrac12)\sim(1,\tfrac12)$, dos; $(\tfrac13,\tfrac12)$ está en el interior, uno. Klein: $(0,0)\sim(1,0)$ por el primer par, $(0,0)\sim(1,1)$ y $(1,0)\sim(0,1)$ por el segundo: otra vez las cuatro esquinas. $(0,\tfrac12)\sim(1,\tfrac12)$, dos, y el punto interior, uno.

**Ejercicio 5.2** ★☆☆. Demuestra que la proyección $\pi_1:\mathbb R^2\to\mathbb R$ es abierta pero no cerrada.

**Pista.** Para abierta, mira la imagen de un rectángulo. Para no cerrada, piensa en la hipérbola $xy=1$.

**Solución.** La imagen de un abierto básico $U\times V$ ($V\neq\varnothing$) es $U$, y la imagen de una unión es la unión de las imágenes: $\pi_1$ es abierta. La hipérbola $H=\{(x,y):xy=1\}$ es cerrada (preimagen de $\{1\}$ por la función continua $xy$), pero $\pi_1(H)=\mathbb R\setminus\{0\}$ no es cerrado.

**Ejercicio 5.3** ★★☆. En $\mathbb R$, identifica cada $x$ con $-x$. Demuestra que $\mathbb R/{\sim}$ es homeomorfo a $[0,\infty)$.

**Pista.** Usa $h(x)=|x|$ y, para la inversa, muestra que la función inducida es abierta.

**Solución.** $h$ es continua, sobreyectiva sobre $[0,\infty)$ y $h(x)=h(y)$ si y solo si $x\sim y$: induce una biyección continua $\hat h$. Si $U$ es abierto en el cociente, $W=q^{-1}(U)$ es un abierto simétrico de $\mathbb R$, y $\hat h(U)=h(W)=W\cap[0,\infty)$ (por la simetría), que es abierto en $[0,\infty)$. Así $\hat h$ es abierta y su inversa es continua.

**Ejercicio 5.4** ★★☆. Sea $X$ primer numerable. Demuestra que $f:X\to Y$ es continua si y solo si $x_n\to x$ implica $f(x_n)\to f(x)$.

**Pista.** Para la vuelta, prueba $f(\overline A)\subseteq\overline{f(A)}$ con la [Proposición 5.19](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-sucesiones-bastan) y recuerda que eso caracteriza la continuidad.

**Solución.** La ida vale siempre (está en la [Proposición 5.5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-convergencia-coordenadas)). Para la vuelta, si $x\in\overline A$, hay $a_n\in A$ con $a_n\to x$, así que $f(a_n)\to f(x)$ y $f(x)\in\overline{f(A)}$. Si $C\subseteq Y$ es cerrado y $A=f^{-1}(C)$, entonces $f(\overline A)\subseteq\overline{f(A)}\subseteq C$, es decir $\overline A\subseteq A$: la preimagen de todo cerrado es cerrada.

**Ejercicio 5.5** ★★☆. Demuestra que $B(\mathbb N)$, las sucesiones reales acotadas con $d_\infty(x,y)=\sup_n|x_n-y_n|$, no es separable.

**Pista.** Las sucesiones de ceros y unos son tantas como los subconjuntos de $\mathbb N$.

**Solución.** Para cada $A\subseteq\mathbb N$, la sucesión indicadora $\chi_A$ está en $B(\mathbb N)$, y si $A\neq A'$, $d_\infty(\chi_A,\chi_{A'})=1$. Las bolas $B(\chi_A,\tfrac12)$ son disjuntas dos a dos y no numerables (hay tantas como subconjuntos de $\mathbb N$, [Lógica y conjuntos, cap. 9](https://aaramirez.github.io/mate-logica-y-conjuntos/09-cardinalidad.html)). Un denso necesita un punto en cada una, así que no puede ser numerable.

**Ejercicio 5.6** ★★☆. En el plano de Sorgenfrey $\mathbb R_\ell\times\mathbb R_\ell$, demuestra que la antidiagonal $L=\{(x,-x)\}$ es un subespacio discreto y no numerable, y concluye que un subespacio de un espacio separable puede no ser separable.

**Pista.** Corta $L$ con el abierto básico $[x,x+1)\times[-x,-x+1)$.

**Solución.** Si $(y,-y)\in[x,x+1)\times[-x,-x+1)$, entonces $y\ge x$ y $-y\ge-x$, así que $y=x$: el abierto corta a $L$ solo en $(x,-x)$, y cada punto de $L$ es abierto en $L$. $L$ es discreto y no numerable, luego no es separable (el [Ejemplo 5.21](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html#top05-ej-discreto)). Pero el plano de Sorgenfrey es separable: $\mathbb Q^2$ corta a todo $[a,b)\times[c,d)$.

**Ejercicio 5.7** ★★★. Demuestra que $\mathbb R^\omega$ con la topología de cajas no es primer numerable en $0$.

**Pista.** Dada una familia numerable de vecindades, cada una contiene una caja de lados $a_{n,k}$. Arma una caja que use el lado $a_{k,k}/2$ en la coordenada $k$.

**Solución.** Sea $\{B_n\}$ una familia numerable de abiertos que contienen a $0$. Cada $B_n$ contiene una caja $\prod_k(-a_{n,k},a_{n,k})$ con $a_{n,k}>0$. Sea $U=\prod_k(-\tfrac{a_{k,k}}2,\tfrac{a_{k,k}}2)$, abierto en la de cajas. Ningún $B_n$ está dentro de $U$: el punto con coordenada $n$ igual a $\tfrac34a_{n,n}$ y las demás nulas está en $B_n$ y no en $U$. Así no hay base local numerable en $0$.

## Con la IA

### Prompt para la IA: Ponme a prueba con cuadrados pegados

```
Dibújame con texto un cuadrado con flechas en los lados (por ejemplo, «izquierda hacia arriba, derecha hacia abajo, abajo sin pegar»). Yo diré qué superficie sale, cuántos bordes tiene y si es orientable. Si me equivoco, pídeme que siga con el dedo uno de los lados sin pegar hasta volver al punto de partida. Al final, pídeme la relación de equivalencia escrita con fórmulas.
```

### Prompt para la IA: Revisa mi demostración de que un cociente es un espacio conocido

```
Te voy a pasar una demostración de que un cociente $X/{\sim}$ es homeomorfo a un espacio $Y$. Revisa que la función sea constante en las clases, que la inducida sea biyectiva y, sobre todo, cómo justifico que la inversa es continua: si uso compacidad, que $X$ sea compacto y $Y$ métrico o Hausdorff. Señala el primer hueco sin escribir la demostración por mí.
```

## La idea clave

La topología producto restringe finitas coordenadas, es la menos fina que hace continuas a las proyecciones y con ella una función al producto es continua si lo es cada coordenada; la de cajas tiene demasiados abiertos. La cociente es la más fina que hace continua a la proyección: así salen el círculo, el toro, la banda de Möbius, la botella de Klein, el plano proyectivo y la recta con dos orígenes. En un métrico, separable y segundo numerable son lo mismo, y por eso la recta de Sorgenfrey no es metrizable. **Los espacios nuevos se fabrican multiplicando y pegando: la topología producto y la cociente son las mínimas que hacen continuas a las proyecciones.**

## Pruébate

### Pruébate

- **¿Cuántas coordenadas restringe un abierto básico de la topología producto?**
  Respuesta: Finitas; las demás son el factor entero.
- **¿Por qué $(\tfrac1n,\tfrac1n,\dots)$ no converge a $0$ con la topología de cajas?**
  Respuesta: Porque la caja $\prod(-\tfrac1k,\tfrac1k)$ deja fuera a cada término: la coordenada $n$ de $x^{(n)}$ es $\tfrac1n$.
- **¿Cuándo es abierto un conjunto $U$ del cociente $X/{\sim}$?**
  Respuesta: Cuando su preimagen $q^{-1}(U)$ es abierta en $X$.
- **¿Qué identificación distingue al toro de la botella de Klein?**
  Respuesta: El segundo par de lados: en el toro se pega sin invertir, $(x,0)\sim(x,1)$; en la botella, invertido, $(x,0)\sim(1-x,1)$.
- **¿Cuántos bordes tiene la banda de Möbius y por qué?**
  Respuesta: Uno: los lados de abajo y arriba se encadenan, porque $(0,0)\sim(1,1)$ y $(0,1)\sim(1,0)$.
- **¿Por qué la recta de Sorgenfrey no es metrizable?**
  Respuesta: Porque es separable y no segundo numerable, y en un métrico las dos cosas son equivalentes.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la característica de Euler de una superficie y cuánto vale para el toro, la botella de Klein y el plano proyectivo?
   Pista: busca «Euler characteristic torus Klein bottle projective plane».
2. ¿Qué es la superficie de Boy y por qué es una manera de dibujar el plano proyectivo en el espacio?
   Pista: busca «Boy's surface immersion projective plane».
3. ¿Qué dice el teorema de clasificación de las superficies compactas?
   Pista: busca «classification of surfaces connected sum».
4. ¿Es la recta de Sorgenfrey un espacio de Lindelöf? ¿Y el plano de Sorgenfrey?
   Pista: busca «Sorgenfrey line Lindelöf».
5. ¿Por qué el producto de dos aplicaciones cociente puede no ser una aplicación cociente?
   Pista: busca «product of quotient maps not quotient».

## Para saber más

### Para saber más

- [Product topology](https://en.wikipedia.org/wiki/Product_topology) · la topología producto, la de cajas y la propiedad universal, en inglés
- [Quotient space (topology)](https://en.wikipedia.org/wiki/Quotient_space_(topology)) · la topología cociente con muchos ejemplos de pegado, en inglés
- [Fundamental polygon](https://en.wikipedia.org/wiki/Fundamental_polygon) · las superficies como polígonos con los lados pegados, en inglés
- [Second-countable space](https://en.wikipedia.org/wiki/Second-countable_space) · el segundo axioma de numerabilidad y su relación con la separabilidad, en inglés
- [Line with two origins](https://en.wikipedia.org/wiki/Line_with_two_origins) · el cociente localmente euclídeo que no es Hausdorff, en inglés
- [π-Base](https://topology.pi-base.org/) · base de datos de espacios topológicos y sus propiedades, con contraejemplos buscables, en inglés
- [mathlib: Topology.Bases](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Topology/Bases.html) · bases, separabilidad y segundo axioma en el asistente de demostración Lean, en inglés

---

# Axiomas de separación: Hausdorff, regulares y normales

*En la topología cofinita de la recta, la sucesión 1, 2, 3, … converge a 0, a π y a cualquier otro número a la vez. Los axiomas de separación miden cuánto se pueden apartar los puntos y los cerrados con abiertos, y ordenan los espacios en una escalera: T₀, T₁, Hausdorff, regular y normal. Arriba de todo están los espacios métricos. El capítulo demuestra que en un Hausdorff los límites son únicos, que todo métrico es normal y los dos teoremas que convierten la separación con abiertos en separación con funciones: el lema de Urysohn, con los racionales diádicos, y el teorema de extensión de Tietze. Cierra con la pregunta de cuándo una topología viene de una métrica.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 4](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html) aparecieron espacios donde la intuición de $\mathbb R^n$ falla: la topología cofinita, el espacio de Sierpinski, la de Zariski. En el [cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html), la recta con dos orígenes. Lo que les falta es la capacidad de **separar**: apartar dos puntos, o un punto y un cerrado, o dos cerrados, con abiertos disjuntos. Este capítulo ordena esa capacidad en una escalera y muestra qué se gana en cada escalón. El premio está arriba: en un espacio normal hay funciones continuas que valen $0$ en un cerrado y $1$ en otro, y toda función continua en un cerrado se extiende a todo el espacio.

## T₀, T₁ y Hausdorff: separar puntos con abiertos

> **Imagínalo así.** Dos personas en un edificio. Con la exigencia mínima, al menos una tiene un cuarto donde la otra no entra. Con una más fuerte, cada una tiene un cuarto sin la otra, aunque los cuartos se crucen. Con la más fuerte, cada una tiene su cuarto y los dos cuartos no comparten nada: se puede cerrar una puerta entre ellas. Los cuartos son los abiertos, y las tres exigencias son T₀, T₁ y Hausdorff.

**Definición 6.1** (T₀, T₁ y Hausdorff). Un espacio topológico $X$ es:

- **T₀** (*Kolmogorov space*) si para cada par de puntos distintos hay un abierto que contiene a uno y no al otro;
- **T₁** (*Fréchet space*, *accessible space*) si para cada par $x\neq y$ hay un abierto que contiene a $x$ y no a $y$ (y otro con los papeles cambiados);
- **de Hausdorff** o **T₂** (*Hausdorff space*) si para cada par $x\neq y$ hay abiertos disjuntos $U\ni x$ y $V\ni y$.

Cada propiedad implica la anterior. Felix Hausdorff puso la tercera entre los axiomas de los espacios topológicos en su libro *Grundzüge der Mengenlehre* (1914); hoy es una propiedad aparte, porque los espacios que no la cumplen (como la topología de Zariski de la geometría algebraica) también importan.

*Diagrama: **Separar dos puntos: tres grados.** Tres paneles con los mismos dos puntos $x$ (azul) e $y$ (verde). En T₀, un solo abierto, una mancha azul alrededor de $x$ que deja fuera a $y$. En T₁, dos manchas que se superponen en el medio: la azul contiene a $x$ y no a $y$, la verde contiene a $y$ y no a $x$. En Hausdorff, dos manchas separadas por un espacio en blanco.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#06-diagrama-1))

**Proposición 6.2** (T₁ es tener los puntos cerrados). $X$ es T₁ si y solo si cada conjunto $\{x\}$ es cerrado.

**Demostración · [Proposición 6.2](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#top06-t1-cerrados).** (⇒) Si $y\neq x$, hay un abierto $U_y$ con $y\in U_y$ y $x\notin U_y$. Entonces $X\setminus\{x\}=\bigcup_{y\neq x}U_y$ es abierto. (⇐) Si $\{y\}$ es cerrado, $X\setminus\{y\}$ es un abierto que contiene a $x$ y no a $y$. $\blacksquare$

∎

**Proposición 6.3** (subespacios y productos de Hausdorff). Todo subespacio de un Hausdorff es Hausdorff, y un producto de espacios de Hausdorff, con la topología producto, es Hausdorff.

**Demostración · [Proposición 6.3](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#top06-hausdorff-hereda).** Si $A\subseteq X$ y $x\neq y$ están en $A$, los abiertos disjuntos $U$, $V$ de $X$ dan los abiertos relativos disjuntos $U\cap A$, $V\cap A$. En un producto, si $x\neq y$, difieren en alguna coordenada $\beta$: $x_\beta\neq y_\beta$. Si $U$, $V$ son abiertos disjuntos de $X_\beta$ con $x_\beta\in U$ e $y_\beta\in V$, entonces $\pi_\beta^{-1}(U)$ y $\pi_\beta^{-1}(V)$ son abiertos disjuntos del producto ([cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html)) que separan a $x$ y a $y$. $\blacksquare$

∎

Los cocientes no heredan la propiedad: la recta con dos orígenes es un cociente de dos rectas.

**Observación 6.4** (Zoológico de espacios: cuatro visitas en el escalón de los puntos)

- **El espacio de Sierpinski** $\{0,1\}$, con abiertos $\varnothing,\{1\},\{0,1\}$, es **T₀ y no T₁**: $\{1\}$ contiene a $1$ y no a $0$, pero el único abierto que contiene a $0$ es el espacio entero. Ilustra que T₀ no basta para que los puntos sean cerrados: $\{1\}$ no lo es.
- **El espacio de cuatro puntos** $X=\{a,b,c,d\}$, cuyos abiertos son $\varnothing$, $\{a\}$, $\{a,b\}$, $\{c\}$, $\{a,c\}$, $\{a,b,c\}$ y $X$ (el del laboratorio del [cap. 4](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html)) es T₀ y **no es T₁**: todo abierto que contiene a $d$ es $X$, y contiene a $a$.
- **La topología de Zariski** en $\mathbb R$, que coincide con la cofinita, es T₁ y **no es Hausdorff** (lo demuestra la sección siguiente). Ilustra por qué la geometría algebraica trabaja con espacios que no son Hausdorff.
- **La recta con dos orígenes** del [cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html) es **T₁ y no Hausdorff**. Es T₁: el complemento de $\{0\}$ tiene como preimagen la unión de $(\mathbb R\setminus\{0\})\times\{0\}$ y $\mathbb R\times\{1\}$, que es abierta, y lo mismo para los demás puntos. No es Hausdorff: las vecindades de $0$ y $0'$ siempre se cortan. Como es localmente euclídea, ilustra por qué la definición de **variedad** (*manifold*) exige además la propiedad de Hausdorff ([Geometría diferencial](https://aaramirez.github.io/mate-geometria-diferencial/temario.html)).

## En un Hausdorff los límites son únicos; en la cofinita no

En la recta, una sucesión no puede acercarse a dos números a la vez, porque a la larga tendría que estar en dos intervalos disjuntos. El argumento solo usa abiertos disjuntos.

**Teorema 6.5** (unicidad de los límites). En un espacio de Hausdorff, una sucesión converge a lo sumo a un punto.

**Demostración · [Teorema 6.5](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#top06-limites-unicos).** Supón $x_n\to x$ y $x_n\to y$ con $x\neq y$. Sean $U\ni x$ y $V\ni y$ abiertos disjuntos. Hay un $N_1$ con $x_n\in U$ para $n\ge N_1$ y un $N_2$ con $x_n\in V$ para $n\ge N_2$. Para $n\ge\max(N_1,N_2)$, $x_n\in U\cap V=\varnothing$: imposible. $\blacksquare$

∎

*Diagrama: **Por qué el límite es único, y cuándo deja de serlo.** A la izquierda, en un Hausdorff, dos abiertos disjuntos alrededor de $L$ y de $L'$ y una sucesión cuyos puntos se amontonan en el de $L$: la cola no puede estar también en el de $L'$. A la derecha, en la cofinita, la recta con los enteros $1,2,3,\dots$ marcados y dos abiertos, cada uno la recta menos unos pocos puntos (dibujados como huecos): los dos contienen todos los enteros desde uno en adelante.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#06-diagrama-2))

La cofinita es el ejemplo opuesto: es T₁, porque los finitos son cerrados, pero dos abiertos no vacíos nunca son disjuntos.

**Observación 6.6** (Zoológico de espacios: vuelve la topología cofinita). Esta visita ilustra la hipótesis «Hausdorff» del [Teorema 6.5](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#top06-limites-unicos). En $\mathbb R$ con la cofinita, si $U=\mathbb R\setminus F$ y $V=\mathbb R\setminus G$ con $F$, $G$ finitos, entonces $U\cap V=\mathbb R\setminus(F\cup G)$, que es infinito: **T₁ y no Hausdorff**. Y la sucesión $x_n=n$ **converge a todos los puntos**. Sea $p\in\mathbb R$ y $U=\mathbb R\setminus F$ un abierto que contiene a $p$. Como $F$ es finito, solo finitos términos $x_n$ están en $F$; si $N$ es mayor que todos ellos, para $n\ge N$ se tiene $x_n\in U$. Así $x_n\to p$ para todo $p$. La única forma de que una sucesión no converja aquí es que repita un valor infinitas veces.

> **Laboratorio interactivo: Una sucesión en la topología cofinita que converge a todos los puntos a la vez**
>
> Elige un punto $p$ y arma un abierto cofinito que lo contiene: toca la recta para agregar o quitar puntos del conjunto finito $F$ que se excluye. La lectura dice desde qué $n$ todos los términos $x_n=n$ están en $\mathbb R\setminus F$. Cambia a la topología usual y mira lo contrario: con el intervalo $(p-\varepsilon,p+\varepsilon)$, la sucesión se va y no vuelve.
>
> Toca la recta para agregar o quitar un punto de F (cerca de un entero, se toma el entero). En la cofinita, los términos de afuera son los que caíste en F: siempre finitos.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#06-lab-2

El recíproco del [Teorema 6.5](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#top06-limites-unicos) es falso en general: hay espacios que no son Hausdorff donde toda sucesión tiene a lo sumo un límite. Pero en los primer numerables es cierto (un ejercicio lo pide), porque ahí las sucesiones bastan para describir la topología ([cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html)).

## Espacios regulares y normales: separar cerrados

Un punto es el cerrado más chico. El siguiente paso es separar un punto de un cerrado, y luego dos cerrados.

**Definición 6.7** (regular y normal). Sea $X$ un espacio T₁.

- $X$ es **regular** (*regular space*) si para cada cerrado $C$ y cada punto $x\notin C$ hay abiertos disjuntos $U\ni x$ y $V\supseteq C$.
- $X$ es **normal** (*normal space*) si para cada par de cerrados disjuntos $A$, $B$ hay abiertos disjuntos $U\supseteq A$ y $V\supseteq B$.

**Observación 6.8** (la convención de este curso). Aquí «regular» y «normal» incluyen T₁, como en el libro de Munkres. Así los puntos son cerrados y la escalera es una cadena: normal ⇒ regular ⇒ Hausdorff ⇒ T₁ ⇒ T₀ (para la segunda flecha, se separa $x$ del cerrado $\{y\}$). Algunos textos llaman T₃ y T₄ a las versiones sin T₁, y otros al revés; al leer otro libro, conviene mirar su definición. En mathlib, `RegularSpace` y `NormalSpace` no incluyen T₁, y `T3Space` y `T4Space` sí.

*Diagrama: **Separar cerrados.** Dos paneles. A la izquierda, regular: un punto $x$ y un cerrado $C$ con forma de riñón, cada uno dentro de su abierto (líneas discontinuas) y los dos abiertos sin tocarse. A la derecha, normal: dos cerrados $A$ y $B$, uno alargado y otro con forma de media luna, cada uno envuelto por un abierto, y entre los dos abiertos una franja vacía.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#06-diagrama-3))

Una reformulación con clausuras, que es la que se usa en las demostraciones:

**Lema 6.9** (separar con una clausura en medio). Sea $X$ un espacio T₁. Entonces $X$ es normal si y solo si para cada cerrado $A$ y cada abierto $U\supseteq A$ hay un abierto $V$ con

$$
A\subseteq V\subseteq\overline V\subseteq U.\tag{6.1}
$$

Lo mismo con «regular», cambiando $A$ por un punto.

**Demostración · [Lema 6.9](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#top06-reformulacion).** (⇒) $A$ y $B=X\setminus U$ son cerrados disjuntos. Sean $V\supseteq A$ y $W\supseteq B$ abiertos disjuntos. Como $V\subseteq X\setminus W$, que es cerrado, $\overline V\subseteq X\setminus W\subseteq X\setminus B=U$.

(⇐) Si $A$, $B$ son cerrados disjuntos, $U=X\setminus B$ es un abierto que contiene a $A$. Con $V$ como en [(6.1)](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#eq:top06-encaje), $V$ y $X\setminus\overline V$ son abiertos disjuntos, $A\subseteq V$ y $B=X\setminus U\subseteq X\setminus\overline V$. Para «regular» la prueba es la misma con $A=\{x\}$. $\blacksquare$

∎

*Diagrama: **La escalera de separación.** Cinco escalones de abajo hacia arriba: T₀, T₁, Hausdorff, regular y normal, con «métrico» en lo más alto. Junto a cada escalón, el ejemplo que lo alcanza pero no sube al siguiente: la indiscreta en dos puntos no llega ni a T₀; Sierpinski se queda en T₀; la cofinita, en T₁; la topología $\mathbb R_K$, en Hausdorff (se nombra); el plano de Sorgenfrey, en regular; la recta de Sorgenfrey y todo métrico llegan a normal.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#06-diagrama-4))

**Observación 6.10** (Zoológico de espacios: vuelve la recta de Sorgenfrey). Esta visita ilustra que normal no implica metrizable. $\mathbb R_\ell$ es **normal**. Es T₁ (sus abiertos contienen a los de la usual). Sean $A$, $B$ cerrados disjuntos. Para cada $a\in A$, como $X\setminus B$ es abierto, hay un $[a,x_a)$ que no corta a $B$; para cada $b\in B$, un $[b,x_b)$ que no corta a $A$. Sean $U=\bigcup_{a}[a,x_a)$ y $V=\bigcup_b[b,x_b)$. Si se cortaran, habría $[a,x_a)\cap[b,x_b)\neq\varnothing$; si $a<b$, eso obliga a $b\in[a,x_a)$, que no corta a $B$; si $b<a$, a $a\in[b,x_b)$, que no corta a $A$. Así $U$ y $V$ separan. Pero $\mathbb R_\ell$ no es metrizable ([cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html)). Y el producto de dos normales puede no serlo: el **plano de Sorgenfrey** $\mathbb R_\ell\times\mathbb R_\ell$ es regular y no es normal, como mostró Robert Sorgenfrey en 1947. Aquí solo se nombra: la antidiagonal del ejercicio del cap. 5 es la pieza clave.

*Diagrama: **El zoológico frente a la escalera.** Una tabla con una fila por espacio (indiscreta, Sierpinski, cuatro puntos, cofinita, Zariski en $\mathbb R$, recta con dos orígenes, recta de Sorgenfrey, plano de Sorgenfrey, $\mathbb R^\omega$ producto, métricos) y una columna por axioma (T₀, T₁, T₂, regular, normal). Cada celda tiene un sí verde o un no naranja; en cada fila los síes van de izquierda a derecha sin huecos, porque la escalera es una cadena.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#06-diagrama-5))

> **Laboratorio interactivo: La escalera de separación: elige un espacio, predice qué axiomas cumple de T₀ a normal y mira la página mostrar el par de puntos o de cerrados que no se separa**
>
> Elige un espacio, marca los axiomas que crees que cumple y pulsa «Comprobar». La página pinta la escalera con tus aciertos y errores y, en el primer escalón que falla, dibuja el testigo: los dos puntos que ningún par de abiertos separa, o el punto y el cerrado. Los espacios son la indiscreta, Sierpinski, el espacio de cuatro puntos, la cofinita, la recta con dos orígenes, la recta y el plano de Sorgenfrey y la recta usual.
>
> Marca lo que crees y pulsa «Comprobar». Recuerda que la escalera es una cadena: si un escalón falla, fallan todos los de arriba.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#06-lab-3

## Todo espacio métrico es normal

En un espacio métrico hay una manera explícita de separar: cada punto va del lado del cerrado que tiene más cerca. Se usa la distancia a un conjunto $d(x,A)=\inf_{a\in A}d(x,a)$ del [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html), que cumple $d(x,A)=0$ si y solo si $x\in\overline A$, y es una función de Lipschitz de constante $1$ ([cap. 2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html)), así que es continua.

**Teorema 6.11** (todo métrico es normal). Todo espacio métrico es normal.

**Demostración · [Teorema 6.11](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#top06-metrico-normal).** $X$ es T₁ porque $X\setminus\{x\}=\bigcup_{n}\{y:\ d(x,y)>1/n\}$ es abierto. Sean $A$, $B$ cerrados disjuntos y no vacíos (si uno es vacío, $U=X$ y $V=\varnothing$ sirven). Define

$$
U=\{x:\ d(x,A)<d(x,B)\},\qquad V=\{x:\ d(x,B)<d(x,A)\}.\tag{6.2}
$$

Son abiertos, porque $x\mapsto d(x,A)-d(x,B)$ es continua y $U$, $V$ son las preimágenes de $(-\infty,0)$ y $(0,\infty)$. Son disjuntos por definición. Si $a\in A$, entonces $d(a,A)=0$, y $d(a,B)>0$ porque $a\notin B=\overline B$: así $a\in U$. Del mismo modo $B\subseteq V$. $\blacksquare$

∎

*Diagrama: **La separación de un métrico.** Dos cerrados del plano: un disco $A$ en azul y un segmento grueso $B$ en verde. La curva naranja de los puntos que están a la misma distancia de los dos parte el plano: del lado de $A$, el abierto $U=\{d(x,A)<d(x,B)\}$, sombreado en azul claro; del lado de $B$, el abierto $V$, en verde claro. Un punto suelto muestra sus dos distancias, a $A$ y a $B$, como segmentos punteados.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#06-diagrama-6))

**Corolario 6.12** (tres espacios que no vienen de ninguna métrica). La topología cofinita de $\mathbb R$, la recta con dos orígenes y el espacio de Sierpinski no son metrizables.

**Demostración · [Corolario 6.12](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#top06-no-metrizables).** Todo métrico es normal y por lo tanto Hausdorff, y ninguno de los tres lo es. $\blacksquare$

∎

**Observación 6.13** (Zoológico de espacios: vuelve ℝ^ω). Esta visita ilustra el lado bueno de la topología producto. Con ella, $\mathbb R^\omega$ es **metrizable**, y por lo tanto normal: la métrica $D(x,y)=\sup_k\min(|x_k-y_k|,1)/k$ da la topología producto (se nombra sin demostración). Con la topología de cajas, en cambio, no es primer numerable en $0$ (un ejercicio del [cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html)) y por eso no es metrizable.

## El lema de Urysohn, con la demostración por los racionales diádicos

> **Imagínalo así.** Un mapa topográfico entre un valle $A$ a nivel $0$ y una meseta $B$ a nivel $1$. Las curvas de nivel $\tfrac12$, $\tfrac14$, $\tfrac34$, … van encerrando regiones cada vez más grandes alrededor del valle, una dentro de otra. Si hay curvas para tantos niveles que entre dos cualesquiera cabe otra, la altura de cada punto queda definida y cambia sin saltos. La normalidad es justamente lo que permite dibujar una curva de nivel entre otras dos.

En un métrico, la función $f(x)=\dfrac{d(x,A)}{d(x,A)+d(x,B)}$ vale $0$ en $A$, $1$ en $B$ y es continua: la práctica la dibuja. Sin métrica no hay fórmula, pero la normalidad basta.

**Teorema 6.14** (lema de Urysohn). Sea $X$ normal y $A$, $B$ cerrados disjuntos. Existe una función continua $f:X\to[0,1]$ con $f=0$ en $A$ y $f=1$ en $B$.

La idea: se construyen abiertos $U_r$, uno para cada racional diádico $r=k/2^n$ de $[0,1]$, encajados con clausuras en medio ($\overline{U_p}\subseteq U_q$ si $p<q$), y $f(x)$ es el primer nivel en que $x$ entra. El [Lema 6.9](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#top06-reformulacion) es la herramienta para meter un abierto nuevo entre dos.

**Demostración · [Teorema 6.14](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#top06-urysohn).** **Construcción.** Sea $D_n=\{k/2^n:\ 0\le k\le2^n\}$ y $D=\bigcup_nD_n$, los diádicos de $[0,1]$. Sea $U_1=X\setminus B$, abierto que contiene a $A$, y por el [Lema 6.9](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#top06-reformulacion) elige un abierto $U_0$ con $A\subseteq U_0\subseteq\overline{U_0}\subseteq U_1$. Supón definidos $U_r$ para $r\in D_{n-1}$ de modo que, para dos elementos **consecutivos** $p<q$ de $D_{n-1}$, $\overline{U_p}\subseteq U_q$. Cada $r\in D_n\setminus D_{n-1}$ es el punto medio de dos consecutivos $p<q$ de $D_{n-1}$; aplicando el lema al cerrado $\overline{U_p}$ y al abierto $U_q$, elige $U_r$ con

$$
\overline{U_p}\subseteq U_r\subseteq\overline{U_r}\subseteq U_q .\tag{6.3}
$$

Así, para consecutivos de $D_n$ también vale $\overline{U_p}\subseteq U_q$. Si $p<q$ están en $D$, se toma $n$ con los dos en $D_n$ y la cadena de consecutivos $p=r_0<r_1<\cdots<r_m=q$ de $D_n$:

$$
\overline{U_{r_0}}\subseteq U_{r_1}\subseteq\overline{U_{r_1}}\subseteq U_{r_2}\subseteq\cdots\subseteq U_{r_m}.
$$

Se completa con $U_r=\varnothing$ para los diádicos $r<0$ y $U_r=X$ para los $r>1$. Para todos los diádicos $p<q$ queda

$$
p<q\ \Longrightarrow\ \overline{U_p}\subseteq U_q .\tag{6.4}
$$

**La función.** Sea $f(x)=\inf\{r\text{ diádico}:\ x\in U_r\}$. Como $x\in U_r$ para todo $r>1$ y $x\notin U_r$ para todo $r<0$, $0\le f(x)\le1$. Si $x\in A\subseteq U_0$, $f(x)=0$. Si $x\in B$, $x\notin U_1$ y, por [(6.4)](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#eq:top06-estrella), $x\notin U_r$ para $r\le1$: $f(x)=1$.

**Dos observaciones.** (i) Si $x\in\overline{U_r}$, entonces $f(x)\le r$: para todo diádico $s>r$, $x\in\overline{U_r}\subseteq U_s$, y los diádicos mayores que $r$ se acercan a $r$ tanto como se quiera. (ii) Si $x\notin U_r$, entonces $f(x)\ge r$: para $s<r$, $U_s\subseteq U_r$, así que $x\notin U_s$, y los niveles en que $x$ está son todos $\ge r$.

**Continuidad.** Sea $x_0\in X$ y $(c,d)$ un intervalo que contiene a $f(x_0)$. Elige diádicos $p$, $q$ con $c<p<f(x_0)<q<d$ y sea $W=U_q\setminus\overline{U_p}$, abierto. Por (ii), $f(x_0)<q$ da $x_0\in U_q$; por (i), $f(x_0)>p$ da $x_0\notin\overline{U_p}$: así $x_0\in W$. Si $x\in W$, entonces $x\in U_q\subseteq\overline{U_q}$ y por (i) $f(x)\le q$; y $x\notin\overline{U_p}\supseteq U_p$, así que por (ii) $f(x)\ge p$. Luego $f(W)\subseteq[p,q]\subseteq(c,d)$, y $f$ es continua en $x_0$. $\blacksquare$

∎

*Diagrama: **Los abiertos de Urysohn, uno dentro de otro.** El cerrado $A$ en el centro, en azul oscuro, rodeado por cinco curvas cerradas anidadas rotuladas $U_0$, $U_{1/4}$, $U_{1/2}$, $U_{3/4}$ y $U_1=X\setminus B$, con tonos que van del azul al verde. El cerrado $B$, en verde, queda afuera de todas. A la derecha, una escala de $0$ a $1$ con los diádicos marcados y una flecha que dice: $f(x)$ es el primer nivel cuyo abierto contiene a $x$.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#06-diagrama-7))

*Diagrama: **La demostración de Urysohn como diagrama de flujo.** Cajas en secuencia: «$U_1=X\setminus B$ y $U_0$ con $A\subseteq U_0\subseteq\overline{U_0}\subseteq U_1$», «nivel $n$: para cada par consecutivo $p<q$, meter $U_{(p+q)/2}$ con el lema de la clausura en medio», una flecha de vuelta que repite para $n+1$, «$\overline{U_p}\subseteq U_q$ para todos los diádicos $p<q$», «$f(x)=\inf\{r: x\in U_r\}$» y, al final, dos cajas paralelas: «(i) $x\in\overline{U_r}\Rightarrow f(x)\le r$» y «(ii) $x\notin U_r\Rightarrow f(x)\ge r$», que se juntan en «$f(U_q\setminus\overline{U_p})\subseteq[p,q]$: continua».* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#06-diagrama-8))

> **Laboratorio interactivo: La función de Urysohn construida paso a paso: dos cerrados en el plano y los abiertos de cada racional diádico que se van anidando hasta dar una función continua de 0 a 1**
>
> Elige los cerrados $A$ y $B$ y sube el nivel $n$: en cada nivel la página mete un abierto nuevo entre cada par de abiertos consecutivos, con el lema de la clausura en medio, y colorea el plano con la función $f_n(x)$, el primer diádico de $D_n$ cuyo abierto contiene a $x$. Mueve el deslizador del diádico $r$ para resaltar un abierto $U_r$. La lectura muestra cuántos abiertos hay y el salto más grande de $f_n$ entre dos puntos vecinos, que se reduce a la mitad en cada nivel.
>
> Cada color es un escalón de f_n: el primer diádico k/2ⁿ cuyo abierto contiene al punto. Al subir n los escalones se parten en dos y la función se suaviza.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#06-lab-1

El recíproco es inmediato: si para cada par de cerrados disjuntos hay una tal $f$, los abiertos $f^{-1}([0,\tfrac12))$ y $f^{-1}((\tfrac12,1])$ los separan. **Normal equivale a separar cerrados con funciones continuas.**

### Práctica (en la terminal): La función de Urysohn de un espacio métrico

Vas a calcular $f(x)=d(x,A)/(d(x,A)+d(x,B))$ para dos cerrados del plano, con la distancia a un conjunto calculada en una cuadrícula. Trabaja en la carpeta `topologia` del [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html), con el entorno activado:

```
# Windows
cd $HOME\topologia
.venv\Scripts\activate

# macOS y Linux
cd ~/topologia
source .venv/bin/activate
```

1. Guarda este programa como `urysohn_metrico.py` y ejecútalo con `python urysohn_metrico.py`.

```
"""La función de Urysohn de un espacio métrico: f = d(x, A) / (d(x, A) + d(x, B)).

Uso: python urysohn_metrico.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.ndimage import distance_transform_edt

def funcion(n):
    """Cuadrícula de n x n en [-2, 2]^2; A es el disco de centro (-0.8, 0) y radio 0.5, B el segmento x = 1, |y| <= 1."""
    h = 4 / (n - 1)
    x, y = np.meshgrid(np.linspace(-2, 2, n), np.linspace(-2, 2, n))
    A = (x + 0.8) ** 2 + y ** 2 <= 0.25
    B = (np.abs(x - 1) <= h / 2) & (np.abs(y) <= 1)
    dA = distance_transform_edt(~A) * h       # distancia de cada celda a la celda más cercana de A
    dB = distance_transform_edt(~B) * h
    return x, y, A, B, dA / (dA + dB)

for n in (101, 201, 401, 801):
    x, y, A, B, f = funcion(n)
    salto = max(np.abs(np.diff(f, axis=0)).max(), np.abs(np.diff(f, axis=1)).max())
    print(f"n = {n:3d}: f en A = {f[A].min():.0f}..{f[A].max():.0f}, f en B = {f[B].min():.0f}..{f[B].max():.0f}, "
          f"salto máximo entre vecinas = {salto:.4f}")

x, y, A, B, f = funcion(401)
plt.figure(figsize=(6.4, 5.2))
plt.contourf(x, y, f, levels=np.linspace(0, 1, 21), cmap="viridis")
plt.colorbar(label="f(x)")
plt.contour(x, y, f, levels=[0.25, 0.5, 0.75], colors="white", linewidths=1)
plt.contour(x, y, A.astype(float), levels=[0.5], colors="red")
plt.contour(x, y, B.astype(float), levels=[0.5], colors="red")
plt.gca().set_aspect("equal")
plt.title("f = d(x, A) / (d(x, A) + d(x, B))")
plt.savefig("urysohn_metrico.png", dpi=120)
plt.show()
```

2. En esta máquina, la salida fue:

```
n = 101: f en A = 0..0, f en B = 1..1, salto máximo entre vecinas = 0.0303
n = 201: f en A = 0..0, f en B = 1..1, salto máximo entre vecinas = 0.0154
n = 401: f en A = 0..0, f en B = 1..1, salto máximo entre vecinas = 0.0077
n = 801: f en A = 0..0, f en B = 1..1, salto máximo entre vecinas = 0.0038
```

**Qué observar:** $f$ vale exactamente $0$ en todo el disco $A$ y $1$ en todo el segmento $B$, y el salto más grande entre dos celdas vecinas se reduce a la mitad cada vez que la cuadrícula se afina al doble: $f$ no tiene saltos, es continua (de hecho, de Lipschitz, porque $d(A,B)>0$). En la figura, la curva blanca del medio, $f=\tfrac12$, es la frontera entre los abiertos $\{d(x,A)<d(x,B)\}$ y $\{d(x,B)<d(x,A)\}$ de la demostración de que los métricos son normales, y las curvas $f=\tfrac14$ y $f=\tfrac34$ hacen el papel de los abiertos $U_{1/4}$ y $U_{3/4}$ de Urysohn, ahora con fórmula.

## El teorema de extensión de Tietze

El lema de Urysohn fabrica una función continua a partir de dos cerrados. Tietze va más lejos: toda función continua definida en un cerrado se extiende a todo el espacio.

**Teorema 6.15** (teorema de extensión de Tietze). Sea $X$ normal, $A\subseteq X$ cerrado y $f:A\to[-1,1]$ continua. Existe $F:X\to[-1,1]$ continua con $F=f$ en $A$. Lo mismo vale con $\mathbb R$ en lugar de $[-1,1]$.

Heinrich Tietze lo demostró en 1915 para espacios métricos, y la versión para normales sale del lema de Urysohn. La idea: con Urysohn se fabrica una primera aproximación que reduce el error a $2/3$ del original; se repite con el error, y la serie de las aproximaciones converge uniformemente a una extensión.

**Lema 6.16** (un paso de Tietze). Si $X$ es normal, $A$ es cerrado y $h:A\to[-r,r]$ es continua, hay $g:X\to[-\tfrac r3,\tfrac r3]$ continua con $|h-g|\le\tfrac{2r}3$ en $A$.

**Demostración · [Lema 6.16](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#top06-tietze-paso).** Los conjuntos $A_-=h^{-1}([-r,-\tfrac r3])$ y $A_+=h^{-1}([\tfrac r3,r])$ son cerrados en $A$, luego en $X$ (porque $A$ es cerrado), y disjuntos. Por el lema de Urysohn hay $\varphi:X\to[0,1]$ continua con $\varphi=0$ en $A_-$ y $\varphi=1$ en $A_+$ (si uno es vacío, sirve una constante). Sea $g=\tfrac r3(2\varphi-1)$, con valores en $[-\tfrac r3,\tfrac r3]$. En $A_-$, $g=-\tfrac r3$ y $h\in[-r,-\tfrac r3]$; en $A_+$, $g=\tfrac r3$ y $h\in[\tfrac r3,r]$; en el resto de $A$, $h$ y $g$ están en $[-\tfrac r3,\tfrac r3]$. En los tres casos $|h-g|\le\tfrac{2r}3$. $\blacksquare$

∎

**Lema 6.17** (el límite uniforme de continuas es continuo). Si $F_n:X\to\mathbb R$ son continuas y $\sup_X|F_n-F|\to0$, entonces $F$ es continua.

**Demostración · [Lema 6.17](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#top06-limite-uniforme).** Sea $x_0\in X$ y $\varepsilon>0$. Elige $n$ con $|F_n-F|<\varepsilon/3$ en todo $X$, y un abierto $W\ni x_0$ con $|F_n(x)-F_n(x_0)|<\varepsilon/3$ para $x\in W$. Para $x\in W$, $|F(x)-F(x_0)|\le|F(x)-F_n(x)|+|F_n(x)-F_n(x_0)|+|F_n(x_0)-F(x_0)|<\varepsilon$. $\blacksquare$

∎

La convergencia uniforme de funciones reales es de [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html), y el [cap. 10](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html) la estudia como convergencia en una métrica.

**Demostración · [Teorema 6.15](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#top06-tietze).** **El caso $[-1,1]$.** Por el [Lema 6.16](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#top06-tietze-paso) con $r=1$, hay $g_1$ con $|g_1|\le\tfrac13$ y $|f-g_1|\le\tfrac23$ en $A$. Aplicado a $f-g_1$ con $r=\tfrac23$, da $g_2$ con $|g_2|\le\tfrac13\cdot\tfrac23$ y $|f-g_1-g_2|\le(\tfrac23)^2$ en $A$. Por inducción hay $g_n$ continuas con

$$
|g_n|\le\tfrac13\left(\tfrac23\right)^{n-1}\ \text{en }X,\qquad \Bigl|f-\sum_{k=1}^ng_k\Bigr|\le\left(\tfrac23\right)^n\ \text{en }A .\tag{6.5}
$$

La serie $F=\sum_kg_k$ converge en cada punto, y uniformemente: la cola desde $n+1$ está acotada por $\sum_{k>n}\tfrac13(\tfrac23)^{k-1}=(\tfrac23)^n$. Por el [Lema 6.17](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#top06-limite-uniforme), $F$ es continua. Además $|F|\le\sum_k\tfrac13(\tfrac23)^{k-1}=1$, y en $A$, haciendo $n\to\infty$ en [(6.5)](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#eq:top06-tietze), $F=f$.

**El caso $\mathbb R$.** Sea $\eta(t)=t/(1+|t|)$, un homeomorfismo de $\mathbb R$ en $(-1,1)$. Por el caso anterior, $\eta\circ f$ tiene una extensión continua $G:X\to[-1,1]$. El conjunto $C=G^{-1}(\{-1,1\})$ es cerrado y no corta a $A$, donde $G=\eta\circ f$ toma valores en $(-1,1)$. Por Urysohn hay $\varphi:X\to[0,1]$ con $\varphi=1$ en $A$ y $\varphi=0$ en $C$. La función $\varphi G$ es continua, vale $\eta\circ f$ en $A$ y toma valores en $(-1,1)$: en $C$ vale $0$, y fuera de $C$ es $|\varphi G|\le|G|<1$. Entonces $F=\eta^{-1}\circ(\varphi G)$ es la extensión buscada. $\blacksquare$

∎

*Diagrama: **Un paso de Tietze.** A la izquierda, el intervalo $[-r,r]$ de los valores de $h$, partido en tercios: el de abajo naranja ($A_-$), el del medio gris y el de arriba verde ($A_+$). En el centro, la función de Urysohn $\varphi$ que vale $0$ en $A_-$ y $1$ en $A_+$, reescalada a $g$ con valores en $[-r/3,r/3]$. A la derecha, el error $h-g$, que cabe en $[-2r/3,2r/3]$. Debajo, la serie: $r=1$, $\tfrac23$, $(\tfrac23)^2$, … como barras cada vez más cortas que se suman hasta la extensión.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#06-diagrama-9))

> **Laboratorio interactivo: Tietze en acción: define una función continua en un cerrado del plano (unos puntos y un segmento) y mira la extensión continua a todo el plano que construye la página, sin rebasar la cota original**
>
> El cerrado $A$ son tres puntos y un segmento; la función vale lo que marcan los deslizadores en los puntos y una onda a lo largo del segmento, siempre en $[-1,1]$. Sube el número de pasos $n$: la página aplica el paso de Tietze $n$ veces, con la función de Urysohn métrica en cada uno, y colorea el plano con la suma $g_1+\cdots+g_n$. La lectura muestra el error en $A$, que baja como $(2/3)^n$, y el valor más grande de la extensión en el plano, que nunca pasa de $1$.
>
> En n = 0 la extensión es 0. Cada paso suma g_k, que vale a lo sumo (1/3)(2/3)^k−1, y acerca la extensión a la función en A.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#06-lab-4

> **En la práctica.** **Separar y extender en el cómputo.** La función $d(x,A)-d(x,B)$ de la demostración de que los métricos son normales es una **función de distancia con signo** (*signed distance function*), la representación de formas que usan los métodos de conjuntos de nivel y muchos motores gráficos; `scipy.ndimage.distance_transform_edt`, la de la práctica, la calcula sobre una imagen. Extender una función conocida en un cerrado es lo que hace la interpolación de datos dispersos: `scipy.interpolate.RBFInterpolator` extiende valores medidos en unos puntos a todo el plano, como un Tietze con fórmula. En el asistente de demostración Lean, mathlib tiene `T2Space`, `RegularSpace`, `NormalSpace`, el lema de Urysohn como `exists_continuous_zero_one_of_isClosed`, el teorema de Tietze como `ContinuousMap.exists_extension` y el de metrización de Urysohn como `TopologicalSpace.metrizableSpace_of_t3_secondCountable`. La base de datos π-Base registra cientos de espacios con sus axiomas de separación y busca contraejemplos.

## Hacia la metrización: cuándo una topología viene de una métrica (el teorema de Urysohn, enunciado)

Un espacio es **metrizable** (*metrizable*) si alguna métrica da su topología. Ya hay varias condiciones necesarias: un metrizable es normal (por lo tanto Hausdorff) y primer numerable, y si es separable, es segundo numerable ([cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html)). La pregunta es cuáles bastan.

**Teorema 6.18** (teorema de metrización de Urysohn). Todo espacio regular y segundo numerable es metrizable.

Aquí solo se enuncia. La idea de la demostración usa todo lo de este capítulo y del anterior: un regular segundo numerable es normal (un ejercicio lo pide); con una base numerable y el lema de Urysohn se fabrica una sucesión de funciones $f_n:X\to[0,1]$ que distinguen puntos de cerrados, y $x\mapsto(f_1(x),f_2(x),\dots)$ resulta un homeomorfismo de $X$ sobre un subespacio del **cubo de Hilbert** $[0,1]^\omega$ con la topología producto, que es metrizable. Urysohn lo publicó en 1925 para espacios normales; Tijonov observó en 1926 que basta pedir regular. La caracterización completa, sin numerabilidad, es el teorema de Nagata-Smirnov.

**Corolario 6.19** (las variedades son metrizables). Un espacio localmente euclídeo, de Hausdorff y segundo numerable es metrizable.

La prueba de que un espacio así es regular usa la compacidad local del [cap. 8](https://aaramirez.github.io/mate-topologia/08-compacidad.html), y entonces se aplica el [Teorema 6.18](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#top06-metrizacion). Por eso la definición de variedad pide justamente Hausdorff y segundo numerable: la recta con dos orígenes, localmente euclídea y segundo numerable, muestra que sin Hausdorff el resultado falla.

*Diagrama: **¿Qué axioma de separación cumple, y es metrizable?** Un diagrama de flujo. Rombo: ¿viene de una métrica? Si sí, normal. Si no: ¿es compacto y Hausdorff? Si sí, normal ([cap. 8](https://aaramirez.github.io/mate-topologia/08-compacidad.html)). Si no: ¿dos puntos cualesquiera tienen abiertos disjuntos? Si no, buscar el escalón con los puntos (T₁: ¿los puntos son cerrados?; T₀: ¿algún abierto distingue cada par?). Si sí: ¿se separan un punto y un cerrado? y ¿dos cerrados? Al final, un recuadro: regular y segundo numerable ⇒ metrizable (Urysohn).* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#06-diagrama-10))

## Ejercicios

**Ejercicio 6.1** ★☆☆. Decide qué axiomas de la escalera cumple cada espacio: la indiscreta en dos puntos, la discreta en cualquier conjunto y la cofinita en un conjunto **finito**.

**Pista.** En un conjunto finito, ¿qué conjuntos son cofinitos?

**Solución.** La indiscreta en $\{a,b\}$ no es ni T₀: el único abierto no vacío contiene a los dos. La discreta es metrizable (con la métrica discreta) y por lo tanto normal. En un conjunto finito todo subconjunto tiene complemento finito, así que la cofinita es la discreta: normal.

**Ejercicio 6.2** ★☆☆. Demuestra que un espacio T₁ finito es discreto.

**Pista.** Todo subconjunto es una unión finita de puntos.

**Solución.** Los puntos son cerrados ([Proposición 6.2](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#top06-t1-cerrados)), y una unión finita de cerrados es cerrada: todo subconjunto es cerrado, y por lo tanto todo subconjunto es abierto (su complemento es cerrado).

**Ejercicio 6.3** ★★☆. Demuestra que $X$ es Hausdorff si y solo si la diagonal $\Delta=\{(x,x):x\in X\}$ es cerrada en $X\times X$.

**Pista.** $(x,y)\notin\Delta$ quiere decir $x\neq y$. Un abierto básico alrededor de $(x,y)$ es $U\times V$.

**Solución.** $U\times V$ no corta a $\Delta$ si y solo si $U\cap V=\varnothing$. Así, $X\times X\setminus\Delta$ es abierto (todo $(x,y)$ con $x\neq y$ tiene un $U\times V$ fuera de $\Delta$) exactamente cuando todo par $x\neq y$ tiene abiertos disjuntos.

**Ejercicio 6.4** ★★☆. Sean $f,g:X\to Y$ continuas con $Y$ Hausdorff. Demuestra que $\{x:\ f(x)=g(x)\}$ es cerrado, y que si $f$ y $g$ coinciden en un denso, son iguales.

**Pista.** Es la preimagen de la diagonal por $x\mapsto(f(x),g(x))$.

**Solución.** La función $h(x)=(f(x),g(x))$ es continua por la propiedad universal del producto, y $\{f=g\}=h^{-1}(\Delta)$ es cerrado por el ejercicio anterior. Si contiene a un denso $D$, contiene a $\overline D=X$.

**Ejercicio 6.5** ★★☆. Sea $X$ primer numerable y tal que toda sucesión converge a lo sumo a un punto. Demuestra que $X$ es Hausdorff.

**Pista.** Si $x\neq y$ no se separan, usa bases locales encajadas $U_n$ de $x$ y $V_n$ de $y$ y elige un punto en cada $U_n\cap V_n$.

**Solución.** Sean $U_1\supseteq U_2\supseteq\cdots$ y $V_1\supseteq V_2\supseteq\cdots$ bases locales encajadas en $x$ y en $y$ (se encajan tomando intersecciones finitas). Si $x$ e $y$ no se separan, cada $U_n\cap V_n$ tiene un punto $z_n$. Todo abierto que contiene a $x$ contiene un $U_k$ y con él a $z_n$ para $n\ge k$: $z_n\to x$. Del mismo modo $z_n\to y$, y por la hipótesis $x=y$.

**Ejercicio 6.6** ★★☆. Muestra con un ejemplo que la hipótesis «$A$ cerrado» del teorema de Tietze no se puede quitar.

**Pista.** Una función continua y acotada en $(0,1]$ que oscila cerca de $0$.

**Solución.** Sea $A=(0,1]\subseteq[0,1]$, que no es cerrado, y $f(x)=\operatorname{sen}(1/x)$, continua y con valores en $[-1,1]$. Una extensión continua $F$ a $[0,1]$ tendría que cumplir $F(0)=\lim F(x_n)$ para toda sucesión $x_n\to0$, pero con $x_n=1/(2\pi n+\pi/2)$ los valores valen $1$ y con $x_n=1/(2\pi n)$ valen $0$.

**Ejercicio 6.7** ★★★. Demuestra que en un espacio métrico todo cerrado $A$ es el conjunto de ceros de una función continua, y que todo cerrado es una intersección numerable de abiertos.

**Pista.** Usa $d(x,A)$ y los abiertos $\{d(x,A)<1/n\}$.

**Solución.** $d(\cdot,A)$ es continua y se anula exactamente en $\overline A=A$. Entonces $A=\bigcap_n\{x:\ d(x,A)<1/n\}$, y cada uno de esos conjuntos es abierto por ser la preimagen de $(-\infty,1/n)$.

**Ejercicio 6.8** ★★★. Demuestra que todo espacio regular y segundo numerable es normal.

**Pista.** Cubre $A$ con abiertos básicos $U_n$ cuyas clausuras no tocan a $B$, y $B$ con $V_n$ cuyas clausuras no tocan a $A$. Después recorta: a cada $U_n$ quítale las clausuras de $V_1,\dots,V_n$.

**Solución.** Sean $A$, $B$ cerrados disjuntos. Por la regularidad (en la forma del [Lema 6.9](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html#top06-reformulacion)), cada $a\in A$ tiene un abierto básico $W$ con $a\in W$ y $\overline W\cap B=\varnothing$; como la base es numerable, estos forman una sucesión $U_1,U_2,\dots$ que cubre $A$. Del mismo modo, $V_1,V_2,\dots$ cubren $B$ con $\overline{V_n}\cap A=\varnothing$. Sean los abiertos

$$
U_n'=U_n\setminus\bigcup_{k\le n}\overline{V_k},\qquad V_n'=V_n\setminus\bigcup_{k\le n}\overline{U_k}.
$$

$U'=\bigcup U_n'$ contiene a $A$: si $a\in U_n$, $a$ no está en ningún $\overline{V_k}$. Del mismo modo $V'=\bigcup V_n'\supseteq B$. Si $x\in U_j'\cap V_k'$ con $j\le k$, entonces $x\in U_j\subseteq\overline{U_j}$, que $V_k'$ excluye; si $j>k$, $x\in V_k\subseteq\overline{V_k}$, que $U_j'$ excluye. Así $U'\cap V'=\varnothing$.

## Con la IA

### Prompt para la IA: Ponme a prueba con la escalera

```
Dame un espacio topológico concreto (finito con su lista de abiertos, o una topología en la recta) sin decirme qué cumple. Yo diré hasta qué escalón llega entre T₀, T₁, Hausdorff, regular y normal. Si me equivoco, pídeme el par de puntos o de cerrados que no se separa, o los abiertos que separan, según el caso.
```

### Prompt para la IA: Revisa mi demostración del lema de Urysohn

```
Te voy a pasar mi demostración del lema de Urysohn. Revisa que use la normalidad para meter cada abierto nuevo entre dos consecutivos, que pruebe $\overline{U_p}\subseteq U_q$ para todos los $p<q$ y no solo para los consecutivos, y que la continuidad use las dos observaciones sobre $f$. Señala el primer hueco sin escribir la demostración por mí.
```

## La idea clave

Los axiomas de separación forman una escalera: T₀ distingue los puntos, T₁ los hace cerrados, Hausdorff los separa con abiertos disjuntos y da límites únicos, regular separa un punto de un cerrado y normal separa dos cerrados. Los métricos son normales, con los abiertos $\{d(x,A)<d(x,B)\}$. El lema de Urysohn convierte la normalidad en funciones: con abiertos encajados por los diádicos se construye una continua que vale $0$ en un cerrado y $1$ en otro, y el teorema de Tietze, sumando pasos de Urysohn, extiende cualquier continua definida en un cerrado. El teorema de metrización de Urysohn cierra el círculo: regular y segundo numerable ya da una métrica. **Separar cerrados con abiertos equivale a separarlos con una función continua: esa es la fuerza de la normalidad.**

## Pruébate

### Pruébate

- **¿Qué axioma de separación es lo mismo que tener los puntos cerrados?**
  Respuesta: T₁.
- **¿Por qué la sucesión $x_n=n$ converge a $0$ en la cofinita?**
  Respuesta: Porque un abierto que contiene a $0$ excluye solo finitos puntos, y a partir de algún $n$ ningún término está entre ellos.
- **¿Por qué todo métrico es Hausdorff?**
  Respuesta: Porque es normal, o directamente: $B(x,r)$ y $B(y,r)$ con $r=d(x,y)/2$ son disjuntas.
- **¿Qué abiertos separan dos cerrados disjuntos $A$ y $B$ de un métrico?**
  Respuesta: $\{d(x,A)<d(x,B)\}$ y $\{d(x,B)<d(x,A)\}$.
- **¿Cómo se define la función de Urysohn a partir de los abiertos $U_r$?**
  Respuesta: $f(x)=\inf\{r:\ x\in U_r\}$, el primer nivel cuyo abierto contiene a $x$.
- **¿Cuánto se reduce el error en cada paso de Tietze?**
  Respuesta: A $2/3$ del anterior.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la topología $\mathbb R_K$ y por qué es Hausdorff pero no regular?
   Pista: busca «K-topology Hausdorff not regular Munkres».
2. ¿Qué dice el lema de Jones y cómo muestra que el plano de Sorgenfrey no es normal?
   Pista: busca «Jones lemma Sorgenfrey plane not normal».
3. ¿Qué es un espacio completamente regular (de Tijonov) y dónde queda en la escalera?
   Pista: busca «completely regular space Tychonoff T3½».
4. ¿Qué es una partición de la unidad y por qué los espacios paracompactos la tienen?
   Pista: busca «partition of unity paracompact Hausdorff».
5. ¿Qué es una base σ-localmente finita, la condición del teorema de Nagata-Smirnov?
   Pista: busca «Nagata–Smirnov metrization theorem sigma locally finite base».

## Para saber más

### Para saber más

- [Separation axiom](https://en.wikipedia.org/wiki/Separation_axiom) · la escalera completa con sus nombres y convenciones, en inglés
- [Urysohn's lemma](https://en.wikipedia.org/wiki/Urysohn%27s_lemma) · el lema y su demostración con los diádicos, en inglés
- [Tietze extension theorem](https://en.wikipedia.org/wiki/Tietze_extension_theorem) · el teorema de extensión y sus variantes, en inglés
- [Urysohn metrization theorem](https://en.wikipedia.org/wiki/Urysohn_metrization_theorem) · el teorema de metrización y la inmersión en el cubo de Hilbert, en inglés
- [π-Base](https://topology.pi-base.org/) · base de datos de espacios con sus axiomas de separación, en inglés
- [mathlib: Topology.UrysohnsLemma](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Topology/UrysohnsLemma.html) · el lema de Urysohn formalizado en Lean, en inglés
- [Pavel Urysohn en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Urysohn/) · la vida breve del matemático del lema, en inglés

---

# Espacios conexos

*Si una función continua vale −1 en un punto y 3 en otro, en algún lugar vale 0. En la recta eso es el teorema del valor intermedio; en un espacio topológico es la conexidad: el espacio es de una sola pieza y ninguna función continua lo puede partir. Este capítulo define los espacios conexos sin distancias, demuestra que los conexos de ℝ son los intervalos y que la imagen continua de un conexo es conexa, reparte cualquier espacio en componentes y separa tres ideas que en ℝⁿ parecen la misma: ser de una pieza, poder unirse con un camino y serlo también de cerca. El seno del topólogo y el peine del topólogo entran al zoológico para mostrar dónde se separan, y al final, quitando un punto, se ve que ℝ y ℝ² no son homeomorfos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-topologia/07-conexidad.html.

El material de Matemática está en proceso de curado: puede tener errores.

En [Análisis real](https://aaramirez.github.io/mate-analisis-real/04-compactos-y-conexos.html) la conexidad apareció para subconjuntos de la recta. Aquí se define para cualquier espacio topológico del [cap. 4](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html), con la topología relativa y los homeomorfismos de ese capítulo, y se usan algunos espacios del zoológico que trajeron los capítulos [5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html) y [6](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html).

## Conexo: no se parte en dos abiertos disjuntos

> **Imagínalo así.** Un país continental se recorre entero sin barco; un archipiélago no. Para probar que un territorio no es de una pieza basta trazar dos zonas que no se tocan y que entre las dos lo cubren todo, como el mar separa dos islas. Para probar que sí lo es hay que mostrar que ninguna partición así existe.

**Definición 7.1** (separación y espacio conexo). Una **separación** (*separation*) del espacio $X$ es un par de abiertos $U$, $V$ no vacíos y disjuntos con $X=U\cup V$. El espacio $X$ es **conexo** (*connected*) si no tiene ninguna separación. Un subconjunto $Y\subseteq X$ es conexo si lo es con la topología relativa $\mathcal T_Y$.

Con la topología relativa, una separación de $Y$ son dos abiertos $U$, $V$ de $X$ con $Y\subseteq U\cup V$, que tocan a $Y$ y no comparten puntos de $Y$. Fuera de $Y$ pueden cruzarse.

*Diagrama: **Una separación y un conexo.** A la izquierda, $X$ son dos discos disjuntos del plano; el abierto $U$ (azul) rodea a uno y $V$ (verde) al otro, y no comparten puntos de $X$. A la derecha, un anillo: cualquier intento con dos abiertos deja puntos del anillo sin cubrir o hace que los abiertos se crucen dentro de él (zona naranja).* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/07-conexidad.html#07-diagrama-1))

La definición dice «no existe», lo que es difícil de verificar directamente. Hay dos maneras equivalentes de decirlo, y la tercera es la que se usa en las demostraciones.

**Proposición 7.2** (tres caras de la conexidad). Para un espacio $X$ son equivalentes:

(a) $X$ es conexo;

(b) los únicos subconjuntos de $X$ abiertos y cerrados a la vez son $\varnothing$ y $X$;

(c) toda función continua $f:X\to\{0,1\}$, con la topología discreta en $\{0,1\}$, es constante.

**Demostración · [Proposición 7.2](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-equivalencias).** (a ⇒ b) Si $A$ es abierto y cerrado, no vacío y distinto de $X$, entonces $A$ y $X\setminus A$ son abiertos, no vacíos, disjuntos y cubren $X$: una separación.

(b ⇒ c) Si $f:X\to\{0,1\}$ es continua, $f^{-1}(\{0\})$ es abierto, porque $\{0\}$ es abierto en la discreta, y cerrado, porque $\{0\}$ también es cerrado. Por (b) es $\varnothing$ o $X$, y $f$ vale constantemente $1$ o $0$.

(c ⇒ a) Si $U$, $V$ fueran una separación, la función que vale $0$ en $U$ y $1$ en $V$ sería continua (las preimágenes de $\varnothing$, $\{0\}$, $\{1\}$ y $\{0,1\}$ son $\varnothing$, $U$, $V$ y $X$, abiertos) y no constante. $\blacksquare$

∎

*Diagrama: **Las tres caras de la conexidad.** Tres cajas en triángulo: «no hay separación», «solo $\varnothing$ y $X$ son abiertos y cerrados» y «toda $f:X\to\{0,1\}$ continua es constante». Cada flecha lleva el argumento de la demostración. Abajo, la cara que se usa en el resto del capítulo: la (c).* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/07-conexidad.html#07-diagrama-2))

**Ejemplo 7.3** (los primeros casos). Un espacio discreto con dos o más puntos no es conexo: cada punto es abierto y cerrado. Un espacio indiscreto es conexo, porque sus únicos abiertos son $\varnothing$ y $X$.

**Observación 7.4** (Zoológico de espacios: Sierpinski y la cofinita (vuelven del cap. 4)). Estos dos ilustran que «conexo» no pide ninguna separación de puntos: los dos son conexos sin ser Hausdorff ([cap. 6](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html)). En el **espacio de Sierpinski** los abiertos no vacíos son $\{1\}$ y $\{0,1\}$, y los dos contienen al $1$: no hay dos abiertos no vacíos disjuntos. En la **topología cofinita** de $\mathbb R$, dos abiertos no vacíos tienen complementos finitos; su intersección tiene complemento finito en un conjunto infinito y no es vacía. Es más: la cofinita de $\mathbb R$ es conexa por caminos (sección 5), porque una biyección $[0,1]\to\mathbb R$ cualquiera es continua para ella (la preimagen de un finito es finita, luego cerrada).

**Observación 7.5** (Zoológico de espacios: la recta de Sorgenfrey (vuelve del cap. 4)). Aquí se ve que una topología más fina tiene menos conexos. En $\mathbb R_\ell$ el conjunto $[0,\infty)=\bigcup_n[0,n)$ es abierto, y su complemento $(-\infty,0)=\bigcup_n[-n,0)$ también: $\mathbb R_\ell$ no es conexa, aunque la recta usual sí (sección 2).

## Los conexos de la recta son los intervalos

Un **intervalo** es un $I\subseteq\mathbb R$ tal que si $x,y\in I$ y $x<z<y$, entonces $z\in I$. La demostración de [Análisis real](https://aaramirez.github.io/mate-analisis-real/04-compactos-y-conexos.html) se puede acortar con la cara (b) de la conexidad.

**Teorema 7.6** (los conexos de ℝ son los intervalos). Un subconjunto de $\mathbb R$ es conexo si y solo si es un intervalo.

La idea: si un intervalo tuviera un abierto y cerrado propio $A$, el supremo de la parte de $A$ que está antes de un punto de fuera estaría en $A$ por ser cerrado, y no podría ser el último por ser abierto.

**Demostración · [Teorema 7.6](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-intervalos).** (Conexo ⇒ intervalo.) Si $Y$ no es un intervalo, hay $x<z<y$ con $x,y\in Y$ y $z\notin Y$. Los abiertos $(-\infty,z)$ y $(z,\infty)$ cubren a $Y$, no comparten puntos y cada uno contiene un punto de $Y$: una separación.

(Intervalo ⇒ conexo.) Sea $I$ un intervalo y $A\subseteq I$ abierto y cerrado en $I$, no vacío. Supón que $B=I\setminus A$ no es vacío, y elige $a\in A$, $b\in B$; cambiando los papeles de $A$ y $B$ (que también es abierto y cerrado en $I$) se puede suponer $a<b$. Como $I$ es intervalo, $[a,b]\subseteq I$. Sea

$$
s=\sup\,(A\cap[a,b]).\tag{7.1}
$$

*$s\in A$.* $A$ es cerrado en $I$, así que $A=F\cap I$ con $F$ cerrado en $\mathbb R$, y $A\cap[a,b]=F\cap[a,b]$ es cerrado en $\mathbb R$; un cerrado acotado y no vacío contiene su supremo. Por eso $s\in A$, y $s<b$ porque $b\notin A$.

*Contradicción.* $A$ es abierto en $I$: hay $\delta>0$ con $(s-\delta,s+\delta)\cap I\subseteq A$. Si $0<t<\min(\delta,\,b-s)$, el punto $s+t$ está en $[a,b]\subseteq I$, luego en $A\cap[a,b]$, y es mayor que $s$. Esto contradice que $s$ sea el supremo. Entonces $B=\varnothing$, $A=I$, y por la [Proposición 7.2](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-equivalencias) $I$ es conexo. $\blacksquare$

∎

*Diagrama: **El supremo que no puede ser el último.** Un intervalo $I$ con $a\in A$ (azul) y $b\in B$ (verde). La parte de $A$ en $[a,b]$ está sombreada y $s$ es su supremo. Primer paso: $A\cap[a,b]$ es cerrado, así que $s\in A$. Segundo paso: $A$ es abierto en $I$, así que una ventana $(s-\delta,s+\delta)$ queda dentro de $A$ y trae puntos de $A$ a la derecha de $s$. Las dos cosas no pueden pasar a la vez.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/07-conexidad.html#07-diagrama-3))

**Corolario 7.7** (ℝ es conexo). $\mathbb R$, los intervalos y los rayos son conexos; los únicos abiertos y cerrados de $\mathbb R$ son $\varnothing$ y $\mathbb R$.

**Definición 7.8** (totalmente disconexo). $X$ es **totalmente disconexo** (*totally disconnected*) si sus únicos subconjuntos conexos no vacíos son los puntos.

**Observación 7.9** (Zoológico de espacios: ℚ y la recta de Sorgenfrey, totalmente disconexos (vuelven de los cap. 1 y 4)). Los dos muestran que la densidad no da conexidad. Si $Y\subseteq\mathbb Q$ tiene dos puntos $x<y$, un irracional $z$ entre ellos da la separación $(-\infty,z)$, $(z,\infty)$: el hueco de $\sqrt2$ del [cap. 2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html) está en todas partes. Si $Y\subseteq\mathbb R_\ell$ tiene dos puntos $x<y$, los abiertos $(-\infty,y)$ y $[y,\infty)$ de $\mathbb R_\ell$ lo separan, sin necesidad de huecos.

> **Laboratorio interactivo: Los conexos de la recta: marca un subconjunto de ℝ con intervalos y puntos sueltos, y la página busca dos abiertos disjuntos que lo partan o te dice que es un intervalo y la partición no existe**
>
> Elige un conjunto de la lista o escribe el tuyo con intervalos y puntos unidos por U, como `[0,1) U (1,2] U {3}`, y pulsa «Aplicar». Mueve el corte $z$: los abiertos $U=(-\infty,z)$ y $V=(z,\infty)$ separan al conjunto si $z$ no le pertenece y hay puntos del conjunto a los dos lados. «Buscar partición» encuentra un corte que sirve, o explica por qué no existe.
>
> Escribe intervalos como [a,b], (a,b), [a,b) o (a,b] y puntos como {a} o {a,b}, unidos por U. Decimales con punto: [0.5,2].
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/07-conexidad.html#07-lab-3

## La imagen continua de un conexo es conexa: el teorema del valor intermedio generalizado

**Teorema 7.10** (imagen continua de un conexo). Si $X$ es conexo y $f:X\to Y$ es continua, entonces $f(X)$ es conexo.

**Demostración · [Teorema 7.10](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-imagen).** La función $f$, vista como $X\to f(X)$ con la topología relativa, es continua y sobreyectiva ([cap. 4](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html)). Sea $g:f(X)\to\{0,1\}$ continua. La composición $g\circ f:X\to\{0,1\}$ es continua y, como $X$ es conexo, constante. Como todo punto de $f(X)$ es de la forma $f(x)$, $g$ es constante. Por la [Proposición 7.2](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-equivalencias), $f(X)$ es conexo. $\blacksquare$

∎

**Corolario 7.11** (valor intermedio generalizado). Si $X$ es conexo, $f:X\to\mathbb R$ es continua, $a,b\in X$ y $f(a)<r<f(b)$, entonces existe $c\in X$ con $f(c)=r$.

**Demostración · [Corolario 7.11](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-tvi).** $f(X)$ es conexo en $\mathbb R$, luego es un intervalo por el [Teorema 7.6](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-intervalos); contiene a $f(a)$ y a $f(b)$, así que contiene a $r$. $\blacksquare$

∎

*Diagrama: **Por qué la conexidad pasa por las funciones continuas.** A la izquierda, un espacio conexo $X$ con dos puntos $a$ y $b$; la flecha $f$ lo lleva a la recta, donde $f(X)$ es un intervalo que contiene a $f(a)$, $r$ y $f(b)$. En el centro, el argumento al revés: si $f(X)$ se partiera en dos pedazos, sus preimágenes partirían a $X$.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/07-conexidad.html#07-diagrama-4))

Tres consecuencias inmediatas. La conexidad es una **propiedad topológica**: un homeomorfismo la conserva. Los cocientes de un conexo son conexos, porque $q:X\to X/{\sim}$ es continua y sobreyectiva: el toro, la banda de Möbius, la botella de Klein y el plano proyectivo del [cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html) son conexos por ser cocientes del cuadrado. Y $S^1$ es conexo, imagen de $[0,2\pi]$ por $t\mapsto(\cos t,\operatorname{sen}t)$.

**Corolario 7.12** (punto fijo en el intervalo). Toda función continua $f:[0,1]\to[0,1]$ tiene un punto fijo.

**Demostración · [Corolario 7.12](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-punto-fijo).** Sea $g(x)=f(x)-x$, continua. Como $f$ toma valores en $[0,1]$, $g(0)=f(0)\ge0$ y $g(1)=f(1)-1\le0$. Si alguno es $0$, ya está; si no, $g(0)>0>g(1)$ y el [Corolario 7.11](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-tvi) da $c$ con $g(c)=0$, es decir, $f(c)=c$. $\blacksquare$

∎

Es el **teorema de Brouwer** (*Brouwer fixed-point theorem*) en dimensión 1. En el disco $D^2$ también es cierto, pero el argumento no se traslada: $f(x)-x$ es un vector del plano, y un vector no tiene signo. La demostración en dimensión $n$ usa el grupo fundamental o la homología, que están en [Teoría de categorías](https://aaramirez.github.io/mate-teoria-de-categorias/temario.html).

### Práctica (en la terminal): Un punto fijo por bisección

Vas a aplicar el valor intermedio a $g(x)=f(x)-x$ para tres funciones continuas de $[0,1]$ en $[0,1]$ y encontrar un punto fijo partiendo el intervalo en mitades. Trabaja en la carpeta `topologia` del [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html), con el entorno activado:

```
# Windows
cd $HOME\topologia
.venv\Scripts\activate

# macOS y Linux
cd ~/topologia
source .venv/bin/activate
```

1. Guarda este programa como `punto_fijo_biseccion.py` y ejecútalo con `python punto_fijo_biseccion.py`.

```
"""Punto fijo de una función continua f: [0, 1] -> [0, 1] por bisección sobre g(x) = f(x) - x.

Uso: python punto_fijo_biseccion.py
"""
import math

import matplotlib.pyplot as plt
import numpy as np

def biseccion(g, a=0.0, b=1.0, tol=1e-12):
    """Mientras g(a) >= 0 >= g(b), parte [a, b] en dos y conserva la mitad con el cambio de signo."""
    pasos = 0
    while b - a > tol:
        m = (a + b) / 2
        if g(m) >= 0:
            a = m
        else:
            b = m
        pasos += 1
    return (a + b) / 2, pasos

funciones = {
    "cos x": math.cos,
    "1 - x^2": lambda x: 1 - x**2,
    "0,5 + 0,45 sen(10x)": lambda x: 0.5 + 0.45 * math.sin(10 * x),
}

for nombre, f in funciones.items():
    g = lambda x, f=f: f(x) - x
    print(f"f(x) = {nombre}:  g(0) = {g(0):+.4f}   g(1) = {g(1):+.4f}")
    c, pasos = biseccion(g)
    print(f"   punto fijo c = {c:.6f} en {pasos} pasos;  f(c) - c = {g(c):+.1e}")
    xs = np.linspace(0, 1, 100001)
    signos = np.sign([g(x) for x in xs])
    cambios = int(np.sum(signos[1:] != signos[:-1]))
    print(f"   cambios de signo de g en una malla de 100 001 puntos: {cambios}")

x = np.linspace(0, 1, 400)
fig, ax = plt.subplots(figsize=(5, 5))
ax.plot(x, x, "k--", lw=1, label="y = x")
for nombre, f in funciones.items():
    ax.plot(x, [f(t) for t in x], label=f"f(x) = {nombre}")
ax.set_xlim(0, 1)
ax.set_ylim(0, 1)
ax.set_aspect("equal")
ax.legend(loc="lower left")
ax.set_title("Cada gráfica cruza la diagonal: un punto fijo")
plt.savefig("punto_fijo_biseccion.png", dpi=120)
plt.show()
```

2. Mira la salida y la figura `punto_fijo_biseccion.png`. En esta máquina, la salida fue:

```
f(x) = cos x:  g(0) = +1.0000   g(1) = -0.4597
   punto fijo c = 0.739085 en 40 pasos;  f(c) - c = -8.7e-14
   cambios de signo de g en una malla de 100 001 puntos: 1
f(x) = 1 - x^2:  g(0) = +1.0000   g(1) = -1.0000
   punto fijo c = 0.618034 en 40 pasos;  f(c) - c = -4.3e-13
   cambios de signo de g en una malla de 100 001 puntos: 1
f(x) = 0,5 + 0,45 sen(10x):  g(0) = +0.5000   g(1) = -0.7448
   punto fijo c = 0.348497 en 40 pasos;  f(c) - c = -4.8e-13
   cambios de signo de g en una malla de 100 001 puntos: 3
```

**Qué observar:** en las tres funciones $g(0)\ge0\ge g(1)$, y ese cambio de signo es todo lo que la bisección necesita. Para $\cos x$ aparece el número de Dottie, $0{,}739085$, y para $1-x^2$ la razón áurea menos uno, $0{,}618034$. La tercera tiene tres puntos fijos (tres cambios de signo) y la bisección encuentra uno solo, el $0{,}348497$: el teorema asegura que hay alguno, no que sea único. En el disco no hay un signo que vigilar, y por eso el teorema de Brouwer en dos dimensiones necesita otras herramientas.

## Componentes conexas

**Lema 7.13** (unión de conexos con un punto común). Si $\{A_\alpha\}$ es una familia de subconjuntos conexos de $X$ y todos contienen un punto $p$, entonces $\bigcup_\alpha A_\alpha$ es conexo.

**Demostración · [Lema 7.13](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-union).** Sea $f:\bigcup_\alpha A_\alpha\to\{0,1\}$ continua. Su restricción a cada $A_\alpha$ es continua y, como $A_\alpha$ es conexo, constante; como $p\in A_\alpha$, esa constante es $f(p)$. Entonces $f\equiv f(p)$ en toda la unión. $\blacksquare$

∎

**Lema 7.14** (entre un conexo y su clausura). Si $A\subseteq X$ es conexo y $A\subseteq B\subseteq\overline A$, entonces $B$ es conexo. En particular, $\overline A$ es conexo.

**Demostración · [Lema 7.14](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-clausura).** Sea $f:B\to\{0,1\}$ continua. En $A$ es constante, digamos igual a $c$. El conjunto $f^{-1}(c)$ es cerrado en $B$ y contiene a $A$, así que contiene a la clausura de $A$ en $B$, que es $\overline A\cap B=B$. Luego $f\equiv c$. $\blacksquare$

∎

Diremos que $x\sim y$ si hay un conexo que contiene a los dos. La relación es reflexiva (un punto es conexo) y simétrica, y es transitiva por el [Lema 7.13](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-union): si $C_1\ni x,y$ y $C_2\ni y,z$ son conexos, $C_1\cup C_2$ es conexo y contiene a $x$ y $z$. Sus clases ([Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/06-relaciones-de-equivalencia.html)) son las **componentes conexas** (*connected components*).

**Teorema 7.15** (las componentes). Sea $C(x)$ la componente de $x$. Entonces $C(x)$ es la unión de todos los conexos que contienen a $x$; es conexa y es el conexo más grande que contiene a $x$; es cerrada; y las componentes forman una partición de $X$ en la que cada conexo cae dentro de una sola.

**Demostración · [Teorema 7.15](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-componentes).** Por definición, $y\in C(x)$ si y solo si algún conexo contiene a $x$ y a $y$, es decir, si $y$ está en la unión de los conexos que contienen a $x$. Esa unión es conexa por el [Lema 7.13](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-union) (todos contienen a $x$) y contiene a cualquier otro conexo que contenga a $x$: es el más grande. Por el [Lema 7.14](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-clausura), $\overline{C(x)}$ es conexo y contiene a $x$, así que $\overline{C(x)}\subseteq C(x)$: es cerrada. Las clases de una equivalencia forman una partición, y un conexo $D$ con un punto $x$ queda dentro de $C(x)$. $\blacksquare$

∎

Un homeomorfismo lleva componentes en componentes, así que **el número de componentes es un invariante topológico**. Las componentes son cerradas pero no siempre abiertas: en $\mathbb Q$ son los puntos, y un punto no es abierto en $\mathbb Q$.

*Diagrama: **Uniones y componentes.** A la izquierda, tres conexos (un disco, un segmento y un arco) que pasan por un mismo punto $p$: su unión es conexa. A la derecha, un espacio con tres componentes, cada una en su color: un disco, un segmento y un punto aislado. Abajo, $\mathbb Q$, donde cada componente es un punto y ninguna es abierta.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/07-conexidad.html#07-diagrama-5))

> **Laboratorio interactivo: Quita un punto: de la recta, del plano y del círculo, y cuenta las componentes que quedan**
>
> Elige el espacio (la recta, el intervalo $[0,1]$, el círculo, el plano, la letra Y o el ocho) y mueve el punto que se quita. La página pinta cada componente de lo que queda con un color distinto y cuenta cuántas hay. En el plano dibuja además un camino que rodea el agujero.
>
> Prueba los extremos del intervalo, el centro de la Y y el punto de contacto del ocho: ahí el número de componentes cambia.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/07-conexidad.html#07-lab-2

## Conexidad por caminos y el seno del topólogo: conexo pero no por caminos

**Definición 7.16** (conexo por caminos). Un **camino** (*path*) de $x$ a $y$ en $X$ es una función continua $\gamma:[0,1]\to X$ con $\gamma(0)=x$ y $\gamma(1)=y$. El espacio es **conexo por caminos** (*path-connected*) si cada par de puntos se une con un camino.

**Proposición 7.17** (por caminos implica conexo). Todo espacio conexo por caminos es conexo.

**Demostración · [Proposición 7.17](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-caminos-conexo).** Fija $p\in X$ (si $X$ es vacío no hay nada que probar). Para cada $x$ elige un camino $\gamma_x$ de $p$ a $x$. Su imagen $\gamma_x([0,1])$ es conexa por el [Teorema 7.10](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-imagen) y contiene a $p$ y a $x$. Entonces $X=\bigcup_x\gamma_x([0,1])$ es conexo por el [Lema 7.13](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-union). $\blacksquare$

∎

Los convexos de $\mathbb R^n$ (bolas, cajas, todo $\mathbb R^n$) son conexos por caminos con el segmento $\gamma(t)=(1-t)x+ty$. La esfera $S^n$ ($n\ge1$) también, y la relación «hay un camino de $x$ a $y$» es de equivalencia (un camino se recorre al revés, y dos se pegan uno detrás del otro); sus clases son las **componentes por caminos**, cada una dentro de una componente.

La vuelta de la [Proposición 7.17](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-caminos-conexo) es falsa, y el contraejemplo es un habitante nuevo.

**Observación 7.18** (Zoológico de espacios, cap. 7: el seno del topólogo). El **seno del topólogo** (*topologist's sine curve*) es $S=G\cup L$, con

$$
G=\{(x,\operatorname{sen}(1/x)):\ 0<x\le1\},\qquad L=\{0\}\times[-1,1].\tag{7.2}
$$

La gráfica $G$ oscila cada vez más rápido al acercarse al eje vertical, y el segmento $L$ es donde se acumulan esas oscilaciones. Vuelve en el [cap. 8](https://aaramirez.github.io/mate-topologia/08-compacidad.html), donde resulta compacto.

*Diagrama: **El seno del topólogo.** La gráfica de $\operatorname{sen}(1/x)$ para $0<x\le1$ en azul, que se aprieta contra el eje vertical hasta volverse una mancha, y el segmento $L=\{0\}\times[-1,1]$ en naranja. Un camino que sale de $(1,\operatorname{sen}1)$ y sigue la curva hacia la izquierda tiene que subir y bajar infinitas veces en un tiempo finito.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/07-conexidad.html#07-diagrama-6))

**Teorema 7.19** (conexo y no conexo por caminos). El seno del topólogo $S$ es conexo y no es conexo por caminos.

La idea: $S$ está entre $G$ y su clausura, así que es conexo; un camino que llegara a $L$ desde $G$ tendría que tener una altura con límite en el instante de llegada, y las oscilaciones lo impiden.

**Demostración · [Teorema 7.19](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-seno).** *Conexo.* $G$ es la imagen del intervalo $(0,1]$ por la función continua $x\mapsto(x,\operatorname{sen}(1/x))$, así que es conexa. Cada punto $(0,y)$ de $L$ está en $\overline G$: escribe $y=\operatorname{sen}\theta$ con $\theta\in[-\pi/2,\pi/2]$ y toma $x_n=1/(\theta+2\pi n)$; entonces $(x_n,\operatorname{sen}(1/x_n))=(x_n,y)\to(0,y)$. Así $G\subseteq S\subseteq\overline G$, y $S$ es conexo por el [Lema 7.14](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-clausura).

*No conexo por caminos.* Supón que $\gamma=(x,y):[0,1]\to S$ es un camino con $\gamma(0)\in L$ y $\gamma(1)=(1,\operatorname{sen}1)$. El conjunto $L=S\cap(\{0\}\times\mathbb R)$ es cerrado en $S$, así que $\gamma^{-1}(L)$ es cerrado en $[0,1]$ y contiene su supremo $t_0$: $\gamma(t_0)\in L$, $t_0<1$ y, para $t>t_0$, $\gamma(t)\in G$, es decir, $x(t)>0$ e $y(t)=\operatorname{sen}(1/x(t))$.

Por la continuidad de $y$ en $t_0$ hay $\delta>0$ tal que $|y(t)-y(t_0)|<\tfrac12$ para $t_0\le t\le t_0+\delta$. Fija $u\in(t_0,t_0+\delta]$, con $u\le1$. La función $x$ es continua en $[t_0,u]$, vale $0$ en $t_0$ y $x(u)>0$; por el valor intermedio toma todos los valores de $[0,x(u)]$. Elige $n$ tan grande que $p=1/(\pi/2+2\pi n)$ y $m=1/(3\pi/2+2\pi n)$ estén en $(0,x(u))$. Hay $s_1,s_2\in(t_0,u]$ con $x(s_1)=p$ y $x(s_2)=m$, y entonces $y(s_1)=1$ e $y(s_2)=-1$. Pero los dos valores están a menos de $\tfrac12$ de $y(t_0)$, así que $2=|y(s_1)-y(s_2)|<1$. Contradicción. $\blacksquare$

∎

$S$ tiene, entonces, una sola componente y dos componentes por caminos, $G$ y $L$. Además $G$ no es cerrada en $S$: las componentes por caminos no tienen por qué ser cerradas.

> **Laboratorio interactivo: El seno del topólogo: acércate al eje vertical y mira por qué ningún camino llega desde la curva hasta el segmento**
>
> Mueve el zoom para acercarte al eje vertical: la ventana muestra $0\le x\le W$. Mueve el punto $(0,y_0)$ del segmento y el radio $r$ de su vecindad. La página marca un punto de la curva dentro de la vecindad, que siempre existe (por eso $L\subseteq\overline G$), y cuenta las oscilaciones completas de la curva en la ventana, que un camino hacia $L$ tendría que recorrer todas.
>
> Cada vez que acercas el zoom aparecen más oscilaciones completas: la curva nunca se aquieta cerca del eje. La escala horizontal cambia con W; la vertical no.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/07-conexidad.html#07-lab-1

*Diagrama: **¿Es conexo este espacio?** Un diagrama de flujo. Primera pregunta: ¿hay una función continua no constante a $\{0,1\}$, o un abierto y cerrado propio? Si sí, no es conexo. Si no se encuentra, segunda: ¿es conexo por caminos (convexo, o cada par unido por un camino)? Tercera: ¿es imagen continua o cociente de un conexo? Cuarta: ¿es unión de conexos con un punto común, o está entre un conexo y su clausura? Cualquier sí lleva a «conexo». Si todo falla, la última caja sugiere buscar un punto que falte, como $\sqrt2$ en $\mathbb Q$, para trazar la separación.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/07-conexidad.html#07-diagrama-7))

## Conexidad local y local por caminos

**Definición 7.20** (localmente conexo). $X$ es **localmente conexo** (*locally connected*) en $x$ si toda vecindad abierta de $x$ contiene una vecindad abierta conexa de $x$; es localmente conexo si lo es en cada punto. Con «conexa por caminos» en lugar de «conexa» se define **localmente conexo por caminos** (*locally path-connected*).

$\mathbb R^n$ es localmente conexo por caminos: las bolas son convexas. Las dos propiedades, conexo y localmente conexo, son independientes: $(0,1)\cup(2,3)$ es localmente conexo y no conexo, y el peine del topólogo es lo contrario.

**Observación 7.21** (Zoológico de espacios, cap. 7: el peine del topólogo). El **peine del topólogo** (*comb space*) es

$$
P=([0,1]\times\{0\})\cup(\{0\}\times[0,1])\cup\bigcup_{n\ge1}(\{1/n\}\times[0,1]).\tag{7.3}
$$

Es conexo por caminos: de $(1/n,y)$ se baja a $(1/n,0)$, se va por la base hasta $(0,0)$ y se sube por el diente del $0$. Pero no es localmente conexo en los puntos $(0,y)$ con $y>0$.

**Proposición 7.22** (el peine falla cerca del diente del cero). Si $0<y\le1$, el peine $P$ no es localmente conexo en $(0,y)$.

**Demostración · [Proposición 7.22](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-peine-local).** Sea $W=P\cap B((0,y),y/2)$, una vecindad abierta de $(0,y)$ en $P$. Todos sus puntos tienen altura mayor que $y/2>0$, así que no toca la base: $W$ solo tiene puntos de los dientes $x=0$ y $x=1/n$. Sea $V\subseteq W$ una vecindad abierta de $(0,y)$. Como $(1/n,y)\to(0,y)$, hay un $n$ con $(1/n,y)\in V$. Elige $c$ con $1/(n+1)<c<1/n$: ningún punto de $W$ tiene abscisa $c$. Entonces $V\cap\{x<c\}$ y $V\cap\{x>c\}$ son abiertos en $V$, disjuntos, cubren $V$ y contienen a $(0,y)$ y a $(1/n,y)$. $V$ no es conexo. $\blacksquare$

∎

*Diagrama: **El peine del topólogo y una vecindad rota.** La base $[0,1]\times\{0\}$ y los dientes en $x=0$ y $x=1/n$, cada vez más juntos. Alrededor de $(0,\tfrac12)$, un círculo punteado; a la derecha, el zoom de lo que queda dentro: infinitos trozos verticales sin conexión entre sí. En verde, el camino que une $(\tfrac13,\tfrac12)$ con $(0,\tfrac12)$ bajando hasta la base: existe, pero sale de la vecindad.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/07-conexidad.html#07-diagrama-8))

> **Laboratorio interactivo: El peine del topólogo: acércate a un punto del borde y mira cómo sus vecindades pequeñas se rompen en infinitos trozos, aunque el espacio sea conexo por caminos: falla la conexidad local**
>
> Mueve la altura $y_0$ del punto $(0,y_0)$ del diente del cero y achica el radio $r$ de la vecindad. Si $r\le y_0$, la vecindad no toca la base y se rompe en un trozo por cada diente con $1/n<r$, más el del cero: infinitos. Si $r>y_0$, la base une al diente del cero con los dientes cercanos y solo quedan sueltos finitos trozos; achicando $r$ se vuelve al caso anterior. En los puntos de la base, en cambio, la vecindad es de una pieza. El camino verde muestra que $(0,y_0)$ y un diente cercano sí se unen en el peine, pero solo saliendo de la vecindad.
>
> La ventana se ajusta al radio: al achicar r te acercas al punto. Cerca del eje los dientes están tan juntos que se dibujan como una franja, pero siguen siendo infinitos segmentos separados.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/07-conexidad.html#07-lab-4

**Teorema 7.23** (componentes en espacios localmente conexos). Si $X$ es localmente conexo, sus componentes son abiertas. Si $X$ es localmente conexo por caminos, sus componentes por caminos son abiertas y coinciden con las componentes.

**Demostración · [Teorema 7.23](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-componentes-abiertas).** Sea $x\in C$, una componente. Por la conexidad local hay una vecindad abierta conexa $V$ de $x$, que está en $C$ por el [Teorema 7.15](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-componentes). Luego $C$ es abierta.

Si $X$ es localmente conexo por caminos, el mismo argumento con una vecindad conexa por caminos muestra que cada componente por caminos $P(x)$ es abierta. Su complemento es la unión de las otras componentes por caminos, también abierto, así que $P(x)$ es abierta y cerrada. Por la [Proposición 7.17](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-caminos-conexo), $P(x)$ es conexa y $P(x)\subseteq C(x)$; y $P(x)\cap C(x)=P(x)$ es abierto y cerrado en el conexo $C(x)$ y no vacío, así que es todo $C(x)$. $\blacksquare$

∎

**Corolario 7.24** (abiertos conexos de ℝⁿ). Un abierto conexo de $\mathbb R^n$ es conexo por caminos.

Es lo que usa el cálculo cuando pide un **dominio** (abierto y conexo): dos puntos se unen con un camino, incluso con una poligonal, porque las bolas son convexas.

*Diagrama: **El zoológico frente a la conexidad.** Una tabla con columnas «conexo», «por caminos» y «localmente conexo», y una fila por espacio: $\mathbb Q$ (no, no, no), Sierpinski (sí, sí, sí), la cofinita de $\mathbb R$ (sí, sí, sí), $\mathbb R_\ell$ (no, no, no), el seno del topólogo (sí, no, no), el peine (sí, sí, no), $S^1$ y $\mathbb R^n$ (sí, sí, sí). Las dos filas de en medio muestran que las tres propiedades son distintas.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/07-conexidad.html#07-diagrama-9))

## Una aplicación: ℝ y ℝ² no son homeomorfos

Un homeomorfismo $h:X\to Y$ se restringe a un homeomorfismo $X\setminus\{p\}\to Y\setminus\{h(p)\}$. Así, «cuántas componentes quedan al quitar un punto» es un invariante.

**Lema 7.25** (el plano sin un punto). Para todo $p\in\mathbb R^2$, el conjunto $\mathbb R^2\setminus\{p\}$ es conexo por caminos.

**Demostración · [Lema 7.25](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-plano-sin-punto).** Sean $x$, $y$ distintos de $p$. Si el segmento $[x,y]$ no pasa por $p$, sirve. Si pasa, $x$, $y$ y $p$ están en una recta $\ell$; elige $q\notin\ell$. El segmento $[x,q]$ corta a $\ell$ solo en $x\neq p$, y $[q,y]$ solo en $y\neq p$, así que el camino que recorre $[x,q]$ y luego $[q,y]$ evita a $p$. $\blacksquare$

∎

**Teorema 7.26** (ℝ y ℝ² no son homeomorfos). No existe un homeomorfismo entre $\mathbb R$ y $\mathbb R^2$.

**Demostración · [Teorema 7.26](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-r-r2).** Si $h:\mathbb R\to\mathbb R^2$ fuera un homeomorfismo, también lo sería su restricción $\mathbb R\setminus\{0\}\to\mathbb R^2\setminus\{h(0)\}$. El segundo es conexo por el [Lema 7.25](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-plano-sin-punto) y la [Proposición 7.17](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-caminos-conexo); el primero no, porque $(-\infty,0)$ y $(0,\infty)$ lo separan. La conexidad es una propiedad topológica: contradicción. $\blacksquare$

∎

*Diagrama: **Quitar un punto.** Tres paneles. $\mathbb R\setminus\{0\}$: dos rayos de colores distintos, dos componentes. $\mathbb R^2\setminus\{p\}$: el plano con un agujero y un camino de $x$ a $y$ que lo rodea pasando por $q$, una componente. $S^1\setminus\{p\}$: un arco abierto, una componente. Abajo, la cuenta: si $h:\mathbb R\to\mathbb R^2$ fuera un homeomorfismo, quitar $0$ y $h(0)$ dejaría $2=1$.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/07-conexidad.html#07-diagrama-10))

El mismo truco muestra que $S^1$ no es homeomorfo a $[0,1]$, como anunció el [cap. 4](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html): quitar un punto interior al segmento deja dos componentes, y quitar cualquier punto al círculo deja una. Para $\mathbb R^2$ y $\mathbb R^3$ el truco no alcanza, porque quitar un punto deja una componente en los dos; hace falta la **invariancia del dominio** (*invariance of domain*), que también sale de la homología.

> **En la práctica.** **Componentes en el cómputo.** El **etiquetado de componentes conexas** (*connected-component labeling*) es una de las operaciones básicas del procesamiento de imágenes: `scipy.ndimage.label`, `skimage.measure.label` y `cv2.connectedComponents` de OpenCV reciben una imagen binaria y numeran sus pedazos, por ejemplo para contar células en un microscopio o piezas en una cinta transportadora. En un grafo, `scipy.sparse.csgraph.connected_components` y `networkx.connected_components` hacen lo mismo con la relación «hay un camino». El **análisis topológico de datos** cuenta componentes a varias escalas: la homología persistente de grado 0 de las bibliotecas GUDHI (Geometry Understanding in Higher Dimensions), Ripser o giotto-tda registra cuándo nacen y se fusionan las componentes de una nube de puntos. En robótica, el planificador busca un camino en el **espacio de configuraciones** (*configuration space*), y la meta es alcanzable solo si está en la misma componente por caminos que la posición inicial. En el asistente de demostración Lean, mathlib tiene `IsConnected`, `IsPathConnected`, `connectedComponent`, `IsPreconnected.image` (la imagen continua de un conexo) e `intermediate_value_univ`.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Decide cuáles son conexos: la hipérbola $\{xy=1\}$, los ejes $\{xy=0\}$, $(\mathbb Q\times\mathbb R)\cup(\mathbb R\times\mathbb Q)$ y $S^1\setminus\{(1,0)\}$.

**Pista.** Busca caminos, o un corte que deje puntos a los dos lados.

**Solución.** La hipérbola no: los semiplanos $\{x<0\}$ y $\{x>0\}$ la separan. Los ejes sí: son la unión de dos rectas conexas con el punto común $(0,0)$. El tercero sí, por caminos: de $(q,y)$ con $q\in\mathbb Q$ se baja por la vertical $x=q$ hasta $(q,0)$, que está en $\mathbb R\times\mathbb Q$, y se recorre el eje $y=0$; los puntos de $\mathbb R\times\mathbb Q$ se tratan igual con una horizontal. $S^1\setminus\{(1,0)\}$ sí: es la imagen de $(0,2\pi)$ por $t\mapsto(\cos t,\operatorname{sen}t)$.

**Ejercicio 7.2** ★☆☆. Demuestra que las componentes de un espacio discreto son sus puntos y que todo espacio con la topología indiscreta es conexo por caminos.

**Pista.** En la indiscreta, toda función de $[0,1]$ al espacio es continua.

**Solución.** En un discreto, todo subconjunto con dos puntos $x\ne y$ se separa con $\{x\}$ y su complemento, así que los conexos son los puntos. En la indiscreta, la preimagen de $\varnothing$ y de $X$ es $\varnothing$ y $[0,1]$: cualquier $\gamma$ con $\gamma(0)=x$ y $\gamma(1)=y$ es un camino.

**Ejercicio 7.3** ★★☆. Sea $f:S^1\to\mathbb R$ continua. Demuestra que hay dos puntos antípodas $z$ y $-z$ con $f(z)=f(-z)$. (En cada momento hay dos puntos opuestos del ecuador con la misma temperatura.)

**Pista.** Aplica el valor intermedio a $g(z)=f(z)-f(-z)$ y mira $g(-z)$.

**Solución.** $g$ es continua y $g(-z)=-g(z)$. Si $g(z_0)=0$, listo; si no, $g(z_0)$ y $g(-z_0)$ tienen signos opuestos, y como $S^1$ es conexo el [Corolario 7.11](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-tvi) da un $z$ con $g(z)=0$. Como consecuencia, ninguna función continua $S^1\to\mathbb R$ es inyectiva.

**Ejercicio 7.4** ★★☆. Demuestra que si $X$ e $Y$ son conexos, $X\times Y$ (con la topología producto del [cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html)) es conexo. Deduce que $\mathbb R^n$ es conexo sin usar segmentos.

**Pista.** Fija $(a,b)$ y para cada $x$ mira la «cruz» $(\{x\}\times Y)\cup(X\times\{b\})$.

**Solución.** $\{x\}\times Y$ y $X\times\{b\}$ son homeomorfos a $Y$ y a $X$, luego conexos, y se cortan en $(x,b)$: cada cruz $T_x$ es conexa por el [Lema 7.13](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-union). Todas las cruces contienen a $(a,b)$, porque $(a,b)\in X\times\{b\}$, y su unión es $X\times Y$: es conexo por el mismo lema. Por inducción, $\mathbb R^n=\mathbb R^{n-1}\times\mathbb R$ es conexo.

**Ejercicio 7.5** ★★☆. Demuestra que no existe una función continua e inyectiva $f:\mathbb R^2\to\mathbb R$.

**Pista.** $f(\mathbb R^2)$ sería un intervalo; quita un punto de su interior.

**Solución.** $f(\mathbb R^2)$ es conexo, luego un intervalo $I$, con más de un punto porque $f$ es inyectiva. Elige $p\in\mathbb R^2$ con $f(p)$ en el interior de $I$ (si $f(a)<f(b)$, toma un $p$ del segmento $[a,b]$ con $f(a)<f(p)<f(b)$, que existe por el valor intermedio sobre ese segmento). Por la inyectividad, $f(\mathbb R^2\setminus\{p\})=I\setminus\{f(p)\}$, que no es conexo, mientras que $\mathbb R^2\setminus\{p\}$ sí lo es por el [Lema 7.25](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-plano-sin-punto). Contradice el [Teorema 7.10](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-imagen).

**Ejercicio 7.6** ★★☆. Las letras T, I y O, dibujadas con segmentos y un círculo en el plano, no son homeomorfas entre sí. Demuéstralo quitando puntos.

**Pista.** ¿Hay un punto cuya ausencia deje tres componentes? ¿Hay un punto cuya ausencia deje una sola?

**Solución.** En la T, quitar el cruce deja tres componentes; en la I y en la O ningún punto lo hace (en la I quedan una o dos, en la O siempre una). En la O, quitar cualquier punto deja una componente; en la I, quitar un punto interior deja dos. Como un homeomorfismo lleva un punto quitado a otro con el mismo número de componentes restantes, las tres son distintas.

**Ejercicio 7.7** ★★★. Demuestra que el seno del topólogo no es localmente conexo en $(0,0)$.

**Pista.** Imita la [Proposición 7.22](https://aaramirez.github.io/mate-topologia/07-conexidad.html#top07-peine-local) con $W=S\cap B((0,0),\tfrac12)$ y cortes verticales $x=c$ en los que $\operatorname{sen}(1/c)$ esté lejos de $0$.

**Solución.** Sea $V\subseteq W=S\cap B((0,0),\tfrac12)$ una vecindad abierta de $(0,0)$ y $\varepsilon>0$ con $S\cap B((0,0),\varepsilon)\subseteq V$. Hay puntos $(x,\operatorname{sen}(1/x))$ de $G$ con $0<x<\varepsilon/2$ y $\operatorname{sen}(1/x)=0$, que están en $V$. Entre $0$ y ese $x$ hay un $c$ con $\operatorname{sen}(1/c)=1$, y el punto $(c,1)$ no está en $W$. Entonces $V\cap\{x<c\}$ y $V\cap\{x>c\}$ son abiertos en $V$, disjuntos, cubren $V$ (los puntos de $S$ con abscisa $c$ quedan fuera de $W$) y contienen a $(0,0)$ y al punto de $G$ elegido. $V$ no es conexo.

**Ejercicio 7.8** ★★★. En $\mathbb R^\omega$ con la topología de cajas del [cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html), sea $A$ el conjunto de las sucesiones acotadas. Demuestra que $A$ y su complemento son abiertos y que, por lo tanto, $\mathbb R^\omega$ con cajas no es conexo. ¿Por qué el argumento falla con la topología producto?

**Pista.** Alrededor de una sucesión $x$, mira la caja $\prod_k(x_k-1,x_k+1)$.

**Solución.** Si $x$ es acotada, todas las sucesiones de la caja $\prod_k(x_k-1,x_k+1)$ son acotadas; si $x$ no lo es, ninguna lo es. Los dos conjuntos son abiertos, disjuntos y no vacíos: una separación. Con la producto, un abierto básico restringe solo finitas coordenadas y contiene sucesiones acotadas y no acotadas, así que $A$ no es abierto (de hecho, $\mathbb R^\omega$ con la producto es conexo).

## Con la IA

### Prompt para la IA: Ponme a prueba con conexos

```
Dame un subconjunto del plano o un espacio del zoológico (Sierpinski, la cofinita, la recta de Sorgenfrey, el seno o el peine del topólogo) y pregúntame si es conexo, conexo por caminos y localmente conexo. Si digo que no, pídeme la separación o el punto donde falla; si digo que sí, pídeme el argumento (caminos, uniones con un punto común, clausura o imagen continua). Corrígeme al final.
```

### Prompt para la IA: Revisa mi demostración de que no hay camino

```
Te voy a pasar una demostración de que un espacio no es conexo por caminos. Revisa que el instante de llegada se elija con un supremo o un ínfimo, que la continuidad se use en ese instante y que la contradicción sea concreta. Señala el primer paso débil sin darme la demostración correcta.
```

## La idea clave

Un espacio es conexo si no se parte en dos abiertos disjuntos, lo que equivale a que toda función continua a $\{0,1\}$ sea constante. En la recta, los conexos son los intervalos, y como la imagen continua de un conexo es conexa, toda función continua real en un conexo cumple el valor intermedio. Cada espacio se reparte en componentes cerradas; conexo por caminos implica conexo, pero el seno del topólogo muestra que no al revés, y el peine que un espacio puede ser de una pieza sin serlo de cerca. Quitando un punto se distinguen $\mathbb R$ y $\mathbb R^2$. **Lo conexo se conserva por funciones continuas: si una función continua toma dos valores, toma todos los de en medio.**

## Pruébate

### Pruébate

- **¿Qué hay que exhibir para probar que un espacio no es conexo?**
  Respuesta: Una separación: dos abiertos no vacíos y disjuntos que lo cubren, o una función continua no constante a $\{0,1\}$.
- **¿Es conexo el espacio de Sierpinski?**
  Respuesta: Sí: sus dos abiertos no vacíos contienen al punto $1$, así que no hay dos disjuntos.
- **¿Por qué el toro es conexo?**
  Respuesta: Porque es cociente del cuadrado, que es conexo, y la proyección al cociente es continua y sobreyectiva.
- **¿Cuántas componentes y cuántas componentes por caminos tiene el seno del topólogo?**
  Respuesta: Una componente y dos componentes por caminos: la curva $G$ y el segmento $L$.
- **¿Por qué un abierto conexo de $\mathbb R^n$ es conexo por caminos?**
  Respuesta: Porque $\mathbb R^n$ es localmente conexo por caminos, y en esos espacios las componentes por caminos son abiertas y coinciden con las componentes.
- **¿Qué invariante distingue a $\mathbb R$ de $\mathbb R^2$?**
  Respuesta: El número de componentes que quedan al quitar un punto: dos en $\mathbb R$, una en $\mathbb R^2$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de la curva de Jordan y por qué su demostración es mucho más difícil que la de los conexos de la recta?
   Pista: busca «Jordan curve theorem proof».
2. ¿Cómo puede existir una función continua y sobreyectiva de $[0,1]$ en el cuadrado $[0,1]^2$ (una curva de Peano), si la de este capítulo no puede ser inyectiva?
   Pista: busca «space-filling curve Hahn–Mazurkiewicz».
3. ¿Qué es el círculo de Varsovia y qué tiene en común con el seno del topólogo?
   Pista: busca «Warsaw circle».
4. ¿Por qué el conjunto de Cantor es, salvo homeomorfismo, el único espacio métrico compacto, totalmente disconexo y sin puntos aislados?
   Pista: busca «Brouwer theorem characterization Cantor set».
5. ¿Cómo distingue la invariancia del dominio a $\mathbb R^2$ de $\mathbb R^3$?
   Pista: busca «invariance of domain Brouwer».

## Para saber más

### Para saber más

- [Connected space](https://en.wikipedia.org/wiki/Connected_space) · conexidad, componentes, caminos y conexidad local, con ejemplos, en inglés
- [Topologist's sine curve](https://en.wikipedia.org/wiki/Topologist%27s_sine_curve) · el seno del topólogo y sus variantes, en inglés
- [Comb space](https://en.wikipedia.org/wiki/Comb_space) · el peine del topólogo y el peine sin un punto, en inglés
- [Locally connected space](https://en.wikipedia.org/wiki/Locally_connected_space) · conexidad local y local por caminos, en inglés
- [scipy.ndimage.label](https://docs.scipy.org/doc/scipy/reference/generated/scipy.ndimage.label.html) · el etiquetado de componentes conexas de una imagen, en inglés
- [mathlib: Topology.Connected.Basic](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Topology/Connected/Basic.html) · conexos, componentes e imagen continua en el asistente de demostración Lean, en inglés

---

# Espacios compactos y el teorema de Tijonov

*En el capítulo 3, compacto quería decir cerrado y acotado, o que toda sucesión tiene una subsucesión convergente. Sin distancia no hay acotado ni sucesiones que basten, pero la definición por cubrimientos sigue en pie. Este capítulo la toma como punto de partida y muestra qué la hace tan útil cuando se junta con la propiedad de Hausdorff: un compacto en un Hausdorff es cerrado, y una biyección continua de un compacto en un Hausdorff es un homeomorfismo sin que haya que revisar la inversa. Después vienen el lema del tubo y el producto de compactos, el teorema de Tijonov con su deuda con el axioma de elección, y la compactificación de Alexandroff, que convierte el plano en una esfera añadiendo un solo punto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-topologia/08-compacidad.html.

El material de Matemática está en proceso de curado: puede tener errores.

El [cap. 3](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html) demostró Heine-Borel en $\mathbb R^n$, la equivalencia con la compacidad secuencial en los espacios métricos y el número de Lebesgue. Aquí no hay métrica: los espacios son los del [cap. 4](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html), y la propiedad de Hausdorff del [cap. 6](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html) se vuelve la compañera inseparable de la compacidad.

## Compacidad por cubrimientos y por la propiedad de la intersección finita

> **Imagínalo así.** Un museo se vigila con cámaras, cada una con su campo de visión abierto, y entre todas ven cada rincón. El museo es «compacto» si, para cualquier instalación así, por grande que sea, se pueden apagar todas menos una cantidad finita sin dejar ningún rincón a ciegas. Lo que importa no es el tamaño de las salas, sino que no haya un rincón al que solo se llegue con cámaras cada vez más pegadas a él.

**Definición 8.1** (espacio compacto). Un **cubrimiento abierto** (*open cover*) de $X$ es una familia de abiertos cuya unión es $X$. El espacio $X$ es **compacto** (*compact*) si todo cubrimiento abierto tiene un **subcubrimiento finito** (*finite subcover*). Un subconjunto $K\subseteq X$ es compacto si lo es con la topología relativa.

Como los abiertos de $\mathcal T_K$ son los $U\cap K$ con $U$ abierto en $X$, $K$ es compacto si y solo si toda familia de abiertos de $X$ cuya unión contiene a $K$ tiene una subfamilia finita cuya unión también lo contiene. Esa es la forma que se usa en las demostraciones.

**Ejemplo 8.2** (los primeros casos). Todo espacio finito es compacto, y todo espacio con finitos abiertos también. Un espacio discreto infinito no lo es: los puntos forman un cubrimiento abierto en el que no sobra ninguno.

**Observación 8.3** (Zoológico de espacios: Sierpinski y la cofinita (vuelven del cap. 4)). Ilustran que la compacidad no pide separar puntos. El **espacio de Sierpinski** es compacto por finito. En la **topología cofinita** de $\mathbb R$, todo subconjunto $A$ es compacto: dado un cubrimiento, uno de sus abiertos $U_0$ toca a $A$ y deja fuera solo finitos puntos $x_1,\dots,x_k$; cada $x_j$ de $A$ está en algún $U_j$, y $U_0,U_1,\dots,U_k$ bastan.

**Observación 8.4** (Zoológico de espacios: [0, 1] en la recta de Sorgenfrey (vuelve del cap. 4)). Aquí se ve que más abiertos significan más cubrimientos y menos compactos. En $\mathbb R_\ell$ los intervalos $[a,b)$ son abiertos, y la familia $\{[1,2)\}\cup\{[0,1-1/n):n\ge2\}$ cubre $[0,1]$. Una subfamilia finita cubre, a lo sumo, $[0,1-1/N)\cup[1,2)$ y deja fuera $[1-1/N,1)$. Así, $[0,1]$ no es compacto en $\mathbb R_\ell$, aunque sí lo es en la recta usual.

*Diagrama: **Un cubrimiento de $[0,1]$ que en $\mathbb R_\ell$ no tiene subcubrimiento finito.** Seis barras $[0,1-1/n)$ para $n=2,\dots,7$, cada una con el extremo izquierdo relleno y el derecho vacío, que se acercan al $1$ sin llegar, y una barra $[1,2)$ que empieza justo en el $1$. Una llave naranja marca lo que dejan sin cubrir las seis primeras, $[1-1/7,1)$. En la recta usual el abierto que contiene al $1$ también contiene un trozo a su izquierda; en $\mathbb R_\ell$ no hace falta.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/08-compacidad.html#08-diagrama-2))

La compacidad se puede decir también con cerrados. Una familia de cerrados tiene la **propiedad de la intersección finita** (*finite intersection property*, PIF) si cada subfamilia finita tiene intersección no vacía.

**Teorema 8.5** (compacidad por la intersección finita). $X$ es compacto si y solo si toda familia de cerrados de $X$ con la PIF tiene intersección no vacía.

La idea: los complementos de un cubrimiento son cerrados con intersección vacía, y por De Morgan «finitos cubren» es «finitos tienen intersección vacía».

**Demostración · [Teorema 8.5](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-pif).** Para una familia $\{F_i\}$ de cerrados, sea $U_i=X\setminus F_i$. Por De Morgan, $\bigcap_iF_i=\varnothing$ si y solo si $\bigcup_iU_i=X$, y lo mismo para cada subfamilia finita.

(⇒) Sea $\{F_i\}$ con la PIF y supón $\bigcap_iF_i=\varnothing$. Entonces $\{U_i\}$ es un cubrimiento abierto, y por la compacidad hay $U_{i_1},\dots,U_{i_n}$ que cubren; es decir, $F_{i_1}\cap\cdots\cap F_{i_n}=\varnothing$, contra la PIF.

(⇐) Sea $\{U_i\}$ un cubrimiento abierto sin subcubrimiento finito. Los cerrados $F_i=X\setminus U_i$ tienen la PIF (ninguna subfamilia finita de los $U_i$ cubre) e intersección vacía (los $U_i$ cubren), contra la hipótesis. $\blacksquare$

∎

*Diagrama: **Cubrimientos y cerrados, lado a lado.** Dos columnas unidas por la palabra «complementos». A la izquierda, un cubrimiento abierto $\{U_i\}$ y su subcubrimiento finito; a la derecha, la familia de cerrados $\{F_i=X\setminus U_i\}$ con intersección vacía y una subfamilia finita que ya la tiene vacía. Abajo, el ejemplo de $(0,1)$: los cerrados $(0,1/n]$, encajados como barras cada vez más cortas que se apilan contra el $0$, que falta.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/08-compacidad.html#08-diagrama-1))

**Corolario 8.6** (cerrados encajados). En un compacto, toda sucesión $F_1\supseteq F_2\supseteq\cdots$ de cerrados no vacíos tiene intersección no vacía.

En $(0,1)$ los cerrados relativos $(0,1/n]$ están encajados y su intersección es vacía: $(0,1)$ no es compacto. En $[0,1]$ esos mismos conjuntos no son cerrados, y sus clausuras $[0,1/n]$ se cortan en $\{0\}$.

> **Laboratorio interactivo: Intersección finita: elige una familia de cerrados encajados en [0, 1] o en (0, 1) y mira si su intersección queda vacía; en (0, 1) la familia (0, 1/n] lo consigue y muestra que el espacio no es compacto**
>
> Elige el espacio y la familia, y mueve $n$, la cantidad de cerrados que se dibujan. Cada barra es un $F_k$; la intersección de los primeros $n$ es el último, que nunca es vacío. La lectura dice qué queda en la intersección de toda la familia y cuál es el cubrimiento abierto $X\setminus F_k$ que le corresponde.
>
> La intersección de finitos cerrados encajados es el último, que nunca es vacío: la familia tiene la propiedad de la intersección finita. Lo que decide la compacidad es la intersección de todos.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/08-compacidad.html#08-lab-3

**Teorema 8.7** (imagen continua de un compacto). Si $X$ es compacto y $f:X\to Y$ es continua, entonces $f(X)$ es compacto.

**Demostración · [Teorema 8.7](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-imagen).** Sea $\{V_i\}$ una familia de abiertos de $Y$ cuya unión contiene a $f(X)$. Los $f^{-1}(V_i)$ son abiertos y cubren $X$; finitos de ellos, $f^{-1}(V_{i_1}),\dots,f^{-1}(V_{i_n})$, bastan. Entonces $f(X)\subseteq V_{i_1}\cup\cdots\cup V_{i_n}$. $\blacksquare$

∎

Con $Y=\mathbb R$, $f(X)$ es un compacto de la recta, cerrado y acotado por el [cap. 3](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html): **toda función continua real en un compacto alcanza su máximo y su mínimo**, ahora sin métrica en el dominio.

**Observación 8.8** (Zoológico de espacios: el toro, la banda de Möbius, la botella de Klein y el plano proyectivo (vuelven del cap. 5)). Los cuatro son cocientes del cuadrado $[0,1]^2$, que es compacto por Heine-Borel, y la proyección $q$ al cociente es continua y sobreyectiva: por el [Teorema 8.7](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-imagen) **los cuatro son compactos**, sin necesidad de dibujarlos en ningún $\mathbb R^n$. Lo mismo vale para $S^1$, imagen de $[0,2\pi]$.

## Cerrado en compacto es compacto; compacto en Hausdorff es cerrado

**Proposición 8.9** (cerrado dentro de compacto). Todo cerrado $F$ de un espacio compacto $X$ es compacto.

**Demostración · [Proposición 8.9](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-cerrado).** Sea $\{U_i\}$ una familia de abiertos de $X$ que cubre $F$. Añadiendo el abierto $X\setminus F$ se obtiene un cubrimiento de $X$, que tiene un subcubrimiento finito. Quitando $X\setminus F$, que no tiene puntos de $F$, quedan finitos $U_i$ que cubren $F$. $\blacksquare$

∎

**Lema 8.10** (un punto y un compacto se separan). Sea $X$ Hausdorff, $K\subseteq X$ compacto y $x\notin K$. Existen abiertos disjuntos $U\ni x$ y $V\supseteq K$.

La idea: Hausdorff separa a $x$ de cada punto de $K$; la compacidad deja quedarse con finitos de esos pares, y finitos abiertos se pueden intersecar.

**Demostración · [Lema 8.10](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-separar).** Para cada $y\in K$, como $y\neq x$, hay abiertos disjuntos $U_y\ni x$ y $V_y\ni y$. Los $V_y$ cubren $K$, así que finitos $V_{y_1},\dots,V_{y_n}$ bastan. Sean $U=U_{y_1}\cap\cdots\cap U_{y_n}$, abierto por ser intersección finita, y $V=V_{y_1}\cup\cdots\cup V_{y_n}\supseteq K$. Si un punto estuviera en $U$ y en $V$, estaría en algún $V_{y_j}$ y en $U_{y_j}$, que son disjuntos. $\blacksquare$

∎

**Teorema 8.11** (compacto en Hausdorff es cerrado). En un espacio de Hausdorff, todo compacto es cerrado.

**Demostración · [Teorema 8.11](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-hausdorff-cerrado).** Si $x\notin K$, el [Lema 8.10](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-separar) da un abierto $U\ni x$ disjunto de $V\supseteq K$, así que $U\subseteq X\setminus K$. Entonces $X\setminus K$ es abierto. $\blacksquare$

∎

*Diagrama: **Separar un punto de un compacto.** El compacto $K$ es un óvalo cubierto por cuatro discos $V_{y_1},\dots,V_{y_4}$ (azules) centrados en puntos de $K$. A la izquierda, el punto $x$ con cuatro vecindades $U_{y_j}$ (verdes) cada vez más chicas, cada una disjunta de su $V_{y_j}$. La más chica, la intersección $U$, no toca la unión $V$. Con infinitos pares la intersección de las $U_y$ podría quedarse sin abierto.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/08-compacidad.html#08-diagrama-3))

La hipótesis de Hausdorff hace falta: en la cofinita de $\mathbb R$ todo subconjunto es compacto, y $[0,1]$ no es cerrado (los cerrados son los finitos y $\mathbb R$). En Sierpinski, $\{1\}$ es compacto y no es cerrado. Y la misma idea, con dos compactos, da la normalidad del [cap. 6](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html).

**Corolario 8.12** (compacto Hausdorff es normal). Todo espacio compacto de Hausdorff es regular y normal.

**Demostración · [Corolario 8.12](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-normal).** Sean $A$, $B$ cerrados disjuntos, compactos por la [Proposición 8.9](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-cerrado). Para cada $a\in A$, el [Lema 8.10](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-separar) da abiertos disjuntos $U_a\ni a$ y $V_a\supseteq B$. Finitos $U_{a_1},\dots,U_{a_m}$ cubren $A$; $U=\bigcup_jU_{a_j}$ y $V=\bigcap_jV_{a_j}$ son abiertos disjuntos con $A\subseteq U$ y $B\subseteq V$. Con $A=\{x\}$ sale la regularidad. $\blacksquare$

∎

*Diagrama: **¿Es compacto este conjunto?** Un diagrama de flujo con preguntas en orden. ¿Vive en $\mathbb R^n$? Entonces basta ver si es cerrado y acotado (Heine-Borel, cap. 3). ¿Es un espacio métrico? Entonces sirve ver si es completo y totalmente acotado, o si toda sucesión tiene una subsucesión convergente. ¿Es imagen continua, cociente o producto de compactos, o un cerrado dentro de un compacto? Entonces es compacto. ¿Vive en un Hausdorff y no es cerrado? Entonces no lo es. Si nada de eso decide, se busca un cubrimiento sin subcubrimiento finito o cerrados encajados con intersección vacía.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/08-compacidad.html#08-diagrama-4))

## Una biyección continua de un compacto en un Hausdorff es un homeomorfismo

Para probar que una biyección es un homeomorfismo hay que revisar la continuidad de la inversa, y eso suele ser lo difícil. Con un compacto de un lado y un Hausdorff del otro, no hace falta.

**Teorema 8.13** (biyección continua de compacto en Hausdorff). Si $X$ es compacto, $Y$ es Hausdorff y $f:X\to Y$ es continua y biyectiva, entonces $f$ es un homeomorfismo.

**Demostración · [Teorema 8.13](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-homeo).** Basta ver que $f$ lleva cerrados en cerrados, porque $(f^{-1})^{-1}(C)=f(C)$. Si $C\subseteq X$ es cerrado, es compacto por la [Proposición 8.9](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-cerrado); $f(C)$ es compacto por el [Teorema 8.7](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-imagen), y cerrado en $Y$ por el [Teorema 8.11](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-hausdorff-cerrado). $\blacksquare$

∎

*Diagrama: **El camino de la demostración.** Cuatro cajas en cadena: «$C$ cerrado en $X$», «$C$ compacto», «$f(C)$ compacto» y «$f(C)$ cerrado en $Y$», y al final «$f^{-1}$ es continua». Debajo de cada flecha, la hipótesis que usa: $X$ compacto, $f$ continua, $Y$ Hausdorff.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/08-compacidad.html#08-diagrama-6))

**Observación 8.14** (Zoológico de espacios: S¹ vuelve (cap. 4)). Este ejemplo muestra que la compacidad del dominio no se puede quitar. La función $f:[0,2\pi)\to S^1$, $f(t)=(\cos t,\operatorname{sen}t)$, es continua y biyectiva, pero no es un homeomorfismo: $A=[0,1)$ es abierto en $[0,2\pi)$ y $f(A)$, el arco de ángulos en $[0,1)$, no es abierto en $S^1$, porque todo arco alrededor de $(1,0)$ contiene puntos $f(2\pi-\delta)$ que no están en $f(A)$. Dicho con sucesiones: $t_k=2\pi-1/k$ no converge en $[0,2\pi)$, pero $f(t_k)\to(1,0)=f(0)$. El dominio $[0,2\pi)$ no es compacto. Si se toma $[0,2\pi]$ y se pegan los extremos, $0\sim2\pi$, el cociente es compacto, $f$ pasa al cociente como biyección continua y el [Teorema 8.13](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-homeo) dice que $[0,2\pi]/(0\sim2\pi)\cong S^1$.

*Diagrama: **Enrollar sin pegar.** A la izquierda, el segmento $[0,2\pi)$ con el $0$ relleno y el $2\pi$ vacío, y el abierto $[0,1)$ en azul. A la derecha, el círculo: el arco imagen empieza en $(1,0)$, y justo debajo de ese punto hay puntos naranjas, imágenes de $t$ cercanos a $2\pi$, que están pegados a $(1,0)$ y no pertenecen al arco.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/08-compacidad.html#08-diagrama-5))

> **Laboratorio interactivo: Biyección continua que no es homeomorfismo: enrolla [0, 2π) sobre el círculo con t ↦ (cos t, sen t) y mira la vecindad de 0 cuya imagen no es abierta; usa el compacto [0, 2π] con los extremos pegados y mira que el problema desaparece**
>
> Elige el dominio, mueve el radio $\varepsilon$ de la vecindad de $0$ y el índice $k$ de la sucesión $t_k=2\pi-1/k$. La página dibuja la vecindad en el dominio, su imagen en el círculo y los puntos $t_k$ con sus imágenes. Sin pegar, la imagen de la vecindad no contiene ningún arco abierto alrededor de $(1,0)$; pegando, sí.
>
> Sube k: tₖ se acerca a 2π en el dominio, y su imagen se acerca a (1, 0) en el círculo. Sin pegar, 2π no está en el dominio y la sucesión no tiene a dónde converger.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/08-compacidad.html#08-lab-4

El mismo teorema da, gratis, que el toro como cociente del cuadrado es homeomorfo a la rosquilla de $\mathbb R^3$ del [cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html): la parametrización pasa al cociente como biyección continua de un compacto en el Hausdorff $\mathbb R^3$. Y dice que una topología compacta de Hausdorff no se puede achicar sin perder Hausdorff ni agrandar sin perder la compacidad (ejercicio 8.8).

## El lema del tubo y el producto de dos compactos

**Lema 8.15** (lema del tubo). Sea $Y$ compacto, $x_0\in X$ y $N$ un abierto de $X\times Y$ que contiene a la fibra $\{x_0\}\times Y$. Existe un abierto $W\ni x_0$ de $X$ con $W\times Y\subseteq N$.

La idea: cada punto de la fibra tiene una caja dentro de $N$; la fibra es compacta, así que bastan finitas cajas, y la intersección de sus anchos sigue siendo un abierto.

**Demostración · [Lema 8.15](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-tubo).** Para cada $y\in Y$, $(x_0,y)\in N$, y por la definición de la topología producto ([cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html)) hay abiertos $U_y\ni x_0$ y $V_y\ni y$ con $U_y\times V_y\subseteq N$. Los $V_y$ cubren $Y$, que es compacto: bastan $V_{y_1},\dots,V_{y_n}$. Sea $W=U_{y_1}\cap\cdots\cap U_{y_n}$, abierto y con $x_0\in W$. Si $(x,y)\in W\times Y$, entonces $y\in V_{y_j}$ para algún $j$ y $x\in U_{y_j}$, así que $(x,y)\in U_{y_j}\times V_{y_j}\subseteq N$. $\blacksquare$

∎

Sin compacidad falla: $N=\{(x,y):|xy|<1\}$ es abierto en $\mathbb R\times\mathbb R$ y contiene a $\{0\}\times\mathbb R$, pero ningún $(-w,w)\times\mathbb R$ cabe en $N$, porque el punto $(w/2,\,4/w)$ queda fuera.

*Diagrama: **El lema del tubo, con y sin compacidad.** A la izquierda, $X\times K$ con $K$ un segmento: la fibra $\{x_0\}\times K$ en naranja, el abierto $N$ como una mancha azul que la rodea, cuatro cajas verdes que cubren la fibra dentro de $N$ y el tubo $W\times K$ punteado, del ancho de la caja más angosta. A la derecha, $\mathbb R\times\mathbb R$ con $N=\{|xy|<1\}$ entre las ramas de las hipérbolas: la región se angosta al subir y bajar, y ningún tubo vertical cabe.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/08-compacidad.html#08-diagrama-7))

> **Laboratorio interactivo: El lema del tubo: un abierto que contiene a una fibra {x} × K y el tubo que cabe dentro**
>
> Elige el abierto $N$, el factor vertical ($K=[-1,1]$, compacto, o la recta entera hasta la altura que elijas) y la posición $x_0$ de la fibra. Mueve la cantidad de cajas del cubrimiento: cada caja verde es tan ancha como permite $N$ en su tramo, y el tubo punteado es tan ancho como la más angosta. Con $K$ compacto el ancho del tubo es positivo; con la recta entera, al subir la altura el ancho se va a cero.
>
> Con ℝ y N = {|x·y| < 1}, sube la altura: las cajas de arriba y de abajo se angostan sin fin y el ancho del tubo se va a cero. Con el N ondulado, en cambio, el tubo existe aunque ℝ no sea compacto: el lema da una condición suficiente, no necesaria.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/08-compacidad.html#08-lab-2

**Teorema 8.16** (producto de dos compactos). Si $X$ e $Y$ son compactos, $X\times Y$ es compacto.

**Demostración · [Teorema 8.16](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-producto).** Sea $\mathcal A$ un cubrimiento abierto de $X\times Y$. Para cada $x\in X$, la fibra $\{x\}\times Y$ es homeomorfa a $Y$, luego compacta, y finitos $A_1,\dots,A_m\in\mathcal A$ la cubren. Su unión $N_x$ es un abierto que contiene a la fibra, y el [Lema 8.15](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-tubo) da un abierto $W_x\ni x$ con $W_x\times Y\subseteq N_x$: el tubo se cubre con finitos elementos de $\mathcal A$. Los $W_x$ cubren $X$, que es compacto: bastan $W_{x_1},\dots,W_{x_k}$. Entonces $X\times Y=\bigcup_jW_{x_j}\times Y$ se cubre con finitos elementos de $\mathcal A$ por cada $j$, en total finitos. $\blacksquare$

∎

Por inducción, todo producto finito de compactos es compacto. Así $[0,1]^n$ es compacto partiendo solo del caso de la recta, y el toro $S^1\times S^1$ también.

## El teorema de Tijonov: el enunciado general y por qué necesita el axioma de elección

**Teorema 8.17** (Tijonov). Si cada $X_\alpha$ es compacto, el producto $\prod_\alpha X_\alpha$, con la topología producto, es compacto.

Para finitos factores ya está demostrado. Con infinitos, la inducción no llega, y la prueba usa el lema de Zorn ([Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/12-axioma-de-eleccion.html)). La idea, con la PIF y sin todos los detalles:

1. Sea $\mathcal A$ una familia de subconjuntos del producto con la PIF. Por Zorn, $\mathcal A$ está dentro de una familia $\mathcal D$ **maximal** con la PIF. La maximalidad da dos cosas: la intersección de finitos elementos de $\mathcal D$ está en $\mathcal D$, y un conjunto que corta a todos los de $\mathcal D$ también está en $\mathcal D$.
2. Para cada $\alpha$, las clausuras $\overline{\pi_\alpha(D)}$, $D\in\mathcal D$, son cerrados de $X_\alpha$ con la PIF. Como $X_\alpha$ es compacto, su intersección no es vacía, y se **elige** un $x_\alpha$ en ella. Elegir uno por cada $\alpha$, a la vez, es usar el axioma de elección otra vez.
3. Sea $x=(x_\alpha)$. Si $U$ es abierto en $X_\beta$ y $x_\beta\in U$, el subbásico $\pi_\beta^{-1}(U)$ corta a todos los $D\in\mathcal D$, y por la maximalidad está en $\mathcal D$; los básicos, intersecciones finitas de subbásicos, también. Luego todo abierto básico que contiene a $x$ corta a todo $D$: $x\in\overline D$ para todo $D\in\mathcal D$. Si $\mathcal A$ era de cerrados, $x\in\bigcap\mathcal A$, y el [Teorema 8.5](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-pif) da la compacidad.

**Observación 8.18** (Tijonov implica el axioma de elección). En 1950, John L. Kelley probó que el teorema de Tijonov, para espacios cualesquiera, implica el axioma de elección. Sean $X_\alpha$ conjuntos no vacíos. A cada uno se le añade un punto $\infty_\alpha$ y se le da a $Y_\alpha=X_\alpha\cup\{\infty_\alpha\}$ la topología $\{\varnothing,\{\infty_\alpha\},Y_\alpha\}$: es compacto por tener finitos abiertos, y $X_\alpha$ es cerrado. Los cerrados $F_\alpha=\pi_\alpha^{-1}(X_\alpha)$ del producto tienen la PIF: para finitos índices basta elegir finitos puntos, lo que no necesita el axioma, y poner $\infty$ en el resto. Si $\prod_\alpha Y_\alpha$ es compacto, $\bigcap_\alpha F_\alpha\neq\varnothing$, y un punto de esa intersección es una función de elección. Para factores de Hausdorff, Tijonov equivale a un principio más débil, el lema del ultrafiltro.

*Diagrama: **El mapa de Tijonov.** Arriba, «finitos factores»: lema del tubo más inducción, sin axioma de elección; de ahí salen $[0,1]^n$ y el toro. Abajo, «infinitos factores»: Zorn para una familia maximal con la PIF y una elección por coordenada; de ahí sale $[0,1]^{\mathbb N}$, el cubo de Hilbert. Una flecha de vuelta, «Kelley, 1950», va de Tijonov al axioma de elección. Al costado, dos avisos: con factores de Hausdorff basta el lema del ultrafiltro, y con la topología de cajas el teorema es falso.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/08-compacidad.html#08-diagrama-8))

La topología importa: con cajas, $\{0,1\}^{\mathbb N}$ es discreto, porque cada punto $x$ es la caja $\prod_k\{x_k\}$, e infinito, así que no es compacto. Es la misma diferencia entre cajas y producto que mostró $\mathbb R^\omega$ en el [cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html).

## Compacidad local y la compactificación de Alexandroff: la esfera como el plano más un punto

**Definición 8.19** (localmente compacto). $X$ es **localmente compacto** (*locally compact*) en $x$ si hay un compacto $C$ que contiene una vecindad de $x$; es localmente compacto si lo es en cada punto.

$\mathbb R^n$ lo es (las bolas cerradas son compactas) aunque no sea compacto, y todo compacto lo es. Los discretos también. $\mathbb Q$ no: si un compacto $C$ contuviera una vecindad $\mathbb Q\cap(x-\varepsilon,x+\varepsilon)$, contendría también $\mathbb Q\cap[a,b]$ con $a<b$ irracionales de ese intervalo; ese conjunto es cerrado en $\mathbb Q$, luego compacto por la [Proposición 8.9](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-cerrado), y no lo es: si $r$ es un irracional entre $a$ y $b$, los abiertos $\{q:|q-r|>1/n\}$ lo cubren sin subcubrimiento finito, como en el [cap. 3](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html).

**Definición 8.20** (compactificación de Alexandroff). Sea $X$ un espacio y $\infty$ un punto que no está en $X$. La **compactificación por un punto** o **de Alexandroff** (*one-point compactification*) es $X^*=X\cup\{\infty\}$ con los abiertos de dos tipos: los abiertos de $X$, y los conjuntos $X^*\setminus C$ con $C\subseteq X$ compacto y cerrado.

**Teorema 8.21** (Alexandroff). (a) Los abiertos de $X^*$ forman una topología, y $X$ es un subespacio abierto de $X^*$. (b) $X^*$ es compacto. (c) $X^*$ es Hausdorff si y solo si $X$ es Hausdorff y localmente compacto. (d) Si $X$ no es compacto, $X$ es denso en $X^*$.

**Demostración · [Teorema 8.21](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-alexandroff-teo).** (a) $\varnothing$ es abierto de $X$ y $X^*=X^*\setminus\varnothing$. *Uniones*: una unión de abiertos de $X$ es abierta en $X$; una unión de conjuntos $X^*\setminus C_i$ es $X^*\setminus\bigcap_iC_i$, y $\bigcap_iC_i$ es cerrado dentro del compacto $C_{i_0}$, luego compacto; una unión mixta $U\cup(X^*\setminus C)$ es $X^*\setminus(C\setminus U)$, y $C\setminus U=C\cap(X\setminus U)$ es cerrado y está en $C$, luego compacto. *Intersecciones finitas*: $(X^*\setminus C_1)\cap(X^*\setminus C_2)=X^*\setminus(C_1\cup C_2)$, con $C_1\cup C_2$ compacto y cerrado, y $U\cap(X^*\setminus C)=U\cap(X\setminus C)$, abierto de $X$. Los abiertos de $X^*$ cortados con $X$ son los $U$ y los $X\setminus C$, abiertos de $X$: la topología relativa es la de $X$, y $X$ es abierto en $X^*$.

(b) Dado un cubrimiento abierto de $X^*$, algún abierto contiene a $\infty$ y es de la forma $X^*\setminus C$. El compacto $C$ se cubre con finitos de los demás.

(c) Si $X$ es Hausdorff y localmente compacto, dos puntos de $X$ se separan dentro de $X$. Para $x\in X$ e $\infty$: hay un compacto $C$ que contiene una vecindad abierta $U$ de $x$; $C$ es cerrado por el [Teorema 8.11](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-hausdorff-cerrado), y $U$ y $X^*\setminus C$ son abiertos disjuntos. Al revés, si $X^*$ es Hausdorff, su subespacio $X$ también, y para $x\in X$ hay abiertos disjuntos $U\ni x$ y $X^*\setminus C\ni\infty$; entonces $U\subseteq C$ y $X$ es localmente compacto en $x$.

(d) Una vecindad $X^*\setminus C$ de $\infty$ corta a $X$, porque $C\neq X$ cuando $X$ no es compacto. $\blacksquare$

∎

La **proyección estereográfica** (*stereographic projection*) desde el polo norte $N=(0,0,1)$ de la esfera $S^2$ lleva cada punto $p\neq N$ al punto donde la recta $Np$ corta el plano $z=0$:

$$
\sigma(x,y,z)=\frac{(x,y)}{1-z},\qquad \sigma^{-1}(u,v)=\frac{(2u,\ 2v,\ u^2+v^2-1)}{u^2+v^2+1}.\tag{8.1}
$$

El hemisferio sur va al disco unidad, el ecuador queda fijo y los puntos cercanos a $N$ van lejos del origen.

*Diagrama: **La proyección estereográfica en un corte.** Un círculo (la esfera vista de lado) y la recta horizontal del plano $z=0$ por su centro. Desde el polo norte $N$, tres rayos: uno corta la esfera en el hemisferio sur y llega al plano dentro del disco unidad; otro pasa por el ecuador, que queda fijo; el tercero corta la esfera cerca de $N$ y llega al plano muy lejos. El polo sur va al origen y $N$ va al punto que falta, $\infty$.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/08-compacidad.html#08-diagrama-9))

**Proposición 8.22** (la esfera es el plano más un punto). La función $\varphi:(\mathbb R^2)^*\to S^2$ dada por $\varphi=\sigma^{-1}$ en $\mathbb R^2$ y $\varphi(\infty)=N$ es un homeomorfismo.

**Demostración · [Proposición 8.22](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-esfera).** $\varphi$ es biyectiva porque $\sigma$ y $\sigma^{-1}$ son inversas entre $S^2\setminus\{N\}$ y $\mathbb R^2$. En $\mathbb R^2$, que es abierto en $(\mathbb R^2)^*$, es continua por estar dada por funciones racionales con denominador positivo. En $\infty$: una vecindad de $N$ en $S^2$ contiene un casquete $\{p\in S^2: z>1-\varepsilon\}$, y como la altura de $\sigma^{-1}(w)$ es $(|w|^2-1)/(|w|^2+1)$, la preimagen del casquete es $\{\infty\}\cup\{w:|w|>R\}$ para un $R$; es $(\mathbb R^2)^*\setminus B[0,R]$, abierto porque la bola cerrada es compacta y cerrada. Entonces $\varphi$ es una biyección continua del compacto $(\mathbb R^2)^*$ en el Hausdorff $S^2$, y el [Teorema 8.13](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-homeo) termina. $\blacksquare$

∎

Del mismo modo, $\mathbb R^*\cong S^1$. La esfera vista como $\mathbb C\cup\{\infty\}$ es la **esfera de Riemann** de [Variable compleja](https://aaramirez.github.io/mate-variable-compleja/temario.html). Las rectas del plano van a circunferencias de la esfera que pasan por $N$, el punto que se añadió.

> **Laboratorio interactivo: La proyección estereográfica: mueve un punto en el plano y mira dónde cae en la esfera, y qué le pasa al llevarlo al infinito**
>
> Mueve el ángulo y la distancia al origen del punto $w$ del plano (la distancia va de $0$ a $999$ en escala logarítmica) o pulsa «Llevar al infinito». La página dibuja el rayo desde $N$, el punto $\sigma^{-1}(w)$ de la esfera y, si lo pides, la imagen de la recta horizontal que pasa por $w$, una circunferencia por $N$. Arrastra sobre la figura o usa «Girar la vista» para mirarla desde otro ángulo.
>
> Arrastra sobre la figura para girar la vista (también con el dedo), o usa «Girar la vista». La distancia va en escala logarítmica: la mitad del deslizador ya es |w| ≈ 30.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/08-compacidad.html#08-lab-1

### Práctica (en la terminal): La cuadrícula del plano sobre la esfera

Vas a programar $\sigma$ y $\sigma^{-1}$, comprobar que son inversas y que cada recta de una cuadrícula va a una circunferencia de la esfera que pasa por el polo norte. Trabaja en la carpeta `topologia` del [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html), con el entorno activado:

```
# Windows
cd $HOME\topologia
.venv\Scripts\activate

# macOS y Linux
cd ~/topologia
source .venv/bin/activate
```

1. Guarda este programa como `estereografica.py` y ejecútalo con `python estereografica.py`.

```
"""Proyección estereográfica desde el polo norte N = (0, 0, 1) y su inversa; imagen de una cuadrícula en la esfera.

Uso: python estereografica.py
"""
import matplotlib.pyplot as plt
import numpy as np

def sigma(p):
    """De la esfera menos N al plano: (x, y, z) -> (x, y) / (1 - z)."""
    x, y, z = p
    return np.array([x / (1 - z), y / (1 - z)])

def sigma_inv(w):
    """Del plano a la esfera menos N: (u, v) -> (2u, 2v, u^2 + v^2 - 1) / (u^2 + v^2 + 1)."""
    u, v = w
    r2 = u**2 + v**2
    return np.array([2 * u, 2 * v, r2 - 1]) / (r2 + 1)

rng = np.random.default_rng(7)
w = rng.uniform(-50, 50, size=(2, 100000))
p = sigma_inv(w)
print(f"max | |p| - 1 |          = {np.max(np.abs(np.linalg.norm(p, axis=0) - 1)):.1e}")
print(f"max |sigma(sigma_inv(w)) - w| = {np.max(np.abs(sigma(p) - w)):.1e}")

# Cada recta del plano va a una circunferencia de la esfera que pasa por N:
# sus puntos están en un plano a x + b y + c z = d que contiene a N (c = d).
t = np.linspace(-200, 200, 4001)
rectas = {f"u = {k}": (np.full_like(t, k), t) for k in (-2, -1, 0, 1, 2)}
rectas.update({f"v = {k}": (t, np.full_like(t, k)) for k in (-2, -1, 0, 1, 2)})
for nombre, (u, v) in rectas.items():
    q = sigma_inv((u, v))
    A = np.column_stack([q.T, -np.ones(q.shape[1])])   # incógnitas a, b, c, d
    _, s, vt = np.linalg.svd(A)
    a, b, c, d = vt[-1] / max(vt[-1][:2], key=abs)    # escala: coeficiente 1 en x o en y
    a, b, c, d = (round(float(k), 3) + 0.0 for k in (a, b, c, d))
    print(f"recta {nombre:>6}: plano {a:+.3f} x {b:+.3f} y {c:+.3f} z = {d:+.3f}"
          f"   residuo {s[-1]:.1e}   pasa por N: {abs(c - d) < 1e-9}")

for R in (1, 10, 100, 1000):
    z = sigma_inv((R, 0))[2]
    print(f"el punto (R, 0) con R = {R:>4} cae a altura z = {z:.6f}")

fig = plt.figure(figsize=(6, 6))
ax = fig.add_subplot(projection="3d")
a, b = np.mgrid[0:2 * np.pi:60j, 0:np.pi:30j]
ax.plot_wireframe(np.cos(a) * np.sin(b), np.sin(a) * np.sin(b), np.cos(b), color="0.85", lw=0.5)
for nombre, (u, v) in rectas.items():
    q = sigma_inv((u, v))
    ax.plot(*q, lw=1.5, color="tab:blue" if nombre.startswith("u") else "tab:orange")
ax.scatter([0], [0], [1], color="red", s=40)
ax.set_box_aspect((1, 1, 1))
ax.set_title("La cuadrícula del plano sobre la esfera: todas pasan por N")
plt.savefig("estereografica.png", dpi=120)
plt.show()
```

2. Mira la salida y la figura `estereografica.png`. En esta máquina, la salida fue:

```
max | |p| - 1 |          = 2.2e-16
max |sigma(sigma_inv(w)) - w| = 1.6e-11
recta u = -2: plano +1.000 x +0.000 y -2.000 z = -2.000   residuo 1.8e-14   pasa por N: True
recta u = -1: plano +1.000 x +0.000 y -1.000 z = -1.000   residuo 1.0e-14   pasa por N: True
recta  u = 0: plano +1.000 x +0.000 y +0.000 z = +0.000   residuo 0.0e+00   pasa por N: True
recta  u = 1: plano +1.000 x +0.000 y +1.000 z = +1.000   residuo 1.0e-14   pasa por N: True
recta  u = 2: plano +1.000 x +0.000 y +2.000 z = +2.000   residuo 1.8e-14   pasa por N: True
recta v = -2: plano +0.000 x +1.000 y -2.000 z = -2.000   residuo 3.1e-14   pasa por N: True
recta v = -1: plano +0.000 x +1.000 y -1.000 z = -1.000   residuo 3.1e-14   pasa por N: True
recta  v = 0: plano +0.000 x +1.000 y +0.000 z = +0.000   residuo 2.0e-16   pasa por N: True
recta  v = 1: plano +0.000 x +1.000 y +1.000 z = +1.000   residuo 3.1e-14   pasa por N: True
recta  v = 2: plano +0.000 x +1.000 y +2.000 z = +2.000   residuo 3.1e-14   pasa por N: True
el punto (R, 0) con R =    1 cae a altura z = 0.000000
el punto (R, 0) con R =   10 cae a altura z = 0.980198
el punto (R, 0) con R =  100 cae a altura z = 0.999800
el punto (R, 0) con R = 1000 cae a altura z = 0.999998
```

**Qué observar:** las dos primeras líneas confirman que $\sigma^{-1}$ cae en la esfera y que $\sigma$ la deshace, salvo el redondeo. Cada recta $u=k$ queda en el plano $x+kz=k$, y cada $v=k$ en $y+kz=k$: con $z=1$ y $x=y=0$ los dos se cumplen, así que todas las imágenes son circunferencias que pasan por $N$. En la figura, las diez circunferencias se juntan en el punto rojo. Las últimas líneas muestran que alejarse en el plano es acercarse a $N$: a distancia $1000$ la altura ya es $0{,}999998$. Ese punto al que todas las rectas llegan es el $\infty$ de la compactificación.

*Diagrama: **El zoológico frente a la compacidad.** Una tabla con columnas «compacto», «Hausdorff» y «localmente compacto», y una fila por espacio: Sierpinski (sí, no, sí), la cofinita de $\mathbb R$ (sí, no, sí), $[0,1]$ en $\mathbb R_\ell$ (no, sí, no), el toro y sus parientes (sí, sí, sí), el seno del topólogo (sí, sí, sí), $\mathbb Q\cap[0,1]$ (no, sí, no), un discreto infinito (no, sí, sí) y $\mathbb R^2$ (no, sí, sí), con la nota «$(\mathbb R^2)^*\cong S^2$». Las dos primeras filas son compactas sin ser Hausdorff, y en ellas un compacto puede no ser cerrado.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/08-compacidad.html#08-diagrama-10))

**Observación 8.23** (Zoológico de espacios: el seno del topólogo vuelve (cap. 7)). Ilustra que la compacidad no da conexidad por caminos ni conexidad local. El seno del topólogo es cerrado en $\mathbb R^2$ (contiene la clausura de la gráfica, que es la gráfica más el segmento $L$) y acotado, así que es compacto por Heine-Borel. Es un compacto conexo que no es conexo por caminos.

> **En la práctica.** **Compacidad en el cómputo.** La compacidad es la promesa que hay detrás de los optimizadores con cotas: `scipy.optimize.minimize` con `bounds` busca en una caja $[a_1,b_1]\times\cdots\times[a_n,b_n]$, compacta por el producto de compactos, donde una función continua alcanza su mínimo. La proyección estereográfica vive en la cartografía (el sistema UPS, *Universal Polar Stereographic*, dibuja las regiones polares con ella porque conserva los ángulos), en las lentes de ojo de pez que la usan como modelo de proyección y en las fotos de «pequeño planeta». La compactificación por un punto es la esfera de Riemann de la variable compleja, donde las transformaciones de Möbius son biyecciones de la esfera. En lógica, el **teorema de compacidad** (si cada parte finita de un conjunto de fórmulas es satisfacible, el conjunto entero lo es) se demuestra con Tijonov sobre $\{0,1\}^{\text{variables}}$. En Lean, mathlib tiene `IsCompact`, `IsCompact.image`, `IsClosed.isCompact`, `IsCompact.isClosed`, `generalized_tube_lemma`, `isCompact_univ_pi` (Tijonov), `Continuous.homeoOfEquivCompactToT2` (el teorema de la biyección) y `OnePoint` (la compactificación de Alexandroff).

## Ejercicios

**Ejercicio 8.1** ★☆☆. Decide cuáles son compactos y di qué resultado usas: $\mathbb Z$ con la discreta, cualquier subconjunto de $\mathbb R$ con la cofinita, $S^2$, la banda de Möbius y $[0,1]$ en $\mathbb R_\ell$.

**Pista.** Revisa los ejemplos y el zoológico de la primera sección.

**Solución.** $\mathbb Z$ discreto: no, los puntos son un cubrimiento sin subcubrimiento finito. En la cofinita, todo subconjunto es compacto. $S^2$: sí, cerrado y acotado en $\mathbb R^3$. La banda de Möbius: sí, cociente del cuadrado. $[0,1]$ en $\mathbb R_\ell$: no, por el cubrimiento $\{[1,2)\}\cup\{[0,1-1/n)\}$.

**Ejercicio 8.2** ★☆☆. Demuestra que la unión de finitos compactos es compacta y que, en un Hausdorff, la intersección de cualquier familia de compactos es compacta.

**Pista.** Para la intersección, usa que los compactos de un Hausdorff son cerrados.

**Solución.** Si $K_1,\dots,K_n$ son compactos y una familia de abiertos cubre su unión, cubre a cada $K_j$ y finitos bastan para cada uno: en total, finitos. En un Hausdorff, cada $K_\alpha$ es cerrado, así que $\bigcap_\alpha K_\alpha$ es cerrado y está dentro del compacto $K_{\alpha_0}$: es compacto por la [Proposición 8.9](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-cerrado).

**Ejercicio 8.3** ★★☆. Demuestra que en un compacto todo subconjunto infinito tiene un punto de acumulación.

**Pista.** Si $A$ no tuviera puntos de acumulación, cada punto de $X$ tendría una vecindad con a lo sumo un punto de $A$.

**Solución.** Si $A$ no tiene puntos de acumulación, cada $x\in X$ tiene una vecindad abierta $U_x$ con $U_x\cap A\subseteq\{x\}$. Finitas $U_{x_1},\dots,U_{x_n}$ cubren $X$, y entonces $A\subseteq\{x_1,\dots,x_n\}$ es finito.

**Ejercicio 8.4** ★★☆. Demuestra que la compactificación por un punto de $\mathbb N$ (discreto) es homeomorfa a $\{0\}\cup\{1/n:n\ge1\}\subseteq\mathbb R$.

**Pista.** Manda $n$ a $1/n$ e $\infty$ a $0$, y usa el [Teorema 8.13](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-homeo).

**Solución.** $K=\{0\}\cup\{1/n\}$ es compacto (cerrado y acotado) y Hausdorff. La función $\varphi:K\to\mathbb N^*$ con $\varphi(1/n)=n$ y $\varphi(0)=\infty$ es biyectiva. Es continua: cada $\{n\}$ es abierto en $\mathbb N^*$ y su preimagen $\{1/n\}$ es abierta en $K$; un abierto que contiene a $\infty$ es $\mathbb N^*\setminus C$ con $C$ finito (los compactos de un discreto son los finitos), y su preimagen es $K$ menos finitos puntos $1/n$, abierta en $K$. Por el [Teorema 8.13](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-homeo), $\varphi$ es homeomorfismo.

**Ejercicio 8.5** ★★☆. Demuestra que $\mathbb R^*$ es homeomorfo a $S^1$.

**Pista.** Usa la proyección estereográfica del círculo desde $(0,1)$ y copia la [Proposición 8.22](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-esfera).

**Solución.** $\sigma^{-1}(u)=(2u,\,u^2-1)/(u^2+1)$ es una biyección continua de $\mathbb R$ en $S^1\setminus\{(0,1)\}$. Extendida con $\infty\mapsto(0,1)$, es continua en $\infty$, porque la preimagen de un arco $\{y>1-\varepsilon\}$ es $\{\infty\}\cup\{|u|>R\}$, el complemento del compacto $[-R,R]$. Es una biyección continua del compacto $\mathbb R^*$ en el Hausdorff $S^1$.

**Ejercicio 8.6** ★★☆. Sea $f:X\to Y$ continua, con $X$ compacto e $Y$ Hausdorff. Demuestra que $f$ es cerrada y que, si es sobreyectiva, $Y$ tiene la topología cociente de $f$.

**Pista.** La primera parte es la demostración del [Teorema 8.13](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-homeo). Para la segunda, compara un $V$ con $f^{-1}(V)$ abierto.

**Solución.** Un cerrado de $X$ es compacto, su imagen es compacta y, en $Y$ Hausdorff, cerrada. Si $f$ es sobreyectiva y $f^{-1}(V)$ es abierto, su complemento $f^{-1}(Y\setminus V)$ es cerrado, y su imagen, que es $Y\setminus V$ por la sobreyectividad, es cerrada: $V$ es abierto. Así los abiertos de $Y$ son exactamente los de preimagen abierta.

**Ejercicio 8.7** ★★★. Demuestra que si $Y$ es compacto, la proyección $\pi_1:X\times Y\to X$ es cerrada. Muestra que falla con $Y=\mathbb R$.

**Pista.** Si $x_0\notin\pi_1(F)$, la fibra $\{x_0\}\times Y$ está en el abierto $(X\times Y)\setminus F$. Para el contraejemplo, la hipérbola.

**Solución.** Sea $F$ cerrado y $x_0\notin\pi_1(F)$. Entonces $\{x_0\}\times Y\subseteq N=(X\times Y)\setminus F$, abierto, y el [Lema 8.15](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-tubo) da $W\ni x_0$ con $W\times Y\subseteq N$: $W$ no corta a $\pi_1(F)$, que es cerrado. Con $Y=\mathbb R$, $F=\{xy=1\}$ es cerrado y $\pi_1(F)=\mathbb R\setminus\{0\}$ no lo es.

**Ejercicio 8.8** ★★★. Sea $(X,\mathcal T)$ compacto y Hausdorff. Demuestra que si $\mathcal T'\subsetneq\mathcal T$, entonces $(X,\mathcal T')$ no es Hausdorff, y que si $\mathcal T'\supsetneq\mathcal T$, entonces $(X,\mathcal T')$ no es compacto.

**Pista.** Aplica el [Teorema 8.13](https://aaramirez.github.io/mate-topologia/08-compacidad.html#top08-homeo) a la identidad.

**Solución.** Si $\mathcal T'\subseteq\mathcal T$ y $(X,\mathcal T')$ es Hausdorff, la identidad $(X,\mathcal T)\to(X,\mathcal T')$ es continua y biyectiva, de un compacto en un Hausdorff: es homeomorfismo, y $\mathcal T'=\mathcal T$. Si $\mathcal T'\supseteq\mathcal T$ y $(X,\mathcal T')$ es compacto, la identidad $(X,\mathcal T')\to(X,\mathcal T)$ es continua y biyectiva de un compacto en un Hausdorff, y otra vez $\mathcal T'=\mathcal T$.

## Con la IA

### Prompt para la IA: Ponme a prueba con compactos

```
Dame un espacio (del plano, de la recta con alguna topología del zoológico, o un producto o cociente) y pregúntame si es compacto, Hausdorff y localmente compacto. Si digo que es compacto, pídeme qué teorema uso; si digo que no, pídeme el cubrimiento sin subcubrimiento finito o la familia de cerrados con la PIF y la intersección vacía.
```

### Prompt para la IA: Revisa mi uso del lema del tubo

```
Te voy a pasar una demostración que usa el lema del tubo o el teorema de la biyección continua de un compacto en un Hausdorff. Revisa que cada hipótesis (compacidad de la fibra, Hausdorff del codominio, continuidad) aparezca donde se usa y señala la primera que falte, sin darme la demostración completa.
```

## La idea clave

Sin distancias, compacto quiere decir que todo cubrimiento abierto tiene un subcubrimiento finito, o, con complementos, que toda familia de cerrados con la PIF tiene intersección no vacía. La imagen continua de un compacto es compacta, un cerrado en un compacto es compacto y, si el espacio es Hausdorff, un compacto es cerrado; de ahí sale que un compacto Hausdorff es normal y que una biyección continua de un compacto en un Hausdorff es un homeomorfismo. El lema del tubo da el producto de dos compactos, Tijonov el de cualquier familia a cambio del axioma de elección, y Alexandroff compactifica un espacio localmente compacto con un punto, como el plano en la esfera. **Compacto en Hausdorff es la combinación que hace todo fácil: cerrado, normal y con inversas continuas gratis.**

## Pruébate

### Pruébate

- **¿Qué familia de cerrados muestra que $(0,1)$ no es compacto?**
  Respuesta: Los $(0,1/n]$: son cerrados en $(0,1)$, tienen la PIF y su intersección es vacía.
- **¿Por qué $[0,1]$ no es compacto en la recta de Sorgenfrey?**
  Respuesta: Porque $\{[1,2)\}\cup\{[0,1-1/n)\}$ es un cubrimiento abierto de $\mathbb R_\ell$ sin subcubrimiento finito.
- **¿En qué espacio un compacto puede no ser cerrado?**
  Respuesta: En uno que no sea Hausdorff, como la cofinita de $\mathbb R$, donde $[0,1]$ es compacto y no es cerrado.
- **¿Por qué $t\mapsto(\cos t,\operatorname{sen}t)$ de $[0,2\pi)$ en $S^1$ no es un homeomorfismo?**
  Respuesta: Porque la imagen del abierto $[0,1)$ no es abierta en $S^1$; el teorema no aplica porque $[0,2\pi)$ no es compacto.
- **¿Qué parte de la prueba de Tijonov usa el axioma de elección?**
  Respuesta: El lema de Zorn para la familia maximal con la PIF y la elección de un punto en cada coordenada.
- **¿Qué punto de la esfera corresponde al $\infty$ de $(\mathbb R^2)^*$?**
  Respuesta: El polo norte $N$, desde donde se proyecta.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué el producto $[0,1]^{[0,1]}$ es compacto pero no secuencialmente compacto?
   Pista: busca «compact not sequentially compact product of intervals».
2. ¿Qué es la compactificación de Stone-Čech y en qué se diferencia de la de Alexandroff?
   Pista: busca «Stone–Čech compactification βN».
3. ¿Qué es el lema de la subbase de Alexander y cómo simplifica la prueba de Tijonov?
   Pista: busca «Alexander subbase theorem Tychonoff».
4. ¿Por qué la proyección estereográfica conserva los ángulos (es conforme) y no las áreas?
   Pista: busca «stereographic projection conformal proof».
5. ¿Qué dice el teorema de compacidad de la lógica de primer orden y por qué se llama así?
   Pista: busca «compactness theorem first-order logic Tychonoff».

## Para saber más

### Para saber más

- [Compact space](https://en.wikipedia.org/wiki/Compact_space) · las definiciones equivalentes, la PIF y ejemplos en espacios generales, en inglés
- [Tychonoff's theorem](https://en.wikipedia.org/wiki/Tychonoff%27s_theorem) · el teorema, sus demostraciones y su equivalencia con el axioma de elección, en inglés
- [Tube lemma](https://en.wikipedia.org/wiki/Tube_lemma) · el lema del tubo y su versión generalizada, en inglés
- [Alexandroff extension](https://en.wikipedia.org/wiki/Alexandroff_extension) · la compactificación por un punto, en inglés
- [Stereographic projection](https://en.wikipedia.org/wiki/Stereographic_projection) · la proyección, sus propiedades y sus usos en cartografía y fotografía, en inglés
- [Andrey Tikhonov en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Tikhonov/) · biografía del autor del teorema del producto, en inglés
- [mathlib: Topology.Compactness.Compact](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Topology/Compactness/Compact.html) · compactos, el lema del tubo y Tijonov en el asistente de demostración Lean, en inglés

---

# Grupos topológicos

*Girar un plato 30° y después 50° es lo mismo que girarlo 80°: las rotaciones del plano se componen como se suman los ángulos, y una rotación apenas distinta de otra está cerca de ella. Cuando un grupo tiene además una topología en la que operar es continuo, cada punto se ve igual que el neutro, y lo que pasa cerca del neutro pasa en todas partes. Este capítulo define los grupos topológicos con sus ejemplos centrales, la recta, el círculo y los grupos de matrices GL(n, ℝ), O(n) y SO(n); demuestra que un subgrupo abierto es cerrado, que la componente del neutro es un subgrupo normal, que O(n) es compacto con dos componentes y SO(n) conexo, y que el cociente por un subgrupo cerrado es de Hausdorff. El círculo vuelve al zoológico como el grupo ℝ/ℤ.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html.

El material de Matemática está en proceso de curado: puede tener errores.

Los capítulos anteriores estudiaron espacios sin más estructura que sus abiertos. Muchos de los espacios que importan, sin embargo, traen también una operación: se pueden sumar números, multiplicar puntos del círculo como números complejos y componer matrices. Si la operación respeta la topología, las dos estructuras se ayudan: la del grupo mueve cualquier punto a cualquier otro con un homeomorfismo, y la topológica da compacidad y conexidad a los grupos. El capítulo usa la conexidad del [cap. 7](https://aaramirez.github.io/mate-topologia/07-conexidad.html) y la compacidad del [cap. 8](https://aaramirez.github.io/mate-topologia/08-compacidad.html).

## Lo mínimo de grupos para este capítulo

> **Imagínalo así.** Las rotaciones de un plato sobre la mesa forman un club con tres reglas: dos rotaciones seguidas son otra rotación, no girar nada es una rotación (la que no cambia nada), y toda rotación se deshace con otra, la que gira lo mismo en sentido contrario. Eso es un grupo. Lo topológico es que el club también sabe qué rotaciones están cerca unas de otras.

La teoría de grupos está en [Álgebra abstracta](https://aaramirez.github.io/mate-algebra/01-grupos.html). Aquí basta con esto.

**Definición 9.1** (grupo, subgrupo y clases laterales). Un **grupo** (*group*) es un conjunto $G$ con una operación asociativa $(x,y)\mapsto xy$, un **neutro** $e$ con $ex=xe=x$ y, para cada $x$, un **inverso** $x^{-1}$ con $xx^{-1}=x^{-1}x=e$. Un **subgrupo** (*subgroup*) $H\subseteq G$ contiene a $e$ y es cerrado bajo productos e inversos. Para $g\in G$, la **clase lateral** (*coset*) izquierda es $gH=\{gh:\ h\in H\}$; las clases laterales forman una partición de $G$, y el conjunto de clases es $G/H$. El subgrupo $H$ es **normal** (*normal subgroup*) si $gHg^{-1}=H$ para todo $g$; entonces $G/H$ es un grupo con $(gH)(kH)=gkH$.

Un **homomorfismo** (*homomorphism*) es una función $\varphi:G\to K$ con $\varphi(xy)=\varphi(x)\varphi(y)$; su núcleo $\varphi^{-1}(e)$ es un subgrupo normal ([Álgebra abstracta, cap. 3](https://aaramirez.github.io/mate-algebra/03-homomorfismos.html)). El cociente $G/H$ y el teorema de Lagrange están en su [cap. 2](https://aaramirez.github.io/mate-algebra/02-lagrange-y-cocientes.html). Cuando el grupo es conmutativo se escribe con $+$ y neutro $0$: $(\mathbb R,+)$, $(\mathbb Z,+)$, y la clase lateral de $x$ es $x+H$.

**Ejemplo 9.2** (los grupos del capítulo). $(\mathbb R,+)$ y $(\mathbb R^n,+)$; $(\mathbb R^\ast,\cdot)$, los reales no nulos con el producto; el círculo $S^1=\{z\in\mathbb C:\ |z|=1\}$ con el producto de complejos; $GL(n,\mathbb R)$, las matrices invertibles; $O(n)=\{A:\ A^{\mathsf T}A=I\}$ y $SO(n)=\{A\in O(n):\ \det A=1\}$. El determinante es un homomorfismo, $\det(AB)=\det A\det B$ ([Álgebra lineal, cap. 4](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html)).

*Diagrama: **Un grupo topológico tiene dos estructuras que se respetan.** A la izquierda, la caja «grupo» con producto, neutro e inverso; a la derecha, la caja «espacio topológico» con sus abiertos. En el centro, la caja «grupo topológico», a la que llegan dos flechas: «el producto $G\times G\to G$ es continuo» y «la inversión $G\to G$ es continua». Debajo, las tres consecuencias que el capítulo demuestra: las traslaciones son homeomorfismos, un subgrupo abierto es cerrado y la componente del neutro es un subgrupo normal.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#09-diagrama-1))

## Definición y ejemplos: la recta, el círculo y los grupos de matrices

**Definición 9.3** (grupo topológico). Un **grupo topológico** (*topological group*) es un grupo $G$ con una topología en la que el producto $m:G\times G\to G$, $m(x,y)=xy$, y la inversión $i:G\to G$, $i(x)=x^{-1}$, son continuos. En $G\times G$ se usa la topología producto del [cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html).

Algunos libros piden además que los puntos sean cerrados; aquí no, y se dice cuando hace falta.

**Ejemplo 9.4** ((ℝ, +) y (ℝⁿ, +)). La suma $(x,y)\mapsto x+y$ y el opuesto $x\mapsto-x$ son continuos: la suma de funciones continuas es continua ([cap. 2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html)). Lo mismo en $\mathbb R^n$, coordenada a coordenada. En $(\mathbb R^\ast,\cdot)$, el producto es continuo y $x\mapsto1/x$ también, porque $x\neq0$.

**Ejemplo 9.5** (el círculo S¹). Con $z=x+iy$ identificado con $(x,y)\in\mathbb R^2$, el producto de dos puntos de $S^1$ es $(x,y)(x',y')=(xx'-yy',\ xy'+yx')$, un polinomio en las coordenadas, y el inverso es el conjugado $(x,-y)$. Los dos son continuos, y la topología de $S^1$ es la relativa de $\mathbb R^2$. Escrito con ángulos, $e^{i\alpha}e^{i\beta}=e^{i(\alpha+\beta)}$: multiplicar puntos del círculo es sumar sus ángulos.

El punto $e^{i\alpha}$ también es la rotación del plano en el ángulo $\alpha$, con matriz

$$
R(\alpha)=\begin{pmatrix}\cos\alpha&-\operatorname{sen}\alpha\\ \operatorname{sen}\alpha&\cos\alpha\end{pmatrix},\qquad R(\alpha)R(\beta)=R(\alpha+\beta).\tag{9.1}
$$

La función $e^{i\alpha}\mapsto R(\alpha)$ es un homomorfismo biyectivo y continuo de $S^1$ en $SO(2)$; como $S^1$ es compacto y $SO(2)$ es de Hausdorff, el teorema de las biyecciones continuas del [cap. 8](https://aaramirez.github.io/mate-topologia/08-compacidad.html) dice que es un homeomorfismo. El círculo y las rotaciones del plano son el mismo grupo topológico.

**Observación 9.6** (Zoológico de espacios: el círculo S¹ vuelve). El círculo $S^1$, que entró en el [cap. 4](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html), vuelve como el grupo de las rotaciones del plano. Esta visita ilustra la hipótesis «el espacio tiene una operación continua»: con ella, todos los puntos de $S^1$ son iguales, porque la rotación $z\mapsto gz$ lleva $1$ a $g$ con un homeomorfismo. En la última sección vuelve otra vez, como el cociente $\mathbb R/\mathbb Z$.

> **Laboratorio interactivo: Rotaciones del plano como puntos del círculo: compón dos y mira cómo se suman los ángulos**
>
> Mueve los ángulos $\alpha$ y $\beta$. A la izquierda, los puntos $e^{i\alpha}$, $e^{i\beta}$ y su producto en el círculo; a la derecha, una figura girada primero por $R(\alpha)$ y después por $R(\beta)$. La lectura muestra la matriz $R(\beta)R(\alpha)$, que siempre es $R(\alpha+\beta)$, con el ángulo reducido a $[0°,360°)$. El botón «Cambiar el orden» compone al revés: el resultado no cambia, porque $SO(2)$ es conmutativo.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#09-lab-1

**Ejemplo 9.7** (GL(n, ℝ), O(n) y SO(n)). Una matriz $n\times n$ es un punto de $\mathbb R^{n^2}$, y $GL(n,\mathbb R)$ lleva la topología relativa. El determinante es un polinomio en las entradas, así que es continuo, y $GL(n,\mathbb R)=\det^{-1}(\mathbb R\setminus\{0\})$ es abierto en $\mathbb R^{n^2}$. Cada entrada de $AB$ es $\sum_kA_{ik}B_{kj}$, un polinomio: el producto es continuo. La inversa es $A^{-1}=\frac1{\det A}\operatorname{adj}A$, con la adjunta formada por determinantes de submatrices: cada entrada es un polinomio dividido entre $\det A\neq0$, y la inversión es continua. Los subgrupos $O(n)$ y $SO(n)$, con la topología relativa, son grupos topológicos por el [Proposición 9.8](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-subgrupo-topologico).

**Proposición 9.8** (subgrupos y productos). Si $G$ es un grupo topológico y $H$ un subgrupo, $H$ con la topología relativa es un grupo topológico. Si $G$ y $K$ son grupos topológicos, $G\times K$ con la topología producto y el producto coordenada a coordenada también lo es.

**Demostración · [Proposición 9.8](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-subgrupo-topologico).** La restricción de una función continua a un subespacio es continua, con la topología relativa ([cap. 4](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html)), y la topología relativa de $H\times H$ en $G\times G$ es la producto de las relativas. Así $m|_{H\times H}$ e $i|_H$ son continuas, y caen en $H$ porque $H$ es subgrupo. En $G\times K$, el producto $((g,k),(g',k'))\mapsto(gg',kk')$ tiene como coordenadas $m_G\circ(\pi_1,\pi_3)$ y $m_K\circ(\pi_2,\pi_4)$, composiciones de continuas; por la propiedad universal del producto ([cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html)), una función a un producto es continua si sus coordenadas lo son. Lo mismo con la inversión. $\blacksquare$

∎

**Observación 9.9** (Zoológico de espacios: el toro vuelve como S¹ × S¹). El toro del [cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html), el cuadrado con los lados opuestos pegados, es homeomorfo a $S^1\times S^1$, y por el [Proposición 9.8](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-subgrupo-topologico) es un grupo topológico: sumar dos puntos del cuadrado coordenada a coordenada, módulo 1, es multiplicar en $S^1\times S^1$. Esta visita ilustra la hipótesis «el pegado es compatible con una operación». La botella de Klein y el plano proyectivo, también compactos, no admiten ninguna estructura de grupo topológico; una razón está entre las preguntas para investigar.

El determinante separa a $GL(n,\mathbb R)$ en dos mitades, las matrices con $\det>0$ y las de $\det<0$. Como $\det$ es continuo y sus valores en $GL(n,\mathbb R)$ no incluyen al $0$, un camino continuo de matrices invertibles no puede cambiar de signo de determinante: lo prohíbe el valor intermedio del [cap. 7](https://aaramirez.github.io/mate-topologia/07-conexidad.html).

> **Laboratorio interactivo: GL(2, ℝ) partido en dos por el signo del determinante: mueve una matriz y mira que no puedes cruzar de un lado al otro sin pasar por det = 0**
>
> Mueve las entradas $a$, $b$, $c$, $d$ de la matriz $A$ y mira la imagen del cuadrado unidad: un paralelogramo que conserva la orientación si $\det A>0$ y la invierte si $\det A<0$. Elige un destino $B$ y recorre con $t$ el segmento $(1-t)A+tB$. La gráfica de abajo es $\det\big((1-t)A+tB\big)$: si $A$ y $B$ están en mitades distintas, la curva cruza el cero, y en ese instante el paralelogramo se aplasta en un segmento: la matriz dejó de ser invertible.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#09-lab-2

*Diagrama: **Los grupos topológicos del capítulo.** Una tabla con una fila por grupo, $(\mathbb R,+)$, $(\mathbb Z,+)$, $(\mathbb R^\ast,\cdot)$, $S^1$, $S^1\times S^1$, $GL(n,\mathbb R)$, $O(n)$ y $SO(n)$, y columnas «conmutativo», «compacto», «conexo» y «componentes». Los compactos son $S^1$, el toro, $O(n)$ y $SO(n)$; los conexos, $\mathbb R$, $S^1$, el toro y $SO(n)$. $\mathbb R^\ast$, $GL(n,\mathbb R)$ y $O(n)$ tienen dos componentes, y $\mathbb Z$ tiene una por punto.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#09-diagrama-2))

## Las traslaciones son homeomorfismos: basta mirar cerca del neutro

> **Imagínalo así.** En una ciudad cuadriculada donde todas las esquinas son idénticas, el plano de las calles alrededor de tu casa sirve para cualquier otra esquina: basta trasladarlo. Un grupo topológico es así: la topología alrededor del neutro, trasladada, da la topología alrededor de cualquier punto.

**Proposición 9.10** (traslaciones). En un grupo topológico, para cada $g\in G$ la **traslación izquierda** (*left translation*) $L_g(x)=gx$, la derecha $R_g(x)=xg$ y la inversión son homeomorfismos de $G$ en sí mismo. En consecuencia, $U$ es abierto si y solo si $gU$ es abierto, y $U$ es una vecindad de $e$ si y solo si $gU$ es una vecindad de $g$.

**Demostración · [Proposición 9.10](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-traslaciones).** $L_g$ es la composición de $x\mapsto(g,x)$, continua de $G$ en $G\times G$ porque sus coordenadas (la constante $g$ y la identidad) lo son, con el producto $m$. Es biyectiva con inversa $L_{g^{-1}}$, continua por lo mismo. Así $L_g$ es un homeomorfismo; igual $R_g$. La inversión es continua y es su propia inversa. Un homeomorfismo lleva abiertos en abiertos, y $L_g(e)=g$. $\blacksquare$

∎

Un grupo topológico es, por eso, un **espacio homogéneo** (*homogeneous space*): la traslación $L_{yx^{-1}}$ es un homeomorfismo que lleva $x$ a $y$, y toda propiedad local del neutro la tienen todos los puntos. Así $[0,1)$ no admite ninguna estructura de grupo topológico: quitar el $0$ deja un conexo y quitar el $1/2$, no.

> **Laboratorio interactivo: Basta mirar cerca del neutro: dibuja una vecindad de la identidad en el círculo o en GL(2, ℝ) y mira cómo las traslaciones la llevan a una vecindad de cada punto del grupo**
>
> Elige el grupo y el tamaño $\varepsilon$ de la vecindad $U$ del neutro; arrastra el punto $g$ (o muévelo con el deslizador). En $S^1$, el arco $U$ alrededor de $1$ se traslada al arco $gU$ alrededor de $g$, del mismo largo. En $(0,\infty)$ con el producto, $U=(1/(1+\varepsilon),\ 1+\varepsilon)$ se traslada a $gU$, más largo cuanto mayor es $g$, pero sigue siendo un intervalo abierto alrededor de $g$. En $GL(2,\mathbb R)$, $U$ son las matrices a distancia menor que $\varepsilon$ de $I$, dibujadas por lo que le hacen al cuadrado unidad, y $gU$ son sus productos con $g$.
>
> En el círculo y en la semirrecta también puedes arrastrar el punto g sobre la figura.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#09-lab-3

*Diagrama: **La traslación $L_g$ lleva la vecindad del neutro a una vecindad de $g$.** A la izquierda, el círculo con un arco $U$ alrededor de $1$ y su traslado $gU$ alrededor de $g=e^{i\cdot 2}$: mismo largo. A la derecha, la semirrecta $(0,\infty)$ con el producto: $U=(0{,}8;\ 1{,}25)$ y $gU=(2{,}4;\ 3{,}75)$ para $g=3$, más largo en la métrica usual pero abierto. Una flecha curva rotulada $L_g$ une cada vecindad con su traslado.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#09-diagrama-3))

Primera consecuencia: un homomorfismo continuo en un punto es continuo en todos.

**Proposición 9.11** (continuidad en el neutro). Un homomorfismo $\varphi:G\to K$ entre grupos topológicos que es continuo en $e$ es continuo.

**Demostración · [Proposición 9.11](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-hom-continuo).** Sean $g\in G$ y $W$ una vecindad de $\varphi(g)$. Por la [Proposición 9.10](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-traslaciones), $\varphi(g)^{-1}W$ es una vecindad de $e_K=\varphi(e)$, y por la continuidad en $e$ hay una vecindad $U$ de $e$ con $\varphi(U)\subseteq\varphi(g)^{-1}W$. Entonces $gU$ es una vecindad de $g$ y $\varphi(gU)=\varphi(g)\varphi(U)\subseteq W$. $\blacksquare$

∎

Segunda: los productos de vecindades del neutro se achican tanto como se quiera.

**Lema 9.12** (vecindades simétricas). Si $U$ es una vecindad de $e$, existe una vecindad abierta $V$ de $e$ **simétrica** ($V^{-1}=V$) con $VV=\{vw:\ v,w\in V\}\subseteq U$.

**Demostración · [Lema 9.12](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-vv).** El producto $m$ es continuo en $(e,e)$ y $m(e,e)=e$, así que $m^{-1}(U)$ es una vecindad de $(e,e)$ en $G\times G$ y contiene un abierto básico $W_1\times W_2$ con $e\in W_1\cap W_2$. Sea $W=W_1\cap W_2$, abierto, y $V=W\cap W^{-1}$, abierto porque la inversión es un homeomorfismo. Entonces $e\in V$, $V^{-1}=V$ y $VV\subseteq W_1W_2\subseteq U$. $\blacksquare$

∎

Con el lema, la separación de puntos se decide en un solo punto: el neutro.

**Teorema 9.13** (T₁ basta para Hausdorff). En un grupo topológico son equivalentes: (a) $\{e\}$ es cerrado; (b) $G$ es T₁; (c) $G$ es de Hausdorff.

La idea: para separar $x$ de $y$ se toma una vecindad $V$ del neutro tan chica que $V^{-1}V$ no alcanza a $xy^{-1}$, y las traslaciones $Vx$ y $Vy$ no se tocan.

**Demostración · [Teorema 9.13](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-hausdorff).** (c) ⇒ (b) ⇒ (a) vale en todo espacio ([cap. 6](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html)). (a) ⇒ (b): $\{g\}=L_g(\{e\})$ es cerrado porque $L_g$ es un homeomorfismo. (b) ⇒ (c): sean $x\neq y$. Entonces $xy^{-1}\neq e$, y $U=G\setminus\{xy^{-1}\}$ es una vecindad abierta de $e$. Por el [Lema 9.12](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-vv) hay $V$ abierta y simétrica con $VV\subseteq U$. Los conjuntos $Vx=R_x(V)$ y $Vy=R_y(V)$ son abiertos y contienen a $x$ y a $y$. Si tuvieran un punto común, $vx=wy$ con $v,w\in V$, entonces $xy^{-1}=v^{-1}w\in V^{-1}V=VV\subseteq U$, y $xy^{-1}\notin U$. Contradicción: $Vx\cap Vy=\varnothing$. $\blacksquare$

∎

*Diagrama: **La demostración de «T₁ ⇒ Hausdorff» en un grupo topológico.** Un diagrama de flujo. Entrada: $x\neq y$. Caja: $xy^{-1}\neq e$, así que $U=G\setminus\{xy^{-1}\}$ es vecindad abierta de $e$. Caja: el lema da $V$ simétrica con $VV\subseteq U$ (continuidad del producto en $(e,e)$). Caja: trasladar, $Vx\ni x$ y $Vy\ni y$. Rombo: ¿$vx=wy$? Si sí, $xy^{-1}=v^{-1}w\in U$: contradicción. Salida: $Vx\cap Vy=\varnothing$.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#09-diagrama-4))

La topología cofinita del [cap. 6](https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html) es T₁ y no Hausdorff; por el teorema, no hace de $(\mathbb R,+)$ un grupo topológico.

## Subgrupos abiertos y subgrupos cerrados

**Proposición 9.14** (subgrupos abiertos y cerrados). Sea $H$ un subgrupo de un grupo topológico $G$.

(a) La clausura $\overline H$ es un subgrupo.

(b) Si $H$ es abierto, también es cerrado.

(c) Si $H$ contiene una vecindad de $e$, es abierto.

(d) Si $H$ es cerrado y tiene finitas clases laterales, es abierto.

(e) Si $G$ es conexo, su único subgrupo abierto es $G$.

La idea de (b): el complemento de $H$ es la unión de las otras clases laterales, y cada una es un trasladado de $H$, abierto.

**Demostración · [Proposición 9.14](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-subgrupos).** (a) La función $f(x,y)=xy^{-1}$ es continua (composición de $m$ con $(x,y)\mapsto(x,y^{-1})$) y $f(H\times H)\subseteq H$. Por continuidad, $f(\overline{H\times H})\subseteq\overline{f(H\times H)}\subseteq\overline H$, y $\overline{H\times H}=\overline H\times\overline H$ ([cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html)). Así $x,y\in\overline H$ implica $xy^{-1}\in\overline H$, y $e\in H\subseteq\overline H$: es un subgrupo.

(b) Las clases laterales forman una partición, así que $G\setminus H=\bigcup_{g\notin H}gH$. Cada $gH=L_g(H)$ es abierto, y la unión también: $H$ es cerrado.

(c) Si $U\subseteq H$ es una vecindad de $e$, para cada $h\in H$ el conjunto $hU$ es una vecindad de $h$ contenida en $H$. Así $H$ es vecindad de cada uno de sus puntos, es decir, abierto.

(d) $G\setminus H$ es la unión de las finitas clases $gH\neq H$, cada una cerrada por ser trasladada de $H$; una unión finita de cerrados es cerrada, así que $H$ es abierto.

(e) Por (b), un subgrupo abierto es abierto y cerrado, y no vacío. En un conexo eso obliga a ser todo el espacio ([cap. 7](https://aaramirez.github.io/mate-topologia/07-conexidad.html)). $\blacksquare$

∎

**Corolario 9.15** (un conexo lo genera cualquier vecindad). Si $G$ es conexo y $U$ es una vecindad de $e$, todo elemento de $G$ es un producto finito de elementos de $U\cup U^{-1}$.

**Demostración · [Corolario 9.15](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-genera).** El conjunto $H$ de esos productos finitos es un subgrupo que contiene a $U$, luego es abierto por (c), y por (e) es $G$. $\blacksquare$

∎

En $SO(2)$: con rotaciones de menos de un grado se llega a cualquier ángulo. En $\mathbb R^\ast$, que no es conexo, los productos de números cercanos a $1$ nunca dan un negativo.

*Diagrama: **Qué implica qué para un subgrupo $H$.** Cajas unidas por flechas: «contiene una vecindad de $e$» ⇒ «abierto» ⇒ «cerrado»; «cerrado y de índice finito» ⇒ «abierto»; y desde «abierto», con la hipótesis «$G$ conexo», una flecha a «$H=G$». Abajo, una franja con la clausura: «$\overline H$ es un subgrupo cerrado». Un recuadro aparte muestra el contraejemplo de la vuelta: $\mathbb Z\subseteq\mathbb R$ es cerrado y no abierto (tiene infinitas clases).* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#09-diagrama-5))

**Teorema 9.16** (los subgrupos de ℝ). Todo subgrupo $H$ de $(\mathbb R,+)$ es de la forma $a\mathbb Z$ con $a\ge0$, y entonces es cerrado y discreto, o es denso en $\mathbb R$.

La idea: se mira el ínfimo $a$ de los elementos positivos de $H$. Si $a>0$, $H$ está hecho de los múltiplos de $a$; si $a=0$, hay elementos positivos tan chicos como se quiera, y sus múltiplos llenan la recta.

**Demostración · [Teorema 9.16](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-subgrupos-r).** Si $H=\{0\}$, es $0\mathbb Z$. Si no, $H$ tiene elementos positivos (si $h\in H$, también $-h$). Sea $a=\inf(H\cap(0,\infty))\ge0$.

*Caso $a>0$.* Primero, $a\in H$: si no, por ser ínfimo habría $h_1,h_2\in H$ con $a<h_1<h_2<2a$, y $h_2-h_1\in H$ sería positivo y menor que $a$, contra la definición de $a$. Sea $h\in H$ y $k=\lfloor h/a\rfloor$. Entonces $h-ka\in H$ y $0\le h-ka<a$, así que $h-ka=0$ por la definición de $a$: $h=ka$. Así $H=a\mathbb Z$, cuyos puntos están separados por $a$: es discreto y cerrado (su complemento es una unión de intervalos abiertos $(ka,(k+1)a)$).

*Caso $a=0$.* Sean $x\in\mathbb R$ y $\varepsilon>0$. Hay $h\in H$ con $0<h<\varepsilon$. Con $k=\lfloor x/h\rfloor$, el elemento $kh\in H$ cumple $kh\le x<kh+h$, así que $|x-kh|<h<\varepsilon$. Todo intervalo abierto tiene puntos de $H$: $H$ es denso. $\blacksquare$

∎

**Corolario 9.17** (aℤ + bℤ). Para $a,b>0$, el subgrupo $a\mathbb Z+b\mathbb Z=\{ma+nb:\ m,n\in\mathbb Z\}$ es discreto y cerrado si $a/b$ es racional, y denso si $a/b$ es irracional.

**Demostración · [Corolario 9.17](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-azbz).** Si $a/b=p/q$ con $p,q$ naturales coprimos, $a=pc$ y $b=qc$ con $c=b/q$, así que $a\mathbb Z+b\mathbb Z\subseteq c\mathbb Z$; y como hay enteros con $mp+nq=1$ (Bézout), $c=ma+nb$ está en el subgrupo. Es $c\mathbb Z$, discreto. Si $a/b$ es irracional, el subgrupo no es de la forma $c\mathbb Z$: si lo fuera, $a=mc$ y $b=nc$ con $m,n$ enteros, y $a/b=m/n$ sería racional. Por el [Teorema 9.16](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-subgrupos-r), es denso. $\blacksquare$

∎

Con $b=1$: los múltiplos de un irracional, reducidos módulo 1, son densos en $[0,1)$, el caso más simple del **teorema de Kronecker** (*Kronecker's theorem*). En el círculo, una rotación por una fracción irracional de vuelta genera un subgrupo denso, no cerrado, cuya clausura es todo $S^1$.

> **Laboratorio interactivo: Subgrupos de la recta: elige a y b y mira el subgrupo aℤ + bℤ; si a/b es racional sale discreto y cerrado, y si es irracional sus puntos llenan la recta**
>
> Elige $b$ y el cociente $a/b$: racionales como $2/3$ o $5/8$, irracionales como $\sqrt2$ o $\pi$, y las aproximaciones $1{,}4$; $1{,}41$; $1{,}414$ de $\sqrt2$. Sube $N$, el tamaño de los coeficientes $|m|,|n|\le N$. La lectura da el mayor hueco entre puntos consecutivos de $\{ma+nb\}$ dentro de la ventana y el menor elemento positivo encontrado. En el caso racional el hueco se estanca en $b/q$; en el irracional baja hacia $0$ sin parar. Las aproximaciones de $\sqrt2$ son racionales: se estancan, pero en un hueco cada vez más chico.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#09-lab-4

*Diagrama: **La dicotomía de los subgrupos de ℝ.** Un diagrama de flujo de la demostración. Entrada: $H\neq\{0\}$. Caja: $a=\inf(H\cap(0,\infty))$. Rombo: ¿$a>0$? Rama sí: «$a\in H$ (si no, dos elementos en $(a,2a)$ dan uno menor que $a$)», «$h-\lfloor h/a\rfloor a=0$», salida «$H=a\mathbb Z$, discreto y cerrado». Rama no: «hay $h\in H$ en $(0,\varepsilon)$», «los múltiplos de $h$ caen a menos de $\varepsilon$ de cada $x$», salida «$H$ denso». Debajo, los dos ejemplos: $\tfrac23\mathbb Z+\mathbb Z=\tfrac13\mathbb Z$ y $\sqrt2\,\mathbb Z+\mathbb Z$, denso.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#09-diagrama-6))

## La componente conexa del neutro es un subgrupo normal

**Definición 9.18** (componente del neutro). La **componente del neutro** (*identity component*) $G_0$ de un grupo topológico $G$ es la componente conexa de $G$ que contiene a $e$ ([cap. 7](https://aaramirez.github.io/mate-topologia/07-conexidad.html)).

**Teorema 9.19** (la componente del neutro es un subgrupo normal). $G_0$ es un subgrupo normal y cerrado de $G$, y las componentes conexas de $G$ son las clases laterales $gG_0$.

La idea: las traslaciones y las conjugaciones son homeomorfismos que fijan o mueven componentes enteras; si una de ellas lleva $e$ a un punto de $G_0$, lleva toda $G_0$ dentro de $G_0$.

**Demostración · [Teorema 9.19](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-componente).** Se usa un hecho del [cap. 7](https://aaramirez.github.io/mate-topologia/07-conexidad.html): la imagen continua de un conexo es conexa, y un conexo que contiene a $e$ está dentro de $G_0$, la mayor parte conexa que contiene a $e$.

*Subgrupo.* Sea $a\in G_0$. El conjunto $a^{-1}G_0=L_{a^{-1}}(G_0)$ es conexo y contiene a $a^{-1}a=e$, así que $a^{-1}G_0\subseteq G_0$. Para $a,b\in G_0$, entonces, $a^{-1}b\in G_0$. Como $e\in G_0$, tomando $b=e$ sale $a^{-1}\in G_0$, y con $a^{-1}$ en lugar de $a$ sale $ab\in G_0$.

*Normal.* Para $g\in G$, la conjugación $x\mapsto gxg^{-1}$ es continua (composición de $L_g$ y $R_{g^{-1}}$), así que $gG_0g^{-1}$ es conexo, y contiene a $geg^{-1}=e$: $gG_0g^{-1}\subseteq G_0$. Aplicado a $g^{-1}$ da la otra inclusión.

*Cerrado.* Las componentes conexas son cerradas ([cap. 7](https://aaramirez.github.io/mate-topologia/07-conexidad.html)).

*Componentes.* $L_g$ es un homeomorfismo, así que lleva componentes en componentes; lleva la componente de $e$ a la componente de $g$, que es entonces $gG_0$. $\blacksquare$

∎

**Ejemplo 9.20** (tres componentes del neutro). En $\mathbb R^\ast$, $G_0=(0,\infty)$ y la otra clase es $(-\infty,0)=(-1)\cdot G_0$. En un grupo discreto como $\mathbb Z$, las componentes son los puntos y $G_0=\{0\}$. En $GL(n,\mathbb R)$, la última sección demuestra que $G_0$ es $GL^+(n,\mathbb R)$, las matrices con determinante positivo.

El cociente $G/G_0$ cuenta las componentes. Si $G$ es localmente conexo, como todos los grupos de matrices de este capítulo, las componentes son abiertas y $G_0$ es un subgrupo abierto. Si además $G$ es compacto, las componentes son finitas: las clases $gG_0$ son abiertas, disjuntas y recubren $G$, así que ninguna sobra en un subrecubrimiento finito.

*Diagrama: **Las componentes de un grupo son las clases de $G_0$.** Arriba, la recta sin el cero, $\mathbb R^\ast$: la semirrecta positiva en verde, rotulada $G_0$, y la negativa en azul, rotulada $(-1)\cdot G_0$, con una flecha «multiplicar por $-1$» que lleva una en la otra. Abajo, un esquema de $GL(2,\mathbb R)$ como una región partida por la superficie $\det=0$, con $GL^+$ a un lado y $GL^-$ al otro, y la flecha «multiplicar por $\operatorname{diag}(1,-1)$» que cruza.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#09-diagrama-7))

## Compacidad y conexidad: O(n) es compacto con dos componentes y SO(n) es conexo

**Teorema 9.21** (O(n) es compacto). $O(n)$ y $SO(n)$ son compactos.

**Demostración · [Teorema 9.21](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-on-compacto).** *Cerrado.* La función $A\mapsto A^{\mathsf T}A$ de $\mathbb R^{n^2}$ en $\mathbb R^{n^2}$ es continua (sus entradas son polinomios), y $O(n)$ es la preimagen del punto $I$, que es cerrado. $SO(n)=O(n)\cap\det^{-1}(1)$ es cerrado por lo mismo.

*Acotado.* Si $A^{\mathsf T}A=I$, cada columna de $A$ tiene norma 1, así que $\sum_{i,j}A_{ij}^2=n$: $O(n)$ está en la esfera de radio $\sqrt n$ de $\mathbb R^{n^2}$.

Cerrado y acotado en $\mathbb R^{n^2}$, es compacto por Heine-Borel ([cap. 3](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html)). $\blacksquare$

∎

$GL(n,\mathbb R)$, en cambio, no es compacto: las matrices $kI$ con $k\in\mathbb N$ no están acotadas, y las $\frac1kI$ se acercan a la matriz nula, que no es invertible.

**Lema 9.22** (SO(n) lo generan las rotaciones de un plano). Toda $A\in SO(n)$ es un producto finito de **rotaciones de Givens** (*Givens rotations*) $G_{ij}(\theta)$: la identidad con el bloque $R(\theta)$ de la [(9.1)](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#eq:top09-rotacion) en las filas y columnas $i$, $j$.

La idea es la del método de Givens del álgebra lineal numérica: rotar en planos coordenados hasta llevar la matriz a la identidad.

**Demostración · [Lema 9.22](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-givens).** Por inducción en $n$; para $n=1$, $SO(1)=\{1\}$. Sea $A\in SO(n)$ con primera columna $v$, de norma 1. Para $i=n,n-1,\dots,2$, una rotación en el plano de las coordenadas $1$ e $i$ lleva el vector $(v_1,v_i)$ a $(\sqrt{v_1^2+v_i^2},\,0)$ sin tocar las demás coordenadas. Tras $n-1$ rotaciones, el producto $P$ de ellas cumple $Pv=(1,0,\dots,0)$, porque las rotaciones conservan la norma y la primera coordenada quedó $\ge0$. Entonces $PA\in SO(n)$ tiene primera columna $e_1$; como sus filas también son ortonormales, su primera fila es $e_1^{\mathsf T}$, y $PA=\begin{pmatrix}1&0\\0&A'\end{pmatrix}$ con $A'\in O(n-1)$ y $\det A'=\det(PA)=1$. Por inducción, $A'$ es producto de rotaciones de Givens de tamaño $n-1$, que son rotaciones de Givens de tamaño $n$ que fijan $e_1$. Así $A=P^{-1}(PA)$ es un producto de rotaciones de Givens, porque $G_{ij}(\theta)^{-1}=G_{ij}(-\theta)$. $\blacksquare$

∎

**Teorema 9.23** (SO(n) es conexo y O(n) tiene dos componentes). $SO(n)$ es conexo por caminos. Para $n\ge1$, $O(n)$ tiene exactamente dos componentes conexas: $SO(n)$ y $O^-(n)=\{A\in O(n):\ \det A=-1\}$.

**Demostración · [Teorema 9.23](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-son-conexo).** Sea $A=G_1(\theta_1)\cdots G_k(\theta_k)\in SO(n)$, por el [Lema 9.22](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-givens). El camino $\gamma(t)=G_1(t\theta_1)\cdots G_k(t\theta_k)$, $t\in[0,1]$, es continuo, porque cada factor depende continuamente de $t$ y el producto de matrices es continuo; está en $SO(n)$, $\gamma(0)=I$ y $\gamma(1)=A$. Todo punto se une a $I$: $SO(n)$ es conexo por caminos, y por lo tanto conexo ([cap. 7](https://aaramirez.github.io/mate-topologia/07-conexidad.html)).

Sea $D=\operatorname{diag}(-1,1,\dots,1)\in O^-(n)$. La traslación $L_D$ es un homeomorfismo de $O(n)$ que lleva $SO(n)$ sobre $O^-(n)$, así que $O^-(n)$ también es conexo. Las dos piezas son disjuntas, no vacías y abiertas en $O(n)$, porque son las preimágenes de los abiertos $(0,\infty)$ y $(-\infty,0)$ por el determinante continuo. Así $O(n)$ no es conexo, y sus componentes son $SO(n)$ y $O^-(n)$. $\blacksquare$

∎

La componente del neutro de $O(n)$ es $SO(n)$, que es normal, como dice el [Teorema 9.19](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-componente): es el núcleo del determinante. Con $O(n)$ en la mano, la descomposición de Gram-Schmidt ([Álgebra lineal avanzada, cap. 8](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html)) da las componentes de $GL(n,\mathbb R)$.

**Teorema 9.24** (las dos componentes de GL(n, ℝ)). $GL(n,\mathbb R)$ tiene dos componentes conexas: $GL^+(n,\mathbb R)=\{\det>0\}$, que es su componente del neutro, y $GL^-(n,\mathbb R)=\{\det<0\}$.

**Demostración · [Teorema 9.24](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-gl-componentes).** Las dos piezas son abiertas, disjuntas y no vacías, por el determinante continuo, así que $GL(n,\mathbb R)$ no es conexo. Falta ver que $GL^+$ es conexo por caminos; $GL^-=L_D(GL^+)$ lo será también.

Sea $A\in GL^+$. Gram-Schmidt aplicado a sus columnas da la factorización QR (*QR decomposition*, ortogonal por triangular) $A=QR$ con $Q\in O(n)$ y $R$ triangular superior con diagonal positiva. Como $\det R>0$ y $\det A>0$, $\det Q=1$: $Q\in SO(n)$. El camino $R_t=(1-t)I+tR$ es triangular superior con diagonal $(1-t)+tR_{ii}>0$, así que $\det R_t>0$ para todo $t\in[0,1]$, y une $I$ con $R$ dentro de $GL^+$. Por el [Teorema 9.23](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-son-conexo) hay un camino $\gamma$ de $I$ a $Q$ en $SO(n)$. El camino $t\mapsto\gamma(t)R_t$ es continuo, está en $GL^+$ (producto de determinantes positivos) y va de $I$ a $QR=A$. $\blacksquare$

∎

*Diagrama: **Del neutro a cualquier matriz de $GL^+(n,\mathbb R)$.** Un diagrama de flujo con dos tramos. Primer tramo, «SO(n) es conexo»: «$A\in SO(n)$» → «rotaciones de Givens anulan la primera columna bajo la diagonal» → «inducción en $n$» → «$A=G_1(\theta_1)\cdots G_k(\theta_k)$» → «camino $G_1(t\theta_1)\cdots G_k(t\theta_k)$». Segundo tramo, «$GL^+$ es conexo»: «$A=QR$ (Gram-Schmidt)» → «$Q\in SO(n)$, $R$ con diagonal positiva» → «camino $\gamma(t)\,((1-t)I+tR)$». Al costado, la advertencia: el determinante nunca pasa por $0$ en el camino.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#09-diagrama-8))

$SO(3)$ son las orientaciones de un cuerpo rígido: que sea conexo dice que toda orientación se alcanza girando de manera continua, y la otra componente de $O(3)$, que ningún giro convierte un objeto en su imagen en el espejo.

### Práctica (en la terminal): Las dos componentes de O(3) con matrices al azar

Vas a generar diez mil matrices ortogonales $3\times3$ al azar con `scipy.stats.ortho_group`, que las elige con la distribución uniforme de $O(3)$, la **medida de Haar** (*Haar measure*), la que no cambia al trasladar, y contar sus determinantes. Trabaja en la carpeta `topologia` del [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html), con el entorno activado:

```
# Windows
cd $HOME\topologia
.venv\Scripts\activate

# macOS y Linux
cd ~/topologia
source .venv/bin/activate
```

1. Guarda este programa como `ortogonales.py` y ejecútalo con `python ortogonales.py`.

```
"""Matrices ortogonales 3x3 al azar: cuántas tienen determinante 1 y cuántas -1.

Uso: python ortogonales.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import ortho_group

N = 10_000
Q = ortho_group.rvs(dim=3, size=N, random_state=2026)   # N matrices de O(3), uniformes
dets = np.linalg.det(Q)

# ¿Son ortogonales de verdad? Error máximo de Q^T Q - I
err = np.abs(np.einsum("nji,njk->nik", Q, Q) - np.eye(3)).max()
print(f"{N} matrices; error máximo de Q^T Q - I: {err:.1e}")

positivos = int(np.sum(dets > 0))
print(f"det = +1: {positivos}   det = -1: {N - positivos}")
print(f"det más lejano de ±1: {np.abs(np.abs(dets) - 1).max():.1e}")
print(f"determinantes en (-0.9, 0.9): {int(np.sum(np.abs(dets) < 0.9))}")

# Una matriz con det = +1 es una rotación: autovalores 1, e^{iθ}, e^{-iθ}
A = Q[np.argmax(dets > 0)]
w, V = np.linalg.eig(A)
theta = np.abs(np.angle(w)).max()
print(f"una rotación de SO(3): gira {np.degrees(theta):.1f} grados alrededor de un eje")

fig, ax = plt.subplots(figsize=(6, 3))
ax.hist(dets, bins=np.linspace(-1.2, 1.2, 49), color="tab:blue")
ax.set_xlabel("det Q")
ax.set_ylabel("cantidad de matrices")
ax.set_title("O(3): dos componentes, det = -1 y det = +1")
fig.tight_layout()
plt.savefig("ortogonales.png")
plt.show()
```

2. Cambia `random_state` o `N` y vuelve a correrlo. En esta máquina, la salida fue:

```
10000 matrices; error máximo de Q^T Q - I: 1.3e-15
det = +1: 4956   det = -1: 5044
det más lejano de ±1: 1.1e-15
determinantes en (-0.9, 0.9): 0
una rotación de SO(3): gira 118.5 grados alrededor de un eje
```

**Qué observar:** los determinantes salen casi mitad y mitad, 4956 contra 5044, y el histograma de `ortogonales.png` tiene dos barras, en $-1$ y en $+1$, sin nada en medio: ninguna matriz tiene un determinante distinto de $\pm1$ salvo por el redondeo, del orden de $10^{-15}$. Las dos barras son las dos componentes de $O(3)$. Salen mitad y mitad porque la traslación por $D=\operatorname{diag}(-1,1,1)$ lleva una componente en la otra y la distribución uniforme no cambia al trasladar: es la medida de Haar, la que el grupo deja invariante.

## El cociente de un grupo topológico por un subgrupo cerrado

Con un subgrupo $H$, el conjunto de clases $G/H$ recibe la topología cociente del [cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html): con la proyección $q(g)=gH$, un conjunto $W\subseteq G/H$ es abierto si $q^{-1}(W)$ es abierto en $G$.

**Proposición 9.25** (la proyección es abierta). La proyección $q:G\to G/H$ es continua y **abierta** (*open map*): lleva abiertos en abiertos.

**Demostración · [Proposición 9.25](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-q-abierta).** Es continua por la definición de la topología cociente. Si $U\subseteq G$ es abierto, $q^{-1}(q(U))=UH=\bigcup_{h\in H}Uh$, una unión de trasladados $R_h(U)$, abiertos. Por la definición de la topología cociente, $q(U)$ es abierto. $\blacksquare$

∎

**Teorema 9.26** (el cociente por un subgrupo cerrado). $G/H$ es de Hausdorff si y solo si $H$ es cerrado. Si además $H$ es normal, $G/H$ con la topología cociente es un grupo topológico.

La idea: si $x$ no está en la clase cerrada $yH$, una vecindad chica de $x$ no la toca, y las clases de dos vecindades chicas de $x$ y de $y$ no se mezclan.

**Demostración · [Teorema 9.26](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-cociente-hausdorff).** (⇐) Sean $xH\neq yH$, es decir, $x\notin yH$. La clase $yH=L_y(H)$ es cerrada, así que $N=G\setminus yH$ es una vecindad abierta de $x$, y $Nx^{-1}$ es una vecindad abierta de $e$. Por el [Lema 9.12](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-vv) hay $V$ abierta y simétrica con $VV\subseteq Nx^{-1}$, es decir, $VVx\subseteq N$. Si $q(Vx)$ y $q(Vy)$ tuvieran un punto común, habría $v,w\in V$ y $h,h'\in H$ con $vxh=wyh'$, y entonces $w^{-1}vx=yh'h^{-1}\in yH$; pero $w^{-1}vx\in VVx\subseteq N$, que no toca a $yH$. Así $q(Vx)$ y $q(Vy)$ son disjuntos, y son abiertos por la [Proposición 9.25](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-q-abierta): separan $xH$ de $yH$.

(⇒) En un Hausdorff los puntos son cerrados, así que $H=q^{-1}(\{eH\})$ es cerrado, por la continuidad de $q$.

*Grupo topológico.* Si $H$ es normal, el producto de $G/H$ cumple $\bar m\circ(q\times q)=q\circ m$. Sea $W$ abierto en $G/H$ y $(xH,yH)\in\bar m^{-1}(W)$. Entonces $xy\in q^{-1}(W)$, abierto, y por la continuidad de $m$ hay abiertos $U\ni x$ y $U'\ni y$ con $UU'\subseteq q^{-1}(W)$. El abierto $q(U)\times q(U')$ contiene a $(xH,yH)$ y su producto está en $W$. Así $\bar m$ es continuo; la inversión, igual. $\blacksquare$

∎

**Ejemplo 9.27** (ℝ/ℤ es el círculo). La función $p(t)=e^{2\pi it}$ es un homomorfismo continuo y sobreyectivo de $(\mathbb R,+)$ en $S^1$, con núcleo $\mathbb Z$. Induce una biyección $\bar p:\mathbb R/\mathbb Z\to S^1$ con $\bar p\circ q=p$, continua por la propiedad del cociente ([cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html)). El espacio $\mathbb R/\mathbb Z=q([0,1])$ es compacto, imagen continua del compacto $[0,1]$, y $S^1$ es de Hausdorff: por el [cap. 8](https://aaramirez.github.io/mate-topologia/08-compacidad.html), $\bar p$ es un homeomorfismo y un isomorfismo de grupos. Del mismo modo, $\mathbb R^2/\mathbb Z^2$ es el toro $S^1\times S^1$.

**Observación 9.28** (Zoológico de espacios: S¹ vuelve como ℝ/ℤ). Esta visita del círculo ilustra la hipótesis «$H$ cerrado» del [Teorema 9.26](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-cociente-hausdorff): $\mathbb Z$ es cerrado en $\mathbb R$ y el cociente es el círculo, de Hausdorff. En el [cap. 8](https://aaramirez.github.io/mate-topologia/08-compacidad.html), la biyección continua $[0,2\pi)\to S^1$ no era un homeomorfismo; aquí el cociente arregla el problema, porque pega el $0$ con el $1$ en lugar de dejar uno abierto.

**Ejemplo 9.29** (ℝ/ℚ: un cociente por un subgrupo no cerrado). $\mathbb Q$ es un subgrupo denso de $\mathbb R$, y no es cerrado. Si $U\subseteq\mathbb R$ es abierto y no vacío, $q^{-1}(q(U))=U+\mathbb Q$ es todo $\mathbb R$: cada $x$ está a distancia racional de algún punto de $U$, porque $x-U$ es un abierto y contiene un racional. Los únicos abiertos de $\mathbb R/\mathbb Q$ son el vacío y todo el espacio: es la topología indiscreta, lejos de ser de Hausdorff.

> **Laboratorio interactivo: El cociente ℝ/ℤ: enrolla la recta sobre el círculo y mira cada clase como una fila de puntos separados por enteros que caen en el mismo lugar**
>
> Mueve $x$ y el deslizador «Enrollar»: la recta de $-3$ a $3$ se curva en una espiral (una vuelta por cada unidad) y al final se aplasta sobre el círculo. Los puntos de la clase $x+\mathbb Z$, en naranja, quedan alineados sobre un mismo rayo y terminan en un solo punto de $S^1$. Con «Vecindad» se marca un arco abierto alrededor de $q(x)$ y su preimagen en la recta: una fila de intervalos, uno por entero, que es abierta, como dice la [Proposición 9.25](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-q-abierta).
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#09-lab-5

*Diagrama: **ℝ/ℤ es el círculo.** Un diagrama conmutativo: arriba a la izquierda, $\mathbb R$; arriba a la derecha, $S^1$; abajo, $\mathbb R/\mathbb Z$. La flecha de $\mathbb R$ a $S^1$ es $p(t)=e^{2\pi it}$; la de $\mathbb R$ a $\mathbb R/\mathbb Z$, la proyección $q$; y la de $\mathbb R/\mathbb Z$ a $S^1$, la biyección $\bar p$. Al lado, la razón de que $\bar p$ sea homeomorfismo: «$\mathbb R/\mathbb Z=q([0,1])$ compacto, $S^1$ Hausdorff».* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#09-diagrama-9))

Otro cociente conocido: $O(n)/O(n-1)$ es la esfera $S^{n-1}$, por la acción de $O(n)$ sobre los vectores unitarios ([Álgebra abstracta, cap. 5](https://aaramirez.github.io/mate-algebra/05-acciones-de-grupos.html)).

*Diagrama: **A dónde van los grupos topológicos.** Un mapa con la caja central «grupo topológico» y cuatro ramas. «Grupos de Lie» ($SO(3)$, $SU(2)$, variedades con grupo): Geometría diferencial. «Medida de Haar» (la distribución uniforme de `ortho_group`): análisis armónico. «Grupo fundamental» (un grupo que mide los lazos de un espacio): Teoría de categorías. «Espacios de funciones» (sumar funciones es continuo en $C[a,b]$): el cap. 10.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#09-diagrama-10))

> **En la práctica.** **Rotaciones en robótica, gráficos y navegación.** $SO(3)$ es el espacio de las orientaciones de un dron, un brazo robótico o una cámara. `scipy.spatial.transform.Rotation` guarda una rotación como cuaternión, matriz o ángulos de Euler y la compone con `*`, el producto del grupo. Los cuaterniones unitarios forman la esfera $S^3$, que cubre dos veces a $SO(3)$ ($q$ y $-q$ dan la misma rotación), y los programas de animación interpolan entre orientaciones con la fórmula esférica (*slerp*): que $SO(3)$ sea conexo garantiza que el camino existe. `scipy.stats.ortho_group` y `special_ortho_group` muestrean con la medida de Haar, que se usa también en la inicialización ortogonal de redes neuronales. En Lean, mathlib define `IsTopologicalGroup` y `Homeomorph.mulLeft`, la traslación como homeomorfismo.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Demuestra que $(\mathbb R,+)$ con la topología discreta y con la indiscreta es un grupo topológico, y que con la recta de Sorgenfrey $\mathbb R_\ell$ no lo es.

**Pista.** En $\mathbb R_\ell$, mira la preimagen de $[0,1)$ por la inversión $x\mapsto-x$.

**Solución.** En la discreta toda función es continua; en la indiscreta, toda función hacia ella lo es. En $\mathbb R_\ell$, la suma es continua, pero la inversión no: la preimagen de $[0,1)$ es $(-1,0]$, que no es abierto en $\mathbb R_\ell$ (ningún $[a,b)$ que contenga a $0$ cabe en $(-1,0]$).

**Ejercicio 9.2** ★★☆. Demuestra que en un grupo topológico, si $K$ es compacto y $F$ es cerrado, $KF$ es cerrado. Da un ejemplo en $\mathbb R$ de dos cerrados cuya suma no es cerrada.

**Pista.** Imita el lema del tubo con la función continua $(a,b)\mapsto a^{-1}b$. Para el ejemplo, prueba con $\mathbb Z$ y $\sqrt2\,\mathbb Z$.

**Solución.** Sea $x\notin KF$ y $N=G\setminus F$, abierto. Para cada $k\in K$, $k^{-1}x\in N$. La función $(a,b)\mapsto a^{-1}b$ es continua, así que hay abiertos $A_k\ni k$ y $B_k\ni x$ con $A_k^{-1}B_k\subseteq N$. Finitos $A_{k_1},\dots,A_{k_m}$ recubren el compacto $K$; sea $B=\bigcap_iB_{k_i}$, vecindad abierta de $x$. Si $y\in B\cap KF$, $y=kf$ con $k\in A_{k_i}$ para algún $i$, y $f=k^{-1}y\in A_{k_i}^{-1}B_{k_i}\subseteq N$, que no toca a $F$. Contradicción: $B$ no toca a $KF$, que es cerrado. Ejemplo: $\mathbb Z$ y $\sqrt2\,\mathbb Z$ son cerrados, y su suma es un subgrupo denso distinto de $\mathbb R$ (no contiene a $1/2$, porque $\sqrt2$ es irracional), así que no es cerrado.

**Ejercicio 9.3** ★★☆. Demuestra que en un grupo topológico, la clausura de un subgrupo normal es un subgrupo normal.

**Pista.** La conjugación por $g$ es un homeomorfismo; usa la [Proposición 9.14](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-subgrupos) (a).

**Solución.** $\overline H$ es un subgrupo por (a). La conjugación $c_g(x)=gxg^{-1}$ es un homeomorfismo, así que $c_g(\overline H)=\overline{c_g(H)}=\overline H$.

**Ejercicio 9.4** ★★☆. Determina todos los subgrupos cerrados de $S^1$.

**Pista.** Usa $S^1=\mathbb R/\mathbb Z$ y los subgrupos de ℝ: la preimagen de un subgrupo cerrado de $S^1$ es un subgrupo cerrado de $\mathbb R$ que contiene a $\mathbb Z$.

**Solución.** Si $H\subseteq S^1$ es un subgrupo cerrado, $\tilde H=p^{-1}(H)$ es un subgrupo cerrado de $\mathbb R$ que contiene a $\mathbb Z$. Por el [Teorema 9.16](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-subgrupos-r), es denso (y entonces, por cerrado, es $\mathbb R$ y $H=S^1$) o es $a\mathbb Z$ con $1\in a\mathbb Z$, es decir, $a=1/n$. Entonces $H$ son las raíces $n$-ésimas de la unidad. Los subgrupos cerrados son $S^1$ y los grupos finitos $\{e^{2\pi ik/n}\}$.

**Ejercicio 9.5** ★★☆. Sea $\varphi:G\to K$ un homomorfismo continuo, con $K$ de Hausdorff. Demuestra que su núcleo es un subgrupo normal cerrado.

**Pista.** El núcleo es la preimagen de un punto.

**Solución.** $\ker\varphi=\varphi^{-1}(\{e_K\})$, preimagen continua de un punto, que es cerrado en el Hausdorff $K$. Es normal porque $\varphi(gxg^{-1})=\varphi(g)e\varphi(g)^{-1}=e$.

**Ejercicio 9.6** ★★★. Demuestra que todo subgrupo abierto de $GL(n,\mathbb R)$ contiene a $GL^+(n,\mathbb R)$, y deduce cuáles son los subgrupos abiertos de $GL(n,\mathbb R)$.

**Pista.** Un subgrupo abierto contiene una vecindad de $I$; usa el [Corolario 9.15](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-genera) en el grupo conexo $GL^+$.

**Solución.** Si $H$ es abierto, $H\cap GL^+$ es un subgrupo abierto de $GL^+$, que es conexo por el [Teorema 9.24](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-gl-componentes). Por la [Proposición 9.14](https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html#top09-subgrupos) (e), $H\cap GL^+=GL^+$, es decir, $GL^+\subseteq H$. Así los subgrupos abiertos de $GL(n,\mathbb R)$ son exactamente $GL^+$ y $GL(n,\mathbb R)$.

**Ejercicio 9.7** ★★★. Demuestra que si $H$ es un subgrupo de $G$, con $H$ y $G/H$ conexos, entonces $G$ es conexo. Úsalo con $SO(n)/SO(n-1)\cong S^{n-1}$ para dar otra prueba, por inducción, de que $SO(n)$ es conexo.

**Pista.** Si $U$ y $V$ separaran a $G$, cada clase $gH$, conexa, estaría entera en uno de los dos.

**Solución.** Supón $G=U\cup V$ con $U$, $V$ abiertos, disjuntos y no vacíos. Cada clase $gH=L_g(H)$ es conexa, así que está entera en $U$ o en $V$: $U$ y $V$ son unión de clases, $U=q^{-1}(q(U))$. Entonces $q(U)$ y $q(V)$ son abiertos ($q$ es abierta), disjuntos, no vacíos y cubren $G/H$: separan al conexo $G/H$. Contradicción. Para $SO(n)$: $SO(1)$ es un punto, y si $SO(n-1)$ es conexo, como $SO(n)/SO(n-1)\cong S^{n-1}$ es conexo para $n\ge2$, $SO(n)$ también.

## Con la IA

### Prompt para la IA: Ponme a prueba con grupos de matrices

```
Dame un conjunto de matrices definido por ecuaciones o desigualdades (por ejemplo, las matrices $2\times2$ triangulares superiores con diagonal positiva, o las que conservan una forma cuadrática). Yo diré si es un subgrupo de $GL(n,\mathbb R)$, si es cerrado, si es compacto y cuántas componentes tiene, y lo justificaré. Corrige cada respuesta y señala qué teorema del capítulo debí usar.
```

### Prompt para la IA: Revisa mi demostración con traslaciones

```
Te voy a pasar una demostración sobre grupos topológicos que usa traslaciones o el lema de las vecindades simétricas. Revisa que cada conjunto que llamo abierto lo sea de verdad, que no confunda traslaciones izquierdas con derechas y que no use la conmutatividad si el grupo no es conmutativo. Señala el primer error sin corregirlo.
```

## La idea clave

Un grupo topológico es un grupo donde el producto y la inversión son continuos. Entonces las traslaciones son homeomorfismos, todos los puntos se ven iguales y basta conocer las vecindades del neutro: de ahí salen que T₁ equivale a Hausdorff, que un subgrupo abierto es cerrado y que la componente del neutro es un subgrupo normal. Los subgrupos de la recta son discretos o densos; $O(n)$ es compacto con dos componentes, $SO(n)$ y $GL^+(n,\mathbb R)$ son conexos, y el cociente por un subgrupo cerrado es de Hausdorff, como $\mathbb R/\mathbb Z=S^1$. **En un grupo topológico todos los puntos se ven iguales: lo que pasa cerca del neutro pasa en todas partes.**

## Pruébate

### Pruébate

- **¿Por qué basta conocer las vecindades del neutro para conocer la topología de un grupo topológico?**
  Respuesta: Porque las traslaciones son homeomorfismos: las vecindades de $g$ son exactamente los $gU$ con $U$ vecindad de $e$.
- **¿Qué subgrupos de $(\mathbb R,+)$ son cerrados?**
  Respuesta: Los de la forma $a\mathbb Z$ y el propio $\mathbb R$; los demás son densos.
- **¿Es cerrado todo subgrupo abierto?**
  Respuesta: Sí: su complemento es la unión de las otras clases laterales, que son abiertas.
- **¿Por qué $O(n)$ no es conexo?**
  Respuesta: Porque el determinante es continuo y toma solo los valores $1$ y $-1$ en $O(n)$.
- **¿Qué componente de $GL(n,\mathbb R)$ contiene a la identidad?**
  Respuesta: $GL^+(n,\mathbb R)$, las matrices de determinante positivo.
- **¿Por qué $\mathbb R/\mathbb Q$ no es de Hausdorff?**
  Respuesta: Porque $\mathbb Q$ no es cerrado; de hecho el cociente tiene la topología indiscreta.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un grupo de Lie y qué teorema (el quinto problema de Hilbert) dice cuándo un grupo topológico lo es?
   Pista: busca «Hilbert fifth problem Gleason Montgomery Zippin».
2. ¿Qué es la medida de Haar y por qué todo grupo localmente compacto de Hausdorff tiene una?
   Pista: busca «Haar measure existence uniqueness».
3. ¿Por qué la botella de Klein no admite una estructura de grupo topológico?
   Pista: busca «which surfaces are topological groups» y el grupo fundamental de un grupo topológico.
4. ¿Qué es $SU(2)$, por qué es homeomorfo a la esfera $S^3$ y qué relación tiene con los cuaterniones unitarios?
   Pista: busca «SU(2) unit quaternions double cover SO(3)».
5. ¿Qué son los números $p$-ádicos y por qué $(\mathbb Z_p,+)$ es un grupo compacto y totalmente disconexo?
   Pista: busca «p-adic integers profinite group».

## Para saber más

### Para saber más

- [Topological group](https://en.wikipedia.org/wiki/Topological_group) · definición, propiedades básicas y ejemplos, en inglés
- [Orthogonal group](https://en.wikipedia.org/wiki/Orthogonal_group) · O(n), SO(n), sus componentes y su topología, en inglés
- [Circle group](https://en.wikipedia.org/wiki/Circle_group) · el círculo como grupo, ℝ/ℤ y sus subgrupos cerrados, en inglés
- [Givens rotation](https://en.wikipedia.org/wiki/Givens_rotation) · las rotaciones de un plano y su uso en la descomposición QR, en inglés
- [scipy.stats.ortho_group](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ortho_group.html) · matrices ortogonales al azar con la medida de Haar, en inglés
- [scipy.spatial.transform.Rotation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.transform.Rotation.html) · rotaciones de SO(3) con cuaterniones, matrices y ángulos de Euler, en inglés
- [mathlib: Topology.Algebra.Group.Basic](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Topology/Algebra/Group/Basic.html) · los grupos topológicos en el asistente de demostración Lean, en inglés
- [Sophus Lie en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Lie/) · el matemático de los grupos continuos de transformaciones, en inglés

---

# Espacios de funciones y el teorema de aproximación de Weierstrass

*La sucesión xⁿ en [0, 1] se acerca a 0 en cada punto menor que 1, y sin embargo cada xⁿ llega hasta 1: ¿converge o no? Depende de la topología. Este capítulo trata a las funciones como puntos de un espacio y compara dos maneras de acercarse: la convergencia puntual, que es la topología producto, y la uniforme, que viene de la métrica del supremo. Demuestra que el límite uniforme de continuas es continuo y que C[a, b] es completo, enuncia el teorema de aproximación de Weierstrass (los polinomios son densos en C[a, b]) y presenta la topología compacto-abierta. La sucesión xⁿ entra al zoológico y cierra el curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html) apareció un espacio métrico raro: el de las funciones acotadas $B(X)$ con la distancia del supremo $d_\infty(f,g)=\sup_x|f(x)-g(x)|$. Este capítulo lo toma en serio. Una función es un punto; una sucesión de funciones es una sucesión de puntos; «converger» depende de qué topología se ponga en el espacio. Con la buena topología, el espacio de las funciones continuas es completo y los polinomios son densos en él, como los racionales en la recta.

## Convergencia puntual y convergencia uniforme: la topología importa

> **Imagínalo así.** Un coro afina una nota. En la afinación «puntual», cada cantor termina por dar la nota, pero cada uno a su tiempo: siempre puede haber alguno todavía lejos. En la «uniforme», llega un momento a partir del cual **todos** están a menos de un cuarto de tono, a la vez. La segunda es más exigente, y es la que garantiza que el coro suene bien.

**Definición 10.1** (convergencia puntual y uniforme). Sean $f_n,f:X\to\mathbb R$. La sucesión $(f_n)$ **converge puntualmente** (*converges pointwise*) a $f$ si $f_n(x)\to f(x)$ para cada $x\in X$:

$$
\forall x\ \ \forall\varepsilon>0\ \ \exists N\ \ \forall n\ge N:\ |f_n(x)-f(x)|<\varepsilon .\tag{10.1}
$$

**Converge uniformemente** (*converges uniformly*), y se escribe $f_n\rightrightarrows f$, si el mismo $N$ sirve para todos los puntos:

$$
\forall\varepsilon>0\ \ \exists N\ \ \forall n\ge N\ \ \forall x:\ |f_n(x)-f(x)|<\varepsilon .\tag{10.2}
$$

La única diferencia es el lugar de «$\forall x$»: en la puntual, $N$ puede depender de $x$; en la uniforme, no. Por eso la uniforme implica la puntual. La [(10.2)](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#eq:top10-uniforme) dice que $\sup_x|f_n(x)-f(x)|\le\varepsilon$ para $n\ge N$, es decir, $d_\infty(f_n,f)\to0$: la convergencia uniforme es la convergencia en la métrica del supremo.

*Diagrama: **Puntual o uniforme: dónde va «para todo $x$».** Dos filas de cuantificadores como fichas de colores. Arriba, la puntual: $\forall x$, $\forall\varepsilon$, $\exists N(x,\varepsilon)$, $\forall n\ge N$. Abajo, la uniforme: $\forall\varepsilon$, $\exists N(\varepsilon)$, $\forall n\ge N$, $\forall x$. Una flecha muestra la ficha $\forall x$ saltando del principio al final, y el rótulo «$N$ ya no depende de $x$». A la derecha, la flecha «uniforme ⇒ puntual» y la vuelta tachada.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#10-diagrama-1))

La bola de centro $f$ y radio $\varepsilon$ en la métrica del supremo es una **franja** (*band*): las funciones cuya gráfica queda entre $f-\varepsilon$ y $f+\varepsilon$ en todo el dominio. Pensar en franjas hace visibles las dos preguntas del capítulo: si una sucesión entra en cada franja alrededor de su límite, y si dentro de cada franja alrededor de una continua cabe un polinomio.

> **Laboratorio interactivo: Densidad en C[a, b]: dibuja una función continua con el dedo, achica el radio ε de su bola en la métrica del supremo y mira que siempre cabe un polinomio dentro**
>
> Dibuja con el dedo o el ratón una curva de izquierda a derecha sobre $[0,1]$, o elige una de las funciones de ejemplo, como $|x-1/2|$ o un zigzag. La franja sombreada es la bola $B(f,\varepsilon)$ de la métrica del supremo. Al achicar $\varepsilon$, el laboratorio busca el menor grado $n$ para el que un polinomio (el que interpola a $f$ en los nodos de Chebyshev) queda dentro de la franja, y lo dibuja. La lectura da el grado y la distancia $d_\infty(f,p)$. Cuanto más chico $\varepsilon$ y más esquinas tiene la curva, más grado hace falta, pero siempre hay uno: eso dice el teorema de Weierstrass de la cuarta sección.
>
> Arrastra sobre la gráfica de izquierda a derecha para dibujar tu propia función: lo que dibujes reemplaza los valores en esa zona y la curva sigue siendo continua.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#10-lab-1

El ejemplo que separa las dos convergencias es la sucesión $x^n$.

**Observación 10.2** (Zoológico de espacios: xⁿ en [0, 1] (cap. 10)). Sea $f_n(x)=x^n$ en $[0,1]$. Para $0\le x<1$, $x^n\to0$; en $x=1$, $1^n=1$. El límite puntual es la función $f$ que vale $0$ en $[0,1)$ y $1$ en $1$, discontinua. La convergencia no es uniforme: para cada $n$, el punto $x_n=2^{-1/n}$ cumple $x_n^n=\tfrac12$, así que $d_\infty(f_n,f)\ge\tfrac12$; de hecho $d_\infty(f_n,f)=\sup_{[0,1)}x^n=1$. Este nuevo habitante del zoológico ilustra la hipótesis «la convergencia es uniforme» del [Teorema 10.3](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#top10-limite-uniforme): sin ella, el límite de continuas puede ser discontinuo.

> **Laboratorio interactivo: La sucesión xⁿ en [0, 1]: converge puntualmente a una función discontinua; mira la franja del supremo que nunca se cierra**
>
> Sube $n$ y mira la gráfica de $x^n$ hundirse hacia $0$ en $[0,1)$ sin soltar el punto $(1,1)$. La franja de radio $\varepsilon$ alrededor del límite $f$ es la unión de una franja horizontal sobre $[0,1)$ y un trocito en $x=1$: ninguna $x^n$ cabe entera, porque cerca de $1$ siempre sube por encima de $\varepsilon$. Mueve también el punto $x_0$: la lectura da el $N$ a partir del cual $x_0^n<\varepsilon$, que es $\ln\varepsilon/\ln x_0$ y crece sin cota cuando $x_0\to1$. Ese $N$ que depende del punto es la convergencia puntual sin la uniforme.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#10-lab-2

*Diagrama: **La sucesión $x^n$ en $[0,1]$.** Las gráficas de $x$, $x^2$, $x^5$, $x^{10}$, $x^{30}$ y $x^{100}$, cada vez más pegadas al eje horizontal salvo cerca de $1$, donde todas suben al punto $(1,1)$. El límite puntual, en naranja: el segmento $[0,1)$ sobre el eje, con un círculo vacío en $(1,0)$, y el punto lleno $(1,1)$. Una franja verde de alto $\varepsilon=0{,}2$ sobre el límite: la curva $x^{30}$ se sale de ella en $x>0{,}2^{1/30}\approx0{,}948$.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#10-diagrama-2))

**Teorema 10.3** (el límite uniforme de continuas es continuo). Sea $X$ un espacio topológico y $f_n:X\to\mathbb R$ continuas con $f_n\rightrightarrows f$. Entonces $f$ es continua.

La idea: para acercar $f(y)$ a $f(x)$ se da un rodeo por una $f_N$ fija, que está uniformemente cerca de $f$ y es continua. Es el argumento de «$\varepsilon/3$».

**Demostración · [Teorema 10.3](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#top10-limite-uniforme).** Sean $x\in X$ y $\varepsilon>0$. Por la convergencia uniforme hay $N$ con $|f_N(z)-f(z)|<\varepsilon/3$ para todo $z\in X$. Como $f_N$ es continua en $x$, hay una vecindad $U$ de $x$ con $|f_N(y)-f_N(x)|<\varepsilon/3$ para $y\in U$. Para $y\in U$,

$$
|f(y)-f(x)|\le|f(y)-f_N(y)|+|f_N(y)-f_N(x)|+|f_N(x)-f(x)|<\tfrac\varepsilon3+\tfrac\varepsilon3+\tfrac\varepsilon3=\varepsilon .\tag{10.3}
$$

Así $f$ es continua en $x$, y $x$ es cualquiera. $\blacksquare$

∎

**Corolario 10.4** (xⁿ no converge uniformemente en [0, 1]). Si $x^n$ convergiera uniformemente en $[0,1]$, lo haría a su límite puntual, que es discontinuo; por el [Teorema 10.3](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#top10-limite-uniforme), eso es imposible.

El teorema solo usa la topología de $X$, no una métrica: vale en cualquier espacio. Las series de funciones y el criterio M de Weierstrass, que dan convergencia uniforme en la práctica, están en [Sucesiones y series, cap. 7](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html).

*Diagrama: **El argumento de $\varepsilon/3$.** Dos curvas: la del límite $f$, en naranja, y una $f_N$, en azul, dentro de la franja de alto $\varepsilon/3$ alrededor de $f$. Dos puntos cercanos $x$ e $y$ en el eje horizontal. Tres tramos verticales marcados: de $f(y)$ a $f_N(y)$ (menos de $\varepsilon/3$, por la uniforme), de $f_N(y)$ a $f_N(x)$ (menos de $\varepsilon/3$, por la continuidad de $f_N$) y de $f_N(x)$ a $f(x)$ (menos de $\varepsilon/3$, por la uniforme). Juntos, menos de $\varepsilon$.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#10-diagrama-3))

## La métrica del supremo y la completitud de C[a, b]

**Definición 10.5** (B(X), C_b(X) y C[a, b]). Para un conjunto $X$, $B(X)$ es el conjunto de las funciones acotadas $X\to\mathbb R$ con la **métrica del supremo** (*sup metric*) $d_\infty(f,g)=\|f-g\|_\infty$, donde $\|f\|_\infty=\sup_{x\in X}|f(x)|$. Si $X$ es un espacio topológico, $C_b(X)\subseteq B(X)$ son las continuas y acotadas. $C[a,b]$ son las continuas en $[a,b]$; como $[a,b]$ es compacto, todas son acotadas ([cap. 3](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html)) y $C[a,b]=C_b([a,b])$.

Que $d_\infty$ sea una métrica en $B(X)$ se vio en el [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html). Ahora, su propiedad más importante.

**Teorema 10.6** (completitud de B(X) y de C[a, b]). (a) $(B(X),d_\infty)$ es completo. (b) $C_b(X)$ es cerrado en $B(X)$, y por lo tanto completo. (c) En particular, $C[a,b]$ con la métrica del supremo es completo.

La idea: una sucesión de Cauchy en $d_\infty$ es de Cauchy en cada punto, y la completitud de $\mathbb R$ da un límite punto a punto. Luego se ve que la convergencia a ese límite es uniforme, con el mismo $N$ de Cauchy, y el [Teorema 10.3](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#top10-limite-uniforme) conserva la continuidad.

**Demostración · [Teorema 10.6](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#top10-completitud).** (a) Sea $(f_n)$ de Cauchy en $B(X)$. Para cada $x$, $|f_n(x)-f_m(x)|\le d_\infty(f_n,f_m)$, así que $(f_n(x))$ es de Cauchy en $\mathbb R$, y converge por la completitud de la recta ([Análisis real, cap. 1](https://aaramirez.github.io/mate-analisis-real/01-completitud.html)). Sea $f(x)=\lim_nf_n(x)$.

*La convergencia es uniforme.* Sea $\varepsilon>0$ y $N$ con $d_\infty(f_n,f_m)<\varepsilon$ para $n,m\ge N$. Fija $n\ge N$ y $x\in X$: para todo $m\ge N$, $|f_n(x)-f_m(x)|<\varepsilon$, y al hacer $m\to\infty$ queda $|f_n(x)-f(x)|\le\varepsilon$. Como $x$ es cualquiera, $\sup_x|f_n(x)-f(x)|\le\varepsilon$ para todo $n\ge N$.

*El límite está en $B(X)$.* Con $\varepsilon=1$ y $n=N$: $|f(x)|\le|f_N(x)|+1\le\|f_N\|_\infty+1$ para todo $x$, así que $f$ es acotada. Entonces $f\in B(X)$ y $d_\infty(f_n,f)\le\varepsilon$ para $n\ge N$: $f_n\to f$ en $B(X)$.

(b) Si $f_n\in C_b(X)$ y $f_n\to f$ en $B(X)$, la convergencia es uniforme y $f$ es continua por el [Teorema 10.3](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#top10-limite-uniforme). Así $C_b(X)$ contiene los límites de sus sucesiones: es cerrado. Un subespacio cerrado de un completo es completo, porque una sucesión de Cauchy en él converge en el espacio grande y el límite se queda adentro ([cap. 2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html)).

(c) Es (b) con $X=[a,b]$. $\blacksquare$

∎

*Diagrama: **La demostración de que $C[a,b]$ es completo.** Un diagrama de flujo de cinco pasos. «$(f_n)$ de Cauchy en $d_\infty$» → «en cada $x$, $(f_n(x))$ es de Cauchy en ℝ» → «ℝ completo: existe $f(x)=\lim f_n(x)$» → «hacer $m\to\infty$ en $|f_n(x)-f_m(x)|<\varepsilon$: la convergencia es uniforme» → «el límite uniforme de continuas es continuo: $f\in C[a,b]$». Al costado, en gris, dónde se usa cada hipótesis: la completitud de ℝ en el tercer paso y la continuidad en el último.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#10-diagrama-4))

La métrica importa: con otra distancia, el mismo conjunto deja de ser completo.

**Ejemplo 10.7** (C[0, 1] con la distancia integral no es completo). Sea $d_1(f,g)=\int_0^1|f-g|$, otra métrica en $C[0,1]$. Sea $f_n$ la función que vale $0$ en $[0,\tfrac12]$, $1$ en $[\tfrac12+\tfrac1n,1]$ y es lineal entre medio. Para $m>n$, $f_n$ y $f_m$ solo difieren en $[\tfrac12,\tfrac12+\tfrac1n]$, donde la diferencia es a lo más $1$: $d_1(f_n,f_m)\le1/n$, y la sucesión es de Cauchy. Si convergiera a una continua $g$, entonces $\int_0^{1/2}|g|=\int_0^{1/2}|f_n-g|\le d_1(f_n,g)\to0$, así que $g=0$ en $[0,\tfrac12]$ por ser continua; y para cada $\delta>0$, $\int_{1/2+\delta}^1|1-g|\le d_1(f_n,g)$ para $n>1/\delta$, así que $g=1$ en $(\tfrac12,1]$. Una tal $g$ salta en $\tfrac12$: no es continua. La sucesión no tiene límite en $C[0,1]$.

Completar $C[0,1]$ con la distancia $d_1$ produce el espacio $L^1$ de la integral de Lebesgue ([Teoría de la medida, cap. 8](https://aaramirez.github.io/medida/08-espacios-lp.html)). Con $d_\infty$ no hace falta completar nada.

La completitud de $C[a,b]$ es lo que hace funcionar el teorema del punto fijo de Banach del [cap. 2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html) en espacios de funciones. Para la ecuación $y'=y$, $y(0)=1$, la **iteración de Picard** (*Picard iteration*) aplica $T(y)(t)=1+\int_0^ty(s)\,ds$ a la constante $1$ y produce $1$, $1+t$, $1+t+\tfrac{t^2}2$, …, las sumas parciales de la serie de $e^t$. En $C[0,h]$ con $h<1$, $d_\infty(Ty,Tz)\le h\,d_\infty(y,z)$: $T$ es una contracción en un espacio completo, y su único punto fijo es $e^t$.

Otra consecuencia separa a $C[0,1]$ de $\mathbb R^n$. La bola cerrada $B[0,1]$ de $C[0,1]$ es cerrada y acotada, pero no es compacta: la sucesión $x^n$ está en ella, y ninguna subsucesión converge uniformemente, porque su límite puntual es discontinuo. Heine-Borel es un teorema de dimensión finita; su sustituto en $C[a,b]$, el teorema de Arzelà-Ascoli, se enuncia en la última sección.

## La topología de la convergencia puntual como topología producto

Una función $f:X\to\mathbb R$ es lo mismo que una familia de números $(f(x))_{x\in X}$, uno por cada punto: un elemento del producto $\mathbb R^X=\prod_{x\in X}\mathbb R$, con la proyección $\pi_x(f)=f(x)$, que es evaluar en $x$.

**Definición 10.8** (topología de la convergencia puntual). La **topología de la convergencia puntual** (*topology of pointwise convergence*) en $\mathbb R^X$ es la topología producto del [cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html): la menor en la que todas las evaluaciones $\pi_x$ son continuas. Sus abiertos básicos alrededor de $f$ son

$$
W(f;x_1,\dots,x_k;\varepsilon)=\{g:\ |g(x_i)-f(x_i)|<\varepsilon,\ i=1,\dots,k\},\tag{10.4}
$$

con finitos puntos $x_1,\dots,x_k$ y $\varepsilon>0$.

Un abierto básico solo pone condiciones en finitos puntos: es una franja de ancho $2\varepsilon$ solo sobre $x_1,\dots,x_k$, y en el resto del dominio deja a $g$ hacer lo que quiera.

**Teorema 10.9** (convergencia en el producto). Una sucesión $(f_n)$ converge a $f$ en la topología producto de $\mathbb R^X$ si y solo si converge puntualmente.

**Demostración · [Teorema 10.9](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#top10-puntual-es-producto).** (⇒) Cada $\pi_x$ es continua, y una función continua lleva sucesiones convergentes en convergentes: $f_n(x)=\pi_x(f_n)\to\pi_x(f)=f(x)$.

(⇐) Sea $W$ un abierto que contiene a $f$; contiene un básico $W(f;x_1,\dots,x_k;\varepsilon)$. Para cada $i$ hay $N_i$ con $|f_n(x_i)-f(x_i)|<\varepsilon$ si $n\ge N_i$. Con $N=\max_iN_i$, que existe porque los puntos son finitos, $f_n\in W$ para todo $n\ge N$. $\blacksquare$

∎

La demostración muestra dónde está la diferencia con la uniforme: el máximo de finitos $N_i$ siempre existe; el supremo de infinitos, no. La uniforme pide un $N$ para todos los puntos a la vez, la producto solo para finitos.

*Diagrama: **Un abierto básico de la topología producto.** El eje $x$ de $0$ a $1$ con tres puntos $x_1$, $x_2$, $x_3$. Sobre cada uno, una ventana vertical corta de alto $2\varepsilon$ alrededor de $f(x_i)$, en verde. La función $f$ en negro pasa por el centro de las tres ventanas. Una segunda función $g$, en naranja, pasa por las tres ventanas pero entre ellas sube y baja hasta salirse de la figura: está en el abierto básico y a distancia del supremo enorme de $f$.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#10-diagrama-5))

> **Laboratorio interactivo: La convergencia puntual como producto: elige finitos puntos x₁, …, xₖ y mira el abierto básico, una franja solo sobre esos puntos, y las funciones muy distintas que caben dentro**
>
> Elige cuántos puntos $k$ (de 1 a 6) y muévelos; elige el radio $\varepsilon$. Las ventanas verdes son el abierto básico $W(f;x_1,\dots,x_k;\varepsilon)$ alrededor de $f(x)=\operatorname{sen}(2\pi x)$. Pulsa «Otra función» para ver una $g$ que pasa por todas las ventanas, construida como $f$ más un término que se anula en cada $x_i$. La lectura da la distancia del supremo $d_\infty(f,g)$: puede ser grande aunque $g$ esté en el abierto básico. Ningún abierto de la producto es una franja completa.
>
> Arrastra una ventana verde a los lados para mover su punto xᵢ.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#10-lab-3

En particular, la topología producto no viene de la métrica del supremo. Si $X$ es no numerable, no viene de ninguna métrica.

**Proposición 10.10** (ℝ^[0,1] no es metrizable). Si $X$ es no numerable, $\mathbb R^X$ con la topología producto no es primer numerable en ningún punto, y por lo tanto no es metrizable.

**Demostración · [Proposición 10.10](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#top10-no-metrizable).** Basta verlo en la función $0$, porque las traslaciones $g\mapsto g+f$ son homeomorfismos. Sea $\{U_n\}$ una familia numerable de vecindades de $0$; cada $U_n$ contiene un básico $W(0;F_n;\varepsilon_n)$ con $F_n$ finito. La unión $F=\bigcup_nF_n$ es numerable, así que hay $x\in X\setminus F$. La vecindad $V=\{g:\ |g(x)|<1\}$ de $0$ no contiene a ningún $U_n$: la función que vale $2$ en $x$ y $0$ en el resto está en $W(0;F_n;\varepsilon_n)\subseteq U_n$ y no en $V$. Así ninguna familia numerable es una base de vecindades de $0$. Como todo espacio métrico es primer numerable, con las bolas $B(0,1/n)$ ([cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html)), $\mathbb R^X$ no es metrizable. $\blacksquare$

∎

El subespacio $C[0,1]$ tampoco es cerrado en $\mathbb R^{[0,1]}$: $x^n$ converge en la producto a una función discontinua. Cuál es su clausura es el [Ejercicio 10.8](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#top10-ejr-8). Del lado bueno, el teorema de Tijonov del [cap. 8](https://aaramirez.github.io/mate-topologia/08-compacidad.html) dice que $[-1,1]^X$, las funciones con $|f|\le1$, es compacto en la topología producto, para cualquier $X$: la topología puntual tiene pocos abiertos y muchos compactos.

> **Laboratorio interactivo: Puntual o uniforme: para xⁿ en [0, 1/2], n·x·e^(−nx) y sen(x/n), predice el tipo de convergencia y luego mira la franja del supremo cerrarse o no**
>
> Elige la sucesión y pulsa tu predicción: «uniforme», «solo puntual» o «ninguna». Después sube $n$: la gráfica muestra $f_n$, su límite puntual y la franja de alto $d_\infty(f_n,f)$, y la lectura dice si la franja se cierra. Para $\operatorname{sen}(x/n)$ puedes cambiar el largo $L$ del intervalo $[0,L]$: en cada intervalo acotado la franja se cierra, pero cuanto más largo el intervalo, más tarda, y en toda la recta no se cierra nunca.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#10-lab-4

*Diagrama: **Tres topologías en el mismo conjunto de funciones.** Tres franjas horizontales, de la más gruesa a la más fina: «puntual (producto)», con abiertos básicos que miran finitos puntos; «compacto-abierta», que mira compactos; «uniforme (métrica del supremo)», que mira todo el dominio. Flechas hacia arriba: «converge uniformemente ⇒ converge en compactos ⇒ converge puntualmente». A la derecha, los ejemplos que separan: $x^n$ en $[0,1]$ (puntual, no uniforme) y $x/n$ en $\mathbb R$ (uniforme en compactos, no uniforme). Una nota: si el dominio es compacto, las dos de abajo coinciden.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#10-diagrama-6))

## El teorema de aproximación de Weierstrass: los polinomios son densos

**Teorema 10.11** (aproximación de Weierstrass). Para toda $f\in C[a,b]$ y todo $\varepsilon>0$ hay un polinomio $p$ con $\|f-p\|_\infty<\varepsilon$. Es decir, los polinomios son densos en $C[a,b]$ con la métrica del supremo.

Karl Weierstrass lo publicó en 1885. Una demostración constructiva, de Serguéi Bernstein (1912), usa los **polinomios de Bernstein** (*Bernstein polynomials*) de $f$ en $[0,1]$:

$$
B_nf(x)=\sum_{k=0}^n f\!\left(\tfrac kn\right)\binom nk x^k(1-x)^{n-k},\tag{10.5}
$$

un promedio de los valores $f(k/n)$ con los pesos de una binomial de parámetro $x$. La prueba de que $B_nf\rightrightarrows f$ está en [Sucesiones y series, cap. 8](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html); un cambio de variable lineal lleva $[0,1]$ a cualquier $[a,b]$. El laboratorio de la primera sección muestra el teorema en acción.

**Corolario 10.12** (C[a, b] es separable). Los polinomios con coeficientes racionales forman un subconjunto numerable y denso de $C[a,b]$.

**Demostración · [Corolario 10.12](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#top10-separable).** Son numerables: los de grado $\le n$ se identifican con $\mathbb Q^{n+1}$, numerable, y la unión numerable de numerables es numerable ([Lógica y conjuntos, cap. 9](https://aaramirez.github.io/mate-logica-y-conjuntos/09-cardinalidad.html)). Densos: dados $f$ y $\varepsilon$, Weierstrass da $p=\sum_{k=0}^nc_kx^k$ con $\|f-p\|_\infty<\varepsilon/2$. Sea $M=\max(|a|,|b|,1)$; elige racionales $r_k$ con $|c_k-r_k|<\varepsilon/(2(n+1)M^n)$. Para $q=\sum r_kx^k$ y $x\in[a,b]$, $|p(x)-q(x)|\le\sum_k|c_k-r_k|M^k<\varepsilon/2$. Así $\|f-q\|_\infty<\varepsilon$. $\blacksquare$

∎

Por el [cap. 5](https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html), en un espacio métrico separable equivale a segundo numerable: $C[a,b]$ es un espacio métrico completo y separable, lo que se llama un **espacio polaco** (*Polish space*). $B([0,1])$, en cambio, no es separable: es el [Ejercicio 10.5](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#top10-ejr-5).

La hipótesis «intervalo compacto» no se puede quitar. En $\mathbb R$ entero, si $p$ es un polinomio no constante, $|p(x)|\to\infty$ y $\sup_{\mathbb R}|\operatorname{sen}x-p(x)|=\infty$: ningún polinomio no constante queda a distancia finita de $\operatorname{sen}x$, y una constante queda a distancia al menos $1$. En un intervalo largo pasa algo intermedio, que la práctica mide.

*Diagrama: **Dos maneras de acercarse a $|x-1/2|$ con polinomios.** Tres paneles, para grados $5$, $20$ y $80$, con la función en negro. En azul, el polinomio de Bernstein $B_nf$, que se queda por encima de la esquina; en verde, el ajuste de Chebyshev de la práctica, pegado a la curva. Debajo de cada panel, la distancia del supremo: Bernstein $0{,}1875$; $0{,}0881$ y $0{,}0445$ (baja como $1/\sqrt n$); Chebyshev $0{,}0587$; $0{,}0149$ y $0{,}0039$ (baja como $1/n$).* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#10-diagrama-7))

### Práctica (en la terminal): Polinomios que se acercan en la métrica del supremo

Vas a ajustar polinomios de grado $5$, $20$ y $80$ a $|x-1/2|$ en $[0,1]$ y a $\operatorname{sen}x$ en $[0,100]$ con `numpy.polynomial.Chebyshev.fit`, que trabaja en la base de los polinomios de Chebyshev y no se vuelve inestable con grados altos, y medir la distancia del supremo en una malla fina. Trabaja en la carpeta `topologia` del [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html), con el entorno activado:

```
# Windows
cd $HOME\topologia
.venv\Scripts\activate

# macOS y Linux
cd ~/topologia
source .venv/bin/activate
```

1. Guarda este programa como `aproximar_chebyshev.py` y ejecútalo con `python aproximar_chebyshev.py`.

```
"""Densidad de los polinomios en C[a, b]: distancia del supremo entre una función y su ajuste de Chebyshev.

Uso: python aproximar_chebyshev.py
"""
import numpy as np
import matplotlib.pyplot as plt
from numpy.polynomial import Chebyshev

def distancia_sup(f, a, b, n, puntos=20_001):
    """Ajusta un polinomio de grado n por mínimos cuadrados y mide sup |f - p| en una malla fina."""
    x = np.linspace(a, b, 4 * n + 400)
    p = Chebyshev.fit(x, f(x), deg=n)          # en la base de Chebyshev, estable con grado alto
    malla = np.linspace(a, b, puntos)
    return p, np.abs(f(malla) - p(malla)).max()

def valor_abs(x):
    return np.abs(x - 0.5)

print("|x - 1/2| en [0, 1]")
ajustes = {}
for n in (5, 20, 80):
    p, d = distancia_sup(valor_abs, 0, 1, n)
    ajustes[n] = p
    print(f"  grado {n:3d}: d_inf = {d:.5f}")

print("sen x en [0, 100]")
for n in (5, 20, 80):
    _, d = distancia_sup(np.sin, 0, 100, n)
    print(f"  grado {n:3d}: d_inf = {d:.2e}")

x = np.linspace(0, 1, 1001)
fig, ax = plt.subplots(figsize=(6, 3.5))
ax.plot(x, valor_abs(x), color="black", lw=2, label="|x - 1/2|")
for n, p in ajustes.items():
    ax.plot(x, p(x), lw=1.2, label=f"grado {n}")
ax.legend()
ax.set_title("Polinomios que se acercan en la métrica del supremo")
fig.tight_layout()
plt.savefig("aproximar_chebyshev.png")
plt.show()
```

2. Cambia los grados o el intervalo de $\operatorname{sen}x$ (prueba $[0,200]$) y vuelve a correrlo. En esta máquina, la salida fue:

```
|x - 1/2| en [0, 1]
  grado   5: d_inf = 0.05873
  grado  20: d_inf = 0.01485
  grado  80: d_inf = 0.00391
sen x en [0, 100]
  grado   5: d_inf = 1.14e+00
  grado  20: d_inf = 1.12e+00
  grado  80: d_inf = 2.43e-10
```

**Qué observar:** en $[0,1]$ la distancia del supremo baja hacia cero, como dice la densidad, aproximadamente como $0{,}3/n$: cada vez que el grado se multiplica por 4, el error se divide por 4. El peor punto es la esquina $x=1/2$, donde $|x-1/2|$ no es derivable. Con $\operatorname{sen}x$ en $[0,100]$, que da unas 16 vueltas, los grados $5$ y $20$ no bajan del error $1$: un polinomio de grado $n$ tiene a lo más $n-1$ máximos y mínimos y no alcanza a seguir 32 de ellos. El grado $80$ ya lo copia, con un error de $10^{-10}$. Cuanto más largo el intervalo, más grado hace falta, y en $\mathbb R$ entero ningún polinomio no constante queda a distancia finita de $\operatorname{sen}x$.

## La topología compacto-abierta, en una sección

Entre la puntual, que mira finitos puntos, y la uniforme, que mira todo el dominio, hay una topología que mira compactos y que tiene sentido para funciones entre espacios topológicos cualesquiera, sin métrica.

**Definición 10.13** (topología compacto-abierta). Sean $X$, $Y$ espacios topológicos y $C(X,Y)$ las funciones continuas de $X$ en $Y$. Para $K\subseteq X$ compacto y $U\subseteq Y$ abierto, sea $V(K,U)=\{f\in C(X,Y):\ f(K)\subseteq U\}$. La **topología compacto-abierta** (*compact-open topology*) es la que tiene a los $V(K,U)$ como subbase ([cap. 4](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html)).

Un $V(K,U)$ es la condición «la gráfica de $f$ sobre $K$ pasa por dentro de la caja $K\times U$». Con $K$ un punto, $V(\{x\},U)$ es una condición sobre $f(x)$: la compacto-abierta contiene a la puntual. Cuando $Y$ es métrico, se conoce otra descripción.

**Teorema 10.14** (compacto-abierta y convergencia uniforme en compactos). Si $(Y,d)$ es métrico, la topología compacto-abierta en $C(X,Y)$ es la de la convergencia uniforme en compactos: $f_n\to f$ si y solo si $\sup_{x\in K}d(f_n(x),f(x))\to0$ para cada compacto $K\subseteq X$. Si $X$ es compacto, coincide con la de la métrica del supremo.

La idea de la demostración: una caja $V(K,U)$ que contiene a $f$ deja un margen positivo entre el compacto $f(K)$ y el complemento de $U$ (el número de Lebesgue del [cap. 3](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html)), y una franja de ese ancho sobre $K$ cabe en la caja. Al revés, una franja de ancho $\varepsilon$ sobre $K$ se arma con finitas cajas: se parte $K$ en finitos compactos donde $f$ varía menos de $\varepsilon/3$. Los detalles están en el §46 del libro *Topology* de James Munkres.

*Diagrama: **Un abierto subbásico $V(K,U)$ de la compacto-abierta.** Un plano con el eje $X$ abajo y el eje $Y$ a la izquierda. Sobre el compacto $K=[0{,}3;\ 0{,}6]$ del eje horizontal y el abierto $U=(0{,}4;\ 0{,}9)$ del vertical, la caja $K\times U$ en verde. Una función $f$, en azul, cuya gráfica sobre $K$ queda dentro de la caja: $f\in V(K,U)$. Otra, en naranja, que se sale de la caja por arriba: no está. Fuera de $K$, las dos hacen lo que quieren.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#10-diagrama-8))

La compacto-abierta es la topología con la que las homotopías del álgebra se vuelven caminos: si $X$ es localmente compacto y de Hausdorff, una función continua $H:X\times[0,1]\to Y$ es lo mismo que un camino continuo $t\mapsto H(\cdot,t)$ en $C(X,Y)$. Esta **ley exponencial** (*exponential law*) es la puerta del grupo fundamental y de la homotopía, que están en [Teoría de categorías](https://aaramirez.github.io/mate-teoria-de-categorias/temario.html).

## Lo que sigue: Arzelà-Ascoli, Stone-Weierstrass y Baire

Tres teoremas continúan este capítulo en [Análisis funcional](https://aaramirez.github.io/mate-analisis-funcional/temario.html), donde se demuestran. Se enuncian aquí para ver a dónde lleva la topología de los espacios de funciones.

**Arzelà-Ascoli.** Si $K$ es un espacio métrico compacto, un subconjunto $\mathcal F\subseteq C(K)$ tiene clausura compacta si y solo si es acotado y **equicontinuo** (*equicontinuous*): para cada $\varepsilon$ hay un $\delta$ que sirve para todas las funciones de $\mathcal F$ a la vez. Es el Heine-Borel de los espacios de funciones; la sucesión $x^n$ no es equicontinua en $1$, y por eso la bola de $C[0,1]$ no es compacta.

**Stone-Weierstrass.** Si $K$ es compacto y de Hausdorff, toda subálgebra de $C(K)$ que contiene a las constantes y **separa puntos** (para $x\neq y$ tiene una $f$ con $f(x)\neq f(y)$) es densa. Los polinomios en $[a,b]$ son un caso; los polinomios trigonométricos en el círculo $S^1$, otro.

**Baire.** En un espacio métrico completo, una unión numerable de cerrados sin interior no tiene interior. Aplicado a $C[0,1]$, que es completo por el [Teorema 10.6](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#top10-completitud), dice que las funciones continuas que no son derivables en ningún punto forman un conjunto denso (Banach, 1931): la función «típica» de $C[0,1]$ no tiene derivada en ninguna parte.

*Diagrama: **A dónde lleva $C[a,b]$.** Un mapa con la caja central «$C[a,b]$ completo, separable, con los polinomios densos» y tres ramas hacia Análisis funcional: «Arzelà-Ascoli» (qué conjuntos de funciones son compactos), «Stone-Weierstrass» (qué álgebras son densas) y «Baire» (qué propiedades son típicas). Otras dos ramas: «ecuaciones diferenciales» (Picard, punto fijo en $C[0,h]$) y «redes neuronales» (aproximación universal).* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#10-diagrama-9))

*Diagrama: **El recorrido del curso en una figura.** Una fila de diez casillas, una por capítulo, con el tema de cada capítulo en una palabra, de «métricos» a «funciones», agrupadas en las cuatro partes del temario. Sobre algunas casillas, los habitantes del zoológico que entraron en ellas: $\mathbb Q$, la métrica discreta y Hamming en el 1; Sierpinski, la cofinita y Sorgenfrey en el 4; el toro, la banda de Möbius y la recta con dos orígenes en el 5; el seno y el peine del topólogo en el 7, y $x^n$ en el 10. Una flecha final, «lo que sigue», apunta a Análisis funcional, Geometría diferencial y Teoría de la medida.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html#10-diagrama-10))

> **En la práctica.** **Aproximar funciones es aproximar en la métrica del supremo.** Las bibliotecas numéricas no calculan $e^x$ ni $\operatorname{sen}x$ «de verdad»: evalúan un polinomio o un cociente de polinomios elegido para que el error del supremo en un intervalo chico quede por debajo de la precisión de la máquina, y el algoritmo de Remez busca el polinomio de grado $n$ que minimiza ese error. `numpy.polynomial.Chebyshev` y el sistema Chebfun, de la Universidad de Oxford, representan funciones por sus desarrollos de Chebyshev con decenas o miles de términos y operan con ellas como con números. El **teorema de aproximación universal** (*universal approximation theorem*) de las redes neuronales (Cybenko, 1989, con activación sigmoide; Hornik, 1991) es un teorema de densidad como el de Weierstrass: las redes de una capa oculta son densas en $C(K)$ para $K\subseteq\mathbb R^n$ compacto, en la métrica del supremo. Dice que la aproximación existe, no cuántas neuronas cuesta ni cómo entrenarla. En el asistente de demostración Lean, mathlib tiene `BoundedContinuousFunction.instCompleteSpace` (la completitud de $C_b(X)$), `polynomialFunctions_closure_eq_top` (Weierstrass) y `ContinuousMap.compactOpen`.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Demuestra que $f_n(x)=\sqrt{x^2+1/n}$ converge uniformemente a $|x|$ en $\mathbb R$.

**Pista.** Multiplica y divide $\sqrt{x^2+1/n}-|x|$ por $\sqrt{x^2+1/n}+|x|$.

**Solución.** $0\le\sqrt{x^2+1/n}-|x|=\dfrac{1/n}{\sqrt{x^2+1/n}+|x|}\le\dfrac{1/n}{\sqrt{1/n}}=\dfrac1{\sqrt n}$, para todo $x$. Así $d_\infty(f_n,|x|)\le1/\sqrt n\to0$. Es un ejemplo de funciones derivables con límite uniforme no derivable.

**Ejercicio 10.2** ★☆☆. Sea $f_n(x)=nxe^{-nx}$ en $[0,1]$. Encuentra su límite puntual, calcula $d_\infty(f_n,0)$ y decide si converge uniformemente. ¿Y en $[a,1]$ con $0<a<1$?

**Pista.** Deriva para hallar el máximo de $f_n$; está en $x=1/n$.

**Solución.** Para $x>0$, $nxe^{-nx}\to0$ porque la exponencial le gana a $n$; en $0$ vale $0$. El límite es $0$. La derivada $ne^{-nx}(1-nx)$ se anula en $x=1/n$, donde $f_n=e^{-1}\approx0{,}368$: $d_\infty(f_n,0)=e^{-1}$ para todo $n$, y no converge uniformemente. En $[a,1]$, para $n>1/a$ la función es decreciente allí y $d_\infty=nae^{-na}\to0$: sí converge uniformemente.

**Ejercicio 10.3** ★★☆. Demuestra que en $C[0,1]$ las métricas $d_\infty$ y $d_1(f,g)=\int_0^1|f-g|$ no son equivalentes: toda bola de $d_1$ contiene una bola de $d_\infty$ con el mismo centro, pero no al revés.

**Pista.** $d_1\le d_\infty$. Para la vuelta, busca funciones con integral chica y supremo $1$.

**Solución.** Como $d_1(f,g)\le d_\infty(f,g)$, la bola $B_\infty(f,r)$ está dentro de $B_1(f,r)$. Al revés, la bola $B_\infty(0,1/2)$ no contiene a ninguna $B_1(0,r)$: la función $g_r$ que vale $1$ en $0$, baja linealmente a $0$ en $[0,r]$ y es $0$ después tiene $d_1(g_r,0)=r/2<r$ y $d_\infty(g_r,0)=1$. Las topologías son distintas, y por eso la completitud de una no se pasa a la otra.

**Ejercicio 10.4** ★★☆. Sea $f\in C[0,1]$ con $\int_0^1f(x)x^n\,dx=0$ para todo $n\ge0$. Demuestra que $f=0$.

**Pista.** Por linealidad, $\int fp=0$ para todo polinomio $p$. Aproxima $f$ por polinomios y mira $\int f^2$.

**Solución.** Sea $p_k$ con $\|f-p_k\|_\infty\to0$ (Weierstrass). Entonces $\left|\int f^2-\int fp_k\right|\le\|f\|_\infty\|f-p_k\|_\infty\to0$, y $\int fp_k=0$, así que $\int_0^1f^2=0$. Como $f^2\ge0$ es continua, $f=0$.

**Ejercicio 10.5** ★★☆. Demuestra que $B([0,1])$ con la métrica del supremo no es separable.

**Pista.** Para $t\in[0,1]$, mira la función característica de $[0,t]$.

**Solución.** Las funciones $\chi_t=\chi_{[0,t]}$, $t\in[0,1]$, son acotadas y $d_\infty(\chi_s,\chi_t)=1$ si $s\neq t$. Las bolas $B(\chi_t,1/2)$ son disjuntas y no numerables. Un conjunto denso tiene un punto en cada una, así que no es numerable.

**Ejercicio 10.6** ★★☆. Sea $f_n(x)=x/n$ en $\mathbb R$. Demuestra que converge a $0$ uniformemente en cada compacto y no uniformemente en $\mathbb R$.

**Pista.** En $[-M,M]$, $|x/n|\le M/n$.

**Solución.** Un compacto $K$ está en algún $[-M,M]$, y $\sup_K|x/n|\le M/n\to0$. En $\mathbb R$, $\sup|x/n|=\infty$ para todo $n$. Converge en la compacto-abierta y no en la métrica del supremo (que en $C(\mathbb R)$ solo tiene sentido para las acotadas, o con el valor $\infty$ permitido).

**Ejercicio 10.7** ★★★. **Teorema de Dini.** Sean $K$ compacto, $f_n,f\in C(K)$ con $f_1\ge f_2\ge\cdots$ y $f_n\to f$ puntualmente. Demuestra que $f_n\rightrightarrows f$. ¿Qué hipótesis falla para $x^n$ en $[0,1]$?

**Pista.** Para $\varepsilon>0$, los conjuntos $U_n=\{x:\ f_n(x)-f(x)<\varepsilon\}$ son abiertos, crecen con $n$ y recubren $K$.

**Solución.** Los $U_n$ son abiertos porque $f_n-f$ es continua; crecen porque $f_n-f$ decrece; recubren porque $f_n(x)-f(x)\to0$. Por compacidad, finitos bastan, y por crecer, uno solo: $K=U_N$. Entonces $0\le f_n-f<\varepsilon$ en $K$ para todo $n\ge N$. Con $x^n$ en $[0,1]$ la sucesión es decreciente y $[0,1]$ es compacto, pero el límite no es continuo.

**Ejercicio 10.8** ★★★. Demuestra que $C[0,1]$ es denso en $\mathbb R^{[0,1]}$ con la topología producto: toda función, aun la más discontinua, es «límite» de continuas en la topología puntual.

**Pista.** Un abierto básico alrededor de $g$ solo mira finitos puntos $x_1<\cdots<x_k$. Une los puntos $(x_i,g(x_i))$ con segmentos.

**Solución.** Sea $W(g;x_1,\dots,x_k;\varepsilon)$ un abierto básico, con $x_1<\cdots<x_k$. La función $h$ que vale $g(x_i)$ en cada $x_i$, es lineal entre puntos consecutivos y constante antes de $x_1$ y después de $x_k$ es continua y está en el abierto. Todo abierto no vacío tiene una continua: $C[0,1]$ es denso. Como el espacio no es metrizable, eso no implica que toda $g$ sea límite de una **sucesión** de continuas; de hecho, los límites puntuales de sucesiones de continuas (las funciones de la primera clase de Baire) son muchas menos.

## Con la IA

### Prompt para la IA: Ponme a prueba con sucesiones de funciones

```
Dame una sucesión de funciones en un intervalo (con parámetros, potencias, exponenciales o funciones trigonométricas). Yo diré su límite puntual, calcularé la distancia del supremo al límite y decidiré si la convergencia es uniforme. Corrige cada paso, y si me equivoco, dame un punto $x_n$ que muestre por qué la franja no se cierra.
```

### Prompt para la IA: Revisa mi demostración de completitud

```
Te voy a pasar una demostración de que un espacio de funciones con alguna métrica es completo (o de que no lo es). Revisa que el límite puntual exista, que la convergencia al límite sea en la métrica del espacio y no solo puntual, y que el límite pertenezca al espacio. Señala el primer error sin darme la demostración correcta.
```

## La idea clave

Las funciones son puntos de un espacio, y la convergencia depende de la topología. La puntual es la topología producto de $\mathbb R^X$: mira finitos puntos, no es metrizable si $X$ es no numerable y deja que el límite de continuas sea discontinuo, como $x^n$ en $[0,1]$. La uniforme viene de la métrica del supremo: conserva la continuidad, hace de $C[a,b]$ un espacio completo y, por el teorema de Weierstrass, los polinomios son densos en él. La compacto-abierta las extiende a funciones entre espacios sin métrica. **Las funciones también son puntos: con la métrica del supremo, C[a, b] es un espacio completo donde los polinomios son densos.**

## Pruébate

### Pruébate

- **¿Qué diferencia a la convergencia uniforme de la puntual?**
  Respuesta: En la uniforme el mismo $N$ sirve para todos los $x$; equivale a que $d_\infty(f_n,f)\to0$.
- **¿Por qué $x^n$ no converge uniformemente en $[0,1]$?**
  Respuesta: Porque su límite puntual es discontinuo, y el límite uniforme de continuas es continuo.
- **¿Converge $x^n$ uniformemente en $[0,1/2]$?**
  Respuesta: Sí: $d_\infty(x^n,0)=2^{-n}\to0$.
- **¿Qué espacio se obtiene al completar $C[0,1]$ con la distancia $\int|f-g|$?**
  Respuesta: El espacio $L^1$ de la integral de Lebesgue.
- **¿Qué topología sobre $\mathbb R^X$ corresponde a la convergencia puntual?**
  Respuesta: La topología producto.
- **¿Son densos los polinomios en las funciones continuas y acotadas de $\mathbb R$ con la métrica del supremo?**
  Respuesta: No: ningún polinomio no constante está a distancia finita de $\operatorname{sen}x$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el algoritmo de Remez y cómo encuentra el polinomio de mejor aproximación en la métrica del supremo?
   Pista: busca «Remez exchange algorithm minimax polynomial».
2. ¿Qué es el fenómeno de Runge y por qué interpolar en nodos equiespaciados puede alejarse de la función al subir el grado?
   Pista: busca «Runge phenomenon Chebyshev nodes».
3. ¿Qué dice el teorema de alternancia de Chebyshev sobre el error del mejor polinomio aproximante?
   Pista: busca «Chebyshev equioscillation theorem».
4. ¿Cómo construyó Weierstrass una función continua que no es derivable en ningún punto?
   Pista: busca «Weierstrass function nowhere differentiable».
5. ¿Qué son las funciones de la primera clase de Baire y por qué un límite puntual de continuas tiene puntos de continuidad?
   Pista: busca «Baire class one functions points of continuity».

## Para saber más

### Para saber más

- [Uniform convergence](https://en.wikipedia.org/wiki/Uniform_convergence) · la convergencia uniforme, su historia y sus consecuencias, en inglés
- [Stone–Weierstrass theorem](https://en.wikipedia.org/wiki/Stone%E2%80%93Weierstrass_theorem) · el teorema de Weierstrass y su generalización, en inglés
- [Bernstein polynomial](https://en.wikipedia.org/wiki/Bernstein_polynomial) · los polinomios de Bernstein y la prueba constructiva, en inglés
- [Compact-open topology](https://en.wikipedia.org/wiki/Compact-open_topology) · la topología compacto-abierta y sus propiedades, en inglés
- [numpy.polynomial.Chebyshev](https://numpy.org/doc/stable/reference/generated/numpy.polynomial.chebyshev.Chebyshev.html) · la serie de Chebyshev de NumPy que usa la práctica, en inglés
- [Approximation Theory and Approximation Practice](https://people.maths.ox.ac.uk/trefethen/ATAP/) · el libro de Trefethen sobre aproximación con Chebyshev y Chebfun, en inglés
- [Universal approximation theorem](https://en.wikipedia.org/wiki/Universal_approximation_theorem) · la densidad de las redes neuronales en C(K), en inglés
- [Karl Weierstrass en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Weierstrass/) · el matemático de la convergencia uniforme y del teorema de aproximación, en inglés
