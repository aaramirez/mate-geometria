---
titulo: "Transformaciones del plano y sus matrices"
curso: "Geometría"
posicion: "Capítulo 08 de 11"
url: https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Transformaciones del plano y sus matrices

*Girar una foto, agrandarla, voltearla o moverla es hacerle algo a cada punto del plano. Cada uno de esos gestos es una función de R² en R², y los que dejan el origen quieto se resumen en cuatro números: una matriz. Componer dos gestos es multiplicar sus matrices, el determinante dice cuánto cambia el área y si la figura sale reflejada, y el conjunto de todos los gestos con sus composiciones es la idea que ordena el resto del curso: un grupo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Transformar el plano: funciones de R² en R²

Cuando giras una foto en tu teléfono, la agrandas con dos dedos o la volteas como en un espejo, el programa no le hace algo a la foto «en general»: le hace algo a cada punto de la pantalla, y a todos con la misma regla. Esa regla es una función cuyas entradas y salidas son puntos del plano.

**Definición 8.1** (transformación del plano). Una **transformación del plano** (*plane transformation*) es una función $T:\mathbb R^2\to\mathbb R^2$ que a cada punto $P=(x,y)$ le asigna su **imagen** $T(P)$. La imagen de una figura es el conjunto de las imágenes de todos sus puntos. Cuando $T$ se puede deshacer (cada punto de llegada viene de uno solo), se dice que es **invertible**.

Como en el resto del curso, un punto $(x,y)$ también se escribe como la columna $\begin{pmatrix}x\\y\end{pmatrix}$ cuando va a multiplicarse por una matriz. En el curso de [Funciones](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html) se movían y estiraban las gráficas de funciones; aquí se mueve el plano entero, y la figura que haya en él se mueve con el plano.

**Ejemplo 8.2** (una transformación concreta). Sea $T(x,y)=(2x-y,\ x+y)$ y el triángulo de referencia $A=(0,0)$, $B=(6,0)$, $C=(2,4)$. Entonces $T(A)=(0,0)$, $T(B)=(12,6)$ y $T(C)=(0,6)$. El triángulo imagen tiene área $\tfrac12\,\lvert12\cdot6-0\cdot6\rvert=36$, el triple del original (que mide 12). Más adelante se verá de dónde sale ese $3$.

*Diagrama: **Una transformación lleva puntos a puntos.** El triángulo de referencia (guiones grises) y su imagen por $T(x,y)=(2x-y,\ x+y)$ (azul). Las flechas unen $B$ con $B'$ y $C$ con $C'$; la tabla da las imágenes de los tres vértices.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-diagrama-1))

Casi todas las transformaciones del curso salen de cuatro gestos. Conviene verlos antes de medirlos.

## Homotecias, rotaciones, reflexiones y traslaciones

Cada gesto se define con una frase geométrica y se traduce a coordenadas. En este capítulo los ángulos se dan en grados.

**Definición 8.3** (los cuatro gestos)

- La **homotecia** (*dilation, scaling*) $H_{O,k}$ de centro $O$ y razón $k\neq0$ lleva $P$ al punto $P'$ de la recta $OP$ con $\overrightarrow{OP'}=k\,\overrightarrow{OP}$: aleja o acerca todo respecto de $O$ (y con $k<0$ lo pasa al otro lado).
- La **rotación** (*rotation*) $R_\theta$ de centro el origen gira cada punto un ángulo $\theta$ en sentido antihorario (*counterclockwise*).
- La **reflexión** (*reflection*) $S_\alpha$ en la recta por el origen que forma el ángulo $\alpha$ con el eje $x$ lleva cada punto a su simétrico respecto de esa recta.
- La **traslación** (*translation*) $\tau_{\vec v}$ desplaza todos los puntos según el vector $\vec v$: $P\mapsto P+\vec v$.

Sus fórmulas en coordenadas, para la homotecia de centro el origen y para la traslación:

$$
H_{O,k}(x,y)=(kx,\ ky),\qquad \tau_{\vec v}(x,y)=(x+v_1,\ y+v_2).\tag{8.1}
$$

Para la rotación y la reflexión se usan las coordenadas polares del [capítulo 3](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html). Un punto $P=(r\cos\varphi,\ r\operatorname{sen}\varphi)$ gira a la dirección $\varphi+\theta$ sin cambiar su distancia $r$ al origen, así que

$$
R_\theta(P)=\bigl(r\cos(\varphi+\theta),\ r\operatorname{sen}(\varphi+\theta)\bigr)=(x\cos\theta-y\operatorname{sen}\theta,\ \ x\operatorname{sen}\theta+y\cos\theta),
$$

por las fórmulas del coseno y del seno de una suma. La reflexión $S_\alpha$ conserva la distancia $r$ y lleva la dirección $\varphi$ a $2\alpha-\varphi$ (queda a la misma distancia angular de la recta, del otro lado); con $\cos(2\alpha-\varphi)=\cos2\alpha\cos\varphi+\operatorname{sen}2\alpha\operatorname{sen}\varphi$ y la fórmula análoga del seno,

$$
S_\alpha(x,y)=(x\cos2\alpha+y\operatorname{sen}2\alpha,\ \ x\operatorname{sen}2\alpha-y\cos2\alpha).
$$

Con $\alpha=0$ da $(x,-y)$, la reflexión en el eje $x$; con $\alpha=45^\circ$, $(y,x)$.

*Diagrama: **Los cuatro gestos sobre una letra F.** La F original, en guiones, y su imagen, en azul: la homotecia la agranda y la aleja del centro; la rotación la gira un cuarto de vuelta; la reflexión la voltea como un espejo; la traslación la corre sin girarla ni cambiarla. Las tres primeras dejan el origen en su sitio; la última no.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-diagrama-2))

Los tres primeros gestos dejan fijo el origen y tienen algo en común que la traslación no tiene. Eso es lo que la siguiente sección pone en palabras.

