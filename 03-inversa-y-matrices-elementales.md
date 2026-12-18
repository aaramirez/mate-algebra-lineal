---
titulo: "Matrices elementales e inversa"
curso: "Álgebra lineal"
posicion: "Capítulo 03 de 12"
url: https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Matrices elementales e inversa

*En el capítulo 1 un sistema se resolvía con operaciones de fila, una por una, como una receta. Aquí la receta se vuelve álgebra: cada operación de fila es multiplicar por una matriz, y con esa idea se calcula la inversa, se decide cuándo existe y se parte una matriz en dos triangulares (A = LU) para resolver muchos sistemas con el costo de uno.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Matrices elementales: una operación de fila como producto

Resolver un sistema por Gauss es una lista de gestos sobre la matriz: intercambiar dos filas, multiplicar una por un número, sumarle a una un múltiplo de otra ([capítulo 1](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html)). Un gesto que se repite tanto merece ser un objeto: una matriz que, al multiplicar, hace el gesto.

**Definición 3.1** (matriz elemental). Una **matriz elemental** (*elementary matrix*) es la que resulta de aplicar a la identidad $I_n$ una sola operación de fila. Hay tres tipos:

- $P_{ij}$, del intercambio $F_i\leftrightarrow F_j$;
- $D_i(c)$, del escalamiento $F_i\to cF_i$, con $c\neq0$;
- $T_{ij}(c)$, de la suma $F_i\to F_i+cF_j$, con $i\neq j$.

Con $n=3$: $P_{12}$ es la identidad con las dos primeras filas cambiadas, $D_2(-3)$ tiene $-3$ en la posición $(2,2)$ y $T_{21}(-2)$ tiene $-2$ en la posición $(2,1)$:

$$
P_{12}=\begin{pmatrix}0&1&0\\1&0&0\\0&0&1\end{pmatrix},\quad
D_2(-3)=\begin{pmatrix}1&0&0\\0&-3&0\\0&0&1\end{pmatrix},\quad
T_{21}(-2)=\begin{pmatrix}1&0&0\\-2&1&0\\0&0&1\end{pmatrix}.
$$

**Teorema 3.2** (operar por filas es multiplicar por la izquierda). Sea $E$ la matriz elemental de una operación de fila y $A$ una matriz con $n$ filas. Entonces $EA$ es el resultado de aplicar esa operación a $A$.

La idea: la fila $i$ de un producto $EA$ es una combinación de las filas de $A$ con los coeficientes de la fila $i$ de $E$, y $E$ casi no se diferencia de $I$.

