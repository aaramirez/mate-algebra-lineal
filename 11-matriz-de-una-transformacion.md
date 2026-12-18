---
titulo: "La matriz de una transformación y el cambio de base"
curso: "Álgebra lineal"
posicion: "Capítulo 11 de 12"
url: https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La matriz de una transformación y el cambio de base

*Una carretera mide lo mismo en kilómetros que en millas: lo que cambia es el número que la describe. Con las transformaciones lineales pasa igual. La transformación es una sola; su matriz depende de la base con que se describa. Este capítulo muestra cómo se construye esa matriz, por qué componer es multiplicar, cómo cambia al cambiar de base y qué conserva: lo que no cambia es justo lo que importa de la transformación.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html.

El material de Matemática está en proceso de curado: puede tener errores.

## La matriz asociada a una transformación en bases dadas

El [capítulo 10](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html) terminó con un hecho: una transformación lineal queda determinada por lo que hace con los vectores de una base. Aquí ese hecho se convierte en una tabla de números. La idea es la de las unidades de medida: para decir cuánto se estira una carretera hay que elegir kilómetros o millas, y para anotar una transformación hay que elegir una base en el espacio de salida y otra en el de llegada.

**Definición 11.1** (matriz asociada). Sea $T\colon V\to W$ lineal, $\mathcal B=\{\mathbf v_1,\dots,\mathbf v_n\}$ una base ordenada de $V$ y $\mathcal C=\{\mathbf w_1,\dots,\mathbf w_m\}$ una de $W$. Cada $T(\mathbf v_j)$ se escribe de una sola manera como combinación de $\mathcal C$, $T(\mathbf v_j)=a_{1j}\mathbf w_1+\cdots+a_{mj}\mathbf w_m$. La **matriz asociada** (*matrix of a linear map*) es $[T]_{\mathcal B}^{\mathcal C}=(a_{ij})\in M_{m\times n}(\mathbb K)$: su columna $j$ es $[T(\mathbf v_j)]_{\mathcal C}$, las coordenadas de la imagen del $j$-ésimo vector de la base de salida. Si $V=W$ y $\mathcal B=\mathcal C$ se escribe $[T]_{\mathcal B}$.

Las coordenadas existen y son únicas por la definición de base ([capítulo 7](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html)). Con esta matriz, aplicar $T$ es multiplicar.

**Teorema 11.2** (la matriz calcula las imágenes). Para todo $\mathbf v\in V$, $\;[T(\mathbf v)]_{\mathcal C}=[T]_{\mathcal B}^{\mathcal C}\,[\mathbf v]_{\mathcal B}$.

La idea: escribir $\mathbf v$ en la base, repartir $T$ con la linealidad y leer el resultado como combinación de columnas.

