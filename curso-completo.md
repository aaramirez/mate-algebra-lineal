# Álgebra lineal

> Sistemas de ecuaciones, matrices y determinantes, espacios vectoriales, bases y dimensión, rango, espacio cociente y transformaciones lineales con sus matrices y el cambio de base, con un primer vistazo a los autovectores en el plano y el espacio.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-algebra-lineal/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Sistemas y matrices

Resolver sistemas de ecuaciones lineales con método y convertir ese método en álgebra de matrices.

### 01. Sistemas de ecuaciones lineales y eliminación de Gauss

Rectas que se cortan, planos que se cruzan y el algoritmo que resuelve cualquier sistema: la eliminación de Gauss.

- Una, ninguna o infinitas soluciones: la vista geométrica
- Sistemas equivalentes y operaciones elementales de fila
- Eliminación de Gauss y forma escalonada
- Gauss-Jordan y la forma escalonada reducida
- Variables libres y la solución general
- Sistemas homogéneos y la solución trivial

**Laboratorios**

- Planos que se cruzan: mueve los coeficientes de tres ecuaciones y mira si los planos se cortan en un punto, una recta o en ningún lado
- Operaciones de fila: aplica intercambios, escalamientos y sumas y llega tú a la forma escalonada reducida
- Eliminación con los planos a la vista: sigue Gauss sobre un sistema 3×3 y mira cómo cada ecuación cambia de plano sin mover la intersección
- Variables libres: elige una forma escalonada con columnas sin pivote y mira la solución general como un punto más t veces una dirección
- Más incógnitas que ecuaciones: agrega columnas a un sistema homogéneo y mira cuándo aparece una solución distinta de la trivial

**Prácticas**

- Con `sympy.Matrix(...).rref()` obtén la forma escalonada reducida y compara con `numpy.linalg.solve`. Qué observar: `solve` falla cuando el sistema no tiene solución única, y `rref` muestra por qué.

**La idea clave:** Las operaciones elementales de fila no cambian las soluciones: por eso Gauss siempre funciona.

### 02. Álgebra de matrices

Suma, producto, transpuesta y traza, el producto visto por filas, por columnas y por bloques, y la matriz de datos.

- Matrices especiales: diagonal, identidad, nula, triangular y simétrica
- Suma y producto por un escalar
- El producto de matrices: fila por columna, y cada columna de AB como combinación de las columnas de A
- El producto no conmuta
- Transpuesta y traza, con sus propiedades
- Multiplicación por bloques y matrices particionadas
- La matriz de datos: centrar, escalar y la matriz XᵀX
- Matrices idempotentes y de proyección como primeros ejemplos

**Laboratorios**

- El producto por columnas: elige A y x y mira Ax como suma de las columnas de A pesadas por x
- La tabla de datos como matriz: centra las columnas y mira cómo cambia XᵀX
- Fila por columna: toca una casilla de AB y mira la fila de A y la columna de B que la producen
- AB ≠ BA: aplica una rotación y una cizalla al cuadrado unidad en un orden y en el otro y compara las figuras
- Por bloques: parte dos matrices 4×4 en bloques 2×2 y mira que multiplicar bloques da lo mismo que multiplicar entradas
- Proyectar dos veces: aplica P a un punto y otra vez al resultado y mira que la segunda vez no se mueve, P² = P

**Prácticas**

- Con NumPy, compara `A @ B` con `B @ A` y calcula `X.T @ X` para una tabla de datos centrada. Qué observar: XᵀX es simétrica y su diagonal son sumas de cuadrados.

**La idea clave:** Multiplicar una matriz por un vector es combinar sus columnas.

### 03. Matrices elementales e inversa

Cada operación de fila es una matriz; con ellas se calcula la inversa y se factoriza A = LU.

- Matrices elementales: una operación de fila como producto
- Matrices invertibles y sus propiedades
- Calcular la inversa con Gauss-Jordan
- Teorema: las condiciones equivalentes a ser invertible
- Resolver Ax = b con la inversa, y por qué casi nunca conviene
- La factorización LU (su uso numérico está en Análisis numérico)
- Matrices ortogonales en una primera mirada

**Laboratorios**

- [A | I] → [I | A⁻¹]: aplica las operaciones y mira cómo la identidad se convierte en la inversa
- Una operación, una matriz: aplica una operación de fila a I y mira que multiplicar por ella hace la misma operación en cualquier A
- Las condiciones equivalentes: mueve una entrada hasta que la matriz deja de ser invertible y mira caer a la vez el rango, la independencia de las columnas y la unicidad de la solución
- Inversa o eliminación: resuelve Ax = b de las dos formas y compara el número de operaciones al crecer n
- LU paso a paso: mira la eliminación guardar sus multiplicadores bajo la diagonal hasta formar L

**Prácticas**

- Con `scipy.linalg.lu` factoriza una matriz y reconstrúyela con `P @ L @ U`. Qué observar: L guarda los multiplicadores de la eliminación de Gauss.

**La idea clave:** Una matriz es invertible si y solo si Gauss-Jordan la lleva a la identidad.

### 04. Determinantes

El número que dice si una matriz es invertible y cuánto estira áreas y volúmenes: desarrollo por cofactores, adjunta y Cramer.

- El determinante como área y volumen con signo
- Desarrollo por cofactores de una fila o una columna
- Propiedades frente a las operaciones de fila
- det(AB) = det(A)·det(B)
- La matriz adjunta y la fórmula de la inversa
- La regla de Cramer
- Determinantes de matrices particionadas y el complemento de Schur
- La definición por permutaciones y la unicidad están en Álgebra lineal avanzada

**Laboratorios**

- El área que mide el determinante: arrastra las columnas de una matriz 2×2 y mira el paralelogramo y su signo
- El cubo deformado: una matriz 3×3 transforma el cubo unidad y el volumen se compara con el determinante
- Cofactores animados: elige la fila o la columna para desarrollar y mira los menores tachados y el signo de cada término
- Predice el determinante: aplica un intercambio, un escalamiento o una suma de filas y predice qué le pasa al determinante antes de verlo
- Cramer como cociente de áreas: en un sistema 2×2, reemplaza una columna por b y mira x₁ como el cociente de dos paralelogramos

**Prácticas**

- Con NumPy, calcula `np.linalg.det` de A, B y AB, y con SymPy, `adjugate` e `inv`. Qué observar: el determinante del producto es el producto de los determinantes, y un determinante cero aplana el cubo.

**La idea clave:** El determinante es el factor por el que una matriz multiplica los volúmenes; si es cero, aplana el espacio.

## Parte 2 · Espacios vectoriales

Abstraer lo que tienen en común flechas, polinomios, matrices y funciones: el espacio vectorial y su dimensión.

### 05. Espacios y subespacios vectoriales

Los axiomas de espacio vectorial, ejemplos que no son flechas, subespacios, suma y suma directa.

- Del plano y el espacio a Rⁿ
- Los axiomas de espacio vectorial sobre un cuerpo
- Ejemplos: polinomios, matrices, funciones y sucesiones
- Subespacios y el criterio para reconocerlos
- Intersección y suma de subespacios
- Suma directa

**Laboratorios**

- ¿Es subespacio? Elige un conjunto en R² o R³ y el laboratorio prueba sumas y múltiplos hasta encontrar uno que se sale
- Una suma inventada: con (a, b) ⊕ (c, d) = (a + c, 0) en R², el laboratorio busca el axioma de espacio vectorial que falla
- Vectores que no son flechas: suma dos polinomios, dos matrices o dos funciones y mira la operación en su propia representación
- Unión no, suma sí: toma dos rectas por el origen en R² y mira que su unión no es subespacio y su suma es todo el plano
- ¿Suma directa? Arrastra dos subespacios de R³ y mira si cada vector se escribe de una sola manera como suma

**La idea clave:** Un subespacio es un subconjunto cerrado bajo sumas y múltiplos: siempre pasa por el origen.

### 06. Combinaciones lineales, generadores e independencia

Qué vectores se alcanzan combinando otros y cuándo uno de ellos sobra.

- Combinaciones lineales
- El espacio generado
- Dependencia e independencia lineal
- Decidir la independencia con la eliminación de Gauss
- Interpretación geométrica: vectores alineados y coplanares

**Laboratorios**

- El espacio generado: arrastra dos o tres vectores en R³ y mira si generan una recta, un plano o todo el espacio
- Combinaciones con deslizadores: mueve a y b en a·u + b·v y mira el punto recorrer el plano
- Dependencia en vivo: agrega vectores en R² o R³ y mira la alerta en cuanto uno es combinación de los demás, con los coeficientes que lo prueban
- Gauss decide: forma la matriz con tus vectores, escalónala y mira que cada columna sin pivote marca un vector dependiente
- ¿Coplanares? Arrastra el tercer vector de R³ y mira el paralelepípedo aplastarse cuando entra al plano de los otros dos

**Prácticas**

- Con `sympy.Matrix(...).rank()` y `nullspace()` decide la independencia de un conjunto de vectores. Qué observar: un vector del núcleo da los coeficientes de una dependencia.

**La idea clave:** Un conjunto es linealmente dependiente cuando uno de sus vectores es combinación de los demás.

### 07. Bases y dimensión

Una base es un sistema de coordenadas: el lema de reemplazo demuestra que todas tienen el mismo tamaño.

- Base: generar sin que sobre nada
- Coordenadas respecto de una base
- El lema de reemplazo de Steinitz, con demostración
- Dimensión: todas las bases tienen igual cardinal
- Completar un conjunto independiente a una base
- Dimensión de la suma: dim(U + W) = dim U + dim W − dim(U ∩ W)
- Espacios de dimensión infinita (la existencia de base usa el lema de Zorn de Lógica y conjuntos)

**Laboratorios**

- Coordenadas en otra base: arrastra los vectores de una base de R² y mira la cuadrícula deformada y las coordenadas de un punto
- ¿Base, generador o independiente? Propón conjuntos de vectores en R³ y predice si son base, si generan sin ser base o si son independientes sin generar
- Steinitz animado: mete uno a uno los vectores de un conjunto independiente en una base y mira cuál sale en cada paso
- Completar a base: elige un vector en R³ y agrega vectores canónicos que no dependan de los anteriores hasta tener tres
- Dos planos en R³: mueve U y W y mira la fórmula dim(U + W) = dim U + dim W − dim(U ∩ W) con la recta de intersección marcada

**La idea clave:** La dimensión es el número de coordenadas que hacen falta, y no depende de la base elegida.

### 08. Los espacios de una matriz y el rango

Espacio fila, espacio columna y núcleo; el rango fila es igual al rango columna, y eso decide si un sistema tiene solución.

- Espacio fila, espacio columna y espacio nulo
- Rango fila = rango columna
- Base del espacio solución de Ax = 0
- El teorema de Rouché-Frobenius: cuándo Ax = b tiene solución
- La solución general: una particular más el núcleo
- Rango de la suma y del producto de matrices

**Laboratorios**

- Los cuatro espacios: elige una matriz 3×3 de rango 1, 2 o 3 y mira su espacio columna y su núcleo en R³
- Solución general: mueve b y mira el plano de soluciones trasladarse paralelo al núcleo
- Rango fila igual a rango columna: escalona una matriz rectangular y mira cuántas filas y cuántas columnas quedan como base
- Base del núcleo: desde la forma escalonada, mira cómo cada variable libre aporta un vector de la base de Ax = 0
- Rouché-Frobenius: mueve b dentro y fuera del espacio columna y mira cambiar el rango de [A | b]
- Rango del producto: elige A y B y mira que el rango de AB nunca supera al menor de los dos

**Prácticas**

- Con SymPy, calcula `columnspace`, `rowspace` y `nullspace` de una matriz rectangular y verifica rango + nulidad = número de columnas. Qué observar: los dos rangos coinciden aunque los espacios vivan en lugares distintos.

**La idea clave:** Ax = b tiene solución si y solo si b está en el espacio columna, y todas las soluciones difieren en un vector del núcleo.

### 09. El espacio cociente

Identificar vectores que difieren en un subespacio produce un espacio nuevo, de dimensión dim V − dim W.

