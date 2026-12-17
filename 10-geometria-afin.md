---
titulo: "Transformaciones afines y sus invariantes"
curso: "Geometría"
posicion: "Capítulo 10 de 11"
url: https://aaramirez.github.io/mate-geometria/10-geometria-afin.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Transformaciones afines y sus invariantes

*Girar, estirar, inclinar y mover una figura a la vez es la mayor libertad que se puede dar sin romper una recta ni cruzar dos paralelas. Esas transformaciones forman el grupo afín: conservan el paralelismo, las proporciones sobre una recta y las proporciones entre áreas, y cambian las distancias y los ángulos. Con ellas todas las elipses resultan ser la misma figura, y la idea de Klein convierte la geometría en un catálogo de grupos y de lo que cada uno deja quieto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-geometria/10-geometria-afin.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Traslaciones y transformaciones lineales juntas: el grupo afín del plano

Imagina un mapa dibujado sobre una lámina de caucho. Lo estiras más en una dirección que en otra, lo inclinas y lo corres sobre la mesa. Las calles rectas siguen rectas, las calles paralelas siguen paralelas y la mitad de una cuadra sigue siendo la mitad. Lo que se pierde es la medida: una esquina en ángulo recto deja de serlo, y una cuadra de 100 metros puede quedar de 150.

En el [capítulo 8](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html) se vio que las transformaciones lineales dejan fijo el origen y que la traslación no es lineal. Los gestos de la lámina de caucho mezclan las dos cosas: primero una parte lineal y después un desplazamiento.

**Definición 10.1** (transformación afín). Una **transformación afín** (*affine transformation*) del plano es una función $f:\mathbb R^2\to\mathbb R^2$ de la forma

$$
f(\vec x)=A\vec x+\vec b,\qquad \det A\neq0,
$$

con $A$ una matriz de $2\times2$ (la **parte lineal**) y $\vec b$ un vector (la **traslación**). Se escribe $\vec x\mapsto A\vec x+\vec b$. El conjunto de todas se llama **grupo afín** y se escribe $\operatorname{Af}(2)$.

Con $A=I$ queda la traslación $\tau_{\vec b}$, y con $\vec b=\vec 0$ queda una lineal invertible. Hecha en dos tiempos, $f$ es «primero $A$, luego $\tau_{\vec b}$».

**Ejemplo 10.2** (una afín sobre el triángulo de referencia). Sea $f(x,y)=\bigl(x+\tfrac12y+1,\ 2y+1\bigr)$, es decir, con parte lineal $M=\begin{pmatrix}1&1/2\\0&2\end{pmatrix}$ y $\vec b=(1,1)$, con $\det M=2$. Sobre el triángulo de referencia $A=(0,0)$, $B=(6,0)$, $C=(2,4)$ da $A'=(1,1)$, $B'=(7,1)$ y $C'=(5,9)$. El área pasa de $12$ a $24$ (el $2$ es $\det M$) y los lados cambian de largo: $BC=4\sqrt2\approx5{,}66$ pasa a $B'C'=\sqrt{68}\approx8{,}25$.

*Diagrama: **Una afín es una lineal seguida de una traslación.** El triángulo de referencia (izquierda) pasa por la parte lineal $\vec x\mapsto M\vec x$ (centro, el origen queda fijo) y después se corre $\vec b=(1,1)$ (derecha). El resultado es el triángulo $A'B'C'$ del ejemplo.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#10-diagrama-1))

Las afines se componen y se deshacen sin salir de la familia.

**Proposición 10.3** (Af(2) es un grupo). Si $f(\vec x)=A\vec x+\vec b$ y $g(\vec y)=B\vec y+\vec c$ son afines, entonces $g\circ f(\vec x)=BA\,\vec x+(B\vec b+\vec c)$ es afín, la identidad ($A=I$, $\vec b=\vec0$) es afín, y $f^{-1}(\vec y)=A^{-1}\vec y-A^{-1}\vec b$ es afín.

**Demostración · [Proposición 10.3](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-grupo-afin).** $g(f(\vec x))=B(A\vec x+\vec b)+\vec c=BA\vec x+(B\vec b+\vec c)$, y $\det(BA)=\det B\det A\ne0$ por el [Teorema 8.11](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-det-producto). Para la inversa, $A(A^{-1}\vec y-A^{-1}\vec b)+\vec b=\vec y$, y $\det A^{-1}=1/\det A\ne0$. $\blacksquare$

∎

Son las tres condiciones del [Definición 8.12](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-grupo). Dentro de $\operatorname{Af}(2)$ viven las traslaciones, las lineales invertibles y, como se verá, las isometrías y las semejanzas. (En el [capítulo 11](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html), la composición se vuelve un producto de matrices de $3\times3$, $\begin{pmatrix}B&\vec c\\0&1\end{pmatrix}\begin{pmatrix}A&\vec b\\0&1\end{pmatrix}$.)

Cuánta libertad hay en una afín tiene respuesta exacta: seis números ($4$ de $A$ y $2$ de $\vec b$), que quedan fijados por tres puntos.

**Teorema 10.4** (una afín queda determinada por tres puntos). Dados tres puntos no alineados $P_0,P_1,P_2$ y otros tres no alineados $Q_0,Q_1,Q_2$, existe una única transformación afín $f$ con $f(P_i)=Q_i$ para $i=0,1,2$.

La idea: la parte lineal queda decidida por lo que le pasa a los dos vectores $\overrightarrow{P_0P_1}$ y $\overrightarrow{P_0P_2}$, que forman una base.

**Demostración · [Teorema 10.4](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-tres-puntos).** Sean $U$ la matriz de columnas $P_1-P_0$ y $P_2-P_0$, y $V$ la de columnas $Q_1-Q_0$ y $Q_2-Q_0$. Como los puntos no están alineados, $\det U=\pm2\cdot(\text{área})\neq0$, y lo mismo vale para $V$. Si $f=A\vec x+\vec b$ cumple lo pedido, entonces $f(P_i)-f(P_0)=A(P_i-P_0)$, es decir, $AU=V$, así que $A=VU^{-1}$, y $\vec b=Q_0-AP_0$: no hay otra posibilidad (unicidad). Recíprocamente, con esas $A$ y $\vec b$ se tiene $\det A=\det V/\det U\neq0$, $f(P_0)=Q_0$ y $f(P_i)=A(P_i-P_0)+Q_0=V\vec e_i+Q_0=Q_i$ (existencia). $\blacksquare$

∎

Con el triángulo de referencia y el del ejemplo, $U=\begin{pmatrix}6&2\\0&4\end{pmatrix}$ y $V=\begin{pmatrix}6&4\\0&8\end{pmatrix}$, y $VU^{-1}=\begin{pmatrix}1&1/2\\0&2\end{pmatrix}$: la misma $M$ del ejemplo.

Dos consecuencias. **Todo triángulo es imagen afín de todo otro triángulo**: para la geometría afín no hay triángulos equiláteros ni rectángulos, solo «el triángulo». Y una afín que deja fijos tres puntos no alineados es la identidad (la identidad también lo hace, y la unicidad impide que haya otra).

