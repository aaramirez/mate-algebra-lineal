---
titulo: "Combinaciones lineales, generadores e independencia"
curso: "Álgebra lineal"
posicion: "Capítulo 06 de 12"
url: https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Combinaciones lineales, generadores e independencia

*Con unos pocos vectores se pueden armar muchos otros, sumándolos y estirándolos. Algunas colecciones lo logran con todos sus vectores trabajando y en otras sobra alguno, porque ya se obtiene con los demás. Este capítulo da nombre a las dos ideas, combinación lineal y espacio generado, y a la que mide el desperdicio, la independencia lineal. La eliminación de Gauss decide cualquier caso, y en el plano y el espacio se ve como alineación y coplanaridad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Combinaciones lineales

Una receta de pintura dice «dos partes de rojo y tres de azul»: con un par de colores y unas cantidades se fabrican muchos tonos. En un espacio vectorial, la receta es una suma de vectores multiplicados por escalares.

**Definición 6.1** (combinación lineal). Una **combinación lineal** (*linear combination*) de los vectores $\mathbf v_1,\dots,\mathbf v_k$ de un espacio $V$ sobre $\mathbb K$ es un vector de la forma

$$
a_1\mathbf v_1+a_2\mathbf v_2+\dots+a_k\mathbf v_k,\qquad a_1,\dots,a_k\in\mathbb K.
$$

Los $a_i$ son los **coeficientes**. El vector $\mathbf 0$ es combinación de cualquier lista (todos los coeficientes en 0).

Tres ejemplos. En $\mathbb R^2$, con $\mathbf u=(2,1)$ y $\mathbf v=(1,1)$, el vector $(3,4)$ es la combinación $-1\mathbf u+5\mathbf v$, porque $(-2+5,\,-1+5)=(3,4)$. En $\mathcal P_2$, el polinomio $2+3x-x^2$ es la combinación de $1,\ x,\ x^2$ con coeficientes $2,\ 3,\ -1$. Y en el sistema de referencia $x+y+z=6,\ 2x-y+z=3,\ x+2y-z=2$, cuya solución es $(1,2,3)$,

$$
1\begin{pmatrix}1\\2\\1\end{pmatrix}+2\begin{pmatrix}1\\-1\\2\end{pmatrix}+3\begin{pmatrix}1\\1\\-1\end{pmatrix}=\begin{pmatrix}6\\3\\2\end{pmatrix}:
$$

el lado derecho $\mathbf b_0$ es combinación de las columnas de $A_0$, y los coeficientes son la solución. Eso no es una casualidad: como el [capítulo 2](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html) mostró, $A\mathbf x$ es la combinación de las columnas de $A$ con coeficientes $x_1,\dots,x_n$, de modo que

$$
\mathbf b\text{ es combinación de las columnas de }A\iff A\mathbf x=\mathbf b\text{ tiene solución.}\tag{6.1}
$$

Preguntar si un vector es combinación de otros es lo mismo que preguntar si un sistema tiene solución, y se responde con la eliminación de Gauss del [capítulo 1](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html). Por ejemplo, $(1,1,1)$ no es combinación de $(1,2,3)$ y $(0,1,1)$: el sistema $a=1,\ 2a+b=1,\ 3a+b=1$ pide $b=-1$ en la segunda ecuación y $b=-2$ en la tercera.

Con la tabla de cinco personas ocurre algo parecido, a otra escala. ¿Es la columna de notas $(16,11,14,9,10)$ combinación de las de estudio $(10,4,8,2,6)$ y sueño $(7,8,6,9,5)$? Las dos primeras ecuaciones dan $a=\tfrac{51}{52}$ y $b=\tfrac{23}{26}$, pero con ellos la tercera fila da $\tfrac{684}{52}\approx13{,}15$ y no $14$: no lo es. Hay cinco ecuaciones y dos incógnitas, y casi nunca hay solución exacta. Lo que se hace entonces es buscar la combinación *más cercana*, que es el problema de mínimos cuadrados (*least squares*) del [capítulo 8](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html).

*Diagrama: **Combinar dos vectores del plano.** Con $\mathbf u=(2,1)$ y $\mathbf v=(1,1)$, el vector $(3,4)=-1\mathbf u+5\mathbf v$ se alcanza recorriendo $-1$ vez $\mathbf u$ y $5$ veces $\mathbf v$, o sea las dos «aristas» de un paralelogramo; cambiando los coeficientes se recorre todo el plano.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html#06-diagrama-1))

> **Laboratorio interactivo: Combinaciones con deslizadores: mueve a y b en a·u + b·v y mira el punto recorrer el plano**
>
> Mueve los dos deslizadores y mira el paralelogramo que forman $a\mathbf u$ y $b\mathbf v$ y su diagonal, la combinación. Puedes cambiar $\mathbf u$ y $\mathbf v$: con vectores no paralelos la diagonal alcanza todo el plano; con paralelos, solo una recta.
>
> Mueve a y b, o arrastra el punto verde: si u y v no son paralelos, el laboratorio calcula a y b para llegar adonde lo sueltes. Enciende el rastro y recorre los deslizadores para ver qué puntos se alcanzan. Cambia u y v en los cuadros de arriba.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html#06-lab-2

## El espacio generado

Si se pueden usar todos los coeficientes, ¿cuáles son todos los vectores que se alcanzan?

**Definición 6.2** (espacio generado). El **espacio generado** (*span*) por $\mathbf v_1,\dots,\mathbf v_k$ es el conjunto de todas sus combinaciones lineales,

