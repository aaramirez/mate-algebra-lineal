---
titulo: "Determinantes"
curso: "Álgebra lineal"
posicion: "Capítulo 04 de 12"
url: https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Determinantes

*Una matriz cuadrada mueve el espacio entero: estira, gira, voltea, a veces lo aplasta. El determinante es el número que resume el efecto sobre el tamaño: cuánto se multiplican las áreas y los volúmenes, y con qué signo. Si es cero, la matriz aplana el espacio y no se puede deshacer. Con ese número se calcula la inversa, se resuelven sistemas pequeños y se parten matrices por bloques.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html.

El material de Matemática está en proceso de curado: puede tener errores.

## El determinante como área y volumen con signo

En [Geometría](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html) se vio que una matriz de $2\times2$ lleva el cuadrado unitario a un paralelogramo cuyos lados son sus columnas, y que el área de ese paralelogramo es $\lvert ad-bc\rvert$; el signo de $ad-bc$ dice si la imagen salió reflejada. Con la matriz simétrica $A_1=\begin{pmatrix}2&1\\1&2\end{pmatrix}$, el paralelogramo de lados $(2,1)$ y $(1,2)$ tiene área $2\cdot2-1\cdot1=3$. Si se intercambian las columnas, el área sigue siendo $3$ pero el determinante pasa a $-3$: el orden de los lados cambió el sentido de giro.

*Diagrama: **El área con signo.** Con las columnas $(2,1)$ y $(1,2)$ (izquierda), de la primera a la segunda se gira en sentido antihorario y $\det=+3$. Con las mismas columnas en el otro orden (derecha), se gira en sentido horario y $\det=-3$. El área es la misma: $3$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#04-diagrama-1))

> **Laboratorio interactivo: El área que mide el determinante: arrastra las columnas de una matriz 2×2 y mira el paralelogramo y su signo**
>
> Arrastra los dos puntos naranjas, que son las columnas de la matriz, o escribe sus números. El paralelogramo y la casita transformada se mueven con ellos; la lectura da $\det A$, el área y su signo. Lleva las columnas hasta que queden alineadas y mira el área desaparecer.
>
> Arrastra los dos puntos naranjas, que son las columnas de la matriz (a dónde van e₁ y e₂), o escribe los números. El paralelogramo, la casita y la lectura se mueven con ellos.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#04-lab-1

En el espacio pasa lo mismo con un nivel más. Una matriz de $3\times3$ lleva el cubo unitario a un **paralelepípedo** (*parallelepiped*, el «cubo inclinado» de seis caras que son paralelogramos) cuyas aristas son las tres columnas, y su volumen es el valor absoluto del producto mixto de las columnas, $\mathbf a_1\cdot(\mathbf a_2\times\mathbf a_3)$, de [Geometría](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html). Es el determinante.

**Ejemplo 4.1** (el volumen del sistema de referencia). Las columnas de $A_0$ son $\mathbf a_1=(1,2,1)$, $\mathbf a_2=(1,-1,2)$ y $\mathbf a_3=(1,1,-1)$. Entonces $\mathbf a_2\times\mathbf a_3=(-1,3,2)$ y $\mathbf a_1\cdot(\mathbf a_2\times\mathbf a_3)=-1+6+2=7$. El cubo unitario, de volumen $1$, pasa a un paralelepípedo de volumen $7$, y la orientación se conserva (el signo es $+$).

*Diagrama: **De un cubo a un paralelepípedo.** El cubo unitario (en guiones) y su imagen por $A_0$: las aristas son $\mathbf a_1$, $\mathbf a_2$ y $\mathbf a_3$, las columnas de la matriz. Su volumen es $\det A_0=7$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#04-diagrama-2))

> **Laboratorio interactivo: El cubo deformado: una matriz 3×3 transforma el cubo unidad y el volumen se compara con el determinante**
>
> Escribe una matriz de $3\times3$ y mira el cubo unitario convertirse en un paralelepípedo, en el espacio, con la vista que giras arrastrando. La lectura da $\det A$ y compara $\lvert\det A\rvert$ con el volumen medido por el producto mixto. Prueba una matriz singular: el cubo se aplasta y el volumen es cero.
>
> Escribe la matriz (las columnas son a dónde van e₁, e₂ y e₃). Arrastra en un lugar vacío del dibujo, o usa el deslizador, para girar la vista. Con determinante 0 el paralelepípedo se aplasta en un plano.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#04-lab-2

Tres rasgos del volumen se repiten en cualquier dimensión y van a ser teoremas más adelante. Si se estira una arista al doble, el volumen se duplica. Si dos aristas coinciden, el cuerpo es plano y el volumen es $0$. Y si a una arista se le suma un múltiplo de otra, el cuerpo se inclina (como una cizalla) pero el volumen no cambia. Ya se ve de dónde saldrán las reglas de las operaciones de fila.

Para $n\ge4$ no hay dibujo, pero sí hay número. Lo que sigue lo define con cuentas y demuestra que hace todo lo anterior.

## Desarrollo por cofactores de una fila o una columna

La definición es una recurrencia: el determinante de una matriz de $n\times n$ se calcula con determinantes de matrices más pequeñas.

**Definición 4.2** (determinante por cofactores). Para $A=(a_{ij})\in M_n(\mathbb K)$, el **menor** (*minor*) $M_{ij}$ es el determinante de la matriz de $(n-1)\times(n-1)$ que queda al quitar la fila $i$ y la columna $j$, y el **cofactor** (*cofactor*) es $C_{ij}=(-1)^{i+j}M_{ij}$. El **determinante** (*determinant*) $\det A$ se define así: para $n=1$, $\det(a)=a$; para $n\ge2$, se desarrolla por la primera fila:

$$
\det A=a_{11}C_{11}+a_{12}C_{12}+\cdots+a_{1n}C_{1n}.
$$

Para $2\times2$ da $a\cdot d+b\cdot(-c)=ad-bc$, el de Geometría. El signo $(-1)^{i+j}$ sigue un tablero de ajedrez que empieza con $+$ en la esquina. Para $A_0$:

$$
\det A_0=+1\cdot\underbrace{\begin{vmatrix}-1&1\\2&-1\end{vmatrix}}_{M_{11}=-1}-1\cdot\underbrace{\begin{vmatrix}2&1\\1&-1\end{vmatrix}}_{M_{12}=-3}+1\cdot\underbrace{\begin{vmatrix}2&-1\\1&2\end{vmatrix}}_{M_{13}=5}=-1+3+5=7.
$$

