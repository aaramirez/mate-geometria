---
titulo: "Punto, recta, plano y triángulos"
curso: "Geometría"
posicion: "Capítulo 01 de 11"
url: https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Punto, recta, plano y triángulos

*Hace 2.300 años Euclides escribió los Elementos con una idea nueva: partir de unas pocas cosas aceptadas y demostrar todo lo demás con regla y compás. De ahí salen, sin una sola coordenada, que los ángulos de un triángulo suman media vuelta, que las mediatrices se cortan en el centro de una circunferencia, que los cuadrados de los catetos suman el de la hipotenusa y que unas paralelas reparten los segmentos en la misma proporción. Es el capítulo donde aprendes a decir por qué algo es verdad en una figura, y a comprobar que sigue siéndolo al arrastrar cualquier vértice.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Punto, recta y plano; segmento, semirrecta y ángulo

Una marca de lápiz, un hilo tenso y la cara de una mesa: la geometría trabaja con sus versiones ideales, sin tamaño, sin grosor y sin bordes. Euclides intentó definirlas («punto es lo que no tiene partes»); hoy se aceptan como objetos básicos que se describen por lo que cumplen.

**Definición 1.1** (punto, recta y plano). El **punto** (*point*), la **recta** (*line*) y el **plano** (*plane*) son los objetos básicos. Se aceptan sin demostrar, como **axiomas** (*axioms*), estas propiedades:

1. Por dos puntos distintos pasa una y solo una recta: la recta $AB$.
2. Tres puntos no alineados están en un solo plano, y si dos puntos de una recta están en un plano, toda la recta está en él.
3. **La regla:** los puntos de una recta se pueden numerar con los reales, como las marcas de una regla, y la distancia $AB$ es la diferencia de los números de $A$ y de $B$ (siempre positiva).
4. **El transportador:** cada ángulo tiene una medida entre $0^\circ$ y $180^\circ$, y se puede copiar un ángulo dado sobre una semirrecta dada, hacia un lado dado. Las medidas se suman: si una semirrecta queda dentro de un ángulo, lo parte en dos que suman el total, y dos ángulos que forman un ángulo llano (par lineal) suman $180^\circ$.

**Definición 1.2** (segmento, semirrecta y ángulo). El **segmento** (*segment*) $\overline{AB}$ son $A$, $B$ y todos los puntos de la recta $AB$ entre ellos; su longitud es $AB$, y su **punto medio** $M$ cumple $AM=MB$. La **semirrecta** (*ray*) $\overrightarrow{AB}$, que se lee «la semirrecta de origen $A$ que pasa por $B$», empieza en $A$ y sigue sin fin por el lado de $B$. Un **ángulo** (*angle*) $\angle ABC$ es el par de semirrectas $\overrightarrow{BA}$ y $\overrightarrow{BC}$ con el mismo origen $B$, el **vértice** (*vertex*); se mide en grados.

Un ángulo es **agudo** si mide menos de $90^\circ$, **recto** si mide $90^\circ$, **obtuso** si mide entre $90^\circ$ y $180^\circ$, y **llano** si mide $180^\circ$ (*acute, right, obtuse, straight*). Dos ángulos son **complementarios** (*complementary*) si suman $90^\circ$ y **suplementarios** (*supplementary*) si suman $180^\circ$. Dos rectas que forman un ángulo recto son **perpendiculares**, $r\perp s$. Dos ángulos o dos segmentos de la misma medida son **iguales**: $\angle A=\angle B$, $AB=CD$.

*Diagrama: **Los objetos básicos.** Arriba: el punto, la recta (sin extremos), la semirrecta (con origen) y el segmento (con dos extremos), cada uno con su notación. Abajo, los cuatro tipos de ángulo: agudo, recto (con el cuadrito), obtuso y llano.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#01-diagrama-1))

Dos rectas que se cortan forman cuatro ángulos; los que se miran frente a frente son **opuestos por el vértice** (*vertical angles*).

**Proposición 1.3** (ángulos opuestos por el vértice). Dos ángulos opuestos por el vértice son iguales.

La idea es que cada uno completa, con el mismo vecino, una media vuelta.

**Demostración · [Proposición 1.3](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-opuestos).** Sean $\alpha$ y $\beta$ opuestos, y $\gamma$ un ángulo que tienen al lado. $\alpha$ y $\gamma$ forman un ángulo llano: $\alpha+\gamma=180^\circ$. Igual $\beta+\gamma=180^\circ$. Restando, $\alpha=\beta$. $\blacksquare$

∎

## Los postulados de Euclides y el de las paralelas

Los *Elementos*, hacia el año 300 antes de nuestra era, empiezan con una lista corta de **postulados** (*postulates*): lo que se puede hacer con regla y compás (*straightedge and compass*). Los trece libros se demuestran a partir de ellos.

**Observación 1.4** (los cinco postulados de Euclides). 1. Se puede trazar un segmento por dos puntos cualesquiera.
2. Un segmento se puede prolongar indefinidamente en línea recta.
3. Se puede trazar una circunferencia con cualquier centro y cualquier radio.
4. Todos los ángulos rectos son iguales.
5. Si una recta corta a otras dos y los ángulos interiores de un mismo lado suman menos de dos rectos, esas dos rectas, prolongadas, se cortan de ese lado.

Los tres primeros son instrucciones de dibujo y parecen evidentes. El quinto es largo y poco evidente, y Euclides lo evita hasta donde puede: no lo usa en sus primeras 28 proposiciones. Durante más de dos mil años se intentó demostrarlo con los otros cuatro, sin éxito. Hoy se usa una forma equivalente, más corta.

**Observación 1.5** (postulado de las paralelas). Dos rectas son **paralelas** (*parallel*), $r\parallel s$, si están en un mismo plano y no se cortan. **Postulado de las paralelas** (de John Playfair, 1795): por un punto $P$ fuera de una recta $r$ pasa **una sola** paralela a $r$.

Que pase *alguna* se puede demostrar sin el quinto; lo que se acepta es que pasa *solo una*. En el siglo XIX se vio que no hay forma de demostrarlo: Lobachevski, Bolyai y Gauss construyeron una geometría donde por $P$ pasan infinitas paralelas (la **hiperbólica**), y Riemann otra donde no pasa ninguna, como en una esfera, donde las rectas son los círculos máximos (la **elíptica**). Este capítulo es la geometría de Euclides, la del plano de una hoja.

