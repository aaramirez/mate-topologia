---
titulo: "Compacidad en Rⁿ y en los espacios métricos"
curso: "Topología"
posicion: "Capítulo 03 de 10"
url: https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Compacidad en Rⁿ y en los espacios métricos

*Una función continua en el cuadrado cerrado [0, 1]² alcanza su máximo; en el cuadrado abierto puede no hacerlo, y en la bola cerrada del espacio de funciones C[0, 1] tampoco hay garantía. Lo que separa a los tres casos es la compacidad: poder cubrir el conjunto con un número finito de bolas, por chicas que sean, sin que se escape ningún límite. Este capítulo demuestra el teorema de Heine-Borel en Rⁿ partiendo cubos, la compacidad por sucesiones con Bolzano-Weierstrass, la caracterización de los compactos métricos como los completos y totalmente acotados, y el lema del número de Lebesgue, que convierte lo local en global.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html.

El material de Matemática está en proceso de curado: puede tener errores.

Con las bolas del [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html) y la completitud del [cap. 2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html) se define la propiedad que hace funcionar los teoremas de existencia del análisis: la **compacidad**. En la recta ya se conoce el teorema de Heine-Borel ([Análisis real, cap. 4](https://aaramirez.github.io/mate-analisis-real/04-compactos-y-conexos.html)); aquí se lleva a $\mathbb R^n$ y a cualquier espacio métrico. El [cap. 8](https://aaramirez.github.io/mate-topologia/08-compacidad.html) quitará también la métrica.

## Cubrimientos por abiertos y subcubrimientos finitos

> **Imagínalo así.** Una plaza cuadrada está vigilada por infinitas cámaras; cada una ve un disco abierto y entre todas ven la plaza entera. Si la plaza incluye su borde, siempre se pueden apagar todas menos finitas sin dejar un rincón ciego. Si no lo incluye, las cámaras pueden ser cada vez más miopes, apiñadas contra la orilla que falta, y ninguna cantidad finita alcanza.

En todo el capítulo, $(X,d)$ es un espacio métrico y $K\subseteq X$.

**Definición 3.1** (cubrimiento abierto). Un **cubrimiento abierto** (*open cover*) de $K$ es una familia $\mathcal U=\{U_i\}_{i\in I}$ de abiertos de $X$ con $K\subseteq\bigcup_{i\in I}U_i$. Un **subcubrimiento** (*subcover*) es una subfamilia que todavía cubre a $K$; es **finito** si tiene finitos conjuntos.

**Definición 3.2** (compacto). $K$ es **compacto** (*compact*) si todo cubrimiento abierto de $K$ tiene un subcubrimiento finito. El espacio $(X,d)$ es compacto si $X$ lo es.

Para probar que $K$ es compacto hay que ganarle a **todo** cubrimiento; para probar que no lo es basta uno sin subcubrimiento finito.

**Ejemplo 3.3** (lo finito es compacto). Si $K=\{x_1,\dots,x_m\}$, cada $x_k$ está en algún $U_{i_k}$ del cubrimiento, y $U_{i_1},\dots,U_{i_m}$ bastan.

**Ejemplo 3.4** (el disco abierto no es compacto). Sea $D=B(0,1)\subseteq\mathbb R^2$. Las bolas $U_n=B(0,1-1/n)$, $n\ge2$, cubren $D$: si $\|x\|<1$, hay un $n$ con $\|x\|<1-1/n$. Las $U_n$ crecen, así que una subfamilia finita tiene por unión la de índice mayor $N$, y el punto $(1-\tfrac1{2N},0)\in D$ queda fuera.

*Diagrama: **Un cubrimiento del cuadrado cerrado y un subcubrimiento finito.** El cuadrado $[0,1]^2$ con el borde marcado. Sobre él, unas veinte bolas abiertas de radios distintos, semitransparentes y superpuestas. Nueve de ellas, en verde, ya cubren todo el cuadrado, incluidas las cuatro esquinas; las demás, en gris punteado, sobran. Las bolas de las esquinas sobresalen del cuadrado: un abierto del cubrimiento puede tener puntos fuera de $K$.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-diagrama-1))

> **Laboratorio interactivo: Cubre un cuadrado cerrado con bolas que tú pones y la página busca un subcubrimiento finito; prueba lo mismo con el cuadrado abierto**
>
> Toca el plano para poner bolas con el radio del deslizador (o pulsa «Al azar»). La página marca en naranja los puntos del cuadrado que todavía nadie cubre. Cuando todo está cubierto, «Buscar subcubrimiento» elige bolas una a una, siempre la que cubre más puntos descubiertos, y pinta de verde las que se quedan. En el modo «cuadrado abierto» la familia es infinita: cada punto $x$ del interior tiene su bola de radio igual a la mitad de su distancia al borde; mueve cuántas generaciones de esa familia se dibujan y mira la franja junto al borde que siempre queda sin cubrir.
>
> Modo cerrado: toca el plano para poner una bola (también fuera del cuadrado, para cubrir el borde). Modo abierto: toca un punto para ver qué generación de la familia lo cubre.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-lab-1

Un primer hecho, válido en cualquier espacio métrico, explica por qué el cuadrado abierto perdió.

**Proposición 3.5** (compacto implica cerrado y acotado). Si $K\subseteq X$ es compacto, entonces $K$ es cerrado y acotado.

La idea: bolas que crecen obligan a $K$ a caber en una sola, y abiertos que se acercan a un punto de afuera lo obligan a quedar lejos de él.

**Demostración · [Proposición 3.5](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-compacto-cerrado-acotado).** **Acotado.** Si $K=\varnothing$ no hay nada que probar. Si no, fija $x_0\in X$. Las bolas $B(x_0,n)$, $n\in\mathbb N$, cubren $X$ y por tanto a $K$. Un subcubrimiento finito tiene un índice mayor $N$, y como las bolas crecen, $K\subseteq B(x_0,N)$.

**Cerrado.** Sea $x\notin K$. Para cada $n$, el conjunto $U_n=X\setminus B[x,1/n]$ es abierto, porque la bola cerrada es cerrada ([cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html)). Si $y\in K$, entonces $d(y,x)>0$ y $y\in U_n$ para $n>1/d(y,x)$: los $U_n$ cubren $K$. Un subcubrimiento finito tiene un índice mayor $N$, y como los $U_n$ crecen, $K\subseteq U_N$. Entonces $B(x,1/N)\subseteq B[x,1/N]$ no toca a $K$: el complemento de $K$ es abierto. $\blacksquare$

∎

*Diagrama: **El cuadrado abierto se escapa por el borde.** El cuadrado $(0,1)^2$ con el borde punteado. Dentro, las bolas de la familia $B\bigl(x,\tfrac12 d(x,\partial Q)\bigr)$ en tres generaciones: unas pocas grandes en el centro, más pequeñas hacia afuera y muchas diminutas contra la orilla. Una franja naranja junto al borde queda sin cubrir con las cuatro primeras generaciones. A la derecha, la cuenta: con $k$ generaciones queda descubierta una franja de ancho del orden de $2^{-k}$, nunca cero.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-diagrama-2))

La recíproca de [Proposición 3.5](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-compacto-cerrado-acotado) es falsa en general. El primer contraejemplo ya estaba en el zoológico.