## Transformaciones lineales de Rⁿ en Rᵐ y su matriz asociada

Mira lo que hacen la homotecia, la rotación y la reflexión con una suma de vectores y con un estiramiento: girar dos vectores y sumarlos da lo mismo que sumarlos y girar el resultado. Esa propiedad se llama linealidad.

**Definición 8.4** (transformación lineal). Una función $T:\mathbb R^n\to\mathbb R^m$ es una **transformación lineal** (*linear transformation*) si, para todos los vectores $\vec u,\vec v$ y todo número $c$,

$$
T(\vec u+\vec v)=T(\vec u)+T(\vec v),\qquad T(c\,\vec u)=c\,T(\vec u).
$$

Las homotecias de centro $O$, las rotaciones alrededor de $O$ y las reflexiones en rectas por $O$ son lineales (se verá en un momento). La traslación **no** lo es: $\tau_{\vec v}(\vec 0)=\vec v\ne\vec 0$, y una lineal siempre deja el origen en su sitio, porque $T(\vec 0)=T(0\cdot\vec 0)=0\cdot T(\vec 0)=\vec 0$. Por eso las traslaciones necesitan un tratamiento aparte: el [capítulo 10](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html) las junta con las lineales en el grupo afín.

El resultado central de la sección dice que una transformación lineal se reduce a una tabla de números. Para escribirlo hace falta el producto de una matriz por un vector, que se lee por columnas:

$$
\begin{pmatrix}a&b\\c&d\end{pmatrix}\begin{pmatrix}x\\y\end{pmatrix}=x\begin{pmatrix}a\\c\end{pmatrix}+y\begin{pmatrix}b\\d\end{pmatrix}=\begin{pmatrix}ax+by\\cx+dy\end{pmatrix}.
$$

**Teorema 8.5** (la matriz de una transformación lineal). Sea $T:\mathbb R^2\to\mathbb R^2$ lineal. Entonces existe una única matriz $A$ de $2\times2$ tal que $T(\vec x)=A\vec x$ para todo $\vec x$, y sus columnas son las imágenes de los vectores de la base canónica: $A=\bigl(T(\vec e_1)\ \ T(\vec e_2)\bigr)$.

La idea: todo vector es una combinación de $\vec e_1$ y $\vec e_2$, y la linealidad reparte $T$ sobre esa combinación.

**Demostración · [Teorema 8.5](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-matriz).** Todo $\vec x=(x,y)$ se escribe $\vec x=x\,\vec e_1+y\,\vec e_2$. Por linealidad, $T(\vec x)=x\,T(\vec e_1)+y\,T(\vec e_2)$, que es el producto por columnas de $A=\bigl(T(\vec e_1)\ \ T(\vec e_2)\bigr)$ y $\vec x$. La unicidad es inmediata: $A\vec e_1$ y $A\vec e_2$ son la primera y la segunda columna de $A$, así que $A$ queda determinada por $T(\vec e_1)$ y $T(\vec e_2)$. $\blacksquare$

∎

Con eso, las matrices de los gestos salen de mirar adónde van $\vec e_1$ y $\vec e_2$. La homotecia los multiplica por $k$: $H_{O,k}=kI$, con $I$ la **matriz identidad** (*identity matrix*). La rotación lleva $\vec e_1$ a $(\cos\theta,\operatorname{sen}\theta)$ y $\vec e_2$, que está $90^\circ$ más adelante, a $(-\operatorname{sen}\theta,\cos\theta)$. La reflexión lleva $\vec e_1$ (que forma ángulo $0$ con el eje) a la dirección $2\alpha$ y $\vec e_2$ a la dirección $2\alpha-90^\circ$:

$$
R_\theta=\begin{pmatrix}\cos\theta&-\operatorname{sen}\theta\\ \operatorname{sen}\theta&\cos\theta\end{pmatrix},\qquad
S_\alpha=\begin{pmatrix}\cos2\alpha&\operatorname{sen}2\alpha\\ \operatorname{sen}2\alpha&-\cos2\alpha\end{pmatrix}.\tag{8.2}
$$

Son las mismas fórmulas de la sección anterior: las lineales quedan en una tabla de cuatro números.

*Diagrama: **La matriz son las imágenes de $\vec e_1$ y $\vec e_2$.** Con $A=\begin{pmatrix}2&-1\\1&1\end{pmatrix}$, el cuadrado unitario pasa al paralelogramo de lados las columnas, y el punto $(3,2)=3\vec e_1+2\vec e_2$ pasa a $3\,T(\vec e_1)+2\,T(\vec e_2)=(4,5)$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-diagrama-3))

*Diagrama: **Las matrices de $R_\theta$ y $S_\alpha$, columna por columna.** Izquierda: $\vec e_1\mapsto(\cos\theta,\operatorname{sen}\theta)$ y $\vec e_2\mapsto(-\operatorname{sen}\theta,\cos\theta)$. Derecha: $\vec e_1\mapsto(\cos2\alpha,\operatorname{sen}2\alpha)$ y $\vec e_2\mapsto(\operatorname{sen}2\alpha,-\cos2\alpha)$; el vector sale al doble del ángulo de la recta.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-diagrama-4))

La idea no se limita al plano. Una transformación lineal $\mathbb R^n\to\mathbb R^m$ tiene una matriz de $m$ filas y $n$ columnas, con las imágenes de $\vec e_1,\dots,\vec e_n$ como columnas. Con $n,m\le3$ hay ejemplos cotidianos: proyectar el espacio sobre el piso, $(x,y,z)\mapsto(x,y)$, es la matriz $\begin{pmatrix}1&0&0\\0&1&0\end{pmatrix}$ de $2\times3$; meter el plano en el espacio, $(x,y)\mapsto(x,y,0)$, es una de $3\times2$; y girar el espacio alrededor del eje $z$ es

