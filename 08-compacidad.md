---
titulo: "Espacios compactos y el teorema de Tijonov"
curso: "Topología"
posicion: "Capítulo 08 de 10"
url: https://aaramirez.github.io/mate-topologia/08-compacidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