**Observación 3.6** (Zoológico de espacios: la métrica discreta (vuelve del cap. 1)). Sea $X$ un conjunto infinito con la **métrica discreta** $d(x,y)=1$ si $x\neq y$. Todo subconjunto es abierto y cerrado, y $X$ es acotado: $\operatorname{diam}X=1$. Pero $X$ no es compacto: las bolas $B(x,\tfrac12)=\{x\}$ forman un cubrimiento en el que cada bola es la única que cubre a su centro, así que ninguna sobra y no hay subcubrimiento finito. Esta visita ilustra la hipótesis que falta en un espacio métrico general: **cerrado y acotado no basta**. En el [cap. 4](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html) el mismo conjunto vuelve como topología discreta.

## Heine-Borel en Rⁿ: cerrado y acotado

En $\mathbb R^n$, en cambio, la recíproca vale, y es lo que hace útil la compacidad: se reconoce a simple vista. La demostración en la recta parte intervalos por la mitad ([Análisis real, cap. 4](https://aaramirez.github.io/mate-analisis-real/04-compactos-y-conexos.html)); en $\mathbb R^n$ se parten cajas en $2^n$ subcajas.

**Teorema 3.7** (Heine-Borel en ℝⁿ). Un subconjunto $K\subseteq\mathbb R^n$, con la métrica euclídea, es compacto si y solo si es cerrado y acotado.

Hacen falta dos lemas: que las cajas cerradas son compactas, y que un cerrado dentro de un compacto es compacto.

**Lema 3.8** (las cajas cerradas son compactas). Toda caja $Q=[a_1,b_1]\times\cdots\times[a_n,b_n]\subseteq\mathbb R^n$ es compacta.

La idea: si un cubrimiento no tuviera subcubrimiento finito, partir la caja en $2^n$ pedazos dejaría siempre un pedazo «malo»; los pedazos malos se encogen sobre un punto, y el abierto que contiene a ese punto se traga un pedazo entero.

**Demostración · [Lema 3.8](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-caja).** Sea $\mathcal U$ un cubrimiento abierto de $Q$ y supón que ninguna subfamilia finita cubre a $Q$. Sea $Q_0=Q$ y $\delta=\operatorname{diam}Q_0=\bigl(\sum_i(b_i-a_i)^2\bigr)^{1/2}$.

Si $Q_k=\prod_i[a_i^{(k)},b_i^{(k)}]$ no se cubre con finitos conjuntos de $\mathcal U$, parte cada lado en sus dos mitades cerradas. Salen $2^n$ subcajas cerradas cuya unión es $Q_k$. Si cada una se cubriera con una familia finita, la unión de esas $2^n$ familias, finita, cubriría $Q_k$. Así que alguna subcaja tampoco se cubre con finitos: esa es $Q_{k+1}$. Por construcción, $Q_0\supseteq Q_1\supseteq\cdots$ y $\operatorname{diam}Q_k=\delta/2^k$.

Para cada coordenada $i$, los intervalos $[a_i^{(k)},b_i^{(k)}]$ son cerrados, encajados y de largo $(b_i-a_i)/2^k$. Por el principio de los intervalos encajados de la recta ([Análisis real, cap. 1](https://aaramirez.github.io/mate-analisis-real/01-completitud.html)) tienen un punto común $c_i$. El punto $c=(c_1,\dots,c_n)$ está en todas las $Q_k$.

Como $c\in Q$, hay un $U\in\mathcal U$ con $c\in U$, y como $U$ es abierto, $B(c,\varepsilon)\subseteq U$ para algún $\varepsilon>0$. Elige $k$ con $\delta/2^k<\varepsilon$. Si $x\in Q_k$, entonces $d(x,c)\le\operatorname{diam}Q_k<\varepsilon$, porque $c$ también está en $Q_k$. Así $Q_k\subseteq B(c,\varepsilon)\subseteq U$, y el solo conjunto $U$ cubre a $Q_k$. Contradicción. $\blacksquare$

∎

*Diagrama: **Partir la caja: por qué el cuadrado cerrado es compacto.** A la izquierda, $Q_0=[0,1]^2$ partido en cuatro; el cuarto que «no se cubre con finitos» se sombrea. Ese cuarto se parte otra vez y se sombrea uno de sus cuatro, y así cuatro veces, con las cajas $Q_1$, $Q_2$, $Q_3$, $Q_4$ cada vez más oscuras. Todas se cierran sobre un punto $c$. A la derecha, el acercamiento: la bola $B(c,\varepsilon)$ de un abierto $U$ contiene a $Q_4$ entera, y una flecha roja marca la contradicción: $Q_4$ se cubre con un solo abierto.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-diagrama-3))

**Lema 3.9** (cerrado dentro de compacto). Si $K\subseteq X$ es compacto y $F\subseteq K$ es cerrado en $X$, entonces $F$ es compacto.

**Demostración · [Lema 3.9](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-cerrado-en-compacto).** Sea $\mathcal U$ un cubrimiento abierto de $F$. Como $X\setminus F$ es abierto, $\mathcal U\cup\{X\setminus F\}$ es un cubrimiento abierto de $K$. Finitos de sus conjuntos cubren $K$; al quitar $X\setminus F$, que no tiene puntos de $F$, los que quedan son finitos conjuntos de $\mathcal U$ que cubren $F$. $\blacksquare$

∎

**Demostración · [Teorema 3.7](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-heine-borel).** Si $K$ es compacto, es cerrado y acotado por [Proposición 3.5](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-compacto-cerrado-acotado). Si $K$ es cerrado y acotado, está dentro de una bola $B(0,M)$ y por tanto dentro de la caja $[-M,M]^n$, que es compacta por [Lema 3.8](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-caja). Como $K$ es cerrado en $\mathbb R^n$, el [Lema 3.9](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-cerrado-en-compacto) dice que es compacto. $\blacksquare$

∎

*Diagrama: **El mapa de la demostración de Heine-Borel en $\mathbb R^n$.** A la izquierda, «compacto»; a la derecha, «cerrado y acotado». La flecha de ida, arriba, vale en cualquier espacio métrico: bolas que crecen dan «acotado» y complementos de bolas cerradas dan «cerrado». La flecha de vuelta, abajo, es propia de $\mathbb R^n$ y pasa por tres cajas: «dentro de $[-M,M]^n$», «las cajas son compactas (partir en $2^n$)», que usa la completitud de $\mathbb R$, y «cerrado en compacto es compacto».* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-diagrama-4))

Las dos hipótesis son necesarias: el semiplano $\{y\ge0\}$ es cerrado y no acotado; el disco abierto, acotado y no cerrado. Y «euclídea» se puede cambiar por cualquier $d_p$: son equivalentes ([cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html)) y tienen los mismos abiertos y acotados.