$$
\begin{pmatrix}\cos\theta&-\operatorname{sen}\theta&0\\ \operatorname{sen}\theta&\cos\theta&0\\0&0&1\end{pmatrix}.
$$

La teoría general (otras dimensiones, núcleo e imagen, bases) está en [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/temario.html). Aquí se usan matrices de $2\times2$ y $3\times3$ concretas.

> **Laboratorio interactivo: Aplica a una imagen una matriz 2×2 que editas y mira cómo se transforman la cuadrícula y el cuadrado unitario, con el determinante como área**
>
> Escribe los cuatro números de la matriz (o arrastra los dos puntos naranjas, que son sus columnas) y mira cómo cambian la cuadrícula, el cuadrado unitario y una casita. La lectura da el determinante y el área del paralelogramo, que es la de la casita multiplicada por el mismo factor. Prueba la cizalla (*shear*), una reflexión y las columnas casi alineadas.
>
> Arrastra los dos puntos naranjas, que son las columnas de la matriz (a dónde van e₁ y e₂), o escribe los números. Todo lo demás se mueve con ellos.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-lab-1

> **En la práctica.** **Matrices en la pantalla.** En CSS (el lenguaje de estilo de las páginas web), `transform: matrix(a, b, c, d, e, f)` aplica exactamente la matriz $\begin{pmatrix}a&c\\b&d\end{pmatrix}$ más la traslación $(e,f)$; `rotate`, `scale` y `translate` son casos particulares. Los motores de videojuegos y los programas de gráficos por computador guardan la posición de cada objeto como una matriz y las componen en cada cuadro; las pantallas tienen el eje $y$ hacia abajo, y eso invierte la orientación respecto de lo que se dibuja en este capítulo. En robótica, la pose de cada articulación de un brazo es una matriz de rotación y una traslación, y un programa de diseño asistido por computador (CAD, *computer-aided design*) que dibuja una pieza simétrica modela solo una mitad y aplica la reflexión. En visión por computador, enderezar una foto inclinada es aplicar una transformación a cada píxel.

## Componer transformaciones es multiplicar matrices

Una cadena de gestos (girar, luego estirar, luego voltear) es una transformación, y su matriz no se halla de nuevo: se multiplican las matrices.

**Definición 8.6** (producto de matrices). Si $A$ y $B$ son matrices de $2\times2$, su producto $BA$ es la matriz cuyas columnas son $B$ por cada columna de $A$: $BA=\bigl(B\vec a_1\ \ B\vec a_2\bigr)$. En coordenadas,

$$
\begin{pmatrix}p&q\\r&s\end{pmatrix}\begin{pmatrix}a&b\\c&d\end{pmatrix}=\begin{pmatrix}pa+qc&pb+qd\\ra+sc&rb+sd\end{pmatrix}.
$$

**Teorema 8.7** (componer es multiplicar). Si $T_A(\vec x)=A\vec x$ y $T_B(\vec x)=B\vec x$, la transformación «primero $T_A$, luego $T_B$» es $T_B\circ T_A$ y tiene matriz $BA$.

**Demostración · [Teorema 8.7](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-composicion).** Es lineal, y por el [Teorema 8.5](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-matriz) su matriz tiene por columnas las imágenes de $\vec e_1$ y $\vec e_2$. La imagen de $\vec e_j$ es $B(A\vec e_j)=B\vec a_j$, que es la columna $j$ de $BA$. $\blacksquare$

∎

El orden se lee de derecha a izquierda, como en la composición de funciones: en $BA$ actúa primero $A$. Y el orden importa. Con $R=R_{90^\circ}$ y $S=S_0$ (reflexión en el eje $x$), $RS=\begin{pmatrix}0&1\\1&0\end{pmatrix}$ y $SR=\begin{pmatrix}0&-1\\-1&0\end{pmatrix}$: la primera es la reflexión en la recta $y=x$ y la segunda es la reflexión en $y=-x$. Con el triángulo de referencia, $RS$ deja a $C$ en $(4,2)$ y $SR$ lo deja en $(-4,-2)$.

*Diagrama: **El orden cambia el resultado.** El mismo triángulo con las mismas dos transformaciones: a la izquierda se refleja primero en el eje $x$ (rosa) y luego se rota $90^\circ$ (azul), producto $RS$; a la derecha se rota primero y se refleja después, producto $SR$. Los triángulos finales son distintos.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-diagrama-5))

Hay excepciones que explican la regla: las homotecias $kI$ conmutan con todas las matrices, y dos rotaciones del mismo centro también (el [Teorema 8.8](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-dos-reflexiones) lo explica). Para ver cuándo conmutan y cuándo no, el siguiente laboratorio compara $BA$ con $AB$.

> **Laboratorio interactivo: Componer es multiplicar: elige dos transformaciones, aplícalas en los dos órdenes y mira que el resultado cambia igual que AB y BA**
>
> Elige $A$ y $B$ entre siete transformaciones. A la izquierda se aplica primero $A$ y luego $B$; a la derecha, al revés. Debajo se leen las dos matrices $BA$ y $AB$ y se compara con lo que le pasa al vértice $C$. Prueba dos rotaciones, una homotecia con cualquier otra, y una rotación con una reflexión.
>
> Elige dos transformaciones. A la izquierda se aplica primero A y después B (el producto BA); a la derecha, al revés (el producto AB). Si las dos figuras azules coinciden, las matrices conmutan.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-lab-3

Una composición especial resuelve un problema clásico: ¿qué resulta de reflejar dos veces? Una reflexión invierte el sentido de los ángulos y dos lo invierten de vuelta, así que el resultado no es una reflexión sino una rotación; falta saber cuál.

**Teorema 8.8** (dos reflexiones son una rotación). Sean $r$ y $s$ dos rectas por el origen que forman con el eje $x$ los ángulos $\alpha$ y $\beta$. Reflejar primero en $r$ y luego en $s$ es la rotación de centro $O$ y ángulo el doble del ángulo entre las rectas:

