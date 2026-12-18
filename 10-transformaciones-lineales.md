---
titulo: "Transformaciones lineales, núcleo e imagen"
curso: "Álgebra lineal"
posicion: "Capítulo 10 de 12"
url: https://aaramirez.github.io/mate-algebra-lineal/10-transformaciones-lineales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