(Cada menor $M_{1j}$ lleva delante el signo $(-1)^{1+j}$ del tablero, y por eso hay un $-$ antes del segundo. Las barras verticales son la notación de determinante: $\begin{vmatrix}a&b\\c&d\end{vmatrix}=\det\begin{pmatrix}a&b\\c&d\end{pmatrix}$.)

*Diagrama: **Los menores tachados y el tablero de signos.** Desarrollo de $A_0$ por la primera fila: en cada término se tacha la fila y la columna del elemento, lo que queda es el menor, y el signo sale del tablero. Suma: $1\cdot(-1)+1\cdot3+1\cdot5=7$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#04-diagrama-3))

El desarrollo por la primera fila no tiene nada de especial, y eso se aprovecha:

**Teorema 4.3** (desarrollo por cualquier fila o columna). Para toda $A\in M_n(\mathbb K)$, el determinante se puede desarrollar por cualquier fila $i$ o cualquier columna $j$ con el mismo resultado:

$$
\det A=\sum_{j=1}^n a_{ij}C_{ij}=\sum_{i=1}^n a_{ij}C_{ij},\qquad\text{y además}\qquad\det A^{\mathsf T}=\det A.
$$

La demostración necesita las propiedades de las secciones siguientes y se da al final de la sección 4 (se usa en las secciones 5 a 7, pero nunca para demostrar lo que se necesita para probarla: no hay círculo). Por ahora, su uso: se elige la fila o columna con más ceros. Para $A_0$, la columna 1 da $1\cdot(-1)+2\cdot3+1\cdot2=7$ otra vez. Y con un cero se ahorra un menor:

**Ejemplo 4.4** (elegir la columna con ceros). Sea $M=\begin{pmatrix}2&0&1&3\\1&3&0&2\\0&1&0&4\\4&2&5&1\end{pmatrix}$. La columna 3 es $(1,0,0,5)$, con dos ceros: $\det M=1\cdot C_{13}+5\cdot C_{43}$, con $C_{13}=+\begin{vmatrix}1&3&2\\0&1&4\\4&2&1\end{vmatrix}=33$ y $C_{43}=-\begin{vmatrix}2&0&3\\1&3&2\\0&1&4\end{vmatrix}=-23$. Entonces $\det M=33-115=-82$: dos menores de $3\times3$ en vez de cuatro.

> **Laboratorio interactivo: Cofactores animados: elige la fila o la columna para desarrollar y mira los menores tachados y el signo de cada término**
>
> Escribe una matriz de $3\times3$ o $4\times4$, elige la fila o la columna por la que desarrollar y avanza término a término: se resalta la entrada, se tachan su fila y su columna, se muestra el menor con su signo y se acumula la suma. Comprueba que cualquier elección da el mismo número, y que los ceros ahorran trabajo.
>
> La banda azul es la fila o columna por la que desarrollas. En cada término, la entrada en naranja pierde su fila y su columna (atenuadas) y lo que queda es el menor. El signo viene del tablero (−1)^(i+j). Cambia la línea y mira que el total no cambia.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#04-lab-3

El método es exacto, pero tiene un costo escondido: un determinante de $n\times n$ llama a $n$ de $(n-1)\times(n-1)$, y así hacia abajo, hasta $n!$ términos. Para $n=20$ son más de $2\cdot10^{18}$. Para cuentas con números hay un camino mejor, que sale de mirar qué le hacen a $\det A$ las operaciones de fila.

## Propiedades frente a las operaciones de fila

**Teorema 4.5** (el determinante y las operaciones de fila). Sea $A\in M_n(\mathbb K)$.

1. $\det$ es **lineal en cada fila**: si la fila $i$ es $\mathbf r+c\,\mathbf s$, el determinante es el de la matriz con $\mathbf r$ en esa fila más $c$ veces el de la que tiene $\mathbf s$, con las demás filas iguales.
2. Si se **intercambian** dos filas, $\det$ **cambia de signo**.
3. Si se **multiplica** una fila por $c$, $\det$ queda multiplicado por $c$.
4. Si a una fila se le **suma un múltiplo** de otra, $\det$ **no cambia**.
5. Si dos filas son iguales o una fila es cero, $\det A=0$. Además, $\det I=1$.

En el plano, las propiedades son las del área: duplicar un lado duplica el área, dos lados iguales dan un paralelogramo aplastado, y empujar un lado en la dirección del otro (la cizalla) no cambia el área. La demostración general sigue la definición, en tres pasos.

