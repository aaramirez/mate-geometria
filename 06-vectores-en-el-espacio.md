---
titulo: "Rectas y planos en el espacio: productos escalar, vectorial y mixto"
curso: "Geometría"
posicion: "Capítulo 06 de 11"
url: https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Rectas y planos en el espacio: productos escalar, vectorial y mixto

*Para decir hacia dónde mira un panel solar, una pared o la cámara de un dron no basta un ángulo: hace falta una flecha perpendicular a su superficie, la normal. En el espacio esa flecha sale de un producto nuevo, el vectorial, que además da el área del paralelogramo que forman dos vectores; con el producto mixto da también el volumen de una caja torcida. Con esas tres herramientas se escriben las ecuaciones de rectas y planos, se miden ángulos y distancias (incluida la de dos rectas que se cruzan sin tocarse) y se entiende por qué ajustar un plano a una nube de puntos es una proyección ortogonal.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Coordenadas ortogonales en el espacio y vectores en R³

Para ubicar un dron hacen falta tres datos: cuánto al este, cuánto al norte y a qué altura. En el plano bastaban dos ejes perpendiculares; en el espacio se agrega un tercero, perpendicular a los dos primeros.

**Definición 6.1** (coordenadas en el espacio). Un **sistema de coordenadas ortogonales** del espacio son tres rectas perpendiculares dos a dos que se cortan en un punto $O$, el origen, los ejes $x$, $y$ y $z$, con una unidad de longitud común. Cada punto $P$ se identifica con la terna $(x,y,z)$ de sus distancias con signo a los tres planos coordenados. El conjunto de ternas es $\mathbb R^3$.

Ejemplo: $P=(3,2,4)$ se alcanza caminando 3 sobre $x$, 2 en la dirección de $y$ y subiendo 4. Contraejemplo: $(3,2)$ no es un punto del espacio, le falta una coordenada.

