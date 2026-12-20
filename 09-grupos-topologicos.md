---
titulo: "Grupos topológicos"
curso: "Topología"
posicion: "Capítulo 09 de 10"
url: https://aaramirez.github.io/mate-topologia/09-grupos-topologicos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