*Diagrama: **Una paralela, infinitas o ninguna.** La misma pregunta en tres mundos: por $P$, fuera de la recta $r$, ¿cuántas rectas no cortan a $r$? En el plano de Euclides, una. En el disco hiperbólico (sus «rectas» son arcos perpendiculares al borde), infinitas: se dibujan tres. En la esfera (sus «rectas» son círculos máximos), ninguna: todas cortan a $r$ en dos puntos.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#01-diagrama-2))

Hay un hueco más discreto: Euclides prueba el criterio LAL *superponiendo* los triángulos, pero sus postulados no dicen que mover una figura la conserve. Hilbert lo arregló en 1899 con más axiomas. Aquí LAL (sección 4) se acepta como axioma y de él se deducen los demás.

## Rectas paralelas cortadas por una transversal y la suma de los ángulos de un triángulo

Una **transversal** (*transversal*) es una recta que corta a otras dos. Forma ocho ángulos, y sus parejas tienen nombre: los **correspondientes** (*corresponding*) están en la misma posición en cada corte, los **alternos internos** (*alternate interior*) quedan entre las rectas y a lados opuestos de la transversal, los **alternos externos** (*alternate exterior*) quedan fuera de ellas y a lados opuestos, y los **conjugados internos** (*co-interior*) están entre las rectas y del mismo lado.

*Diagrama: **Los ocho ángulos de una transversal.** Dos paralelas $r$ y $s$ cortadas por $t$. Los ángulos de $60^\circ$ llevan arco azul y los de $120^\circ$, arco rosa. A la derecha, las cuatro parejas con sus números: correspondientes ($1=5$), alternos internos ($3=5$), alternos externos ($1=7$) y conjugados internos ($3+6=180^\circ$).* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#01-diagrama-3))

Un **triángulo** (*triangle*) $\triangle ABC$ son tres puntos no alineados con los tres segmentos que los unen; sus lados son $a=BC$, $b=CA$ y $c=AB$, cada uno opuesto al vértice de su letra. Un **ángulo exterior** es el que forma un lado con la prolongación de otro.

**Lema 1.6** (ángulo exterior). Un ángulo exterior de un triángulo es mayor que cada uno de los dos interiores que no están a su lado.

La idea es duplicar una mediana para construir un triángulo igual que lleve uno de esos ángulos junto al exterior (aquí se usa LAL).

**Demostración · [Lema 1.6](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-exterior).** Sea $\triangle ABC$, con $D$ en la prolongación de $BC$ más allá de $C$. Sea $M$ el punto medio de $AC$ y $E$ el punto de la semirrecta $\overrightarrow{BM}$ con $ME=BM$. Los triángulos $AMB$ y $CME$ tienen $AM=CM$, $BM=EM$ y los ángulos en $M$ iguales por opuestos por el vértice; por LAL, $\angle BAM=\angle ECM$. Pero $E$ queda dentro de $\angle ACD$: del mismo lado de $AC$ que $D$ (ambos opuestos a $B$) y del mismo lado de $BC$ que $A$ (la semirrecta $BM$ solo toca $BC$ en $B$). Así $\angle ACD>\angle ECM=\angle BAC$. Para $\angle ABC$ se repite con el punto medio de $BC$: el exterior en $C$ formado con la prolongación de $AC$ resulta mayor que $\angle ABC$, y es igual a $\angle ACD$ por opuesto por el vértice. $\blacksquare$

∎

**Teorema 1.7** (paralelas y alternos internos). Dos rectas cortadas por una transversal son paralelas si y solo si los ángulos alternos internos son iguales.

La idea: si los alternos son iguales y las rectas se cortaran, el lema se contradiría; y para el recíproco, el postulado de las paralelas obliga a que la recta que copia el ángulo sea la paralela.

**Demostración · [Teorema 1.7](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-alternos).** ($\Leftarrow$) Sean iguales los alternos internos que $t$ forma con $r$ y $s$ en $A$ y en $B$, y supongamos que $r$ y $s$ se cortan en $P$. En el triángulo $ABP$, el alterno de uno de los vértices es un ángulo exterior, igual al ángulo interior del otro vértice, que no está a su lado. Eso contradice [Lema 1.6](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-exterior). Luego $r\parallel s$.

($\Rightarrow$) Sea $r\parallel s$. Por el axioma del transportador, se traza por $A$ una recta $r'$ que forma con $t$ el alterno interno igual al que $s$ forma en $B$. Por lo ya demostrado, $r'\parallel s$. Pero por $A$ pasa una sola paralela a $s$ ([Observación 1.5](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-paralelas)): $r'=r$, y los alternos de $r$ y $s$ son iguales. $\blacksquare$

∎

Por la regla de los opuestos por el vértice salen los demás pares: con paralelas, los correspondientes son iguales, los alternos externos son iguales y los conjugados internos son suplementarios. Y de aquí, lo más conocido de los triángulos.

**Teorema 1.8** (suma de los ángulos de un triángulo). Los ángulos interiores de un triángulo suman $180^\circ$. Cada ángulo exterior es la suma de los dos interiores que no están a su lado.

La idea de Euclides es trazar por un vértice la paralela al lado opuesto, y así juntar los tres ángulos del triángulo en un ángulo llano.

**Demostración · [Teorema 1.8](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-suma).** Sea $\triangle ABC$ con ángulos $\alpha$, $\beta$ y $\gamma$. Por $C$ se traza $\ell\parallel AB$, que existe y es única. Los ángulos que $\ell$ forma con $CA$ y con $CB$, a cada lado, son alternos internos de los de $A$ y de $B$, así que valen $\alpha$ y $\beta$. En $C$ quedan juntos $\alpha$, $\gamma$ y $\beta$, y forman un ángulo llano: $\alpha+\gamma+\beta=180^\circ$. El exterior en $C$ es suplementario de $\gamma$, así que vale $180^\circ-\gamma=\alpha+\beta$. $\blacksquare$

∎

*Diagrama: **La suma de los ángulos, a la manera de Euclides.** El triángulo $ABC$ con la paralela $\ell$ a $AB$ por $C$. Los ángulos $\alpha$ (azul) y $\beta$ (rosa) se copian en $C$ como alternos internos, junto a $\gamma$ (verde), y los tres llenan la recta $\ell$. A la derecha, los tres pasos de la demostración.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#01-diagrama-4))

