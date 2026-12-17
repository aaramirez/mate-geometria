---
titulo: "Las cónicas"
curso: "Geometría"
posicion: "Capítulo 04 de 11"
url: https://aaramirez.github.io/mate-geometria/04-conicas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Las cónicas

*La luz de una lámpara de pantalla cónica dibuja sobre la pared un arco de hipérbola; una linterna inclinada sobre el suelo, una elipse; el chorro de una fuente, una parábola. Son la misma familia de curvas, las secciones de un cono, y también son los lugares de los puntos que guardan una relación fija con uno o dos focos. De esa doble mirada salen sus ecuaciones, la excentricidad que las ordena, y por qué una antena parabólica concentra la señal en un punto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-geometria/04-conicas.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Las cónicas como secciones de un cono y las esferas de Dandelin

Una lámpara de mesa con pantalla cónica ilumina la pared con un borde curvo. Si la lámpara apunta de frente a la pared, el borde es un círculo; si la inclinas hacia el techo, se alarga en una elipse, y cuando una generatriz del cono queda paralela a la pared el borde se abre en una parábola; con más inclinación, en una rama de hipérbola. Lo que cambia es el ángulo entre el plano de la pared y el cono de luz. Los griegos estudiaron esas curvas hace más de dos mil años (Apolonio de Perga escribió el tratado más completo) y sus propiedades siguen en uso.

Un **cono doble** (*double cone*) es la superficie que se obtiene al girar una recta, la **generatriz** (*generator*), alrededor de un eje que corta en un punto $V$, el vértice. Sea $\alpha$ el ángulo entre el eje y la generatriz. Un plano que no pasa por $V$ forma con el eje un ángulo $\beta$. En este capítulo los ángulos del cono se dan en grados.

**Definición 4.1** (sección cónica). Una **cónica** (*conic section*) es la curva en que un plano que no pasa por el vértice corta a un cono circular recto doble. Según $\beta$ resulta: una **circunferencia** (*circle*) si $\beta=90^\circ$; una **elipse** si $\alpha<\beta<90^\circ$; una **parábola** (*parabola*) si $\beta=\alpha$; una **hipérbola** (*hyperbola*) si $\beta<\alpha$.

La razón se ve en el diagrama: en la elipse el plano corta todas las generatrices de una hoja; en la parábola es paralelo a una de ellas, que por eso nunca corta; en la hipérbola corta las dos hojas y la curva tiene dos ramas. Si el plano pasa por el vértice la sección degenera en un punto, una recta o dos rectas que se cortan; esos casos son el tema del [capítulo 5](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html).

*Diagrama: **Cuatro cortes de un mismo cono.** Arriba, el cono visto de perfil (dos triángulos unidos por el vértice) y el plano de corte como una recta naranja, de más horizontal a más vertical. Abajo, la curva que resulta y la condición que cumple $\beta$ respecto de $\alpha$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/04-conicas.html#04-diagrama-1))

> **Laboratorio interactivo: Corta el cono: inclina el plano y mira pasar la sección de circunferencia a elipse, parábola e hipérbola**
>
> Mueve la inclinación del plano de 0° a 80° (el cono tiene $\alpha=45^\circ$) y la altura a la que corta el eje. A la izquierda se ve el cono en el espacio, que puedes girar arrastrando; a la derecha, la curva tal como es sobre el plano, con sus focos. La lectura da el tipo de curva, la excentricidad $e=\cos\beta/\cos\alpha$ y los semiejes. Los botones saltan a las cuatro curvas, y «Ver de perfil» deja la vista como el diagrama.
>
> Mueve el deslizador de inclinación: con el plano horizontal el corte es una circunferencia; al inclinarlo se alarga en elipse, y cuando el plano queda paralelo a una generatriz del cono (45°) se abre en parábola. Si lo inclinas más, corta las dos hojas y sale la hipérbola. Arrastra en la vista del cono para girarla. A la derecha se ve la curva tal como es sobre el plano.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/04-conicas.html#04-lab-1

Hasta aquí las cuatro curvas son solo siluetas. ¿Qué tienen en común dentro del plano? En 1822 el matemático belga Germinal Pierre Dandelin dio una respuesta con dos esferas, las **esferas de Dandelin** (*Dandelin spheres*). Una **elipse** (*ellipse*) es el lugar de los puntos cuya suma de distancias a dos puntos fijos, los **focos** (*foci*, singular *focus*), es constante. ¿Por qué la sección del cono cumple eso?

**Teorema 4.2** (Dandelin). Sea $\Pi$ un plano que corta una hoja del cono en una elipse. Existen dos esferas tangentes al cono y al plano, una a cada lado de $\Pi$. Si $F_1$ y $F_2$ son los puntos donde tocan a $\Pi$, para todo punto $P$ de la elipse

$$
PF_1+PF_2=\text{constante}.
$$

La idea: desde un punto fuera de una esfera, los dos segmentos tangentes a ella miden lo mismo. Eso se aplica dos veces, una por esfera.

