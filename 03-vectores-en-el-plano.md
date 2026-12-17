---
titulo: "Coordenadas y vectores en el plano"
curso: "Geometría"
posicion: "Capítulo 03 de 11"
url: https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Coordenadas y vectores en el plano

*Hasta aquí la geometría se hizo con regla y compás. Con coordenadas, cada punto son dos números, cada recta una ecuación y cada ángulo un cálculo. Los vectores y una sola operación, el producto escalar, dan los ángulos, las proyecciones, las distancias y los teoremas del coseno y de las alturas, que aquí se demuestran con cuentas en lugar de con construcciones.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Coordenadas, distancia entre dos puntos y coordenadas polares

Para decirle a alguien dónde está un punto hay dos maneras: «tres cuadras al este y dos al norte», o «a tres cuadras y media, en esta dirección». La primera usa dos ejes perpendiculares; la segunda, una distancia y un ángulo. Con un origen $O$ y una unidad de longitud, los dos ejes forman un **sistema de coordenadas ortogonales** (*Cartesian coordinate system*, por Descartes) y cada punto $P$ queda en correspondencia con un par $(x,y)$. Los puntos, las gráficas y los ejes se presentan en el [capítulo 1 de Funciones](https://aaramirez.github.io/mate-funciones/01-plano-y-graficas.html); aquí lo importante es que cada pregunta de geometría se vuelve una cuenta.

**Definición 3.1** (distancia entre dos puntos). La distancia entre $P_1=(x_1,y_1)$ y $P_2=(x_2,y_2)$ es

$$
P_1P_2=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}.
$$

El punto medio del segmento es $M=\bigl(\tfrac{x_1+x_2}{2},\tfrac{y_1+y_2}{2}\bigr)$.

La fórmula es el teorema de Pitágoras ([Teorema 1.22](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-pitagoras)) escrito en coordenadas: el segmento es la hipotenusa de un triángulo rectángulo cuyos catetos miden $\lvert x_2-x_1\rvert$ y $\lvert y_2-y_1\rvert$. Con el triángulo de referencia $A=(0,0)$, $B=(6,0)$, $C=(2,4)$ salen sus lados: $c=AB=6$, $b=CA=\sqrt{2^2+4^2}=2\sqrt5$ y $a=BC=\sqrt{4^2+4^2}=4\sqrt2$.

**Definición 3.2** (coordenadas polares). En **coordenadas polares** (*polar coordinates*) un punto $P\neq O$ se describe con $(r;\theta)$: $r>0$ es su distancia al origen y $\theta$ el ángulo, en radianes, que forma el semieje positivo de las $x$ con el segmento $OP$, medido en sentido contrario a las agujas del reloj. Se pasa de unas a otras con

$$
x=r\cos\theta,\quad y=r\operatorname{sen}\theta,\qquad r=\sqrt{x^2+y^2},\quad \tan\theta=\frac yx.
$$

*Diagrama: **Un punto, dos descripciones.** El punto $C=(2,4)$ está a $2$ a la derecha y $4$ arriba, o a $r=\sqrt{20}\approx4{,}47$ del origen con $\theta\approx1{,}107$ rad ($63{,}4^\circ$). El segmento $OC$ y el segmento $BC$ son hipotenusas de triángulos rectángulos, y Pitágoras da sus longitudes.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#03-diagrama-1))