> **Laboratorio interactivo: La suma de los ángulos: arrastra los vértices de un triángulo y mira la paralela por un vértice que junta los tres ángulos en un ángulo llano**
>
> Arrastra $A$, $B$ o $C$. Con el deslizador giras $\alpha$ y $\beta$ media vuelta, cada uno alrededor del punto medio del lado que va de su vértice a $C$, hasta que quedan junto a $\gamma$ sobre la paralela. La lectura muestra los tres ángulos y su suma, que no cambia aunque el triángulo sí.
>
> Arrastra los puntos naranja A, B y C. Mueve el deslizador (o pulsa el botón) para llevar α y β junto a γ: siempre llenan la recta ℓ.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#01-lab-3

Un triángulo tiene a lo sumo un ángulo recto u obtuso. Un polígono convexo de $n$ lados se corta en $n-2$ triángulos con diagonales desde un vértice, y por eso sus ángulos interiores suman $(n-2)\cdot180^\circ$: $360^\circ$ en un cuadrilátero, $540^\circ$ en un pentágono.

Todo esto descansa en el postulado de las paralelas: en una esfera, un triángulo con un vértice en el polo norte y dos en el ecuador, a un cuarto de vuelta uno del otro, tiene tres ángulos rectos y suma $270^\circ$.

## Congruencia de triángulos: los criterios LAL, ALA y LLL

Dos triángulos son **congruentes** (*congruent*) si se pueden superponer sin deformarlos.

**Definición 1.9** (congruencia). Los triángulos $\triangle ABC$ y $\triangle A'B'C'$ son **congruentes**, $\triangle ABC\cong\triangle A'B'C'$, si $AB=A'B'$, $BC=B'C'$, $CA=C'A'$, $\angle A=\angle A'$, $\angle B=\angle B'$ y $\angle C=\angle C'$. El orden de las letras dice qué vértice corresponde a cuál.

Seis igualdades son demasiadas para comprobarlas siempre. Los criterios dicen que bastan tres: LAL (lado, ángulo, lado; *SAS*), ALA (ángulo, lado, ángulo; *ASA*) y LLL (tres lados; *SSS*). El primero se acepta como axioma.

**Observación 1.10** (criterio LAL, lado-ángulo-lado (axioma)). Si dos triángulos tienen iguales dos lados y el ángulo comprendido entre ellos, son congruentes.

Los demás se demuestran. El primer escalón es el triángulo **isósceles** (*isosceles*, al menos dos lados iguales); los otros son el **equilátero** (*equilateral*, tres iguales) y el **escaleno** (*scalene*, tres distintos).

**Teorema 1.11** (triángulo isósceles). En un triángulo con $AB=AC$, los ángulos de la base son iguales: $\angle B=\angle C$. Recíprocamente, si $\angle B=\angle C$, entonces $AB=AC$.

La idea de Papo (siglo IV) es comparar el triángulo con el mismo triángulo leído al revés.

**Demostración · [Teorema 1.11](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-isosceles).** Los triángulos $\triangle ABC$ y $\triangle ACB$ (el mismo, con $B$ y $C$ intercambiados) tienen $AB=AC$, $AC=AB$ y el mismo ángulo $A$ entre esos lados. Por LAL son congruentes, y $\angle B=\angle C$. El recíproco sale del criterio ALA de abajo con el mismo par: $\angle B=\angle C$, $BC=CB$ y $\angle C=\angle B$ dan $AB=AC$. $\blacksquare$

∎

**Teorema 1.12** (criterio ALA, ángulo-lado-ángulo). Si dos triángulos tienen iguales un lado y los dos ángulos que se apoyan en él, son congruentes.

La idea es por reducción al absurdo (*proof by contradiction*, [Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/03-metodos-de-demostracion.html)).

**Demostración · [Teorema 1.12](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-ala).** Sean $AB=A'B'$, $\angle A=\angle A'$ y $\angle B=\angle B'$. Si fuera $AC\neq A'C'$, digamos $AC>A'C'$, se marca $D$ en $AC$ con $AD=A'C'$. Los triángulos $ABD$ y $A'B'C'$ cumplen LAL, así que $\angle ABD=\angle B'=\angle ABC$. Pero $\angle ABD$ es solo una parte de $\angle ABC$: contradicción. Entonces $AC=A'C'$ y los triángulos son congruentes por LAL. $\blacksquare$

∎

**Teorema 1.13** (criterio LLL, lado-lado-lado). Si dos triángulos tienen sus tres lados iguales, son congruentes.

La idea es pegar los dos triángulos por un lado común y mirar los dos isósceles que se forman.

**Demostración · [Teorema 1.13](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-lll).** Se lleva $\triangle A'B'C'$ hasta que $A'B'$ coincida con $AB$ y $C'$ quede del otro lado de $AB$ que $C$. Se une $C$ con $C'$. Como $AC=AC'$ y $BC=BC'$, los triángulos $ACC'$ y $BCC'$ son isósceles, y por [Teorema 1.11](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-isosceles) $\angle ACC'=\angle AC'C$ y $\angle BCC'=\angle BC'C$. Sumando (o restando, si $CC'$ no cruza $AB$), $\angle ACB=\angle AC'B$. Con $CA=C'A$ y $CB=C'B$, LAL da $\triangle ABC\cong\triangle ABC'$. $\blacksquare$

∎

Hay un cuarto, **LAA** (*AAS*): con dos ángulos iguales el tercero también (suman $180^\circ$), y se vuelve a ALA. Entre rectángulos basta la hipotenusa y un cateto (con Pitágoras, sección 6, el otro cateto sale igual y se vuelve a LLL). En cambio no sirven **AAA** (se agranda el triángulo y los ángulos siguen) ni **LLA** (*SSA*), dos lados y un ángulo que no está entre ellos: a veces caben dos triángulos distintos.

*Diagrama: **Tres criterios que sí y dos que no.** Cada tarjeta marca con trazos iguales los lados dados y con arcos iguales los ángulos. LAL, ALA y LLL fijan un solo triángulo (salvo su reflejo). AAA deja triángulos de cualquier tamaño y LLA deja dos triángulos distintos con el mismo lado $AC$, el mismo ángulo en $A$ y el mismo lado opuesto.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#01-diagrama-5))

