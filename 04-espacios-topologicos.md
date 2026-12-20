---
titulo: "Espacios topológicos y funciones continuas"
curso: "Topología"
posicion: "Capítulo 04 de 10"
url: https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
