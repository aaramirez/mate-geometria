---
titulo: "La circunferencia"
curso: "Geometría"
posicion: "Capítulo 02 de 11"
url: https://aaramirez.github.io/mate-geometria/02-circunferencia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La circunferencia

*Clava una estaca, ata una cuerda y camina con la cuerda tensa: dibujaste una circunferencia, la única curva que se ve igual desde cualquier punto de ella. Esa simetría deja una cosecha de teoremas con regla y compás: un ángulo inscrito vale la mitad del central, la tangente es perpendicular al radio, los ángulos opuestos de un cuadrilátero inscrito suman media vuelta y el producto de las distancias de un punto a los cortes de una secante no depende de la secante. Los demostrarás a la manera de Euclides y después con coordenadas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-geometria/02-circunferencia.html.

El material de Matemática está en proceso de curado: puede tener errores.

## La circunferencia como lugar geométrico

Una estaca, una cuerda tensa y un lápiz en el otro extremo: al dar la vuelta, el lápiz queda siempre a la misma distancia de la estaca. Esa regla («a la misma distancia de un punto») es toda la definición. Y la regla, más que la figura, es la idea: un **lugar geométrico** (*locus*) es el conjunto de todos los puntos del plano que cumplen una condición, y solo ellos.

**Definición 2.1** (lugar geométrico y circunferencia). Un **lugar geométrico** es el conjunto de los puntos del plano que cumplen una condición dada. La **circunferencia** (*circle*, la curva) de centro $O$ y radio $r>0$ es el lugar geométrico de los puntos $P$ con $PO=r$. El **círculo** (*disk*) es la circunferencia junto con los puntos que quedan adentro, los de $PO<r$.

**Ejemplo 2.2** (otros lugares que ya conoces). La mediatriz de $\overline{AB}$ es el lugar de los puntos con $PA=PB$ ([Teorema 1.16](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-mediatriz)). Las rectas paralelas a $r$ a distancia $d$ son el lugar de los puntos a distancia $d$ de $r$. Y la bisectriz ([Teorema 1.17](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-bisectriz)) es el lugar de los puntos a igual distancia de dos lados. Cada condición dibuja una figura.

*Diagrama: **Tres reglas, tres lugares.** Una sola distancia fija a un punto da la circunferencia; la igualdad de dos distancias da la mediatriz; una distancia fija a una recta da dos paralelas. Cada punto naranja cumple la regla de su panel.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#02-diagrama-1))

Con coordenadas, la regla se vuelve una ecuación. Si $O=(a,b)$ y $P=(x,y)$, el teorema de Pitágoras ([Teorema 1.22](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-pitagoras)) da $PO^2=(x-a)^2+(y-b)^2$ (el [capítulo 3](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html) lo formaliza como distancia). Entonces

$$
(x-a)^2+(y-b)^2=r^2\tag{2.1}
$$

es la circunferencia de centro $(a,b)$ y radio $r$, y el signo de $(x-a)^2+(y-b)^2-r^2$ dice si $P$ está adentro (negativo), sobre ella (cero) o afuera (positivo). Esa misma cantidad reaparecerá al final como la «potencia» de un punto.

**Ejemplo 2.3** (una circunferencia por tres vértices). La circunferencia $(x-3)^2+(y-1)^2=10$ tiene centro $(3,1)$ y radio $\sqrt{10}$. Pasa por los tres vértices del triángulo de referencia ([Ejemplo 1.21](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-ej-referencia)): $A=(0,0)$ da $9+1=10$, $B=(6,0)$ da $9+1=10$ y $C=(2,4)$ da $1+9=10$. Y el punto $(3,0)$, en cambio, da $0+1=1<10$: está adentro.

## Arco, cuerda, radio y diámetro

Con la circunferencia ya hay un vocabulario. Un **radio** (*radius*) une el centro con un punto de la circunferencia. Una **cuerda** (*chord*) une dos puntos de ella y un **diámetro** (*diameter*) es una cuerda que pasa por el centro; mide $2r$. Una **secante** (*secant*) es una recta que la corta en dos puntos. Dos puntos $A$ y $B$ de la circunferencia la parten en dos **arcos** (*arcs*), y la medida de cada arco, en grados, es la del ángulo central que lo abarca ($360^\circ$ la vuelta completa, $180^\circ$ una semicircunferencia).

*Diagrama: **Las partes de una circunferencia.** El radio sale del centro $O$; el diámetro es la cuerda que pasa por $O$; la cuerda une dos puntos y deja un arco; la secante corta en dos puntos y la tangente toca en uno solo, perpendicular al radio.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#02-diagrama-2))

**Teorema 2.4** (el radio perpendicular a una cuerda). La mediatriz de una cuerda pasa por el centro. En consecuencia, el radio perpendicular a una cuerda la parte por la mitad, y el diámetro es la cuerda más larga: $AB\le 2r$.

**Demostración · [Teorema 2.4](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-cuerda).** Si $A$ y $B$ están en la circunferencia, $OA=OB=r$, así que $O$ equidista de $A$ y de $B$ y por [Teorema 1.16](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-mediatriz) está en la mediatriz de $\overline{AB}$. Esa recta es perpendicular a la cuerda por su punto medio, que es lo que dice el resto. Por la desigualdad triangular, $AB\le AO+OB=2r$, con igualdad cuando $O$ está en $\overline{AB}$. $\blacksquare$