> **Laboratorio interactivo: Criterios de congruencia: da dos lados y un ángulo no comprendido y mira los dos triángulos distintos que caben; cambia a LAL, ALA o LLL y mira que queda uno solo**
>
> Elige el criterio y mueve los datos con los deslizadores. Con LLA, el triángulo azul y el rosa comparten los datos pero no son congruentes; con LAL, ALA o LLL aparece uno solo (el punteado es su imagen en el espejo, que es congruente). La lectura da lo que falta y cuántos triángulos distintos caben.
>
> Elige el criterio y mueve los datos. En LLA, busca valores en que el lado opuesto al ángulo sea menor que el otro lado dado y mayor que la altura: caben dos triángulos.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#01-lab-4

La congruencia también sirve para construir: con tres lados dados se traza uno, y desde sus extremos se hacen dos arcos con los otros radios; donde se cortan está el tercer vértice, y por LLL no hay otro, salvo su reflejo. Si no se cortan, un lado supera la suma de los otros dos y no hay triángulo (la **desigualdad triangular**, *triangle inequality*).

Un **paralelogramo** (*parallelogram*) es un cuadrilátero con los lados opuestos paralelos.

**Lema 1.14** (lados del paralelogramo). En un paralelogramo $ABCD$, los lados opuestos son iguales: $AB=CD$ y $BC=DA$.

**Demostración · [Lema 1.14](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-paralelogramo).** Con la diagonal $AC$ como transversal, $\angle BAC=\angle DCA$ y $\angle BCA=\angle DAC$ (alternos internos), y $AC$ es común. Por ALA, $\triangle ABC\cong\triangle CDA$, y $AB=CD$, $BC=DA$. $\blacksquare$

∎

## Mediatriz, bisectriz, mediana y altura, y sus puntos de concurrencia

**Definición 1.15** (rectas notables de un triángulo). La **mediatriz** (*perpendicular bisector*) de un segmento es la recta perpendicular que pasa por su punto medio. La **bisectriz** (*angle bisector*) de un ángulo es la semirrecta que lo parte en dos ángulos iguales. En un triángulo, la **mediana** (*median*) de un vértice es el segmento que va al punto medio del lado opuesto, y la **altura** (*altitude*) es el segmento perpendicular desde el vértice a la recta del lado opuesto.