$$
S_\beta S_\alpha=R_{2(\beta-\alpha)}.
$$

La idea es seguir un punto y contar ángulos desde cada recta. Se hace de dos maneras.

**Demostración · [Teorema 8.8](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-dos-reflexiones).** *Con ángulos (a la manera de Euclides).* Sea $P$ a distancia $d$ de $O$ y en la dirección $\varphi$. Una reflexión conserva la distancia a $O$, así que los tres puntos siguen en la circunferencia de radio $d$. La reflexión en $r$ lleva a $P$ al punto $P'$ que está a la misma distancia angular de $r$, del otro lado: si $P$ está en $\varphi$ y $r$ en $\alpha$, $P'$ queda en $2\alpha-\varphi$. Igual con $s$: $P''$ queda en $2\beta-(2\alpha-\varphi)=\varphi+2(\beta-\alpha)$. Todo punto gira el mismo ángulo $2(\beta-\alpha)$ alrededor de $O$, que es la rotación pedida.

*Con matrices.* Se multiplican por el [Definición 8.6](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-producto):

$$
S_\beta S_\alpha=\begin{pmatrix}\cos2\beta&\operatorname{sen}2\beta\\ \operatorname{sen}2\beta&-\cos2\beta\end{pmatrix}\begin{pmatrix}\cos2\alpha&\operatorname{sen}2\alpha\\ \operatorname{sen}2\alpha&-\cos2\alpha\end{pmatrix}
=\begin{pmatrix}\cos(2\beta-2\alpha)&-\operatorname{sen}(2\beta-2\alpha)\\ \operatorname{sen}(2\beta-2\alpha)&\cos(2\beta-2\alpha)\end{pmatrix},
$$

por las fórmulas del coseno y del seno de una diferencia (por ejemplo, el primer elemento es $\cos2\beta\cos2\alpha+\operatorname{sen}2\beta\operatorname{sen}2\alpha=\cos(2\beta-2\alpha)$). Es $R_{2(\beta-\alpha)}$. $\blacksquare$

∎

*Diagrama: **La demostración con ángulos.** Con $r$ a $15^\circ$ y $s$ a $60^\circ$, el punto $P$ (a $0^\circ$) pasa a $P'$ (a $30^\circ$, a $15^\circ$ de $r$ del otro lado) y luego a $P''$ (a $90^\circ$, a $30^\circ$ de $s$ del otro lado). El giro total es $90^\circ=2(60^\circ-15^\circ)$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-diagrama-6))

Del teorema salen consecuencias inmediatas. Si $\alpha=\beta$, $S_\alpha S_\alpha=I$: reflejar dos veces en la misma recta no hace nada, y $S_\alpha$ es su propia inversa. Si se intercambia el orden, el giro cambia de sentido, porque $S_\alpha S_\beta=R_{2(\alpha-\beta)}=(S_\beta S_\alpha)^{-1}$. Y toda rotación es producto de dos reflexiones, de muchas maneras: basta que el ángulo entre las rectas sea la mitad del giro. Las rotaciones del mismo centro se componen sumando ángulos, $R_\beta R_\alpha=R_{\alpha+\beta}$ (la multiplicación de matrices da las fórmulas del coseno y del seno de una suma), de modo que conmutan, y $R_\theta^{-1}=R_{-\theta}$.

> **Laboratorio interactivo: Compón dos reflexiones en rectas que se cortan y descubre la rotación que resulta**
>
> Mueve las dos rectas que pasan por el origen y mira el triángulo reflejarse en la primera (rosa) y el resultado reflejarse en la segunda (azul). El arco en el origen mide el giro del vértice $C$ y la lectura lo compara con el doble del ángulo entre las rectas, con el producto de matrices y con la matriz de esa rotación. Cambia el orden de las rectas y mira el giro invertirse.
>
> Arrastra el punto naranja de cada recta para girarla, o usa los deslizadores. El triángulo gris se refleja en la primera recta (rosa) y el resultado se refleja en la segunda (azul): compara el ángulo del arco con el que hay entre las rectas.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-lab-2

### Práctica (en la terminal): Rotar, reflejar y ampliar un polígono con NumPy, y componer en distinto orden

Vas a aplicar una rotación, una reflexión y una homotecia a las coordenadas de un triángulo, a componerlas en los dos órdenes y a comprobar el teorema de las dos reflexiones y el determinante como área. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `geometria`: si ya hiciste la práctica del capítulo 3, entra a la carpeta y activa el entorno; si no, los comandos de abajo la crean.

```
# Windows
mkdir $HOME\geometria
cd $HOME\geometria
python -m venv .venv
.venv\Scripts\activate
pip install numpy sympy matplotlib

# macOS y Linux
mkdir -p ~/geometria
cd ~/geometria
python3 -m venv .venv
source .venv/bin/activate
pip install numpy sympy matplotlib
```

1. Guarda este programa como `transformaciones.py` dentro de `geometria`.

