---
titulo: "Sistemas de ecuaciones lineales y eliminación de Gauss"
curso: "Álgebra lineal"
posicion: "Capítulo 01 de 12"
url: https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Sistemas de ecuaciones lineales y eliminación de Gauss

*Dos cafés y un pan cuestan 5; un café y un pan, 3. ¿Cuánto vale cada cosa? Es un sistema de ecuaciones lineales, y casi todo lo que sigue en el curso nace de resolverlos bien. Cada ecuación es una recta o un plano, y resolver el sistema es preguntar dónde se cruzan: en un punto, en una recta o en ningún lado. La eliminación de Gauss lo contesta siempre con tres gestos sobre las filas de una tabla, y la forma que deja a la vista cuenta cuántas soluciones hay y cómo se describen todas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Una, ninguna o infinitas soluciones: la vista geométrica

> **Imagínalo así.** **Dos pistas, un precio.** En la cafetería pagaste 5 por 2 cafés y 1 pan, y tu amiga pagó 3 por 1 café y 1 pan. Cada cuenta es una pista por separado y deja muchas posibilidades (un café a 1 y un pan a 3, o un café a 2 y un pan a 1, o…); juntas dejan una sola: café a 2 y pan a 1. Resolver un sistema es buscar lo que cumple todas las pistas a la vez.

Con $x$ el precio del café y $y$ el del pan, las dos pistas son $2x+y=5$ y $x+y=3$. Cada una es una recta en el plano, y los precios buscados son el punto donde las rectas se cortan, $(2,1)$. Esa imagen sirve para todo el capítulo. Pero las rectas no siempre se cortan en un único punto, y la definición general aclara de qué se habla.

**Definición 1.1** (sistema de ecuaciones lineales). Un **sistema lineal** (*system of linear equations*) de $m$ ecuaciones con $n$ incógnitas sobre $\mathbb K$ es una lista de ecuaciones

$$
\begin{aligned}
a_{11}x_1+a_{12}x_2+\cdots+a_{1n}x_n&=b_1\\
&\ \,\vdots\\
a_{m1}x_1+a_{m2}x_2+\cdots+a_{mn}x_n&=b_m
\end{aligned}\tag{1.1}
$$

con **coeficientes** $a_{ij}\in\mathbb K$ y términos independientes $b_i\in\mathbb K$. Una **solución** es un vector $\mathbf s=(s_1,\dots,s_n)\in\mathbb K^n$ que cumple las $m$ ecuaciones al sustituir $x_j=s_j$. El **conjunto solución** es el de todas las soluciones; si está vacío el sistema es **inconsistente** (*inconsistent*) y si no, **consistente** (*consistent*).

Aquí $\mathbb K$ es $\mathbb R$ o $\mathbb C$ (casi todos los ejemplos son reales). «Lineal» quiere decir que cada incógnita aparece sola y a la primera potencia: $xy=1$, $x^2+y=2$ o $\operatorname{sen}x=y$ no son ecuaciones lineales. En el curso los vectores van en negrita, $\mathbf u,\mathbf v,\mathbf x$, y los de $\mathbb K^n$ son columnas que en el texto se escriben en fila, con paréntesis. [Geometría](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html) escribe $\vec u$ para lo mismo.

Tres sistemas de dos ecuaciones con dos incógnitas muestran todo lo que puede pasar: $x+y=3$ junto con $x-y=1$ (las rectas se cortan en $(2,1)$); $x+y=3$ junto con $x+y=5$ (rectas paralelas: ninguna solución); y $x+y=3$ junto con $2x+2y=6$ (la misma recta dos veces: todos los puntos $(t,\,3-t)$ son solución).

*Diagrama: **Tres sistemas, tres figuras.** Cada ecuación de dos incógnitas es una recta. Izquierda: se cortan en un punto y la solución es única. Centro: son paralelas y no hay solución. Derecha: son la misma recta y hay infinitas soluciones, una por cada punto de la recta.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#01-diagrama-1))

Más ecuaciones que incógnitas también se vale. Las tres rectas $x+y=3$, $x-y=1$ y $2x+y=5$ pasan todas por $(2,1)$: hay solución, y la tercera ecuación era redundante. Si la tercera fuera $2x+y=6$, cada par de rectas se cortaría en un punto, pero los tres puntos serían distintos y no habría solución común. Eso es lo habitual con datos medidos, y por eso existen los mínimos cuadrados (*least squares*) del [capítulo 8](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html), que buscan la mejor respuesta cuando no hay una exacta.

Nunca hay un caso intermedio, como «exactamente dos soluciones», y eso se puede demostrar sin resolver nada.

**Teorema 1.2** (ninguna, una o infinitas). Un sistema lineal sobre $\mathbb R$ (o sobre $\mathbb C$) tiene ninguna solución, exactamente una o infinitas.

La idea: si hay dos soluciones distintas, toda la recta que pasa por ellas es solución.

