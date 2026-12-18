---
titulo: "Bases y dimensión"
curso: "Álgebra lineal"
posicion: "Capítulo 07 de 12"
url: https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Bases y dimensión

*Para decir dónde está un punto del plano basta darle dos números, y para el espacio, tres. Pero ¿por qué dos y no tres en el plano, o uno? Una base es una lista de vectores que alcanza para describir todo el espacio y a la que no le sobra nada: cada vector se escribe de una sola manera como combinación de ella, y esos coeficientes son sus coordenadas. Este capítulo demuestra el resultado que da sentido al número «dos» del plano: todas las bases de un espacio tienen el mismo tamaño, y ese tamaño es su dimensión.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Base: generar sin que sobre nada

Para dibujar cualquier color en una pantalla alcanzan tres luces, roja, verde y azul: con menos faltan colores, y con una cuarta no se gana nada que las tres no den. Los vectores funcionan igual. En el [capítulo 6](https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html) hubo dos propiedades de una lista de vectores: **generar** (llegar a todo el espacio) y ser **independiente** (que ninguno sobre). Una base las exige a la vez. Una lista que genera es un generador (*spanning set*).

**Definición 7.1** (base). Una **base** (*basis*) de un espacio vectorial $V$ es una lista ordenada $\mathcal B=\{\mathbf v_1,\dots,\mathbf v_n\}$ de vectores de $V$ que es linealmente independiente y genera $V$: $\operatorname{gen}\mathcal B=V$. La base de $\{\mathbf 0\}$ es la lista vacía.

**Ejemplo 7.2** (bases conocidas y listas que no lo son). Son bases: la canónica $\{\mathbf e_1,\dots,\mathbf e_n\}$ de $\mathbb K^n$; $\{1,x,\dots,x^n\}$ de $\mathcal P_n$ (genera por definición de polinomio, y un polinomio es el nulo solo si todos sus coeficientes lo son); las $mn$ matrices $E_{ij}$ con un 1 en la posición $(i,j)$ y ceros en las demás, de $M_{m\times n}(\mathbb K)$; y $\{1,i\}$ de $\mathbb C$ visto como espacio real. En cambio, en $\mathbb R^2$: $\{\mathbf e_1,\mathbf e_2,(1,1)\}$ genera, pero $(1,1)=\mathbf e_1+\mathbf e_2$ sobra; $\{\mathbf e_1\}$ es independiente, pero no llega a $\mathbf e_2$; y $\{(1,2),(-1,-2)\}$ ni genera ni es independiente.

*Diagrama: **Cuatro listas de vectores en $\mathbb R^2$.** Solo la primera es base: independiente y generadora. La segunda genera, pero le sobra un vector; la tercera es independiente, pero no llega a todo el plano; la cuarta, con dos vectores paralelos, falla en las dos cosas. Debajo de cada una, su generado.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#07-diagrama-1))

Una base es, a la vez, el generador más pequeño y la lista independiente más grande.

**Proposición 7.3** (base, generador mínimo, independiente máximo). Para una lista finita $\mathcal B=\{\mathbf v_1,\dots,\mathbf v_n\}$ de vectores de $V$ son equivalentes: (a) $\mathcal B$ es base de $V$; (b) $\mathcal B$ genera $V$ y, al quitarle cualquier vector, deja de generarlo; (c) $\mathcal B$ es independiente y, al agregarle cualquier vector de $V$ que no esté en ella, deja de serlo.

La idea es que «sobra algo» y «depende de los demás» son la misma frase ([dependiente $\iff$ uno es combinación de los demás](https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html)).

**Demostración · [Proposición 7.3](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-minimal).** (a)$\Rightarrow$(b): si al quitar $\mathbf v_i$ siguiera generando, $\mathbf v_i$ sería combinación de los otros y $\mathcal B$ sería dependiente. (b)$\Rightarrow$(a): $\mathcal B$ genera; si fuera dependiente, algún $\mathbf v_i$ sería combinación de los demás y quitarlo no cambiaría el generado, contra (b). (a)$\Rightarrow$(c): todo $\mathbf v\in V$ es combinación de $\mathcal B$, así que $\mathcal B\cup\{\mathbf v\}$ es dependiente. (c)$\Rightarrow$(a): sea $\mathbf v\in V$. Si $\mathbf v\in\mathcal B$, está en $\operatorname{gen}\mathcal B$ y no hay nada que probar. Si no, $\mathcal B\cup\{\mathbf v\}$ es dependiente y existe $a_1\mathbf v_1+\dots+a_n\mathbf v_n+c\,\mathbf v=\mathbf 0$ con algún coeficiente no nulo. Si $c=0$, $\mathcal B$ sería dependiente; luego $c\neq0$ y $\mathbf v=-\tfrac1c\sum a_i\mathbf v_i\in\operatorname{gen}\mathcal B$. Así $\mathcal B$ genera $V$. $\blacksquare$

∎

Decidir a qué clase pertenece una lista en $\mathbb R^3$ se reduce a contar pivotes (*pivots*, las primeras entradas no nulas de cada fila de la forma escalonada): $k$ vectores son independientes si la matriz con ellos como columnas tiene $k$ pivotes, y generan $\mathbb R^3$ si tiene tres. El laboratorio te pone a predecir antes de calcular.

> **Laboratorio interactivo: ¿Base, generador o independiente? Propón conjuntos de vectores en R³ y predice si son base, si generan sin ser base o si son independientes sin generar**
>
> La página propone, con una semilla visible, un conjunto de uno a cinco vectores de $\mathbb R^3$ (también puedes escribir los tuyos). Apuesta entre cuatro respuestas: base, genera sin ser independiente, independiente sin generar, ninguna de las dos. El espacio muestra los vectores y su generado (punto, recta, plano o todo $\mathbb R^3$), y la lectura da el rango (*rank*, el número de pivotes) por eliminación exacta. Lleva el marcador de tus aciertos.
>
> Mira los vectores (arrastrar en un lugar vacío gira la vista), apuesta y después se revela el generado. También puedes escribir los tuyos en la matriz.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#07-lab-2

## Coordenadas respecto de una base

Que una base alcance «sin que sobre nada» tiene una consecuencia concreta: cada vector se escribe de una sola manera como combinación de ella.

**Teorema 7.4** (una base da una única forma de escribir cada vector). Una lista $\mathcal B=\{\mathbf v_1,\dots,\mathbf v_n\}$ de vectores de $V$ es una base si y solo si todo $\mathbf v\in V$ se escribe **de una única manera** como $\mathbf v=a_1\mathbf v_1+\dots+a_n\mathbf v_n$.

La idea: generar es que exista alguna manera; ser independiente es que no haya dos.