```
"""Transformaciones del plano con matrices y NumPy.

Uso: python transformaciones.py
"""
import numpy as np

np.set_printoptions(precision=3, suppress=True)

def limpio(X):
    """Redondea y quita los ceros negativos (-0.) para imprimir."""
    return np.round(X, 3) + 0.0

# El triángulo de referencia, un vértice por columna: A, B, C
T = np.array([[0, 6, 2],
              [0, 0, 4]], dtype=float)

def rotacion(theta):
    c, s = np.cos(theta), np.sin(theta)
    return np.array([[c, -s], [s, c]])

def reflexion(alfa):
    c, s = np.cos(2 * alfa), np.sin(2 * alfa)
    return np.array([[c, s], [s, -c]])

def homotecia(k):
    return k * np.eye(2)

R90 = rotacion(np.pi / 2)  # rotación de 90 grados
S0 = reflexion(0)          # reflexión en el eje x
H2 = homotecia(2)          # homotecia de razón 2

print("R90 @ T (rotar):\n", limpio(R90 @ T))
print("S0 @ T (reflejar):\n", limpio(S0 @ T))
print("H2 @ T (ampliar):\n", limpio(H2 @ T))

# Componer: A @ B @ T aplica primero B y luego A
reflejar_y_rotar = R90 @ S0 @ T
rotar_y_reflejar = S0 @ R90 @ T
print("\nreflejar y luego rotar:\n", limpio(reflejar_y_rotar))
print("rotar y luego reflejar:\n", limpio(rotar_y_reflejar))
print("¿Dan lo mismo?", np.allclose(reflejar_y_rotar, rotar_y_reflejar))
print("R90 @ S0 =\n", limpio(R90 @ S0), "\nS0 @ R90 =\n", limpio(S0 @ R90))

# La homotecia sí conmuta con todo, porque es un múltiplo de la identidad
print("\n¿H2 conmuta con R90?", np.allclose(H2 @ R90, R90 @ H2))

# Dos reflexiones: S_beta S_alfa es la rotación de ángulo 2(beta - alfa)
alfa, beta = np.radians(15), np.radians(60)
print("\nS_60 @ S_15 =\n", limpio(reflexion(beta) @ reflexion(alfa)))
print("R_90 =\n", limpio(rotacion(2 * (beta - alfa))))

# El determinante: área del triángulo, con signo
def area(P):
    (xa, xb, xc), (ya, yb, yc) = P
    return 0.5 * ((xb - xa) * (yc - ya) - (xc - xa) * (yb - ya))

M = np.array([[2, -1], [1, 1]])
print("\ndet M =", round(np.linalg.det(M), 3))
for nombre, A in [("M", M), ("R90", R90), ("S0", S0), ("H2", H2)]:
    print(f"{nombre:>3}: det = {np.linalg.det(A):6.2f}   área = {area(A @ T):6.2f}   (original: {area(T):.2f})")

# det(AB) = det(A) det(B)
print("\ndet(M R90) =", round(np.linalg.det(M @ R90), 3),
      "  det(M) det(R90) =", round(np.linalg.det(M) * np.linalg.det(R90), 3))
```

2. Córrelo:

```
# Windows
python transformaciones.py

# macOS y Linux
python3 transformaciones.py
```

En esta máquina, la salida fue:

```
R90 @ T (rotar):
 [[ 0.  0. -4.]
 [ 0.  6.  2.]]
S0 @ T (reflejar):
 [[ 0.  6.  2.]
 [ 0.  0. -4.]]
H2 @ T (ampliar):
 [[ 0. 12.  4.]
 [ 0.  0.  8.]]

reflejar y luego rotar:
 [[0. 0. 4.]
 [0. 6. 2.]]
rotar y luego reflejar:
 [[ 0.  0. -4.]
 [ 0. -6. -2.]]
¿Dan lo mismo? False
R90 @ S0 =
 [[0. 1.]
 [1. 0.]] 
S0 @ R90 =
 [[ 0. -1.]
 [-1.  0.]]

¿H2 conmuta con R90? True

S_60 @ S_15 =
 [[ 0. -1.]
 [ 1.  0.]]
R_90 =
 [[ 0. -1.]
 [ 1.  0.]]

det M = 3.0
  M: det =   3.00   área =  36.00   (original: 12.00)
R90: det =   1.00   área =  12.00   (original: 12.00)
 S0: det =  -1.00   área = -12.00   (original: 12.00)
 H2: det =   4.00   área =  48.00   (original: 12.00)

det(M R90) = 3.0   det(M) det(R90) = 3.0
```

**Qué observar:** reflejar y luego rotar no es lo mismo que rotar y luego reflejar: los triángulos finales son distintos y los productos $RS=\begin{pmatrix}0&1\\1&0\end{pmatrix}$ y $SR=\begin{pmatrix}0&-1\\-1&0\end{pmatrix}$ también, mientras que la homotecia sí conmuta con la rotación. El producto de las reflexiones en rectas a $15^\circ$ y $60^\circ$ es la rotación de $90^\circ$, como dice el teorema. Y el «área» de la reflexión sale con signo, $-12$: es la orientación invertida que se verá en la sección siguiente.

## El determinante como factor de área y orientación

La rotación y la reflexión no cambian el tamaño de una figura, la homotecia sí, y la cizalla del laboratorio 1 la deforma sin cambiar su área. Hay un único número que lo resume.

**Definición 8.9** (determinante). El **determinante** (*determinant*) de la matriz $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$ es $\det A=ad-bc$.

Los gestos conocidos dan $\det R_\theta=\cos^2\theta+\operatorname{sen}^2\theta=1$, $\det S_\alpha=-\cos^22\alpha-\operatorname{sen}^22\alpha=-1$ y $\det(kI)=k^2$. Lo que significa el número se ve en la imagen del cuadrado unitario, con vértices $(0,0)$, $(1,0)$, $(0,1)$ y $(1,1)$: por linealidad pasa al paralelogramo de lados las columnas $\vec u=(a,c)$ y $\vec v=(b,d)$.

**Teorema 8.10** (el determinante como factor de área). La imagen del cuadrado unitario por $A$ es un paralelogramo de área $\lvert\det A\rvert$. Más generalmente, $A$ multiplica el área de toda figura por $\lvert\det A\rvert$. Además, $\det A>0$ si la transformación conserva la orientación (de $A\vec e_1$ a $A\vec e_2$ se gira en el mismo sentido que de $\vec e_1$ a $\vec e_2$) y $\det A<0$ si la invierte.

La idea es tomar la base del paralelogramo y su altura con el producto escalar.

