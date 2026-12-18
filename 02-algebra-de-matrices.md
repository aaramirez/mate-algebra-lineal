---
titulo: "Álgebra de matrices"
curso: "Álgebra lineal"
posicion: "Capítulo 02 de 12"
url: https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Álgebra de matrices

*Una matriz es una tabla de números con reglas para sumarla, escalarla y multiplicarla, y las reglas están pensadas para que la tabla signifique algo: una tabla de datos (personas por variables), un sistema de ecuaciones, un gesto que deforma el plano. El producto es lo más importante y lo menos obvio: se define fila por columna, se entiende como combinar columnas, no conmuta, y sin embargo cumple casi todo lo que se espera de él. Con la transpuesta, la traza, los bloques y las matrices de proyección queda armado el vocabulario del resto del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Matrices especiales: diagonal, identidad, nula, triangular y simétrica

> **Imagínalo así.** **Una hoja de cálculo con reglas.** Una hoja de cálculo guarda números en filas y columnas, y a veces los suma por columnas o combina columnas con una fórmula. Una matriz es esa hoja, pero con un acuerdo: a las tablas del mismo tamaño se las puede sumar casilla por casilla, y a las de tamaños compatibles multiplicarlas con una regla fija. El acuerdo es lo que convierte la tabla en un objeto del que se puede hablar.

El ejemplo que recorre este capítulo es una tabla de cinco personas ficticias y tres variables: horas de estudio por semana, horas de sueño por noche y nota (sobre 20).

|  | estudio | sueño | nota |
|---|---|---|---|
| Ana | 10 | 7 | 16 |
| Bruno | 4 | 8 | 11 |
| Carla | 8 | 6 | 14 |
| Darío | 2 | 9 | 9 |
| Eva | 6 | 5 | 10 |

Sin los rótulos, los quince números forman una matriz de cinco filas y tres columnas.

**Definición 2.1** (matriz). Una **matriz** (*matrix*) de $m\times n$ sobre $\mathbb K$ es una tabla $A=(a_{ij})$ de $m$ filas y $n$ columnas de elementos de $\mathbb K$, donde $a_{ij}$ es la entrada de la fila $i$ y la columna $j$. El conjunto de todas ellas es $M_{m\times n}(\mathbb K)$, y $M_n(\mathbb K)$ si $m=n$ (matrices **cuadradas**). Dos matrices son iguales si tienen el mismo tamaño y las mismas entradas. Las columnas de $A$ se escriben $\mathbf a_1,\dots,\mathbf a_n\in\mathbb K^m$.

La tabla de datos es $X\in M_{5\times3}(\mathbb R)$, con $x_{11}=10$ (las horas de estudio de Ana) y $x_{43}=9$ (la nota de Darío). Una matriz de $m\times1$ es un vector columna, así que los vectores de $\mathbb K^n$ del [capítulo 1](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html) son matrices. Entre las de forma cuadrada hay algunas con nombre propio.

**Definición 2.2** (matrices especiales). Una matriz cuadrada $A\in M_n(\mathbb K)$ es

- **diagonal** (*diagonal matrix*) si $a_{ij}=0$ siempre que $i\neq j$;
- la **identidad** (*identity matrix*) $I_n$ si es diagonal y todas las entradas de la diagonal valen $1$ (también $I$);
- **triangular superior** (*upper triangular*) si $a_{ij}=0$ cuando $i>j$ y **triangular inferior** (*lower triangular*) si $a_{ij}=0$ cuando $i<j$;
- **simétrica** (*symmetric*) si $a_{ij}=a_{ji}$ para todo $i,j$.

La **matriz nula** (*zero matrix*) $O$ (de cualquier tamaño) tiene todas las entradas $0$.

*Diagrama: **Seis formas de matriz cuadrada de $3\times3$.** Cada una con un ejemplo y su patrón de ceros: la diagonal, la identidad, la nula, la triangular superior (ceros debajo de la diagonal), la triangular inferior (ceros encima) y la simétrica (espejo respecto de la diagonal). La identidad y la nula son casos de las demás.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#02-diagrama-1))

La identidad y la nula son diagonales; una matriz a la vez triangular superior e inferior es diagonal; y toda diagonal es simétrica. Esas inclusiones ordenan los ejemplos y se usan en cada capítulo.

## Suma y producto por un escalar

Dos tablas del mismo tamaño se suman casilla por casilla, y un escalar multiplica todas las casillas. Si $X_1$ y $X_2$ son las horas de dos semanas y $X_1+X_2$ suma las tablas, $\tfrac12(X_1+X_2)$ es la tabla de promedios.

**Definición 2.3** (suma y producto por un escalar). Para $A=(a_{ij})$ y $B=(b_{ij})$ en $M_{m\times n}(\mathbb K)$ y $c\in\mathbb K$,

$$
A+B=(a_{ij}+b_{ij}),\qquad cA=(c\,a_{ij}).
$$

Por ejemplo, $\begin{pmatrix}1&2\\3&4\end{pmatrix}+\begin{pmatrix}0&-1\\5&2\end{pmatrix}=\begin{pmatrix}1&1\\8&6\end{pmatrix}$ y $3\begin{pmatrix}1&0\\-2&4\end{pmatrix}=\begin{pmatrix}3&0\\-6&12\end{pmatrix}$. Como todo ocurre entrada por entrada, las reglas son las de los números.

**Teorema 2.4** (propiedades de la suma y del escalar). Para $A,B,C\in M_{m\times n}(\mathbb K)$ y $a,b\in\mathbb K$: $A+B=B+A$; $(A+B)+C=A+(B+C)$; $A+O=A$; $A+(-A)=O$ con $-A=(-1)A$; $a(A+B)=aA+aB$; $(a+b)A=aA+bA$; $(ab)A=a(bA)$; $1A=A$.