**Ejemplo 3.10** (compactos del plano a la vista). El círculo $S^1=\{x^2+y^2=1\}$ es compacto: es acotado y cerrado, como preimagen de $\{1\}$ por la continua $x^2+y^2$; la esfera $S^2$ y la bola $\{|x|+|y|\le1\}$, igual. La hipérbola $\{xy=1\}$ es cerrada y no acotada; la gráfica de $\operatorname{sen}(1/x)$ en $(0,1]$ es acotada y no cerrada: le faltan los puntos del segmento $\{0\}\times[-1,1]$, que es el seno del topólogo del [cap. 7](https://aaramirez.github.io/mate-topologia/07-conexidad.html).

## Compacidad secuencial y Bolzano-Weierstrass

La definición por cubrimientos es la que generaliza; la que más se usa en las demostraciones del análisis es otra, con sucesiones.

**Definición 3.11** (secuencialmente compacto). $K$ es **secuencialmente compacto** (*sequentially compact*) si toda sucesión de puntos de $K$ tiene una subsucesión que converge a un punto de $K$.

En $\mathbb R^n$, la herramienta es el teorema de Bolzano-Weierstrass, que en la recta está en [Sucesiones y series, cap. 2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html). Su demostración en el plano es la misma partición de cajas de Heine-Borel, ahora contando términos.

**Teorema 3.12** (Bolzano-Weierstrass en ℝⁿ). Toda sucesión acotada de $\mathbb R^n$ tiene una subsucesión convergente.

**Demostración · [Teorema 3.12](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-bw).** Sea $(x_m)$ acotada, dentro de una caja $Q_0$. Llama $N_0=\mathbb N$. Si $N_k$ es un conjunto infinito de índices con $x_m\in Q_k$ para $m\in N_k$, parte $Q_k$ en $2^n$ subcajas cerradas: como los índices de $N_k$ son infinitos y las subcajas finitas, alguna subcaja contiene a $x_m$ para infinitos $m\in N_k$. Esa subcaja es $Q_{k+1}$ y esos índices forman $N_{k+1}$.

Elige $m_1\in N_1$ y, ya elegido $m_k$, un $m_{k+1}\in N_{k+1}$ con $m_{k+1}>m_k$: existe porque $N_{k+1}$ es infinito. Como en [Lema 3.8](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-caja), las cajas encajadas tienen un punto común $c$, y $d(x_{m_k},c)\le\operatorname{diam}Q_k=\operatorname{diam}Q_0/2^k\to0$. Así $x_{m_k}\to c$. $\blacksquare$

∎

*Diagrama: **Bolzano-Weierstrass por bisección.** Los primeros cientos de términos de una sucesión acotada del plano como puntos grises en $[-1,1]^2$. El cuadrado se parte en cuatro y se resalta un cuarto con infinitos términos; dentro, otro cuarto; y otro. En cada cuadro resaltado, un punto naranja: el término elegido $x_{m_k}$, con índice mayor que el anterior. Una línea naranja une $x_{m_1}$, $x_{m_2}$, $x_{m_3}$, $x_{m_4}$, que se acercan al punto $c$ común a los cuadros.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-diagrama-5))

### Práctica (en la terminal): Extraer a mano una subsucesión convergente

Vas a seguir la demostración de Bolzano-Weierstrass con la sucesión acotada $x_n=(\cos n,\ \operatorname{sen}2n)$: partir el cuadrado en cuatro, quedarte con el cuarto que tiene más términos y elegir en él un término de índice mayor que el anterior. Trabaja en la carpeta `topologia` del [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html), con el entorno activado:

```
# Windows
cd $HOME\topologia
.venv\Scripts\activate

# macOS y Linux
cd ~/topologia
source .venv/bin/activate
```

1. Guarda este programa como `bisecar_subsucesion.py` y ejecútalo con `python bisecar_subsucesion.py`.

```
"""Bolzano-Weierstrass a mano: extraer una subsucesión convergente de (cos n, sen 2n) bisecando el cuadrado.

Uso: python bisecar_subsucesion.py
"""
import numpy as np
import matplotlib.pyplot as plt

N = 200_000                       # términos que miramos (en la teoría son infinitos)
n = np.arange(1, N + 1)
x, y = np.cos(n), np.sin(2 * n)   # la sucesión está en el cuadrado [-1, 1]²

a, b, c, d = -1.0, 1.0, -1.0, 1.0  # el cuadrado actual [a, b] × [c, d]
dentro = np.ones(N, dtype=bool)    # términos que caen en el cuadrado actual
ultimo = 0                         # índice del último término elegido
elegidos = []
cuadrados = [(a, b, c, d)]

for paso in range(1, 13):
    mx, my = (a + b) / 2, (c + d) / 2
    cuartos = [(a, mx, c, my), (mx, b, c, my), (a, mx, my, d), (mx, b, my, d)]
    cuentas = [int(np.sum(dentro & (x >= p) & (x <= q) & (y >= r) & (y <= s)))
               for p, q, r, s in cuartos]
    k = int(np.argmax(cuentas))            # el cuarto con más términos
    a, b, c, d = cuartos[k]
    dentro &= (x >= a) & (x <= b) & (y >= c) & (y <= d)
    siguiente = int(n[dentro & (n > ultimo)][0])   # el primer índice mayor que el anterior
    ultimo = siguiente
    elegidos.append(siguiente)
    cuadrados.append((a, b, c, d))
    print(f"paso {paso:2d}: lado {b - a:.6f}  cuartos {cuentas}  "
          f"n = {siguiente:5d}  ({np.cos(siguiente):+.5f}, {np.sin(2 * siguiente):+.5f})")

print(f"\nLímite aproximado: ({(a + b) / 2:+.5f}, {(c + d) / 2:+.5f})")
print("Índices elegidos:", elegidos)

fig, ax = plt.subplots(figsize=(6, 6))
ax.scatter(x[:3000], y[:3000], s=2, color="0.7", label="primeros 3000 términos")
for p, q, r, s in cuadrados:
    ax.add_patch(plt.Rectangle((p, r), q - p, s - r, fill=False, lw=1))
ex = np.array(elegidos)
ax.plot(np.cos(ex), np.sin(2 * ex), "o-", color="tab:orange", ms=4, label="subsucesión elegida")
ax.set_aspect("equal")
ax.set_title("Bisección del cuadrado y una subsucesión de (cos n, sen 2n)")
ax.legend(loc="lower left")
plt.savefig("bisecar_subsucesion.png", dpi=120)
plt.show()
```

2. En esta máquina, la salida fue (se recortan los pasos del 4 al 9):

```
paso  1: lado 1.000000  cuartos [49994, 49995, 50006, 50005]  n =     4  (-0.65364, +0.98936)
paso  2: lado 0.500000  cuartos [8341, 8328, 24998, 8339]  n =    10  (-0.83907, +0.91295)
paso  3: lado 0.250000  cuartos [5168, 0, 9505, 10325]  n =    23  (-0.53283, +0.90179)
...
paso 10: lado 0.001953  cuartos [0, 0, 96, 97]  n = 33776  (-0.74023, +0.99539)
paso 11: lado 0.000977  cuartos [0, 0, 49, 48]  n = 34486  (-0.74019, +0.99540)
paso 12: lado 0.000488  cuartos [24, 13, 0, 12]  n = 35196  (-0.74015, +0.99542)

Límite aproximado: (-0.73999, +0.99536)
Índices elegidos: [4, 10, 23, 29, 73, 117, 406, 783, 1116, 33776, 34486, 35196]
```

3. Abre `bisecar_subsucesion.png`: la sucesión dibuja un ocho y los cuadros se cierran sobre un punto de él. Prueba con otra sucesión acotada, como $(\cos n,\ \operatorname{sen}n)$.

**Qué observar:** en cada paso, alguno de los cuatro cuartos conserva una buena parte de los términos (con infinitos términos, siempre queda una mitad o un cuarto con infinitos), y el lado del cuadrado se divide entre dos: la subsucesión elegida tiene que converger. Los índices crecen cada vez más rápido, porque cada cuadro es más chico. Varios cuartos tienen 0 términos: como $\operatorname{sen}2n=2\operatorname{sen}n\cos n$, la sucesión vive sobre la curva $y=\pm2x\sqrt{1-x^2}$, y el límite está sobre ella. Con 200 000 términos la cuenta es finita; la demostración necesita los infinitos para que el cuarto elegido nunca se vacíe.