**Demostración · [Teorema 8.10](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-det-area).** La base es el lado $\vec u=(a,c)$, de longitud $\lVert\vec u\rVert$. Un vector unitario perpendicular a $\vec u$, a su izquierda, es $\vec n=\dfrac{(-c,a)}{\lVert\vec u\rVert}$. La altura es el valor absoluto de la proyección de $\vec v$ sobre $\vec n$ ([Definición 3.14](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#c03-proyeccion)): $\lvert\vec v\cdot\vec n\rvert=\dfrac{\lvert-bc+ad\rvert}{\lVert\vec u\rVert}$. El área es base por altura, $\lVert\vec u\rVert\cdot\dfrac{\lvert ad-bc\rvert}{\lVert\vec u\rVert}=\lvert\det A\rvert$.

Una figura que se pueda cubrir con cuadraditos de lado $\varepsilon$ (cualquiera con un área bien definida) se aproxima con ellos. Cada uno se transforma, por linealidad, en un paralelogramo semejante al del cuadrado unitario, de área $\lvert\det A\rvert\varepsilon^2$; sumando, el área total queda multiplicada por $\lvert\det A\rvert$ (el paso al límite, cuando $\varepsilon\to0$, es de Cálculo).

Para el signo: $\vec v\cdot\vec n=\det A/\lVert\vec u\rVert$, así que $\det A>0$ exactamente cuando $\vec v$ queda a la izquierda de $\vec u$, es decir, cuando de $\vec u$ a $\vec v$ se gira en sentido antihorario. Para la identidad ($\vec u=\vec e_1$, $\vec v=\vec e_2$) es así y $\det I=1$. $\blacksquare$

∎

*Diagrama: **El área sin productos escalares.** Con columnas $(3,1)$ y $(1,2)$, el paralelogramo cabe en un rectángulo de $4\times3$. Al rectángulo se le quitan seis piezas: dos triángulos de $ac/2$, dos de $bd/2$ y dos rectángulos de $b\times c$. Queda $12-3-2-2=5=3\cdot2-1\cdot1$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-diagrama-7))

Dos consecuencias prácticas. Si $\det A=0$, las columnas son paralelas y todo el plano se aplasta sobre una recta (o un punto): la transformación no se puede deshacer. Si $\det A\ne0$, tiene inversa, $A^{-1}=\dfrac1{\det A}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$, y el determinante avisa de cuánto cambió el área. Con la matriz $\begin{pmatrix}2&-1\\1&1\end{pmatrix}$ del diagrama 3, $\det A=2\cdot1-(-1)\cdot1=3$, y por eso el triángulo de referencia pasaba de área 12 a 36 en el [Ejemplo 8.2](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-ej-t).

*Diagrama: **El signo es el sentido de giro.** Izquierda: la rotación de $90^\circ$ ($\det=+1$) gira la F pero se lee igual, y de $T(\vec e_1)$ a $T(\vec e_2)$ se sigue girando en sentido antihorario. Derecha: la reflexión en el eje $x$ ($\det=-1$) la deja como en un espejo y el sentido de giro se invierte.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-diagrama-8))

> **Laboratorio interactivo: Predice la orientación: aplica matrices a una letra F, apuesta si sale reflejada y mira el signo del determinante confirmarlo**
>
> La página propone una matriz de $2\times2$ con entradas enteras (la semilla visible permite que dos personas comparen). Apuesta si la letra F sale reflejada o no, y mira la imagen y la cuenta del determinante. La pista dibuja adónde van $\vec e_1$ y $\vec e_2$. Lleva el marcador de tus aciertos.
>
> Mira la matriz y apuesta antes de ver la imagen: ¿la F sale reflejada, como en un espejo, o solo girada y estirada? Si dudas, la pista dibuja a dónde van los dos vectores de la base.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-lab-4

Falta una propiedad que se usó sin decirlo: el determinante del producto es el producto de los determinantes, es decir, componer multiplica los factores de área.

**Teorema 8.11** (el determinante del producto). Para matrices de $2\times2$, $\det(AB)=\det A\cdot\det B$.

**Demostración · [Teorema 8.11](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-det-producto).** Sean $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$ y $B=\begin{pmatrix}e&f\\g&h\end{pmatrix}$. Entonces $AB=\begin{pmatrix}ae+bg&af+bh\\ce+dg&cf+dh\end{pmatrix}$ y

$$
\det(AB)=(ae+bg)(cf+dh)-(af+bh)(ce+dg).
$$

Al desarrollar, los términos $acef$ y $bdgh$ se cancelan, y quedan $aedh+bgcf-afdg-bhce=ad(eh-fg)-bc(eh-fg)=(ad-bc)(eh-fg)$. $\blacksquare$

∎

Geométricamente es natural: si $B$ multiplica las áreas por $\lvert\det B\rvert$ y luego $A$ las multiplica por $\lvert\det A\rvert$, juntas las multiplican por el producto. El teorema agrega que el signo también se multiplica: dos reflexiones, $(-1)(-1)=1$, devuelven la orientación, como la rotación que resulta en el [Teorema 8.8](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-dos-reflexiones).

## Grupos de transformaciones: la idea que organiza esta parte

Las rotaciones se componen entre sí y dan rotaciones, la identidad es una rotación (de $0^\circ$) y cada rotación se deshace con otra. Esas tres propiedades aparecen en muchos conjuntos de transformaciones, y tienen nombre.

**Definición 8.12** (grupo de transformaciones). Un conjunto $G$ de transformaciones invertibles del plano es un **grupo** (*group*) si 1. **es cerrado**: si $T_1,T_2\in G$, entonces $T_2\circ T_1\in G$; 2. **tiene identidad**: la transformación $I$ que deja cada punto en su sitio está en $G$; 3. **tiene inversas**: si $T\in G$, entonces $T^{-1}\in G$.

La asociatividad, $(T_3T_2)T_1=T_3(T_2T_1)$, no se pide porque la composición de funciones siempre la cumple.

