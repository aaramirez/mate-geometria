---
titulo: "La ecuación general de segundo grado"
curso: "Geometría"
posicion: "Capítulo 05 de 11"
url: https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La ecuación general de segundo grado

*Una elipse dibujada a mano sobre una hoja, un poco corrida y un poco torcida, tiene una ecuación con seis coeficientes que parecen no decir nada. Pero esos seis números esconden dos cosas: dónde está el centro y cuánto se inclinó. Si pones el origen en el centro y giras los ejes hasta alinearlos con la figura, la ecuación se limpia y la cónica se deja leer. Este capítulo enseña a limpiar cualquier ecuación de segundo grado, y a decidir con dos números, que no cambian aunque cambies de ejes, qué figura es.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Traslación de ejes: completar cuadrados

Imagina que dibujas una elipse en una hoja cuadriculada y, al escribir su ecuación, pones el origen en la esquina de la hoja. La ecuación sale fea, con términos en $x$ y en $y$. Si pones el origen en el centro de la elipse, la misma figura tiene la ecuación limpia del [capítulo 4](https://aaramirez.github.io/mate-geometria/04-conicas.html). La figura no cambió: cambió el lugar desde donde la medimos.

**Definición 5.1** (traslación de ejes). Una **traslación de ejes** (*translation of axes*) lleva el origen al punto $(h,k)$ sin girar los ejes. Un punto de coordenadas $(x,y)$ tiene entonces coordenadas nuevas $(\bar x,\bar y)$ con

$$
x=\bar x+h,\qquad y=\bar y+k.\tag{5.1}
$$

Ejemplo: con el origen nuevo en $(2,-1)$, el punto $(5,3)$ tiene coordenadas nuevas $(3,4)$. Contraejemplo: si además se giran los ejes, ya no es una traslación pura, y las fórmulas cambian (ocurre en la sección siguiente).

El truco para hallar el centro es **completar cuadrados** (*completing the square*): sumar y restar lo que falta para que $x^2+2ax$ sea $(x+a)^2-a^2$. Con la elipse $4x^2+9y^2-16x+18y-11=0$:

$$
4(x^2-4x)+9(y^2+2y)=11\;\Rightarrow\;4(x-2)^2-16+9(y+1)^2-9=11\;\Rightarrow\;\frac{(x-2)^2}{9}+\frac{(y+1)^2}{4}=1.
$$

Con $\bar x=x-2$ y $\bar y=y+1$ es la elipse canónica de semiejes $3$ y $2$, con centro en $(2,-1)$. La parábola $y^2-6y-8x+25=0$ da $(y-3)^2=8(x-2)$: la de $y^2=8x$ con vértice en $(2,3)$. Aquí solo se completa un cuadrado, porque $x$ aparece solo en el término lineal.

*Diagrama: **Trasladar los ejes.** A la izquierda, la elipse $4x^2+9y^2-16x+18y-11=0$ con los ejes de siempre (gris) y los ejes nuevos (azul) con origen en el centro $(2,-1)$; la flecha naranja es la traslación. A la derecha, las tres líneas de la cuenta: agrupar, completar cuadrados y dividir. Los ejes nuevos son paralelos a los viejos.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#05-diagrama-1))

¿Qué le hace una traslación a los seis coeficientes? Poner $x=\bar x+h$ y $y=\bar y+k$ en $f(x,y)=Ax^2+Bxy+Cy^2+Dx+Ey+F$ y desarrollar da la respuesta.

**Proposición 5.2** (qué cambia al trasladar). Tras trasladar el origen a $(h,k)$, los coeficientes de segundo grado $A,B,C$ **no cambian**, y los demás pasan a

$$
\bar D=2Ah+Bk+D,\qquad \bar E=Bh+2Ck+E,\qquad \bar F=f(h,k).\tag{5.2}
$$

Si $B^2-4AC\ne0$ hay un único $(h,k)$ con $\bar D=\bar E=0$: el **centro** de la cónica.

**Demostración · [Proposición 5.2](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#c05-efecto-traslacion).** En $A(\bar x+h)^2+B(\bar x+h)(\bar y+k)+C(\bar y+k)^2+D(\bar x+h)+E(\bar y+k)+F$, los términos cuadráticos en $\bar x,\bar y$ son los mismos de antes. El coeficiente de $\bar x$ es $2Ah+Bk+D$, el de $\bar y$ es $Bh+2Ck+E$, y el término sin variables es $f(h,k)$. Pedir que los dos primeros valgan cero es el sistema $2Ah+Bk=-D$, $Bh+2Ck=-E$, cuyo determinante es $4AC-B^2$: tiene solución única exactamente cuando $B^2-4AC\ne0$. $\blacksquare$

∎

Con la ecuación $5x^2+4xy+2y^2-14x-8y+5=0$ el sistema es $10h+4k=14$, $4h+4k=8$, con solución $(h,k)=(1,1)$ y $\bar F=f(1,1)=-6$. En el centro la ecuación queda $5\bar x^2+4\bar x\bar y+2\bar y^2=6$: la traslación se llevó los términos lineales, pero el término $\bar x\bar y$ sigue ahí. Ese es el trabajo de la rotación. La parábola $y^2=8x$ muestra qué pasa si $B^2-4AC=0$: el sistema queda $0=8$ y no hay centro.

> **Laboratorio interactivo: Completar cuadrados paso a paso: escribe una ecuación sin término xy y mira cómo se traslada el origen al centro de la cónica, línea por línea**
>
> Escribe los coeficientes $A$, $C$, $D$, $E$, $F$ de una ecuación sin término $xy$ (o elige un ejemplo). La lista muestra cada línea de la cuenta, con el paso resaltado. Con el deslizador «Traslada el origen» mueves los ejes nuevos desde $(0,0)$ hasta el centro (o el vértice) y ves cómo $\bar D$ y $\bar E$ se anulan.
>
> La ecuación no tiene término xy. «Paso siguiente» recorre la cuenta línea por línea; el deslizador mueve el origen nuevo y la lectura muestra cómo D̄ y Ē se anulan al llegar al centro (al vértice, en la parábola).
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#05-lab-3

## Rotación de ejes: eliminar el término xy

El término $xy$ es la marca de que la cónica está inclinada respecto a los ejes. La cura es girar la cabeza hasta que la figura quede derecha, es decir, girar los ejes.

**Definición 5.3** (rotación de ejes). Una **rotación de ejes** (*rotation of axes*) de ángulo $\theta$ gira los dos ejes alrededor del origen en sentido antihorario. Las coordenadas viejas y nuevas $(x',y')$ se relacionan con la matriz $R_\theta$ del [capítulo 8](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html):

$$
\begin{pmatrix}x\\y\end{pmatrix}=\begin{pmatrix}\cos\theta&-\operatorname{sen}\theta\\ \operatorname{sen}\theta&\cos\theta\end{pmatrix}\begin{pmatrix}x'\\y'\end{pmatrix},\quad\text{es decir,}\quad
\begin{aligned}x&=x'\cos\theta-y'\operatorname{sen}\theta,\\ y&=x'\operatorname{sen}\theta+y'\cos\theta.\end{aligned}\tag{5.3}
$$

Ejemplo: con $\theta=90^\circ$, $x=-y'$ y $y=x'$; el punto $(0,1)$ tiene coordenadas nuevas $(1,0)$, porque el eje $x'$ cayó sobre el $y$. Girar los ejes $\theta$ equivale a girar la figura $-\theta$ y dejar los ejes quietos.

*Diagrama: **Girar los ejes.** Los ejes $x,y$ (gris) y los ejes girados $x',y'$ (azul) un ángulo $\theta$. Un mismo punto $P$ tiene coordenadas $(x',y')$ en los nuevos: los dos catetos de colores sumados dan $x=x'\cos\theta-y'\operatorname{sen}\theta$ y $y=x'\operatorname{sen}\theta+y'\cos\theta$. Se leen en los triángulos rectángulos de hipotenusa $x'$ (naranja) y $y'$ (verde).* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#05-diagrama-2))

Sustituir en $Ax^2+Bxy+Cy^2$ y agrupar da los coeficientes nuevos. Con $\operatorname{sen}$ y $\cos$ de $\theta$ y de $2\theta$:

**Teorema 5.4** (eliminar el término xy). Al girar los ejes un ángulo $\theta$, los coeficientes de segundo grado pasan a

$$
\begin{aligned}
A'&=A\cos^2\theta+B\cos\theta\operatorname{sen}\theta+C\operatorname{sen}^2\theta,\\
B'&=B\cos2\theta-(A-C)\operatorname{sen}2\theta,\\
C'&=A\operatorname{sen}^2\theta-B\cos\theta\operatorname{sen}\theta+C\cos^2\theta.
\end{aligned}\tag{5.4}
$$

**Siempre existe un ángulo $\theta$ que anula $B'$.** Si $B=0$ basta $\theta=0$; si $B\ne0$ sirve cualquier $\theta$ con

$$
\cot2\theta=\frac{A-C}{B}.\tag{5.5}
$$

La idea de la demostración: $B'$ es una sinusoide en $\theta$, y toda sinusoide centrada en cero pasa por cero.

**Demostración · [Teorema 5.4](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#c05-rotacion-teo).** En $x=x'\cos\theta-y'\operatorname{sen}\theta$, $y=x'\operatorname{sen}\theta+y'\cos\theta$, el término en $x'^2$ de $Ax^2+Bxy+Cy^2$ sale de $A\cos^2\theta+B\cos\theta\operatorname{sen}\theta+C\operatorname{sen}^2\theta$, y el término en $y'^2$ de $A\operatorname{sen}^2\theta-B\cos\theta\operatorname{sen}\theta+C\cos^2\theta$. El término en $x'y'$ es $-2A\cos\theta\operatorname{sen}\theta+B(\cos^2\theta-\operatorname{sen}^2\theta)+2C\cos\theta\operatorname{sen}\theta$, que con las fórmulas del ángulo doble ([capítulo 9 de Funciones](https://aaramirez.github.io/mate-funciones/09-trigonometricas.html)) es $B'=B\cos2\theta-(A-C)\operatorname{sen}2\theta$. Si $B\ne0$, la igualdad $B'=0$ equivale a $\cos2\theta/\operatorname{sen}2\theta=(A-C)/B$. La cotangente toma **todos** los valores reales en $(0,\pi)$ (es biyectiva allí), así que hay un $2\theta\in(0,\pi)$ que la cumple, y $\theta\in(0,\pi/2)$. $\blacksquare$

∎

*Diagrama: **$B'$ como función del ángulo.** Para $5x^2+4xy+2y^2$, $B'(\theta)=4\cos2\theta-3\operatorname{sen}2\theta=5\cos(2\theta+36{,}87^\circ)$: una sinusoide de amplitud $\sqrt{4^2+3^2}=5$ y periodo $180^\circ$. Cruza el cero en $\theta=26{,}57^\circ$ (el ángulo del teorema) y en $116{,}57^\circ$, que es el mismo giro más un cuarto de vuelta: los ejes intercambian sus papeles.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#05-diagrama-3))

Por eso el ángulo no es único: si $\theta$ sirve, también $\theta+90^\circ$. Se elige el que cae en $(0,90^\circ)$, o el que deja la cónica como se prefiere. Caso especial: si $A=C$, $\cot2\theta=0$ y $\theta=45^\circ$.

**Ejemplo 5.5** (5x² + 4xy + 2y² − 6 = 0). Aquí $A=5$, $B=4$, $C=2$ y $\cot2\theta=\tfrac34$, así que $\cos2\theta=\tfrac35$ y $\cos^2\theta=\tfrac{1+3/5}2=\tfrac45$, $\operatorname{sen}^2\theta=\tfrac15$, $\tan\theta=\tfrac12$ y $\theta\approx26{,}57^\circ$. Con $\cos\theta=\tfrac2{\sqrt5}$ y $\operatorname{sen}\theta=\tfrac1{\sqrt5}$: $A'=5\cdot\tfrac45+4\cdot\tfrac25+2\cdot\tfrac15=6$, $C'=5\cdot\tfrac15-4\cdot\tfrac25+2\cdot\tfrac45=1$ y $B'=0$. La ecuación es $6x'^2+y'^2=6$, o $\dfrac{x'^2}{1}+\dfrac{y'^2}{6}=1$: una elipse de semiejes $1$ (sobre $x'$) y $\sqrt6\approx2{,}45$ (sobre $y'$), con su eje largo (el $y'$) en la dirección $(-1,2)$, a $26{,}57^\circ$ de la vertical hacia la izquierda; el eje corto $x'$ forma $26{,}57^\circ$ con el eje $x$.

*Diagrama: **Antes y después del giro.** A la izquierda, la elipse $5x^2+4xy+2y^2=6$ en los ejes de siempre: torcida, con el término $xy$. A la derecha, los mismos puntos vistos desde los ejes girados $26{,}57^\circ$ (azul): $6x'^2+y'^2=6$, una elipse derecha, de semiejes $1$ y $\sqrt6$. Es la misma figura; cambió el lugar de la mirada.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#05-diagrama-4))

> **Laboratorio interactivo: Rota los ejes con un deslizador hasta que desaparezca el término xy**
>
> La cónica $Ax^2+Bxy+Cy^2=F$ queda fija y tú giras los ejes nuevos con el deslizador de $\theta$. Al lado se dibuja $B'(\theta)$ con un punto que marca el ángulo actual; mira cómo la lectura del término $x'y'$ llega a cero justo en el ángulo de $\cot2\theta=(A-C)/B$. Un botón te lleva a ese ángulo, y mover $A$, $B$, $C$ o $F$ cambia la cónica.
>
> Arrastra el punto naranja (en el eje x′) para girar los ejes, o usa el deslizador. A la derecha, el coeficiente B′ del término x′y′ según el ángulo: se anula en los puntos verdes.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#05-lab-2

Una cónica con centro, tras trasladar y rotar, se escribe $\lambda_1X^2+\lambda_2Y^2+F_0=0$. Falta explicar de dónde salen $\lambda_1$ y $\lambda_2$ sin hacer el giro a ciegas.

## La matriz simétrica y sus ejes principales

Los términos de segundo grado caben en una matriz. Si el coeficiente de $xy$ se reparte en dos mitades iguales, la matriz es simétrica:

**Definición 5.6** (forma cuadrática y su matriz). La **forma cuadrática** (*quadratic form*) de $Ax^2+Bxy+Cy^2+Dx+Ey+F=0$ es $Q(x,y)=Ax^2+Bxy+Cy^2$. Se escribe con la matriz simétrica $M$:

$$
Q(x,y)=\begin{pmatrix}x&y\end{pmatrix}\underbrace{\begin{pmatrix}A&B/2\\B/2&C\end{pmatrix}}_{M}\begin{pmatrix}x\\y\end{pmatrix}.\tag{5.6}
$$

Ejemplo: para $5x^2+4xy+2y^2$, $M=\begin{pmatrix}5&2\\2&2\end{pmatrix}$. Contraejemplo: con $\begin{pmatrix}5&4\\0&2\end{pmatrix}$ el producto da la misma $Q$, pero esa matriz no es simétrica, y se pierde lo que sigue. Al girar los ejes, $\vec x=R_\theta\vec x'$ y la forma queda $\vec x'^{\,T}(R_\theta^TMR_\theta)\vec x'$, así que **la matriz nueva es $M'=R_\theta^TMR_\theta$**, con entradas $A'$, $B'/2$, $C'$. Girar ejes y calcular $R^TMR$ son lo mismo, y queremos un $R$ que deje $M'$ diagonal.

**Definición 5.7** (valores propios y ejes principales). Un **valor propio** (*eigenvalue*) de $M$ es un número $\lambda$ para el que existe un vector $\vec v\ne\vec 0$ con $M\vec v=\lambda\vec v$: la matriz solo estira a $\vec v$, sin torcerlo. Ese $\vec v$ es un **vector propio** (*eigenvector*). Las rectas por el origen con la dirección de los vectores propios de $M$ son los **ejes principales** (*principal axes*) de la forma cuadrática.

Para hallarlos: $M\vec v=\lambda\vec v$ tiene solución $\vec v\ne\vec0$ exactamente cuando $\det(M-\lambda I)=0$. Ese determinante es el **polinomio característico** (*characteristic polynomial*):

$$
\det\begin{pmatrix}A-\lambda&B/2\\B/2&C-\lambda\end{pmatrix}=\lambda^2-(A+C)\lambda+\Big(AC-\frac{B^2}4\Big)=0.\tag{5.7}
$$

**Proposición 5.8** (los ejes principales existen y son perpendiculares). Los valores propios de $M$ son reales y valen

$$
\lambda_{1,2}=\frac{(A+C)\pm\sqrt{(A-C)^2+B^2}}2.\tag{5.8}
$$

Si $\lambda_1\ne\lambda_2$, sus vectores propios son perpendiculares. Si $\vec e_1',\vec e_2'$ son los vectores propios unitarios, en los ejes que forman la forma es $Q=\lambda_1x'^2+\lambda_2y'^2$.

**Demostración · [Proposición 5.8](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#c05-propios-prop).** La fórmula es la de la ecuación de segundo grado aplicada a $\lambda^2-(A+C)\lambda+(AC-B^2/4)$, cuyo discriminante es $(A+C)^2-4AC+B^2=(A-C)^2+B^2\ge0$: las raíces son reales. Si $M\vec v_1=\lambda_1\vec v_1$ y $M\vec v_2=\lambda_2\vec v_2$, como $M$ es simétrica, $\vec v_1\cdot(M\vec v_2)=(M\vec v_1)\cdot\vec v_2$, o sea $\lambda_2\,\vec v_1\cdot\vec v_2=\lambda_1\,\vec v_1\cdot\vec v_2$. Entonces $(\lambda_1-\lambda_2)\,\vec v_1\cdot\vec v_2=0$ y el producto escalar ([Definición 3.10](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#c03-escalar)) es cero. En la base ortonormal de vectores propios, $M'=\operatorname{diag}(\lambda_1,\lambda_2)$. $\blacksquare$

∎

Con el ejemplo: $\lambda^2-7\lambda+6=0$ da $\lambda=6$ y $\lambda=1$. Para $\lambda=6$, $(M-6I)\vec v=0$ es $-v_1+2v_2=0$: $\vec v=(2,1)$, que forma $\arctan\tfrac12=26{,}57^\circ$ con el eje $x$: el mismo ángulo de antes. Para $\lambda=1$, $\vec v=(-1,2)$. Los coeficientes $6$ y $1$ de la forma reducida **son los valores propios**: son «los coeficientes en los ejes principales». La cuenta del seno y el coseno era la misma que esta, por otro camino: el ángulo de la cotangente es el de los vectores propios. Además, el semieje en la dirección de $\lambda_i$ vale $\sqrt{-F_0/\lambda_i}$: $\sqrt{6/6}=1$ y $\sqrt{6/1}=\sqrt6$. El eje corto está en la dirección del valor propio grande.

*Diagrama: **De la ecuación a la forma reducida, con números.** Cinco cajas en cadena para $5x^2+4xy+2y^2-6=0$: la matriz $M$; su polinomio característico $\lambda^2-7\lambda+6$; los valores propios $6$ y $1$; los vectores propios $(2,1)$ y $(-1,2)$, que fijan los ejes; y la ecuación reducida $6x'^2+y'^2=6$. Abajo, el atajo trigonométrico que da el mismo ángulo con $\cot2\theta=3/4$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#05-diagrama-5))

Este curso se queda con matrices de $2\times2$. Que toda matriz simétrica, de cualquier tamaño, se diagonalice con una base ortonormal es el teorema espectral (*spectral theorem*), y está en [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/temario.html); su espacio $3\times3$ aparece al clasificar cuádricas en el [capítulo 7](https://aaramirez.github.io/mate-geometria/07-cuadricas.html).

### Práctica (en la terminal): Reducir una cónica con SymPy

Vas a reescribir $5x^2+4xy+2y^2-6=0$ en los ejes girados, con el ángulo de la cotangente, y a comparar sus coeficientes con los valores propios. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `geometria`: si ya hiciste la práctica del capítulo 3, entra a la carpeta y activa el entorno; si no, créala.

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

1. Guarda este programa como `segundo_grado.py` dentro de `geometria`.

```
"""Reduce una cónica Ax^2 + Bxy + Cy^2 + Dx + Ey + F = 0 con SymPy.

Uso: python segundo_grado.py
"""
from sympy import (Matrix, Rational, acot, cos, expand, nsimplify, pi,
                   simplify, sin, symbols, tan)

x, y, xp, yp = symbols("x y xp yp", real=True)

# 1. La ecuación del ejemplo y su matriz simétrica
A, B, C, D, E, F = 5, 4, 2, 0, 0, -6
ecuacion = A*x**2 + B*x*y + C*y**2 + D*x + E*y + F
M = Matrix([[A, Rational(B, 2)], [Rational(B, 2), C]])
print("M =", M.tolist())
print("A + C =", A + C, "  B^2 - 4AC =", B**2 - 4*A*C, "  det M =", M.det())

# 2. El ángulo de rotación: cot(2 theta) = (A - C) / B
theta = acot(Rational(A - C, B)) / 2
print("theta =", simplify(theta), "rad =", round(float(theta*180/pi), 4), "grados")
print("tan(theta) =", nsimplify(simplify(tan(theta))))

# 3. Los ejes nuevos: x = x' cos t - y' sen t,  y = x' sen t + y' cos t
nueva = expand(ecuacion.subs({x: xp*cos(theta) - yp*sin(theta),
                              y: xp*sin(theta) + yp*cos(theta)}))
nueva = simplify(nueva)
print("ecuación nueva:", nueva)

# 4. Los valores propios de M son los coeficientes de la forma reducida
for valor, mult, vecs in M.eigenvects():
    print("valor propio", valor, "con vector propio", [list(v) for v in vecs])
print("polinomio característico:", M.charpoly().as_expr())

# 5. Comprobación: determinante 3x3 de la cónica del ejemplo
N = Matrix([[A, Rational(B, 2), Rational(D, 2)],
            [Rational(B, 2), C, Rational(E, 2)],
            [Rational(D, 2), Rational(E, 2), F]])
print("Delta =", N.det(), " (= 6*1*(-6), producto de los coeficientes reducidos)")
```

2. Córrelo:

```
# Windows
python segundo_grado.py

# macOS y Linux
python3 segundo_grado.py
```

En esta máquina, la salida fue:

```
M = [[5, 2], [2, 2]]
A + C = 7   B^2 - 4AC = -24   det M = 6
theta = acot(3/4)/2 rad = 26.5651 grados
tan(theta) = 1/2
ecuación nueva: 6*xp**2 + yp**2 - 6
valor propio 1 con vector propio [[-1/2, 1]]
valor propio 6 con vector propio [[2, 1]]
polinomio característico: lambda**2 - 7*lambda + 6
Delta = -36  (= 6*1*(-6), producto de los coeficientes reducidos)
```

3. Para ver la curva y los ejes, dibuja en [GeoGebra](https://www.geogebra.org/calculator) la ecuación `5x^2 + 4x y + 2y^2 = 6` y después `6x^2 + y^2 = 6`.

**Qué observar:** SymPy encuentra $\theta=\tfrac12\operatorname{arccot}\tfrac34\approx26{,}57^\circ$ con $\tan\theta=\tfrac12$ y la ecuación nueva es exactamente $6x'^2+y'^2-6=0$, sin término $x'y'$. Los coeficientes $6$ y $1$ son los valores propios de $M$ (las raíces de $\lambda^2-7\lambda+6$), y el vector propio de $6$ es $(2,1)$, que forma con el eje $x$ el mismo ángulo $\theta$. En GeoGebra, la segunda ecuación es la primera girada, y se ve que el eje largo de la primera sigue la dirección $(-1,2)$.

## Los invariantes y el discriminante B² − 4AC

Dos personas miden la misma elipse con ejes distintos y obtienen ecuaciones de aspecto muy diferente. ¿Cómo saber, sin dibujar, que hablan de la misma figura? Buscando lo que sus ecuaciones tienen en común: lo que no cambia al cambiar de ejes.

**Definición 5.9** (invariante). Una expresión en los coeficientes $A,B,C,D,E,F$ es un **invariante** (*invariant*) si vale lo mismo en la ecuación original y en la que resulta de cualquier traslación y rotación de ejes (con la ecuación sin reescalar).

Ejemplo: el coeficiente $F$ no es invariante: pasa de $5$ a $-6$ al trasladar el origen al centro de $5x^2+4xy+2y^2-14x-8y+5=0$. Tampoco lo son $A$, $B$ ni $C$, porque la rotación los mezcla. Pero hay tres expresiones que sí lo son.

**Teorema 5.10** (los tres invariantes). Al trasladar y rotar los ejes no cambian

$$
A+C,\qquad B^2-4AC,\qquad \Delta=\det\begin{pmatrix}A&B/2&D/2\\B/2&C&E/2\\D/2&E/2&F\end{pmatrix}.\tag{5.9}
$$

La idea de la demostración: una traslación no toca $M$; una rotación la cambia por $R^TMR$, que tiene la misma traza (*trace*, la suma de la diagonal) y el mismo determinante. Para $\Delta$ hay que agregar una fila y una columna que anotan las coordenadas como $(x,y,1)$.

**Demostración · [Teorema 5.10](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#c05-invariantes).** Con la traslación, $A,B,C$ no cambian ([Proposición 5.2](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#c05-efecto-traslacion)); así que tampoco $A+C$ ni $B^2-4AC$. Con la rotación, $M'=R^TMR$ con $\det R=1$. Entonces $\det M'=\det R^T\det M\det R=\det M$, y como $B^2-4AC=-4\det M$, el discriminante no cambia. La traza cumple $\operatorname{tr}(XY)=\operatorname{tr}(YX)$ (las dos son $\sum x_{ij}y_{ji}$), luego $\operatorname{tr}M'=\operatorname{tr}(MRR^T)=\operatorname{tr}M$, o sea $A'+C'=A+C$. Para $\Delta$: con $X=(x,y,1)^T$ se tiene $f(x,y)=X^TNX$, donde $N$ es la matriz $3\times3$ del enunciado. Una traslación y una rotación juntas son $X=TX'$ con

$$
T=\begin{pmatrix}\cos\theta&-\operatorname{sen}\theta&p\\ \operatorname{sen}\theta&\cos\theta&q\\0&0&1\end{pmatrix},\qquad\det T=1,
$$

así que la ecuación nueva tiene matriz $N'=T^TNT$ y $\Delta'=\det T^T\,\Delta\,\det T=\Delta$. $\blacksquare$

∎

Dos de ellos tienen nombre propio. A $\delta=B^2-4AC$ se le llama **discriminante** (*discriminant*) de la ecuación, y se parece al de $ax^2+bx+c$ por una razón que se ve enseguida. El tercero, $\Delta$, es el que detecta los casos degenerados.

*Diagrama: **Qué cambia y qué se queda quieto.** Una fila por cantidad ($A$, $B$, $C$, $D$, $E$, $F$, $A+C$, $B^2-4AC$, $\Delta$) y dos columnas: al trasladar y al girar los ejes. «cambia» o «igual» según el caso. Abajo, los valores de la elipse $5x^2+4xy+2y^2-14x-8y+5=0$ antes y después de llevarla a $6x'^2+y'^2-6=0$: $A+C=7$ y $B^2-4AC=-24$ en las dos, y $\Delta=-36$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#05-diagrama-6))

Con la elipse del ejemplo, antes: $A+C=7$, $\delta=16-40=-24$, $\Delta=-36$. Después de llevar el centro al origen y girar $26{,}57^\circ$ queda $6x'^2+y'^2-6=0$, con $A'+C'=7$, $\delta'=0-24=-24$ y $\Delta'=6\cdot1\cdot(-6)=-36$. Los tres coinciden. En general, en la forma reducida $\lambda_1X^2+\lambda_2Y^2+F_0=0$ se tiene $\Delta=\lambda_1\lambda_2F_0$ y $\delta=-4\lambda_1\lambda_2$.

¿Por qué el signo de $\delta$ separa las cónicas? Por una razón geométrica. Pensemos en las direcciones por las que la curva puede escaparse al infinito. Un punto $r(\cos t,\operatorname{sen}t)$ con $r$ enorme cumple $f=0$ solo si $Q(\cos t,\operatorname{sen}t)\approx0$, porque los términos de segundo grado dominan. Esas direcciones son las **direcciones asintóticas** (*asymptotic directions*). Dividiendo $Q=0$ entre $\cos^2t$, con $m=\tan t$, queda $A+Bm+Cm^2=0$, cuyo discriminante es $B^2-4AC$ (si $C=0$, la dirección vertical $(0,1)$ también cumple $Q=0$ y cuenta aparte).

**Observación 5.11** (el discriminante cuenta direcciones asintóticas). Hay $0$, $1$ o $2$ direcciones asintóticas según $B^2-4AC$ sea negativo, cero o positivo. Una elipse no tiene ninguna: es una curva acotada y cualquier dirección se acaba. La parábola tiene una, la de su eje. La hipérbola tiene dos, las de sus asíntotas.

*Diagrama: **Direcciones asintóticas.** Tres paneles: una elipse con $B^2-4AC<0$, sin dirección de escape; una parábola con $B^2-4AC=0$, con una (la del eje, en rosa); una hipérbola con $B^2-4AC>0$, con dos (las de sus asíntotas, en rosa). Es el discriminante $B^2-4AC$ contando las direcciones por las que la curva se va al infinito.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#05-diagrama-7))

Es el mismo criterio del discriminante de $ax^2+bx+c$ (dos raíces, una o ninguna), con el signo cambiado: en la elipse, cero direcciones. En el [capítulo 11](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html) esto se ve de otra forma: la elipse no toca la recta del infinito, la parábola la toca en un punto y la hipérbola en dos.

> **Laboratorio interactivo: Los invariantes: rota y traslada una cónica y mira los coeficientes cambiar mientras A + C y B² − 4AC se quedan quietos**
>
> Elige una cónica, y mueve el origen nuevo y el ángulo de los ejes nuevos con los deslizadores (o arrastra el origen azul). La tabla muestra los seis coeficientes originales y los nuevos, y debajo $A+C$, $B^2-4AC$ y $\Delta$ en las dos ecuaciones. Los tres coinciden siempre, y el botón «Ejes principales» lleva el sistema al centro (al vértice, en la parábola) y gira los ejes hasta que $B'=0$; en las cónicas con centro quedan también $D'=E'=0$, y en la parábola $F'=0$ y un solo término lineal.
>
> Arrastra el punto naranja (el origen nuevo) o usa los deslizadores. En la tabla, los seis coeficientes cambian; las tres filas azules no.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#05-lab-5

## La clasificación: elipses, parábolas, hipérbolas y los casos degenerados

Con una rotación y una traslación llegamos a una de tres formas. Si $B^2-4AC\ne0$, la rotación deja $A'x'^2+C'y'^2+D'x'+E'y'+F=0$ con $A'C'\ne0$, y completar los dos cuadrados lleva a $\lambda_1X^2+\lambda_2Y^2+F_0=0$. Si $B^2-4AC=0$, uno de los dos queda en cero y se completa el cuadrado del otro: sale $\lambda X^2+D'X+E'Y+F'=0$ con $\lambda\ne0$, y completando el cuadrado en $X$ queda $\lambda X^2+E'Y+F''=0$. Si $E'\ne0$ es una parábola; si $E'=0$ queda $\lambda X^2+D'X+F'=0$, que ya no depende de $Y$ y da rectas paralelas, una recta doble o el vacío. De ahí sale la lista completa, y es el resultado central del capítulo.

**Teorema 5.12** (clasificación por el discriminante). Sea $Ax^2+Bxy+Cy^2+Dx+Ey+F=0$ con $A,B,C$ no todos nulos, $\delta=B^2-4AC$ y $\Delta$ el determinante $3\times3$ de [Teorema 5.10](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#c05-invariantes).

| $\delta$ | $\Delta$ | El conjunto de puntos es |
|---|---|---|
| ${\delta<0}$ | $\Delta\ne0$ y $(A+C)\Delta<0$ | una **elipse** (circunferencia si $B=0$ y $A=C$) |
| ${\delta<0}$ | $\Delta\ne0$ y $(A+C)\Delta>0$ | el **vacío** (elipse imaginaria) |
| ${\delta<0}$ | $\Delta=0$ | un **punto** |
| ${\delta>0}$ | $\Delta\ne0$ | una **hipérbola** |
| ${\delta>0}$ | $\Delta=0$ | dos **rectas que se cortan** |
| ${\delta=0}$ | $\Delta\ne0$ | una **parábola** |
| ${\delta=0}$ | $\Delta=0$ | dos rectas **paralelas** si $D^2+E^2-4(A+C)F>0$, una **recta doble** (*double line*) si es $0$, el **vacío** si es $<0$ |

La idea de la demostración: los invariantes se calculan en los ejes donde la ecuación es más sencilla, y ahí cada caso se lee a ojo.

**Demostración · [Teorema 5.12](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#c05-clasificacion).** Reducimos con [Teorema 5.4](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#c05-rotacion-teo) y completando cuadrados. **Caso $\delta\ne0$.** La forma reducida es $\lambda_1X^2+\lambda_2Y^2+F_0=0$ con $\lambda_1\lambda_2=-\delta/4$ y $\Delta=\lambda_1\lambda_2F_0$. Si $\delta<0$, $\lambda_1$ y $\lambda_2$ tienen el mismo signo, el de $A+C=\lambda_1+\lambda_2$. Si $F_0=0$ ($\Delta=0$), solo el origen cumple. Si $F_0\ne0$, hay puntos exactamente cuando $F_0$ tiene el signo contrario al de $\lambda_1$; y como $\Delta=\lambda_1\lambda_2F_0$ tiene el signo de $F_0$, eso es $(A+C)\Delta<0$: es una elipse $\frac{X^2}{a^2}+\frac{Y^2}{b^2}=1$. Si $\delta>0$ los signos son opuestos: con $F_0\ne0$ es $\frac{X^2}{a^2}-\frac{Y^2}{b^2}=\pm1$, una hipérbola; con $F_0=0$ es $Y=\pm\sqrt{-\lambda_1/\lambda_2}\,X$, dos rectas que se cortan. **Caso $\delta=0$.** Un valor propio es cero y el otro es $\lambda=A+C\ne0$: la forma es $\lambda X^2+E'Y+D'X+F=0$. Se calcula $\Delta=-\lambda E'^2/4$: si $\Delta\ne0$, $E'\ne0$ y completando el cuadrado en $X$ sale $X^2=-\frac{E'}{\lambda}(Y-Y_0)$, una parábola. Si $\Delta=0$, $E'=0$ y queda la ecuación $\lambda X^2+D'X+F=0$ de una variable, con discriminante $D'^2-4\lambda F$; como la rotación conserva $D'^2+E'^2=D^2+E^2$ y $F$, ese discriminante es $D^2+E^2-4(A+C)F$: dos raíces (rectas paralelas), una (recta doble) o ninguna (vacío). $\blacksquare$

∎

*Diagrama: **El árbol de la clasificación.** Se empieza calculando $\delta=B^2-4AC$. Tres ramas (negativo, cero, positivo). En cada una se calcula $\Delta$: si no es cero se obtiene la cónica de siempre (elipse, parábola, hipérbola); si es cero, el caso degenerado. Dos casos extra: con $\delta<0$ y $\Delta\ne0$ se mira el signo de $(A+C)\Delta$ (elipse o vacío); con $\delta=0=\Delta$ se mira el signo de $D^2+E^2-4(A+C)F$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#05-diagrama-8))

Los ejemplos más simples muestran cada caso:

- $x^2+y^2=r$ es una circunferencia si $r>0$, el punto $(0,0)$ si $r=0$ y el vacío si $r<0$.
- $x^2-y^2=c$ es una hipérbola si $c\ne0$ y las rectas $y=\pm x$ si $c=0$ (es $(x-y)(x+y)=0$).
- $x^2=c$ son las rectas paralelas $x=\pm\sqrt c$ si $c>0$, la recta doble $x=0$ si $c=0$ y el vacío si $c<0$.

*Diagrama: **Los casos degenerados son pasos entre cónicas.** Tres filas, cada una con la curva en tres valores de un parámetro. Arriba, $x^2+y^2=r$: circunferencia, punto, vacío. En medio, $x^2-y^2=c$: una hipérbola, el par de rectas $y=\pm x$ y la hipérbola conjugada. Abajo, $x^2=c$: dos rectas paralelas, la recta doble y el vacío. Al variar el parámetro, la cónica se encoge hasta degenerar y vuelve a aparecer del otro lado.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#05-diagrama-9))

**Ejemplo 5.13** (clasificar sin dibujar). (a) $5x^2+4xy+2y^2-14x-8y+5=0$: $\delta=-24$, $\Delta=-36$, $(A+C)\Delta=7\cdot(-36)<0$: **elipse**, y ya sabemos que es la de centro $(1,1)$ y semiejes $1$ y $\sqrt6$. (b) $xy=1$, o $2xy-2=0$: $\delta=4>0$ y $\Delta=2\ne0$: **hipérbola**; con $\theta=45^\circ$ resulta $x'^2-y'^2=2$, equilátera (*rectangular hyperbola*), de asíntotas los ejes. (c) $x^2-2xy+y^2-2x-2y=0$: $\delta=0$ y $\Delta=-4$: **parábola**, y con $\theta=45^\circ$ es $y'^2=\sqrt2x'$. (d) $x^2-y^2+2x+1=0$ da $\delta=4$ y $\Delta=0$: son las rectas $y=\pm(x+1)$.

Si la cónica es una elipse, una parábola o una hipérbola, ya tiene su forma canónica y todo lo del [capítulo 4](https://aaramirez.github.io/mate-geometria/04-conicas.html) aplica: semiejes, focos y excentricidad ([Definición 4.4](https://aaramirez.github.io/mate-geometria/04-conicas.html#c04-excentricidad), [Teorema 4.6](https://aaramirez.github.io/mate-geometria/04-conicas.html#c04-canonicas)). Con $6x'^2+y'^2=6$, $a^2=6$, $b^2=1$ y $e=\sqrt{1-b^2/a^2}=\sqrt{5/6}\approx0{,}913$, y los focos están en el eje largo, a $\sqrt5\approx2{,}24$ del centro.

> **Laboratorio interactivo: Mueve los seis coeficientes y mira la cónica, sus ejes principales y la clasificación que da el discriminante**
>
> Cada deslizador cambia uno de $A,B,C,D,E,F$ y la figura se redibuja con su centro, sus ejes principales (rayas) y, si es una hipérbola, sus asíntotas. La lectura da $A+C$, $B^2-4AC$, $\Delta$, los valores propios, el ángulo de los ejes y la clasificación del teorema. Pon los botones de ejemplo para ir a los casos degenerados.
>
> Mueve los deslizadores o toca un ejemplo. Las rayas son los ejes principales (y las asíntotas); el punto verde es el centro, o el vértice de la parábola.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#05-lab-1

> **Laboratorio interactivo: Predice la cónica: la página da una ecuación al azar con semilla; apuesta si es elipse, parábola, hipérbola o degenerada y luego mira el discriminante y la curva**
>
> La semilla está a la vista: dos lectores con la misma semilla ven la misma ecuación. Calcula $B^2-4AC$ (y, si hace falta, $\Delta$) o adivina, y apuesta con uno de los cuatro botones. La página revela la cónica exacta, el cálculo de $\delta$ y de $\Delta$ y la curva. «Otra» da una nueva ecuación y el marcador cuenta los aciertos.
>
> Calcula B² − 4AC (y Δ si hace falta) o adivina, y apuesta. «Degenerada» incluye el punto, las rectas y el vacío. Después de apostar se ve la curva. «Otra» pasa a la semilla siguiente.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/05-ecuacion-de-segundo-grado.html#05-lab-4

> **En la práctica.** **Seis coeficientes en el software.** Las herramientas de geometría dinámica, como GeoGebra, aceptan la ecuación general, dibujan la cónica y dicen cuál es. En visión por computador, ajustar una elipse a los puntos de un contorno (la pupila de un ojo, una rueda en una foto) es un problema de mínimos cuadrados (*least squares*) en esos seis números, con la condición $4AC-B^2>0$ para que lo ajustado sea de verdad una elipse. En astronomía, una órbita es la cónica con la excentricidad que indique la energía: elipse si el objeto queda atado al Sol, parábola o hipérbola si escapa. Y en radionavegación y en localización por diferencia de tiempos de llegada, cada diferencia fija una hipérbola con focos en dos estaciones, y el punto buscado está en la intersección de dos de ellas.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Completa cuadrados en $x^2+y^2-6x+4y-3=0$ y da el centro y el radio.

**Pista.** Agrupa $(x^2-6x)+(y^2+4y)=3$ y suma $9$ y $4$ en los dos lados.

**Solución.** $(x-3)^2+(y+2)^2=3+9+4=16$: centro $(3,-2)$, radio $4$.

**Ejercicio 5.2** ★☆☆. Reduce $9x^2-4y^2-18x-16y-43=0$, di qué cónica es y da su centro y sus semiejes.

**Pista.** Factoriza $9$ en los términos de $x$ y $-4$ en los de $y$ antes de completar los cuadrados.

**Solución.** $9(x-1)^2-9-4(y+2)^2+16-43=0$, es decir, $9(x-1)^2-4(y+2)^2=36$ o $\frac{(x-1)^2}{4}-\frac{(y+2)^2}{9}=1$. Hipérbola de centro $(1,-2)$, con $a=2$ y $b=3$.

**Ejercicio 5.3** ★☆☆. Clasifica con el discriminante: (a) $x^2+xy+y^2-1=0$; (b) $x^2+3xy+y^2=1$; (c) $x^2+2xy+y^2+x=0$.

**Pista.** Calcula $\delta=B^2-4AC$ y, si es cero, $\Delta$.

**Solución.** (a) $\delta=-3<0$, elipse. (b) $\delta=5>0$, hipérbola. (c) $\delta=0$ y $\Delta=-\tfrac14\ne0$: parábola.

**Ejercicio 5.4** ★★☆. Gira $45^\circ$ los ejes en $xy=1$ y halla la ecuación en $x',y'$. ¿Qué cónica es y cuáles son sus asíntotas?

**Pista.** Con $\theta=45^\circ$, $x=(x'-y')/\sqrt2$ y $y=(x'+y')/\sqrt2$.

**Solución.** $xy=\tfrac12(x'^2-y'^2)=1$ da $x'^2-y'^2=2$, una hipérbola equilátera de semiejes $\sqrt2$, cuyas asíntotas $y'=\pm x'$ son los ejes originales $y=0$ y $x=0$.

**Ejercicio 5.5** ★★☆. Para $2x^2+2xy+2y^2-3=0$ halla $\theta$, los valores propios y la forma reducida.

**Pista.** $A=C$ da $\cot2\theta=0$. Los valores propios son las raíces de $\lambda^2-4\lambda+3$.

**Solución.** $\theta=45^\circ$, $M=\begin{pmatrix}2&1\\1&2\end{pmatrix}$ tiene valores propios $3$ y $1$, y la ecuación reducida es $3x'^2+y'^2=3$, o $x'^2+\frac{y'^2}{3}=1$: elipse de semiejes $1$ y $\sqrt3$, con el eje largo en $y'$ (la dirección $(-1,1)$).

**Ejercicio 5.6** ★★☆. Sin girar, usa los invariantes para hallar la forma reducida $A'x'^2+C'y'^2+F'=0$ de $3x^2+2xy+3y^2-8=0$.

**Pista.** Con $B'=0$, $A'+C'=A+C$ y $-4A'C'=B^2-4AC$. Además $F'=F$, porque no hubo traslación.

**Solución.** $A'+C'=6$ y $-4A'C'=4-36=-32$ dan $A'C'=8$: $A'$ y $C'$ son $4$ y $2$. La forma reducida es $4x'^2+2y'^2=8$ (o $2x'^2+y'^2=4$), una elipse de semiejes $\sqrt2$ y $2$.

**Ejercicio 5.7** ★★★. Demuestra que si $B^2-4AC=0$, el sistema que define el centro no tiene solución o tiene infinitas. Compruébalo con $y^2=8x$ y con $x^2-1=0$.

**Pista.** El centro resuelve $2Ah+Bk=-D$, $Bh+2Ck=-E$. Si $4AC=B^2$, los lados izquierdos son proporcionales.

**Solución.** Con $B^2=4AC$ el determinante del sistema es cero: los dos lados izquierdos son proporcionales, así que o los lados derechos guardan la misma proporción (las dos ecuaciones son una sola y hay infinitas soluciones, una recta de centros) o no (ninguna solución). En $y^2-8x=0$ ($A=B=0$, $C=1$, $D=-8$, $E=0$) el sistema es $0=8$ y $2k=0$: imposible, la parábola no tiene centro. En $x^2-1=0$ es $2h=0$ y $0=0$: todos los puntos de $x=0$ son centros de las dos rectas paralelas.

**Ejercicio 5.8** ★★★. Para cada $k$ real, clasifica $x^2+kxy+y^2=1$. Incluye los casos degenerados.

**Pista.** Calcula $\delta=k^2-4$. Para $\delta=0$, mira el valor de $D^2+E^2-4(A+C)F$.

**Solución.** Si $|k|<2$, $\delta<0$ y $\Delta=-(1-k^2/4)<0$ con $A+C=2>0$: elipse. Si $|k|>2$, $\delta>0$ y $\Delta\ne0$: hipérbola. Si $k=\pm2$: $\delta=0$, $\Delta=0$ y $D^2+E^2-4(A+C)F=0+0-4\cdot2\cdot(-1)=8>0$: son las rectas paralelas $x\pm y=\pm1$ (porque $(x\pm y)^2=1$).

## Con la IA

### Prompt para la IA: Clasificar ecuaciones sin dibujar

```
Dame, de a una, ecuaciones de segundo grado en $x$ y $y$ como $2x^2+3xy-2y^2+x-1=0$. Yo te diré qué cónica creo que es, calculando $B^2-4AC$ y, si hace falta, el determinante $\Delta$. Corrígeme el cálculo y, cuando salga un caso degenerado, muéstramelo con las rectas o el punto que quedan, y no solo con la fórmula.
```

### Prompt para la IA: Revisar mi reducción

```
Voy a pasarte una ecuación y mi reducción por traslación y rotación, paso a paso. No me la resuelvas: dime en qué paso me equivoco, si el ángulo $\theta$ cumple $\cot2\theta=(A-C)/B$ y si $A+C$ y $B^2-4AC$ coinciden antes y después del giro. Después dame otra ecuación parecida para que la reduzca yo.
```

## La idea clave

Una ecuación de segundo grado en dos variables describe una figura, y los ejes con que se mide solo cambian su disfraz. Trasladar el origen quita los términos lineales y girar los ejes quita el término $xy$; después, las raíces del polinomio característico (los coeficientes de la matriz $M$ en los ejes principales) dan los coeficientes de la ecuación reducida. Lo que no cambia con los ejes es el contenido: $A+C$, $B^2-4AC$ y $\Delta$, y bastan $\delta$ y $\Delta$ (con el signo de $A+C$ cuando $\delta<0$) para decir si la figura es elipse, parábola, hipérbola o un caso degenerado; solo cuando $\delta=\Delta=0$ hace falta además $D^2+E^2-4(A+C)F$. Toda ecuación de segundo grado en dos variables es una cónica en algún sistema de ejes bien elegido.

## Pruébate

### Pruébate

- **¿Qué le hace a los coeficientes $A$, $B$ y $C$ una traslación de ejes?**
  Respuesta: Nada: solo cambian $D$, $E$ y $F$. Por eso la traslación no puede eliminar $xy$.
- **¿Para qué ángulo desaparece $xy$ al girar?**
  Respuesta: Para $\cot2\theta=(A-C)/B$ (o $\theta=0$ si $B=0$). Siempre existe, y también sirve $\theta+90^\circ$.
- **¿Qué son los coeficientes de la forma reducida $\lambda_1x'^2+\lambda_2y'^2$?**
  Respuesta: Los valores propios de la matriz simétrica $M$, las raíces de $\lambda^2-(A+C)\lambda+(AC-B^2/4)$.
- **¿Cuántas direcciones asintóticas tiene una cónica con $B^2-4AC>0$?**
  Respuesta: Dos: es una hipérbola (o dos rectas que se cortan).
- **La ecuación $x^2+y^2+1=0$ tiene $\delta=-4$. ¿Es una elipse?**
  Respuesta: No: $\Delta=1$ y $(A+C)\Delta=2>0$, así que ningún punto la cumple: es el vacío.
- **Si $\delta=0$ y $\Delta=0$, ¿puede ser una parábola?**
  Respuesta: No: una parábola exige $\Delta\ne0$. Son rectas paralelas, una recta doble o el vacío.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la signatura de una forma cuadrática y qué dice la ley de inercia de Sylvester?
   Pista: busca «ley de inercia de Sylvester signatura».
2. ¿Cómo se dibuja la elipse de dispersión de una nube de puntos con su matriz de covarianza, y qué tiene que ver con los ejes principales?
   Pista: busca «análisis de componentes principales elipse de covarianza».
3. Las cónicas por cinco puntos: ¿cuántos puntos hacen falta para fijar una cónica y qué pasa si tres están alineados?
   Pista: busca «cónica por cinco puntos Pascal».
4. ¿Qué es el círculo de Mohr y cómo se parece a la rotación de la forma cuadrática?
   Pista: busca «círculo de Mohr esfuerzos principales».
5. ¿Qué es una transferencia de Hohmann y qué cónicas intervienen en ella?
   Pista: busca «Hohmann transfer orbit ellipse».

## Para saber más

### Para saber más

- [GeoGebra Calculadora](https://www.geogebra.org/calculator) · el tablero gratuito de la práctica: escribe una ecuación general y gira o traslada
- [Representación matricial de las cónicas (Wikipedia)](https://en.wikipedia.org/wiki/Matrix_representation_of_conic_sections) · la matriz 3\times3, el determinante \Delta y la clasificación, en inglés
- [Sección cónica (Wikipedia)](https://es.wikipedia.org/wiki/Secci%C3%B3n_c%C3%B3nica) · las cónicas y los casos degenerados, en español
- [Valores y vectores propios (3Blue1Brown)](https://www.3blue1brown.com/lessons/eigenvalues) · la imagen de la matriz que solo estira, con animaciones, en inglés
- [Matrices en SymPy](https://docs.sympy.org/latest/modules/matrices/matrices.html) · eigenvects, charpoly y det, que usa la práctica