**Demostración · [Teorema 7.4](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-unicidad).** Es la [Proposición 6.8](https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html#c06-unicidad) del capítulo 6 aplicada a $V=\operatorname{gen}\mathcal B$. Si $\mathcal B$ es base, genera (toda $\mathbf v$ tiene una expresión) y es independiente (la expresión es única). Recíprocamente, si toda expresión existe y es única, $\mathcal B$ genera $V$ y, por la misma proposición, es independiente. $\blacksquare$

∎

Los coeficientes únicos reciben nombre, y por eso la base tiene que ser **ordenada**: el primer coeficiente va con $\mathbf v_1$.

**Definición 7.5** (coordenadas respecto de una base). Si $\mathcal B=\{\mathbf v_1,\dots,\mathbf v_n\}$ es base de $V$ y $\mathbf v=a_1\mathbf v_1+\dots+a_n\mathbf v_n$, las **coordenadas** (*coordinates*) de $\mathbf v$ respecto de $\mathcal B$ son el vector columna

$$
[\mathbf v]_{\mathcal B}=\begin{pmatrix}a_1\\ \vdots\\ a_n\end{pmatrix}\in\mathbb K^n.
$$

Con la base canónica de $\mathbb K^n$ las coordenadas de un vector son sus propias entradas, y por eso casi nunca se notan. En otra base cambian. Sea $\mathcal B=\{(2,1),(1,1)\}$ en $\mathbb R^2$ y $\mathbf v=(3,4)$. Se buscan $a,b$ con $a(2,1)+b(1,1)=(3,4)$, es decir, el sistema $2a+b=3$, $a+b=4$, de solución $a=-1$, $b=5$. Así $[\mathbf v]_{\mathcal B}=(-1,5)$: para llegar a $(3,4)$ se retrocede una vez el primer vector y se avanza cinco veces el segundo. Con $P$ la matriz que tiene los vectores de $\mathcal B$ como columnas, $P[\mathbf v]_{\mathcal B}=\mathbf v$, de modo que $[\mathbf v]_{\mathcal B}=P^{-1}\mathbf v$ (aquí $\det P=1$ y $P^{-1}=\begin{pmatrix}1&-1\\-1&2\end{pmatrix}$).

*Diagrama: **El mismo punto, dos sistemas de coordenadas.** Izquierda: la cuadrícula canónica, donde $(3,4)$ es $3\mathbf e_1+4\mathbf e_2$. Derecha: la cuadrícula de la base $\mathcal B=\{(2,1),(1,1)\}$, donde el mismo punto se alcanza con $-1$ vez $\mathbf b_1$ y $5$ veces $\mathbf b_2$: sus coordenadas son $(-1,5)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#07-diagrama-2))

El método vale en cualquier espacio, no solo en $\mathbb K^n$. En $\mathcal P_3$ con la base $\mathcal C=\{1,\ x-1,\ (x-1)^2,\ (x-1)^3\}$, el polinomio $x^3$ se escribe $x=(x-1)+1$, luego $x^3=\bigl((x-1)+1\bigr)^3=1+3(x-1)+3(x-1)^2+(x-1)^3$, y $[x^3]_{\mathcal C}=(1,3,3,1)$: es el desarrollo de Taylor en el punto 1, visto como un cambio de coordenadas.

> **Laboratorio interactivo: Coordenadas en otra base: arrastra los vectores de una base de R² y mira la cuadrícula deformada y las coordenadas de un punto**
>
> Arrastra los dos vectores de la base (naranja) y el punto $\mathbf p$. La cuadrícula que ves es la de la base: cada cuadrito es $\mathbf b_1$ por $\mathbf b_2$. La lectura da las coordenadas de $\mathbf p$ por la fórmula $P^{-1}\mathbf p$, con fracciones. Pon los dos vectores sobre la misma recta y mira cómo deja de ser base.
>
> Arrastra los puntos naranjas (los extremos de b₁ y b₂ y el punto p) o escribe los números. La cuadrícula azul es la de la base: cada paso en ella es un b₁ o un b₂.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#07-lab-1

Pasar a coordenadas respeta las operaciones, y eso es lo que permite tratar cualquier espacio de dimensión $n$ como si fuera $\mathbb K^n$.

**Proposición 7.6** (las coordenadas respetan suma y producto). Si $\mathcal B$ es base de $V$, entonces $[\mathbf u+\mathbf v]_{\mathcal B}=[\mathbf u]_{\mathcal B}+[\mathbf v]_{\mathcal B}$ y $[c\mathbf v]_{\mathcal B}=c[\mathbf v]_{\mathcal B}$; además $\mathbf v\mapsto[\mathbf v]_{\mathcal B}$ es una biyección de $V$ en $\mathbb K^n$. En consecuencia, una lista $\mathbf w_1,\dots,\mathbf w_k$ de $V$ es independiente (o genera $V$) si y solo si lo son sus listas de coordenadas en $\mathbb K^n$.

**Demostración · [Proposición 7.6](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-coord-lineal).** Si $\mathbf u=\sum a_i\mathbf v_i$ y $\mathbf v=\sum b_i\mathbf v_i$, entonces $\mathbf u+\mathbf v=\sum(a_i+b_i)\mathbf v_i$ y $c\mathbf v=\sum(cb_i)\mathbf v_i$, y por la unicidad esas son sus coordenadas. La aplicación es inyectiva por la unicidad y sobreyectiva porque toda columna $(a_i)$ es la de $\sum a_i\mathbf v_i$. Una combinación $\sum c_j\mathbf w_j$ es $\mathbf 0$ si y solo si la misma combinación de las coordenadas es $\mathbf 0\in\mathbb K^n$ (el único vector de coordenadas nulas es $\mathbf 0$), y $\sum c_j\mathbf w_j$ recorre $V$ exactamente cuando la misma combinación recorre $\mathbb K^n$. $\blacksquare$

∎

El [capítulo 10](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html) le pondrá nombre a esto, isomorfismo, y el [capítulo 11](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html) estudiará cómo cambian las coordenadas al cambiar de base.

## El lema de reemplazo de Steinitz, con demostración

El lema de reemplazo de Steinitz (*Steinitz exchange lemma*) está en el centro de la sección. Falta responder lo que el título del capítulo promete: ¿puede un mismo espacio tener una base de dos vectores y otra de tres? En $\mathbb R^2$ ya se sabe que tres vectores siempre son dependientes: son tres incógnitas y dos ecuaciones ([más incógnitas que ecuaciones](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html)). Es el principio del palomar en versión lineal: no se pueden meter más vectores independientes que los que genera el espacio. El lema de Steinitz lo dice en general y, además, enseña a hacerlo paso a paso: cada vector independiente que entra **reemplaza** a uno del generador original.

**Lema 7.7** (lema de reemplazo de Steinitz). Sea $V=\operatorname{gen}\{\mathbf w_1,\dots,\mathbf w_m\}$ y sean $\mathbf u_1,\dots,\mathbf u_k$ vectores independientes de $V$. Entonces $k\le m$ y, renumerando los $\mathbf w$ si hace falta, $\{\mathbf u_1,\dots,\mathbf u_k,\mathbf w_{k+1},\dots,\mathbf w_m\}$ también genera $V$.

Un ejemplo antes de la demostración. En $\mathbb R^3$, con $\mathbf w_1,\mathbf w_2,\mathbf w_3$ la base canónica, sean $\mathbf u_1=(1,1,0)$ y $\mathbf u_2=(0,1,1)$. El primero se escribe $\mathbf u_1=1\,\mathbf e_1+1\,\mathbf e_2+0\,\mathbf e_3$: el coeficiente de $\mathbf e_1$ no es nulo, así que $\mathbf e_1$ se puede despejar y sale, y $\{\mathbf u_1,\mathbf e_2,\mathbf e_3\}$ genera. El segundo, $\mathbf u_2=0\,\mathbf u_1+1\,\mathbf e_2+1\,\mathbf e_3$, tiene no nulos los coeficientes de $\mathbf e_2$ y $\mathbf e_3$: sale uno de ellos, por ejemplo $\mathbf e_2$, y queda $\{\mathbf u_1,\mathbf u_2,\mathbf e_3\}$, que genera $\mathbb R^3$.

*Diagrama: **Steinitz con números.** El generador $\{\mathbf e_1,\mathbf e_2,\mathbf e_3\}$ de $\mathbb R^3$ y los independientes $\mathbf u_1=(1,1,0)$, $\mathbf u_2=(0,1,1)$. En cada paso se escribe el vector que entra con los coeficientes de la lista actual: un coeficiente no nulo señala quién puede salir (en naranja). La lista sigue generando $\mathbb R^3$ y siempre tiene tres vectores.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#07-diagrama-3))

**Demostración · [Lema 7.7](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-steinitz).** Se prueba, por inducción sobre $j=0,1,\dots,k$, que $j\le m$ y que, tras renumerar, $\{\mathbf u_1,\dots,\mathbf u_j,\mathbf w_{j+1},\dots,\mathbf w_m\}$ genera $V$. Para $j=0$ es la hipótesis. Supón cierto para $j<k$. Como $\mathbf u_{j+1}\in V$, es combinación de esa lista:

$$
\mathbf u_{j+1}=a_1\mathbf u_1+\dots+a_j\mathbf u_j+c_{j+1}\mathbf w_{j+1}+\dots+c_m\mathbf w_m.
$$

Si todos los $c_l$ fueran $0$ (en particular, si ya no quedaran $\mathbf w$, es decir, $j=m$), $\mathbf u_{j+1}$ sería combinación de $\mathbf u_1,\dots,\mathbf u_j$, contra la independencia de los $\mathbf u$. Por tanto $j<m$, o sea $j+1\le m$, y algún $c_l\neq0$; renumerando, $c_{j+1}\neq0$. Despejando,

$$
\mathbf w_{j+1}=\tfrac1{c_{j+1}}\Bigl(\mathbf u_{j+1}-\sum_{i\le j}a_i\mathbf u_i-\sum_{l>j+1}c_l\mathbf w_l\Bigr)\in\operatorname{gen}\{\mathbf u_1,\dots,\mathbf u_{j+1},\mathbf w_{j+2},\dots,\mathbf w_m\}.
$$

La lista nueva contiene todos los vectores de la anterior salvo $\mathbf w_{j+1}$, y este está en su generado; por lo tanto genera lo mismo que la anterior, que era $V$. Con $j=k$ se obtiene $k\le m$ y la lista del enunciado. $\blacksquare$

∎

*Diagrama: **El algoritmo del reemplazo.** Para cada vector independiente que entra: escribirlo con la lista actual, mirar los coeficientes de los $\mathbf w$ que quedan y sacar uno con coeficiente no nulo. Si todos fueran cero, el vector sería combinación de los $\mathbf u$ anteriores, y eso contradice la independencia: ese camino no existe.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#07-diagrama-4))

> **Laboratorio interactivo: Steinitz animado: mete uno a uno los vectores de un conjunto independiente en una base y mira cuál sale en cada paso**
>
> Elige una base $\mathbf w_1,\mathbf w_2,\mathbf w_3$ de $\mathbb R^3$ y una lista independiente de uno a tres vectores $\mathbf u$. Cada clic en «Siguiente paso» escribe el próximo $\mathbf u$ con los coeficientes de la lista actual, marca los coeficientes no nulos de los $\mathbf w$ que quedan y saca el primero de ellos. Los coeficientes salen con fracciones exactas.
>
> Cada clic mete un u en la lista y saca un w con coeficiente distinto de cero. Arrastrar en un lugar vacío gira la vista. Puedes cambiar los vectores en las matrices (W debe ser base y los u, independientes).
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#07-lab-3

La consecuencia inmediata es la cota que se buscaba.

**Corolario 7.8** (independientes frente a generadores). Si $V$ está generado por $m$ vectores, toda lista independiente de $V$ tiene a lo sumo $m$ vectores. Equivalentemente, toda lista de $V$ con más de $m$ vectores es dependiente.

Es la primera parte del lema. Por ejemplo, $\mathbb R^3$ lo generan tres vectores, así que cuatro vectores de $\mathbb R^3$ son siempre dependientes, escojas los que escojas.

## Dimensión: todas las bases tienen igual cardinal

Con la cota, el tamaño de una base deja de depender de la base.

**Teorema 7.9** (invariancia del tamaño de una base). Si $V$ tiene una base con $n$ vectores, toda base de $V$ tiene exactamente $n$ vectores.

La idea es aplicar la cota dos veces, una en cada dirección.

**Demostración · [Teorema 7.9](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-dimension).** Sean $\mathcal B$ de $n$ vectores y $\mathcal B'$ de $n'$ vectores, ambas bases. $\mathcal B$ genera $V$ y $\mathcal B'$ es independiente, así que por el [Corolario 7.8](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-cota) $n'\le n$. Intercambiando los papeles, $n\le n'$. $\blacksquare$

∎

**Definición 7.10** (dimensión). Un espacio vectorial $V$ es de **dimensión finita** si tiene una base finita, y su **dimensión** (*dimension*) $\dim V$ es el número de vectores de cualquier base. Se tiene $\dim\{\mathbf 0\}=0$.

Salen de inmediato $\dim\mathbb K^n=n$, $\dim\mathcal P_n=n+1$ y $\dim M_{m\times n}(\mathbb K)=mn$. El cuerpo importa: $\mathbb C$ tiene dimensión 1 sobre $\mathbb C$ (base $\{1\}$) y 2 sobre $\mathbb R$ (base $\{1,i\}$). Otro ejemplo: el plano $W=\{(x,y,z):x+y+z=0\}$ tiene dimensión 2, con base $\{(-1,1,0),(-1,0,1)\}$, porque $y$ y $z$ son libres y $x=-y-z$.

El teorema tiene un rendimiento enorme en la práctica: contar basta, a veces, para decidir.

**Proposición 7.11** (contar vectores en un espacio de dimensión $n$). Sea $\dim V=n$. (a) Toda lista independiente de $V$ tiene a lo sumo $n$ vectores, y toda lista que genera $V$ tiene al menos $n$. (b) Si $n$ vectores son independientes, forman una base. (c) Si $n$ vectores generan $V$, forman una base. (d) Todo subespacio $U$ de $V$ tiene dimensión finita, $\dim U\le n$, y $\dim U=n$ solo si $U=V$.

**Demostración · [Proposición 7.11](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-consecuencias).** (a) es el [Corolario 7.8](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-cota) y, para listas generadoras, la misma cota con los papeles cambiados: si $m$ vectores generan $V$, una base (que es independiente y tiene $n$ vectores) cumple $n\le m$. (b) Si $n$ vectores independientes no generaran $V$, habría un $\mathbf v\in V$ fuera de su generado y, por el [Lema 6.7](https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html#c06-agregar), $\{\mathbf u_1,\dots,\mathbf u_n,\mathbf v\}$ sería independiente: $n+1$ vectores independientes, contra (a). (c) Si $n$ vectores generadores fueran dependientes, uno sobraría y quedaría un generador de $n-1$ vectores, contra (a). (d) Las listas independientes de $U$ lo son de $V$, así que tienen a lo sumo $n$ vectores; toma una de longitud máxima $\{\mathbf u_1,\dots,\mathbf u_k\}$. Ningún $\mathbf u\in U$ queda fuera de su generado (por el [Lema 6.7](https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html#c06-agregar), agregarlo daría una lista independiente más larga), luego es base de $U$ y $\dim U=k\le n$. Si $k=n$, por (b) es base de $V$ y $U=V$. $\blacksquare$

∎

Un ejemplo. Los polinomios $1+x$, $x+x^2$, $x^2+x^3$ y $1+x^3$ son cuatro vectores de $\mathcal P_3$, que tiene dimensión 4. ¿Forman una base? Por (b) y (c), lo hacen exactamente si son independientes. En coordenadas respecto de $\{1,x,x^2,x^3\}$ son $(1,1,0,0)$, $(0,1,1,0)$, $(0,0,1,1)$ y $(1,0,0,1)$, y $(1,1,0,0)-(0,1,1,0)+(0,0,1,1)=(1,0,0,1)$: son dependientes y no son base, aunque «hay cuatro». Contar no basta, hay que ver que sean independientes.

**Corolario 7.12** (los subespacios de $\mathbb R^2$ y $\mathbb R^3$). Todo subespacio de $\mathbb K^n$ de dimensión $k$ es el generado por $k$ vectores independientes. En $\mathbb R^2$ los subespacios son $\{\mathbf 0\}$, las rectas por el origen y $\mathbb R^2$; en $\mathbb R^3$, esos mismos más los planos por el origen.

**Demostración · [Corolario 7.12](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-subespacios).** Por el [Proposición 7.11](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-consecuencias) (d), un subespacio $U$ de $\mathbb K^n$ tiene una base finita de $k=\dim U\le n$ vectores, que lo generan y son independientes. En $\mathbb R^2$, $k\in\{0,1,2\}$: con $k=0$, $U=\{\mathbf 0\}$; con $k=1$, $U=\operatorname{gen}\{\mathbf v\}$ con $\mathbf v\ne\mathbf 0$, una recta por el origen; con $k=2=n$, $U=\mathbb R^2$ por (d). En $\mathbb R^3$ se agrega $k=2$: $U=\operatorname{gen}\{\mathbf u,\mathbf v\}$ con $\mathbf u,\mathbf v$ no paralelos, un plano por el origen, y $k=3$ da $\mathbb R^3$. No hay otros, porque $k$ no puede ser mayor que $n$. $\blacksquare$

∎

Es lo que el [capítulo 5](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html) anunció al mirar los subespacios de $\mathbb R^2$.

*Diagrama: **Los subespacios de $\mathbb R^3$, por dimensión.** El único de dimensión 0 es el origen; los de dimensión 1 son las rectas por el origen, los de dimensión 2 son los planos por el origen y el único de dimensión 3 es todo el espacio. Cada uno es el generado por tantos vectores independientes como indica su dimensión.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#07-diagrama-5))

## Completar un conjunto independiente a una base

Una lista independiente que no genera puede extenderse hasta ser base, y la receta es la del lema.

**Teorema 7.13** (completar a base). Sea $V$ de dimensión finita $n$. Toda lista independiente $\mathbf u_1,\dots,\mathbf u_k$ de $V$ se completa, agregando vectores, hasta una base de $V$. Y todo conjunto finito que genera $V$ contiene una base.

**Demostración · [Teorema 7.13](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-completar).** Sea $\{\mathbf w_1,\dots,\mathbf w_n\}$ una base de $V$. Por el [Lema 7.7](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-steinitz), tras renumerar, $\{\mathbf u_1,\dots,\mathbf u_k,\mathbf w_{k+1},\dots,\mathbf w_n\}$ genera $V$. Son $n$ vectores, así que por el [Proposición 7.11](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-consecuencias) (c) forman una base: los $\mathbf u$ quedan completados con $n-k$ de los $\mathbf w$. Para la segunda afirmación, de un generador finito se va quitando, mientras haya alguno, un vector que sea combinación de los demás: el generado no cambia y el proceso termina, en una lista donde ninguno sobra, que por el [Proposición 7.3](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-minimal) es base. $\blacksquare$

∎

En $\mathbb K^n$ el procedimiento es mecánico: se prueban los vectores canónicos uno por uno y se agrega cada uno que **no** esté en el generado de la lista actual, lo que se comprueba con un pivote nuevo. Con $\mathbf u=(1,2,3)$ en $\mathbb R^3$: $\mathbf e_1$ no es múltiplo de $\mathbf u$, entra; $\mathbf e_2$ no es combinación de $\mathbf u$ y $\mathbf e_1$ (necesitaría $2a=1$ y $3a=0$), entra; ya son tres, y el determinante de $\mathbf u,\mathbf e_1,\mathbf e_2$ es $3\ne0$. Con $\{(1,1,0,0),(0,1,1,0)\}$ en $\mathbb R^4$ ocurre algo distinto: $\mathbf e_1$ entra, pero $\mathbf e_2=(1,1,0,0)-\mathbf e_1$ y $\mathbf e_3=-(1,1,0,0)+(0,1,1,0)+\mathbf e_1$ ya estaban en el generado y se saltan; entra $\mathbf e_4$. La base es $\{(1,1,0,0),(0,1,1,0),\mathbf e_1,\mathbf e_4\}$.

*Diagrama: **Completar a base con la canónica.** Se parte de la lista independiente y se prueba $\mathbf e_1,\dots,\mathbf e_n$ en orden: si el rango sube, el canónico entra; si no, ya estaba en el generado y se descarta. Al final quedan $n$ vectores independientes. A la derecha, el ejemplo de $(1,2,3)$ en $\mathbb R^3$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#07-diagrama-6))

> **Laboratorio interactivo: Completar a base: elige un vector en R³ y agrega vectores canónicos que no dependan de los anteriores hasta tener tres**
>
> Escribe un vector de $\mathbb R^3$ (o elige uno de la lista) y prueba los canónicos uno por uno. Para cada uno, la lectura da el rango antes y después y dice si entra o se descarta. El espacio dibuja la lista actual y su generado, que crece de una recta a un plano y a todo $\mathbb R^3$. Prueba con un vector con ceros, como $(0,0,5)$, y mira cuáles canónicos se descartan.
>
> Prueba los canónicos en el orden que quieras: entra solo el que no está ya en el generado. Arrastrar en un lugar vacío gira la vista.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#07-lab-4

El teorema se usa muchas veces más adelante: el [capítulo 9](https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html) lo emplea para hallar un complemento de un subespacio y el [capítulo 10](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html) para definir una transformación lineal dando sus valores en una base.

## Dimensión de la suma: dim(U + W) = dim U + dim W − dim(U ∩ W)

Dos planos de $\mathbb R^3$ que pasan por el origen suman todo el espacio y se cortan en una recta: $2+2=3+1$. La fórmula de Grassmann (*Grassmann's dimension formula*) dice que eso no es una coincidencia. Se recuerda del [capítulo 5](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html) que la suma $U+W$ de dos subespacios es el conjunto de las sumas $\mathbf u+\mathbf w$ (y es un subespacio) y que la intersección $U\cap W$ también lo es.

**Teorema 7.14** (fórmula de Grassmann). Si $U$ y $W$ son subespacios de dimensión finita de un espacio $V$, entonces

$$
\dim(U+W)=\dim U+\dim W-\dim(U\cap W).
$$

La idea: se arma una base de la suma con la base de la intersección, contada una sola vez, y lo que le falta a cada subespacio.

**Demostración · [Teorema 7.14](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-grassmann).** Sea $\{\mathbf z_1,\dots,\mathbf z_r\}$ una base de $U\cap W$. Por el [Teorema 7.13](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-completar) se completa a una base $\{\mathbf z_1,\dots,\mathbf z_r,\mathbf u_1,\dots,\mathbf u_s\}$ de $U$ y a una base $\{\mathbf z_1,\dots,\mathbf z_r,\mathbf w_1,\dots,\mathbf w_t\}$ de $W$. Se afirma que $\mathcal L=\{\mathbf z_i,\mathbf u_j,\mathbf w_l\}$ es base de $U+W$. Genera: todo $\mathbf u+\mathbf w$ es combinación de los $\mathbf z$ y $\mathbf u_j$ más los $\mathbf z$ y $\mathbf w_l$. Es independiente: si

$$
\sum\alpha_i\mathbf z_i+\sum\beta_j\mathbf u_j+\sum\gamma_l\mathbf w_l=\mathbf 0,
$$

entonces $\sum\gamma_l\mathbf w_l=-\sum\alpha_i\mathbf z_i-\sum\beta_j\mathbf u_j\in U$, y está en $W$, luego en $U\cap W$: $\sum\gamma_l\mathbf w_l=\sum\delta_i\mathbf z_i$. Como $\{\mathbf z_i,\mathbf w_l\}$ es independiente, todos los $\gamma_l$ (y los $\delta_i$) son $0$. Queda $\sum\alpha_i\mathbf z_i+\sum\beta_j\mathbf u_j=\mathbf 0$, y por la independencia de la base de $U$, $\alpha_i=\beta_j=0$. Contando, $\dim(U+W)=r+s+t=(r+s)+(r+t)-r$. $\blacksquare$

∎

*Diagrama: **Contar sin repetir.** A la izquierda, dos planos de $\mathbb R^3$ por el origen, $U$ y $W$, y su recta de intersección. A la derecha, las bases como barras: la de $U$ es $r+s$, la de $W$ es $r+t$, y la de $U+W$ junta las $r$ de la intersección una sola vez con las $s$ y las $t$ restantes.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#07-diagrama-7))

Un ejemplo con $U=\operatorname{gen}\{\mathbf e_1,\mathbf e_2\}$ y $W=\operatorname{gen}\{\mathbf e_2,\mathbf e_3\}$ en $\mathbb R^3$: $U\cap W=\operatorname{gen}\{\mathbf e_2\}$ y $U+W=\mathbb R^3$, con $3=2+2-1$. En general, dos planos distintos por el origen en $\mathbb R^3$ suman $\mathbb R^3$ y se cortan en una recta. Lo que la fórmula dice de la suma directa del [capítulo 5](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html) es inmediato: $U\cap W=\{\mathbf 0\}$ si y solo si $\dim(U+W)=\dim U+\dim W$, es decir, $U+W$ es suma directa exactamente cuando las dimensiones se suman sin pérdida.

> **Laboratorio interactivo: Dos planos en R³: mueve U y W y mira la fórmula dim(U + W) = dim U + dim W − dim(U ∩ W) con la recta de intersección marcada**
>
> Cada subespacio es un plano (o una recta) por el origen, definido por su perpendicular (o su dirección) con dos ángulos. Mueve los deslizadores o usa los botones de casos. La recta de intersección sale en verde y la lectura llena la fórmula con las dimensiones calculadas. Prueba a dejar los dos planos iguales y mira cómo cambia la cuenta.
>
> Cada subespacio se define con dos ángulos: la perpendicular (si es un plano) o la dirección (si es una recta). Los ángulos van de 15° en 15°, y así se pueden alcanzar los casos especiales. Arrastrar en un lugar vacío gira la vista.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#07-lab-5

### Práctica (en la terminal): Coordenadas, bases y la fórmula de Grassmann con SymPy

Vas a calcular las coordenadas de un vector en otra base, a clasificar listas de vectores con el rango, a completar a base con vectores canónicos y a comprobar la fórmula de Grassmann. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `algebra-lineal`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve a esa práctica y créala antes.

```
# Windows
cd $HOME\algebra-lineal
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal
source .venv/bin/activate
```

1. Guarda este programa como `bases.py` dentro de `algebra-lineal`.

```
"""Bases, coordenadas, completar a base y la fórmula de Grassmann con SymPy.

Uso: python bases.py
"""
from sympy import Matrix

# 1. Coordenadas de (3, 4) en la base B = {(2, 1), (1, 1)}.
# Las columnas de P son los vectores de B: P [v]_B = v.
P = Matrix([[2, 1], [1, 1]])
v = Matrix([3, 4])
print("det P =", P.det(), " rango =", P.rank())
print("[v]_B =", list(P.solve(v)))

# 2. ¿Base, generador o independiente? Se decide con el rango.
def clasifica(vectores):
    A = Matrix.hstack(*vectores)       # un vector por columna
    n, k = A.shape
    r = A.rank()
    if r == k and r == n:
        return "base"
    if r == n:
        return "genera, pero no es independiente"
    if r == k:
        return "es independiente, pero no genera"
    return "ni genera ni es independiente"

e1, e2, e3 = Matrix([1, 0, 0]), Matrix([0, 1, 0]), Matrix([0, 0, 1])
conjuntos = {
    "{e1, e2, e3}": [e1, e2, e3],
    "{e1, e2, e1+e2, e3}": [e1, e2, e1 + e2, e3],
    "{e1, e2}": [e1, e2],
    "{e1, 2e1}": [e1, 2 * e1],
}
for nombre, c in conjuntos.items():
    print(nombre, "->", clasifica(c))

# 3. Completar a base agregando vectores canónicos que no dependan de los anteriores.
def completar(vectores):
    base = list(vectores)
    n = len(vectores[0])
    for i in range(n):
        e = Matrix([1 if j == i else 0 for j in range(n)])
        if Matrix.hstack(*base, e).rank() > Matrix.hstack(*base).rank():
            base.append(e)
            print("  agrego e%d" % (i + 1))
        else:
            print("  e%d ya está en el generado: no lo agrego" % (i + 1))
    return base

print("Completar {(1,2,3)} en R^3:")
b = completar([Matrix([1, 2, 3])])
print("  det =", Matrix.hstack(*b).det())

print("Completar {(1,1,0,0), (0,1,1,0)} en R^4:")
b = completar([Matrix([1, 1, 0, 0]), Matrix([0, 1, 1, 0])])
print("  det =", Matrix.hstack(*b).det())

# 4. Grassmann: dim(U + W) = dim U + dim W - dim(interseccion).
U = Matrix.hstack(Matrix([1, 0, 1, 0]), Matrix([0, 1, 0, 1]))
W = Matrix.hstack(Matrix([1, 1, 1, 1]), Matrix([1, 0, 0, 0]))
dimU, dimW = U.rank(), W.rank()
dimSuma = Matrix.hstack(U, W).rank()
# U a = W b  <=>  [U | -W] (a, b) = 0; los vectores U a recorren la interseccion
soluciones = Matrix.hstack(U, -W).nullspace()
interseccion = [U * s[:2, :] for s in soluciones]
dimInter = Matrix.hstack(*interseccion).rank() if interseccion else 0
print("dim U =", dimU, " dim W =", dimW, " dim(U+W) =", dimSuma, " dim(interseccion) =", dimInter)
print("La interseccion tiene base:", [list(w) for w in interseccion])
print("¿Grassmann?", dimSuma == dimU + dimW - dimInter)
```

2. Córrelo:

```
# Windows
python bases.py

# macOS y Linux
python3 bases.py
```

En esta máquina, la salida fue:

```
det P = 1  rango = 2
[v]_B = [-1, 5]
{e1, e2, e3} -> base
{e1, e2, e1+e2, e3} -> genera, pero no es independiente
{e1, e2} -> es independiente, pero no genera
{e1, 2e1} -> ni genera ni es independiente
Completar {(1,2,3)} en R^3:
  agrego e1
  agrego e2
  e3 ya está en el generado: no lo agrego
  det = 3
Completar {(1,1,0,0), (0,1,1,0)} en R^4:
  agrego e1
  e2 ya está en el generado: no lo agrego
  e3 ya está en el generado: no lo agrego
  agrego e4
  det = 1
dim U = 2  dim W = 2  dim(U+W) = 3  dim(interseccion) = 1
La interseccion tiene base: [[1, 1, 1, 1]]
¿Grassmann? True
```

**Qué observar:** las coordenadas de $(3,4)$ en la base $\{(2,1),(1,1)\}$ salen $(-1,5)$, como a mano. El rango decide a qué clase pertenece cada lista: la que tiene un vector de sobra genera sin ser independiente, y $\{\mathbf e_1,2\mathbf e_1\}$ no es nada de las dos. Al completar $\{(1,1,0,0),(0,1,1,0)\}$, $\mathbf e_2$ y $\mathbf e_3$ no entran porque ya estaban en el generado, y el determinante final distinto de cero confirma que es base. En la fórmula, $\dim(U+W)=3$ es $2+2-1$, y la base de la intersección sale $(1,1,1,1)$.

## Espacios de dimensión infinita (la existencia de base usa el lema de Zorn de Lógica y conjuntos)

No todos los espacios tienen una base finita. Si $V$ no es de dimensión finita se llama de **dimensión infinita**. El ejemplo más simple es el espacio $\mathcal P$ de **todos** los polinomios.

**Proposición 7.15** (un espacio de dimensión infinita). El espacio $\mathcal P$ de todos los polinomios no es de dimensión finita. Tampoco lo son el espacio de sucesiones $\mathbb R^{\mathbb N}$ ni el de funciones continuas $C[a,b]$.

**Demostración · [Proposición 7.15](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-infinita).** Para cada $n$, $\{1,x,\dots,x^n\}$ es una lista independiente de $\mathcal P$ con $n+1$ vectores. Si $\mathcal P$ estuviera generado por $m$ vectores, el [Corolario 7.8](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-cota) daría $n+1\le m$ para todo $n$, lo cual es absurdo. En $\mathbb R^{\mathbb N}$, las sucesiones $\mathbf e^{(k)}$ con un $1$ en el lugar $k$ y ceros en los demás son independientes para todo $k$, y el mismo argumento sirve. Como $\mathcal P$ es subespacio de $C[a,b]$, si este tuviera dimensión finita también la tendría $\mathcal P$, por el [Proposición 7.11](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-consecuencias) (d). $\blacksquare$

∎

En estos espacios ya no basta una lista finita, y lo que se llama base es una familia infinita: $\{1,x,x^2,\dots\}$ es base de $\mathcal P$, porque cada polinomio es una combinación **finita** de potencias. Hay que ser cuidadoso con esa palabra: una combinación lineal siempre tiene finitos términos, y por eso $\{\mathbf e^{(k)}\}$ **no** es base de $\mathbb R^{\mathbb N}$: la sucesión constante $(1,1,1,\dots)$ no es combinación finita de ellas. ¿Tiene entonces $\mathbb R^{\mathbb N}$ una base? Sí, por el lema de Zorn (*Zorn's lemma*, de Lógica y conjuntos), pero nadie puede escribirla.

**Teorema 7.16** (todo espacio vectorial tiene una base (con el lema de Zorn)). Todo espacio vectorial tiene una base. Más aún, todas sus bases tienen el mismo cardinal (la misma «cantidad», finita o infinita, de vectores).

La idea es tomar una lista independiente «lo más grande posible» y ver que genera, igual que en el [Proposición 7.3](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-minimal). Con infinitos vectores no se puede «seguir agregando hasta terminar»: el lema de Zorn garantiza que existe una máxima.

**Demostración · [Teorema 7.16](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-zorn).** *Esquema.* Sea $\mathcal F$ la familia de los subconjuntos independientes de $V$, ordenada por inclusión. $\mathcal F\neq\emptyset$ (contiene a $\emptyset$). Toda cadena $\mathcal C\subseteq\mathcal F$ tiene una cota superior, su unión $\bigcup\mathcal C$: es independiente porque una relación de dependencia usa finitos vectores, y esos finitos vectores ya están todos en un mismo miembro de la cadena. El **lema de Zorn** ([Lógica y conjuntos, capítulo 12](https://aaramirez.github.io/mate-logica-y-conjuntos/12-axioma-de-eleccion.html)) da entonces un elemento maximal $\mathcal B$, y por el argumento de (c)$\Rightarrow$(a) del [Proposición 7.3](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-minimal) genera $V$. La igualdad de cardinales de todas las bases se prueba con aritmética de cardinales y se omite. $\blacksquare$

∎

Que todo espacio vectorial tenga una base equivale al axioma de elección, y la demostración no construye la base: nadie puede escribir una base de $\mathbb R^{\mathbb N}$ ni de $\mathbb R$ como espacio sobre $\mathbb Q$ (la llamada base de Hamel, *Hamel basis*). Por eso el curso se concentra en la dimensión finita, donde las bases se construyen con las manos.

*Diagrama: **Dimensión de espacios conocidos.** Cada uno con una base. Los cuatro de arriba tienen dimensión finita; los tres de abajo, infinita. En estos, la base es una familia infinita (o ni siquiera se puede escribir).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#07-diagrama-8))

*Diagrama: **Cómo llegó la idea de dimensión.** Grassmann inventa el álgebra de espacios de cualquier dimensión en 1844; Peano da en 1888 la definición axiomática de espacio vectorial; Hamel prueba en 1905 que $\mathbb R$ tiene una base sobre $\mathbb Q$ usando la elección; Steinitz formaliza en 1913 el lema de reemplazo, que prueba la invariancia de la dimensión en general, y Zorn publica su lema en 1935.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#07-diagrama-9))

> **En la práctica.** **Formatos de color.** Un píxel de una foto en color es un vector de tres coordenadas: cuánto hay de rojo, de verde y de azul (en inglés *red, green, blue*, de ahí la sigla RGB), es decir, sus coordenadas respecto de la base de las tres luces de la pantalla. Que sean tres no es capricho: el ojo humano tiene tres tipos de conos sensibles a la luz, y por eso el espacio de colores que percibimos se describe con tres números. Pero esa base no es la única. Los compresores de imagen y de video, como JPEG (Joint Photographic Experts Group), pasan cada píxel a otra base, la llamada YCbCr: una coordenada de luminosidad (Y, que en el estándar de JPEG vale $0{,}299R+0{,}587G+0{,}114B$) y dos de color (Cb y Cr, la diferencia del azul y la del rojo respecto de la luminosidad). La razón es práctica: el ojo es mucho más sensible a la luminosidad que al matiz, así que se pueden guardar menos datos de las dos coordenadas de color sin que se note. Pasar de una base a otra es multiplicar por una matriz invertible, justo lo del [capítulo 11](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html), y volver es multiplicar por su inversa.

## Ejercicios

**Ejercicio 7.1** ★☆☆. ¿Es $\{(1,2,0),(0,1,1),(1,3,1)\}$ una base de $\mathbb R^3$? Si no lo es, di qué falla.

**Pista.** Mira si el tercer vector es combinación de los dos primeros.

**Solución.** No. $(1,3,1)=(1,2,0)+(0,1,1)$, así que la lista es dependiente. Como tiene tres vectores y $\dim\mathbb R^3=3$, tampoco genera: una lista de $n$ vectores en un espacio de dimensión $n$ es base si y solo si es independiente.

**Ejercicio 7.2** ★☆☆. Halla las coordenadas de $(5,-1)$ respecto de la base $\mathcal B=\{(1,1),(1,-1)\}$ de $\mathbb R^2$.

**Pista.** Resuelve $a(1,1)+b(1,-1)=(5,-1)$.

**Solución.** $a+b=5$ y $a-b=-1$ dan $a=2$ y $b=3$: $[\mathbf v]_{\mathcal B}=(2,3)$. Comprobación: $2(1,1)+3(1,-1)=(5,-1)$.

**Ejercicio 7.3** ★☆☆. Halla la dimensión y una base del subespacio $W=\{(x,y,z,w)\in\mathbb R^4: x+y=0,\ z=w\}$.

**Pista.** Despeja las variables que quedan determinadas y deja libres las otras.

**Solución.** Con $y$ y $w$ libres, $x=-y$ y $z=w$: $(x,y,z,w)=y(-1,1,0,0)+w(0,0,1,1)$. Una base es $\{(-1,1,0,0),(0,0,1,1)\}$ y $\dim W=2$.

**Ejercicio 7.4** ★★☆. Completa $\{(1,1,0,0),(0,1,1,0)\}$ a una base de $\mathbb R^4$ con vectores canónicos, diciendo cuáles canónicos descartas y por qué.

**Pista.** Prueba $\mathbf e_1,\mathbf e_2,\mathbf e_3,\mathbf e_4$ en orden y pregunta, para cada uno, si ya está en el generado de la lista.

**Solución.** $\mathbf e_1$ entra. $\mathbf e_2=(1,1,0,0)-\mathbf e_1$ ya está en el generado de $\{(1,1,0,0),(0,1,1,0),\mathbf e_1\}$: se descarta. $\mathbf e_3=-(1,1,0,0)+(0,1,1,0)+\mathbf e_1$ también. $\mathbf e_4$ no está (los tres vectores tienen cuarta coordenada $0$): entra. La base es $\{(1,1,0,0),(0,1,1,0),\mathbf e_1,\mathbf e_4\}$.

**Ejercicio 7.5** ★★☆. Con la base canónica $\mathbf e_1,\mathbf e_2,\mathbf e_3$ de $\mathbb R^3$ y los independientes $\mathbf u_1=(0,2,1)$, $\mathbf u_2=(1,1,1)$, aplica dos pasos del lema de Steinitz y di qué vector canónico sale en cada uno.

**Pista.** Escribe $\mathbf u_1$ con los coeficientes de la lista actual; después, $\mathbf u_2$ con los de la lista nueva. Un coeficiente nulo no deja salir a ese vector.

**Solución.** $\mathbf u_1=0\,\mathbf e_1+2\,\mathbf e_2+1\,\mathbf e_3$: $\mathbf e_1$ no puede salir, pero $\mathbf e_2$ sí; sale $\mathbf e_2$ y queda $\{\mathbf e_1,\mathbf u_1,\mathbf e_3\}$. Ahora $\mathbf u_2=1\,\mathbf e_1+\tfrac12\mathbf u_1+\tfrac12\mathbf e_3$: pueden salir $\mathbf e_1$ o $\mathbf e_3$ (no $\mathbf u_1$, que ya entró). Si sale $\mathbf e_1$, queda $\{\mathbf u_1,\mathbf u_2,\mathbf e_3\}$, que genera: su determinante es $-2\neq0$.

**Ejercicio 7.6** ★★☆. Sean $U=\operatorname{gen}\{(1,0,1,0),(0,1,0,1)\}$ y $W=\operatorname{gen}\{(1,1,1,1),(1,0,0,0)\}$ en $\mathbb R^4$. Halla $\dim(U\cap W)$ y $\dim(U+W)$.

**Pista.** Observa que $(1,1,1,1)$ es suma de los dos vectores de $U$. Después usa la fórmula de Grassmann o resuelve $a\mathbf u_1+b\mathbf u_2=c(1,1,1,1)+d(1,0,0,0)$.

**Solución.** Un vector de $U$ es $(a,b,a,b)$ y uno de $W$ es $(c+d,c,c,c)$. Igualando: $b=c$, $a=c$ y $a=c+d$, luego $d=0$ y $a=b=c$: $U\cap W=\operatorname{gen}\{(1,1,1,1)\}$, de dimensión 1. Por Grassmann, $\dim(U+W)=2+2-1=3$.

**Ejercicio 7.7** ★★☆. ¿Forman una base de $\mathcal P_3$ los polinomios $1+x$, $x+x^2$, $x^2+x^3$ y $1+x^3$? Justifícalo con coordenadas.

**Pista.** Escribe las coordenadas respecto de $\{1,x,x^2,x^3\}$ y busca una relación entre ellas.

**Solución.** No. Las coordenadas son $(1,1,0,0)$, $(0,1,1,0)$, $(0,0,1,1)$ y $(1,0,0,1)$, y el primero menos el segundo más el tercero es el cuarto: $(1+x)-(x+x^2)+(x^2+x^3)=1+x^3$. Son dependientes, y no forman base aunque sean cuatro en un espacio de dimensión 4.

**Ejercicio 7.8** ★★★. Sean $U$ y $W$ subespacios de $\mathbb R^n$ con $\dim U=p$ y $\dim W=q$. Demuestra que si $p+q>n$, existe un vector no nulo en $U\cap W$.

**Pista.** Usa la fórmula de Grassmann y la cota $\dim(U+W)\le n$.

**Solución.** Por Grassmann, $\dim(U\cap W)=p+q-\dim(U+W)\ge p+q-n>0$, porque $U+W$ es un subespacio de $\mathbb R^n$ y su dimensión es a lo sumo $n$ por el [Proposición 7.11](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-consecuencias) (d). Una intersección de dimensión positiva contiene vectores no nulos. (Por ejemplo, dos planos en $\mathbb R^3$: $2+2>3$, y se cortan en una recta.)

**Ejercicio 7.9** ★★★. Demuestra que el subespacio $\mathcal P$ de todos los polinomios no tiene una base finita, usando solo el lema de Steinitz.

**Pista.** Si tuviera una base de $m$ vectores, genera. ¿Cuántos polinomios independientes puedes dar?

**Solución.** Si $\mathcal P$ tuviera una base de $m$ vectores, esa base lo generaría. Pero $\{1,x,\dots,x^m\}$ son $m+1$ polinomios independientes, y por el [Corolario 7.8](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html#c07-cota) serían a lo sumo $m$: contradicción.

## Con la IA

### Prompt para la IA: Comprobar mi base

```
Te voy a dar un subespacio de $\mathbb R^4$ descrito con ecuaciones y una lista de vectores que propongo como base. No me des la respuesta: dime si la lista es independiente, si genera el subespacio y si el número de vectores coincide con la dimensión. Si falla, dime qué propiedad es la que falla y pídeme que la corrija yo.
```

### Prompt para la IA: Steinitz paso a paso

```
Dame una base de $\mathbb R^3$ y una lista de dos vectores independientes, y guíame con preguntas para meterlos uno por uno en la base, diciendo cuál sale en cada paso. Después hazme explicar por qué, si un vector entrante tuviera todos los coeficientes nulos en los $\mathbf w$ que quedan, habría una contradicción.
```

## La idea clave

Una base es una lista independiente que genera, y por eso da a cada vector coordenadas únicas. El lema de Steinitz muestra que una lista independiente nunca es más larga que una que genera, y de ahí que todas las bases tengan el mismo tamaño: la dimensión es el número de coordenadas que hacen falta, y no depende de la base elegida.

## Pruébate

### Pruébate

- **¿Qué dos condiciones tiene que cumplir una lista de vectores para ser base?**
  Respuesta: Ser linealmente independiente y generar el espacio.
- **¿Por qué un vector tiene coordenadas únicas respecto de una base?**
  Respuesta: Porque generar da la existencia de la combinación y ser independiente da su unicidad: dos expresiones distintas darían una relación de dependencia.
- **¿Qué dice la parte que importa del lema de Steinitz?**
  Respuesta: Que si $m$ vectores generan $V$, toda lista independiente de $V$ tiene a lo sumo $m$ vectores.
- **En un espacio de dimensión 5, ¿basta con que 5 vectores generen para que sean base?**
  Respuesta: Sí: 5 generadores en dimensión 5 son independientes, porque si no, uno sobraría y quedarían 4 generando.
- **Dos planos distintos por el origen en $\mathbb R^3$, ¿qué dimensión tiene su intersección?**
  Respuesta: 1, porque $\dim(U\cap W)=2+2-3$ (la suma de dos planos distintos es todo $\mathbb R^3$).
- **¿Qué se sabe de las bases de $\mathbb R^{\mathbb N}$?**
  Respuesta: Existe una por el lema de Zorn, pero no se puede escribir ninguna.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una base de Hamel de $\mathbb R$ como espacio sobre $\mathbb Q$ y por qué con ella se construyen funciones aditivas que no son continuas?
   Pista: busca «Hamel basis Cauchy functional equation».
2. ¿Qué es una base ortonormal y por qué las coordenadas respecto de ella se calculan con productos escalares en vez de resolver un sistema?
   Pista: busca «orthonormal basis coordinates inner product».
3. ¿Qué base de $\mathcal P_n$ usan los programas para interpolar datos y por qué la de potencias $\{1,x,\dots,x^n\}$ es mala numéricamente?
   Pista: busca «Lagrange basis Vandermonde ill-conditioned».
4. ¿Cómo es una base de un espacio de matrices simétricas y cuál es su dimensión?
   Pista: busca «dimension of the space of symmetric matrices».
5. ¿Qué es la dimensión de una variedad y en qué se parece a la dimensión de un espacio vectorial?
   Pista: busca «manifold dimension tangent space».

## Para saber más

### Para saber más

- [Linear combinations, span, and basis vectors, de 3Blue1Brown](https://www.3blue1brown.com/lessons/span) · base y generado con animaciones, en inglés
- [Basis (linear algebra)](https://en.wikipedia.org/wiki/Basis_(linear_algebra)) · definiciones, ejemplos y la existencia de bases, en inglés
- [Steinitz exchange lemma](https://en.wikipedia.org/wiki/Steinitz_exchange_lemma) · el enunciado y su historia, en inglés
- [Hamel basis](https://en.wikipedia.org/wiki/Hamel_basis) · las bases de espacios de dimensión infinita, en inglés
- [Linear Algebra Done Right, de Sheldon Axler](https://linear.axler.net/) · libro de acceso abierto que construye la teoría desde la dimensión, en inglés
- [Álgebra lineal con NumPy](https://numpy.org/doc/stable/reference/routines.linalg.html) · matrix_rank, solve y las demás funciones que usan las prácticas, en inglés