**Demostración · [Teorema 11.2](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#c11-coordenadas).** Sea $[\mathbf v]_{\mathcal B}=(x_1,\dots,x_n)$, es decir, $\mathbf v=\sum_j x_j\mathbf v_j$. Por linealidad, $T(\mathbf v)=\sum_j x_jT(\mathbf v_j)$. Tomar coordenadas respecto de $\mathcal C$ es una transformación lineal ([capítulo 10](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html)), así que $[T(\mathbf v)]_{\mathcal C}=\sum_j x_j\,[T(\mathbf v_j)]_{\mathcal C}$, que es la combinación de las columnas de $[T]_{\mathcal B}^{\mathcal C}$ con coeficientes $x_j$, es decir, el producto $[T]_{\mathcal B}^{\mathcal C}[\mathbf v]_{\mathcal B}$. $\blacksquare$

∎

*Diagrama: **Dos caminos, un resultado.** Se puede ir de $V$ a $\mathbb K^m$ aplicando $T$ y tomando coordenadas en $\mathcal C$, o tomando coordenadas en $\mathcal B$ y multiplicando por la matriz. Los dos caminos dan lo mismo: eso dice el teorema.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#11-diagrama-1))

**Ejemplo 11.3** (una transformación en una base que no es la canónica). Sea $T\colon\mathbb R^2\to\mathbb R^2$ con matriz $A_1=\begin{pmatrix}2&1\\1&2\end{pmatrix}$ en la base canónica, y $\mathcal B=\{\mathbf b_1,\mathbf b_2\}=\{(2,1),(1,1)\}$. Entonces $T(\mathbf b_1)=(5,4)=1\cdot\mathbf b_1+3\cdot\mathbf b_2$ y $T(\mathbf b_2)=(3,3)=0\cdot\mathbf b_1+3\cdot\mathbf b_2$, de modo que

$$
[T]_{\mathcal B}=\begin{pmatrix}1&0\\3&3\end{pmatrix}.
$$

Es otra matriz, de la misma transformación. Con ella, el vector $(3,4)$, que en $\mathcal B$ tiene coordenadas $(-1,5)$, va a $[T(3,4)]_{\mathcal B}=(1\cdot(-1)+0,\ 3\cdot(-1)+3\cdot5)=(-1,12)$, es decir, a $-\mathbf b_1+12\,\mathbf b_2=(10,11)$, que es $A_1(3,4)$.

*Diagrama: **Columna a columna.** Con $T=A_1$ y $\mathcal B=\{(2,1),(1,1)\}$: la imagen de $\mathbf b_1$ es $(5,4)=1\cdot\mathbf b_1+3\cdot\mathbf b_2$, la de $\mathbf b_2$ es $(3,3)=3\cdot\mathbf b_2$, y los coeficientes forman las columnas.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#11-diagrama-2))

> **Laboratorio interactivo: Columna a columna: aplica T a cada vector de la base y mira cómo sus coordenadas llenan las columnas de la matriz**
>
> Elige la transformación y las dos bases (de salida B y de llegada C). Cada pulsación aplica $T$ a un vector de $\mathcal B$ y lo descompone en $\mathcal C$: los coeficientes, calculados con fracciones exactas, llenan una columna. Prueba $B=C$ y compara con el caso en que son distintas.
>
> Cada pulsación aplica T a un vector de B y descompone el resultado en la base C: los coeficientes llenan una columna de la matriz de abajo.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#11-lab-2

El segundo ejemplo ya no está en el plano: es un viejo conocido.

**Ejemplo 11.4** (la derivada). Con las bases $\{1,x,x^2,x^3\}$ de $\mathcal P_3$ y $\{1,x,x^2\}$ de $\mathcal P_2$, la derivada $D\colon\mathcal P_3\to\mathcal P_2$ lleva $1,x,x^2,x^3$ a $0,\ 1,\ 2x,\ 3x^2$ y su matriz es $\begin{pmatrix}0&1&0&0\\0&0&2&0\\0&0&0&3\end{pmatrix}$. Derivar $5-x+4x^3$, de coordenadas $(5,-1,0,4)$, es multiplicar: da $(-1,0,12)$, o sea $-1+12x^2$. Es la misma derivada del [capítulo 10](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html), pero con llegada $\mathcal P_2$ en lugar de $\mathcal P_3$, y por eso su matriz es de $3\times4$. Como operador $D\colon\mathcal P_3\to\mathcal P_3$, que es como se vio allí, se añade una fila de ceros al final y queda la de $4\times4$, de rango 3: sus columnas son $\mathbf 0,\mathbf e_1,2\mathbf e_2,3\mathbf e_3$, así que el núcleo son las constantes.

Y al revés: toda matriz $A\in M_{m\times n}(\mathbb K)$ es la matriz de una única transformación (la que lleva $\mathbf v_j$ a $\sum_i a_{ij}\mathbf w_i$, que existe y es única por el [capítulo 10](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html)). Fijadas las bases, $T\mapsto[T]_{\mathcal B}^{\mathcal C}$ es una biyección lineal entre las transformaciones y las matrices: un isomorfismo de espacios vectoriales. Por eso $m\times n$ números describen una transformación entre espacios de dimensiones $n$ y $m$, y por eso el plano de Geometría, con sus matrices de $2\times2$ ([capítulo 8 de Geometría](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html)), es el caso $V=W=\mathbb R^2$ con la base canónica.

**Proposición 11.5** (el rango no depende de la base). $\operatorname{rg}T=\operatorname{rg}[T]_{\mathcal B}^{\mathcal C}$, y $\operatorname{nul}T=\operatorname{nul}[T]_{\mathcal B}^{\mathcal C}$.

**Demostración · [Proposición 11.5](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#c11-rango-matriz).** Con $A=[T]_{\mathcal B}^{\mathcal C}$, las aplicaciones «coordenadas» $V\to\mathbb K^n$ y $W\to\mathbb K^m$ son isomorfismos, y por el teorema de arriba convierten $T$ en $\mathbf x\mapsto A\mathbf x$. Un isomorfismo lleva el núcleo al núcleo y la imagen a la imagen, y conserva dimensiones: $\dim\ker T=\dim\operatorname{Nu}(A)$ y $\dim\operatorname{Im}T=\dim\operatorname{Col}(A)=\operatorname{rg}A$. $\blacksquare$

∎

## La composición es el producto de matrices

En el plano, componer dos gestos era multiplicar sus matrices ([Geometría](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html)). Con bases cualesquiera pasa lo mismo, y de hecho esa es la razón de que el producto de matrices se defina como se define.

**Teorema 11.6** (componer es multiplicar). Sean $T\colon V\to W$ y $S\colon W\to U$ lineales, con bases $\mathcal B$, $\mathcal C$ y $\mathcal D$ de $V$, $W$ y $U$. Entonces

$$
[S\circ T]_{\mathcal B}^{\mathcal D}=[S]_{\mathcal C}^{\mathcal D}\,[T]_{\mathcal B}^{\mathcal C}.
$$

La idea: las dos matrices calculan las mismas imágenes, así que coinciden en cada columna.

**Demostración · [Teorema 11.6](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#c11-composicion).** La columna $j$ de $[S\circ T]_{\mathcal B}^{\mathcal D}$ es $[S(T(\mathbf v_j))]_{\mathcal D}$. Por el [Teorema 11.2](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#c11-coordenadas) aplicado a $S$, es $[S]_{\mathcal C}^{\mathcal D}[T(\mathbf v_j)]_{\mathcal C}$, y por el mismo teorema aplicado a $T$ queda $[S]_{\mathcal C}^{\mathcal D}\bigl([T]_{\mathcal B}^{\mathcal C}[\mathbf v_j]_{\mathcal B}\bigr)$, con $[\mathbf v_j]_{\mathcal B}=\mathbf e_j$. Eso es la columna $j$ del producto $[S]_{\mathcal C}^{\mathcal D}[T]_{\mathcal B}^{\mathcal C}$. $\blacksquare$

∎

*Diagrama: **Componer es multiplicar.** Arriba, $T$ y $S$ encadenadas con sus bases. Abajo, el ejemplo de la derivada: la matriz de $D\circ D$ (la segunda derivada) es el cuadrado de la matriz de $D$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#11-diagrama-3))

La fila de las bases se lee como un encaje: la base de llegada de $T$ debe ser la de salida de $S$, igual que el número de columnas del primer factor debe ser el de filas del segundo. De aquí salen dos consecuencias. Una: como la composición no conmuta, el producto tampoco. Otra: la matriz de la identidad en una sola base es $I_n$, y la matriz de la transformación inversa es la inversa de la matriz.

**Corolario 11.7** (inversa y matriz inversa). Sea $T\colon V\to W$ lineal con $\dim V=\dim W=n$. Entonces $T$ es un isomorfismo si y solo si $[T]_{\mathcal B}^{\mathcal C}$ es invertible, y en ese caso $[T^{-1}]_{\mathcal C}^{\mathcal B}=\bigl([T]_{\mathcal B}^{\mathcal C}\bigr)^{-1}$.

**Demostración · [Corolario 11.7](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#c11-inversa-matriz).** Si $T$ es un isomorfismo, $T^{-1}\circ T=\mathrm{id}_V$ y $T\circ T^{-1}=\mathrm{id}_W$; por el [Teorema 11.6](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#c11-composicion) los productos de las dos matrices son $I_n$, así que son inversas. Recíprocamente, si $A=[T]_{\mathcal B}^{\mathcal C}$ es invertible, sea $S\colon W\to V$ la transformación de matriz $A^{-1}$ en las bases $\mathcal C$ y $\mathcal B$. Entonces $[S\circ T]_{\mathcal B}=A^{-1}A=I_n$, que es la matriz de la identidad, y como una transformación queda determinada por su matriz, $S\circ T=\mathrm{id}_V$; igual en el otro orden. $\blacksquare$

∎

Con esto el [teorema de la matriz invertible](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html) y el [capítulo 10](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html) se juntan: una matriz cuadrada es invertible exactamente cuando la transformación que representa se puede deshacer.

## Matriz de cambio de coordenadas

Si el mismo vector se anota en dos bases, sus dos listas de coordenadas están ligadas. Es lo que pasa con una temperatura en grados Celsius y en grados Fahrenheit: la cantidad es una, y las dos lecturas se convierten con una fórmula fija.

**Definición 11.8** (matriz de cambio de coordenadas). Sean $\mathcal B=\{\mathbf v_1,\dots,\mathbf v_n\}$ y $\mathcal C$ dos bases de $V$. La **matriz de cambio de coordenadas** (*change-of-basis matrix*) de $\mathcal B$ a $\mathcal C$ es $P_{\mathcal C\leftarrow\mathcal B}=[\mathrm{id}_V]_{\mathcal B}^{\mathcal C}$: su columna $j$ es $[\mathbf v_j]_{\mathcal C}$, las coordenadas en $\mathcal C$ del $j$-ésimo vector de $\mathcal B$.

Por el [Teorema 11.2](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#c11-coordenadas) aplicado a la identidad, $[\mathbf v]_{\mathcal C}=P_{\mathcal C\leftarrow\mathcal B}[\mathbf v]_{\mathcal B}$: la matriz convierte coordenadas de $\mathcal B$ en coordenadas de $\mathcal C$. Y por el [Teorema 11.6](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#c11-composicion) y el [Corolario 11.7](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#c11-inversa-matriz), sin más trabajo:

**Proposición 11.9** (propiedades de la matriz de cambio). (a) $P_{\mathcal C\leftarrow\mathcal B}$ es invertible y su inversa es $P_{\mathcal B\leftarrow\mathcal C}$. (b) $P_{\mathcal D\leftarrow\mathcal B}=P_{\mathcal D\leftarrow\mathcal C}\,P_{\mathcal C\leftarrow\mathcal B}$. (c) Si $\mathcal C=\mathcal E$ es la base canónica de $\mathbb K^n$, las columnas de $P=P_{\mathcal E\leftarrow\mathcal B}$ son los propios vectores de $\mathcal B$, y entonces $[\mathbf v]_{\mathcal B}=P^{-1}\mathbf v$.

**Demostración · [Proposición 11.9](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#c11-cambio-prop).** (a) La identidad es un isomorfismo y su inversa es ella misma, así que el [Corolario 11.7](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#c11-inversa-matriz) da la inversa. (b) $\mathrm{id}=\mathrm{id}\circ\mathrm{id}$ y el [Teorema 11.6](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#c11-composicion). (c) Un vector $\mathbf v_j\in\mathbb K^n$ ya está escrito en la base canónica: $[\mathbf v_j]_{\mathcal E}=\mathbf v_j$. $\blacksquare$

∎

**Ejemplo 11.10** (el punto (3, 4) en dos bases). Con $\mathcal B=\{(2,1),(1,1)\}$, $P=\begin{pmatrix}2&1\\1&1\end{pmatrix}$ y $P^{-1}=\begin{pmatrix}1&-1\\-1&2\end{pmatrix}$. Las coordenadas de $(3,4)$ en $\mathcal B$ son $P^{-1}(3,4)=(-1,5)$, y de vuelta, $P(-1,5)=(3,4)$: el vector es $-\mathbf b_1+5\,\mathbf b_2$. Cuando ninguna de las dos bases es la canónica, se calcula $P_{\mathcal C\leftarrow\mathcal B}=C^{-1}B$ (con $B$ y $C$ las matrices de columnas), y para no invertir a mano se hace Gauss-Jordan sobre $[C\mid B]$ hasta llegar a $[I\mid P_{\mathcal C\leftarrow\mathcal B}]$. Con $\mathcal C=\{(1,1),(1,-1)\}$ y el mismo $\mathcal B$ sale $P_{\mathcal C\leftarrow\mathcal B}=\begin{pmatrix}\tfrac32&1\\\tfrac12&0\end{pmatrix}$: $(2,1)=\tfrac32(1,1)+\tfrac12(1,-1)$ y $(1,1)=1\,(1,1)+0\,(1,-1)$.

*Diagrama: **Dos nombres para un punto.** El mismo punto $(3,4)$ tiene coordenadas $(3,4)$ en la base canónica y $(-1,5)$ en $\mathcal B$. La matriz $P$, de columnas $\mathbf b_1$ y $\mathbf b_2$, pasa de las segundas a las primeras; su inversa, al revés.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#11-diagrama-4))

## Cambio de base de una transformación: $P^{-1}AP$

Ahora la pregunta central: si se cambia de base, ¿cómo cambia la matriz de una transformación? Se pide que $T$ actúe de un espacio en sí mismo (un operador) y se usa la misma base de salida y de llegada.

**Teorema 11.11** (cambio de base de un operador). Sea $T\colon V\to V$ lineal, $\mathcal B$ y $\mathcal B'$ bases de $V$, $A=[T]_{\mathcal B}$ y $A'=[T]_{\mathcal B'}$, y $P=P_{\mathcal B\leftarrow\mathcal B'}$. Entonces $A'=P^{-1}AP$. En particular, con $\mathcal B=\mathcal E$ en $\mathbb K^n$ y $\mathcal B'$ de vectores las columnas de $P$: $[T]_{\mathcal B'}=P^{-1}[T]_{\mathcal E}\,P$.

La idea: para calcular en la base nueva se pasa a la vieja (con $P$), se aplica $A$ allí y se vuelve (con $P^{-1}$).

**Demostración · [Teorema 11.11](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#c11-cambio-operador).** Para todo $\mathbf v$: $[T(\mathbf v)]_{\mathcal B'}=P^{-1}[T(\mathbf v)]_{\mathcal B}=P^{-1}A[\mathbf v]_{\mathcal B}=P^{-1}AP\,[\mathbf v]_{\mathcal B'}$, usando dos veces el cambio de coordenadas. Pero también $[T(\mathbf v)]_{\mathcal B'}=A'[\mathbf v]_{\mathcal B'}$. Dos matrices que dan lo mismo en cada vector $\mathbf x=[\mathbf v]_{\mathcal B'}$, en particular en los $\mathbf e_j$, son iguales: $A'=P^{-1}AP$. $\blacksquare$

∎

*Diagrama: **El cuadrado de las coordenadas.** Dar la vuelta por abajo ($P$, luego $A$, luego $P^{-1}$) da lo mismo que ir directo por arriba con $[T]_{\mathcal B}$. Con $A_1$ y $\mathcal B=\{(2,1),(1,1)\}$ los números del ejemplo anterior encajan.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#11-diagrama-5))

El ejemplo de la primera sección lo confirma: con $P=\begin{pmatrix}2&1\\1&1\end{pmatrix}$ se tiene $P^{-1}A_1P=\begin{pmatrix}1&-1\\-1&2\end{pmatrix}\begin{pmatrix}5&3\\4&3\end{pmatrix}=\begin{pmatrix}1&0\\3&3\end{pmatrix}$. Y con otra base, $\mathcal B'=\{(1,1),(1,-1)\}$ y $P=\begin{pmatrix}1&1\\1&-1\end{pmatrix}$, sale $P^{-1}A_1P=\begin{pmatrix}3&0\\0&1\end{pmatrix}$: una matriz diagonal. Con esa base la transformación solo estira cada eje, y el [capítulo 12](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html) muestra por qué esa es la mejor base posible. La fórmula general para dos bases distintas, $[T]_{\mathcal B'}^{\mathcal C'}=P_{\mathcal C'\leftarrow\mathcal C}\,[T]_{\mathcal B}^{\mathcal C}\,P_{\mathcal B\leftarrow\mathcal B'}$, se demuestra igual.

> **Laboratorio interactivo: Una transformación, dos bases: mira la misma deformación del plano escrita en la base canónica y en una base que tú eliges**
>
> Elige una transformación y arrastra los dos vectores de la base $\mathcal B$ (con coordenadas enteras). La casita se deforma siempre igual; cambia la matriz $[T]_{\mathcal B}=P^{-1}AP$ que la describe, calculada con fracciones exactas, y la lectura muestra qué números no se mueven: traza y determinante.
>
> Arrastra los dos puntos naranjas (los vectores de la base B, con coordenadas enteras) o escribe las entradas. La deformación de la casita no cambia: cambia la matriz que la describe.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#11-lab-1

### Práctica (en la terminal): Cambiar de base con NumPy y ver qué se conserva

Vas a calcular la matriz de la misma transformación en varias bases con `np.linalg.inv(P) @ A @ P` y a comparar su traza, su determinante y su rango. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-lineal`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-lineal
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal
source .venv/bin/activate
```

1. Guarda este programa como `cambio_de_base.py` dentro de `algebra-lineal`.

```
"""Matriz de una transformación en distintas bases: P^-1 A P conserva traza, determinante y rango.

Uso: python cambio_de_base.py
"""
import numpy as np

np.set_printoptions(precision=3, suppress=True)

A = np.array([[2, 1],
              [1, 2]], dtype=float)  # la transformación en la base canónica

bases = {
    "canónica": [[1, 0], [0, 1]],
    "B = {(2,1),(1,1)}": [[2, 1], [1, 1]],
    "autovectores {(1,1),(1,-1)}": [[1, 1], [1, -1]],
    "{(1,0),(1,1)}": [[1, 1], [0, 1]],
    "{(3,1),(2,1)}": [[3, 2], [1, 1]],
}

print("A =\n", A, "\n")
for nombre, P in bases.items():
    P = np.array(P, dtype=float)  # las columnas de P son los vectores de la base
    B = np.linalg.inv(P) @ A @ P  # la matriz de la misma transformación en esa base
    print(nombre)
    print(B)
    print(f"  traza = {np.trace(B):.3f}   det = {np.linalg.det(B):.3f}   rango = {np.linalg.matrix_rank(B)}\n")

# Coordenadas: el vector (3, 4) en la base B = {(2,1),(1,1)}
P = np.array([[2, 1], [1, 1]], dtype=float)
v = np.array([3, 4], dtype=float)
coord = np.linalg.solve(P, v)  # resuelve P x = v
print("coordenadas de (3,4) en B:", coord, "  vuelta a la canónica:", P @ coord)

# Una matriz que NO es semejante a A: misma forma, otra traza
C = np.array([[2, 1], [1, 3]], dtype=float)
print("\nC =\n", C, "\n traza(C) =", np.trace(C), " traza(A) =", np.trace(A), " -> no pueden ser semejantes")
```

2. Córrelo:

```
# Windows
python cambio_de_base.py

# macOS y Linux
python3 cambio_de_base.py
```

En esta máquina, la salida fue:

```
A =
 [[2. 1.]
 [1. 2.]] 

canónica
[[2. 1.]
 [1. 2.]]
  traza = 4.000   det = 3.000   rango = 2

B = {(2,1),(1,1)}
[[1. 0.]
 [3. 3.]]
  traza = 4.000   det = 3.000   rango = 2

autovectores {(1,1),(1,-1)}
[[3. 0.]
 [0. 1.]]
  traza = 4.000   det = 3.000   rango = 2

{(1,0),(1,1)}
[[1. 0.]
 [1. 3.]]
  traza = 4.000   det = 3.000   rango = 2

{(3,1),(2,1)}
[[-3. -3.]
 [ 8.  7.]]
  traza = 4.000   det = 3.000   rango = 2

coordenadas de (3,4) en B: [-1.  5.]   vuelta a la canónica: [3. 4.]

C =
 [[2. 1.]
 [1. 3.]] 
 traza(C) = 5.0  traza(A) = 4.0  -> no pueden ser semejantes
```

**Qué observar:** la matriz cambia en cada base (incluso aparecen entradas negativas), pero la traza 4, el determinante 3 y el rango 2 son los mismos. Con la base de autovectores sale una matriz diagonal. Y una matriz con otra traza, como $C$, no puede describir la misma transformación en ninguna base.

## Matrices semejantes y matrices equivalentes

El cambio de base de un operador usa una sola matriz $P$ a los dos lados. Si se permite cambiar la base de salida y la de llegada por separado, aparecen dos matrices distintas. Son dos relaciones con nombre.

**Definición 11.12** (semejantes y equivalentes). Dos matrices cuadradas $A,B\in M_n(\mathbb K)$ son **semejantes** (*similar*) si existe una $P$ invertible con $B=P^{-1}AP$. Dos matrices $A,B\in M_{m\times n}(\mathbb K)$ son **equivalentes** (*equivalent*) si existen $Q\in M_m(\mathbb K)$ y $P\in M_n(\mathbb K)$ invertibles con $B=QAP$.

Por el [Teorema 11.11](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#c11-cambio-operador), dos matrices son semejantes exactamente cuando son la matriz del mismo operador en dos bases. Y por la fórmula general, son equivalentes exactamente cuando son las matrices de la misma transformación $V\to W$ en dos pares de bases. Hay un orden entre ellas: semejante implica equivalente (basta tomar $Q=P^{-1}$), y el recíproco es falso.

**Proposición 11.13** (las dos relaciones y sus invariantes). (a) La semejanza y la equivalencia son relaciones de equivalencia. (b) Matrices equivalentes tienen el mismo rango. (c) Matrices semejantes tienen el mismo determinante, la misma traza y el mismo polinomio característico (*characteristic polynomial*) $\det(A-\lambda I)$, que se define con calma en el [capítulo 12](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html).

La idea: lo que no cambia con una multiplicación por invertibles, un **invariante** (*invariant*), es lo que describe a la transformación misma.

**Demostración · [Proposición 11.13](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#c11-invariantes).** (a) Reflexiva: $A=I^{-1}AI$. Simétrica: de $B=P^{-1}AP$ sale $A=(P^{-1})^{-1}B\,P^{-1}$. Transitiva: si $B=P^{-1}AP$ y $C=R^{-1}BR$, entonces $C=(PR)^{-1}A(PR)$. Para la equivalencia es igual, con $Q$ y $P$. Las propiedades vienen de que las invertibles son cerradas por producto e inversa ([capítulo 3](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html)). (b) Multiplicar por invertibles no cambia el rango, por el [rango del producto](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html). (c) $\det(P^{-1}AP)=\det P^{-1}\det A\det P=\det A$, por el [determinante del producto](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html). Para la traza, $\operatorname{tr}(XY)=\operatorname{tr}(YX)$ ([capítulo 2](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html)) da $\operatorname{tr}(P^{-1}(AP))=\operatorname{tr}((AP)P^{-1})=\operatorname{tr}A$. Y $P^{-1}AP-\lambda I=P^{-1}(A-\lambda I)P$, que tiene el mismo determinante que $A-\lambda I$. $\blacksquare$

∎

*Diagrama: **Equivalentes y semejantes.** Las semejantes son un subconjunto de las equivalentes. Las equivalentes solo conservan el rango; las semejantes conservan además determinante, traza y polinomio característico.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#11-diagrama-6))

**Ejemplo 11.14** (dos contraejemplos). La identidad $I_2$ y la cizalla $S=\begin{pmatrix}1&1\\0&1\end{pmatrix}$ son equivalentes (las dos tienen rango 2), pero no semejantes: $P^{-1}IP=I\neq S$ para toda $P$. Y $\begin{pmatrix}1&0\\0&0\end{pmatrix}$ y $\begin{pmatrix}0&1\\0&0\end{pmatrix}$ tienen rango 1 y son equivalentes, pero sus trazas son 1 y 0, así que no son semejantes.

> **Laboratorio interactivo: Semejantes por dentro: elige P y mira que A y P⁻¹AP tienen la misma traza, el mismo determinante y el mismo rango aunque cambien las entradas**
>
> Escribe $A$ y $P$ (o pide una $P$ al azar con semilla). La lectura calcula $B=P^{-1}AP$ con fracciones exactas y compara traza, determinante y rango. El botón «Tocar una entrada de B» rompe la semejanza y muestra qué invariante lo delata.
>
> El paralelogramo de P y su imagen por A tienen áreas en razón |det A|, sea cual sea la P que elijas. «Tocar una entrada de B» suma 1 a la entrada (1,1) de B = P⁻¹AP: la nueva matriz ya no es semejante a A.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#11-lab-3

Decidir si dos matrices dadas son semejantes es un problema más fino que decidir si son equivalentes: para la equivalencia basta el rango (se verá enseguida), mientras que para la semejanza hace falta la forma de Jordan (*Jordan normal form*), que está en [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/temario.html).

## Forma normal de una matriz: QAP con unos y ceros

Entre las matrices equivalentes a una dada hay una especialmente simple, su **forma normal** (*normal form*, también *canonical form*). En este curso se escribe $QAP$ (con $Q$ a la izquierda, que actúa en el espacio de llegada, y $P$ a la derecha, en el de salida); el orden de las letras es una convención.

**Teorema 11.15** (forma normal). Sea $A\in M_{m\times n}(\mathbb K)$ de rango $r$. Existen matrices invertibles $Q\in M_m(\mathbb K)$ y $P\in M_n(\mathbb K)$ tales que

$$
QAP=\begin{pmatrix}I_r&O\\O&O\end{pmatrix}.
$$

La idea: las operaciones de fila (que ya se sabe hacer) llevan $A$ a su forma escalonada reducida; luego las de columna limpian lo que sobra a la derecha de los pivotes.

**Demostración · [Teorema 11.15](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#c11-forma-normal).** Gauss-Jordan ([capítulo 1](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html)) da una $Q$ invertible, producto de elementales, con $QA=R$ escalonada reducida, con $r$ filas no nulas y los pivotes en las columnas $j_1<\dots<j_r$. Una matriz de permutación $P_1$ (invertible) lleva esas columnas al principio: $RP_1=\begin{pmatrix}I_r&F\\O&O\end{pmatrix}$ para cierto bloque $F$ de $r\times(n-r)$. Ahora, restando a cada una de las últimas $n-r$ columnas combinaciones de las primeras $r$ (operaciones de columna, o sea multiplicar por la derecha por $P_2=\begin{pmatrix}I_r&-F\\O&I_{n-r}\end{pmatrix}$, que es invertible), el bloque $F$ se anula: $\begin{pmatrix}I_r&F\\O&O\end{pmatrix}P_2=\begin{pmatrix}I_r&O\\O&O\end{pmatrix}$. Con $P=P_1P_2$ se tiene $QAP$ como se pedía, y el número de unos es $r=\operatorname{rg}A$ porque multiplicar por invertibles conserva el rango. $\blacksquare$

∎

*Diagrama: **Tres etapas.** Para $M$, la matriz de rango 2 del curso: filas hasta la forma reducida, permutar columnas para poner los pivotes primero y restar con columnas el bloque $F$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#11-diagrama-7))

**Ejemplo 11.16** (la matriz de rango 2). Para $M=\begin{pmatrix}1&2&0&1\\2&4&1&4\\3&6&1&5\end{pmatrix}$, Gauss-Jordan da $R=\begin{pmatrix}1&2&0&1\\0&0&1&2\\0&0&0&0\end{pmatrix}$, con pivotes en las columnas 1 y 3. Al permutar las columnas en el orden $1,3,2,4$ queda $\begin{pmatrix}1&0&2&1\\0&1&0&2\\0&0&0&0\end{pmatrix}$, con $F=\begin{pmatrix}2&1\\0&2\end{pmatrix}$. Las operaciones $C_3\to C_3-2C_1$ y $C_4\to C_4-C_1-2C_2$ dejan $\begin{pmatrix}1&0&0&0\\0&1&0&0\\0&0&0&0\end{pmatrix}$: dos unos, el rango de $M$.

**Corolario 11.17** (el rango clasifica las equivalentes). Dos matrices de $M_{m\times n}(\mathbb K)$ son equivalentes si y solo si tienen el mismo rango.

**Demostración · [Corolario 11.17](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#c11-equivalentes-rango).** Si son equivalentes, el [Proposición 11.13](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#c11-invariantes) da el mismo rango. Si ambas tienen rango $r$, el [Teorema 11.15](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#c11-forma-normal) las lleva a la misma matriz normal, y la equivalencia es simétrica y transitiva. $\blacksquare$

∎

En términos de transformaciones, el teorema dice que toda $T\colon V\to W$ de rango $r$ tiene bases en las que se ve como lo más simple posible: los primeros $r$ vectores de la base de $V$ van a los primeros $r$ de la base de $W$, y los demás (una base del núcleo) van a $\mathbf 0$. En $V=\mathbb R^3$ con $T(x,y,z)=(x,y)$, por ejemplo, es la proyección que ya se conoce.

> **Laboratorio interactivo: Forma normal: aplica operaciones de fila y de columna hasta dejar solo unos en la diagonal y ceros en el resto**
>
> Parte de una matriz de $3\times4$ y aplica operaciones de fila (que se acumulan en $Q$) y de columna (que se acumulan en $P$); la lectura comprueba con fracciones que $Q\,M\,P$ es lo que ves. «Un paso automático» es una variante del algoritmo de la demostración.
>
> Las operaciones de fila se acumulan en Q (a la izquierda); las de columna, en P (a la derecha). Las celdas que cambian se resaltan un instante. Prueba «Un paso automático» y mira el patrón: pivote, filas, columnas. Es una variante del algoritmo de la demostración: va pivote por pivote, limpia la columna con filas y la fila con columnas, en vez de permutar todas las columnas de una vez.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#11-lab-4

## El teorema fundamental del isomorfismo: V/núcleo ≅ imagen

Falta cerrar el círculo con el espacio cociente del [capítulo 9](https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html). El núcleo de $T$ es lo que $T$ aplasta; si se identifican entre sí los vectores que difieren en un elemento del núcleo, lo que queda es justo lo que $T$ alcanza. Este resultado se llama teorema fundamental del isomorfismo o primer teorema de isomorfismo (*first isomorphism theorem*).

**Teorema 11.18** (teorema fundamental del isomorfismo). Sea $T\colon V\to W$ lineal. La función $\bar T\colon V/\ker T\to\operatorname{Im}T$, $\bar T(\mathbf v+\ker T)=T(\mathbf v)$, está bien definida y es un isomorfismo: $V/\ker T\cong\operatorname{Im}T$.

La idea: dos vectores están en la misma clase exactamente cuando tienen la misma imagen, así que mirar las clases o mirar las imágenes es lo mismo.

**Demostración · [Teorema 11.18](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#c11-isomorfismo).** Para todo $\mathbf u,\mathbf v\in V$:

$$
\mathbf u+\ker T=\mathbf v+\ker T\iff\mathbf u-\mathbf v\in\ker T\iff T(\mathbf u)=T(\mathbf v).
$$

La primera equivalencia es la definición de la relación $\sim_{\ker T}$ ([capítulo 9](https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html)); la segunda, la linealidad. La implicación $\Rightarrow$ dice que $\bar T$ está bien definida (no depende del representante); la implicación $\Leftarrow$, que es inyectiva. Es lineal porque las operaciones del cociente se hacen con representantes: $\bar T\bigl((\mathbf u+\ker T)+(\mathbf v+\ker T)\bigr)=T(\mathbf u+\mathbf v)=T(\mathbf u)+T(\mathbf v)$, e igual con escalares. Y es sobreyectiva por la definición de $\operatorname{Im}T$: cada $T(\mathbf v)$ es $\bar T$ de la clase de $\mathbf v$. Una lineal biyectiva es un isomorfismo ([capítulo 10](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html)). $\blacksquare$

∎

*Diagrama: **Cada clase, un punto.** Con la proyección de $\mathbb R^3$ sobre el plano $xy$, el núcleo es el eje $z$ y las clases son las rectas verticales. Colapsar cada recta a un punto da el cociente, y $\bar T$ lo identifica con la imagen: $T=\bar T\circ\pi$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#11-diagrama-8))

El teorema da el de la dimensión con otra demostración. Como los isomorfismos conservan la dimensión y $\dim V/W=\dim V-\dim W$ ([capítulo 9](https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html)), de $V/\ker T\cong\operatorname{Im}T$ sale $\dim V-\operatorname{nul}T=\operatorname{rg}T$, el [teorema de la dimensión](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html). Y sirve para identificar espacios sin calcular bases: la derivada $D\colon\mathcal P_3\to\mathcal P_2$ es sobreyectiva y tiene por núcleo las constantes, que son $\mathcal P_0$, así que $\mathcal P_3/\mathcal P_0\cong\mathcal P_2$: «los polinomios de grado 3 salvo constantes» son lo mismo que los de grado 2, que es la idea de la integral indefinida. Los otros dos teoremas de isomorfismo (con $(U+W)/W\cong U/(U\cap W)$ y con cocientes de cocientes) y su lugar en las estructuras algebraicas están en [Álgebra abstracta](https://aaramirez.github.io/mate-algebra/temario.html).

Esta forma de pensar tardó en llegar. Grassmann describió en 1844 espacios de cualquier dimensión, Sylvester acuñó la palabra «matriz» en 1850, Cayley definió su producto y su álgebra en 1858, y la definición axiomática de espacio vectorial es de Peano (1888).

*Diagrama: **Una línea de tiempo.** De las matrices como tablas de números (Sylvester, Cayley) a los espacios vectoriales abstractos (Grassmann, Peano), a la forma canónica de Jordan y a los teoremas de isomorfismo de Emmy Noether.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#11-diagrama-9))

> **Laboratorio interactivo: V/núcleo ≅ imagen: colapsa cada recta paralela al núcleo de una proyección de R³ y mira las clases quedar en biyección con el plano imagen**
>
> Elige una transformación de $\mathbb R^3$ de rango 2. A la izquierda, el núcleo y las rectas paralelas a él (las clases); a la derecha, el plano imagen. Elige una clase con $a$ y $b$, muévete dentro de ella con $s$ y mira que la imagen no cambia; con «colapsar», cada recta se vuelve un punto.
>
> Arrastra en el espacio de la izquierda para girarlo. Elige una clase con a y b; con «s» te mueves sobre su recta (siempre dentro de la misma clase: la imagen no cambia). Con «colapsar» cada recta se encoge a un punto.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#11-lab-5

> **En la práctica.** **Coordenadas de cámara y de mundo.** Un programa de gráficos por computador o un robot describe cada objeto en varios sistemas de coordenadas a la vez: el del mundo, el de la cámara y el del propio objeto. Pasar de uno a otro es exactamente multiplicar por una matriz de cambio de coordenadas, y encadenar varios pasos es multiplicar sus matrices, en el orden que dice el teorema de composición. En un brazo robótico, la posición de la mano en el mundo es el producto de las matrices de cada articulación; en una escena 3D, la tarjeta gráfica aplica a millones de vértices por cuadro el producto de las matrices de modelo, vista y proyección. Se usan matrices de $4\times4$ en coordenadas homogéneas (*homogeneous coordinates*: a cada punto se le añade un $1$ al final), que permiten incluir también las traslaciones (ver [Geometría afín](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html)). Y hay que distinguir qué se conserva en cada cambio de marco: si los dos sistemas difieren solo por un giro y una traslación (un cambio rígido, con bases ortonormales), las longitudes y los ángulos no cambian, y la longitud de un brazo es la misma en el sistema del mundo y en el de la cámara; con una base cualquiera, en cambio, solo se conservan los invariantes de este capítulo (rango, determinante, traza), y las longitudes sí cambian.

## Ejercicios

**Ejercicio 11.1** ★☆☆. Sea $T\colon\mathbb R^2\to\mathbb R^3$, $T(x,y)=(x+y,\ x-y,\ 2x)$. Escribe $[T]_{\mathcal E}^{\mathcal E}$ (bases canónicas) y calcula $T(3,1)$ con la matriz.

**Pista.** Las columnas son $T(1,0)$ y $T(0,1)$, y la matriz es de $3\times2$.

**Solución.** $A=\begin{pmatrix}1&1\\1&-1\\2&0\end{pmatrix}$ y $A\begin{pmatrix}3\\1\end{pmatrix}=\begin{pmatrix}4\\2\\6\end{pmatrix}$.

**Ejercicio 11.2** ★☆☆. Con la matriz de $D\colon\mathcal P_3\to\mathcal P_2$ en las bases canónicas, deriva $5-x+4x^3$ multiplicando por la matriz.

**Pista.** Las coordenadas de $5-x+4x^3$ en $\{1,x,x^2,x^3\}$ son $(5,-1,0,4)$.

**Solución.** $\begin{pmatrix}0&1&0&0\\0&0&2&0\\0&0&0&3\end{pmatrix}(5,-1,0,4)=(-1,0,12)$, es decir, $-1+12x^2$.

**Ejercicio 11.3** ★★☆. Sea $T$ con matriz $A=\begin{pmatrix}4&-2\\1&1\end{pmatrix}$ en la base canónica y $\mathcal B=\{(2,1),(1,1)\}$. Calcula $[T]_{\mathcal B}$ y explica qué tiene de especial.

**Pista.** $[T]_{\mathcal B}=P^{-1}AP$ con $P=\begin{pmatrix}2&1\\1&1\end{pmatrix}$ y $P^{-1}=\begin{pmatrix}1&-1\\-1&2\end{pmatrix}$.

**Solución.** $AP=\begin{pmatrix}6&2\\3&2\end{pmatrix}$ y $P^{-1}AP=\begin{pmatrix}3&0\\0&2\end{pmatrix}$: es diagonal. Significa que $T(2,1)=3\,(2,1)$ y $T(1,1)=2\,(1,1)$: $T$ solo estira cada vector de la base. La traza (5) y el determinante (6) de $A$ se conservan.

**Ejercicio 11.4** ★★☆. Sean $\mathcal B=\{(1,2),(3,5)\}$ y $\mathcal C=\{(1,1),(0,1)\}$. Halla $P_{\mathcal C\leftarrow\mathcal B}$ y las coordenadas en $\mathcal C$ del vector $\mathbf v$ con $[\mathbf v]_{\mathcal B}=(2,-1)$.

**Pista.** La columna $j$ son las coordenadas en $\mathcal C$ del $j$-ésimo vector de $\mathcal B$: resuelve $a(1,1)+b(0,1)=(1,2)$ y lo mismo con $(3,5)$.

**Solución.** $(1,2)=1\cdot(1,1)+1\cdot(0,1)$ y $(3,5)=3\cdot(1,1)+2\cdot(0,1)$, luego $P_{\mathcal C\leftarrow\mathcal B}=\begin{pmatrix}1&3\\1&2\end{pmatrix}$ y $[\mathbf v]_{\mathcal C}=P(2,-1)=(-1,0)$. Comprobación: $\mathbf v=2(1,2)-(3,5)=(-1,-1)=-1\cdot(1,1)+0\cdot(0,1)$.

**Ejercicio 11.5** ★★☆. Con $T$ del ejercicio 1 y $S\colon\mathbb R^3\to\mathbb R^2$, $S(x,y,z)=(x+z,\ y-z)$, calcula la matriz de $S\circ T$ y comprueba con $T(1,0)$.

**Pista.** La matriz de $S$ es de $2\times3$; el producto $[S][T]$ es de $2\times2$.

**Solución.** $\begin{pmatrix}1&0&1\\0&1&-1\end{pmatrix}\begin{pmatrix}1&1\\1&-1\\2&0\end{pmatrix}=\begin{pmatrix}3&1\\-1&-1\end{pmatrix}$. Comprobación: $T(1,0)=(1,1,2)$ y $S(1,1,2)=(3,-1)$, la primera columna.

**Ejercicio 11.6** ★★☆. Decide si son semejantes, equivalentes o ninguna de las dos cosas: (a) $\operatorname{diag}(2,3)$ y $\operatorname{diag}(3,2)$; (b) $\begin{pmatrix}1&1\\0&2\end{pmatrix}$ y $\begin{pmatrix}1&0\\0&3\end{pmatrix}$; (c) $I_2$ y $\begin{pmatrix}1&1\\0&1\end{pmatrix}$.

**Pista.** Compara invariantes (traza, determinante, rango) y busca una $P$ cuando todos coincidan.

**Solución.** (a) Semejantes, con $P=\begin{pmatrix}0&1\\1&0\end{pmatrix}$ (intercambia el orden de la base); por tanto también equivalentes. (b) Las dos tienen rango 2 (equivalentes), pero las trazas son 3 y 4: no semejantes. (c) Equivalentes (rango 2), no semejantes ($P^{-1}IP=I$).

**Ejercicio 11.7** ★★★. Demuestra que si $B=P^{-1}AP$, entonces $B^k=P^{-1}A^kP$ para todo $k\ge1$, y que $A$ es invertible si y solo si $B$ lo es.

**Pista.** Para la potencia, $B^2=P^{-1}APP^{-1}AP$ y el $PP^{-1}$ del medio se cancela. Para lo otro, usa el determinante.

**Solución.** Por inducción: $B^{k+1}=B^kB=P^{-1}A^kP\,P^{-1}AP=P^{-1}A^{k+1}P$. Además $\det B=\det A$ ([Proposición 11.13](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#c11-invariantes)), y una matriz cuadrada es invertible si y solo si su determinante es distinto de cero.

**Ejercicio 11.8** ★★★. Sea $T\colon\mathbb R^4\to\mathbb R^3$ de matriz $M=\begin{pmatrix}1&2&0&1\\2&4&1&4\\3&6&1&5\end{pmatrix}$. ¿Qué dimensión tiene $\mathbb R^4/\ker T$? ¿Qué elemento de $\operatorname{Im}T$ corresponde a la clase de $(1,0,0,0)$ y cuál a la de $(-2,1,0,0)$?

**Pista.** Usa el [Teorema 11.18](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html#c11-isomorfismo): $\bar T(\mathbf v+\ker T)=T(\mathbf v)=M\mathbf v$. El rango de $M$ es 2.

**Solución.** $\mathbb R^4/\ker T\cong\operatorname{Im}T=\operatorname{Col}(M)$, de dimensión $\operatorname{rg}M=2$ (y $4-2=2$ cuadra con $\dim\ker T=2$). La clase de $(1,0,0,0)$ va a $M(1,0,0,0)=(1,2,3)$, la primera columna. El vector $(-2,1,0,0)$ está en el núcleo, así que su clase es la clase del cero y va a $\mathbf 0$.

## Con la IA

### Prompt para la IA: Revisar mi cambio de base

```
Te paso una matriz $A$ (de un operador en la base canónica de $\mathbb R^2$ o $\mathbb R^3$) y una base $\mathcal B$. Voy a calcular $[T]_{\mathcal B}$ de dos maneras: con las columnas $[T(\mathbf b_j)]_{\mathcal B}$ y con $P^{-1}AP$. No me des el resultado: dime si el orden de los factores y la matriz $P$ que usé (¿de $\mathcal B$ a $\mathcal E$ o al revés?) son correctos, y qué invariantes puedo comprobar para detectar un error.
```

### Prompt para la IA: Pares de matrices

```
Dame diez pares de matrices $2\times2$ o $3\times3$ y yo te digo si son equivalentes, semejantes o ninguna de las dos cosas. Corrige mis respuestas pidiéndome primero los invariantes (rango, traza, determinante) y explícame, cuando sean equivalentes pero no semejantes, qué falla.
```

## La idea clave

La transformación es una sola; su matriz depende de la base: $[T]_{\mathcal B}^{\mathcal C}$ tiene por columnas las coordenadas de $T(\mathbf v_j)$, la composición es el producto, y cambiar de base es multiplicar por matrices invertibles ($P^{-1}AP$ para un operador, $QAP$ en general). Matrices semejantes describen la misma transformación: comparten rango, determinante, traza y polinomio característico; las equivalentes comparten solo el rango, y el rango basta para clasificarlas.

## Pruébate

### Pruébate

- **¿Qué son las columnas de $[T]_{\mathcal B}^{\mathcal C}$?**
  Respuesta: Las coordenadas en $\mathcal C$ de las imágenes $T(\mathbf v_j)$ de los vectores de la base de salida $\mathcal B$.
- **¿Cuál es la matriz de $S\circ T$?**
  Respuesta: El producto $[S]_{\mathcal C}^{\mathcal D}[T]_{\mathcal B}^{\mathcal C}$, con la de $T$ a la derecha porque actúa primero.
- **Si las columnas de $P$ son los vectores de $\mathcal B$, ¿cómo se pasa de $[\mathbf v]_{\mathcal B}$ a $\mathbf v$?**
  Respuesta: $\mathbf v=P[\mathbf v]_{\mathcal B}$, y al revés $[\mathbf v]_{\mathcal B}=P^{-1}\mathbf v$.
- **¿Qué traza y determinante tiene $P^{-1}AP$?**
  Respuesta: Los mismos que $A$.
- **¿Cuándo son equivalentes dos matrices de $m\times n$?**
  Respuesta: Cuando tienen el mismo rango.
- **¿Por qué $\bar T$ está bien definida?**
  Respuesta: Porque si $\mathbf u-\mathbf v\in\ker T$ entonces $T(\mathbf u)=T(\mathbf v)$: el resultado no depende del representante.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la forma canónica racional (de Frobenius) y cuándo sirve para clasificar matrices semejantes en un cuerpo donde no hay autovalores?
   Pista: busca «rational canonical form Frobenius».
2. ¿Qué son las convenciones de Denavit-Hartenberg y cómo describen con cuatro parámetros cada articulación de un brazo robótico?
   Pista: busca «Denavit-Hartenberg parameters robotics».
3. ¿Cómo se demuestra el segundo teorema de isomorfismo?
   Pista: busca «second isomorphism theorem proof vector spaces».
4. ¿Por qué no existe una matriz de una transformación lineal entre espacios de dimensión infinita en el mismo sentido que aquí?
   Pista: busca «infinite-dimensional linear map matrix Schauder basis».
5. ¿Qué formas canónicas tiene la congruencia de formas cuadráticas (como $x^2+4xy+y^2$) y qué dice la ley de inercia de Sylvester?
   Pista: busca «Sylvester law of inertia congruence canonical form».

## Para saber más

### Para saber más

- [Change of basis, de 3Blue1Brown](https://www.3blue1brown.com/lessons/change-of-basis) · el cambio de base explicado con animaciones, en inglés
- [Change of basis](https://en.wikipedia.org/wiki/Change_of_basis) · la matriz de cambio de coordenadas y su relación con la matriz de una transformación, en inglés
- [Matrix similarity](https://en.wikipedia.org/wiki/Matrix_similarity) · semejanza, invariantes y la forma de Jordan, en inglés
- [Isomorphism theorems](https://en.wikipedia.org/wiki/Isomorphism_theorems) · los tres teoremas de isomorfismo, en inglés
- [Álgebra lineal con NumPy](https://numpy.org/doc/stable/reference/routines.linalg.html) · inv, solve, det, matrix_rank y las demás funciones que usa la práctica, en inglés