*Diagrama: **Por qué bastan tres puntos.** Cada punto $Q=A+s(B-A)+t(C-A)$ tiene coordenadas oblicuas $(s,t)$ respecto del triángulo. La afín conserva esas coordenadas: $Q'=A'+s(B'-A')+t(C'-A')$. Con $(s,t)=(\tfrac12,\tfrac14)$, $Q=(3{,}5;\,1)$ va a $Q'=(5,3)$, y la cuadrícula de paralelas se convierte en otra cuadrícula de paralelas.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#10-diagrama-2))

> **Laboratorio interactivo: Arrastra tres puntos para definir una transformación afín y mira cómo un triángulo cualquiera se convierte en otro, con las medianas que siguen siendo medianas**
>
> Arrastra los tres puntos naranjas, que son las imágenes $A'$, $B'$ y $C'$ de los vértices del triángulo de referencia. La página calcula la única afín que los cumple, la aplica al triángulo y a sus tres medianas, y compara el baricentro del triángulo nuevo con la imagen del baricentro. Prueba a alinear los tres puntos: la afín deja de existir.
>
> Arrastra los puntos naranjas (A′, B′, C′): son adónde van A, B y C. Todo lo demás, la afín, el triángulo imagen y sus medianas, se calcula con ellos. También puedes moverlos con los deslizadores.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#10-lab-1

## Invariantes afines: colinealidad, paralelismo, razón simple y punto medio

Un **invariante** (*invariant*) de un grupo de transformaciones es una propiedad que ninguna de sus transformaciones cambia. Para $\operatorname{Af}(2)$ hay uno que no estaba en el capítulo 1 y que mide posiciones sin medir distancias: dónde cae un punto dentro de una recta.

**Definición 10.5** (razón simple). Sean $A\ne B$ y $C\ne B$ tres puntos de una recta. La **razón simple** (*simple ratio*) es

$$
(A,B;C)=\frac{\overline{AC}}{\overline{CB}},
$$

con longitudes **con signo** sobre la recta. Si $a$, $b$ y $c$ son las abscisas de los puntos con cualquier origen y cualquier unidad de la recta, $(A,B;C)=\dfrac{c-a}{b-c}$.

La definición no depende de la abscisa elegida: cambiar el origen suma una constante a $a$, $b$ y $c$, y cambiar la unidad multiplica las tres diferencias por el mismo factor. Con $A=0$, $B=6$ (como en el lado $AB$ del triángulo de referencia):

| Posición de $C$ | $c$ | $(A,B;C)$ |
|---|---|---|
| en $A$ | $0$ | $0$ |
| a un tercio de $A$ hacia $B$ | $2$ | $\tfrac12$ («divide en razón $1:2$») |
| punto medio | $3$ | $1$ |
| a dos tercios | $4$ | $2$ |
| más allá de $B$ | $9$ | $-3$ |
| antes de $A$ | $-3$ | $-\tfrac13$ |

Dentro del segmento la razón es positiva; fuera es negativa. Y nunca vale $-1$: $\frac{c-a}{b-c}=-1$ obligaría a $a=b$ (el ejercicio 3 de este capítulo lo usa).

*Diagrama: **La razón simple, con la mediana $AM_a$ del triángulo de referencia.** En el original, el baricentro $G$ divide la mediana en $AG=2{,}98$ y $GM_a=1{,}49$, razón $2$. Después de la afín del ejemplo la mediana se alarga a $A'M'_a$ y las dos partes miden $4{,}27$ y $2{,}13$: otras longitudes, la misma razón. Abajo, el signo de la razón según dónde cae $C$ respecto de $A=0$ y $B=1$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#10-diagrama-3))

Los tres invariantes del título salen del mismo cálculo: ver una recta como $\{P+t\vec v\}$ y mirar qué hace $f$ con $P$ y con $\vec v$.

**Teorema 10.6** (invariantes de una afín). Sea $f(\vec x)=A\vec x+\vec b$ afín. 1. **Colinealidad** (*collinearity*)**:** lleva rectas en rectas (tres puntos alineados van a tres puntos alineados). 2. **Paralelismo:** lleva rectas paralelas en rectas paralelas, y secantes en secantes. 3. **Razón simple:** $(f(A),f(B);f(C))=(A,B;C)$ para todo $A,B,C$ alineados.

La idea: $f(P+t\vec v)=f(P)+t\,A\vec v$. La afín lleva la recta de punto $P$ y dirección $\vec v$ a la recta de punto $f(P)$ y dirección $A\vec v$, y el parámetro $t$ viaja intacto.

**Demostración · [Teorema 10.6](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-invariantes).** *(1)* $f(P+t\vec v)=A(P+t\vec v)+\vec b=f(P)+t\,A\vec v$. Como $A$ es invertible y $\vec v\ne\vec0$, $A\vec v\ne\vec 0$: la imagen es una recta.

*(2)* Dos rectas con direcciones $\vec v$ y $\vec w$ son paralelas cuando $\vec w=\lambda\vec v$. Entonces $A\vec w=\lambda A\vec v$: las imágenes son paralelas. Al revés, si $A\vec w=\mu A\vec v$, entonces $A(\vec w-\mu\vec v)=\vec0$ y, como $A$ es invertible, $\vec w=\mu\vec v$: rectas que no son paralelas no se vuelven paralelas.

*(3)* Tres puntos alineados son $P+t_a\vec v$, $P+t_b\vec v$ y $P+t_c\vec v$, con $(A,B;C)=\frac{t_c-t_a}{t_b-t_c}$. Sus imágenes son $f(P)+t_a\,A\vec v$, etcétera: los mismos parámetros sobre la recta imagen, con la unidad $A\vec v$. Como la razón simple no depende de la unidad, es la misma. $\blacksquare$

∎

El caso $(A,B;C)=1$ es el del punto medio, y se puede demostrar sin coordenadas, a la manera de Euclides, usando solo (1) y (2).

**Corolario 10.7** (el punto medio se conserva). Si $M$ es el punto medio de $\overline{PQ}$, entonces $f(M)$ es el punto medio de $\overline{f(P)f(Q)}$.

**Demostración · [Corolario 10.7](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-punto-medio).** Se toma un punto $R$ fuera de la recta $PQ$ y se completa el paralelogramo $PRQS$ (con $S=P+Q-R$). Sus diagonales $PQ$ y $RS$ se cortan en $M$, que es el punto medio de ambas (criterio ALA, ángulo-lado-ángulo; *ASA*, angle-side-angle, del [capítulo 1](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html), aplicado a los triángulos $PMR$ y $QMS$). Por el teorema, $f$ lleva el paralelogramo a un paralelogramo $f(P)f(R)f(Q)f(S)$, y $f(M)$, que está en las dos rectas diagonales de la imagen, es el punto donde se cortan. En un paralelogramo las diagonales se cortan en su punto medio: $f(M)$ es el punto medio de $f(P)f(Q)$. $\blacksquare$

∎

Lo que **no** se conserva está a la vista en el ejemplo: el lado $BC=4\sqrt2\approx5{,}66$ pasa a $\sqrt{68}\approx8{,}25$, y el ángulo en $B$, de $45^\circ$ pasa a $\arccos\frac{12}{6\sqrt{68}}\approx76{,}0^\circ$. Una afín no sabe de distancias ni de ángulos.

