---
titulo: "Cuádricas y sistemas de coordenadas en el espacio"
curso: "Geometría"
posicion: "Capítulo 07 de 11"
url: https://aaramirez.github.io/mate-geometria/07-cuadricas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cuádricas y sistemas de coordenadas en el espacio

*Una antena parabólica, una torre de enfriamiento, un balón de fútbol americano y una silla de montar son superficies distintas con algo en común: cada una es el conjunto de puntos que cumplen una ecuación de segundo grado en x, y, z. Son las cuádricas, las primas en el espacio de las cónicas. Se reconocen cortándolas con planos, porque cada corte es una cónica, y algunas, sorprendentemente, están hechas de rectas. Al final, el capítulo cambia de lenguaje: cilíndricas y esféricas, las coordenadas en que una esfera o un cilindro se escriben con una sola ecuación.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-geometria/07-cuadricas.html.

El material de Matemática está en proceso de curado: puede tener errores.

## La esfera, su plano tangente y los planos secantes

Una pelota de playa es la superficie más simple del espacio: todos sus puntos están a la misma distancia del centro. Esa frase ya es la ecuación. La distancia entre dos puntos del espacio sale de aplicar Pitágoras dos veces ([Teorema 1.22](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-pitagoras), [capítulo 6](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html)), y de ahí:

**Definición 7.1** (esfera). La **esfera** (*sphere*) de centro $C=(x_0,y_0,z_0)$ y radio $r>0$ es el conjunto de los puntos $X=(x,y,z)$ con $CX=r$, es decir,

$$
(x-x_0)^2+(y-y_0)^2+(z-z_0)^2=r^2.\tag{7.1}
$$