**Demostración · [Teorema 2.4](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#c02-espacio).** Cada igualdad se cumple entrada por entrada, porque en la posición $(i,j)$ dice lo mismo que la propiedad correspondiente de los números $a_{ij},b_{ij},c_{ij}$ y los escalares. Por ejemplo, la entrada $(i,j)$ de $a(A+B)$ es $a(a_{ij}+b_{ij})=a\,a_{ij}+a\,b_{ij}$, la de $aA+aB$. $\blacksquare$

∎

Son las ocho propiedades que definirán un espacio vectorial en el [capítulo 5](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html): $M_{m\times n}(\mathbb K)$ es uno, con $mn$ casillas libres. Hasta aquí las matrices se comportan como vectores largos. Lo nuevo es el producto.

## El producto de matrices: fila por columna, y cada columna de AB como combinación de las columnas de A

Un sistema lineal como el del capítulo 1 tiene coeficientes $a_{ij}$ e incógnitas $x_j$. Cada ecuación suma $a_{i1}x_1+\cdots+a_{in}x_n$: la fila $i$ de $A$ combinada con el vector $\mathbf x$. Escribir todo el sistema como una sola igualdad pide una operación entre $A$ y $\mathbf x$, y esa operación es el producto.

**Definición 2.5** (producto de matrices). Si $A\in M_{m\times n}(\mathbb K)$ y $B\in M_{n\times p}(\mathbb K)$, su **producto** (*matrix product*) es la matriz $AB\in M_{m\times p}(\mathbb K)$ de entradas

$$
(AB)_{ij}=\sum_{k=1}^{n}a_{ik}\,b_{kj}=a_{i1}b_{1j}+a_{i2}b_{2j}+\cdots+a_{in}b_{nj}.
$$

Solo está definido cuando las columnas de $A$ son tantas como las filas de $B$.

La entrada $(i,j)$ es la fila $i$ de $A$ por la columna $j$ de $B$ («fila por columna»). Con $A=\begin{pmatrix}1&2&0\\-1&3&1\end{pmatrix}$ de $2\times3$ y $B=\begin{pmatrix}2&1\\0&-1\\4&0\end{pmatrix}$ de $3\times2$, el producto es de $2\times2$:

$$
AB=\begin{pmatrix}1\cdot2+2\cdot0+0\cdot4&1\cdot1+2\cdot(-1)+0\cdot0\\-1\cdot2+3\cdot0+1\cdot4&-1\cdot1+3\cdot(-1)+1\cdot0\end{pmatrix}=\begin{pmatrix}2&-1\\2&-4\end{pmatrix}.\tag{2.1}
$$

*Diagrama: **Fila por columna.** Para $AB$ con $A$ de $2\times3$ y $B$ de $3\times2$, la entrada $(2,1)$ es la fila 2 de $A$ por la columna 1 de $B$: $-1\cdot2+3\cdot0+1\cdot4=2$. Debajo, la regla de tamaños: $(m\times n)(n\times p)=(m\times p)$, y los dos $n$ del centro deben coincidir.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#02-diagrama-2))

> **Laboratorio interactivo: Fila por columna: toca una casilla de AB y mira la fila de A y la columna de B que la producen**
>
> Elige el tamaño de $A$ y de $B$ (y edita las entradas) y toca una casilla del producto: se resaltan la fila de $A$ y la columna de $B$ que la producen, con la suma de productos escrita. Prueba un par de tamaños incompatibles: el producto no existe.
>
> Toca una casilla de AB: se marca en azul la fila de A y en rosa la columna de B que la producen. Puedes cambiar las entradas de A y B.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#02-lab-3

Esa lectura es correcta pero ciega: no deja ver qué hace el producto. Hay otras dos, y la segunda es la importante.

**Teorema 2.6** (el producto como combinación de columnas). Sean $A\in M_{m\times n}(\mathbb K)$ con columnas $\mathbf a_1,\dots,\mathbf a_n$ y $\mathbf x=(x_1,\dots,x_n)$. Entonces

$$
A\mathbf x=x_1\mathbf a_1+x_2\mathbf a_2+\cdots+x_n\mathbf a_n.
$$

Más generalmente, si $B\in M_{n\times p}$ tiene columnas $\mathbf b_1,\dots,\mathbf b_p$, la columna $j$ de $AB$ es $A\mathbf b_j$, es decir, una combinación de las columnas de $A$ con los números de la columna $j$ de $B$; y la fila $i$ de $AB$ es la fila $i$ de $A$ por $B$, una combinación de las filas de $B$.

La idea es sumar en el otro orden: en lugar de recorrer una fila de $A$, se recorren sus columnas.

**Demostración · [Teorema 2.6](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#c02-columnas).** La entrada $i$ de $A\mathbf x$ es $\sum_k a_{ik}x_k$, que es la entrada $i$ de $\sum_k x_k\mathbf a_k$, porque la entrada $i$ de $\mathbf a_k$ es $a_{ik}$. Para el producto, la columna $j$ de $AB$ tiene entradas $\sum_k a_{ik}b_{kj}$, que es el caso anterior con $\mathbf x=\mathbf b_j$. La afirmación sobre las filas es simétrica: la fila $i$ de $AB$ tiene entradas $\sum_k a_{ik}b_{kj}$, que es $\sum_k a_{ik}(\text{fila }k\text{ de }B)$. $\blacksquare$

∎

Con la matriz de $2\times2$ de Geometría, $A=\begin{pmatrix}2&-1\\1&1\end{pmatrix}$ y $\mathbf x=(3,2)$: $A\mathbf x=3\begin{pmatrix}2\\1\end{pmatrix}+2\begin{pmatrix}-1\\1\end{pmatrix}=\begin{pmatrix}4\\5\end{pmatrix}$. Es lo que Geometría llamó «adónde van $\mathbf e_1$ y $\mathbf e_2$»: la imagen de $\mathbf x$ es $x_1$ veces la primera columna más $x_2$ veces la segunda (el [capítulo 8 de Geometría](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html) lo hace en el plano). El sistema $A\mathbf x=\mathbf b$ del capítulo 1 pregunta entonces si $\mathbf b$ se puede escribir como combinación de las columnas de $A$.

*Diagrama: **$A\mathbf x$ como suma de columnas.** Con $A=\begin{pmatrix}2&-1\\1&1\end{pmatrix}$ y $\mathbf x=(3,2)$: se avanza $3$ veces la primera columna $(2,1)$ y luego $2$ veces la segunda $(-1,1)$, y se llega a $A\mathbf x=(4,5)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#02-diagrama-3))

> **Laboratorio interactivo: El producto por columnas: elige A y x y mira Ax como suma de las columnas de A pesadas por x**
>
> Escribe la matriz $A$ de $2\times2$ y mueve los pesos $x_1$ y $x_2$. La figura dibuja la primera columna multiplicada por $x_1$, la segunda multiplicada por $x_2$, y su suma en punta con cola, que es $A\mathbf x$. Prueba columnas paralelas: todas las sumas caen en una recta.
>
> Mueve los pesos con los deslizadores o cambia la matriz: la flecha azul es la suma, punta con cola, de las dos columnas pesadas.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#02-lab-1

El producto tiene las propiedades que se esperan de él, salvo una que se ve en la sección siguiente.

**Teorema 2.7** (asociatividad y distributividad). Si los tamaños permiten los productos, $(AB)C=A(BC)$, $A(B+C)=AB+AC$, $(A+B)C=AC+BC$, $c(AB)=(cA)B=A(cB)$ y $IA=A=AI$.

**Demostración · [Teorema 2.7](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#c02-asociativa).** La entrada $(i,l)$ de $(AB)C$ es $\sum_j\bigl(\sum_k a_{ik}b_{kj}\bigr)c_{jl}$ y la de $A(BC)$ es $\sum_k a_{ik}\bigl(\sum_j b_{kj}c_{jl}\bigr)$. Ambas son la suma finita de $a_{ik}b_{kj}c_{jl}$ sobre todos los pares $(k,j)$, solo que sumada en otro orden, así que coinciden. Las demás son igual de directas: por ejemplo, $(A(B+C))_{ij}=\sum_k a_{ik}(b_{kj}+c_{kj})=(AB)_{ij}+(AC)_{ij}$. Para la identidad, $(IA)_{ij}=\sum_k\delta_{ik}a_{kj}=a_{ij}$, con $\delta_{ik}=1$ si $i=k$ y $0$ si no. $\blacksquare$

∎

Gracias a la asociatividad, $ABC$ y $A^k$ no necesitan paréntesis. Multiplicar dos matrices de $n\times n$ con la definición cuesta $n^3$ multiplicaciones; hay algoritmos con menos (el de Strassen, por ejemplo) y se nombran en «Para investigar».

## El producto no conmuta

Con números, $ab=ba$. Con matrices, ni siquiera tiene por qué existir el producto en los dos órdenes: con la $A$ y la $B$ de la [(2.1)](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#eq:c02-ab), $AB$ es de $2\times2$ pero $BA$ es de $3\times3$, $\begin{pmatrix}1&7&1\\1&-3&-1\\4&8&0\end{pmatrix}$. Aun si las dos son cuadradas, el orden cambia el resultado. Con la cizalla $S=\begin{pmatrix}1&1\\0&1\end{pmatrix}$ y la rotación de un cuarto de vuelta $R=\begin{pmatrix}0&-1\\1&0\end{pmatrix}$,

$$
SR=\begin{pmatrix}1&-1\\1&0\end{pmatrix},\qquad RS=\begin{pmatrix}0&-1\\1&1\end{pmatrix}.\tag{2.2}
$$

La razón es geométrica: $SR$ gira primero y corta después; $RS$ corta primero y gira después, y son figuras distintas. En el laboratorio se ve con la casita del curso.

*Diagrama: **$RS\neq SR$ con un cuadrado.** A la izquierda, se aplica primero la cizalla $S$ y después la rotación $R$ (producto $RS$); a la derecha, primero $R$ y luego $S$ (producto $SR$). Los dos cuadrados finales son paralelogramos distintos.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#02-diagrama-4))

> **Laboratorio interactivo: AB ≠ BA: aplica una rotación y una cizalla al cuadrado unidad en un orden y en el otro y compara las figuras**
>
> Elige el ángulo de la rotación $A$ y la inclinación de la cizalla $B$ (con la casita) y mira las dos figuras finales: a la izquierda, primero $A$ y luego $B$; a la derecha, al revés. Debajo, los productos $BA$ y $AB$. ¿Para qué valores coinciden?
>
> A gira, B inclina. Si las dos figuras azules coinciden, las matrices conmutan. La ventana de la casita ayuda a ver si la figura se reflejó o solo se giró.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#02-lab-4

Perder la conmutatividad arrastra otras costumbres que dejan de valer.

**Observación 2.8** (lo que ya no vale). Con matrices cuadradas puede pasar que

1. $AB\neq BA$ ([(2.2)](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#eq:c02-sr));
2. $AB=O$ con $A\neq O$ y $B\neq O$, por ejemplo $\begin{pmatrix}1&1\\1&1\end{pmatrix}\begin{pmatrix}1&-1\\-1&1\end{pmatrix}=O$ (los **divisores de cero**, *zero divisors*);
3. $AB=AC$ con $A\neq O$ y $B\neq C$, por ejemplo con $A=\begin{pmatrix}1&0\\0&0\end{pmatrix}$, $B=\begin{pmatrix}1&2\\3&4\end{pmatrix}$ y $C=\begin{pmatrix}1&2\\5&6\end{pmatrix}$ se tiene $AB=AC=\begin{pmatrix}1&2\\0&0\end{pmatrix}$: no se puede «cancelar» $A$;
4. $(A+B)^2=A^2+AB+BA+B^2$, que no es $A^2+2AB+B^2$ si $AB\ne BA$.

Hay casos en que sí conmutan: todo múltiplo de la identidad, $cI$, conmuta con cualquier matriz; dos matrices diagonales conmutan; y una matriz conmuta con sus propias potencias $A^k$ y con cualquier polinomio en $A$. Lo que no se puede suponer es lo contrario. El [capítulo 3](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html) mostrará qué matrices permiten «cancelar»: las invertibles.

*Diagrama: **Números frente a matrices.** Lo que se conserva (asociatividad, distributividad, identidad) y lo que se pierde (conmutatividad, cancelación, $ab=0\Rightarrow a=0$ o $b=0$) al pasar de multiplicar números a multiplicar matrices cuadradas.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#02-diagrama-5))

## Transpuesta y traza, con sus propiedades

La transpuesta cambia filas por columnas, y la traza suma la diagonal. Son dos operaciones simples con consecuencias grandes.

**Definición 2.9** (transpuesta). La **transpuesta** (*transpose*) de $A\in M_{m\times n}(\mathbb K)$ es la matriz $A^{\mathsf T}\in M_{n\times m}(\mathbb K)$ con $(A^{\mathsf T})_{ij}=a_{ji}$: las filas de $A$ pasan a ser las columnas de $A^{\mathsf T}$. Una matriz es simétrica exactamente cuando $A^{\mathsf T}=A$.

La transpuesta de la tabla de datos $X$ es de $3\times5$: una fila por variable y una columna por persona. La de un vector columna $\mathbf x$ es la fila $\mathbf x^{\mathsf T}$, y el producto $\mathbf x^{\mathsf T}\mathbf y=x_1y_1+\cdots+x_ny_n$ es el producto escalar de Geometría.

**Teorema 2.10** (propiedades de la transpuesta). $(A^{\mathsf T})^{\mathsf T}=A$, $(A+B)^{\mathsf T}=A^{\mathsf T}+B^{\mathsf T}$, $(cA)^{\mathsf T}=cA^{\mathsf T}$ y $(AB)^{\mathsf T}=B^{\mathsf T}A^{\mathsf T}$ (el orden se invierte).

La idea es mirar una entrada de cada lado. El orden se invierte como al quitarse zapatos y calcetines: se sale en el orden contrario al que se entró.

**Demostración · [Teorema 2.10](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#c02-transpuesta-prop).** Las tres primeras son directas desde $(A^{\mathsf T})_{ij}=a_{ji}$. Para la última, $\bigl((AB)^{\mathsf T}\bigr)_{ij}=(AB)_{ji}=\sum_k a_{jk}b_{ki}$, y $(B^{\mathsf T}A^{\mathsf T})_{ij}=\sum_k(B^{\mathsf T})_{ik}(A^{\mathsf T})_{kj}=\sum_k b_{ki}a_{jk}$. Son la misma suma. $\blacksquare$

∎

*Diagrama: **La transpuesta.** Reflejar la matriz respecto de su diagonal principal manda la entrada $(i,j)$ a la posición $(j,i)$, y una matriz de $2\times3$ pasa a $3\times2$. Abajo, la regla $(AB)^{\mathsf T}=B^{\mathsf T}A^{\mathsf T}$ con la analogía de quitarse zapatos y calcetines.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#02-diagrama-6))

Una consecuencia: para cualquier $A$, la matriz $A^{\mathsf T}A$ es simétrica, porque $(A^{\mathsf T}A)^{\mathsf T}=A^{\mathsf T}(A^{\mathsf T})^{\mathsf T}=A^{\mathsf T}A$. Será la matriz de la sección 7.

**Definición 2.11** (traza). La **traza** (*trace*) de $A\in M_n(\mathbb K)$ es la suma de su diagonal: $\operatorname{tr}A=a_{11}+a_{22}+\cdots+a_{nn}$.

La traza es lineal, $\operatorname{tr}(A+B)=\operatorname{tr}A+\operatorname{tr}B$ y $\operatorname{tr}(cA)=c\operatorname{tr}A$, y no cambia con la transpuesta. Sorprende que, aunque $AB\neq BA$, sus trazas coinciden.

**Teorema 2.12** ($\operatorname{tr}(AB)=\operatorname{tr}(BA)$). Si $A\in M_{m\times n}$ y $B\in M_{n\times m}$, entonces $\operatorname{tr}(AB)=\operatorname{tr}(BA)$, aunque $AB$ y $BA$ tengan tamaños distintos.

**Demostración · [Teorema 2.12](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#c02-traza-ciclica).** $\operatorname{tr}(AB)=\sum_{i=1}^m(AB)_{ii}=\sum_{i=1}^m\sum_{k=1}^n a_{ik}b_{ki}$, y $\operatorname{tr}(BA)=\sum_{k=1}^n\sum_{i=1}^m b_{ki}a_{ik}$. Son la misma suma doble con los índices intercambiados. $\blacksquare$

∎

Con la $A$ y la $B$ de antes, $\operatorname{tr}(AB)=2+(-4)=-2$ y $\operatorname{tr}(BA)=1+(-3)+0=-2$. Hay una consecuencia que no es obvia: no existen matrices con $AB-BA=I$, porque la traza del lado izquierdo es $\operatorname{tr}(AB)-\operatorname{tr}(BA)=0$ y la del derecho es $n\neq0$. Más adelante la traza resultará ser un invariante: no cambia al cambiar de base.

## Multiplicación por bloques y matrices particionadas

Una matriz grande se puede cortar con líneas horizontales y verticales en matrices más pequeñas, los **bloques** (*blocks*): una **matriz particionada** (*partitioned matrix*, o *block matrix*). Se multiplica como si los bloques fueran números.

**Teorema 2.13** (producto por bloques). Sean $A$ y $B$ particionadas en bloques de modo que las particiones de las columnas de $A$ y de las filas de $B$ coinciden:

$$
A=\begin{pmatrix}A_{11}&A_{12}\\A_{21}&A_{22}\end{pmatrix},\qquad B=\begin{pmatrix}B_{11}&B_{12}\\B_{21}&B_{22}\end{pmatrix}.
$$

Entonces

$$
AB=\begin{pmatrix}A_{11}B_{11}+A_{12}B_{21}&A_{11}B_{12}+A_{12}B_{22}\\A_{21}B_{11}+A_{22}B_{21}&A_{21}B_{12}+A_{22}B_{22}\end{pmatrix}.
$$

La idea es que la suma $\sum_k a_{ik}b_{kj}$ se puede cortar en los índices que caen en cada bloque de columnas de $A$.

**Demostración · [Teorema 2.13](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#c02-bloques).** Sea $(i,j)$ una posición del bloque $(r,s)$ del producto. Las columnas de $A$ (y las filas de $B$) se reparten entre los dos bloques de la partición, así que $\sum_k a_{ik}b_{kj}$ se separa en la suma sobre los $k$ del primer bloque, que es la entrada correspondiente de $A_{r1}B_{1s}$, y la suma sobre los $k$ del segundo, que es la de $A_{r2}B_{2s}$. Es la fórmula de arriba. $\blacksquare$

∎

Un ejemplo con bloques de $2\times2$. Sean $A=\begin{pmatrix}A_1&I\\O&A_3\end{pmatrix}$ y $B=\begin{pmatrix}B_1&2I\\O&B_3\end{pmatrix}$, con $A_1=\begin{pmatrix}1&2\\3&4\end{pmatrix}$, $A_3=\begin{pmatrix}0&1\\1&0\end{pmatrix}$, $B_1=\begin{pmatrix}1&0\\1&1\end{pmatrix}$ y $B_3=\begin{pmatrix}1&1\\0&1\end{pmatrix}$. Entonces

$$
AB=\begin{pmatrix}A_1B_1&2A_1+B_3\\O&A_3B_3\end{pmatrix}=\begin{pmatrix}3&2&3&5\\7&4&6&9\\0&0&0&1\\0&0&1&1\end{pmatrix},
$$

con $A_1B_1=\begin{pmatrix}3&2\\7&4\end{pmatrix}$, $2A_1+B_3=\begin{pmatrix}3&5\\6&9\end{pmatrix}$ y $A_3B_3=\begin{pmatrix}0&1\\1&1\end{pmatrix}$. El bloque de ceros se conserva: el producto de dos matrices triangulares por bloques es triangular por bloques. Cortar en columnas, $A=(\mathbf a_1\ \cdots\ \mathbf a_n)$, es un caso particular, y de él sale el [Teorema 2.6](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#c02-columnas). Los programas de cálculo numérico multiplican por bloques para aprovechar la memoria rápida.

*Diagrama: **Una matriz de $4\times4$ en cuatro bloques de $2\times2$.** Los bloques de $A$ y de $B$ se multiplican como si fueran números: el bloque superior izquierdo del producto es $A_{11}B_{11}+A_{12}B_{21}$, con los colores de cada pareja.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#02-diagrama-7))

> **Laboratorio interactivo: Por bloques: parte dos matrices 4×4 en bloques 2×2 y mira que multiplicar bloques da lo mismo que multiplicar entradas**
>
> Edita dos matrices de $4\times4$, o genera otras con una semilla. Elige un bloque del producto y mira la cuenta bloque por bloque, con colores, y el producto calculado entrada por entrada: coinciden siempre.
>
> Cada matriz de 4×4 está partida en cuatro bloques de 2×2 (un color por bloque). Elige un bloque del producto: la cuenta de abajo lo calcula multiplicando bloques, y se compara con las entradas.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#02-lab-5

## La matriz de datos: centrar, escalar y la matriz XᵀX

Volvamos a la tabla de las cinco personas. Para estudiar la relación entre las variables conviene mirar cuánto se aleja cada persona del promedio.

**Definición 2.14** (matriz de datos). Una **matriz de datos** (*data matrix*) es $X\in M_{n\times p}(\mathbb R)$ con una fila por observación y una columna por variable. Su **vector de medias** es $\boldsymbol\mu=\tfrac1n X^{\mathsf T}\mathbf 1$, con $\mathbf 1$ la columna de unos, y la matriz **centrada** es $X_c=X-\mathbf 1\boldsymbol\mu^{\mathsf T}$, que resta a cada columna su media.

Para la tabla, las medias son $\boldsymbol\mu=(6,7,12)$ y la matriz centrada tiene filas $(4,0,4)$, $(-2,1,-1)$, $(2,-1,2)$, $(-4,2,-3)$ y $(0,-2,-2)$; cada columna suma $0$. Su producto con la transpuesta dice cómo se mueven juntas las variables:

$$
X_c^{\mathsf T}X_c=\begin{pmatrix}40&-12&34\\-12&10&-5\\34&-5&34\end{pmatrix}.\tag{2.3}
$$

*Diagrama: **De la tabla a $X_c^{\mathsf T}X_c$.** La tabla $X$ de $5\times3$ con sus medias $(6,7,12)$, la matriz centrada $X_c$ y la matriz simétrica $X_c^{\mathsf T}X_c$ de $3\times3$, con la diagonal (sumas de cuadrados) y una entrada fuera de la diagonal resaltadas.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#02-diagrama-8))

La entrada $(j,l)$ de $X^{\mathsf T}X$ es el producto de la columna $j$ por la columna $l$, y de ahí salen sus propiedades.

**Teorema 2.15** (la matriz $X^{\mathsf T}X$). Para $X\in M_{n\times p}(\mathbb R)$ con columnas $\mathbf x_1,\dots,\mathbf x_p$, la matriz $X^{\mathsf T}X\in M_p(\mathbb R)$ tiene entradas $(X^{\mathsf T}X)_{jl}=\mathbf x_j\cdot\mathbf x_l$. En particular es simétrica, su diagonal son las sumas de cuadrados $\lVert\mathbf x_j\rVert^2$ y $\mathbf v^{\mathsf T}X^{\mathsf T}X\mathbf v=\lVert X\mathbf v\rVert^2\ge0$ para todo $\mathbf v$.

**Demostración · [Teorema 2.15](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#c02-gram).** La entrada $(j,l)$ es la fila $j$ de $X^{\mathsf T}$, que es la columna $\mathbf x_j$, por la columna $l$ de $X$, es decir $\mathbf x_j\cdot\mathbf x_l$; es simétrica porque el producto escalar lo es. Además $\mathbf v^{\mathsf T}X^{\mathsf T}X\mathbf v=(X\mathbf v)^{\mathsf T}(X\mathbf v)=\lVert X\mathbf v\rVert^2$ por el [Teorema 2.10](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#c02-transpuesta-prop). $\blacksquare$

∎

Con $X_c$, la diagonal $40,10,34$ son las sumas de los cuadrados de las desviaciones de cada variable (la de estudio: $16+4+4+16+0=40$), y la entrada $-12$ mide cómo se mueven juntas el estudio y el sueño: tienden a ir en sentidos contrarios. Dividida entre $n-1=4$ esta matriz es la **matriz de covarianza** de la muestra (*sample covariance matrix*); el [curso de Análisis multivariante](https://aaramirez.github.io/mate-multivariante/temario.html) la usa de punta a punta. Aquí solo interesa el álgebra.

Centrar es multiplicar, y escalar también. La **matriz de centrado** $C=I-\tfrac1n\mathbf 1\mathbf 1^{\mathsf T}$ cumple $CX=X_c$, y si $D=\operatorname{diag}(s_1,\dots,s_p)$ es la diagonal de las desviaciones típicas, $X_cD^{-1}$ divide cada columna por la suya: es la matriz de datos **estandarizada** (*standardized*). Multiplicar a la derecha por una diagonal escala columnas; a la izquierda, filas. Y centrar y no centrar difieren en un término sencillo: $X^{\mathsf T}X=X_c^{\mathsf T}X_c+n\boldsymbol\mu\boldsymbol\mu^{\mathsf T}$ (con la tabla, $220=40+5\cdot36$).

> **Laboratorio interactivo: La tabla de datos como matriz: centra las columnas y mira cómo cambia XᵀX**
>
> Elige dos variables para el diagrama de dispersión y activa el centrado o la estandarización. Se ve cómo la nube se traslada al origen y se lee $X^{\mathsf T}X$ en cada caso, con la diagonal como sumas de cuadrados. Compara la matriz sin centrar y la centrada.
>
> Cada punto es una persona. Cambia las variables, el tratamiento y mira la nube y la matriz de abajo.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#02-lab-2

### Práctica (en la terminal): Productos que no conmutan y la matriz de datos centrada con NumPy

Vas a multiplicar matrices con el operador `@` de NumPy, a comparar $AB$ con $BA$ y a calcular $X^{\mathsf T}X$ para la tabla de datos, sin centrar y centrada. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `algebra-lineal`. Si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, sigue primero los pasos de esa práctica, que la crea.

```
# Windows
cd $HOME\algebra-lineal
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal
source .venv/bin/activate
```

1. Guarda este programa como `datos.py` dentro de `algebra-lineal`.

```
"""Producto de matrices y matriz de datos con NumPy.

Uso: python datos.py
"""
import numpy as np

np.set_printoptions(precision=3, suppress=True)

# 1. El producto no conmuta
S = np.array([[1, 1], [0, 1]])    # cizalla
R = np.array([[0, -1], [1, 0]])   # rotación de 90 grados
print("S @ R =\n", S @ R)
print("R @ S =\n", R @ S)
print("¿S @ R == R @ S?", np.allclose(S @ R, R @ S))

# 2. La tabla de datos: una persona por fila (estudio, sueño, nota)
X = np.array([[10, 7, 16],
              [4, 8, 11],
              [8, 6, 14],
              [2, 9, 9],
              [6, 5, 10]], dtype=float)
n = X.shape[0]
mu = X.mean(axis=0)
Xc = X - mu          # NumPy resta el vector de medias a cada fila
print("\nmedias:", mu)
print("X^T X (sin centrar):\n", X.T @ X)
print("Xc^T Xc (centrada):\n", Xc.T @ Xc)
print("¿simétrica?", np.allclose(Xc.T @ Xc, (Xc.T @ Xc).T))
print("diagonal:", np.diag(Xc.T @ Xc), " sumas de cuadrados:", (Xc ** 2).sum(axis=0))
print("¿X^T X = Xc^T Xc + n mu mu^T?",
      np.allclose(X.T @ X, Xc.T @ Xc + n * np.outer(mu, mu)))

# 3. Centrar también es multiplicar: la matriz de centrado
C = np.eye(n) - np.ones((n, n)) / n
print("¿C @ X = Xc?", np.allclose(C @ X, Xc), "  ¿C @ C = C?", np.allclose(C @ C, C))

# 4. Covarianza: dividir entre n - 1
print("covarianza:\n", Xc.T @ Xc / (n - 1))
print("¿coincide con np.cov?", np.allclose(Xc.T @ Xc / (n - 1), np.cov(X.T)))
```

2. Córrelo:

```
# Windows
python datos.py

# macOS y Linux
python3 datos.py
```

En esta máquina, la salida fue:

```
S @ R =
 [[ 1 -1]
 [ 1  0]]
R @ S =
 [[ 0 -1]
 [ 1  1]]
¿S @ R == R @ S? False

medias: [ 6.  7. 12.]
X^T X (sin centrar):
 [[220. 198. 394.]
 [198. 255. 415.]
 [394. 415. 754.]]
Xc^T Xc (centrada):
 [[ 40. -12.  34.]
 [-12.  10.  -5.]
 [ 34.  -5.  34.]]
¿simétrica? True
diagonal: [40. 10. 34.]  sumas de cuadrados: [40. 10. 34.]
¿X^T X = Xc^T Xc + n mu mu^T? True
¿C @ X = Xc? True   ¿C @ C = C? True
covarianza:
 [[10.   -3.    8.5 ]
 [-3.    2.5  -1.25]
 [ 8.5  -1.25  8.5 ]]
¿coincide con np.cov? True
```

**Qué observar:** $SR$ y $RS$ no coinciden, como en la [(2.2)](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#eq:c02-sr). $X_c^{\mathsf T}X_c$ es simétrica y su diagonal son las sumas de cuadrados de las columnas centradas ($40$, $10$ y $34$); sin centrar sale otra matriz, y la diferencia es exactamente $n\boldsymbol\mu\boldsymbol\mu^{\mathsf T}$. Centrar con `Xc = X - mu` da lo mismo que multiplicar por la matriz $C$, que además cumple $C^2=C$ (se explica en la última sección), y dividida entre $n-1$ la matriz es la de covarianza que calcula `np.cov`.

## Matrices idempotentes y de proyección como primeros ejemplos

La matriz de centrado $C$ cumple $C^2=C$: centrar dos veces es lo mismo que centrar una vez, porque lo que ya está centrado no se mueve al volver a centrar. Esa propiedad tiene nombre.

**Definición 2.16** (matriz idempotente). Una matriz cuadrada $P$ es **idempotente** (*idempotent*) si $P^2=P$. Una transformación $\mathbf x\mapsto P\mathbf x$ con $P$ idempotente se llama **proyección** (*projection*).

La matriz $\begin{pmatrix}1&0\\0&0\end{pmatrix}$ proyecta el plano sobre el eje $x$: $(x,y)\mapsto(x,0)$. Aplicarla dos veces da lo mismo que una. También lo es $\begin{pmatrix}1&-1\\0&0\end{pmatrix}$, que lleva $(x,y)$ a $(x-y,0)$: proyecta sobre el eje $x$ a lo largo de la dirección $(1,1)$ (los puntos de esa dirección van al origen), y $\tfrac12\begin{pmatrix}1&1\\1&1\end{pmatrix}$ proyecta sobre la recta $y=x$ en perpendicular: $(3,1)\mapsto(2,2)$. En cambio, una rotación de $90^\circ$ no es idempotente: $R^2=-I\ne R$.

**Teorema 2.17** (qué hace una matriz idempotente). Sea $P$ idempotente. Entonces $I-P$ también lo es, $P(I-P)=O$ y todo vector se descompone como $\mathbf x=P\mathbf x+(\mathbf x-P\mathbf x)$ con $P\mathbf x$ fijo bajo $P$ y $\mathbf x-P\mathbf x$ enviado a $\mathbf 0$. Además, $P\mathbf y=\mathbf y$ si y solo si $\mathbf y$ es de la forma $P\mathbf x$.

La idea es que $P\mathbf x$ ya está «dentro» de la imagen de $P$, y volver a aplicar $P$ no lo mueve.

**Demostración · [Teorema 2.17](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#c02-proyeccion).** $(I-P)^2=I-2P+P^2=I-P$ y $P(I-P)=P-P^2=O$. Para $\mathbf x$ cualquiera, $P(P\mathbf x)=P^2\mathbf x=P\mathbf x$, así que $P\mathbf x$ queda fijo, y $P(\mathbf x-P\mathbf x)=P\mathbf x-P\mathbf x=\mathbf 0$. Si $P\mathbf y=\mathbf y$, entonces $\mathbf y$ es de la forma $P\mathbf x$ (con $\mathbf x=\mathbf y$); y si $\mathbf y=P\mathbf x$, ya se vio que queda fijo. $\blacksquare$

∎

*Diagrama: **Proyectar dos veces.** El punto $\mathbf v=(3,2)$ se proyecta con $P=\begin{pmatrix}1&-1\\0&0\end{pmatrix}$ a $P\mathbf v=(1,0)$, a lo largo de la dirección $(1,1)$ (línea punteada). Aplicar $P$ otra vez no mueve nada: $P(P\mathbf v)=P\mathbf v$, es decir, $P^2=P$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#02-diagrama-9))

La imagen de $P$ es la recta (o el plano, o el subespacio) sobre la que se proyecta, y los vectores que van a $\mathbf 0$ marcan la dirección. Estas ideas (imagen y núcleo) se estudian en el [capítulo 10](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html), y la descomposición de arriba es la primera forma de lo que el [capítulo 5](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html) llama suma directa. La proyección perpendicular sobre el subespacio generado por las columnas de una matriz tiene una fórmula con $A^{\mathsf T}A$ que se verá en el [capítulo 8](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html) con los mínimos cuadrados.

> **Laboratorio interactivo: Proyectar dos veces: aplica P a un punto y otra vez al resultado y mira que la segunda vez no se mueve, P² = P**
>
> Elige una proyección (o una matriz que no lo sea) y arrastra el punto naranja. Se dibujan $\mathbf v$, $P\mathbf v$ y $P(P\mathbf v)$, la recta sobre la que se proyecta y la dirección que se aplasta. La lectura compara $P$ y $P^2$.
>
> Arrastra el punto naranja (o usa los deslizadores). Si P es una proyección, el verde cae encima del azul: la segunda vez no se mueve nada.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#02-lab-6

> **En la práctica.** **Multiplicar matrices es lo que hacen las GPU.** Una red neuronal moderna pasa casi todo su tiempo multiplicando matrices: cada capa multiplica un lote de datos por una matriz de pesos, y los procesadores gráficos (GPU, *graphics processing units*) y otros aceleradores traen circuitos dedicados a multiplicar bloques pequeños de matrices, como los de la sección 6; la operación se llama GEMM (*general matrix multiply*) en las bibliotecas BLAS (*Basic Linear Algebra Subprograms*, subprogramas básicos de álgebra lineal). En el procesamiento de lenguaje, los *embeddings* (incrustaciones: representaciones vectoriales) representan cada palabra como un vector de cientos de números: la tabla de todas las palabras es una matriz, buscar una palabra es multiplicar esa matriz por un vector de unos y ceros, y medir qué tan parecidas son dos palabras es un producto escalar. Que $AB\ne BA$ no es un problema de esas máquinas: es el orden de las capas.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Calcula $AB$ y $BA$ para $A=\begin{pmatrix}1&2\\3&4\end{pmatrix}$ y $B=\begin{pmatrix}0&1\\1&0\end{pmatrix}$. ¿Qué hace multiplicar por $B$ por la derecha y por la izquierda?

**Pista.** Calcula cada entrada como fila por columna. Mira qué les pasa a las columnas de $A$ en $AB$.

**Solución.** $AB=\begin{pmatrix}2&1\\4&3\end{pmatrix}$ y $BA=\begin{pmatrix}3&4\\1&2\end{pmatrix}$. $AB$ intercambia las columnas de $A$ y $BA$ intercambia sus filas. No conmutan.

**Ejercicio 2.2** ★☆☆. Sean $A\in M_{2\times3}$, $B\in M_{3\times4}$ y $C\in M_{4\times2}$. ¿Cuáles de los productos $AB$, $BC$, $ABC$, $CA$ y $AC$ están definidos y de qué tamaño?

**Pista.** Mira que las columnas de la izquierda sean tantas como las filas de la derecha.

**Solución.** $AB$ es de $2\times4$; $BC$ de $3\times2$; $ABC$ de $2\times2$; $CA$ de $4\times3$. $AC$ no está definido: $A$ tiene $3$ columnas y $C$ tiene $4$ filas.

**Ejercicio 2.3** ★★☆. Calcula $\begin{pmatrix}2&1&3\\0&1&4\end{pmatrix}\begin{pmatrix}1\\-1\\2\end{pmatrix}$ como combinación de columnas y comprueba con fila por columna.

**Pista.** Los pesos son las entradas del vector: $1$, $-1$ y $2$.

**Solución.** $1\begin{pmatrix}2\\0\end{pmatrix}-1\begin{pmatrix}1\\1\end{pmatrix}+2\begin{pmatrix}3\\4\end{pmatrix}=\begin{pmatrix}2-1+6\\0-1+8\end{pmatrix}=\begin{pmatrix}7\\7\end{pmatrix}$. Por filas: $2-1+6=7$ y $0-1+8=7$.

**Ejercicio 2.4** ★★☆. Halla una matriz $B\neq O$ de $2\times2$ con $AB=O$ para $A=\begin{pmatrix}1&1\\1&1\end{pmatrix}$, y explica por qué ni $A$ ni $B$ se pueden «cancelar».

**Pista.** Cada columna de $B$ debe ser un vector que $A$ lleva a $\mathbf 0$: uno con $x+y=0$.

**Solución.** $B=\begin{pmatrix}1&-1\\-1&1\end{pmatrix}$ da $AB=O$. Si de $AB=O$ se pudiera cancelar $A$ se tendría $B=O$, y no es así. Tampoco se puede cancelar en $AB=AC$: con $C=O$ y la misma $B$, $AB=AC$ pero $B\neq C$.

**Ejercicio 2.5** ★★☆. Sea $D=\operatorname{diag}(d_1,d_2,d_3)$ y $A\in M_3(\mathbb R)$. Demuestra que $AD$ multiplica la columna $j$ de $A$ por $d_j$ y $DA$ multiplica la fila $i$ por $d_i$. ¿Cómo se estandariza la tabla de datos?

**Pista.** Escribe $(AD)_{ij}=\sum_k a_{ik}d_{kj}$ y usa que $d_{kj}=0$ salvo cuando $k=j$.

**Solución.** $(AD)_{ij}=\sum_k a_{ik}d_{kj}=a_{ij}d_j$ y $(DA)_{ij}=\sum_k d_{ik}a_{kj}=d_ia_{ij}$. Para estandarizar se multiplica la matriz centrada a la derecha por $D^{-1}=\operatorname{diag}(1/s_1,1/s_2,1/s_3)$, con $s_j$ la desviación típica de la columna $j$.

**Ejercicio 2.6** ★★☆. Comprueba que $P=\begin{pmatrix}3&-1\\6&-2\end{pmatrix}$ es idempotente. Halla la recta sobre la que proyecta y la recta que envía a $\mathbf 0$.

**Pista.** La imagen es el conjunto de $P\mathbf x$: mira las columnas de $P$. El núcleo es donde $3x-y=0$.

**Solución.** $P^2=\begin{pmatrix}9-6&-3+2\\18-12&-6+4\end{pmatrix}=\begin{pmatrix}3&-1\\6&-2\end{pmatrix}=P$. Las columnas $(3,6)$ y $(-1,-2)$ son múltiplos de $(1,2)$: proyecta sobre la recta $y=2x$ (y $P(1,2)=(1,2)$ queda fijo). Va a $\mathbf 0$ la recta $y=3x$: $P(1,3)=(0,0)$.

**Ejercicio 2.7** ★★★. Sea $A\in M_{m\times n}(\mathbb R)$. Demuestra que $A^{\mathsf T}A=O$ si y solo si $A=O$.

**Pista.** Mira la diagonal de $A^{\mathsf T}A$ con el [Teorema 2.15](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#c02-gram).

**Solución.** Si $A=O$ es evidente. Si $A^{\mathsf T}A=O$, cada entrada de la diagonal vale $0=\lVert\mathbf a_j\rVert^2=\sum_i a_{ij}^2$, y una suma de cuadrados reales es $0$ solo si todos son $0$: todas las columnas son nulas. (Sobre $\mathbb C$ es falso: $A=\begin{pmatrix}1\\i\end{pmatrix}$ cumple $A^{\mathsf T}A=(1+i^2)=(0)$ con $A\neq O$.)

**Ejercicio 2.8** ★★★. Demuestra que no existen $A,B\in M_n(\mathbb R)$ con $AB-BA=I$.

**Pista.** Calcula la traza de los dos lados.

**Solución.** Por el [Teorema 2.12](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html#c02-traza-ciclica) y la linealidad, $\operatorname{tr}(AB-BA)=\operatorname{tr}(AB)-\operatorname{tr}(BA)=0$, mientras que $\operatorname{tr}I=n\neq0$. (Con operadores en espacios de dimensión infinita sí existen: la derivada y la multiplicación por $x$ cumplen $DM-MD=I$, y por eso la traza no está definida allí.)

## Con la IA

### Prompt para la IA: Mi orden de multiplicación

```
Te paso dos matrices $A$ y $B$ de tamaños distintos y el producto que calculé. No me des el resultado: dime si el producto está definido en ese orden, de qué tamaño debería salir, y si alguna entrada que calculé tiene mal la fila de $A$ o la columna de $B$. Después pídeme que calcule una columna de $AB$ como combinación de columnas de $A$.
```

### Prompt para la IA: Mi tabla de datos

```
Te paso una tabla pequeña (cuatro o cinco filas, tres columnas) como matriz $X$. Guíame para centrarla, calcular $X_c^{\mathsf T}X_c$ y comprobar que es simétrica con la diagonal de sumas de cuadrados, sin darme las cuentas: dime qué hacer en cada paso y revisa lo que yo calcule.
```

## La idea clave

Multiplicar una matriz por un vector es combinar sus columnas: $A\mathbf x=x_1\mathbf a_1+\cdots+x_n\mathbf a_n$, y cada columna de $AB$ es $A$ por una columna de $B$. El producto es asociativo y distributivo, pero no conmuta y no se puede cancelar; la transpuesta invierte el orden, la traza no distingue $AB$ de $BA$, los bloques se multiplican como números y las matrices $X^{\mathsf T}X$ y $P^2=P$ son los primeros ejemplos de lo que se estudia en lo que sigue.

## Pruébate

### Pruébate

- **¿De qué tamaño es $AB$ si $A$ es de $4\times3$ y $B$ de $3\times5$?**
  Respuesta: De $4\times5$; los dos $3$ del centro se «consumen».
- **¿Cómo se lee $A\mathbf x$ como combinación de columnas?**
  Respuesta: Como $x_1\mathbf a_1+\cdots+x_n\mathbf a_n$: las columnas de $A$ pesadas por las entradas de $\mathbf x$.
- **¿Por qué $(A+B)^2$ no es en general $A^2+2AB+B^2$?**
  Respuesta: Porque se obtiene $A^2+AB+BA+B^2$ y $AB\ne BA$ en general.
- **¿Qué es $(AB)^{\mathsf T}$?**
  Respuesta: $B^{\mathsf T}A^{\mathsf T}$, con el orden invertido.
- **¿Qué dice la diagonal de $X_c^{\mathsf T}X_c$?**
  Respuesta: Son las sumas de cuadrados de las columnas centradas, una por variable.
- **Si $P^2=P$, ¿qué pasa al aplicar $P$ dos veces a un punto?**
  Respuesta: La segunda vez no lo mueve: $P\mathbf x$ ya está en la imagen de $P$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el algoritmo de Strassen y por qué multiplicar matrices con menos de $n^3$ multiplicaciones es posible?
   Pista: busca «Strassen algorithm matrix multiplication».
2. ¿Cuál es la diferencia entre `A * B` y `A @ B` en NumPy, y qué es el *broadcasting*?
   Pista: busca «numpy matmul vs multiply broadcasting».
3. ¿Qué hace un procesador gráfico para multiplicar matrices tan rápido y qué son los *tensor cores*?
   Pista: busca «tensor cores matrix multiply accumulate».
4. ¿Cómo se usa la matriz de covarianza para reducir las variables de una tabla (análisis de componentes principales)?
   Pista: busca «principal component analysis covariance matrix».
5. ¿Por qué la traza de una matriz idempotente es igual a su rango?
   Pista: busca «trace of idempotent matrix equals rank».

## Para saber más

### Para saber más

- [Matrix multiplication](https://en.wikipedia.org/wiki/Matrix_multiplication) · las tres lecturas del producto, sus propiedades y los algoritmos rápidos, en inglés
- [Matrix multiplication as composition, de 3Blue1Brown](https://www.3blue1brown.com/lessons/matrix-multiplication) · el producto como composición de transformaciones, con animaciones, en inglés
- [Interactive Linear Algebra](https://textbooks.math.gatech.edu/ila/) · libro abierto con el producto de matrices y la transpuesta, en inglés
- [numpy.matmul](https://numpy.org/doc/stable/reference/generated/numpy.matmul.html) · el operador @ que usa la práctica, en inglés
- [BLAS (Basic Linear Algebra Subprograms)](https://en.wikipedia.org/wiki/Basic_Linear_Algebra_Subprograms) · la interfaz estándar de multiplicación de matrices debajo de NumPy, MATLAB y R, en inglés
- [Idempotent matrix](https://en.wikipedia.org/wiki/Idempotent_matrix) · las matrices de proyección y sus propiedades, en inglés