*Diagrama: **Qué sobrevive y qué no.** Un cuadrado con sus diagonales (izquierda) y su imagen por la afín del ejemplo (centro). Sobreviven los lados paralelos, las diagonales rectas y el punto donde se cortan, que sigue siendo el punto medio de las dos. Cambian los largos de los lados y el ángulo recto, que pasa a $76{,}0^\circ$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#10-diagrama-4))

> **Laboratorio interactivo: La razón simple: aplica una afín a tres puntos alineados y mira que el punto que divide un segmento en razón 1 : 2 sigue dividiéndolo igual, mientras las distancias y los ángulos cambian**
>
> Sobre una recta hay tres puntos, $A$, $B$ y $C$, con $C$ a un tercio del camino de $A$ a $B$. Arrástralos (o mueve el deslizador de $C$) y elige una afín con los deslizadores de giro, estiramientos y cizalla. La lectura da las longitudes $AC$ y $CB$ antes y después, que cambian, y la razón simple, que no.
>
> Arrastra A, B o C (naranja) a lo largo de la recta, o usa los controles. La transformación afín que eliges con los deslizadores se aplica a la recta y a los tres puntos: las longitudes y el ángulo de la recta cambian, la razón simple no.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#10-lab-3

## Proporcionalidad de las áreas

Una afín no conserva el área, pero la cambia con una regla muy simple.

**Teorema 10.8** (una afín multiplica todas las áreas por el mismo factor). La transformación afín $f(\vec x)=A\vec x+\vec b$ multiplica el área de toda figura por $\lvert\det A\rvert$. En particular conserva la razón entre las áreas de dos figuras cualesquiera.

La idea: el área de un triángulo es medio determinante de dos de sus lados, y la traslación no interviene porque solo cuentan las diferencias.

**Demostración · [Teorema 10.8](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-areas).** Un triángulo $PQR$ con $\vec u=Q-P$ y $\vec v=R-P$ tiene área $\tfrac12\lvert\det(\vec u\ \ \vec v)\rvert$ (la mitad del paralelogramo de lados $\vec u$ y $\vec v$, [Teorema 8.10](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-det-area)). Su imagen tiene lados $f(Q)-f(P)=A\vec u$ y $f(R)-f(P)=A\vec v$, y el determinante de la matriz de columnas $A\vec u$ y $A\vec v$ es, por el [Teorema 8.11](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-det-producto), $\det\bigl(A\,(\vec u\ \ \vec v)\bigr)=\det A\cdot\det(\vec u\ \ \vec v)$. El área del triángulo queda multiplicada por $\lvert\det A\rvert$. Un polígono se parte en triángulos y se suman; una figura cualquiera, como en el [Teorema 8.10](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-det-area), se aproxima con polígonos. Si dos figuras tienen áreas $S_1$ y $S_2$, las imágenes tienen $\lvert\det A\rvert S_1$ y $\lvert\det A\rvert S_2$, y el cociente es el mismo. $\blacksquare$

∎

Con la razón de áreas y la razón simple se demuestra un hecho clásico y se ve de golpe por qué importa.

**Corolario 10.9** (el baricentro se conserva). Una afín lleva el baricentro de un triángulo al baricentro del triángulo imagen, y las tres medianas a las tres medianas.

**Demostración · [Corolario 10.9](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-baricentro-afin).** Una mediana une un vértice con el punto medio del lado opuesto. Por el [Corolario 10.7](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-punto-medio), la imagen de ese punto medio es el punto medio del lado imagen; por la colinealidad, la imagen de la mediana es la recta que une el vértice imagen con ese punto medio, o sea, una mediana del triángulo imagen. El baricentro es el punto común de las tres medianas ([Teorema 1.28](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-baricentro)), y su imagen está en las tres medianas imagen: es el baricentro imagen. $\blacksquare$

∎

Para el triángulo de referencia, $G=(8/3,\,4/3)$ va a $\bigl(\tfrac83+\tfrac23+1,\ \tfrac83+1\bigr)=\bigl(\tfrac{13}3,\tfrac{11}3\bigr)$, que es justo el promedio de $A'$, $B'$ y $C'$. Las tres medianas parten el triángulo en **seis triángulos de la misma área**, $12/6=2$. Como la afín multiplica todas las áreas por $2$, los seis de la imagen siguen siendo iguales, de área $4$.

*Diagrama: **Las áreas cambian todas igual.** Izquierda: el triángulo de referencia con sus medianas, partido en seis triángulos de área $2$. Derecha: su imagen por la afín del ejemplo ($\det M=2$), con seis triángulos de área $4$. El triángulo entero pasa de $12$ a $24$. Lo único que se pierde es el valor; la proporción queda.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#10-diagrama-5))

Las afines con $\lvert\det A\rvert=1$ conservan **todas** las áreas, no solo sus razones (las rotaciones, las reflexiones y la cizalla del capítulo 8 están entre ellas). En la sección siguiente se verá dónde encajan.

## Subgrupos del grupo afín: de las isometrías a las semejanzas

$\operatorname{Af}(2)$ es el grupo grande. Dentro hay grupos más pequeños que conservan más cosas, porque piden más a la matriz $A$. Para decirlo hace falta la palabra de la geometría de la regla y el compás.

