---
titulo: "Convergencia, continuidad y completitud"
curso: "Topología"
posicion: "Capítulo 02 de 10"
url: https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