- La relación de equivalencia inducida por un subespacio (las equivalencias están en Lógica y conjuntos)
- Clases laterales: planos paralelos al subespacio
- Las operaciones en V/W están bien definidas
- dim(V/W) = dim V − dim W
- El cociente como herramienta: complementos y proyecciones

**Laboratorios**

- Rectas paralelas como vectores: en R², colapsa cada recta paralela a W en un punto y suma clases
- Clases laterales en R³: elige un plano W y mira la familia de planos paralelos; toca un vector y se ilumina su clase
- Cambia de representante: suma dos clases eligiendo representantes distintos y mira que el resultado cae siempre en la misma clase
- Contar dimensiones: mueve la dimensión de W dentro de R⁴ y mira cuántos parámetros hacen falta para nombrar una clase
- Complemento y cociente: elige un complemento de W y mira que cada clase lo corta en exactamente un punto

**La idea clave:** Cocientar por un subespacio es mirar el espacio sin distinguir lo que difiere en ese subespacio.

## Parte 3 · Transformaciones lineales

Las funciones que respetan la estructura lineal, sus matrices y cómo cambian al cambiar de base.

### 10. Transformaciones lineales, núcleo e imagen

Rotaciones, proyecciones y derivadas como transformaciones lineales, y el teorema de la dimensión.

- Definición y ejemplos: rotar, proyectar, reflejar, derivar
- Una transformación queda determinada por lo que hace en una base
- Núcleo e imagen
- El teorema de la dimensión (rango-nulidad), con demostración
- Inyectiva, sobreyectiva e isomorfismo
- Composición e inversa de transformaciones
- Todo espacio de dimensión n es isomorfo a Rⁿ

**Laboratorios**

- La figura transformada: elige la imagen de dos vectores básicos y mira cómo se deforma toda la figura del plano
- El núcleo aplastado: una proyección de R³ en un plano y la recta que manda al origen
- ¿Lineal o no? Prueba traslaciones, rotaciones y x ↦ x² sobre dos vectores y mira si T(u + v) = T(u) + T(v)
- Derivar es lineal: aplica la derivada a polinomios de grado 3 y mira su matriz, su núcleo (las constantes) y su imagen
- Rango-nulidad en barras: elige una matriz 3×4 y mira las dimensiones del núcleo y de la imagen sumar siempre 4

**Prácticas**

- Con SymPy, construye la matriz de la derivada en los polinomios de grado ≤ 3 y calcula su núcleo y su rango. Qué observar: el núcleo son las constantes y rango + nulidad = 4.

**La idea clave:** dim V = dim(núcleo) + dim(imagen): lo que se pierde más lo que se alcanza es todo.

### 11. La matriz de una transformación y el cambio de base

Cada transformación tiene una matriz en cada base; cambiar de base es multiplicar por matrices invertibles.

- La matriz asociada a una transformación en bases dadas
- La composición es el producto de matrices
- Matriz de cambio de coordenadas
- Cambio de base de una transformación: P⁻¹AP
- Matrices semejantes y matrices equivalentes
- Forma normal de una matriz: QAP con unos y ceros
- El teorema fundamental del isomorfismo: V/núcleo ≅ imagen

**Laboratorios**

- Una transformación, dos bases: mira la misma deformación del plano escrita en la base canónica y en una base que tú eliges
- Columna a columna: aplica T a cada vector de la base y mira cómo sus coordenadas llenan las columnas de la matriz
- Semejantes por dentro: elige P y mira que A y P⁻¹AP tienen la misma traza, el mismo determinante y el mismo rango aunque cambien las entradas
- Forma normal: aplica operaciones de fila y de columna hasta dejar solo unos en la diagonal y ceros en el resto
- V/núcleo ≅ imagen: colapsa cada recta paralela al núcleo de una proyección de R³ y mira las clases quedar en biyección con el plano imagen

**Prácticas**

- Con NumPy, calcula `np.linalg.inv(P) @ A @ P` para varias bases P y compara traza y determinante. Qué observar: la matriz cambia, pero la traza y el determinante no.

**La idea clave:** La transformación es una sola; la matriz depende de la base, y matrices semejantes describen la misma transformación.

### 12. Un primer vistazo: vectores que no cambian de dirección

Calcular autovalores y autovectores en el plano y el espacio, y ver por qué simplifican una transformación.

- Direcciones que la transformación solo estira
- Calcular autovalores en R² y R³ con el determinante
- Autovectores y la matriz en una base de autovectores
- Ejemplos: estiramiento, cizalla y rotación (sin autovalores reales)
- Potencias de una matriz y el comportamiento a largo plazo
- La teoría completa (diagonalización, Jordan, teorema espectral) está en Álgebra lineal avanzada

**Laboratorios**

- Busca las direcciones fijas: gira un vector unitario alrededor del origen y mira cuándo Av queda alineado con v
- Iterar una matriz: aplica A muchas veces a un punto y mira cómo se alinea con el autovector dominante
- El polinomio característico: mueve las entradas de una matriz 2×2 y mira la parábola det(A − λI) cortar el eje en los autovalores
- Tres comportamientos: aplica un estiramiento, una cizalla y una rotación a un círculo de vectores y mira sus autovectores marcados o ausentes
- Predice con los autovalores: con |λ| mayor o menor que 1, predice si los puntos escapan o caen al origen y compruébalo

**Prácticas**

- Con `np.linalg.eig`, calcula autovalores y autovectores de una cizalla, una rotación y una matriz simétrica. Qué observar: la rotación tiene autovalores complejos, y la simétrica, autovectores perpendiculares.

**La idea clave:** En una base de autovectores, la transformación solo estira cada eje.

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

---

# El espacio cociente

*En un edificio, dos personas están «en el mismo piso» si una llega a la otra caminando en horizontal. Para saber en qué piso estás no importa dónde, sino a qué altura. Un subespacio $W$ hace de «caminar en horizontal»: decimos que dos vectores son lo mismo si su diferencia está en $W$. Lo que queda, la lista de pisos, es un espacio vectorial nuevo, $V/W$, y su dimensión es lo que le falta a $W$ para llenar $V$.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html.

El material de Matemática está en proceso de curado: puede tener errores.

## La relación de equivalencia inducida por un subespacio (las equivalencias están en Lógica y conjuntos)

Una pregunta tiene respuesta única cuando se ignora lo irrelevante. Para saber en qué piso de un edificio estás, da igual si estás en la oficina de la izquierda o en la de la derecha: dos puntos con la misma altura son «el mismo piso». En el plano, con $W$ el eje horizontal, los puntos $(2,5)$ y $(-7,5)$ difieren en $(9,0)\in W$ y tienen el mismo piso, el 5. La idea de este capítulo es hacer un espacio vectorial con los pisos.

**Definición 9.1** (la relación inducida por un subespacio). Sean $V$ un espacio vectorial sobre $\mathbb K$ y $W$ un subespacio de $V$. Dos vectores $\mathbf u,\mathbf v\in V$ son **congruentes módulo $W$** (*congruent modulo $W$*), y se escribe $\mathbf u\sim_W\mathbf v$, cuando $\mathbf u-\mathbf v\in W$.

**Ejemplo 9.2** (en el plano). Sea $W=\operatorname{gen}\{(1,1)\}\subset\mathbb R^2$, la recta $y=x$. Entonces $(3,1)\sim_W(5,3)$, porque $(3,1)-(5,3)=(-2,-2)=-2(1,1)\in W$. En cambio $(3,1)\not\sim_W(4,1)$: la diferencia $(-1,0)$ no es múltiplo de $(1,1)$.

Si $W=\{\mathbf 0\}$, $\mathbf u\sim_W\mathbf v$ solo si $\mathbf u=\mathbf v$: nada se identifica. Si $W=V$, todos son congruentes entre sí: todo se identifica.

*Diagrama: **Congruentes módulo $W$.** En $\mathbb R^2$, con $W$ la recta $y=x$, los puntos $\mathbf u=(3,1)$ y $\mathbf v=(5,3)$ difieren en un vector de $W$, así que están en una misma recta paralela a $W$. El punto $(4,1)$ queda en otra.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html#09-diagrama-1))