Hay tres cuidados. Primero, $\tan\theta=y/x$ no basta: $(-1,1)$ y $(1,-1)$ dan el mismo cociente, pero el primero tiene $\theta=3\pi/4$ y el segundo $-\pi/4$; hay que mirar en qué cuadrante cae el punto (las bibliotecas de programación lo hacen con la función `atan2(y, x)`). Segundo, $\theta$ y $\theta+2\pi$ describen el mismo punto, y por eso hay que elegir un intervalo, como $[0,2\pi)$. Tercero, el origen no tiene ángulo. En polares, la circunferencia de centro $O$ y radio $2$ es simplemente $r=2$, y una semirrecta desde $O$ es $\theta=$ constante. La forma polar de los números complejos, $z=r(\cos\theta+i\operatorname{sen}\theta)$, es esta misma idea y se estudia en [Sistemas numéricos](https://aaramirez.github.io/mate-numeros/11-forma-polar.html); las cónicas escritas en polares están en el [capítulo 4](https://aaramirez.github.io/mate-geometria/04-conicas.html).

**Ejemplo 3.3** (un eco de radar). Un radar marca un objeto a $5$ km con un ángulo de $0{,}927$ rad ($53{,}1^\circ$) sobre el eje este. En cartesianas, $x=5\cos0{,}927=3$ y $y=5\operatorname{sen}0{,}927=4$: está a $3$ km al este y $4$ al norte, y se confirma con $\sqrt{3^2+4^2}=5$. Ojo con los rumbos (*bearings*) de navegación: se miden desde el norte y en el sentido de las agujas del reloj, no como en matemática.

## Vectores, base canónica, suma y producto por escalares

Un paso de «tres al este y dos al norte» da lo mismo se empiece donde se empiece: lo que importa es el desplazamiento. Eso es un vector.

**Definición 3.4** (vector). Un **vector** (*vector*) del plano es un par $\vec u=(u_1,u_2)$, que se dibuja como una flecha. El vector que lleva el punto $A$ al punto $B$ es $\overrightarrow{AB}=B-A$. Su **norma** (*norm*, su longitud) es $\lVert\vec u\rVert=\sqrt{u_1^2+u_2^2}$, de modo que $AB=\lVert\overrightarrow{AB}\rVert$. Se suman y se multiplican por un número (un **escalar**, *scalar*) componente a componente:

$$
\vec u+\vec v=(u_1+v_1,\,u_2+v_2),\qquad k\,\vec u=(ku_1,\,ku_2).
$$

Geométricamente, sumar es poner la cola de un vector en la punta del otro (o completar un paralelogramo), y multiplicar por $k$ estira la flecha $\lvert k\rvert$ veces y la invierte si $k<0$. Valen las reglas de siempre (conmutativa, asociativa, distributiva), porque se heredan de los números. Los vectores $\vec e_1=(1,0)$ y $\vec e_2=(0,1)$ forman la **base canónica** (*standard basis*), y todo vector se escribe de una sola manera como $\vec u=u_1\vec e_1+u_2\vec e_2$. Para obtener un vector de largo 1 en la dirección de $\vec u\neq\vec 0$ basta dividirlo entre su norma: $\vec u/\lVert\vec u\rVert$.

*Diagrama: **Sumar y descomponer.** A la izquierda, $\vec u=(3,1)$ y $\vec v=(1,2)$ con la cola de uno en la punta del otro; la diagonal del paralelogramo es $\vec u+\vec v=(4,3)$. A la derecha, $\vec w=(3,2)$ como $3\vec e_1+2\vec e_2$: tres pasos horizontales y dos verticales.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#03-diagrama-2))

En el triángulo de referencia, $\overrightarrow{AB}=(6,0)$, $\overrightarrow{BC}=(-4,4)$ y $\overrightarrow{AC}=(2,4)$, y se cumple $\overrightarrow{AB}+\overrightarrow{BC}=\overrightarrow{AC}$: ir de $A$ a $B$ y luego a $C$ es lo mismo que ir directo. Con vectores, una mediana se demuestra sin construcciones.

**Teorema 3.5** (las medianas concurren). Las tres medianas de un triángulo $ABC$ se cortan en el punto $G=\tfrac13(A+B+C)$, y $G$ está a dos tercios de cada vértice en el camino hacia el punto medio del lado opuesto.

**Demostración · [Teorema 3.5](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#c03-medianas).** Idea: se busca un punto que esté en las tres a la vez. El punto medio de $BC$ es $M_a=\tfrac12(B+C)$. El punto de la mediana $AM_a$ a dos tercios de $A$ es

$$
A+\tfrac23\bigl(M_a-A\bigr)=A+\tfrac23\Bigl(\tfrac{B+C}{2}-A\Bigr)=\tfrac13A+\tfrac13B+\tfrac13C.
$$

El resultado no cambia al intercambiar los papeles de $A$, $B$ y $C$, así que el mismo punto está a dos tercios de $B$ en su mediana y de $C$ en la suya. $\blacksquare$

∎

Para el triángulo de referencia, $G=\tfrac13\bigl((0,0)+(6,0)+(2,4)\bigr)=\bigl(\tfrac83,\tfrac43\bigr)$. La versión de Euclides está en el [capítulo 1](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html) ([Teorema 1.28](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-baricentro)).

## La recta: ecuaciones y posiciones relativas

¿Qué determina una recta? Un punto por el que pasa y una dirección. Eso es toda su ecuación.

**Definición 3.6** (ecuaciones de la recta). La recta que pasa por $P=(p_1,p_2)$ con **vector de dirección** $\vec d=(d_1,d_2)\neq\vec 0$ es el conjunto de puntos $X$ con

$$
X=P+t\,\vec d,\quad t\in\mathbb R\qquad(\text{ecuación vectorial}),
$$

es decir, $x=p_1+t\,d_1,\ y=p_2+t\,d_2$ (**ecuaciones paramétricas**, *parametric equations*). Eliminando $t$ queda la **ecuación cartesiana** $ax+by+c=0$, con $a=d_2$ y $b=-d_1$. El vector $\vec n=(a,b)$ es un **vector normal**, perpendicular a la recta. Si $d_1\neq0$, la **pendiente** (*slope*) es $m=d_2/d_1=-a/b$.

*Diagrama: **La recta $BC$ del triángulo, de cuatro maneras.** Pasa por $B=(6,0)$ con dirección $\vec d=(-1,1)$: llega a $C$ cuando $t=4$. Su ecuación cartesiana es $x+y-6=0$, con pendiente $-1$ y normal $\vec n=(1,1)$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#03-diagrama-3))

Para pasar de dos puntos $P$ y $Q$ a la recta basta tomar $\vec d=Q-P$; entonces $t=0$ da $P$, $t=1$ da $Q$, $t=\tfrac12$ da el punto medio, y los $t$ entre $0$ y $1$ recorren solo el segmento $\overline{PQ}$. Las rectas verticales $x=k$ no tienen pendiente (es el caso $b=0$) pero sí ecuación cartesiana; por eso esa forma es la más general.

**Proposición 3.7** (paralelas y perpendiculares). Dos rectas con direcciones $\vec d=(d_1,d_2)$ y $\vec e=(e_1,e_2)$ son paralelas si y solo si $d_1e_2-d_2e_1=0$ (mismas pendientes). Son perpendiculares si y solo si $\vec e$ es un múltiplo de $(-d_2,d_1)$, lo que, si ninguna es vertical, equivale a $m_1m_2=-1$.

Lo primero dice que $\vec e$ es múltiplo de $\vec d$. Lo segundo sale de que un giro de un cuarto de vuelta lleva el cateto horizontal $d_1$ a vertical y el vertical $d_2$ a horizontal: $(d_1,d_2)\mapsto(-d_2,d_1)$; las pendientes son $d_2/d_1$ y $-d_1/d_2$, cuyo producto es $-1$. En la sección siguiente el producto escalar lo dirá en una línea.

**Ejemplo 3.8** (las alturas del triángulo de referencia). Altura desde $A$: perpendicular a $BC$ (pendiente $-1$), así que tiene pendiente $1$ y pasa por el origen: $y=x$. Altura desde $B$: $AC$ tiene pendiente $2$, la altura tiene pendiente $-\tfrac12$ y pasa por $(6,0)$: $x+2y=6$. Altura desde $C$: $AB$ es horizontal, la altura es vertical: $x=2$. Con $y=x$ y $x+2y=6$ sale $x=y=2$, y ese punto $H=(2,2)$ cumple también $x=2$: las tres alturas pasan por $H$.

## El producto escalar, el ángulo entre vectores y el teorema del coseno

Pitágoras sirve para ángulos rectos. Para un ángulo cualquiera hace falta su generalización: el teorema del coseno (*law of cosines*). Lo demostraremos de dos maneras, la de Euclides y la de coordenadas, y de él saldrá el producto escalar.

**Teorema 3.9** (teorema del coseno). En un triángulo $ABC$ con lados $a=BC$, $b=CA$, $c=AB$,

$$
c^2=a^2+b^2-2ab\cos C.
$$

**Demostración · [Teorema 3.9](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#c03-coseno).** **Camino de Euclides.** La altura desde $A$ cae en la recta $BC$, en un punto $D$ con $CD=b\cos C$ (medido desde $C$ hacia $B$) y $AD=b\operatorname{sen}C$; entonces $DB=\lvert a-b\cos C\rvert$. Por Pitágoras en $ABD$, y como el cuadrado no distingue el signo,

$$
c^2=b^2\operatorname{sen}^2C+(a-b\cos C)^2=b^2(\operatorname{sen}^2C+\cos^2C)+a^2-2ab\cos C.
$$

Como $\operatorname{sen}^2C+\cos^2C=1$, queda el enunciado. Si $C$ es agudo y $B$ también, $D$ cae dentro del lado; si $C$ es obtuso, $D$ queda del otro lado de $C$ y $CD$ cambia de signo ($\cos C<0$); si $B$ es obtuso, $D$ cae más allá de $B$. En los tres dibujos el cálculo es el mismo.

**Camino de coordenadas.** Se pone $C$ en el origen y $B$ en el eje $x$, de modo que $B=(a,0)$ y $A=(b\cos C,\ b\operatorname{sen}C)$. Por la fórmula de la distancia, $c^2=(b\cos C-a)^2+(b\operatorname{sen}C)^2$, que es la misma expresión, y ahora sin ver casos. $\blacksquare$

∎

*Diagrama: **La altura demuestra el teorema.** En el triángulo de referencia visto desde $C$, la altura desde $A$ parte el lado $a=4\sqrt2$ en $CD=\sqrt2$ y $DB=3\sqrt2$, y mide $3\sqrt2$. Pitágoras en $ABD$ da $c^2=18+18=36$, que es $a^2+b^2-2ab\cos C=52-16$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#03-diagrama-4))

Si $C=90^\circ$, $\cos C=0$ y queda Pitágoras: el teorema del coseno es Pitágoras con un término de corrección que depende del ángulo. El laboratorio deja abrir el ángulo y ver cómo la corrección acorta o alarga $c^2$.

> **Laboratorio interactivo: El teorema del coseno: abre el ángulo C de 0° a 180° y mira cómo el término −2ab·cos C corrige a Pitágoras, que es el caso de 90°**
>
> Arrastra el vértice $A$ o mueve los deslizadores de $C$, $a$ y $b$. El triángulo gris punteado es el de ángulo recto con los mismos $a$ y $b$. Debajo, tres barras comparan $a^2+b^2$, el término $-2ab\cos C$ (verde si resta, naranja si suma) y $c^2$. La lectura calcula $c$ con la fórmula y lo mide con las coordenadas. Los botones colocan el triángulo de referencia, $C=90^\circ$, $40^\circ$ y $140^\circ$.
>
> Arrastra el vértice A (punto naranja) o usa los deslizadores. El triángulo gris punteado es el de ángulo recto con los mismos a y b: su hipotenusa vale √(a² + b²). Fíjate en cuándo la barra verde acorta a c² y cuándo la naranja lo alarga.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#03-lab-3

Ahora el producto escalar. Aplica el teorema del coseno al triángulo que forman dos vectores $\vec u$ y $\vec v$ con la cola en el mismo punto: sus lados miden $\lVert\vec u\rVert$, $\lVert\vec v\rVert$ y $\lVert\vec u-\vec v\rVert$, y el ángulo entre ellos es $\theta$.

**Definición 3.10** (producto escalar). El **producto escalar** (*dot product*) de $\vec u=(u_1,u_2)$ y $\vec v=(v_1,v_2)$ es el número

$$
\vec u\cdot\vec v=u_1v_1+u_2v_2.
$$

**Proposición 3.11** (el producto escalar y el ángulo). Si $\theta$ es el ángulo entre $\vec u$ y $\vec v$, entonces $\vec u\cdot\vec v=\lVert\vec u\rVert\,\lVert\vec v\rVert\cos\theta$.

**Demostración · [Proposición 3.11](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#c03-escalar-coseno).** Por el teorema del coseno, $\lVert\vec u-\vec v\rVert^2=\lVert\vec u\rVert^2+\lVert\vec v\rVert^2-2\lVert\vec u\rVert\lVert\vec v\rVert\cos\theta$. Por otra parte, en coordenadas,

$$
\lVert\vec u-\vec v\rVert^2=(u_1-v_1)^2+(u_2-v_2)^2=\lVert\vec u\rVert^2+\lVert\vec v\rVert^2-2(u_1v_1+u_2v_2).
$$

Igualando las dos expresiones y cancelando, $u_1v_1+u_2v_2=\lVert\vec u\rVert\lVert\vec v\rVert\cos\theta$. $\blacksquare$

∎

Una misma cantidad se calcula con coordenadas (sin ángulos) o con longitudes y ángulo (sin coordenadas). De ahí salen las propiedades. Es simétrico, lineal en cada factor y $\vec u\cdot\vec u=\lVert\vec u\rVert^2$. El **ángulo entre dos vectores** no nulos es $\cos\theta=\dfrac{\vec u\cdot\vec v}{\lVert\vec u\rVert\,\lVert\vec v\rVert}$. Como $\lvert\cos\theta\rvert\le1$, se cumple la **desigualdad de Cauchy–Schwarz** (*Cauchy–Schwarz inequality*), $\lvert\vec u\cdot\vec v\rvert\le\lVert\vec u\rVert\lVert\vec v\rVert$. Y dos vectores no nulos son perpendiculares si y solo si $\vec u\cdot\vec v=0$: en particular $(d_1,d_2)\cdot(-d_2,d_1)=0$, que es la perpendicularidad de la sección anterior.

*Diagrama: **El signo del producto escalar.** Con $\vec u=(3,1)$ fijo: con $\vec v=(1,2)$ el ángulo es de $45^\circ$ y $\vec u\cdot\vec v=5>0$; con $\vec v=(-1,3)$ es recto y vale $0$; con $\vec v=(-2,2)$ el ángulo es de unos $116{,}6^\circ$ y vale $-4<0$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#03-diagrama-5))

**Ejemplo 3.12** (los ángulos del triángulo de referencia). En $A$: $\overrightarrow{AB}\cdot\overrightarrow{AC}=6\cdot2+0\cdot4=12$, con normas $6$ y $2\sqrt5$, así que $\cos A=\tfrac{12}{12\sqrt5}=\tfrac1{\sqrt5}$ y $A\approx1{,}107$ rad ($63{,}4^\circ$). En $B$: $\overrightarrow{BA}\cdot\overrightarrow{BC}=24$, con normas $6$ y $4\sqrt2$, luego $\cos B=\tfrac1{\sqrt2}$ y $B=\tfrac\pi4$. En $C$: $\overrightarrow{CA}\cdot\overrightarrow{CB}=8$, con normas $2\sqrt5$ y $4\sqrt2$, luego $\cos C=\tfrac1{\sqrt{10}}$ y $C\approx1{,}249$ rad ($71{,}6^\circ$). Suman $63{,}4+45+71{,}6=180^\circ$, como debe ser.

Con el producto escalar, la concurrencia de las alturas ([Teorema 1.20](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-ortocentro)) se demuestra en tres líneas.

**Teorema 3.13** (las alturas concurren). Las tres alturas de un triángulo se cortan en un punto, el **ortocentro** $H$.

**Demostración · [Teorema 3.13](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#c03-alturas).** Idea: dos alturas siempre se cortan; hay que ver que la tercera pasa por ese punto. Sea $H$ el corte de las alturas desde $A$ y desde $B$, y escribamos $\vec a=A-H$, $\vec b=B-H$, $\vec c=C-H$. Que $H$ esté en la altura desde $A$ significa $\vec a\cdot(\vec c-\vec b)=0$, es decir, $\vec a\cdot\vec c=\vec a\cdot\vec b$. Que esté en la altura desde $B$ significa $\vec b\cdot(\vec c-\vec a)=0$, es decir, $\vec b\cdot\vec c=\vec a\cdot\vec b$. Entonces $\vec c\cdot\vec a=\vec c\cdot\vec b$, o sea $\vec c\cdot(\vec a-\vec b)=0$: $(H-C)\perp(B-A)$, y $H$ está también en la altura desde $C$. $\blacksquare$

∎

En el triángulo de referencia, con $H=(2,2)$: $(H-A)\cdot(C-B)=(2,2)\cdot(-4,4)=0$, $(H-B)\cdot(C-A)=(-4,2)\cdot(2,4)=0$ y $(H-C)\cdot(B-A)=(0,-2)\cdot(6,0)=0$.

*Diagrama: **Dos concurrencias, dos cálculos.** A la izquierda, las alturas del triángulo de referencia, con sus pies en $(3,3)$, $(1{,}2;\ 2{,}4)$ y $(2,0)$, que se cortan en $H=(2,2)$. A la derecha, las medianas, hacia los puntos medios $(4,2)$, $(1,2)$ y $(3,0)$, que se cortan en $G=(\tfrac83,\tfrac43)$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#03-diagrama-6))

## Proyección ortogonal y descomposición de un vector

Si la luz del sol cae perpendicular a una recta, la sombra de una barra sobre ella es su proyección. Interesa saber cuánto de un vector $\vec u$ va «en la dirección» de otro $\vec v$ y cuánto va de lado.

**Definición 3.14** (proyección ortogonal). La **proyección ortogonal** (*orthogonal projection*) de $\vec u$ sobre $\vec v\neq\vec0$ es

$$
\operatorname{proy}_{\vec v}\vec u=\frac{\vec u\cdot\vec v}{\vec v\cdot\vec v}\,\vec v.
$$

El número $\dfrac{\vec u\cdot\vec v}{\lVert\vec v\rVert}$ es la **componente escalar** (*scalar component*): la longitud con signo de la sombra.

**Proposición 3.15** (descomposición en la dirección de otro vector). Todo vector $\vec u$ se escribe, de una sola manera, como $\vec u=\vec p+\vec o$ con $\vec p$ paralelo a $\vec v$ y $\vec o$ perpendicular a $\vec v$; además, $\vec p=\operatorname{proy}_{\vec v}\vec u$ y $\lVert\vec u\rVert^2=\lVert\vec p\rVert^2+\lVert\vec o\rVert^2$.

**Demostración · [Proposición 3.15](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#c03-descomposicion).** Idea: pedir que $\vec u-\lambda\vec v$ sea perpendicular a $\vec v$ y despejar $\lambda$. Imponer $(\vec u-\lambda\vec v)\cdot\vec v=0$ da $\vec u\cdot\vec v=\lambda\,\vec v\cdot\vec v$, y hay un solo $\lambda=\tfrac{\vec u\cdot\vec v}{\vec v\cdot\vec v}$. Con $\vec p=\lambda\vec v$ y $\vec o=\vec u-\vec p$ se tiene la descomposición. Como $\vec p\cdot\vec o=0$, al desarrollar $\lVert\vec p+\vec o\rVert^2$ el término cruzado desaparece y queda Pitágoras. $\blacksquare$

∎

Dos consecuencias: $\lVert\operatorname{proy}_{\vec v}\vec u\rVert=\lVert\vec u\rVert\lvert\cos\theta\rvert$, y la proyección apunta contra $\vec v$ si el ángulo es obtuso. Si $\vec v$ ya tiene norma 1, la proyección es $(\vec u\cdot\vec v)\,\vec v$.

**Ejemplo 3.16** (el pie de la altura desde B). Se proyecta $\vec u=\overrightarrow{AB}=(6,0)$ sobre $\vec v=\overrightarrow{AC}=(2,4)$. Como $\vec u\cdot\vec v=12$ y $\vec v\cdot\vec v=20$, $\operatorname{proy}=\tfrac{12}{20}(2,4)=(1{,}2;\ 2{,}4)$ y la componente ortogonal es $\vec o=(6,0)-(1{,}2;\ 2{,}4)=(4{,}8;\ -2{,}4)$. Se comprueba $\vec o\cdot\vec v=9{,}6-9{,}6=0$. El punto $(1{,}2;\ 2{,}4)$ es el pie de la altura desde $B$ sobre $AC$, y $\lVert\vec o\rVert=12/\sqrt5\approx5{,}37$ es esa altura.

*Diagrama: **Proyección de $\overrightarrow{AB}$ sobre $\overrightarrow{AC}$.** El vector verde es la sombra de $\overrightarrow{AB}$ en la dirección de $AC$, y el segmento punteado, perpendicular a $AC$, es lo que sobra. Su punta, $(1{,}2;\ 2{,}4)$, es el pie de la altura desde $B$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#03-diagrama-7))

> **Laboratorio interactivo: Proyección: arrastra dos vectores y mira la proyección de uno sobre el otro y su componente ortogonal, con el producto escalar al lado**
>
> Arrastra la punta de $\vec u$ (azul) o la de $\vec v$ (rosa), o usa los deslizadores. El vector verde es la proyección de $\vec u$ sobre $\vec v$ y el segmento gris punteado es la componente ortogonal. La lectura da $\vec u\cdot\vec v$ con las dos fórmulas, el ángulo, la proyección, y comprueba $\vec o\cdot\vec v=0$ y Pitágoras. Los botones colocan casos típicos: perpendiculares, paralelos y obtuso.
>
> Arrastra la punta de u o la de v (los puntos naranja), o usa los deslizadores. Prueba que u y v formen un ángulo recto: la proyección desaparece. Con un ángulo obtuso, la proyección apunta al lado contrario de v.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#03-lab-1

## Distancia de un punto a una recta y la forma normal

La distancia de un punto a una recta es la del camino más corto, y ese camino es perpendicular a la recta: cualquier otro punto $R$ de la recta forma con el pie $F$ y con $P$ un triángulo rectángulo con hipotenusa $PR$, mayor que el cateto $PF$.

**Teorema 3.17** (distancia de un punto a una recta). La distancia del punto $P=(x_0,y_0)$ a la recta $r:\ ax+by+c=0$ es

$$
d(P,r)=\frac{\lvert ax_0+by_0+c\rvert}{\sqrt{a^2+b^2}}.
$$

**Demostración · [Teorema 3.17](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#c03-dist-recta).** Idea: la distancia es la longitud de la proyección de un segmento $QP$, con $Q$ en la recta, sobre la normal. Sea $Q=(q_1,q_2)$ un punto de $r$, de modo que $aq_1+bq_2=-c$. El vector $\vec n=(a,b)$ es perpendicular a $r$, y la distancia es la longitud de la proyección de $\overrightarrow{QP}$ sobre $\vec n$:

$$
d=\frac{\lvert\overrightarrow{QP}\cdot\vec n\rvert}{\lVert\vec n\rVert}=\frac{\lvert a(x_0-q_1)+b(y_0-q_2)\rvert}{\sqrt{a^2+b^2}}=\frac{\lvert ax_0+by_0+c\rvert}{\sqrt{a^2+b^2}}.\ \blacksquare
$$

∎

Si se divide la ecuación entre $\sqrt{a^2+b^2}$, queda la **forma normal** (*Hesse normal form*), donde $\vec n$ tiene norma $1$ y el denominador desaparece: evaluar $P$ en ella da directamente la distancia, y con signo (positivo de un lado de la recta, negativo del otro). Con dos rectas paralelas $ax+by+c_1=0$ y $ax+by+c_2=0$, la distancia entre ellas es $\lvert c_1-c_2\rvert/\sqrt{a^2+b^2}$.

**Ejemplo 3.18** (dos alturas del triángulo de referencia). La distancia de $A=(0,0)$ a la recta $BC:\ x+y-6=0$ es $\tfrac{\lvert-6\rvert}{\sqrt2}=3\sqrt2\approx4{,}24$, con pie en $(3,3)$. La de $B$ a $AC:\ 2x-y=0$ es $\tfrac{\lvert12\rvert}{\sqrt5}\approx5{,}37$, como en el ejemplo de la proyección. Con la base y la altura, el área es $\tfrac12\cdot AC\cdot\tfrac{12}{\sqrt5}=\tfrac12\cdot2\sqrt5\cdot\tfrac{12}{\sqrt5}=12$.

*Diagrama: **Los pasos de la forma normal con $A$ y la recta $BC$.** Escribir la ecuación y su normal, calcular $\lVert\vec n\rVert$, evaluar en el punto, dividir el valor absoluto entre la norma y, si se quiere, hallar el pie $F=P-\tfrac{f}{\lVert\vec n\rVert^2}\vec n$. El signo del valor evaluado dice de qué lado de la recta está el punto.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#03-diagrama-8))

> **Laboratorio interactivo: Distancia de un punto a una recta: mueve el punto y la recta, y la calculadora muestra los pasos de la forma normal hasta |ax₀ + by₀ + c|/√(a² + b²)**
>
> Arrastra el punto naranja o la recta, o cambia $a$, $b$, $c$, $x_0$ e $y_0$ con los deslizadores. El segmento rosa es la perpendicular, que termina en el pie $F$ (verde). Debajo, la calculadora escribe los cinco pasos con tus números: la ecuación y su normal, $\lVert\vec n\rVert$, el valor de $ax_0+by_0+c$ con su signo, la división y la comprobación con el pie. Los botones cargan los casos del triángulo.
>
> Arrastra el punto naranja, o arrastra la recta misma para desplazarla en paralelo. Los deslizadores cambian a, b y c. La calculadora de abajo repite, con tus números, los pasos de la forma normal.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#03-lab-4

### Práctica (en la terminal): Cien puntos y una recta: dos fórmulas para la misma distancia

Vas a calcular con NumPy (la biblioteca de Python para cálculo numérico con arreglos de números) la distancia de cien puntos al azar a la recta $3x+4y-12=0$ de dos maneras, con la forma normal y con la proyección ortogonal, a ver qué pasa si no se normaliza el vector normal, y a dibujarlos con matplotlib. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso comparten una carpeta, `geometria`: esta es la primera que la crea; en las siguientes, si ya la tienes, solo entra a ella y activa el entorno.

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

1. Guarda este programa como `distancias.py` dentro de `geometria`.

```
"""Distancia de cien puntos a una recta: forma normal frente a proyección.

Uso: python distancias.py
"""
import numpy as np
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
import sympy as sp

rng = np.random.default_rng(3)          # semilla fija: sale lo mismo cada vez
P = rng.uniform(-8, 8, size=(100, 2))   # cien puntos al azar, una fila por punto

# La recta 3x + 4y - 12 = 0: normal n = (3, 4), término independiente c = -12
n = np.array([3.0, 4.0])
c = -12.0
Q = np.array([4.0, 0.0])                # un punto de la recta: 3*4 + 4*0 - 12 = 0

# 1. Forma normal: |n . P + c| / ||n||
d_normal = np.abs(P @ n + c) / np.linalg.norm(n)

# 2. Proyección: longitud de la proyección de (P - Q) sobre la normal UNITARIA
u = n / np.linalg.norm(n)
d_proy = np.abs((P - Q) @ u)

print("maxima diferencia entre las dos:", f"{np.abs(d_normal - d_proy).max():.1e}")
print("distancia minima y maxima:      ", d_normal.min().round(3), d_normal.max().round(3))

# 3. Si se olvida normalizar la normal, todo sale multiplicado por ||n|| = 5
d_mal = np.abs((P - Q) @ n)
print("cociente sin normalizar / correcta:", np.unique((d_mal / d_normal).round(6)))

# 4. Con signo: el signo de la forma normal dice de qué lado está cada punto
firmada = (P @ n + c) / np.linalg.norm(n)
print("a un lado:", int((firmada > 0).sum()), " al otro:", int((firmada < 0).sum()))

# 5. SymPy: la fórmula general, sin números
a, b, c0, x0, y0 = sp.symbols("a b c x0 y0", real=True)
t = sp.symbols("t", real=True)
pie = (x0 - t * a, y0 - t * b)              # pie de la perpendicular: P - t n
t_sol = sp.solve(a * pie[0] + b * pie[1] + c0, t)[0]
dist2 = sp.simplify(((x0 - pie[0]) ** 2 + (y0 - pie[1]) ** 2).subs(t, t_sol))
print("d^2 =", dist2)

# 6. El dibujo
fig, ax = plt.subplots(figsize=(6, 6))
ax.scatter(P[firmada > 0, 0], P[firmada > 0, 1], s=18, label="n·P + c > 0")
ax.scatter(P[firmada < 0, 0], P[firmada < 0, 1], s=18, label="n·P + c < 0")
xs = np.array([-8, 8])
ax.plot(xs, (12 - 3 * xs) / 4, "k-", label="3x + 4y − 12 = 0")
ax.set_aspect("equal")
ax.set_xlim(-8, 8)
ax.set_ylim(-8, 8)
ax.legend()
fig.savefig("distancias.png", dpi=100)
print("dibujo guardado en distancias.png")
```

2. Córrelo:

```
# Windows
python distancias.py

# macOS y Linux
python3 distancias.py
```

En esta máquina, la salida fue:

```
maxima diferencia entre las dos: 1.8e-15
distancia minima y maxima:       0.161 12.692
cociente sin normalizar / correcta: [5.]
a un lado: 32  al otro: 68
d^2 = (a*x0 + b*y0 + c)**2/(a**2 + b**2)
dibujo guardado en distancias.png
```

3. Abre `distancias.png` con cualquier visor de imágenes.

**Qué observar:** las dos fórmulas dan la misma distancia para los cien puntos; la diferencia, del orden de $10^{-15}$, es solo error de redondeo. Si la normal no se normaliza, todas las distancias salen exactamente $5$ veces mayores, que es $\lVert\vec n\rVert$: proyectar sobre un vector mide la sombra en unidades de ese vector, y por eso el denominador $\sqrt{a^2+b^2}$ o la normal de norma 1 son necesarios. SymPy encuentra la fórmula general: $d^2=\tfrac{(ax_0+by_0+c)^2}{a^2+b^2}$. En el dibujo, el signo de la forma normal separa los puntos en los dos lados de la recta, 32 de un lado y 68 del otro.

## Semiplanos: regiones definidas por desigualdades lineales

Una recta parte el plano en dos mitades. La ecuación $ax+by+c=0$ dice dónde está la recta; la desigualdad dice de qué lado.

**Definición 3.19** (semiplano). Un **semiplano** (*half-plane*) es el conjunto de los puntos que cumplen $ax+by+c\ge0$ (cerrado, con la recta frontera) o $ax+by+c>0$ (abierto), con $(a,b)\neq(0,0)$.

**Proposición 3.20** (el signo dice el lado). El valor $f(P)=ax_0+by_0+c$ tiene el signo de la distancia con signo de $P$ a la recta: $f>0$ en el lado hacia el que apunta $\vec n=(a,b)$, $f<0$ en el contrario y $f=0$ sobre la recta.

**Demostración · [Proposición 3.20](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#c03-signo).** Sea $Q=(q_1,q_2)$ un punto de la recta, con $aq_1+bq_2=-c$. Entonces $f(P)=a(x_0-q_1)+b(y_0-q_2)=\vec n\cdot\overrightarrow{QP}$. Ese producto escalar es $\lVert\vec n\rVert$ por la componente escalar de $\overrightarrow{QP}$ sobre $\vec n$, que es positiva si $P$ está del lado hacia el que apunta $\vec n$, negativa del lado contrario y cero si $\overrightarrow{QP}$ es perpendicular a $\vec n$, es decir, si $P$ está en la recta. En valor absoluto, esa componente es la distancia de $P$ a la recta (el teorema anterior), así que $f(P)/\lVert\vec n\rVert$ es la distancia con signo. $\blacksquare$

∎

Es la forma normal de la sección anterior: $f(P)/\lVert\vec n\rVert$ es la distancia con signo. En la práctica, para saber qué lado es, se prueba un punto cómodo, casi siempre el origen: en $x+y-6\ge0$ el origen da $-6<0$, así que el semiplano es el lado que **no** contiene a $O$. Un sistema de varias desigualdades pide los puntos que cumplen todas, que es la **intersección** de los semiplanos. La intersección de semiplanos siempre es **convexa** (*convex*: el segmento entre dos puntos de la región queda dentro), y se ve así: si $f(P)\ge0$ y $f(Q)\ge0$, un punto del segmento es $(1-t)P+tQ$ con $0\le t\le1$, y como $f$ conserva las combinaciones de ese tipo, $f\bigl((1-t)P+tQ\bigr)=(1-t)f(P)+t\,f(Q)\ge0$.

**Ejemplo 3.21** (el triángulo como sistema de desigualdades). El interior del triángulo de referencia (con sus lados) es la solución de

$$
y\ge0,\qquad 2x-y\ge0,\qquad 6-x-y\ge0.
$$

La primera deja el lado de $AB$ donde está $C$; la segunda, el lado de $AC$ donde está $B$; la tercera, el de $BC$ donde está $A$. El punto $(2,1)$ da $1,\ 3,\ 3$: cumple las tres y está dentro. El punto $(5,3)$ da $3,\ 7,\ -2$: falla la tercera y está fuera. Los vértices de la región son las soluciones de las rectas tomadas de dos en dos.

*Diagrama: **Tres semiplanos, un triángulo.** Las flechas verdes señalan el lado permitido de cada recta: $y\ge0$, $2x-y\ge0$ y $x+y\le6$. La región sombreada es el triángulo $ABC$. A la derecha, la prueba de los puntos $P=(2,1)$ (cumple las tres) y $Q=(5,3)$ (falla una).* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#03-diagrama-9))

> **Laboratorio interactivo: Desigualdades lineales: escribe varias y mira la región que definen colorearse**
>
> Cada fila es una desigualdad $ax+by+c\ge0$ (o $\le0$): activa la fila, cambia los números y el sentido. Se colorea la región donde se cumplen todas las activas, y una flecha verde por recta señala el lado permitido. La lectura da los vértices y el área si la región es acotada, y avisa si queda vacía o sin límite. Arrastra el punto naranja para probar si cumple cada una. Los botones cargan el triángulo $ABC$, una banda, un cuadrilátero y un sistema sin solución.
>
> Cada fila es una desigualdad a·x + b·y + c ≥ 0 (o ≤ 0). Activa, apaga y cambia los números: la región que cumple todas se colorea. Arrastra el punto naranja para probar si cumple cada desigualdad. Las flechas verdes señalan el lado permitido de cada recta.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#03-lab-2

> **En la práctica.** **Dónde vive todo esto.** Los motores de videojuegos y de gráficos por computador calculan la luz con un producto escalar: la intensidad de una superficie depende de $\vec n\cdot\vec l$, con $\vec n$ la normal y $\vec l$ la dirección de la luz, y el signo de ese producto decide qué caras no se dibujan por estar de espaldas a la cámara. Las colisiones usan la distancia de un punto a un plano y la proyección para saber de qué lado está algo. En el diseño asistido por computador (CAD, *computer-aided design*) y en la impresión 3D, cada corte y cada cara tienen su recta o plano con una normal. En robótica y visión por computador, los sensores dan distancias y ángulos, o sea coordenadas polares, y se convierten a cartesianas con $x=r\cos\theta$, $y=r\operatorname{sen}\theta$. En cartografía y navegación, la distancia entre puntos y la proyección sobre una dirección (por ejemplo, el rumbo) son el cálculo diario.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Calcula la distancia entre $P=(-1,3)$ y $Q=(5,-5)$ y su punto medio.

**Pista.** Resta las coordenadas, eleva al cuadrado y suma; el punto medio promedia cada coordenada.

**Solución.** $PQ=\sqrt{6^2+(-8)^2}=\sqrt{100}=10$ y $M=\bigl(\tfrac{-1+5}{2},\tfrac{3-5}{2}\bigr)=(2,-1)$.

**Ejercicio 3.2** ★☆☆. Pasa $(-3,3)$ a polares y $(4;\ \pi/3)$ a cartesianas.

**Pista.** Para el primero, $\tan\theta=-1$ tiene dos soluciones entre $0$ y $2\pi$: elige la que corresponde al cuadrante.

**Solución.** $r=\sqrt{18}=3\sqrt2$, y $(-3,3)$ está en el segundo cuadrante: $\theta=3\pi/4$. Luego $(3\sqrt2;\ 3\pi/4)$. El segundo: $x=4\cos\tfrac\pi3=2$ y $y=4\operatorname{sen}\tfrac\pi3=2\sqrt3$.

**Ejercicio 3.3** ★☆☆. Halla las ecuaciones vectorial, paramétricas y cartesiana de la recta por $P=(1,2)$ y $Q=(4,-1)$, y su pendiente.

**Pista.** Toma $\vec d=Q-P$ y elimina $t$, o usa $a=d_2$, $b=-d_1$ y que pase por $P$.

**Solución.** $\vec d=(3,-3)$, o $(1,-1)$. Vectorial: $(x,y)=(1,2)+t(1,-1)$. Paramétricas: $x=1+t,\ y=2-t$. Cartesiana: $x+y-3=0$. Pendiente $-1$.

**Ejercicio 3.4** ★★☆. Halla el ángulo entre $\vec u=(2,1)$ y $\vec v=(-1,3)$.

**Pista.** Calcula $\vec u\cdot\vec v$ y las dos normas, y despeja $\cos\theta$.

**Solución.** $\vec u\cdot\vec v=-2+3=1$, $\lVert\vec u\rVert=\sqrt5$, $\lVert\vec v\rVert=\sqrt{10}$. $\cos\theta=\tfrac1{\sqrt{50}}\approx0{,}141$, de modo que $\theta\approx1{,}43$ rad ($81{,}9^\circ$): casi recto.

**Ejercicio 3.5** ★★☆. Descompón $\vec u=(3,4)$ en un vector paralelo y uno perpendicular a $\vec v=(2,-1)$.

**Pista.** Calcula $\tfrac{\vec u\cdot\vec v}{\vec v\cdot\vec v}$, multiplica por $\vec v$ y resta de $\vec u$.

**Solución.** $\vec u\cdot\vec v=2$ y $\vec v\cdot\vec v=5$, así que $\vec p=\tfrac25(2,-1)=(0{,}8;\ -0{,}4)$ y $\vec o=\vec u-\vec p=(2{,}2;\ 4{,}4)$. Comprobación: $\vec o\cdot\vec v=4{,}4-4{,}4=0$.

**Ejercicio 3.6** ★★☆. Halla la distancia de $P=(3,-2)$ a la recta $5x-12y+4=0$ y la distancia entre esa recta y la paralela $5x-12y-22=0$.

**Pista.** Usa $\sqrt{a^2+b^2}=13$ en las dos.

**Solución.** $d=\tfrac{\lvert15+24+4\rvert}{13}=\tfrac{43}{13}\approx3{,}31$. Entre las paralelas: $\tfrac{\lvert4-(-22)\rvert}{13}=\tfrac{26}{13}=2$.

**Ejercicio 3.7** ★★★. Demuestra con vectores que un paralelogramo de lados $\vec u$ y $\vec v$ tiene las diagonales perpendiculares si y solo si es un rombo.

**Pista.** Las diagonales son $\vec u+\vec v$ y $\vec u-\vec v$. Calcula su producto escalar.

**Solución.** $(\vec u+\vec v)\cdot(\vec u-\vec v)=\vec u\cdot\vec u-\vec v\cdot\vec v=\lVert\vec u\rVert^2-\lVert\vec v\rVert^2$. Es cero si y solo si $\lVert\vec u\rVert=\lVert\vec v\rVert$, es decir, si los lados son iguales: un rombo.

**Ejercicio 3.8** ★★★. Describe con tres desigualdades el triángulo de vértices $(0,0)$, $(4,0)$ y $(0,3)$, y calcula su altura desde el origen sobre la hipotenusa. Comprueba con el área.

**Pista.** La hipotenusa pasa por $(4,0)$ y $(0,3)$: su ecuación es $3x+4y-12=0$. El origen está del lado donde esa expresión es negativa.

**Solución.** $x\ge0$, $y\ge0$, $3x+4y\le12$. La altura es la distancia del origen a $3x+4y-12=0$: $\tfrac{12}{5}=2{,}4$. Área: $\tfrac12\cdot\tfrac{12}{5}\cdot5=6$, igual que $\tfrac12\cdot4\cdot3=6$.

## Con la IA

### Prompt para la IA: Revisar mi demostración

```
Te paso mi demostración de que las medianas de un triángulo concurren, escrita con vectores. No me la reescribas: dime si algún paso no se justifica, si usé la simetría entre $A$, $B$ y $C$ sin decirlo, y qué tendría que cambiar para que sirviera también en el espacio.
```

### Prompt para la IA: Ejercicios de distancia y proyección

```
Dame cinco ejercicios de nivel creciente sobre proyección de vectores y distancia de un punto a una recta, sin soluciones. Yo los resuelvo, te paso mis respuestas y me dices dónde fallé, con una pista y sin darme el resultado. Incluye uno donde olvidar normalizar el vector normal dé una respuesta equivocada.
```

## La idea clave

El producto escalar mide ángulos y proyecciones: casi toda la geometría métrica sale de él. Con coordenadas, una distancia es Pitágoras, una recta es un punto más un múltiplo de una dirección, y $\vec u\cdot\vec v=\lVert\vec u\rVert\lVert\vec v\rVert\cos\theta$ convierte ángulos en cuentas: el teorema del coseno, las alturas, la proyección y la distancia de un punto a una recta son cuatro maneras de usar la misma operación.

## Pruébate

### Pruébate

- **¿Cómo se pasa de $(x,y)$ a $(r;\theta)$, y por qué $\tan\theta=y/x$ no basta?**
  Respuesta: $r=\sqrt{x^2+y^2}$; $\theta$ también depende del cuadrante, porque $(1,1)$ y $(-1,-1)$ tienen el mismo cociente.
- **¿Qué es la base canónica?**
  Respuesta: $\vec e_1=(1,0)$ y $\vec e_2=(0,1)$: todo vector es $u_1\vec e_1+u_2\vec e_2$.
- **¿Qué dice el signo de $\vec u\cdot\vec v$?**
  Respuesta: Positivo, ángulo agudo; cero, recto; negativo, obtuso.
- **¿Qué pasa con el teorema del coseno si $C=90^\circ$?**
  Respuesta: $\cos C=0$ y queda $c^2=a^2+b^2$, Pitágoras.
- **¿Por qué el vector normal debe tener norma 1 en la forma normal?**
  Respuesta: Proyectar sobre un vector mide en unidades de su norma; dividir entre $\sqrt{a^2+b^2}$ lo lleva a 1.
- **¿Está el origen en el semiplano $x+y-6\ge0$?**
  Respuesta: No: da $-6<0$. El semiplano es el otro lado de la recta.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un producto interno en general y cómo se define el «ángulo» entre dos funciones?
   Pista: busca «inner product space» y «L2 inner product functions».
2. ¿Cómo se demuestra la desigualdad de Cauchy–Schwarz sin usar ángulos, y por qué vale en cualquier dimensión?
   Pista: busca «Cauchy-Schwarz inequality proof».
3. ¿Qué son las coordenadas baricéntricas de un punto respecto de un triángulo y cómo se usan para decidir si el punto está dentro?
   Pista: busca «barycentric coordinates triangle point inside».
4. ¿Cómo se calcula la distancia de un punto a una recta en el espacio (tres dimensiones) sin usar el producto vectorial?
   Pista: busca «distance from a point to a line in 3D projection».
5. ¿Qué es la programación lineal y por qué su mejor solución está en un vértice de una región de semiplanos?
   Pista: busca «linear programming feasible region vertex optimum».

## Para saber más

### Para saber más

- [Dot product](https://en.wikipedia.org/wiki/Dot_product) · el producto escalar, sus propiedades y su interpretación geométrica, en inglés
- [Law of cosines](https://en.wikipedia.org/wiki/Law_of_cosines) · el teorema del coseno con varias demostraciones, en inglés
- [Distance from a point to a line](https://en.wikipedia.org/wiki/Distance_from_a_point_to_a_line) · la fórmula de este capítulo y otras maneras de obtenerla, en inglés
- [Polar coordinate system](https://en.wikipedia.org/wiki/Polar_coordinate_system) · coordenadas polares, curvas y conversión, en inglés
- [Dot products and duality, de 3Blue1Brown](https://www.3blue1brown.com/lessons/dot-products) · el producto escalar como proyección, con animaciones, en inglés
- [numpy.linalg.norm](https://numpy.org/doc/stable/reference/generated/numpy.linalg.norm.html) · la norma de un vector en NumPy, en inglés
- [GeoGebra Calculadora](https://www.geogebra.org/calculator) · para dibujar vectores, rectas y desigualdades en el navegador