**Ejemplo 8.13** (grupos y no grupos). Son grupos: las rotaciones alrededor de $O$ ($R_\alpha R_\beta=R_{\alpha+\beta}$, la identidad es $R_0$ y la inversa de $R_\theta$ es $R_{-\theta}$); las traslaciones ($\tau_{\vec u}\tau_{\vec v}=\tau_{\vec u+\vec v}$); las transformaciones lineales invertibles, de $\det\ne0$ (cerrado por el [Teorema 8.11](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-det-producto)); y $\{I,S_\alpha\}$, de dos elementos. **No** es grupo el conjunto de las reflexiones: dos reflexiones dan una rotación, que no es una reflexión (falla ser cerrado). Tampoco lo son las matrices de determinante $2$: el producto de dos de ellas tiene determinante $4$.

*Diagrama: **Un grupo, tres condiciones.** Arriba, las tres propiedades con el ejemplo de las rotaciones. Abajo, a la izquierda, tres conjuntos que son grupos y, a la derecha, dos que no lo son y por qué.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-diagrama-9))

Con esta palabra se puede plantear la pregunta de toda la parte 4. Cada grupo de transformaciones tiene sus **invariantes** (*invariants*), las propiedades que ninguna de sus transformaciones cambia. Las rotaciones y reflexiones conservan las distancias y los ángulos; las homotecias, solo los ángulos; la cizalla del laboratorio 1 conserva las áreas y el paralelismo, pero no los ángulos. Cuanto más grande es el grupo, menos propiedades sobreviven. El [capítulo 9](https://aaramirez.github.io/mate-geometria/09-isometrias.html) estudia el grupo de las que conservan distancias, el [capítulo 10](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html) el que resulta de juntar las lineales invertibles con las traslaciones y el [capítulo 11](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html) uno todavía mayor. Esa forma de ordenar las geometrías es la idea de Klein del [Definición 10.15](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-klein). La teoría de grupos propiamente dicha está en [Álgebra abstracta](https://aaramirez.github.io/mate-algebra/temario.html); aquí basta la palabra y sus tres condiciones.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Escribe la matriz de la transformación lineal $T(x,y)=(x+2y,\ 3x-y)$ y calcula $T(1,1)$ y $T(2,-1)$.

**Pista.** Las columnas son $T(\vec e_1)=T(1,0)$ y $T(\vec e_2)=T(0,1)$.

**Solución.** $A=\begin{pmatrix}1&2\\3&-1\end{pmatrix}$. $T(1,1)=(3,2)$ y $T(2,-1)=(0,7)$.

**Ejercicio 8.2** ★☆☆. Escribe $R_{60^\circ}$ y $S_{30^\circ}$ y calcula $R_{60^\circ}(2,0)$ y $S_{30^\circ}(\vec e_1)$.

**Pista.** Con $\theta=60^\circ$, $\cos\theta=\tfrac12$ y $\operatorname{sen}\theta=\tfrac{\sqrt3}2$. Para $S_{30^\circ}$ se usa el ángulo doble, $60^\circ$.

**Solución.** $R_{60^\circ}=\begin{pmatrix}\frac12&-\frac{\sqrt3}2\\ \frac{\sqrt3}2&\frac12\end{pmatrix}$ y $S_{30^\circ}=\begin{pmatrix}\frac12&\frac{\sqrt3}2\\ \frac{\sqrt3}2&-\frac12\end{pmatrix}$. $R_{60^\circ}(2,0)=(1,\sqrt3)$ y $S_{30^\circ}(\vec e_1)=\bigl(\tfrac12,\tfrac{\sqrt3}2\bigr)$.

**Ejercicio 8.3** ★★☆. Decide cuáles son lineales y, en ese caso, da la matriz: (a) $T(x,y)=(x+1,\ y)$; (b) $T(x,y)=(xy,\ y)$; (c) $T(x,y)=(x-y,\ 2x)$.

**Pista.** Una lineal deja el origen fijo y cumple $T(2\vec u)=2T(\vec u)$.

**Solución.** (a) No: $T(0,0)=(1,0)$ (es una traslación). (b) No: $T(2,2)=(4,2)$ pero $2\,T(1,1)=(2,2)$. (c) Sí, con $\begin{pmatrix}1&-1\\2&0\end{pmatrix}$.

**Ejercicio 8.4** ★★☆. Con $A=\begin{pmatrix}1&2\\0&1\end{pmatrix}$ y $B=\begin{pmatrix}1&0\\3&1\end{pmatrix}$, calcula $BA$, $AB$ y sus determinantes. ¿Conmutan?

**Pista.** Cada columna de $BA$ es $B$ por la columna correspondiente de $A$.

**Solución.** $BA=\begin{pmatrix}1&2\\3&7\end{pmatrix}$ y $AB=\begin{pmatrix}7&2\\3&1\end{pmatrix}$. Ambos tienen determinante $1$, igual a $\det A\det B=1\cdot1$. No conmutan.

**Ejercicio 8.5** ★★☆. Se refleja una figura en la recta que forma $20^\circ$ con el eje $x$ y el resultado en la que forma $80^\circ$. ¿Qué transformación resulta? ¿Y si se invierte el orden?

**Pista.** Usa el [Teorema 8.8](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-dos-reflexiones) con $\alpha=20^\circ$ y $\beta=80^\circ$.

**Solución.** $S_{80^\circ}S_{20^\circ}=R_{2(80^\circ-20^\circ)}=R_{120^\circ}$, rotación de $120^\circ$ en sentido antihorario alrededor de $O$. En el otro orden es $R_{-120^\circ}$.

**Ejercicio 8.6** ★★☆. La matriz $M=\begin{pmatrix}3&1\\-1&2\end{pmatrix}$ se aplica al triángulo de referencia. ¿Cuál es el área de la imagen? ¿Se conserva la orientación?

**Pista.** El área del triángulo de referencia es $12$. Multiplícala por $\lvert\det M\rvert$ y mira el signo.

**Solución.** $\det M=3\cdot2-1\cdot(-1)=7$. El área pasa a $12\cdot7=84$, y como $7>0$ la orientación se conserva.

**Ejercicio 8.7** ★★★. Demuestra que $S_\alpha R_\theta S_\alpha=R_{-\theta}$.

**Pista.** Por el [Teorema 8.8](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-dos-reflexiones), $R_\theta=S_{\alpha+\theta/2}S_\alpha$, y $S_\alpha S_\alpha=I$.

**Solución.** $S_\alpha R_\theta S_\alpha=S_\alpha\bigl(S_{\alpha+\theta/2}S_\alpha\bigr)S_\alpha=\bigl(S_\alpha S_{\alpha+\theta/2}\bigr)\bigl(S_\alpha S_\alpha\bigr)=S_\alpha S_{\alpha+\theta/2}=R_{2(\alpha-\alpha-\theta/2)}=R_{-\theta}$. En palabras: reflejar, girar y reflejar de vuelta equivale a girar por el otro lado.

**Ejercicio 8.8** ★★★. Demuestra que las matrices de $2\times2$ con determinante $1$ forman un grupo.

**Pista.** Comprueba las tres condiciones del [Definición 8.12](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-grupo) con el [Teorema 8.11](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-det-producto) y la fórmula de la inversa.

**Solución.** Cerrado: $\det(AB)=1\cdot1=1$. Identidad: $\det I=1$. Inversas: $A^{-1}=\tfrac1{\det A}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}=\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$ tiene determinante $da-bc=1$. Son las transformaciones lineales que conservan el área y la orientación; contienen todas las rotaciones y la cizalla $\begin{pmatrix}1&1\\0&1\end{pmatrix}$.

