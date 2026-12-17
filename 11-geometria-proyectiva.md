---
titulo: "Transformaciones proyectivas"
curso: "Geometría"
posicion: "Capítulo 11 de 11"
url: https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Transformaciones proyectivas

*Unas vías de tren paralelas parecen juntarse en el horizonte. Los pintores del Renacimiento aprendieron a dibujarlo y los matemáticos le dieron la vuelta al problema: si se agrega al plano una recta de puntos lejanos, las paralelas sí se cortan, y la geometría resulta más simple que la de Euclides, sin excepciones. Este capítulo construye ese plano, le pone coordenadas, descubre el invariante que sobrevive a cualquier foto (la razón doble) y cierra el curso con una sorpresa: todas las cónicas no degeneradas con puntos reales son la misma curva, y las cuádricas, solo dos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html.

El material de Matemática está en proceso de curado: puede tener errores.

## La perspectiva: las paralelas que se cortan en el horizonte

Párate en medio de unas vías y mira hacia el horizonte. Los rieles son paralelos (están siempre a la misma distancia) y sin embargo parecen juntarse en un punto lejano. Una foto lo confirma: las traviesas, que miden lo mismo, se ven cada vez más cortas, y los ángulos rectos dejan de verse rectos. Lo que cambia de una foto a la realidad es casi todo: distancias, ángulos, paralelismo.

*Diagrama: **Unas vías en perspectiva.** Los dos rieles, paralelos en el suelo, se juntan en el punto de fuga, que está sobre el horizonte. Las traviesas, todas iguales en el suelo, se ven más cortas y más juntas cuanto más lejos están.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html#11-diagrama-1))

Los pintores del Renacimiento (Brunelleschi, Alberti) descubrieron las reglas de ese dibujo; en el siglo XVII Desargues las volvió geometría, y Poncelet las ordenó en 1822. El modelo del ojo y de la cámara es la **proyección central** (*central projection*): con el ojo en un punto $O$, cada punto $P$ del piso se ve en la imagen donde la recta $OP$ corta el plano de la imagen.

Dos hechos se ven sin cuentas. Primero, una recta del piso se ve como una recta: el plano formado por $O$ y la recta corta la imagen en una recta. Segundo, el **punto de fuga** (*vanishing point*) de una familia de paralelas es donde la recta por $O$ paralela a ellas corta la imagen. Todas esas rectas están en un mismo plano por $O$, paralelo al piso, y por eso todos los puntos de fuga del piso caen en una recta: el **horizonte** (*horizon*).

Lo que no se ve sin cuentas es qué sobrevive entre lo que cambia. Las distancias, los ángulos, el punto medio y el paralelismo cambian. Sobrevive algo más fino, que se define en la sección 5. Antes hay que arreglar un problema: en la imagen las paralelas se cortan, y en el plano no.

## El plano proyectivo como completación del plano afín: los puntos del infinito

Una recta con un solo punto agregado se cierra en una circunferencia. Se apoya una circunferencia sobre la recta y se proyecta desde su polo $N$: cada punto de la recta tiene su pareja en la circunferencia, y el único que queda sin pareja es $N$. Si se declara que $N$ es «el punto del infinito», los dos extremos de la recta, $+\infty$ y $-\infty$, quedan unidos en $N$.

*Diagrama: **Completar con puntos del infinito.** A la izquierda, la recta más un solo punto es una circunferencia. A la derecha, un piso con tres direcciones de paralelas: cada dirección se junta en un punto distinto de la recta del infinito (*line at infinity*), con sus coordenadas homogéneas, que se definen en la próxima sección.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html#11-diagrama-2))

Para el plano hay que agregar un punto del infinito por cada dirección.

**Definición 11.1** (plano proyectivo). El **plano proyectivo** (*projective plane*) $\mathbb{RP}^2$ es el plano afín al que se le agrega **un punto del infinito** (*point at infinity*) por cada familia de rectas paralelas, es decir, por cada dirección. Todos los puntos del infinito forman la **recta del infinito**. Las rectas de $\mathbb{RP}^2$ son las rectas del plano, cada una con su punto del infinito, y la recta del infinito.

Con esta definición se pierde la excepción más molesta de Euclides.

**Proposición 11.2** (no hay paralelas). En $\mathbb{RP}^2$, (a) dos puntos distintos están en exactamente una recta, y (b) dos rectas distintas se cortan en exactamente un punto.

