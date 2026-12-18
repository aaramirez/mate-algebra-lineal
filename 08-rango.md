---
titulo: "Los espacios de una matriz y el rango"
curso: "Álgebra lineal"
posicion: "Capítulo 08 de 12"
url: https://aaramirez.github.io/mate-algebra-lineal/08-rango.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Los espacios de una matriz y el rango

*Una matriz es una tabla, pero también es una máquina: recibe un vector de entrada y entrega uno de salida. De esa máquina se pueden preguntar tres cosas. ¿Qué salidas puede dar? (el espacio columna). ¿Qué entradas apaga, es decir, manda a cero? (el núcleo). ¿Qué dicen sus filas? (el espacio fila). Este capítulo muestra que cuentan lo mismo, que sus tamaños se reparten las columnas y que esos números deciden cuándo un sistema Ax = b tiene solución, cuántas y cómo son.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal/08-rango.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Espacio fila, espacio columna y espacio nulo

Una matriz $A$ de $m\times n$ tiene dos descripciones. Vista por columnas, son $n$ vectores de $\mathbb K^m$; vista por filas, son $m$ vectores de $\mathbb K^n$. Y como máquina, $\mathbf x\mapsto A\mathbf x$ recibe vectores de $\mathbb K^n$ y entrega vectores de $\mathbb K^m$. Cada mirada produce un subespacio.

**Definición 8.1** (los espacios fila, columna y nulo). Sea $A\in M_{m\times n}(\mathbb K)$ con columnas $\mathbf a_1,\dots,\mathbf a_n$ y filas $\mathbf f_1,\dots,\mathbf f_m$.

- El **espacio columna** (*column space*) es $\operatorname{Col}(A)=\operatorname{gen}\{\mathbf a_1,\dots,\mathbf a_n\}\subseteq\mathbb K^m$.
- El **espacio fila** (*row space*) es $\operatorname{Fil}(A)=\operatorname{gen}\{\mathbf f_1,\dots,\mathbf f_m\}\subseteq\mathbb K^n$, es decir, $\operatorname{Col}(A^{\mathsf T})$.
- El **espacio nulo** o núcleo (*null space*, *kernel*) es $\operatorname{Nu}(A)=\{\mathbf x\in\mathbb K^n: A\mathbf x=\mathbf 0\}\subseteq\mathbb K^n$.

Como $A\mathbf x$ es la combinación de las columnas con coeficientes $x_1,\dots,x_n$ ([capítulo 2](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html)), el espacio columna es el conjunto de todas las salidas, $\operatorname{Col}(A)=\{A\mathbf x:\mathbf x\in\mathbb K^n\}$. El núcleo es el conjunto de soluciones del sistema homogéneo ([capítulo 1](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html)), y es un subespacio por el criterio del [capítulo 5](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html): $A\mathbf 0=\mathbf 0$, y si $A\mathbf x=A\mathbf y=\mathbf 0$ entonces $A(\mathbf x+c\mathbf y)=\mathbf 0$. El espacio fila es lo que ve quien lee la tabla por renglones, y el núcleo es exactamente lo que cada fila deja en cero: $\mathbf x\in\operatorname{Nu}(A)$ si y solo si $\mathbf f_i\cdot\mathbf x=0$ para toda fila.

Con la matriz de rango 2 de referencia,

$$
M=\begin{pmatrix}1&2&0&1\\2&4&1&4\\3&6&1&5\end{pmatrix},
$$

la columna 2 es el doble de la 1 y la 4 es la 1 más el doble de la 3, de modo que $\operatorname{Col}(M)=\operatorname{gen}\{(1,2,3),(0,1,1)\}$ es un plano de $\mathbb R^3$. Su espacio fila es $\operatorname{Fil}(M)=\operatorname{gen}\{(1,2,0,1),(0,0,1,2)\}$, un plano de $\mathbb R^4$, y su núcleo es $\operatorname{Nu}(M)=\operatorname{gen}\{(-2,1,0,0),(-1,0,-2,1)\}$, otro plano de $\mathbb R^4$. Se ve en pantalla de dónde sale cada uno en las secciones que siguen.

Hay cuatro espacios en juego, no tres: el núcleo de la transpuesta, $\operatorname{Nu}(A^{\mathsf T})$, vive en $\mathbb K^m$ junto al espacio columna. La figura los ordena.

*Diagrama: **Los cuatro espacios de una matriz de $m\times n$.** A la izquierda, la entrada $\mathbb K^n$, con el espacio fila (dimensión $r$) y el núcleo (dimensión $n-r$). A la derecha, la salida $\mathbb K^m$, con el espacio columna (dimensión $r$) y el núcleo de la transpuesta (dimensión $m-r$). La matriz $A$ lleva todo $\mathbb K^n$ sobre el espacio columna y aplasta el núcleo en el origen. Que las dos primeras dimensiones coincidan es el teorema de la sección 2.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#08-diagrama-1))

> **Laboratorio interactivo: Los cuatro espacios: elige una matriz 3×3 de rango 1, 2 o 3 y mira su espacio columna y su núcleo en R³**
>
> Escribe una matriz de $3\times3$ o genera una al azar del rango que elijas (la semilla es visible). A la izquierda, la entrada: el núcleo y el espacio fila en $\mathbb R^3$. A la derecha, la salida: el espacio columna y el núcleo de la transpuesta. Cada uno se dibuja como punto, recta, plano o todo el espacio, y la lectura da su dimensión y una base. Gira ambas vistas a la vez arrastrando.
>
> Escribe tu matriz o elige otra: los cuatro espacios cambian de dimensión según el rango. Arrastrar en un lugar vacío de cualquiera de las dos vistas las gira.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#08-lab-1

Las operaciones de fila, que bastan para calcular todo esto, no tratan igual a los tres espacios.

**Proposición 8.2** (qué cambian las operaciones de fila). Si $B$ se obtiene de $A$ por operaciones de fila, entonces (a) $\operatorname{Fil}(B)=\operatorname{Fil}(A)$; (b) $\operatorname{Nu}(B)=\operatorname{Nu}(A)$; (c) las columnas de $B$ satisfacen exactamente las mismas relaciones lineales que las de $A$: $\sum c_j\mathbf b_j=\mathbf 0$ si y solo si $\sum c_j\mathbf a_j=\mathbf 0$. En cambio, $\operatorname{Col}(B)$ puede ser distinto de $\operatorname{Col}(A)$.