$$
\operatorname{gen}\{\mathbf v_1,\dots,\mathbf v_k\}=\{a_1\mathbf v_1+\dots+a_k\mathbf v_k:\ a_i\in\mathbb K\}.
$$

Si $\operatorname{gen}\{\mathbf v_1,\dots,\mathbf v_k\}=V$, se dice que los vectores **generan** $V$ y forman un **sistema de generadores**. Por convención, $\operatorname{gen}\varnothing=\{\mathbf 0\}$.

**Teorema 6.3** (el generado es el menor subespacio). $\operatorname{gen}\{\mathbf v_1,\dots,\mathbf v_k\}$ es un subespacio de $V$ y es el menor que contiene a $\mathbf v_1,\dots,\mathbf v_k$: todo subespacio que los contenga lo contiene.

La idea: el criterio del [capítulo 5](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html) se cumple porque sumar combinaciones y estirarlas da combinaciones, y cualquier subespacio, por ser cerrado, debe incluirlas todas.

**Demostración · [Teorema 6.3](https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html#c06-gen-sub).** Sea $G$ el generado. $\mathbf 0=0\mathbf v_1+\dots+0\mathbf v_k\in G$. Si $\mathbf x=\sum a_i\mathbf v_i$ y $\mathbf y=\sum b_i\mathbf v_i$, entonces $\mathbf x+\mathbf y=\sum(a_i+b_i)\mathbf v_i$ y $c\mathbf x=\sum(ca_i)\mathbf v_i$ están en $G$. Cada $\mathbf v_j\in G$ (coeficiente 1 en $j$ y 0 en los demás). Por último, si un subespacio $W$ contiene a todos los $\mathbf v_i$, es cerrado bajo múltiplos y sumas, así que contiene a todas las combinaciones: $G\subseteq W$. $\blacksquare$

∎

**Proposición 6.4** (lo que sobra no cambia el generado). Si $\mathbf v_k$ es combinación lineal de $\mathbf v_1,\dots,\mathbf v_{k-1}$, entonces $\operatorname{gen}\{\mathbf v_1,\dots,\mathbf v_k\}=\operatorname{gen}\{\mathbf v_1,\dots,\mathbf v_{k-1}\}$.

**Demostración · [Proposición 6.4](https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html#c06-mismo-gen).** Una inclusión es evidente. Para la otra, si $\mathbf v_k=\sum_{i<k}c_i\mathbf v_i$, en cualquier combinación $\sum_{i\le k}a_i\mathbf v_i$ se sustituye $\mathbf v_k$ y queda $\sum_{i<k}(a_i+a_kc_i)\mathbf v_i$, una combinación de los primeros. $\blacksquare$

∎

Así, $\operatorname{gen}\{(1,2,3),(0,1,1),(1,3,4)\}=\operatorname{gen}\{(1,2,3),(0,1,1)\}$: el tercer vector, que es la suma de los otros dos, se puede quitar sin perder nada. Quitar vectores que sobran hasta que no sobre ninguno es el camino hacia las bases del capítulo 7.

Un generado es un subespacio dado en forma **paramétrica**: se dan los vectores que lo producen. El capítulo 5 los daba en forma **implícita**: por ecuaciones. Pasar de una a otra es resolver sistemas. Por ejemplo, $\operatorname{gen}\{(1,2,3),(0,1,1)\}$ es un plano por el origen: sus puntos son $(a,\ 2a+b,\ 3a+b)$, que cumplen $z=x+y$, y recíprocamente todo punto de $z=x+y$ es de esa forma, con $a=x$ y $b=y-2x$. Así que $(2,3,5)$ está en él (con $a=2$, $b=-1$) y $(1,1,1)$ no, como se vio. En $\mathbb K^n$, $\mathbf e_1,\dots,\mathbf e_n$ generan todo, porque $(x_1,\dots,x_n)=x_1\mathbf e_1+\dots+x_n\mathbf e_n$; en $\mathcal P_n$, $1,x,\dots,x^n$ generan, por la definición misma de polinomio. $\operatorname{gen}\{\mathbf v\}$ con $\mathbf v\ne\mathbf 0$ es la recta por el origen en la dirección de $\mathbf v$. En $\mathbb R^3$, dos vectores no paralelos generan un plano; dos paralelos, solo una recta.

*Diagrama: **Qué genera una lista de vectores en $\mathbb R^3$.** De izquierda a derecha: un vector no nulo genera una recta; dos no paralelos, un plano; tres no coplanares, todo el espacio. El vector nulo no agrega nada.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html#06-diagrama-2))

> **Laboratorio interactivo: El espacio generado: arrastra dos o tres vectores en R³ y mira si generan una recta, un plano o todo el espacio**
>
> Arrastra las puntas de los vectores (hasta tres) y la lectura dice qué generan: una recta, un plano con su ecuación, o todo $\mathbb R^3$. Prueba a poner dos paralelos, o el tercero en el plano de los otros dos.
>
> Arrastra las puntas naranjas (se mueven en el plano de la pantalla, en pasos de 0,5) o usa el selector y los deslizadores. Arrastrar en un lugar vacío gira la vista. Prueba a poner dos vectores paralelos o el tercero dentro del plano de los otros dos.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html#06-lab-1

## Dependencia e independencia lineal

En la lista $(1,2,3),\ (0,1,1),\ (1,3,4)$ algo sobra: el tercero es el primero más el segundo, y no agrega nada al generado. Esa redundancia es lo que se mide.

**Definición 6.5** (independencia lineal). Los vectores $\mathbf v_1,\dots,\mathbf v_k$ son **linealmente independientes** (*linearly independent*) si la única combinación que da el vector nulo es la trivial:

$$
a_1\mathbf v_1+\dots+a_k\mathbf v_k=\mathbf 0\ \Longrightarrow\ a_1=\dots=a_k=0.
$$

Si existe una combinación con algún coeficiente no nulo que dé $\mathbf 0$, son **linealmente dependientes**, y esa igualdad es una **relación de dependencia**.

La definición habla de una *lista*: si un vector aparece dos veces, la lista es dependiente ($\mathbf v-\mathbf v=\mathbf 0$). Con los vectores $(1,2,3)$, $(0,1,1)$ y $(1,3,4)$ de arriba, $1\cdot(1,2,3)+1\cdot(0,1,1)-1\cdot(1,3,4)=\mathbf 0$ es una relación de dependencia. Y la intuición del párrafo anterior es exacta.

**Teorema 6.6** (dependiente es que uno sobra). Si $k\ge2$, los vectores $\mathbf v_1,\dots,\mathbf v_k$ son linealmente dependientes si y solo si alguno de ellos es combinación lineal de los demás.

**Demostración · [Teorema 6.6](https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html#c06-dependiente).** ($\Rightarrow$) Si $\sum a_i\mathbf v_i=\mathbf 0$ con $a_j\ne0$, se despeja $\mathbf v_j=-\sum_{i\ne j}(a_i/a_j)\mathbf v_i$. ($\Leftarrow$) Si $\mathbf v_j=\sum_{i\ne j}c_i\mathbf v_i$, entonces $\sum_{i\ne j}c_i\mathbf v_i-1\cdot\mathbf v_j=\mathbf 0$, una combinación con coeficiente $-1\ne0$. $\blacksquare$

∎

Para comprobar la independencia de $(2,1)$ y $(1,1)$ se plantea $a(2,1)+b(1,1)=(0,0)$: queda $2a+b=0$ y $a+b=0$, que restadas dan $a=0$ y luego $b=0$. Son independientes, y la relación trivial es la única. Con $(2,1)$ y $(4,2)$, en cambio, $2\cdot(2,1)-1\cdot(4,2)=\mathbf 0$ es una relación no trivial. La independencia depende también del cuerpo: $1$ e $i$ son independientes en $\mathbb C$ como espacio sobre $\mathbb R$ (si $a+bi=0$ con $a,b$ reales, ambos son 0), pero dependientes como espacio sobre $\mathbb C$, porque $i\cdot1-1\cdot i=0$.

De la definición salen enseguida varias propiedades. Una lista con el vector $\mathbf 0$ es dependiente ($1\cdot\mathbf 0=\mathbf 0$). Un solo vector es independiente si y solo si no es nulo. Dos vectores son dependientes si y solo si uno es múltiplo del otro. Si una lista es independiente, cualquier parte suya lo es; si una lista contiene una dependiente, es dependiente. Dos hechos más importan porque el capítulo 7 se apoya en ellos.

**Lema 6.7** (agregar un vector fuera del generado). Si $\mathbf v_1,\dots,\mathbf v_k$ son independientes y $\mathbf v\notin\operatorname{gen}\{\mathbf v_1,\dots,\mathbf v_k\}$, entonces $\mathbf v_1,\dots,\mathbf v_k,\mathbf v$ son independientes.

**Demostración · [Lema 6.7](https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html#c06-agregar).** Si $a_1\mathbf v_1+\dots+a_k\mathbf v_k+b\mathbf v=\mathbf 0$ y $b\ne0$, se despeja $\mathbf v=-\sum(a_i/b)\mathbf v_i$, y $\mathbf v$ estaría en el generado, contra la hipótesis. Así $b=0$, y queda $\sum a_i\mathbf v_i=\mathbf 0$, que por independencia da todos los $a_i=0$. $\blacksquare$

∎

**Proposición 6.8** (los coeficientes son únicos). Los vectores $\mathbf v_1,\dots,\mathbf v_k$ son independientes si y solo si cada vector de su generado se escribe como combinación de ellos **de una sola manera**.

**Demostración · [Proposición 6.8](https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html#c06-unicidad).** Si $\sum a_i\mathbf v_i=\sum b_i\mathbf v_i$, restando, $\sum(a_i-b_i)\mathbf v_i=\mathbf 0$; con independencia, $a_i=b_i$. Recíprocamente, $\mathbf 0=\sum 0\,\mathbf v_i$ es una escritura de $\mathbf 0$; si es la única, la lista es independiente. $\blacksquare$

∎

Con esta proposición, los coeficientes de un vector respecto de una lista independiente son una «dirección postal» suya: son las **coordenadas** del [capítulo 7](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html). En otros espacios la dependencia no se ve a simple vista. En $\mathcal P_2$, $\{1,\ x,\ x^2\}$ es independiente (un polinomio de grado a lo sumo 2 que se anula en más de dos puntos es el polinomio cero, así que $a+bx+cx^2=0$ para todo $x$ obliga a $a=b=c=0$), pero $\{1,\ x,\ 1+x\}$ no lo es. En $C[0,2\pi]$, $\{\operatorname{sen}x,\ \cos x\}$ es independiente: si $a\operatorname{sen}x+b\cos x=0$ para todo $x$, en $x=0$ queda $b=0$ y en $x=\tfrac\pi2$ queda $a=0$. Pero $\{1,\ \operatorname{sen}^2x,\ \cos^2x\}$ es dependiente, porque $1\cdot1-\operatorname{sen}^2x-\cos^2x=0$: una identidad trigonométrica es una relación de dependencia.

> **Laboratorio interactivo: Dependencia en vivo: agrega vectores en R² o R³ y mira la alerta en cuanto uno es combinación de los demás, con los coeficientes que lo prueban**
>
> Elige $\mathbb R^2$ o $\mathbb R^3$ y agrega vectores de uno en uno. En cuanto uno es combinación de los anteriores aparece la alerta con los coeficientes que lo prueban, la relación de dependencia y el camino punteado que arma ese vector con los demás. El botón «Ejemplo del capítulo» carga $(1,2,3)$ y $(0,1,1)$, para que agregues $(1,3,4)$.
>
> Agrega vectores de uno en uno (coordenadas enteras). En cuanto uno es combinación de los anteriores, aparece la alerta con los coeficientes que lo prueban y el camino punteado que lo arma. Arrastrar en un lugar vacío gira la vista del espacio.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html#06-lab-3

## Decidir la independencia con la eliminación de Gauss

En $\mathbb K^n$ hay un método. Se ponen los vectores como las columnas de una matriz $A$ y se escalona.

**Teorema 6.9** (Gauss decide la independencia). Sea $A$ una matriz de $n\times k$ de columnas $\mathbf a_1,\dots,\mathbf a_k\in\mathbb K^n$. Son equivalentes: (a) las columnas son linealmente independientes; (b) el sistema homogéneo $A\mathbf x=\mathbf 0$ solo tiene la solución trivial; (c) la forma escalonada reducida (*reduced row echelon form*) de $A$ tiene un pivote (*pivot*, la primera entrada no nula de una fila) en **cada** columna. Y si la columna $j$ no tiene pivote, es combinación de las columnas pivote que quedan a su izquierda, con coeficientes que se leen en la columna $j$ de la forma reducida.

La idea: $A\mathbf x=x_1\mathbf a_1+\dots+x_k\mathbf a_k$, así que una relación de dependencia es una solución no trivial de $A\mathbf x=\mathbf 0$, y el [capítulo 1](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html) dice cuándo la hay: cuando hay variables libres, es decir, columnas sin pivote. Además, las operaciones de fila no cambian las soluciones de $A\mathbf x=\mathbf 0$, y por tanto no cambian las relaciones entre las columnas.

**Demostración · [Teorema 6.9](https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html#c06-gauss).** (a)$\Leftrightarrow$(b) es la definición, porque $A\mathbf x=\sum x_j\mathbf a_j$ por el [capítulo 2](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html). (b)$\Leftrightarrow$(c): $A\mathbf x=\mathbf 0$ tiene una solución no trivial si y solo si, al resolverlo, hay una variable libre (un sistema homogéneo siempre tiene la solución trivial, y las soluciones se parametrizan con las libres), o sea una columna sin pivote. Para el último punto, sea $R$ la forma reducida: sus columnas pivote son $\mathbf e_1,\dots,\mathbf e_p$ y una columna $j$ sin pivote es $(r_1,\dots,r_p,0,\dots,0)=r_1\mathbf e_1+\dots+r_p\mathbf e_p$. Esa relación entre columnas de $R$ la cumplen también las de $A$, porque $A\mathbf x=\mathbf 0$ y $R\mathbf x=\mathbf 0$ tienen las mismas soluciones. $\blacksquare$

∎

Con la matriz singular de referencia, de columnas $(1,4,7),\ (2,5,8),\ (3,6,9)$:

$$
\begin{pmatrix}1&2&3\\4&5&6\\7&8&9\end{pmatrix}\longrightarrow\begin{pmatrix}1&0&-1\\0&1&2\\0&0&0\end{pmatrix}.
$$

Los pivotes están en las columnas 1 y 2, y la tercera no tiene: es dependiente, y la columna 3 es $-1$ veces la columna 1 más $2$ veces la 2, o sea $\mathbf a_3=2\mathbf a_2-\mathbf a_1$. Se comprueba: $2(2,5,8)-(1,4,7)=(3,6,9)$. Los coeficientes de la relación $\mathbf a_1-2\mathbf a_2+\mathbf a_3=\mathbf 0$ son el vector $(1,-2,1)$ que genera el núcleo (*null space*: las soluciones de $A\mathbf x=\mathbf 0$).

*Diagrama: **Cómo decidir si unos vectores son independientes.** Se forma la matriz con los vectores como columnas, se escalona, se cuentan los pivotes y se compara con el número de vectores. Si falta un pivote, cada columna sin pivote da una relación de dependencia.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html#06-diagrama-3))

*Diagrama: **La matriz singular, columna por columna.** A la izquierda, las tres columnas $(1,4,7)$, $(2,5,8)$, $(3,6,9)$ y la relación $\mathbf a_3=2\mathbf a_2-\mathbf a_1$; a la derecha, su forma escalonada reducida, con los pivotes marcados en las columnas 1 y 2 y la columna libre en la 3.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html#06-diagrama-4))

> **Laboratorio interactivo: Gauss decide: forma la matriz con tus vectores, escalónala y mira que cada columna sin pivote marca un vector dependiente**
>
> Escribe una matriz (los vectores son sus columnas) y aplica las operaciones de fila que quieras, o deja que el laboratorio escalone paso a paso. Las columnas con pivote quedan marcadas en un color y las demás en otro, con su relación de dependencia escrita.
>
> Cada operación de fila se escribe como en el curso (por ejemplo F₂ → F₂ − 4F₁); la constante c admite fracciones como 1/2. Las operaciones no cambian las relaciones entre las columnas, así que el veredicto de abajo vale para tu matriz desde el principio: una columna sin pivote es un vector que sobra.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html#06-lab-4

Un aviso: las operaciones de fila conservan las relaciones entre las columnas, pero no las columnas mismas ni el espacio que generan. Con $A=\begin{pmatrix}1&2\\2&4\end{pmatrix}$, las columnas $(1,2)$ y $(2,4)$ generan la recta $y=2x$; la forma reducida $\begin{pmatrix}1&2\\0&0\end{pmatrix}$ tiene columnas $(1,0)$ y $(2,0)$, que generan el eje $x$. Es otra recta, pero la relación $\mathbf a_2=2\mathbf a_1$ sigue valiendo. Por eso los pivotes se leen en la reducida y los vectores independientes se toman de la matriz **original**. Con cuatro vectores en $\mathbb R^3$, como $\mathbf e_1,\mathbf e_2,\mathbf e_3,(1,1,1)$, la reducida es $\begin{pmatrix}1&0&0&1\\0&1&0&1\\0&0&1&1\end{pmatrix}$: la cuarta columna no tiene pivote y es la suma de las otras tres.

Dos consecuencias inmediatas. Si hay más vectores que coordenadas, $k>n$, hay más incógnitas que ecuaciones en $A\mathbf x=\mathbf 0$ y, por el [capítulo 1](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html), una solución no trivial: **más de $n$ vectores de $\mathbb K^n$ siempre son dependientes**. Y si $k=n$, la matriz $A$ es cuadrada y, por el teorema de la matriz invertible del [capítulo 3](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html), $A\mathbf x=\mathbf 0$ solo tiene la solución trivial si y solo si $A$ es invertible: $n$ vectores de $\mathbb K^n$ son independientes exactamente cuando la matriz que forman es invertible, lo que el [capítulo 4](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html) reconoce con $\det A\ne0$.

### Práctica (en la terminal): Decidir la independencia con rank() y nullspace()

Vas a usar SymPy para decidir si unos vectores son independientes y para leer de un vector del núcleo los coeficientes de una dependencia, y NumPy, con sus valores singulares (*singular values*, números que miden cuánto estira una matriz en cada dirección), para ver por qué, con decimales, «casi dependiente» y «dependiente» se confunden. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `algebra-lineal`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve a esa práctica y créala antes.

```
# Windows
cd $HOME\algebra-lineal
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal
source .venv/bin/activate
```

1. Guarda este programa como `independencia.py` dentro de `algebra-lineal`.

```
"""Decidir si unos vectores son linealmente independientes.

Uso: python independencia.py
"""
import numpy as np
import sympy as sp

def decidir(nombre, vectores):
    """Los vectores son las columnas de la matriz."""
    A = sp.Matrix(vectores).T
    r = A.rank()
    print(f"{nombre}: {A.cols} vectores, rango {r} ->",
          "independientes" if r == A.cols else "dependientes")
    for v in A.nullspace():
        print("   relación de dependencia (coeficientes):", list(v))
    return A

# Los tres vectores del capítulo: el tercero es el primero más el segundo
decidir("A", [(1, 2, 3), (0, 1, 1), (1, 3, 4)])
# Tres vectores independientes
decidir("B", [(1, 0, 1), (0, 1, 1), (1, 1, 0)])
# La matriz singular de referencia: columna 3 = 2 * columna 2 - columna 1
S = decidir("S", [(1, 4, 7), (2, 5, 8), (3, 6, 9)])
print("forma escalonada reducida de S:", S.rref()[0].tolist(), "pivotes:", S.rref()[1])

# Con decimales: casi dependiente frente a dependiente
for eps in (1e-12, 1e-15):
    M = np.array([[1.0, 1.0], [1.0, 1.0 + eps]])
    print(f"eps = {eps:g}: valores singulares", np.linalg.svd(M, compute_uv=False),
          "-> rango numérico", np.linalg.matrix_rank(M))
```

2. Ejecútalo con `python independencia.py`.

**Qué observar:** para $A$ el rango es 2 con 3 vectores, y el vector del núcleo, $(-1,-1,1)$, da la relación $-\mathbf v_1-\mathbf v_2+\mathbf v_3=\mathbf 0$, que es la de arriba. $B$ tiene rango 3 y ninguna relación. Para $S$ el núcleo es $(1,-2,1)$, y la reducida tiene pivotes en las columnas 0 y 1 (Python cuenta desde 0), con la tercera libre. En la última parte, `matrix_rank` compara el valor singular más chico con una tolerancia: con $\varepsilon=10^{-12}$ lo da como independientes, con $10^{-15}$ como dependientes, aunque matemáticamente las dos matrices son independientes. SymPy trabaja con fracciones exactas y no tiene ese problema; por eso se usa para decidir y NumPy para matrices grandes con datos medidos.

## Interpretación geométrica: vectores alineados y coplanares

Con $n=2$ y $n=3$ el criterio se ve. En el plano, dos vectores son dependientes cuando uno es múltiplo del otro, o sea, cuando están **alineados** sobre una recta por el origen; tres vectores del plano siempre son dependientes, porque $3>2$. En el espacio, dos vectores son dependientes cuando están alineados, y tres cuando son **coplanares**: caen en un mismo plano por el origen (o en una recta). Lo dice el teorema siguiente, con una herramienta de [Geometría](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html): el producto vectorial (*cross product*) $\mathbf v\times\mathbf w$ y el producto mixto (*scalar triple product*) $\mathbf u\cdot(\mathbf v\times\mathbf w)$, que es el volumen con signo del paralelepípedo que forman los tres vectores.

**Teorema 6.10** (coplanares y producto mixto). Tres vectores $\mathbf u,\mathbf v,\mathbf w$ de $\mathbb R^3$ son linealmente dependientes si y solo si $\mathbf u\cdot(\mathbf v\times\mathbf w)=0$, es decir, si y solo si son coplanares.

**Demostración · [Teorema 6.10](https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html#c06-mixto).** Si $\mathbf v$ y $\mathbf w$ son dependientes (paralelos), $\mathbf v\times\mathbf w=\mathbf 0$, el producto mixto es 0 y la lista es dependiente. Si no, $\mathbf n=\mathbf v\times\mathbf w\ne\mathbf 0$ es perpendicular a ambos, y $\operatorname{gen}\{\mathbf v,\mathbf w\}$ es el plano por el origen de normal $\mathbf n$. Entonces $\mathbf u\cdot\mathbf n=0$ equivale a que $\mathbf u$ esté en ese plano, o sea a que $\mathbf u$ sea combinación de $\mathbf v$ y $\mathbf w$. Y eso equivale a que la lista sea dependiente: si $\mathbf u=b\mathbf v+c\mathbf w$ hay una relación con coeficiente $-1$ en $\mathbf u$; y si $a\mathbf u+b\mathbf v+c\mathbf w=\mathbf 0$ no trivial, $a\ne0$ (si no, $\mathbf v,\mathbf w$ serían dependientes), y se despeja $\mathbf u$. $\blacksquare$

∎

El signo del producto mixto también dice algo: es positivo si $\mathbf u,\mathbf v,\mathbf w$ forman una terna dextrógira (como $\mathbf e_1,\mathbf e_2,\mathbf e_3$) y negativo si es levógira, de modo que intercambiar dos vectores lo cambia de signo; el laboratorio lo muestra pintando el paralelepípedo de otro color. Con $\mathbf u=(1,0,0)$, $\mathbf v=(0,1,0)$ y $\mathbf w=(1,1,0)$ el paralelepípedo es plano: $\mathbf w=\mathbf u+\mathbf v$ y el producto mixto da $0$. Con $\mathbf w=(1,1,1)$ da $1$, el volumen del cubo unidad deformado, y los tres son independientes. En general, si se ponen como columnas de una matriz de $3\times3$, el producto mixto es su determinante: el volumen se aplasta justo cuando las columnas dejan de ser independientes, igual que el área en el plano. Entre «independientes» y «dependientes» no hay un abismo sino una pendiente: un paralelepípedo casi plano, de volumen $10^{-12}$, es independiente en teoría y casi dependiente en la práctica, y ahí es donde los programas con decimales empiezan a equivocarse, como se ve en la práctica. La matriz de referencia de $3\times3$ singular tiene determinante $0$ y sus tres columnas caen en un plano por el origen.

*Diagrama: **Independientes y coplanares.** A la izquierda, tres vectores de $\mathbb R^3$ no coplanares, con el paralelepípedo de volumen no nulo; a la derecha, tres coplanares ($\mathbf w=\mathbf u+\mathbf v$), con el paralelepípedo aplastado en el plano de $\mathbf u$ y $\mathbf v$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html#06-diagrama-5))

> **Laboratorio interactivo: ¿Coplanares? Arrastra el tercer vector de R³ y mira el paralelepípedo aplastarse cuando entra al plano de los otros dos**
>
> Arrastra la punta del tercer vector. El plano de los dos primeros está sombreado; cuando el tercero entra en él, el volumen que da la lectura se hace cero y el laboratorio escribe la relación de dependencia. Los otros dos se pueden cambiar con los deslizadores.
>
> Arrastra la punta de w (o la de u o v; se mueven en el plano de la pantalla, en pasos de 0,5) o usa el selector y los deslizadores. Arrastrar en un lugar vacío gira la vista. El volumen con signo es el producto mixto u · (v × w), que es el determinante de la matriz con u, v y w como columnas.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html#06-lab-5

*Diagrama: **Cuántos vectores de $\mathbb R^3$ pueden ser independientes.** Tabla para $n=3$: con un número de vectores menor, igual o mayor que $n$, qué se puede decir (independientes o no, generan o no), con una imagen de cada caso. Con más de $n$, siempre dependientes.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html#06-diagrama-6))

*Diagrama: **Dos vectores del plano.** A la izquierda, $\mathbf u=(2,1)$ y $\mathbf v=(1,1)$: independientes, no alineados, cada punto del plano se escribe de una sola manera como $a\mathbf u+b\mathbf v$. A la derecha, $\mathbf u=(2,1)$ y $\mathbf v=(4,2)$: dependientes, alineados, solo se alcanza la recta y cada punto de ella se escribe de infinitas maneras.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html#06-diagrama-7))

*Diagrama: **Una pregunta en tres idiomas.** «¿Son independientes las columnas de $A$?» se dice igual como: $A\mathbf x=\mathbf 0$ solo tiene la solución trivial (sistemas), la forma reducida tiene un pivote por columna (Gauss) y, con $k=n$, la matriz es invertible y el paralelepípedo tiene volumen no nulo (geometría).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html#06-diagrama-8))

> **En la práctica.** **Multicolinealidad en regresión.** Al ajustar un modelo que explica una nota con las horas de estudio y de sueño, cada variable es una columna de la matriz de datos, y el método de mínimos cuadrados necesita que sus columnas sean independientes: si una variable es combinación lineal de las otras (por ejemplo, se agrega «horas de estudio más horas de sueño» como columna nueva), la matriz $X^{\mathsf T}X$ no es invertible y los coeficientes no están determinados. El caso peligroso en la práctica es el *casi*: columnas casi dependientes dan coeficientes inestables, que cambian mucho con un dato. A eso se le llama [multicolinealidad](https://en.wikipedia.org/wiki/Multicollinearity) (*multicollinearity*) y se mide con el [factor de inflación de la varianza](https://en.wikipedia.org/wiki/Variance_inflation_factor) (VIF, *variance inflation factor*); se estudia en [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/temario.html). La tabla de cinco personas con tres variables tiene rango 3: sus tres columnas son independientes.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Escribe $(7,2)$ como combinación lineal de $(1,1)$ y $(1,-1)$.

**Pista.** Plantea $a(1,1)+b(1,-1)=(7,2)$: son dos ecuaciones, $a+b=7$ y $a-b=2$.

**Solución.** Sumando y restando, $a=\tfrac92$ y $b=\tfrac52$. Comprobación: $\tfrac92(1,1)+\tfrac52(1,-1)=(7,2)$.

**Ejercicio 6.2** ★☆☆. ¿Están $(1,2,3)$ y $(1,1,1)$ en $\operatorname{gen}\{(1,0,1),(0,1,1)\}$?

**Pista.** Un vector $a(1,0,1)+b(0,1,1)$ es de la forma $(a,\,b,\,a+b)$.

**Solución.** $(1,2,3)=1\cdot(1,0,1)+2\cdot(0,1,1)$: sí. $(1,1,1)$ tendría $a=b=1$ y entonces la tercera coordenada sería $2\ne1$: no.

**Ejercicio 6.3** ★★☆. Decide si son independientes $\{(1,0,1),(0,1,1),(1,1,0)\}$ y $\{(1,2,3),(4,5,6),(7,8,9)\}$. Si no lo son, da una relación de dependencia.

**Pista.** Forma la matriz con los vectores como columnas y escalónala.

**Solución.** El primero: la matriz tiene determinante $-2\ne0$ (o tres pivotes): independientes. El segundo: la matriz es la de referencia traspuesta, tiene rango 2 y $(1,-2,1)$ da $(1,2,3)-2(4,5,6)+(7,8,9)=(0,0,0)$: dependientes.

**Ejercicio 6.4** ★★☆. ¿Para qué valores de $t$ son coplanares $(1,2,3)$, $(4,5,6)$ y $(7,8,t)$?

**Pista.** Calcula el determinante de la matriz que los tiene por filas (es el producto mixto) e iguálalo a cero.

**Solución.** $\det\begin{pmatrix}1&2&3\\4&5&6\\7&8&t\end{pmatrix}=27-3t$, que vale $0$ solo para $t=9$.

**Ejercicio 6.5** ★★☆. En $\mathcal P_2$, decide si son independientes $\{1+x,\ x+x^2,\ 1+x^2\}$ y $\{1+x,\ x+x^2,\ 1+2x+x^2\}$.

**Pista.** Escribe cada polinomio como el vector de sus coeficientes $(a_0,a_1,a_2)$.

**Solución.** El primero tiene las columnas $(1,1,0),(0,1,1),(1,0,1)$ de determinante $2\ne0$: independientes. En el segundo, $(1+x)+(x+x^2)=1+2x+x^2$: dependientes.

**Ejercicio 6.6** ★★☆. Demuestra que $\{\operatorname{sen}x,\ \operatorname{sen}2x\}$ es independiente en $C[0,2\pi]$ y que $\{1,\ \operatorname{sen}^2x,\ \cos^2x\}$ no lo es.

**Pista.** Si $a\operatorname{sen}x+b\operatorname{sen}2x=0$ para todo $x$, evalúa en $x=\tfrac\pi2$ y luego en $x=\tfrac\pi4$.

**Solución.** En $x=\tfrac\pi2$: $a\cdot1+b\cdot0=0$, así $a=0$. En $x=\tfrac\pi4$: $b\cdot1=0$. Son independientes. Para el segundo, $\operatorname{sen}^2x+\cos^2x=1$ da la relación $1\cdot1-1\cdot\operatorname{sen}^2x-1\cdot\cos^2x=0$.

**Ejercicio 6.7** ★★★. Si $\mathbf u,\mathbf v,\mathbf w$ son independientes en un espacio real, demuestra que $\mathbf u+\mathbf v,\ \mathbf v+\mathbf w,\ \mathbf u+\mathbf w$ también lo son.

**Pista.** Escribe la combinación igual a cero y agrúpala por $\mathbf u$, $\mathbf v$ y $\mathbf w$.

**Solución.** Si $a(\mathbf u+\mathbf v)+b(\mathbf v+\mathbf w)+c(\mathbf u+\mathbf w)=\mathbf 0$, agrupando $(a+c)\mathbf u+(a+b)\mathbf v+(b+c)\mathbf w=\mathbf 0$, y por independencia $a+c=a+b=b+c=0$. Sumando, $a+b+c=0$, y restando cada ecuación, $b=c=a=0$ (aquí se usa que $2\ne0$ en $\mathbb R$).

**Ejercicio 6.8** ★★★. Sean $\mathbf v_1,\dots,\mathbf v_k$ independientes y $\mathbf w=a_1\mathbf v_1+\dots+a_k\mathbf v_k$ con $a_1\ne0$. Demuestra que $\mathbf w,\mathbf v_2,\dots,\mathbf v_k$ son independientes y generan lo mismo que $\mathbf v_1,\dots,\mathbf v_k$.

**Pista.** Para el generado, despeja $\mathbf v_1$ en función de $\mathbf w$ y de los demás.

**Solución.** Generado: $\mathbf v_1=a_1^{-1}\bigl(\mathbf w-a_2\mathbf v_2-\dots-a_k\mathbf v_k\bigr)$, así que $\mathbf v_1$ está en $\operatorname{gen}\{\mathbf w,\mathbf v_2,\dots\}$, y $\mathbf w$ está en el generado de los $\mathbf v_i$; cada generado contiene los vectores del otro. Independencia: si $c\mathbf w+c_2\mathbf v_2+\dots+c_k\mathbf v_k=\mathbf 0$, al sustituir queda $ca_1\mathbf v_1+\sum_{j\ge2}(ca_j+c_j)\mathbf v_j=\mathbf 0$; por independencia $ca_1=0$, o sea $c=0$, y entonces $c_j=0$.

## Con la IA

### Prompt para la IA: Vectores a prueba

```
Te paso una lista de cuatro vectores de $\mathbb R^3$ y yo digo si son independientes. No resuelvas por mí: dime cuántos pivotes debo esperar como máximo, y cuando me equivoque muéstrame la relación de dependencia con números exactos o, si son independientes, la única solución de $A\mathbf x=\mathbf 0$, la trivial.
```

### Prompt para la IA: Mismo generado, distinta lista

```
Dame dos listas de vectores distintas de $\mathbb R^3$ que generen el mismo plano, y una tercera lista que genere un plano distinto pero casi igual. Explícame cómo decidir con Gauss si dos listas generan el mismo subespacio, y revisa mi razonamiento paso a paso.
```

## La idea clave

Un conjunto es linealmente dependiente cuando uno de sus vectores es combinación de los demás: ese vector no agrega nada al espacio generado. Con los vectores como columnas, la eliminación de Gauss lo decide, porque cada columna sin pivote es una dependencia; en el plano son vectores alineados y en el espacio, coplanares.

## Pruébate

### Pruébate

- **¿Qué es una combinación lineal de $\mathbf v_1,\dots,\mathbf v_k$?**
  Respuesta: Un vector $a_1\mathbf v_1+\dots+a_k\mathbf v_k$, con los $a_i$ escalares cualesquiera.
- **¿Qué es $\operatorname{gen}\{\mathbf v_1,\dots,\mathbf v_k\}$ y por qué es un subespacio?**
  Respuesta: El conjunto de todas sus combinaciones lineales; es cerrado bajo sumas y múltiplos, y contiene al $\mathbf 0$.
- **¿Cuándo son dependientes unos vectores?**
  Respuesta: Cuando alguna combinación con un coeficiente no nulo da el vector nulo, o sea, cuando alguno es combinación de los demás.
- **¿Cómo se decide con Gauss si las columnas de $A$ son independientes?**
  Respuesta: Si la forma escalonada reducida tiene un pivote en cada columna, lo son; cada columna sin pivote es una dependencia.
- **¿Pueden ser independientes cuatro vectores de $\mathbb R^3$?**
  Respuesta: No: hay más incógnitas que ecuaciones en $A\mathbf x=\mathbf 0$.
- **¿Qué significan geométricamente tres vectores dependientes de $\mathbb R^3$?**
  Respuesta: Que son coplanares (o alineados): el paralelepípedo que forman tiene volumen 0.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la orientación de una base y por qué el signo del determinante distingue una terna dextrógira de una levógira?
   Pista: busca «orientation of a vector space».
2. ¿Qué es la matriz de Vandermonde y cómo prueba que las potencias $1,x,x^2,\dots$ (o las exponenciales $e^{\lambda_ix}$ con $\lambda_i$ distintos) son independientes?
   Pista: busca «Vandermonde matrix linear independence».
3. ¿Qué es el wronskiano y cómo sirve para probar que unas funciones son independientes?
   Pista: busca «Wronskian linear independence».
4. ¿Qué es un matroide y cómo generaliza la idea de «independiente»?
   Pista: busca «linear matroid».
5. ¿Qué cambia si en una combinación se piden coeficientes no negativos (cono) o que sumen 1 (envolvente convexa)?
   Pista: busca «conic combination» y «convex combination».

## Para saber más

### Para saber más

- [Linear independence](https://en.wikipedia.org/wiki/Linear_independence) · la definición, los criterios y ejemplos en espacios de funciones, en inglés
- [Linear span](https://en.wikipedia.org/wiki/Linear_span) · el espacio generado y sus propiedades, en inglés
- [Linear combinations, span, and basis vectors, de 3Blue1Brown](https://www.3blue1brown.com/lessons/span) · la idea con animaciones, en inglés
- [matrix_rank de NumPy](https://numpy.org/doc/stable/reference/generated/numpy.linalg.matrix_rank.html) · cómo se decide el rango en decimales y con qué tolerancia, en inglés
- [Matrices en SymPy](https://docs.sympy.org/latest/modules/matrices/matrices.html) · rank, nullspace, rref, en inglés