∎

Este teorema es el que dice dónde buscar el centro: en las mediatrices de las cuerdas. Dos cuerdas bastan.

**Proposición 2.5** (la circunferencia por tres puntos). Por tres puntos no alineados pasa exactamente una circunferencia. Por tres puntos alineados no pasa ninguna.

La idea: el centro tiene que estar en dos mediatrices a la vez, y dos rectas no paralelas se cortan en un único punto.

**Demostración · [Proposición 2.5](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-tres-puntos).** Si una circunferencia pasa por $A$, $B$ y $C$, su centro $O$ está en la mediatriz de $\overline{AB}$ y en la de $\overline{BC}$ (teorema anterior). Si $A$, $B$ y $C$ no están alineados, esas mediatrices no son paralelas y se cortan en un solo punto, el circuncentro de [Teorema 1.18](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-circuncentro): el centro está determinado, y el radio es $OA$. Existe, porque ese punto equidista de los tres. Si están alineados, las mediatrices de $\overline{AB}$ y $\overline{BC}$ son perpendiculares a la misma recta, luego paralelas, y no hay centro. $\blacksquare$

∎

*Diagrama: **La circunferencia por tres puntos, con regla y compás.** (1) Los puntos $A$, $B$, $C$. (2) La mediatriz de $AB$: arcos del mismo radio desde $A$ y desde $B$, y la recta por sus cortes. (3) Lo mismo con $BC$: las dos rectas se cortan en $O$. (4) El compás con centro $O$ y abertura $OA$ traza la circunferencia.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#02-diagrama-3))

**Ejemplo 2.6** (el centro, con coordenadas). Para el triángulo de referencia, la mediatriz de $AB$ es la recta $x=3$ (pasa por el punto medio $(3,0)$ y es perpendicular al eje). El lado $BC$ tiene punto medio $(4,2)$ y pendiente $-1$, así que su mediatriz tiene pendiente $1$: $y-2=x-4$, es decir $y=x-2$. Se cortan en $x=3$, $y=1$: el centro es $O=(3,1)$ y $R^2=OA^2=3^2+1^2=10$. La tercera mediatriz, la de $CA$ (punto medio $(1,2)$, pendiente $2$), es $y-2=-\tfrac12(x-1)$, y en $x=3$ da $y=1$: también pasa por $O$, como asegura [Teorema 1.18](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-circuncentro).

> **Laboratorio interactivo: La circunferencia por tres puntos: arrastra tres puntos y mira la construcción con regla y compás paso a paso, con las mediatrices que se cortan en el centro; alinéalos y mira que el centro se va al infinito**
>
> Avanza de a un paso: la mediatriz de $AB$ con arcos del mismo radio, la de $BC$, el centro $O$ y la circunferencia. Mueve $A$, $B$ y $C$ (o usa las flechas) y compara con el triángulo de referencia, cuyo centro es $(3, 1)$. Con «Alinear los tres», las mediatrices quedan paralelas y no hay circunferencia.
>
> Arrastra A, B o C (o elige un punto y usa las flechas, que mueven medio paso). Avanza paso a paso con regla y compás. Con «Alinear los tres» las mediatrices quedan paralelas.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/02-circunferencia.html#02-lab-3

## El teorema del ángulo central y el ángulo inscrito

Un **ángulo central** (*central angle*) tiene su vértice en el centro $O$. Un **ángulo inscrito** (*inscribed angle*) tiene su vértice $P$ en la circunferencia y sus lados son cuerdas $PA$ y $PB$; **abarca** el arco $AB$ que queda entre sus lados, el que no contiene a $P$.

**Teorema 2.7** (ángulo inscrito). Un ángulo inscrito mide la mitad del arco que abarca, es decir, la mitad del ángulo central que abarca el mismo arco: $\angle APB=\tfrac12\,\angle AOB$.

La idea: se resuelve primero cuando un lado pasa por el centro, con un triángulo isósceles, y los demás casos se arman con ese. El centro puede estar sobre un lado, dentro del ángulo o fuera.

*Diagrama: **Los tres casos.** El ángulo inscrito $\theta$ en $P$ y el central $2\theta$ sobre el mismo arco $AB$ (rosa grueso), con el centro $O$ dentro del ángulo, sobre uno de sus lados o fuera.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#02-diagrama-4))

**Demostración · [Teorema 2.7](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-inscrito).** **Caso 2, $O$ sobre un lado** (por ejemplo, $PB$ es un diámetro). Como $OP=OA=r$, el triángulo $OPA$ es isósceles y $\angle OAP=\angle OPA=\theta$ ([Teorema 1.11](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-isosceles)). El ángulo $\angle AOB$ es exterior a ese triángulo, y un ángulo exterior es la suma de los dos interiores no adyacentes ([Lema 1.6](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-exterior)): $\angle AOB=\theta+\theta=2\theta$.

**Caso 1, $O$ dentro del ángulo.** Se traza el diámetro $PD$. Queda $\angle APB=\angle APD+\angle DPB$, y cada sumando cae en el caso 2: $\angle APD=\tfrac12\angle AOD$ y $\angle DPB=\tfrac12\angle DOB$. Al sumar, $\angle APB=\tfrac12\angle AOB$.

