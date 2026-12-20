---
titulo: "Axiomas de separación: Hausdorff, regulares y normales"
curso: "Topología"
posicion: "Capítulo 06 de 10"
url: https://aaramirez.github.io/mate-topologia/06-axiomas-de-separacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