La compacidad por cubrimientos implica la secuencial en todo espacio métrico; la demostración es un buen ejemplo de cómo se usa un subcubrimiento finito.

**Proposición 3.13** (compacto implica secuencialmente compacto). Si $K\subseteq X$ es compacto, entonces es secuencialmente compacto.

La idea: si una sucesión no tuviera subsucesiones que convergen en $K$, cada punto de $K$ tendría una bola que la sucesión visita finitas veces; finitas bolas cubren $K$, y la sucesión, que tiene infinitos índices, no cabría.

**Demostración · [Proposición 3.13](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-compacto-secuencial).** Sea $(x_m)$ una sucesión en $K$ sin subsucesiones que convergen a puntos de $K$. Fija $y\in K$. Si toda bola $B(y,1/k)$ contuviera $x_m$ para infinitos $m$, se podrían elegir $m_1<m_2<\cdots$ con $x_{m_k}\in B(y,1/k)$, y esa subsucesión convergería a $y$. Así que hay un $r_y>0$ tal que $\{m: x_m\in B(y,r_y)\}$ es finito.

Las bolas $B(y,r_y)$, $y\in K$, cubren $K$. Finitas de ellas, $B(y_1,r_{y_1}),\dots,B(y_p,r_{y_p})$, bastan. Cada índice $m$ cumple $x_m\in K$, luego $x_m$ está en alguna de esas $p$ bolas. Entonces $\mathbb N$ es una unión de $p$ conjuntos finitos, lo cual es absurdo. $\blacksquare$

∎

## Totalmente acotado y completo: la caracterización en espacios métricos

Heine-Borel no se traslada a un espacio métrico cualquiera porque «acotado» dice que $K$ cabe en una bola, no que se cubra con finitas bolas chicas. La versión fuerte es esta.

**Definición 3.14** (totalmente acotado). $K$ es **totalmente acotado** (*totally bounded*) si para todo $\varepsilon>0$ hay finitos puntos $x_1,\dots,x_m\in K$ con $K\subseteq B(x_1,\varepsilon)\cup\cdots\cup B(x_m,\varepsilon)$. Esos puntos forman una **$\varepsilon$-red** (*ε-net*).

**Ejemplo 3.15** (en ℝⁿ, acotado es totalmente acotado). Si $K\subseteq[-M,M]^n$ y $\varepsilon>0$, parte la caja en cubitos de lado $\ell<\varepsilon/\sqrt n$, de modo que cada cubito tenga diámetro menor que $\varepsilon$. Son finitos. En cada cubito que toca a $K$ elige un punto de $K$: la bola de radio $\varepsilon$ con ese centro contiene al cubito entero. Todo totalmente acotado es acotado, pero no al revés: en la métrica discreta de un conjunto infinito, cada bola de radio $\tfrac12$ es un punto.

El teorema central del capítulo dice que las tres maneras de ser compacto coinciden en un espacio métrico.

**Teorema 3.16** (los compactos métricos). Para un espacio métrico $(X,d)$ son equivalentes:

(a) $X$ es compacto;

(b) $X$ es secuencialmente compacto;

(c) $X$ es completo y totalmente acotado.

Aplicado al subespacio $K$ con la métrica restringida, el teorema caracteriza los subconjuntos compactos. El plan de la demostración es un ciclo: (a) ⇒ (b) es [Proposición 3.13](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-compacto-secuencial); aquí se prueban (b) ⇒ (c) y (c) ⇒ (b), y la sección siguiente cierra con (b) ⇒ (a), que necesita el número de Lebesgue.

*Diagrama: **El ciclo de la caracterización.** Tres cajas en triángulo: «compacto (cubrimientos)», «secuencialmente compacto» y «completo y totalmente acotado». Flechas: de compacto a secuencial, «finitas bolas visitadas finitas veces»; de secuencial a completo y totalmente acotado, «Cauchy con subsucesión convergente» y «puntos a distancia ≥ ε»; de completo y totalmente acotado a secuencial, «bolas de radio 1/k y extracción diagonal»; y de secuencial a compacto, la flecha más gruesa, «número de Lebesgue + ε-red». Debajo, en gris: en $\mathbb R^n$, «completo» es gratis para los cerrados y «totalmente acotado» es lo mismo que «acotado».* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-diagrama-6))

**Demostración · [Teorema 3.16](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-caracterizacion).** **(b) ⇒ (c).** *Completo:* sea $(x_m)$ de Cauchy. Por (b), una subsucesión $x_{m_k}\to x$. Dado $\varepsilon>0$, hay $N$ con $d(x_m,x_j)<\varepsilon/2$ si $m,j\ge N$, y hay $k$ con $m_k\ge N$ y $d(x_{m_k},x)<\varepsilon/2$. Para $m\ge N$, $d(x_m,x)\le d(x_m,x_{m_k})+d(x_{m_k},x)<\varepsilon$: la sucesión entera converge a $x$.

*Totalmente acotado:* si no lo fuera, habría un $\varepsilon>0$ tal que ninguna familia finita de bolas de radio $\varepsilon$ cubre $X$. Elige $x_1\in X$ y, ya elegidos $x_1,\dots,x_m$, un $x_{m+1}\notin B(x_1,\varepsilon)\cup\cdots\cup B(x_m,\varepsilon)$, que existe por la hipótesis. Entonces $d(x_j,x_m)\ge\varepsilon$ para $j\neq m$, ninguna subsucesión es de Cauchy y, por tanto, ninguna converge. Contradice (b).

**(c) ⇒ (b).** Sea $(x_m)$ una sucesión en $X$. Cubre $X$ con finitas bolas de radio $1$: alguna contiene a $x_m$ para un conjunto infinito de índices $N_1$. Cubre $X$ con finitas bolas de radio $\tfrac12$: alguna contiene a $x_m$ para infinitos $m\in N_1$; llama $N_2$ a esos índices. En general, $N_{k+1}\subseteq N_k$ es infinito y todos los $x_m$ con $m\in N_k$ están en una misma bola de radio $1/k$. Elige $m_1<m_2<\cdots$ con $m_k\in N_k$. Si $j,k\ge p$, entonces $m_j,m_k\in N_p$, así que $x_{m_j}$ y $x_{m_k}$ están en una bola de radio $1/p$ y $d(x_{m_j},x_{m_k})<2/p$. La subsucesión es de Cauchy y, como $X$ es completo, converge.

**(b) ⇒ (a)** se demuestra en la sección siguiente, después de [Lema 3.19](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-lebesgue). $\blacksquare$

∎

**Corolario 3.17** (en un completo, compacto es cerrado y totalmente acotado). Si $(X,d)$ es completo, un subconjunto $K$ es compacto si y solo si es cerrado y totalmente acotado.

**Demostración · [Corolario 3.17](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-cerrado-completo).** Un subconjunto cerrado de un completo es completo ([cap. 2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html)), y un compacto es cerrado ([Proposición 3.5](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-compacto-cerrado-acotado)) y completo. Así, para $K$ cerrado, «completo y totalmente acotado» es lo mismo que «totalmente acotado», y el teorema concluye. Heine-Borel en $\mathbb R^n$ es el caso en que, además, acotado equivale a totalmente acotado. $\blacksquare$

∎