**Caso 3, $O$ fuera del ángulo.** Con el mismo diámetro $PD$ el ángulo $\angle APB$ es ahora la diferencia $\angle APD-\angle BPD$, y las dos medidas están en el caso 2. Se resta en lugar de sumar y sale igual. $\blacksquare$

∎

*Diagrama: **La demostración, dibujada.** A la izquierda el caso del diámetro: el triángulo isósceles $OPA$ y su ángulo exterior en $O$. A la derecha, el caso con el centro adentro, partido en dos con el diámetro $PD$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#02-diagrama-5))

Dos consecuencias se usan a cada paso.

**Corolario 2.8** (mismo arco, mismo ángulo). Todos los ángulos inscritos que abarcan el mismo arco son iguales. Si el vértice cruza al otro arco, el ángulo pasa a valer $180^\circ$ menos el anterior.

**Demostración · [Corolario 2.8](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-mismo-arco).** Cada uno mide la mitad del mismo arco. Si $P$ pasa al arco opuesto, el nuevo ángulo abarca el arco complementario, de $360^\circ-m$, y mide $180^\circ-\tfrac m2$. $\blacksquare$

∎

**Corolario 2.9** (Tales: el ángulo en una semicircunferencia). Un ángulo inscrito que abarca una semicircunferencia es recto. Recíprocamente, si $\angle APB=90^\circ$, entonces $AB$ es un diámetro.

**Demostración · [Corolario 2.9](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-semicirculo).** Si $AB$ es un diámetro, abarca un arco de $180^\circ$ y el inscrito mide $90^\circ$. Recíprocamente, un inscrito de $90^\circ$ abarca un arco de $180^\circ$, y una cuerda que subtiende media vuelta pasa por el centro. $\blacksquare$

∎