Un vector del espacio es un segmento dirigido, y se escribe con tres componentes: $\vec u=(u_1,u_2,u_3)$ y $\overrightarrow{AB}=B-A$. Se suman y se multiplican por escalares componente a componente, como en el [capítulo 3](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html) ([Definición 3.4](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#c03-vector)). La **base canónica** (*standard basis*) es $\vec e_1=(1,0,0)$, $\vec e_2=(0,1,0)$, $\vec e_3=(0,0,1)$, y todo vector es $\vec u=u_1\vec e_1+u_2\vec e_2+u_3\vec e_3$. (En física estos tres se escriben $\vec\imath,\vec\jmath,\vec k$.)

La distancia y la longitud salen de Pitágoras ([Teorema 1.22](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-pitagoras)) aplicado dos veces: en la base, $OQ^2=3^2+2^2$, y después en el triángulo vertical, $OP^2=OQ^2+4^2$.

*Diagrama: **Un punto, tres números, y Pitágoras dos veces.** A la izquierda, el punto $P=(3,2,4)$ dentro de su caja y su proyección $Q=(3,2,0)$ en el plano $xy$. A la derecha, los dos triángulos rectángulos encadenados: catetos $3$ y $2$ con hipotenusa $\sqrt{13}$, y después catetos $\sqrt{13}$ y $4$ con hipotenusa $\sqrt{29}$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#06-diagrama-1))

Así, $\lVert\vec u\rVert=\sqrt{u_1^2+u_2^2+u_3^2}$ y la distancia entre $A$ y $B$ es $\lVert\overrightarrow{AB}\rVert$. El **producto escalar** (*dot product*) es $\vec u\cdot\vec v=u_1v_1+u_2v_2+u_3v_3$, y la demostración del [capítulo 3](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html) sirve sin cambios (se apoya en el teorema del coseno, que vale en cualquier triángulo, plano o no): $\vec u\cdot\vec v=\lVert\vec u\rVert\lVert\vec v\rVert\cos\theta$ ([Proposición 3.11](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#c03-escalar-coseno)). Con él, perpendicular quiere decir $\vec u\cdot\vec v=0$, y la **proyección ortogonal** (*orthogonal projection*) y la descomposición ([Definición 3.14](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#c03-proyeccion), [Proposición 3.15](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#c03-descomposicion)) funcionan igual.

**Ejemplo 6.2** (un ángulo en el espacio). Con $\vec u=(2,1,0)$ y $\vec v=(0,1,3)$ (los vectores que usaremos en todo el capítulo): $\vec u\cdot\vec v=1$, $\lVert\vec u\rVert=\sqrt5$, $\lVert\vec v\rVert=\sqrt{10}$, y $\cos\theta=1/\sqrt{50}\approx0{,}141$. Los vectores forman un ángulo de unos $81{,}9^\circ$. En este capítulo los ángulos se dan en grados.

El producto escalar entrega un número, y con él se miden ángulos y proyecciones. Falta algo que, dados dos vectores, entregue un tercer vector: la perpendicular a ambos.

## Orientación y el producto vectorial

Un destornillador gira de $x$ hacia $y$: el tornillo avanza hacia $z$ si la rosca es derecha, y retrocede si es izquierda. Esa elección, mano derecha o mano izquierda, es la **orientación** (*orientation*) del espacio. Con la mano derecha, los dedos giran de $\vec e_1$ a $\vec e_2$ y el pulgar apunta a $\vec e_3$. Todo el curso usa ejes **dextrógiros** (*right-handed*), y la figura 2 compara con los **levógiros**.

*Diagrama: **Dos orientaciones y la tabla de la base.** A la izquierda, ejes dextrógiros: los dedos de la mano derecha giran de $x$ a $y$ y el pulgar apunta a $z$. En el centro, el espejo, con $z$ hacia abajo: la terna es levógira. A la derecha, el ciclo $\vec e_1\to\vec e_2\to\vec e_3$: seguir la flecha da signo más, ir contra ella, signo menos.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#06-diagrama-2))

**Definición 6.3** (producto vectorial). El **producto vectorial** (*cross product*) de $\vec u=(u_1,u_2,u_3)$ y $\vec v=(v_1,v_2,v_3)$ es el vector

$$
\vec u\times\vec v=(u_2v_3-u_3v_2,\ u_3v_1-u_1v_3,\ u_1v_2-u_2v_1),\tag{6.1}
$$

que se recuerda desarrollando el «determinante» $\begin{vmatrix}\vec e_1&\vec e_2&\vec e_3\\u_1&u_2&u_3\\v_1&v_2&v_3\end{vmatrix}$ por la primera fila.

Ejemplo: $(2,1,0)\times(0,1,3)=(1\cdot3-0\cdot1,\ 0\cdot0-2\cdot3,\ 2\cdot1-1\cdot0)=(3,-6,2)$. En la base, $\vec e_1\times\vec e_2=\vec e_3$, $\vec e_2\times\vec e_3=\vec e_1$ y $\vec e_3\times\vec e_1=\vec e_2$. Contraejemplo: el producto vectorial no es conmutativo, porque $\vec e_2\times\vec e_1=-\vec e_3$.

**Teorema 6.4** (qué es el producto vectorial). Sea $\vec c=\vec u\times\vec v$ y $\theta$ el ángulo entre $\vec u$ y $\vec v$. Entonces:

1. **Dirección:** $\vec c$ es perpendicular a $\vec u$ y a $\vec v$.
2. **Longitud:** $\lVert\vec c\rVert=\lVert\vec u\rVert\lVert\vec v\rVert\operatorname{sen}\theta$, que es el **área del paralelogramo** de lados $\vec u$ y $\vec v$.
3. **Sentido:** si $\vec c\neq\vec0$, la terna $(\vec u,\vec v,\vec c)$ es dextrógira.

La idea: la dirección es un cálculo directo, la longitud es la fórmula «base por altura» del área, y el sentido sale de que cierto determinante es positivo. Dos caminos para la longitud, el de Euclides y el de las coordenadas.

**Demostración · [Teorema 6.4](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#c06-vect-geom).** (1) Desarrollando, $\vec u\cdot\vec c=u_1(u_2v_3-u_3v_2)+u_2(u_3v_1-u_1v_3)+u_3(u_1v_2-u_2v_1)=0$, porque los seis términos se cancelan de a pares; igual con $\vec v$. (2) *A la manera de Euclides:* el paralelogramo tiene base $\lVert\vec u\rVert$ y altura $\lVert\vec v\rVert\operatorname{sen}\theta$, y su área es base por altura. *Con coordenadas:* desarrollando los cuadrados se comprueba la identidad de Lagrange $\lVert\vec c\rVert^2=\lVert\vec u\rVert^2\lVert\vec v\rVert^2-(\vec u\cdot\vec v)^2$, y como $\vec u\cdot\vec v=\lVert\vec u\rVert\lVert\vec v\rVert\cos\theta$ queda $\lVert\vec u\rVert^2\lVert\vec v\rVert^2\operatorname{sen}^2\theta$. (3) El determinante cuyas columnas son $\vec u$, $\vec v$ y $\vec c$, desarrollado por la tercera columna, vale $c_1(u_2v_3-u_3v_2)+c_2(u_3v_1-u_1v_3)+c_3(u_1v_2-u_2v_1)=\vec c\cdot\vec c>0$, y un determinante positivo es la marca de una terna con la misma orientación que la base ($\det(\vec e_1,\vec e_2,\vec e_3)=1$). $\blacksquare$

∎

*Diagrama: **Las tres cosas que dice $\vec u\times\vec v$.** El paralelogramo de $\vec u=(2,1,0)$ y $\vec v=(0,1,3)$ con la flecha verde perpendicular, que es $(3,-6,2)$ dibujado a la mitad, y a la derecha la dirección, el sentido, la longitud $7$ (el área) y el cálculo con el determinante de la base.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#06-diagrama-3))

En el ejemplo, $\lVert(3,-6,2)\rVert=\sqrt{9+36+4}=7$, y se comprueba con la longitud: $\sqrt5\cdot\sqrt{10}\cdot\operatorname{sen}\theta=7$ cuando $\cos\theta=1/\sqrt{50}$. El paralelogramo tiene área $7$ y el triángulo con los mismos lados, $7/2$.

> **Laboratorio interactivo: Producto vectorial: arrastra dos vectores en 3D y mira el paralelogramo que forman y el vector perpendicular con su longitud**
>
> Arrastra la punta naranja de $\vec u$ o de $\vec v$ (o usa los deslizadores de sus componentes). El paralelogramo se sombrea, la flecha verde es $\vec u\times\vec v$ y la lectura da sus componentes, su longitud y el área. Cambia el orden a $\vec v\times\vec u$ y mira cómo la flecha se da vuelta; pon $\vec v$ paralelo a $\vec u$ y mira cómo el área se anula.
>
> Arrastra la punta naranja de u o de v (se mueve en el plano de la pantalla), o usa los deslizadores de la componente. Arrastrar en un lugar vacío gira la vista. Los vectores del texto están en el botón «El del capítulo». La flecha verde se dibuja a escala reducida cuando es muy larga; la lectura da su longitud real.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#06-lab-1

**Proposición 6.5** (reglas del producto vectorial). Para todos los vectores y escalares: (a) $\vec v\times\vec u=-\,\vec u\times\vec v$ (anticonmutativo); (b) $\vec u\times(\vec v+\vec w)=\vec u\times\vec v+\vec u\times\vec w$ y $(\lambda\vec u)\times\vec v=\lambda(\vec u\times\vec v)$; (c) $\vec u\times\vec v=\vec0$ si y solo si $\vec u$ y $\vec v$ son paralelos (o uno es nulo).

**Demostración · [Proposición 6.5](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#c06-prop-vectorial).** (a) y (b) se comprueban componente a componente en [(6.1)](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#eq:c06-vectorial): intercambiar $\vec u$ y $\vec v$ cambia el signo de cada diferencia. (c) Por la longitud, $\vec u\times\vec v=\vec0$ equivale a $\lVert\vec u\rVert\lVert\vec v\rVert\operatorname{sen}\theta=0$: un vector nulo o $\theta\in\{0^\circ,180^\circ\}$. $\blacksquare$

∎

Hay una trampa: el producto vectorial tampoco es asociativo. Con la base, $(\vec e_1\times\vec e_1)\times\vec e_2=\vec0$, pero $\vec e_1\times(\vec e_1\times\vec e_2)=\vec e_1\times\vec e_3=-\vec e_2$. Por eso hay que poner los paréntesis.

## El producto mixto y el volumen; el área del triángulo como determinante

Tres vectores con la cola en el mismo punto son las tres aristas de una caja torcida, un **paralelepípedo** (*parallelepiped*). Su volumen se calcula con el producto escalar de uno de ellos con el vectorial de los otros dos.

**Definición 6.6** (producto mixto). El **producto mixto** (*scalar triple product*) de $\vec u$, $\vec v$ y $\vec w$ es el número

$$
[\vec u,\vec v,\vec w]=\vec u\cdot(\vec v\times\vec w)=\det\begin{pmatrix}u_1&v_1&w_1\\u_2&v_2&w_2\\u_3&v_3&w_3\end{pmatrix}.\tag{6.2}
$$

La segunda igualdad es el desarrollo del determinante por la primera columna. Ejemplo: con $\vec u=(2,1,0)$, $\vec v=(0,1,3)$ y $\vec w=(1,0,1)$, es $\vec v\times\vec w=(1,3,-1)$ y $[\vec u,\vec v,\vec w]=2+3+0=5$.

**Teorema 6.7** (el volumen del paralelepípedo). El volumen del paralelepípedo de aristas $\vec u$, $\vec v$, $\vec w$ es $\lvert[\vec u,\vec v,\vec w]\rvert$. El signo es $+$ si la terna es dextrógira y $-$ si es levógira, y el producto vale $0$ exactamente cuando los tres vectores son coplanares.

La idea: volumen es área de la base por altura, y la altura es lo que mide $\vec u$ en la dirección perpendicular a la base.

**Demostración · [Teorema 6.7](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#c06-volumen).** Tómese como base el paralelogramo de $\vec v$ y $\vec w$, de área $\lVert\vec v\times\vec w\rVert$ por el teorema anterior. El vector $\vec v\times\vec w$ es perpendicular a la base, así que la altura es la longitud de la proyección de $\vec u$ sobre él ([Definición 3.14](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#c03-proyeccion)): $h=\lvert\vec u\cdot(\vec v\times\vec w)\rvert/\lVert\vec v\times\vec w\rVert$. El volumen, base por altura, es $\lvert\vec u\cdot(\vec v\times\vec w)\rvert$. El signo es el del determinante, que es el de la orientación. Si $\vec u$ está en el plano de $\vec v$ y $\vec w$, la altura es $0$; y al revés. $\blacksquare$

∎

*Diagrama: **El producto mixto como volumen.** El paralelepípedo de $\vec u=(2,1,0)$, $\vec v=(0,1,3)$ y $\vec w=(1,0,1)$, con la base de $\vec v$ y $\vec w$ sombreada y la flecha $\vec v\times\vec w$ perpendicular a ella. A la derecha, el determinante, el volumen $5$, el del tetraedro y qué dice el signo.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#06-diagrama-4))

Del teorema salen las reglas del determinante: intercambiar dos vectores cambia el signo del volumen, y permutar los tres «en círculo» ($[\vec u,\vec v,\vec w]=[\vec v,\vec w,\vec u]$) no lo cambia. Y el **tetraedro** (*tetrahedron*) con aristas $\vec u,\vec v,\vec w$ vale la sexta parte. *Por Euclides:* un plano diagonal parte el paralelepípedo en dos prismas triangulares, cada uno se parte en tres tetraedros de igual volumen (tienen bases de igual área y la misma altura), y quedan seis. *Con coordenadas:* es $\tfrac16\lvert\det\rvert$, aquí $5/6$.

> **Laboratorio interactivo: Producto mixto: arrastra tres vectores en 3D y mira el paralelepípedo con su volumen y su signo, que se anula cuando los tres caen en un plano**
>
> Mueve un vector a la vez (arrastrando su punta o con los deslizadores). Las caras son azules con volumen positivo y rojizas con negativo. Pulsa «Intercambiar $\vec v$ y $\vec w$» y mira el signo cambiar sin que el volumen cambie, y «Poner $\vec w$ en el plano de $\vec u$ y $\vec v$» para ver el paralelepípedo aplastarse.
>
> Arrastra las puntas naranjas (se mueven en el plano de la pantalla) o usa los deslizadores del vector elegido. Arrastrar en un lugar vacío gira la vista. Los vectores del texto están en el botón «El del capítulo». Al intercambiar dos vectores el volumen cambia de signo; si w cae en el plano de u y v, el paralelepípedo se aplasta y el volumen es 0.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#06-lab-3

El caso plano da el área de un triángulo con un determinante. Si $A$, $B$, $C$ están en el plano, el triángulo es la mitad del paralelogramo de $\overrightarrow{AB}$ y $\overrightarrow{AC}$:

$$
\text{área}(\triangle ABC)=\tfrac12\left\lvert\det\begin{pmatrix}x_B-x_A&x_C-x_A\\y_B-y_A&y_C-y_A\end{pmatrix}\right\rvert=\tfrac12\lVert\overrightarrow{AB}\times\overrightarrow{AC}\rVert,\tag{6.3}
$$

donde en la segunda forma el plano se mira dentro del espacio con $z=0$. Para el triángulo de referencia, $A=(0,0)$, $B=(6,0)$, $C=(2,4)$: $\overrightarrow{AB}=(6,0)$, $\overrightarrow{AC}=(2,4)$ y $\det\begin{pmatrix}6&2\\0&4\end{pmatrix}=24$, luego el área es $12$, como en el [capítulo 1](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html). En el espacio, $\overrightarrow{AB}\times\overrightarrow{AC}=(0,0,24)$, de longitud $24$. Tres puntos están **alineados** si y solo si el determinante es $0$: el triángulo se aplasta.

*Diagrama: **El área del triángulo de referencia.** A la izquierda, $A(0,0)$, $B(6,0)$ y $C(2,4)$ en el plano: el determinante de $\overrightarrow{AB}$ y $\overrightarrow{AC}$ es $24$, el área del paralelogramo, y el triángulo vale la mitad, $12$. A la derecha, el mismo triángulo en el plano $xy$ del espacio, con $\overrightarrow{AB}\times\overrightarrow{AC}=(0,0,24)$ vertical.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#06-diagrama-5))

## Rectas y planos: ecuaciones vectoriales, paramétricas y cartesianas, y el plano por tres puntos

Una recta del espacio se fija con un punto y una dirección. Un plano, con un punto y una dirección **perpendicular**, la normal: es la flecha que dice hacia dónde mira. Es el lugar de la sección anterior donde el producto vectorial da frutos.

**Definición 6.8** (ecuaciones de la recta). La recta $r$ que pasa por $P_0=(x_0,y_0,z_0)$ con dirección $\vec d=(d_1,d_2,d_3)\neq\vec0$ es el conjunto de los puntos $X=P_0+t\vec d$, $t\in\mathbb R$ (**ecuación vectorial**). En coordenadas son las **ecuaciones paramétricas** (*parametric equations*) $x=x_0+td_1$, $y=y_0+td_2$, $z=z_0+td_3$, y si ninguna $d_i$ es $0$, eliminando $t$ quedan las **simétricas** (*symmetric equations*)

$$
\frac{x-x_0}{d_1}=\frac{y-y_0}{d_2}=\frac{z-z_0}{d_3}.
$$

**Definición 6.9** (ecuaciones del plano). El plano $\pi$ que pasa por $P_0$ con dirección normal (*normal vector*) $\vec n=(a,b,c)\neq\vec0$ es el conjunto de los puntos $X$ con $\vec n\cdot(X-P_0)=0$, es decir, la **ecuación cartesiana** (*Cartesian equation*)

$$
ax+by+cz=D,\qquad D=\vec n\cdot P_0.\tag{6.4}
$$

También se describe con dos direcciones independientes $\vec a,\vec b$ del plano: $X=P_0+s\vec a+t\vec b$ (**ecuación vectorial** y **paramétricas**). La normal es entonces $\vec n=\vec a\times\vec b$.

Que $\vec n\cdot(X-P_0)=0$ describa el plano es exactamente la perpendicularidad con el producto escalar: $X$ está en el plano cuando el vector $\overrightarrow{P_0X}$ es perpendicular a $\vec n$. Ejemplo: la recta por $(1,0,0)$ con dirección $(1,2,2)$ tiene paramétricas $x=1+t$, $y=2t$, $z=2t$. Contraejemplo: $ax+by+cz=D$ con $a=b=c=0$ no es un plano. Y una sola ecuación $ax+by=D$ en el espacio no es una recta, sino un plano paralelo al eje $z$.

Una recta también es la intersección de dos planos no paralelos, $\pi_1\cap\pi_2$, y su dirección es perpendicular a las dos normales: $\vec d=\vec n_1\times\vec n_2$. Con $x+y+z=3$ y $x-y+2z=2$: $\vec d=(1,1,1)\times(1,-1,2)=(3,-1,-2)$, y con $z=0$ salen $x=2{,}5$, $y=0{,}5$, luego un punto es $(2{,}5;\ 0{,}5;\ 0)$.

Un plano queda determinado por tres puntos no alineados. El método es siempre el mismo.

**Ejemplo 6.10** (el plano por tres puntos). Sean $A=(1,0,0)$, $B=(0,2,0)$ y $C=(0,0,3)$. Dos vectores del plano: $\overrightarrow{AB}=(-1,2,0)$ y $\overrightarrow{AC}=(-1,0,3)$. La normal: $\vec n=\overrightarrow{AB}\times\overrightarrow{AC}=(6,3,2)$. Entonces el plano es $6x+3y+2z=D$, y como $A$ lo cumple, $D=6$. Se comprueba con $B$ ($6=6$) y con $C$ ($6=6$): el plano es $6x+3y+2z=6$, o $\tfrac x1+\tfrac y2+\tfrac z3=1$ (la forma con los cortes con los ejes). Es el plano que usaremos en lo que sigue.

*Diagrama: **El plano por tres puntos en cuatro pasos.** A la izquierda, el triángulo $ABC$ sobre los ejes y la normal $(6,3,2)$. A la derecha, los pasos: restar para tener dos vectores del plano, el producto vectorial para tener la normal, imponer que $A$ cumpla la ecuación y comprobar con $B$ y $C$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#06-diagrama-6))

Dos planos con normales paralelas son paralelos. Una recta de dirección $\vec d$ es paralela a un plano de normal $\vec n$ cuando $\vec d\cdot\vec n=0$; si además un punto de la recta está en el plano, está contenida; si no, el choque da un solo punto, que se halla sustituyendo las paramétricas en la ecuación del plano.

## Ángulos entre planos y entre recta y plano

Un ángulo entre dos planos se mide sobre un corte perpendicular a su recta común: es el que forma una rampa con el piso. Pero en lugar de buscar el corte, se usan las normales, que giran igual que los planos.

**Proposición 6.11** (los ángulos con las normales). (a) El ángulo $\theta$ entre dos planos de normales $\vec n_1$ y $\vec n_2$ (el agudo) cumple $\cos\theta=\dfrac{\lvert\vec n_1\cdot\vec n_2\rvert}{\lVert\vec n_1\rVert\lVert\vec n_2\rVert}$. (b) El ángulo $\varphi$ entre una recta de dirección $\vec d$ y un plano de normal $\vec n$ cumple $\operatorname{sen}\varphi=\dfrac{\lvert\vec d\cdot\vec n\rvert}{\lVert\vec d\rVert\lVert\vec n\rVert}$.

**Demostración · [Proposición 6.11](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#c06-angulos).** (a) Vista de canto, desde la dirección de la recta común, cada plano es una recta, y cada normal es perpendicular a la suya. Dos rectas giradas un ángulo $\theta$ tienen normales giradas el mismo ángulo $\theta$ (lados perpendiculares a lados): el ángulo entre las normales es el de los planos, y se toma el agudo con el valor absoluto. (b) El ángulo entre la recta y el plano es el que forma la recta con su sombra sobre el plano, y la normal es perpendicular a esa sombra: la recta forma con la normal $90^\circ-\varphi$, y $\cos(90^\circ-\varphi)=\operatorname{sen}\varphi$. El resto es [Proposición 3.11](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#c03-escalar-coseno). $\blacksquare$

∎

**Ejemplo 6.12** (un plano inclinado y una recta que lo atraviesa). Entre $6x+3y+2z=6$ y el plano horizontal $z=0$ (normales $(6,3,2)$ y $(0,0,1)$): $\cos\theta=2/7$, así que $\theta\approx73{,}4^\circ$. Entre la recta de dirección $(1,2,2)$ y el mismo plano $6x+3y+2z=6$: $\vec d\cdot\vec n=6+6+4=16$, $\lVert\vec d\rVert=3$, $\lVert\vec n\rVert=7$ y $\operatorname{sen}\varphi=16/21$, o sea $\varphi\approx49{,}6^\circ$. Con la recta se usa el seno, no el coseno: es el error más común.

*Diagrama: **Los ángulos se miden con las normales.** A la izquierda, dos planos vistos de canto y sus normales: el ángulo entre los planos es el de las normales, con $\cos\theta=2/7$. A la derecha, un plano de canto con su normal y una recta: el ángulo con la normal es el complemento del ángulo con el plano, y $\operatorname{sen}\varphi=16/21$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#06-diagrama-7))

## Distancia de un punto a un plano y distancia entre rectas alabeadas

Si se deja caer una plomada desde $P$ hasta un plano, la cuerda cae perpendicular y mide la distancia. El teorema de la distancia punto-recta del [capítulo 3](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html) ([Teorema 3.17](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#c03-dist-recta)) se generaliza con el mismo argumento.

**Teorema 6.13** (distancia de un punto a un plano). La distancia de $P=(x_0,y_0,z_0)$ al plano $\pi:\ ax+by+cz=D$ es

$$
d(P,\pi)=\frac{\lvert ax_0+by_0+cz_0-D\rvert}{\sqrt{a^2+b^2+c^2}}.
$$

**Demostración · [Teorema 6.13](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#c06-dist-plano).** *A la manera de Euclides:* de todos los puntos $R$ del plano, el pie $F$ de la perpendicular es el más cercano, porque $PR$ es la hipotenusa del triángulo rectángulo $PFR$, mayor que el cateto $PF$. *Con vectores:* sea $Q$ un punto del plano, de modo que $\vec n\cdot Q=D$. $PF$ es la proyección de $\overrightarrow{QP}$ sobre $\vec n$, de longitud $\lvert\overrightarrow{QP}\cdot\vec n\rvert/\lVert\vec n\rVert=\lvert\vec n\cdot P-D\rvert/\lVert\vec n\rVert$. $\blacksquare$

∎

Con $P=(2,1,3)$ y el plano $6x+3y+2z=6$: $d=\lvert12+3+6-6\rvert/7=15/7\approx2{,}14$. Dos planos paralelos $ax+by+cz=D_1$ y $=D_2$ están a distancia $\lvert D_1-D_2\rvert/\lVert\vec n\rVert$.

En el espacio hay una situación nueva: dos rectas pueden no cortarse y no ser paralelas. Piensa en un paso a desnivel: la carretera de arriba y la de abajo no se tocan y no van en la misma dirección. Se llaman **alabeadas** (*skew lines*): no hay ningún plano que las contenga a las dos.

**Teorema 6.14** (distancia entre rectas alabeadas). Sean $r:\ X=P_1+t\vec d_1$ y $s:\ X=P_2+t\vec d_2$ con $\vec d_1\times\vec d_2\neq\vec0$. Existe una única recta que corta a las dos y es perpendicular a ambas (la **perpendicular común**), y el segmento que determina entre ellas es el más corto posible entre un punto de $r$ y uno de $s$. Su longitud es

$$
d(r,s)=\frac{\lvert(P_2-P_1)\cdot(\vec d_1\times\vec d_2)\rvert}{\lVert\vec d_1\times\vec d_2\rVert}.\tag{6.5}
$$

La idea: por $s$ pasa un plano paralelo a $r$, y la distancia entre las rectas es la de cualquier punto de $r$ a ese plano.

**Demostración · [Teorema 6.14](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#c06-dist-alabeadas).** El plano $\sigma$ que contiene a $s$ y es paralelo a $r$ tiene normal $\vec n=\vec d_1\times\vec d_2$ y pasa por $P_2$. Todos los puntos de $r$ están a la misma distancia de $\sigma$, porque $r\parallel\sigma$; esa es la del teorema anterior con $P=P_1$: $\lvert\vec n\cdot(P_1-P_2)\rvert/\lVert\vec n\rVert$, que es [(6.5)](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#eq:c06-alabeadas). Los pies de la perpendicular común son $F_1=P_1+t\vec d_1$ y $F_2=P_2+u\vec d_2$ con $\overrightarrow{F_1F_2}\cdot\vec d_1=0$ y $\overrightarrow{F_1F_2}\cdot\vec d_2=0$: un sistema de dos ecuaciones lineales para $t$ y $u$, de determinante $\pm\big(\lVert\vec d_1\rVert^2\lVert\vec d_2\rVert^2-(\vec d_1\cdot\vec d_2)^2\big)=\pm\lVert\vec n\rVert^2\neq0$, y tiene una sola solución. Como $\overrightarrow{F_1F_2}$ es perpendicular a $\vec d_1$ y a $\vec d_2$, es paralelo a $\vec n$, y al estar $F_2$ en $\sigma$ su longitud es la distancia de $F_1$ a $\sigma$: la de arriba. $\blacksquare$

∎

Como el numerador es un producto mixto, la distancia es el **volumen del paralelepípedo** de $\vec d_1$, $\vec d_2$ y $P_2-P_1$ **dividido entre el área de su base**. Si las rectas son paralelas, $\vec d_1\times\vec d_2=\vec0$ y la fórmula da $0/0$: se usa la distancia de un punto a una recta.

**Ejemplo 6.15** (dos rectas que se cruzan). $r$ pasa por el origen con dirección $\vec d_1=(1,2,2)$ y $s$ por $P_2=(3,0,0)$ con $\vec d_2=(2,1,-2)$. Es $\vec d_1\times\vec d_2=(-6,6,-3)$, de longitud $9$, y $(P_2-P_1)\cdot(-6,6,-3)=-18$, luego $d(r,s)=18/9=2$. Los pies son $F_1=(\tfrac13,\tfrac23,\tfrac23)$ en $r$ y $F_2=(\tfrac53,-\tfrac23,\tfrac43)$ en $s$, y $F_2-F_1=(\tfrac43,-\tfrac43,\tfrac23)$ mide $2$ y es paralelo a $\vec d_1\times\vec d_2$.

*Diagrama: **Dos distancias.** A la izquierda, un punto $P$ y un plano de canto: la distancia es la proyección de $\overrightarrow{QP}$ sobre la normal, $15/7$ en el ejemplo. A la derecha, las rectas alabeadas del ejemplo con su perpendicular común: la distancia es el volumen del paralelepípedo dividido entre el área de la base, $18/9=2$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#06-diagrama-8))

> **Laboratorio interactivo: Rectas alabeadas: mueve dos rectas que no se cortan y mira el segmento perpendicular común que mide su distancia**
>
> Elige qué mueves (la dirección de $r$, la de $s$ o la posición de $s$) y usa los deslizadores, o arrastra el punto naranja de $s$. El segmento verde es la perpendicular común y la lectura compara su longitud con la fórmula. «Que se corten» y «Que sean paralelas» muestran los dos casos límite, y el plano sombreado es el paralelo a $r$ que contiene a $s$.
>
> Elige qué mueves y usa los deslizadores, o arrastra el punto naranja de s (se mueve en el plano de la pantalla). Arrastrar en un lugar vacío gira la vista. Si el segmento verde se sale de la vista, gira o mueve s.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#06-lab-2

## Rectas y planos en Rⁿ, proyección ortogonal sobre un plano y el plano de mejor ajuste por mínimos cuadrados

Los datos reales rara vez tienen tres números: una fila con treinta mediciones es un punto de $\mathbb R^{30}$. Casi todo lo de este capítulo que no usó el producto vectorial funciona igual con $n$ componentes: $\lVert\vec u\rVert=\sqrt{u_1^2+\cdots+u_n^2}$, $\vec u\cdot\vec v=u_1v_1+\cdots+u_nv_n$, las rectas $X=P_0+t\vec d$ y los planos $X=P_0+s\vec a+t\vec b$. El producto vectorial y el mixto, en cambio, son de $\mathbb R^3$ (se pregunta por qué en «Para investigar»), y en $\mathbb R^n$ una sola ecuación $\vec n\cdot X=d$ ya no da un plano sino un **hiperplano** (*hyperplane*), de dimensión $n-1$. La teoría general de espacios vectoriales, bases y dimensión está en [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/temario.html); aquí solo hace falta la idea geométrica.

Sea $\pi$ el subespacio por el origen generado por $k$ vectores independientes $\vec a_1,\dots,\vec a_k$ de $\mathbb R^n$ (para $k=2$, un plano), que se ponen como columnas de una matriz $A$ de $n\times k$. Dado un vector $\vec b$ de $\mathbb R^n$, ¿cuál es el punto de $\pi$ más cercano?

**Teorema 6.16** (proyección ortogonal sobre un plano). Existe un único $\vec p$ en $\pi$ tal que $\vec r=\vec b-\vec p$ es perpendicular a $\vec a_1,\dots,\vec a_k$. Cumple: (i) $\vec p=A\hat x$ donde $\hat x$ resuelve las **ecuaciones normales** (*normal equations*) $A^{\mathsf T}A\,\hat x=A^{\mathsf T}\vec b$; (ii) $\vec p$ es el punto de $\pi$ más cercano a $\vec b$: $\lVert\vec b-\vec q\rVert\ge\lVert\vec b-\vec p\rVert$ para todo $\vec q$ de $\pi$.

La idea: el punto más cercano es el pie de la perpendicular, igual que con una recta; pedir $\vec r\perp\vec a_1,\dots,\vec a_k$ es pedir $A^{\mathsf T}\vec r=\vec0$.

**Demostración · [Teorema 6.16](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#c06-proyeccion-plano).** (i) Un punto de $\pi$ es $A\vec x$ (el argumento no depende de $k$). Que $\vec b-A\vec x$ sea perpendicular a cada columna es $A^{\mathsf T}(\vec b-A\vec x)=\vec0$, es decir, las ecuaciones normales. La matriz $A^{\mathsf T}A$ es invertible porque las columnas son independientes (si $A^{\mathsf T}A\vec x=\vec0$, entonces $\lVert A\vec x\rVert^2=\vec x\cdot A^{\mathsf T}A\vec x=0$, así que $A\vec x=\vec0$ y $\vec x=\vec0$), de modo que hay una única solución. (ii) Para $\vec q$ en $\pi$, $\vec p-\vec q$ está en $\pi$ y es perpendicular a $\vec r$; por Pitágoras, $\lVert\vec b-\vec q\rVert^2=\lVert\vec r\rVert^2+\lVert\vec p-\vec q\rVert^2\ge\lVert\vec r\rVert^2$. $\blacksquare$

∎

*Diagrama: **Mínimos cuadrados es una proyección.** El plano de las combinaciones de dos columnas $\vec a_1$ y $\vec a_2$ (con más columnas es un subespacio), el vector de datos $\vec b$, su proyección $\vec p=A\hat x$ y el residuo $\vec r=\vec b-\vec p$, perpendicular al plano. A la derecha, qué dice el dibujo, las ecuaciones normales y por qué sirve aunque los datos vivan en $\mathbb R^{30}$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#06-diagrama-9))

Esto resuelve un problema práctico. Se miden $N$ puntos $(x_i,y_i,z_i)$ que casi están en un plano, y se busca $z=ax+by+c$. Con $A$ de columnas $\vec x$, $\vec y$ y $\vec 1$ (de $N\times3$) y $\vec z$ el vector de las alturas, los **residuos** (*residuals*) $r_i=z_i-(ax_i+by_i+c)$ son las distancias verticales de los puntos al plano. El **plano de mínimos cuadrados** (*least squares*) es el que minimiza $\sum r_i^2=\lVert\vec z-A\vec x\rVert^2$, y por el teorema, con $k=3$, es la proyección de $\vec z$ sobre el subespacio generado por las tres columnas (un plano solo cuando $k=2$). Consecuencia verificable: $A^{\mathsf T}\vec r=\vec0$, o sea $\sum r_i=0$, $\sum r_ix_i=0$ y $\sum r_iy_i=0$.

> **Laboratorio interactivo: El plano de mejor ajuste: genera una nube de puntos con semilla y mira el plano de mínimos cuadrados y las distancias verticales que minimiza**
>
> La semilla (visible y editable) fija la nube: con el mismo número, dos lectores ven los mismos puntos. «Otra» sortea una semilla nueva. Cambia el ruido y la cantidad de puntos, y pasa a «el mío» para mover $a$, $b$ y $c$ y comprobar que ningún otro plano baja la suma de cuadrados. La lectura muestra los tres residuos ortogonales.
>
> Cambia la semilla (o pulsa «Otra») para otra nube; dos lectores con la misma semilla ven los mismos puntos. Con «el mío», mueve a, b y c e intenta bajar la suma de cuadrados por debajo de la del plano de mínimos cuadrados: no se puede. Arrastrar en un lugar vacío gira la vista.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#06-lab-4

### Práctica (en la terminal): Productos vectoriales y un plano de mejor ajuste con NumPy

Vas a verificar con NumPy los productos del capítulo, a ajustar con `numpy.linalg.lstsq` un plano a una nube de puntos y a comprobar que el vector de residuos es ortogonal a cada columna del ajuste. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `geometria`: si ya hiciste la práctica del capítulo 3, entra a ella y activa el entorno.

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

1. Guarda este programa como `plano_ajuste.py` dentro de `geometria`.

```
"""Productos vectorial y mixto con NumPy y plano de mejor ajuste por mínimos cuadrados.

Uso: python plano_ajuste.py
"""
import numpy as np

# 1. Los productos del capítulo
u, v, w = np.array([2, 1, 0]), np.array([0, 1, 3]), np.array([1, 0, 1])
c = np.cross(u, v)
print("u x v =", c, " longitud =", np.linalg.norm(c))
print("u . (u x v), v . (u x v) =", u @ c, v @ c)
print("producto mixto u . (v x w) =", u @ np.cross(v, w), " det =", round(np.linalg.det(np.array([u, v, w]).T)))

# distancia entre las rectas alabeadas del capítulo
d1, d2, p = np.array([1, 2, 2]), np.array([2, 1, -2]), np.array([3, 0, 0])
n = np.cross(d1, d2)
print("distancia entre alabeadas =", abs(p @ n) / np.linalg.norm(n))

# 2. Una nube de puntos cerca del plano z = 0.5x - 0.3y + 1
rng = np.random.default_rng(2024)
N = 30
x, y = rng.uniform(-3, 3, N), rng.uniform(-3, 3, N)
z = 0.5 * x - 0.3 * y + 1 + rng.normal(0, 0.5, N)

# 3. Mínimos cuadrados: z ~ a x + b y + c
A = np.column_stack([x, y, np.ones(N)])
coef, _, rango, _ = np.linalg.lstsq(A, z, rcond=None)
a, b, c0 = coef
print(f"plano ajustado: z = {a:.3f} x {b:+.3f} y {c0:+.3f}   (rango de A: {rango})")

# 4. Los residuos son ortogonales a cada columna de A
r = z - A @ coef
print("A^T r =", np.round(A.T @ r, 12))
print("r . (A coef) =", round(float(r @ (A @ coef)), 12))
print("||z||^2 =", round(float(z @ z), 6), " ||A coef||^2 + ||r||^2 =", round(float((A @ coef) @ (A @ coef) + r @ r), 6))

# 5. Es una proyección: P = A (A^T A)^-1 A^T lleva z a A coef
P = A @ np.linalg.inv(A.T @ A) @ A.T
print("P z = A coef:", np.allclose(P @ z, A @ coef), "  P P = P:", np.allclose(P @ P, P))

# 6. Cualquier otro plano deja una suma de cuadrados mayor
for d in ([0.1, 0, 0], [0, -0.1, 0], [0, 0, 0.2]):
    otro = z - A @ (coef + np.array(d))
    print("plano cambiado", d, "-> suma de cuadrados", round(float(otro @ otro), 4), ">", round(float(r @ r), 4))
```

2. Córrelo:

```
# Windows
python plano_ajuste.py

# macOS y Linux
python3 plano_ajuste.py
```

En esta máquina, la salida fue:

```
u x v = [ 3 -6  2]  longitud = 7.0
u . (u x v), v . (u x v) = 0 0
producto mixto u . (v x w) = 5  det = 5
distancia entre alabeadas = 2.0
plano ajustado: z = 0.506 x -0.356 y +1.032   (rango de A: 3)
A^T r = [0. 0. 0.]
r . (A coef) = 0.0
||z||^2 = 60.585648  ||A coef||^2 + ||r||^2 = 60.585648
P z = A coef: True   P P = P: True
plano cambiado [0.1, 0, 0] -> suma de cuadrados 4.4668 > 3.5297
plano cambiado [0, -0.1, 0] -> suma de cuadrados 4.2593 > 3.5297
plano cambiado [0, 0, 0.2] -> suma de cuadrados 4.7297 > 3.5297
```

3. Cambia la semilla `2024`, el ruido `0.5` o `N` y vuelve a correrlo. Para ver vectores y planos mientras tanto, abre [GeoGebra 3D](https://www.geogebra.org/3d).

**Qué observar:** `A^T r` sale cero (hasta el redondeo): el vector de residuos es perpendicular a cada columna de $A$, la columna de unos, la de $x$ y la de $y$. Esa es la condición del [Teorema 6.16](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#c06-proyeccion-plano), y por eso $\lVert\vec z\rVert^2=\lVert A\hat x\rVert^2+\lVert\vec r\rVert^2$, un Pitágoras en $\mathbb R^{30}$. $P$ cumple $P^2=P$: proyectar dos veces es proyectar una, la marca de una proyección. Y moviendo cualquier coeficiente sube la suma de cuadrados. Cambia la semilla, el ruido o $N$ y mira que lo ortogonal siempre se cumple.

> **En la práctica.** **Normales, volúmenes y planos en la tecnología.** En los gráficos por computador y los motores de videojuegos, cada cara de una malla es un triángulo, su normal sale de un producto vectorial y el brillo de la cara es un producto escalar de esa normal con la dirección de la luz; las caras cuya normal mira de espaldas a la cámara no se dibujan. En el diseño asistido por computador (CAD, *computer-aided design*) y en la impresión 3D el orden de los vértices de cada triángulo (su orientación) dice cuál es el exterior del sólido. En robótica, el torque de una fuerza es el producto vectorial $\vec r\times\vec F$. En el sistema de posicionamiento global (GPS, *Global Positioning System*), restar las ecuaciones de dos esferas da un plano, y la posición sale de intersecar planos. Y la visión por computador ajusta planos por mínimos cuadrados a nubes de puntos de un escáner láser para hallar el suelo o una pared.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Calcula $\vec u\times\vec v$ para $\vec u=(1,2,3)$ y $\vec v=(2,-1,1)$, comprueba que es perpendicular a los dos y da el área del paralelogramo.

**Pista.** Aplica la fórmula [(6.1)](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#eq:c06-vectorial) y haz dos productos escalares.

**Solución.** $\vec u\times\vec v=(2\cdot1-3\cdot(-1),\ 3\cdot2-1\cdot1,\ 1\cdot(-1)-2\cdot2)=(5,5,-5)$. Los productos escalares son $5+10-15=0$ y $10-5-5=0$. El área es $\lVert(5,5,-5)\rVert=5\sqrt3\approx8{,}66$.

**Ejercicio 6.2** ★☆☆. Halla el área del triángulo de vértices $P=(1,0,0)$, $Q=(0,2,0)$ y $R=(0,0,3)$, y el volumen del tetraedro $OPQR$, con $O$ el origen.

**Pista.** Usa $\tfrac12\lVert\overrightarrow{PQ}\times\overrightarrow{PR}\rVert$. Para el volumen, $\tfrac16\lvert[\overrightarrow{OP},\overrightarrow{OQ},\overrightarrow{OR}]\rvert$.

**Solución.** $\overrightarrow{PQ}\times\overrightarrow{PR}=(6,3,2)$, de longitud $7$: el área es $7/2$. El determinante de $(1,0,0),(0,2,0),(0,0,3)$ es $6$, así que el volumen es $1$.

**Ejercicio 6.3** ★☆☆. Escribe la ecuación cartesiana del plano que pasa por $(1,2,3)$ y tiene normal $(2,-1,4)$, y da la distancia del origen a ese plano.

**Pista.** $D=\vec n\cdot P_0$. La distancia del origen es $\lvert D\rvert/\lVert\vec n\rVert$.

**Solución.** $D=2-2+12=12$: el plano es $2x-y+4z=12$. La distancia es $12/\sqrt{21}\approx2{,}62$.

**Ejercicio 6.4** ★★☆. Halla la ecuación del plano por $A=(1,2,3)$, $B=(2,0,1)$ y $C=(0,1,1)$.

**Pista.** Calcula $\overrightarrow{AB}\times\overrightarrow{AC}$.

**Solución.** $\overrightarrow{AB}=(1,-2,-2)$ y $\overrightarrow{AC}=(-1,-1,-2)$. Su producto es $(2,4,-3)$, el plano es $2x+4y-3z=D$ y con $A$: $D=2+8-9=1$. Plano: $2x+4y-3z=1$; $B$ da $4+0-3=1$ y $C$ da $0+4-3=1$.

**Ejercicio 6.5** ★★☆. Halla el ángulo entre los planos $x+2y-2z=4$ y $2x+y+2z=1$, y entre la recta de dirección $(1,1,1)$ y el plano $2x-y+z=4$.

**Pista.** Entre planos, coseno con las normales. Entre recta y plano, seno con la dirección y la normal.

**Solución.** Normales $(1,2,-2)$ y $(2,1,2)$: producto escalar $2+2-4=0$, así que son perpendiculares: $\theta=90^\circ$. Con la recta: $\vec d\cdot\vec n=2-1+1=2$, $\lVert\vec d\rVert=\sqrt3$, $\lVert\vec n\rVert=\sqrt6$, $\operatorname{sen}\varphi=2/\sqrt{18}\approx0{,}471$ y $\varphi\approx28{,}1^\circ$.

**Ejercicio 6.6** ★★☆. Las rectas $r:\ X=(0,0,0)+t(1,0,0)$ y $s:\ X=(0,0,3)+t(0,1,1)$ ¿se cortan, son paralelas o alabeadas? Halla su distancia.

**Pista.** Calcula $\vec d_1\times\vec d_2$ y el producto mixto con $P_2-P_1$.

**Solución.** $\vec d_1\times\vec d_2=(0,-1,1)\neq\vec0$, no son paralelas. $(P_2-P_1)\cdot(0,-1,1)=3\neq0$, no se cortan: son alabeadas. La distancia es $3/\sqrt2\approx2{,}12$.

**Ejercicio 6.7** ★★★. Demuestra que $\lvert\vec u\cdot\vec v\rvert^2+\lVert\vec u\times\vec v\rVert^2=\lVert\vec u\rVert^2\lVert\vec v\rVert^2$ y úsala para probar que $\lvert\vec u\cdot\vec v\rvert\le\lVert\vec u\rVert\lVert\vec v\rVert$ en $\mathbb R^3$.

**Pista.** Escribe $\vec u\cdot\vec v$ y $\lVert\vec u\times\vec v\rVert$ con el ángulo y suma los cuadrados.

**Solución.** $(\lVert\vec u\rVert\lVert\vec v\rVert\cos\theta)^2+(\lVert\vec u\rVert\lVert\vec v\rVert\operatorname{sen}\theta)^2=\lVert\vec u\rVert^2\lVert\vec v\rVert^2$ por $\cos^2+\operatorname{sen}^2=1$. Como $\lVert\vec u\times\vec v\rVert^2\ge0$, queda $\lvert\vec u\cdot\vec v\rvert^2\le\lVert\vec u\rVert^2\lVert\vec v\rVert^2$, y se saca la raíz.

**Ejercicio 6.8** ★★★. Sea $A$ la matriz de columnas $(1,1,1)$ y $(0,1,2)$, y $\vec b=(1,3,2)$. Halla la proyección ortogonal de $\vec b$ sobre el plano de las columnas y comprueba que el residuo es perpendicular a ambas.

**Pista.** Resuelve las ecuaciones normales $A^{\mathsf T}A\hat x=A^{\mathsf T}\vec b$ (un sistema de $2\times2$).

**Solución.** $A^{\mathsf T}A=\begin{pmatrix}3&3\\3&5\end{pmatrix}$ y $A^{\mathsf T}\vec b=(6,7)$. De $3x_1+3x_2=6$ y $3x_1+5x_2=7$: $x_2=\tfrac12$, $x_1=\tfrac32$. Entonces $\vec p=\tfrac32(1,1,1)+\tfrac12(0,1,2)=(\tfrac32,2,\tfrac52)$ y $\vec r=\vec b-\vec p=(-\tfrac12,1,-\tfrac12)$. Se tiene $\vec r\cdot(1,1,1)=0$ y $\vec r\cdot(0,1,2)=1-1=0$.

## Con la IA

### Prompt para la IA: Ver el producto vectorial con la mano

```
Explícame el producto vectorial de $(2,1,0)$ y $(0,1,3)$ sin dar la fórmula primero: con la regla de la mano derecha, el área del paralelogramo y una figura que yo pueda imaginar. Después dame tres pares de vectores, de uno en uno, y espera mi cálculo del resultado, su longitud y su sentido antes de corregirme.
```

### Prompt para la IA: Revisar mi distancia entre rectas

```
Voy a pasarte dos rectas del espacio en forma paramétrica y mi cálculo de su distancia. No me lo resuelvas: dime si me equivoqué al decidir si son paralelas, se cortan o son alabeadas, y si el producto mixto o la norma del producto vectorial están bien. Después dame otro par de rectas alabeadas con una distancia entera para que lo intente yo.
```

## La idea clave

El producto escalar mide ángulos y proyecciones, el vectorial da a la vez una dirección perpendicular y un área, y el mixto, un volumen con signo; de la normal $\vec n$ de un plano y de la dirección $\vec d$ de una recta salen sus ecuaciones, sus ángulos y sus distancias, incluida la perpendicular común de dos rectas alabeadas. Y ajustar un plano a una nube de puntos es proyectar ortogonalmente: el error es perpendicular a lo que genera el ajuste.

## Pruébate

### Pruébate

- **¿Qué vale $\vec e_2\times\vec e_1$ y por qué no es $\vec e_3$?**
  Respuesta: $-\vec e_3$: el producto vectorial es anticonmutativo; con el orden invertido el sentido de la mano derecha se da vuelta.
- **Si $\vec u\times\vec v=\vec0$ con ambos vectores no nulos, ¿qué se sabe de $\vec u$ y $\vec v$?**
  Respuesta: Que son paralelos, porque $\lVert\vec u\times\vec v\rVert=\lVert\vec u\rVert\lVert\vec v\rVert\operatorname{sen}\theta=0$ obliga a $\theta=0^\circ$ o $180^\circ$.
- **¿Qué dice que el producto mixto de tres vectores sea $0$?**
  Respuesta: Que son coplanares: el paralelepípedo se aplasta y su volumen es cero.
- **¿Cuál es la normal del plano $3x-2y+z=7$ y cuál la distancia del origen al plano?**
  Respuesta: La normal es $(3,-2,1)$ y la distancia es $7/\sqrt{14}\approx1{,}87$.
- **¿Por qué el ángulo entre una recta y un plano usa el seno y el de dos planos, el coseno?**
  Respuesta: Porque los planos se miden con sus normales, que forman el mismo ángulo; la recta forma con la normal el complemento del ángulo con el plano.
- **¿Por qué el residuo de mínimos cuadrados es perpendicular a las columnas de $A$?**
  Respuesta: Porque el ajuste es la proyección ortogonal del vector de datos sobre el subespacio de las columnas, y el residuo es la parte que sobra, perpendicular a él.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué el producto vectorial, como vector, solo existe en $\mathbb R^3$ (y, de otra manera, en $\mathbb R^7$)?
   Pista: busca «producto vectorial dimensión siete octoniones».
2. ¿Qué es el producto cuña y cómo generaliza el producto vectorial a cualquier dimensión?
   Pista: busca «producto exterior wedge product bivector».
3. ¿Cómo se resuelven en la práctica los mínimos cuadrados sin formar $A^{\mathsf T}A$, y por qué esa matriz puede dar problemas numéricos?
   Pista: busca «mínimos cuadrados factorización QR número de condición».
4. ¿Qué cambia si en vez de las distancias verticales se minimizan las distancias perpendiculares al plano?
   Pista: busca «total least squares plano mejor ajuste SVD».
5. ¿Qué hacer cuando algunos puntos son errores groseros, que arrastran el plano de mínimos cuadrados?
   Pista: busca «RANSAC ajuste de plano valores atípicos».

## Para saber más

### Para saber más

- [GeoGebra 3D](https://www.geogebra.org/3d) · la herramienta gratuita, en el navegador, para dibujar vectores, planos y rectas en el espacio
- [Producto vectorial (3Blue1Brown)](https://www.3blue1brown.com/lessons/cross-products) · la lección visual del producto vectorial y su relación con el determinante, en inglés
- [Cross product (Wikipedia)](https://en.wikipedia.org/wiki/Cross_product) · propiedades, historia y generalizaciones, en inglés
- [Triple product (Wikipedia)](https://en.wikipedia.org/wiki/Triple_product) · el producto mixto y su interpretación como volumen, en inglés
- [Skew lines (Wikipedia)](https://en.wikipedia.org/wiki/Skew_lines) · rectas alabeadas y la fórmula de su distancia, en inglés
- [numpy.linalg.lstsq](https://numpy.org/doc/stable/reference/generated/numpy.linalg.lstsq.html) · la documentación de la función de mínimos cuadrados de la práctica, en inglés