**Demostración · [Teorema 4.2](https://aaramirez.github.io/mate-geometria/04-conicas.html#c04-dandelin).** Las dos esferas $S_1$ y $S_2$ tocan al cono a lo largo de circunferencias $C_1$ y $C_2$. Sea $P$ un punto de la curva y $Q_1$, $Q_2$ los puntos donde la generatriz por $P$ toca a $C_1$ y $C_2$. Los segmentos $PF_1$ y $PQ_1$ son tangentes a $S_1$ desde $P$ (el primero está en $\Pi$, tangente a $S_1$; el segundo, en el cono, también tangente a $S_1$), luego $PF_1=PQ_1$. Igual, $PF_2=PQ_2$. Como las esferas quedan a lados opuestos de $\Pi$, $P$ está entre $Q_1$ y $Q_2$ sobre la generatriz, y

$$
PF_1+PF_2=PQ_1+PQ_2=Q_1Q_2.
$$

La longitud $Q_1Q_2$ es la distancia entre dos circunferencias paralelas medida sobre una generatriz: la misma para todas, por la simetría del cono. $\blacksquare$

∎

*Diagrama: **Las esferas de Dandelin, de perfil.** El cono, un plano inclinado (naranja) y las dos esferas (rosa) tangentes al cono y al plano. Los puntos verdes son los focos, donde las esferas tocan al plano. En el vértice derecho $P$ de la elipse, los segmentos $PF_1$ y $PQ_1$ son tangentes a la esfera 1 y miden lo mismo; con la esfera 2, igual.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/04-conicas.html#04-diagrama-2))

> **Laboratorio interactivo: Esferas de Dandelin: inclina el plano de corte y mira las dos esferas tangentes al cono y al plano, cuyos puntos de contacto son los focos**
>
> Cambia la inclinación y la altura del plano: las esferas se reacomodan solas. Mueve $P$ por la curva y compara en la lectura $PF_1$ con $PQ_1$, y $PF_2$ con $PQ_2$. Con inclinaciones mayores de 45° las esferas quedan en hojas distintas y sale la hipérbola, con $|PF_2-PF_1|$ constante; en 45° la segunda esfera se va al infinito y queda la parábola.
>
> Cambia la inclinación y la altura del plano: las dos esferas se acomodan solas, siempre tangentes al cono y al plano. Mueve P alrededor del cono y mira en la lectura que PF₁ = PQ₁ y PF₂ = PQ₂ (son tangentes a la misma esfera). Arrastra en un espacio vacío para girar la vista, o usa «Ver de perfil».
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/04-conicas.html#04-lab-3

Con las mismas esferas se prueba una segunda propiedad, que une las tres curvas.

**Proposición 4.3** (foco y directriz). Sea $S$ una esfera de Dandelin, $C$ su circunferencia de contacto con el cono, $F$ su punto de contacto con $\Pi$ y $d$ la recta en que $\Pi$ corta al plano de $C$. Para todo punto $P$ de la sección,

$$
\frac{PF}{\operatorname{dist}(P,d)}=\frac{\cos\beta}{\cos\alpha}.
$$

**Demostración · [Proposición 4.3](https://aaramirez.github.io/mate-geometria/04-conicas.html#c04-dandelin-directriz).** Sea $Q$ el punto de $C$ en la generatriz por $P$. Por tangentes, $PF=PQ$. La generatriz forma el ángulo $\alpha$ con el eje, que es perpendicular al plano de $C$, así que $P$ dista de ese plano $PQ\cos\alpha$. Por otra parte, el plano $\Pi$ y el de $C$ forman un ángulo de $90^\circ-\beta$, y $P$ está en $\Pi$ a distancia $\operatorname{dist}(P,d)$ de la recta de corte: su distancia al plano de $C$ es $\operatorname{dist}(P,d)\cos\beta$. Igualando, $PF\cos\alpha=\operatorname{dist}(P,d)\cos\beta$. $\blacksquare$

∎

## Definiciones geométricas y deducción de las ecuaciones canónicas

La proposición anterior da una definición que no menciona el cono. Es la que usaremos de aquí en adelante.

**Definición 4.4** (foco, directriz y excentricidad). Dados un punto $F$ (el **foco**), una recta $d$ que no pasa por $F$ (la **directriz**, *directrix*) y un número $e>0$ (la **excentricidad**, *eccentricity*), la cónica de excentricidad $e$ es el conjunto de los puntos $P$ con

$$
PF=e\cdot\operatorname{dist}(P,d).
$$

Es una **elipse** si $e<1$, una **parábola** si $e=1$ y una **hipérbola** si $e>1$.

Ejemplo: con $F=(3,0)$, $d$ la recta $x=12$ y $e=\tfrac12$ salen los puntos con $PF=\tfrac12(12-x)$, una elipse (el ejercicio 5 la identifica). Contraejemplo: $e=0$ daría $PF=0$, un solo punto; la circunferencia es el límite $e\to0$ con la directriz alejándose, y se estudia aparte ([Definición 2.1](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-lugar)). Con $e=\cos\beta/\cos\alpha$ del cono, $e<1$ equivale a $\beta>\alpha$, y así se recupera la clasificación de la sección anterior.

La elipse y la hipérbola también tienen una definición con dos focos, la de Dandelin.

**Definición 4.5** (elipse e hipérbola con dos focos). Con focos $F_1,F_2$ a distancia $2c$: la **elipse** es el lugar de los $P$ con $PF_1+PF_2=2a$, donde $2a>2c$; la **hipérbola**, el de los $P$ con $|PF_1-PF_2|=2a$, donde $2a<2c$. En los dos casos $e=c/a$.

*Diagrama: **Tres definiciones con focos**, con las cónicas de referencia. En la elipse $x^2/25+y^2/9=1$, el punto $(3;\,2{,}4)$ está a $7{,}4$ y $2{,}6$ de los focos, que suman $10$. En la hipérbola $x^2/16-y^2/9=1$, el punto $(20/3,\,4)$ está a $37/3$ y $13/3$, que difieren en $8$. En la parábola $y^2=8x$, el punto $(2,4)$ está a $4$ del foco y a $4$ de la directriz.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/04-conicas.html#04-diagrama-3))

Ahora, las ecuaciones. Se coloca el sistema de coordenadas para que sean lo más simples posible: el origen en el punto medio de los focos (o en el vértice de la parábola) y el eje $x$ pasando por ellos.

**Teorema 4.6** (ecuaciones canónicas). 1. **Elipse**, con focos $(\pm c,0)$ y suma $2a$: $\dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}=1$, con $b^2=a^2-c^2$.
2. **Hipérbola**, con focos $(\pm c,0)$ y diferencia $2a$: $\dfrac{x^2}{a^2}-\dfrac{y^2}{b^2}=1$, con $b^2=c^2-a^2$.
3. **Parábola**, con foco $(p,0)$ y directriz $x=-p$: $y^2=4px$.

La idea: pasar una raíz al otro lado y elevar al cuadrado dos veces.

**Demostración · [Teorema 4.6](https://aaramirez.github.io/mate-geometria/04-conicas.html#c04-canonicas).** (1) $\sqrt{(x+c)^2+y^2}=2a-\sqrt{(x-c)^2+y^2}$. Al elevar al cuadrado y simplificar queda $a\sqrt{(x-c)^2+y^2}=a^2-cx$. Elevando otra vez: $a^2x^2-2a^2cx+a^2c^2+a^2y^2=a^4-2a^2cx+c^2x^2$, es decir $(a^2-c^2)x^2+a^2y^2=a^2(a^2-c^2)$. Dividiendo entre $a^2(a^2-c^2)$ (positivo, porque $a>c$) sale la ecuación, con $b^2=a^2-c^2$. Recíprocamente, si $(x,y)$ cumple la ecuación, $|x|\le a$ y entonces $a^2-cx>0$, de modo que los pasos se pueden revertir.

(2) Es el mismo cálculo con el signo de $2a$ cambiado: queda $(c^2-a^2)x^2-a^2y^2=a^2(c^2-a^2)$, y ahora $c>a$.

(3) $PF=\operatorname{dist}(P,d)$ da $(x-p)^2+y^2=(x+p)^2$, y de ahí $y^2=4px$. $\blacksquare$

∎

Del paso intermedio de la elipse sale algo más: $PF_2=a-ex$ y, por simetría, $PF_1=a+ex$ (con $e=c/a$). Entonces $PF_2=e\,(\tfrac ae-x)$ es $e$ veces la distancia de $P$ a la recta $x=a/e$, la directriz de $F_2$; por simetría, $x=-a/e$ lo es de $F_1$. La definición con dos focos y la de foco y directriz coinciden. En la hipérbola es igual, con $e>1$.

**Ejemplo 4.7** (las tres cónicas de referencia). Elipse $\tfrac{x^2}{25}+\tfrac{y^2}9=1$: $a=5$, $b=3$, $c=\sqrt{25-9}=4$, focos $(\pm4,0)$, $e=0{,}8$, directrices $x=\pm\tfrac{25}4$. Hipérbola $\tfrac{x^2}{16}-\tfrac{y^2}9=1$: $c=\sqrt{16+9}=5$, $e=\tfrac54$, directrices $x=\pm\tfrac{16}5$. Parábola $y^2=8x$: $4p=8$, $p=2$, foco $(2,0)$ y directriz $x=-2$. Estas tres curvas acompañan al resto del curso.

> **Laboratorio interactivo: El método del jardinero: fija dos focos y un hilo, traza la elipse y cambia la longitud del hilo o la distancia entre focos para ver cambiar la excentricidad**
>
> Un jardinero clava dos estacas, ata un hilo flojo a ellas y, con el hilo siempre tenso, mueve un lápiz: dibuja una elipse. Aquí las estacas son los focos y el hilo mide $2a$. Cambia $2c$ y la longitud $L=2a$ del hilo (con los deslizadores o arrastrando un foco) y mira $e=c/a$ y la ecuación. Con los focos juntos sale una circunferencia; con el hilo casi tenso, casi un segmento.
>
> Arrastra el lápiz naranja por la elipse o arrastra un foco hacia los lados. Con los deslizadores cambias la distancia entre los focos y la longitud del hilo: el hilo debe ser más largo que la distancia entre focos.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/04-conicas.html#04-lab-4

## Familias de curvas: el significado geométrico de los coeficientes del binomio de segundo grado

Las ecuaciones canónicas son casos particulares de una ecuación de segundo grado sin término $xy$,

$$
Ax^2+Cy^2+Dx+Ey+F=0.\tag{4.1}
$$

¿Qué hace cada coeficiente? Funciona como en el [capítulo 3 de Funciones](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html): unos estiran, otros trasladan.

**Proposición 4.8** (completar cuadrados). Si $AC\neq0$, la ecuación [(4.1)](https://aaramirez.github.io/mate-geometria/04-conicas.html#eq:c04-segundo-grado) equivale a

$$
A(x-h)^2+C(y-k)^2=R,\quad h=-\frac D{2A},\ k=-\frac E{2C},\ R=\frac{D^2}{4A}+\frac{E^2}{4C}-F.
$$

Basta completar el cuadrado en $x$ y en $y$. Así, $D$ y $E$ no cambian la forma: solo trasladan el centro a $(h,k)$. El término $F$ entra en $R$ y escala. Lo que decide el tipo es el signo de $A$ y de $C$. Si $R\neq0$ se divide entre $R$, y los cuadrados de los semiejes son $R/A$ y $R/C$:

- $A$ y $C$ del mismo signo que $R$: **elipse**, y circunferencia si $A=C$ (de radio $\sqrt{R/A}$). Con signo distinto de $R$ no hay puntos.
- $A$ y $C$ de signo opuesto: **hipérbola**; el signo de $R$ decide hacia qué lado se abren las ramas.
- $R=0$: un punto (mismo signo) o dos rectas que se cortan (signos opuestos).
- $C=0$ y $E\neq0$: **parábola** de eje vertical, $A(x-h)^2=-E(y-k')$. Simétricamente, $A=0$ y $D\neq0$: parábola de eje horizontal, $C(y-k)^2=-D(x-h')$. Sin $E$ (o sin $D$), rectas paralelas o ninguna.

*Diagrama: **Qué hace cada coeficiente.** Arriba, los cuatro tipos según el signo de $A$ y de $C$ y la forma de la ecuación. Abajo, sobre una elipse (la gris punteada es la de partida): aumentar el denominador de $x$ la estira en ese eje; $D$ y $E$ la trasladan; el término constante $F$ la agranda en todas las direcciones.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/04-conicas.html#04-diagrama-4))

**Ejemplo 4.9** (una elipse y una hipérbola trasladadas). $4x^2+9y^2-16x+18y-11=0$ se escribe $4(x-2)^2+9(y+1)^2=36$, es decir $\tfrac{(x-2)^2}9+\tfrac{(y+1)^2}4=1$: elipse de centro $(2,-1)$, $a=3$, $b=2$, $c=\sqrt5$ y focos $(2\pm\sqrt5,-1)$. En cambio $x^2-4y^2-2x-8y-7=0$ se escribe $(x-1)^2-4(y+1)^2=4$, o $\tfrac{(x-1)^2}4-(y+1)^2=1$: hipérbola de centro $(1,-1)$ con $a=2$ y $b=1$.

Cuando aparece el término $xy$ la cónica está girada: quitarlo, y clasificar con el discriminante $B^2-4AC$ y los invariantes, es el tema del [capítulo 5](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html).

## Parábola: foco, directriz, eje, vértice y tangentes

Una parábola $y^2=4px$ tiene el **foco** $F=(p,0)$, la **directriz** $x=-p$, el **eje** (la recta por $F$ perpendicular a la directriz, aquí el eje $x$) y el **vértice** (*vertex*) en el origen, a mitad de camino entre foco y directriz. La cuerda por el foco perpendicular al eje es el **lado recto** (*latus rectum*): con $x=p$ resulta $y=\pm2p$, de longitud $4p$. En $y^2=8x$ el lado recto va de $(2,-4)$ a $(2,4)$.

Una **tangente** (*tangent*) a la parábola es una recta que la toca en un solo punto y no es paralela al eje, como ya se vio con la circunferencia ([Definición 2.11](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-tangente)).

**Proposición 4.10** (tangente a la parábola). En el punto $P_0=(x_0,y_0)$ de $y^2=4px$, la tangente es $y_0\,y=2p\,(x+x_0)$. Además, es la mediatriz del segmento $FD$, con $D=(-p,y_0)$ el pie de la perpendicular de $P_0$ a la directriz; por eso **biseca** el ángulo $\angle FP_0D$.

Dos caminos. El de coordenadas: una recta por $P_0$ corta a la curva en $P_0$ y en otro punto, y es tangente cuando son el mismo. El de Euclides: la mediatriz de $FD$ solo puede tocar la parábola en $P_0$.

**Demostración · [Proposición 4.10](https://aaramirez.github.io/mate-geometria/04-conicas.html#c04-tangente-parabola).** *Con coordenadas*, para $y_0\neq0$ (en el vértice la tangente es $x=0$, y la fórmula también lo da). La recta $y-y_0=m(x-x_0)$ corta la curva donde, con $x=y^2/4p$, $y-y_0=\tfrac m{4p}(y-y_0)(y+y_0)$. O bien $y=y_0$, o bien $y=\tfrac{4p}m-y_0$. Los dos puntos coinciden si $\tfrac{4p}m=2y_0$, o sea $m=\tfrac{2p}{y_0}$. Entonces $y_0y-y_0^2=2px-2px_0$ y, como $y_0^2=4px_0$, queda $y_0y=2p(x+x_0)$. Esta recta es la mediatriz de $F$ y $D$: pasa por el punto medio $(0,y_0/2)$ (se cumple $y_0^2/2=2px_0$) y su normal $(-2p,y_0)$ tiene la dirección de $FD$.

*Con Euclides.* Como $P_0F=P_0D$, el triángulo $FP_0D$ es isósceles y la bisectriz de $P_0$ es la mediatriz $m$ de $FD$. Si $Q\neq P_0$ está en $m$, entonces $QF=QD>\operatorname{dist}(Q,d)$, pues $QD$ es una oblicua a la directriz; luego $Q$ no es de la parábola. La recta $m$ toca la curva solo en $P_0$. $\blacksquare$

∎

*Diagrama: **La parábola $y^2=8x$ y su tangente en $P=(2,4)$.** Con $p=2$, el foco es $(2,0)$ y la directriz $x=-2$; $P$ está en el extremo del lado recto y $PF=PD=4$. La tangente $y=x+2$ es la mediatriz de $FD$, pasa por $(-2,0)$ y forma ángulos iguales con $PF$ y $PD$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/04-conicas.html#04-diagrama-5))

## Elipse e hipérbola: ejes, focos, asíntotas y excentricidad

**Elipse.** En $\tfrac{x^2}{a^2}+\tfrac{y^2}{b^2}=1$ con $a>b$, el **eje mayor** (*major axis*) mide $2a$ y contiene a los focos, y el **eje menor** (*minor axis*) mide $2b$. Los vértices son $(\pm a,0)$ y $(0,\pm b)$. El punto $(0,b)$ equidista de los focos y la suma de distancias es $2a$, así que está a distancia $a$ de cada foco: de ahí $a^2=b^2+c^2$, un triángulo rectángulo de hipotenusa $a$. La excentricidad $e=c/a$ mide lo achatada que es: $\tfrac ba=\sqrt{1-e^2}$. Con $e=0$ es una circunferencia; con $e$ cerca de 1, casi un segmento. El lado recto mide $\tfrac{2b^2}a$ (en la de referencia, $3{,}6$).

**Hipérbola.** En $\tfrac{x^2}{a^2}-\tfrac{y^2}{b^2}=1$ el **eje transversal** (*transverse axis*) mide $2a$ y los vértices son $(\pm a,0)$; el **eje conjugado** (*conjugate axis*) mide $2b$. Los focos están en $(\pm c,0)$ con $c^2=a^2+b^2$ y $e=c/a>1$. Las ramas se acercan a dos rectas.

**Proposición 4.11** (asíntotas de la hipérbola). La distancia vertical entre la rama $y=\tfrac ba\sqrt{x^2-a^2}$ y la recta $y=\tfrac ba x$ tiende a $0$ cuando $x$ crece. Las rectas $y=\pm\tfrac bax$ son las **asíntotas** (*asymptotes*).

**Demostración · [Proposición 4.11](https://aaramirez.github.io/mate-geometria/04-conicas.html#c04-asintotas).** $\tfrac bax-\tfrac ba\sqrt{x^2-a^2}=\tfrac ba\cdot\dfrac{a^2}{x+\sqrt{x^2-a^2}}$, multiplicando y dividiendo por el conjugado. El denominador crece sin límite, así que la diferencia tiende a $0$. $\blacksquare$

∎

Con la hipérbola de referencia, en $x=20$ la rama está en $y\approx14{,}70$ y la asíntota $y=\tfrac34x$ en $15$: distan $0{,}30$. El rectángulo auxiliar, de lados $2a$ y $2b$ centrado en el origen, tiene por diagonales a las asíntotas y por semidiagonal a $c$ (en la de referencia, $\sqrt{16+9}=5$).

*Diagrama: **Elipse e hipérbola de referencia.** A la izquierda, $a=5$, $b=3$, $c=4$ forman un triángulo rectángulo; las directrices son $x=\pm25/4$. A la derecha, el rectángulo auxiliar $8\times6$ con sus diagonales (asíntotas $y=\pm\tfrac34x$) y la semidiagonal $c=5$ que lleva a los focos.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/04-conicas.html#04-diagrama-6))

### Práctica (en el navegador): La elipse como lugar de los puntos con suma de distancias constante

Entra a la calculadora de GeoGebra (https://www.geogebra.org/calculator, gratuita y sin registro). En la barra de entrada escribe, una línea cada vez (los nombres de comandos en inglés funcionan en cualquier idioma): `F_1 = (-4, 0)`, `F_2 = (4, 0)`, `c = Circle(F_1, 10)`, `T = Point(c)`, `m = PerpendicularBisector(F_2, T)` y `P = Intersect(m, Line(F_1, T))`. Después escribe `Locus(P, T)`, el comando del lugar geométrico (en español, `LugarGeométrico`). Arrastra `F_2` hacia `F_1`, y luego hacia la derecha hasta salirte del círculo.

**Qué observar:** como $P$ está en la mediatriz de $F_2T$, $PF_2=PT$, y entonces $PF_1+PF_2=F_1T=10$: el lugar es la elipse de suma $10$ (con estos focos, la de referencia). Al juntar los focos la curva se redondea hasta ser la circunferencia de radio $5$. Al separarlos se aplasta, y si la distancia entre focos se acerca a $10$ la elipse se vuelve casi un segmento. Si $F_2$ sale del círculo, la suma ya no puede ser constante y el lugar pasa a ser una hipérbola.

## Propiedades reflectoras: antenas, faros y la galería de los susurros

Un rayo de luz o de sonido que choca contra una curva rebota como si chocara contra su recta tangente: el ángulo con la tangente es el mismo antes y después. Esa **ley de reflexión** (*law of reflection*), junto con las tangentes, tiene tres consecuencias.

**Teorema 4.12** (propiedades reflectoras). 1. **Elipse:** la tangente en $P$ forma ángulos iguales con $PF_1$ y con $PF_2$. Un rayo que sale de un foco rebota hacia el otro.
2. **Parábola:** la tangente en $P$ forma ángulos iguales con $PF$ y con la paralela al eje por $P$. Los rayos paralelos al eje convergen en el foco, y los que salen del foco salen paralelos.
3. **Hipérbola:** la tangente en $P$ biseca el ángulo $\angle F_1PF_2$. Un rayo dirigido a un foco rebota hacia el otro.

La parábola ya está probada: la tangente biseca $\angle FPD$ y $PD$ es paralela al eje. Para la elipse la idea es el principio de Herón: el camino más corto entre dos puntos que toca una recta rebota con ángulos iguales.

**Demostración · [Teorema 4.12](https://aaramirez.github.io/mate-geometria/04-conicas.html#c04-reflexion).** *Elipse.* La recta $t:\ \tfrac{x_0x}{a^2}+\tfrac{y_0y}{b^2}=1$ pasa por $P_0=(x_0,y_0)$ y toca a la elipse solo allí: con los vectores $\vec u=(x/a,\,y/b)$ y $\vec u_0=(x_0/a,\,y_0/b)$, un punto $(x,y)$ de $t$ cumple $\vec u\cdot\vec u_0=1$, y si además está en la elipse, $\lVert\vec u\rVert=1$, lo que obliga $\vec u=\vec u_0$. Cualquier otro punto $Q$ de $t$ tiene $\lVert\vec u\rVert>1$ y queda fuera de la elipse: $QF_1+QF_2>2a$ (la suma es convexa y vale $2c<2a$ en el centro, así que sobre cada semirrecta desde el centro pasa por $2a$ en la elipse y sigue creciendo). Sea $F_1'$ el reflejo de $F_1$ en $t$. Para $Q\in t$, $QF_1=QF_1'$, y como $F_1'$ y $F_2$ quedan a lados opuestos de $t$, la suma $QF_1'+QF_2$ es mínima cuando $Q$ está en el segmento $F_1'F_2$. El mínimo de $QF_1+QF_2$ sobre $t$ se alcanza en $P_0$ (allí vale $2a$ y en los demás puntos, más). Luego $F_1'$, $P_0$ y $F_2$ están alineados: el ángulo de $P_0F_2$ con $t$ es opuesto por el vértice al de $P_0F_1'$, que por el reflejo es el de $P_0F_1$.

*Hipérbola.* La tangente $\tfrac{x_0x}{a^2}-\tfrac{y_0y}{b^2}=1$ deja a $F_1$ y $F_2$ a lados opuestos; ahora $F_1'$ queda del mismo lado que $F_2$, y $|QF_1'-QF_2|\le F_1'F_2$, con igualdad cuando $Q$ está en la recta $F_1'F_2$, fuera del segmento. Como $P_0$ está en $t$ y en la recta $F_1'F_2$, fuera del segmento, $F_1'F_2=|P_0F_1-P_0F_2|=2a$; y $t$ corta esa recta solo en $P_0$, así que en los demás puntos de $t$ la desigualdad es estricta y la diferencia es menor que $2a$. Luego $P_0$ es el máximo y se concluye igual. $\blacksquare$

∎

*Diagrama: **Por qué la elipse refleja de un foco al otro.** Se refleja $F_1$ en la tangente en $P$ y queda $F_1'$. Como $QF_1=QF_1'$ en toda la tangente, el camino más corto de $F_1'$ a $F_2$ que toca la tangente pasa por $P$: los tres puntos están alineados y los ángulos $\alpha$ son iguales. Los pasos están a la derecha.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/04-conicas.html#04-diagrama-7))

> **Laboratorio interactivo: Reflexión: lanza rayos desde un foco de la elipse o de la parábola y mira adónde van tras rebotar**
>
> Arrastra el punto $P$ por la curva y mira la tangente, la normal y los dos ángulos que la lectura da con números. Activa el abanico: los rayos que salen de un foco rebotan en la curva según la ley de reflexión y, en la elipse, todos pasan por el otro foco; en la parábola, todos salen paralelos al eje.
>
> Arrastra el punto naranja por la curva (o toca donde quieras sobre ella), o usa el deslizador. Activa el abanico y mira adónde van los rayos tras rebotar.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/04-conicas.html#04-lab-2

> **En la práctica.** **Curvas que dirigen ondas.** Una antena parabólica de televisión satelital o un radiotelescopio recogen las ondas que llegan paralelas al eje y las concentran en el foco, donde está el receptor; una linterna o un faro hacen lo contrario, con la lámpara en el foco. Los espejos principales de los telescopios reflectores son parabólicos. En medicina, algunos litotriptores (*lithotripters*) usan un reflector elipsoidal (la elipse en 3D): el emisor de ondas queda en un foco y el cálculo renal en el otro. En una sala de techo elíptico dos personas ubicadas en los focos se oyen susurrar a gran distancia (la *whispering gallery*); se suele citar el Salón de las Estatuas del Capitolio de Washington. Y la hipérbola aparece al localizar una fuente por la diferencia de tiempos de llegada de una señal a dos receptores: esa diferencia fija una hipérbola con los receptores en los focos, y con tres receptores se cortan dos hipérbolas.

## Ecuaciones paramétricas racionales y la ecuación polar

Las curvas se pueden recorrer con un parámetro. Las más conocidas son $(a\cos t,\ b\operatorname{sen}t)$ para la elipse, $(a\sec t,\ b\tan t)$ para la rama derecha de la hipérbola y $(pt^2,\ 2pt)$ para $y^2=4px$. Las dos primeras usan trigonometría; ¿se puede describir una cónica solo con fracciones de polinomios, una **parametrización racional** (*rational parametrization*)? Sí, con una recta que gira.

**Proposición 4.13** (parametrización racional). Una recta de pendiente $s$ por $A=(-1,0)$ corta de nuevo a la circunferencia $x^2+y^2=1$ en

$$
P(s)=\left(\frac{1-s^2}{1+s^2},\ \frac{2s}{1+s^2}\right).\tag{4.2}
$$

Para la elipse y la hipérbola de ecuaciones canónicas, $\bigl(a\tfrac{1-s^2}{1+s^2},\ b\tfrac{2s}{1+s^2}\bigr)$ y $\bigl(a\tfrac{1+s^2}{1-s^2},\ b\tfrac{2s}{1-s^2}\bigr)$ las recorren.

**Demostración · [Proposición 4.13](https://aaramirez.github.io/mate-geometria/04-conicas.html#c04-param-racional).** Con $y=s(x+1)$ en $x^2+y^2=1$: $(x+1)\bigl[(x-1)+s^2(x+1)\bigr]=0$. La raíz $x=-1$ es $A$; la otra, $x=\tfrac{1-s^2}{1+s^2}$, da $y=s(x+1)=\tfrac{2s}{1+s^2}$. Para la hipérbola, $\tfrac{(1+s^2)^2-4s^2}{(1-s^2)^2}=1$. $\blacksquare$

∎

Con $s=\tan\tfrac t2$ se recupera $(\cos t,\operatorname{sen}t)$, por las fórmulas del ángulo mitad del [capítulo 9 de Funciones](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html). Si $s$ es racional el punto tiene coordenadas racionales: $s=\tfrac12$ da $(\tfrac35,\tfrac45)$ y $s=\tfrac23$, $(\tfrac5{13},\tfrac{12}{13})$, las ternas $3,4,5$ y $5,12,13$. En la elipse de referencia, $s=\tfrac12$ da $(3;\,2{,}4)$, y en la hipérbola, $(\tfrac{20}3,4)$. El punto $A$ corresponde a $s\to\infty$.

*Diagrama: **Una circunferencia con puras fracciones.** Cada recta por $A=(-1,0)$ con pendiente $s$ corta al círculo en un punto $P(s)$. A la derecha, la tabla de algunos valores de $s$, con sus puntos y las ternas pitagóricas que dan.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/04-conicas.html#04-diagrama-8))

Otra descripción, la **ecuación polar** (*polar equation*), usa las polares del [capítulo 3](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html) ([Definición 3.2](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#c03-polares)). Con el foco en el origen y la directriz en la recta $x=d$, $d>0$, la distancia de $P=(r\cos\theta,r\operatorname{sen}\theta)$ a la directriz es $d-r\cos\theta$.

**Teorema 4.14** (ecuación polar de una cónica). La cónica de excentricidad $e$, foco en el origen y directriz $x=d$ tiene la ecuación polar

$$
r=\frac{e\,d}{1+e\cos\theta}.\tag{4.3}
$$

**Demostración · [Teorema 4.14](https://aaramirez.github.io/mate-geometria/04-conicas.html#c04-polar).** $PF=e\operatorname{dist}(P,d)$ se escribe $r=e\,(d-r\cos\theta)$, de donde $r(1+e\cos\theta)=ed$. $\blacksquare$

∎

Con $e<1$ el denominador nunca se anula y $r$ describe una elipse cerrada. Con $e=1$ se anula en $\theta=\pi$: la parábola se abre hacia la izquierda. Con $e>1$ se anula cuando $\cos\theta=-1/e$, las direcciones de las asíntotas; los valores con $r<0$ dan la otra rama. El numerador $\ell=ed$ es el **semilado recto** (*semi-latus rectum*), el valor de $r$ en $\theta=\tfrac\pi2$. En la elipse de referencia, $\ell=a(1-e^2)=1{,}8$, y $r=\tfrac{1{,}8}{1+0{,}8\cos\theta}$ vale $1$ en $\theta=0$ ($a-c$, la distancia al foco más cercano) y $9$ en $\theta=\pi$ ($a+c$).

*Diagrama: **Un foco, cuatro excentricidades.** Las cuatro cónicas $r=\tfrac2{1+e\cos\theta}$ con $e=0$; $0{,}5$; $1$ y $1{,}5$ comparten el foco en el origen y el semilado recto $2$, y por eso pasan por $(0,\pm2)$. Al subir $e$ la curva se abre: círculo, elipse, parábola, hipérbola. La rama punteada es la otra rama de la hipérbola.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/04-conicas.html#04-diagrama-9))

Es la fórmula de la mecánica celeste: Kepler dio las elipses de los planetas, y Newton, al generalizar sus leyes, mostró que un cuerpo atraído por el Sol describe una cónica con el Sol en un foco. La Tierra tiene $e\approx0{,}017$ (casi una circunferencia), el cometa Halley $e\approx0{,}97$ (una elipse muy alargada) y algunos cuerpos que pasan una sola vez, como el objeto interestelar 'Oumuamua ($e\approx1{,}2$), siguen una hipérbola.

## Ejercicios

**Ejercicio 4.1** ★☆☆. Para la elipse $16x^2+25y^2=400$, halla $a$, $b$, $c$, $e$, los focos, los vértices y las directrices.

**Pista.** Divide entre $400$ para llegar a la forma canónica, y usa $c^2=a^2-b^2$.

**Solución.** $\tfrac{x^2}{25}+\tfrac{y^2}{16}=1$: $a=5$, $b=4$, $c=3$, $e=\tfrac35$. Focos $(\pm3,0)$, vértices $(\pm5,0)$ y $(0,\pm4)$, directrices $x=\pm\tfrac{25}3$.

**Ejercicio 4.2** ★☆☆. Para la hipérbola $\tfrac{x^2}9-\tfrac{y^2}{16}=1$, halla los focos, $e$ y las asíntotas, y comprueba con el punto $(3\sqrt2,\,4)$ que cumple la ecuación.

**Pista.** Aquí $c^2=a^2+b^2$. Las asíntotas son $y=\pm\tfrac bax$.

**Solución.** $c=5$, focos $(\pm5,0)$, $e=\tfrac53$, asíntotas $y=\pm\tfrac43x$. Con el punto: $\tfrac{18}9-\tfrac{16}{16}=2-1=1$.

**Ejercicio 4.3** ★☆☆. Halla el foco, la directriz y el lado recto de la parábola $x^2=-12y$.

**Pista.** Compárala con $x^2=4py$, que se abre en la dirección del eje $y$.

**Solución.** $4p=-12$, $p=-3$: se abre hacia abajo, el foco es $(0,-3)$, la directriz $y=3$ y el lado recto mide $|4p|=12$.

**Ejercicio 4.4** ★★☆. Completa cuadrados en $9x^2+4y^2-18x+16y-11=0$ e identifica la cónica, su centro, los semiejes y los focos.

**Pista.** Agrupa $9(x^2-2x)+4(y^2+4y)$ y suma lo mismo en el segundo miembro.

**Solución.** $9(x-1)^2+4(y+2)^2=36$, o $\tfrac{(x-1)^2}4+\tfrac{(y+2)^2}9=1$: elipse de centro $(1,-2)$, eje mayor vertical, $a=3$, $b=2$, $c=\sqrt5$, focos $(1,-2\pm\sqrt5)$.

**Ejercicio 4.5** ★★☆. Halla la ecuación del lugar de los puntos cuya distancia a $(3,0)$ es la mitad de la distancia a la recta $x=12$, e identifícalo.

**Pista.** Escribe $PF=\tfrac12\operatorname{dist}(P,d)$, eleva al cuadrado y agrupa.

**Solución.** $4\bigl((x-3)^2+y^2\bigr)=(12-x)^2$ da $3x^2+4y^2=108$, o $\tfrac{x^2}{36}+\tfrac{y^2}{27}=1$: elipse con $a=6$, $c=3$ (el foco $(3,0)$) y directriz $x=a/e=12$.

**Ejercicio 4.6** ★★☆. Halla la tangente a $\tfrac{x^2}{25}+\tfrac{y^2}9=1$ en $(3;\,2{,}4)$ y comprueba con [Teorema 3.17](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#c03-dist-recta) que el producto de las distancias de $F_1$ y $F_2$ a ella es $b^2=9$.

**Pista.** La tangente es $\tfrac{x_0x}{25}+\tfrac{y_0y}9=1$. Escríbela como $9x+20y-75=0$.

**Solución.** La tangente es $9x+20y=75$. $F_1=(-4,0)$ dista $\tfrac{|-36-75|}{\sqrt{481}}=\tfrac{111}{\sqrt{481}}$ y $F_2=(4,0)$, $\tfrac{39}{\sqrt{481}}$. El producto es $\tfrac{4329}{481}=9$.

**Ejercicio 4.7** ★★★. Sea $P$ un punto de $y^2=4px$ y $F$ el foco. Demuestra que la circunferencia de diámetro $PF$ es tangente a la recta $x=0$ (la tangente en el vértice).

**Pista.** Calcula el radio, $PF/2$, con la definición, y la distancia del centro a $x=0$.

**Solución.** $PF=x_0+p$ (distancia a la directriz), así que el radio es $\tfrac{x_0+p}2$. El centro es el punto medio $(\tfrac{x_0+p}2,\tfrac{y_0}2)$, que dista de $x=0$ exactamente $\tfrac{x_0+p}2$: la distancia es igual al radio.

**Ejercicio 4.8** ★★★. Demuestra que el producto de las distancias de un punto de la hipérbola $\tfrac{x^2}{a^2}-\tfrac{y^2}{b^2}=1$ a sus dos asíntotas es constante, e igual a $\tfrac{a^2b^2}{c^2}$.

**Pista.** Las asíntotas son $bx-ay=0$ y $bx+ay=0$; usa la distancia punto-recta.

**Solución.** Las distancias son $\tfrac{|bx-ay|}{c}$ y $\tfrac{|bx+ay|}{c}$ (porque $\sqrt{a^2+b^2}=c$). Su producto es $\tfrac{|b^2x^2-a^2y^2|}{c^2}=\tfrac{a^2b^2}{c^2}$, pues $b^2x^2-a^2y^2=a^2b^2$. En la de referencia, $\tfrac{144}{25}=5{,}76$.

## Con la IA

### Prompt para la IA: Practicar la identificación de cónicas

```
Dame, de a una, ecuaciones como $4x^2+9y^2-16x+18y-11=0$ o $y^2-6y-8x+25=0$. Para cada una quiero decidir sin ayuda de qué cónica se trata, completando cuadrados, y darte su centro o vértice, sus focos y su excentricidad. Corrige mis pasos y, si me equivoco, no me des el resultado: pregúntame qué signo o qué coeficiente revisé mal.
```

### Prompt para la IA: Revisar una demostración con focos

```
Voy a escribirte mi demostración de que la tangente a una elipse forma ángulos iguales con los radios focales, paso a paso. No me la resuelvas: dime en qué paso uso algo sin justificar (por ejemplo, que los demás puntos de la tangente quedan fuera de la elipse) y propón que haga la misma demostración con la hipérbola.
```

## La idea clave

Una cónica es la sección de un cono y, a la vez, el lugar de los puntos cuya distancia a un foco es $e$ veces la distancia a una directriz. De esa definición salen las ecuaciones canónicas, las tangentes como bisectrices de los radios focales, la reflexión de un foco al otro y la ecuación polar $r=\tfrac{ed}{1+e\cos\theta}$. Las cuatro cónicas son la misma curva vista desde distintos ángulos: la excentricidad las ordena.

## Pruébate

### Pruébate

- **¿Qué ángulo debe tener el plano de corte para que la sección de un cono sea una parábola?**
  Respuesta: Debe formar con el eje el mismo ángulo que la generatriz, $\beta=\alpha$: ser paralelo a una generatriz.
- **¿Cuánto vale $PF_1+PF_2$ en $\tfrac{x^2}{25}+\tfrac{y^2}9=1$ y por qué no depende de $P$?**
  Respuesta: Vale $2a=10$; con las esferas de Dandelin, $PF_1+PF_2=Q_1Q_2$, igual en todas las generatrices.
- **¿Qué cónica es $x^2-4y^2=4$ y cuáles son sus asíntotas?**
  Respuesta: Hipérbola $\tfrac{x^2}4-y^2=1$, con asíntotas $y=\pm\tfrac12x$.
- **¿Dónde se pone el receptor de una antena parabólica y por qué?**
  Respuesta: En el foco, porque los rayos paralelos al eje rebotan hacia él.
- **¿Qué excentricidad tiene una elipse con $a=5$ y $b=3$?**
  Respuesta: $c=4$ y $e=\tfrac45=0{,}8$.
- **¿Para qué valores de $e$ el denominador de $r=\tfrac{ed}{1+e\cos\theta}$ nunca se anula?**
  Respuesta: Para $e<1$, la elipse.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo dedujo Kepler que Marte describe una elipse, usando las medidas de Tycho Brahe?
   Pista: busca «Kepler Marte Tycho Brahe órbita elíptica».
2. ¿Por qué la trayectoria de un proyectil sin aire es una parábola y qué cambia con el aire?
   Pista: busca «tiro parabólico resistencia del aire».
3. ¿Por qué un telescopio Cassegrain usa un espejo secundario hiperbólico?
   Pista: busca «telescopio Cassegrain espejo hiperbólico».
4. ¿Qué dice el principio de Fermat sobre la reflexión y cómo explica que la elipse lleve la luz de un foco al otro?
   Pista: busca «principio de Fermat reflexión elipse».
5. ¿Qué superficie sale al girar una elipse alrededor de uno de sus ejes?
   Pista: busca «elipsoide de revolución cuádricas».

## Para saber más

### Para saber más

- [GeoGebra Geometría](https://www.geogebra.org/geometry) · el tablero gratuito de la práctica, para construir cónicas con regla y compás virtuales
- [Dandelin spheres (Wikipedia)](https://en.wikipedia.org/wiki/Dandelin_spheres) · las esferas de la demostración, con figuras, en inglés
- [Conic section (Wikipedia)](https://en.wikipedia.org/wiki/Conic_section) · las propiedades de las cuatro curvas y su historia, en inglés
- [Apollonius of Perga (MacTutor)](https://mathshistory.st-andrews.ac.uk/Biographies/Apollonius/) · la biografía del autor de Las cónicas, en inglés
- [Leyes de Kepler (Wikipedia)](https://en.wikipedia.org/wiki/Kepler%27s_laws_of_planetary_motion) · las órbitas como elipses con el Sol en un foco, en inglés
