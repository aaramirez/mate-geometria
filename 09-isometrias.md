---
titulo: "Isometrías del plano y del espacio"
curso: "Geometría"
posicion: "Capítulo 09 de 11"
url: https://aaramirez.github.io/mate-geometria/09-isometrias.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Isometrías del plano y del espacio

*Mover una pieza de un rompecabezas, voltearla o girarla no la deforma: sus lados y sus ángulos quedan como estaban. Esos movimientos rígidos se llaman isometrías y tienen una clasificación sorprendentemente corta: en el plano solo hay cuatro tipos, todos se arman con reflexiones, y en el espacio todo giro tiene un eje. Con ellas se describe la simetría de una cenefa, de un mosaico o de un cristal.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-geometria/09-isometrias.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Isometrías: conservan distancias, ángulos y áreas

Una pieza de rompecabezas se puede deslizar sobre la mesa, girar o voltear boca abajo, y sigue siendo la misma pieza: encaja igual en el mismo hueco. Lo que no se puede hacer sin romperla es estirarla. La geometría llama **isometría** a todo movimiento que no estira.

**Definición 9.1** (isometría). Una **isometría** (*isometry*) del plano es una transformación $T:\mathbb R^2\to\mathbb R^2$ que conserva las distancias: para todo par de puntos $P,Q$,

$$
\lVert T(P)-T(Q)\rVert=\lVert P-Q\rVert.
$$

Las traslaciones, las rotaciones y las reflexiones del [capítulo 8](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html) lo son; las homotecias de razón $k\ne\pm1$ y las cizallas no. Un triángulo $ABC$ y su imagen $T(A)T(B)T(C)$ tienen los mismos tres lados, así que son congruentes por el criterio LLL (tres lados; *SSS*, side-side-side) del [capítulo 1](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html): una isometría es un movimiento rígido, y por eso conserva ángulos y áreas. Falta ver que esto se puede decir con una fórmula.

**Teorema 9.2** (la forma de una isometría). Toda isometría del plano es de la forma $T(\vec x)=A\vec x+\vec b$, con $\vec b=T(\vec 0)$ y $A$ una matriz de $2\times2$ **ortogonal**: $A^{\mathsf T}A=I$, donde $A^{\mathsf T}$ es la matriz que resulta de cambiar filas por columnas. Recíprocamente, toda función de esa forma es una isometría.

La idea: restarle a $T$ su efecto en el origen la deja fijando el origen, y entonces conserva longitudes y, por una identidad, también el producto escalar; con eso se ve que es lineal.