**Observación 3.18** (Zoológico de espacios: ℚ ∩ [0, 1] (vuelve de los cap. 1 y 2)). El espacio $\mathbb Q\cap[0,1]$ con la métrica usual es **totalmente acotado**: para $\varepsilon>0$, los racionales $k/m$ con $m>1/\varepsilon$ y $0\le k\le m$ forman una $\varepsilon$-red. Pero **no es completo**: con el método de Herón del [cap. 2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html), $\tfrac32,\tfrac{17}{12},\tfrac{577}{408}$ se acercan a $\sqrt2$, y sus mitades

$$
\tfrac34=0{,}75,\qquad \tfrac{17}{24}=0{,}708\overline{3},\qquad \tfrac{577}{816}=0{,}7071078\ldots\tag{3.1}
$$

son racionales de $[0,1]$ que forman una sucesión de Cauchy con límite $\sqrt2/2=0{,}7071067\ldots\notin\mathbb Q$. Por el [Teorema 3.16](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-caracterizacion), $\mathbb Q\cap[0,1]$ no es compacto. Esta visita ilustra la hipótesis «completo». Como subconjunto de $\mathbb R$ no es cerrado y Heine-Borel lo descarta; como espacio en sí mismo es cerrado y acotado, y la compacidad igual falla.

> **Laboratorio interactivo: Totalmente acotado y completo: baja ε y cuenta las bolas que cubren un disco cerrado y los racionales de [0, 1]**
>
> Mueve $\varepsilon$ (en escala logarítmica). A la izquierda, la página cubre el disco cerrado de radio 1 con bolas de radio $\varepsilon$ centradas en una cuadrícula y cuenta cuántas hacen falta. A la derecha, cubre $\mathbb Q\cap[0,1]$ con intervalos de radio $\varepsilon$ centrados en racionales. Las dos cuentas crecen, pero siempre son finitas: los dos conjuntos son totalmente acotados. Pulsa «Siguiente término» para avanzar la sucesión de Herón $\tfrac34,\tfrac{17}{24},\tfrac{577}{816},\dots$ y mira el acercamiento al punto $\sqrt2/2$, que no es racional.
>
> ε baja de 0,5 a 0,02 en escala logarítmica. El acercamiento de abajo a la derecha cambia de escala con cada término: la etiqueta dice cuánto mide la ventana.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-lab-3

*Diagrama: **Seis espacios frente a la caracterización.** Una tabla con columnas «cerrado», «acotado», «completo», «totalmente acotado» y «compacto», y una fila por espacio: $[0,1]^2$, el disco abierto $B(0,1)$, el semiplano $\{y\ge0\}$, $\mathbb Q\cap[0,1]$, un conjunto infinito con la métrica discreta y la bola cerrada $B[0,1]$ de $C[0,1]$. Cada celda tiene un sí verde o un no naranja. «Compacto» es sí solo en la fila de $[0,1]^2$, la única con «completo» y «totalmente acotado» a la vez.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-diagrama-7))

## El lema del número de Lebesgue

> **Imagínalo así.** Un país está cubierto por las hojas superpuestas de un atlas. Si el país es compacto, hay un tamaño de lupa tal que, la pongas donde la pongas, lo que ves cabe en una sola hoja. Ese tamaño es el número de Lebesgue: una tolerancia que sirve en todo el país a la vez.

**Lema 3.19** (número de Lebesgue). Sea $(X,d)$ secuencialmente compacto y $\mathcal U$ un cubrimiento abierto de $X$. Existe $\delta>0$, un **número de Lebesgue** (*Lebesgue number*) de $\mathcal U$, tal que todo subconjunto $A\subseteq X$ con $\operatorname{diam}A<\delta$ está contenido en algún $U\in\mathcal U$.

La idea: si no hubiera tal $\delta$, habría conjuntos cada vez más chicos que no caben en ningún abierto; se acumulan en un punto, ese punto está en un abierto, y el abierto se los traga.

**Demostración · [Lema 3.19](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-lebesgue).** Si no, para cada $m\in\mathbb N$ hay un $A_m\subseteq X$ con $\operatorname{diam}A_m<1/m$ que no está contenido en ningún $U\in\mathcal U$; en particular $A_m\neq\varnothing$. Elige $x_m\in A_m$. Por la compacidad secuencial, una subsucesión $x_{m_k}\to x\in X$. Sea $U\in\mathcal U$ con $x\in U$ y $\varepsilon>0$ con $B(x,\varepsilon)\subseteq U$. Elige $k$ con $d(x_{m_k},x)<\varepsilon/2$ y $1/m_k<\varepsilon/2$. Para $y\in A_{m_k}$,

$$
d(y,x)\le d(y,x_{m_k})+d(x_{m_k},x)<\tfrac1{m_k}+\tfrac\varepsilon2<\varepsilon ,\tag{3.2}
$$

así que $A_{m_k}\subseteq B(x,\varepsilon)\subseteq U$. Contradicción. $\blacksquare$

∎

En particular, toda bola $B(x,r)$ con $r\le\delta/3$ cabe en un abierto del cubrimiento, porque su diámetro es a lo sumo $2r<\delta$. El laboratorio mide el mejor radio de ese tipo.

*Diagrama: **El número de Lebesgue de tres discos.** El cuadrado $[0,1]^2$ cubierto por tres discos abiertos de colores distintos que se superponen. En el punto $x^*$ donde la cobertura es más justa (aquí, la esquina superior izquierda), una bolita naranja de radio $\lambda\approx0{,}078$: es la más grande que, centrada en ese punto, cabe entera en uno de los discos. En cualquier otro punto, una bola del mismo radio, en gris, cabe con holgura en algún disco.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-diagrama-8))

> **Laboratorio interactivo: El número de Lebesgue: mueve un cubrimiento y mira el radio más grande con el que toda bola cabe en un abierto**
>
> Arrastra los centros de los discos (o elige uno con el selector y muévelo con los deslizadores) y cambia su radio. Mientras cubran el cuadrado $[0,1]^2$, la página calcula $\lambda=\min_x\max_U d(x,X\setminus U)$, el radio más grande tal que toda bola $B(x,\lambda)$ con centro en el cuadrado cabe en un disco, y dibuja la bola crítica en el punto donde se alcanza. Achica un disco hasta que deje un hueco: $\lambda$ baja a cero justo cuando el cubrimiento deja de cubrir.
>
> Arrastra el centro de un disco (también con el dedo) o usa los deslizadores. λ se calcula sobre una cuadrícula de 81 × 81 puntos del cuadrado.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-lab-2

Con el lema se cierra el ciclo de la caracterización.

**Proposición 3.20** (secuencialmente compacto implica compacto). Todo espacio métrico secuencialmente compacto es compacto.

**Demostración · [Proposición 3.20](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-secuencial-compacto).** Sea $\mathcal U$ un cubrimiento abierto de $X$ y $\delta$ un número de Lebesgue ([Lema 3.19](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-lebesgue)). Por la parte (b) ⇒ (c) del [Teorema 3.16](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-caracterizacion), $X$ es totalmente acotado: hay $x_1,\dots,x_m$ con $X=\bigcup_jB(x_j,\delta/3)$. Cada $B(x_j,\delta/3)$ tiene diámetro a lo sumo $2\delta/3<\delta$, así que está dentro de algún $U_j\in\mathcal U$. Entonces $U_1,\dots,U_m$ cubren $X$. $\blacksquare$

∎

Sin compacidad el lema falla: los intervalos $\bigl(\tfrac1{n+2},\tfrac1n\bigr)$, $n\ge1$, cubren $(0,1)$, pero cerca de $0$ son cada vez más cortos y ningún $\delta>0$ sirve para todos los puntos.

