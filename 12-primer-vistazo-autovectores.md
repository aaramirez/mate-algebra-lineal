---
titulo: "Un primer vistazo: vectores que no cambian de dirección"
curso: "Álgebra lineal"
posicion: "Capítulo 12 de 12"
url: https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Un primer vistazo: vectores que no cambian de dirección

*Si estiras una banda de goma en todas direcciones, casi todo lo que dibujaste sobre ella se tuerce; pero hay una o dos direcciones en que los puntos solo se alejan o se acercan, sin torcerse. Esas direcciones son los autovectores de la transformación. Si se escoge una base hecha con ellos, la matriz se vuelve diagonal, y entonces repetir la transformación mil veces es tan fácil como elevar números a una potencia. Este capítulo lo hace en el plano y en el espacio; la teoría completa queda para el curso siguiente.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Direcciones que la transformación solo estira

Una matriz cuadrada $A$ transforma cada vector $\mathbf v$ en otro, $A\mathbf v$. Casi siempre el resultado apunta a otro lado. La pregunta del capítulo es qué vectores son la excepción: aquellos para los que $A\mathbf v$ queda en la misma recta que $\mathbf v$, a lo sumo más largo, más corto o volteado.

**Definición 12.1** (autovalor y autovector). Sea $A\in M_n(\mathbb K)$. Un escalar $\lambda\in\mathbb K$ es un **autovalor** (*eigenvalue*) de $A$ si existe un vector $\mathbf v\neq\mathbf 0$ con $A\mathbf v=\lambda\mathbf v$; ese $\mathbf v$ es un **autovector** (*eigenvector*) de $A$ para $\lambda$. El conjunto $E_\lambda=\operatorname{Nu}(A-\lambda I)$, formado por $\mathbf 0$ y los autovectores para $\lambda$, es el **autoespacio** (*eigenspace*) de $\lambda$.

También se dice valor propio y vector propio, como en Geometría; «eigen» es «propio» en alemán, y el nombre viene de que son los vectores propios de la matriz, los que le pertenecen. La condición $\mathbf v\ne\mathbf 0$ no es un detalle: como $A\mathbf 0=\lambda\mathbf 0$ para todo $\lambda$, sin ella todos los números serían autovalores. El autoespacio $E_\lambda$ es un subespacio, porque es el núcleo de una matriz. Y $0$ es autovalor exactamente cuando $A$ no es invertible, porque entonces $\operatorname{Nu}(A)\neq\{\mathbf 0\}$ (por el [teorema de la matriz invertible](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html)).

**Ejemplo 12.2** (la simétrica A₁). Con $A_1=\begin{pmatrix}2&1\\1&2\end{pmatrix}$: $A_1(1,1)=(3,3)=3\,(1,1)$, así que $(1,1)$ es autovector de autovalor $3$; $A_1(1,-1)=(1,-1)$, autovector de autovalor $1$; y $A_1(1,0)=(2,1)$ no está en la recta de $(1,0)$: no es autovector. Cualquier múltiplo no nulo de $(1,1)$ también lo es.

*Diagrama: **Direcciones que solo se estiran.** Con $A_1$, el vector $(1,0)$ cambia de dirección; $(1,1)$ se estira tres veces sin salir de su recta, y $(1,-1)$ queda igual. Las rectas verdes son las direcciones propias.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html#12-diagrama-1))

La imagen completa es la del círculo unitario: $A_1$ lo convierte en una elipse, y los ejes de la elipse están justo en las direcciones propias. Eso pasa porque $A_1$ es simétrica; con una matriz cualquiera, los ejes de la elipse no tienen por qué coincidir con los autovectores.

*Diagrama: **El círculo y su imagen.** El semieje largo de la elipse mide 3 (el autovalor mayor) y el corto 1, y los dos apuntan a $(1,1)$ y a $(1,-1)$. Como el determinante es $3\cdot1=3$, el área pasa de $\pi$ a $3\pi$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html#12-diagrama-2))

> **Laboratorio interactivo: Busca las direcciones fijas: gira un vector unitario alrededor del origen y mira cuándo Av queda alineado con v**
>
> Gira el vector $\mathbf v$ (arrastrándolo o con el deslizador) y mira $A\mathbf v$. La curva de abajo mide cuánto se desalinean los dos, $\mathbf v\times A\mathbf v$: los ceros son las direcciones propias. Prueba una matriz simétrica, una cizalla (*shear*: la matriz que inclina el plano deslizando cada fila de puntos, como una baraja empujada de lado) y una rotación.
>
> Arrastra sobre el plano (o usa el deslizador) para girar el vector unitario v. Abajo, la curva mide cuánto se desalinean v y Av; donde vale 0, v es un autovector.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html#12-lab-1

Una propiedad que se usará a cada paso: los autovectores de autovalores distintos no se estorban.

**Proposición 12.3** (autovectores de autovalores distintos). Si $\mathbf v_1,\dots,\mathbf v_k$ son autovectores de $A$ con autovalores $\lambda_1,\dots,\lambda_k$ distintos dos a dos, entonces son linealmente independientes. En particular, si $A\in M_n$ tiene $n$ autovalores distintos, hay una base de $\mathbb K^n$ formada por autovectores.

La idea: si hubiera una relación de dependencia, se aplica $A$ para acortarla hasta llegar a una contradicción.