**Demostración · [Teorema 3.2](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#c03-ea).** Por la definición del producto, $(EA)_{ij}=\sum_k e_{ik}a_{kj}$: la fila $i$ de $EA$ es $\sum_k e_{ik}\,(\text{fila }k\text{ de }A)$. Las filas de $E$ que no cambiaron respecto de $I$ son $\mathbf e_k^{\mathsf T}$, y dan la fila $k$ de $A$ sin tocar. La fila que sí cambió depende del tipo. En $P_{ij}$, la fila $i$ es $\mathbf e_j^{\mathsf T}$ (y la $j$ es $\mathbf e_i^{\mathsf T}$): las filas $i$ y $j$ de $A$ se cambian de lugar. En $D_i(c)$, la fila $i$ es $c\,\mathbf e_i^{\mathsf T}$: sale $c$ por la fila $i$ de $A$. En $T_{ij}(c)$, la fila $i$ es $\mathbf e_i^{\mathsf T}+c\,\mathbf e_j^{\mathsf T}$: sale la fila $i$ de $A$ más $c$ por la fila $j$. $\blacksquare$

∎

Con el sistema de referencia del curso, $A_0=\begin{pmatrix}1&1&1\\2&-1&1\\1&2&-1\end{pmatrix}$, la operación $F_2\to F_2-2F_1$ del primer paso de Gauss es multiplicar por $T_{21}(-2)$:

$$
T_{21}(-2)\,A_0=\begin{pmatrix}1&0&0\\-2&1&0\\0&0&1\end{pmatrix}\begin{pmatrix}1&1&1\\2&-1&1\\1&2&-1\end{pmatrix}=\begin{pmatrix}1&1&1\\0&-3&-1\\1&2&-1\end{pmatrix}.
$$

*Diagrama: **Tres tipos de matriz elemental, vistos en el plano.** La casita de Geometría (en guiones) y su imagen (en azul) bajo $D_1(2)$, que estira en $x$; $T_{12}(1)$, la cizalla del [capítulo 8 de Geometría](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html); y $P_{12}$, que intercambia las coordenadas y refleja en la recta $y=x$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#03-diagrama-1))

*Diagrama: **Multiplicar por $E$ es hacer la operación.** El producto $T_{21}(-2)\,A_0$: la fila 2 de $E$ dice «$-2$ veces la fila 1, más 1 vez la fila 2» y es la única fila de $A_0$ que cambia.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#03-diagrama-2))

Las del plano ya las conocías sin saberlo: la cizalla $S=\begin{pmatrix}1&1\\0&1\end{pmatrix}$ de Geometría es $T_{12}(1)$, el estiramiento $\begin{pmatrix}2&0\\0&1\end{pmatrix}$ es $D_1(2)$ y el intercambio de coordenadas es $P_{12}$. El laboratorio deja elegir la operación y comprobar que la matriz y la operación hacen exactamente lo mismo.

> **Laboratorio interactivo: Una operación, una matriz: aplica una operación de fila a I y mira que multiplicar por ella hace la misma operación en cualquier A**
>
> Elige el tipo de operación, las filas y el número. A la izquierda aparece la matriz elemental $E$ (la identidad con esa operación), en el centro la matriz $A$ que tú escribes y a la derecha $EA$; debajo, la misma operación hecha directamente sobre $A$, para comprobar que dan lo mismo, y la inversa de $E$, que es la operación contraria.
>
> La fila resaltada es la que cambia (o las dos, en un intercambio). Prueba cualquier operación con cualquier matriz A: el resultado de multiplicar por E y el de hacer la operación a mano coinciden siempre.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#03-lab-2

## Matrices invertibles y sus propiedades

Toda operación de fila se puede deshacer: lo que hizo $T_{21}(-2)$ lo deshace $T_{21}(2)$. Que una matriz se pueda deshacer es lo que se llama ser invertible.

**Definición 3.3** (matriz invertible). Una matriz cuadrada $A\in M_n(\mathbb K)$ es **invertible** (*invertible*, o *nonsingular*) si existe $B\in M_n(\mathbb K)$ con $AB=BA=I$. Esa $B$ es la **inversa** de $A$ y se escribe $A^{-1}$. Si no existe, $A$ es **singular**.

Ejemplo: $\begin{pmatrix}2&1\\1&1\end{pmatrix}\begin{pmatrix}1&-1\\-1&2\end{pmatrix}=I=\begin{pmatrix}1&-1\\-1&2\end{pmatrix}\begin{pmatrix}2&1\\1&1\end{pmatrix}$. Contraejemplo: $A=\begin{pmatrix}1&2\\2&4\end{pmatrix}$ no tiene inversa. Si la tuviera, de $A\mathbf x=\mathbf 0$ con $\mathbf x=(2,-1)$ saldría $\mathbf x=A^{-1}A\mathbf x=\mathbf 0$, absurdo. Para $2\times2$ hay una fórmula: $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$ es invertible si $ad-bc\neq0$, con $A^{-1}=\frac1{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$ (el número $ad-bc$ es el determinante de Geometría, y el [capítulo 4](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html) lo generaliza).

**Proposición 3.4** (propiedades de la inversa). Sean $A$ y $B$ matrices invertibles de $n\times n$. Entonces:

1. la inversa es única;
2. $A^{-1}$ es invertible y $(A^{-1})^{-1}=A$;
3. $AB$ es invertible y $(AB)^{-1}=B^{-1}A^{-1}$ (el orden se invierte);
4. $A^{\mathsf T}$ es invertible y $(A^{\mathsf T})^{-1}=(A^{-1})^{\mathsf T}$;
5. las elementales son invertibles y su inversa es la operación contraria: $P_{ij}^{-1}=P_{ij}$, $D_i(c)^{-1}=D_i(1/c)$, $T_{ij}(c)^{-1}=T_{ij}(-c)$.

**Demostración · [Proposición 3.4](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#c03-propiedades).** (1) Si $B$ y $C$ son inversas de $A$, $B=BI=B(AC)=(BA)C=IC=C$. (2) La igualdad $AA^{-1}=A^{-1}A=I$ dice que $A$ es inversa de $A^{-1}$. (3) $(AB)(B^{-1}A^{-1})=A(BB^{-1})A^{-1}=AA^{-1}=I$ y, igual, $(B^{-1}A^{-1})(AB)=I$. (4) Como $(XY)^{\mathsf T}=Y^{\mathsf T}X^{\mathsf T}$ ([capítulo 2](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html)), $A^{\mathsf T}(A^{-1})^{\mathsf T}=(A^{-1}A)^{\mathsf T}=I^{\mathsf T}=I$, y de la misma forma en el otro orden. (5) Por el [Teorema 3.2](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#c03-ea), multiplicar por la elemental de la operación contraria deshace la operación: $T_{ij}(-c)\,T_{ij}(c)$ es la identidad con la operación hecha y deshecha, es decir, $I$; igual con las otras dos. $\blacksquare$

∎

El orden invertido de (3) es el de ponerse y quitarse la ropa: si primero te pones las medias y luego los zapatos, para deshacerlo te quitas primero los zapatos. Es el error más común al invertir un producto: $(AB)^{-1}$ casi nunca es $A^{-1}B^{-1}$.

*Diagrama: **La inversa de un producto invierte el orden.** Arriba, $AB$ aplica primero $B$ y luego $A$ (medias y luego zapatos). Abajo, deshacerlo exige primero $A^{-1}$ y luego $B^{-1}$ (zapatos fuera y luego medias): $(AB)^{-1}=B^{-1}A^{-1}$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#03-diagrama-3))

Dos avisos. Solo las matrices **cuadradas** pueden ser invertibles (el motivo de fondo, con el rango, está en el [capítulo 8](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html)). Y la inversa, si existe, es de los dos lados: ese detalle se demuestra más abajo, en el [Corolario 3.7](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#c03-unilateral).

## Calcular la inversa con Gauss-Jordan

Si una cadena de operaciones de fila lleva $A$ a la identidad, $E_k\cdots E_2E_1A=I$, la matriz $E_k\cdots E_1$ es la inversa de $A$: es lo que hay que multiplicar para llegar a $I$. Y esa matriz se obtiene sin escribirla, aplicando las mismas operaciones a la identidad: $E_k\cdots E_1\,I$. Todo cabe en una sola tabla: la aumentada $[A\mid I]$ del capítulo 1, con la identidad a la derecha.

**Teorema 3.5** (el método [A | I]). Sea $A\in M_n(\mathbb K)$. Si la forma escalonada reducida de $[A\mid I]$ es $[I\mid B]$, entonces $A$ es invertible y $B=A^{-1}$. Si la reducida de $A$ no es $I$, $A$ no es invertible.

**Demostración · [Teorema 3.5](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#c03-gauss-jordan).** Si las operaciones que llevan $[A\mid I]$ a $[I\mid B]$ son $E_1,\dots,E_k$, por el [Teorema 3.2](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#c03-ea) se tiene $E_k\cdots E_1\,[A\mid I]=[E_k\cdots E_1A\mid E_k\cdots E_1]$, de modo que $B=E_k\cdots E_1$ y $BA=I$. Como $B$ es un producto de matrices invertibles, es invertible ([Proposición 3.4](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#c03-propiedades)) y $A=B^{-1}$, de donde $AB=I$ y $B=A^{-1}$. La segunda afirmación es la implicación (a)$\Rightarrow$(b) del [Teorema 3.6](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#c03-equivalencias), que se demuestra enseguida. $\blacksquare$

∎

*Diagrama: **El algoritmo de Gauss-Jordan para la inversa.** Se arma $[A\mid I]$ y se recorre columna por columna: buscar pivote, llevarlo a 1 y anular el resto de la columna. Si falta un pivote en alguna columna, no hay inversa; si se llega al final, a la derecha queda $A^{-1}$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#03-diagrama-4))

Con el sistema de referencia, $A_0=\begin{pmatrix}1&1&1\\2&-1&1\\1&2&-1\end{pmatrix}$, bastan ocho operaciones en cinco pasos:

1. $F_2\to F_2-2F_1$ y $F_3\to F_3-F_1$ (anulan la columna 1);
2. $F_2\to-\tfrac13F_2$ (pivote 1 en la columna 2);
3. $F_1\to F_1-F_2$ y $F_3\to F_3-F_2$ (anulan la columna 2);
4. $F_3\to-\tfrac37F_3$ (pivote 1 en la columna 3);
5. $F_1\to F_1-\tfrac23F_3$ y $F_2\to F_2-\tfrac13F_3$ (anulan la columna 3).

El resultado es

$$
\left(\begin{array}{ccc|ccc}1&1&1&1&0&0\\2&-1&1&0&1&0\\1&2&-1&0&0&1\end{array}\right)\longrightarrow\left(\begin{array}{ccc|ccc}1&0&0&-\tfrac17&\tfrac37&\tfrac27\\0&1&0&\tfrac37&-\tfrac27&\tfrac17\\0&0&1&\tfrac57&-\tfrac17&-\tfrac37\end{array}\right),
$$

es decir, $A_0^{-1}=\tfrac17\begin{pmatrix}-1&3&2\\3&-2&1\\5&-1&-3\end{pmatrix}$.

*Diagrama: **Tres instantáneas de $[A_0\mid I]$.** Al inicio, a mitad (las columnas 1 y 2 ya están listas) y al final, cuando la identidad pasó a la izquierda y la inversa quedó a la derecha. Cada flecha dice qué operaciones se hicieron.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#03-diagrama-5))

Cuando no hay inversa, el método lo dice solo. Con la singular $\begin{pmatrix}1&2&3\\4&5&6\\7&8&9\end{pmatrix}$, tras $F_2\to F_2-4F_1$, $F_3\to F_3-7F_1$ y $F_3\to F_3-2F_2$ queda una fila $(0\ 0\ 0\mid 1\ -2\ 1)$: a la izquierda, nada; a la derecha, la receta $F_1-2F_2+F_3=0$ que lo explica. Sin pivote en la tercera columna, no hay inversa.

> **Laboratorio interactivo: [A | I] → [I | A⁻¹]: aplica las operaciones y mira cómo la identidad se convierte en la inversa**
>
> Escribe una matriz $A$ (de $2\times2$ a $4\times4$) y avanza con «Siguiente paso», que hace el paso del algoritmo, o aplica tú mismo las operaciones de fila con sus botones. Las filas que cambian se resaltan. Al final, la lectura comprueba $A\,A^{-1}=I$ con fracciones exactas; con una matriz singular, avisa que falta un pivote.
>
> «Siguiente paso» hace la operación que haría el algoritmo, columna por columna. Puedes mezclar: aplica una operación tuya y sigue con el botón. Se resaltan las filas que cambiaron. Si cambias la matriz A, la tabla vuelve a empezar.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#03-lab-1

## Teorema: las condiciones equivalentes a ser invertible

Hasta aquí, «invertible» se ha definido con una matriz $B$ que hay que encontrar. El teorema central del capítulo, el **teorema de la matriz invertible** (*invertible matrix theorem*), dice que basta mirar a la matriz sin buscar nada: sus pivotes, sus sistemas y sus operaciones cuentan la misma historia. Un caso del plano para sentir la idea: la cizalla $\begin{pmatrix}1&1\\0&1\end{pmatrix}$ tiene dos pivotes, $A\mathbf x=\mathbf 0$ solo en $\mathbf 0$ y se deshace con $\begin{pmatrix}1&-1\\0&1\end{pmatrix}$; la proyección $\begin{pmatrix}1&0\\0&0\end{pmatrix}$ tiene un pivote, mata todo el eje $y$ y no se puede deshacer. Ninguna condición falla sin que fallen todas.

**Teorema 3.6** (el teorema de la matriz invertible). Sea $A\in M_n(\mathbb K)$. Son equivalentes:

- (a) $A$ es invertible.
- (b) La forma escalonada reducida de $A$ es $I_n$ (Gauss-Jordan la lleva a la identidad).
- (c) $A$ tiene $n$ pivotes.
- (d) $A\mathbf x=\mathbf 0$ solo tiene la solución $\mathbf x=\mathbf 0$.
- (e) $A\mathbf x=\mathbf b$ tiene exactamente una solución para cada $\mathbf b\in\mathbb K^n$.
- (f) $A$ es un producto de matrices elementales.

La idea es recorrer un ciclo de implicaciones, (a)$\Rightarrow$(e)$\Rightarrow$(d)$\Rightarrow$(c)$\Rightarrow$(b)$\Rightarrow$(f)$\Rightarrow$(a): al cerrarse, cada condición implica todas las demás.

**Demostración · [Teorema 3.6](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#c03-equivalencias).** (a)$\Rightarrow$(e): $\mathbf x=A^{-1}\mathbf b$ es solución, y si $A\mathbf x=\mathbf b$, multiplicando por $A^{-1}$ se obtiene $\mathbf x=A^{-1}\mathbf b$. (e)$\Rightarrow$(d): es el caso $\mathbf b=\mathbf 0$, que ya tiene la solución $\mathbf 0$. (d)$\Rightarrow$(c): si hubiera menos de $n$ pivotes, habría una variable libre y el sistema homogéneo tendría una solución no trivial (la solución general con variables libres, [capítulo 1](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html)). (c)$\Rightarrow$(b): $n$ pivotes en una matriz de $n\times n$ son uno por fila y uno por columna, y la reducida, con ceros sobre y bajo cada pivote y pivotes iguales a 1, es $I$. (b)$\Rightarrow$(f): si $E_k\cdots E_1A=I$, entonces $A=E_1^{-1}\cdots E_k^{-1}$, y las inversas de elementales son elementales ([Proposición 3.4](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#c03-propiedades)). (f)$\Rightarrow$(a): un producto de matrices invertibles es invertible. $\blacksquare$

∎

*Diagrama: **El ciclo de implicaciones.** Seis condiciones en círculo; cada flecha es una implicación demostrada. Como se puede ir de cualquiera a cualquiera dando la vuelta, las seis son equivalentes. El capítulo 4 le agrega una condición (el determinante) y el 8 varias más (rango $n$, columnas independientes y otras).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#03-diagrama-6))

Una consecuencia que se había prometido: basta una inversa de un lado.

**Corolario 3.7** (una inversa de un lado basta). Si $A,B\in M_n(\mathbb K)$ y $AB=I$, entonces $BA=I$ y $B=A^{-1}$.

**Demostración · [Corolario 3.7](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#c03-unilateral).** Si $B\mathbf x=\mathbf 0$, entonces $\mathbf x=I\mathbf x=AB\mathbf x=\mathbf 0$: $B$ cumple (d), así que es invertible. Multiplicando $AB=I$ por $B^{-1}$ a la derecha, $A=B^{-1}$, y por tanto $BA=I$. $\blacksquare$

∎

El teorema es un tablero de control. Para decidir si una matriz es invertible se puede usar la condición que salga más barata, y para usar que lo es, la más cómoda. El [capítulo 4](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html) agrega «$\det A\neq0$» a la lista y el [capítulo 8](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html) agrega «rango $n$» y «columnas independientes». El árbol de abajo es la versión práctica.

*Diagrama: **¿Tiene inversa?** Se reduce $A$ por filas y se cuentan los pivotes. Con $n$ pivotes, todas las condiciones del teorema valen; con menos, todas fallan a la vez: aparecen variables libres, $A\mathbf x=\mathbf 0$ tiene soluciones no triviales y algunos $\mathbf b$ no tienen solución.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#03-diagrama-7))

> **Laboratorio interactivo: Las condiciones equivalentes: mueve una entrada hasta que la matriz deja de ser invertible y mira caer a la vez el rango, la independencia de las columnas y la unicidad de la solución**
>
> La matriz de partida es $\begin{pmatrix}1&2&3\\4&5&6\\7&8&x\end{pmatrix}$ con $x$ en el valor que elijas (con $9$ es la singular de siempre). Mueve $x$, o elige otra entrada para mover. Una tabla de condiciones, con la forma reducida, los pivotes y el sistema $A\mathbf x=\mathbf b$ con $\mathbf b=(1,1,1)$ y con $\mathbf b=(1,0,0)$, se enciende o se apaga toda junta en el valor singular.
>
> Mueve el deslizador: cuando la matriz es invertible las siete condiciones se cumplen y cuando no lo es, fallan todas a la vez. La gráfica muestra por qué hay un solo valor malo: el determinante crece en línea recta con la entrada y cruza el cero una sola vez.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#03-lab-3

## Resolver Ax = b con la inversa, y por qué casi nunca conviene

Si $A$ es invertible, el teorema da la solución de $A\mathbf x=\mathbf b$ en una línea: $\mathbf x=A^{-1}\mathbf b$. Con el sistema de referencia,

$$
\mathbf x=\tfrac17\begin{pmatrix}-1&3&2\\3&-2&1\\5&-1&-3\end{pmatrix}\begin{pmatrix}6\\3\\2\end{pmatrix}=\tfrac17\begin{pmatrix}7\\14\\21\end{pmatrix}=\begin{pmatrix}1\\2\\3\end{pmatrix}.
$$

La fórmula es hermosa y sirve para escribir teoremas. Para calcular, casi nunca conviene, por tres razones.

1. **Cuesta más.** Resolver por eliminación gaussiana con sustitución hacia atrás hace unas $\tfrac13n^3$ multiplicaciones (y otras tantas sumas: en total, las $\tfrac23n^3$ operaciones del [capítulo 1](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html)). Calcular $A^{-1}$ por Gauss-Jordan hace entre $n^3$ y $\tfrac32n^3$ (según cuánto se aproveche la estructura de la identidad), y todavía falta multiplicar $A^{-1}\mathbf b$, otras $n^2$. Es de tres a cuatro veces y media más trabajo para la misma respuesta.
2. **Es menos exacta.** Cada operación de computadora redondea; la inversa acumula más errores que la eliminación y, además, destruye estructura: la inversa de una matriz con casi todos sus ceros suele ser densa y enorme. Cuando una matriz está cerca de ser singular, la inversa magnifica los errores: eso es lo que mide el **número de condición** (*condition number*) de la matriz, el factor máximo por el que un error en los datos se amplifica en la solución, tema de [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).
3. **No hace falta.** Casi siempre se necesita $A^{-1}\mathbf b$ y no $A^{-1}$: es mejor resolver el sistema directamente.

*Diagrama: **Resolver o invertir, con $n=100$.** Multiplicaciones y divisiones de una eliminación con sustitución, frente a invertir con un Gauss-Jordan sencillo y luego multiplicar $A^{-1}\mathbf b$. El valor exacto de cada barra sale de contar las operaciones del algoritmo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#03-diagrama-8))

La inversa sí es útil cuando la matriz es de $2\times2$ o $3\times3$ y se quiere una fórmula, cuando se necesita de verdad toda la inversa (algunas fórmulas estadísticas con matrices de covarianza) o cuando se quiere razonar en símbolos. Y si hay que resolver muchos sistemas con la misma $A$ y distintos $\mathbf b$, hay algo mejor que invertir: factorizar una vez.

> **Laboratorio interactivo: Inversa o eliminación: resuelve Ax = b de las dos formas y compara el número de operaciones al crecer n**
>
> Elige el tamaño $n$ y mira el costo de cada camino en multiplicaciones y divisiones, con una gráfica y con una lectura. Para $n\le8$, la página genera un sistema, lo resuelve de las dos formas contando las operaciones y compara los resultados.
>
> Mueve n y compara las dos curvas. El botón genera un sistema con entradas enteras, lo resuelve de las dos formas contando cada multiplicación y división que hace el programa, y compara resultados y cuentas con las fórmulas.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#03-lab-4

## La factorización LU (su uso numérico está en Análisis numérico)

Al hacer la eliminación hacia adelante, los multiplicadores se usan una vez y se tiran. Guardados, resultan ser la mitad de una factorización.

**Definición 3.8** (factorización LU). Una **factorización LU** (*LU decomposition*, de *lower* y *upper*, inferior y superior) de $A\in M_n(\mathbb K)$ es una igualdad $A=LU$ con $L$ triangular inferior con unos en la diagonal y $U$ triangular superior (la escalonada que deja la eliminación).

**Teorema 3.9** (LU por eliminación). Si la eliminación gaussiana de $A$ se puede hacer sin intercambios de fila (todos los pivotes salen distintos de cero), entonces $A=LU$, donde $U$ es la matriz escalonada obtenida y $L$ tiene en la posición $(i,j)$, para $i>j$, el multiplicador $\ell_{ij}$ usado para anular la entrada $(i,j)$ (la operación $F_i\to F_i-\ell_{ij}F_j$).

La idea es ver la eliminación como producto de elementales $T_{ij}(-\ell_{ij})$ y despejar $A$: las inversas son $T_{ij}(\ell_{ij})$ y, al multiplicarlas en el orden correcto, los multiplicadores caen cada uno en su lugar sin mezclarse.

**Demostración · [Teorema 3.9](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#c03-lu-existe).** Para $n=3$ (el caso general es el mismo cálculo, columna por columna), la eliminación es $T_{32}(-\ell_{32})\,T_{31}(-\ell_{31})\,T_{21}(-\ell_{21})\,A=U$. Despejando con [Proposición 3.4](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#c03-propiedades), $A=T_{21}(\ell_{21})\,T_{31}(\ell_{31})\,T_{32}(\ell_{32})\,U$. El producto de los tres primeros factores es

$$
\begin{pmatrix}1&0&0\\\ell_{21}&1&0\\0&0&1\end{pmatrix}\begin{pmatrix}1&0&0\\0&1&0\\\ell_{31}&0&1\end{pmatrix}\begin{pmatrix}1&0&0\\0&1&0\\0&\ell_{32}&1\end{pmatrix}=\begin{pmatrix}1&0&0\\\ell_{21}&1&0\\\ell_{31}&\ell_{32}&1\end{pmatrix}=L,
$$

porque multiplicar por la derecha por $T_{32}(\ell_{32})$ suma $\ell_{32}$ veces la columna 3 a la columna 2, y la columna 3 del producto anterior es $(0,0,1)$. $\blacksquare$

∎

Con el sistema de referencia, $\ell_{21}=2$, $\ell_{31}=1$ y, después del primer paso, $\ell_{32}=\frac{1}{-3}=-\tfrac13$, y queda

$$
A_0=\underbrace{\begin{pmatrix}1&0&0\\2&1&0\\1&-\tfrac13&1\end{pmatrix}}_{L}\underbrace{\begin{pmatrix}1&1&1\\0&-3&-1\\0&0&-\tfrac73\end{pmatrix}}_{U}.
$$

La diagonal de $U$ multiplica $1\cdot(-3)\cdot(-\tfrac73)=7$, el determinante de $A_0$ (el capítulo 4 explica por qué).

*Diagrama: **$A_0=LU$ y cómo se usa.** A la izquierda, de dónde sale cada entrada de $L$ (los multiplicadores, en rosa) y de $U$ (lo que queda de la eliminación, en azul). A la derecha, resolver $A\mathbf x=\mathbf b$ son dos sustituciones sencillas: $L\mathbf y=\mathbf b$ hacia adelante y $U\mathbf x=\mathbf y$ hacia atrás.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#03-diagrama-9))

¿Para qué sirve? $A\mathbf x=\mathbf b$ se parte en $L(U\mathbf x)=\mathbf b$: primero $L\mathbf y=\mathbf b$ (sustitución hacia adelante, *forward substitution*) y luego $U\mathbf x=\mathbf y$ (sustitución hacia atrás, la del [capítulo 1](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html)), dos sistemas triangulares de unas $\tfrac12n^2$ multiplicaciones cada uno. Con $\mathbf b_0=(6,3,2)$: $y_1=6$, $y_2=3-2\cdot6=-9$, $y_3=2-6-(-\tfrac13)(-9)=-7$; y luego $-\tfrac73x_3=-7$ da $x_3=3$, $-3x_2-3=-9$ da $x_2=2$ y $x_1=6-2-3=1$. La factorización, que cuesta $\tfrac13n^3$, se hace una vez, y cada nuevo $\mathbf b$ cuesta apenas unas $n^2$ multiplicaciones. Si en algún paso aparece un pivote cero, hay que intercambiar filas y la factorización es $PA=LU$ con $P$ una **matriz de permutación** (*permutation matrix*: un producto de matrices $P_{ij}$). Las bibliotecas intercambian filas aunque ningún pivote sea cero: eligen como pivote el mayor de la columna, el pivoteo parcial del [capítulo 1](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html), para mantener los multiplicadores pequeños, y por eso su $L$ y su $U$ no son las de la mano.

*Diagrama: **LU y las dos sustituciones.** Cómo leerla: cada columna punteada es un participante (la matriz $A$, los factores $L$ y $U$ y los vectores $\mathbf b$, $\mathbf y$, $\mathbf x$) y el tiempo baja. Los pasos 1 y 2 se hacen una sola vez: la eliminación manda sus multiplicadores a $L$ y lo que queda a $U$. Los pasos 3 y 4 se repiten con cada $\mathbf b$: hacia adelante ($L\mathbf y=\mathbf b$) y hacia atrás ($U\mathbf x=\mathbf y$). Los números son los de $A_0$ y $\mathbf b_0=(6,3,2)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#03-diagrama-10))

> **Laboratorio interactivo: LU paso a paso: mira la eliminación guardar sus multiplicadores bajo la diagonal hasta formar L**
>
> Escribe una matriz de $3\times3$ o $4\times4$ (por defecto, $A_0$) y avanza paso a paso. En cada paso se elige un pivote, se calculan los multiplicadores y se guardan en el lugar de los ceros que acaban de aparecer. Al final se separan $L$ y $U$ y se comprueba $LU=A$. Si el pivote es cero, la página avisa que haría falta un intercambio.
>
> Cada clic anula una entrada bajo un pivote: se calcula el multiplicador, se hace la operación de fila y el multiplicador se guarda en el lugar del cero. El pivote actual lleva un recuadro naranja.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#03-lab-5

### Práctica (en la terminal): Factorizar con SciPy y reconstruir A con P·L·U

Vas a factorizar $A_0$ de tres maneras: a mano, con SymPy (aritmética exacta, sin intercambios) y con `scipy.linalg.lu` (con pivoteo), y a resolver $A\mathbf x=\mathbf b$ con la factorización y con la inversa. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-lineal`: si ya hiciste la práctica del capítulo 1, entra a ella y activa el entorno; si no, crea la carpeta y el entorno con los comandos del capítulo 1.

```
# Windows
cd $HOME\algebra-lineal
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal
source .venv/bin/activate
```

1. Guarda este programa como `lu.py` dentro de `algebra-lineal`.

```
"""Factorización LU del sistema de referencia, de tres maneras.

Uso: python lu.py
"""
import numpy as np
import sympy as sp
from scipy.linalg import lu, lu_factor, lu_solve

np.set_printoptions(precision=3, suppress=True)

A = sp.Matrix([[1, 1, 1], [2, -1, 1], [1, 2, -1]])
b = sp.Matrix([6, 3, 2])

def lu_a_mano(M):
    """Eliminación sin intercambios: devuelve L (con los multiplicadores) y U."""
    n = M.shape[0]
    U = M.copy()
    L = sp.eye(n)
    for j in range(n - 1):
        for i in range(j + 1, n):
            L[i, j] = U[i, j] / U[j, j]       # el multiplicador
            U[i, :] = U[i, :] - L[i, j] * U[j, :]
    return L, U

L, U = lu_a_mano(A)
print("L a mano =", L.tolist())
print("U a mano =", U.tolist())
print("¿L U = A?", L * U == A)
Ls, Us, perm = A.LUdecomposition()
print("SymPy da lo mismo:", Ls == L and Us == U, "| intercambios:", perm)
print("det A = producto de la diagonal de U =", U[0, 0] * U[1, 1] * U[2, 2])

# SciPy trabaja con decimales y con intercambio de filas
An = np.array(A.tolist(), dtype=float)
bn = np.array(b.T.tolist()[0], dtype=float)
P, Ln, Un = lu(An)
print("\nP =\n", P, "\nL =\n", Ln, "\nU =\n", Un)
print("¿P L U = A?", np.allclose(P @ Ln @ Un, An))

# Resolver con la factorización y comparar con la inversa
x_lu = lu_solve(lu_factor(An), bn)
x_inv = np.linalg.inv(An) @ bn
print("\nx con LU      =", x_lu)
print("x con inversa =", x_inv)
print("x con solve   =", np.linalg.solve(An, bn))
```

2. Córrelo:

```
# Windows
python lu.py

# macOS y Linux
python3 lu.py
```

En esta máquina, la salida fue:

```
L a mano = [[1, 0, 0], [2, 1, 0], [1, -1/3, 1]]
U a mano = [[1, 1, 1], [0, -3, -1], [0, 0, -7/3]]
¿L U = A? True
SymPy da lo mismo: True | intercambios: []
det A = producto de la diagonal de U = 7

P =
 [[0. 0. 1.]
 [1. 0. 0.]
 [0. 1. 0.]]
L =
 [[1.  0.  0. ]
 [0.5 1.  0. ]
 [0.5 0.6 1. ]]
U =
 [[ 2.  -1.   1. ]
 [ 0.   2.5 -1.5]
 [ 0.   0.   1.4]]
¿P L U = A? True

x con LU      = [1. 2. 3.]
x con inversa = [1. 2. 3.]
x con solve   = [1. 2. 3.]
```

**Qué observar:** el $L$ de la mano guarda los multiplicadores de la eliminación ($2$, $1$ y $-\tfrac13$, los que se calcularon arriba) y $U$ es la escalonada, con diagonal de producto $7$. SciPy da otro $L$ y otro $U$ porque su $P$ no es la identidad: elige como pivote el valor más grande de cada columna (el $2$ de la fila 2, no el $1$ de la fila 1), y por eso sus multiplicadores son $\tfrac12$, $\tfrac12$ y $\tfrac35$, todos de tamaño menor que 1. Las dos factorizaciones son correctas: $P\,L\,U$ reconstruye $A_0$ y las tres formas de resolver dan $(1,2,3)$.

## Matrices ortogonales en una primera mirada

Hay matrices cuya inversa no cuesta nada. Son las que conservan longitudes y ángulos, como las rotaciones y las reflexiones del plano.

**Definición 3.10** (matriz ortogonal). Una matriz cuadrada real $Q$ es **ortogonal** (*orthogonal*) si $Q^{\mathsf T}Q=I$.

**Proposición 3.11** (propiedades de las ortogonales). Si $Q$ es ortogonal de $n\times n$:

1. $Q$ es invertible y $Q^{-1}=Q^{\mathsf T}$; también $QQ^{\mathsf T}=I$;
2. las columnas de $Q$ tienen longitud 1 y son perpendiculares dos a dos, y recíprocamente;
3. $Q$ conserva el producto escalar, y con él longitudes y ángulos: $(Q\mathbf x)\cdot(Q\mathbf y)=\mathbf x\cdot\mathbf y$;
4. el producto de ortogonales y la inversa de una ortogonal son ortogonales.

**Demostración · [Proposición 3.11](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#c03-ortogonal-prop).** (1) $Q^{\mathsf T}Q=I$ y el [Corolario 3.7](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#c03-unilateral) dan $QQ^{\mathsf T}=I$ y $Q^{-1}=Q^{\mathsf T}$. (2) La entrada $(i,j)$ de $Q^{\mathsf T}Q$ es $\mathbf q_i\cdot\mathbf q_j$, el producto escalar de las columnas $i$ y $j$: es $1$ si $i=j$ y $0$ si no, que es lo que dice la propiedad. (3) $(Q\mathbf x)\cdot(Q\mathbf y)=(Q\mathbf x)^{\mathsf T}Q\mathbf y=\mathbf x^{\mathsf T}Q^{\mathsf T}Q\mathbf y=\mathbf x^{\mathsf T}\mathbf y$. (4) $(Q_1Q_2)^{\mathsf T}(Q_1Q_2)=Q_2^{\mathsf T}(Q_1^{\mathsf T}Q_1)Q_2=I$; y $(Q^{-1})^{\mathsf T}Q^{-1}=QQ^{\mathsf T}=I$. $\blacksquare$

∎

Las rotaciones $R_\theta=\begin{pmatrix}\cos\theta&-\operatorname{sen}\theta\\\operatorname{sen}\theta&\cos\theta\end{pmatrix}$ y las reflexiones del [capítulo 8 de Geometría](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html) son ortogonales, y también cualquier matriz de permutación, como $P_{12}$. La inversa de $R_\theta$ es $R_\theta^{\mathsf T}=R_{-\theta}$: girar al revés. No lo son la cizalla (sus columnas no son perpendiculares) ni $D_1(2)$ (la primera columna mide 2). El nombre es engañoso: se pide que las columnas sean ortogonales **y** de longitud 1. Para resolver $Q\mathbf x=\mathbf b$ basta $\mathbf x=Q^{\mathsf T}\mathbf b$ (solo $n^2$ multiplicaciones, y sin amplificar errores), por eso los algoritmos numéricos buscan factorizaciones con factores ortogonales (la factorización $QR$, *QR decomposition*, en la que $A=QR$ con $Q$ ortogonal y $R$ triangular superior, y la descomposición en valores singulares (SVD, *singular value decomposition*) están en [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/temario.html)). El caso complejo se llama **unitario** (*unitary*) y se estudia allá.

> **En la práctica.** **LAPACK, la factorización detrás de todo.** Cuando en NumPy escribes `np.linalg.solve(A, b)`, la biblioteca llama a una rutina de LAPACK (`gesv`), que hace justo lo de esta sección: una factorización LU con intercambio de filas y dos sustituciones triangulares. LAPACK (*Linear Algebra PACKage*, paquete de álgebra lineal) es una biblioteca de álgebra lineal numérica publicada por primera vez en 1992 y escrita en Fortran, que viene optimizada en SciPy, MATLAB, R y Julia. Por eso la inversa explícita casi no se usa en programas serios: `solve` factoriza, no invierte. Y la factorización guardada permite resolver miles de sistemas con la misma matriz (una simulación que avanza en el tiempo, un ajuste repetido) pagando solo las sustituciones.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Escribe la matriz elemental $T_{31}(-2)$ de $3\times3$ y calcula $T_{31}(-2)A_0$. ¿Qué operación hizo?

**Pista.** $T_{31}(-2)$ es la identidad con $-2$ en la posición $(3,1)$.

**Solución.** $T_{31}(-2)=\begin{pmatrix}1&0&0\\0&1&0\\-2&0&1\end{pmatrix}$ y $T_{31}(-2)A_0=\begin{pmatrix}1&1&1\\2&-1&1\\-1&0&-3\end{pmatrix}$: la operación $F_3\to F_3-2F_1$ (la fila 3 era $(1,2,-1)$ y pasó a $(1,2,-1)-2(1,1,1)=(-1,0,-3)$).

**Ejercicio 3.2** ★☆☆. Halla la inversa de $A=\begin{pmatrix}2&1\\5&3\end{pmatrix}$ con la fórmula de $2\times2$ y con el método $[A\mid I]$.

**Pista.** Con la fórmula, $ad-bc=6-5$. Con $[A\mid I]$, empieza con $F_1\to\tfrac12F_1$.

**Solución.** $ad-bc=1$ y $A^{-1}=\begin{pmatrix}3&-1\\-5&2\end{pmatrix}$. Con el método: $F_1\to\tfrac12F_1$, $F_2\to F_2-5F_1$, $F_2\to2F_2$, $F_1\to F_1-\tfrac12F_2$ lleva $[A\mid I]$ a $[I\mid A^{-1}]$ con el mismo resultado. Se comprueba: $AA^{-1}=\begin{pmatrix}6-5&-2+2\\15-15&-5+6\end{pmatrix}=I$.

**Ejercicio 3.3** ★★☆. Escribe $A=\begin{pmatrix}1&2\\3&7\end{pmatrix}$ como producto de dos matrices elementales.

**Pista.** Lleva $A$ a $I$ con dos operaciones, escribe cada una como elemental y despeja $A$ con inversas.

**Solución.** $F_2\to F_2-3F_1$ y luego $F_1\to F_1-2F_2$ llevan $A$ a $I$: $T_{12}(-2)\,T_{21}(-3)\,A=I$. Entonces $A=T_{21}(3)\,T_{12}(2)=\begin{pmatrix}1&0\\3&1\end{pmatrix}\begin{pmatrix}1&2\\0&1\end{pmatrix}$, y el producto es $\begin{pmatrix}1&2\\3&7\end{pmatrix}$.

**Ejercicio 3.4** ★★☆. Para $A_k=\begin{pmatrix}1&1&1\\1&2&3\\1&3&k\end{pmatrix}$, ¿para qué valores de $k$ es invertible? Para $k=5$, da una solución no trivial de $A_5\mathbf x=\mathbf 0$.

**Pista.** Reduce por filas y mira si aparece pivote en la tercera columna.

**Solución.** $F_2\to F_2-F_1$ y $F_3\to F_3-F_1$ dan filas $(0,1,2)$ y $(0,2,k-1)$; luego $F_3\to F_3-2F_2$ da $(0,0,k-5)$. Hay tres pivotes si y solo si $k\neq5$: $A_k$ es invertible para todo $k\neq5$. Con $k=5$ la tercera columna es libre y $\mathbf x=(1,-2,1)$ cumple $A_5\mathbf x=\mathbf 0$ (columna 1 $-\,2\cdot$ columna 2 $+$ columna 3 $=\mathbf 0$).

**Ejercicio 3.5** ★★☆. Comprueba que $Q=\begin{pmatrix}\tfrac35&\tfrac45\\-\tfrac45&\tfrac35\end{pmatrix}$ es ortogonal, da $Q^{-1}$ y resuelve $Q\mathbf x=(1,2)$.

**Pista.** Multiplica $Q^{\mathsf T}Q$, o mira si las columnas son unitarias y perpendiculares.

**Solución.** Columnas: $\bigl(\tfrac35,-\tfrac45\bigr)$ y $\bigl(\tfrac45,\tfrac35\bigr)$; $\tfrac9{25}+\tfrac{16}{25}=1$ y el producto escalar es $\tfrac{12}{25}-\tfrac{12}{25}=0$. Luego $Q^{-1}=Q^{\mathsf T}=\begin{pmatrix}\tfrac35&-\tfrac45\\\tfrac45&\tfrac35\end{pmatrix}$ y $\mathbf x=Q^{\mathsf T}(1,2)=\bigl(\tfrac35-\tfrac85,\ \tfrac45+\tfrac65\bigr)=(-1,2)$.

**Ejercicio 3.6** ★★★. Si $A\in M_n(\mathbb K)$ cumple $A^2=O$, demuestra que $I-A$ es invertible y halla su inversa.

**Pista.** Prueba con $I+A$ y multiplica.

**Solución.** $(I-A)(I+A)=I-A^2=I$, y por el [Corolario 3.7](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#c03-unilateral) $I-A$ es invertible con $(I-A)^{-1}=I+A$. Ejemplo: $A=\begin{pmatrix}0&1\\0&0\end{pmatrix}$ cumple $A^2=O$ y $\begin{pmatrix}1&-1\\0&1\end{pmatrix}^{-1}=\begin{pmatrix}1&1\\0&1\end{pmatrix}$.

**Ejercicio 3.7** ★★★. Sean $A,B\in M_n(\mathbb K)$ con $AB$ invertible. Demuestra que $A$ y $B$ son invertibles. ¿Es cierto sin la hipótesis de que sean cuadradas?

**Pista.** Sea $C=(AB)^{-1}$. Agrupa $A(BC)=I$ y $(CA)B=I$ y usa el [Corolario 3.7](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#c03-unilateral).

**Solución.** $A(BC)=I$, así que $A$ es invertible por el [Corolario 3.7](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html#c03-unilateral) (con $B$ allí reemplazada por $BC$). Entonces $B=A^{-1}(AB)$ es producto de invertibles y es invertible. Sin cuadradas es falso: $A=\begin{pmatrix}1&0\end{pmatrix}$ y $B=\begin{pmatrix}1\\0\end{pmatrix}$ dan $AB=(1)$, invertible, pero $B$ y $A$ ni siquiera son cuadradas.

**Ejercicio 3.8** ★★★. Factoriza $B=\begin{pmatrix}2&1&1\\4&3&3\\8&7&9\end{pmatrix}$ como $LU$ sin intercambios y resuelve $B\mathbf x=(4,10,24)$ con las dos sustituciones.

**Pista.** Los multiplicadores son $\ell_{21}=2$, $\ell_{31}=4$ y, tras el primer paso, $\ell_{32}$ es el cociente de las entradas $(3,2)$ y $(2,2)$.

**Solución.** $L=\begin{pmatrix}1&0&0\\2&1&0\\4&3&1\end{pmatrix}$ y $U=\begin{pmatrix}2&1&1\\0&1&1\\0&0&2\end{pmatrix}$. De $L\mathbf y=(4,10,24)$: $\mathbf y=(4,2,2)$. De $U\mathbf x=\mathbf y$: $x_3=1$, $x_2=2-1=1$, $2x_1=4-1-1$, así que $x_1=1$. Solución: $(1,1,1)$.

## Con la IA

### Prompt para la IA: Revisar mi inversa

```
Te paso una matriz de $3\times3$ y la inversa que obtuve con Gauss-Jordan. No me des la inversa: dime en qué paso, si lo hay, se rompió el método (por ejemplo, un intercambio de filas mal registrado en la mitad derecha), y comprueba mi resultado multiplicando $AA^{-1}$.
```

### Prompt para la IA: Explícame el teorema de la matriz invertible

```
Dame tres matrices de $3\times3$, una invertible y dos singulares (una con una fila de ceros y otra con una columna combinación de las otras). Para cada una, dime cuáles de las seis condiciones del teorema puedo comprobar a ojo, y qué sistema $A\mathbf x=\mathbf b$ no tiene solución cuando falla.
```

## La idea clave

Cada operación de fila es multiplicar por una matriz elemental, y eso convierte el método de Gauss en álgebra: la inversa es lo que acumulan las operaciones que llevan $A$ a $I$, y por eso $[A\mid I]\to[I\mid A^{-1}]$. Una matriz es invertible si y solo si Gauss-Jordan la lleva a la identidad, y entonces valen a la vez que tiene $n$ pivotes, que $A\mathbf x=\mathbf 0$ solo tiene la solución trivial y que $A\mathbf x=\mathbf b$ tiene solución única para todo $\mathbf b$. En la práctica no se invierte, se factoriza: $A=LU$ guarda los multiplicadores de la eliminación.

## Pruébate

### Pruébate

- **¿Qué matriz multiplica a $A$ para hacer $F_2\to F_2+5F_3$?**
  Respuesta: $T_{23}(5)$, la identidad con un $5$ en la posición $(2,3)$, multiplicada por la izquierda.
- **Si $A$ y $B$ son invertibles, ¿cuál es $(AB)^{-1}$?**
  Respuesta: $B^{-1}A^{-1}$, con el orden invertido.
- **Al reducir $[A\mid I]$ aparece una fila de ceros a la izquierda. ¿Qué se concluye?**
  Respuesta: Falta un pivote: $A$ no es invertible.
- **Una matriz de $3\times3$ tiene dos pivotes. ¿Qué pasa con $A\mathbf x=\mathbf 0$ y con $A\mathbf x=\mathbf b$?**
  Respuesta: $A\mathbf x=\mathbf 0$ tiene soluciones no triviales (una variable libre), y algún $\mathbf b$ no tiene solución.
- **¿Por qué casi nunca se calcula $A^{-1}$ para resolver $A\mathbf x=\mathbf b$?**
  Respuesta: Cuesta de tres a cuatro veces y media más que la eliminación, acumula más errores y casi siempre solo se necesita $A^{-1}\mathbf b$.
- **¿Qué guarda $L$ en $A=LU$?**
  Respuesta: Los multiplicadores de la eliminación, bajo la diagonal, y unos en la diagonal.
- **¿Cuál es la inversa de una matriz ortogonal?**
  Respuesta: Su transpuesta.
- **¿Qué mide el número de condición de una matriz?**
  Respuesta: Cuánto puede amplificar la solución un error en los datos: con una matriz casi singular es enorme y la inversa magnifica los errores.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la factorización $QR$ y por qué se prefiere a la $LU$ cuando importa la estabilidad numérica?
   Pista: busca «QR decomposition least squares stability».
2. ¿Qué es la factorización de Cholesky y por qué es la mitad de costosa que LU para ciertas matrices?
   Pista: busca «Cholesky decomposition symmetric positive definite».
3. ¿Qué es la pseudoinversa de Moore-Penrose y qué sustituye cuando la matriz no es invertible o ni siquiera cuadrada?
   Pista: busca «Moore-Penrose pseudoinverse».
4. ¿Cuándo existe la factorización $PA=LU$ y por qué la inversa de una matriz de permutación es su transpuesta?
   Pista: busca «permutation matrix inverse transpose LU».
5. ¿Se puede invertir una matriz en menos de $n^3$ operaciones?
   Pista: busca «Strassen algorithm matrix inversion complexity».

## Para saber más

### Para saber más

- [Invertible matrix](https://en.wikipedia.org/wiki/Invertible_matrix) · el teorema de la matriz invertible y los métodos para calcular la inversa, en inglés
- [Elementary matrix](https://en.wikipedia.org/wiki/Elementary_matrix) · las matrices elementales y su relación con Gauss-Jordan, en inglés
- [LU decomposition](https://en.wikipedia.org/wiki/LU_decomposition) · la factorización LU, el pivoteo y sus usos, en inglés
- [Inverse matrices, de 3Blue1Brown](https://www.3blue1brown.com/lessons/inverse-matrices) · la inversa como la transformación que deshace, con animaciones, en inglés
- [numpy.linalg.solve](https://numpy.org/doc/stable/reference/generated/numpy.linalg.solve.html) · resolver un sistema sin invertir, en inglés
- [scipy.linalg.lu](https://docs.scipy.org/doc/scipy/reference/generated/scipy.linalg.lu.html) · la factorización con pivoteo que usa la práctica, en inglés
- [LAPACK](https://www.netlib.org/lapack/) · la biblioteca de álgebra lineal numérica que hay debajo, en inglés
