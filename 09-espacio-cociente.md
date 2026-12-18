---
titulo: "El espacio cociente"
curso: "Álgebra lineal"
posicion: "Capítulo 09 de 12"
url: https://aaramirez.github.io/mate-algebra-lineal/09-espacio-cociente.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