**Demostración · [Teorema 4.5](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#c04-filas).** *(1) Linealidad.* Por inducción en $n$ ($n=1$ es obvio). Si la fila es la primera, $\det A=\sum_ja_{1j}C_{1j}$ es lineal en los $a_{1j}$ y los $C_{1j}$ no dependen de la fila 1. Si es la fila $i>1$, cada menor $M_{1j}$ contiene esa fila (en la posición $i-1$) y es lineal en ella por hipótesis de inducción; la suma de términos lineales es lineal.

*(5) Dos filas adyacentes iguales dan $0$.* Por inducción: para $n=2$, $ab-ba=0$. Si las filas iguales son $i,i+1$ con $i\ge2$, cada $M_{1j}$ conserva dos filas adyacentes iguales y vale $0$. Si son las filas 1 y 2, se desarrolla cada $M_{1j}$ por su primera fila (que es la fila 2 de $A$ sin la columna $j$, igual a la fila 1): queda $\det A=\sum_{j\ne k}\pm\,a_{1j}a_{1k}M_{12,jk}$, con $M_{12,jk}$ el determinante sin las filas $1,2$ y sin las columnas $j,k$. El término $(j,k)$ y el $(k,j)$ tienen el mismo producto $a_{1j}a_{1k}M_{12,jk}$ y signos contrarios (es una cuenta con $(-1)^{1+j}$ y la posición de la columna $k$ tras quitar la $j$), y se cancelan.

*(2) Intercambio.* Con las filas adyacentes $i,i+1$ de valores $\mathbf u,\mathbf v$, por (1) y por (5): $0=\det(\dots,\mathbf u+\mathbf v,\mathbf u+\mathbf v,\dots)=\det(\mathbf u,\mathbf u)+\det(\mathbf u,\mathbf v)+\det(\mathbf v,\mathbf u)+\det(\mathbf v,\mathbf v)=\det(\mathbf u,\mathbf v)+\det(\mathbf v,\mathbf u)$, con las demás filas sin cambio. Así, intercambiar filas adyacentes cambia el signo. Intercambiar las filas $i<j$ es hacer $2(j-i)-1$ intercambios adyacentes, un número impar: el signo cambia.

*Resto.* (5) para filas iguales cualesquiera: al intercambiarlas, $D=-D$, así que $D=0$. (3) es la linealidad. (4): por (1), $\det(\dots,\mathbf r_i+c\,\mathbf r_j,\dots)=\det A+c\cdot\det(\dots,\mathbf r_j,\dots)$, y el segundo determinante tiene dos filas iguales, es $0$. Una fila cero es $0\cdot\mathbf r$: sale $0$ por (3). $\det I=1$ se prueba por inducción con la definición. $\blacksquare$

∎

Con eso se calculan determinantes sin desarrollar: se reduce por filas, y se anota qué le pasó al determinante en cada paso.

*Diagrama: **Qué le hace cada operación de fila al determinante.** La operación, su matriz elemental del capítulo 3, la imagen en el plano (un cuadrado unitario deformado) y el factor por el que se multiplica $\det$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#04-diagrama-4))

**Corolario 4.6** (el determinante de una escalonada). Si $U$ es cuadrada y escalonada (por ejemplo, el resultado de la eliminación), $\det U$ es el producto de los elementos de su diagonal.

**Demostración · [Corolario 4.6](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#c04-triangular).** Si $U$ tiene $n$ pivotes, es triangular superior con diagonal sin ceros. Sumando a cada fila múltiplos de las inferiores se anulan los elementos sobre la diagonal sin cambiar $\det$ (propiedad 4), y queda la matriz diagonal $\operatorname{diag}(d_1,\dots,d_n)$; sacando cada $d_i$ de su fila (propiedad 3), $\det=d_1\cdots d_n\det I=d_1\cdots d_n$. Si faltan pivotes, la última fila es cero y también lo es $u_{nn}$: el determinante es $0$ por la propiedad 5 y el producto también. $\blacksquare$

∎

Se comprueba con la factorización $LU$ de $A_0$ del capítulo 3: sin intercambios, $\det A_0=1\cdot(-3)\cdot(-\tfrac73)=7$. Si hay intercambios, cada uno cambia el signo: con $N=\begin{pmatrix}1&2&0&1\\2&4&1&3\\1&3&2&4\\3&7&3&9\end{pmatrix}$, tras anular la primera columna sale un cero en la posición $(2,2)$, se intercambian las filas 2 y 3 (un cambio de signo), y la eliminación termina con diagonal $(1,1,1,2)$: $\det N=-1\cdot2=-2$.

*Diagrama: **Calcular un determinante por eliminación.** Se reduce $A$ a escalonada contando los intercambios y los escalamientos; el determinante es el producto de la diagonal con el signo $(-1)^{\text{intercambios}}$ y dividido entre los factores de escalamiento (con solo sumas de filas, no hay nada que corregir). Ejemplo: $A_0$ da $7$ sin intercambios.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#04-diagrama-5))

El resultado más importante de la sección es que el determinante detecta la invertibilidad, y completa el teorema de la matriz invertible del capítulo 3:

**Teorema 4.7** (invertible equivale a determinante no nulo). Una matriz cuadrada $A$ es invertible si y solo si $\det A\neq0$. Por tanto, al teorema de la matriz invertible del [capítulo 3](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html) se le agrega la condición (g): $\det A\neq0$.

**Demostración · [Teorema 4.7](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#c04-invertible).** Se lleva $A$ a su forma reducida $R$ con operaciones de fila. Cada una multiplica el determinante por un número distinto de cero ($-1$, $c\neq0$ o $1$), así que $\det A\neq0$ si y solo si $\det R\neq0$. Si $A$ es invertible, $R=I$ (condición (b) del [teorema de la matriz invertible](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html)) y $\det I=1\neq0$. Si no lo es, $R$ tiene una fila de ceros y $\det R=0$. $\blacksquare$

∎

> **Laboratorio interactivo: Predice el determinante: aplica un intercambio, un escalamiento o una suma de filas y predice qué le pasa al determinante antes de verlo**
>
> La página genera una matriz de $3\times3$ con entradas enteras (la semilla visible permite repetir el reto) y te propone una operación de fila. Elige por qué número queda multiplicado el determinante y luego míralo. Lleva la cuenta de tus aciertos.
>

>
> Mira la matriz y la operación y elige por qué factor queda multiplicado el determinante (el determinante de la matriz de partida se muestra para que hagas la cuenta). Pensar en el volumen del cubo ayuda: intercambiar dos aristas lo voltea, escalar una arista lo escala, sumar a una arista un múltiplo de otra solo lo inclina.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#04-lab-4

## det(AB) = det(A)·det(B)

El determinante de un producto es el producto de los determinantes. Geométricamente es natural: $B$ multiplica los volúmenes por $\lvert\det B\rvert$ y luego $A$ por $\lvert\det A\rvert$, así que juntas los multiplican por el producto. Lo que hay que mostrar es que vale con cualquier dimensión y con el signo. La clave es que el teorema anterior dice lo mismo para las elementales.

**Proposición 4.8** (el determinante de una matriz elemental). $\det P_{ij}=-1$, $\det D_i(c)=c$ y $\det T_{ij}(c)=1$. Para toda elemental $E$ y toda $A$, $\det(EA)=\det E\cdot\det A$.

**Demostración · [Proposición 4.8](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#c04-elementales).** Cada elemental es $I$ con una operación de fila, y $\det I=1$: por el [Teorema 4.5](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#c04-filas), $\det P_{ij}=-1$, $\det D_i(c)=c$ y $\det T_{ij}(c)=1$. Y $EA$ es $A$ con esa operación (capítulo 3), así que su determinante es el de $A$ multiplicado por el mismo factor, que es $\det E$. $\blacksquare$

∎

**Teorema 4.9** (el determinante del producto). Para $A,B\in M_n(\mathbb K)$, $\det(AB)=\det A\cdot\det B$.

**Demostración · [Teorema 4.9](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#c04-producto).** Si $A$ no es invertible, $AB$ tampoco (si $AB$ tuviera inversa $C$, de $A(BC)=I$ saldría que $A$ es invertible por el [corolario del capítulo 3](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html)), y las dos partes son $0$ por el [Teorema 4.7](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#c04-invertible). Si $A$ es invertible, es un producto de elementales, $A=E_1\cdots E_k$ (capítulo 3), y aplicando la [Proposición 4.8](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#c04-elementales) $k$ veces, $\det(AB)=\det E_1\cdots\det E_k\cdot\det B=\det A\cdot\det B$, donde la última igualdad es la misma cuenta con $B=I$. $\blacksquare$

∎

*Diagrama: **Los factores de área se multiplican.** El cuadrado unitario (área 1) pasa por $B=\begin{pmatrix}2&0\\0&1\end{pmatrix}$ (área 2) y luego por $A_1=\begin{pmatrix}2&1\\1&2\end{pmatrix}$ (área $2\cdot3=6$). La matriz del producto, $A_1B=\begin{pmatrix}4&1\\2&2\end{pmatrix}$, tiene determinante $6$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#04-diagrama-6))

Consecuencias inmediatas: $\det(A^{-1})=1/\det A$ (porque $\det A\cdot\det A^{-1}=\det I=1$); $\det(A^k)=(\det A)^k$; $\det(cA)=c^n\det A$ (se saca $c$ de cada una de las $n$ filas); y dos matrices **semejantes** (*similar*), $B=P^{-1}AP$, tienen el mismo determinante, $\det P^{-1}\det A\det P=\det A$, un hecho que el [capítulo 11](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html) usará: el determinante de una transformación no depende de la base. En cambio, $\det(A+B)$ no es $\det A+\det B$.

**Demostración · [Teorema 4.3](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#c04-desarrollo).** Falta la prueba del [Teorema 4.3](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#c04-desarrollo), y ahora hay con qué. *La transpuesta.* Las elementales cumplen $\det E^{\mathsf T}=\det E$ ($P_{ij}$ y $D_i(c)$ son simétricas, y $T_{ij}(c)^{\mathsf T}=T_{ji}(c)$ tiene determinante $1$). Si $A$ no es invertible, $A^{\mathsf T}$ tampoco (si $A^{\mathsf T}$ tuviera inversa, transponiendo $A$ la tendría) y las dos partes valen $0$. Si es invertible, $A=E_1\cdots E_k$ y $A^{\mathsf T}=E_k^{\mathsf T}\cdots E_1^{\mathsf T}$, así que $\det A^{\mathsf T}=\prod\det E_i^{\mathsf T}=\prod\det E_i=\det A$. *Cualquier fila.* Se lleva la fila $i$ a la primera posición con $i-1$ intercambios adyacentes: la matriz $B$ que resulta cumple $\det A=(-1)^{i-1}\det B$ y sus menores $M^B_{1j}$ son los $M^A_{ij}$, pues las demás filas conservan su orden. Desarrollando $B$ por la primera fila: $\det A=(-1)^{i-1}\sum_j(-1)^{1+j}a_{ij}M_{ij}=\sum_j(-1)^{i+j}a_{ij}M_{ij}$. *Cualquier columna.* Se aplica lo anterior a $A^{\mathsf T}$, cuyas filas son las columnas de $A$. $\blacksquare$

∎

Con la transpuesta, el [Corolario 4.6](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#c04-triangular) vale también para toda matriz triangular inferior o superior: el determinante es el producto de la diagonal. La sección 7 usa todo esto para determinantes de matrices por bloques.

## La matriz adjunta y la fórmula de la inversa

Los cofactores, ordenados bien, dan la inversa.

**Definición 4.10** (matriz adjunta). La **matriz adjunta** (*adjugate*, a veces *classical adjoint*) de $A\in M_n(\mathbb K)$ es la transpuesta de la matriz de cofactores: $(\operatorname{adj}A)_{ij}=C_{ji}$.

**Teorema 4.11** (la fórmula de la inversa). Para toda $A\in M_n(\mathbb K)$, $A\,\operatorname{adj}A=\operatorname{adj}A\;A=(\det A)\,I$. En consecuencia, si $\det A\neq0$, $A^{-1}=\dfrac1{\det A}\operatorname{adj}A$.

La idea: la entrada $(i,k)$ de $A\operatorname{adj}A$ es la fila $i$ de $A$ por los cofactores de la fila $k$. Si $k=i$ es el desarrollo del determinante; si $k\ne i$ es el desarrollo de una matriz con dos filas iguales.

**Demostración · [Teorema 4.11](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#c04-inversa).** $(A\operatorname{adj}A)_{ik}=\sum_ja_{ij}C_{kj}$. Si $k=i$, es el desarrollo de $\det A$ por la fila $i$, y vale $\det A$. Si $k\neq i$, es el desarrollo por la fila $k$ de la matriz $A'$ que resulta de reemplazar en $A$ la fila $k$ por la fila $i$ (los cofactores $C_{kj}$ de $A$ y de $A'$ coinciden, porque no usan la fila $k$): $A'$ tiene dos filas iguales y su determinante es $0$. Luego $A\operatorname{adj}A=(\det A)I$. Con columnas, igual, desarrollando por columnas. La fórmula de $A^{-1}$ es dividir entre $\det A\neq0$. $\blacksquare$

∎

*Diagrama: **De los cofactores a la inversa.** Para $A_0$: la matriz de los nueve cofactores, su transpuesta (la adjunta) y el producto $A_0\operatorname{adj}A_0=7I$, que da $A_0^{-1}=\tfrac17\operatorname{adj}A_0$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#04-diagrama-7))

Con $A_0$, los cofactores son $C_{11}=-1$, $C_{12}=3$, $C_{13}=5$, $C_{21}=3$, $C_{22}=-2$, $C_{23}=-1$, $C_{31}=2$, $C_{32}=1$ y $C_{33}=-3$. La adjunta es la transpuesta de esa tabla y $\operatorname{adj}A_0=7A_0^{-1}=\begin{pmatrix}-1&3&2\\3&-2&1\\5&-1&-3\end{pmatrix}$, la misma inversa que dio Gauss-Jordan en el capítulo 3. Para $2\times2$, los cofactores de $\begin{pmatrix}a&b\\c&d\end{pmatrix}$ son $d,-c,-b,a$ y la fórmula da la conocida $\frac1{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$. La fórmula es excelente para hablar de la inversa (por ejemplo, para ver que las entradas de $A^{-1}$ son cocientes de polinomios en las de $A$), pero para calcular con números es peor que Gauss-Jordan.

## La regla de Cramer

La fórmula de la inversa resuelve $A\mathbf x=\mathbf b$ de una vez, y de ahí sale la **regla de Cramer** (*Cramer's rule*).

**Teorema 4.12** (regla de Cramer). Sea $A\in M_n(\mathbb K)$ con $\det A\neq0$ y $\mathbf b\in\mathbb K^n$. La única solución de $A\mathbf x=\mathbf b$ es

$$
x_i=\frac{\det A_i(\mathbf b)}{\det A},\qquad i=1,\dots,n,
$$

donde $A_i(\mathbf b)$ es la matriz que resulta de reemplazar en $A$ la columna $i$ por $\mathbf b$.

**Demostración · [Teorema 4.12](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#c04-cramer).** Por el [Teorema 4.11](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#c04-inversa), $\mathbf x=A^{-1}\mathbf b=\frac1{\det A}\operatorname{adj}A\,\mathbf b$, así que $x_i=\frac1{\det A}\sum_jC_{ji}b_j$. La suma $\sum_jb_jC_{ji}$ es el desarrollo por la columna $i$ de $A_i(\mathbf b)$ (los cofactores de la columna $i$ no dependen de esa columna, y en $A_i(\mathbf b)$ esa columna es $\mathbf b$): es $\det A_i(\mathbf b)$. $\blacksquare$

∎

Con el sistema de referencia, reemplazar la columna 1 por $\mathbf b_0=(6,3,2)$ da $\det A_1(\mathbf b_0)=7$, y las columnas 2 y 3 dan $14$ y $21$. (Esta $A_1(\mathbf b_0)$ no es la matriz simétrica $A_1$ de la sección 1: lleva entre paréntesis el vector que se pone en la columna.) Con $\det A_0=7$, $\mathbf x=(7,14,21)/7=(1,2,3)$.

Hay una demostración que se ve. Si $A\mathbf x=\mathbf b$, es $\mathbf b=x_1\mathbf a_1+x_2\mathbf a_2$ en el plano. El paralelogramo de lados $\mathbf b$ y $\mathbf a_2$ tiene área $\lvert\det[\mathbf b\ \mathbf a_2]\rvert$, y por la linealidad en la primera columna y las columnas repetidas, $\det[\mathbf b\ \mathbf a_2]=x_1\det[\mathbf a_1\ \mathbf a_2]+x_2\det[\mathbf a_2\ \mathbf a_2]=x_1\det A$: la solución $x_1$ es un cociente de áreas.

*Diagrama: **Cramer como cociente de áreas.** El sistema $2x+y=5$, $x+2y=4$ con $\mathbf b=(5,4)$. Área del paralelogramo de $\mathbf a_1,\mathbf a_2$: $3$. Al reemplazar $\mathbf a_1$ por $\mathbf b$: $6$, y $x_1=6/3=2$. Al reemplazar $\mathbf a_2$: $3$, y $x_2=3/3=1$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#04-diagrama-8))

> **Laboratorio interactivo: Cramer como cociente de áreas: en un sistema 2×2, reemplaza una columna por b y mira x₁ como el cociente de dos paralelogramos**
>
> Arrastra el punto $\mathbf b$ (o escribe sus coordenadas) y las columnas $\mathbf a_1$ y $\mathbf a_2$ de la matriz. La página dibuja el paralelogramo de la matriz y el que resulta de reemplazar una columna por $\mathbf b$, y lee $x_1$ y $x_2$ como cocientes con su signo. Lleva $\mathbf a_1$ sobre $\mathbf a_2$ y mira el denominador hacerse $0$.
>
> Arrastra los puntos naranjas: a₁, a₂ y b. El paralelogramo en guiones es el de la matriz; el sombreado es el que se obtiene al cambiar la columna elegida por b. El cociente de sus áreas con signo es la incógnita.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#04-lab-5

La regla es elegante, pero no es un método de cálculo: pide $n+1$ determinantes. Calculados por cofactores serían del orden de $(n+1)\,n!$ términos, y aun por eliminación, $(n+1)$ veces el trabajo de una sola eliminación que resuelve todo. Se usa para sistemas de $2\times2$ y $3\times3$ a mano y para ver cómo la solución depende de un parámetro.

### Práctica (en la terminal): Determinantes con NumPy y SymPy: el producto, la adjunta y el cubo aplastado

Vas a comprobar $\det(AB)=\det A\det B$ con NumPy, a calcular la adjunta y la inversa con SymPy, a resolver el sistema de referencia con la regla de Cramer y a ver cómo una matriz singular aplasta el cubo unitario. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan la carpeta `algebra-lineal`: si ya hiciste la práctica del capítulo 1, entra a ella y activa el entorno; si no, créala con los comandos del capítulo 1.

```
# Windows
cd $HOME\algebra-lineal
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal
source .venv/bin/activate
```

1. Guarda este programa como `determinantes.py` dentro de `algebra-lineal`.

```
"""Determinantes: producto, adjunta, Cramer y el cubo aplastado.

Uso: python determinantes.py
"""
import itertools

import numpy as np
import sympy as sp

A = np.array([[1, 1, 1], [2, -1, 1], [1, 2, -1]], dtype=float)
B = np.array([[2, 1, 0], [0, 1, 1], [1, 0, 1]], dtype=float)

print("det A =", round(np.linalg.det(A), 6))
print("det B =", round(np.linalg.det(B), 6))
print("det AB =", round(np.linalg.det(A @ B), 6),
      "| producto:", round(np.linalg.det(A) * np.linalg.det(B), 6))

# SymPy: exacto. La adjunta y la inversa
As = sp.Matrix([[1, 1, 1], [2, -1, 1], [1, 2, -1]])
adj = As.adjugate()
print("\nadj A =", adj.tolist())
print("adj A / det A == A^-1 :", adj / As.det() == As.inv())
print("A * adj A =", (As * adj).tolist())

# La regla de Cramer para A x = b
b = sp.Matrix([6, 3, 2])
x = []
for i in range(3):
    Ai = As.copy()
    Ai[:, i] = b
    x.append(Ai.det() / As.det())
print("\nCramer: x =", x)

# El cubo unitario y su imagen: ocho vértices
cubo = np.array(list(itertools.product([0, 1], repeat=3)), dtype=float).T
S = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]], dtype=float)
for nombre, M in [("A", A), ("la singular", S)]:
    imagen = M @ cubo
    # volumen del paralelepípedo = |producto mixto de las columnas|
    vol = abs(np.dot(M[:, 0], np.cross(M[:, 1], M[:, 2])))
    rango = np.linalg.matrix_rank(imagen - imagen[:, [0]])
    print(f"\n{nombre}: volumen = {vol:.6f}, det = {np.linalg.det(M):.3e}, "
          f"dimensión de lo que ocupa la imagen = {rango}")
print("\nSymPy (exacto), det de la singular =", sp.Matrix(S.astype(int).tolist()).det())
# La misma matriz dividida entre 10: los decimales no son exactos en binario
print("NumPy, det de la singular / 10 =", np.linalg.det(S / 10))
```

2. Córrelo:

```
# Windows
python determinantes.py

# macOS y Linux
python3 determinantes.py
```

En esta máquina, la salida fue:

```
det A = 7.0
det B = 3.0
det AB = 21.0 | producto: 21.0

adj A = [[-1, 3, 2], [3, -2, 1], [5, -1, -3]]
adj A / det A == A^-1 : True
A * adj A = [[7, 0, 0], [0, 7, 0], [0, 0, 7]]

Cramer: x = [1, 2, 3]

A: volumen = 7.000000, det = 7.000e+00, dimensión de lo que ocupa la imagen = 3

la singular: volumen = 0.000000, det = 0.000e+00, dimensión de lo que ocupa la imagen = 2

SymPy (exacto), det de la singular = 0
NumPy, det de la singular / 10 = 6.661338147750926e-18
```

**Qué observar:** el determinante del producto es el producto de los determinantes ($7\cdot3=21$), la adjunta dividida entre $\det A_0$ es la inversa y $A\operatorname{adj}A=7I$, y Cramer devuelve $(1,2,3)$. El cubo imagen de $A_0$ tiene volumen $7$ y ocupa las tres dimensiones; el de la singular tiene volumen $0$ y su imagen ocupa solo un plano (dimensión $2$): el determinante cero aplana el cubo. Observa además que SymPy, con aritmética exacta, da $0$ para la singular, mientras que NumPy, con decimales, da para la misma matriz dividida entre $10$ un número minúsculo pero no cero, del orden de $10^{-16}$ a $10^{-18}$ (aquí $\approx7\cdot10^{-18}$; el valor exacto y hasta el $0$ de la singular sin dividir dependen de la instalación): es el redondeo del punto flotante, y por eso en la práctica «determinante cero» se decide con tolerancias o con el rango, no con una igualdad.

## Determinantes de matrices particionadas y el complemento de Schur

Una matriz grande se puede cortar en bloques (capítulo 2). Cuando algunos bloques son cero, el determinante se parte. Una matriz con el bloque de abajo a la izquierda nulo es **triangular por bloques** (*block triangular*).

**Teorema 4.13** (determinante de una triangular por bloques). Si $A\in M_k(\mathbb K)$ y $D\in M_m(\mathbb K)$, entonces $\det\begin{pmatrix}A&B\\O&D\end{pmatrix}=\det A\cdot\det D$, para cualquier $B$ de $k\times m$.

**Demostración · [Teorema 4.13](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#c04-bloques).** Se factoriza por bloques: $\begin{pmatrix}A&B\\O&D\end{pmatrix}=\begin{pmatrix}I_k&B\\O&D\end{pmatrix}\begin{pmatrix}A&O\\O&I_m\end{pmatrix}$. El determinante de la segunda es $\det A$: se desarrolla por la última fila $(0,\dots,0,1)$, que da el mismo tipo de matriz con $I_{m-1}$, y así $m$ veces. El de la primera es $\det D$: se desarrolla por la primera columna $(1,0,\dots,0)$, $k$ veces. El resultado es el del [Teorema 4.9](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#c04-producto). $\blacksquare$

∎

Para una matriz con los cuatro bloques llenos, $M=\begin{pmatrix}A&B\\C&D\end{pmatrix}$, se usa la eliminación por bloques: con $A$ invertible, se anula $C$ restando a la segunda fila de bloques $CA^{-1}$ veces la primera, y el bloque $D$ se convierte en $S=D-CA^{-1}B$.

**Definición 4.14** (complemento de Schur). Si $A$ es invertible, el **complemento de Schur** (*Schur complement*) de $A$ en $M=\begin{pmatrix}A&B\\C&D\end{pmatrix}$ es $S=D-CA^{-1}B$.

**Teorema 4.15** (el determinante con el complemento de Schur). Con $A$ invertible, $\det M=\det A\cdot\det(D-CA^{-1}B)$. En particular, $M$ es invertible si y solo si el complemento de Schur lo es.

**Demostración · [Teorema 4.15](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#c04-schur-det).** Se comprueba multiplicando que $M=\begin{pmatrix}I&O\\CA^{-1}&I\end{pmatrix}\begin{pmatrix}A&B\\O&S\end{pmatrix}$: la primera columna de bloques es $A$ y $CA^{-1}A=C$, y la segunda es $B$ y $CA^{-1}B+S=D$. La primera matriz es triangular inferior con unos en la diagonal, de determinante $1$; la segunda tiene el determinante del [Teorema 4.13](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#c04-bloques). $\blacksquare$

∎

*Diagrama: **La eliminación por bloques.** $M$ se factoriza en una triangular inferior de bloques (que guarda $CA^{-1}$, como $L$ guarda los multiplicadores) y una triangular superior de bloques con el complemento de Schur $S$ en la esquina. Los determinantes se multiplican.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#04-diagrama-9))

**Ejemplo 4.16** (una matriz de 4×4 en dos de 2×2). Con $A=\begin{pmatrix}2&1\\1&1\end{pmatrix}$, $B=\begin{pmatrix}1&2\\0&1\end{pmatrix}$, $C=\begin{pmatrix}1&0\\2&1\end{pmatrix}$ y $D=\begin{pmatrix}4&1\\1&3\end{pmatrix}$: $\det A=1$, $A^{-1}=\begin{pmatrix}1&-1\\-1&2\end{pmatrix}$ y $CA^{-1}B=\begin{pmatrix}1&1\\1&2\end{pmatrix}$, así que $S=\begin{pmatrix}3&0\\0&1\end{pmatrix}$, de determinante $3$. Por tanto $\det M=1\cdot3=3$, el determinante de la matriz de $4\times4$ de entradas $\begin{pmatrix}2&1&1&2\\1&1&0&1\\1&0&4&1\\2&1&1&3\end{pmatrix}$ sin desarrollar ningún menor de $4\times4$.

El complemento de Schur aparece en la estadística, donde el de una matriz de covarianza de variables conjuntas con distribución normal es la covarianza de unas variables dado el valor de las otras ([Análisis multivariante](https://aaramirez.github.io/mate-multivariante/temario.html)), y en el cálculo numérico, donde se usa para resolver sistemas enormes por bloques.

## La definición por permutaciones y la unicidad están en Álgebra lineal avanzada

El determinante de este capítulo se definió por recurrencia, y todo lo que se necesitó (la linealidad en cada fila, el signo al intercambiar, $\det I=1$) se demostró desde ahí. Queda una pregunta natural: ¿es esa la única función con esas propiedades, y existe una fórmula cerrada? La respuesta, que se enuncia sin demostrar, es que sí a las dos. Hay **una sola** función $\det\colon M_n(\mathbb K)\to\mathbb K$ lineal en cada fila, que cambia de signo al intercambiar dos filas y vale $1$ en $I$, y tiene la fórmula de Leibniz

$$
\det A=\sum_{\sigma\in S_n}\operatorname{sgn}(\sigma)\,a_{1\sigma(1)}a_{2\sigma(2)}\cdots a_{n\sigma(n)},
$$

una suma de $n!$ términos, uno por cada **permutación** $\sigma$ (*permutation*) de las columnas, con signo $\pm1$ (el **signo**, *sign*, de $\sigma$) según $\sigma$ sea par o impar. Para $n=3$ son los seis términos de la regla de Sarrus que se enseña en el colegio, y por eso la regla no se extiende a $n\ge4$. La definición, la unicidad y las permutaciones están en [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/temario.html) y en [Álgebra abstracta](https://aaramirez.github.io/mate-algebra/temario.html).

> **En la práctica.** **Gráficos por computador y el jacobiano.** En un videojuego o un programa de modelado 3D, cada objeto se transforma con matrices. Si el determinante de la matriz es negativo, la transformación voltea el objeto como un espejo y el orden en que se ven los vértices de cada triángulo se invierte: por eso los motores gráficos revisan el signo para no «voltear» las caras. En cálculo, la misma idea es el **jacobiano** (*Jacobian*): el determinante de la matriz de derivadas de un cambio de variables es el factor local de área o de volumen. En coordenadas polares vale $r$, y por eso $dA=r\,dr\,d\theta$. Esto se desarrolla en [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/temario.html).

## Ejercicios

**Ejercicio 4.1** ★☆☆. Calcula el área del paralelogramo de lados $(3,2)$ y $(-1,4)$ y di si el giro del primer lado al segundo es antihorario.

**Pista.** El área con signo es el determinante de la matriz con esas columnas.

**Solución.** $\det\begin{pmatrix}3&-1\\2&4\end{pmatrix}=12+2=14$. El área es $14$ y, como es positivo, el giro del primer lado al segundo es antihorario.

**Ejercicio 4.2** ★☆☆. Calcula $\det\begin{pmatrix}2&0&1\\3&1&4\\0&0&5\end{pmatrix}$ desarrollando por la fila o la columna más conveniente.

**Pista.** Mira la fila 3.

**Solución.** Por la fila 3: $0\cdot C_{31}+0\cdot C_{32}+5\cdot C_{33}=5\cdot\begin{vmatrix}2&0\\3&1\end{vmatrix}=5\cdot2=10$.

**Ejercicio 4.3** ★★☆. Calcula $\det N$ para $N=\begin{pmatrix}1&2&0&1\\2&4&1&3\\1&3&2&4\\3&7&3&9\end{pmatrix}$ por eliminación, llevando la cuenta de los intercambios.

**Pista.** Después de anular la primera columna, la entrada $(2,2)$ es $0$. Intercambia las filas 2 y 3.

**Solución.** $F_2\to F_2-2F_1$, $F_3\to F_3-F_1$ y $F_4\to F_4-3F_1$ dan filas $(0,0,1,1)$, $(0,1,2,3)$ y $(0,1,3,6)$. Se intercambian las filas 2 y 3 (factor $-1$); luego $F_4\to F_4-F_2$ y $F_4\to F_4-F_3$ dejan la diagonal $(1,1,1,2)$. $\det N=(-1)\cdot1\cdot1\cdot1\cdot2=-2$.

**Ejercicio 4.4** ★★☆. Si $A$ es de $3\times3$ con $\det A=5$, calcula $\det(2A)$, $\det(-A)$, $\det(A^{-1})$, $\det(A^{\mathsf T}A)$ y $\det(A^3)$.

**Pista.** Usa $\det(cA)=c^n\det A$, el [Teorema 4.9](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html#c04-producto) y $\det A^{\mathsf T}=\det A$.

**Solución.** $\det(2A)=2^3\cdot5=40$; $\det(-A)=(-1)^3\cdot5=-5$; $\det(A^{-1})=\tfrac15$; $\det(A^{\mathsf T}A)=5\cdot5=25$; $\det(A^3)=5^3=125$.

**Ejercicio 4.5** ★★☆. Calcula con cofactores la entrada $(3,1)$ de $A_0^{-1}$ y compárala con la inversa del capítulo 3.

**Pista.** $(A^{-1})_{31}=C_{13}/\det A$: la adjunta está transpuesta.

**Solución.** $C_{13}=\begin{vmatrix}2&-1\\1&2\end{vmatrix}=5$ y $\det A_0=7$, así que $(A_0^{-1})_{31}=\tfrac57$, como en la tercera fila, primera columna de $\tfrac17\begin{pmatrix}-1&3&2\\3&-2&1\\5&-1&-3\end{pmatrix}$.

**Ejercicio 4.6** ★★☆. Resuelve $x+2y=5$, $3x+4y=6$ con la regla de Cramer y comprueba con la inversa de $2\times2$.

**Pista.** $\det A=4-6=-2$. Reemplaza cada columna por $(5,6)$.

**Solución.** $x=\dfrac{\begin{vmatrix}5&2\\6&4\end{vmatrix}}{-2}=\dfrac{8}{-2}=-4$ y $y=\dfrac{\begin{vmatrix}1&5\\3&6\end{vmatrix}}{-2}=\dfrac{-9}{-2}=\tfrac92$. Con la inversa, $A^{-1}=-\tfrac12\begin{pmatrix}4&-2\\-3&1\end{pmatrix}$ y $A^{-1}(5,6)=-\tfrac12(8,-9)=(-4,\tfrac92)$.

**Ejercicio 4.7** ★★★. Demuestra que si $A\in M_n(\mathbb R)$ cumple $A^{\mathsf T}=-A$ y $n$ es impar, entonces $\det A=0$. Da un ejemplo de $2\times2$ para el que no pase.

**Pista.** $\det A^{\mathsf T}=\det A$ y $\det(-A)=(-1)^n\det A$.

**Solución.** $\det A=\det A^{\mathsf T}=\det(-A)=(-1)^n\det A=-\det A$, luego $2\det A=0$ y $\det A=0$. Con $n=2$: $A=\begin{pmatrix}0&1\\-1&0\end{pmatrix}$ es antisimétrica (*skew-symmetric*) y $\det A=1\neq0$ (es la rotación de un cuarto de vuelta).

**Ejercicio 4.8** ★★★. Demuestra que si $Q$ es ortogonal ($Q^{\mathsf T}Q=I$), entonces $\det Q=\pm1$. ¿Qué dice el signo de la transformación?

**Pista.** Toma determinantes en $Q^{\mathsf T}Q=I$.

**Solución.** $1=\det I=\det(Q^{\mathsf T}Q)=\det Q^{\mathsf T}\det Q=(\det Q)^2$, así que $\det Q=\pm1$. Con $+1$ se conserva la orientación (como las rotaciones); con $-1$ se invierte (como las reflexiones). Las ortogonales conservan los volúmenes: $\lvert\det Q\rvert=1$.

## Con la IA

### Prompt para la IA: Revisar mi determinante

```
Te paso una matriz de $4\times4$ con algunos ceros y mi cálculo del determinante por cofactores. No me des el resultado: dime si elegí la mejor fila o columna, si algún signo del tablero está mal y qué otro camino por eliminación habría dado el mismo número.
```

### Prompt para la IA: Predice y verifica

```
Dame cinco matrices de $3\times3$ con una operación de fila cada una, para que yo prediga por qué número queda multiplicado el determinante. Corrige mis respuestas con el cálculo y explícame con el volumen del cubo por qué un intercambio de filas cambia el signo.
```

## La idea clave

El determinante es el factor por el que una matriz multiplica los volúmenes, con signo según conserve o invierta la orientación; si es cero, aplana el espacio y la matriz no es invertible. Se calcula con cofactores (teoría y matrices con ceros) o con eliminación (números), cada operación de fila sabe qué le hace, $\det(AB)=\det A\det B$, y de los cofactores salen la adjunta, la fórmula de la inversa y la regla de Cramer.

## Pruébate

### Pruébate

- **Si $\det A=-3$ para una matriz de $2\times2$, ¿qué le pasa al área de una figura y a su orientación?**
  Respuesta: El área se multiplica por $3$ y la orientación se invierte.
- **¿Qué le pasa a $\det A$ si se intercambian dos filas? ¿Y si a una se le suma el doble de otra?**
  Respuesta: Cambia de signo; no cambia.
- **¿Por qué una matriz con dos filas iguales tiene determinante $0$?**
  Respuesta: Al intercambiarlas, la matriz no cambia pero el determinante cambia de signo: $D=-D$, así que $D=0$.
- **¿Cuál es el determinante de una triangular?**
  Respuesta: El producto de los elementos de su diagonal.
- **¿Para qué sirve $\operatorname{adj}A$ y cuándo no conviene usarla?**
  Respuesta: Para escribir $A^{-1}=\frac1{\det A}\operatorname{adj}A$; para calcular con números es más lenta que Gauss-Jordan.
- **¿Cuántas operaciones tiene el desarrollo por cofactores de una matriz de $n\times n$ sin ceros?**
  Respuesta: Del orden de $n!$ términos, y por eso no se usa para $n$ grande.
- **¿Qué es el jacobiano de un cambio de variables y qué factor da en coordenadas polares?**
  Respuesta: El determinante de la matriz de derivadas del cambio: es el factor local de área o de volumen, y en polares vale $r$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una permutación par o impar y cómo se calcula su signo?
   Pista: busca «parity of a permutation sign».
2. ¿Por qué el determinante de una matriz de Gram es el cuadrado del volumen del paralelepípedo que forman sus vectores?
   Pista: busca «Gram determinant volume».
3. ¿Quién fue Gabriel Cramer y por qué la regla lleva su nombre, si Maclaurin la había publicado antes?
   Pista: busca «Cramer's rule history Maclaurin».
4. ¿Qué es el determinante de Vandermonde y por qué decide si un polinomio queda determinado por sus valores en $n$ puntos?
   Pista: busca «Vandermonde determinant».
5. ¿Cómo se calcula un determinante de una matriz muy grande sin desbordar la memoria (por ejemplo con el logaritmo del valor absoluto)?
   Pista: busca «numpy slogdet».

## Para saber más

### Para saber más

- [Determinant](https://en.wikipedia.org/wiki/Determinant) · definiciones, propiedades y fórmulas del determinante, en inglés
- [Cramer's rule](https://en.wikipedia.org/wiki/Cramer%27s_rule) · la regla, su historia y su costo, en inglés
- [Schur complement](https://en.wikipedia.org/wiki/Schur_complement) · la fórmula del determinante por bloques y sus usos, en inglés
- [The determinant, de 3Blue1Brown](https://www.3blue1brown.com/lessons/determinant) · el determinante como factor de volumen, con animaciones, en inglés
- [numpy.linalg.det](https://numpy.org/doc/stable/reference/generated/numpy.linalg.det.html) · el determinante en NumPy, en inglés
- [Matrix.adjugate en SymPy](https://docs.sympy.org/latest/modules/matrices/matrices.html) · la adjunta y el determinante exactos, en inglés
