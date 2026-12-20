---
titulo: "Distancias: Rⁿ y los espacios métricos"
curso: "Topología"
posicion: "Capítulo 01 de 10"
url: https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