**Demostración · [Teorema 1.2](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#c01-tres-casos).** Supón que $\mathbf s\neq\mathbf t$ son soluciones y sea $\lambda$ un número cualquiera. Para el punto $\mathbf p=\mathbf s+\lambda(\mathbf t-\mathbf s)=(1-\lambda)\mathbf s+\lambda\mathbf t$ y cada ecuación $a_{i1}x_1+\cdots+a_{in}x_n=b_i$, el lado izquierdo en $\mathbf p$ vale $(1-\lambda)\,b_i+\lambda\,b_i=b_i$, porque es combinación del valor en $\mathbf s$ y del valor en $\mathbf t$. Entonces $\mathbf p$ es solución para todo $\lambda$, y valores distintos de $\lambda$ dan puntos distintos porque $\mathbf t-\mathbf s\neq\mathbf 0$. Hay infinitas. $\blacksquare$

∎

En el espacio, cada ecuación con una incógnita más es un plano, y las soluciones son lo que tienen en común los planos. El sistema de referencia que usarán varios capítulos es

$$
\begin{aligned}x+y+z&=6\\2x-y+z&=3\\x+2y-z&=2\end{aligned}
\qquad\text{con}\qquad
A_0=\begin{pmatrix}1&1&1\\2&-1&1\\1&2&-1\end{pmatrix},\quad \mathbf b_0=\begin{pmatrix}6\\3\\2\end{pmatrix}.\tag{1.2}
$$

$A_0$ es la **matriz de coeficientes** y $[A_0\mid\mathbf b_0]$ la **matriz aumentada** (*augmented matrix*), la tabla de todos los números del sistema con una línea vertical antes de los términos independientes. Tres planos en posición general se cortan en un punto, aquí $(1,2,3)$, pero también pueden cortarse en una recta (como las hojas de un libro abierto), formar un prisma sin punto común, o ser paralelos.

*Diagrama: **Tres planos en el espacio.** De izquierda a derecha: un punto común (solución única), una recta común (infinitas soluciones, el «libro abierto»), un prisma triangular (los planos se cortan de a dos pero no hay punto común: ninguna solución) y dos planos paralelos (ninguna solución).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#01-diagrama-2))

> **Laboratorio interactivo: Planos que se cruzan: mueve los coeficientes de tres ecuaciones y mira si los planos se cortan en un punto, una recta o en ningún lado**
>
> Escribe los doce números de la matriz aumentada de un sistema $3\times3$ (o elige un ejemplo) y mira los tres planos dentro del cubo. La lectura dice cuántas soluciones tiene el sistema y, si hay, cuáles son; arrastra en vacío o usa el deslizador para girar la vista. Busca un cambio de un solo coeficiente que convierta un punto en una recta, y otro que haga desaparecer la solución.
>
> Cambia los números de la matriz aumentada. Arrastra en vacío sobre el dibujo (o usa el deslizador) para girar la vista; un plano fuera del cubo no se ve.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#01-lab-1

## Sistemas equivalentes y operaciones elementales de fila

Para resolver un sistema se suele sumar una ecuación a otra para eliminar una incógnita. Funciona por una razón que conviene decir con precisión antes de usarla.

**Definición 1.3** (sistemas equivalentes). Dos sistemas lineales con las mismas incógnitas son **equivalentes** (*equivalent systems*) si tienen el mismo conjunto solución.

Las tres **operaciones elementales de fila** (*elementary row operations*) se escriben sobre las filas de la matriz aumentada, donde $F_i$ es la fila $i$:

- **intercambio**: $F_i\leftrightarrow F_j$;
- **escalamiento**: $F_i\to cF_i$ con $c\neq0$;
- **suma**: $F_i\to F_i+cF_j$ con $i\neq j$.

Son lo que se hace con las ecuaciones: cambiarlas de orden, multiplicar una por un número distinto de cero, y sumarle a una un múltiplo de otra. Cada gesto cambia la tabla, y el teorema dice que no cambia las soluciones.

*Diagrama: **De un sistema a su tabla.** El sistema de referencia y su matriz aumentada: cada fila es una ecuación, cada columna a la izquierda de la línea es una incógnita y la última columna son los términos independientes.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#01-diagrama-3))

**Teorema 1.4** (las operaciones elementales conservan las soluciones). Si un sistema se obtiene de otro con una sucesión de operaciones elementales de fila, los dos sistemas son equivalentes.

La idea: cada operación se puede deshacer con otra del mismo tipo, y lo que cumple el sistema viejo lo cumple el nuevo.

**Demostración · [Teorema 1.4](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#c01-equivalentes-op).** Basta con una operación. Sea $\mathbf s$ una solución del sistema original. El intercambio solo reordena las ecuaciones. En el escalamiento, la ecuación $i$ nueva es $c$ por la vieja, y $c\cdot(\text{lado izquierdo})=c\cdot b_i$ se cumple en $\mathbf s$. En la suma, la ecuación $i$ nueva es la vieja más $c$ veces la $j$; en $\mathbf s$ ambas se cumplen, así que se cumple su combinación. Entonces toda solución del original lo es del nuevo.

Falta la vuelta, y aquí aparece la condición $c\neq0$: el intercambio se deshace con el mismo intercambio, el escalamiento por $c$ con el escalamiento por $\tfrac1c$ y la suma de $cF_j$ con la suma de $-cF_j$. Como el original se obtiene del nuevo con operaciones del mismo tipo, por lo ya demostrado toda solución del nuevo lo es del original. $\blacksquare$

∎

*Diagrama: **Las tres operaciones y cómo se deshacen.** Cada una con un ejemplo sobre la matriz aumentada del sistema de referencia y su operación inversa. Multiplicar por $c=0$ está prohibido porque no se podría deshacer: la fila se perdería.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#01-diagrama-4))

Un ejemplo con el sistema de referencia. La operación $F_2\to F_2-2F_1$ cambia la segunda ecuación por $-3y-z=-9$, y el punto $(1,2,3)$ sigue cumpliéndola: $-6-3=-9$. El laboratorio siguiente deja probarlo con todas las operaciones.

> **Laboratorio interactivo: Operaciones de fila: aplica intercambios, escalamientos y sumas y llega tú a la forma escalonada reducida**
>
> Elige un sistema, una operación (intercambio, escalamiento o suma) y las filas y el número que intervienen. La tabla se actualiza con fracciones exactas, y la lectura comprueba que la solución conocida sigue cumpliendo todas las filas. Intenta llegar a una matriz con unos como pivotes y ceros en el resto de su columna; el botón de ayuda propone la siguiente operación.
>
> Aplica operaciones de fila (los recuadros rojos marcan los pivotes de la forma escalonada actual). Las filas que cambian se iluminan un instante. El número c puede ser una fracción.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#01-lab-2

## Eliminación de Gauss y forma escalonada

La eliminación de Gauss (*Gaussian elimination*) usa las operaciones para ir anulando las entradas que quedan debajo de cada incógnita principal, de izquierda a derecha, hasta que queda una escalera.

**Definición 1.5** (forma escalonada y pivote). Una matriz está en **forma escalonada** (*row echelon form*) si las filas de ceros están al final y la primera entrada no nula de cada fila (su **pivote**, *pivot*) queda más a la derecha que el pivote de la fila de arriba. Una **columna pivote** es la que contiene un pivote.

*Diagrama: **El algoritmo de Gauss.** Se recorre la matriz columna por columna: se busca un pivote no nulo en la columna a partir de la fila actual, se lleva a esa fila con un intercambio, se anulan las entradas de abajo con sumas y se pasa a la fila y la columna siguientes. Termina cuando se acaban las filas o las columnas.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#01-diagrama-5))

El sistema de referencia, paso a paso. Con $F_2\to F_2-2F_1$ y $F_3\to F_3-F_1$ se anula la primera columna debajo del 1, y con $F_3\to F_3+\tfrac13F_2$ la segunda debajo del $-3$:

$$
\left(\begin{array}{ccc|c}1&1&1&6\\2&-1&1&3\\1&2&-1&2\end{array}\right)\to
\left(\begin{array}{ccc|c}1&1&1&6\\0&-3&-1&-9\\0&1&-2&-4\end{array}\right)\to
\left(\begin{array}{ccc|c}1&1&1&6\\0&-3&-1&-9\\0&0&-\tfrac73&-7\end{array}\right).\tag{1.3}
$$

Ahora se lee de abajo hacia arriba, por sustitución hacia atrás (*back substitution*): $-\tfrac73z=-7$ da $z=3$; $-3y-3=-9$ da $y=2$; $x+2+3=6$ da $x=1$. Los multiplicadores que se usaron, $2$, $1$ y $-\tfrac13$, y la matriz triangular final guardan toda la historia; el [capítulo 3](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html) los convierte en la factorización LU (*LU decomposition*: una matriz triangular inferior, *lower*, por una superior, *upper*).

*Diagrama: **Gauss sobre el sistema de referencia.** Las tres matrices aumentadas del paso a paso, cada una con la operación que lleva de una a la siguiente, los pivotes marcados y, debajo, la sustitución hacia atrás que da $z=3$, $y=2$, $x=1$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#01-diagrama-6))

**Teorema 1.6** (Gauss). Toda matriz se puede llevar a una forma escalonada con operaciones elementales de fila.

**Demostración · [Teorema 1.6](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#c01-gauss).** Por inducción sobre el número de columnas. Si la matriz es nula o no tiene columnas ya está escalonada. Si no, sea $c$ la primera columna con una entrada no nula; con un intercambio se lleva esa entrada a la primera fila, y con sumas $F_i\to F_i-\tfrac{a_{ic}}{a_{1c}}F_1$ se anulan las de abajo en esa columna. Las columnas anteriores a $c$ son nulas y siguen así. Queda un pivote en la primera fila y ceros debajo; se repite el argumento con la matriz que resulta de borrar la primera fila y las primeras $c$ columnas, que tiene menos columnas. Ningún pivote de la parte de abajo queda a la izquierda del de arriba. $\blacksquare$

∎

Cuando el candidato a pivote es cero hay que buscar otro. Con $\left(\begin{array}{ccc|c}0&2&1&4\\1&1&1&3\\2&0&1&1\end{array}\right)$ el $0$ de la esquina no sirve, pero la fila 2 tiene un $1$ en esa columna: el intercambio $F_1\leftrightarrow F_2$ lo sube y el algoritmo sigue. Si toda la columna, de la fila actual hacia abajo, es cero, no hay pivote en ella y se pasa a la columna siguiente sin cambiar de fila: esa incógnita quedará libre, como se verá en la sección 5. En ningún caso hay que escoger una fila entera de ceros como pivote.

Si una de las filas queda $\left(0\ \cdots\ 0\mid k\right)$ con $k\neq0$, la ecuación que representa, $0=k$, es imposible, y el sistema no tiene solución. Con las entradas reales y una computadora la elección del pivote importa: dividir entre un número casi cero amplifica los errores de redondeo, y por eso los programas eligen en cada columna el de mayor valor absoluto, el llamado **pivoteo parcial** (*partial pivoting*). La eliminación de una matriz $n\times n$ cuesta del orden de $\tfrac23n^3$ operaciones aritméticas, contando sumas y productos (*flops*, de *floating-point operations*, operaciones de punto flotante): unas $\tfrac13n^3$ multiplicaciones y otras tantas sumas.

> **Laboratorio interactivo: Eliminación con los planos a la vista: sigue Gauss sobre un sistema 3×3 y mira cómo cada ecuación cambia de plano sin mover la intersección**
>
> Avanza paso a paso por la eliminación (y, después, por la vuelta que lleva a la forma reducida). Cada operación reemplaza un plano por otro, pero todos siguen pasando por la solución: el punto verde no se mueve. Los planos del paso anterior quedan en guiones. Prueba el sistema con una recta de soluciones: lo que queda fijo es la recta.
>
> Cada paso cambia una fila, es decir, cambia un plano, pero la solución (verde) sigue en todos. Arrastra en vacío sobre el dibujo para girar la vista.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#01-lab-3

## Gauss-Jordan y la forma escalonada reducida

Después de la escalera se puede seguir: poner unos en los pivotes y ceros también arriba. Así la solución se lee sin sustituir.

**Definición 1.7** (forma escalonada reducida). Una matriz está en **forma escalonada reducida** (*reduced row echelon form*, RREF) si es escalonada, todos sus pivotes valen $1$ y cada pivote es la única entrada no nula de su columna.

Con la última matriz de la [(1.3)](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#eq:c01-gauss) como punto de partida, $F_3\to-\tfrac37F_3$ da $z=3$; $F_2\to F_2+F_3$ y $F_1\to F_1-F_3$ limpian la tercera columna; $F_2\to-\tfrac13F_2$ da $y=2$ y $F_1\to F_1-F_2$ termina:

$$
\left(\begin{array}{ccc|c}1&1&1&6\\0&-3&-1&-9\\0&0&-\tfrac73&-7\end{array}\right)\to
\left(\begin{array}{ccc|c}1&1&1&6\\0&-3&-1&-9\\0&0&1&3\end{array}\right)\to
\left(\begin{array}{ccc|c}1&0&0&1\\0&1&0&2\\0&0&1&3\end{array}\right).\tag{1.4}
$$

Esa variante se llama eliminación de Gauss-Jordan. La solución $(1,2,3)$ aparece escrita en la última columna.

*Diagrama: **Gauss frente a Gauss-Jordan.** Con la misma matriz: Gauss deja ceros solo debajo de los pivotes y hay que sustituir hacia atrás; Gauss-Jordan deja ceros arriba y abajo, unos en los pivotes, y la solución se lee en la última columna. Gauss-Jordan hace más operaciones.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#01-diagrama-7))

**Teorema 1.8** (existencia de la forma reducida). Toda matriz se puede llevar a una forma escalonada reducida con operaciones elementales de fila.

**Demostración · [Teorema 1.8](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#c01-gj).** Por el [Teorema 1.6](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#c01-gauss) se llega a una forma escalonada. Se recorren sus pivotes: en cada uno se escala la fila por el inverso del pivote, que es posible porque no es cero, y se restan múltiplos de esa fila a las de arriba para anular el resto de su columna. Esas sumas solo cambian las columnas a la derecha de un pivote ya normalizado, así que no deshacen lo anterior. $\blacksquare$

∎

Hay algo más fuerte que la existencia, y se cita sin demostrarlo: el resultado no depende del camino. Dos personas que reduzcan la misma matriz con operaciones distintas llegan a la **misma** matriz reducida. Es cierto, pero no se prueba aquí (una demostración corta está en el artículo de Yuster citado en «Para investigar»). En cambio la forma escalonada sin reducir sí cambia con el camino, aunque las columnas pivote no.

**Teorema 1.9** (unicidad de la forma reducida). Cada matriz es equivalente por filas a una única matriz escalonada reducida.

La unicidad hace que «la» forma reducida de $A$ sea un objeto bien definido, y que las columnas pivote sean una propiedad de $A$ y no del procedimiento. Gran parte de los capítulos 3 y 8 se apoya en eso.

*Diagrama: **Dos mil años de eliminación, cuatro hitos.** El método de los arreglos del tratado chino *Los nueve capítulos sobre el arte matemático* (siglos I a. C. a I d. C.), la elaboración de Gauss para ajustar órbitas de asteroides a comienzos del siglo XIX, la versión con reducción total de Wilhelm Jordan en un manual de geodesia de 1888 y el análisis de Alan Turing de 1948, que estudió los errores de redondeo y vio la eliminación como una factorización de matrices. El nombre «Gauss-Jordan» juntó a los dos mucho después.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#01-diagrama-8))

> **En la práctica.** **Circuitos y economías enteras.** En un circuito de resistencias, las leyes de Kirchhoff (la corriente que entra a un nodo es la que sale, y las caídas de tensión de una malla suman cero) dan una ecuación lineal por cada nodo o malla; un simulador de circuitos como SPICE (*Simulation Program with Integrated Circuit Emphasis*, programa de simulación con énfasis en circuitos integrados) arma ese sistema y lo resuelve con una eliminación de Gauss sobre matrices enormes, casi todas de ceros. En economía, el modelo insumo-producto (*input-output model*) de Wassily Leontief (premio Nobel de Economía de 1973) escribe lo que cada sector produce y lo que consumen los demás como un sistema $(I-C)\mathbf x=\mathbf d$: las oficinas de estadística publican esas tablas por países y se resuelven con la misma eliminación.

## Variables libres y la solución general

Si la forma reducida no tiene un pivote en cada columna de incógnitas, sobran columnas.

**Definición 1.10** (variable libre y solución general). En un sistema ya reducido, las incógnitas de las columnas pivote son **básicas** y las demás son **libres** (*free variables*): pueden tomar cualquier valor, y entonces cada variable básica queda determinada. La **solución general** (*general solution*) escribe todas las soluciones dando a las libres nombres de parámetros ($t$, $s$, …) y despejando las básicas.

Un ejemplo con la matriz $\begin{pmatrix}1&2&3\\4&5&6\\7&8&9\end{pmatrix}$, que se verá más veces, y términos independientes $(6,15,24)$. Su forma reducida es

$$
\left(\begin{array}{ccc|c}1&2&3&6\\4&5&6&15\\7&8&9&24\end{array}\right)\to
\left(\begin{array}{ccc|c}1&0&-1&0\\0&1&2&3\\0&0&0&0\end{array}\right).\tag{1.5}
$$

Las columnas 1 y 2 son pivote y la 3 no: $z$ es libre. Con $z=t$, de las dos primeras filas $x=t$ e $y=3-2t$. La solución general es

$$
(x,y,z)=(0,3,0)+t\,(1,-2,1),\qquad t\in\mathbb K.\tag{1.6}
$$

Es un punto más $t$ veces una dirección: una recta en el espacio, la de los tres planos que comparten un «lomo». El vector $(1,-2,1)$ resuelve el sistema con términos independientes cero, y por qué eso siempre pasa se estudia en el [capítulo 8](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html). La última fila de ceros dice que una ecuación sobraba: era combinación de las otras. Con términos independientes $(1,2,4)$ en cambio, la forma reducida termina en $\left(0\ 0\ 0\mid1\right)$: la ecuación $0=1$ no tiene solución, y los planos forman un prisma.

Un solo parámetro no es lo máximo. Una ecuación sola, $x+2y-z=3$, tiene su reducida ya a la vista, con pivote en la primera columna y $y$, $z$ libres: $(x,y,z)=(3,0,0)+s\,(-2,1,0)+t\,(1,0,1)$, un plano. Dos parámetros, dos direcciones. En general, las soluciones de un sistema consistente son un punto más combinaciones de tantas direcciones como variables libres.

El caso general se resume leyendo los pivotes.

**Teorema 1.11** (cuántas soluciones tiene un sistema). Sea $R$ la forma reducida de $[A\mid\mathbf b]$, con $n$ incógnitas.

1. Si la última columna es columna pivote, el sistema es inconsistente.
2. Si no, y cada una de las $n$ columnas de $A$ es pivote, hay exactamente una solución.
3. Si no, y alguna columna de $A$ no es pivote, hay infinitas soluciones, con tantos parámetros como columnas sin pivote.

**Demostración · [Teorema 1.11](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#c01-clasificacion).** Por el [Teorema 1.4](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#c01-equivalentes-op), $R$ tiene las mismas soluciones que el sistema original. Un pivote en la última columna es una fila $\left(0\cdots0\mid1\right)$, la ecuación $0=1$: no hay solución. Si no lo hay, cada fila no nula dice $x_k=\text{(término independiente)}-\text{(combinación de libres)}$, con $x_k$ la básica de esa fila. Sin libres cada incógnita queda fijada: una sola solución. Con $r$ libres, cada una puede valer cualquier número y las básicas se despejan: infinitas, con $r$ parámetros. $\blacksquare$

∎

*Diagrama: **¿Cuántas soluciones?** Árbol de decisión para $[A\mid\mathbf b]$ reducida. ¿Hay un pivote en la última columna? Sí: ninguna solución. No: ¿hay una variable libre? No: una sola. Sí: infinitas, con un parámetro por variable libre.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#01-diagrama-9))

> **Laboratorio interactivo: Variables libres: elige una forma escalonada con columnas sin pivote y mira la solución general como un punto más t veces una dirección**
>
> Elige en qué columnas van los pivotes de un sistema ya reducido de tres incógnitas y cambia los números que quedan libres. La lectura da la solución general, y el espacio muestra el conjunto de soluciones (un punto, una recta o un plano) con un punto verde que se mueve al variar $t$. Agrega la ecuación imposible $0=1$ y mira qué cambia.
>
> Cambia las casillas con borde naranja (los números de las columnas sin pivote y los términos independientes) y mueve t y s: el punto verde recorre la recta o el plano de soluciones. Arrastra en vacío para girar la vista.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#01-lab-4

### Práctica (en la terminal): Resolver con SymPy y con NumPy, y ver por qué el segundo a veces falla

Vas a pedirle a SymPy la forma escalonada reducida de tres sistemas y a compararla con `numpy.linalg.solve`, que solo sabe resolver sistemas con solución única. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso comparten una carpeta, `algebra-lineal`: esta es la primera que la crea; en las siguientes, si ya la tienes, solo entra a ella y activa el entorno.

```
# Windows
mkdir $HOME\algebra-lineal
cd $HOME\algebra-lineal
python -m venv .venv
.venv\Scripts\activate
pip install numpy sympy scipy matplotlib

# macOS y Linux
mkdir -p ~/algebra-lineal
cd ~/algebra-lineal
python3 -m venv .venv
source .venv/bin/activate
pip install numpy sympy scipy matplotlib
```

1. Guarda este programa como `gauss.py` dentro de `algebra-lineal`.

```
"""Resolver sistemas lineales: rref de SymPy frente a solve de NumPy.

Uso: python gauss.py
"""
import numpy as np
import sympy as sp

# Tres sistemas: (nombre, matriz de coeficientes, términos independientes)
sistemas = [
    ("referencia (única)", [[1, 1, 1], [2, -1, 1], [1, 2, -1]], [6, 3, 2]),
    ("singular, consistente", [[1, 2, 3], [4, 5, 6], [7, 8, 9]], [6, 15, 24]),
    ("singular, inconsistente", [[1, 2, 3], [4, 5, 6], [7, 8, 9]], [1, 2, 4]),
]

for nombre, A, b in sistemas:
    print("==", nombre)
    aumentada = sp.Matrix(A).row_join(sp.Matrix(b))
    R, pivotes = aumentada.rref()
    print("rref de [A | b]:")
    sp.pprint(R)
    print("columnas pivote (desde 0):", pivotes)

    try:
        x = np.linalg.solve(np.array(A, dtype=float), np.array(b, dtype=float))
        print("numpy.linalg.solve:", x)
    except np.linalg.LinAlgError as error:
        print("numpy.linalg.solve falla:", error)
```

2. Córrelo:

```
# Windows
python gauss.py

# macOS y Linux
python3 gauss.py
```

En esta máquina, la salida fue:

```
== referencia (única)
rref de [A | b]:
⎡1  0  0  1⎤
⎢          ⎥
⎢0  1  0  2⎥
⎢          ⎥
⎣0  0  1  3⎦
columnas pivote (desde 0): (0, 1, 2)
numpy.linalg.solve: [1. 2. 3.]
== singular, consistente
rref de [A | b]:
⎡1  0  -1  0⎤
⎢           ⎥
⎢0  1  2   3⎥
⎢           ⎥
⎣0  0  0   0⎦
columnas pivote (desde 0): (0, 1)
numpy.linalg.solve falla: Singular matrix
== singular, inconsistente
rref de [A | b]:
⎡1  0  -1  0⎤
⎢           ⎥
⎢0  1  2   0⎥
⎢           ⎥
⎣0  0  0   1⎦
columnas pivote (desde 0): (0, 1, 3)
numpy.linalg.solve falla: Singular matrix
```

**Qué observar:** con el sistema de referencia las dos herramientas coinciden: la última columna de la forma reducida es la solución de `solve`, $(1,2,3)$. Con la matriz singular, `solve` falla (aquí con el mensaje `Singular matrix`; con otra biblioteca numérica instalada puede en cambio devolver valores enormes sin sentido) tanto cuando hay infinitas soluciones (términos independientes $(6,15,24)$) como cuando no hay ninguna ($(1,2,4)$), y no distingue los dos casos. `rref` sí: en el primero la columna 2 (la tercera, contando desde 0) no es pivote, hay una variable libre; en el segundo la última columna sí es pivote y esa fila es $0=1$.

## Sistemas homogéneos y la solución trivial

Un sistema con todos los términos independientes iguales a cero tiene un papel especial.

**Definición 1.12** (sistema homogéneo). Un sistema lineal es **homogéneo** (*homogeneous*) si todos sus términos independientes son $0$: $a_{i1}x_1+\cdots+a_{in}x_n=0$ para $i=1,\dots,m$. El vector $\mathbf 0=(0,\dots,0)$ es siempre solución, la **solución trivial** (*trivial solution*).

Como $\mathbf 0$ siempre es solución, un sistema homogéneo nunca es inconsistente, y por el [Teorema 1.2](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#c01-tres-casos) o solo tiene la trivial o tiene infinitas. La pregunta es cuál. Con las dos primeras ecuaciones del sistema de referencia, $x+y+z=0$ y $2x-y+z=0$, son dos planos por el origen que se cortan en una recta. La reducción da $x=-\tfrac23z$ e $y=-\tfrac13z$, es decir, la recta $t\,(2,1,-3)$ (se comprueba: $2+1-3=0$ y $4-1-3=0$).

Hay un caso en que la respuesta está garantizada.

**Teorema 1.13** (más incógnitas que ecuaciones). Un sistema homogéneo con más incógnitas que ecuaciones ($n>m$) tiene una solución distinta de la trivial, y por tanto infinitas.

**Demostración · [Teorema 1.13](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#c01-mas-incognitas).** La forma reducida tiene a lo sumo un pivote por fila, es decir, a lo sumo $m<n$ pivotes, así que alguna de las $n$ columnas no es pivote y hay una variable libre. Dándole el valor $1$ y despejando las básicas sale una solución con esa coordenada distinta de cero. $\blacksquare$

∎

Con $n\le m$ el teorema no dice nada: puede haber solo la trivial (el sistema de referencia homogéneo, con $\det A_0=7\neq0$) o haber más (la matriz singular de arriba, con tres ecuaciones y tres incógnitas y la solución $t\,(1,-2,1)$). En el lenguaje de los capítulos siguientes, el teorema dice que más de $m$ vectores en $\mathbb K^m$ son dependientes ([capítulo 6](https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html)) y es la primera pista del [capítulo 8](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html), donde las columnas pivote cuentan el rango.

> **Laboratorio interactivo: Más incógnitas que ecuaciones: agrega columnas a un sistema homogéneo y mira cuándo aparece una solución distinta de la trivial**
>
> Un sistema homogéneo cuya matriz crece o se encoge: agrega o quita columnas (incógnitas) y filas (ecuaciones). Las fichas muestran qué columnas son pivote y cuáles libres. Cuando hay $n>m$ nunca falla; cuando $n\le m$ depende de los números. Con «la última columna es suma de dos anteriores» se ve que también se puede lograr con $n\le m$.
>
> Cada ficha es una incógnita: azul si su columna es pivote, verde si es libre. El sistema siempre tiene la solución trivial; el dibujo dice si hay otra.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#01-lab-5

## Ejercicios

**Ejercicio 1.1** ★☆☆. Decide cuántas soluciones tiene cada sistema, sin resolverlo, comparando las rectas: (a) $x+2y=3$ y $2x+4y=7$; (b) $x+2y=3$ y $2x+4y=6$; (c) $x+2y=3$ y $2x-y=1$.

**Pista.** Dos ecuaciones con coeficientes proporcionales son paralelas o la misma recta, según los términos independientes.

**Solución.** (a) Ninguna: la segunda es $2x+4y=7$ y el doble de la primera daría $6$ (rectas paralelas). (b) Infinitas: la segunda es el doble de la primera (misma recta). (c) Una: los coeficientes no son proporcionales, y se cortan en $(1,1)$.

**Ejercicio 1.2** ★☆☆. Escribe la matriz aumentada de $x-y+2z=1$, $3x+z=0$, $-x+y-z=4$ y aplica $F_2\to F_2-3F_1$ y $F_3\to F_3+F_1$.

**Pista.** La segunda ecuación no tiene $y$: su coeficiente es $0$.

**Solución.** $\left(\begin{array}{ccc|c}1&-1&2&1\\3&0&1&0\\-1&1&-1&4\end{array}\right)\to\left(\begin{array}{ccc|c}1&-1&2&1\\0&3&-5&-3\\0&0&1&5\end{array}\right)$. Ya es escalonada, y de abajo hacia arriba $z=5$, $y=\tfrac{-3+25}3=\tfrac{22}3$, $x=1+\tfrac{22}3-10=-\tfrac53$.

**Ejercicio 1.3** ★★☆. Resuelve con Gauss-Jordan el sistema $x+2y+z=3$, $2x+y-z=0$, $x-y+2z=9$.

**Pista.** Anula la primera columna debajo del $1$ con $F_2\to F_2-2F_1$ y $F_3\to F_3-F_1$.

**Solución.** Tras las dos sumas, $\left(\begin{array}{ccc|c}1&2&1&3\\0&-3&-3&-6\\0&-3&1&6\end{array}\right)$; con $F_3\to F_3-F_2$ sale $\left(0\ 0\ 4\mid12\right)$, y $z=3$. Luego $-3y-9=-6$ da $y=-1$ y $x-2+3=3$ da $x=2$: $(2,-1,3)$.

**Ejercicio 1.4** ★★☆. Escribe la solución general de $x_1+2x_2-x_3+x_4=3$, $2x_1+4x_2-x_3=5$, $x_1+2x_2-x_4=2$.

**Pista.** La forma reducida tiene pivotes en las columnas 1 y 3.

**Solución.** La reducida es $\left(\begin{array}{cccc|c}1&2&0&-1&2\\0&0&1&-2&-1\\0&0&0&0&0\end{array}\right)$. Con $x_2=s$ y $x_4=t$ libres, $x_1=2-2s+t$ y $x_3=-1+2t$: $(x_1,x_2,x_3,x_4)=(2,0,-1,0)+s(-2,1,0,0)+t(1,0,2,1)$.

**Ejercicio 1.5** ★★☆. ¿Para qué valores de $h$ y $k$ el sistema $x+2y=3$, $2x+ky=h$ tiene solución única, infinitas o ninguna?

**Pista.** Resta el doble de la primera ecuación a la segunda y mira el coeficiente de $y$ y el término independiente.

**Solución.** $F_2\to F_2-2F_1$ da $(k-4)\,y=h-6$. Si $k\neq4$ hay una única solución. Si $k=4$ y $h=6$ la ecuación es $0=0$ y hay infinitas. Si $k=4$ y $h\neq6$ es $0=h-6\neq0$: ninguna.

**Ejercicio 1.6** ★★☆. Aplica el método de las operaciones de fila a la matriz $\begin{pmatrix}0&2&1\\1&1&1\\2&0&1\end{pmatrix}$ con términos independientes $(4,3,1)$. ¿Qué pasa y qué dice la geometría?

**Pista.** El primer pivote es $0$: empieza con $F_1\leftrightarrow F_2$.

**Solución.** Tras $F_1\leftrightarrow F_2$ y $F_3\to F_3-2F_1$ queda $\left(\begin{array}{ccc|c}1&1&1&3\\0&2&1&4\\0&-2&-1&-5\end{array}\right)$, y $F_3\to F_3+F_2$ da $\left(0\ 0\ 0\mid-1\right)$: inconsistente. Las normales son dependientes (en el lado izquierdo, la tercera ecuación es el doble de la segunda menos la primera, pero en el derecho $2\cdot3-4=2\neq1$), los planos se cortan de dos en dos y no tienen punto común: forman un prisma.

**Ejercicio 1.7** ★★★. Demuestra que si $\mathbf u$ y $\mathbf v$ son soluciones de un sistema homogéneo, también lo son $\mathbf u+\mathbf v$ y $c\,\mathbf u$ para todo número $c$.

**Pista.** Hazlo ecuación por ecuación: el lado izquierdo de $a_{i1}x_1+\cdots+a_{in}x_n=0$ evaluado en $\mathbf u+\mathbf v$ se separa en dos sumas.

**Solución.** Para cada $i$, $\sum_j a_{ij}(u_j+v_j)=\sum_j a_{ij}u_j+\sum_j a_{ij}v_j=0+0=0$, y $\sum_j a_{ij}(cu_j)=c\sum_j a_{ij}u_j=0$. Es la propiedad que el [capítulo 5](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html) llamará «subespacio». Con un término independiente no nulo falla: $\mathbf 0$ ni siquiera es solución.

**Ejercicio 1.8** ★★★. Demuestra que un sistema lineal con menos ecuaciones que incógnitas ($m<n$) nunca tiene una única solución. ¿Puede ser inconsistente?

**Pista.** Cuenta pivotes y usa el [Teorema 1.11](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#c01-clasificacion).

**Solución.** La reducida tiene a lo sumo $m<n$ pivotes, así que alguna columna de $A$ no es pivote. Por el [Teorema 1.11](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html#c01-clasificacion), el caso de una sola solución exige un pivote en cada columna de $A$: no puede ser. Sí puede ser inconsistente: $x+y+z=1$ y $x+y+z=2$ tiene $m=2<3=n$ y ninguna solución. Lo que no existe es la solución única.

## Con la IA

### Prompt para la IA: Revisar mi eliminación

```
Te paso un sistema lineal de $3\times3$ y la secuencia de operaciones de fila que apliqué hasta la forma escalonada reducida. No me des la solución: revisa fila por fila si cada operación está bien escrita (con $F_i\to F_i+cF_j$ e $i\neq j$), si alguna cambió las soluciones sin avisar y si mi lectura final (única, infinitas o ninguna) coincide con los pivotes.
```

### Prompt para la IA: Sistemas a mi medida

```
Inventa cinco sistemas de $3\times3$ con coeficientes enteros pequeños: dos con solución única, uno con una recta de soluciones, uno con un plano y uno inconsistente. No me digas cuál es cuál. Yo los reduzco y te cuento qué encontré; tú me corriges con la matriz reducida y me dices cómo se ve cada caso con planos.
```

## La idea clave

Las operaciones elementales de fila no cambian las soluciones: por eso Gauss siempre funciona. Con ellas se lleva cualquier sistema a una forma escalonada reducida única, y los pivotes dicen todo: un pivote en la última columna, ninguna solución; un pivote en cada incógnita, una; una columna sin pivote, infinitas, con un parámetro por cada variable libre. Y un sistema homogéneo con más incógnitas que ecuaciones siempre tiene soluciones no triviales.

## Pruébate

### Pruébate

- **¿Cuántas soluciones puede tener un sistema lineal?**
  Respuesta: Ninguna, una o infinitas; nunca, por ejemplo, exactamente dos.
- **¿Por qué se exige $c\neq0$ en $F_i\to cF_i$?**
  Respuesta: Porque con $c=0$ la fila se perdería y la operación no se podría deshacer: el sistema nuevo podría tener más soluciones.
- **¿Qué marca un pivote en la última columna de la matriz aumentada reducida?**
  Respuesta: Una fila $\left(0\cdots0\mid1\right)$, la ecuación imposible $0=1$: el sistema es inconsistente.
- **¿En qué se diferencian Gauss y Gauss-Jordan?**
  Respuesta: Gauss deja ceros debajo de los pivotes y se sustituye hacia atrás; Gauss-Jordan deja unos en los pivotes y ceros también arriba, y la solución se lee directamente.
- **Si la reducida tiene 4 incógnitas y 2 pivotes, ¿cuántos parámetros tiene la solución, suponiendo consistente?**
  Respuesta: Dos, uno por cada una de las dos variables libres.
- **¿Por qué un sistema homogéneo de $3$ ecuaciones con $5$ incógnitas siempre tiene solución no trivial?**
  Respuesta: Tiene a lo sumo $3$ pivotes y $5$ columnas, así que hay al menos dos variables libres.
- **¿Por qué los programas eligen como pivote el mayor valor absoluto de la columna?**
  Respuesta: Dividir entre un número casi cero amplifica los errores de redondeo; el pivoteo parcial evita esas divisiones.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué la eliminación de Gauss de una matriz $n\times n$ cuesta del orden de $n^3$ operaciones y cómo se cuentan?
   Pista: busca «Gaussian elimination operation count n^3».
2. ¿Cómo plantea el modelo de Leontief un sistema $(I-C)\mathbf x=\mathbf d$ y qué significa cada matriz?
   Pista: busca «Leontief input-output model matrix».
3. ¿Cómo resolvía el tratado chino *Los nueve capítulos* sistemas de ecuaciones con el método *fangcheng*, y en qué se parece a Gauss?
   Pista: busca «Fangcheng Nine Chapters Gaussian elimination».
4. ¿Se puede hacer eliminación de Gauss con unos y ceros, sobre el cuerpo de dos elementos, y para qué sirve?
   Pista: busca «Gaussian elimination over GF(2)».
5. ¿Por qué la forma escalonada reducida es única?
   Pista: busca «Yuster, The reduced row echelon form of a matrix is unique».

## Para saber más

### Para saber más

- [Gaussian elimination](https://en.wikipedia.org/wiki/Gaussian_elimination) · el algoritmo, su historia y su costo, en inglés
- [Systems of linear equations](https://en.wikipedia.org/wiki/System_of_linear_equations) · casos, interpretación geométrica y métodos, en inglés
- [Interactive Linear Algebra](https://textbooks.math.gatech.edu/ila/) · libro abierto con ejemplos interactivos de eliminación, en inglés
- [Linear combinations, span, and basis vectors, de 3Blue1Brown](https://www.3blue1brown.com/lessons/span) · la imagen geométrica que acompaña a este curso, con animaciones, en inglés
- [sympy.Matrix.rref](https://docs.sympy.org/latest/modules/matrices/matrices.html) · cómo SymPy calcula la forma escalonada reducida, en inglés
- [numpy.linalg.solve](https://numpy.org/doc/stable/reference/generated/numpy.linalg.solve.html) · el solucionador numérico que usa la práctica, en inglés
