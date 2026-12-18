---
titulo: "Espacios y subespacios vectoriales"
curso: "Álgebra lineal"
posicion: "Capítulo 05 de 12"
url: https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Espacios y subespacios vectoriales

*Sumar flechas y estirarlas es lo único que se hace con los vectores del plano. Si un conjunto de objetos, sean polinomios, matrices o funciones, admite esas dos operaciones con las mismas reglas, todo lo que se sabe de flechas vale para ellos. Ese conjunto es un espacio vectorial, y sus partes que no se salen de él al sumar y estirar, los subespacios, son lo que el resto del curso va a medir, generar y comparar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Del plano y el espacio a Rⁿ

En [Geometría](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html) un vector del plano es una flecha, y con las flechas se hacen solo dos cosas: sumarlas, poniendo una a continuación de la otra, y estirarlas o encogerlas por un número. En el [espacio](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html) es igual, con tres coordenadas. Geometría escribe $\vec u$ para una flecha; este curso escribe $\mathbf u$ en negrita, y lo usa también para objetos que no son flechas.

> **Imagínalo así.** Piensa en mezclar pinturas. Da igual de qué esté hecha cada una: lo que importa es que puedes mezclar dos y obtener otra, y que puedes diluir o concentrar cualquiera. Un espacio vectorial es cualquier colección de objetos con esas dos operaciones y con las reglas que cabe esperar de ellas, y por eso todo lo que se demuestre con solo esas reglas vale para todos a la vez.

El primer paso es quedarse con las coordenadas. Un vector del plano es un par $(x,y)$, uno del espacio una terna, y nada impide usar cinco, cien o un millón de números.