**Definición 10.10** (semejanza). Una **semejanza** (*similarity*) de razón $k>0$ es una transformación $f$ del plano con $\lVert f(P)-f(Q)\rVert=k\,\lVert P-Q\rVert$ para todo par de puntos. Con $k=1$ es una isometría ([Definición 9.1](https://aaramirez.github.io/mate-geometria/09-isometrias.html#c09-isometria)).

Las isometrías del plano son todas afines (el [capítulo 9](https://aaramirez.github.io/mate-geometria/09-isometrias.html) las clasifica), y toda semejanza es una isometría seguida de una homotecia, así que también es afín. ¿Qué dice eso de la matriz?

**Proposición 10.11** (la matriz de una semejanza). La transformación afín $f(\vec x)=A\vec x+\vec b$ es una semejanza de razón $k$ si y solo si $A^{\mathsf T}A=k^2I$, es decir, si $A=kQ$ con $Q$ ortogonal ($Q^{\mathsf T}Q=I$, $Q\in O(2)$). Es una isometría cuando $A\in O(2)$.

**Demostración · [Proposición 10.11](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-semejanza-matriz).** Como $f(P)-f(Q)=A(P-Q)$, ser semejanza de razón $k$ equivale a $\lVert A\vec v\rVert=k\lVert\vec v\rVert$ para todo $\vec v$. Si $A^{\mathsf T}A=k^2I$, entonces $\lVert A\vec v\rVert^2=\vec v^{\mathsf T}A^{\mathsf T}A\vec v=k^2\lVert\vec v\rVert^2$. Al revés, desarrollando $\lVert A(\vec u+\vec v)\rVert^2=k^2\lVert\vec u+\vec v\rVert^2$ y restando las igualdades de $\vec u$ y de $\vec v$ se obtiene $A\vec u\cdot A\vec v=k^2\,\vec u\cdot\vec v$. Con $\vec u,\vec v\in\{\vec e_1,\vec e_2\}$, eso dice que las columnas de $A$ son perpendiculares y de longitud $k$: $A^{\mathsf T}A=k^2I$. Entonces $Q=A/k$ tiene columnas ortonormales. $\blacksquare$

∎

Con esto salen los invariantes de las semejanzas: $A\vec u\cdot A\vec v=k^2\,\vec u\cdot\vec v$ y $\lVert A\vec u\rVert\lVert A\vec v\rVert=k^2\lVert\vec u\rVert\lVert\vec v\rVert$, y el cociente (el coseno del ángulo, [Proposición 3.11](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#c03-escalar-coseno)) no cambia. **Una semejanza conserva los ángulos y las razones entre longitudes; una isometría, además, las distancias.** Y como $\det A=\pm k^2$, multiplica las áreas por $k^2$.

Cada familia es un grupo: $(kQ)(k'Q')=kk'\,QQ'$ y $(kQ)^{-1}=k^{-1}Q^{\mathsf T}$ siguen de la misma forma. Resultan las inclusiones de la figura.

| Grupo | Condición sobre $A$ | $\det A$ | Ejemplos |
|---|---|---|---|
| $\operatorname{Af}(2)$ | $\det A\ne0$ | cualquiera $\ne0$ | cizalla, estirar solo en $x$ |
| $\operatorname{Sim}(2)$ semejanzas | $A=kQ$, $Q\in O(2)$ | $\pm k^2$ | homotecia, rotación con ampliación |
| $\operatorname{Is}(2)$ isometrías | $A\in O(2)$ | $\pm1$ | rotación $R_\theta$, reflexión $S_\alpha$, traslación |
| $\operatorname{Is}(2)^+$ isometrías directas | $A\in SO(2)$ | $1$ | rotación, traslación |

*Diagrama: **Grupos dentro de grupos.** Cada anillo es un subgrupo del siguiente: isometrías $\subset$ semejanzas $\subset$ afines $\subset$ proyectivas (el grupo $PGL(3,\mathbb R)$ del capítulo 11). A la derecha, lo que cada grupo deja quieto.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#10-diagrama-6))

No todo es una cadena. Las afines con $\lvert\det A\rvert=1$ (las **equiafines**) forman otro subgrupo que contiene a las isometrías pero no a las semejanzas: la homotecia de razón 2 amplía áreas, y la cizalla $\begin{pmatrix}1&1\\0&1\end{pmatrix}$ conserva áreas pero rompe ángulos, así que no es semejanza.

## Clasificación afín de las cónicas: todas las elipses son la misma

El capítulo 5 clasificó las cónicas con las isometrías: dos elipses se distinguen por sus semiejes $a$ y $b$. Con un grupo más grande hay menos clases, y la pregunta es cuántas.

**Teorema 10.12** (la elipse es la circunferencia afín). (a) La imagen de la circunferencia $x^2+y^2=1$ por una transformación afín es una elipse. (b) Toda elipse es la imagen de esa circunferencia por una transformación afín.

La idea de (b): los ejes de la elipse ya se encontraron en el capítulo 5; basta estirar la circunferencia $a$ veces en un eje y $b$ en el otro.

**Demostración · [Teorema 10.12](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-elipse).** *(b)* Por el [Teorema 5.4](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#c05-rotacion-teo) y la traslación de ejes (una isometría, que es afín), toda elipse queda $\frac{X^2}{a^2}+\frac{Y^2}{b^2}=1$ en ejes adecuados. Es la imagen de la circunferencia unidad por $(u,v)\mapsto(au,bv)$, que es afín con matriz $\operatorname{diag}(a,b)$. Componer las dos transformaciones da una afín.

*(a)* Sea $f(\vec u)=M\vec u+\vec b$. Un punto $\vec x$ está en la imagen exactamente cuando $M^{-1}(\vec x-\vec b)$ está en la circunferencia, es decir, cuando $(\vec x-\vec b)^{\mathsf T}N(\vec x-\vec b)=1$ con $N=(M^{-1})^{\mathsf T}M^{-1}$, simétrica. Es una ecuación de segundo grado con $A=N_{11}$, $B=2N_{12}$, $C=N_{22}$, y $B^2-4AC=-4\det N=-4/(\det M)^2<0$. Por la tabla del [Teorema 5.12](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#c05-clasificacion), un conjunto con $\delta<0$ es una elipse, un punto o el vacío; la imagen tiene infinitos puntos, luego es una elipse. $\blacksquare$

∎

Todas las elipses son afínmente iguales, incluida la circunferencia: lo que las separa (las excentricidades, los focos) depende de medir distancias. Y el área sale gratis: la circunferencia unidad tiene área $\pi$ y $f$ la multiplica por $\lvert\det M\rvert$, así que la elipse $\frac{x^2}{a^2}+\frac{y^2}{b^2}=1$ tiene área $\pi\cdot ab$, sin integrales.

*Diagrama: **La elipse como circunferencia estirada.** Arriba: la circunferencia unidad y la elipse de referencia $\frac{x^2}{25}+\frac{y^2}{9}=1$, imagen por $\operatorname{diag}(5,3)$; el área pasa de $\pi$ a $15\pi$. Abajo: la misma circunferencia por la matriz $\begin{pmatrix}3&1\\1&2\end{pmatrix}$, una elipse inclinada de área $5\pi$. Los dos diámetros perpendiculares de la circunferencia van a dos diámetros de la elipse que ya no son perpendiculares.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#10-diagrama-7))

> **Laboratorio interactivo: Una circunferencia sometida a transformaciones afines: mira que siempre sale una elipse y nunca una parábola**
>
> Mueve los dos puntos naranjas (las columnas de la matriz, adónde van $\vec e_1$ y $\vec e_2$) o escribe sus coordenadas. La circunferencia se convierte en una elipse, y la lectura da el área $\pi\lvert\det A\rvert$ y el discriminante $\delta$ de la elipse resultante, siempre negativo. Prueba a juntar las dos columnas: el último momento antes del aplastamiento deja una elipse muy alargada, no una parábola.
>
> Arrastra los dos puntos naranjas (adónde van e₁ y e₂) o escribe los cuatro números de la matriz. La circunferencia de radio 1 se transforma en una elipse centrada en el origen: sus dos diámetros perpendiculares van a dos diámetros que ya no lo son.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#10-lab-2

Pero entonces, ¿las parábolas y las hipérbolas?

**Teorema 10.13** (clasificación afín de las cónicas). Toda cónica no degenerada es imagen afín de exactamente una de estas tres: la circunferencia $x^2+y^2=1$ (elipse), la parábola $y=x^2$ o la hipérbola $x^2-y^2=1$. Dos cónicas no degeneradas son afínmente equivalentes si y solo si tienen el mismo tipo.

La idea: el capítulo 5 deja toda cónica en forma reducida con una isometría, y un cambio de escala la lleva al modelo. Que las tres no se confunden lo dice el signo de $\delta$.

**Demostración · [Teorema 10.13](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-clasificacion-afin).** *Existencia.* Por el [Teorema 5.12](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#c05-clasificacion) y los cambios de ejes, una cónica no degenerada se reduce, con una isometría, a $\frac{X^2}{a^2}+\frac{Y^2}{b^2}=1$, a $\frac{X^2}{a^2}-\frac{Y^2}{b^2}=\pm1$ o a $Y^2=2pX$. La escala $(x,y)=(X/a,Y/b)$ lleva las dos primeras a $x^2+y^2=1$ y $x^2-y^2=\pm1$ (el signo $-1$ se arregla intercambiando los ejes), y $(x,y)=(Y,\,2pX)$ lleva la tercera a $y=x^2$. Todo eso es afín.

*Unicidad.* Si se cambia de variables con $\vec x=M^{-1}(\vec x'-\vec b)$, la parte cuadrática de la ecuación pasa de la matriz $N$ a $(M^{-1})^{\mathsf T}NM^{-1}$, de determinante $\det N/(\det M)^2$. Como $\delta=-4\det N$, resulta $\delta'=\delta/(\det M)^2$: **el signo de $\delta$ no cambia** (tampoco que sea cero, ni que $\Delta$ sea o no cero). Elipse, parábola e hipérbola tienen $\delta<0$, $\delta=0$ y $\delta>0$, así que ninguna afín convierte una en otra. $\blacksquare$

∎

Así, los tres invariantes del capítulo 5 bajan de categoría: $A+C$ cambia con cualquier cambio de escala, $\delta$ cambia por $(\det M)^{-2}$, y solo sobreviven el signo de $\delta$ y el que $\Delta$ sea o no cero. Geométricamente se ven en el dibujo: la elipse es acotada, la parábola se escapa en una dirección y la hipérbola en dos (sus asíntotas).

*Diagrama: **Las tres clases afines.** Cada cónica de referencia del curso se lleva con un cambio de coordenadas afín a su modelo: la elipse $\frac{x^2}{25}+\frac{y^2}{9}=1$ a la circunferencia, la parábola $y^2=8x$ a $y=x^2$ y la hipérbola $\frac{x^2}{16}-\frac{y^2}{9}=1$ a $x^2-y^2=1$. El signo de $\delta$ las separa y nada afín las mezcla.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#10-diagrama-8))

## El grupo afín en dimensión tres

Todo lo anterior se repite en el espacio, con una dimensión más. Una **transformación afín del espacio** (*affine transformation of space*) es $f(\vec x)=A\vec x+\vec b$ con $A$ de $3\times3$ y $\det A\ne0$; el grupo es $\operatorname{Af}(3)$.

**Teorema 10.14** (el grupo afín del espacio). (a) Dados cuatro puntos no coplanares $P_0,\dots,P_3$ y otros cuatro $Q_0,\dots,Q_3$, hay una única afín con $f(P_i)=Q_i$. (b) Una afín del espacio conserva rectas, planos, el paralelismo (de rectas y de planos) y la razón simple. (c) Multiplica todos los volúmenes por $\lvert\det A\rvert$.

**Demostración · [Teorema 10.14](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-af3).** *(a)* Igual que en el plano: se llevan los vectores $P_i-P_0$ ($i=1,2,3$) a $Q_i-Q_0$, lo que fija $A=VU^{-1}$ con $U,V$ las matrices $3\times3$ de esas columnas (invertibles por no ser coplanares), y $\vec b=Q_0-AP_0$. *(b)* Un plano es $\{P+s\vec u+t\vec v\}$ y $f(P+s\vec u+t\vec v)=f(P)+s\,A\vec u+t\,A\vec v$, otro plano; el resto es como en el [Teorema 10.6](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-invariantes). *(c)* El volumen del paralelepípedo de aristas $\vec u,\vec v,\vec w$ es $\lvert[\vec u,\vec v,\vec w]\rvert=\lvert\det(\vec u\ \ \vec v\ \ \vec w)\rvert$ ([Definición 6.6](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#c06-mixto)), y las aristas imagen $A\vec u,A\vec v,A\vec w$ dan $\det A\cdot\det(\vec u\ \ \vec v\ \ \vec w)$, por la misma propiedad del determinante del producto, ahora de $3\times3$. $\blacksquare$

∎

Con las columnas $\vec e_1\mapsto(2,0,0)$, $\vec e_2\mapsto(1,1,0)$ y $\vec e_3\mapsto(0,1,1)$, $\det A=2$: el cubo unitario (volumen $1$) pasa a un paralelepípedo de volumen $2$, y el tetraedro $O\,\vec e_1\,\vec e_2\,\vec e_3$ (volumen $\tfrac16$) a uno de $\tfrac13$.

*Diagrama: **Una afín del espacio.** El cubo unitario y su imagen, un paralelepípedo, con el tetraedro de vértices $O$, $\vec e_1$, $\vec e_2$ y $\vec e_3$ y su imagen. Las aristas paralelas siguen paralelas y todos los volúmenes se duplican ($\det A=2$).* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#10-diagrama-9))

Como en el plano, la esfera es la imagen «redonda» y todo elipsoide es su imagen: $\frac{x^2}{a^2}+\frac{y^2}{b^2}+\frac{z^2}{c^2}=1$ es la esfera unidad bajo $\operatorname{diag}(a,b,c)$, de determinante $abc$, y su volumen es $\tfrac43\pi\cdot abc$, sin integrales. La lista completa de las cuádricas se ordena por esta vía en el [capítulo 11](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html). Las isometrías y semejanzas del espacio ($O(3)$ y $SO(3)$ en el [capítulo 9](https://aaramirez.github.io/mate-geometria/09-isometrias.html)) son subgrupos de $\operatorname{Af}(3)$ como en el plano.

## La idea de Klein (1872): una geometría es un grupo y sus invariantes

En 1872, Felix Klein, de 23 años, asumía una cátedra en la Universidad de Erlangen con un programa para ordenar las geometrías que habían ido apareciendo (la euclidiana, la afín, la proyectiva y otras). Su respuesta se conoce como **Programa de Erlangen** (*Erlangen Program*).

**Definición 10.15** (la idea de Klein). Una **geometría** es el estudio de las propiedades de las figuras que no cambian bajo un grupo $G$ de transformaciones: los **invariantes** de $G$. Dos figuras son *iguales* para esa geometría si una es imagen de la otra por una transformación de $G$.

Cada capítulo de esta parte ha sido una entrada de esa tabla. Las filas son propiedades y las columnas, grupos de menor a mayor (el último se estudia en el [capítulo 11](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html)):

| Propiedad | $\operatorname{Is}(2)$ | $\operatorname{Sim}(2)$ | $\operatorname{Af}(2)$ | $PGL(3,\mathbb R)$ |
|---|---|---|---|---|
| Distancia | sí | no | no | no |
| Ángulo | sí | sí | no | no |
| Razón entre longitudes cualesquiera | sí | sí | no | no |
| Área | sí | no (se multiplica por $k^2$) | no (por $\lvert\det A\rvert$) | no |
| Razón entre áreas | sí | sí | sí | no |
| Paralelismo | sí | sí | sí | no |
| Colinealidad | sí | sí | sí | sí |
| Razón simple | sí | sí | sí | no |
| Razón doble (*cross-ratio*, el invariante de cuatro puntos del [capítulo 11](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html)) | sí | sí | sí | sí |

Se lee por columnas: al ensanchar el grupo, la lista de invariantes se acorta, y a cambio hay menos figuras distintas. Con $\operatorname{Is}(2)$ dos triángulos son iguales si tienen los mismos tres lados; con $\operatorname{Sim}(2)$, si tienen los mismos ángulos; con $\operatorname{Af}(2)$ todos los triángulos son uno solo ([Teorema 10.4](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-tres-puntos)). Con $\operatorname{Af}(2)$ hay tres cónicas; con $PGL(3,\mathbb R)$ habrá una.

> **Laboratorio interactivo: La jerarquía de Klein: elige un grupo (isometrías, semejanzas o afín) y una propiedad (distancia, ángulo, paralelismo, razón de áreas), predice si se conserva y mira a la página comprobarlo**
>
> Elige un grupo y una propiedad y apuesta si se conserva (con «Apuesto: se conserva» o «Apuesto: no se conserva»): la página aplica una transformación al azar de ese grupo (con semilla visible) al triángulo de referencia y mide la propiedad antes y después. Cada resultado llena una casilla de la tabla de Klein.
>
> Elige un grupo y una propiedad y apuesta si se conserva. La página aplica al triángulo una transformación al azar de ese grupo y mide la propiedad antes y después. Cada resultado llena una casilla de la tabla de abajo, que es la tabla de Klein.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#10-lab-4

**La estadística.** Cuando se cambian las unidades de una variable (metros por centímetros) o se combinan varias con una matriz, los datos sufren una transformación afín. La distancia ordinaria entre dos observaciones cambia con esos cambios; la de Mahalanobis (*Mahalanobis distance*), que usa la matriz de covarianzas de los datos, no. Eso es la idea de Klein aplicada: el grupo de los cambios de medida elige la geometría que le conviene a los datos. Se desarrolla en [Análisis multivariante](https://aaramirez.github.io/mate-multivariante/temario.html).

> **En la práctica.** **Afines en la pantalla, en el mapa y en la IA.** En CSS (*Cascading Style Sheets*, hojas de estilo en cascada) y en SVG (*Scalable Vector Graphics*, gráficos vectoriales escalables), `matrix(a, b, c, d, e, f)` es exactamente una afín (los seis números de las dos secciones, parte lineal y traslación), y los motores de videojuegos y de interfaces la usan para mover, girar, escalar e inclinar cada elemento. En bibliotecas de visión por computador, enderezar o alinear una imagen es calcular la afín que lleva tres puntos de una imagen a sus tres correspondientes en otra, como en el [Teorema 10.4](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-tres-puntos). Para ampliar un conjunto de fotos de entrenamiento, los sistemas de aprendizaje automático (*machine learning*) aplican afines al azar. En cartografía, un mapa escaneado se georreferencia con un archivo de seis números (el *world file*) que es una afín de píxeles a coordenadas del terreno; y en imagen médica, se alinean dos tomografías del mismo paciente con una afín antes de compararlas.

### Práctica (en la terminal): Aplicar una afín al azar a un polígono con NumPy y mirar qué razones se conservan

Vas a aplicar una transformación afín al azar a un hexágono y a comparar, antes y después, las razones entre áreas de triángulos, las razones de longitudes sobre una recta y sobre rectas distintas, un ángulo, el paralelismo y un punto medio. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `geometria`: si ya hiciste la práctica del capítulo 3, entra a la carpeta y activa el entorno; si no, los comandos de abajo la crean.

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

1. Guarda este programa como `afin.py` dentro de `geometria`.

```
"""Una transformación afín al azar sobre un polígono: qué razones se conservan.

Uso: python afin.py
"""
import numpy as np

np.set_printoptions(precision=3, suppress=True)
rng = np.random.default_rng(4)

# Un hexágono con lados opuestos paralelos, un vértice por columna
P = np.array([[0, 4, 6, 4, 0, -2],
              [0, 0, 3, 6, 6, 3]], dtype=float)

# Una transformación afín al azar: x -> A x + b, con det A distinto de 0
while True:
    A = rng.uniform(-2, 2, (2, 2))
    if abs(np.linalg.det(A)) > 0.5:
        break
b = rng.uniform(-3, 3, (2, 1))
Q = A @ P + b  # la imagen de cada vértice

print("A =\n", A, "\nb =", b.ravel(), "\ndet A =", round(np.linalg.det(A), 3))

def area(p, q, r):
    """Área (sin signo) del triángulo pqr."""
    return 0.5 * abs((q[0] - p[0]) * (r[1] - p[1]) - (r[0] - p[0]) * (q[1] - p[1]))

def largo(p, q):
    return float(np.hypot(*(q - p)))

# 1. Áreas: los cuatro triángulos que salen del vértice 0
print("\nÁrea de cada triángulo (0, i, i+1):")
antes = [area(P[:, 0], P[:, i], P[:, i + 1]) for i in range(1, 5)]
despues = [area(Q[:, 0], Q[:, i], Q[:, i + 1]) for i in range(1, 5)]
for i, (a, d) in enumerate(zip(antes, despues), start=1):
    print(f"  triángulo {i}: antes {a:6.2f}   después {d:6.2f}   cociente {d / a:5.2f}")
print("  |det A| =", round(abs(np.linalg.det(A)), 2))
print("  razón del triángulo 2 al 1:", round(antes[1] / antes[0], 3), "->", round(despues[1] / despues[0], 3))

# 2. Razones de longitudes sobre una misma recta: cuatro puntos de la diagonal 0-3
t = np.array([0.0, 0.25, 0.5, 1.0])
R = P[:, [0]] + (P[:, [3]] - P[:, [0]]) * t  # cuatro puntos alineados, uno por columna
S = A @ R + b
print("\nSobre una misma recta (cuatro puntos alineados):")
for (i, j), (k, l) in [((0, 1), (1, 3)), ((0, 2), (2, 3))]:
    r0 = largo(R[:, i], R[:, j]) / largo(R[:, k], R[:, l])
    r1 = largo(S[:, i], S[:, j]) / largo(S[:, k], S[:, l])
    print(f"  longitud {i}{j} / longitud {k}{l}: antes {r0:.3f}   después {r1:.3f}")

def razon_simple(X, i, j, k):
    """(A,B;C) = (c - a)/(b - c), con las abscisas medidas sobre la recta desde el punto 0."""
    d = X[:, 3] - X[:, 0]
    s = lambda m: float((X[:, m] - X[:, 0]) @ d / (d @ d))
    return (s(k) - s(i)) / (s(j) - s(k))

print("  razón simple (A,B;C) con A=0, B=3, C=1:",
      round(razon_simple(R, 0, 3, 1), 3), "->", round(razon_simple(S, 0, 3, 1), 3))

# 3. Rectas distintas: longitudes y ángulos
print("\nSobre rectas distintas:")
print("  lado 01 / lado 12:", round(largo(P[:, 0], P[:, 1]) / largo(P[:, 1], P[:, 2]), 3),
      "->", round(largo(Q[:, 0], Q[:, 1]) / largo(Q[:, 1], Q[:, 2]), 3))

def angulo(X, i, j, k):
    u, v = X[:, i] - X[:, j], X[:, k] - X[:, j]
    return np.degrees(np.arccos(u @ v / (np.linalg.norm(u) * np.linalg.norm(v))))

print("  ángulo en el vértice 1:", round(angulo(P, 0, 1, 2), 1), "->", round(angulo(Q, 0, 1, 2), 1))

# 4. Paralelismo y punto medio: lados opuestos y centro del hexágono
def cruz(u, v):
    return u[0] * v[1] - u[1] * v[0]

print("\nLados opuestos 01 y 43 (producto cruzado 0 = paralelos):")
print("  antes:", round(cruz(P[:, 1] - P[:, 0], P[:, 3] - P[:, 4]), 6),
      "  después:", round(cruz(Q[:, 1] - Q[:, 0], Q[:, 3] - Q[:, 4]), 6))
centro = P.mean(axis=1, keepdims=True)
print("Imagen del centro:", (A @ centro + b).ravel(), "  punto medio de los vértices 0 y 3 de la imagen:",
      ((Q[:, 0] + Q[:, 3]) / 2))
```

2. Córrelo:

```
# Windows
python afin.py

# macOS y Linux
python3 afin.py
```

En esta máquina, la salida fue:

```
A =
 [[ 1.772  0.045]
 [ 1.905 -1.677]] 
b = [ 0.644 -0.741] 
det A = -3.058

Área de cada triángulo (0, i, i+1):
  triángulo 1: antes   6.00   después  18.35   cociente  3.06
  triángulo 2: antes  12.00   después  36.69   cociente  3.06
  triángulo 3: antes  12.00   después  36.69   cociente  3.06
  triángulo 4: antes   6.00   después  18.35   cociente  3.06
  |det A| = 3.06
  razón del triángulo 2 al 1: 2.0 -> 2.0

Sobre una misma recta (cuatro puntos alineados):
  longitud 01 / longitud 13: antes 0.333   después 0.333
  longitud 02 / longitud 23: antes 1.000   después 1.000
  razón simple (A,B;C) con A=0, B=3, C=1: 0.333 -> 0.333

Sobre rectas distintas:
  lado 01 / lado 12: 1.109 -> 2.684
  ángulo en el vértice 1: 123.7 -> 114.6

Lados opuestos 01 y 43 (producto cruzado 0 = paralelos):
  antes: 0.0   después: 0.0
Imagen del centro: [ 4.325 -1.961]   punto medio de los vértices 0 y 3 de la imagen: [ 4.325 -1.961]
```

**Qué observar:** el cociente entre el área de la imagen y la del triángulo original es el mismo número, $\lvert\det A\rvert\approx3{,}06$, así que la razón entre las áreas de dos triángulos no cambia ($2{,}0\to2{,}0$). Sobre la diagonal, las razones de longitudes ($\tfrac13$ y $1$) y la razón simple se conservan, el centro del hexágono sigue siendo el punto medio de la diagonal y los lados opuestos siguen paralelos. En cambio, el cociente entre las longitudes de dos lados que no están en la misma recta pasa de $1{,}109$ a $2{,}684$ y el ángulo del vértice 1 de $123{,}7^\circ$ a $114{,}6^\circ$. Cambia la semilla y comprueba que el cociente de áreas siempre es $\lvert\det A\rvert$.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Halla la transformación afín que lleva $A=(0,0)$, $B=(6,0)$ y $C=(2,4)$ a $A'=(3,-1)$, $B'=(3,2)$ y $C'=(-1,0)$. ¿Cuál es el área del triángulo imagen y se conserva la orientación?

**Pista.** $M=VU^{-1}$ con $U$ y $V$ las matrices de los lados desde el primer vértice, o resuelve directamente: $M(6,0)=B'-A'$ y $M(2,4)=C'-A'$, con $M$ la matriz.

**Solución.** $M(6,0)=(0,3)$ da la primera columna $(0,\tfrac12)$; $M(2,4)=(-4,1)$ da $2\cdot(0,\tfrac12)+4\vec c_2=(-4,1)$, luego $\vec c_2=(-1,0)$. Así $M=\begin{pmatrix}0&-1\\1/2&0\end{pmatrix}$, $\vec b=A'=(3,-1)$ y $f(x,y)=\bigl(3-y,\ \tfrac x2-1\bigr)$. $\det M=\tfrac12$: el área pasa de $12$ a $6$, y como $\det M>0$ la orientación se conserva.

**Ejercicio 10.2** ★☆☆. Sean $f(x,y)=(2x,\ y+1)$ y $g(x,y)=(x+y,\ y)$. Calcula $g\circ f$ y $f^{-1}$.

**Pista.** Usa $g\circ f(\vec x)=BA\vec x+(B\vec b+\vec c)$ y $f^{-1}(\vec y)=A^{-1}\vec y-A^{-1}\vec b$ del [Proposición 10.3](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-grupo-afin).

**Solución.** $g\circ f(x,y)=(2x+y+1,\ y+1)$ (parte lineal $\begin{pmatrix}2&1\\0&1\end{pmatrix}$, traslación $(1,1)$). $f^{-1}(x,y)=\bigl(\tfrac x2,\ y-1\bigr)$.

**Ejercicio 10.3** ★★☆. Sobre una recta con abscisas, $A$ está en $a=-1$ y $B$ en $b=5$. (a) Calcula $(A,B;C)$ para $C$ en $c=3$. (b) ¿En qué abscisa está $C$ si $(A,B;C)=\tfrac13$? (c) Explica por qué $(A,B;C)$ nunca vale $-1$.

**Pista.** En (b) despeja $c$ de $\frac{c-a}{b-c}=\lambda$. En (c) haz $\lambda=-1$.

**Solución.** (a) $\frac{3+1}{5-3}=2$. (b) $c=\frac{a+\lambda b}{1+\lambda}=\frac{-1+5/3}{4/3}=\tfrac12$. (c) $\frac{c-a}{b-c}=-1$ da $c-a=c-b$, es decir, $a=b$: imposible para dos puntos distintos. El valor $-1$ queda reservado al «punto del infinito» de la recta (se verá en el capítulo 11).

**Ejercicio 10.4** ★★☆. Una afín lleva un triángulo de área $12$ a otro de área $30$ y cambia la orientación. ¿Cuánto vale $\det A$? Una región de la figura original medía $4$: ¿cuánto mide su imagen?

**Pista.** El factor de área es $\lvert\det A\rvert$, y el signo de $\det A$ cuenta la orientación.

**Solución.** $\lvert\det A\rvert=30/12=\tfrac52$ y, al invertirse la orientación, $\det A=-\tfrac52$. La región de área $4$ pasa a $4\cdot\tfrac52=10$.

**Ejercicio 10.5** ★★☆. Decide cuáles son semejanzas y, si lo son, su razón $k$ y si invierten la orientación: (a) $(x,y)\mapsto(3x-4y+1,\ 4x+3y+2)$; (b) $(x,y)\mapsto(x+y,\ x-y)$; (c) $(x,y)\mapsto(2x,\ y/2)$.

**Pista.** Calcula $A^{\mathsf T}A$: es $k^2I$ solo si las columnas son perpendiculares y de la misma longitud.

**Solución.** (a) $A=\begin{pmatrix}3&-4\\4&3\end{pmatrix}$, $A^{\mathsf T}A=25I$: semejanza de razón $5$, $\det A=25>0$, conserva la orientación (es un giro de $\arccos\tfrac35\approx53{,}1^\circ$ seguido de una ampliación). (b) $A^{\mathsf T}A=2I$: semejanza de razón $\sqrt2$, $\det A=-2$, invierte la orientación. (c) $A^{\mathsf T}A=\operatorname{diag}(4,\tfrac14)$: no es semejanza. Su determinante es $1$, así que es equiafín: conserva las áreas pero no los ángulos.

**Ejercicio 10.6** ★★☆. Halla una afín que lleve la circunferencia $x^2+y^2=1$ a la elipse $\frac{(x-2)^2}{9}+\frac{(y+1)^2}{4}=1$ y calcula el área de la elipse con el [Teorema 10.8](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-areas).

**Pista.** La elipse es la de semiejes $3$ y $2$ centrada en $(2,-1)$: estira y después traslada.

**Solución.** $f(u,v)=(3u+2,\ 2v-1)$, con $A=\operatorname{diag}(3,2)$ y $\vec b=(2,-1)$. El área es $\pi\lvert\det A\rvert=6\pi$.

**Ejercicio 10.7** ★★☆. Clasifica y decide cuáles son afínmente equivalentes: (a) $xy=1$; (b) $x^2-4y^2=4$; (c) $y^2=x+1$; (d) $x^2+xy+y^2=3$. Para (b) da una afín que la lleve a $x^2-y^2=1$.

**Pista.** Usa $\delta=B^2-4AC$ del [Teorema 5.12](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#c05-clasificacion): su signo es un invariante afín.

**Solución.** (a) $\delta=1>0$, hipérbola. (b) $\delta=16>0$, hipérbola. (c) $\delta=0$, parábola. (d) $\delta=1-4=-3<0$ y es no vacía, elipse. Son equivalentes (a) y (b); (c) y (d) quedan solas. Para (b), $(X,Y)=(x/2,\ y)$ da $X^2-Y^2=1$.

**Ejercicio 10.8** ★★★. Calcula el volumen del elipsoide $\frac{x^2}{9}+\frac{y^2}{4}+z^2=1$ como imagen afín de la esfera unidad, de volumen $\tfrac43\pi$.

**Pista.** La afín $\operatorname{diag}(3,2,1)$ lleva la esfera al elipsoide. Usa el apartado (c) del [Teorema 10.14](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-af3).

**Solución.** $\det\operatorname{diag}(3,2,1)=6$, así que el volumen es $6\cdot\tfrac43\pi=8\pi$.

**Ejercicio 10.9** ★★☆. Demuestra que dos transformaciones afines que coinciden en tres puntos no alineados son iguales. ¿Vale lo mismo para dos lineales invertibles que coinciden en dos vectores?

**Pista.** Usa la unicidad del [Teorema 10.4](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-tres-puntos). Para las lineales, la matriz queda fijada por las imágenes de una base.

**Solución.** Si $f(P_i)=g(P_i)$ para tres puntos no alineados, $f$ y $g$ son dos afines que llevan $P_i$ al mismo $Q_i=f(P_i)$; por la unicidad, $f=g$. Para lineales vale igual si los dos vectores no son paralelos (forman una base), por el [Teorema 8.5](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-matriz); si son paralelos no basta: $\operatorname{diag}(1,1)$ y $\operatorname{diag}(1,2)$ coinciden en $\vec e_1$ y en $2\vec e_1$ y son distintas.

## Con la IA

### Prompt para la IA: Revisar mi demostración

```
Te paso mi argumento de por qué una transformación afín conserva la razón simple de tres puntos alineados (o el paralelismo, o el punto medio). No me des la demostración: dime en qué paso uso algo que todavía no justifiqué, si usé que la matriz es invertible donde hacía falta, y qué pasaría con una matriz de determinante $0$.
```

### Prompt para la IA: La tabla de Klein

```
Dame diez transformaciones del plano escritas como $\vec x\mapsto A\vec x+\vec b$ con matrices concretas, y para cada una dime a qué grupos pertenece (isometrías, semejanzas, afines) y qué propiedades conserva. Yo respondo primero; corrige mis errores con los cálculos de $A^{\mathsf T}A$ y de $\det A$.
```

## La idea clave

Lo afín conserva el paralelismo y las proporciones sobre una recta, pero no las distancias ni los ángulos. Una afín $\vec x\mapsto A\vec x+\vec b$ queda fijada por tres puntos, multiplica todas las áreas por $\lvert\det A\rvert$ (y así conserva sus razones), y con ella toda elipse es la circunferencia estirada. Según Klein, una geometría es un grupo y los invariantes de ese grupo: cuanto más grande el grupo, menos invariantes y menos figuras distintas.

## Pruébate

### Pruébate

- **¿Qué se necesita para que una función $\vec x\mapsto A\vec x+\vec b$ sea una transformación afín?**
  Respuesta: Que $\det A\ne0$; $\vec b$ puede ser cualquiera.
- **¿Cuántos puntos fijan una afín del plano y qué condición deben cumplir?**
  Respuesta: Tres, no alineados (y sus imágenes también).
- **Una afín lleva el punto medio de $\overline{PQ}$ a...**
  Respuesta: El punto medio de $\overline{f(P)f(Q)}$, porque conserva la razón simple.
- **Si $\det A=-3$, ¿qué pasa con las áreas y con la orientación?**
  Respuesta: Las áreas se multiplican por $3$ y la orientación se invierte.
- **¿Cuándo una afín es una semejanza?**
  Respuesta: Cuando $A^{\mathsf T}A=k^2I$, es decir, $A=kQ$ con $Q$ ortogonal.
- **¿Por qué todas las elipses son afínmente iguales pero una elipse y una hipérbola no?**
  Respuesta: Toda elipse es imagen de la circunferencia unidad, y el signo de $\delta=B^2-4AC$ no cambia con las afines.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las coordenadas baricéntricas y cómo las usa una tarjeta gráfica para pintar un triángulo?
   Pista: busca «barycentric coordinates triangle rasterization».
2. ¿Qué es la descomposición en valores singulares y qué dice sobre los semiejes de la elipse en que una matriz convierte la circunferencia?
   Pista: busca «singular value decomposition ellipse».
3. ¿Qué otras geometrías (la hiperbólica y la esférica) encajan en el Programa de Erlangen y con qué grupo de transformaciones?
   Pista: busca «Erlangen program hyperbolic geometry group».
4. ¿Por qué la distancia de Mahalanobis no cambia al cambiar de unidades las variables?
   Pista: busca «Mahalanobis distance affine invariance».
5. ¿Qué significa cada uno de los seis números del *world file* y cómo se invierte la afín para pasar de coordenadas a píxeles?
   Pista: busca «world file affine transformation georeferencing».

## Para saber más

### Para saber más

- [Affine transformation](https://en.wikipedia.org/wiki/Affine_transformation) · las propiedades de una afín y sus representaciones con matrices, en inglés
- [Affine geometry](https://en.wikipedia.org/wiki/Affine_geometry) · la geometría que estudia los invariantes del grupo afín, en inglés
- [Erlangen program](https://en.wikipedia.org/wiki/Erlangen_program) · la propuesta de Klein de 1872 y su historia, en inglés
- [Mahalanobis distance](https://en.wikipedia.org/wiki/Mahalanobis_distance) · la distancia que no cambia con las afines, en inglés
- [World file](https://en.wikipedia.org/wiki/World_file) · el archivo de seis números que georreferencia una imagen, en inglés
- [Geotransforms en GDAL (Geospatial Data Abstraction Library)](https://gdal.org/en/stable/tutorials/geotransforms_tut.html) · cómo una biblioteca de cartografía guarda la afín de píxeles a coordenadas, en inglés
- [transform en SVG](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform) · cómo una página web aplica matrix, rotate, scale y skewX, en inglés