Las dos primeras se describen mejor como **lugares geométricos** (*loci*): conjuntos de puntos que cumplen una condición ([capítulo 2](https://aaramirez.github.io/mate-geometria/02-circunferencia.html)).

**Teorema 1.16** (mediatriz como lugar geométrico). La mediatriz de $\overline{AB}$ es el conjunto de los puntos equidistantes de $A$ y de $B$.

**Demostración · [Teorema 1.16](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-mediatriz).** Sea $M$ el punto medio de $AB$ y $P\neq M$ en la mediatriz. Los triángulos $PMA$ y $PMB$ tienen $MA=MB$, $PM$ común y los ángulos en $M$ rectos: por LAL son congruentes y $PA=PB$. Recíprocamente, si $PA=PB$ y $P$ no está en $AB$, esos triángulos tienen sus tres lados iguales y son congruentes por LLL; los ángulos en $M$ son iguales y suman $180^\circ$, así que son rectos y $P$ está en la mediatriz. $\blacksquare$

∎

**Teorema 1.17** (bisectriz como lugar geométrico). Un punto del interior de un ángulo está en su bisectriz si y solo si está a igual distancia de sus dos lados.

**Demostración · [Teorema 1.17](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-bisectriz).** La distancia de un punto a una recta es la del segmento perpendicular. Sea $P$ en la bisectriz del ángulo de vértice $O$, y $X$, $Y$ los pies de las perpendiculares a los lados. Los triángulos rectángulos $OXP$ y $OYP$ tienen la hipotenusa $OP$ común y los ángulos en $O$ iguales, así que son congruentes por LAA y $PX=PY$. Recíprocamente, si $P$ está en el interior y $PX=PY$, tienen la hipotenusa y un cateto iguales, son congruentes y los ángulos en $O$ son iguales: $OP$ es la bisectriz. $\blacksquare$

∎

*Diagrama: **Mediatriz y bisectriz con regla y compás.** Arriba, la mediatriz de $AB$: (1) el segmento, (2) dos arcos del mismo radio, mayor que la mitad de $AB$, desde $A$ y desde $B$, (3) los dos puntos $P$ y $Q$ donde se cortan, (4) la recta $PQ$, que pasa por el punto medio $M$. Abajo, la bisectriz del ángulo en $O$: (1) el ángulo, (2) un arco desde $O$ que corta los lados en $X$ e $Y$, (3) arcos iguales desde $X$ e $Y$ que se cortan en $Z$, (4) la semirrecta $OZ$. Solo se usan los postulados 1 a 3.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#01-diagrama-6))

Con esos dos lugares, las concurrencias salen casi solas. Tres rectas son **concurrentes** (*concurrent*) si pasan por un mismo punto.

**Teorema 1.18** (circuncentro). Las tres mediatrices de un triángulo son concurrentes. El punto $O$ donde se cortan, el **circuncentro** (*circumcenter*), equidista de los tres vértices y es el centro de la circunferencia que pasa por ellos, la **circunscrita** (*circumcircle*), de radio $R$.

La idea: dos mediatrices ya se cortan, y ese punto, equidistante de los tres vértices, tiene que estar también en la tercera.

**Demostración · [Teorema 1.18](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-circuncentro).** Las mediatrices de $AB$ y de $BC$ no son paralelas (si lo fueran, $AB$ y $BC$, perpendiculares a ellas, serían paralelas y los tres puntos estarían alineados), así que se cortan en un punto $O$. Por [Teorema 1.16](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-mediatriz), $OA=OB$ y $OB=OC$. Entonces $OA=OC$, y $O$ está en la mediatriz de $AC$. $\blacksquare$

∎

**Teorema 1.19** (incentro). Las tres bisectrices de un triángulo son concurrentes. El punto $I$ donde se cortan, el **incentro** (*incenter*), es el centro de la circunferencia tangente a los tres lados, la **inscrita** (*incircle*), de radio $r$.

**Demostración · [Teorema 1.19](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-incentro).** Las bisectrices de $A$ y de $B$ se cortan en un punto $I$ dentro del triángulo. Por [Teorema 1.17](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-bisectriz), $I$ equidista de $AB$ y $AC$, y de $AB$ y $BC$. Entonces equidista de $AC$ y $BC$, y por el mismo teorema está en la bisectriz de $C$. Las tres distancias valen $r$, y la circunferencia de centro $I$ y radio $r$ toca cada lado en el pie de la perpendicular. $\blacksquare$

∎

**Teorema 1.20** (ortocentro). Las tres alturas de un triángulo, o sus prolongaciones, son concurrentes. El punto $H$ donde se cortan es el **ortocentro** (*orthocenter*).

La idea es un truco: las alturas de un triángulo son las mediatrices de otro más grande.

**Demostración · [Teorema 1.20](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-ortocentro).** Por cada vértice de $\triangle ABC$ se traza la paralela al lado opuesto. Sea $A'$ el corte de las paralelas por $B$ y por $C$, $B'$ el de las paralelas por $A$ y por $C$, y $C'$ el de las paralelas por $A$ y por $B$. Los cuadriláteros $ABCB'$ y $ACBC'$ son paralelogramos, y por [Lema 1.14](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-paralelogramo) $AB'=BC=AC'$. Así, $A$ es el punto medio de $B'C'$, y lo mismo pasa con $B$ y con $C$ en los otros lados del triángulo $A'B'C'$. La altura de $A$ es perpendicular a $BC$, y como $B'C'\parallel BC$, es perpendicular a $B'C'$ por su punto medio: es su mediatriz. Las tres alturas son las mediatrices de $\triangle A'B'C'$, y se cortan en un punto por [Teorema 1.18](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-circuncentro). $\blacksquare$

∎

Las medianas también se cortan en un punto, el **baricentro** (*centroid*) $G$, el centro de gravedad de una lámina triangular; se demuestra en la sección 7, porque necesita proporciones. Las concurrencias de alturas y de medianas se demuestran de forma más limpia con vectores en el [capítulo 3](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html), donde además se ve por qué $O$, $G$ y $H$ siempre están alineados.

> **Laboratorio interactivo: Puntos notables: arrastra los vértices de un triángulo y mira el circuncentro, el incentro, el baricentro y el ortocentro, con la recta de Euler**
>
> Arrastra $A$, $B$ o $C$ y marca qué construcciones ver. El botón «Triángulo de referencia» pone $A=(0,0)$, $B=(6,0)$, $C=(2,4)$. Lleva $C$ hasta formar un ángulo recto y mira el circuncentro en la hipotenusa, o hasta uno obtuso y míralo salir del triángulo. La lectura da las distancias de $O$ a los vértices, el radio de la inscrita y el cociente $OH/OG$.
>
> Arrastra los puntos naranja A, B y C, o mueve C con los deslizadores. Marca las construcciones que quieras ver: los cuatro puntos notables se mueven con el triángulo.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#01-lab-1

*Diagrama: **Los cuatro puntos notables del triángulo de referencia.** El circuncentro $O$ (centro de la circunscrita, punteada), el baricentro $G$ (cruce de las medianas), el ortocentro $H$ (cruce de las alturas) y el incentro $I$ (centro de la inscrita). $O$, $G$ y $H$ están sobre la recta de Euler, con $OH=3\,OG$; $I$, en general, no. A la derecha, qué lleva cada uno.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#01-diagrama-7))

El ejemplo siguiente lo verifica con coordenadas.

**Ejemplo 1.21** (el triángulo de referencia). Sea $A=(0,0)$, $B=(6,0)$, $C=(2,4)$. Los lados miden $c=6$, $b=2\sqrt5$ y $a=4\sqrt2$. La mediatriz de $AB$ es $x=3$. La de $AC$ cumple $x^2+y^2=(x-2)^2+(y-4)^2$, es decir $x+2y=5$. Se cortan en $O=(3,1)$, que también está en la de $BC$, $y=x-2$. Las distancias son $OA=OB=OC=\sqrt{10}$: la circunscrita tiene radio $R=\sqrt{10}$. Además $G=(8/3,\,4/3)$ y $H=(2,2)$: $\overrightarrow{OG}=(-\tfrac13,\tfrac13)$ y $\overrightarrow{OH}=(-1,1)=3\,\overrightarrow{OG}$, así que $O$, $G$ y $H$ están alineados, en la **recta de Euler** (*Euler line*, 1765). Como $a^2+b^2=52>36=c^2$, el ángulo en $C$ es agudo y $O$ queda dentro.

### Práctica (en el navegador): Mediatrices en GeoGebra

Entra a GeoGebra Clásico (https://www.geogebra.org/classic, gratuito y sin registro). En la barra de entrada escribe, una línea a la vez, `A = (0, 0)`, `B = (6, 0)`, `C = (2, 4)` y `t = Polygon(A, B, C)`. Después `m1 = PerpendicularBisector(A, B)`, `m2 = PerpendicularBisector(B, C)`, `m3 = PerpendicularBisector(C, A)`, `O = Intersect(m1, m2)` y `k = Circle(O, A)`. Fija $C$ escribiendo `C = (3, 3)`, luego `C = (3, 1)`, y vuelve a `C = (2, 4)`.

**Qué observar:** las tres mediatrices pasan siempre por el mismo punto $O$, y la circunferencia pasa por los tres vértices. En $C=(2,4)$, $O=(3,1)$ está dentro del triángulo. En $C=(3,3)$ el ángulo en $C$ es recto y $O=(3,0)$ cae exactamente en el punto medio de la hipotenusa. En $C=(3,1)$ el ángulo es obtuso y $O=(3,-4)$ queda fuera, del lado opuesto a $C$.

> **En la práctica.** **Del triángulo a las mallas.** Toda superficie que se dibuja en una pantalla es una malla de triángulos: tres puntos siempre están en un plano, y el triángulo es rígido (sus tres lados fijan su forma, por LLL), cosa que un cuadrilátero no cumple. Lo aprovechan los videojuegos, el CAD (*computer-aided design*, diseño asistido por computador) y las impresoras 3D, cuyo archivo STL es una lista de triángulos. La **triangulación de Delaunay**, que evita triángulos muy afilados, se define con circunferencias circunscritas vacías: el circuncentro de esta sección. En topografía, la triangulación mide un solo lado y con ángulos calcula todos los demás, como pide ALA.

## El teorema de Pitágoras con varias demostraciones

Un triángulo es **rectángulo** (*right triangle*) si tiene un ángulo recto. Los lados que lo forman son los **catetos** (*legs*) y el opuesto, la **hipotenusa** (*hypotenuse*), el más largo.

**Teorema 1.22** (Pitágoras). En un triángulo rectángulo de catetos $a$ y $b$ e hipotenusa $c$, $a^2+b^2=c^2$.

**Demostración · [Teorema 1.22](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-pitagoras).** **Por áreas.** Se acomodan cuatro copias del triángulo dentro de un cuadrado de lado $a+b$, cada una con su ángulo recto en una esquina, de modo que las hipotenusas forman un cuadrilátero interior. Sus cuatro lados miden $c$, y sus ángulos son rectos: en cada vértice se juntan, sobre una recta, los dos agudos del triángulo, que suman $90^\circ$ por [Teorema 1.8](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-suma), y queda un recto. Es un cuadrado de lado $c$. El área del grande se calcula de dos maneras: $(a+b)^2$, y los cuatro triángulos más el cuadrado, $4\cdot\tfrac12ab+c^2$. Igualando, $a^2+2ab+b^2=2ab+c^2$, y cancelando $2ab$: $a^2+b^2=c^2$. $\blacksquare$

**Por semejanza.** Sea $\triangle ABC$ recto en $C$, con $a=BC$ y $b=CA$, y $H$ el pie de la altura desde $C$, que parte la hipotenusa en $m=AH$ y $n=HB$, con $m+n=c$. Los triángulos $ACH$ y $ABC$ tienen el ángulo $A$ en común y un recto cada uno: son semejantes (criterio AA, sección 7), y comparando lados correspondientes, $\dfrac bc=\dfrac mb$, o sea $b^2=c\,m$. Con $CBH$ y $ABC$, $\dfrac ac=\dfrac na$, o sea $a^2=c\,n$. Sumando, $a^2+b^2=c(m+n)=c^2$. $\blacksquare$

∎

*Diagrama: **Dos demostraciones de Pitágoras.** A la izquierda, por áreas: un cuadrado de lado $a+b$ con cuatro triángulos iguales y un cuadrado inclinado de lado $c$ en el centro; su área se escribe de dos maneras. A la derecha, por semejanza: la altura sobre la hipotenusa forma dos triángulos semejantes al grande, de donde $a^2=c\,n$ y $b^2=c\,m$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#01-diagrama-8))

La tercera, que no es de áreas sino de piezas, es una **disección** (*dissection*): se corta una figura en piezas y con las mismas piezas se arma otra, que por eso tiene la misma área. La de Perigal (1873) corta el cuadrado del cateto mayor con dos rectas por su centro, una paralela y otra perpendicular a la hipotenusa. Las cuatro piezas, sin girarlas, y el cuadrado del cateto menor rellenan justo el cuadrado de la hipotenusa.

> **Laboratorio interactivo: Pitágoras por disección: corta los cuadrados de los catetos y recoloca las piezas en el de la hipotenusa**
>
> Arrastra el vértice del ángulo recto por la semicircunferencia, o usa el deslizador, para cambiar el triángulo. Con el control de recolocar, las cuatro piezas del cuadrado del cateto mayor y el cuadrado del menor se trasladan, sin girar, al cuadrado de la hipotenusa y lo llenan sin huecos ni encimes. La lectura da $a^2$, $b^2$ y $c^2$.
>
> Arrastra el naranja (el vértice del ángulo recto) por la semicircunferencia, o usa el primer deslizador. Después mueve «Recolocar» o pulsa el botón: las piezas viajan sin girar.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#01-lab-2

El recíproco también vale, y es como los albañiles comprueban una esquina: una cuerda con nudos a $3$, $4$ y $5$ unidades hace un ángulo recto.

**Proposición 1.23** (recíproco de Pitágoras). Si en un triángulo de lados $a$, $b$ y $c$ se cumple $a^2+b^2=c^2$, el ángulo opuesto a $c$ es recto.

**Demostración · [Proposición 1.23](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-pitagoras-reciproco).** Se construye un triángulo rectángulo con catetos $a$ y $b$. Por el teorema su hipotenusa mide $\sqrt{a^2+b^2}=c$. Los dos triángulos tienen tres lados iguales: son congruentes por LLL y el ángulo opuesto a $c$ es recto. $\blacksquare$

∎

Con catetos $1$ y $1$, la hipotenusa es $\sqrt2$: la diagonal del cuadrado no se mide con ninguna fracción del lado ([irracionales](https://aaramirez.github.io/mate-numeros/05-irracionales.html)). En el capítulo 3, con coordenadas, Pitágoras es la definición de distancia.

## Semejanza y el teorema de Tales

Un mapa y la ciudad que representa tienen la misma forma pero no el mismo tamaño: son **semejantes**.

**Definición 1.24** (semejanza). Dos triángulos son **semejantes** (*similar*), $\triangle ABC\sim\triangle A'B'C'$, si tienen iguales sus tres ángulos y proporcionales sus tres lados: $\dfrac{A'B'}{AB}=\dfrac{B'C'}{BC}=\dfrac{C'A'}{CA}=k$, la **razón de semejanza** (*similarity ratio*). Con $k=1$, son congruentes.

Tales de Mileto (hacia el 600 a. C.) usó, según la tradición, esta herramienta para medir la altura de una pirámide con su sombra.

**Teorema 1.25** (Tales). En un triángulo $OAB$, una recta paralela a $AB$ que corta a los otros lados en $D$ y $E$ cumple $\dfrac{OD}{OA}=\dfrac{OE}{OB}$. Como consecuencia, si varias paralelas cortan a dos rectas, los segmentos que determinan en una son proporcionales a los de la otra: $\dfrac{AB}{BC}=\dfrac{A'B'}{B'C'}$.

La idea es comparar áreas de triángulos con la misma altura o con la misma base (el área se toma como noción básica: la de un triángulo es base por altura entre dos).

**Demostración · [Teorema 1.25](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-tales).** $ADE$ y $BDE$ tienen la misma base $DE$ y la misma altura (la distancia entre las paralelas): igual área. $ODE$ y $ADE$ comparten la altura desde $E$, así que $\dfrac{OD}{DA}=\dfrac{[ODE]}{[ADE]}$; de forma análoga, $\dfrac{OE}{EB}=\dfrac{[ODE]}{[BDE]}$. Los denominadores son iguales: $\dfrac{OD}{DA}=\dfrac{OE}{EB}$, y sumando $1$ a cada lado, $\dfrac{OD}{OA}=\dfrac{OE}{OB}$.

Para varias paralelas que cortan a dos rectas que se cruzan en $O$, lo anterior da $OA'=k\,OA$, $OB'=k\,OB$ y $OC'=k\,OC$ con el mismo $k$. Restando, $A'B'=k\,AB$ y $B'C'=k\,BC$, y los cocientes coinciden. $\blacksquare$

∎

*Diagrama: **Tales, con números.** Dos rectas que salen de $O$, cortadas por tres paralelas. Sobre la primera, $AB=2$ y $BC=3$; sobre la segunda, $A'B'=3$ y $B'C'=4{,}5$. El cociente es $\tfrac23$ en las dos, y la razón entre segmentos correspondientes, $\tfrac32$, es la misma en todos.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#01-diagrama-9))

> **Laboratorio interactivo: Tales: mueve las paralelas que cortan dos rectas y mira las razones entre los segmentos mantenerse iguales**
>
> Arrastra los tres puntos sobre la primera recta (o usa los deslizadores) para mover las paralelas, e inclina las paralelas o abre las rectas con los otros dos deslizadores. Las razones $AB/BC$ y $A'B'/B'C'$ cambian de valor, pero siempre son iguales entre sí, igual que $A'B'/AB$ y $B'C'/BC$.
>
> Arrastra A, B o C a lo largo de la primera recta: las paralelas se mueven con ellos. También puedes inclinar las paralelas y abrir las rectas con los deslizadores.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#01-lab-5

Quedan dos pendientes: el criterio AA, usado en Pitágoras, y las medianas.

**Teorema 1.26** (criterio AA de semejanza). Si dos triángulos tienen dos ángulos iguales, son semejantes.

**Demostración · [Teorema 1.26](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-aa).** Por [Teorema 1.8](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-suma) el tercer ángulo también es igual. Sean $\angle A=\angle A'$ y $\angle B=\angle B'$ y, intercambiando los triángulos si hace falta, $A'B'\le AB$. Se marca $D$ en $AB$ con $AD=A'B'$, y la paralela a $BC$ por $D$ corta a $AC$ en $E$. Los ángulos $\angle ADE$ y $\angle B$ son correspondientes, iguales, y $\angle B=\angle B'$: por ALA, $\triangle ADE\cong\triangle A'B'C'$. Tales da $\dfrac{AD}{AB}=\dfrac{AE}{AC}$. La paralela a $AB$ por $E$ corta a $BC$ en $F$, y Tales en $\triangle CAB$ da $\dfrac{CE}{CA}=\dfrac{CF}{CB}$, o sea $\dfrac{AE}{AC}=\dfrac{BF}{BC}$, con $BF=DE$ por [Lema 1.14](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-paralelogramo) ($DEFB$ es un paralelogramo). Los tres cocientes son iguales: $\dfrac{A'B'}{AB}=\dfrac{A'C'}{AC}=\dfrac{B'C'}{BC}$. $\blacksquare$

∎

**Corolario 1.27** (base media). El segmento que une los puntos medios de dos lados de un triángulo (la **base media**, *midsegment*) es paralelo al tercero y mide la mitad.

**Demostración · [Corolario 1.27](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-base-media).** Sean $D$ y $E$ los puntos medios de $OA$ y $OB$. La paralela a $AB$ por $D$ corta a $OB$ en $E'$ con $\dfrac{OE'}{OB}=\dfrac{OD}{OA}=\dfrac12$ por Tales: $E'=E$ y $DE\parallel AB$. Los triángulos $ODE$ y $OAB$ tienen el ángulo $O$ común y los de $D$ y $A$ iguales: son semejantes por [Teorema 1.26](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-aa), con razón $\tfrac12$, y $DE=\tfrac12AB$. $\blacksquare$

∎

**Teorema 1.28** (baricentro). Las tres medianas de un triángulo son concurrentes. El punto $G$ donde se cortan, el **baricentro**, divide a cada mediana en la proporción $2:1$, contando desde el vértice.

**Demostración · [Teorema 1.28](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-baricentro).** Sean $M$ y $N$ los puntos medios de $BC$ y $CA$, y $G$ el corte de las medianas $AM$ y $BN$. Sean $P$ y $Q$ los puntos medios de $AG$ y $BG$. En $\triangle ABG$, $PQ\parallel AB$ y $PQ=\tfrac12AB$; en $\triangle ABC$, $MN\parallel AB$ y $MN=\tfrac12AB$. Como $PQ\parallel MN$, los triángulos $GPQ$ y $GMN$ tienen $PQ=MN$ y los ángulos alternos iguales en $P$ y $M$ y en $Q$ y $N$: son congruentes por ALA, y $PG=GM$. Así $AP=PG=GM$, y $AG=2\,GM$. Repitiendo el argumento con $AM$ y la mediana de $C$, esta corta a $AM$ en un punto que también está a dos tercios de $A$, que es $G$: las tres pasan por él. $\blacksquare$

∎

Como ninguna demostración usó medidas, valen para cualquier triángulo: por eso, en el laboratorio, las mediatrices se siguen cortando en un punto al arrastrar los vértices. En el capítulo 10 se verá que la razón de Tales sobrevive a cualquier transformación afín.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Los ángulos de un triángulo miden $x$, $2x$ y $3x$. Halla el triángulo. ¿Cuánto mide cada ángulo interior de un dodecágono regular?

**Pista.** Usa [Teorema 1.8](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-suma) y la suma $(n-2)\cdot180^\circ$.

**Solución.** $6x=180^\circ$, $x=30^\circ$: ángulos de $30^\circ$, $60^\circ$ y $90^\circ$. En el dodecágono, $10\cdot180^\circ/12=150^\circ$.

**Ejercicio 1.2** ★★☆. Con $A=(0,0)$, $B=(6,0)$, $C=(2,4)$, comprueba que el ortocentro es $H=(2,2)$ y que está en la recta de Euler.

**Pista.** La altura desde $C$ es perpendicular a $AB$. $BC$ tiene dirección $(-1,1)$; la altura desde $A$ es perpendicular a ella.

**Solución.** La altura desde $C$ es $x=2$. La de $A$ tiene dirección $(1,1)$: $y=x$. Se cortan en $H=(2,2)$. Con $O=(3,1)$ y $G=(8/3,4/3)$, los tres cumplen $x+y=4$: están en una recta.

**Ejercicio 1.3** ★★☆. Demuestra que las diagonales de un rombo son perpendiculares y se cortan en su punto medio.

**Pista.** Un rombo tiene los cuatro lados iguales. Mira cada vértice respecto de los extremos de una diagonal.

**Solución.** En el rombo $ABCD$, $AB=AD$ y $CB=CD$: $A$ y $C$ equidistan de $B$ y de $D$ y, por [Teorema 1.16](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-mediatriz), están en la mediatriz de $BD$. La recta $AC$ es esa mediatriz: perpendicular a $BD$ por su punto medio. Igual con la otra diagonal.

**Ejercicio 1.4** ★★☆. Divide con regla y compás un segmento $AB$ en tres partes iguales y justifícalo.

**Pista.** Traza por $A$ otra semirrecta y marca sobre ella tres segmentos iguales.

**Solución.** Sobre una semirrecta por $A$ se marcan $P_1$, $P_2$, $P_3$ con $AP_1=P_1P_2=P_2P_3$. Se une $P_3$ con $B$ y por $P_1$ y $P_2$ se trazan las paralelas a $P_3B$ (copiando el ángulo). Cortan a $AB$ en $D$ y $E$. Por Tales, $AD:DE:EB=1:1:1$.

**Ejercicio 1.5** ★★★. Demuestra que en un triángulo rectángulo el circuncentro es el punto medio de la hipotenusa.

**Pista.** Sea el triángulo recto en $C$ y $M$ el punto medio de $AB$. Mira el punto medio de $AC$ y usa [Corolario 1.27](https://aaramirez.github.io/mate-geometria/01-punto-recta-plano.html#c01-base-media).

**Solución.** Sea $D$ el punto medio de $AC$. Por la base media, $MD\parallel BC$; como $BC\perp AC$, $MD\perp AC$ por su punto medio: $MD$ es la mediatriz de $AC$. $M$ está en ella y en la mediatriz de $AB$ (porque $MA=MB$): es el circuncentro.

**Ejercicio 1.6** ★★★. Demuestra que los puntos medios de los lados de cualquier cuadrilátero forman un paralelogramo (Varignon).

**Pista.** Traza una diagonal y usa la base media en los dos triángulos que forma.

**Solución.** Sean $P$, $Q$, $R$, $S$ los puntos medios de $AB$, $BC$, $CD$, $DA$. En $\triangle ABC$, $PQ\parallel AC$ y $PQ=\tfrac12AC$. En $\triangle ADC$, $SR\parallel AC$ y $SR=\tfrac12AC$. Entonces $PQ\parallel SR$ y $PQ=SR$: es un paralelogramo.

## Con la IA

### Prompt para la IA: Revisar mi demostración

```
Voy a pegarte una demostración geométrica mía. No la corrijas de entrada: dime si cada paso se sigue de un axioma o de un teorema ya demostrado, y señala el primer paso donde dependo de algo que la figura sugiere pero que no justifiqué. Después dame otro ejercicio parecido.
```

### Prompt para la IA: Otra demostración de Pitágoras

```
Explícame una demostración del teorema de Pitágoras distinta de las del capítulo (la del trapecio de Garfield, por ejemplo), diciendo qué resultado se usa en cada paso. Luego pregúntame qué pasaría con ella en un triángulo que no es rectángulo.
```

## La idea clave

Una propiedad geométrica es la que sigue valiendo cuando se arrastra cualquier vértice. Por eso se demuestra desde pocas cosas aceptadas, con una figura cualquiera: el postulado de las paralelas da la suma de $180^\circ$, el axioma LAL da los criterios de congruencia y, con ellos, los centros $O$ e $I$; de las áreas sale Pitágoras, y de Tales, la semejanza y el baricentro.

## Pruébate

### Pruébate

- **¿Por qué dos ángulos opuestos por el vértice son iguales?**
  Respuesta: Cada uno es suplementario del mismo vecino: $\alpha+\gamma=180^\circ=\beta+\gamma$.
- **¿Por qué LLA no es un criterio de congruencia?**
  Respuesta: Con dos lados y un ángulo que no está entre ellos puede haber dos triángulos distintos.
- **¿Dónde está el circuncentro de un triángulo obtusángulo?**
  Respuesta: Fuera del triángulo, del lado opuesto al ángulo obtuso; en el rectángulo cae en el punto medio de la hipotenusa.
- **Unas paralelas cortan a una recta en segmentos de $2$ y $3$. ¿En qué razón dividen a otra recta que las cruza?**
  Respuesta: En la misma, $2:3$ (Tales).
- **¿Es rectángulo un triángulo de lados $5$, $12$ y $13$?**
  Respuesta: Sí: $25+144=169$ y vale el recíproco de Pitágoras.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se ve la suma de los ángulos de un triángulo sobre la superficie de la Tierra, y qué relación tiene su exceso con el área?
   Pista: busca «exceso esférico» y «geometría elíptica».
2. ¿Qué polígonos regulares se pueden construir con regla y compás, y por qué no se puede trisecar un ángulo cualquiera?
   Pista: busca «polígonos constructibles Gauss Wantzel».
3. ¿Qué son las ternas pitagóricas y cómo se generan todas?
   Pista: busca «ternas pitagóricas primitivas» y «tablilla Plimpton 322».
4. ¿Cómo midió Eratóstenes la circunferencia de la Tierra con una sombra y un ángulo?
   Pista: busca «Eratóstenes Siena Alejandría sombra».

## Para saber más

### Para saber más

- [GeoGebra Geometría](https://www.geogebra.org/geometry) · el tablero gratuito para construir con regla y compás y arrastrar los puntos, en el navegador
- [Los Elementos de Euclides (D. Joyce)](https://mathcs.clarku.edu/~djoyce/elements/elements.html) · el texto completo, con una figura que se mueve en cada proposición, en inglés
- [Teorema de Pitágoras (Wikipedia)](https://es.wikipedia.org/wiki/Teorema_de_Pit%C3%A1goras) · la historia y muchas demostraciones
- [Recta de Euler (Wikipedia)](https://es.wikipedia.org/wiki/Recta_de_Euler) · la recta de O, G y H con su demostración
- [Pitágoras (Cut the Knot)](https://www.cut-the-knot.org/pythagoras/index.shtml) · más de cien demostraciones con applets, en inglés