## Con la IA

### Prompt para la IA: Revisar mi matriz

```
Te paso una transformación del plano descrita con palabras (por ejemplo, «reflejar en la recta $y=2x$ y luego ampliar al triple») y la matriz que obtuve. No me des la respuesta: dime si el orden del producto es el correcto, si usé bien el ángulo doble de la reflexión y qué le pasa al área y a la orientación según el determinante.
```

### Prompt para la IA: Gestos que conmutan

```
Dame diez parejas de transformaciones del plano (rotaciones, reflexiones, homotecias, cizallas) y yo te digo cuáles conmutan. Corrige mis respuestas multiplicando las matrices en los dos órdenes y explícame por qué las rotaciones del mismo centro siempre conmutan y las reflexiones casi nunca.
```

## La idea clave

Una transformación lineal del plano queda determinada por lo que hace con los dos vectores de la base: su matriz, cuyas columnas son $T(\vec e_1)$ y $T(\vec e_2)$. Componer es multiplicar matrices (de derecha a izquierda y sin conmutar), el determinante $ad-bc$ es el factor por el que se multiplican las áreas y su signo dice si se conserva la orientación, y las transformaciones que se pueden componer y deshacer forman un grupo.

## Pruébate

### Pruébate

- **¿Qué lugar ocupan en la matriz de una transformación lineal las imágenes de $\vec e_1$ y $\vec e_2$?**
  Respuesta: Son sus columnas: $A=\bigl(T(\vec e_1)\ \ T(\vec e_2)\bigr)$.
- **¿Por qué la traslación no tiene matriz de $2\times2$?**
  Respuesta: No es lineal: lleva el origen a $\vec v\ne\vec0$, y una lineal siempre deja fijo el origen.
- **¿Qué matriz tiene la composición «primero $A$, luego $B$»?**
  Respuesta: $BA$, con $A$ a la derecha porque actúa primero.
- **¿Qué rotación resulta de reflejar en rectas por $O$ a $10^\circ$ y a $40^\circ$, en ese orden?**
  Respuesta: $R_{60^\circ}$, el doble del ángulo entre las rectas.
- **Si $\det A=-4$, ¿qué le pasa al área y a la orientación?**
  Respuesta: El área se multiplica por 4 y la orientación se invierte.
- **¿Por qué las reflexiones solas no forman un grupo?**
  Respuesta: Dos reflexiones dan una rotación, y una rotación no es una reflexión: no es cerrado.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un cuaternión y por qué los videojuegos y la robótica los usan para guardar rotaciones en el espacio?
   Pista: busca «quaternions and spatial rotation».
2. ¿Qué es el bloqueo de cardán (*gimbal lock*) y por qué aparece al describir rotaciones 3D con tres ángulos?
   Pista: busca «gimbal lock Euler angles».
3. ¿Qué es una cizalla y por qué una letra cursiva «falsa» se obtiene aplicando una cizalla horizontal a la letra normal?
   Pista: busca «shear transformation italic font».
4. ¿Qué papel juega el determinante de la matriz de derivadas (el jacobiano) en un cambio de variables de una integral?
   Pista: busca «Jacobian determinant change of variables».
5. ¿Cuántas transformaciones del plano llevan un cuadrado en sí mismo, y qué grupo forman?
   Pista: busca «dihedral group D4 symmetries of a square».

## Para saber más

### Para saber más

- [Linear map](https://en.wikipedia.org/wiki/Linear_map) · la definición y las propiedades de las transformaciones lineales, en inglés
- [Transformation matrix](https://en.wikipedia.org/wiki/Transformation_matrix) · las matrices de rotación, reflexión, homotecia y cizalla en el plano y el espacio, en inglés
- [Linear transformations and matrices, de 3Blue1Brown](https://www.3blue1brown.com/lessons/linear-transformations) · la idea de la matriz como lo que pasa con la base, con animaciones, en inglés
- [The determinant, de 3Blue1Brown](https://www.3blue1brown.com/lessons/determinant) · el determinante como factor de área y de orientación, con animaciones, en inglés
- [matrix() en CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/matrix) · cómo una página web aplica una matriz a un elemento, en inglés
- [Álgebra lineal con NumPy](https://numpy.org/doc/stable/reference/routines.linalg.html) · matmul, det, inv y las demás funciones que usa la práctica, en inglés