*Diagrama: **¿Es compacto este conjunto?** Un diagrama de flujo de decisión. Primera pregunta: ¿está en $\mathbb R^n$ con una métrica $d_p$? Rama sí: ¿es cerrado y acotado? Si las dos, compacto (Heine-Borel); si falla una, no. Rama no: ¿es completo (o cerrado dentro de un completo)? Si no, no es compacto. Si sí: ¿es totalmente acotado, se cubre con finitas bolas de cada radio? Si sí, compacto; si no, no. Una rama lateral, para mostrar que no lo es: exhibir una sucesión sin subsucesión convergente, o un cubrimiento sin subcubrimiento finito.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-diagrama-9))

## Funciones continuas en compactos: máximo, mínimo y continuidad uniforme

La compacidad pasa a través de las funciones continuas, y de ahí salen dos teoremas que el análisis usa a diario.

**Teorema 3.21** (la imagen continua de un compacto es compacta). Si $f:(X,d)\to(Y,\rho)$ es continua y $K\subseteq X$ es compacto, entonces $f(K)$ es compacto.

**Demostración · [Teorema 3.21](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-imagen-compacta).** Sea $\{V_i\}$ un cubrimiento abierto de $f(K)$. Como $f$ es continua, cada $f^{-1}(V_i)$ es abierto ([cap. 2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html)), y estos conjuntos cubren $K$: si $x\in K$, $f(x)$ está en algún $V_i$. Finitos de ellos, $f^{-1}(V_{i_1}),\dots,f^{-1}(V_{i_p})$, cubren $K$, y entonces $V_{i_1},\dots,V_{i_p}$ cubren $f(K)$. $\blacksquare$

∎

**Corolario 3.22** (valores extremos). Si $K$ es compacto y no vacío y $f:K\to\mathbb R$ es continua, $f$ alcanza un máximo y un mínimo en $K$.

**Demostración · [Corolario 3.22](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-weierstrass).** $f(K)$ es un compacto no vacío de $\mathbb R$: por Heine-Borel es cerrado y acotado, así que $s=\sup f(K)$ existe y es límite de puntos de $f(K)$; como $f(K)$ es cerrado, $s\in f(K)$, es decir, $s=f(x^*)$ para algún $x^*\in K$. El mínimo es igual con el ínfimo. $\blacksquare$

∎

Los contraejemplos muestran qué hipótesis hace el trabajo: $f(x)=1-x$ en $(0,1]$ se acerca a $1$ sin alcanzarlo, porque le falta el punto $0$ (no es cerrado), y $f(x)=x/(1+x)$ en $[0,\infty)$ se acerca a $1$ escapándose al infinito (no es acotado). La compacidad es suficiente, no necesaria: $x\,e^{-x}$ alcanza su máximo $1/e$ en $x=1$ incluso en $[0,\infty)$.

> **Laboratorio interactivo: ¿Alcanza su máximo? Cambia el dominio de una función continua entre [0, 1], (0, 1] y [0, ∞), predice si hay máximo y mira a la página buscarlo**
>
> Elige la función y el dominio y apuesta con los botones «Sí alcanza» o «No alcanza» antes de mirar. La página recorre el dominio, marca el mejor valor encontrado y, si el supremo no se alcanza, dibuja una sucesión $x_k$ cuyos valores $f(x_k)$ se acercan al supremo y dice a dónde se escapa: hacia un punto que le falta al dominio (falta «cerrado») o hacia el infinito (falta «acotado»).
>
> Primero apuesta, después busca. En [0, ∞) la gráfica muestra hasta x = 12; la búsqueda mira mucho más lejos.
>
> Se usa en la página: https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-lab-4

