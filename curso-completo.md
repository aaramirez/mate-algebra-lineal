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
- Forma normal de una matriz: PAQ con unos y ceros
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
