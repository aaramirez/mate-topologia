---
titulo: "Espacios de funciones y el teorema de aproximación de Weierstrass"
curso: "Topología"
posicion: "Capítulo 10 de 10"
url: https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