**Definición 5.1** (el espacio Kⁿ). Sea $\mathbb K$ el cuerpo (*field*: un conjunto de números donde se suma, se resta, se multiplica y se divide con las reglas de siempre) de los escalares, que en este curso es $\mathbb R$ o $\mathbb C$ (la definición general de cuerpo está en [Álgebra abstracta](https://aaramirez.github.io/mate-algebra/temario.html)). $\mathbb K^n$ es el conjunto de las listas $\mathbf x=(x_1,\dots,x_n)$ de $n$ escalares, con la suma y el producto por escalares hechos coordenada a coordenada:

$$
(x_1,\dots,x_n)+(y_1,\dots,y_n)=(x_1+y_1,\dots,x_n+y_n),\qquad a(x_1,\dots,x_n)=(ax_1,\dots,ax_n).
$$

Se escriben en fila en el texto, pero cuando se multiplican por una matriz son **columnas**. El vector nulo es $\mathbf 0=(0,\dots,0)$ y la base canónica (*standard basis*) es $\mathbf e_1,\dots,\mathbf e_n$, donde $\mathbf e_i$ tiene un $1$ en la posición $i$ y ceros en las demás.

Con $n=2$ y $n=3$ vuelven las flechas. Con $n$ grande aparecen los datos. En la tabla de cinco personas, con las horas de estudio, de sueño y la nota, cada **columna** es un vector de $\mathbb R^5$: las horas de estudio son $(10,4,8,2,6)$ y las de sueño $(7,8,6,9,5)$. Sumarlas o multiplicarlas por 2 tiene sentido (el total de horas, las horas dobles), y no hay ninguna flecha que dibujar.

**Ejemplo 5.2** (operar con los datos). Con $\mathbf e=(10,4,8,2,6)$ (estudio) y $\mathbf s=(7,8,6,9,5)$ (sueño), $\mathbf e+\mathbf s=(17,12,14,11,11)$ y $2\mathbf e=(20,8,16,4,12)$. También hay espacios sobre $\mathbb C$: en $\mathbb C^2$, $i\,(1,i)=(i,-1)$. Y $\mathbb C^n$ puede mirarse como espacio sobre $\mathbb R$ (solo se permiten escalares reales), con el doble de «direcciones»: el cuerpo de los escalares es parte de la definición, y cambiarlo cambia el espacio.

*Diagrama: **De la flecha al espacio abstracto.** Cuatro escalones: la flecha del plano, la terna del espacio, la lista de $n$ números y, al final, cualquier conjunto con una suma y un producto por escalares que cumplan las mismas reglas. Cada escalón conserva solo lo que el siguiente necesita.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html#05-diagrama-1))

## Los axiomas de espacio vectorial sobre un cuerpo

La lista de reglas que cumplen la suma y el producto por escalares en $\mathbb K^n$ es corta, y es la que se exige a cualquier otro conjunto.

**Definición 5.3** (espacio vectorial). Un **espacio vectorial** (*vector space*) sobre $\mathbb K$ es un conjunto $V$ con una **suma** $V\times V\to V$ y un **producto por escalares** $\mathbb K\times V\to V$ tales que, para todos $\mathbf u,\mathbf v,\mathbf w\in V$ y $a,b\in\mathbb K$:

1. $\mathbf u+\mathbf v=\mathbf v+\mathbf u$ (conmutativa);
2. $(\mathbf u+\mathbf v)+\mathbf w=\mathbf u+(\mathbf v+\mathbf w)$ (asociativa);
3. existe $\mathbf 0\in V$ con $\mathbf v+\mathbf 0=\mathbf v$ (vector nulo);
4. para cada $\mathbf v$ existe $-\mathbf v$ con $\mathbf v+(-\mathbf v)=\mathbf 0$ (opuesto);
5. $a(\mathbf u+\mathbf v)=a\mathbf u+a\mathbf v$;
6. $(a+b)\mathbf v=a\mathbf v+b\mathbf v$;
7. $a(b\mathbf v)=(ab)\mathbf v$;
8. $1\mathbf v=\mathbf v$.

Los elementos de $V$ se llaman **vectores** y los de $\mathbb K$, **escalares**.

Los cuatro primeros hablan solo de la suma; los otros cuatro ligan la suma con el producto. $\mathbb K^n$ los cumple todos porque cada uno se reduce, coordenada a coordenada, a una propiedad de los números. Que los ocho hacen falta lo muestran los contraejemplos. En $\mathbb R^2$ con la suma de siempre y el producto $a(x,y)=(ax,0)$ valen los siete primeros, pero $1(x,y)=(x,0)\ne(x,y)$: falla el octavo, que parecía inofensivo. Y en $\mathbb R^2$ con el producto de siempre y la suma inventada $(a,b)\oplus(c,d)=(a+c,\,0)$ fallan dos. El 3: no hay vector nulo, porque $(a,b)\oplus(e,f)=(a+e,0)$ nunca vale $(a,b)$ si $b\ne0$; con él, el 4 pierde sentido, pues sin nulo no hay a qué igualar $\mathbf v\oplus(-\mathbf v)$. Y el 6: $(s+t)(a,b)$ conserva la segunda coordenada, $(s+t)b$, mientras que $s\mathbf v\oplus t\mathbf v$ la anula. Los demás (1, 2, 5, 7 y 8) sí valen. El laboratorio 2 busca por ti los axiomas que se rompen.

> **Laboratorio interactivo: Una suma inventada: con (a, b) ⊕ (c, d) = (a + c, 0) en R², el laboratorio busca los axiomas de espacio vectorial que fallan**
>
> Elige vectores y escalares (o pide otros al azar) y mira, axioma por axioma, los dos lados de cada igualdad. El botón «Buscar un contraejemplo» recorre vectores pequeños hasta dar con uno que rompe el axioma. Compara con la suma de siempre.
>
> La tabla compara, para tus vectores y escalares, los dos lados de cada axioma. «Buscar un contraejemplo» recorre vectores pequeños hasta encontrar uno que rompe el primer axioma que aún no falló. El axioma 3 se prueba con el candidato (0, 0); ningún otro sirve, porque el resultado de ⊕ siempre tiene segunda coordenada 0. El axioma 4 se marca con ⚠: su igualdad sale, pero sin nulo no tiene sentido. Con la suma inventada fallan el 3 y el 6.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html#05-lab-2

Con solo los axiomas se demuestran las propiedades que uno daría por obvias.

**Proposición 5.4** (consecuencias de los axiomas). En todo espacio vectorial $V$: (a) el vector nulo y el opuesto de cada vector son únicos; (b) $0\mathbf v=\mathbf 0$ y $a\mathbf 0=\mathbf 0$; (c) $(-1)\mathbf v=-\mathbf v$; (d) si $a\mathbf v=\mathbf 0$, entonces $a=0$ o $\mathbf v=\mathbf 0$.

**Demostración · [Proposición 5.4](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html#c05-basicas).** (b) Por el axioma 6, $0\mathbf v=(0+0)\mathbf v=0\mathbf v+0\mathbf v$; al sumar $-(0\mathbf v)$ a los dos lados queda $\mathbf 0=0\mathbf v$. Igual, por el 5, $a\mathbf 0=a(\mathbf 0+\mathbf 0)=a\mathbf 0+a\mathbf 0$, y se cancela. (a) Si $\mathbf w$ cumple $\mathbf v+\mathbf w=\mathbf 0$, entonces $\mathbf w=\mathbf w+\mathbf 0=\mathbf w+(\mathbf v+(-\mathbf v))=(\mathbf w+\mathbf v)+(-\mathbf v)=\mathbf 0+(-\mathbf v)=-\mathbf v$, donde el axioma 1 da $\mathbf w+\mathbf v=\mathbf v+\mathbf w=\mathbf 0$ y también $\mathbf 0+(-\mathbf v)=(-\mathbf v)+\mathbf 0=-\mathbf v$: el opuesto es único, y el mismo argumento con dos vectores nulos da que solo hay uno. (c) $\mathbf v+(-1)\mathbf v=1\mathbf v+(-1)\mathbf v=(1-1)\mathbf v=0\mathbf v=\mathbf 0$, y por (a) $(-1)\mathbf v=-\mathbf v$. (d) Si $a\ne0$, $\mathbf v=1\mathbf v=(a^{-1}a)\mathbf v=a^{-1}(a\mathbf v)=a^{-1}\mathbf 0=\mathbf 0$. $\blacksquare$

∎

*Diagrama: **Los ocho axiomas, en dos grupos.** A la izquierda, los cuatro de la suma (conmutativa, asociativa, nulo, opuesto), cada uno con su ejemplo numérico en $\mathbb R^2$. A la derecha, los cuatro que ligan escalares y suma (dos distributivas, asociativa mixta y $1\mathbf v=\mathbf v$).* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html#05-diagrama-2))

## Ejemplos: polinomios, matrices, funciones y sucesiones

La palabra «vector» deja de significar «flecha». Los ejemplos que acompañan al curso:

- **Polinomios.** $\mathcal P_n$ es el conjunto de los polinomios de grado a lo sumo $n$, con coeficientes en $\mathbb K$, con la suma de polinomios y el producto por un número. El nulo es el polinomio $0$. Ojo: los polinomios de grado *exactamente* $n$ no forman un espacio, porque $x^3+x$ y $-x^3$ tienen grado 3 y su suma, $x$, no.
- **Matrices.** $M_{m\times n}(\mathbb K)$, con la suma entrada a entrada y el producto de una matriz por un escalar; el nulo es la matriz $O$.
- **Funciones.** $C[a,b]$, las funciones continuas de $[a,b]$ en $\mathbb R$, con $(f+g)(x)=f(x)+g(x)$ y $(af)(x)=a\,f(x)$; el nulo es la función constante $0$ y el opuesto de $f$ es $-f$. Que la suma de continuas sea continua es un teorema de Funciones, y es lo que hace falta para que la suma «caiga» en el conjunto.
- **Sucesiones.** $\mathbb R^{\mathbb N}$, las sucesiones $(s_1,s_2,s_3,\dots)$ de reales, sumadas y multiplicadas término a término.

En los cuatro casos los ocho axiomas se heredan de las propiedades de los números, igual que en $\mathbb K^n$, y por eso nadie los comprueba uno a uno: basta ver que las operaciones están bien definidas, es decir, que el resultado vive en el mismo conjunto. En los dos primeros, además, hay un número finito de «coordenadas»: $\mathcal P_n$ se parece a $\mathbb K^{n+1}$ (los coeficientes) y $M_{m\times n}(\mathbb K)$ a $\mathbb K^{mn}$. Ese «se parece» se precisa en el [capítulo 10](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html).

**Observación 5.5** (todos son funciones). Los cuatro ejemplos son casos de una sola idea. Una lista $(x_1,\dots,x_n)$ es una función de $\{1,\dots,n\}$ en $\mathbb K$; una sucesión, una función de $\mathbb N$ en $\mathbb K$; una matriz de $m\times n$, una función de $\{1,\dots,m\}\times\{1,\dots,n\}$ en $\mathbb K$. Para cualquier conjunto $X$, las funciones $X\to\mathbb K$, sumadas y multiplicadas por escalares punto a punto, forman un espacio vectorial, y los ocho axiomas se verifican de una vez, porque en cada punto son los axiomas de los números. Las funciones continuas y los polinomios son partes de ese espacio grande.

En cambio, $C[a,b]$ y $\mathbb R^{\mathbb N}$ no se parecen a ningún $\mathbb K^n$: tienen infinitas direcciones independientes.

*Diagrama: **Cuatro vectores que no son flechas.** El mismo par de operaciones en cuatro espacios: la suma de dos polinomios (coeficiente a coeficiente), de dos matrices (entrada a entrada), de dos funciones (punto a punto) y de dos sucesiones (término a término), cada una con su vector nulo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html#05-diagrama-3))

> **Laboratorio interactivo: Vectores que no son flechas: suma dos polinomios, dos matrices o dos funciones y mira la operación en su propia representación**
>
> Elige el tipo de vector, escribe los coeficientes de $\mathbf u$ y $\mathbf v$ y un escalar $k$. Verás $\mathbf u+\mathbf v$ y $k\mathbf u$ en la forma propia de cada tipo (gráficas de polinomios y de funciones, entradas de las matrices) junto con la lista de coeficientes en $\mathbb K^n$ que los representa.
>
> Cambia los coeficientes de u y de v y el escalar k. La suma y el múltiplo se hacen coeficiente a coeficiente, y las gráficas muestran la operación punto a punto: en cada x₀, el valor de u + v es el valor de u más el de v.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html#05-lab-3

> **En la práctica.** **Señales y funciones como vectores.** Un archivo de audio de calidad de CD guarda 44 100 muestras por segundo: un segundo de sonido es un vector de $\mathbb R^{44100}$ (por canal). Mezclar dos pistas es sumar sus vectores y subir el volumen es multiplicar por un escalar; un efecto como el eco es una combinación de la señal con copias retrasadas de sí misma. El formato JPEG (*Joint Photographic Experts Group*, el de las fotos comprimidas) trabaja con bloques de $8\times8$ píxeles, cada uno una matriz de $M_8(\mathbb R)$, es decir, un vector de $\mathbb R^{64}$. Y las [series de Fourier](https://en.wikipedia.org/wiki/Fourier_series) tratan una señal periódica como un vector del espacio de funciones, escrita como suma de senos y cosenos: ese paso, de una lista de números a una función, es el que da sentido a los espacios abstractos de este capítulo.

## Subespacios y el criterio para reconocerlos

Muchos conjuntos interesantes viven *dentro* de un espacio más grande: las soluciones de un sistema homogéneo dentro de $\mathbb K^n$, las matrices simétricas (*symmetric*, las que cumplen $A^{\mathsf T}=A$) dentro de las matrices. Cuando un subconjunto es por sí mismo un espacio, con las mismas operaciones, se llama subespacio.

**Definición 5.6** (subespacio). Un subconjunto $W$ de un espacio vectorial $V$ sobre $\mathbb K$ es un **subespacio** (*subspace*) de $V$ si, con la suma y el producto por escalares de $V$, es un espacio vectorial sobre $\mathbb K$. Se escribe $W\le V$.

Comprobar los ocho axiomas en cada caso sería un desperdicio, porque siete se heredan de $V$ sin esfuerzo. Basta una lista corta.

**Teorema 5.7** (criterio del subespacio). Un subconjunto $W$ de $V$ es un subespacio si y solo si (i) $\mathbf 0\in W$; (ii) si $\mathbf u,\mathbf v\in W$, entonces $\mathbf u+\mathbf v\in W$; (iii) si $a\in\mathbb K$ y $\mathbf v\in W$, entonces $a\mathbf v\in W$. Equivale a pedir que $W$ no sea vacío y que $a\mathbf u+b\mathbf v\in W$ para $\mathbf u,\mathbf v\in W$ y $a,b\in\mathbb K$.

Antes de demostrarlo, el plano. Los subespacios de $\mathbb R^2$ que se ven a simple vista son el origen, las rectas que pasan por el origen y todo el plano. La recta $y=2x$ lo es: la suma de dos de sus puntos y cualquier múltiplo caen en ella. La recta $y=2x+1$ no, porque no contiene a $(0,0)$. El primer cuadrante, $x\ge0$, $y\ge0$, contiene el origen y es cerrado bajo la suma (*closed under addition*: sumar dos de sus elementos da otro elemento del conjunto), pero $(-1)(1,1)=(-1,-1)$ se sale. Los dos ejes juntos son cerrados bajo múltiplos, pero $(1,0)+(0,1)=(1,1)$ no está en ninguno. En el [capítulo 7](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html) se demuestra, como corolario de la dimensión, que no hay más subespacios de $\mathbb R^2$ que esos tres tipos. En $\mathbb R^3$ son el origen, las rectas y los planos por el origen, y todo el espacio.

*Diagrama: **Los subespacios de $\mathbb R^2$ y lo que no lo es.** Tres que sí (el origen, una recta por el origen, todo el plano) y tres que no, cada uno con la propiedad que falla: la recta que no pasa por el origen, el primer cuadrante y la unión de los ejes.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html#05-diagrama-4))

**Demostración · [Teorema 5.7](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html#c05-criterio).** ($\Rightarrow$) Si $W$ es un espacio con las operaciones de $V$, la suma y el producto por escalares de $V$ aterrizan en $W$ (es parte de ser operaciones de $W$), lo que da (ii) y (iii); y como $W$ tiene algún elemento $\mathbf v$, (iii) da $0\mathbf v=\mathbf 0\in W$ por el [Proposición 5.4](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html#c05-basicas). ($\Leftarrow$) Por (ii) y (iii) las operaciones de $V$ son operaciones de $W$. Los axiomas 1, 2, 5, 6, 7 y 8 son igualdades entre vectores de $W$ que ya valen en $V$. El 3 vale por (i), y el 4 porque $-\mathbf v=(-1)\mathbf v\in W$ por (iii) y el [Proposición 5.4](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html#c05-basicas). La versión con $a\mathbf u+b\mathbf v$ sale de (ii) y (iii) y, a la inversa, $\mathbf u+\mathbf v$ es el caso $a=b=1$ y $a\mathbf v$ el caso $b=0$. $\blacksquare$

∎

> **Laboratorio interactivo: ¿Es subespacio? Elige un conjunto en R² o R³ y el laboratorio prueba sumas y múltiplos hasta encontrar uno que se sale**
>
> Elige un conjunto. El laboratorio prueba primero el origen, luego sumas de pares de sus puntos y luego múltiplos, y se detiene en el primer fallo, que dibuja con los vectores usados. Si no encuentra ninguno, el conjunto es un subespacio y la lectura da la razón.
>
> Elige un conjunto: el laboratorio prueba el origen, luego sumas de pares de vectores del conjunto y luego múltiplos, y muestra el primer fallo. «Mostrar otro fallo» pasa al siguiente. En el espacio, arrastra en un lugar vacío para girar la vista.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html#05-lab-1

*Diagrama: **¿Es subespacio? El criterio como árbol de decisión.** Se prueban en orden el origen, la suma y los múltiplos: si falla alguno, no lo es, y el contraejemplo es el par de vectores o el escalar que lo rompe; si pasan los tres, lo es.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html#05-diagrama-5))

Los subespacios se apilan: $\mathcal P_0\le\mathcal P_1\le\mathcal P_2\le\cdots\le C[a,b]\le F([a,b],\mathbb R)$, donde $F([a,b],\mathbb R)$ es el espacio de *todas* las funciones de $[a,b]$ en $\mathbb R$ (el de la [Observación 5.5](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html#c05-funciones), con $X=[a,b]$), cada uno dentro del siguiente, y un subespacio de un subespacio de $V$ es un subespacio de $V$. Los ejemplos que importan:

**Ejemplo 5.8** (subespacios y no subespacios). (a) $W=\{(x,y,z)\in\mathbb R^3: x+y+z=0\}$ es un subespacio: contiene $(0,0,0)$, y si $x+y+z=0$ y $x'+y'+z'=0$, la suma cumple $(x+x')+(y+y')+(z+z')=0$ y el múltiplo $a(x+y+z)=0$. Con $=1$ en lugar de $=0$ no lo es, porque falta el origen. (b) El conjunto de las soluciones de un sistema homogéneo $A\mathbf x=\mathbf 0$ es un subespacio de $\mathbb K^n$, porque $A(\mathbf u+\mathbf v)=A\mathbf u+A\mathbf v=\mathbf 0$ y $A(a\mathbf u)=a\,A\mathbf u=\mathbf 0$. Es el espacio nulo $\operatorname{Nu}(A)$, que el [capítulo 8](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html) estudia entero. En cambio, las soluciones de $A\mathbf x=\mathbf b$ con $\mathbf b\ne\mathbf 0$ no lo son: no incluyen el origen. (c) En $\mathcal P_3$, los polinomios con $p(1)=0$ forman un subespacio, y los que cumplen $p(0)=1$ no. En $M_n(\mathbb K)$, las matrices simétricas ($A^{\mathsf T}=A$) forman un subespacio, y las invertibles no: $I$ y $-I$ son invertibles y su suma es $O$. (d) En la tabla de datos, las **columnas centradas** viven en $W=\{\mathbf v\in\mathbb R^5: v_1+\dots+v_5=0\}$, un subespacio por el mismo argumento de (a): la columna centrada de horas de estudio, $(4,-2,2,-4,0)$, suma 0, y las columnas originales (que suman 30, 35 y 60) no están en $W$. Centrar los datos es llevar cada columna a $W$.

*Diagrama: **Los subespacios de $\mathbb R^3$ y sus inclusiones.** De abajo arriba: el origen, las rectas por el origen, los planos por el origen y todo el espacio. Cada nivel está contenido en el siguiente; la intersección de dos planos distintos es una recta.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html#05-diagrama-6))

### Práctica (en la terminal): Un subespacio dentro de la tabla de datos

Vas a comprobar con NumPy que las columnas centradas de la tabla de cinco personas suman cero y que cualquier combinación de ellas también, y que las columnas originales no están en ese subespacio. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `algebra-lineal`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve a esa práctica y créala antes.

```
# Windows
cd $HOME\algebra-lineal
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal
source .venv/bin/activate
```

1. Guarda este programa como `subespacio.py` dentro de `algebra-lineal`.

```
"""Las columnas centradas viven en el subespacio de suma cero.

Uso: python subespacio.py
"""
import numpy as np

# Filas: Ana, Bruno, Carla, Darío, Eva. Columnas: estudio, sueño, nota
X = np.array([[10, 7, 16],
              [4, 8, 11],
              [8, 6, 14],
              [2, 9, 9],
              [6, 5, 10]], dtype=float)
Xc = X - X.mean(axis=0)          # resta a cada columna su media

print("sumas de las columnas de X :", X.sum(axis=0))
print("sumas de las columnas de Xc:", np.round(Xc.sum(axis=0), 12) + 0.0)

# Una combinación lineal cualquiera de las columnas centradas
rng = np.random.default_rng(1)
a, b, c = rng.normal(size=3)
v = a * Xc[:, 0] + b * Xc[:, 1] + c * Xc[:, 2]
print("suma de una combinación de las columnas centradas:", round(v.sum(), 12) + 0.0)

# Una combinación de las columnas SIN centrar no cae en el subespacio
w = X[:, 0] + X[:, 1]
print("suma de estudio + sueño:", w.sum())
```

2. Ejecútalo con `python subespacio.py`.

**Qué observar:** las columnas de $X$ suman 30, 35 y 60, así que ninguna está en $W$, y las de $X_c$ suman 0. La combinación al azar de columnas centradas también suma 0 (puedes cambiar la semilla): $W$ es cerrado bajo sumas y múltiplos. En cambio estudio más sueño suma 65, no 0: fuera del subespacio no hay nada que lo garantice.

## Intersección y suma de subespacios

Dos subespacios de un mismo espacio se pueden combinar de dos maneras naturales, y solo una de ellas funciona.

**Definición 5.9** (intersección y suma). Si $U$ y $W$ son subespacios de $V$, su **intersección** es $U\cap W=\{\mathbf v:\mathbf v\in U\text{ y }\mathbf v\in W\}$ y su **suma** (*sum*) es $U+W=\{\mathbf u+\mathbf w:\ \mathbf u\in U,\ \mathbf w\in W\}$.

**Proposición 5.10** (intersección y suma son subespacios). $U\cap W$ y $U+W$ son subespacios de $V$; $U+W$ es el menor subespacio que contiene a $U$ y a $W$. En cambio, $U\cup W$ es un subespacio solo si $U\subseteq W$ o $W\subseteq U$.

**Demostración · [Proposición 5.10](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html#c05-suma-sub).** Para $U\cap W$ se usa el criterio: $\mathbf 0$ está en los dos, y si $\mathbf u,\mathbf v\in U\cap W$, la suma y los múltiplos están en $U$ y en $W$. Para $U+W$: $\mathbf 0=\mathbf 0+\mathbf 0$; $(\mathbf u+\mathbf w)+(\mathbf u'+\mathbf w')=(\mathbf u+\mathbf u')+(\mathbf w+\mathbf w')$ y $a(\mathbf u+\mathbf w)=a\mathbf u+a\mathbf w$, con $\mathbf u+\mathbf u',\,a\mathbf u\in U$ y $\mathbf w+\mathbf w',\,a\mathbf w\in W$. Contiene a $U$ (con $\mathbf w=\mathbf 0$) y a $W$. Y todo subespacio que contenga a $U$ y a $W$ contiene las sumas $\mathbf u+\mathbf w$, o sea a $U+W$. Para la unión: si $U\not\subseteq W$ y $W\not\subseteq U$, hay $\mathbf u\in U\setminus W$ y $\mathbf w\in W\setminus U$. Si $\mathbf u+\mathbf w$ estuviera en $U$, entonces $\mathbf w=(\mathbf u+\mathbf w)-\mathbf u$ estaría en $U$, y si estuviera en $W$, lo estaría $\mathbf u$. Así que $\mathbf u+\mathbf w\notin U\cup W$ y la unión no es cerrada. El recíproco es inmediato: si $U\subseteq W$, la unión es $W$. $\blacksquare$

∎

En $\mathbb R^2$, con $U$ el eje $x$ y $W$ el eje $y$: $U\cap W=\{\mathbf 0\}$, y $U+W=\mathbb R^2$, porque todo $(x,y)=(x,0)+(0,y)$; la unión es solo la cruz, y $(1,1)$ no está en ella. En $\mathbb R^3$, dos planos distintos por el origen se cortan en una recta y suman todo el espacio. Con ecuaciones, la intersección es un sistema homogéneo: si $U=\{x+y+z=0\}$ y $W=\{x-y=0\}$, un punto está en $U\cap W$ si cumple las dos ecuaciones, o sea si es solución de $\begin{pmatrix}1&1&1\\1&-1&0\end{pmatrix}\mathbf x=\mathbf 0$, y la eliminación del [capítulo 1](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html) da $\mathbf x=t(1,1,-2)$: una recta, como corresponde a dos planos distintos. Como hay más incógnitas que ecuaciones, el sistema siempre tiene una solución no trivial: dos planos por el origen de $\mathbb R^3$ siempre comparten al menos una recta. Cuánto vale la dimensión de la suma en términos de las otras tres es la fórmula de Grassmann del [capítulo 7](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html).

*Diagrama: **Unión no, suma sí.** Dos rectas $r$ y $s$ por el origen en $\mathbb R^2$. Un vector $\mathbf u$ de $r$ y uno $\mathbf v$ de $s$ se suman por la regla del paralelogramo, y $\mathbf u+\mathbf v$ no está en ninguna de las dos: la unión no es cerrada. Pero todo punto del plano se obtiene así, de modo que $r+s=\mathbb R^2$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html#05-diagrama-7))

> **Laboratorio interactivo: Unión no, suma sí: toma dos rectas por el origen en R² y mira que su unión no es subespacio y su suma es todo el plano**
>
> Gira las dos rectas por el origen. Arrastra el punto naranja $P$ y el laboratorio lo escribe como $\mathbf u+\mathbf v$ con $\mathbf u$ en $r$ y $\mathbf v$ en $s$; con las rectas distintas siempre se puede. Mira también qué pasa cuando las dos coinciden.
>
> Arrastra el punto naranja P (o usa los deslizadores) y mira cómo se escribe como suma de un vector de r y uno de s. Gira las rectas arrastrando los puntos de sus extremos. Los dos vectores de prueba (azul y rosa de longitud 3) tienen suma verde, que no está en ninguna de las rectas.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html#05-lab-4

## Suma directa

En $U+W$ un vector puede escribirse de varias maneras como $\mathbf u+\mathbf w$. Cuando nunca hay más que una, la suma tiene un nombre.

**Definición 5.11** (suma directa). $V$ es **suma directa** (*direct sum*) de $U$ y $W$, y se escribe $V=U\oplus W$, si $V=U+W$ y $U\cap W=\{\mathbf 0\}$. En ese caso $W$ es un **complemento** (*complement*) de $U$ en $V$.

**Teorema 5.12** (descomposición única). $V=U\oplus W$ si y solo si cada $\mathbf v\in V$ se escribe de **una sola** manera como $\mathbf v=\mathbf u+\mathbf w$ con $\mathbf u\in U$ y $\mathbf w\in W$.

La idea: dos escrituras distintas de un mismo vector dan, al restarlas, un vector no nulo que está en los dos subespacios, y recíprocamente. En $\mathbb R^3$, el plano $z=0$ y el eje $z$ suman todo el espacio, y $(2,3,5)=(2,3,0)+(0,0,5)$ de una sola manera. Con dos planos distintos por el origen se puede escribir de muchas: la intersección es una recta, y a $\mathbf u$ se le puede sumar un vector $\mathbf z$ de esa recta si se le resta a $\mathbf w$.

**Demostración · [Teorema 5.12](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html#c05-directa-unica).** ($\Rightarrow$) Si $\mathbf u+\mathbf w=\mathbf u'+\mathbf w'$, entonces $\mathbf u-\mathbf u'=\mathbf w'-\mathbf w$ está en $U$ (resta de elementos de $U$) y en $W$, o sea en $U\cap W=\{\mathbf 0\}$: $\mathbf u=\mathbf u'$ y $\mathbf w=\mathbf w'$. ($\Leftarrow$) La existencia de la escritura da $V=U+W$. Si $\mathbf z\in U\cap W$, entonces $\mathbf z=\mathbf z+\mathbf 0=\mathbf 0+\mathbf z$ son dos escrituras de $\mathbf z$ como (elemento de $U$) + (elemento de $W$); por unicidad $\mathbf z=\mathbf 0$. $\blacksquare$

∎

*Diagrama: **Suma directa y suma que no lo es.** A la izquierda, un plano y una recta que lo atraviesa suman $\mathbb R^3$ con intersección $\{\mathbf 0\}$: el vector $(2,3,5)$ tiene una sola descomposición. A la derecha, dos planos suman $\mathbb R^3$ pero comparten una recta: el mismo vector se descompone de muchas maneras.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html#05-diagrama-8))

> **Laboratorio interactivo: ¿Suma directa? Arrastra dos subespacios de R³ y mira si cada vector se escribe de una sola manera como suma**
>
> Elige qué dos subespacios sumar (plano y recta, dos planos, dos rectas) y arrastra las puntas de los vectores que los generan. La lectura dice si la suma es directa; si no lo es, muestra un vector de la intersección y dos escrituras distintas de un mismo vector.
>
> Arrastra las puntas naranjas (se mueven en el plano de la pantalla, con pasos de 0,5) o usa el selector y los deslizadores; arrastrar en un lugar vacío gira la vista. La suma es directa cuando U y W solo comparten el origen: entonces cada vector de U + W se descompone de una sola manera.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html#05-lab-5

Dos ejemplos muy usados. Toda matriz cuadrada se parte en una parte simétrica y otra antisimétrica (*antisymmetric* o *skew-symmetric*, con $A^{\mathsf T}=-A$), $A=\tfrac12(A+A^{\mathsf T})+\tfrac12(A-A^{\mathsf T})$, y solo así: $M_n(\mathbb R)=\operatorname{Sim}_n\oplus\operatorname{Antisim}_n$, porque una matriz que cumple $A=A^{\mathsf T}$ y $A=-A^{\mathsf T}$ es $O$. Y toda función $f\colon\mathbb R\to\mathbb R$ es suma de una función par y una impar, $f(x)=\tfrac12\bigl(f(x)+f(-x)\bigr)+\tfrac12\bigl(f(x)-f(-x)\bigr)$, de modo que el espacio de las funciones es suma directa de pares e impares: $e^x=\cosh x+\operatorname{senh}x$. Con tres subespacios no basta pedir que se corten de a dos solo en el origen. En $\mathbb R^2$, el eje $x$, el eje $y$ y la recta $y=x$ cumplen $U_i\cap U_j=\{\mathbf 0\}$ para $i\ne j$, pero $(1,1)=(1,0)+(0,1)+\mathbf 0=\mathbf 0+\mathbf 0+(1,1)$ se escribe de dos maneras: la suma de tres no es directa. La condición correcta es la unicidad de la escritura, o que cada $U_i$ corte a la suma de los otros solo en $\mathbf 0$. El complemento no es único: en $\mathbb R^2$, el eje $x$ tiene como complemento al eje $y$ y a cualquier otra recta por el origen distinta de él. El [capítulo 9](https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html) da la manera de hablar del «complemento» sin elegir uno.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Decide si $W=\{(x,y,z)\in\mathbb R^3:\ x-2y+z=0\}$ y $W'=\{(x,y,z)\in\mathbb R^3:\ x-2y+z=1\}$ son subespacios de $\mathbb R^3$.

**Pista.** Mira primero si contienen a $(0,0,0)$ y, si lo contienen, comprueba la suma y los múltiplos.

**Solución.** $W$ lo es: contiene al origen, y si $\mathbf u,\mathbf v\in W$, $(u_1+v_1)-2(u_2+v_2)+(u_3+v_3)=0+0=0$ y $a(u_1-2u_2+u_3)=0$. $W'$ no, porque $0-0+0=0\ne1$.

**Ejercicio 5.2** ★☆☆. Muestra que $S=\{(x,y)\in\mathbb R^2:\ xy\ge0\}$ no es un subespacio de $\mathbb R^2$.

**Pista.** Contiene el origen y es cerrado bajo múltiplos positivos; busca dos puntos de $S$ cuya suma no lo sea.

**Solución.** $(2,0)$ y $(0,-1)$ están en $S$ (los productos valen $0$), pero su suma $(2,-1)$ tiene $xy=-2<0$.

**Ejercicio 5.3** ★★☆. En $\mathcal P_3$, decide cuáles son subespacios: (a) $\{p:\ p(1)=0\}$; (b) $\{p:\ p(0)=1\}$; (c) $\{p:\ p(-x)=p(x)\}$; (d) los de grado exactamente $3$.

**Pista.** Para (c) piensa qué coeficientes quedan: $p(x)=a+bx+cx^2+dx^3$ y $p(-x)=a-bx+cx^2-dx^3$.

**Solución.** (a) Sí: $0$ cumple $p(1)=0$ y $(p+q)(1)=p(1)+q(1)=0$, $(ap)(1)=ap(1)=0$. (b) No: el polinomio cero no cumple $p(0)=1$. (c) Sí: son los de la forma $a+cx^2$ (se anulan $b$ y $d$), cerrados bajo suma y múltiplos. (d) No: $x^3$ y $-x^3+x$ tienen grado 3 y su suma, $x$, no.

**Ejercicio 5.4** ★★☆. En $\mathbb R_{>0}$ (los reales positivos) se define $x\oplus y=xy$ y $a\odot x=x^a$ para $a\in\mathbb R$. Comprueba que es un espacio vectorial real: ¿quién es el vector nulo y quién el opuesto de $x$?

**Pista.** El vector nulo es el neutro de $\oplus$: busca $e$ con $x\oplus e=x$.

**Solución.** El nulo es $1$ ($x\oplus1=x\cdot1=x$) y el opuesto de $x$ es $1/x$. Distributivas: $a\odot(x\oplus y)=(xy)^a=x^ay^a=(a\odot x)\oplus(a\odot y)$ y $(a+b)\odot x=x^{a+b}=x^ax^b$. Mixta: $a\odot(b\odot x)=(x^b)^a=x^{ab}=(ab)\odot x$. Y $1\odot x=x$. La conmutatividad y la asociatividad de $\oplus$ vienen del producto de reales.

**Ejercicio 5.5** ★★☆. Sea $U=\{(x,y,z):\ x+y+z=0\}$ y $W=\{(x,y,z):\ x=y\}$. Halla $U\cap W$ y demuestra que $U+W=\mathbb R^3$. ¿Es la suma directa?

**Pista.** Para $U+W$, dado $(x,y,z)$, busca un $\mathbf w=(0,0,r)\in W$ tal que $(x,y,z)-\mathbf w$ esté en $U$.

**Solución.** $U\cap W$: con $x=y$, $2x+z=0$, o sea los vectores $t(1,1,-2)$, una recta. Dado $(x,y,z)$, sea $\mathbf w=(0,0,x+y+z)\in W$ y $\mathbf u=(x,y,-x-y)$, que cumple $x+y+(-x-y)=0$, o sea $\mathbf u\in U$; y $\mathbf u+\mathbf w=(x,y,z)$. Así $U+W=\mathbb R^3$. No es directa, porque $U\cap W\ne\{\mathbf 0\}$.

**Ejercicio 5.6** ★★☆. Descompón $A=\begin{pmatrix}1&2&3\\4&5&6\\7&8&9\end{pmatrix}$ como suma de una matriz simétrica y una antisimétrica.

**Pista.** Usa $\tfrac12(A+A^{\mathsf T})$ y $\tfrac12(A-A^{\mathsf T})$.

**Solución.** La simétrica es $\begin{pmatrix}1&3&5\\3&5&7\\5&7&9\end{pmatrix}$ y la antisimétrica $\begin{pmatrix}0&-1&-2\\1&0&-1\\2&1&0\end{pmatrix}$; sumadas dan $A$.

**Ejercicio 5.7** ★★★. Demuestra que $W=\bigl\{f\in C[0,1]:\ \int_0^1 f(x)\,dx=0\bigr\}$ es un subespacio de $C[0,1]$, y que el conjunto $\{f:\ f(0)\,f(1)=0\}$ no lo es.

**Pista.** Para el primero usa la linealidad de la integral; para el segundo busca dos funciones, una nula en $0$ y otra en $1$, cuya suma no se anule en ningún extremo.

**Solución.** La función $0$ tiene integral $0$, y $\int(f+g)=\int f+\int g=0$, $\int af=a\int f=0$. Para el segundo, $f(x)=x$ cumple $f(0)=0$ y $g(x)=1-x$ cumple $g(1)=0$, pero $(f+g)(x)=1$ tiene producto $1\ne0$.

**Ejercicio 5.8** ★★★. Demuestra que si $V=U\oplus W$ y $\mathbf v=\mathbf u+\mathbf w$, entonces $\mathbf v\in U$ si y solo si $\mathbf w=\mathbf 0$. Aplícalo a $e^x=\cosh x+\operatorname{senh}x$ para decidir cuándo una función es par.

**Pista.** Si $\mathbf v\in U$, ya tienes otra escritura $\mathbf v=\mathbf v+\mathbf 0$.

**Solución.** Si $\mathbf v\in U$, $\mathbf v=\mathbf v+\mathbf 0$ es una escritura con $\mathbf v\in U$ y $\mathbf 0\in W$; por unicidad ($\mathbf u=\mathbf v$, $\mathbf w=\mathbf 0$). Recíprocamente, si $\mathbf w=\mathbf 0$, $\mathbf v=\mathbf u\in U$. Con pares e impares: una función es par si y solo si su parte impar es la función $0$. Para $e^x$ la parte impar es $\operatorname{senh}x\ne0$, así que no es par.

## Con la IA

### Prompt para la IA: ¿Subespacio o no?

```
Te paso cinco conjuntos de vectores (en $\mathbb R^3$, en $\mathcal P_3$ y en las matrices de $2\times2$) y yo decido cuáles son subespacios. No me des la respuesta: dime solo cuál de las tres condiciones (origen, suma, múltiplos) debo probar primero y, cuando me equivoque, dame un contraejemplo concreto con números.
```

### Prompt para la IA: Un axioma menos

```
Dame tres operaciones inventadas sobre $\mathbb R^2$ para las que falle exactamente uno de los ocho axiomas de espacio vectorial, cada una con un axioma distinto. Yo digo cuál es el que falla, tú me muestras con números un par de vectores y escalares que lo rompe.
```

## La idea clave

Un subespacio es un subconjunto cerrado bajo sumas y múltiplos: siempre pasa por el origen. Con eso solo se reconoce uno en segundos, y las dos maneras de combinar dos subespacios se separan limpiamente: la unión casi nunca lo es, la suma siempre, y es directa cuando la descomposición es única, o sea, cuando solo comparten el origen.

## Pruébate

### Pruébate

- **¿Qué dos operaciones definen un espacio vectorial y cuántos axiomas deben cumplir?**
  Respuesta: La suma de vectores y el producto por escalares, con ocho axiomas.
- **¿Por qué la recta $y=x+1$ no es un subespacio de $\mathbb R^2$?**
  Respuesta: No contiene al origen; todo subespacio contiene a $\mathbf 0$.
- **¿Qué tres comprobaciones bastan para que $W\subseteq V$ sea un subespacio?**
  Respuesta: $\mathbf 0\in W$, cerrado bajo la suma y cerrado bajo el producto por escalares.
- **¿Por qué la unión de dos rectas distintas por el origen no es un subespacio, pero su suma sí?**
  Respuesta: La suma de un vector de cada una cae fuera de ambas, mientras que $U+W$ incluye por definición todas esas sumas.
- **¿Qué condición hace que $U+W$ sea suma directa?**
  Respuesta: Que $U\cap W=\{\mathbf 0\}$, equivalentemente, que cada vector se escriba de una sola manera como $\mathbf u+\mathbf w$.
- **¿Forman un espacio los polinomios de grado exactamente 3?**
  Respuesta: No: no tienen el polinomio $0$ y la suma de dos puede bajar de grado.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Existen espacios vectoriales sobre cuerpos finitos, como $\mathbb F_2=\{0,1\}$, y para qué sirven?
   Pista: busca «vector space over a finite field» y «linear code».
2. ¿Es $\mathbb R$ un espacio vectorial sobre $\mathbb Q$ y qué tamaño tiene una base de él?
   Pista: busca «Hamel basis».
3. ¿Qué es un espacio normado, y qué le agrega un espacio de Banach o de Hilbert a un espacio vectorial?
   Pista: busca «normed vector space» y «Hilbert space».
4. ¿Qué es un módulo sobre un anillo y en qué se parece y se diferencia de un espacio vectorial?
   Pista: busca «module over a ring».
5. ¿Por qué las series de Fourier escriben una señal como suma de senos y cosenos, y qué significa que esas funciones sean «ortogonales»?
   Pista: busca «Fourier series orthogonality».

## Para saber más

### Para saber más

- [Vector space](https://en.wikipedia.org/wiki/Vector_space) · la definición, los ejemplos y la historia del concepto, en inglés
- [Linear subspace](https://en.wikipedia.org/wiki/Linear_subspace) · el criterio del subespacio, la suma y la intersección, en inglés
- [Abstract vector spaces, de 3Blue1Brown](https://www.3blue1brown.com/lessons/abstract-vector-spaces) · funciones y polinomios como vectores, con animaciones, en inglés
- [Curso 18.06 de álgebra lineal del MIT](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) · las clases de Gilbert Strang sobre espacios y subespacios, en inglés