La segunda consecuencia es la continuidad uniforme. En la recta está en [Análisis real, cap. 6](https://aaramirez.github.io/mate-analisis-real/06-continuidad-uniforme.html); con el número de Lebesgue sale en cualquier espacio métrico.

**Teorema 3.23** (Heine). Si $K$ es compacto y $f:K\to(Y,\rho)$ es continua, entonces $f$ es uniformemente continua.

**Demostración · [Teorema 3.23](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-heine).** Sea $\varepsilon>0$. Para cada $x\in K$, el conjunto $U_x=\{y\in K:\ \rho(f(y),f(x))<\varepsilon/2\}$ es abierto en $K$ (es la preimagen de una bola) y contiene a $x$: los $U_x$ cubren $K$. Sea $\delta$ un número de Lebesgue de ese cubrimiento ([Lema 3.19](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-lebesgue), que vale porque $K$ es secuencialmente compacto). Si $d(y,z)<\delta$, el conjunto $\{y,z\}$ tiene diámetro menor que $\delta$ y cabe en algún $U_x$, de modo que

$$
\rho(f(y),f(z))\le\rho(f(y),f(x))+\rho(f(x),f(z))<\varepsilon .\tag{3.3}
$$

El mismo $\delta$ sirve para todos los puntos. $\blacksquare$

∎

Otra consecuencia: si $K$ es compacto y $x\notin K$, la continua $y\mapsto d(x,y)$ alcanza su mínimo en $K$, y $d(x,K)>0$ se realiza en un punto (el ejercicio 4 lo extiende).

## Por qué en dimensión infinita la bola cerrada deja de ser compacta

Heine-Borel funciona en $\mathbb R^n$ porque una caja se parte en finitos cubitos chicos: acotado implica totalmente acotado. En un espacio de funciones eso deja de ser cierto, y el ejemplo se ve en un dibujo.

**Ejemplo 3.24** (la bola de C[0, 1] no es compacta). En $C[0,1]$ con la métrica del supremo $d_\infty(f,g)=\|f-g\|_\infty$ del [cap. 1](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html), sea $f_n$ la **carpa** que vale $0$ fuera de $\bigl[\tfrac1{n+1},\tfrac1n\bigr]$, sube linealmente hasta $1$ en el punto medio de ese intervalo y vuelve a bajar. Cada $f_n$ es continua y está en la bola cerrada $B[0,1]$. Como los soportes son disjuntos (salvo extremos donde las dos valen $0$), en el pico de $f_n$ la función $f_m$ vale $0$, y $\|f_n-f_m\|_\infty=1$ si $n\neq m$. Ninguna subsucesión es de Cauchy, así que la bola $B[0,1]$, que es cerrada y acotada, no es secuencialmente compacta ni, por el [Teorema 3.16](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-caracterizacion), compacta. Tampoco es totalmente acotada: ninguna bola de radio $\tfrac12$ contiene dos carpas.

*Diagrama: **Carpas en $C[0,1]$: puntos de la bola unitaria a distancia 1 entre sí.** Arriba, el intervalo $[0,1]$ con cinco carpas de altura 1 sobre los intervalos $[\tfrac12,1]$, $[\tfrac13,\tfrac12]$, $[\tfrac14,\tfrac13]$, $[\tfrac15,\tfrac14]$ y $[\tfrac16,\tfrac15]$, de colores alternados, cada vez más angostas hacia el $0$. Abajo, el contraste: en $\mathbb R^2$ el disco unitario se cubre con finitas bolas de radio $\tfrac12$ (siete círculos pequeños), mientras que las carpas necesitarían una bola de radio $\tfrac12$ para cada una.* ([ver el diagrama](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#03-diagrama-10))

El fenómeno es general: por el **teorema de Riesz**, en un espacio normado la bola cerrada unitaria es compacta si y solo si la dimensión es finita. Se demuestra en [Análisis funcional](https://aaramirez.github.io/mate-analisis-funcional/temario.html), junto con el teorema de Arzelà-Ascoli, que pide a los compactos de $C[a,b]$ ser equicontinuos: justo lo que les falta a las carpas. La completitud de $C[a,b]$ se demuestra en el [cap. 10](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html).

> **En la práctica.** **La compacidad en el cómputo.** `scipy.optimize.minimize` con cotas (*bounds*) y `scipy.optimize.differential_evolution` buscan en una caja cerrada y acotada, donde el [Corolario 3.22](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-weierstrass) garantiza que el óptimo existe. La **optimización global con aritmética de intervalos** (por ejemplo `mpmath.iv`) hace literalmente la demostración de [Lema 3.8](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-caja): parte la caja en subcajas, descarta las que no pueden contener el mínimo y refina las demás. Las **ε-redes** son ingeniería: el muestreo del punto más lejano (*farthest point sampling*) de las redes de nubes de puntos como PointNet++ elige una ε-red de la nube. En el asistente de demostración Lean, la biblioteca mathlib tiene `IsCompact`, `TotallyBounded`, `isCompact_iff_totallyBounded_isComplete` (el [Teorema 3.16](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-caracterizacion)), `Metric.isCompact_iff_isClosed_bounded` (Heine-Borel en espacios como $\mathbb R^n$) y `lebesgue_number_lemma_of_metric`.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Decide cuáles son compactos en $\mathbb R^2$: el círculo $S^1$; el semiplano $\{y\ge0\}$; la hipérbola $\{xy=1\}$; $\{(1/n,\,0):n\in\mathbb N\}\cup\{(0,0)\}$; $(\mathbb Q\cap[0,1])^2$; el triángulo cerrado de vértices $(0,0)$, $(1,0)$, $(0,1)$.

**Pista.** Heine-Borel: ¿cerrado?, ¿acotado? Para $(\mathbb Q\cap[0,1])^2$, busca un punto de acumulación que no esté.

**Solución.** $S^1$: compacto (cerrado y acotado). Semiplano: no, no es acotado. Hipérbola: no, es cerrada pero no acotada. $\{(1/n,0)\}\cup\{(0,0)\}$: compacto; es acotado, y su único punto de acumulación, el origen, pertenece. $(\mathbb Q\cap[0,1])^2$: no, porque $(\sqrt2/2,0)$ es de acumulación y no pertenece. El triángulo: compacto, es intersección de tres semiplanos cerrados y está dentro de $[0,1]^2$.

**Ejercicio 3.2** ★☆☆. En un conjunto $X$ con la métrica discreta, ¿qué subconjuntos son compactos? ¿Cuáles son totalmente acotados?

**Pista.** Mira el cubrimiento por bolas de radio $\tfrac12$.

**Solución.** Los compactos son exactamente los finitos: lo finito siempre es compacto, y un $K$ infinito tiene el cubrimiento $\{B(x,\tfrac12)\}_{x\in K}=\{\{x\}\}_{x\in K}$ sin subcubrimiento finito. Los totalmente acotados también son los finitos: con $\varepsilon=\tfrac12$ cada bola es un punto. Todo subconjunto es completo, así que la caracterización se cumple.

**Ejercicio 3.3** ★★☆. Demuestra que en un espacio métrico la unión de finitos compactos es compacta y que la intersección de cualquier familia no vacía de compactos es compacta.

**Pista.** Para la intersección: es un cerrado dentro de uno de los compactos.

**Solución.** Unión: un cubrimiento de $K_1\cup\cdots\cup K_p$ cubre cada $K_j$; tomando un subcubrimiento finito de cada uno y juntándolos queda uno finito. Intersección: cada $K_\alpha$ es cerrado ([Proposición 3.5](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-compacto-cerrado-acotado)), así que $\bigcap_\alpha K_\alpha$ es cerrado y está dentro de un $K_{\alpha_0}$ compacto; por [Lema 3.9](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-cerrado-en-compacto) es compacto.

**Ejercicio 3.4** ★★☆. Sean $K\subseteq\mathbb R^n$ compacto y $F\subseteq\mathbb R^n$ cerrado, disjuntos. Demuestra que $d(K,F)>0$. Muestra con dos cerrados disjuntos del plano que la hipótesis «compacto» no se puede quitar.

**Pista.** La función $x\mapsto d(x,F)$ es continua (de Lipschitz con constante 1) y positiva en $K$.

**Solución.** $g(x)=d(x,F)$ es continua y, como $F$ es cerrado, $g(x)>0$ si $x\notin F$. En el compacto $K$ alcanza un mínimo $g(x^*)>0$, y $d(K,F)=\min_Kg>0$. Sin compacidad: la hipérbola $\{xy=1,\ x>0\}$ y el eje $\{y=0\}$ son cerrados y disjuntos, y $d\bigl((t,1/t),(t,0)\bigr)=1/t\to0$.

**Ejercicio 3.5** ★★☆. Demuestra que todo espacio métrico compacto es separable.

**Pista.** Una $\tfrac1k$-red para cada $k$.

**Solución.** Por el [Teorema 3.16](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-caracterizacion), $X$ es totalmente acotado: para cada $k$ hay una $\tfrac1k$-red finita $R_k$. La unión $R=\bigcup_kR_k$ es numerable, y es densa: dado $x$ y $\varepsilon>0$, con $1/k<\varepsilon$ algún punto de $R_k$ está a distancia menor que $1/k$ de $x$.

**Ejercicio 3.6** ★★☆. Muestra que el cubrimiento $\bigl\{\bigl(\tfrac1{n+2},\tfrac1n\bigr)\bigr\}_{n\ge1}$ de $(0,1)$ no tiene número de Lebesgue.

**Pista.** ¿Qué intervalos del cubrimiento contienen al punto $\tfrac1m$? Mira el conjunto de dos puntos $\{\tfrac1m,\tfrac1{m-1}\}$.

**Solución.** El punto $\tfrac1m$, con $m\ge2$, está en $\bigl(\tfrac1{k+2},\tfrac1k\bigr)$ si y solo si $k<m<k+2$, es decir, solo en el intervalo de índice $k=m-1$, que es $\bigl(\tfrac1{m+1},\tfrac1{m-1}\bigr)$ y no contiene a $\tfrac1{m-1}$. Así, el conjunto $A_m=\{\tfrac1m,\tfrac1{m-1}\}$ ($m\ge3$) no cabe en ningún intervalo del cubrimiento, y su diámetro es $\tfrac1{m(m-1)}$. Dado $\delta>0$, para $m$ grande ese diámetro es menor que $\delta$: ningún $\delta$ es número de Lebesgue.

**Ejercicio 3.7** ★★★. Demuestra que $K$ es totalmente acotado si y solo si toda sucesión de $K$ tiene una subsucesión de Cauchy.

**Pista.** La ida es la extracción diagonal de (c) ⇒ (b); la vuelta, la construcción de puntos a distancia $\ge\varepsilon$ de (b) ⇒ (c).

**Solución.** (⇒) Es la parte (c) ⇒ (b) del [Teorema 3.16](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-caracterizacion) sin el último paso: la subsucesión diagonal es de Cauchy usando solo las redes finitas. (⇐) Si $K$ no fuera totalmente acotado, habría $\varepsilon>0$ y una sucesión con $d(x_j,x_m)\ge\varepsilon$ para $j\ne m$, sin subsucesiones de Cauchy.

**Ejercicio 3.8** ★★★. Sea $(X,d)$ compacto y $f:X\to X$ una isometría, $d(f(x),f(y))=d(x,y)$. Demuestra que $f$ es sobreyectiva. ¿Vale si $X$ no es compacto?

**Pista.** Si $x\notin f(X)$, que es compacto, $\varepsilon=d(x,f(X))>0$. Mira la órbita $x,f(x),f(f(x)),\dots$

**Solución.** $f(X)$ es compacto ([Teorema 3.21](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-imagen-compacta)), luego cerrado, y si $x\notin f(X)$ entonces $\varepsilon=d(x,f(X))>0$. Sea $x_m=f^m(x)$. Para $j<m$, $d(x_j,x_m)=d(x,x_{m-j})\ge\varepsilon$, porque $x_{m-j}\in f(X)$ y $f^j$ es isometría. La sucesión no tiene subsucesiones de Cauchy, contra la compacidad. Sin compacidad falla: $f(n)=n+1$ en $\mathbb N$ con la métrica usual es una isometría no sobreyectiva.

**Ejercicio 3.9** ★★★. Demuestra el teorema de Cantor de los compactos encajados en un espacio métrico: si $K_1\supseteq K_2\supseteq\cdots$ son compactos no vacíos, $\bigcap_mK_m\ne\varnothing$. Da un ejemplo en $\mathbb Q\cap[0,1]$ de cerrados (del espacio) no vacíos y encajados con intersección vacía.

**Pista.** Si la intersección fuera vacía, los complementos $X\setminus K_m$ cubrirían $K_1$.

**Solución.** Cada $K_m$ es cerrado ([Proposición 3.5](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html#top03-compacto-cerrado-acotado)). Si $\bigcap K_m=\varnothing$, los abiertos $X\setminus K_m$ cubren $X$ y, en particular, $K_1$. Finitos bastan y, como crecen con $m$, basta uno solo: $K_1\subseteq X\setminus K_N$. Pero $K_N\subseteq K_1$, así que $K_N=\varnothing$, contra la hipótesis. En $\mathbb Q\cap[0,1]$: $F_m=\{q:\ |q-\sqrt2/2|\le1/m\}$ son cerrados en el espacio, no vacíos y encajados, y su intersección es vacía porque $\sqrt2/2\notin\mathbb Q$.

## Con la IA

### Prompt para la IA: Ponme a prueba con compactos

```
Dame un subconjunto de $\mathbb R^n$ o de un espacio métrico menos común (la métrica discreta, $\mathbb Q$, $C[0,1]$ con el supremo). Yo diré si es compacto y por qué. Si digo que sí, pídeme qué criterio uso (Heine-Borel o completo y totalmente acotado) y verifica que el criterio se aplique en ese espacio. Si digo que no, pídeme un cubrimiento sin subcubrimiento finito o una sucesión sin subsucesión convergente.
```

### Prompt para la IA: Revisa mi demostración del número de Lebesgue

```
Te paso una demostración del lema del número de Lebesgue o de una aplicación (por ejemplo, el teorema de Heine). Revisa dónde se usa la compacidad, que la desigualdad triangular esté bien aplicada y que el δ no dependa del punto. Señala el primer error sin darme la demostración correcta.
```

## La idea clave

Un conjunto es compacto si de todo cubrimiento abierto se extrae uno finito. En un espacio métrico eso equivale a que toda sucesión tenga una subsucesión convergente dentro y a ser completo y totalmente acotado; en $\mathbb R^n$, donde acotado ya es totalmente acotado, se reduce a cerrado y acotado (Heine-Borel). El número de Lebesgue es la forma más útil de la finitud: una sola tolerancia que sirve en todo el espacio, y con ella las continuas alcanzan su máximo y son uniformemente continuas. **Compacto es lo que se puede cubrir con un número finito de piezas, y esa finitud convierte lo local en global.**

## Pruébate

### Pruébate

- **¿Qué hay que mostrar para probar que un conjunto **no** es compacto?**
  Respuesta: Un cubrimiento abierto sin subcubrimiento finito, o una sucesión sin subsucesiones que converjan a un punto del conjunto.
- **¿Por qué un conjunto infinito con la métrica discreta no es compacto, si es cerrado y acotado?**
  Respuesta: Porque no es totalmente acotado: las bolas de radio 1/2 son puntos y ninguna sobra en el cubrimiento.
- **¿Qué hipótesis de la caracterización falla en $\mathbb Q\cap[0,1]$?**
  Respuesta: La completitud: es totalmente acotado, pero las mitades de las aproximaciones de Herón son de Cauchy y tienden a $\sqrt2/2$, que no es racional.
- **¿Qué usa la demostración de que las cajas cerradas son compactas?**
  Respuesta: La partición en $2^n$ subcajas y la completitud de $\mathbb R$ en cada coordenada (intervalos encajados).
- **¿Para qué sirve el número de Lebesgue en el teorema de Heine?**
  Respuesta: Da un único δ tal que todo par de puntos a distancia menor que δ cabe en un mismo abierto donde f varía poco.
- **¿Por qué la bola cerrada de $C[0,1]$ no es compacta?**
  Respuesta: Porque contiene infinitas carpas a distancia 1 entre sí: no es totalmente acotada.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la distancia de Hausdorff entre dos compactos y por qué el espacio de los compactos de $\mathbb R^n$ con esa distancia es completo?
   Pista: busca «Hausdorff distance Blaschke selection theorem».
2. ¿Qué es un número de recubrimiento (*covering number*) y cómo aparece en las cotas de generalización del aprendizaje automático?
   Pista: busca «covering number generalization bound».
3. ¿Quién introdujo la palabra «compacto» y qué significaba al principio?
   Pista: busca «Fréchet compact 1906 history of compactness».
4. ¿Cómo encuentra un algoritmo de ramificación y acotación con aritmética de intervalos el mínimo global de una función en una caja?
   Pista: busca «interval branch and bound global optimization».
5. ¿Por qué el cubo de Hilbert $\prod_n[0,1/n]$ es compacto con la métrica de $\ell^2$, aunque esté en dimensión infinita?
   Pista: busca «Hilbert cube compact».

## Para saber más

### Para saber más

- [Heine–Borel theorem](https://en.wikipedia.org/wiki/Heine%E2%80%93Borel_theorem) · el teorema en ℝⁿ, su historia y por qué falla en otros espacios métricos, en inglés
- [Compact space](https://en.wikipedia.org/wiki/Compact_space) · las definiciones equivalentes de compacidad y sus ejemplos, en inglés
- [Totally bounded space](https://en.wikipedia.org/wiki/Totally_bounded_space) · las ε-redes y la caracterización de los compactos métricos, en inglés
- [Lebesgue's number lemma](https://en.wikipedia.org/wiki/Lebesgue%27s_number_lemma) · el enunciado, la demostración y sus aplicaciones, en inglés
- [Bolzano–Weierstrass theorem](https://en.wikipedia.org/wiki/Bolzano%E2%80%93Weierstrass_theorem) · la versión en ℝⁿ y la compacidad secuencial, en inglés
- [mathlib: Topology.MetricSpace.Bounded](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Topology/MetricSpace/Bounded.html) · Heine-Borel en espacios métricos, en el asistente de demostración Lean, en inglés
- [Henri Lebesgue en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Lebesgue/) · el matemático del número que lleva su nombre, en inglés