**Demostración · [Proposición 12.3](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html#c12-independientes).** Si fueran dependientes, hay una relación $c_1\mathbf v_1+\cdots+c_k\mathbf v_k=\mathbf 0$ con el menor número posible de coeficientes no nulos; se pueden numerar de modo que sean los de $\mathbf v_1,\dots,\mathbf v_s$, con $s\ge2$ (un solo término $c\mathbf v=\mathbf 0$ obligaría a $c=0$). Aplicando $A$ queda $\sum c_i\lambda_i\mathbf v_i=\mathbf 0$, y restando $\lambda_s$ veces la relación original, $\sum_{i<s}c_i(\lambda_i-\lambda_s)\mathbf v_i=\mathbf 0$: una relación con menos términos y coeficientes $c_i(\lambda_i-\lambda_s)\neq0$, contra la minimalidad. Para la última afirmación, $n$ vectores independientes en $\mathbb K^n$ son una base ([capítulo 7](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html)). $\blacksquare$

∎

## Calcular autovalores en $\mathbb R^2$ y $\mathbb R^3$ con el determinante

Probar vectores uno por uno no es un método. Hay una manera de encontrar los autovalores sin adivinar, y usa el determinante.

**Teorema 12.4** (los autovalores son las raíces del determinante). Un escalar $\lambda$ es autovalor de $A\in M_n(\mathbb K)$ si y solo si $\det(A-\lambda I)=0$.

**Demostración · [Teorema 12.4](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html#c12-det-cero).** $\lambda$ es autovalor $\iff$ el sistema $(A-\lambda I)\mathbf v=\mathbf 0$ tiene una solución no trivial $\iff$ $A-\lambda I$ no es invertible (teorema de la matriz invertible, [capítulo 3](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html)) $\iff$ $\det(A-\lambda I)=0$ ([capítulo 4](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html)). $\blacksquare$

∎

**Definición 12.5** (polinomio característico). El **polinomio característico** (*characteristic polynomial*) de $A\in M_n(\mathbb K)$ es $p_A(\lambda)=\det(A-\lambda I)$, un polinomio de grado $n$ en $\lambda$. Sus raíces son los autovalores.

Desarrollado, para $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$ queda $p_A(\lambda)=(a-\lambda)(d-\lambda)-bc=\lambda^2-(a+d)\lambda+(ad-bc)$, es decir,

$$
p_A(\lambda)=\lambda^2-(\operatorname{tr}A)\,\lambda+\det A.
$$

Para una de $3\times3$, $p_A(\lambda)=-\lambda^3+(\operatorname{tr}A)\lambda^2-c\,\lambda+\det A$, con $c$ la suma de los tres menores principales de $2\times2$. En los dos casos el término constante es $p_A(0)=\det A$ y el siguiente coeficiente trae la traza. Un polinomio de grado $n$ tiene a lo sumo $n$ raíces, así que una matriz de $n\times n$ tiene a lo sumo $n$ autovalores. Y como un polinomio real de grado impar cambia de signo, toda matriz real de $3\times3$ tiene al menos un autovalor real: es la razón de que toda rotación del espacio tenga un eje. Si la matriz es ortogonal con determinante $1$ (una rotación), ese autovalor real es $1$, y su autovector es el eje.

*Diagrama: **Cuatro pasos.** Polinomio característico, raíces, núcleo de $A-\lambda I$ para cada raíz, y autovectores. Con $A_1$: $\lambda^2-4\lambda+3$, raíces $3$ y $1$, y vectores $(1,1)$ y $(1,-1)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html#12-diagrama-3))

**Ejemplo 12.6** (la simétrica A₁ paso a paso). $p_{A_1}(\lambda)=\lambda^2-4\lambda+3=(\lambda-3)(\lambda-1)$. Para $\lambda=3$: $A_1-3I=\begin{pmatrix}-1&1\\1&-1\end{pmatrix}$, con núcleo $\operatorname{gen}\{(1,1)\}$. Para $\lambda=1$: $A_1-I=\begin{pmatrix}1&1\\1&1\end{pmatrix}$, con núcleo $\operatorname{gen}\{(1,-1)\}$. Se cumple que $3+1=4=\operatorname{tr}A_1$ y $3\cdot1=3=\det A_1$.

**Ejemplo 12.7** (una de 3×3 con un autovalor repetido). Sea $A_3=\begin{pmatrix}2&1&1\\1&2&1\\1&1&2\end{pmatrix}$. Su traza es 6 y su determinante 4, y $p_{A_3}(\lambda)=-(\lambda-4)(\lambda-1)^2$. Para $\lambda=4$, el núcleo de $A_3-4I$ es $\operatorname{gen}\{(1,1,1)\}$. Para $\lambda=1$ (raíz doble), $A_3-I$ es la matriz de unos, de rango 1, y su núcleo es el plano $x+y+z=0$, de dimensión 2: $\operatorname{gen}\{(1,-1,0),(1,0,-1)\}$. Hay tres autovectores independientes aunque solo haya dos autovalores distintos. Otra vez, $4+1+1=6=\operatorname{tr}A_3$ y $4\cdot1\cdot1=4=\det A_3$.

> **Laboratorio interactivo: El polinomio característico: mueve las entradas de una matriz 2×2 y mira la parábola det(A − λI) cortar el eje en los autovalores**
>
> Cambia las cuatro entradas. La parábola $p(\lambda)=\lambda^2-(\operatorname{tr}A)\lambda+\det A$ se mueve, y donde corta el eje horizontal están los autovalores, con sus autovectores en la lectura. Cuando no corta el eje, los autovalores son complejos.
>
> Cambia las entradas (enteras) y mira cómo se mueve la parábola. Sus cortes con el eje horizontal son los autovalores; el vértice está siempre en λ = traza/2.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html#12-lab-3

## Autovectores y la matriz en una base de autovectores

Aquí el capítulo anterior da su fruto. Si se elige una base formada por autovectores, la matriz de la transformación en ella es diagonal.

**Teorema 12.8** (la matriz en una base de autovectores). Sea $T\colon V\to V$ lineal y $\mathcal B=\{\mathbf v_1,\dots,\mathbf v_n\}$ una base de $V$. Entonces cada $\mathbf v_j$ es un autovector de $T$, con autovalor $\lambda_j$, si y solo si $[T]_{\mathcal B}=\operatorname{diag}(\lambda_1,\dots,\lambda_n)$. En forma matricial: si las columnas de $P$ son autovectores independientes de $A\in M_n(\mathbb K)$ y $D=\operatorname{diag}(\lambda_1,\dots,\lambda_n)$, entonces $P^{-1}AP=D$, es decir, $A=PDP^{-1}$.

La idea: la columna $j$ de la matriz son las coordenadas de $T(\mathbf v_j)$; si $T(\mathbf v_j)=\lambda_j\mathbf v_j$, esas coordenadas son $\lambda_j\mathbf e_j$.

**Demostración · [Teorema 12.8](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html#c12-base-propia).** La columna $j$ de $[T]_{\mathcal B}$ es $[T(\mathbf v_j)]_{\mathcal B}$ ([capítulo 11](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html)). Si $T(\mathbf v_j)=\lambda_j\mathbf v_j$, es $\lambda_j[\mathbf v_j]_{\mathcal B}=\lambda_j\mathbf e_j$, y las columnas forman la matriz diagonal. Recíprocamente, si $[T]_{\mathcal B}$ es diagonal, su columna $j$ es $\lambda_j\mathbf e_j$, o sea $T(\mathbf v_j)=\lambda_j\mathbf v_j$. La versión matricial es el [teorema de cambio de base](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html) con $\mathcal B'$ de vectores las columnas de $P$. $\blacksquare$

∎

**Ejemplo 12.9** (la diagonalización de A₁ y de A₃). Con $P=\begin{pmatrix}1&1\\1&-1\end{pmatrix}$ (las columnas son $(1,1)$ y $(1,-1)$) y $P^{-1}=\tfrac12\begin{pmatrix}1&1\\1&-1\end{pmatrix}$: $A_1P=\begin{pmatrix}3&1\\3&-1\end{pmatrix}$ y $P^{-1}A_1P=\begin{pmatrix}3&0\\0&1\end{pmatrix}=\operatorname{diag}(3,1)$. Para $A_3$, con las columnas $(1,1,1)$, $(1,-1,0)$ y $(1,0,-1)$, sale $P^{-1}A_3P=\operatorname{diag}(4,1,1)$.

*Diagrama: **El cuadrado, con una base propia.** Es el mismo cuadrado de coordenadas del capítulo 11, pero ahora la flecha de arriba es diagonal: en la base de autovectores, la transformación solo multiplica cada coordenada por su autovalor. A la derecha, el cuadrado de la base propia se estira tres veces en la dirección de $(1,1)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html#12-diagrama-5))

Las matrices $A$ y $D=P^{-1}AP$ son semejantes ([capítulo 11](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html)): describen la misma transformación, una en la base canónica y otra en la base propia. Por eso conservan el determinante y la traza, y por eso $\det A=\lambda_1\cdots\lambda_n$ y $\operatorname{tr}A=\lambda_1+\cdots+\lambda_n$ en los dos ejemplos de arriba. Cuando existe una base de autovectores se dice que la matriz es **diagonalizable** (*diagonalizable*); el [Proposición 12.3](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html#c12-independientes) garantiza que lo es si tiene $n$ autovalores distintos.

## Ejemplos: estiramiento, cizalla y rotación (sin autovalores reales)

Tres matrices del plano muestran los tres comportamientos posibles de una matriz de $2\times2$ real.

**Ejemplo 12.10** (estiramiento, cizalla y rotación). **Estiramiento** $\begin{pmatrix}2&0\\0&1\end{pmatrix}$: $p(\lambda)=(\lambda-2)(\lambda-1)$, autovectores $\mathbf e_1$ (autovalor 2) y $\mathbf e_2$ (autovalor 1). Si ambos factores coincidieran, $kI$, todo vector sería autovector. **Cizalla** $S=\begin{pmatrix}1&1\\0&1\end{pmatrix}$: $p(\lambda)=(\lambda-1)^2$, un solo autovalor, $1$; pero $S-I=\begin{pmatrix}0&1\\0&0\end{pmatrix}$ tiene núcleo $\operatorname{gen}\{\mathbf e_1\}$, de dimensión 1, así que solo hay autovectores en la dirección de $\mathbf e_1$ y **no existe una base de autovectores**. **Rotación** $R_\theta$: $p(\lambda)=\lambda^2-2\cos\theta\,\lambda+1$, de discriminante (*discriminant*, lo que va bajo la raíz de la fórmula de la ecuación cuadrática) $4\cos^2\theta-4=-4\operatorname{sen}^2\theta$, negativo salvo cuando $\theta=0$ o $\theta=\pi$: ninguna recta del plano queda en su sitio, y no hay autovalores reales.

*Diagrama: **Tres comportamientos.** El círculo de vectores y su imagen: el estiramiento deja dos direcciones, la cizalla una y la rotación ninguna. Debajo de cada una, su matriz y sus autovalores.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html#12-diagrama-4))

Con números complejos ([Sistemas numéricos](https://aaramirez.github.io/mate-numeros/10-complejos.html)) la rotación sí tiene autovalores: $\lambda=\cos\theta\pm i\operatorname{sen}\theta$. Para $R_{90^\circ}=\begin{pmatrix}0&-1\\1&0\end{pmatrix}$ son $\pm i$, con autovectores $(1,\mp i)$: por ejemplo, $R_{90^\circ}(1,-i)=(i,1)=i\,(1,-i)$. Como el polinomio tiene coeficientes reales, los autovalores complejos aparecen siempre en pares conjugados. Hay más gestos de Geometría con sus autovalores: la reflexión en una recta tiene $1$ (en la recta) y $-1$ (en la perpendicular); la proyección sobre el eje $x$, $\begin{pmatrix}1&0\\0&0\end{pmatrix}$, tiene $1$ y $0$, y el $0$ confirma que no es invertible.

El discriminante del polinomio de $2\times2$ resume todo en un árbol de decisión.

*Diagrama: **El discriminante decide.** Con $\Delta=(\operatorname{tr}A)^2-4\det A$: si $\Delta>0$, dos autovalores reales distintos y una base de autovectores; si $\Delta=0$, un autovalor doble (y entonces o $A=\lambda I$ o es una matriz como la cizalla, un bloque de Jordan); si $\Delta<0$, un par de complejos conjugados y ninguna dirección real.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html#12-diagrama-6))

> **Laboratorio interactivo: Tres comportamientos: aplica un estiramiento, una cizalla y una rotación a un círculo de vectores y mira sus autovectores marcados o ausentes**
>
> Elige el tipo de transformación y mueve su parámetro. Se dibuja el círculo de vectores y su imagen; las rectas verdes son las direcciones propias reales, y la lectura da el polinomio característico y los autovalores. Con la rotación no se marca ninguna.
>
> Mueve el parámetro. Los segmentos grises unen cada vector con su imagen; los verdes son los vectores que quedan en su recta. Con la rotación ninguno lo hace (salvo ángulo 0° o 180°).
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html#12-lab-4

## Potencias de una matriz y el comportamiento a largo plazo

Repetir una transformación, $A\mathbf x,\ A^2\mathbf x,\ A^3\mathbf x,\dots$, describe procesos que se repiten cada paso: un año, un día, una vuelta del algoritmo. Elevar una matriz a la potencia $k$ cuesta $k-1$ productos, pero en una base propia es elevar números.

**Proposición 12.11** (potencias de una matriz diagonalizable). Si $A=PDP^{-1}$ con $D=\operatorname{diag}(\lambda_1,\dots,\lambda_n)$, entonces para todo $k\ge1$,

$$
A^k=PD^kP^{-1},\qquad D^k=\operatorname{diag}(\lambda_1^k,\dots,\lambda_n^k).
$$

**Demostración · [Proposición 12.11](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html#c12-potencias).** Por inducción: $A^{k+1}=A^kA=PD^kP^{-1}\,PDP^{-1}=PD^{k+1}P^{-1}$, porque $P^{-1}P=I$ en el medio (es el [ejercicio 7 del capítulo 11](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html)). La potencia de una diagonal eleva cada entrada, pues el producto de diagonales multiplica entrada por entrada. $\blacksquare$

∎

**Ejemplo 12.12** (A₁ elevada a la k). Con $P$ y $D=\operatorname{diag}(3,1)$ de arriba, $A_1^k=P\operatorname{diag}(3^k,1)P^{-1}=\tfrac12\begin{pmatrix}3^k+1&3^k-1\\3^k-1&3^k+1\end{pmatrix}$. Con $k=1$ da $A_1$ y con $k=10$, $\begin{pmatrix}29525&29524\\29524&29525\end{pmatrix}$, sin multiplicar diez veces.

A largo plazo manda el autovalor de mayor valor absoluto. Si $\mathbf x=c_1\mathbf v_1+c_2\mathbf v_2$, entonces $A^k\mathbf x=c_1\lambda_1^k\mathbf v_1+c_2\lambda_2^k\mathbf v_2$. Con $\lvert\lambda_1\rvert>\lvert\lambda_2\rvert$ y $c_1\neq0$, el primer sumando termina dominando y $A^k\mathbf x$ se alinea con $\mathbf v_1$, el **autovector dominante** (*dominant eigenvector*). Con $A_1$ y $\mathbf x=(1,0)=\tfrac12(1,1)+\tfrac12(1,-1)$ se tiene $A_1^k\mathbf x=\tfrac12 3^k(1,1)+\tfrac12(1,-1)$: los puntos son $(1,0),(2,1),(5,4),(14,13),\dots$ y se acercan a la recta $y=x$.

*Diagrama: **Iterar.** Los primeros puntos $A_1^k(1,0)$ y el ángulo que forman con la dirección $(1,1)$ del autovector dominante: de $45^\circ$ baja a $18{,}4^\circ$, $6{,}3^\circ$, $2{,}1^\circ$, $0{,}7^\circ$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html#12-diagrama-7))

La regla para el tamaño: con $\lvert\lambda\rvert<1$ la componente en esa dirección se encoge hacia el origen, con $\lvert\lambda\rvert>1$ crece, y con $\lvert\lambda\rvert=1$ ni crece ni se encoge. Si los dos autovalores son menores que 1 en valor absoluto, todos los puntos caen al origen; si ambos son mayores, escapan; si uno es menor y otro mayor, escapan casi todos, salvo los que empiezan exactamente en la dirección del autovalor menor.

*Diagrama: **Tres regímenes.** Con $D=\operatorname{diag}(0{,}6;\,0{,}8)$ todo cae; con $\operatorname{diag}(1{,}35;\,1{,}2)$ todo escapa; con $\operatorname{diag}(1{,}5;\,0{,}5)$ hay una dirección que cae y otra que escapa.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html#12-diagrama-8))

> **Laboratorio interactivo: Iterar una matriz: aplica A muchas veces a un punto y mira cómo se alinea con el autovector dominante**
>
> Arrastra el punto inicial y aplica $A$ paso a paso. Los puntos $A^k\mathbf x$ se dibujan (si activas «solo la dirección», sobre un círculo) y la lectura da el ángulo con el autovector dominante y la razón entre un paso y el anterior, que se acerca al autovalor dominante.
>
> Arrastra el punto naranja (el punto inicial x) o escribe la matriz. Con «solo la dirección», cada A^k x se reescala al tamaño de x para que se vea cómo gira hacia el autovector dominante.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html#12-lab-2

> **Laboratorio interactivo: Predice con los autovalores: con |λ| mayor o menor que 1, predice si los puntos escapan o caen al origen y compruébalo**
>
> La página propone una matriz con autovalores escondidos. Predice qué hará una nube de puntos al aplicar la matriz muchas veces, comprueba y mira el marcador. La semilla visible permite que dos personas comparen.
>
> Mira la matriz, decide qué crees que pasará y pulsa «Comprobar»: se revelan los autovalores y se desbloquea el deslizador de pasos.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html#12-lab-5

**Ejemplo 12.13** (el clima como cadena de dos estados). Un lugar tiene días soleados y lluviosos. Después de un día soleado, el siguiente es soleado con probabilidad $\tfrac9{10}$ y lluvioso con $\tfrac1{10}$; después de un día lluvioso, es soleado con $\tfrac12$ y lluvioso con $\tfrac12$. Si el reparto de hoy es el vector (soleado, lluvioso), el de mañana es $M\mathbf x$ con $M=\begin{pmatrix}\tfrac9{10}&\tfrac12\\\tfrac1{10}&\tfrac12\end{pmatrix}$. Su polinomio característico es $\lambda^2-\tfrac75\lambda+\tfrac25=(\lambda-1)(\lambda-\tfrac25)$: autovalores $1$ y $\tfrac25$, con autovectores $(5,1)$ para $1$ y $(-1,1)$ para $\tfrac25$. El autovalor $\tfrac25<1$ hace desaparecer la segunda componente, y el reparto se acerca, desde cualquier punto de partida, a $\tfrac16(5,1)$: a largo plazo, cinco de cada seis días son soleados. Un modelo así, en que el estado de mañana depende solo del de hoy, es una cadena de Markov (*Markov chain*), y se estudia con más cuidado en [Procesos estocásticos](https://aaramirez.github.io/mate-procesos-estocasticos/temario.html).

> **En la práctica.** **PageRank y poblaciones.** El *PageRank* que usó el buscador de Google en sus comienzos (Brin y Page, 1998) es el autovector de autovalor 1 de una matriz enorme: la de enlaces entre páginas, normalizada para que cada columna sume 1 y combinada con un factor de amortiguación (la probabilidad de seguir un enlace en vez de saltar a una página al azar). Es también su autovector dominante y se calcula justo como en el laboratorio de iterar: se parte de un reparto cualquiera y se aplica la matriz hasta que deja de cambiar. En ecología, la matriz de Leslie (Patrick Leslie, 1945) reparte una población en clases de edad; su autovalor dominante dice si la población crece ($>1$), se mantiene ($=1$) o se extingue ($<1$) por generación, y su autovector dominante da la proporción de cada edad a largo plazo. En las dos aplicaciones, nadie calcula los autovalores con el polinomio característico: se usan métodos iterativos de las bibliotecas de álgebra lineal, que es el tema de [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).

### Práctica (en la terminal): Autovalores y autovectores con NumPy

Vas a calcular con `np.linalg.eig` los autovalores y autovectores de una simétrica, de una cizalla y de una rotación, y a ver cómo se alinean las potencias con el autovector dominante. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-lineal`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-lineal
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal
source .venv/bin/activate
```

1. Guarda este programa como `autovectores.py` dentro de `algebra-lineal`.

```
"""Autovalores y autovectores con NumPy: simétrica, cizalla y rotación.

Uso: python autovectores.py
"""
import numpy as np

np.set_printoptions(precision=4, suppress=True)

matrices = {
    "simétrica (2 1 ; 1 2)": np.array([[2, 1], [1, 2]], dtype=float),
    "cizalla (1 1 ; 0 1)": np.array([[1, 1], [0, 1]], dtype=float),
    "rotación de 90 grados": np.array([[0, -1], [1, 0]], dtype=float),
}

def autos(A):
    """eig de NumPy; si todos los autovalores son reales, devuelve arreglos reales."""
    valores, vectores = np.linalg.eig(A)  # las columnas de "vectores" son los autovectores
    if np.all(np.abs(valores.imag) < 1e-12):
        valores, vectores = valores.real, vectores.real
    return valores, vectores

for nombre, A in matrices.items():
    valores, vectores = autos(A)
    print(nombre)
    print("  autovalores:", valores)
    print("  autovectores (columnas):\n", vectores)
    print("  rango de la matriz de autovectores:", np.linalg.matrix_rank(vectores, tol=1e-8))
    for k in range(2):
        v = vectores[:, k]
        print(f"  comprobación A v = lambda v para la columna {k + 1}:", np.allclose(A @ v, valores[k] * v))
    print()

# La simétrica: autovectores perpendiculares y A = P D P^-1
A = matrices["simétrica (2 1 ; 1 2)"]
valores, P = autos(A)
print("producto escalar de los dos autovectores:", round(float(P[:, 0] @ P[:, 1]), 10))
D = np.diag(valores)
print("P D P^-1 =\n", P @ D @ np.linalg.inv(P))

# Potencias: A^10 = P D^10 P^-1, y la dirección de A^k x se acerca al autovector dominante
A10 = P @ np.diag(valores ** 10) @ np.linalg.inv(P)
print("\nA^10 con P D^10 P^-1:\n", A10)
print("A^10 con matrix_power:\n", np.linalg.matrix_power(A, 10))
x = np.array([1.0, 0.0])
for k in (0, 1, 2, 3, 5, 10):
    y = np.linalg.matrix_power(A, k) @ x
    print(f"k = {k:2d}   A^k x = {y}   dirección = {y / np.linalg.norm(y)}")
```

Desde NumPy 2.5, `eig` devuelve siempre arreglos complejos, aunque los autovalores sean reales (por ejemplo `3.+0.j`); en versiones anteriores devolvía reales cuando podía. La función `autos` deja reales los resultados cuando la parte imaginaria es cero, así que la salida es igual en ambas.

2. Córrelo:

```
# Windows
python autovectores.py

# macOS y Linux
python3 autovectores.py
```

En esta máquina, la salida fue (el orden de los autovalores y el signo de los autovectores pueden cambiar de una versión de NumPy a otra):

```
simétrica (2 1 ; 1 2)
  autovalores: [3. 1.]
  autovectores (columnas):
 [[ 0.7071 -0.7071]
 [ 0.7071  0.7071]]
  rango de la matriz de autovectores: 2
  comprobación A v = lambda v para la columna 1: True
  comprobación A v = lambda v para la columna 2: True

cizalla (1 1 ; 0 1)
  autovalores: [1. 1.]
  autovectores (columnas):
 [[ 1. -1.]
 [ 0.  0.]]
  rango de la matriz de autovectores: 1
  comprobación A v = lambda v para la columna 1: True
  comprobación A v = lambda v para la columna 2: True

rotación de 90 grados
  autovalores: [0.+1.j 0.-1.j]
  autovectores (columnas):
 [[0.7071+0.j     0.7071-0.j    ]
 [0.    -0.7071j 0.    +0.7071j]]
  rango de la matriz de autovectores: 2
  comprobación A v = lambda v para la columna 1: True
  comprobación A v = lambda v para la columna 2: True

producto escalar de los dos autovectores: 0.0
P D P^-1 =
 [[2. 1.]
 [1. 2.]]

A^10 con P D^10 P^-1:
 [[29525. 29524.]
 [29524. 29525.]]
A^10 con matrix_power:
 [[29525. 29524.]
 [29524. 29525.]]
k =  0   A^k x = [1. 0.]   dirección = [1. 0.]
k =  1   A^k x = [2. 1.]   dirección = [0.8944 0.4472]
k =  2   A^k x = [5. 4.]   dirección = [0.7809 0.6247]
k =  3   A^k x = [14. 13.]   dirección = [0.7328 0.6805]
k =  5   A^k x = [122. 121.]   dirección = [0.71   0.7042]
k = 10   A^k x = [29525. 29524.]   dirección = [0.7071 0.7071]
```

**Qué observar:** la rotación tiene autovalores complejos, $\pm i$, y ninguna dirección real. La simétrica tiene autovectores perpendiculares (producto escalar 0), y $PDP^{-1}$ devuelve la matriz original. La cizalla tiene el autovalor 1 repetido, pero sus dos «autovectores» son paralelos: la matriz de autovectores tiene rango 1, así que no hay base de autovectores. Y las potencias de la simétrica se alinean con $(1,1)/\sqrt2\approx(0{,}7071;\,0{,}7071)$.

## La teoría completa (diagonalización, Jordan, teorema espectral) está en Álgebra lineal avanzada

Este capítulo dejó varias preguntas abiertas a propósito. ¿Cuándo una matriz es diagonalizable? La cizalla no lo es, y $A_3$, con un autovalor repetido, sí; la diferencia la miden la multiplicidad (*multiplicity*, cuántas veces aparece la raíz) de la raíz del polinomio característico y la dimensión del autoespacio. ¿Qué forma sencilla tienen las que no se diagonalizan? La **forma de Jordan** (*Jordan normal form*) las deja casi diagonales, con unos justo encima de la diagonal. ¿Por qué la simétrica $A_1$ tiene autovectores perpendiculares? Porque toda matriz real simétrica los tiene: es el **teorema espectral** (*spectral theorem*), que es la versión general de la diagonalización de formas cuadráticas que Geometría hizo en el plano. Y una curiosidad que se puede comprobar ya: toda matriz anula a su polinomio característico (teorema de Cayley y Hamilton, *Cayley–Hamilton theorem*); con $A_1$, $A_1^2-4A_1+3I=\begin{pmatrix}5&4\\4&5\end{pmatrix}-\begin{pmatrix}8&4\\4&8\end{pmatrix}+\begin{pmatrix}3&0\\0&3\end{pmatrix}=O$. Todo eso está en [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/temario.html).

*Diagrama: **Qué hay aquí y qué sigue.** A la izquierda, lo que este capítulo muestra en $\mathbb R^2$ y $\mathbb R^3$. A la derecha, lo que el curso de Álgebra lineal avanzada demuestra en general.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/12-primer-vistazo-autovectores.html#12-diagrama-9))

## Ejercicios

**Ejercicio 12.1** ★☆☆. Sea $N=\begin{pmatrix}1&2\\2&1\end{pmatrix}$. ¿Cuáles de los vectores $(1,1)$, $(1,0)$, $(1,-1)$ y $(2,2)$ son autovectores de $N$ y con qué autovalor?

**Pista.** Calcula $N\mathbf v$ y mira si es un múltiplo de $\mathbf v$.

**Solución.** $N(1,1)=(3,3)$: sí, autovalor $3$. $N(1,0)=(1,2)$: no. $N(1,-1)=(-1,1)=-1\cdot(1,-1)$: sí, autovalor $-1$. $N(2,2)=(6,6)=3\,(2,2)$: sí, autovalor $3$ (los múltiplos de un autovector son autovectores).

**Ejercicio 12.2** ★☆☆. Halla los autovalores y autovectores de $\begin{pmatrix}4&1\\2&3\end{pmatrix}$.

**Pista.** $p(\lambda)=\lambda^2-(\operatorname{tr})\lambda+\det$, con traza 7 y determinante 10.

**Solución.** $\lambda^2-7\lambda+10=(\lambda-5)(\lambda-2)$. Para $5$: $\begin{pmatrix}-1&1\\2&-2\end{pmatrix}$ tiene núcleo $\operatorname{gen}\{(1,1)\}$. Para $2$: $\begin{pmatrix}2&1\\2&1\end{pmatrix}$ tiene núcleo $\operatorname{gen}\{(1,-2)\}$.

**Ejercicio 12.3** ★★☆. Para $A=\begin{pmatrix}1&2\\3&2\end{pmatrix}$ halla los autovalores, una matriz $P$ y una diagonal $D$ con $P^{-1}AP=D$.

**Pista.** Traza $3$, determinante $-4$. Resuelve $(A-\lambda I)\mathbf v=\mathbf 0$ para cada autovalor.

**Solución.** $\lambda^2-3\lambda-4=(\lambda-4)(\lambda+1)$. Para $4$: $\begin{pmatrix}-3&2\\3&-2\end{pmatrix}$, núcleo $\operatorname{gen}\{(2,3)\}$. Para $-1$: $\begin{pmatrix}2&2\\3&3\end{pmatrix}$, núcleo $\operatorname{gen}\{(1,-1)\}$. Con $P=\begin{pmatrix}2&1\\3&-1\end{pmatrix}$ y $D=\operatorname{diag}(4,-1)$ se tiene $P^{-1}AP=D$.

**Ejercicio 12.4** ★★☆. Halla los autovalores de $B=\begin{pmatrix}2&0&0\\0&3&4\\0&4&9\end{pmatrix}$ y comprueba que su suma es la traza y su producto es el determinante.

**Pista.** $B$ es diagonal por bloques: un autovalor $2$ y el de la matriz $\begin{pmatrix}3&4\\4&9\end{pmatrix}$.

**Solución.** $p_B(\lambda)=(2-\lambda)\bigl(\lambda^2-12\lambda+11\bigr)=(2-\lambda)(\lambda-1)(\lambda-11)$: autovalores $2$, $1$ y $11$. Suma: $14=\operatorname{tr}B=2+3+9$. Producto: $22=\det B=2\,(27-16)$. Los autovectores son $(1,0,0)$, $(0,2,-1)$ y $(0,1,2)$, perpendiculares entre sí porque $B$ es simétrica.

**Ejercicio 12.5** ★★☆. Demuestra que la cizalla $\begin{pmatrix}1&k\\0&1\end{pmatrix}$ con $k\ne0$ no tiene una base de $\mathbb R^2$ formada por autovectores.

**Pista.** Calcula el único autovalor y el autoespacio correspondiente.

**Solución.** $p(\lambda)=(1-\lambda)^2$, el único autovalor es $1$ y $E_1=\operatorname{Nu}\begin{pmatrix}0&k\\0&0\end{pmatrix}=\{(x,0)\}$, de dimensión 1 porque $k\ne0$. Dos autovectores cualesquiera estarían en esa recta y serían dependientes, así que no hay dos independientes.

**Ejercicio 12.6** ★★☆. Calcula $A_1^5$, con $A_1=\begin{pmatrix}2&1\\1&2\end{pmatrix}$, usando $A_1=PDP^{-1}$.

**Pista.** Usa $A_1^k=\tfrac12\begin{pmatrix}3^k+1&3^k-1\\3^k-1&3^k+1\end{pmatrix}$ con $k=5$.

**Solución.** $3^5=243$, así que $A_1^5=\tfrac12\begin{pmatrix}244&242\\242&244\end{pmatrix}=\begin{pmatrix}122&121\\121&122\end{pmatrix}$.

**Ejercicio 12.7** ★★★. Demuestra que si $A\mathbf v=\lambda\mathbf v$ con $\mathbf v\ne\mathbf 0$, entonces $A^k\mathbf v=\lambda^k\mathbf v$ para todo $k\ge1$; y que si además $A$ es invertible, $\lambda\neq0$ y $\mathbf v$ es autovector de $A^{-1}$ con autovalor $1/\lambda$.

**Pista.** Para la potencia usa inducción. Para la inversa, aplica $A^{-1}$ a los dos lados de $A\mathbf v=\lambda\mathbf v$.

**Solución.** $A^{k+1}\mathbf v=A(A^k\mathbf v)=A(\lambda^k\mathbf v)=\lambda^k A\mathbf v=\lambda^{k+1}\mathbf v$. Si $A$ es invertible, $0$ no es autovalor (el núcleo es trivial), luego $\lambda\ne0$. De $A\mathbf v=\lambda\mathbf v$ sale $\mathbf v=\lambda A^{-1}\mathbf v$, es decir, $A^{-1}\mathbf v=\tfrac1\lambda\mathbf v$.

**Ejercicio 12.8** ★★★. Cada año, el $10\,\%$ de las personas que viven en la ciudad se va al campo y el $20\,\%$ de las que viven en el campo se va a la ciudad. Con $M=\begin{pmatrix}\tfrac9{10}&\tfrac15\\\tfrac1{10}&\tfrac45\end{pmatrix}$ (reparto ciudad, campo), halla los autovalores de $M$ y el reparto a largo plazo.

**Pista.** Uno de los autovalores es $1$. El reparto a largo plazo es el autovector de ese autovalor, con suma de entradas igual a 1.

**Solución.** Traza $\tfrac{17}{10}$ y determinante $\tfrac{7}{10}$: $\lambda^2-\tfrac{17}{10}\lambda+\tfrac7{10}=(\lambda-1)(\lambda-\tfrac7{10})$. Para $\lambda=1$: $M-I=\begin{pmatrix}-\tfrac1{10}&\tfrac15\\\tfrac1{10}&-\tfrac15\end{pmatrix}$, núcleo $\operatorname{gen}\{(2,1)\}$. El otro autovalor, $\tfrac7{10}$, es menor que 1 en valor absoluto, así que su componente desaparece, y el reparto tiende a $\tfrac13(2,1)$: dos tercios en la ciudad y un tercio en el campo.

## Con la IA

### Prompt para la IA: Revisar mis autovalores

```
Te paso una matriz de $2\times2$ o de $3\times3$ y los autovalores y autovectores que obtuve. No me des la respuesta: dime si mi polinomio característico es correcto (comprobando traza y determinante), si cada vector cumple $A\mathbf v=\lambda\mathbf v$ y si me falta alguna dirección propia.
```

### Prompt para la IA: Predecir el largo plazo

```
Dame cinco matrices de $2\times2$ con autovalores reales. Yo te digo si, al aplicarlas muchas veces a un punto cualquiera, los puntos caen al origen, escapan o dependen de la dirección, y a qué recta se alinean. Corrige mi predicción pidiéndome primero los autovalores y qué pasa con $\lvert\lambda\rvert$ mayor o menor que 1.
```

## La idea clave

En una base de autovectores, la transformación solo estira cada eje: $A=PDP^{-1}$ con $D$ diagonal. Los autovalores son las raíces de $\det(A-\lambda I)$, los autovectores son los núcleos de $A-\lambda I$, y las potencias $A^k=PD^kP^{-1}$ las gobierna el autovalor de mayor valor absoluto. No toda matriz tiene base de autovectores (la cizalla no) ni autovalores reales (la rotación no); eso queda para Álgebra lineal avanzada.

## Pruébate

### Pruébate

- **¿Qué significa $A\mathbf v=\lambda\mathbf v$ para $\mathbf v\neq\mathbf 0$?**
  Respuesta: Que $\mathbf v$ es un autovector de $A$ con autovalor $\lambda$: $A$ solo lo estira (o lo voltea, o lo encoge), sin sacarlo de su recta.
- **¿Cómo se calculan los autovalores de una matriz de $2\times2$?**
  Respuesta: Como raíces de $\lambda^2-(\operatorname{tr}A)\lambda+\det A$.
- **Si $P$ tiene por columnas autovectores independientes, ¿qué es $P^{-1}AP$?**
  Respuesta: La matriz diagonal de los autovalores, en el mismo orden.
- **¿Por qué una rotación del plano no tiene autovalores reales (salvo $0$ y $\pi$)?**
  Respuesta: Porque no deja ninguna recta en su sitio: el discriminante $-4\operatorname{sen}^2\theta$ es negativo.
- **¿Qué pasa con $A^k\mathbf x$ cuando $\lvert\lambda_1\rvert>\lvert\lambda_2\rvert$ y $\mathbf x$ tiene componente en $\mathbf v_1$?**
  Respuesta: Se alinea cada vez más con $\mathbf v_1$, el autovector dominante.
- **¿Tiene la cizalla $\begin{pmatrix}1&1\\0&1\end{pmatrix}$ una base de autovectores?**
  Respuesta: No: su único autovalor, $1$, tiene autoespacio de dimensión 1.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un bloque de Jordan y qué diferencia hay entre la multiplicidad algebraica y la geométrica de un autovalor?
   Pista: busca «Jordan block algebraic geometric multiplicity».
2. ¿Qué es el factor de amortiguación de PageRank y qué le pasa al resultado si se cambia de 0,85 a 0,99?
   Pista: busca «PageRank damping factor».
3. ¿Por qué las bibliotecas numéricas no calculan autovalores con el polinomio característico?
   Pista: busca «QR algorithm eigenvalues numerical» (QR es la factorización en una matriz ortogonal Q por una triangular superior R).
4. ¿Qué es la tasa de reproducción neta de una población y cómo se relaciona con el autovalor dominante de una matriz de Leslie con tres clases de edad?
   Pista: busca «net reproduction rate Leslie matrix».
5. ¿Por qué los autovalores de una matriz simétrica real siempre son reales?
   Pista: busca «spectral theorem real symmetric matrix».

## Para saber más

### Para saber más

- [Eigenvectors and eigenvalues, de 3Blue1Brown](https://www.3blue1brown.com/lessons/eigenvalues) · la idea geométrica de los autovectores, con animaciones, en inglés
- [Eigenvalues and eigenvectors](https://en.wikipedia.org/wiki/Eigenvalues_and_eigenvectors) · definición, ejemplos y aplicaciones, en inglés
- [Characteristic polynomial](https://en.wikipedia.org/wiki/Characteristic_polynomial) · coeficientes, traza y determinante, en inglés
- [Leslie matrix](https://en.wikipedia.org/wiki/Leslie_matrix) · el modelo de poblaciones por edades, en inglés
- [PageRank](https://en.wikipedia.org/wiki/PageRank) · el autovector que ordena las páginas, en inglés
- [numpy.linalg.eig](https://numpy.org/doc/stable/reference/generated/numpy.linalg.eig.html) · la función de la práctica, en inglés