Es el análogo de la circunferencia ([capítulo 2](https://aaramirez.github.io/mate-geometria/02-circunferencia.html)) con una variable más. Contraejemplo: $x^2+y^2+z^2+1=0$ no tiene ningún punto, porque la suma de cuadrados no es negativa; y $x^2+y^2+z^2=0$ tiene un solo punto, el origen. Para reconocer una esfera en una ecuación desordenada se completan cuadrados, como en el [capítulo 5](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html):

**Ejemplo 7.2** (reconocer una esfera). En $x^2+y^2+z^2-2x+4y-6z-2=0$ se agrupa: $(x-1)^2-1+(y+2)^2-4+(z-3)^2-9-2=0$, o sea $(x-1)^2+(y+2)^2+(z-3)^2=16$. Es la esfera de centro $(1,-2,3)$ y radio $4$.

Un plano puede relacionarse con una esfera de tres maneras: la corta (plano **secante**, *secant plane*), la roza o la deja de lado. La que roza es la **tangente** (*tangent plane*). Para una circunferencia, la tangente es perpendicular al radio ([Definición 2.11](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-tangente)); aquí pasa lo mismo, y es lo que la define de verdad.

**Proposición 7.3** (plano tangente a una esfera). Sea $P_0$ un punto de la esfera de centro $C$ y radio $r$. El plano por $P_0$ perpendicular al radio $CP_0$ toca la esfera solo en $P_0$, y su ecuación es

$$
(P_0-C)\cdot(X-P_0)=0.\tag{7.2}
$$

La idea: cualquier otro punto del plano forma con el centro un triángulo rectángulo en $P_0$, y la hipotenusa es más larga que el radio. Aquí van los dos caminos.

**Demostración · [Proposición 7.3](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#c07-tangente).** *Con la geometría de Euclides.* Sea $X\neq P_0$ un punto del plano. El triángulo $\triangle CP_0X$ tiene ángulo recto en $P_0$, así que por Pitágoras $CX^2=CP_0^2+P_0X^2=r^2+P_0X^2>r^2$. Entonces $X$ queda fuera de la esfera y el único punto en común es $P_0$.

*Con vectores.* El plano que pasa por $P_0$ con vector normal $\vec n=P_0-C$ tiene la ecuación $\vec n\cdot(X-P_0)=0$. Como $X-C=(X-P_0)+(P_0-C)$, para $X$ en el plano se tiene $(P_0-C)\cdot(X-C)=\vec n\cdot(X-P_0)+\lVert\vec n\rVert^2=r^2$. Con $C=(x_0,y_0,z_0)$ y $P_0=(p,q,s)$ es $(p-x_0)(x-x_0)+(q-y_0)(y-y_0)+(s-z_0)(z-z_0)=r^2$: la ecuación de la esfera con un factor de cada cuadrado sustituido por las coordenadas de $P_0$. $\blacksquare$

∎

Ejemplo: en $x^2+y^2+z^2=25$ el punto $P_0=(3,4,0)$ está en la esfera ($9+16=25$) y el plano tangente es $3x+4y+0z=25$.

Si el plano no es tangente, o corta o no toca. Todo depende de la distancia $d$ del centro al plano, que se calcula como en el [capítulo 6](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html) ([Teorema 6.13](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html#c06-dist-plano)).

**Proposición 7.4** (planos secantes). Un plano a distancia $d$ del centro de una esfera de radio $r$ la corta en una circunferencia de radio $\rho=\sqrt{r^2-d^2}$ y de centro el pie de la perpendicular desde $C$, si $d<r$; la toca en un punto si $d=r$; y no la toca si $d>r$.

**Demostración · [Proposición 7.4](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#c07-secante).** Sea $F$ el pie de la perpendicular desde $C$ al plano, de modo que $CF=d$. Para $X$ en el plano, el triángulo $\triangle CFX$ es rectángulo en $F$ y $CX^2=d^2+FX^2$. El punto $X$ está en la esfera si y solo si $CX^2=r^2$, o sea si $FX^2=r^2-d^2$. Eso es una circunferencia de centro $F$ y radio $\sqrt{r^2-d^2}$ en el plano si $r^2>d^2$, el punto $F$ si $r^2=d^2$, y nada si $r^2<d^2$. $\blacksquare$

∎

*Diagrama: **La esfera, el plano tangente y el plano secante.** A la izquierda, en perspectiva: la esfera de centro $O$, el plano tangente en el polo norte $P$ (toca en un solo punto) y un plano secante horizontal que la corta en una circunferencia de radio $\rho$. A la derecha, el corte vertical: la tangente es perpendicular al radio y el triángulo rectángulo con catetos $d$ y $\rho$ e hipotenusa $r$ da $\rho^2=r^2-d^2$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#07-diagrama-1))

**Ejemplo 7.5** (un plano que corta la esfera). La esfera $x^2+y^2+z^2=25$ y el plano $2x+y+2z=9$. La distancia del origen al plano es $9/\sqrt{4+1+4}=3<5$, así que se cortan en una circunferencia de radio $\sqrt{25-9}=4$ con centro el pie de la perpendicular, $3\cdot(2,1,2)/3=(2,1,2)$. Comprobación: $(2,1,2)$ está en el plano ($4+1+4=9$) y no en la esfera ($9\ne25$), como debe ser: es el centro de la circunferencia, no un punto de ella.

## Elipsoide, hiperboloide de una y de dos hojas, paraboloide elíptico e hiperbólico

Una **cuádrica** (*quadric surface*) es el conjunto de puntos del espacio que cumplen una ecuación polinómica de segundo grado en $x$, $y$, $z$. Es lo que una cónica es en el plano. Como en el [capítulo 5](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html), una traslación y una rotación de los ejes eliminan los términos lineales y los cruzados ($xy$, $xz$, $yz$) y dejan ecuaciones muy simples, las **canónicas**. Esa reducción en el espacio usa la misma matriz simétrica y sus valores propios, y la teoría general está en [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/temario.html); aquí se parte de las formas ya reducidas, con semiejes $a$, $b$, $c>0$. Son siete, y la figura 2 las muestra juntas con un cilindro, que se verá en su sección.

*Diagrama: **Las cuádricas canónicas, lado a lado.** En alambre y con los ejes: la esfera, el elipsoide, los dos hiperboloides, el cono, los dos paraboloides y un cilindro elíptico, cada una con su ecuación. El signo menos de las ecuaciones con centro marca el eje de la superficie.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#07-diagrama-2))

- **Elipsoide** (*ellipsoid*): $\dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}+\dfrac{z^2}{c^2}=1$. Es una esfera estirada o achatada con factores $a$, $b$, $c$ en cada eje; con $a=b=c=r$ es la esfera, y con dos semiejes iguales es un elipsoide de revolución. Está encerrado en la caja $|x|\le a$, $|y|\le b$, $|z|\le c$.
- **Hiperboloide de una hoja** (*hyperboloid of one sheet*): $\dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}-\dfrac{z^2}{c^2}=1$. Es de una sola pieza, con una cintura elíptica en $z=0$ y que se abre hacia arriba y hacia abajo; su eje es el de la variable con signo menos.
- **Hiperboloide de dos hojas** (*hyperboloid of two sheets*): $\dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}-\dfrac{z^2}{c^2}=-1$. Son dos cuencos, uno arriba y otro abajo, con vértices en $(0,0,\pm c)$ y nada en la franja $|z|<c$.
- **Cono** (*cone*): $\dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}=\dfrac{z^2}{c^2}$, con vértice en el origen. Es el caso entre los dos hiperboloides: si en $\frac{x^2}{a^2}+\frac{y^2}{b^2}-\frac{z^2}{c^2}=d$ se hace $d=1$ sale la hoja única, con $d=0$ el cono y con $d=-1$ las dos hojas.
- **Paraboloide elíptico** (*elliptic paraboloid*): $z=\dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}$, un cuenco con vértice en el origen. Es el de una antena parabólica cuando $a=b$.
- **Paraboloide hiperbólico** (*hyperbolic paraboloid*): $z=\dfrac{x^2}{a^2}-\dfrac{y^2}{b^2}$, la silla de montar. Sube en una dirección y baja en la perpendicular; el origen es el **punto de silla** (*saddle point*).

**Ejemplo 7.6** (decir qué es). La ecuación $4x^2+9y^2-36z^2=36$ se divide entre 36: $\dfrac{x^2}{9}+\dfrac{y^2}{4}-z^2=1$. Tiene un menos y el lado derecho es $1$: es un hiperboloide de una hoja de eje $z$, con $a=3$, $b=2$, $c=1$. Con $-1$ a la derecha sería de dos hojas.

## Representar con trazas y curvas de nivel

Una superficie del espacio no cabe en una hoja, y casi nadie puede imaginarla de golpe. El truco es el de una tomografía: cortarla por planos y mirar las curvas que salen.

**Definición 7.7** (traza). La **traza** (*trace*) de una superficie con un plano es la curva en que se cortan. Las trazas con los planos coordenados ($x=0$, $y=0$, $z=0$) y con los paralelos a ellos ($z=k$, por ejemplo) son las que se usan para dibujar.

Cuando la superficie es la gráfica de $z=f(x,y)$, la traza con $z=k$, vista desde arriba en el plano $xy$, es la **curva de nivel** (*level curve*, *contour line*) $f(x,y)=k$: exactamente las líneas de un mapa topográfico, donde cada una une los puntos a la misma altura. Lo bueno de las cuádricas es que sus trazas son siempre cónicas:

**Proposición 7.8** (las trazas son cónicas). Al cortar una cuádrica canónica con un plano paralelo a un plano coordenado sale una cónica, posiblemente degenerada (un punto, dos rectas o el conjunto vacío).

**Demostración · [Proposición 7.8](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#c07-trazas).** Se sustituye $z=k$ (o $x=k$, o $y=k$) en la ecuación canónica. Queda una ecuación de segundo grado en las otras dos variables, sin término cruzado, que es una cónica en su forma reducida ([Teorema 4.6](https://aaramirez.github.io/mate-geometria/04-conicas.html#c04-canonicas)): una elipse, una hipérbola o una parábola, o un caso degenerado cuando el lado derecho se anula o tiene el signo contrario. Por ejemplo, en el hiperboloide de una hoja, $z=k$ da $\frac{x^2}{a^2}+\frac{y^2}{b^2}=1+\frac{k^2}{c^2}$, una elipse de semiejes $a\sqrt{1+k^2/c^2}$ y $b\sqrt{1+k^2/c^2}$; y $y=0$ da $\frac{x^2}{a^2}-\frac{z^2}{c^2}=1$, una hipérbola. $\blacksquare$

∎

Los nombres y las formas de las cónicas están en el [capítulo 4](https://aaramirez.github.io/mate-geometria/04-conicas.html); aquí solo se usan. La figura 3 recoge qué sale en cada superficie, y de ahí viene la regla para reconocerlas.

*Diagrama: **Qué cónica sale al cortar.** Para cada cuádrica, la curva con el plano horizontal $z=k$ (y cómo cambia con $k$) y con el plano vertical $y=0$. Las dos hojas del hiperboloide no tienen puntos entre $z=-c$ y $z=c$; el cono da un punto en $k=0$; el paraboloide elíptico no tiene puntos por debajo del vértice.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#07-diagrama-3))

Un detalle útil del hiperboloide de dos hojas: en $|k|=c$ la traza es el punto $(0,0,\pm c)$, el vértice, y solo para $|k|>c$ es una elipse que crece.

Las curvas de nivel cuentan más de lo que parece: **cuánto se separan** dice qué tan empinada es la superficie, como en un mapa de montaña.

*Diagrama: **Curvas de nivel de tres superficies.** Para el paraboloide $z=x^2+y^2$ salen circunferencias de radio $\sqrt k$ que se juntan hacia afuera (sube cada vez más rápido); para el cono, circunferencias de radio $k$ igualmente espaciadas (sube a ritmo constante); para la silla, hipérbolas con $z>0$ en azul y $z<0$ en naranja, y dos rectas en $z=0$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#07-diagrama-4))

La derivada y el gradiente, que miden esa pendiente con exactitud, son de [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/temario.html).

Con trazas se reconoce una cuádrica: si las curvas $z=k$ son elipses y $y=0$ da hipérbolas, es un hiperboloide de una hoja (o de dos si hay una franja vacía); si $z=k$ son elipses y las otras son parábolas, es un paraboloide elíptico; y así. La figura 5 lo resume como un árbol de decisión, que además cubre cilindros y conos. Con términos cruzados la regla sigue valiendo: la parte cuadrática $ax^2+by^2+cz^2+2dxy+2exz+2fyz$ es $\vec x^{\mathsf T}M\vec x$ con una matriz simétrica $M$ de $3\times3$, y los signos de sus valores propios son los signos de $x^2$, $y^2$, $z^2$ una vez girados los ejes; con ellos se cuenta como en la figura 5.

*Diagrama: **Reconocer una cuádrica por los signos.** Sin términos cruzados: si hay un término lineal en $z$, son los paraboloides (mismo signo en $x^2$ e $y^2$: elíptico; signos opuestos: hiperbólico). Si falta un cuadrado, es un cilindro. Si están los tres y el lado derecho es cero, el cono (o un punto, si los tres signos son iguales). Si no es cero, se cuenta cuántos signos coinciden con el suyo: tres, elipsoide; dos, hiperboloide de una hoja; uno, de dos hojas; ninguno, vacío.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#07-diagrama-5))

> **Laboratorio interactivo: Galería de cuádricas: mueve los coeficientes y los signos de la ecuación canónica y mira la superficie y sus trazas en los planos coordenados**
>
> Elige un ejemplo o cambia los signos de $x^2$, $y^2$ y $z^2$, el lado derecho $d$ y los semiejes $a$, $b$, $c$. La página dice qué cuádrica es y qué curva sale con cada plano coordenado (curvas de colores sobre la superficie). Con el deslizador del plano $z=k$ (línea gris) mira cómo la traza cambia de elipse a punto o a nada. Prueba con $d=1$, $0$ y $-1$ y los signos $(+,+,-)$: es la serie hoja única, cono y dos hojas.
>
> Arrastra sobre la figura para girar la vista (o usa el deslizador «Girar la vista»). Elige un ejemplo, o cambia los signos, el lado derecho y los semiejes y mira qué superficie resulta.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/07-cuadricas.html#07-lab-1

## Cilindros, superficies cónicas y superficies de revolución

Hay tres maneras de generar una superficie moviendo una recta o una curva, y tres de las cuádricas aparecen en ellas.

**Definición 7.9** (cilindro). Un **cilindro** (*cylinder*) es la superficie formada por todas las rectas paralelas a una dirección dada (las **generatrices**, *generatrix*) que cortan una curva plana, la **directriz** (*directrix*).

**Proposición 7.10** (ecuación de un cilindro). Una ecuación en que falta una de las variables, por ejemplo $F(x,y)=0$, es un cilindro de generatrices paralelas al eje de la variable que falta, el eje $z$, con directriz la curva $F(x,y)=0$ del plano $xy$.

**Demostración · [Proposición 7.10](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#c07-cil-ec).** Un punto $(x,y,z)$ cumple $F(x,y)=0$ si y solo si $(x,y)$ está en la curva, sea cual sea $z$. Por eso cada punto $(x_0,y_0,z_0)$ de la superficie arrastra consigo toda la recta vertical $(x_0,y_0,z)$. $\blacksquare$

∎

Así, $x^2/a^2+y^2/b^2=1$ es un cilindro elíptico, $x^2/a^2-y^2/b^2=1$ uno hiperbólico y $y^2=4px$ uno parabólico. Una misma ecuación dice cosas distintas según el espacio: $x^2+y^2=1$ es una circunferencia en el plano y un cilindro en el espacio.

**Definición 7.11** (superficie cónica). Una **superficie cónica** es la formada por todas las rectas que pasan por un punto fijo, el **vértice**, y cortan una curva dada.

Los conos de este capítulo son los de vértice en el origen. Hay una prueba rápida de que una ecuación es un cono:

**Proposición 7.12** (las ecuaciones homogéneas son conos). Si todos los términos de $F(x,y,z)=0$ tienen el mismo grado $m$ (se dice que $F$ es **homogénea**, *homogeneous*), la superficie es una superficie cónica de vértice el origen.

**Demostración · [Proposición 7.12](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#c07-homogenea).** Si $P=(x,y,z)$ cumple $F(P)=0$, entonces para cualquier número $t$ se tiene $F(tx,ty,tz)=t^mF(x,y,z)=0$. Así, toda la recta $\{tP\}$ por el origen y por $P$ está en la superficie. $\blacksquare$

∎

Por eso $\frac{x^2}{a^2}+\frac{y^2}{b^2}-\frac{z^2}{c^2}=0$ es un cono (todos sus términos son de grado 2) y $=1$ no lo es. Cortar este cono con un plano es lo que se hizo en el [capítulo 4](https://aaramirez.github.io/mate-geometria/04-conicas.html): las cuatro cónicas. Con las trazas es lo mismo, pero algebraico.

**Definición 7.13** (superficie de revolución). Una **superficie de revolución** (*surface of revolution*) es la que se obtiene al girar una curva plana, el **perfil**, alrededor de una recta de su plano, el **eje**.

**Proposición 7.14** (ecuación de una superficie de revolución). Si el perfil es la curva $x=g(z)\ge0$ del plano $xz$ y gira alrededor del eje $z$, la superficie tiene la ecuación $x^2+y^2=g(z)^2$. En general, basta cambiar $x$ por $\sqrt{x^2+y^2}$ en la ecuación del perfil.

**Demostración · [Proposición 7.14](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#c07-rev).** Un punto $(x,y,z)$ está a la altura $z$ y a distancia $\rho=\sqrt{x^2+y^2}$ del eje. Al girarlo alrededor del eje hasta el plano $xz$ llega a $(\rho,0,z)$, y ese punto debe estar en el perfil: $\rho=g(z)$. Elevar al cuadrado da la ecuación. $\blacksquare$

∎

Con esta regla, las cuádricas de revolución salen del perfil que se les adivine:

| Perfil en el plano $xz$ | Eje | Superficie |
|---|---|---|
| recta $x=r$ | $z$ | cilindro $x^2+y^2=r^2$ |
| recta $x=mz$ | $z$ | cono $x^2+y^2=m^2z^2$ |
| circunferencia $x^2+z^2=r^2$ | $z$ | esfera |
| elipse $\frac{x^2}{a^2}+\frac{z^2}{c^2}=1$ | $z$ | elipsoide de revolución $\frac{x^2+y^2}{a^2}+\frac{z^2}{c^2}=1$ |
| hipérbola $\frac{x^2}{a^2}-\frac{z^2}{c^2}=1$ | $z$ | hiperboloide de una hoja |
| la misma hipérbola | $x$ | hiperboloide de dos hojas $\frac{x^2}{a^2}-\frac{y^2+z^2}{c^2}=1$ |
| parábola $z=x^2/a^2$ | $z$ | paraboloide $z=\frac{x^2+y^2}{a^2}$ |

Una cuádrica canónica con dos semiejes iguales es de revolución alrededor del eje restante (en los paraboloides, con $a=b$ y eje $z$). No toda superficie de revolución es una cuádrica: el **toro** (*torus*), que sale de girar una circunferencia que no toca el eje, es $\bigl(\sqrt{x^2+y^2}-R\bigr)^2+z^2=r^2$, de grado 4.

*Diagrama: **Tres maneras de generar una superficie.** Un cilindro: rectas paralelas apoyadas en una directriz. Un cono: rectas por un vértice apoyadas en la misma curva. Una de revolución: un perfil que gira alrededor del eje y deja circunferencias horizontales.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#07-diagrama-6))

> **Laboratorio interactivo: Superficie de revolución: dibuja un perfil, gíralo alrededor de un eje y mira la superficie con la ecuación que resulta**
>
> Arrastra los seis puntos del perfil (en el plano de la distancia al eje $\rho$ y la altura $z$) y mira la superficie que barre al girar alrededor del eje $z$; el deslizador del giro la deja a medio hacer y el de $z=k$ muestra la circunferencia de la sección con sus radios. La lista tiene perfiles ya elegidos (recta, semicircunferencia, hipérbola, parábola, circunferencia desplazada) con la ecuación de la superficie que resulta.
>
> A la izquierda, arrastra los seis puntos naranjas del perfil (con «Dibujado por ti»); a la derecha, arrastra para girar la vista. El deslizador «Giro barrido» deja la superficie a medio hacer.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/07-cuadricas.html#07-lab-4

## Superficies regladas: el hiperboloide de una hoja hecho de rectas

Un cilindro y un cono están hechos de rectas, y no sorprende. Lo sorprendente es que dos superficies que parecen curvas por todos lados también.

**Definición 7.15** (superficie reglada). Una superficie es **reglada** (*ruled surface*) si por cada uno de sus puntos pasa una recta contenida por entero en ella.

**Teorema 7.16** (el hiperboloide de una hoja es reglado). El hiperboloide de una hoja $\frac{x^2}{a^2}+\frac{y^2}{b^2}-\frac{z^2}{c^2}=1$ contiene dos familias de rectas, $\{r_\lambda\}$ y $\{s_\mu\}$, y por cada punto pasa una recta de cada familia.

La idea es factorizar: $\frac{x^2}{a^2}-\frac{z^2}{c^2}$ es una diferencia de cuadrados, y $1-\frac{y^2}{b^2}$ también; igualar los dos productos mediante una razón $\lambda$ da dos planos cuya intersección es una recta.

**Demostración · [Teorema 7.16](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#c07-hiperboloide-reglado).** Se escribe la ecuación como

$$
\Bigl(\frac xa-\frac zc\Bigr)\Bigl(\frac xa+\frac zc\Bigr)=\Bigl(1-\frac yb\Bigr)\Bigl(1+\frac yb\Bigr).\tag{7.3}
$$

Para cada $\lambda\neq0$, la recta $r_\lambda$ es la intersección de los dos planos

$$
\frac xa-\frac zc=\lambda\Bigl(1-\frac yb\Bigr),\qquad \lambda\Bigl(\frac xa+\frac zc\Bigr)=1+\frac yb.
$$

(Sus normales no son proporcionales, así que los planos se cortan en una recta.) Si un punto cumple las dos igualdades, al multiplicarlas se obtiene $\lambda\bigl(\frac xa-\frac zc\bigr)\bigl(\frac xa+\frac zc\bigr)=\lambda\bigl(1-\frac yb\bigr)\bigl(1+\frac yb\bigr)$, y al dividir entre $\lambda$ sale [(7.3)](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#eq:c07-factor): toda la recta $r_\lambda$ está en la superficie. Recíprocamente, un punto de la superficie con $y\neq b$ está en $r_\lambda$ para $\lambda=\bigl(\frac xa-\frac zc\bigr)\big/\bigl(1-\frac yb\bigr)$, porque entonces la segunda igualdad es [(7.3)](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#eq:c07-factor) dividida entre ese factor; la recta $\lambda=0$ ($y=-b$, $\frac xa=\frac zc$) cubre los de $y=-b$, y los de $y=b$ cumplen $\bigl(\frac xa-\frac zc\bigr)\bigl(\frac xa+\frac zc\bigr)=0$: si $\frac xa=-\frac zc$ están en la recta límite $r_\infty$ ($y=b$, $\frac xa+\frac zc=0$), y si $\frac xa=\frac zc=s\neq0$ están en $r_{1/s}$. La otra familia $s_\mu$ sale cambiando el signo de $\frac zc$: $\frac xa+\frac zc=\mu\bigl(1-\frac yb\bigr)$ y $\mu\bigl(\frac xa-\frac zc\bigr)=1+\frac yb$. $\blacksquare$

∎

**Ejemplo 7.17** (las dos rectas por un punto). En $x^2+y^2-z^2=1$ (con $a=b=c=1$), $\lambda=1$ da $x-z=1-y$ y $x+z=1+y$; sumando, $x=1$, y restando, $z=y$: la recta $(1,t,t)$. Con la otra familia, $\mu=1$ da $(1,t,-t)$. Por el punto $(1,0,0)$ pasan las dos, y cada una cumple $1+t^2-t^2=1$.

> **Laboratorio interactivo: El hiperboloide de hilos: gira uno de los discos y mira cómo un cilindro de rectas se tuerce en un hiperboloide**
>
> Dos discos del mismo radio, unidos por hilos rectos. Con el giro en 0° los hilos son verticales y forman un cilindro. Al girar el disco de arriba cada hilo une un punto de abajo con otro desplazado, y la superficie se estrecha en una cintura; con 180° todos los hilos pasan por el centro y es un cono. La lectura da la ecuación del hiperboloide que resulta. Activa «la otra familia» para ver que la misma superficie tiene hilos girando en el otro sentido.
>
> Mueve el deslizador «Giro del disco de arriba». Cada hilo une un punto del disco de abajo con el punto del disco de arriba que quedó girado ese ángulo. Arrastra sobre la figura para girar la vista.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/07-cuadricas.html#07-lab-2

El mismo truco funciona en la silla, y ahí se pueden contar todas las rectas.

**Teorema 7.18** (la silla es reglada y tiene exactamente dos rectas por punto). En $z=x^2-y^2$, por cada punto $P_0=(x_0,y_0,z_0)$ pasan exactamente dos rectas contenidas en la superficie: $(x_0,y_0,z_0)+t(1,1,2\lambda)$ con $\lambda=x_0-y_0$, y $(x_0,y_0,z_0)+t(1,-1,2\mu)$ con $\mu=x_0+y_0$.

**Demostración · [Teorema 7.18](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#c07-silla-reglada).** *Con álgebra (la factorización).* $z=(x-y)(x+y)$. La recta $x-y=\lambda$, $z=\lambda(x+y)$ está en la superficie porque, al sustituir, $z=(x-y)(x+y)=\lambda(x+y)$; la recta $x+y=\mu$, $z=\mu(x-y)$, por la misma razón. Por $P_0$ pasa una de cada familia, con $\lambda=x_0-y_0$ y $\mu=x_0+y_0$. En la primera, con $y=y_0+t$ se tiene $x=x_0+t$ y $z=z_0+2\lambda t$: su dirección es $(1,1,2\lambda)$; en la segunda, $x=x_0+t$, $y=y_0-t$ y $z=z_0+2\mu t$.

*Con coordenadas (que no hay más).* Una recta por $P_0$ con dirección $(a,b,c)$ es $(x_0+ta,\ y_0+tb,\ z_0+tc)$. Está en la superficie si $z_0+tc=(x_0+ta)^2-(y_0+tb)^2$ para todo $t$; como $z_0=x_0^2-y_0^2$, queda

$$
tc=2t(x_0a-y_0b)+t^2(a^2-b^2)\quad\text{para todo }t.\tag{7.4}
$$

Los coeficientes de $t^2$ y de $t$ deben coincidir: $a^2=b^2$ y $c=2(x_0a-y_0b)$. Con $a=0$ saldría $b=0$ y $c=0$, que no es una dirección; así que $a\ne0$ y se puede tomar $a=1$, con $b=1$ (y $c=2\lambda$) o $b=-1$ (y $c=2\mu$). Solo hay esas dos. $\blacksquare$

∎

*Diagrama: **Dos superficies hechas de rectas.** El hiperboloide de una hoja $x^2+y^2-z^2=1$ con sus dos familias de rectas (azul y naranja, con giros opuestos), y la silla $z=x^2-y^2$ con las rectas de $x-y$ constante (azul) y de $x+y$ constante (naranja). Cada punto está en una recta de cada color.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#07-diagrama-7))

Estas dos, con los cilindros y los conos, son las cuádricas regladas. El elipsoide, el hiperboloide de dos hojas y el paraboloide elíptico no contienen ninguna recta.

### Práctica (en la terminal): La silla de montar y sus dos familias de rectas, con Matplotlib

Vas a dibujar $z=x^2-y^2$ con las dos familias de rectas y a comprobar con NumPy y SymPy que por cada punto pasan exactamente dos. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso comparten la carpeta `geometria` que se creó en el [capítulo 3](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html): si ya la tienes, entra a ella y activa el entorno; si no, créala con estos comandos.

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

1. Guarda este programa como `cuadricas.py` dentro de `geometria`.

```
"""La silla z = x² − y² y las dos familias de rectas que contiene.

Uso: python cuadricas.py
"""
import matplotlib
matplotlib.use("Agg")  # guarda la imagen en un archivo, sin abrir ventana
import matplotlib.pyplot as plt
import numpy as np
from sympy import Poly, expand, solve, symbols

def z_silla(x, y):
    return x**2 - y**2

# 1. Las dos rectas por un punto cualquiera de la silla.
#    Familia A: x - y = lam,  z = lam (x + y)   -> dirección (1, 1, 2 lam)
#    Familia B: x + y = mu,   z = mu (x - y)    -> dirección (1, -1, 2 mu)
rng = np.random.default_rng(7)
print("punto                 lam    mu   cumple A  cumple B  dirs paralelas")
for _ in range(4):
    x0, y0 = rng.uniform(-2, 2, 2)
    z0 = z_silla(x0, y0)
    lam, mu = x0 - y0, x0 + y0
    dA = np.array([1.0, 1.0, 2 * lam])
    dB = np.array([1.0, -1.0, 2 * mu])
    t = np.linspace(-3, 3, 7)
    ptsA = np.array([x0, y0, z0]) + t[:, None] * dA
    ptsB = np.array([x0, y0, z0]) + t[:, None] * dB
    okA = np.allclose(z_silla(ptsA[:, 0], ptsA[:, 1]), ptsA[:, 2])
    okB = np.allclose(z_silla(ptsB[:, 0], ptsB[:, 1]), ptsB[:, 2])
    par = np.allclose(np.cross(dA, dB), 0)
    print(f"({x0:5.2f},{y0:5.2f},{z0:5.2f})  {lam:5.2f} {mu:5.2f}   {okA!s:8}  {okB!s:8}  {par}")

# 2. Con SymPy: ¿qué rectas (x0 + t a, y0 + t b, z0 + t c) caen en la silla?
x0, y0, a, b, c, t = symbols("x0 y0 a b c t", real=True)
z0 = x0**2 - y0**2
resto = expand(z0 + t * c - ((x0 + t * a) ** 2 - (y0 + t * b) ** 2))   # debe ser 0 para todo t
coef = Poly(resto, t).all_coeffs()
print("condiciones (coeficientes de t² y t):", [str(k) for k in coef[:2]])
print("con a = 1:", solve([k.subs(a, 1) for k in coef[:2]], [b, c], dict=True))

# 3. Dibujo: la silla y 9 rectas de cada familia
fig = plt.figure(figsize=(7, 6))
ax = fig.add_subplot(projection="3d")
X, Y = np.meshgrid(np.linspace(-1.5, 1.5, 40), np.linspace(-1.5, 1.5, 40))
ax.plot_surface(X, Y, z_silla(X, Y), alpha=0.25, color="tab:gray", linewidth=0)
s = np.linspace(-1.5, 1.5, 2)
for lam in np.linspace(-2.4, 2.4, 9):
    # A: x - y = lam, z = lam (x + y); x = y + lam
    yy = np.clip(s, max(-1.5, -1.5 - lam), min(1.5, 1.5 - lam))
    ax.plot(yy + lam, yy, lam * (2 * yy + lam), color="tab:blue", linewidth=1.2)
    # B: x + y = lam, z = lam (x - y); x = lam - y
    yy = np.clip(s, max(-1.5, lam - 1.5), min(1.5, lam + 1.5))
    ax.plot(lam - yy, yy, lam * (lam - 2 * yy), color="tab:orange", linewidth=1.2)
ax.set_xlim(-1.5, 1.5); ax.set_ylim(-1.5, 1.5); ax.set_zlim(-2.5, 2.5)
ax.set_xlabel("x"); ax.set_ylabel("y"); ax.set_zlabel("z")
ax.set_title("z = x² − y²: dos familias de rectas")
plt.tight_layout()
plt.savefig("silla.png", dpi=120)
print("figura guardada en silla.png")
```

2. Córrelo:

```
# Windows
python cuadricas.py

# macOS y Linux
python3 cuadricas.py
```

En esta máquina, la salida fue:

```
punto                 lam    mu   cumple A  cumple B  dirs paralelas
( 0.50, 1.59,-2.27)  -1.09  2.09   True      True      False
( 1.10,-1.10, 0.01)   2.20  0.00   True      True      False
(-0.80, 1.49,-1.59)  -2.29  0.69   True      True      False
(-1.98, 1.28, 2.27)  -3.26 -0.69   True      True      False
condiciones (coeficientes de t² y t): ['-a**2 + b**2', '-2*a*x0 + 2*b*y0 + c']
con a = 1: [{b: -1, c: 2*x0 + 2*y0}, {b: 1, c: 2*x0 - 2*y0}]
figura guardada en silla.png
```

3. Abre `silla.png`. También puedes verla en [GeoGebra 3D](https://www.geogebra.org/3d) con `z = x^2 - y^2`.

**Qué observar:** en los cuatro puntos al azar las dos rectas caen enteras en la superficie y sus direcciones no son paralelas: por cada punto pasan dos rectas, una de cada familia. SymPy confirma que no hay más: con $a=1$ las dos únicas soluciones son $b=\pm1$, con $c=2(x_0\pm y_0)$, las dos direcciones del [Teorema 7.18](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#c07-silla-reglada) (la condición $a^2=b^2$ es el coeficiente de $t^2$). En la figura, la silla parece curva en todas direcciones y, sin embargo, las rectas de cada color la recubren.

> **En la práctica.** **Dónde viven las cuádricas.** En el diseño asistido por computador (CAD, *computer-aided design*) la esfera, el cilindro y el cono son las piezas primitivas con las que se construyen las piezas mecánicas. En los gráficos por computador y los motores de videojuegos, la intersección de un rayo con una cuádrica se reduce a una ecuación de segundo grado, y por eso las esferas y los elipsoides son las formas más baratas de detectar colisiones. El sistema de posicionamiento global (GPS, *Global Positioning System*) se apoya en esferas: cada satélite sitúa al receptor en una esfera, y la intersección de tres es un punto (**trilateración**, *trilateration*). La Tierra misma se modela como un elipsoide de revolución achatado unos 21 km en los polos, y las antenas parabólicas son paraboloides de revolución: concentran en el foco los rayos que llegan paralelos al eje, como la parábola del capítulo 4. Las torres de enfriamiento de las centrales son hiperboloides de una hoja, y las vigas rectas de su estructura son las dos familias de rectas: resisten mucho con poco material.

## Coordenadas polares, cilíndricas y esféricas, y cómo parametrizar regiones con ellas

Una esfera centrada en el origen es $x^2+y^2+z^2=r^2$ en cartesianas, pero en otras coordenadas cabe en tres letras: $r=\text{constante}$. Las coordenadas se eligen según la simetría del problema. Las **polares** $(r,\theta)$ del plano ya se vieron en el [capítulo 3](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html) ([Definición 3.2](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#c03-polares)): $x=r\cos\theta$, $y=r\operatorname{sen}\theta$. Añadirles la altura da las cilíndricas.

**Definición 7.19** (coordenadas cilíndricas). Las **coordenadas cilíndricas** (*cylindrical coordinates*) $(r,\theta,z)$ de un punto son las polares de su proyección sobre el plano $xy$ más su altura:

$$
x=r\cos\theta,\qquad y=r\operatorname{sen}\theta,\qquad z=z,\qquad r\ge0,\ \theta\in[0,2\pi).\tag{7.5}
$$

**Definición 7.20** (coordenadas esféricas). Las **coordenadas esféricas** (*spherical coordinates*) $(r,\theta,\varphi)$ de un punto son su distancia $r$ al origen, el mismo ángulo $\theta\in[0,2\pi)$ del plano $xy$ y el ángulo $\varphi\in[0,\pi]$ que forma el segmento desde el origen con el semieje $z$ positivo:

$$
x=r\operatorname{sen}\varphi\cos\theta,\qquad y=r\operatorname{sen}\varphi\operatorname{sen}\theta,\qquad z=r\cos\varphi.\tag{7.6}
$$

Las fórmulas inversas son $r=\sqrt{x^2+y^2+z^2}$, $\cos\varphi=z/r$ y $\theta$ el ángulo de $(x,y)$ con el eje $x$, en el cuadrante que corresponda. **Una advertencia:** esta es la convención de los libros de matemática. En física se intercambian las letras (allí $\theta$ es el ángulo desde el eje $z$ y $\varphi$ el del plano $xy$), y en la geografía la latitud es $90^\circ-\varphi$ y la longitud es $\theta$. Hay que mirar siempre cuál se usa.

*Diagrama: **Coordenadas cilíndricas y esféricas.** A la izquierda, $r$ es la distancia de la proyección de $P$ al origen, $\theta$ su ángulo con el eje $x$ y $z$ la altura. A la derecha, $r$ es la distancia de $P$ al origen, $\theta$ el mismo ángulo y $\varphi$ el ángulo desde el eje $z$. Debajo, las fórmulas para pasar a cartesianas.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#07-diagrama-8))

**Ejemplo 7.21** (pasar de un sistema a otro). El punto $(1,1,\sqrt2)$: $r=\sqrt{1+1+2}=2$, $\theta=\pi/4$ (está en la diagonal del primer cuadrante) y $\cos\varphi=\sqrt2/2$, o sea $\varphi=\pi/4$. En cilíndricas es $(\sqrt2,\pi/4,\sqrt2)$. La vuelta: $x=2\operatorname{sen}\frac\pi4\cos\frac\pi4=1$, $y=1$, $z=2\cos\frac\pi4=\sqrt2$.

La ventaja se ve en las superficies que pasan por un punto cuando se fijan las coordenadas:

**Proposición 7.22** (las superficies coordenadas esféricas). En esféricas, $r=r_0$ es una esfera con centro en el origen; $\theta=\theta_0$ es un semiplano que parte del eje $z$; y $\varphi=\varphi_0$ es una superficie cónica de eje $z$ (el plano $z=0$ si $\varphi_0=\pi/2$).

**Demostración · [Proposición 7.22](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#c07-coord-sup).** La primera es $x^2+y^2+z^2=r_0^2$ por [(7.6)](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#eq:c07-esfericas). La segunda: $\theta=\theta_0$ deja a $(x,y)$ en la semirrecta de ángulo $\theta_0$, con $z$ libre. La tercera: de $z=r\cos\varphi_0$ y $\sqrt{x^2+y^2}=r\operatorname{sen}\varphi_0$ sale $z\operatorname{sen}\varphi_0=\sqrt{x^2+y^2}\cos\varphi_0$, o $z^2=\cot^2\!\varphi_0\,(x^2+y^2)$ con el signo de $\cos\varphi_0$ en $z$: es homogénea de grado 2, un cono ([Proposición 7.12](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#c07-homogenea)). $\blacksquare$

∎

> **Laboratorio interactivo: Coordenadas esféricas: mueve r, θ y φ y mira el punto y las tres superficies coordenadas que pasan por él: una esfera, un cono y un semiplano**
>
> Con los tres deslizadores el punto naranja se mueve y las tres superficies pasan siempre por él: la esfera de radio $r$, el cono de ángulo $\varphi$ y el semiplano de ángulo $\theta$. La lectura da las coordenadas cartesianas y cilíndricas del punto y las ecuaciones de las tres superficies. Pon $\varphi=90^\circ$ y mira cómo el cono se aplana en el plano $xy$.
>
> Mueve r, θ y φ con los deslizadores: el punto naranja se mueve y las tres superficies pasan siempre por él. Arrastra sobre la figura para girar la vista.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/07-cuadricas.html#07-lab-3

Estas coordenadas sirven para **parametrizar regiones**: se escribe cada coordenada con sus límites. La integral de volumen en estas coordenadas lleva un factor ($r$ en cilíndricas, $r^2\operatorname{sen}\varphi$ en esféricas) que se explica en [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/temario.html); aquí solo se describen.

**Ejemplo 7.23** (tres regiones con sus coordenadas). (1) El cilindro sólido $x^2+y^2\le4$, $0\le z\le3$: en cilíndricas, $0\le r\le2$, $0\le\theta<2\pi$, $0\le z\le3$. (2) La bola $x^2+y^2+z^2\le R^2$: en esféricas, $0\le r\le R$, $0\le\theta<2\pi$, $0\le\varphi\le\pi$. (3) El sólido dentro de la esfera $r\le2$ y sobre el cono $z\ge\sqrt{x^2+y^2}$ (el cono $\varphi=\pi/4$, porque $\cos\varphi=\operatorname{sen}\varphi$): $0\le r\le2$, $0\le\theta<2\pi$, $0\le\varphi\le\pi/4$. En cilíndricas, el mismo cono es $z=r$ y la esfera $z=\sqrt{4-r^2}$, y es más incómodo.

## Regiones del espacio definidas por ecuaciones y desigualdades; bolas, abiertos, cerrados y frontera

Una ecuación define una superficie; una desigualdad define un sólido o un espacio con borde. Con $x^2+y^2+z^2<9$ se pide todo el interior de la esfera; con $z\ge x^2+y^2$, todo lo que queda sobre el paraboloide (el interior de la copa). Varias desigualdades a la vez piden la intersección de las regiones, como con los semiplanos del [capítulo 3](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html).

**Ejemplo 7.24** (la copa). La región $x^2+y^2\le z\le4$ queda sobre el paraboloide $z=x^2+y^2$ y bajo el plano $z=4$. Es una copa llena, cerrada por una tapa circular de radio 2 (donde el paraboloide llega a $z=4$). En cilíndricas, $0\le r\le2$, $0\le\theta<2\pi$, $r^2\le z\le4$.

Para decir si una región incluye su borde se necesita un lenguaje más cuidadoso, que la topología desarrolla por completo ([Topología](https://aaramirez.github.io/mate-topologia/temario.html)). Aquí solo la idea, con dibujos. La pieza básica es la bola.

**Definición 7.25** (bola). La **bola abierta** (*open ball*) de centro $P$ y radio $r$ es el conjunto de los puntos $X$ con $PX<r$; la **cerrada**, el de los puntos con $PX\le r$. Es el interior de una esfera, sin o con ella.

**Definición 7.26** (abierto, cerrado y frontera (la idea)). Un conjunto es **abierto** (*open*) si alrededor de cada uno de sus puntos cabe una bola pequeña contenida por entero en él; **cerrado** (*closed*) si contiene su borde. La **frontera** (*boundary*) del conjunto son los puntos tales que toda bola alrededor de ellos tiene puntos del conjunto y puntos de fuera.

Un conjunto es abierto si y solo si no contiene ningún punto de su frontera, y cerrado si los contiene todos. Con desigualdades estrictas ($<$) se obtienen abiertos; con desigualdades no estrictas ($\le$), cerrados; mezclando, a veces ni lo uno ni lo otro. Ejemplos: $x^2+y^2+z^2<1$ es abierto, su cierre $\le1$ es cerrado y la frontera de ambos es la esfera $x^2+y^2+z^2=1$; el semiespacio $z>0$ es abierto con frontera el plano $z=0$; y $0<z\le1$ no es ni abierto (los puntos de $z=1$ no tienen bola dentro) ni cerrado (le faltan los de $z=0$).

*Diagrama: **Bolas, abiertos, cerrados y frontera.** Cortes planos de cuatro situaciones: un disco abierto (borde en línea discontinua, cada punto tiene su bolita dentro); uno cerrado (borde incluido); uno con medio borde (ni abierto ni cerrado); y tres puntos con su bolita, dentro, en el borde y fuera, donde solo la del borde toca el conjunto y su exterior.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#07-diagrama-9))

Con esto se pueden decir cosas que el resto del curso necesita («la región es acotada», «el sólido es cerrado») sin entrar a la teoría. La continuidad y los límites en el espacio están en [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/temario.html), y las superficies como objetos con curvatura, en [Geometría diferencial](https://aaramirez.github.io/mate-geometria-diferencial/temario.html).

## Ejercicios

**Ejercicio 7.1** ★☆☆. Halla el centro y el radio de la esfera $x^2+y^2+z^2-4x+6y-2z+10=0$, comprueba que $P_0=(2,-3,3)$ está en ella y escribe su plano tangente en $P_0$.

**Pista.** Completa cuadrados en cada variable. Para el plano tangente usa $(P_0-C)\cdot(X-P_0)=0$.

**Solución.** $(x-2)^2+(y+3)^2+(z-1)^2=4+9+1-10=4$: centro $C=(2,-3,1)$, radio $2$. Para $P_0$: $0+0+2^2=4$, está en la esfera. $P_0-C=(0,0,2)$, y el plano es $2(z-3)=0$, o sea $z=3$.

**Ejercicio 7.2** ★☆☆. Di qué cuádrica es cada ecuación y su eje: (a) $9x^2+4y^2+36z^2=36$; (b) $x^2-y^2-z^2=1$; (c) $x^2+y^2-z^2=0$; (d) $z=x^2-4y^2$.

**Pista.** Divide por el lado derecho y cuenta los signos. Mira si hay un término lineal en una variable.

**Solución.** (a) $\frac{x^2}{4}+\frac{y^2}{9}+z^2=1$: elipsoide de semiejes $2,3,1$. (b) Un signo $+$ y dos $-$ con $1$ a la derecha: hiperboloide de dos hojas de eje $x$, con vértices $(\pm1,0,0)$. (c) Homogénea y con signos mezclados: cono de eje $z$. (d) Término lineal en $z$ y signos opuestos: paraboloide hiperbólico.

**Ejercicio 7.3** ★☆☆. Pasa $(0,-2,2)$ a coordenadas esféricas y cilíndricas, y $(r,\theta,\varphi)=(2,\pi/6,\pi/3)$ a cartesianas.

**Pista.** Para $\theta$, mira en qué cuadrante (o sobre qué semieje) cae $(x,y)$; para $\varphi$, usa $\cos\varphi=z/r$.

**Solución.** $r=\sqrt{0+4+4}=2\sqrt2$; $(x,y)=(0,-2)$ está sobre el semieje $y$ negativo: $\theta=3\pi/2$; $\cos\varphi=2/(2\sqrt2)=\sqrt2/2$, $\varphi=\pi/4$. Esféricas: $(2\sqrt2,\,3\pi/2,\,\pi/4)$; cilíndricas: $(2,\,3\pi/2,\,2)$. La segunda: $x=2\cdot\frac{\sqrt3}2\cdot\frac{\sqrt3}2=\frac32$, $y=2\cdot\frac{\sqrt3}2\cdot\frac12=\frac{\sqrt3}2$, $z=2\cdot\frac12=1$.

**Ejercicio 7.4** ★★☆. Corta el elipsoide $\frac{x^2}{9}+\frac{y^2}{4}+z^2=1$ con el plano $z=\frac12$. ¿Qué curva sale y qué semiejes tiene? ¿Para qué valores de $k$ el plano $z=k$ no lo toca?

**Pista.** Sustituye $z=\frac12$ y lleva el resultado a la forma $\frac{x^2}{A^2}+\frac{y^2}{B^2}=1$.

**Solución.** $\frac{x^2}{9}+\frac{y^2}{4}=\frac34$, o $\frac{x^2}{27/4}+\frac{y^2}{3}=1$: una elipse de semiejes $\frac{3\sqrt3}{2}\approx2{,}60$ y $\sqrt3\approx1{,}73$. Con $z=k$, el lado derecho es $1-k^2$: no hay puntos si $|k|>1$, y en $|k|=1$ sale un punto.

**Ejercicio 7.5** ★★☆. La esfera $x^2+y^2+z^2=9$ y el plano $x+2y+2z=6$: ¿en qué se cortan? ¿Y con $x+2y+2z=12$?

**Pista.** Calcula la distancia del origen al plano y compárala con el radio.

**Solución.** Con $6$: $d=6/3=2<3$, circunferencia de radio $\sqrt{9-4}=\sqrt5$ con centro el pie, $2\cdot(1,2,2)/3=(\frac23,\frac43,\frac43)$. Con $12$: $d=4>3$, no se cortan.

**Ejercicio 7.6** ★★☆. La hipérbola $\frac{z^2}{4}-x^2=1$ del plano $xz$ gira alrededor del eje $z$ y después alrededor del eje $x$. ¿Qué superficie sale cada vez?

**Pista.** Alrededor de $z$, cambia $x^2$ por $x^2+y^2$. Alrededor de $x$, cambia $z^2$ por $y^2+z^2$. Después cuenta los signos.

**Solución.** Alrededor de $z$: $\frac{z^2}{4}-(x^2+y^2)=1$, dos hojas de eje $z$. Alrededor de $x$: $\frac{y^2+z^2}{4}-x^2=1$, un hiperboloide de una hoja de eje $x$.

**Ejercicio 7.7** ★★★. Comprueba que $(\cos\theta-t\operatorname{sen}\theta,\ \operatorname{sen}\theta+t\cos\theta,\ t)$ está en $x^2+y^2-z^2=1$ para todos $t$ y $\theta$, y halla las dos rectas del hiperboloide que pasan por $(0,1,0)$.

**Pista.** Calcula $x^2+y^2$ y verás que $\cos^2+\operatorname{sen}^2$ aparece. Para el punto, busca $\theta$ y $t$ con $t=0$.

**Solución.** $x^2+y^2=(\cos^2\theta+\operatorname{sen}^2\theta)+t^2(\operatorname{sen}^2\theta+\cos^2\theta)=1+t^2$, y restando $z^2=t^2$ queda $1$. Con $\theta=\pi/2$ y $t=0$ se llega a $(0,1,0)$: la recta $(-t,1,t)$. La otra familia cambia el signo de $z$: $(\cos\theta-t\operatorname{sen}\theta,\ \operatorname{sen}\theta+t\cos\theta,\ -t)$, que con $\theta=\pi/2$ da $(-t,1,-t)$.

**Ejercicio 7.8** ★★★. Halla las dos rectas de $z=x^2-y^2$ por el punto $(2,1,3)$ y demuestra que ninguna otra recta por ese punto está en la superficie.

**Pista.** Usa $\lambda=x_0-y_0$ y $\mu=x_0+y_0$; para la unicidad, sustituye una recta genérica y compara los coeficientes de $t^2$ y $t$.

**Solución.** $\lambda=1$ y $\mu=3$: las rectas son $(2+t,1+t,3+2t)$ y $(2+t,1-t,3+6t)$. Comprobación: $(2+t)^2-(1+t)^2=3+2t$ y $(2+t)^2-(1-t)^2=3+6t$. Una recta $(2+ta,1+tb,3+tc)$ está en la superficie si $tc=4ta-2tb+t^2(a^2-b^2)$ para todo $t$: $a^2=b^2$ y $c=4a-2b$. Con $a=1$, $b=1$ da $c=2$ y $b=-1$ da $c=6$: solo esas dos.

## Con la IA

### Prompt para la IA: Reconocer cuádricas sin graficar

```
Dame, de a una, ecuaciones de segundo grado en $x,y,z$ (algunas con un término lineal, otras con el lado derecho $1$, $0$ o $-1$) y espera que yo diga qué cuádrica es, cuál es su eje y qué curva sale con un plano $z=k$. Corrígeme y, si me equivoco, explícame con las trazas y los signos en vez de con una regla para memorizar.
```

### Prompt para la IA: Revisar mi demostración

```
Voy a pasarte mi demostración de que un hiperboloide o una silla es una superficie reglada. No me la resuelvas: dime en qué paso la factorización o el conteo de rectas por un punto falla, qué casos límite olvidé ($y=b$, $\lambda=\infty$) y dame otra superficie parecida para probar.
```

## La idea clave

Una cuádrica es lo que una cónica es en el plano, y se reconoce igual: cortándola con planos, porque cada traza es una cónica. Esos cortes ordenan toda la familia: elipsoides, hiperboloides de una y dos hojas, conos, paraboloides, cilindros. Dos de ellas, el hiperboloide de una hoja y la silla, están hechas de rectas, y las coordenadas cilíndricas y esféricas son el lenguaje en que las de revolución se escriben con una sola variable. Una cuádrica se reconoce por sus trazas: cortarla con planos la reduce a cónicas.

## Pruébate

### Pruébate

- **¿Qué plano es tangente a $x^2+y^2+z^2=25$ en $(0,0,5)$?**
  Respuesta: $z=5$: el radio es vertical y el plano es perpendicular a él.
- **¿Cuándo un plano corta una esfera en una circunferencia?**
  Respuesta: Cuando su distancia al centro es menor que el radio; el radio de la circunferencia es $\sqrt{r^2-d^2}$.
- **¿Qué traza da $z=k$ en el hiperboloide de dos hojas $x^2+y^2-z^2=-1$?**
  Respuesta: Nada si $|k|<1$, un punto si $|k|=1$ y una circunferencia de radio $\sqrt{k^2-1}$ si $|k|>1$.
- **¿Por qué $x^2+y^2=4$ es un cilindro y no una circunferencia?**
  Respuesta: Porque en el espacio $z$ es libre: cada punto de la circunferencia arrastra toda su recta vertical.
- **¿Cuántas rectas de la silla pasan por un punto?**
  Respuesta: Exactamente dos, una de cada familia.
- **En esféricas, ¿qué superficie es $\varphi=\pi/3$?**
  Respuesta: Una superficie cónica de eje $z$, la hoja de arriba.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cuántos tipos de cuádricas hay en total, contando las degeneradas (planos, pares de planos, cilindros, un punto)?
   Pista: busca «clasificación de cuádricas» y «forma reducida de una cuádrica».
2. ¿Quién propuso la primera torre hiperboloide de vigas rectas y para qué la usó?
   Pista: busca «Vladímir Shújov torre hiperboloide historia».
3. ¿Cómo dibuja un videojuego una esfera si solo sabe dibujar triángulos?
   Pista: busca «UV sphere icosphere mesh».
4. ¿Cuántos satélites hacen falta para fijar una posición con GPS, y por qué el reloj del receptor entra como una incógnita más?
   Pista: busca «GPS cuatro satélites error del reloj del receptor».
5. ¿Qué diferencia hay entre latitud geodésica y latitud geocéntrica, y qué elipsoide se usa para la Tierra?
   Pista: busca «WGS 84 elipsoide».
6. ¿Por qué un punto de silla no es ni máximo ni mínimo, y cómo lo detecta la matriz de segundas derivadas?
   Pista: busca «punto de silla matriz hessiana».

## Para saber más

### Para saber más

- [GeoGebra 3D](https://www.geogebra.org/3d) · tablero gratuito en el navegador para dibujar cuádricas con sus trazas
- [Cuádricas (OpenStax, Cálculo 3)](https://openstax.org/books/calculus-volume-3/pages/2-6-quadric-surfaces) · las superficies, sus trazas y ejemplos, en inglés
- [Quadric (Wikipedia)](https://en.wikipedia.org/wiki/Quadric) · la clasificación completa, en inglés
- [Ruled surface (Wikipedia)](https://en.wikipedia.org/wiki/Ruled_surface) · superficies regladas y sus ejemplos, en inglés
- [Spherical coordinate system (Wikipedia)](https://en.wikipedia.org/wiki/Spherical_coordinate_system) · las dos convenciones, de matemática y de física, en inglés
- [Superficie 3D en Matplotlib](https://matplotlib.org/stable/gallery/mplot3d/surface3d.html) · el ejemplo oficial de plot_surface, en inglés