**Demostración · [Teorema 9.2](https://aaramirez.github.io/mate-geometria/09-isometrias.html#c09-forma).** Sea $S(\vec x)=T(\vec x)-T(\vec 0)$: es una isometría con $S(\vec 0)=\vec 0$. Primero, $\lVert S(\vec x)\rVert=\lVert S(\vec x)-S(\vec 0)\rVert=\lVert\vec x\rVert$. Después, el producto escalar ([Definición 3.10](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#c03-escalar)) se recupera de las longitudes: $\vec u\cdot\vec v=\tfrac12\bigl(\lVert\vec u\rVert^2+\lVert\vec v\rVert^2-\lVert\vec u-\vec v\rVert^2\bigr)$, así que $S(\vec u)\cdot S(\vec v)=\vec u\cdot\vec v$. En particular $\vec e_1'=S(\vec e_1)$ y $\vec e_2'=S(\vec e_2)$ tienen longitud 1 y son perpendiculares.

Sea $\vec x=x_1\vec e_1+x_2\vec e_2$ y $\vec w=S(\vec x)-x_1\vec e_1'-x_2\vec e_2'$. Al desarrollar $\lVert\vec w\rVert^2$ con el producto escalar conservado, queda $\lVert\vec x\rVert^2-2x_1(\vec x\cdot\vec e_1)-2x_2(\vec x\cdot\vec e_2)+x_1^2+x_2^2=0$. Luego $S(\vec x)=x_1\vec e_1'+x_2\vec e_2'$: $S$ es lineal y su matriz $A$ tiene por columnas $\vec e_1',\vec e_2'$, que son perpendiculares y de longitud 1; el elemento $(i,j)$ de $A^{\mathsf T}A$ es $\vec e_i'\cdot\vec e_j'$, y por eso $A^{\mathsf T}A=I$. El recíproco es el mismo cálculo al revés: $\lVert A\vec u-A\vec v\rVert^2=(\vec u-\vec v)^{\mathsf T}A^{\mathsf T}A(\vec u-\vec v)=\lVert\vec u-\vec v\rVert^2$. $\blacksquare$

∎

Del teorema salen las tres propiedades del título. **Distancias**, por definición. **Ángulos**: el coseno del ángulo entre dos vectores es $\vec u\cdot\vec v$ dividido por las normas, y $A$ conserva las tres cosas. **Áreas**: de $A^{\mathsf T}A=I$ se sigue $(\det A)^2=1$, o sea $\det A=\pm1$, y por el [Teorema 8.10](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-det-area) el área se multiplica por $\lvert\det A\rvert=1$. El signo de $\det A$ dice además si la isometría conserva la orientación (+1) o la invierte (−1).

**Ejemplo 9.3** (el triángulo de referencia). Con parte lineal $R_{90^\circ}$ y $\vec b=(11,0)$, la isometría $T(\vec x)=R_{90^\circ}\vec x+(11,0)$ lleva el triángulo de referencia a $A'=(11,0)$, $B'=(11,6)$ y $C'=(7,2)$. Los lados miden lo mismo, $A'B'=6$, $B'C'=4\sqrt2$ y $C'A'=2\sqrt5$, y el área sigue siendo 12.

*Diagrama: **Un movimiento rígido.** El triángulo de referencia $ABC$ (gris) y su imagen $A'B'C'$ (azul) por un giro de $90^\circ$ seguido de una traslación. A la derecha, lo que se conserva (distancias, ángulos, áreas, rectas y paralelismo) y lo que puede cambiar (la posición y la orientación).* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/09-isometrias.html#09-diagrama-1))

## El grupo ortogonal en dos y tres dimensiones

La parte lineal de una isometría es una matriz ortogonal, y esas matrices se componen y se deshacen entre sí.

**Definición 9.4** (grupo ortogonal). Una matriz cuadrada $A$ es **ortogonal** (*orthogonal matrix*) si $A^{\mathsf T}A=I$, es decir, si sus columnas miden 1 y son perpendiculares dos a dos; entonces $A^{-1}=A^{\mathsf T}$. Las ortogonales de $2\times2$ forman el **grupo ortogonal** $O(2)$, y las de $3\times3$, $O(3)$. Las de determinante 1 forman $SO(2)$ y $SO(3)$, los grupos ortogonales **especiales**.

Son grupos en el sentido de la [Definición 8.12](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-grupo): el producto de dos ortogonales es ortogonal, porque $(AB)^{\mathsf T}(AB)=B^{\mathsf T}A^{\mathsf T}AB=I$; la identidad lo es, y la inversa $A^{\mathsf T}$ también. Y como $\det(AB)=\det A\det B$, las de determinante $1$ son un grupo más pequeño dentro del grande. Todas las isometrías del plano, $\vec x\mapsto A\vec x+\vec b$ con $A$ ortogonal, forman el grupo $\operatorname{Is}(2)$; el producto de dos se calcula con $A_2(A_1\vec x+\vec b_1)+\vec b_2$, y la inversa de $\vec x\mapsto A\vec x+\vec b$ es $\vec x\mapsto A^{\mathsf T}(\vec x-\vec b)$.

En dos dimensiones, el grupo ya es conocido.

**Teorema 9.5** (las ortogonales de 2×2). Las matrices de $O(2)$ son exactamente las rotaciones $R_\theta$ (determinante 1) y las reflexiones $S_\alpha$ (determinante $-1$) del [capítulo 8](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html).

**Demostración · [Teorema 9.5](https://aaramirez.github.io/mate-geometria/09-isometrias.html#c09-O2).** La primera columna de $A$ tiene longitud 1, así que es $(\cos\theta,\operatorname{sen}\theta)$ para algún $\theta$. La segunda es perpendicular a ella y también de longitud 1, de modo que solo puede ser $\pm(-\operatorname{sen}\theta,\cos\theta)$. Con el signo $+$ sale $R_\theta$. Con el signo $-$ sale $\begin{pmatrix}\cos\theta&\operatorname{sen}\theta\\ \operatorname{sen}\theta&-\cos\theta\end{pmatrix}$, que es $S_\alpha$ con $\alpha=\theta/2$. $\blacksquare$

∎

Así $SO(2)$ es el conjunto de las rotaciones, una por cada ángulo, y $O(2)$ tiene dos «piezas»: las rotaciones y las reflexiones. Las reglas de composición salen del [Teorema 8.8](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-dos-reflexiones): dos rotaciones dan una rotación, dos reflexiones dan una rotación, y una rotación con una reflexión dan una reflexión (por ejemplo, $R_\gamma S_\alpha=S_{\alpha+\gamma/2}$, porque $R_\gamma=S_{\alpha+\gamma/2}S_\alpha$ y $S_\alpha S_\alpha=I$).

*Diagrama: **El grupo $O(2)$ en dos familias.** Izquierda: las rotaciones $R_\theta$, que se colocan en una circunferencia según el ángulo. Centro: las reflexiones $S_\alpha$, colocadas según $2\alpha$. Derecha: cómo se componen.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/09-isometrias.html#09-diagrama-2))

En tres dimensiones, $O(3)$ es el conjunto de las matrices cuyas tres columnas forman una base de vectores unitarios perpendiculares. Ya hay ejemplos: el giro alrededor del eje $z$ del [capítulo 8](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html), de determinante 1; la reflexión en el plano $z=0$, $\operatorname{diag}(1,1,-1)$, de determinante $-1$; y la matriz $-I$, la simetría respecto del origen. Fíjate en que $-I$ es en el plano un giro de media vuelta (determinante $1$) y en el espacio tiene determinante $-1$: en dimensión impar, invierte la orientación. Qué son exactamente los elementos de $SO(3)$ lo responde el teorema de Euler, más abajo. La teoría general de las ortogonales de cualquier tamaño está en [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/temario.html).

## Toda isometría del plano es composición de a lo sumo tres reflexiones

Las reflexiones son los ladrillos con que se construyen todas las isometrías. Hasta ahora solo se usaron las que tienen su recta por el origen; en general, la **reflexión** (*reflection*) $\sigma_\ell$ en una recta $\ell$ deja fijos los puntos de $\ell$ y lleva cada otro punto $P$ al punto $P'$ tal que $\ell$ es la mediatriz del segmento $PP'$. Una consecuencia la usarás enseguida: **dados dos puntos distintos $P$ y $Q$, la reflexión en su mediatriz lleva $P$ a $Q$.**

El segundo ingrediente dice que tres puntos no alineados bastan para identificar cualquier otro.

**Lema 9.6** (tres distancias fijan un punto). Si $A$, $B$ y $C$ no están alineados y los puntos $X$ y $Y$ cumplen $XA=YA$, $XB=YB$ y $XC=YC$, entonces $X=Y$.

**Demostración · [Lema 9.6](https://aaramirez.github.io/mate-geometria/09-isometrias.html#c09-tres-puntos).** Si fuera $X\ne Y$, la igualdad $XA=YA$ dice que $A$ está en la mediatriz de $XY$, que es una recta. Lo mismo vale para $B$ y para $C$: los tres estarían en esa recta, contra la hipótesis. $\blacksquare$

∎

**Teorema 9.7** (tres reflexiones bastan). Toda isometría del plano es composición de a lo sumo tres reflexiones. Más precisamente, si $ABC$ y $A'B'C'$ son triángulos congruentes (con $AB=A'B'$, $BC=B'C'$ y $CA=C'A'$), existen a lo sumo tres reflexiones cuya composición lleva $A$ a $A'$, $B$ a $B'$ y $C$ a $C'$, y toda isometría que haga eso es esa composición.

La idea es ir fijando los puntos de uno en uno: primero $A$, luego $B$ sin deshacer lo hecho con $A$, y al final $C$.

**Demostración · [Teorema 9.7](https://aaramirez.github.io/mate-geometria/09-isometrias.html#c09-tres-reflexiones).** *A la manera de Euclides.* **Paso 1.** Si $A\ne A'$, se refleja en la mediatriz $m_1$ de $AA'$: lleva $A$ a $A'$, y el triángulo pasa a $A'B_1C_1$, que sigue siendo congruente con $ABC$. **Paso 2.** Como las reflexiones conservan distancias, $A'B_1=AB=A'B'$. Si $B_1\ne B'$, el punto $A'$ equidista de $B_1$ y de $B'$, es decir, está en la mediatriz $m_2$ de $B_1B'$. Reflejar en $m_2$ deja fijo $A'$ y lleva $B_1$ a $B'$; el triángulo queda $A'B'C_2$. **Paso 3.** Ahora $A'C_2=AC=A'C'$ y $B'C_2=BC=B'C'$: tanto $A'$ como $B'$ equidistan de $C_2$ y de $C'$. Si $C_2\ne C'$, los dos están en la mediatriz de $C_2C'$, y como $A'\ne B'$ esa mediatriz es la recta $A'B'$. Reflejar en ella deja fijos $A'$ y $B'$ y lleva $C_2$ a $C'$. Cada paso se omite si el punto ya estaba en su sitio, así que bastan tres reflexiones como mucho.

*La unicidad.* Sea $S$ la composición obtenida y $T$ cualquier isometría con $T(A)=A'$, $T(B)=B'$, $T(C)=C'$. Para un punto $P$ cualquiera, $T(P)A'=T(P)T(A)=PA=S(P)S(A)=S(P)A'$, y lo mismo con $B'$ y $C'$. Como $A'$, $B'$ y $C'$ no están alineados (los lados de un triángulo congruente con $ABC$ cumplen la desigualdad estricta), el [Lema 9.6](https://aaramirez.github.io/mate-geometria/09-isometrias.html#c09-tres-puntos) da $T(P)=S(P)$. Si $T$ es una isometría cualquiera, se aplica esto con $A'=T(A)$, $B'=T(B)$ y $C'=T(C)$. $\blacksquare$

∎

*Con coordenadas*, la unicidad es la matriz del [Teorema 8.5](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-matriz): una isometría $\vec x\mapsto M\vec x+\vec b$ queda determinada por lo que hace con una base, y los vectores $B-A$ y $C-A$ lo son si los tres puntos no están alineados; fijados el punto $A$ y las columnas de la matriz $M$, $\vec b=A'-M\,A$ sale solo.

*Diagrama: **Los tres pasos con un ejemplo.** $A'B'C'$ es la imagen de $ABC$ por la isometría $(x,y)\mapsto(x+9,\,2-y)$. 1: la mediatriz de $AA'$ lleva $A$ a $A'$. 2: la mediatriz de $B_1B'$ (que pasa por $A'$) lleva $B_1$ a $B'$. 3: la recta $A'B'$ lleva $C_2$ a $C'$. Hicieron falta las tres.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/09-isometrias.html#09-diagrama-3))

> **Laboratorio interactivo: Tres reflexiones bastan: marca un triángulo y su imagen y mira la demostración paso a paso, que halla la primera reflexión, la segunda y, si hace falta, la tercera**
>
> Coloca la imagen del triángulo (arrastra los puntos naranjas o usa los deslizadores) y avanza con el deslizador de paso: la página dibuja la mediatriz de $AA'$, el triángulo reflejado, la mediatriz de $B_1B'$ y, si hace falta, la recta $A'B'$. Los tres botones colocan una imagen que pide una, dos o tres reflexiones; el número de reflexiones usadas tiene la misma paridad que el signo del determinante.
>
> Arrastra el punto naranja de A′ para mover la imagen y el de C′ para girarla. Con el deslizador de paso (o los botones) la página lleva ABC sobre A′B′C′: primero A a A′, luego B a B′ sin mover A′ y, si hace falta, C a C′. Los botones colocan una imagen que pide una, dos o tres reflexiones; si un paso no hace falta, la página lo salta.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/09-isometrias.html#09-lab-3

El teorema tiene consecuencias. Toda isometría se puede deshacer, porque cada reflexión es su propia inversa. Las reflexiones **generan** el grupo $\operatorname{Is}(2)$: no hay isometría que no se arme con ellas. Y la paridad cuenta: un número par de reflexiones conserva la orientación y uno impar la invierte, como dice el signo del [Teorema 8.11](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-det-producto).

## La clasificación de las isometrías del plano: traslación, rotación, reflexión y reflexión con deslizamiento

Con dos reflexiones ya se conoce la mitad de la historia. Si las rectas son **paralelas**, a distancia $d$, el resultado es una traslación de longitud $2d$, perpendicular a ellas; si **se cortan**, es la rotación del [Teorema 8.8](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-dos-reflexiones) alrededor del punto de corte, con el doble del ángulo entre las rectas. Con tres reflexiones aparece algo nuevo.

**Definición 9.8** (reflexión con deslizamiento). Una **reflexión con deslizamiento** (*glide reflection*) es la composición de una reflexión en una recta $\ell$ con una traslación no nula de vector paralelo a $\ell$. La recta $\ell$ es su eje.

Es la isometría de las huellas: el pie izquierdo y el derecho se ven como reflejados respecto de la línea de caminar y desplazados un paso.

**Teorema 9.9** (clasificación de las isometrías del plano). Toda isometría del plano es exactamente de uno de estos tipos: la identidad, una **traslación**, una **rotación** (de ángulo $\theta\ne0$ alrededor de un centro), una **reflexión** o una **reflexión con deslizamiento**. Se distinguen por el determinante de $A$ y por sus puntos fijos:

| Tipo | $\det A$ | Puntos fijos | Reflexiones que la arman |
|---|---|---|---|
| Traslación (o identidad si $\vec b=\vec0$) | $1$ | ninguno (todos, la identidad) | 2 (paralelas) |
| Rotación | $1$ | solo el centro | 2 (que se cortan) |
| Reflexión | $-1$ | los puntos del eje | 1 |
| Reflexión con deslizamiento | $-1$ | ninguno | 3 |

La demostración usa las matrices del [Teorema 9.5](https://aaramirez.github.io/mate-geometria/09-isometrias.html#c09-O2) y busca un punto fijo o un eje.

**Demostración · [Teorema 9.9](https://aaramirez.github.io/mate-geometria/09-isometrias.html#c09-clasificacion-plano).** Por el [Teorema 9.2](https://aaramirez.github.io/mate-geometria/09-isometrias.html#c09-forma), $T(\vec x)=A\vec x+\vec b$ con $A$ ortogonal.

*Caso $\det A=1$, $A=R_\theta$.* Si $\theta=0$, $T(\vec x)=\vec x+\vec b$ es una traslación (la identidad si $\vec b=\vec 0$). Si $\theta\ne0$, la matriz $I-R_\theta$ tiene determinante $(1-\cos\theta)^2+\operatorname{sen}^2\theta=2-2\cos\theta>0$ y es invertible. Sea $\vec c=(I-R_\theta)^{-1}\vec b$; entonces $\vec c=R_\theta\vec c+\vec b=T(\vec c)$, o sea, $T$ fija $\vec c$, y $T(\vec x)-\vec c=T(\vec x)-T(\vec c)=R_\theta(\vec x-\vec c)$: $T$ es la rotación de ángulo $\theta$ y centro $\vec c$, y es el único punto fijo.

*Caso $\det A=-1$, $A=S_\alpha$.* $S_\alpha$ deja fijo el vector $\vec u=(\cos\alpha,\operatorname{sen}\alpha)$ y cambia de signo al perpendicular $\vec n=(-\operatorname{sen}\alpha,\cos\alpha)$ (se comprueba multiplicando). Se descompone $\vec b=\beta_\parallel\vec u+\beta_\perp\vec n$ y se toma $\vec c=\tfrac12\beta_\perp\vec n$. Como $S_\alpha\vec c=-\vec c$,

$$
S_\alpha(\vec x-\vec c)+\vec c=S_\alpha\vec x+2\vec c=S_\alpha\vec x+\beta_\perp\vec n,
$$

y entonces $T(\vec x)=\bigl[S_\alpha(\vec x-\vec c)+\vec c\bigr]+\beta_\parallel\vec u$: la reflexión en la recta $\ell$ que pasa por $\vec c$ con dirección $\vec u$, seguida de la traslación de vector $\beta_\parallel\vec u$ a lo largo de $\ell$. Si $\beta_\parallel=0$ es una reflexión, que fija los puntos de $\ell$; si no, es una reflexión con deslizamiento, y no tiene puntos fijos (un punto fijo tendría que estar en $\ell$, y allí se desliza). Los tipos son distintos entre sí porque el determinante y los puntos fijos los separan. $\blacksquare$

∎

*Diagrama: **Los cuatro tipos con el mismo triángulo.** Traslación (el vector $\vec v$), rotación (el centro $c$ y el ángulo), reflexión (la recta $\ell$) y reflexión con deslizamiento (la recta $\ell$, el triángulo reflejado a rayas y el deslizamiento a lo largo de $\ell$).* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/09-isometrias.html#09-diagrama-4))

**Ejemplo 9.10** (clasificar dos isometrías). (a) $T(x,y)=(-y+8,\ x-2)$. Aquí $A=R_{90^\circ}$ y $\vec b=(8,-2)$. Con $I-R_{90^\circ}=\begin{pmatrix}1&1\\-1&1\end{pmatrix}$, de inversa $\tfrac12\begin{pmatrix}1&-1\\1&1\end{pmatrix}$, el centro es $\vec c=\tfrac12(10,6)=(5,3)$: **rotación de $90^\circ$ alrededor de $(5,3)$**. (b) $T(x,y)=(x+9,\ 2-y)$. Aquí $A=S_0=\operatorname{diag}(1,-1)$, $\vec u=(1,0)$, $\vec n=(0,1)$ y $\vec b=(9,2)$, así que $\beta_\parallel=9$ y $\beta_\perp=2$, $\vec c=(0,1)$: **reflexión en la recta $y=1$ con deslizamiento de $9$ unidades**. Es la isometría del [Teorema 9.7](https://aaramirez.github.io/mate-geometria/09-isometrias.html#c09-tres-reflexiones) con la figura de arriba, y por eso pedía las tres reflexiones.

*Diagrama: **Cómo clasificar una isometría $\vec x\mapsto A\vec x+\vec b$.** Primero el determinante de $A$; después, si $A$ es la identidad (traslación) o no (rotación), o si la parte de $\vec b$ paralela al eje es cero (reflexión) o no (deslizamiento).* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/09-isometrias.html#09-diagrama-5))

> **Laboratorio interactivo: Clasificador de isometrías: marca un triángulo y su imagen congruente, y la página dice qué isometría es y dibuja su eje o su centro**
>
> Mueve la imagen del triángulo de referencia (arrastra los puntos naranjas, o usa los deslizadores y la casilla de reflejar) y la página dice cuál de los cuatro tipos es, con su centro, su eje o su vector. En la rotación dibuja las mediatrices de $AA'$ y $BB'$, que se cortan en el centro; en el deslizamiento, el triángulo reflejado y el deslizamiento. Los cuatro botones colocan un ejemplo de cada tipo.
>
> Arrastra el punto naranja de A′ para mover la imagen y el de C′ para girarla, o usa los deslizadores; con la casilla marcada la imagen sale invertida. La página identifica la isometría que lleva ABC a A′B′C′ y dibuja su centro o su eje. Prueba los cuatro botones y luego cambia un número por poco.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/09-isometrias.html#09-lab-1

## Las isometrías del espacio: rotaciones, reflexiones, movimientos de tornillo y rotorreflexiones

En el espacio pasa lo mismo con más tipos. Una isometría es $\vec x\mapsto A\vec x+\vec b$ con $A\in O(3)$ (la demostración del [Teorema 9.2](https://aaramirez.github.io/mate-geometria/09-isometrias.html#c09-forma) no usó que había dos dimensiones), y se enuncia la clasificación.

**Teorema 9.11** (clasificación de las isometrías del espacio). Toda isometría del espacio, distinta de la identidad, es de uno de estos tipos. Con $\det A=1$ (conservan la orientación): una **traslación**; una **rotación** alrededor de un eje; o un **movimiento de tornillo** (*screw motion*), una rotación alrededor de un eje seguida de una traslación a lo largo de él. Con $\det A=-1$: una **reflexión en un plano**; una **reflexión con deslizamiento** en un plano (con traslación paralela al plano); o una **rotorreflexión** (*rotoreflection*), una rotación alrededor de un eje seguida de la reflexión en el plano perpendicular a ese eje (con $180^\circ$, es la simetría respecto de un punto).

*Diagrama: **Tres isometrías del espacio.** El mismo triángulo en un movimiento de tornillo (la trayectoria es una hélice), una rotorreflexión (gira y cambia de lado del plano espejo) y una reflexión en un plano.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/09-isometrias.html#09-diagrama-6))

Se enuncia sin demostrarla entera: sigue el camino del plano, y lo único nuevo es saber qué es una matriz de $SO(3)$. Eso sí se demuestra.

**Teorema 9.12** (teorema de Euler). Toda matriz $A$ de $SO(3)$ tiene un vector propio $\vec u\ne\vec0$ de valor propio 1: $A\vec u=\vec u$. La rotación deja fija la recta de $\vec u$, su **eje**.

La idea: el polinomio característico tiene grado 3, y que $A$ conserve longitudes y tenga determinante 1 obliga a que una de sus raíces sea 1.

**Demostración · [Teorema 9.12](https://aaramirez.github.io/mate-geometria/09-isometrias.html#c09-euler).** Los valores propios de $A$ son las tres raíces (contadas con multiplicidad) del polinomio $p(\lambda)=\det(A-\lambda I)$, de grado 3 y coeficientes reales, y su producto es $\det A=1$. Si $A\vec v=\lambda\vec v$ con $\vec v$ posiblemente complejo, como $A$ es real y $A^{\mathsf T}A=I$ se tiene $\lVert A\vec v\rVert=\lVert\vec v\rVert$, y entonces $\lvert\lambda\rvert=1$. Un polinomio real de grado 3 tiene o tres raíces reales o una real $r$ y un par complejo conjugado $\lambda,\bar\lambda$.

- Si hay un par complejo, $\lambda\bar\lambda=\lvert\lambda\rvert^2=1$, y el producto de las tres raíces, $r\cdot1=1$, da $r=1$.
- Si las tres son reales, cada una vale $\pm1$ y su producto es 1: son $1,1,1$ o $1,-1,-1$.

En todos los casos 1 es valor propio: $\det(A-I)=0$ y existe $\vec u\ne\vec0$ real con $(A-I)\vec u=\vec0$. $\blacksquare$

∎

El eje da además el ángulo, y no hace falta resolver más ecuaciones.

**Teorema 9.13** (el eje y el ángulo). Si $A\in SO(3)$ y $\vec u$ es un vector unitario con $A\vec u=\vec u$, entonces $A$ es la rotación alrededor de $\vec u$ de un ángulo $\theta$ con

$$
\operatorname{tr}A=1+2\cos\theta,
$$

donde la traza $\operatorname{tr}A$ es la suma de los elementos de la diagonal.

**Demostración · [Teorema 9.13](https://aaramirez.github.io/mate-geometria/09-isometrias.html#c09-eje-angulo).** Si $\vec w\perp\vec u$, entonces $A\vec w\cdot\vec u=A\vec w\cdot A\vec u=\vec w\cdot\vec u=0$: $A$ lleva el plano perpendicular a $\vec u$ en sí mismo. Se toma una base ortonormal $\vec u,\vec v,\vec w$ con la orientación usual. En ella $A$ tiene la forma $\begin{pmatrix}1&0\\0&B\end{pmatrix}$, con $B$ de $2\times2$ ortogonal y $\det B=\det A=1$; por el [Teorema 9.5](https://aaramirez.github.io/mate-geometria/09-isometrias.html#c09-O2), $B=R_\theta$. La traza no cambia al cambiar de base ortonormal (si $Q$ tiene esas columnas, $\operatorname{tr}(Q^{\mathsf T}AQ)=\operatorname{tr}(AQQ^{\mathsf T})=\operatorname{tr}A$), así que $\operatorname{tr}A=1+\cos\theta+\cos\theta$. $\blacksquare$

∎

Falta el sentido del giro: la parte antisimétrica de $A$ vale $(a_{32}-a_{23},\ a_{13}-a_{31},\ a_{21}-a_{12})=2\operatorname{sen}\theta\,\vec u$, que da la dirección del eje y el signo de $\operatorname{sen}\theta$. Se justifica con la forma de $A$ en la base $\vec u,\vec v,\vec w$ de la demostración: $A=\cos\theta\,I+\operatorname{sen}\theta\,K_{\vec u}+(1-\cos\theta)\,\vec u\vec u^{\mathsf T}$, donde $K_{\vec u}$ es la matriz antisimétrica con $K_{\vec u}\vec x=\vec u\times\vec x$. Los términos $I$ y $\vec u\vec u^{\mathsf T}$ son simétricos, así que $A-A^{\mathsf T}=2\operatorname{sen}\theta\,K_{\vec u}$, y los elementos $(3,2)$, $(1,3)$ y $(2,1)$ de $K_{\vec u}$ son las tres componentes de $\vec u$.

**Ejemplo 9.14** (la permutación cíclica). La matriz $A=\begin{pmatrix}0&0&1\\1&0&0\\0&1&0\end{pmatrix}$ lleva $\vec e_1\mapsto\vec e_2\mapsto\vec e_3\mapsto\vec e_1$. Es ortogonal y su determinante es 1. Tiene $A(1,1,1)=(1,1,1)$: el eje es la diagonal del cubo. Como $\operatorname{tr}A=0=1+2\cos\theta$, $\cos\theta=-\tfrac12$ y $\theta=120^\circ$ (o $240^\circ$); la parte antisimétrica es $(1,1,1)=2\operatorname{sen}\theta\,\vec u$ con $\vec u=(1,1,1)/\sqrt3$, luego $\operatorname{sen}\theta=\tfrac{\sqrt3}2>0$ y es $+120^\circ$.

*Diagrama: **Euler en un ejemplo.** La permutación cíclica gira $120^\circ$ alrededor de la diagonal $(1,1,1)$: el eje es el vector propio de valor 1, el ángulo sale de la traza y el sentido, de la parte antisimétrica.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/09-isometrias.html#09-diagrama-7))

Con $A\in SO(3)$ y una traslación $\vec b$, la parte de $\vec b$ perpendicular al eje se absorbe corriendo el eje (como el centro de la rotación en el plano) y queda la parte a lo largo del eje: de ahí el movimiento de tornillo. Si $\det A=-1$, entonces $-A\in SO(3)$ y $A$ es $-1$ por una rotación, es decir, una rotación seguida de la reflexión en el plano perpendicular al eje: la rotorreflexión. Es la herramienta que usa el laboratorio.

> **Laboratorio interactivo: Isometrías del espacio: elige una rotación y una traslación a lo largo del eje y mira el movimiento de tornillo; cambia a una rotorreflexión y compara**
>
> Elige el ángulo de la rotación alrededor del eje $z$ y la traslación a lo largo de él: el tetraedro asimétrico avanza por una hélice. Cambia a la rotorreflexión y el tetraedro gira y se refleja en el plano $z=0$. La lectura da la matriz, el determinante, la traza y el tipo, y en el tornillo recupera el ángulo con la fórmula de la traza. Arrastra la figura para verla desde otro lado.
>
> Elige el modo, mueve el ángulo y la traslación, y arrastra sobre la figura (o usa «Girar la vista») para verla desde otro lado. En el tornillo, el eje z se queda quieto como conjunto y cada punto sube mientras gira; en la rotorreflexión, el plano z = 0 hace de espejo y la figura cambia de lado y de mano. Con 180° la rotorreflexión es la simetría central.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/09-isometrias.html#09-lab-4

> **En la práctica.** **Movimientos rígidos en la tecnología.** En los gráficos por computador y los motores de videojuegos, la pose de cada objeto es una rotación y una traslación (un movimiento de tornillo en general), y las rotaciones se guardan como eje y ángulo o como cuaterniones (*quaternions*, números de cuatro componentes que codifican una rotación). En robótica, cada articulación de un brazo suma una rotación y una traslación a las del eslabón anterior. En visión por computador, alinear dos nubes de puntos de un escáner láser es buscar el movimiento rígido que las hace coincidir (el algoritmo ICP, *iterative closest point*, o el de Kabsch). En CAD (diseño asistido por computador, *computer-aided design*) y en impresión 3D, «espejo» es una reflexión: una pieza izquierda sale de una derecha, y como el determinante es $-1$ hay que corregir el orden de los vértices de cada triángulo. En cristalografía, los cristales se clasifican por sus simetrías: 230 grupos en el espacio.

### Práctica (en la terminal): Eje y ángulo de matrices de rotación 3×3 con NumPy: el teorema de Euler en acción

Vas a generar matrices ortogonales 3×3 al azar, a calcular el eje como el vector propio de valor 1 y el ángulo con la traza, y a comprobar que reconstruyen la matriz. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `geometria`: si ya hiciste la práctica del capítulo 3, entra a la carpeta y activa el entorno; si no, los comandos de abajo la crean.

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

1. Guarda este programa como `euler.py` dentro de `geometria`.

```
"""Teorema de Euler con NumPy: eje y ángulo de una matriz de rotación 3×3.

Uso: python euler.py
"""
import numpy as np

np.set_printoptions(precision=4, suppress=True)
rng = np.random.default_rng(7)  # semilla fija: sale lo mismo en cada corrida

def ortogonal_al_azar():
    """Matriz ortogonal 3×3: la Q de la factorización QR de una matriz al azar."""
    Q, R = np.linalg.qr(rng.normal(size=(3, 3)))
    return Q @ np.diag(np.sign(np.diag(R)))

def rotacion_al_azar():
    """Una ortogonal de determinante 1: si sale -1, se cambia el signo de una columna."""
    Q = ortogonal_al_azar()
    if np.linalg.det(Q) < 0:
        Q[:, 0] = -Q[:, 0]
    return Q

def eje_y_angulo(A):
    """Eje (vector propio de valor 1) y ángulo (de la traza) de A en SO(3)."""
    valores, vectores = np.linalg.eig(A)
    k = np.argmin(abs(valores - 1))
    u = np.real(vectores[:, k])
    u = u / np.linalg.norm(u)
    cos = (np.trace(A) - 1) / 2
    # (a32 - a23, a13 - a31, a21 - a12) = 2 sen(θ) u: da el sentido del giro
    w = np.array([A[2, 1] - A[1, 2], A[0, 2] - A[2, 0], A[1, 0] - A[0, 1]])
    sen = w @ u / 2
    if sen < 0:  # se elige el sentido del eje para que el ángulo quede entre 0 y 180 grados
        u, sen = -u, -sen
    return u, np.degrees(np.arctan2(sen, cos))

def rodrigues(u, grados):
    """Matriz de la rotación de ese ángulo alrededor del eje u."""
    t = np.radians(grados)
    K = np.array([[0, -u[2], u[1]], [u[2], 0, -u[0]], [-u[1], u[0], 0]])
    return np.cos(t) * np.eye(3) + np.sin(t) * K + (1 - np.cos(t)) * np.outer(u, u)

# 1. El ejemplo del capítulo: la permutación cíclica e1 -> e2 -> e3 -> e1
P = np.array([[0, 0, 1], [1, 0, 0], [0, 1, 0]], dtype=float)
u, th = eje_y_angulo(P)
print("Permutación cíclica: eje x raíz de 3 =", u * np.sqrt(3), " ángulo =", round(th, 4))

# 2. Cuatro rotaciones al azar (determinante 1)
for i in range(4):
    A = rotacion_al_azar()
    u, th = eje_y_angulo(A)
    print(f"\nMatriz {i + 1}: det = {np.linalg.det(A):+.0f}")
    print("  eje u =", u, "  ángulo =", round(th, 2), "grados")
    print("  A u = u ?", np.allclose(A @ u, u), "  |A u - u| =", f"{np.linalg.norm(A @ u - u):.1e}")
    print("  tr A =", round(np.trace(A), 4), "  1 + 2 cos θ =", round(1 + 2 * np.cos(np.radians(th)), 4))
    print("  A es la rotación de eje u y ángulo θ ?", np.allclose(A, rodrigues(u, th)))
    print("  valores propios:", np.round(np.linalg.eigvals(A), 3))

# 3. Una matriz ortogonal de determinante -1: -A sí es una rotación
A = ortogonal_al_azar()
if np.linalg.det(A) > 0:
    A[:, 0] = -A[:, 0]
u, th = eje_y_angulo(-A)
print(f"\nOtra matriz: det = {np.linalg.det(A):+.0f}")
print("  valores propios de A:", np.round(np.linalg.eigvals(A), 3))
print(f"  -A es una rotación de {th:.2f} grados alrededor de u = {u}")
print("  A es una rotorreflexión: gira", round((th + 360) % 360 - 180, 2), "grados alrededor de u y refleja en el plano perpendicular a u")
```

2. Córrelo:

```
# Windows
python euler.py

# macOS y Linux
python3 euler.py
```

En esta máquina, la salida fue:

```
Permutación cíclica: eje x raíz de 3 = [1. 1. 1.]  ángulo = 120.0

Matriz 1: det = +1
  eje u = [ 0.513  -0.5576 -0.6526]   ángulo = 110.81 grados
  A u = u ? True   |A u - u| = 2.5e-16
  tr A = 0.2893   1 + 2 cos θ = 0.2893
  A es la rotación de eje u y ángulo θ ? True
  valores propios: [-0.355+0.935j -0.355-0.935j  1.   +0.j   ]

Matriz 2: det = +1
  eje u = [-0.9054  0.175   0.3868]   ángulo = 151.4 grados
  A u = u ? True   |A u - u| = 1.7e-16
  tr A = -0.756   1 + 2 cos θ = -0.756
  A es la rotación de eje u y ángulo θ ? True
  valores propios: [ 1.   +0.j    -0.878+0.479j -0.878-0.479j]

Matriz 3: det = +1
  eje u = [-0.9972 -0.0559  0.049 ]   ángulo = 164.91 grados
  A u = u ? True   |A u - u| = 3.1e-17
  tr A = -0.931   1 + 2 cos θ = -0.931
  A es la rotación de eje u y ángulo θ ? True
  valores propios: [ 1.   +0.j   -0.966+0.26j -0.966-0.26j]

Matriz 4: det = +1
  eje u = [0.7525 0.3232 0.5738]   ángulo = 128.35 grados
  A u = u ? True   |A u - u| = 8.7e-16
  tr A = -0.2408   1 + 2 cos θ = -0.2408
  A es la rotación de eje u y ángulo θ ? True
  valores propios: [ 1.  +0.j    -0.62+0.784j -0.62-0.784j]

Otra matriz: det = -1
  valores propios de A: [-1. +0.j     0.5+0.866j  0.5-0.866j]
  -A es una rotación de 119.99 grados alrededor de u = [ 0.5924 -0.5077  0.6256]
  A es una rotorreflexión: gira -60.01 grados alrededor de u y refleja en el plano perpendicular a u
```

**Qué observar:** en las cuatro matrices de determinante 1, $A\vec u=\vec u$ con error de orden $10^{-16}$: el eje existe, como dice el teorema de Euler, y el valor propio 1 aparece siempre junto a un par de complejos de módulo 1. La traza coincide con $1+2\cos\theta$, y la fórmula del eje y el ángulo reconstruye la matriz entera, así que toda matriz de determinante 1 es una rotación alrededor de un eje. En la matriz de determinante $-1$ aparece el valor propio $-1$: es una rotorreflexión, y $-A$ sí es una rotación.

## Simetrías de figuras: los frisos y los mosaicos

Una isometría que deja una figura exactamente como estaba es una simetría de la figura.

**Definición 9.15** (grupo de simetrías). Una **simetría** (*symmetry*) de una figura $\mathcal F$ es una isometría $T$ con $T(\mathcal F)=\mathcal F$. Las simetrías de $\mathcal F$ forman un grupo: la composición de dos simetrías lo es, la identidad lo es y la inversa de una simetría también.

El triángulo equilátero tiene seis simetrías (tres rotaciones, con la identidad, y tres reflexiones); un cuadrado, ocho; una circunferencia, todo $O(2)$. Una figura limitada solo admite rotaciones y reflexiones respecto de un mismo centro (un resultado que se atribuye a Leonardo da Vinci y que no se demuestra aquí). Para que aparezcan traslaciones la figura tiene que repetirse sin fin, y entonces hay dos casos.

Un **friso** (*frieze pattern*) es una figura que se repite por traslaciones en una sola dirección, como la cenefa de una pared. Además de las traslaciones puede tener cuatro clases de simetrías: un **espejo vertical** (perpendicular a la cenefa), el **espejo horizontal** (a lo largo de ella), una **media vuelta** o una **reflexión con deslizamiento**. No todas las combinaciones valen: lo que no mueve la dirección de la cenefa, vista módulo las traslaciones, es el conjunto $\{1,H,V,R\}$ de la identidad, el espejo horizontal $H$, el vertical $V$ y la media vuelta $R=HV$, y sus subconjuntos que son grupos son cinco. Dos de ellos contienen a $H$, que puede ser un espejo verdadero o un deslizamiento, y así los cinco dan siete tipos.

**Teorema 9.16** (los siete frisos). Hay exactamente siete tipos de friso. En la notación habitual son `p1`, `p11g`, `p1m1`, `p2`, `p11m`, `p2mg` y `p2mm`.

Falta justificar que, módulo traslaciones, solo caben esas cuatro. Una simetría lleva la traslación mínima $\vec t$ de la cenefa en $\vec t$ o en $-\vec t$, así que su parte lineal es una matriz ortogonal que manda la dirección de la cenefa en sí misma (con signo): es una de las cuatro $\operatorname{diag}(\pm1,\pm1)$, o sea $1$, $H$, $V$ o $R$. Con esto y la cuenta de arriba queda la idea de la demostración; el resto del detalle se omite. Lo que importa es poder reconocer cada tipo, y para eso hay un dibujo.

*Diagrama: **Los siete frisos con la misma letra $F$.** Cada fila repite el motivo con las simetrías de su tipo: solo traslaciones, deslizamiento, espejos verticales, medias vueltas, espejo horizontal, y las dos combinaciones con espejos y medias vueltas (con deslizamiento o con el espejo horizontal verdadero). Las líneas rojizas son los espejos verticales y los puntos verdes los centros de las medias vueltas.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/09-isometrias.html#09-diagrama-8))

> **Laboratorio interactivo: Frisos: elige las simetrías de un motivo y mira cuál de los siete tipos de friso resulta**
>
> Marca el espejo vertical, el horizontal, el deslizamiento o la media vuelta, y la página repite el motivo con todas las simetrías que se deducen y dice cuál de los siete tipos es. Ver que dos espejos dan un giro, o que un espejo y un giro a un cuarto de periodo dan un deslizamiento, es la composición de reflexiones del capítulo en acción. Los siete botones marcan los siete tipos.
>
> Marca las simetrías que quieres que tenga el friso: la página completa las que se deducen de ellas (por ejemplo, un espejo vertical y uno horizontal dan una media vuelta) y dice cuál de los siete tipos es. Los siete botones marcan las simetrías de cada tipo. El deslizador sitúa el centro de la media vuelta sobre un espejo vertical o a un cuarto de periodo.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/09-isometrias.html#09-lab-2

Cuando la figura se repite en **dos** direcciones independientes, es un **mosaico** o papel tapiz (*wallpaper pattern*). Sus simetrías forman un grupo, y hay solo 17 tipos de grupo: `p1`, `p2`, `pm`, `pg`, `cm`, `pmm`, `pmg`, `pgg`, `cmm`, `p4`, `p4m`, `p4g`, `p3`, `p3m1`, `p31m`, `p6` y `p6m`. No se demuestra la cuenta, pero sí se explica por qué solo aparecen giros de 2, 3, 4 y 6 pasos por vuelta.

**Proposición 9.17** (restricción cristalográfica). En un mosaico, el ángulo de un giro de simetría solo puede ser $60^\circ$, $90^\circ$, $120^\circ$ o $180^\circ$ (más la identidad). No hay mosaicos con giros de $72^\circ$.

**Demostración · [Proposición 9.17](https://aaramirez.github.io/mate-geometria/09-isometrias.html#c09-restriccion).** Las traslaciones del mosaico forman una red de puntos. La parte lineal de un giro de simetría lleva la red en sí misma (el centro del giro no tiene por qué estar en la red), así que su matriz en la base formada por dos vectores de la red es de **números enteros** y su traza es un entero. Pero la traza no depende de la base y vale $2\cos\theta$, igual que en el teorema de Euler. Entonces $2\cos\theta\in\{-2,-1,0,1,2\}$, y $\theta$ vale $180^\circ$, $120^\circ$, $90^\circ$, $60^\circ$ o $0^\circ$. $\blacksquare$

∎

*Diagrama: **Tres mosaicos y sus centros de giro.** Baldosas cuadradas (`p4m`, giros de $90^\circ$), baldosas hexagonales (`p6m`, giros de $60^\circ$) y una letra $F$ con medias vueltas solamente (`p2`). Debajo, los 17 grupos por nombre. Con pentágonos regulares (giros de $72^\circ$) no se puede cubrir el plano.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/09-isometrias.html#09-diagrama-9))

Muchos de los 17 grupos se ven en la Alhambra de Granada y en las teselaciones de Escher. La pregunta de cuáles son las propiedades que cada grupo de transformaciones deja intactas es el hilo del resto del curso: las isometrías son el grupo más pequeño de la lista, y los capítulos que siguen lo agrandan.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Clasifica $T(x,y)=(-y+3,\ x-1)$: di qué tipo es y halla su centro, eje o vector.

**Pista.** La matriz es $R_{90^\circ}$. Busca el punto fijo con $\vec c=(I-A)^{-1}\vec b$, o resuelve $T(\vec c)=\vec c$.

**Solución.** $A=R_{90^\circ}$ y $\vec b=(3,-1)$: es una rotación. $\vec c=\tfrac12\begin{pmatrix}1&-1\\1&1\end{pmatrix}\begin{pmatrix}3\\-1\end{pmatrix}=(2,1)$. Rotación de $90^\circ$ alrededor de $(2,1)$. Se comprueba: $T(2,1)=(-1+3,\ 2-1)=(2,1)$.

**Ejercicio 9.2** ★☆☆. ¿Cuáles son ortogonales? $A=\begin{pmatrix}0{,}6&-0{,}8\\0{,}8&0{,}6\end{pmatrix}$, $B=\begin{pmatrix}1&1\\-1&1\end{pmatrix}$ y $C=\begin{pmatrix}0{,}6&0{,}8\\0{,}8&-0{,}6\end{pmatrix}$. Para las que lo sean, di si son una rotación o una reflexión y de qué ángulo.

**Pista.** Mira la longitud de cada columna, su producto escalar y el determinante.

**Solución.** $A$ lo es: columnas de longitud 1 y $\det A=1$, rotación con $\cos\theta=0{,}6$, $\theta\approx53{,}13^\circ$. $B$ no: sus columnas miden $\sqrt2$. $C$ lo es: $\det C=-1$, reflexión $S_\alpha$ con $\cos2\alpha=0{,}6$, $\alpha\approx26{,}57^\circ$.

**Ejercicio 9.3** ★★☆. Clasifica $T(x,y)=(y+2,\ x-2)$.

**Pista.** $A=\begin{pmatrix}0&1\\1&0\end{pmatrix}=S_{45^\circ}$. Calcula $\beta_\parallel$ y $\beta_\perp$ con $\vec u=\tfrac{\sqrt2}2(1,1)$ y $\vec n=\tfrac{\sqrt2}2(-1,1)$.

**Solución.** $\vec b=(2,-2)$: $\beta_\parallel=\vec b\cdot\vec u=0$ y $\beta_\perp=\vec b\cdot\vec n=-2\sqrt2$. Como $\beta_\parallel=0$, es una reflexión, en la recta por $\vec c=\tfrac12\beta_\perp\vec n=(1,-1)$ con dirección $(1,1)$: la recta $y=x-2$. Se comprueba: reflejar $(x,y)$ en $y=x-2$ da $(y+2,\ x-2)$.

**Ejercicio 9.4** ★★☆. Se refleja una figura en la recta $x=1$ y el resultado en la recta $x=4$. ¿Qué isometría resulta? ¿Qué pasa si las rectas se cruzan en $O$ con un ángulo de $30^\circ$?

**Pista.** Con rectas paralelas, la traslación es el doble de la distancia entre ellas. Con rectas que se cortan, usa el [Teorema 8.8](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-dos-reflexiones).

**Solución.** Reflejar en $x=1$ es $x\mapsto2-x$ y en $x=4$ es $x\mapsto8-x$; juntas, $x\mapsto8-(2-x)=x+6$. Es la traslación de vector $(6,0)$, el doble de la distancia $3$. Con el ángulo de $30^\circ$ resulta la rotación de $60^\circ$ alrededor de $O$.

**Ejercicio 9.5** ★★☆. El triángulo de referencia pasa a $A'=(0,0)$, $B'=(0,6)$, $C'=(4,2)$. ¿Qué isometría es y cuántos de los tres pasos de la demostración de las tres reflexiones se necesitan?

**Pista.** Halla la matriz que lleva $(6,0)$ a $(0,6)$ y $(2,4)$ a $(4,2)$.

**Solución.** La matriz $\begin{pmatrix}0&1\\1&0\end{pmatrix}$ hace ambas cosas y $\vec b=\vec0$: es la reflexión en la recta $y=x$. Como $A=A'$, el paso 1 se omite; la mediatriz de $BB'$ es la recta $y=x$ y sirve al mismo tiempo para $C$ (el paso 3 se omite). Una sola reflexión.

**Ejercicio 9.6** ★★☆. Halla el eje y el ángulo de $A=\begin{pmatrix}0&-1&0\\0&0&-1\\1&0&0\end{pmatrix}$.

**Pista.** Comprueba que $\det A=1$. El ángulo sale de la traza; el eje, de $(a_{32}-a_{23},\ a_{13}-a_{31},\ a_{21}-a_{12})$.

**Solución.** Las columnas son ortonormales y $\det A=1$. $\operatorname{tr}A=0=1+2\cos\theta$ da $\theta=120^\circ$. La parte antisimétrica es $(0+1,\ 0-1,\ 0+1)=(1,-1,1)=2\operatorname{sen}\theta\,\vec u$: eje $\vec u=(1,-1,1)/\sqrt3$ y $\operatorname{sen}\theta>0$. Se comprueba: $A(1,-1,1)=(1,-1,1)$.

**Ejercicio 9.7** ★★★. Demuestra el teorema de Euler de otra manera: si $A\in SO(3)$, $\det(A-I)=0$.

**Pista.** Escribe $A-I=A(I-A^{\mathsf T})$ y usa que $\det A=1$, que $\det M^{\mathsf T}=\det M$ y que en $3\times3$ $\det(-M)=-\det M$.

**Solución.** $A(I-A^{\mathsf T})=A-AA^{\mathsf T}=A-I$. Entonces $\det(A-I)=\det A\,\det(I-A^{\mathsf T})=\det\bigl((I-A)^{\mathsf T}\bigr)=\det(I-A)=-\det(A-I)$, de donde $\det(A-I)=0$ y 1 es valor propio.

**Ejercicio 9.8** ★★★. Demuestra que el cuadrado de una reflexión con deslizamiento es una traslación y di de qué vector.

**Pista.** Si $T=\tau_{\vec g}\sigma_\ell$ con $\vec g$ paralelo a $\ell$, mira si $\sigma_\ell$ y $\tau_{\vec g}$ conmutan.

**Solución.** Como $S_\alpha\vec g=\vec g$, $\sigma_\ell(\vec x+\vec g)=\sigma_\ell(\vec x)+\vec g$: la reflexión y la traslación conmutan. Entonces $T^2=\tau_{\vec g}\sigma_\ell\tau_{\vec g}\sigma_\ell=\tau_{\vec g}\tau_{\vec g}\sigma_\ell\sigma_\ell=\tau_{2\vec g}$: la traslación de vector $2\vec g$ a lo largo del eje.

**Ejercicio 9.9** ★★☆. Clasifica los frisos que forman estas letras repetidas: «bdbdbd…», «bqbqbq…» y «bpbpbp…».

**Pista.** $d$ es la $b$ en un espejo vertical, $q$ es la $b$ girada media vuelta y $p$ es la $b$ en un espejo horizontal. Mira qué simetría lleva cada $b$ a la siguiente letra.

**Solución.** «bdbd…»: un espejo vertical entre cada par; no hay horizontal ni media vuelta: `p1m1`. «bqbq…»: media vuelta alrededor del punto medio de cada par; `p2`. «bpbp…»: la $p$ siguiente es la $b$ reflejada en la horizontal y corrida un lugar, un deslizamiento sin otra simetría: `p11g`.

## Con la IA

### Prompt para la IA: Clasificar una isometría

```
Te paso una isometría del plano escrita como $\vec x\mapsto A\vec x+\vec b$ con números concretos. No me des la respuesta: dime qué mirar primero (el determinante de $A$), qué pasos siguen según el signo, y corrígeme si me equivoco al calcular el centro de la rotación o al descomponer $\vec b$ en parte paralela y perpendicular al eje de la reflexión.
```

### Prompt para la IA: Frisos de la calle

```
Voy a describirte una cenefa o un friso que vi (una reja, una cornisa, un zócalo) con palabras. Hazme las cuatro preguntas que decidirían su tipo (¿tiene espejo vertical, espejo horizontal, media vuelta, deslizamiento?) y dime cuál de los siete tipos es. Si mi descripción no alcanza para decidir, dime qué más debo mirar.
```

## La idea clave

Las isometrías del plano son solo cuatro tipos (traslación, rotación, reflexión y reflexión con deslizamiento), y todas se arman con reflexiones, a lo sumo tres. Se reconocen por el determinante de su parte lineal ($1$ o $-1$) y por sus puntos fijos. En el espacio hay también movimientos de tornillo y rotorreflexiones, y por el teorema de Euler toda rotación tiene un eje (el vector propio de valor 1) y un ángulo que sale de la traza, $\operatorname{tr}A=1+2\cos\theta$. Las simetrías de una figura son sus isometrías que la dejan igual: siete tipos de friso y 17 de mosaico.

## Pruébate

### Pruébate

- **¿Qué dice $A^{\mathsf T}A=I$ de las columnas de $A$?**
  Respuesta: Que miden 1 y son perpendiculares: son una base ortonormal.
- **¿Qué isometría resulta de reflejar en dos rectas paralelas a distancia $d$?**
  Respuesta: Una traslación de longitud $2d$, perpendicular a las rectas.
- **¿Por qué una reflexión con deslizamiento necesita tres reflexiones y no menos?**
  Respuesta: Invierte la orientación, así que usa un número impar, y una sola reflexión deja fijos puntos; el deslizamiento no deja ninguno.
- **Si $\operatorname{tr}A=-1$ y $A\in SO(3)$, ¿qué ángulo gira?**
  Respuesta: $1+2\cos\theta=-1$ da $\cos\theta=-1$: $\theta=180^\circ$.
- **¿Por qué el teorema de Euler es falso en dimensión 2?**
  Respuesta: Una rotación del plano de ángulo $\theta\ne0$ no deja fijo ningún vector no nulo: el polinomio característico es de grado 2 y no tiene por qué tener raíz 1.
- **¿Por qué no hay mosaicos con giros de $72^\circ$?**
  Respuesta: Porque $2\cos72^\circ$ no es entero y la traza de una matriz entera debe serlo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cuántas simetrías tiene un cubo, y por qué las rotaciones son 24 y con reflexiones son 48?
   Pista: busca «octahedral symmetry group of the cube».
2. ¿Qué son los 230 grupos espaciales de los cristales y cómo se parecen a los 17 grupos de mosaico?
   Pista: busca «space group crystallography 230».
3. ¿Qué dice el teorema de Noether sobre simetrías y leyes de conservación?
   Pista: busca «Noether theorem symmetry conservation».
4. ¿Cómo representan los cuaterniones unitarios las rotaciones del espacio y por qué cubren dos veces $SO(3)$?
   Pista: busca «unit quaternion rotation double cover».
5. ¿Cuántas isometrías hay si se admite medir distancias de otra forma (por ejemplo, la distancia del taxista)?
   Pista: busca «isometries of the taxicab metric».

## Para saber más

### Para saber más

- [Isometry](https://en.wikipedia.org/wiki/Isometry) · definición y ejemplos, en inglés
- [Euclidean group](https://en.wikipedia.org/wiki/Euclidean_group) · el grupo de todas las isometrías, en inglés
- [Glide reflection](https://en.wikipedia.org/wiki/Glide_reflection) · la reflexión con deslizamiento en el plano y el espacio, en inglés
- [Euler's rotation theorem](https://en.wikipedia.org/wiki/Euler%27s_rotation_theorem) · el teorema de Euler y sus demostraciones, en inglés
- [Frieze group](https://en.wikipedia.org/wiki/Frieze_group) · los siete tipos de friso con dibujos, en inglés
- [Wallpaper group](https://en.wikipedia.org/wiki/Wallpaper_group) · los 17 grupos de mosaico, en inglés
- [numpy.linalg.eig](https://numpy.org/doc/stable/reference/generated/numpy.linalg.eig.html) · la función de la práctica que calcula valores y vectores propios, en inglés