La idea es que $B=EA$ con $E$ invertible, y que deshacer la operación está al alcance.

**Demostración · [Proposición 8.2](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#c08-filas).** Cada operación de fila es el producto por una matriz elemental ([capítulo 3](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html)), así que $B=EA$ con $E$ invertible. (a) Las filas de $B$ son combinaciones de las de $A$, luego $\operatorname{Fil}(B)\subseteq\operatorname{Fil}(A)$; como $A=E^{-1}B$, vale lo recíproco. (b) $B\mathbf x=\mathbf 0$ si y solo si $EA\mathbf x=\mathbf 0$ si y solo si $A\mathbf x=\mathbf 0$ (multiplicando por $E^{-1}$). (c) Es (b) con $\mathbf x=(c_1,\dots,c_n)$, porque $\sum c_j\mathbf a_j=A\mathbf x$. Para el último enunciado, $\begin{pmatrix}1\\1\end{pmatrix}\to\begin{pmatrix}1\\0\end{pmatrix}$ por la operación $F_2\to F_2-F_1$ y los espacios columna son rectas distintas de $\mathbb R^2$. $\blacksquare$

∎

*Diagrama: **Qué conserva una operación de fila.** Cada operación $F_i\to F_i+cF_j$, $F_i\leftrightarrow F_j$ o $F_i\to cF_i$ conserva tres cosas (el espacio fila, el núcleo y las relaciones entre columnas) y cambia una (el espacio columna). Por eso para hallar bases del espacio columna hay que volver a las columnas **originales**, y no leerlas de la forma escalonada.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#08-diagrama-2))

## Rango fila = rango columna

Se mide el tamaño del espacio columna con la dimensión del [capítulo 7](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html).

**Definición 8.3** (rango y nulidad). El **rango** (*rank*) de $A$ es $\operatorname{rg}(A)=\dim\operatorname{Col}(A)$, el número máximo de columnas independientes. Su **nulidad** (*nullity*) es $\operatorname{nul}(A)=\dim\operatorname{Nu}(A)$.

Parece natural preguntar por el rango por filas, $\dim\operatorname{Fil}(A)$. Que da lo mismo no es obvio: las filas viven en $\mathbb K^n$ y las columnas en $\mathbb K^m$, y a veces ni siquiera tienen el mismo número. En $M$, hay cuatro columnas en $\mathbb R^3$ y tres filas en $\mathbb R^4$, y sin embargo ambos espacios son planos.

**Teorema 8.4** (rango fila = rango columna). Para toda matriz $A$, $\dim\operatorname{Fil}(A)=\dim\operatorname{Col}(A)$. Ese número es la cantidad de pivotes (*pivots*, las primeras entradas no nulas de cada fila) de su forma escalonada (*row echelon form*), y las columnas **de $A$** en las posiciones de los pivotes son una base de $\operatorname{Col}(A)$.

La idea: se lleva $A$ a su forma escalonada reducida (*reduced row echelon form*) $R$. Las operaciones de fila no cambian el espacio fila ni las relaciones entre columnas, y en $R$ ambos se leen a simple vista.

**Demostración · [Teorema 8.4](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#c08-fila-columna).** Sea $R$ la forma escalonada reducida de $A$, con $r$ filas no nulas y pivotes en las columnas $j_1<\dots<j_r$. *Filas.* Por el [Proposición 8.2](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#c08-filas), $\operatorname{Fil}(A)=\operatorname{Fil}(R)$, que está generado por las $r$ filas no nulas. Son independientes: en la columna $j_k$, solo la fila $k$ tiene una entrada no nula (un $1$), así que en $\sum c_i\mathbf R_i=\mathbf 0$ la coordenada $j_k$ da $c_k=0$. Luego $\dim\operatorname{Fil}(A)=r$. *Columnas.* Las columnas pivote de $R$ son $\mathbf e_1,\dots,\mathbf e_r$, independientes, y toda columna de $R$ tiene ceros debajo de la fila $r$, de modo que es combinación de $\mathbf e_1,\dots,\mathbf e_r$: son base de $\operatorname{Col}(R)$. Por el [Proposición 8.2](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#c08-filas) (c), las columnas $j_1,\dots,j_r$ de $A$ son independientes y toda otra columna de $A$ es combinación de ellas (la relación que vale en $R$ vale en $A$). Son una base de $\operatorname{Col}(A)$ y $\dim\operatorname{Col}(A)=r$. $\blacksquare$

∎

Como corolarios inmediatos, $\operatorname{rg}(A)=\operatorname{rg}(A^{\mathsf T})$, y $\operatorname{rg}(A)\le\min(m,n)$, porque no puede haber más pivotes que filas ni que columnas. Con $M$, el rango es 2: los pivotes están en las columnas 1 y 3, así que $\{(1,2,3),(0,1,1)\}$ son las columnas 1 y 3 de $M$ y base de $\operatorname{Col}(M)$, y las dos filas no nulas de la reducida son base de $\operatorname{Fil}(M)$.

*Diagrama: **Una escalonada reducida lo dice todo.** Se escalona $M$. Las dos filas no nulas (azul) son una base del espacio fila; las columnas 1 y 3, que tienen los pivotes, señalan qué columnas **de $M$** (verde) son una base del espacio columna; las columnas 2 y 4, sin pivote, son combinaciones de ellas. Dos filas, dos columnas: el rango fila es igual al rango columna.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#08-diagrama-3))

> **Laboratorio interactivo: Rango fila igual a rango columna: escalona una matriz rectangular y mira cuántas filas y cuántas columnas quedan como base**
>
> Elige el tamaño (hasta $4\times5$) y escribe una matriz, o carga una de la lista. Cada clic en «Siguiente paso» hace una operación de fila de Gauss-Jordan, con fracciones exactas. Al terminar, las filas no nulas de la reducida se marcan como base del espacio fila y las columnas de $A$ con pivote como base del espacio columna, y la lectura cuenta: el mismo número.
>
> Cada clic hace una operación de fila (intercambiar, escalar o sumar un múltiplo de otra), con fracciones exactas. Al terminar, las filas no nulas son la base del espacio fila y las columnas pivote, tomadas de A, la del espacio columna.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#08-lab-3

Este teorema completa el [teorema de la matriz invertible](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html) del capítulo 3: una matriz de $n\times n$ con $n$ pivotes tiene rango $n$. Lo reunimos al final de la sección 4.

## Base del espacio solución de Ax = 0

El espacio nulo se describe con las variables libres (*free variables*, las de las columnas sin pivote) del [capítulo 1](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html). Ahora se ve que cada variable libre aporta un vector independiente, y que esos vectores son una base.

**Proposición 8.5** (base del núcleo). Sea $R$ la forma escalonada reducida de $A\in M_{m\times n}(\mathbb K)$, con $r$ pivotes y, por tanto, $n-r$ variables libres. Para cada variable libre $x_k$, sea $\mathbf v_k$ la solución de $A\mathbf x=\mathbf 0$ con $x_k=1$ y las demás variables libres iguales a $0$. Entonces $\{\mathbf v_k\}$ es una base de $\operatorname{Nu}(A)$.

**Demostración · [Proposición 8.5](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#c08-base-nulo).** Genera: la solución general es $\mathbf x=\sum t_k\mathbf v_k$ con $t_k$ el valor de cada variable libre, porque cada variable pivote queda determinada por las libres y la solución con libres $(t_k)$ es única. Es independiente: en la coordenada de la variable libre $x_k$, el vector $\sum t_l\mathbf v_l$ vale $t_k$ (los demás $\mathbf v_l$ tienen $0$ ahí), así que si la suma es $\mathbf 0$, todos los $t_k$ son $0$. $\blacksquare$

∎

Con $M$, la reducida tiene pivotes en $x_1$ y $x_3$ y libres $x_2$ y $x_4$. Las ecuaciones son $x_1=-2x_2-x_4$ y $x_3=-2x_4$. Con $x_2=1$, $x_4=0$ sale $\mathbf v_2=(-2,1,0,0)$; con $x_2=0$, $x_4=1$ sale $\mathbf v_4=(-1,0,-2,1)$. Esa es la base de $\operatorname{Nu}(M)$ que se dio al principio.

*Diagrama: **Una variable libre, un vector de la base.** De la reducida de $M$: $x_1=-2x_2-x_4$ y $x_3=-2x_4$. Cada variable libre (en naranja) se pone en $1$ mientras la otra vale $0$, y las variables pivote se leen de las ecuaciones. Los dos vectores resultantes son la base del núcleo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#08-diagrama-4))

Contar da el teorema que une los tres espacios: cada columna es pivote o libre, y nada más.

**Teorema 8.6** (rango más nulidad). Para $A\in M_{m\times n}(\mathbb K)$, $\operatorname{rg}(A)+\operatorname{nul}(A)=n$: el rango (pivotes) más la nulidad (variables libres) es el número de columnas.

**Demostración · [Teorema 8.6](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#c08-conteo).** Por el [Teorema 8.4](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#c08-fila-columna), $\operatorname{rg}(A)=r$ es el número de pivotes; por el [Proposición 8.5](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#c08-base-nulo), $\operatorname{nul}(A)=n-r$ es el número de variables libres. Cada columna de $R$ tiene o no tiene pivote, así que $r+(n-r)=n$. $\blacksquare$

∎

Es la versión matricial del teorema de la dimensión del [capítulo 10](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html), que vale para cualquier transformación lineal. En $M$: $2+2=4$. Y da de inmediato que un sistema homogéneo de $m$ ecuaciones y $n$ incógnitas con $n>m$ tiene solución no trivial, porque $\operatorname{rg}(A)\le m<n$ obliga a $\operatorname{nul}(A)\ge1$.

*Diagrama: **De la matriz a las tres bases.** Se lleva $A$ a la reducida $R$ y se cuentan los pivotes. Las filas no nulas de $R$ son una base de $\operatorname{Fil}(A)$; las columnas de $A$ con pivote, una base de $\operatorname{Col}(A)$; y las variables libres de $R$ dan una base de $\operatorname{Nu}(A)$. Los tres números suman: $r$, $r$ y $n-r$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#08-diagrama-5))

> **Laboratorio interactivo: Base del núcleo: desde la forma escalonada, mira cómo cada variable libre aporta un vector de la base de Ax = 0**
>
> Escribe una matriz (hasta $4\times5$) o elige una de la lista. La página la reduce, marca pivotes y variables libres y escribe un vector del núcleo por cada variable libre. Mueve los deslizadores $t_k$ para armar $\mathbf x=\sum t_k\mathbf v_k$ y comprueba que $A\mathbf x=\mathbf 0$ con los números a la vista.
>
> Cada variable libre (la columna sin pivote) aporta un vector: ella vale 1, las otras libres valen 0 y las pivote se leen de R. Mueve los deslizadores para combinar los vectores y comprueba que A·x sigue dando cero.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#08-lab-4

## El teorema de Rouché-Frobenius: cuándo Ax = b tiene solución

Resolver $A\mathbf x=\mathbf b$ es preguntar si $\mathbf b$ es una de las salidas de la máquina. Se usa la matriz aumentada (*augmented matrix*) $[A\mid\mathbf b]$, que es $A$ con $\mathbf b$ añadido como una columna más.

**Teorema 8.7** (Rouché-Frobenius). Sean $A\in M_{m\times n}(\mathbb K)$ y $\mathbf b\in\mathbb K^m$. Entonces:

1. $A\mathbf x=\mathbf b$ tiene solución si y solo si $\mathbf b\in\operatorname{Col}(A)$, si y solo si $\operatorname{rg}[A\mid\mathbf b]=\operatorname{rg}(A)$.
2. Si hay solución, es única si y solo si $\operatorname{rg}(A)=n$; si $\operatorname{rg}(A)<n$, hay infinitas, y se eligen $n-\operatorname{rg}(A)$ parámetros libres (con $\mathbb K=\mathbb R$ o $\mathbb C$).

(En español suele llamarse de Rouché-Frobenius; en Italia y en el mundo anglosajón, de Rouché-Capelli, *Rouché-Capelli theorem*.) La idea de la parte 1 es que agregar la columna $\mathbf b$ solo puede agrandar el espacio columna si $\mathbf b$ no estaba ya en él.

**Demostración · [Teorema 8.7](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#c08-rouche)**

1. $A\mathbf x=\sum x_j\mathbf a_j$, así que el sistema tiene solución si y solo si $\mathbf b$ es combinación de las columnas, o sea, $\mathbf b\in\operatorname{Col}(A)$. Además $\operatorname{Col}(A)\subseteq\operatorname{Col}[A\mid\mathbf b]$. Si $\mathbf b\in\operatorname{Col}(A)$ son iguales y los rangos coinciden. Si los rangos coinciden, el subespacio más chico tiene la misma dimensión que el más grande y son iguales ([Proposición 7.11](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-consecuencias) (d)), así que $\mathbf b\in\operatorname{Col}(A)$.
2. Sean $\mathbf x_1,\mathbf x_2$ soluciones. Entonces $A(\mathbf x_1-\mathbf x_2)=\mathbf 0$, es decir, $\mathbf x_1-\mathbf x_2\in\operatorname{Nu}(A)$. La solución es única si y solo si $\operatorname{Nu}(A)=\{\mathbf 0\}$, es decir, $\operatorname{nul}(A)=0$, que por el [Teorema 8.6](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#c08-conteo) es $\operatorname{rg}(A)=n$. Si $\operatorname{nul}(A)\ge1$, un vector no nulo $\mathbf z$ del núcleo da las soluciones $\mathbf x_1+t\mathbf z$, una para cada $t$: infinitas. $\blacksquare$

∎

*Diagrama: **¿Cuántas soluciones tiene $A\mathbf x=\mathbf b$?** Se calculan dos rangos. Si $\operatorname{rg}[A\mid\mathbf b]$ es mayor que $\operatorname{rg}A$, no hay solución. Si son iguales, se compara con el número de incógnitas $n$: si coincide, solución única; si es menor, infinitas con $n-\operatorname{rg}A$ parámetros.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#08-diagrama-6))

Un ejemplo con la matriz singular del [capítulo 1](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html), $A=\begin{pmatrix}1&2&3\\4&5&6\\7&8&9\end{pmatrix}$, de rango 2: su espacio columna es el plano $y_1-2y_2+y_3=0$ (la combinación $(1,-2,1)$ de las filas da cero). Para $\mathbf b=(1,1,1)$ se cumple $1-2+1=0$: está en el plano, $\operatorname{rg}[A\mid\mathbf b]=2$, hay solución, por ejemplo $\mathbf x=(-1,1,0)$, y como $\operatorname{rg}A=2<3$ son infinitas. Para $\mathbf b=(1,0,0)$, $1\neq0$: queda fuera, $\operatorname{rg}[A\mid\mathbf b]=3>2$ y no hay solución.

> **Laboratorio interactivo: Rouché-Frobenius: mueve b dentro y fuera del espacio columna y mira cambiar el rango de [A | b]**
>
> La matriz $A$ es editable (empieza con la singular del capítulo). Mueve $\mathbf b$ con los deslizadores o arrastrando el punto naranja. El espacio columna se dibuja como plano (o recta) y $\mathbf b$ cambia de color según esté dentro o fuera. La lectura calcula $\operatorname{rg}A$ y $\operatorname{rg}[A\mid\mathbf b]$ con eliminación exacta y dice cuántas soluciones hay.
>
> Arrastra el punto b (o usa los deslizadores): verde cuando está en Col(A), naranja cuando está fuera. Arrastrar en un lugar vacío gira la vista.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#08-lab-5

El teorema permite reunir lo que se sabía de las matrices cuadradas, ahora con rango.

**Teorema 8.8** (más equivalencias para matrices invertibles). Sea $A\in M_n(\mathbb K)$. A las condiciones (a) a (f) del teorema de la matriz invertible del [capítulo 3](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html) y a la (g), $\det A\ne0$, del [capítulo 4](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html), se suman estas, y todas equivalen a que $A$ sea invertible: (h) $\operatorname{rg}(A)=n$; (i) las columnas de $A$ son independientes; (j) las columnas de $A$ generan $\mathbb K^n$; (k) las filas de $A$ son independientes.

**Demostración · [Teorema 8.8](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#c08-equivalencias).** La condición (c) del capítulo 3 es «$n$ pivotes», y (h) es lo mismo por el [Teorema 8.4](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#c08-fila-columna). (h)$\iff$(i): $n$ columnas son independientes si y solo si su generado, $\operatorname{Col}(A)$, tiene dimensión $n$. (i)$\iff$(j) por el [Proposición 7.11](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-consecuencias) (b) y (c): $n$ vectores de $\mathbb K^n$ independientes generan, y $n$ que generan son independientes. (h)$\iff$(k) porque $\operatorname{rg}(A)=\operatorname{rg}(A^{\mathsf T})$. $\blacksquare$

∎

Con esto se cierra también lo que el capítulo 3 dejó pendiente: por qué solo las matrices cuadradas pueden ser invertibles. Si $A$, de $m\times n$, tuviera una inversa $B$ ($AB=I_m$, $BA=I_n$), entonces $A\mathbf x=\mathbf b$ tendría solución única para todo $\mathbf b\in\mathbb K^m$ (la solución es $B\mathbf b$, pues $A\mathbf x=\mathbf b$ da $\mathbf x=BA\mathbf x=B\mathbf b$). La unicidad da $\operatorname{rg}A=n$ por el [Teorema 8.7](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#c08-rouche), y tener solución para todo $\mathbf b$ da $\operatorname{Col}(A)=\mathbb K^m$, o sea $\operatorname{rg}A=m$. Así $m=n$.

## La solución general: una particular más el núcleo

La estructura de las soluciones, que ya apareció en la demostración anterior, merece enunciado propio.

**Teorema 8.9** (solución general = particular + núcleo). Sea $\mathbf x_p$ una solución de $A\mathbf x=\mathbf b$. Entonces el conjunto de todas las soluciones es

$$
\{\mathbf x_p+\mathbf z:\ \mathbf z\in\operatorname{Nu}(A)\}=\mathbf x_p+\operatorname{Nu}(A).
$$

**Demostración · [Teorema 8.9](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#c08-solucion-general).** Si $\mathbf z\in\operatorname{Nu}(A)$, $A(\mathbf x_p+\mathbf z)=\mathbf b+\mathbf 0=\mathbf b$. Recíprocamente, si $A\mathbf x=\mathbf b$, entonces $A(\mathbf x-\mathbf x_p)=\mathbf b-\mathbf b=\mathbf 0$, y $\mathbf z=\mathbf x-\mathbf x_p\in\operatorname{Nu}(A)$ con $\mathbf x=\mathbf x_p+\mathbf z$. $\blacksquare$

∎

Con la base de $\operatorname{Nu}(A)$ de la sección 3, la solución general se escribe con parámetros: $\mathbf x=\mathbf x_p+t_1\mathbf v_1+\dots+t_{n-r}\mathbf v_{n-r}$. Para $M$ y $\mathbf b=(1,3,4)$ (que está en $\operatorname{Col}(M)$, pues es la suma de las columnas 1 y 3), una solución particular es $\mathbf x_p=(1,0,1,0)$ y la general es

$$
\mathbf x=(1,0,1,0)+s(-2,1,0,0)+t(-1,0,-2,1),\qquad s,t\in\mathbb R.
$$

Geométricamente, el conjunto de soluciones es el núcleo, que pasa por el origen, **trasladado** hasta $\mathbf x_p$: una recta paralela al núcleo o un plano paralelo a él. No es un subespacio salvo cuando $\mathbf b=\mathbf 0$ (no contiene al origen), y el [capítulo 9](https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html) le da nombre: es una clase lateral del núcleo.

*Diagrama: **Soluciones de $x+2y=3$.** La matriz $A=(1\ \ 2)$ tiene rango 1 y núcleo la recta $x+2y=0$, generada por $(-2,1)$. Las soluciones son la recta paralela que pasa por $\mathbf x_p=(3,0)$: $(3,0)+t(-2,1)$. Cambiar $\mathbf b$ solo traslada la recta.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#08-diagrama-7))

> **Laboratorio interactivo: Solución general: mueve b y mira el plano de soluciones trasladarse paralelo al núcleo**
>
> Escribe una matriz de $3\times3$ o elige una de la lista. Los deslizadores mueven $\mathbf b$ dentro de $\operatorname{Col}(A)$, con coordenadas respecto de las columnas pivote. El núcleo (punteado, por el origen) y el conjunto de soluciones (relleno, por la solución particular en verde) se dibujan en $\mathbb R^3$: un punto, una recta o un plano. Un botón saca a $\mathbf b$ del espacio columna, y el conjunto de soluciones desaparece.
>
> Los deslizadores mueven b dentro de Col(A) (sus coordenadas respecto de las columnas pivote). Mira el conjunto de soluciones trasladarse sin girar. Arrastrar en un lugar vacío gira la vista.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#08-lab-2

### Práctica (en la terminal): Los espacios de una matriz con SymPy: rango, base de cada espacio y solución general

Vas a calcular el espacio columna, el espacio fila y el núcleo de la matriz de rango 2 del capítulo, a comprobar que el rango por filas y por columnas coinciden, que rango más nulidad es el número de columnas, y a decidir con Rouché-Frobenius si dos sistemas tienen solución. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `algebra-lineal`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve a esa práctica y créala antes.

```
# Windows
cd $HOME\algebra-lineal
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal
source .venv/bin/activate
```

1. Guarda este programa como `rango.py` dentro de `algebra-lineal`.

```
"""Los espacios de una matriz y el rango con SymPy.

Uso: python rango.py
"""
from sympy import Matrix

# La matriz de rango 2 del capítulo: 3 filas, 4 columnas
M = Matrix([[1, 2, 0, 1],
            [2, 4, 1, 4],
            [3, 6, 1, 5]])

R, pivotes = M.rref()
print("forma escalonada reducida:", R.tolist())
print("columnas pivote (desde 0):", pivotes)

print("\nbase de Col(M) (en R^3):")
for c in M.columnspace():
    print("  ", list(c))
print("base de Fil(M) (en R^4):")
for f in M.rowspace():
    print("  ", list(f))
print("base de Nu(M) (en R^4):")
for n in M.nullspace():
    print("  ", list(n))

rg = M.rank()
nul = len(M.nullspace())
print("\nrango por columnas:", len(M.columnspace()))
print("rango por filas:   ", len(M.rowspace()))
print("rango de la transpuesta:", M.T.rank())
print("rango + nulidad =", rg, "+", nul, "=", rg + nul, " columnas =", M.shape[1])

# Cada vector del núcleo resuelve M x = 0
print("M por cada vector del núcleo:", [list(M * n) for n in M.nullspace()])

# Rouché-Frobenius: ¿tiene solución M x = b?
for b in (Matrix([1, 3, 4]), Matrix([1, 0, 0])):
    aumentada = M.row_join(b)
    print("\nb =", list(b), " rango de M:", M.rank(), " rango de [M|b]:", aumentada.rank(),
          "->", "con solución" if aumentada.rank() == M.rank() else "sin solución")

# Para b = (1, 3, 4): una solución particular más el núcleo
b = Matrix([1, 3, 4])
xp = Matrix([1, 0, 1, 0])
print("M xp =", list(M * xp))
print("M (xp + 2 n1 - 3 n2) =", list(M * (xp + 2 * M.nullspace()[0] - 3 * M.nullspace()[1])))
```

2. Córrelo:

```
# Windows
python rango.py

# macOS y Linux
python3 rango.py
```

En esta máquina, la salida fue:

```
forma escalonada reducida: [[1, 2, 0, 1], [0, 0, 1, 2], [0, 0, 0, 0]]
columnas pivote (desde 0): (0, 2)

base de Col(M) (en R^3):
   [1, 2, 3]
   [0, 1, 1]
base de Fil(M) (en R^4):
   [1, 2, 0, 1]
   [0, 0, 1, 2]
base de Nu(M) (en R^4):
   [-2, 1, 0, 0]
   [-1, 0, -2, 1]

rango por columnas: 2
rango por filas:    2
rango de la transpuesta: 2
rango + nulidad = 2 + 2 = 4  columnas = 4
M por cada vector del núcleo: [[0, 0, 0], [0, 0, 0]]

b = [1, 3, 4]  rango de M: 2  rango de [M|b]: 2 -> con solución

b = [1, 0, 0]  rango de M: 2  rango de [M|b]: 3 -> sin solución
M xp = [1, 3, 4]
M (xp + 2 n1 - 3 n2) = [1, 3, 4]
```

**Qué observar:** los dos rangos coinciden, 2 y 2 (y también el de la transpuesta), aunque los espacios vivan en lugares distintos: el espacio columna son vectores de $\mathbb R^3$ y el espacio fila son vectores de $\mathbb R^4$. Las columnas pivote de la reducida (la 0 y la 2, contando desde 0) son las columnas de $M$ que `columnspace` devuelve. Rango más nulidad es $2+2=4$, el número de columnas, y los vectores de `nullspace` anulan a $M$. Para $\mathbf b=(1,3,4)$ los dos rangos valen 2 y hay solución; para $(1,0,0)$ el de la aumentada sube a 3 y no la hay. Y $\mathbf x_p$ más cualquier combinación del núcleo sigue dando $\mathbf b$.

## Rango de la suma y del producto de matrices

El rango también dice qué pasa al combinar matrices.

**Proposición 8.10** (rango del producto y de la suma). Para matrices con los tamaños que permiten las operaciones: (a) $\operatorname{rg}(AB)\le\min\{\operatorname{rg}A,\operatorname{rg}B\}$; (b) $\operatorname{rg}(A+B)\le\operatorname{rg}A+\operatorname{rg}B$; (c) si $P$ y $Q$ son invertibles, $\operatorname{rg}(PAQ)=\operatorname{rg}A$.

La idea de (a): el producto $AB$ solo puede dar salidas que ya da $A$, y solo puede reunir entradas que ya reúne $B$.

**Demostración · [Proposición 8.10](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#c08-rango-producto).** (a) Las columnas de $AB$ son $A$ por las de $B$, combinaciones de las columnas de $A$: $\operatorname{Col}(AB)\subseteq\operatorname{Col}(A)$ y $\operatorname{rg}(AB)\le\operatorname{rg}A$. Las filas de $AB$ son combinaciones de las filas de $B$: $\operatorname{Fil}(AB)\subseteq\operatorname{Fil}(B)$, y por el [Teorema 8.4](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#c08-fila-columna) $\operatorname{rg}(AB)\le\operatorname{rg}B$. (b) Cada columna de $A+B$ es suma de una de $A$ y una de $B$, luego $\operatorname{Col}(A+B)\subseteq\operatorname{Col}(A)+\operatorname{Col}(B)$ y, por la [fórmula de Grassmann](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html), $\operatorname{rg}(A+B)\le\dim\operatorname{Col}(A)+\dim\operatorname{Col}(B)=\operatorname{rg}A+\operatorname{rg}B$. (c) Por (a), $\operatorname{rg}(PAQ)\le\operatorname{rg}A$, y $\operatorname{rg}A=\operatorname{rg}(P^{-1}(PAQ)Q^{-1})\le\operatorname{rg}(PAQ)$. $\blacksquare$

∎

La desigualdad de (a) puede ser estricta: con $A=\begin{pmatrix}1&0\\0&0\end{pmatrix}$ y $B=\begin{pmatrix}0&0\\0&1\end{pmatrix}$, cada una tiene rango 1 y $AB=O$ tiene rango 0. La de (b) puede ser igualdad o no: con esas mismas $A$ y $B$, $A+B=I$ tiene rango $2=1+1$, pero con $B=-A$ queda $A+B=O$, de rango $0<1+1$. Y la cota de (a) tiene una consecuencia: una matriz de $3\times2$ por una de $2\times3$ da un producto de $3\times3$ de rango $\le2$, siempre singular.

*Diagrama: **Por qué $\operatorname{rg}(AB)\le\operatorname{rg}A$ y $\le\operatorname{rg}B$.** La entrada $\mathbb K^p$ pasa por $B$ al subespacio $\operatorname{Col}(B)\subseteq\mathbb K^n$ y de ahí por $A$ a $\operatorname{Col}(AB)=A(\operatorname{Col}B)$, contenido en $\operatorname{Col}(A)\subseteq\mathbb K^m$. En cada paso la dimensión puede bajar y nunca subir.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#08-diagrama-8))

Hay un caso particular importante, con matrices reales: multiplicar una matriz por su transpuesta no cambia el rango.

**Proposición 8.11** (rango de $A^{\mathsf T}A$). Si $A$ es una matriz real, $\operatorname{rg}(A^{\mathsf T}A)=\operatorname{rg}(A)$.

**Demostración · [Proposición 8.11](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#c08-gram).** Se prueba que $\operatorname{Nu}(A^{\mathsf T}A)=\operatorname{Nu}(A)$. Si $A\mathbf x=\mathbf 0$, entonces $A^{\mathsf T}A\mathbf x=\mathbf 0$. Recíprocamente, si $A^{\mathsf T}A\mathbf x=\mathbf 0$, entonces $0=\mathbf x^{\mathsf T}A^{\mathsf T}A\mathbf x=(A\mathbf x)^{\mathsf T}(A\mathbf x)=\lVert A\mathbf x\rVert^2$, luego $A\mathbf x=\mathbf 0$. Ambas matrices tienen $n$ columnas y la misma nulidad, así que por el [Teorema 8.6](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#c08-conteo) tienen el mismo rango. $\blacksquare$

∎

Para la tabla de datos del curso, $X$ de $5\times3$ tiene rango 3, y por eso la matriz de $3\times3$ $X_c^{\mathsf T}X_c$ (la de sumas de cuadrados, base de la covarianza, *covariance*: cuánto varían juntas dos variables) también: su determinante es $224\ne0$. Si una variable fuera combinación de las otras, el rango bajaría y esa matriz sería singular.

*Diagrama: **Tabla de propiedades del rango.** Las igualdades y desigualdades de este capítulo, con el lugar donde se demuestra cada una.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#08-diagrama-9))

> **Laboratorio interactivo: Rango del producto: elige A y B y mira que el rango de AB nunca supera al menor de los dos**
>
> Elige o genera al azar (con semilla visible) dos matrices $A$ y $B$ de $3\times3$ con los rangos que quieras, o edítalas. Las barras comparan $\operatorname{rg}A$, $\operatorname{rg}B$, $\operatorname{rg}(AB)$ y la cota $\min\{\operatorname{rg}A,\operatorname{rg}B\}$, y también $\operatorname{rg}(A+B)$ con $\operatorname{rg}A+\operatorname{rg}B$. Busca una pareja con $\operatorname{rg}(AB)$ menor que la cota.
>
> Elige los rangos para generar dos matrices al azar (o edita las entradas). La barra verde de AB nunca pasa de la gris, el menor de los dos rangos.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#08-lab-6

> **En la práctica.** **Mínimos cuadrados.** Cuando hay más ecuaciones que incógnitas (un sistema sobredeterminado, *overdetermined system*), lo normal es que $\mathbf b$ no esté en $\operatorname{Col}(A)$ y el sistema no tenga solución: por Rouché-Frobenius, $\operatorname{rg}[A\mid\mathbf b]>\operatorname{rg}A$. En regresión se resuelve eligiendo el $\mathbf x$ que deja $A\mathbf x$ lo más cerca posible de $\mathbf b$, la solución de mínimos cuadrados (*least squares*), que cumple las ecuaciones normales (*normal equations*) $A^{\mathsf T}A\mathbf x=A^{\mathsf T}\mathbf b$. Estas siempre tienen solución, y es única exactamente cuando $A^{\mathsf T}A$ es invertible, es decir, cuando $A$ tiene columnas independientes (por el [Proposición 8.11](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html#c08-gram)). Con la tabla del curso, $A$ con una columna de unos y la de horas de estudio, y $\mathbf b$ las notas, las ecuaciones $\begin{pmatrix}5&30\\30&220\end{pmatrix}\mathbf x=\begin{pmatrix}60\\394\end{pmatrix}$ dan la recta $\text{nota}=6{,}9+0{,}85\cdot\text{horas}$. En NumPy es `numpy.linalg.lstsq`.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Halla el rango, una base de $\operatorname{Col}(A)$ y una base de $\operatorname{Nu}(A)$ para $A=\begin{pmatrix}1&2&1\\2&4&3\\3&6&4\end{pmatrix}$.

**Pista.** Escalona. La columna 2 es el doble de la 1. Las columnas de $A$ en las posiciones de los pivotes son la base de $\operatorname{Col}(A)$.

**Solución.** La reducida es $\begin{pmatrix}1&2&0\\0&0&1\\0&0&0\end{pmatrix}$: pivotes en las columnas 1 y 3, rango 2. Base de $\operatorname{Col}(A)$: $\{(1,2,3),(1,3,4)\}$ (columnas 1 y 3 de $A$). Con $x_2$ libre, $x_1=-2x_2$ y $x_3=0$: base de $\operatorname{Nu}(A)=\{(-2,1,0)\}$. Rango más nulidad: $2+1=3$.

**Ejercicio 8.2** ★☆☆. ¿Puede una matriz de $4\times6$ tener rango 7? ¿Qué rangos y nulidades son posibles?

**Pista.** El rango no supera el número de filas ni el de columnas.

**Solución.** No: $\operatorname{rg}\le\min\{4,6\}=4$. El rango puede ser $0,1,2,3$ o $4$, y la nulidad $6-\operatorname{rg}$ vale entonces $6,5,4,3$ o $2$. Siempre $\operatorname{nul}\ge2$: todo sistema homogéneo $A\mathbf x=\mathbf 0$ de esa matriz tiene al menos un plano de soluciones.

**Ejercicio 8.3** ★☆☆. Sea $A=\begin{pmatrix}1&2&3\\2&4&6\end{pmatrix}$. Da su rango, una base de $\operatorname{Fil}(A)$ y la dimensión de $\operatorname{Nu}(A)$.

**Pista.** La segunda fila es múltiplo de la primera.

**Solución.** La reducida es $\begin{pmatrix}1&2&3\\0&0&0\end{pmatrix}$: rango 1. $\operatorname{Fil}(A)=\operatorname{gen}\{(1,2,3)\}$. Por el teorema del rango, $\operatorname{nul}(A)=3-1=2$.

**Ejercicio 8.4** ★★☆. Para el sistema $x+y+z=1$, $x+2y+3z=2$, $x+3y+az=b$, determina según $a$ y $b$ si no tiene solución, una sola o infinitas.

**Pista.** Escalona la aumentada: $F_2\to F_2-F_1$, $F_3\to F_3-F_1$, y luego $F_3\to F_3-2F_2$.

**Solución.** Tras escalonar, la última fila es $(0\ \ 0\ \ a-5\mid b-3)$. Si $a\neq5$, $\operatorname{rg}A=\operatorname{rg}[A\mid\mathbf b]=3=n$: solución única. Si $a=5$ y $b=3$, ambos rangos son $2<3$: infinitas soluciones (un parámetro). Si $a=5$ y $b\neq3$, $\operatorname{rg}A=2$ y $\operatorname{rg}[A\mid\mathbf b]=3$: sin solución.

**Ejercicio 8.5** ★★☆. Escribe la solución general de $x+y+z+w=4$, $x+2y+3z+4w=10$ como una solución particular más el núcleo.

**Pista.** Escalona $\begin{pmatrix}1&1&1&1\mid4\\1&2&3&4\mid10\end{pmatrix}$ y deja libres las variables sin pivote.

**Solución.** La reducida es $\begin{pmatrix}1&0&-1&-2\mid-2\\0&1&2&3\mid6\end{pmatrix}$, con $z$ y $w$ libres: $x=-2+z+2w$, $y=6-2z-3w$. Con $z=w=0$, $\mathbf x_p=(-2,6,0,0)$, y $\mathbf x=(-2,6,0,0)+z(1,-2,1,0)+w(2,-3,0,1)$. El núcleo tiene dimensión $2=4-\operatorname{rg}A$.

**Ejercicio 8.6** ★★☆. Sean $A=\begin{pmatrix}1&0\\0&1\\1&1\end{pmatrix}$ y $B=\begin{pmatrix}1&0&1\\0&1&1\end{pmatrix}$. Calcula $AB$, su rango y explica por qué $\det(AB)=0$ sin calcularlo.

**Pista.** Mira $\operatorname{rg}A$ y $\operatorname{rg}B$ y usa la cota del producto.

**Solución.** $AB=\begin{pmatrix}1&0&1\\0&1&1\\1&1&2\end{pmatrix}$ y su tercera fila es la suma de las dos primeras: rango 2. $\operatorname{rg}A=2$ y $\operatorname{rg}B=2$ dan $\operatorname{rg}(AB)\le2<3$, y una matriz de $3\times3$ de rango menor que 3 no es invertible, luego $\det(AB)=0$.

**Ejercicio 8.7** ★★☆. Sea $X_c^{\mathsf T}X_c=\begin{pmatrix}40&-12&34\\-12&10&-5\\34&-5&34\end{pmatrix}$ la matriz de la tabla de datos centrada. Su determinante es $224$. ¿Qué rango tiene $X_c$? ¿Y qué pasaría con el rango de $X_c^{\mathsf T}X_c$ si una variable fuera suma de las otras dos?

**Pista.** Usa $\operatorname{rg}(A^{\mathsf T}A)=\operatorname{rg}A$ y que una matriz de $3\times3$ con $\det\neq0$ es invertible.

**Solución.** Como $\det\neq0$, $X_c^{\mathsf T}X_c$ es invertible y tiene rango 3; por la proposición, $\operatorname{rg}X_c=3$ (columnas independientes). Si una columna fuera la suma de otras dos, $\operatorname{rg}X_c\le2$, y entonces $\operatorname{rg}(X_c^{\mathsf T}X_c)\le2$: la matriz de $3\times3$ sería singular y las ecuaciones normales no tendrían solución única.

**Ejercicio 8.8** ★★★. Demuestra la desigualdad de Sylvester (*Sylvester's rank inequality*): si $A\in M_{m\times n}$ y $B\in M_{n\times p}$, entonces $\operatorname{rg}(AB)\ge\operatorname{rg}A+\operatorname{rg}B-n$.

**Pista.** Sea $W=\operatorname{Col}(B)\subseteq\mathbb K^n$. Completa a base de $W$ una base de $W\cap\operatorname{Nu}(A)$ y mira qué hace $A$ con los vectores que se agregan.

**Solución.** Sea $\{\mathbf w_1,\dots,\mathbf w_s\}$ una base de $W\cap\operatorname{Nu}(A)$, completada con $\mathbf w_{s+1},\dots,\mathbf w_r$ a una base de $W$, con $r=\operatorname{rg}B$. Los vectores $A\mathbf w_{s+1},\dots,A\mathbf w_r$ son independientes: si $\sum c_iA\mathbf w_i=\mathbf 0$, entonces $\sum c_i\mathbf w_i\in W\cap\operatorname{Nu}(A)$ es combinación de $\mathbf w_1,\dots,\mathbf w_s$, y por la independencia de la base de $W$ todos los $c_i$ son $0$. Además generan $A(W)=\operatorname{Col}(AB)$. Entonces $\operatorname{rg}(AB)=r-s$. Como $W\cap\operatorname{Nu}(A)\subseteq\operatorname{Nu}(A)$, $s\le\operatorname{nul}A=n-\operatorname{rg}A$. Así $\operatorname{rg}(AB)\ge\operatorname{rg}B-(n-\operatorname{rg}A)$.

## Con la IA

### Prompt para la IA: Revisar mi cálculo de rango

```
Te paso una matriz de $4\times5$ y mis pasos de escalonamiento. No me des el resultado: dime si cada operación de fila es válida, si identifiqué bien las columnas pivote y si saqué la base del espacio columna de las columnas de la matriz original y no de las de la escalonada. Después hazme tres preguntas para comprobar que entiendo qué espacios cambian al escalonar y cuáles no.
```

### Prompt para la IA: ¿Cuántas soluciones?

```
Dame diez sistemas lineales pequeños, algunos con un parámetro, y para cada uno pregúntame el rango de $A$, el de $[A\mid\mathbf b]$ y cuántas soluciones tiene. Corrige mis respuestas con el teorema de Rouché-Frobenius y, cuando haya infinitas, pídeme que escriba la solución general como una particular más el núcleo.
```

## La idea clave

El espacio columna son las salidas posibles de la matriz, el núcleo son las entradas que apaga y el espacio fila resume sus filas; el rango fila es igual al rango columna, y rango más nulidad es el número de columnas. Por eso $A\mathbf x=\mathbf b$ tiene solución si y solo si $\mathbf b$ está en el espacio columna, y todas las soluciones difieren en un vector del núcleo.

## Pruébate

### Pruébate

- **¿Qué cambia y qué no al hacer una operación de fila sobre $A$?**
  Respuesta: No cambian el espacio fila, el núcleo ni las relaciones entre las columnas; sí puede cambiar el espacio columna.
- **¿De dónde se toma la base del espacio columna?**
  Respuesta: De las columnas de $A$ (la original) en las posiciones de los pivotes de la escalonada.
- **Una matriz de $5\times8$ de rango 3, ¿qué nulidad tiene?**
  Respuesta: $8-3=5$.
- **¿Cuándo tiene solución $A\mathbf x=\mathbf b$?**
  Respuesta: Si y solo si $\mathbf b\in\operatorname{Col}(A)$, es decir, $\operatorname{rg}[A\mid\mathbf b]=\operatorname{rg}A$.
- **Si $A\mathbf x=\mathbf b$ tiene solución $\mathbf x_p$, ¿cómo son todas las demás?**
  Respuesta: Son $\mathbf x_p+\mathbf z$ con $\mathbf z\in\operatorname{Nu}(A)$.
- **¿Qué se sabe del rango de $AB$ si $\operatorname{rg}A=2$ y $\operatorname{rg}B=3$?**
  Respuesta: Es a lo sumo 2.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la pseudoinversa de Moore-Penrose y cómo da una solución de $A\mathbf x=\mathbf b$ cuando no hay solución única, o ninguna exacta?
   Pista: busca «Moore-Penrose pseudoinverse».
2. ¿Qué es el rango numérico de una matriz y por qué los programas usan la descomposición en valores singulares y no la eliminación para calcularlo?
   Pista: busca «numerical rank singular value decomposition».
3. ¿Qué es una aproximación de bajo rango y cómo se usa para comprimir una imagen?
   Pista: busca «low-rank approximation image compression».
4. ¿Qué es la matriz de adyacencia de un grafo y qué dice su rango sobre el grafo?
   Pista: busca «rank of adjacency matrix graph».
5. ¿Cambia el rango de una matriz de enteros si se calcula sobre un cuerpo finito $\mathbb F_p$, y qué pasa con el rango de un tensor?
   Pista: busca «rank over a finite field» y «tensor rank».

## Para saber más

### Para saber más

- [Inverse matrices, column space and null space, de 3Blue1Brown](https://www.3blue1brown.com/lessons/inverse-matrices) · el rango, el espacio columna y el núcleo con animaciones, en inglés
- [Rank (linear algebra)](https://en.wikipedia.org/wiki/Rank_(linear_algebra)) · las definiciones equivalentes y las propiedades del rango, en inglés
- [Rouché-Capelli theorem](https://en.wikipedia.org/wiki/Rouch%C3%A9%E2%80%93Capelli_theorem) · el criterio de solubilidad de sistemas lineales, en inglés
- [Fundamental theorem of linear algebra](https://en.wikipedia.org/wiki/Fundamental_theorem_of_linear_algebra) · los cuatro subespacios fundamentales, en inglés
- [Curso 18.06 de álgebra lineal del MIT](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) · clases en video sobre los cuatro subespacios, en inglés
- [Matrices en SymPy](https://docs.sympy.org/latest/modules/matrices/matrices.html) · rank, columnspace, rowspace y nullspace, en inglés