**Ejemplo 2.10** (comprobarlo con coordenadas). En la circunscrita del triángulo de referencia, el arco $AB$ que no contiene a $C$ es abarcado por $\angle ACB$. Con $\overrightarrow{OA}=(-3,-1)$ y $\overrightarrow{OB}=(3,-1)$, el producto escalar ([Definición 3.10](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#c03-escalar)) es $-9+1=-8$ y las longitudes valen $\sqrt{10}$ cada una: $\cos\angle AOB=-8/10=-0{,}8$ y $\angle AOB\approx143{,}13^\circ$. En $C$: $\overrightarrow{CA}=(-2,-4)$, $\overrightarrow{CB}=(4,-4)$, producto $-8+16=8$ y normas $\sqrt{20}$ y $\sqrt{32}$, de modo que $\cos\angle ACB=8/\sqrt{640}\approx0{,}316$ y $\angle ACB\approx71{,}57^\circ$. Es la mitad de $143{,}13^\circ$, como asegura el teorema.

> **Laboratorio interactivo: Ángulo inscrito: mueve el vértice sobre la circunferencia y mira que el ángulo no cambia mientras abarque el mismo arco**
>
> Mueve el vértice $P$ por la circunferencia y cambia el arco $AB$ con el deslizador. El ángulo en $P$ se calcula con las coordenadas y la lectura lo compara con la mitad del arco abarcado. Activa los cuatro vértices de adorno para ver que todos dan el mismo valor, y cruza el arco $AB$ para ver que el ángulo pasa a valer $180^\circ$ menos.
>
> Arrastra el punto naranja P por la circunferencia, o usa los deslizadores. Mientras P no cruce el arco AB, el ángulo en P no cambia; cuando lo cruza, pasa a valer 180° menos lo que valía.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/02-circunferencia.html#02-lab-1

## La tangente y su perpendicularidad al radio

Una recta que se acerca a una circunferencia puede cortarla en dos puntos (secante), en uno o en ninguno. El caso límite, en el que los dos puntos de corte se juntan, es la tangente.

**Definición 2.11** (tangente). Una **tangente** (*tangent line*) a una circunferencia es una recta que tiene con ella un solo punto en común, el **punto de tangencia** (*point of tangency*).

**Teorema 2.12** (la tangente es perpendicular al radio). Una recta $t$ que pasa por el punto $T$ de la circunferencia es tangente si y solo si es perpendicular al radio $OT$.

La idea: si la recta se ladea, tiene que volver a entrar a la circunferencia; si es perpendicular, cualquier otro punto queda más lejos que $T$ y se sale.

**Demostración · [Teorema 2.12](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-tg-perp).** **Camino sintético.** Supón que $t$ es tangente en $T$ pero no perpendicular a $OT$. Sea $H$ el pie de la perpendicular desde $O$ a $t$, con $H\ne T$, y $T'$ el simétrico de $T$ respecto de $H$ sobre $t$. Los triángulos rectángulos $OHT$ y $OHT'$ son congruentes (cateto $OH$ común y $HT=HT'$), de modo que $OT'=OT=r$ y $T'$ sería un segundo punto común: contradicción. Recíprocamente, si $t\perp OT$ y $Q$ es otro punto de $t$, por [Teorema 1.22](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-pitagoras) $OQ^2=OT^2+TQ^2>r^2$, y $Q$ queda afuera.

**Camino analítico.** Con $O=(0,0)$ y $T=(x_0,y_0)$, donde $x_0^2+y_0^2=r^2$, la recta por $T$ perpendicular al vector $(x_0,y_0)$ (perpendicularidad con el producto escalar del [capítulo 3](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html)) es $x_0(x-x_0)+y_0(y-y_0)=0$, es decir,

$$
x_0x+y_0y=r^2.\tag{2.2}
$$

Los puntos de esa recta son $Q=(x_0-s\,y_0,\ y_0+s\,x_0)$ con $s$ real (se suma a $T$ un múltiplo del vector $(-y_0,x_0)$, perpendicular a $(x_0,y_0)$). Sustituir en la circunferencia da $\lvert Q\rvert^2=r^2+s^2r^2$, que vale $r^2$ solo si $s=0$: la única solución es $Q=T$. $\blacksquare$

∎

**Ejemplo 2.13** (la tangente en A a la circunscrita). Con centro $(3,1)$ la ecuación se traslada: $(x_0-3)(x-3)+(y_0-1)(y-1)=r^2$. En $A=(0,0)$ da $-3(x-3)-(y-1)=10$, es decir, $3x+y=0$, la recta $y=-3x$. Su dirección $(1,-3)$ es perpendicular a $\overrightarrow{OA}=(-3,-1)$: $-3+3=0$.

De la perpendicularidad salen las dos tangentes desde un punto exterior.

**Proposición 2.14** (las dos tangentes desde un punto). Desde un punto $P$ exterior salen exactamente dos tangentes, con puntos de tangencia $T_1$ y $T_2$. Cumplen $PT_1=PT_2=\sqrt{OP^2-r^2}$ y la recta $OP$ biseca el ángulo $\angle T_1PT_2$.

**Demostración · [Proposición 2.14](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-tangentes-iguales).** Un punto $T$ de la circunferencia da una tangente por $P$ si y solo si $\angle OTP=90^\circ$ ([Teorema 2.12](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-tg-perp)), es decir, si $T$ está en la circunferencia de diámetro $OP$ ([Corolario 2.9](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-semicirculo)). Esa circunferencia corta a la dada en dos puntos, $T_1$ y $T_2$ (porque $OP>r$). Los triángulos rectángulos $OT_1P$ y $OT_2P$ tienen $OT_1=OT_2=r$ y la hipotenusa $OP$ común. Por Pitágoras $PT_1^2=PT_2^2=OP^2-r^2$, y por LLL son congruentes, de donde $\angle T_1PO=\angle T_2PO$. $\blacksquare$

∎

*Diagrama: **Las tangentes desde $P$, con regla y compás.** Se halla el punto medio $M$ de $OP$, se traza la circunferencia de centro $M$ que pasa por $O$ y $P$ y se marcan sus cortes con la dada. Con $r=2$ y $OP=5$, cada tangente mide $\sqrt{21}$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#02-diagrama-6))

**Proposición 2.15** (ángulo entre tangente y cuerda). El ángulo entre una tangente en $A$ y una cuerda $AB$ es igual al ángulo inscrito que abarca el arco $AB$ de ese lado.

**Demostración · [Proposición 2.15](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-tangente-cuerda).** Sea $AD$ el diámetro por $A$. La tangente en $A$ es perpendicular a $AD$ ([Teorema 2.12](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-tg-perp)), así que el ángulo entre tangente y cuerda es $90^\circ-\angle BAD$. En el triángulo $ABD$, $\angle ABD=90^\circ$ ([Corolario 2.9](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-semicirculo)), por lo que $\angle ADB=90^\circ-\angle BAD$. Y $\angle ADB$ es un inscrito que abarca el arco $AB$. $\blacksquare$

∎

En el ejemplo anterior, la tangente $y=-3x$ forma con la cuerda $AB$ (el eje $x$) un ángulo cuya tangente es $3$, es decir, $71{,}57^\circ=\angle ACB$.

> **Laboratorio interactivo: Tangentes desde un punto exterior: acerca el punto y mira cómo los dos segmentos tangentes miden lo mismo**
>
> Mueve $P$ con el ratón o con los deslizadores. Los dos segmentos $PT_1$ y $PT_2$ se dibujan con sus ángulos rectos en $T_1$ y $T_2$ y la lectura los mide; la circunferencia punteada de diámetro $OP$ muestra de dónde salen los puntos de tangencia. Cuando $P$ entra al círculo, no hay tangentes.
>
> Arrastra el punto naranja P (o usa los deslizadores) y acércalo a la circunferencia: los dos segmentos tangentes se acortan al mismo ritmo. Si P entra al círculo, no hay tangentes.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/02-circunferencia.html#02-lab-2

## Cuadriláteros cíclicos

Si cuatro vértices de un cuadrilátero están en una misma circunferencia, ese cuadrilátero hereda de ella una regla sobre sus ángulos.

**Definición 2.16** (cuadrilátero cíclico). Un **cuadrilátero cíclico** (*cyclic quadrilateral*) es un cuadrilátero cuyos cuatro vértices están en una misma circunferencia (está **inscrito** en ella).

**Teorema 2.17** (ángulos opuestos de un cuadrilátero cíclico). Un cuadrilátero convexo $ABCD$ es cíclico si y solo si sus ángulos opuestos suman $180^\circ$: $\angle A+\angle C=\angle B+\angle D=180^\circ$.

La idea: los dos ángulos opuestos abarcan arcos que se completan hasta la vuelta, y la mitad de $360^\circ$ es $180^\circ$. Para el recíproco se compara con el verdadero punto de la circunferencia.

**Demostración · [Teorema 2.17](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-ciclico-ang).** ($\Rightarrow$) Si $ABCD$ está inscrito, $\angle A$ abarca el arco $BCD$ y $\angle C$ abarca el arco $DAB$. Esos arcos suman $360^\circ$ y, por [Teorema 2.7](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-inscrito), $\angle A+\angle C=\tfrac12\cdot360^\circ=180^\circ$.

($\Leftarrow$) Supón $\angle B+\angle D=180^\circ$. Sea $\omega$ la circunferencia por $A$, $B$, $C$ ([Proposición 2.5](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-tres-puntos)) y $M$ el punto medio de $\overline{AC}$, que queda dentro de $\omega$. Por ser convexo, $D$ y $B$ están a lados opuestos de $AC$. Si $D$ no estuviera en $\omega$, el rayo $MD$ cortaría a $\omega$ en un punto $E$ de ese mismo lado, y como $ABCE$ es cíclico, $\angle AEC=180^\circ-\angle B=\angle ADC$. Pero $D$ no puede estar adentro ni afuera. Si $D$ está adentro, queda en el interior del triángulo $AEC$; se prolonga $AD$ hasta $F$ sobre $EC$ y

$$
\angle ADC>\angle DFC>\angle AEC,
$$

cada desigualdad por ser un ángulo exterior de un triángulo ([Lema 1.6](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-exterior)): $\angle ADC$ lo es de $DFC$ y $\angle DFC$ lo es de $AEF$. Entonces $\angle ADC>\angle AEC$, y contradice la igualdad. Si $D$ está afuera, $E$ queda dentro del triángulo $ADC$ y el mismo argumento con los papeles cambiados da $\angle AEC>\angle ADC$, otra contradicción. Por tanto $D$ está en $\omega$. $\blacksquare$

∎

*Diagrama: **Cuando $D$ se sale de la circunferencia.** Los tres cuadriláteros comparten $A$, $B$ y $C$. Con $D$ sobre la circunferencia, $\angle B+\angle D=180^\circ$; con $D$ adentro, más; con $D$ afuera, menos.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#02-diagrama-7))

**Ejemplo 2.18** (quiénes son cíclicos). Todo rectángulo es cíclico: sus ángulos miden $90^\circ$ y los opuestos suman $180^\circ$. También el trapecio isósceles. Un paralelogramo que no es rectángulo no lo es: sus ángulos opuestos son iguales, así que suman $180^\circ$ solo si valen $90^\circ$ cada uno.

### Práctica (en el navegador): Un cuadrilátero inscrito en GeoGebra

Entra a GeoGebra Geometría (https://www.geogebra.org/geometry, gratuita y sin registro). Dibuja una circunferencia de centro $O$ que pase por un punto. Con «Punto en objeto» marca $A$, $B$, $C$ y $D$ sobre ella, en sentido contrario a las agujas del reloj, y únelos con «Polígono». Con «Ángulo», haz clic dentro del polígono: GeoGebra marca los cuatro ángulos interiores (si aparecen de $360^\circ$ menos lo esperado, rehaz el polígono en el otro sentido). Escribe en la barra de entrada la suma de dos opuestos, por ejemplo `α + γ` (si los nombres son otros, usa los que ves), y la de los otros dos, y arrastra los vértices. Después crea con «Punto» un punto libre $E$ fuera de la circunferencia, cerca de $D$, dibuja el polígono $ABCE$, mide sus ángulos y arrastra $E$ hacia adentro y hacia afuera.

**Qué observar:** mientras los cuatro vértices estén sobre la circunferencia, cada suma de opuestos da $180^\circ$ aunque muevas cualquiera de ellos. Con $E$ libre la suma de $\angle B+\angle E$ solo es $180^\circ$ si $E$ cae exactamente sobre la circunferencia; más adentro da más y más afuera da menos, igual que en el laboratorio.

> **Laboratorio interactivo: Cuadrilátero cíclico: arrastra los cuatro vértices y mira la suma de los ángulos opuestos; saca un vértice de la circunferencia y mira cuándo deja de dar 180°**
>
> Los vértices $A$, $B$, $C$ y $D$ se arrastran por la circunferencia, y $D$ también puede salirse: con el deslizador de distancia, o arrastrándolo hacia adentro o afuera. La lectura mide los cuatro ángulos interiores y las dos sumas de ángulos opuestos.
>
> Arrastra los vértices por la circunferencia. El vértice D también se puede sacar: arrástralo hacia adentro o hacia afuera (se pega a la circunferencia cuando pasa cerca). Los ángulos se calculan con las coordenadas de los vértices.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/02-circunferencia.html#02-lab-5

## La potencia de un punto

Hay una cantidad que ya apareció, $OP^2-r^2$, y que resulta ser la clave de un resultado sorprendente: por un punto $P$ se pueden trazar infinitas secantes, cada una con sus cortes $A$ y $B$, y el producto $PA\cdot PB$ es el mismo en todas.

**Definición 2.19** (potencia de un punto). La **potencia** (*power of a point*) de $P$ respecto de la circunferencia de centro $O$ y radio $r$ es $\operatorname{pot}(P)=OP^2-r^2$. Es positiva si $P$ está afuera, cero si está sobre la circunferencia y negativa si está adentro.

**Teorema 2.20** (potencia de un punto). Sea $P$ un punto y una circunferencia de centro $O$ y radio $r$. Toda recta por $P$ que corta la circunferencia en $A$ y $B$ cumple $PA\cdot PB=\lvert\operatorname{pot}(P)\rvert$. En particular: (a) si $P$ está afuera y la recta por $P$ es tangente en $T$, $PT^2=PA\cdot PB$ para cualquier secante; (b) si $P$ está adentro, $PA\cdot PB=r^2-OP^2$ para toda cuerda por $P$.

La idea: dos secantes forman dos triángulos con dos ángulos iguales, y la proporción entre sus lados es el producto buscado. Falta calcular el valor en una recta particular, la que pasa por el centro.

**Demostración · [Teorema 2.20](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-potencia).** **Camino sintético, $P$ afuera.** Sean $PAB$ y $PCD$ dos secantes, con $A$ y $C$ los cortes más cercanos a $P$. El cuadrilátero $ABDC$ es cíclico, así que $\angle CAB+\angle CDB=180^\circ$ ([Teorema 2.17](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-ciclico-ang)) y $\angle PAC=180^\circ-\angle CAB=\angle PDB$. Los triángulos $PAC$ y $PDB$ comparten el ángulo en $P$ y tienen $\angle PAC=\angle PDB$: son semejantes por AA ([Teorema 1.26](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-aa)) y $PA/PD=PC/PB$, es decir, $PA\cdot PB=PC\cdot PD$. Con la tangente en $T$, el ángulo entre tangente y cuerda ([Proposición 2.15](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-tangente-cuerda)) da $\angle PTA=\angle TBA$; los triángulos $PTA$ y $PBT$ comparten el ángulo en $P$, son semejantes y $PT/PB=PA/PT$, de modo que $PT^2=PA\cdot PB$.

**$P$ adentro.** Las cuerdas $AB$ y $CD$ se cortan en $P$. Los ángulos $\angle APC=\angle DPB$ son opuestos por el vértice ([Proposición 1.3](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-opuestos)) y $\angle CAB=\angle CDB$ abarcan el mismo arco $CB$ ([Corolario 2.8](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-mismo-arco)). Los triángulos $PAC$ y $PDB$ son semejantes y $PA/PD=PC/PB$, de donde $PA\cdot PB=PC\cdot PD$.

**El valor.** Como el producto no depende de la recta, se calcula con la que pasa por $O$. Con $OP=d$, los cortes están a distancias $d-r$ y $d+r$ de $P$ si $P$ está afuera, y $r-d$ y $r+d$ si está adentro: el producto es $d^2-r^2$ o $r^2-d^2$. $\blacksquare$

∎

*Diagrama: **Los tres casos con números.** Radio $r=5$. Afuera, con $OP=13$: dos secantes dan $8\cdot18=9\cdot16=144$ y la tangente $12^2=144$. Adentro, con $OP=3$: $8\cdot2=4\cdot4=16$. Todo coincide con $\lvert OP^2-r^2\rvert$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#02-diagrama-8))

**Camino analítico.** Con $O$ en el origen y $P=(p,q)$, los puntos de una recta por $P$ con dirección unitaria $(\cos\varphi,\operatorname{sen}\varphi)$ son $(p+t\cos\varphi,\ q+t\operatorname{sen}\varphi)$, y $\lvert t\rvert$ es su distancia a $P$. Estarán en la circunferencia si $(p+t\cos\varphi)^2+(q+t\operatorname{sen}\varphi)^2=r^2$, es decir,

$$
t^2+2\,(p\cos\varphi+q\operatorname{sen}\varphi)\,t+(p^2+q^2-r^2)=0.\tag{2.3}
$$

Las dos raíces $t_1$, $t_2$ son las distancias (con signo) a $A$ y $B$, y su producto es el término independiente: $t_1t_2=p^2+q^2-r^2=\operatorname{pot}(P)$, sea cual sea $\varphi$.

**Ejemplo 2.21** (la potencia en la circunscrita). Para la circunferencia $(x-3)^2+(y-1)^2=10$ y $P=(0,1)$: $\operatorname{pot}(P)=9+0-10=-1$, así que $P$ está adentro y el producto es $1$. La recta horizontal por $P$ corta en $x=3\pm\sqrt{10}$, con $PA=\sqrt{10}-3$ y $PB=\sqrt{10}+3$: el producto es $10-9=1$. La vertical $x=0$ corta en $(0,0)$ y $(0,2)$, con $PA=PB=1$ y producto $1$. Dos rectas distintas, el mismo número.

> **Laboratorio interactivo: Potencia de un punto: mueve un punto y gira una secante a su alrededor, y mira que el producto PA·PB no cambia, ni afuera ni adentro de la circunferencia**
>
> Arrastra $P$ y gira la secante. La lectura muestra $PA$, $PB$, el producto y la potencia $OP^2-r^2$, y lista el producto para ocho direcciones distintas. Con $P$ afuera puedes mostrar las tangentes y comparar $PT^2$.
>
> Arrastra el punto naranja P (o usa los deslizadores) y gira la secante con el tercer deslizador. El producto PA · PB depende solo de dónde está P, no de la dirección de la secante.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/02-circunferencia.html#02-lab-4

*Diagrama: **Cómo se apoyan los resultados.** Cada flecha dice «se usa en». La mediatriz, el triángulo isósceles, Pitágoras y la semejanza vienen del capítulo 1; de ahí salen los teoremas centrales y de estos sus consecuencias.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#02-diagrama-9))

> **En la práctica.** **Circunferencias en el trabajo.** El **GPS** (*Global Positioning System*) es un problema de circunferencias (en el espacio, esferas): cada satélite dice a qué distancia estás, y la posición es donde se cortan esos lugares geométricos. Los programas de **CAD** (*computer-aided design*, diseño asistido por computador) y de diseño usan arcos tangentes para empalmar rectas con curvas (los redondeos de una pieza) y la circunferencia por tres puntos para ajustar un arco a un trazo. Un **motor de videojuegos** pregunta si un rayo corta a un círculo resolviendo la misma ecuación cuadrática de la potencia. En **visión por computador**, detectar monedas o pupilas es buscar los centros que equidistan de muchos puntos de borde, y en **robótica** el radio de giro de un vehículo dibuja arcos que se empalman con tramos rectos tangentes.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Un arco $AB$ mide $110^\circ$. Halla el ángulo inscrito que lo abarca si el vértice $P$ está en el arco mayor, y el que resulta si $Q$ está en el arco menor.

**Pista.** El primero abarca $110^\circ$; el segundo abarca el arco restante.

**Solución.** Desde $P$: $110^\circ/2=55^\circ$. Desde $Q$ abarca $360^\circ-110^\circ=250^\circ$: $125^\circ$. Suman $180^\circ$.

**Ejercicio 2.2** ★☆☆. Un triángulo $ABC$ tiene $\angle A=90^\circ$, $AB=6$ y $AC=8$. ¿Cuánto mide el radio de su circunferencia circunscrita?

**Pista.** Un ángulo recto inscrito abarca una semicircunferencia: ¿qué lado es el diámetro?

**Solución.** $BC$ es un diámetro y $BC=\sqrt{36+64}=10$ por Pitágoras. El radio es $5$ y el centro es el punto medio de $BC$.

**Ejercicio 2.3** ★☆☆. Una circunferencia tiene radio $5$ y $P$ está a $13$ de su centro. ¿Cuánto miden las tangentes desde $P$ y qué ángulo forman entre sí?

**Pista.** El triángulo $OTP$ es rectángulo en $T$. La recta $OP$ parte en dos el ángulo entre las tangentes.

**Solución.** $PT=\sqrt{13^2-5^2}=12$. En el triángulo $OTP$, $\operatorname{sen}\angle TPO=5/13$, de donde $\angle TPO\approx22{,}6^\circ$ y el ángulo entre las tangentes es $2\cdot22{,}6^\circ\approx45{,}2^\circ$.

**Ejercicio 2.4** ★★☆. Un cuadrilátero $ABCD$ está inscrito en una circunferencia, con $\angle A=100^\circ$ y $\angle B=75^\circ$. Halla $\angle C$ y $\angle D$, y los arcos $BCD$ y $DAB$.

**Pista.** Opuestos suman $180^\circ$. Cada ángulo inscrito mide la mitad del arco que abarca.

**Solución.** $\angle C=180^\circ-100^\circ=80^\circ$ y $\angle D=180^\circ-75^\circ=105^\circ$. El ángulo $A$ abarca el arco $BCD$, que mide $200^\circ$, y $C$ abarca $DAB=160^\circ$. Suman $360^\circ$.

**Ejercicio 2.5** ★★☆. Un punto $P$ está a $10$ del centro de una circunferencia de radio $6$. (a) ¿Cuánto mide la tangente desde $P$? (b) Una secante desde $P$ corta la circunferencia primero en $A$ con $PA=4$: ¿cuánto vale $PB$?

**Pista.** Calcula la potencia $OP^2-r^2$ y úsala en las dos partes.

**Solución.** $\operatorname{pot}(P)=100-36=64$. (a) $PT=\sqrt{64}=8$. (b) $PA\cdot PB=64$ y $PB=64/4=16$. Es la recta por el centro: $10-6=4$ y $10+6=16$.

**Ejercicio 2.6** ★★☆. Halla la circunferencia que pasa por $(0,0)$, $(4,0)$ y $(0,2)$. ¿Pasa también por $(4,2)$?

**Pista.** Las mediatrices de los lados que están sobre los ejes son rectas verticales y horizontales.

**Solución.** La mediatriz del lado del eje $x$ es $x=2$ y la del lado del eje $y$ es $y=1$. El centro es $(2,1)$ y $R^2=2^2+1^2=5$: $(x-2)^2+(y-1)^2=5$. Para $(4,2)$: $4+1=5$, sí pasa. Los cuatro puntos son los vértices de un rectángulo, que es cíclico.

**Ejercicio 2.7** ★★★. Demuestra que un paralelogramo cíclico es un rectángulo.

**Pista.** En un paralelogramo los ángulos opuestos son iguales. ¿Cuánto suman, si además es cíclico?

**Solución.** En un paralelogramo $\angle A=\angle C$. Si además es cíclico, $\angle A+\angle C=180^\circ$ ([Teorema 2.17](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-ciclico-ang)). Entonces $2\angle A=180^\circ$ y $\angle A=90^\circ$. Con un ángulo recto, los demás también lo son (adyacentes suman $180^\circ$): es un rectángulo.

**Ejercicio 2.8** ★★★. Un triángulo $ABC$ está inscrito en una circunferencia de centro $O$ y cumple $AB=AC$. Demuestra que la tangente en $A$ es paralela a $BC$.

**Pista.** $A$ y $O$ equidistan de $B$ y de $C$. ¿Dónde están, entonces, respecto de $BC$?

**Solución.** Como $AB=AC$ y $OB=OC$, tanto $A$ como $O$ están en la mediatriz de $BC$ ([Teorema 1.16](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-mediatriz)), luego la recta $AO$ es perpendicular a $BC$. La tangente en $A$ también es perpendicular a $AO$ ([Teorema 2.12](https://aaramirez.github.io/mate-geometria/02-circunferencia.html#c02-tg-perp)). Dos rectas perpendiculares a la misma recta son paralelas.

## Con la IA

### Prompt para la IA: Revisar mi demostración

```
Te pego mi demostración del caso en que el centro queda fuera del ángulo inscrito, con mi figura descrita en palabras. No me la reescribas: dime qué paso es el que no justifiqué, si usé algo que todavía no está demostrado en ese punto y qué dibujo me falta para que se vea.
```

### Prompt para la IA: Un problema, tres caminos

```
Dame un problema de potencia de un punto con números enteros, que se pueda resolver de tres maneras: con triángulos semejantes, con la fórmula $OP^2-r^2$ y con coordenadas. Yo escojo un camino y tú me dices si mi plan funciona antes de que lo ejecute.
```

## La idea clave

Un ángulo inscrito vale la mitad del central que abarca el mismo arco. De esa sola frase sale casi todo el capítulo: el ángulo en una semicircunferencia es recto, los ángulos que abarcan el mismo arco son iguales, el ángulo entre tangente y cuerda es un inscrito, los opuestos de un cuadrilátero cíclico suman $180^\circ$ y los triángulos semejantes de la potencia de un punto. Lo demás es la mediatriz (el centro está en las mediatrices de las cuerdas) y la perpendicularidad de la tangente al radio.

## Pruébate

### Pruébate

- **¿Qué es un lugar geométrico y cuál es el de la circunferencia?**
  Respuesta: El conjunto de todos los puntos que cumplen una condición, y solo ellos. La circunferencia: los puntos a distancia $r$ de su centro.
- **Un ángulo central mide $80^\circ$. ¿Cuánto mide un inscrito que abarca el mismo arco?**
  Respuesta: $40^\circ$, la mitad. Si el vértice está en el arco opuesto, $180^\circ-40^\circ=140^\circ$.
- **¿Por qué un triángulo con un lado que es diámetro es rectángulo?**
  Respuesta: Ese lado abarca media vuelta y el ángulo opuesto, inscrito, mide la mitad: $90^\circ$.
- **¿Cuántas circunferencias pasan por tres puntos alineados?**
  Respuesta: Ninguna: sus mediatrices son paralelas y no hay centro.
- **Una tangente y un radio llegan al mismo punto de la circunferencia. ¿Qué ángulo forman?**
  Respuesta: $90^\circ$.
- **Si $PA=3$ y $PB=12$ sobre una secante, ¿cuánto mide la tangente desde $P$?**
  Respuesta: $PT^2=PA\cdot PB=36$, así que $PT=6$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. El teorema de Ptolomeo dice algo sobre las diagonales de un cuadrilátero cíclico, ¿qué relación da con los lados?
   Pista: busca «Ptolemy's theorem cyclic quadrilateral».
2. Dos circunferencias no concéntricas tienen una recta formada por los puntos con la misma potencia respecto de las dos. ¿Cómo se llama y cómo se traza?
   Pista: busca «radical axis».
3. El lugar geométrico de los puntos cuya razón de distancias a dos puntos fijos es constante (distinta de $1$) es una circunferencia. ¿Cómo se llama y cómo se demuestra?
   Pista: busca «circle of Apollonius».
4. ¿Qué es la inversión respecto de una circunferencia y qué le hace a las rectas y a las circunferencias?
   Pista: busca «inversive geometry circle inversion».
5. ¿Cómo detecta un programa círculos en una imagen sin conocer su centro de antemano?
   Pista: busca «Hough circle transform».

## Para saber más

### Para saber más

- [Elementos de Euclides, libro III](https://mathcs.clarku.edu/~djoyce/elements/bookIII/bookIII.html) · las proposiciones sobre la circunferencia que se demuestran aquí, en la edición en línea de D. E. Joyce, en inglés
- [Inscribed angle](https://en.wikipedia.org/wiki/Inscribed_angle) · el teorema del ángulo inscrito y sus consecuencias, en inglés
- [Power of a point](https://en.wikipedia.org/wiki/Power_of_a_point) · la potencia de un punto, en inglés
- [Cyclic quadrilateral](https://en.wikipedia.org/wiki/Cyclic_quadrilateral) · propiedades y criterios, en inglés
- [GeoGebra Geometría](https://www.geogebra.org/geometry) · el programa de las prácticas
