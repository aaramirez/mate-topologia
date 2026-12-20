---
titulo: "Espacios conexos"
curso: "Topología"
posicion: "Capítulo 07 de 10"
url: https://aaramirez.github.io/mate-topologia/07-conexidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
