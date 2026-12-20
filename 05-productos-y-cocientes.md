---
titulo: "Productos, cocientes y axiomas de numerabilidad"
curso: "Topología"
posicion: "Capítulo 05 de 10"
url: https://aaramirez.github.io/mate-topologia/05-productos-y-cocientes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