Esta relación es de equivalencia, y por eso reparte $V$ en clases sin dejar nada fuera ni repetir nada. Las tres propiedades que define una [relación de equivalencia](https://aaramirez.github.io/mate-logica-y-conjuntos/06-relaciones-de-equivalencia.html) son justo las tres condiciones del [criterio del subespacio](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html).

**Proposición 9.3** ($\sim_W$ es una equivalencia). La relación $\sim_W$ es reflexiva, simétrica y transitiva.

La idea es traducir cada propiedad a una pertenencia a $W$.

**Demostración · [Proposición 9.3](https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html#c09-equivalencia).** Reflexiva: $\mathbf u-\mathbf u=\mathbf 0\in W$. Simétrica: si $\mathbf u-\mathbf v\in W$, entonces $\mathbf v-\mathbf u=(-1)(\mathbf u-\mathbf v)\in W$, porque $W$ es cerrado por escalares. Transitiva: si $\mathbf u-\mathbf v\in W$ y $\mathbf v-\mathbf z\in W$, entonces $\mathbf u-\mathbf z=(\mathbf u-\mathbf v)+(\mathbf v-\mathbf z)\in W$, porque $W$ es cerrado por sumas. $\blacksquare$

∎

*Diagrama: **Tres propiedades, tres condiciones.** A cada propiedad de una relación de equivalencia le corresponde una condición del subespacio: el vector nulo, los múltiplos por $-1$ y las sumas.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html#09-diagrama-2))

## Clases laterales: planos paralelos al subespacio

**Definición 9.4** (clase lateral). La **clase lateral** (*coset*) de $\mathbf v\in V$ módulo $W$ es el conjunto $\mathbf v+W=\{\mathbf v+\mathbf w:\mathbf w\in W\}$, que es la [clase de equivalencia](https://aaramirez.github.io/mate-logica-y-conjuntos/06-relaciones-de-equivalencia.html) de $\mathbf v$ para $\sim_W$. También se escribe $[\mathbf v]$. Cualquier $\mathbf u\in\mathbf v+W$ es un **representante** (*representative*) de la clase.

Como $\mathbf u\sim_W\mathbf v$ equivale a $\mathbf u\in\mathbf v+W$, vale lo que dice el [lema de las clases](https://aaramirez.github.io/mate-logica-y-conjuntos/06-relaciones-de-equivalencia.html): $\mathbf u+W=\mathbf v+W$ si y solo si $\mathbf u-\mathbf v\in W$, y dos clases son iguales o no se tocan. Geométricamente, $\mathbf v+W$ es el subespacio $W$ **trasladado** por $\mathbf v$: una recta paralela a $W$ en $\mathbb R^2$, un plano paralelo a $W$ en $\mathbb R^3$. Solo contiene al origen la clase $\mathbf 0+W=W$, y $\mathbf v+W=W$ si y solo si $\mathbf v\in W$.

**Ejemplo 9.5** (planos paralelos). Sea $W=\{(x,y,z):x+y+z=0\}\subset\mathbb R^3$, un plano por el origen. La clase de $\mathbf v=(1,2,3)$ es $\mathbf v+W=\{(x,y,z):x+y+z=6\}$: la suma $x+y+z$ es la misma para todos sus puntos. Cada número $s$ da una clase, el plano $x+y+z=s$, y así $V/W$ se parece a los números reales.

Los espacios de funciones también tienen sus pisos. En $V=\mathcal P_3$ sea $W=\operatorname{gen}\{x,x^2,x^3\}$, los polinomios sin término independiente. Dos polinomios están en la misma clase cuando su diferencia no tiene término independiente, es decir, cuando valen lo mismo en $0$: la clase de $p$ es «todos los polinomios con $p(0)=c$», y $V/W$ se nombra con un solo número. Con matrices, sea $W$ el subespacio de las matrices de $2\times2$ con traza $0$: la clase de una matriz $A$ la nombra $\operatorname{tr}A$, porque $A-B$ tiene traza $0$ si y solo si $\operatorname{tr}A=\operatorname{tr}B$.

Hay que cuidar una distinción. Un subespacio contiene al origen; una clase lateral $\mathbf v+W$ con $\mathbf v\notin W$ **no** es un subespacio, aunque sea un plano o una recta. Lo que sí tiene es la forma «un punto más una dirección», la de la solución general de un sistema: la clase de una solución particular módulo el núcleo es el conjunto de todas las soluciones ([capítulo 8](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html)).

*Diagrama: **Colapsar cada recta en un punto.** A la izquierda, el plano con $W$ y las clases $c=-2,\dots,2$ (rectas paralelas). A la derecha, la recta de las clases: cada recta de la izquierda queda convertida en un solo punto.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html#09-diagrama-3))

> **Laboratorio interactivo: Rectas paralelas como vectores: en R², colapsa cada recta paralela a W en un punto y suma clases**
>
> Elige la dirección de $W$ y arrastra $\mathbf u$ y $\mathbf v$. Cada uno pertenece a una recta paralela a $W$ (su clase). Mueve el deslizador «Colapsar» para empujar cada recta hasta un punto de una recta fija. Mira que la clase de $\mathbf u+\mathbf v$ es la suma de las clases de $\mathbf u$ y de $\mathbf v$.
>
> Arrastra u y v (los puntos naranjas) o usa los deslizadores. Con «Colapsar» en 0 se ve el plano; en 1, cada recta paralela a W es un punto.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html#09-lab-1

> **Laboratorio interactivo: Clases laterales en R³: elige un plano W y mira la familia de planos paralelos; toca un vector y se ilumina su clase**
>
> Elige el plano $W$ por una lista de normales. Los planos paralelos son sus clases. Toca uno de los puntos (o elígelo en la lista) y se ilumina su clase; la lectura dice a qué número corresponde y si el punto está en $W$.
>
> Toca un punto para iluminar su clase (o elígelo en la lista). Arrastrar en un lugar vacío gira la vista.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html#09-lab-2

## Las operaciones en V/W están bien definidas

Queremos sumar clases y multiplicarlas por escalares. La regla natural es sumar representantes: $(\mathbf u+W)+(\mathbf v+W)=(\mathbf u+\mathbf v)+W$. El peligro es que una clase tiene muchos representantes, y la respuesta podría depender de cuáles se eligen. Es lo mismo que pasa con las horas del reloj: $9+5$ da 2 a las 14 h, pero también se puede sumar $-3+5$ y obtener el mismo 2. Hay que comprobar que la regla no depende del representante.

**Teorema 9.6** (el espacio cociente). Sea $W$ un subespacio de $V$. En el conjunto $V/W=\{\mathbf v+W:\mathbf v\in V\}$ las operaciones

$$
(\mathbf u+W)+(\mathbf v+W)=(\mathbf u+\mathbf v)+W,\qquad a\,(\mathbf v+W)=(a\mathbf v)+W
$$

están bien definidas, y con ellas $V/W$ es un espacio vectorial, el **espacio cociente** (*quotient space*). Su vector nulo es la clase $W$.

Antes de demostrar, un caso concreto. Con $W=\operatorname{gen}\{(1,1)\}$: los representantes $(2,0)$ y $(5,3)$ son de la misma clase (difieren en $(-3,-3)$), y $(0,3)$ y $(1,4)$ también. Sus sumas, $(2,3)$ y $(6,7)$, difieren en $(-4,-4)\in W$: dan la misma clase. La demostración es esa cuenta en general.

**Demostración · [Teorema 9.6](https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html#c09-cociente).** Buena definición. Sean $\mathbf u'=\mathbf u+\mathbf w_1$ y $\mathbf v'=\mathbf v+\mathbf w_2$ otros representantes, con $\mathbf w_1,\mathbf w_2\in W$. Entonces $(\mathbf u'+\mathbf v')-(\mathbf u+\mathbf v)=\mathbf w_1+\mathbf w_2\in W$, así que $(\mathbf u'+\mathbf v')+W=(\mathbf u+\mathbf v)+W$. Y $a\mathbf u'-a\mathbf u=a\mathbf w_1\in W$, así que $a\mathbf u'+W=a\mathbf u+W$. Axiomas. Cada uno se hereda de $V$ operando con representantes: por ejemplo, $(\mathbf u+W)+(\mathbf v+W)=(\mathbf u+\mathbf v)+W=(\mathbf v+\mathbf u)+W=(\mathbf v+W)+(\mathbf u+W)$. El neutro es $\mathbf 0+W=W$, y el opuesto de $\mathbf v+W$ es $(-\mathbf v)+W$. $\blacksquare$

∎

*Diagrama: **Cambiar de representante no cambia la suma.** Con $W$ la recta $y=x$: $\mathbf u$ y $\mathbf u'$ están en una clase, $\mathbf v$ y $\mathbf v'$ en otra. Las sumas $\mathbf u+\mathbf v$ y $\mathbf u'+\mathbf v'$ son distintas, pero caen en la misma recta paralela a $W$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html#09-diagrama-4))

> **Laboratorio interactivo: Cambia de representante: suma dos clases eligiendo representantes distintos y mira que el resultado cae siempre en la misma clase**
>
> Elige las clases $A$ y $B$ y, con los deslizadores, un representante de cada una (un punto sobre su recta). El punto $\mathbf u+\mathbf v$ cambia al mover los representantes, pero siempre queda sobre la recta de la clase $A+B$. El botón «Otros al azar» dibuja cinco parejas.
>
> Mueve los deslizadores de los representantes: u y v se deslizan por sus rectas, pero u + v nunca sale de la recta verde.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html#09-lab-3

La función que lleva cada vector a su clase tiene nombre propio: la **proyección canónica** (*canonical projection*).

**Proposición 9.7** (la proyección canónica). La función $\pi\colon V\to V/W$, $\pi(\mathbf v)=\mathbf v+W$, es lineal y sobreyectiva, y su núcleo es $W$.

**Demostración · [Proposición 9.7](https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html#c09-proyeccion).** Es lineal porque $\pi(\mathbf u+\mathbf v)=(\mathbf u+\mathbf v)+W=\pi(\mathbf u)+\pi(\mathbf v)$ y $\pi(a\mathbf v)=a\pi(\mathbf v)$, por la definición de las operaciones. Es sobreyectiva porque toda clase es $\pi$ de un representante. Y $\pi(\mathbf v)=\mathbf 0+W$ si y solo si $\mathbf v-\mathbf 0\in W$. $\blacksquare$

∎

## dim(V/W) = dim V − dim W

**Teorema 9.8** (dimensión del cociente). Si $V$ tiene dimensión finita, $\dim(V/W)=\dim V-\dim W$.

Antes de la demostración, el plano. Con $W$ una recta en $\mathbb R^2$, cada clase es una recta paralela y se nombra con un solo número (cuánto te desplazas respecto a $W$ en la dirección transversal): $1=2-1$. Con $W$ un plano en $\mathbb R^3$ pasa lo mismo, $1=3-2$; con $W$ una recta en $\mathbb R^3$ hacen falta dos números, $2=3-1$. En general, los parámetros que sobran para nombrar una clase son lo que $W$ no cubre.

La idea: se toma una base de $W$, se completa a una base de $V$ y se ve que los vectores añadidos, vistos como clases, son una base del cociente. Los de $W$ desaparecen porque su clase es la nula.

**Demostración · [Teorema 9.8](https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html#c09-dim).** Sea $\{\mathbf w_1,\dots,\mathbf w_k\}$ una base de $W$. Por el teorema de completar a base ([capítulo 7](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html)) se extiende a una base $\{\mathbf w_1,\dots,\mathbf w_k,\mathbf v_{k+1},\dots,\mathbf v_n\}$ de $V$. Basta ver que las $n-k$ clases $[\mathbf v_{k+1}],\dots,[\mathbf v_n]$ son una base de $V/W$. *Generan.* Todo $\mathbf v\in V$ es $\sum a_i\mathbf w_i+\sum b_j\mathbf v_j$. Como $[\mathbf w_i]=\mathbf 0$, la linealidad de $\pi$ da $[\mathbf v]=\sum b_j[\mathbf v_j]$. *Son independientes.* Si $\sum b_j[\mathbf v_j]=\mathbf 0$, entonces $\sum b_j\mathbf v_j\in W$, así que es $\sum a_i\mathbf w_i$ para ciertos $a_i$. La igualdad $\sum a_i\mathbf w_i-\sum b_j\mathbf v_j=\mathbf 0$ es una combinación de la base de $V$, y todos los coeficientes son $0$. $\blacksquare$

∎

*Diagrama: **La demostración en una imagen.** Una base de $V$ se parte en dos: los vectores de $W$, que al pasar al cociente se vuelven la clase nula, y los vectores añadidos, que quedan como base de $V/W$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html#09-diagrama-5))

**Ejemplo 9.9** (un cociente en $\mathbb R^4$). Sea $W=\operatorname{gen}\{(1,1,0,0),(0,0,1,1)\}$, de dimensión 2. Entonces $\dim(\mathbb R^4/W)=2$, y $\{(1,0,0,0),(0,0,1,0)\}$ completa la base de $W$ a una de $\mathbb R^4$. Escribiendo $(3,1,4,2)=1\cdot(1,1,0,0)+2\cdot(0,0,1,1)+2\cdot(1,0,0,0)+2\cdot(0,0,1,0)$, su clase es $2[\mathbf e_1]+2[\mathbf e_3]$, con nombre $(2,2)$.

*Diagrama: **Cuántos números dan nombre a una clase.** En $\mathbb R^4$, la dimensión de $W$ va de 0 a 4. Cuando $W$ crece, quedan menos parámetros: $\dim(\mathbb R^4/W)=4-\dim W$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html#09-diagrama-6))

> **Laboratorio interactivo: Contar dimensiones: mueve la dimensión de W dentro de R⁴ y mira cuántos parámetros hacen falta para nombrar una clase**
>
> Elige $k=\dim W$ entre 0 y 4 y un vector $\mathbf v\in\mathbb R^4$. La lectura lo escribe como combinación de la base de $W$ y de los vectores canónicos añadidos: los primeros $k$ coeficientes no cuentan (los absorbe $W$) y los $4-k$ restantes son el nombre de la clase. El botón «Sumar un vector de $W$» cambia $\mathbf v$ sin cambiar su nombre.
>
> Los vectores de W son w₁ = (1, 1, 0, 0), w₂ = (0, 1, 1, 0), w₃ = (0, 0, 1, 1), w₄ = (0, 0, 0, 1); W = gen{w₁, …, wₖ}. Los que se añaden son los canónicos e(k+1), …, e4.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html#09-lab-4

Un par de consecuencias que se usan todo el tiempo. Si $\dim W=\dim V$, el cociente tiene dimensión $0$ y es $\{\mathbf 0\}$ (todo es una sola clase); si $W=\{\mathbf 0\}$, el cociente tiene la dimensión de $V$ y cada clase es un solo vector, así que $V/\{\mathbf 0\}$ es $V$ con otro nombre. Y como la dimensión de $W$ nunca supera la de $V$, un cociente nunca es «más grande» que el espacio original.

El teorema contiene lo que el [capítulo 8](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html) contaba con matrices: si $W=\operatorname{Nu}(A)$, la dimensión de $\mathbb K^n/\operatorname{Nu}(A)$ es $n-\operatorname{nul}(A)=\operatorname{rg}(A)$. Cada clase de $\mathbb K^n$ módulo el núcleo es el conjunto de vectores que $A$ manda al mismo punto, y eso se volverá un teorema en el [capítulo 11](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html).

### Práctica (en la terminal): Nombrar clases de R⁴ módulo W con NumPy

Vas a elegir una base de $W$, completarla con vectores canónicos y calcular el nombre de la clase de un vector. Después comprobarás que cambiar de representante no cambia el nombre y que el nombre de una suma es la suma de los nombres. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-lineal`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-lineal
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal
source .venv/bin/activate
```

1. Guarda este programa como `cociente.py` dentro de `algebra-lineal`.

```
"""Clases de R^4 módulo W, con NumPy.

Uso: python cociente.py
"""
import numpy as np

np.set_printoptions(precision=3, suppress=True)

# W = gen{(1,1,0,0), (0,0,1,1)}: una base en las columnas
Wb = np.array([[1, 1, 0, 0],
               [0, 0, 1, 1]], dtype=float).T
# Un complemento: e1 y e3. Wb y Cb forman una base de R^4
Cb = np.array([[1, 0, 0, 0],
               [0, 0, 1, 0]], dtype=float).T
B = np.hstack([Wb, Cb])

def clase(v):
    """Nombre de v + W: las 2 últimas coordenadas en la base B."""
    return np.linalg.solve(B, v)[2:]

u = np.array([3, 1, 4, 2], dtype=float)
v = np.array([1, 0, 2, 5], dtype=float)
dimW = np.linalg.matrix_rank(Wb)
print("dim W =", dimW, "  dim V/W =", 4 - dimW)
print("clase de u:", clase(u), " clase de v:", clase(v))

# Otro representante de la clase de u: se suma un vector de W
u2 = u + Wb @ np.array([2, 3])
print("u2 = u + w:", u2, " su clase:", clase(u2))

# La suma de clases no depende de los representantes
v2 = v + Wb @ np.array([-1, 4])
print("clase de u + v   :", clase(u + v))
print("clase de u2 + v2 :", clase(u2 + v2))
print("suma de las clases:", clase(u) + clase(v))

# Un vector que no está en W cambia de clase
e2 = np.array([0, 1, 0, 0])
print("clase de u + e2  :", clase(u + e2))
```

2. Córrelo:

```
# Windows
python cociente.py

# macOS y Linux
python3 cociente.py
```

En esta máquina, la salida fue:

```
dim W = 2   dim V/W = 2
clase de u: [2. 2.]  clase de v: [ 1. -3.]
u2 = u + w: [5. 3. 7. 5.]  su clase: [2. 2.]
clase de u + v   : [ 3. -1.]
clase de u2 + v2 : [ 3. -1.]
suma de las clases: [ 3. -1.]
clase de u + e2  : [1. 2.]
```

**Qué observar:** $\mathbf u$ y $\mathbf u_2=\mathbf u+\mathbf w$ son vectores distintos con el mismo nombre, $(2,2)$: están en la misma clase. La clase de $\mathbf u+\mathbf v$ y la de $\mathbf u_2+\mathbf v_2$ coinciden con la suma de los nombres, $(3,-1)$, como pide el teorema de buena definición. Sumar $\mathbf e_2$, que no está en $W$, sí cambia el nombre.

## El cociente como herramienta: complementos y proyecciones

Para trabajar con $V/W$ conviene tener en cada clase un representante cómodo. Un **complemento** lo da.

Es la misma idea con la que se escoge un representante de cada hora del reloj: «las 2 de la tarde» y «las 14» son la misma hora, pero se acuerda usar un solo nombre. Aquí, en lugar de un número entre 0 y 11, se elige un punto en un subespacio que corte a cada clase una sola vez.

**Definición 9.10** (complemento). Un subespacio $U$ de $V$ es un **complemento** (*complement*) de $W$ si $V=W\oplus U$: todo vector de $V$ se escribe de una sola manera como $\mathbf w+\mathbf u$, con $\mathbf w\in W$ y $\mathbf u\in U$ (la [suma directa](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html)).

Un complemento no es único. En $\mathbb R^2$, con $W$ la recta $y=x$, sirven $U_1=\operatorname{gen}\{(1,0)\}$ y $U_2=\operatorname{gen}\{(0,1)\}$, pero $W$ mismo no sirve, porque $W\cap W\ne\{\mathbf 0\}$. El cociente, en cambio, es uno solo, y los complementos son sus «copias» dentro de $V$.

Lo que el [capítulo 7](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html) dejó pendiente: en dimensión finita todo subespacio tiene al menos un complemento. Se completa una base $\{\mathbf w_1,\dots,\mathbf w_k\}$ de $W$ a una base de $V$ con los vectores $\mathbf v_{k+1},\dots,\mathbf v_n$, y $U=\operatorname{gen}\{\mathbf v_{k+1},\dots,\mathbf v_n\}$ es un complemento: todo vector de $V$ es combinación de la base completa, o sea un vector de $W$ más uno de $U$, y la independencia de la base completa obliga a que esa escritura sea única.

**Proposición 9.11** (cada clase corta al complemento en un punto). Si $U$ es un complemento de $W$, entonces cada clase $\mathbf v+W$ corta a $U$ en exactamente un vector, y la restricción de $\pi$ a $U$ es una biyección lineal $U\to V/W$. En particular $\dim U=\dim(V/W)$.

**Demostración · [Proposición 9.11](https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html#c09-prop-complemento).** Dado $\mathbf v\in V$, se escribe $\mathbf v=\mathbf w+\mathbf u$ de una sola manera, y $\mathbf u=\mathbf v-\mathbf w\in(\mathbf v+W)\cap U$: la clase corta a $U$. Si $\mathbf u'\in(\mathbf v+W)\cap U$ también, entonces $\mathbf u-\mathbf u'\in W\cap U=\{\mathbf 0\}$ (la suma es directa), así que $\mathbf u'=\mathbf u$. Por tanto $\pi|_U$ es biyectiva, y lineal porque $\pi$ lo es. $\blacksquare$

∎

*Diagrama: **Dos complementos, un solo cociente.** La misma recta $W$ y las mismas clases cortan a dos complementos distintos, $U_1$ y $U_2$, cada una en un punto. Los puntos de intersección cambian, pero las dos rectas son copias del mismo cociente.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html#09-diagrama-7))

> **Laboratorio interactivo: Complemento y cociente: elige un complemento de W y mira que cada clase lo corta en exactamente un punto**
>
> Elige $W$ y una recta $U$ en $\mathbb R^2$ y mueve la clase con un deslizador. La lectura dice si $U$ es un complemento de $W$ y marca el punto donde la clase corta a $U$. Prueba con $U=W$: deja de ser un complemento y las clases dejan de cortarlo bien.
>
> Cambia U y la clase. Si U es un complemento de W, cada clase corta a U en un solo punto verde.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html#09-lab-5

Esa copia es el uso práctico del cociente: en vez de trabajar con clases (conjuntos), se trabaja con un representante elegido en $U$, y el cálculo es el de $\mathbb K^{\,n-k}$. También explica las proyecciones. Si $V=W\oplus U$, la **proyección sobre $U$ a lo largo de $W$** manda $\mathbf w+\mathbf u$ a $\mathbf u$, es lineal y vale $\pi$ seguida del isomorfismo $V/W\to U$. Con $W$ la recta $y=x$ y $U_1$ el eje $x$, el vector $(3,1)$ se escribe $1\cdot(1,1)+(2,0)$, y su proyección es $(2,0)$. Es una matriz idempotente, como las del [capítulo 2](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html): proyectar dos veces es proyectar una.

Por último, el cociente permite decir en una frase algo que el [capítulo 8](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html) contaba con ecuaciones: dos soluciones del mismo sistema $A\mathbf x=\mathbf b$ difieren en un vector del núcleo, es decir, son congruentes módulo $\operatorname{Nu}(A)$.

**Ejemplo 9.12** (las soluciones de un sistema). Con el sistema de referencia del [capítulo 1](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html), cuya matriz $A_0$ es invertible, el núcleo es $\{\mathbf 0\}$ y la única solución es una clase de un solo vector: $\mathbf x+\{\mathbf 0\}=\{(1,2,3)\}$. Con la matriz $M$ de rango 2 del [capítulo 8](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html), $\operatorname{Nu}(M)$ tiene dimensión 2 y las soluciones de $M\mathbf x=\mathbf b$ forman, cuando existen, una sola clase de $\mathbb R^4$ módulo ese plano: dos parámetros libres, dos direcciones del núcleo.

*Diagrama: **Cuatro cocientes.** Espacio, subespacio, cociente y dimensión en cuatro casos. En el último, $V$ y $W$ tienen dimensión infinita y la resta $\infty-\infty$ no dice nada, pero el cociente tiene dimensión 1.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html#09-diagrama-8))

> **En la práctica.** **Síndromes y códigos correctores.** Cuando un archivo o un mensaje viaja por un cable o un disco, algunos bits cambian. Un **código corrector** (*error-correcting code*) añade bits de control; el código de Hamming de $7$ bits ($4$ de datos y $3$ de control) trabaja sobre el cuerpo (*field*) $\mathbb F_2=\{0,1\}$ (que se define en [Álgebra abstracta](https://aaramirez.github.io/mate-algebra/temario.html)). Las palabras válidas forman un subespacio $C=\operatorname{Nu}(H)\subset\mathbb F_2^7$ de dimensión 4. Al recibir $\mathbf r$, el receptor calcula el **síndrome** (*syndrome*) $H\mathbf r\in\mathbb F_2^3$. Dos palabras tienen el mismo síndrome si y solo si difieren en una palabra válida: el síndrome nombra la clase de $\mathbf r$ en $\mathbb F_2^7/C$, que tiene $2^{7-4}=8$ clases. Una es la de las palabras válidas y las otras siete corresponden a «un error en la posición 1, 2, …, 7», y con eso el receptor sabe qué bit voltear. Es la fórmula de la dimensión del cociente, trabajando.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Sea $W=\operatorname{gen}\{(1,2)\}\subset\mathbb R^2$. ¿Es $(3,5)\sim_W(5,9)$? ¿Y $(3,5)\sim_W(4,6)$?

**Pista.** Resta los vectores y mira si el resultado es un múltiplo de $(1,2)$.

**Solución.** $(3,5)-(5,9)=(-2,-4)=-2(1,2)\in W$: sí. $(3,5)-(4,6)=(-1,-1)$ no es múltiplo de $(1,2)$: no.

**Ejercicio 9.2** ★☆☆. Sea $W=\{(x,y,z):x+y+z=0\}$. Describe la clase $(1,2,3)+W$ y decide si $(0,0,6)$ pertenece a ella.

**Pista.** La suma $x+y+z$ es constante en cada clase.

**Solución.** Es el plano $x+y+z=6$. Como $0+0+6=6$, $(0,0,6)$ pertenece a la clase.

**Ejercicio 9.3** ★★☆. Con $W=\operatorname{gen}\{(1,1)\}$, calcula $\bigl((2,0)+W\bigr)+\bigl((0,3)+W\bigr)$ y $3\bigl((2,0)+W\bigr)$, y da en cada caso otro representante.

**Pista.** Suma representantes. Un vector $(a,b)$ y $(a+t,b+t)$ son de la misma clase.

**Solución.** La suma es $(2,3)+W$, y otro representante es $(0,1)$. El triple es $(6,0)+W$, con otro representante $(7,1)$.

**Ejercicio 9.4** ★★☆. Sea $V=\mathbb R^5$ y $W$ generado por $(1,0,1,0,0)$, $(0,1,0,1,0)$ y $(1,1,1,1,0)$. Halla $\dim(V/W)$.

**Pista.** El tercer vector se relaciona con los dos primeros: calcula primero $\dim W$.

**Solución.** El tercero es la suma de los dos primeros, y estos son independientes: $\dim W=2$. Entonces $\dim(V/W)=5-2=3$.

**Ejercicio 9.5** ★★☆. En $V=\mathcal P_3$, sea $W=\operatorname{gen}\{x,x^2,x^3\}$. ¿Qué dimensión tiene $V/W$ y cuándo $p\sim_Wq$?

**Pista.** $p-q\in W$ significa que $p-q$ no tiene término independiente.

**Solución.** $\dim V=4$ y $\dim W=3$, luego $\dim(V/W)=1$. Se cumple $p\sim_Wq$ si y solo si $p(0)=q(0)$: la clase de un polinomio la nombra su término independiente.

**Ejercicio 9.6** ★★☆. Con $W=\operatorname{gen}\{(1,1,0,0),(0,0,1,1)\}$ y el complemento $\{\mathbf e_1,\mathbf e_3\}$ del ejemplo, halla el nombre de la clase de $(5,2,1,3)$ y comprueba que $(5,2,1,3)\sim_W(3,0,-1,1)$.

**Pista.** Escribe $(5,2,1,3)=a(1,1,0,0)+b(0,0,1,1)+c\,\mathbf e_1+d\,\mathbf e_3$ y resuelve.

**Solución.** Coordenada a coordenada: $a+c=5$, $a=2$, $b+d=1$, $b=3$, de donde $c=3$ y $d=-2$. El nombre es $(3,-2)$. Además $(5,2,1,3)-(3,0,-1,1)=(2,2,2,2)=2(1,1,0,0)+2(0,0,1,1)\in W$.

**Ejercicio 9.7** ★★★. Sean $W\subseteq U\subseteq V$ subespacios de dimensión finita. Demuestra que $U/W$ se identifica con un subespacio de $V/W$ y que $\dim(U/W)+\dim(V/U)=\dim(V/W)$.

**Pista.** Mira la imagen $\pi(U)=\{\mathbf u+W:\mathbf u\in U\}$ y usa la fórmula de la dimensión del cociente tres veces.

**Solución.** $\pi(U)$ es un subespacio de $V/W$ (imagen lineal de un subespacio) y sus elementos son las clases $\mathbf u+W$ con $\mathbf u\in U$, que son las de $U/W$ (como $W\subseteq U$, la relación es la misma). Con el teorema, $\dim(U/W)=\dim U-\dim W$, $\dim(V/U)=\dim V-\dim U$ y $\dim(V/W)=\dim V-\dim W$. La suma de las dos primeras es la tercera.

**Ejercicio 9.8** ★★★. Demuestra que si $U_1$ y $U_2$ son dos complementos de $W$ en $V$, entonces $\dim U_1=\dim U_2$ y existe un isomorfismo lineal $U_1\to U_2$ que cumple $\mathbf u_2-\mathbf u_1\in W$ para cada $\mathbf u_1\in U_1$ y su imagen $\mathbf u_2$.

**Pista.** Compón $\pi|_{U_1}$ con la inversa de $\pi|_{U_2}$.

**Solución.** Por la proposición de los complementos, $\pi|_{U_1}\colon U_1\to V/W$ y $\pi|_{U_2}\colon U_2\to V/W$ son biyecciones lineales, así que las dimensiones coinciden y $\varphi=(\pi|_{U_2})^{-1}\circ\pi|_{U_1}$ es un isomorfismo $U_1\to U_2$. Si $\mathbf u_2=\varphi(\mathbf u_1)$, entonces $\pi(\mathbf u_2)=\pi(\mathbf u_1)$, o sea $\mathbf u_2-\mathbf u_1\in W$.

## Con la IA

### Prompt para la IA: Mi cociente favorito

```
Te cuento un espacio $V$ y un subespacio $W$ (por ejemplo, las matrices de $2\times2$ y las de traza cero). Sin darme la respuesta, pregúntame: cuántos números hacen falta para nombrar una clase, qué dos elementos son congruentes y cómo comprobaría que la suma de clases no depende de los representantes.
```

### Prompt para la IA: Revisar mi demostración

```
Te pego mi demostración de que $\dim(V/W)=\dim V-\dim W$. No la reescribas: dime si usé bien que las clases de los vectores de $W$ son nulas, dónde uso la independencia de la base de $V$ y qué falta si $V$ tuviera dimensión infinita.
```

## La idea clave

Cocientar por un subespacio es mirar el espacio sin distinguir lo que difiere en ese subespacio: las clases son copias trasladadas de $W$, las operaciones con representantes están bien definidas, y el espacio resultante tiene dimensión $\dim V-\dim W$.

## Pruébate

### Pruébate

- **¿Cuándo dos vectores son congruentes módulo $W$?**
  Respuesta: Cuando su diferencia pertenece a $W$.
- **¿Por qué una clase lateral $\mathbf v+W$ con $\mathbf v\notin W$ no es un subespacio?**
  Respuesta: No contiene al vector nulo.
- **¿Qué hay que comprobar para que $(\mathbf u+W)+(\mathbf v+W)=(\mathbf u+\mathbf v)+W$ defina una suma?**
  Respuesta: Que el resultado no dependa de los representantes: si cambias $\mathbf u$ y $\mathbf v$ por vectores de sus clases, la suma queda en la misma clase.
- **¿Cuál es la dimensión de $\mathbb R^7/W$ si $\dim W=3$?**
  Respuesta: $7-3=4$.
- **¿Qué núcleo tiene $\pi\colon V\to V/W$?**
  Respuesta: Es $W$.
- **¿Cuántos puntos de un complemento $U$ tiene cada clase?**
  Respuesta: Exactamente uno.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué relación hay entre los restos módulo $n$ (aritmética del reloj) y el cociente $V/W$?
   Pista: busca «quotient group Z/nZ».
2. ¿Qué es el espacio proyectivo y por qué sus puntos son clases de vectores no nulos módulo múltiplos escalares?
   Pista: busca «projective space as quotient».
3. ¿Qué es el primer teorema del isomorfismo y cómo lo explica un cociente por el núcleo?
   Pista: busca «first isomorphism theorem vector spaces».
4. ¿Qué es la matriz $H$ del código de Hamming y por qué es un código perfecto?
   Pista: busca «Hamming code parity-check matrix perfect code».
5. ¿Por qué en dimensión infinita la existencia de un complemento de cada subespacio necesita el axioma de elección?
   Pista: busca «every subspace has a complement axiom of choice» y mira el capítulo de [Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/12-axioma-de-eleccion.html).

## Para saber más

### Para saber más

- [Quotient space (linear algebra)](https://en.wikipedia.org/wiki/Quotient_space_%28linear_algebra%29) · definición, ejemplos y propiedad universal, en inglés
- [Coset](https://en.wikipedia.org/wiki/Coset) · clases laterales en grupos y espacios vectoriales, en inglés
- [Hamming(7,4)](https://en.wikipedia.org/wiki/Hamming%287%2C4%29) · el código corrector que usa el cociente por síndrome, en inglés
- [Syndrome decoding](https://en.wikipedia.org/wiki/Syndrome_decoding) · cómo se corrige un error con el síndrome, en inglés
- [Rank–nullity theorem](https://en.wikipedia.org/wiki/Rank%E2%80%93nullity_theorem) · el teorema del capítulo siguiente, que da la misma dimensión de otra manera, en inglés
- [Álgebra lineal con NumPy](https://numpy.org/doc/stable/reference/routines.linalg.html) · solve, matrix_rank y las demás funciones de la práctica, en inglés

---

# Transformaciones lineales, núcleo e imagen

*Girar una foto, proyectar una sombra sobre el piso, derivar un polinomio: son acciones muy distintas, pero las tres respetan la suma y los múltiplos. Eso las hace transformaciones lineales, y la idea que ordena todo el curso: una función entre espacios vectoriales que respeta su estructura. De cada una interesa lo que aplasta en cero (el núcleo), lo que alcanza (la imagen) y la cuenta que las une: lo que se pierde más lo que se alcanza es todo el espacio de partida.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Definición y ejemplos: rotar, proyectar, reflejar, derivar

En [Geometría](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html) las transformaciones del plano que dejan el origen quieto se resumían en una matriz de $2\times2$. Aquí se da el paso general: funciones entre espacios vectoriales cualesquiera, no solo $\mathbb R^2$, definidas por la propiedad que las hace tratables.

**Definición 10.1** (transformación lineal). Sean $V$ y $W$ espacios vectoriales sobre $\mathbb K$. Una función $T\colon V\to W$ es una **transformación lineal** (*linear map*, también *linear transformation*) si para todo $\mathbf u,\mathbf v\in V$ y todo $a\in\mathbb K$:

$$
T(\mathbf u+\mathbf v)=T(\mathbf u)+T(\mathbf v),\qquad T(a\mathbf v)=a\,T(\mathbf v).
$$

Si $V=W$, se llama **operador** (*operator*).

La primera condición dice que da igual sumar antes o después de transformar; la segunda, que da igual escalar antes o después. Las dos juntas equivalen a $T(a\mathbf u+b\mathbf v)=aT(\mathbf u)+bT(\mathbf v)$, y de ahí, por inducción, $T$ respeta cualquier combinación lineal. De $T(\mathbf 0)=T(0\cdot\mathbf 0)=0\,T(\mathbf 0)=\mathbf 0$ sale una prueba rápida de que $T$ lineal manda el vector nulo al nulo.

*Diagrama: **Lo que exige la linealidad.** Sumar y luego transformar da lo mismo que transformar y luego sumar (arriba); escalar y luego transformar da lo mismo que transformar y luego escalar (abajo). Es lo que se cumple al deformar la casita con una matriz.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html#10-diagrama-1))

**Ejemplo 10.2** (siete transformaciones lineales). (1) Si $A\in M_{m\times n}(\mathbb K)$, $T_A\colon\mathbb K^n\to\mathbb K^m$, $T_A(\mathbf x)=A\mathbf x$, es lineal por las propiedades del producto de matrices ([capítulo 2](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html)). (2) La rotación $R_\theta$ y (3) la reflexión en una recta por el origen son $T_A$ con $A$ de $2\times2$; (4) la proyección sobre el plano $xy$, $T(x,y,z)=(x,y,0)$, es $T_A$ con $A$ de $3\times3$. (5) La derivada $D\colon\mathcal P_3\to\mathcal P_3$, porque $(p+q)'=p'+q'$ y $(ap)'=ap'$. (6) La evaluación $p\mapsto p(2)$, de $\mathcal P_3$ en $\mathbb R$. (7) La traza $\operatorname{tr}\colon M_n(\mathbb K)\to\mathbb K$.

Tres de esos ejemplos viven fuera de $\mathbb K^n$ (la derivada, la evaluación y la traza), y por eso el concepto vale la pena: la derivada no es una matriz sino una regla sobre polinomios, y sin embargo se comporta como una.

Una forma de verlo: una transformación lineal es una máquina que no inventa nada. Si le entran dos vectores sumados, sale la suma de lo que saldría de cada uno; si le entra un vector al doble, sale el doble. Por eso se puede estudiar con un número finito de casos (una base) y por eso lleva el nombre de «lineal»: la imagen de una recta que pasa por el origen es una recta que pasa por el origen, o un punto, y nunca una curva. Las matrices son el ejemplo principal, pero el [capítulo 11](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html) mostrará que, escogida una base, toda transformación entre espacios de dimensión finita es una matriz.

**Ejemplo 10.3** (tres que no lo son). La traslación $T(x,y)=(x+1,y)$ no es lineal: $T(\mathbf 0)=(1,0)\ne\mathbf 0$. La función $T(x,y)=(x^2,y)$ tampoco: $T(2\cdot(1,0))=(4,0)$ y $2\,T(1,0)=(2,0)$. Y $T(x,y)=(x+y,\,1)$ falla de nuevo en el origen. Regla práctica: si $T(\mathbf 0)\ne\mathbf 0$, no es lineal; si $T(\mathbf 0)=\mathbf 0$, hay que probar las dos condiciones.

*Diagrama: **Lineal o no lineal, con números.** Se prueban cuatro funciones con $\mathbf u=(1,0)$ y $\mathbf v=(1,1)$: se compara $T(\mathbf u+\mathbf v)$ con $T(\mathbf u)+T(\mathbf v)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html#10-diagrama-2))

> **Laboratorio interactivo: ¿Lineal o no? Prueba traslaciones, rotaciones y x ↦ x² sobre dos vectores y mira si T(u + v) = T(u) + T(v)**
>
> Arrastra $\mathbf u$ y $\mathbf v$ y elige la función. Los puntos verde $T(\mathbf u+\mathbf v)$ y anillo $T(\mathbf u)+T(\mathbf v)$ coinciden si la función es lineal; el deslizador $c$ compara $T(c\,\mathbf u)$ con $c\,T(\mathbf u)$.
>
> Arrastra u y v (puntos naranjas) o usa los deslizadores. Si el punto verde y el anillo no coinciden, T no es lineal.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html#10-lab-3

Para derivar, el siguiente laboratorio aplica $D$ a polinomios de grado $\le3$ y comprueba las dos condiciones con los coeficientes.

> **Laboratorio interactivo: Derivar es lineal: aplica la derivada a polinomios de grado 3 y mira su matriz, su núcleo (las constantes) y su imagen**
>
> Escribe los coeficientes de $p$ y de $q$. La lectura calcula $D(p)$, $D(q)$ y $D(p+q)$ y comprueba que $D(p+q)=D(p)+D(q)$; la matriz de $D$ en la base $\{1,x,x^2,x^3\}$ multiplica el vector de coeficientes. La gráfica muestra $p$ y $p'$.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html#10-lab-4

## Una transformación queda determinada por lo que hace en una base

Una transformación entre espacios de dimensión finita no necesita describirse punto por punto: basta decir qué hace con una base. Es la razón por la que un cuadro de números (la matriz) puede contener toda la transformación.

**Teorema 10.4** (una transformación lineal queda determinada por una base). Sean $\{\mathbf v_1,\dots,\mathbf v_n\}$ una base de $V$ y $\mathbf w_1,\dots,\mathbf w_n$ vectores cualesquiera de $W$. Existe una única transformación lineal $T\colon V\to W$ con $T(\mathbf v_i)=\mathbf w_i$ para todo $i$.

Antes de demostrarlo, el plano. Si $T(\mathbf e_1)=(2,1)$ y $T(\mathbf e_2)=(-1,1)$, el vector $(3,4)=3\mathbf e_1+4\mathbf e_2$ va a $3(2,1)+4(-1,1)=(2,7)$, sin saber nada más de $T$. La demostración es esa cuenta, y esa cuenta además define $T$ en general.

**Demostración · [Teorema 10.4](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html#c10-extension).** Unicidad. Si $T$ es lineal y $T(\mathbf v_i)=\mathbf w_i$, todo $\mathbf v=\sum a_i\mathbf v_i$ cumple $T(\mathbf v)=\sum a_i\mathbf w_i$: el valor está forzado. Existencia. Como cada $\mathbf v$ tiene coordenadas únicas $a_i$ ([capítulo 7](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html)), la fórmula $T(\mathbf v)=\sum a_i\mathbf w_i$ define una función. Es lineal: las coordenadas de $\mathbf u+\mathbf v$ son las sumas de las de $\mathbf u$ y $\mathbf v$, y las de $c\mathbf v$ son $c$ veces las de $\mathbf v$. Y $T(\mathbf v_i)=\mathbf w_i$ porque las coordenadas de $\mathbf v_i$ son $(0,\dots,1,\dots,0)$. $\blacksquare$

∎

Caso $V=\mathbb K^n$, $W=\mathbb K^m$ con la base canónica: si $\mathbf a_j=T(\mathbf e_j)$, entonces $T(\mathbf x)=\sum x_j\mathbf a_j=A\mathbf x$ con $A=(\mathbf a_1\ \cdots\ \mathbf a_n)$, por el [producto como combinación de columnas](https://aaramirez.github.io/mate-algebra-lineal/02-algebra-de-matrices.html). Toda transformación lineal de $\mathbb K^n$ en $\mathbb K^m$ es multiplicar por una matriz, y sus columnas son las imágenes de la base canónica. La matriz en otras bases es el tema del [capítulo 11](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html).

**Ejemplo 10.5** (la casita). Con $T(\mathbf e_1)=(2,1)$ y $T(\mathbf e_2)=(-1,1)$, $A=\begin{pmatrix}2&-1\\1&1\end{pmatrix}$. Los vértices de la casita $(0,0),(2,0),(2,2),(1,3),(0,2)$ van a $(0,0),(4,2),(2,4),(-1,4),(-2,2)$. El área pasa de $5$ a $5\,\lvert\det A\rvert=15$.

*Diagrama: **Dos imágenes bastan.** A la izquierda, la casita con los vectores $\mathbf e_1$ y $\mathbf e_2$; a la derecha, la casita transformada con sus imágenes $T(\mathbf e_1)$ y $T(\mathbf e_2)$. Todo vértice $(x,y)$ va a $x\,T(\mathbf e_1)+y\,T(\mathbf e_2)$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html#10-diagrama-3))

> **Laboratorio interactivo: La figura transformada: elige la imagen de dos vectores básicos y mira cómo se deforma toda la figura del plano**
>
> Arrastra los puntos que son $T(\mathbf e_1)$ y $T(\mathbf e_2)$, o escribe los números. La casita, con su ventana, y la cuadrícula se deforman. Arrastra también el punto $\mathbf p$ y mira que $T(\mathbf p)=x\,T(\mathbf e_1)+y\,T(\mathbf e_2)$.
>
> Arrastra los puntos naranjas de T(e₁) y T(e₂), o escribe los números; arrastra también p (anillo). Toda la figura se mueve con ellos.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html#10-lab-1

La derivada es un caso de dimensión infinita en espíritu, pero con $\mathcal P_3$ se queda finita: $D(1)=0$, $D(x)=1$, $D(x^2)=2x$, $D(x^3)=3x^2$ determinan toda la transformación.

## Núcleo e imagen

**Definición 10.6** (núcleo e imagen). Para $T\colon V\to W$ lineal, el **núcleo** (*kernel*, *null space*) es $\ker T=\{\mathbf v\in V:T(\mathbf v)=\mathbf 0\}$, y la **imagen** (*image*, *range*) es $\operatorname{Im}T=\{T(\mathbf v):\mathbf v\in V\}\subseteq W$. Sus dimensiones se llaman **nulidad** $\operatorname{nul}T=\dim\ker T$ y **rango** $\operatorname{rg}T=\dim\operatorname{Im}T$.

El núcleo es lo que $T$ aplasta en cero; la imagen es lo que $T$ alcanza.

**Proposición 10.7** (son subespacios). $\ker T$ es un subespacio de $V$ y $\operatorname{Im}T$ es un subespacio de $W$.

**Demostración · [Proposición 10.7](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html#c10-subespacios).** Se usa el [criterio del subespacio](https://aaramirez.github.io/mate-algebra-lineal/05-espacios-y-subespacios.html). $\mathbf 0\in\ker T$ y, si $T(\mathbf u)=T(\mathbf v)=\mathbf 0$, entonces $T(a\mathbf u+b\mathbf v)=a\mathbf 0+b\mathbf 0=\mathbf 0$. Para la imagen, $\mathbf 0=T(\mathbf 0)$ y $aT(\mathbf u)+bT(\mathbf v)=T(a\mathbf u+b\mathbf v)$. $\blacksquare$

∎

**Ejemplo 10.8** (tres núcleos). La proyección $T(x,y,z)=(x,y,0)$ tiene núcleo el eje $z$ (una recta) e imagen el plano $xy$. La derivada $D$ tiene núcleo las constantes (un polinomio de derivada cero es constante) e imagen $\mathcal P_2$: todo polinomio de grado $\le2$ es derivada de uno de grado $\le3$. Para $T_A$, $\ker T_A=\operatorname{Nu}(A)$ e $\operatorname{Im}T_A=\operatorname{Col}(A)$: los espacios del [capítulo 8](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html) son el núcleo y la imagen de la transformación que la matriz define.

Con la matriz de rango 2 del capítulo 8, $M=\begin{pmatrix}1&2&0&1\\2&4&1&4\\3&6&1&5\end{pmatrix}$, la transformación $T_M\colon\mathbb R^4\to\mathbb R^3$ tiene núcleo $\operatorname{gen}\{(-2,1,0,0),(-1,0,-2,1)\}$ e imagen $\operatorname{gen}\{(1,2,3),(0,1,1)\}$, un plano de $\mathbb R^3$. Los vectores del núcleo, combinaciones de $(-2,1,0,0)$ y $(-1,0,-2,1)$, se mandan a $\mathbf 0$; lo que se alcanza es el plano de las combinaciones de las columnas pivote.

*Diagrama: **Qué aplasta y qué alcanza.** La proyección de $\mathbb R^3$ sobre el plano $xy$: el eje $z$ (el núcleo) cae en el origen, y el plano $xy$ (la imagen) es todo lo que se alcanza. Cada punto de una recta vertical va al mismo punto del plano.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html#10-diagrama-4))

> **Laboratorio interactivo: El núcleo aplastado: una proyección de R³ en un plano y la recta que manda al origen**
>
> Elige el plano y la dirección de proyección y mueve $\mathbf p$ con los deslizadores. La recta de $\mathbf p$ en la dirección de proyección va toda al mismo punto del plano; la que pasa por el origen es el núcleo.
>
> Mueve p con los deslizadores. Arrastrar en un lugar vacío gira la vista. Mira que todos los puntos de la recta punteada por p tienen la misma imagen.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html#10-lab-2

## El teorema de la dimensión (rango-nulidad), con demostración

Una tabla de ejemplos sugiere la cuenta. La proyección de $\mathbb R^3$: $\operatorname{nul}=1$, $\operatorname{rg}=2$, suma $3$. La derivada en $\mathcal P_3$: $1+3=4$. La matriz $M\in M_{3\times4}$ del [capítulo 8](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html), de rango 2: núcleo de dimensión 2, $2+2=4$. Siempre da la dimensión del espacio de partida: es el teorema de la dimensión, o de rango-nulidad (*rank–nullity theorem*).

**Teorema 10.9** (teorema de la dimensión (rango-nulidad)). Si $V$ tiene dimensión finita y $T\colon V\to W$ es lineal, entonces $\dim V=\dim\ker T+\dim\operatorname{Im}T$, es decir, $\operatorname{nul}T+\operatorname{rg}T=\dim V$.

La idea es la del cociente: se toma una base del núcleo y se completa a una de $V$. Los vectores añadidos se transforman en una base de la imagen, y los del núcleo se pierden. Es la misma demostración que la de $\dim(V/W)$ del [capítulo 9](https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html).

**Demostración · [Teorema 10.9](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html#c10-dimension).** Sea $\{\mathbf w_1,\dots,\mathbf w_k\}$ una base de $\ker T$, completada a una base $\{\mathbf w_1,\dots,\mathbf w_k,\mathbf v_{k+1},\dots,\mathbf v_n\}$ de $V$. Basta ver que $\{T(\mathbf v_{k+1}),\dots,T(\mathbf v_n)\}$ es una base de $\operatorname{Im}T$, porque entonces $\operatorname{rg}T=n-k$. *Generan.* Todo $\mathbf v\in V$ es $\sum a_i\mathbf w_i+\sum b_j\mathbf v_j$. Como $T(\mathbf w_i)=\mathbf 0$, $T(\mathbf v)=\sum b_jT(\mathbf v_j)$. *Son independientes.* Si $\sum b_jT(\mathbf v_j)=\mathbf 0$, entonces $T(\sum b_j\mathbf v_j)=\mathbf 0$: $\sum b_j\mathbf v_j\in\ker T$ y es $\sum a_i\mathbf w_i$. De $\sum a_i\mathbf w_i-\sum b_j\mathbf v_j=\mathbf 0$ y la independencia de la base de $V$ salen $a_i=b_j=0$. $\blacksquare$

∎

*Diagrama: **Los pasos de la demostración.** Una base de $\ker T$, completada a una de $V$; los vectores añadidos pasan por $T$ y forman una base de la imagen; las dimensiones suman $n$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html#10-diagrama-5))

*Diagrama: **Lo que se pierde y lo que se alcanza.** Cada barra mide $\dim V$ y se parte en nulidad (lo que se pierde) y rango (lo que se alcanza), para la proyección de $\mathbb R^3$, la derivada de $\mathcal P_3$ y la matriz $M$ de rango 2.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html#10-diagrama-6))

> **Laboratorio interactivo: Rango-nulidad en barras: elige una matriz 3×4 y mira las dimensiones del núcleo y de la imagen sumar siempre 4**
>
> Edita la matriz $A$ de $3\times4$ (o elige una de las predefinidas). Las dos barras miden $\operatorname{nul}$ y $\operatorname{rg}$ y siempre llenan la barra de longitud 4. Debajo, una base del núcleo y una de la imagen.
>
> Se usa en la página: https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html#10-lab-5

Si la transformación es $T_A$, el teorema es el $n=\text{pivotes}+\text{variables libres}$ del [capítulo 8](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html), ahora para cualquier espacio de dimensión finita. Si $\dim W<\dim V$, el teorema obliga a que $\ker T$ tenga algo más que el cero: con $\operatorname{rg}T\le\dim W$ queda $\operatorname{nul}T\ge\dim V-\dim W>0$, es la versión general de «más incógnitas que ecuaciones» del [capítulo 1](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html).

Otras dos consecuencias se leen igual. Si $T\colon V\to W$ es inyectiva (*injective*: vectores distintos van a vectores distintos), $\operatorname{rg}T=\dim V\le\dim W$: no se puede meter un espacio grande en uno pequeño sin perder algo. Y si $T$ es sobreyectiva (*surjective*: alcanza todo $W$), $\dim W=\operatorname{rg}T\le\dim V$: no se llena un espacio grande con uno pequeño. Los casos del límite, $\dim V=\dim W$, son los de la sección siguiente.

### Práctica (en la terminal): La matriz de la derivada con SymPy: núcleo, rango y rango más nulidad

Vas a construir la matriz de la derivada en los polinomios de grado $\le3$ (base $\{1,x,x^2,x^3\}$), a calcular su núcleo y su rango, y a comprobar el teorema de la dimensión. Necesitas Python 3.10 o más reciente. Las prácticas del curso usan una misma carpeta, `algebra-lineal`: si ya hiciste la práctica del capítulo 1, entra a la carpeta y activa el entorno; si no, ve al capítulo 1 y créala.

```
# Windows
cd $HOME\algebra-lineal
.venv\Scripts\activate

# macOS y Linux
cd ~/algebra-lineal
source .venv/bin/activate
```

1. Guarda este programa como `derivada.py` dentro de `algebra-lineal`.

```
"""La derivada como transformación lineal de P_3, con SymPy.

Uso: python derivada.py
"""
from sympy import Matrix, symbols, diff, Poly

x = symbols("x")
base = [1, x, x**2, x**3]

# Columna j = coordenadas de D(base[j]) en la misma base
columnas = []
for b in base:
    d = Poly(diff(b, x), x, domain="QQ")
    coef = [d.coeff_monomial(m) for m in base]
    columnas.append(coef)
D = Matrix(columnas).T
print("Matriz de D:")
print(D)

print("Núcleo:", [list(v) for v in D.nullspace()])
print("Rango:", D.rank(), " Nulidad:", len(D.nullspace()))
print("rango + nulidad =", D.rank() + len(D.nullspace()))

# D de p = 2 - x + 4x^3, calculado con la matriz y directamente
p = Matrix([2, -1, 0, 4])
print("D*p =", list(D * p), "  derivada directa:", diff(2 - x + 4 * x**3, x))

# Linealidad: D(p + q) = D(p) + D(q)
q = Matrix([1, 3, -2, 5])
print("D(p+q) = D p + D q:", D * (p + q) == D * p + D * q)

# La imagen: columnas independientes de D
print("Imagen (base):", [list(c) for c in D.columnspace()])
```

2. Córrelo:

```
# Windows
python derivada.py

# macOS y Linux
python3 derivada.py
```

En esta máquina, la salida fue:

```
Matriz de D:
Matrix([[0, 1, 0, 0], [0, 0, 2, 0], [0, 0, 0, 3], [0, 0, 0, 0]])
Núcleo: [[1, 0, 0, 0]]
Rango: 3  Nulidad: 1
rango + nulidad = 4
D*p = [-1, 0, 12, 0]   derivada directa: 12*x**2 - 1
D(p+q) = D p + D q: True
Imagen (base): [[1, 0, 0, 0], [0, 2, 0, 0], [0, 0, 3, 0]]
```

**Qué observar:** el núcleo es $\operatorname{gen}\{(1,0,0,0)\}$, es decir, el polinomio $1$: las constantes. El rango es 3 y la nulidad 1, y $3+1=4=\dim\mathcal P_3$. Multiplicar $D$ por las coordenadas de $p=2-x+4x^3$ da $(-1,0,12,0)$, o sea $-1+12x^2$, lo mismo que derivar directamente. La imagen está generada por $1$, $2x$ y $3x^2$: es $\mathcal P_2$, y por eso la derivada no es sobreyectiva en $\mathcal P_3$.

## Inyectiva, sobreyectiva e isomorfismo

Una transformación puede perder información (aplastar vectores distintos en uno) o no llegar a todo el espacio de llegada. Las palabras son las de [Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/07-funciones-como-conjuntos.html): inyectiva, sobreyectiva, biyectiva (*bijective*: las dos cosas a la vez). En una transformación lineal se leen en el núcleo y en la imagen.

**Proposición 10.10** (inyectiva y núcleo trivial). $T\colon V\to W$ lineal es inyectiva si y solo si $\ker T=\{\mathbf 0\}$. Y es sobreyectiva si y solo si $\operatorname{Im}T=W$; si $\dim W$ es finita, equivale a $\operatorname{rg}T=\dim W$.

**Demostración · [Proposición 10.10](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html#c10-inyectiva).** Si $T$ es inyectiva y $T(\mathbf v)=\mathbf 0=T(\mathbf 0)$, entonces $\mathbf v=\mathbf 0$. Recíprocamente, si $\ker T=\{\mathbf 0\}$ y $T(\mathbf u)=T(\mathbf v)$, entonces $T(\mathbf u-\mathbf v)=\mathbf 0$, luego $\mathbf u=\mathbf v$. La sobreyectividad es la definición de imagen; con dimensión finita, un subespacio de $W$ con su misma dimensión es $W$ ([capítulo 7](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html)). $\blacksquare$

∎

Para saber si una transformación pierde información basta mirar un solo vector: el cero. Si el núcleo tiene algo más, todo vector de $\mathbf v+\ker T$ va al mismo punto, y esas son justo las clases del [capítulo 9](https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html).

Para $T=T_A$ esto es el resultado conocido: $A\mathbf x=\mathbf b$ tiene a lo sumo una solución si y solo si $\operatorname{Nu}(A)=\{\mathbf 0\}$, y dos soluciones difieren siempre en un vector del núcleo. Pasa lo mismo con cualquier ecuación lineal $T(\mathbf x)=\mathbf y$, sea de matrices, de polinomios o de funciones: la solución general es una particular más el núcleo.

**Definición 10.11** (isomorfismo). Una transformación lineal biyectiva $T\colon V\to W$ es un **isomorfismo** (*isomorphism*). Si existe, $V$ y $W$ son **isomorfos**, y se escribe $V\cong W$. Un isomorfismo dice que $V$ y $W$ son el mismo espacio con otros nombres.

**Ejemplo 10.12** (tres casos). La rotación $R_\theta\colon\mathbb R^2\to\mathbb R^2$ es un isomorfismo (núcleo trivial, rango 2). La proyección $(x,y,z)\mapsto(x,y,0)$ no es inyectiva (el eje $z$ se aplasta) y, como transformación de $\mathbb R^3$ en $\mathbb R^3$, tampoco sobreyectiva. La derivada de $\mathcal P_3$ en $\mathcal P_3$ no es ninguna de las dos: el núcleo son las constantes y la imagen es $\mathcal P_2\ne\mathcal P_3$.

**Teorema 10.13** (entre espacios de la misma dimensión). Si $\dim V=\dim W$ es finita y $T\colon V\to W$ es lineal, son equivalentes: $T$ es inyectiva, $T$ es sobreyectiva, $T$ es un isomorfismo.

**Demostración · [Teorema 10.13](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html#c10-mismo-tamano).** Por el teorema de la dimensión, $\operatorname{nul}T+\operatorname{rg}T=\dim V=\dim W$. $T$ es inyectiva $\iff\operatorname{nul}T=0\iff\operatorname{rg}T=\dim W\iff T$ es sobreyectiva. Cualquiera de las dos da la otra, y juntas, biyectiva. Que la inversa de una biyección lineal es lineal se ve en la sección siguiente. $\blacksquare$

∎

Para $T_A$ con $A$ cuadrada, esto dice que $T_A$ es un isomorfismo si y solo si $A$ es invertible: es otra de las equivalencias del [teorema de la matriz invertible](https://aaramirez.github.io/mate-algebra-lineal/03-inversa-y-matrices-elementales.html). Esa equivalencia falla en dimensión infinita: $(a_1,a_2,\dots)\mapsto(0,a_1,a_2,\dots)$ en $\mathbb R^{\mathbb N}$ es inyectiva y no sobreyectiva ([Ejercicio 10.8](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html#c10-ejr-8)).

*Diagrama: **Cuatro casos de una transformación $T\colon V\to W$ de dimensión finita.** Qué dicen el núcleo y el rango en cada uno: ni inyectiva ni sobreyectiva, solo inyectiva, solo sobreyectiva, isomorfismo.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html#10-diagrama-7))

## Composición e inversa de transformaciones

**Proposición 10.14** (composición e inversa). Si $T\colon V\to W$ y $S\colon W\to U$ son lineales, $S\circ T\colon V\to U$ es lineal. Si $T$ es un isomorfismo, $T^{-1}\colon W\to V$ es lineal, y por tanto un isomorfismo.

**Demostración · [Proposición 10.14](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html#c10-composicion).** $(S\circ T)(a\mathbf u+b\mathbf v)=S(aT(\mathbf u)+bT(\mathbf v))=aS(T(\mathbf u))+bS(T(\mathbf v))$. Para la inversa, sean $\mathbf y_1,\mathbf y_2\in W$ y $\mathbf x_i=T^{-1}(\mathbf y_i)$. Entonces $T(a\mathbf x_1+b\mathbf x_2)=a\mathbf y_1+b\mathbf y_2$, y aplicando $T^{-1}$: $T^{-1}(a\mathbf y_1+b\mathbf y_2)=a\mathbf x_1+b\mathbf x_2$. $\blacksquare$

∎

Ejemplos. Rotar $30^\circ$ y luego $60^\circ$ es rotar $90^\circ$: $R_{60^\circ}\circ R_{30^\circ}=R_{90^\circ}$, y la inversa de $R_\theta$ es $R_{-\theta}$. Derivar dos veces es $D\circ D$, de núcleo los polinomios de grado $\le1$ y rango $2$: $2+2=4$. En general, $\operatorname{Im}(S\circ T)=S(\operatorname{Im}T)\subseteq\operatorname{Im}S$ y $S$ no puede subir la dimensión de $\operatorname{Im}T$, así que $\operatorname{rg}(S\circ T)\le\min\{\operatorname{rg}S,\operatorname{rg}T\}$. Es el [rango del producto](https://aaramirez.github.io/mate-algebra-lineal/08-rango.html) sin matrices. Y la composición, con las bases elegidas, será el producto de matrices ([capítulo 11](https://aaramirez.github.io/mate-algebra-lineal/11-matriz-de-una-transformacion.html)).

*Diagrama: **Componer y deshacer.** Tres espacios y dos transformaciones: $S\circ T$ salta directo de $V$ a $U$; la inversa de un isomorfismo vuelve de $W$ a $V$. En el ejemplo, $R_{30^\circ}$ seguida de $R_{60^\circ}$ da $R_{90^\circ}$.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html#10-diagrama-8))

## Todo espacio de dimensión n es isomorfo a Rⁿ

**Teorema 10.15** (todo espacio de dimensión $n$ es $\mathbb K^n$). Si $V$ tiene dimensión $n$ sobre $\mathbb K$, entonces $V\cong\mathbb K^n$. Más precisamente, si $\mathcal B$ es una base de $V$, la función $\mathbf v\mapsto[\mathbf v]_{\mathcal B}$ es un isomorfismo $V\to\mathbb K^n$.

La idea: las coordenadas ya son una función $V\to\mathbb K^n$; basta ver que es lineal y biyectiva.

**Demostración · [Teorema 10.15](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html#c10-coordenadas).** Sea $\mathcal B=\{\mathbf v_1,\dots,\mathbf v_n\}$. Las coordenadas de $\mathbf u+\mathbf v$ son las sumas de las de $\mathbf u$ y $\mathbf v$, y las de $a\mathbf v$ son $a$ por las de $\mathbf v$: la función es lineal. Es inyectiva porque las coordenadas de un vector son únicas, y sobreyectiva porque $(a_1,\dots,a_n)$ es la imagen de $\sum a_i\mathbf v_i$. $\blacksquare$

∎

Dos espacios de la misma dimensión finita son entonces isomorfos entre sí, y el recíproco también vale (un isomorfismo manda bases a bases), de modo que **la dimensión es el único invariante** de un espacio vectorial de dimensión finita. $\mathcal P_3$, $M_2(\mathbb R)$ y $\mathbb R^4$ son «el mismo» espacio: $2-x+4x^3\leftrightarrow(2,-1,0,4)$ en $\mathcal P_3$ con la base $\{1,x,x^2,x^3\}$, y $\begin{pmatrix}a&b\\c&d\end{pmatrix}\leftrightarrow(a,b,c,d)$ en $M_2(\mathbb R)$. Calcular en un espacio abstracto es calcular en $\mathbb K^n$, y por eso el resto del curso se hace con matrices. Pero ojo: el isomorfismo depende de la base elegida. Cambiar de base cambia las coordenadas, y es el tema del capítulo siguiente.

*Diagrama: **Un espacio abstracto con nombre de columnas.** Los polinomios de $\mathcal P_3$, las matrices de $2\times2$ y $\mathbb R^4$ quedan unidos por las coordenadas: cada uno se convierte en una columna de cuatro números.* ([ver el diagrama](https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html#10-diagrama-9))

> **En la práctica.** **Filtros lineales de imagen y de audio.** Desenfocar una foto, resaltar bordes o ecualizar una canción son transformaciones lineales: cada valor de salida es una combinación lineal de valores vecinos de la entrada (una **convolución**, *convolution*). Por ser lineales, filtrar la suma de dos señales es sumar los filtrados, y por eso se puede filtrar cada canal de color por separado, o mezclar pistas antes o después del filtro, con el mismo resultado. La matriz de un filtro es enorme y casi toda ceros, y nadie la escribe: se aplica el *kernel* (una cuadrícula pequeña de pesos) a cada punto. El filtro también tiene núcleo en el sentido de este capítulo: el kernel de convolución del laplaciano (*Laplacian*, un detector de bordes) suma cero, así que la imagen de una región constante está en el núcleo del filtro (es la derivada de una constante), y solo pasa lo que cambia.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Decide cuáles son lineales: (a) $T(x,y,z)=(x-z,\,2y)$; (b) $T(x,y)=(xy,\,x)$; (c) $T(x,y)=(x+y,\,3)$.

**Pista.** Prueba primero $T(\mathbf 0)$. Si es $\mathbf 0$, comprueba la suma y el producto por escalar.

**Solución.** (a) Sí: $T_A$ con $A=\begin{pmatrix}1&0&-1\\0&2&0\end{pmatrix}$. (b) No: $T(2,2)=(4,2)$ pero $2T(1,1)=(2,2)$. (c) No: $T(0,0)=(0,3)\ne\mathbf 0$.

**Ejercicio 10.2** ★☆☆. Para $T(x,y,z)=(x+2y,\ y-z)$, halla la matriz $A$ con $T=T_A$, una base de $\ker T$ y $\operatorname{rg}T$.

**Pista.** Las columnas de $A$ son $T(\mathbf e_1)$, $T(\mathbf e_2)$, $T(\mathbf e_3)$.

**Solución.** $A=\begin{pmatrix}1&2&0\\0&1&-1\end{pmatrix}$. El núcleo cumple $y=z$ y $x=-2y$: es $\operatorname{gen}\{(-2,1,1)\}$, de dimensión 1. Por el teorema, $\operatorname{rg}T=3-1=2$.

**Ejercicio 10.3** ★★☆. Hay una única $T\colon\mathbb R^2\to\mathbb R^2$ lineal con $T(1,1)=(2,3)$ y $T(1,-1)=(0,1)$. Halla $T(x,y)$.

**Pista.** Escribe $(x,y)=a(1,1)+b(1,-1)$ y despeja $a$ y $b$.

**Solución.** $a=\tfrac{x+y}2$, $b=\tfrac{x-y}2$. Entonces $T(x,y)=a(2,3)+b(0,1)=(x+y,\ 2x+y)$. Comprobación: $T(1,1)=(2,3)$ y $T(1,-1)=(0,1)$.

**Ejercicio 10.4** ★★☆. Sea $M=\begin{pmatrix}1&2&3\\4&5&6\\7&8&9\end{pmatrix}$. Halla $\ker T_M$ e $\operatorname{Im}T_M$ y decide si $T_M$ es inyectiva, sobreyectiva o ninguna.

**Pista.** Ya sabes que la columna 3 es $2\cdot$(columna 2) $-$ (columna 1) y que el rango es 2.

**Solución.** $\ker T_M=\operatorname{gen}\{(1,-2,1)\}$ e $\operatorname{Im}T_M=\operatorname{Col}(M)=\operatorname{gen}\{(1,4,7),(2,5,8)\}$, de dimensión 2. No es inyectiva (núcleo no trivial) ni sobreyectiva ($2<3$).

**Ejercicio 10.5** ★★☆. Sea $S\colon\mathcal P_2\to\mathbb R^3$, $S(p)=(p(0),p(1),p(2))$. Demuestra que es un isomorfismo.

**Pista.** Un polinomio no nulo de grado $\le2$ tiene a lo sumo dos raíces. Después compara las dimensiones.

**Solución.** $S$ es lineal porque evaluar lo es. Si $S(p)=\mathbf 0$, $p$ tiene tres raíces $0,1,2$, y siendo de grado $\le2$ es el polinomio cero: $\ker S=\{0\}$. Como $\dim\mathcal P_2=3=\dim\mathbb R^3$, $S$ es un isomorfismo por el teorema de la misma dimensión.

**Ejercicio 10.6** ★★☆. Para $D\circ D\colon\mathcal P_3\to\mathcal P_3$ (segunda derivada) halla núcleo, imagen, rango y nulidad y verifica el teorema de la dimensión.

**Pista.** $(D\circ D)(a+bx+cx^2+dx^3)=2c+6dx$.

**Solución.** La segunda derivada de $p$ es cero si y solo si $c=d=0$: $\ker=\mathcal P_1=\operatorname{gen}\{1,x\}$, nulidad 2. La imagen son los $2c+6dx$, es decir, $\mathcal P_1$: rango 2. Y $2+2=4=\dim\mathcal P_3$.

**Ejercicio 10.7** ★★★. Si $T\colon V\to W$ es lineal e inyectiva y $\mathbf v_1,\dots,\mathbf v_k$ son linealmente independientes, demuestra que $T(\mathbf v_1),\dots,T(\mathbf v_k)$ también lo son. ¿Qué falla si $T$ no es inyectiva?

**Pista.** Parte de $\sum c_iT(\mathbf v_i)=\mathbf 0$ y usa la linealidad.

**Solución.** Si $\sum c_iT(\mathbf v_i)=\mathbf 0$, entonces $T(\sum c_i\mathbf v_i)=\mathbf 0$, así que $\sum c_i\mathbf v_i\in\ker T=\{\mathbf 0\}$, y por la independencia, todos los $c_i$ son $0$. Si $T$ no es inyectiva, hay $\mathbf v\ne\mathbf 0$ con $T(\mathbf v)=\mathbf 0$: $\{\mathbf v\}$ es independiente pero $\{T(\mathbf v)\}=\{\mathbf 0\}$ no.

**Ejercicio 10.8** ★★★. Sea $V$ de dimensión finita y $T\colon V\to V$ lineal. Demuestra que $T$ es inyectiva si y solo si es sobreyectiva, y da un ejemplo en $\mathbb R^{\mathbb N}$ donde falle.

**Pista.** Usa el teorema de la dimensión con $W=V$. Para el ejemplo, desplaza una sucesión hacia la derecha.

**Solución.** Es el teorema de la misma dimensión con $W=V$: $\operatorname{nul}T=0\iff\operatorname{rg}T=\dim V$. En $\mathbb R^{\mathbb N}$, $T(a_1,a_2,\dots)=(0,a_1,a_2,\dots)$ es lineal e inyectiva (núcleo trivial), pero $(1,0,0,\dots)$ no está en la imagen, porque todo elemento de la imagen empieza por $0$.

## Con la IA

### Prompt para la IA: ¿Es lineal?

```
Te doy cinco funciones entre espacios vectoriales (de $\mathbb R^n$, de polinomios y de matrices). Para cada una, dime qué dos condiciones hay que comprobar y pídeme que las compruebe yo; no me des la respuesta hasta que yo la intente. Incluye una que parezca lineal y no lo sea.
```

### Prompt para la IA: Núcleo e imagen de una matriz

```
Te paso una matriz de $3\times4$. Sin darme el resultado, guíame para hallar una base del núcleo y otra de la imagen de $T_A$, y al final pídeme que verifique que $\operatorname{nul}+\operatorname{rg}=4$. Si me equivoco, dime en qué paso.
```

## La idea clave

$\dim V=\dim(\ker T)+\dim(\operatorname{Im}T)$: lo que se pierde más lo que se alcanza es todo. Una transformación lineal queda determinada por lo que hace en una base, es inyectiva si y solo si su núcleo es $\{\mathbf 0\}$, y todo espacio de dimensión $n$ es isomorfo a $\mathbb K^n$ por las coordenadas.

## Pruébate

### Pruébate

- **¿Qué dos condiciones definen una transformación lineal?**
  Respuesta: $T(\mathbf u+\mathbf v)=T(\mathbf u)+T(\mathbf v)$ y $T(a\mathbf v)=aT(\mathbf v)$.
- **¿Por qué la traslación $(x,y)\mapsto(x+1,y)$ no es lineal?**
  Respuesta: Porque $T(\mathbf 0)=(1,0)\ne\mathbf 0$.
- **Si $T(\mathbf e_1)=(1,2)$ y $T(\mathbf e_2)=(3,-1)$, ¿cuánto vale $T(2,5)$?**
  Respuesta: $2(1,2)+5(3,-1)=(17,-1)$.
- **Si $\dim V=7$ y $\operatorname{nul}T=3$, ¿cuánto vale el rango?**
  Respuesta: $4$.
- **¿Cómo se sabe que $T$ es inyectiva mirando solo un vector?**
  Respuesta: Se comprueba que $\ker T=\{\mathbf 0\}$.
- **¿Con qué se identifica $\mathcal P_3$ vía las coordenadas en $\{1,x,x^2,x^3\}$?**
  Respuesta: Con $\mathbb R^4$: $a_0+a_1x+a_2x^2+a_3x^3\mapsto(a_0,a_1,a_2,a_3)$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un operador lineal en un espacio de funciones, y por qué la derivada y la integral lo son?
   Pista: busca «differentiation integration linear operators».
2. ¿Qué es la convolución y por qué un filtro lineal e invariante en el tiempo se describe con ella?
   Pista: busca «convolution linear time-invariant system».
3. ¿Qué es el espacio dual $V^*$ y por qué las evaluaciones $p\mapsto p(a)$ son elementos suyos?
   Pista: busca «dual space linear functionals».
4. ¿Qué dice el teorema de la dimensión con dimensiones infinitas y por qué ya no permite decidir si una transformación es inyectiva o sobreyectiva?
   Pista: busca «rank nullity infinite dimensional».
5. ¿Qué relación hay entre el núcleo de una transformación y una ecuación homogénea como $y''+y=0$?
   Pista: busca «linear differential equation kernel of operator».

## Para saber más

### Para saber más

- [Linear map](https://en.wikipedia.org/wiki/Linear_map) · la definición, los ejemplos y las propiedades, en inglés
- [Kernel (linear algebra)](https://en.wikipedia.org/wiki/Kernel_%28linear_algebra%29) · el núcleo de una transformación y de una matriz, en inglés
- [Rank–nullity theorem](https://en.wikipedia.org/wiki/Rank%E2%80%93nullity_theorem) · el teorema de la dimensión con varias demostraciones, en inglés
- [Linear transformations and matrices, de 3Blue1Brown](https://www.3blue1brown.com/lessons/linear-transformations) · la transformación lineal como deformación del plano, en inglés
- [Kernel (image processing)](https://en.wikipedia.org/wiki/Kernel_%28image_processing%29) · los núcleos de desenfoque y de bordes, en inglés
- [Matrices en SymPy](https://docs.sympy.org/latest/modules/matrices/matrices.html) · nullspace, columnspace, rank y las demás funciones de la práctica, en inglés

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
