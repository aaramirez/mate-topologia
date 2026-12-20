---
titulo: "Tabla de contenido"
curso: "Topología"
url: https://aaramirez.github.io/mate-topologia/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