**Demostración · [Proposición 11.2](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html#c11-incidencia).** (a) Dos puntos del plano: la recta de siempre. Un punto $P$ del plano y uno del infinito (la dirección $\vec d$): la recta por $P$ de dirección $\vec d$. Dos del infinito: la recta del infinito. (b) Dos rectas del plano no paralelas: su punto de siempre. Paralelas: comparten la dirección, y esa es el único punto en común (el del infinito). Una recta del plano y la del infinito: su punto del infinito. $\blacksquare$

∎

Las dos afirmaciones tienen la misma forma con «punto» y «recta» intercambiados: es la **dualidad** (*duality*) de la geometría proyectiva, y cada teorema trae un gemelo. En cambio se pierden cosas: en una recta proyectiva (cerrada como circunferencia) tres puntos no tienen uno «entre» los otros dos, y no hay distancias ni ángulos. Sobrevive la razón doble, que usa cuatro puntos.

## Coordenadas homogéneas y el plano proyectivo como espacio cociente

Los puntos del infinito no tienen coordenadas $(x,y)$. Se les da otro sistema, que tiene a todos juntos. Un punto del plano $(x,y)$ se escribe con una tercera coordenada: $[x:y:1]$, y se declara que multiplicar las tres por un mismo número no cambia el punto.

**Definición 11.3** (coordenadas homogéneas). Sobre $\mathbb R^3\setminus\{\vec0\}$ se define $(x,y,z)\sim(x',y',z')$ cuando existe $\lambda\ne0$ con $(x',y',z')=\lambda(x,y,z)$. La clase de $(x,y,z)$ se escribe $[x:y:z]$ y es un punto de $\mathbb{RP}^2$; sus **coordenadas homogéneas** (*homogeneous coordinates*) están definidas salvo un factor común, y no pueden ser las tres cero.

Es una relación de equivalencia (reflexiva, simétrica y transitiva, como en [Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/06-relaciones-de-equivalencia.html)), y $\mathbb{RP}^2$ es el conjunto de sus clases: el **espacio cociente** (*quotient space*) $(\mathbb R^3\setminus\{\vec0\})/\!\sim$. Cada clase es una recta por el origen sin el origen, y esa es la idea del modelo de la sección siguiente.

**Proposición 11.4** (el diccionario con el plano de siempre). Si $z\neq0$, $[x:y:z]=[x/z:y/z:1]$ es el punto $(x/z,\ y/z)$ del plano. Si $z=0$, $[x:y:0]$ es el punto del infinito de la dirección $(x,y)$, y la recta del infinito es $z=0$.

**Demostración · [Proposición 11.4](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html#c11-diccionario).** Si $z\ne0$, se multiplica por $\lambda=1/z$. Para $z=0$: los puntos $[kx:ky:0]$ son los mismos para $k\ne0$, y $(x,y)$ y $(kx,ky)$ son vectores de una misma dirección. Recíprocamente, una dirección $(x,y)$ da el punto $[x:y:0]$ y dos direcciones distintas dan puntos distintos. $\blacksquare$

∎

*Diagrama: **Un punto es una recta por el origen.** El punto verde $P$ es donde una recta por el origen corta el plano $z=1$, y vale $(x/z,\,y/z)$. Un múltiplo de $(x,y,z)$ está en la misma recta: es el mismo punto. La recta horizontal no corta el plano $z=1$: es un punto del infinito.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html#11-diagrama-3))

Ahora las rectas se vuelven fáciles. Una recta $ax+by+c=0$ se homogeniza como $ax+by+cz=0$, con coeficientes $[a:b:c]$ (la recta del infinito es $[0:0:1]$). Un punto $[x:y:z]$ está en ella cuando $(a,b,c)\cdot(x,y,z)=0$.

**Proposición 11.5** (rectas y puntos con el producto vectorial). La recta por los puntos $\vec p$ y $\vec q$ es $\vec p\times\vec q$, y el punto donde se cortan las rectas $\vec l$ y $\vec m$ es $\vec l\times\vec m$ (coordenadas homogéneas en ambos casos).

Es porque $\vec p\times\vec q$ ([capítulo 6](https://aaramirez.github.io/mate-geometria/06-vectores-en-el-espacio.html)) es perpendicular a $\vec p$ y a $\vec q$, que es justo la condición de estar en la recta; la segunda es la dual. Por ejemplo: las rectas $y=0$ y $y=4$, paralelas, son $[0:1:0]$ y $[0:1:-4]$, y su producto vectorial es $(-4,0,0)\sim[1:0:0]$, el punto del infinito de la dirección horizontal. Las paralelas se cortan, y la cuenta no tiene casos.

> **Laboratorio interactivo: Coordenadas homogéneas: mueve una recta por el origen de R³ y mira el punto donde corta el plano z = 1; inclínala hasta el plano horizontal y mira el punto irse al infinito**
>
> Cambia el azimut y la inclinación de la recta (o arrastra el punto verde sobre el plano). La lectura da el vector $(x,y,z)$, las coordenadas $[x:y:z]$ y el punto $(x/z,y/z)$. Con el deslizador $\lambda$ eliges otro vector de la misma recta: el punto no se mueve. Baja la inclinación a 0° y el punto desaparece: ahora es $[x:y:0]$, un punto del infinito.
>
> Cada recta por el origen es un punto del plano proyectivo. Arrastra el punto verde sobre el plano, o usa los deslizadores del azimut y la inclinación. Con λ eliges otro vector de la misma recta: el punto verde no se mueve. Arrastrar en un lugar vacío gira la vista.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html#11-lab-3

## Modelos: las rectas por el origen y la esfera con antípodas identificados

Tres formas de ver lo mismo, una por cada manera de elegir un representante de $[x:y:z]$.

- **Rectas por el origen** (*lines through the origin*). Un punto de $\mathbb{RP}^2$ es una recta de $\mathbb R^3$ que pasa por el origen. El plano $z=1$ es una «pantalla»: casi cada recta lo corta en un punto, y las horizontales, que no lo cortan, son los puntos del infinito.
- **Esfera con antípodas identificadas** (*sphere with antipodal points identified*). Cada recta por el origen corta la esfera unidad en dos puntos opuestos $P$ y $-P$. Así que $\mathbb{RP}^2=S^2/(P\sim-P)$: los puntos opuestos de la esfera son uno solo.
- **Disco con el borde pegado.** Basta con la mitad de la esfera, y esa mitad se aplasta en un disco: el centro es el polo, el borde es el ecuador, y los puntos opuestos del borde se identifican (el borde es la recta del infinito).

*Diagrama: **Tres modelos del plano proyectivo.** Un manojo de rectas por el origen; la esfera con $P$ y $-P$ contados como uno; el disco con los puntos opuestos del borde, $A\equiv A'$ y $B\equiv B'$, pegados.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html#11-diagrama-4))

Del último modelo se deduce algo que sorprende: $\mathbb{RP}^2$ no tiene «dentro» y «fuera». Si se camina por el borde y se cruza al otro lado, se llega al disco con izquierda y derecha cambiadas, como en una banda de Möbius: el plano proyectivo es una superficie **no orientable** (*non-orientable*) y no cabe en $\mathbb R^3$ sin cortarse a sí misma.

## El grupo proyectivo y su relación con el grupo afín; la razón doble como invariante

Una transformación del plano proyectivo es lo que hace una cámara: manda rectas a rectas y no mira lo que hay en el infinito.

**Definición 11.6** (homografía). Una **homografía** (*homography*, o transformación proyectiva) es $[\vec x]\mapsto[H\vec x]$ con $H$ una matriz de $3\times3$ invertible. Dos matrices $H$ y $\lambda H$ definen la misma. Las homografías forman el **grupo proyectivo** (*projective group*) $PGL(3,\mathbb R)=GL(3,\mathbb R)/\{\lambda I\}$, que tiene $9-1=8$ parámetros.

Es un grupo ([Definición 8.12](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-grupo)): el producto de matrices compone, $H^{-1}$ deshace, $I$ es la identidad. Una afín $\vec x\mapsto A\vec x+\vec b$ es la homografía de la matriz $\begin{pmatrix}A&\vec b\\ \vec 0^{\mathsf T}&1\end{pmatrix}$, así que $\operatorname{Af}(2)\subset PGL(3,\mathbb R)$ ([Definición 10.1](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-afin)).

**Proposición 11.7** (las afines son las que respetan el infinito). Una homografía es afín exactamente cuando manda la recta del infinito en sí misma.

**Demostración · [Proposición 11.7](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html#c11-afin-infinito).** La imagen de $[x:y:0]$ tiene tercera coordenada $h_{31}x+h_{32}y$. Se queda en $z=0$ para todo $(x,y)$ si y solo si $h_{31}=h_{32}=0$; entonces $h_{33}\ne0$ (si no, $H$ no sería invertible) y se divide la matriz entre $h_{33}$: queda la forma de una afín. $\blacksquare$

∎

**Ejemplo 11.8** (una homografía que no es afín). Con $H=\begin{pmatrix}1&0&0\\0&1&0\\0&1&1\end{pmatrix}$, $[x:y:z]\mapsto[x:y:y+z]$, o sea $(x,y)\mapsto\bigl(\tfrac{x}{y+1},\tfrac{y}{y+1}\bigr)$. La recta $y=-1$ se va al infinito. Las rectas verticales $x=k$, paralelas, pasan todas por el punto $(0,1)$, que es el punto de fuga. Las horizontales $y=c$ quedan horizontales (siguen paralelas, porque $[1:0:0]$ se queda en el infinito).

Una afín queda determinada por tres puntos ([Teorema 10.4](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-tres-puntos)); una homografía necesita cuatro.

**Teorema 11.9** (cuatro puntos fijan una homografía). Si $P_1,\dots,P_4$ y $Q_1,\dots,Q_4$ son puntos de $\mathbb{RP}^2$ sin tres alineados, existe una única homografía $H$ con $H(P_i)=Q_i$.

La idea: se lleva el marco canónico $E_1=[1:0:0]$, $E_2=[0:1:0]$, $E_3=[0:0:1]$, $U=[1:1:1]$ a los $P_i$, y a los $Q_i$ de igual forma; y se combinan.

**Demostración · [Teorema 11.9](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html#c11-cuatro-puntos).** Sean $\vec p_1,\vec p_2,\vec p_3$ representantes de los tres primeros puntos: como no están alineados, son una base de $\mathbb R^3$. Se escribe $\vec p_4=\lambda_1\vec p_1+\lambda_2\vec p_2+\lambda_3\vec p_3$; ningún $\lambda_i$ es cero, porque si lo fuera $P_4$ estaría alineado con otros dos. La matriz $M_P$ de columnas $\lambda_i\vec p_i$ lleva $E_i$ a $P_i$ y $(1,1,1)$ a $\vec p_4$. Con los $Q_i$ se arma $M_Q$ igual, y $H=M_QM_P^{-1}$ cumple lo pedido.

Unicidad: si $K$ lleva $E_1,E_2,E_3,U$ a ellos mismos, sus columnas son múltiplos de $\vec e_1,\vec e_2,\vec e_3$, así que $K=\operatorname{diag}(k_1,k_2,k_3)$; y como $K(1,1,1)\sim(1,1,1)$, los tres $k_i$ son iguales: $K$ es la identidad. Dos homografías que coinciden en los cuatro puntos difieren en una de este tipo. $\blacksquare$

∎

**Ejemplo 11.10** (un cuadrado que se vuelve trapecio). La matriz $H=\begin{pmatrix}4&2&0\\0&4&0\\0&1&1\end{pmatrix}$ lleva $(0,0),(1,0),(1,1),(0,1)$ a $(0,0),(4,0),(3,2),(1,2)$: por ejemplo, $(1,1)\mapsto[6:4:2]=(3,2)$. Por el teorema es la única que lo hace. Las rectas verticales del cuadrado, paralelas, van a rectas que se juntan en $(2,4)$, y el centro $(0{,}5;\ 0{,}5)$ va a $(2;\ 4/3)$, el cruce de las diagonales del trapecio.

*Diagrama: **Cuatro puntos fijan la homografía.** A la izquierda, un cuadrado con cuadrícula; a la derecha, su imagen por $H$. Las rectas siguen siendo rectas, las verticales se juntan en $(2,4)$ y el centro va al cruce de las diagonales.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html#11-diagrama-6))

Queda el invariante. Ya se vio que el punto medio no sobrevive (en una foto el punto medio de una vía no está en el medio): la razón simple no es proyectiva. Pero con cuatro puntos sí.

**Definición 11.11** (razón doble). Sean $A,B,C,D$ cuatro puntos de una recta, con abscisas $a,b,c,d$. Su **razón doble** (*cross-ratio*) es

$$
(A,B;C,D)=\frac{(A,B;C)}{(A,B;D)}=\frac{(c-a)(d-b)}{(c-b)(d-a)}.
$$

Si vale $-1$, la cuaterna es **armónica** (*harmonic*).

Es el cociente de dos razones simples ([Definición 10.5](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-razon-simple)). Con $a=0$, $b=2$, $c=1$, $d=4$, vale $\frac{1\cdot2}{(-1)\cdot4}=-\tfrac12$. Si $D$ se aleja al infinito, la razón doble tiende a $\frac{c-a}{c-b}=-(A,B;C)$: la razón simple es la razón doble con un punto en el infinito. En particular, el punto medio $C$ de $\overline{AB}$ y el punto del infinito dividen armónicamente a $A$ y $B$: $(A,B;C,\infty)=-1$.

**Teorema 11.12** (la razón doble se conserva por proyección central). Si cuatro rectas concurrentes en $O$ cortan a una recta $\ell$ en $A,B,C,D$ y a otra recta $\ell'$ en $A',B',C',D'$, entonces $(A,B;C,D)=(A',B';C',D')$.

La idea: la razón doble se puede escribir solo con los ángulos entre las cuatro rectas, y esos no dependen de la transversal.

**Demostración · [Teorema 11.12](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html#c11-razon-doble-inv).** *Con áreas.* Sea $h$ la distancia de $O$ a $\ell$. El área (con signo) del triángulo $OAC$ es $\tfrac12h\,(c-a)$ y también $\tfrac12\,OA\cdot OC\cdot\operatorname{sen}\angle AOC$. Entonces $c-a=OA\cdot OC\cdot\operatorname{sen}\angle AOC/h$, y lo mismo con los otros tres segmentos. En el cociente que define a la razón doble se cancelan $h$ y las cuatro distancias $OA,OB,OC,OD$ (cada una aparece una vez arriba y una abajo):

$$
(A,B;C,D)=\frac{\operatorname{sen}\angle AOC\ \operatorname{sen}\angle BOD}{\operatorname{sen}\angle BOC\ \operatorname{sen}\angle AOD}.
$$

Solo depende de los ángulos entre las rectas por $O$: vale lo mismo para $\ell'$.

*Con coordenadas.* Si una recta se recorre con un parámetro $t$ y su abscisa $x$ afín es $x=\frac{\alpha t+\beta}{\gamma t+\delta}$ con $\alpha\delta-\beta\gamma\ne0$, entonces $x_i-x_j=\frac{(\alpha\delta-\beta\gamma)(t_i-t_j)}{(\gamma t_i+\delta)(\gamma t_j+\delta)}$, y al armar el cociente de la razón doble, los factores $(\gamma t_i+\delta)$ y la constante se cancelan: da lo mismo con $x$ que con $t$. Una homografía $H$ manda el punto $[\vec p+t\vec q]$ de una recta al punto $[H\vec p+tH\vec q]$ de su imagen, con el mismo parámetro $t$, y la abscisa de ambos es una expresión de esa forma en $t$; así que los cuatro puntos y sus imágenes tienen la misma razón doble. Esta segunda prueba muestra que toda homografía (restringida a una recta) conserva la razón doble; para la proyección central basta la primera. $\blacksquare$

∎

*Diagrama: **Proyectar desde $O$ cambia las distancias y no la razón doble.** Cuatro rectas por $O$ cortan a $\ell$ y a $\ell'$. En $\ell$ los puntos están en $0,2,1,4$ y la razón doble es $-0{,}5$; en $\ell'$, a otras distancias, vuelve a salir $-0{,}5$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html#11-diagrama-5))

La segunda demostración vale para cualquier homografía, no solo para la proyección central: **toda homografía conserva la razón doble** de cuatro puntos alineados, así como la colinealidad y la incidencia. Es casi todo lo que conserva: una afín conserva además el paralelismo y la razón simple, y una isometría, además, las distancias y los ángulos.

> **Laboratorio interactivo: Perspectiva: mueve el punto de vista sobre un piso de baldosas y mira los puntos de fuga y la razón doble que no cambia**
>
> A la izquierda, el piso visto desde arriba con cuatro puntos $A,B,C,D$ en una fila de baldosas (con $C$ el punto medio de $\overline{AB}$); a la derecha, lo que ve el ojo. Mueve el ojo (arrastra el punto naranja o usa los deslizadores de altura, inclinación y giro) y mira los dos puntos de fuga, el horizonte y la lectura: la razón simple de $A,B,C$ cambia, la razón doble no.
>
> Arrastra el punto naranja del piso para mover el ojo, o usa los deslizadores (altura, inclinación, giro y posición). Mira los puntos de fuga F₁ y F₂ y el horizonte, y compara las dos razones de la lectura.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html#11-lab-1

### Práctica (en la terminal): Enderezar una foto con cuatro puntos: la homografía con NumPy

Vas a calcular la homografía que lleva las cuatro esquinas de un cuadro «fotografiado» de lado a un rectángulo, a aplicarla a todos los puntos con coordenadas homogéneas y a comprobar que la razón doble se conserva. La foto la genera el programa (sin descargar nada). Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `geometria`: si ya hiciste la práctica del capítulo 3, entra a la carpeta y activa el entorno; si no, los comandos de abajo la crean.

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

1. Guarda este programa como `homografia.py` dentro de `geometria`.

```
"""Homografía de cuatro puntos con coordenadas homogéneas.

Uso: python homografia.py
"""
import numpy as np
import matplotlib

matplotlib.use("Agg")  # dibuja a un archivo, sin ventana
import matplotlib.pyplot as plt

np.set_printoptions(precision=3, suppress=True)

def aplicar(H, puntos):
    """Aplica H a puntos (una fila por punto): sube a [x:y:1], multiplica y baja dividiendo."""
    P = np.column_stack([puntos, np.ones(len(puntos))])  # coordenadas homogéneas
    Q = P @ H.T
    return Q[:, :2] / Q[:, 2:3]

def homografia(origen, destino):
    """La H (3x3, con h33 = 1) que lleva cada punto de origen a su punto de destino."""
    filas, rhs = [], []
    for (x, y), (u, v) in zip(origen, destino):
        filas.append([x, y, 1, 0, 0, 0, -u * x, -u * y]); rhs.append(u)
        filas.append([0, 0, 0, x, y, 1, -v * x, -v * y]); rhs.append(v)
    h = np.linalg.solve(np.array(filas, float), np.array(rhs, float))
    return np.append(h, 1.0).reshape(3, 3)

def razon_doble(p):
    """(A,B;C,D) de cuatro puntos alineados, con abscisas medidas sobre su recta."""
    d = p[-1] - p[0]
    t = (p - p[0]) @ d / (d @ d)  # abscisa de cada punto sobre la recta
    a, b, c, dd = t
    return (c - a) * (dd - b) / ((c - b) * (dd - a))

def razon_simple(p):
    """(A,B;C) de tres puntos alineados."""
    d = p[1] - p[0]
    t = (p - p[0]) @ d / (d @ d)
    a, b, c = t
    return (c - a) / (b - c)

# El cuadro real: un rectángulo de 400 x 300 con una cuadrícula de puntos cada 100
rect = np.array([[x, y] for y in range(0, 301, 100) for x in range(0, 401, 100)], float)
esquinas_rect = np.array([[0, 0], [400, 0], [400, 300], [0, 300]], float)

# La «foto»: la generamos con una homografía que fingimos no conocer (una cámara inclinada)
H_camara = np.array([[0.9, 0.25, 120.0],
                     [-0.1, 0.8, 90.0],
                     [0.0004, 0.0006, 1.0]])
foto = aplicar(H_camara, rect)
esquinas_foto = aplicar(H_camara, esquinas_rect)
print("Esquinas del cuadro en la foto (píxeles):\n", esquinas_foto)

# Con SOLO las cuatro esquinas calculamos la homografía que endereza la foto
H = homografia(esquinas_foto, esquinas_rect)
print("\nH que endereza la foto:\n", H)
inversa = np.linalg.inv(H_camara)
print("¿H es la inversa de la cámara (salvo un múltiplo)?", np.allclose(H, inversa / inversa[2, 2]))

# Aplicamos H a TODOS los puntos de la foto: ¿vuelve la cuadrícula regular?
rectificada = aplicar(H, foto)
print("\n¿Los 20 puntos vuelven a la cuadrícula?", np.allclose(rectificada, rect))
print("Error máximo (px):", np.abs(rectificada - rect).max().round(10))

# Cuatro puntos alineados del borde superior: x = 0, 200, 100, 400 (A, B, C, D)
A, B, C, D = 0, 2, 1, 4  # índices de la fila de arriba: x = 0, 200, 100, 400
en_cuadro = rect[[A, B, C, D]]
en_foto = foto[[A, B, C, D]]
print("\nRazón doble (A,B;C,D) en el cuadro:", round(razon_doble(en_cuadro), 6))
print("Razón doble (A,B;C,D) en la foto:  ", round(razon_doble(en_foto), 6))
print("Razón simple (A,B;C) en el cuadro: ", round(razon_simple(en_cuadro[:3]), 6), "(C es el punto medio)")
print("Razón simple (A,B;C) en la foto:   ", round(razon_simple(en_foto[:3]), 6))

# Dos paralelas del cuadro se cortan en la foto (punto de fuga): los lados verticales
# izquierdo (x=0) y derecho (x=400) como rectas homogéneas, y su cruz es su punto común
def recta(p, q):
    return np.cross(np.append(p, 1), np.append(q, 1))

izq = recta(esquinas_foto[0], esquinas_foto[3])
der = recta(esquinas_foto[1], esquinas_foto[2])
fuga = np.cross(izq, der)
print("\nLos lados verticales se cortan en la foto en el punto de fuga (píxeles):", (fuga[:2] / fuga[2]).round(1))

# Dibujo: la foto y la imagen enderezada
fig, ejes = plt.subplots(1, 2, figsize=(9, 4))
for ax, P, E, titulo in [(ejes[0], foto, esquinas_foto, "La foto"), (ejes[1], rectificada, esquinas_rect, "Enderezada")]:
    ax.plot(*np.vstack([E, E[:1]]).T, "k-")
    ax.plot(*P.T, "o", color="tab:blue")
    ax.set_title(titulo)
    ax.invert_yaxis()
    ax.set_aspect("equal")
plt.tight_layout()
plt.savefig("homografia.png", dpi=80)
print("\nGuardé homografia.png")
```

2. Córrelo:

```
# Windows
python homografia.py

# macOS y Linux
python3 homografia.py
```

En esta máquina, la salida fue:

```
Esquinas del cuadro en la foto (píxeles):
 [[120.     90.   ]
 [413.793  43.103]
 [414.179 216.418]
 [165.254 279.661]]

H que endereza la foto:
 [[   1.001   -0.239  -98.658]
 [   0.183    1.144 -124.832]
 [  -0.001   -0.001    1.   ]]
¿H es la inversa de la cámara (salvo un múltiplo)? True

¿Los 20 puntos vuelven a la cuadrícula? True
Error máximo (px): 0.0

Razón doble (A,B;C,D) en el cuadro: -0.5
Razón doble (A,B;C,D) en la foto:   -0.5
Razón simple (A,B;C) en el cuadro:  1.0 (C es el punto medio)
Razón simple (A,B;C) en la foto:    1.08

Los lados verticales se cortan en la foto en el punto de fuga (píxeles): [ 416.7 1333.3]

Guardé homografia.png
```

**Qué observar:** con solo las cuatro esquinas, el programa calcula una matriz que endereza la foto completa: los 20 puntos vuelven a la cuadrícula con error prácticamente cero, y esa matriz es la inversa de la de la cámara (salvo un múltiplo), como dice el teorema de unicidad. La razón doble de $A,B;C,D$ es $-0{,}5$ en el cuadro y en la foto, mientras que la razón simple pasa de $1$ (el punto medio) a $1{,}08$: en la foto el punto medio ya no está en el medio. Y los lados verticales, paralelos en el cuadro, se cortan en un punto de fuga (el producto vectorial de dos rectas homogéneas, en la última línea).

> **En la práctica.** **Homografías en pantallas, cámaras y mapas.** Un videojuego o un programa de CAD (diseño asistido por computador) dibuja el espacio con matrices de $4\times4$ en coordenadas homogéneas: la última coordenada hace de $z$ en esta sección, y la tarjeta gráfica divide entre ella en cada vértice, que es lo que produce la perspectiva. En visión por computador, enderezar un documento fotografiado, pegar fotos en un panorama, poner un gráfico de realidad aumentada sobre una pared o dibujar la línea virtual sobre una cancha en una transmisión deportiva es calcular una homografía a partir de cuatro (o más) puntos, y bibliotecas como OpenCV lo hacen en una línea. En cartografía, la **proyección gnomónica** (*gnomonic projection*) es proyectiva: lleva los círculos máximos de la Tierra a rectas, y por eso se usa para trazar rutas de navegación más cortas. En robótica, calibrar una cámara es hallar su homografía con respecto al piso.

## Clasificación afín de las cuádricas

Con las afines (que dejan fija la recta del infinito o, en el espacio, el **plano del infinito**, *plane at infinity*), la clasificación de las cuádricas es una lista, parecida a la de las cónicas del [Teorema 10.13](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-clasificacion-afin). La reducción es la del [capítulo 5](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html) en una dimensión más: se giran los ejes hasta diagonalizar la parte cuadrática (con la matriz simétrica de $3\times3$ del [capítulo 7](https://aaramirez.github.io/mate-geometria/07-cuadricas.html), cuya teoría está en [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/temario.html)), se estiran los ejes y se trasladan para completar cuadrados. Si la matriz es invertible, queda una cuádrica con centro; si tiene un valor propio $0$, un término lineal sobrevive y la superficie es un paraboloide o un cilindro.

**Teorema 11.13** (clasificación afín de las cuádricas no degeneradas). Toda cuádrica no degenerada con puntos reales es afínmente equivalente a exactamente una de las cinco de la tabla.

| Superficie | Forma afín canónica | Qué hace el plano del infinito | ¿Tiene centro? | ¿Tiene rectas? |
|---|---|---|---|---|
| Elipsoide | $x^2+y^2+z^2=1$ | no la toca | sí | no |
| Paraboloide elíptico | $z=x^2+y^2$ | es tangente (un punto) | no | no |
| Hiperboloide de dos hojas | $x^2+y^2-z^2=-1$ | la corta en una cónica | sí | no |
| Hiperboloide de una hoja | $x^2+y^2-z^2=1$ | la corta en una cónica | sí | sí, dos familias |
| Paraboloide hiperbólico | $z=x^2-y^2$ | es tangente (dos rectas) | no | sí, dos familias |

La columna del medio es la clave: se obtiene al homogeneizar con $w$ y poner $w=0$. Para $z=x^2+y^2$, $zw=x^2+y^2$ da $x^2+y^2=0$: un solo punto real, $[0:0:1:0]$. Para $z=x^2-y^2$ da $x=\pm y$: dos rectas. Para el hiperboloide, $x^2+y^2=z^2$: una cónica. Para el elipsoide, $x^2+y^2+z^2=0$: nada. Es la clasificación de las cónicas con una dimensión más: la elipse (0 puntos en el infinito), la parábola (1) y la hipérbola (2). Las demás clases (cono, cilindros elíptico, hiperbólico y parabólico, pares de planos, recta, punto, y tres vacías) son las degeneradas: en total hay 17 clases afines, 14 con puntos reales; las que tienen rectas ya se vieron en el [Teorema 7.16](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#c07-hiperboloide-reglado).

## Clasificación proyectiva de cónicas y cuádricas: una sola cónica no degenerada

Una cónica $Ax^2+Bxy+Cy^2+Dx+Ey+F=0$ se homogeniza multiplicando cada término por la potencia de $z$ que falta: $Ax^2+Bxy+Cy^2+Dxz+Eyz+Fz^2=0$, que se escribe $\vec x^{\mathsf T}M\vec x=0$ con la matriz simétrica $M$ de $3\times3$ del [capítulo 5](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html) (con $\Delta=\det M$). Si $H$ es una homografía y $\vec x=H\vec x'$, la cónica pasa a $\vec x'^{\mathsf T}(H^{\mathsf T}MH)\vec x'=0$, así que $M\mapsto H^{\mathsf T}MH$ y el criterio $\Delta\ne0$ no cambia.

**Teorema 11.14** (una sola cónica). Toda cónica no degenerada con puntos reales es proyectivamente equivalente a la circunferencia $x^2+y^2=z^2$.

La idea: diagonalizar $M$, estirar los ejes hasta que sus entradas sean $\pm1$ y ver cuáles signos son posibles.

**Demostración · [Teorema 11.14](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html#c11-una-conica).** $M$ es simétrica, así que (**teorema espectral**, *spectral theorem*) $M=QDQ^{\mathsf T}$ con $Q$ ortogonal y $D=\operatorname{diag}(d_1,d_2,d_3)$, y $d_i\ne0$ porque $\Delta\ne0$. Con $H=Q\operatorname{diag}(1/\sqrt{\lvert d_i\rvert})$, $H^{\mathsf T}MH=\operatorname{diag}(\pm1,\pm1,\pm1)$. Si los tres signos fueran iguales, la ecuación $\pm(x^2+y^2+z^2)=0$ solo la cumple el vector cero, y la cónica no tendría puntos. Así que hay dos signos de uno y uno del otro; multiplicando la ecuación por $-1$ si hace falta, son dos $+$ y un $-$, y una permutación de las coordenadas (que también es una homografía) deja el $-$ en $z$: queda $x^2+y^2-z^2=0$. $\blacksquare$

∎

**Ejemplo 11.15** (las tres cónicas de referencia). La elipse $\frac{x^2}{25}+\frac{y^2}{9}=z^2$ pasa a $X^2+Y^2=Z^2$ con $X=\frac x5$, $Y=\frac y3$, $Z=z$ (una afín). La hipérbola $\frac{x^2}{16}-\frac{y^2}{9}=z^2$ pasa a la misma con $X=z$, $Y=\frac y3$, $Z=\frac x4$ (intercambia $x$ y $z$: ya no es afín). La parábola $y^2=8xz$ se escribe $y^2+2q^2=2p^2$ con $p=x+z$, $q=x-z$, y con $X=y$, $Y=\sqrt2\,q$, $Z=\sqrt2\,p$ llega a $X^2+Y^2=Z^2$.

El mismo trabajo se puede ver con el cono: el cono $x^2+y^2=z^2$ del [capítulo 4](https://aaramirez.github.io/mate-geometria/04-conicas.html) tiene como secciones todas las cónicas, y cada una es la proyección de la circunferencia desde el vértice. La distinción entre elipse, parábola e hipérbola no es de la curva, sino de cómo está puesta respecto de la recta del infinito.

**Corolario 11.16** (la recta del infinito decide). Una cónica no degenerada es una elipse, una parábola o una hipérbola según tenga $0$, $1$ o $2$ puntos en la recta del infinito.

Se ve al poner $z=0$: queda $Ax^2+Bxy+Cy^2=0$, una forma cuadrática en $(x,y)$ con $0$, $1$ o $2$ direcciones reales según el signo de $B^2-4AC$. Es el [Teorema 5.12](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#c05-clasificacion) del capítulo 5, con las direcciones asintóticas de la [Observación 5.11](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#c05-direcciones) contadas ahora como puntos del infinito.

*Diagrama: **Una sola cónica.** Arriba, la misma circunferencia con una recta $\ell$ en tres posiciones: sin tocarla, tangente y cortándola. Abajo, lo que se ve al mandar $\ell$ al infinito: una elipse, una parábola y una hipérbola con sus asíntotas. La recta de guiones es el infinito de antes.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html#11-diagrama-7))

> **Laboratorio interactivo: Una cónica proyectiva: mueve la recta del infinito y mira cómo la misma curva aparece como elipse, parábola o hipérbola**
>
> A la izquierda, la elipse de referencia $x^2/25+y^2/9=1$ y una recta $\ell$ que arrastras. A la derecha, la misma elipse tras una transformación proyectiva que manda $\ell$ al infinito. Con $\ell$ sin tocar la elipse sale una elipse; tangente, una parábola; cortándola, una hipérbola, cuyas asíntotas son las imágenes de las tangentes en los dos puntos de corte.
>
> Arrastra el punto naranja de la recta ℓ (o usa los deslizadores). A la derecha se ve la misma elipse después de una transformación proyectiva que manda ℓ al infinito: la curva no cambió, cambió cuál es la «recta del infinito».
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html#11-lab-2

Con las cuádricas ocurre lo mismo, con una advertencia. Una cuádrica del **espacio proyectivo** (*projective space*) $\mathbb{RP}^3$ es $\vec x^{\mathsf T}Q\vec x=0$ con $Q$ simétrica de $4\times4$. La misma reducción da $\pm1$ en la diagonal, y ahora el invariante es cuántos signos hay de cada clase: la **signatura** (*signature*), que no cambia con ninguna homografía (**ley de inercia de Sylvester**, *Sylvester's law of inertia*, que se prueba en [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/temario.html)). Multiplicar la ecuación por $-1$ reduce $(1,3)$ a $(3,1)$ y $(0,4)$ a $(4,0)$. Con signatura $(4,0)$ no hay puntos reales, así que las no degeneradas con puntos son dos:

- **Signatura $(3,1)$**: $x^2+y^2+z^2=w^2$, la esfera.
- **Signatura $(2,2)$**: $x^2+y^2=z^2+w^2$.

**Teorema 11.17** (dos cuádricas proyectivas). Las cuádricas no degeneradas con puntos reales de $\mathbb{RP}^3$ son de dos clases: la de signatura $(3,1)$, que no contiene ninguna recta, y la de signatura $(2,2)$, que contiene dos familias de rectas.

**Demostración · [Teorema 11.17](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html#c11-dos-cuadricas).** Sin rectas en $(3,1)$: sea $x^2+y^2+z^2=w^2$ y supongamos que una recta está en ella, con $\vec u=(\vec u',u_4)$ y $\vec v=(\vec v',v_4)$ independientes. Como $\vec u$, $\vec v$ y $\vec u+\vec v$ están en la superficie, $\lvert\vec u'\rvert=\lvert u_4\rvert$, $\lvert\vec v'\rvert=\lvert v_4\rvert$ y, restando, $\vec u'\cdot\vec v'=u_4v_4$. Si $v_4=0$, entonces $\lvert\vec v'\rvert=0$ y $\vec v=\vec0$, que no es independiente de $\vec u$; así que $v_4\ne0$ y $\vec v'\ne\vec0$. Entonces $\lvert\vec u'\cdot\vec v'\rvert=\lvert u_4v_4\rvert=\lvert\vec u'\rvert\lvert\vec v'\rvert$ es una igualdad en Cauchy-Schwarz, así que $\vec u'$ y $\vec v'$ son paralelos, $\vec u'=k\vec v'$, y con $u_4v_4=k\lvert\vec v'\rvert^2=kv_4^2$ sale $u_4=kv_4$: $\vec u=k\vec v$, una contradicción.

Con rectas en $(2,2)$: $x^2-z^2=w^2-y^2$ se factoriza, $(x-z)(x+z)=(w-y)(w+y)$, y para cada $\lambda\ne0$ los planos $x-z=\lambda(w-y)$ y $\lambda(x+z)=w+y$ son distintos y se cortan en una recta, que está en la superficie porque al multiplicar las dos ecuaciones sale la factorización. Esa es una familia de rectas. Cambiando los papeles de $y$ y $w$ (es decir, $x-z=\lambda(w+y)$ y $\lambda(x+z)=w-y$) sale la otra, como en el [Teorema 7.16](https://aaramirez.github.io/mate-geometria/07-cuadricas.html#c07-hiperboloide-reglado). $\blacksquare$

∎

Con esto las cinco cuádricas afines se juntan en dos. El elipsoide, el paraboloide elíptico y el hiperboloide de dos hojas son la misma superficie vista con el plano del infinito en tres posiciones: sin tocarla, tangente, o cortándola en una cónica. El hiperboloide de una hoja y el paraboloide hiperbólico, que tienen rectas, son la otra: el plano la corta en una cónica o es tangente.

*Diagrama: **Cuádricas no degeneradas.** Arriba, la cuádrica; se divide por la signatura en la que no tiene rectas, $(3,1)$, y la que sí, $(2,2)$. Abajo, según cómo toque el plano del infinito (no la toca, es tangente o la corta en una cónica), se ve una de las cinco clases afines.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html#11-diagrama-8))

> **Laboratorio interactivo: Cuádricas en el espacio proyectivo: mueve el plano del infinito respecto de una cuádrica no degenerada y mira la misma superficie aparecer como elipsoide, paraboloide o hiperboloide**
>
> Elige la esfera o el hiperboloide de una hoja y mueve el plano $\pi$ con el deslizador. A la izquierda se ve la superficie y $\pi$; a la derecha, la misma superficie tras mandar $\pi$ al infinito, recortada a un cubo. La esfera pasa por elipsoide, paraboloide elíptico y hiperboloide de dos hojas; el hiperboloide de una hoja, por sí mismo y por el paraboloide hiperbólico.
>
> Mueve el plano π con el deslizador. A la derecha, π es el plano del infinito y se ve la misma superficie: lo que cambia es cuántos puntos de la superficie están «en el infinito». Arrastrar en un lugar vacío gira las dos vistas; la de la derecha se recorta a un cubo.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html#11-lab-4

El último diagrama junta todo el curso.

*Diagrama: **La jerarquía de Klein completa.** Es la [Definición 10.15](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-klein) con el grupo proyectivo al final. Cuatro grupos de menor a mayor, de las isometrías al grupo proyectivo. Cada columna dice qué conserva, cuándo dos triángulos son iguales, cuántas cónicas y cuántas cuádricas no degeneradas distingue. A mayor grupo, menos propiedades se conservan y menos figuras distintas quedan: con el grupo proyectivo, una sola cónica y dos cuádricas.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html#11-diagrama-9))

## Ejercicios

**Ejercicio 11.1** ★☆☆. Escribe en coordenadas homogéneas los puntos $(3,-2)$ y $(0,5)$, y el punto del infinito de la recta $y=2x+1$. ¿Son el mismo punto $[6:-4:2]$ y $[3:-2:1]$?

**Pista.** La dirección de $y=2x+1$ es $(1,2)$. Dos ternas son el mismo punto si una es múltiplo de la otra.

**Solución.** $(3,-2)=[3:-2:1]$, $(0,5)=[0:5:1]$ y el punto del infinito es $[1:2:0]$. Sí: $[6:-4:2]=2\,[3:-2:1]$ es el mismo punto.

**Ejercicio 11.2** ★☆☆. Usa el producto vectorial para hallar el punto donde se cortan las rectas paralelas $2x-y=1$ y $2x-y=5$.

**Pista.** Las rectas son $[2:-1:-1]$ y $[2:-1:-5]$.

**Solución.** $(2,-1,-1)\times(2,-1,-5)=(4,8,0)\sim[1:2:0]$, el punto del infinito de la dirección $(1,2)$, la de las dos rectas.

**Ejercicio 11.3** ★★☆. Sobre una recta, con $A=0$, $B=6$ y $C=2$ en abscisas, halla $D$ para que la cuaterna $A,B;C,D$ sea armónica.

**Pista.** Resuelve $\frac{(c-a)(d-b)}{(c-b)(d-a)}=-1$ con $a=0$, $b=6$, $c=2$.

**Solución.** $\frac{2(d-6)}{(-4)d}=-1$ da $2d-12=4d$, es decir $d=-6$. Comprobación: $\frac{2\cdot(-12)}{(-4)(-6)}=-1$.

**Ejercicio 11.4** ★★☆. La función $f(x)=\frac{x}{x+1}$ es la restricción de una homografía a una recta. Comprueba con $0,1,2,4$ que conserva la razón doble y no la razón simple.

**Pista.** $f$ lleva $0,1,2,4$ a $0,\tfrac12,\tfrac23,\tfrac45$.

**Solución.** Razón doble antes: $\frac{2\cdot3}{1\cdot4}=\tfrac32$; después: $\frac{\frac23\cdot\frac3{10}}{\frac16\cdot\frac45}=\tfrac32$. Razón simple de los tres primeros: antes $\frac{2-0}{1-2}=-2$, después $\frac{2/3}{1/2-2/3}=-4$.

**Ejercicio 11.5** ★★☆. Con la $H$ del [Ejemplo 11.8](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html#c11-ej-horizonte), halla las imágenes de $(2,1)$ y de $(-3,0)$, la imagen de la recta $y=2$ y los puntos que se mandan al infinito.

**Pista.** $(x,y)\mapsto\bigl(\frac x{y+1},\frac y{y+1}\bigr)$. Una imagen está en el infinito cuando $y+z=0$.

**Solución.** $(2,1)\mapsto(1,\tfrac12)$ y $(-3,0)\mapsto(-3,0)$. La recta $y=2$ va a $y'=\tfrac23$, horizontal. Los puntos $(x,-1)$ van al infinito, a $[x:-1:0]$: por ejemplo $(4,-1)\mapsto[4:-1:0]$.

**Ejercicio 11.6** ★★☆. Di cuántos puntos tiene cada cónica en la recta del infinito y de cuál se trata: (a) $x^2+xy+y^2=3$; (b) $x^2-2xy+y^2+x=0$; (c) $xy=1$.

**Pista.** Pon $z=0$ en la forma homogénea y mira $B^2-4AC$.

**Solución.** (a) $x^2+xy+y^2=0$ tiene $B^2-4AC=-3<0$: ninguno, elipse. (b) $(x-y)^2=0$: un punto, $[1:1:0]$, parábola. (c) $xy=0$: dos puntos, $[1:0:0]$ y $[0:1:0]$, hipérbola.

**Ejercicio 11.7** ★★☆. Para cada cuádrica da su tipo afín y su signatura proyectiva: (a) $4x^2+y^2+9z^2=36$; (b) $z=x^2-y^2$; (c) $x^2+y^2-z^2=-4$; (d) $z=x^2+y^2$.

**Pista.** Mira si hay término lineal y los signos de los cuadrados. Las que tienen rectas son de signatura $(2,2)$.

**Solución.** (a) elipsoide, $(3,1)$. (b) paraboloide hiperbólico, $(2,2)$. (c) hiperboloide de dos hojas, $(3,1)$. (d) paraboloide elíptico, $(3,1)$. Solo (b) tiene rectas.

**Ejercicio 11.8** ★★★. Demuestra que una homografía manda rectas en rectas: si $\vec l$ son los coeficientes de una recta, la imagen de la recta tiene coeficientes $H^{-\mathsf T}\vec l$.

**Pista.** Un punto $\vec x$ está en la recta cuando $\vec l^{\mathsf T}\vec x=0$. Escribe $\vec l^{\mathsf T}\vec x=\vec l^{\mathsf T}H^{-1}(H\vec x)$.

**Solución.** $\vec l^{\mathsf T}\vec x=\bigl(H^{-\mathsf T}\vec l\bigr)^{\mathsf T}(H\vec x)$, porque $\bigl(H^{-\mathsf T}\vec l\bigr)^{\mathsf T}=\vec l^{\mathsf T}H^{-1}$. Luego $\vec x$ está en la recta $\vec l$ si y solo si $H\vec x$ está en la recta $H^{-\mathsf T}\vec l$: las imágenes de los puntos de una recta son los puntos de otra recta.

## Con la IA

### Prompt para la IA: Revisar mi homografía

```
Te paso cuatro puntos de una foto y cuatro puntos de un rectángulo, y la matriz $H$ que obtuve. No me des la respuesta: dime si el planteo con coordenadas homogéneas es correcto, si dividí entre la tercera coordenada al final, y cómo compruebo que $H$ lleva las cuatro esquinas donde debe y que la razón doble de cuatro puntos alineados se conserva.
```

### Prompt para la IA: Cónicas y el infinito

```
Dame cinco ecuaciones de segundo grado en $x$ e $y$ y yo te digo, poniendo $z=0$ en la forma homogénea, cuántos puntos tiene cada cónica en la recta del infinito y si es elipse, parábola o hipérbola. Corrígeme con el discriminante $B^2-4AC$ y explícame por qué las tres son la misma curva proyectiva.
```

## La idea clave

En geometría proyectiva no hay paralelas: dos rectas siempre se cortan, y todas las cónicas no degeneradas con puntos reales son la misma. Se agrega al plano una recta de puntos del infinito, se escribe cada punto como $[x:y:z]$ y las transformaciones son matrices de $3\times3$ que quedan determinadas por cuatro puntos y sus imágenes. Lo que sobrevive a una foto es la colinealidad y la razón doble; elipse, parábola e hipérbola son una sola cónica vista con la recta del infinito en tres posiciones, y de las cinco cuádricas afines quedan dos.

## Pruébate

### Pruébate

- **¿Qué es un punto del infinito?**
  Respuesta: Una dirección: la clase de todas las rectas paralelas a una dada. Se escribe $[x:y:0]$.
- **¿Por qué $[2:4:2]$ y $[1:2:1]$ son el mismo punto?**
  Respuesta: Porque uno es el doble del otro (misma recta por el origen), y ambos son el punto $(1,2)$.
- **¿Cuántos puntos hacen falta para fijar una homografía y qué se pide de ellos?**
  Respuesta: Cuatro, sin tres alineados (y sus imágenes igual).
- **¿Qué conserva una homografía que una afín también conserva?**
  Respuesta: La colinealidad y la razón doble (la razón simple y el paralelismo ya no se conservan).
- **¿Cuál es la razón doble de $0,1,2,4$ en ese orden?**
  Respuesta: $\frac{(2-0)(4-1)}{(2-1)(4-0)}=\tfrac32$.
- **¿Cómo decide la recta del infinito si una cónica es parábola?**
  Respuesta: Si la toca en exactamente un punto (tangente); con dos es hipérbola y con ninguno, elipse.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de Desargues y por qué es un teorema del plano proyectivo?
   Pista: busca «Desargues theorem projective».
2. ¿Qué es el plano de Fano, un plano proyectivo con solo 7 puntos?
   Pista: busca «Fano plane».
3. ¿Cómo calcula una cámara o un celular la homografía cuando hay más de cuatro puntos, algunos mal medidos?
   Pista: busca «homography RANSAC».
4. ¿Qué es la geometría elíptica y qué tiene que ver con la esfera con antípodas identificados?
   Pista: busca «elliptic geometry projective plane».
5. ¿Qué dice el teorema de Pappus y por qué es un teorema proyectivo?
   Pista: busca «Pappus hexagon theorem».

## Para saber más

### Para saber más

- [Projective plane](https://en.wikipedia.org/wiki/Projective_plane) · el plano proyectivo, con sus modelos y propiedades, en inglés
- [Cross-ratio](https://en.wikipedia.org/wiki/Cross-ratio) · la razón doble y sus usos, en inglés
- [Homography](https://en.wikipedia.org/wiki/Homography) · las transformaciones proyectivas y su matriz, en inglés
- [Homogeneous coordinates](https://en.wikipedia.org/wiki/Homogeneous_coordinates) · cómo representar puntos del infinito y la perspectiva con una coordenada más, en inglés
- [Direct linear transformation](https://en.wikipedia.org/wiki/Direct_linear_transformation) · el método para calcular una homografía a partir de puntos, en inglés
- [Erlangen program](https://en.wikipedia.org/wiki/Erlangen_program) · la idea de Klein que ordena todo el curso, en inglés
