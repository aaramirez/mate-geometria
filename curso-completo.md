# Geometría

> Geometría del plano y del espacio, de los triángulos y la circunferencia a los vectores, las cónicas y las cuádricas, y de las isometrías a las transformaciones afines y proyectivas, con sus clasificaciones.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-geometria/

---

# Tabla de contenido

*Los 11 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-geometria/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Geometría sintética

Puntos, rectas, triángulos y circunferencias, con demostraciones que solo usan los axiomas y la regla y el compás.

### 01. Punto, recta, plano y triángulos

Los conceptos básicos de Euclides, la congruencia de triángulos, las rectas notables y el teorema de Pitágoras.

- Punto, recta y plano; segmento, semirrecta y ángulo
- Los postulados de Euclides y el de las paralelas
- Rectas paralelas cortadas por una transversal y la suma de los ángulos de un triángulo
- Congruencia de triángulos: los criterios LAL, ALA y LLL
- Mediatriz, bisectriz, mediana y altura, y sus puntos de concurrencia
- El teorema de Pitágoras con varias demostraciones
- Semejanza y el teorema de Tales

**Laboratorios**

- Puntos notables: arrastra los vértices de un triángulo y mira el circuncentro, el incentro, el baricentro y el ortocentro, con la recta de Euler
- Pitágoras por disección: corta los cuadrados de los catetos y recoloca las piezas en el de la hipotenusa
- La suma de los ángulos: arrastra los vértices de un triángulo y mira la paralela por un vértice que junta los tres ángulos en un ángulo llano
- Criterios de congruencia: da dos lados y un ángulo no comprendido y mira los dos triángulos distintos que caben; cambia a LAL, ALA o LLL y mira que queda uno solo
- Tales: mueve las paralelas que cortan dos rectas y mira las razones entre los segmentos mantenerse iguales

**Prácticas**

- En GeoGebra, construye las tres mediatrices de un triángulo y arrastra un vértice hasta volverlo obtusángulo. Qué observar: que siguen concurriendo, pero el circuncentro sale del triángulo, y cae sobre la hipotenusa justo cuando el ángulo es recto

**La idea clave:** Una propiedad geométrica es la que sigue valiendo cuando se arrastra cualquier vértice.

### 02. La circunferencia

La circunferencia como lugar geométrico, arcos y cuerdas, el ángulo inscrito y las tangentes.

- La circunferencia como lugar geométrico
- Arco, cuerda, radio y diámetro
- El teorema del ángulo central y el ángulo inscrito
- La tangente y su perpendicularidad al radio
- Cuadriláteros cíclicos
- La potencia de un punto

**Laboratorios**

- Ángulo inscrito: mueve el vértice sobre la circunferencia y mira que el ángulo no cambia mientras abarque el mismo arco
- Tangentes desde un punto exterior: acerca el punto y mira cómo los dos segmentos tangentes miden lo mismo
- La circunferencia por tres puntos: arrastra tres puntos y mira la construcción con regla y compás paso a paso, con las mediatrices que se cortan en el centro; alinéalos y mira que el centro se va al infinito
- Potencia de un punto: mueve un punto y gira una secante a su alrededor, y mira que el producto PA·PB no cambia, ni afuera ni adentro de la circunferencia
- Cuadrilátero cíclico: arrastra los cuatro vértices y mira la suma de los ángulos opuestos; saca un vértice de la circunferencia y mira cuándo deja de dar 180°

**Prácticas**

- En GeoGebra, construye un cuadrilátero inscrito, mide sus ángulos opuestos y arrastra los vértices. Qué observar: que los opuestos siempre suman 180°, y que deja de pasar en cuanto un vértice se sale de la circunferencia

**La idea clave:** Un ángulo inscrito vale la mitad del central que abarca el mismo arco.

## Parte 2 · Geometría analítica del plano

Coordenadas y vectores convierten la geometría en álgebra: rectas, distancias y las cónicas como ecuaciones de segundo grado.

### 03. Coordenadas y vectores en el plano

Rectas con ecuaciones, producto escalar, ángulos, proyecciones y distancias.

- El sistema de coordenadas ortogonales, la distancia entre dos puntos y las coordenadas polares
- Vectores, base canónica, suma y producto por escalares
- La recta: ecuación vectorial, paramétricas y cartesiana; pendiente, paralelismo y perpendicularidad
- El producto escalar, el ángulo entre vectores y el teorema del coseno
- Proyección ortogonal y descomposición de un vector en la dirección de otro
- Distancia de un punto a una recta y la forma normal
- Semiplanos: regiones definidas por desigualdades lineales

**Laboratorios**

- Proyección: arrastra dos vectores y mira la proyección de uno sobre el otro y su componente ortogonal, con el producto escalar al lado
- Desigualdades lineales: escribe varias y mira la región que definen colorearse
- El teorema del coseno: abre un ángulo de 0° a 180° y mira cómo el término −2ab·cos C corrige a Pitágoras, que es el caso de 90°
- Distancia de un punto a una recta: mueve el punto y la recta, y la calculadora muestra los pasos de la forma normal hasta |ax₀ + by₀ + c|/√(a² + b²)

**Prácticas**

- Con NumPy, calcula la distancia de cien puntos al azar a una recta con la forma normal y con la proyección ortogonal. Qué observar: que las dos fórmulas dan lo mismo y por qué la normal debe tener norma 1

**La idea clave:** El producto escalar mide ángulos y proyecciones: casi toda la geometría métrica sale de él.

### 04. Las cónicas

Circunferencia, parábola, elipse e hipérbola como secciones de un cono y como lugares geométricos con focos.

- Las cónicas como secciones de un cono y las esferas de Dandelin
- Definiciones geométricas y deducción de las ecuaciones canónicas
- Familias de curvas: el significado geométrico de los coeficientes del binomio de segundo grado
- Parábola: foco, directriz, eje, vértice y tangentes
- Elipse e hipérbola: ejes, focos, asíntotas y excentricidad
- Propiedades reflectoras: antenas, faros y la galería de los susurros
- Ecuaciones paramétricas racionales y la ecuación polar

**Laboratorios**

- Corta el cono: inclina el plano y mira pasar la sección de circunferencia a elipse, parábola e hipérbola
- Reflexión: lanza rayos desde un foco de la elipse o de la parábola y mira adónde van tras rebotar
- Esferas de Dandelin: inclina el plano de corte y mira las dos esferas tangentes al cono y al plano, cuyos puntos de contacto son los focos
- El método del jardinero: fija dos focos y un hilo, traza la elipse y cambia la longitud del hilo o la distancia entre focos para ver cambiar la excentricidad

**Prácticas**

- En GeoGebra, dibuja una elipse como lugar de los puntos con suma de distancias constante a dos focos usando el comando Lugar. Qué observar: qué le pasa a la curva cuando los focos se juntan y cuando la suma se acerca a la distancia entre ellos

**La idea clave:** Las cuatro cónicas son la misma curva vista desde distintos ángulos: la excentricidad las ordena.

### 05. La ecuación general de segundo grado

Reducir Ax² + Bxy + Cy² + Dx + Ey + F = 0 por traslación y rotación y clasificar la cónica.

- Traslación de ejes: completar cuadrados
- Rotación de ejes: eliminar el término xy
- La matriz simétrica de la forma cuadrática y sus ejes principales (la diagonalización general está en Álgebra lineal avanzada)
- Los invariantes y el discriminante B² − 4AC
- La clasificación: elipses, parábolas, hipérbolas y los casos degenerados

**Laboratorios**

- Mueve los seis coeficientes y mira la cónica, sus ejes principales y la clasificación que da el discriminante
- Rota los ejes con un deslizador hasta que desaparezca el término xy
- Completar cuadrados paso a paso: escribe una ecuación sin término xy y mira la traslación del origen al centro de la cónica, línea por línea
- Predice la cónica: la página da una ecuación al azar con semilla; apuesta si es elipse, parábola, hipérbola o degenerada y luego mira el discriminante y la curva
- Los invariantes: rota y traslada una cónica y mira los coeficientes cambiar mientras A + C y B² − 4AC se quedan quietos

**Prácticas**

- Con SymPy, toma 5x² + 4xy + 2y² − 6 = 0, encuentra el ángulo de rotación y reescribe la ecuación en los ejes nuevos. Qué observar: que los coeficientes de la forma reducida son los valores propios de la matriz simétrica

**La idea clave:** Toda ecuación de segundo grado en dos variables es una cónica en algún sistema de ejes bien elegido.

## Parte 3 · El espacio

Vectores en tres dimensiones: rectas, planos, volúmenes y las superficies que generalizan a las cónicas.

### 06. Rectas y planos en el espacio: productos escalar, vectorial y mixto

Coordenadas en R³, la orientación, el producto vectorial y el mixto, y las distancias entre rectas y planos.

- Coordenadas ortogonales en el espacio y vectores en R³
- Orientación y el producto vectorial
- El producto mixto y el volumen; el área del triángulo como determinante
- Rectas y planos: ecuaciones vectoriales, paramétricas y cartesianas, y el plano por tres puntos
- Ángulos entre planos y entre recta y plano
- Distancia de un punto a un plano y distancia entre rectas alabeadas
- Rectas y planos en Rⁿ, proyección ortogonal sobre un plano y el plano de mejor ajuste por mínimos cuadrados

**Laboratorios**

- Producto vectorial: arrastra dos vectores en 3D y mira el paralelogramo que forman y el vector perpendicular con su longitud
- Rectas alabeadas: mueve dos rectas que no se cortan y mira el segmento perpendicular común que mide su distancia
- Producto mixto: arrastra tres vectores en 3D y mira el paralelepípedo con su volumen y su signo, que se anula cuando los tres caen en un plano
- El plano de mejor ajuste: genera una nube de puntos con semilla y mira el plano de mínimos cuadrados y las distancias verticales que minimiza

**Prácticas**

- Con NumPy, genera una nube de puntos cerca de un plano y ajusta el plano de mínimos cuadrados con `numpy.linalg.lstsq`. Qué observar: que el vector de residuos es ortogonal a cada columna de la matriz del ajuste, porque el ajuste es una proyección ortogonal en Rⁿ

**La idea clave:** El producto vectorial da a la vez una dirección perpendicular y un área; el mixto, un volumen con signo.

### 07. Cuádricas y sistemas de coordenadas en el espacio

Esferas, elipsoides, hiperboloides, paraboloides, cilindros y conos, y las coordenadas cilíndricas y esféricas.

- La esfera, su plano tangente y los planos secantes
- Elipsoide, hiperboloide de una y de dos hojas, paraboloide elíptico e hiperbólico
- Representar con trazas y curvas de nivel
- Cilindros, superficies cónicas y superficies de revolución
- Superficies regladas: el hiperboloide de una hoja hecho de rectas
- Coordenadas polares, cilíndricas y esféricas, y cómo parametrizar regiones con ellas
- Regiones del espacio definidas por ecuaciones y desigualdades; bolas, abiertos, cerrados y frontera, en su idea

**Laboratorios**

- Galería de cuádricas: mueve los coeficientes y los signos de la ecuación canónica y mira la superficie y sus trazas en los planos coordenados
- El hiperboloide de hilos: gira uno de los discos y mira cómo un cilindro de rectas se tuerce en un hiperboloide
- Coordenadas esféricas: mueve r, θ y φ y mira el punto y las tres superficies coordenadas que pasan por él: una esfera, un cono y un semiplano
- Superficie de revolución: dibuja un perfil, gíralo alrededor de un eje y mira la superficie con la ecuación que resulta

**Prácticas**

- Con Matplotlib en 3D, dibuja el paraboloide hiperbólico z = x² − y² y sobre él las dos familias de rectas que contiene. Qué observar: que por cada punto pasan exactamente dos rectas de la superficie, aunque la silla parezca curva en todas direcciones

**La idea clave:** Una cuádrica se reconoce por sus trazas: cortarla con planos la reduce a cónicas.

## Parte 4 · Transformaciones

Clasificar las geometrías por lo que sus transformaciones dejan invariante: distancias, paralelismo o solo la incidencia.

### 08. Transformaciones del plano y sus matrices

Homotecias, rotaciones, reflexiones y traslaciones, su composición y la matriz de una transformación lineal.

- Transformar el plano: funciones de R² en R²
- Homotecias, rotaciones, reflexiones y traslaciones
- Transformaciones lineales de Rⁿ en Rᵐ con n, m ≤ 3 y su matriz asociada (el caso general está en Álgebra lineal)
- Componer transformaciones es multiplicar matrices
- El determinante como factor de área y orientación
- Grupos de transformaciones: la idea que organiza esta parte (la teoría de grupos está en Álgebra abstracta)

**Laboratorios**

- Aplica a una imagen una matriz 2×2 que editas y mira cómo se transforman la cuadrícula y el cuadrado unitario, con el determinante como área
- Compón dos reflexiones en rectas que se cortan y descubre la rotación que resulta
- Componer es multiplicar: elige dos transformaciones, aplícalas en los dos órdenes y mira que el resultado cambia igual que AB y BA
- Predice la orientación: aplica matrices a una letra F, apuesta si sale reflejada y mira el signo del determinante confirmarlo

**Prácticas**

- Con NumPy, aplica una rotación, una reflexión y una homotecia a las coordenadas de un polígono y compón en distinto orden. Qué observar: que rotar y luego reflejar no es lo mismo que reflejar y luego rotar

**La idea clave:** Una transformación lineal del plano queda determinada por lo que hace con los dos vectores de la base: su matriz.

### 09. Isometrías del plano y del espacio

Las transformaciones que conservan distancias, el grupo ortogonal y la clasificación completa.

- Isometrías: conservan distancias, ángulos y áreas
- El grupo ortogonal en dos y tres dimensiones
- Toda isometría del plano es composición de a lo sumo tres reflexiones, demostrado
- La clasificación de las isometrías del plano: traslación, rotación, reflexión y reflexión con deslizamiento
- Las isometrías del espacio: rotaciones, reflexiones, movimientos de tornillo y rotorreflexiones
- Simetrías de figuras: los frisos y los mosaicos

**Laboratorios**

- Clasificador de isometrías: marca un triángulo y su imagen congruente, y la página dice qué isometría es y dibuja su eje o su centro
- Frisos: elige las simetrías de un motivo y mira cuál de los siete tipos de friso resulta
- Tres reflexiones bastan: marca un triángulo y su imagen y mira la demostración paso a paso, que halla la primera reflexión, la segunda y, si hace falta, la tercera
- Isometrías del espacio: elige una rotación y una traslación a lo largo del eje y mira el movimiento de tornillo; cambia a una rotorreflexión y compara

**Prácticas**

- Con NumPy, genera matrices ortogonales 3×3 al azar y calcula su eje de rotación como el vector propio de valor 1 y su ángulo con la traza. Qué observar: que toda matriz de determinante 1 es una rotación alrededor de un eje (el teorema de Euler)

**La idea clave:** Las isometrías del plano son solo cuatro tipos, y todas se arman con reflexiones.

### 10. Transformaciones afines y sus invariantes

El grupo afín, lo que conserva (colinealidad, paralelismo, razón simple, proporciones de áreas) y la clasificación afín de las cónicas.

- Traslaciones y transformaciones lineales juntas: el grupo afín del plano
- Invariantes afines: colinealidad, paralelismo, razón simple de tres puntos y punto medio
- Proporcionalidad de las áreas
- Subgrupos del grupo afín: de las isometrías a las semejanzas
- Clasificación afín de las cónicas: todas las elipses son la misma
- El grupo afín en dimensión tres y sus invariantes
- La idea de Klein (1872): una geometría es un grupo y sus invariantes (su aplicación a la estadística está en Análisis multivariante)

**Laboratorios**

- Arrastra tres puntos para definir una transformación afín y mira cómo un triángulo cualquiera se convierte en otro, con las medianas que siguen siendo medianas
- Una circunferencia sometida a transformaciones afines: mira que siempre sale una elipse y nunca una parábola
- La razón simple: aplica una afín a tres puntos alineados y mira que el punto que divide un segmento en razón 1 : 2 sigue dividiéndolo igual, mientras las distancias y los ángulos cambian
- La jerarquía de Klein: elige un grupo (isometrías, semejanzas o afín) y una propiedad (distancia, ángulo, paralelismo, razón de áreas), predice si se conserva y mira a la página comprobarlo

**Prácticas**

- Con NumPy, aplica una transformación afín al azar a un polígono y compara antes y después las razones entre áreas de sus triángulos y las razones de longitudes sobre una misma recta. Qué observar: qué razones se conservan y cuáles no

**La idea clave:** Lo afín conserva el paralelismo y las proporciones sobre una recta, pero no las distancias ni los ángulos.

### 11. Transformaciones proyectivas

El plano proyectivo, las coordenadas homogéneas, la razón doble y la clasificación proyectiva de cónicas y cuádricas.

- La perspectiva: las paralelas que se cortan en el horizonte
- El plano proyectivo como completación del plano afín: los puntos del infinito
- Coordenadas homogéneas y el plano proyectivo como espacio cociente
- Modelos: las rectas por el origen y la esfera con antípodas identificados
- El grupo proyectivo y su relación con el grupo afín; la razón doble como invariante
- Clasificación afín de las cuádricas
- Clasificación proyectiva de cónicas y cuádricas: una sola cónica no degenerada

**Laboratorios**

- Perspectiva: mueve el punto de vista sobre un piso de baldosas y mira los puntos de fuga y la razón doble que no cambia
- Una cónica proyectiva: mueve la recta del infinito y mira cómo la misma curva aparece como elipse, parábola o hipérbola
- Coordenadas homogéneas: mueve una recta por el origen de R³ y mira el punto donde corta el plano z = 1; inclínala hasta el plano horizontal y mira el punto irse al infinito
- Cuádricas en el espacio proyectivo: mueve el plano del infinito respecto de una cuádrica no degenerada y mira la misma superficie aparecer como elipsoide, paraboloide o hiperboloide

**Prácticas**

- Con NumPy, calcula la homografía que lleva las cuatro esquinas de una foto de un cuadro inclinado a un rectángulo y aplícala con coordenadas homogéneas. Qué observar: que con cuatro puntos basta para fijar la transformación, y que la razón doble de cuatro puntos alineados se conserva

**La idea clave:** En geometría proyectiva no hay paralelas: dos rectas siempre se cortan, y todas las cónicas no degeneradas son la misma.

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

---

# Transformaciones del plano y sus matrices

*Girar una foto, agrandarla, voltearla o moverla es hacerle algo a cada punto del plano. Cada uno de esos gestos es una función de R² en R², y los que dejan el origen quieto se resumen en cuatro números: una matriz. Componer dos gestos es multiplicar sus matrices, el determinante dice cuánto cambia el área y si la figura sale reflejada, y el conjunto de todos los gestos con sus composiciones es la idea que ordena el resto del curso: un grupo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Transformar el plano: funciones de R² en R²

Cuando giras una foto en tu teléfono, la agrandas con dos dedos o la volteas como en un espejo, el programa no le hace algo a la foto «en general»: le hace algo a cada punto de la pantalla, y a todos con la misma regla. Esa regla es una función cuyas entradas y salidas son puntos del plano.

**Definición 8.1** (transformación del plano). Una **transformación del plano** (*plane transformation*) es una función $T:\mathbb R^2\to\mathbb R^2$ que a cada punto $P=(x,y)$ le asigna su **imagen** $T(P)$. La imagen de una figura es el conjunto de las imágenes de todos sus puntos. Cuando $T$ se puede deshacer (cada punto de llegada viene de uno solo), se dice que es **invertible**.

Como en el resto del curso, un punto $(x,y)$ también se escribe como la columna $\begin{pmatrix}x\\y\end{pmatrix}$ cuando va a multiplicarse por una matriz. En el curso de [Funciones](https://aaramirez.github.io/mate-funciones/03-transformaciones-de-graficas.html) se movían y estiraban las gráficas de funciones; aquí se mueve el plano entero, y la figura que haya en él se mueve con el plano.

**Ejemplo 8.2** (una transformación concreta). Sea $T(x,y)=(2x-y,\ x+y)$ y el triángulo de referencia $A=(0,0)$, $B=(6,0)$, $C=(2,4)$. Entonces $T(A)=(0,0)$, $T(B)=(12,6)$ y $T(C)=(0,6)$. El triángulo imagen tiene área $\tfrac12\,\lvert12\cdot6-0\cdot6\rvert=36$, el triple del original (que mide 12). Más adelante se verá de dónde sale ese $3$.

*Diagrama: **Una transformación lleva puntos a puntos.** El triángulo de referencia (guiones grises) y su imagen por $T(x,y)=(2x-y,\ x+y)$ (azul). Las flechas unen $B$ con $B'$ y $C$ con $C'$; la tabla da las imágenes de los tres vértices.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-diagrama-1))

Casi todas las transformaciones del curso salen de cuatro gestos. Conviene verlos antes de medirlos.

## Homotecias, rotaciones, reflexiones y traslaciones

Cada gesto se define con una frase geométrica y se traduce a coordenadas. En este capítulo los ángulos se dan en grados.

**Definición 8.3** (los cuatro gestos)

- La **homotecia** (*dilation, scaling*) $H_{O,k}$ de centro $O$ y razón $k\neq0$ lleva $P$ al punto $P'$ de la recta $OP$ con $\overrightarrow{OP'}=k\,\overrightarrow{OP}$: aleja o acerca todo respecto de $O$ (y con $k<0$ lo pasa al otro lado).
- La **rotación** (*rotation*) $R_\theta$ de centro el origen gira cada punto un ángulo $\theta$ en sentido antihorario (*counterclockwise*).
- La **reflexión** (*reflection*) $S_\alpha$ en la recta por el origen que forma el ángulo $\alpha$ con el eje $x$ lleva cada punto a su simétrico respecto de esa recta.
- La **traslación** (*translation*) $\tau_{\vec v}$ desplaza todos los puntos según el vector $\vec v$: $P\mapsto P+\vec v$.

Sus fórmulas en coordenadas, para la homotecia de centro el origen y para la traslación:

$$
H_{O,k}(x,y)=(kx,\ ky),\qquad \tau_{\vec v}(x,y)=(x+v_1,\ y+v_2).\tag{8.1}
$$

Para la rotación y la reflexión se usan las coordenadas polares del [capítulo 3](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html). Un punto $P=(r\cos\varphi,\ r\operatorname{sen}\varphi)$ gira a la dirección $\varphi+\theta$ sin cambiar su distancia $r$ al origen, así que

$$
R_\theta(P)=\bigl(r\cos(\varphi+\theta),\ r\operatorname{sen}(\varphi+\theta)\bigr)=(x\cos\theta-y\operatorname{sen}\theta,\ \ x\operatorname{sen}\theta+y\cos\theta),
$$

por las fórmulas del coseno y del seno de una suma. La reflexión $S_\alpha$ conserva la distancia $r$ y lleva la dirección $\varphi$ a $2\alpha-\varphi$ (queda a la misma distancia angular de la recta, del otro lado); con $\cos(2\alpha-\varphi)=\cos2\alpha\cos\varphi+\operatorname{sen}2\alpha\operatorname{sen}\varphi$ y la fórmula análoga del seno,

$$
S_\alpha(x,y)=(x\cos2\alpha+y\operatorname{sen}2\alpha,\ \ x\operatorname{sen}2\alpha-y\cos2\alpha).
$$

Con $\alpha=0$ da $(x,-y)$, la reflexión en el eje $x$; con $\alpha=45^\circ$, $(y,x)$.

*Diagrama: **Los cuatro gestos sobre una letra F.** La F original, en guiones, y su imagen, en azul: la homotecia la agranda y la aleja del centro; la rotación la gira un cuarto de vuelta; la reflexión la voltea como un espejo; la traslación la corre sin girarla ni cambiarla. Las tres primeras dejan el origen en su sitio; la última no.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-diagrama-2))

Los tres primeros gestos dejan fijo el origen y tienen algo en común que la traslación no tiene. Eso es lo que la siguiente sección pone en palabras.

## Transformaciones lineales de Rⁿ en Rᵐ y su matriz asociada

Mira lo que hacen la homotecia, la rotación y la reflexión con una suma de vectores y con un estiramiento: girar dos vectores y sumarlos da lo mismo que sumarlos y girar el resultado. Esa propiedad se llama linealidad.

**Definición 8.4** (transformación lineal). Una función $T:\mathbb R^n\to\mathbb R^m$ es una **transformación lineal** (*linear transformation*) si, para todos los vectores $\vec u,\vec v$ y todo número $c$,

$$
T(\vec u+\vec v)=T(\vec u)+T(\vec v),\qquad T(c\,\vec u)=c\,T(\vec u).
$$

Las homotecias de centro $O$, las rotaciones alrededor de $O$ y las reflexiones en rectas por $O$ son lineales (se verá en un momento). La traslación **no** lo es: $\tau_{\vec v}(\vec 0)=\vec v\ne\vec 0$, y una lineal siempre deja el origen en su sitio, porque $T(\vec 0)=T(0\cdot\vec 0)=0\cdot T(\vec 0)=\vec 0$. Por eso las traslaciones necesitan un tratamiento aparte: el [capítulo 10](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html) las junta con las lineales en el grupo afín.

El resultado central de la sección dice que una transformación lineal se reduce a una tabla de números. Para escribirlo hace falta el producto de una matriz por un vector, que se lee por columnas:

$$
\begin{pmatrix}a&b\\c&d\end{pmatrix}\begin{pmatrix}x\\y\end{pmatrix}=x\begin{pmatrix}a\\c\end{pmatrix}+y\begin{pmatrix}b\\d\end{pmatrix}=\begin{pmatrix}ax+by\\cx+dy\end{pmatrix}.
$$

**Teorema 8.5** (la matriz de una transformación lineal). Sea $T:\mathbb R^2\to\mathbb R^2$ lineal. Entonces existe una única matriz $A$ de $2\times2$ tal que $T(\vec x)=A\vec x$ para todo $\vec x$, y sus columnas son las imágenes de los vectores de la base canónica: $A=\bigl(T(\vec e_1)\ \ T(\vec e_2)\bigr)$.

La idea: todo vector es una combinación de $\vec e_1$ y $\vec e_2$, y la linealidad reparte $T$ sobre esa combinación.

**Demostración · [Teorema 8.5](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-matriz).** Todo $\vec x=(x,y)$ se escribe $\vec x=x\,\vec e_1+y\,\vec e_2$. Por linealidad, $T(\vec x)=x\,T(\vec e_1)+y\,T(\vec e_2)$, que es el producto por columnas de $A=\bigl(T(\vec e_1)\ \ T(\vec e_2)\bigr)$ y $\vec x$. La unicidad es inmediata: $A\vec e_1$ y $A\vec e_2$ son la primera y la segunda columna de $A$, así que $A$ queda determinada por $T(\vec e_1)$ y $T(\vec e_2)$. $\blacksquare$

∎

Con eso, las matrices de los gestos salen de mirar adónde van $\vec e_1$ y $\vec e_2$. La homotecia los multiplica por $k$: $H_{O,k}=kI$, con $I$ la **matriz identidad** (*identity matrix*). La rotación lleva $\vec e_1$ a $(\cos\theta,\operatorname{sen}\theta)$ y $\vec e_2$, que está $90^\circ$ más adelante, a $(-\operatorname{sen}\theta,\cos\theta)$. La reflexión lleva $\vec e_1$ (que forma ángulo $0$ con el eje) a la dirección $2\alpha$ y $\vec e_2$ a la dirección $2\alpha-90^\circ$:

$$
R_\theta=\begin{pmatrix}\cos\theta&-\operatorname{sen}\theta\\ \operatorname{sen}\theta&\cos\theta\end{pmatrix},\qquad
S_\alpha=\begin{pmatrix}\cos2\alpha&\operatorname{sen}2\alpha\\ \operatorname{sen}2\alpha&-\cos2\alpha\end{pmatrix}.\tag{8.2}
$$

Son las mismas fórmulas de la sección anterior: las lineales quedan en una tabla de cuatro números.

*Diagrama: **La matriz son las imágenes de $\vec e_1$ y $\vec e_2$.** Con $A=\begin{pmatrix}2&-1\\1&1\end{pmatrix}$, el cuadrado unitario pasa al paralelogramo de lados las columnas, y el punto $(3,2)=3\vec e_1+2\vec e_2$ pasa a $3\,T(\vec e_1)+2\,T(\vec e_2)=(4,5)$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-diagrama-3))

*Diagrama: **Las matrices de $R_\theta$ y $S_\alpha$, columna por columna.** Izquierda: $\vec e_1\mapsto(\cos\theta,\operatorname{sen}\theta)$ y $\vec e_2\mapsto(-\operatorname{sen}\theta,\cos\theta)$. Derecha: $\vec e_1\mapsto(\cos2\alpha,\operatorname{sen}2\alpha)$ y $\vec e_2\mapsto(\operatorname{sen}2\alpha,-\cos2\alpha)$; el vector sale al doble del ángulo de la recta.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-diagrama-4))

La idea no se limita al plano. Una transformación lineal $\mathbb R^n\to\mathbb R^m$ tiene una matriz de $m$ filas y $n$ columnas, con las imágenes de $\vec e_1,\dots,\vec e_n$ como columnas. Con $n,m\le3$ hay ejemplos cotidianos: proyectar el espacio sobre el piso, $(x,y,z)\mapsto(x,y)$, es la matriz $\begin{pmatrix}1&0&0\\0&1&0\end{pmatrix}$ de $2\times3$; meter el plano en el espacio, $(x,y)\mapsto(x,y,0)$, es una de $3\times2$; y girar el espacio alrededor del eje $z$ es

$$
\begin{pmatrix}\cos\theta&-\operatorname{sen}\theta&0\\ \operatorname{sen}\theta&\cos\theta&0\\0&0&1\end{pmatrix}.
$$

La teoría general (otras dimensiones, núcleo e imagen, bases) está en [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/temario.html). Aquí se usan matrices de $2\times2$ y $3\times3$ concretas.

> **Laboratorio interactivo: Aplica a una imagen una matriz 2×2 que editas y mira cómo se transforman la cuadrícula y el cuadrado unitario, con el determinante como área**
>
> Escribe los cuatro números de la matriz (o arrastra los dos puntos naranjas, que son sus columnas) y mira cómo cambian la cuadrícula, el cuadrado unitario y una casita. La lectura da el determinante y el área del paralelogramo, que es la de la casita multiplicada por el mismo factor. Prueba la cizalla (*shear*), una reflexión y las columnas casi alineadas.
>
> Arrastra los dos puntos naranjas, que son las columnas de la matriz (a dónde van e₁ y e₂), o escribe los números. Todo lo demás se mueve con ellos.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-lab-1

> **En la práctica.** **Matrices en la pantalla.** En CSS (el lenguaje de estilo de las páginas web), `transform: matrix(a, b, c, d, e, f)` aplica exactamente la matriz $\begin{pmatrix}a&c\\b&d\end{pmatrix}$ más la traslación $(e,f)$; `rotate`, `scale` y `translate` son casos particulares. Los motores de videojuegos y los programas de gráficos por computador guardan la posición de cada objeto como una matriz y las componen en cada cuadro; las pantallas tienen el eje $y$ hacia abajo, y eso invierte la orientación respecto de lo que se dibuja en este capítulo. En robótica, la pose de cada articulación de un brazo es una matriz de rotación y una traslación, y un programa de diseño asistido por computador (CAD, *computer-aided design*) que dibuja una pieza simétrica modela solo una mitad y aplica la reflexión. En visión por computador, enderezar una foto inclinada es aplicar una transformación a cada píxel.

## Componer transformaciones es multiplicar matrices

Una cadena de gestos (girar, luego estirar, luego voltear) es una transformación, y su matriz no se halla de nuevo: se multiplican las matrices.

**Definición 8.6** (producto de matrices). Si $A$ y $B$ son matrices de $2\times2$, su producto $BA$ es la matriz cuyas columnas son $B$ por cada columna de $A$: $BA=\bigl(B\vec a_1\ \ B\vec a_2\bigr)$. En coordenadas,

$$
\begin{pmatrix}p&q\\r&s\end{pmatrix}\begin{pmatrix}a&b\\c&d\end{pmatrix}=\begin{pmatrix}pa+qc&pb+qd\\ra+sc&rb+sd\end{pmatrix}.
$$

**Teorema 8.7** (componer es multiplicar). Si $T_A(\vec x)=A\vec x$ y $T_B(\vec x)=B\vec x$, la transformación «primero $T_A$, luego $T_B$» es $T_B\circ T_A$ y tiene matriz $BA$.

**Demostración · [Teorema 8.7](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-composicion).** Es lineal, y por el [Teorema 8.5](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-matriz) su matriz tiene por columnas las imágenes de $\vec e_1$ y $\vec e_2$. La imagen de $\vec e_j$ es $B(A\vec e_j)=B\vec a_j$, que es la columna $j$ de $BA$. $\blacksquare$

∎

El orden se lee de derecha a izquierda, como en la composición de funciones: en $BA$ actúa primero $A$. Y el orden importa. Con $R=R_{90^\circ}$ y $S=S_0$ (reflexión en el eje $x$), $RS=\begin{pmatrix}0&1\\1&0\end{pmatrix}$ y $SR=\begin{pmatrix}0&-1\\-1&0\end{pmatrix}$: la primera es la reflexión en la recta $y=x$ y la segunda es la reflexión en $y=-x$. Con el triángulo de referencia, $RS$ deja a $C$ en $(4,2)$ y $SR$ lo deja en $(-4,-2)$.

*Diagrama: **El orden cambia el resultado.** El mismo triángulo con las mismas dos transformaciones: a la izquierda se refleja primero en el eje $x$ (rosa) y luego se rota $90^\circ$ (azul), producto $RS$; a la derecha se rota primero y se refleja después, producto $SR$. Los triángulos finales son distintos.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-diagrama-5))

Hay excepciones que explican la regla: las homotecias $kI$ conmutan con todas las matrices, y dos rotaciones del mismo centro también (el [Teorema 8.8](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-dos-reflexiones) lo explica). Para ver cuándo conmutan y cuándo no, el siguiente laboratorio compara $BA$ con $AB$.

> **Laboratorio interactivo: Componer es multiplicar: elige dos transformaciones, aplícalas en los dos órdenes y mira que el resultado cambia igual que AB y BA**
>
> Elige $A$ y $B$ entre siete transformaciones. A la izquierda se aplica primero $A$ y luego $B$; a la derecha, al revés. Debajo se leen las dos matrices $BA$ y $AB$ y se compara con lo que le pasa al vértice $C$. Prueba dos rotaciones, una homotecia con cualquier otra, y una rotación con una reflexión.
>
> Elige dos transformaciones. A la izquierda se aplica primero A y después B (el producto BA); a la derecha, al revés (el producto AB). Si las dos figuras azules coinciden, las matrices conmutan.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-lab-3

Una composición especial resuelve un problema clásico: ¿qué resulta de reflejar dos veces? Una reflexión invierte el sentido de los ángulos y dos lo invierten de vuelta, así que el resultado no es una reflexión sino una rotación; falta saber cuál.

**Teorema 8.8** (dos reflexiones son una rotación). Sean $r$ y $s$ dos rectas por el origen que forman con el eje $x$ los ángulos $\alpha$ y $\beta$. Reflejar primero en $r$ y luego en $s$ es la rotación de centro $O$ y ángulo el doble del ángulo entre las rectas:

$$
S_\beta S_\alpha=R_{2(\beta-\alpha)}.
$$

La idea es seguir un punto y contar ángulos desde cada recta. Se hace de dos maneras.

**Demostración · [Teorema 8.8](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-dos-reflexiones).** *Con ángulos (a la manera de Euclides).* Sea $P$ a distancia $d$ de $O$ y en la dirección $\varphi$. Una reflexión conserva la distancia a $O$, así que los tres puntos siguen en la circunferencia de radio $d$. La reflexión en $r$ lleva a $P$ al punto $P'$ que está a la misma distancia angular de $r$, del otro lado: si $P$ está en $\varphi$ y $r$ en $\alpha$, $P'$ queda en $2\alpha-\varphi$. Igual con $s$: $P''$ queda en $2\beta-(2\alpha-\varphi)=\varphi+2(\beta-\alpha)$. Todo punto gira el mismo ángulo $2(\beta-\alpha)$ alrededor de $O$, que es la rotación pedida.

*Con matrices.* Se multiplican por el [Definición 8.6](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-producto):

$$
S_\beta S_\alpha=\begin{pmatrix}\cos2\beta&\operatorname{sen}2\beta\\ \operatorname{sen}2\beta&-\cos2\beta\end{pmatrix}\begin{pmatrix}\cos2\alpha&\operatorname{sen}2\alpha\\ \operatorname{sen}2\alpha&-\cos2\alpha\end{pmatrix}
=\begin{pmatrix}\cos(2\beta-2\alpha)&-\operatorname{sen}(2\beta-2\alpha)\\ \operatorname{sen}(2\beta-2\alpha)&\cos(2\beta-2\alpha)\end{pmatrix},
$$

por las fórmulas del coseno y del seno de una diferencia (por ejemplo, el primer elemento es $\cos2\beta\cos2\alpha+\operatorname{sen}2\beta\operatorname{sen}2\alpha=\cos(2\beta-2\alpha)$). Es $R_{2(\beta-\alpha)}$. $\blacksquare$

∎

*Diagrama: **La demostración con ángulos.** Con $r$ a $15^\circ$ y $s$ a $60^\circ$, el punto $P$ (a $0^\circ$) pasa a $P'$ (a $30^\circ$, a $15^\circ$ de $r$ del otro lado) y luego a $P''$ (a $90^\circ$, a $30^\circ$ de $s$ del otro lado). El giro total es $90^\circ=2(60^\circ-15^\circ)$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-diagrama-6))

Del teorema salen consecuencias inmediatas. Si $\alpha=\beta$, $S_\alpha S_\alpha=I$: reflejar dos veces en la misma recta no hace nada, y $S_\alpha$ es su propia inversa. Si se intercambia el orden, el giro cambia de sentido, porque $S_\alpha S_\beta=R_{2(\alpha-\beta)}=(S_\beta S_\alpha)^{-1}$. Y toda rotación es producto de dos reflexiones, de muchas maneras: basta que el ángulo entre las rectas sea la mitad del giro. Las rotaciones del mismo centro se componen sumando ángulos, $R_\beta R_\alpha=R_{\alpha+\beta}$ (la multiplicación de matrices da las fórmulas del coseno y del seno de una suma), de modo que conmutan, y $R_\theta^{-1}=R_{-\theta}$.

> **Laboratorio interactivo: Compón dos reflexiones en rectas que se cortan y descubre la rotación que resulta**
>
> Mueve las dos rectas que pasan por el origen y mira el triángulo reflejarse en la primera (rosa) y el resultado reflejarse en la segunda (azul). El arco en el origen mide el giro del vértice $C$ y la lectura lo compara con el doble del ángulo entre las rectas, con el producto de matrices y con la matriz de esa rotación. Cambia el orden de las rectas y mira el giro invertirse.
>
> Arrastra el punto naranja de cada recta para girarla, o usa los deslizadores. El triángulo gris se refleja en la primera recta (rosa) y el resultado se refleja en la segunda (azul): compara el ángulo del arco con el que hay entre las rectas.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-lab-2

### Práctica (en la terminal): Rotar, reflejar y ampliar un polígono con NumPy, y componer en distinto orden

Vas a aplicar una rotación, una reflexión y una homotecia a las coordenadas de un triángulo, a componerlas en los dos órdenes y a comprobar el teorema de las dos reflexiones y el determinante como área. Necesitas Python 3.10 o más reciente. Las prácticas de Python del curso usan una misma carpeta, `geometria`: si ya hiciste la práctica del capítulo 3, entra a la carpeta y activa el entorno; si no, los comandos de abajo la crean.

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

1. Guarda este programa como `transformaciones.py` dentro de `geometria`.

```
"""Transformaciones del plano con matrices y NumPy.

Uso: python transformaciones.py
"""
import numpy as np

np.set_printoptions(precision=3, suppress=True)

def limpio(X):
    """Redondea y quita los ceros negativos (-0.) para imprimir."""
    return np.round(X, 3) + 0.0

# El triángulo de referencia, un vértice por columna: A, B, C
T = np.array([[0, 6, 2],
              [0, 0, 4]], dtype=float)

def rotacion(theta):
    c, s = np.cos(theta), np.sin(theta)
    return np.array([[c, -s], [s, c]])

def reflexion(alfa):
    c, s = np.cos(2 * alfa), np.sin(2 * alfa)
    return np.array([[c, s], [s, -c]])

def homotecia(k):
    return k * np.eye(2)

R90 = rotacion(np.pi / 2)  # rotación de 90 grados
S0 = reflexion(0)          # reflexión en el eje x
H2 = homotecia(2)          # homotecia de razón 2

print("R90 @ T (rotar):\n", limpio(R90 @ T))
print("S0 @ T (reflejar):\n", limpio(S0 @ T))
print("H2 @ T (ampliar):\n", limpio(H2 @ T))

# Componer: A @ B @ T aplica primero B y luego A
reflejar_y_rotar = R90 @ S0 @ T
rotar_y_reflejar = S0 @ R90 @ T
print("\nreflejar y luego rotar:\n", limpio(reflejar_y_rotar))
print("rotar y luego reflejar:\n", limpio(rotar_y_reflejar))
print("¿Dan lo mismo?", np.allclose(reflejar_y_rotar, rotar_y_reflejar))
print("R90 @ S0 =\n", limpio(R90 @ S0), "\nS0 @ R90 =\n", limpio(S0 @ R90))

# La homotecia sí conmuta con todo, porque es un múltiplo de la identidad
print("\n¿H2 conmuta con R90?", np.allclose(H2 @ R90, R90 @ H2))

# Dos reflexiones: S_beta S_alfa es la rotación de ángulo 2(beta - alfa)
alfa, beta = np.radians(15), np.radians(60)
print("\nS_60 @ S_15 =\n", limpio(reflexion(beta) @ reflexion(alfa)))
print("R_90 =\n", limpio(rotacion(2 * (beta - alfa))))

# El determinante: área del triángulo, con signo
def area(P):
    (xa, xb, xc), (ya, yb, yc) = P
    return 0.5 * ((xb - xa) * (yc - ya) - (xc - xa) * (yb - ya))

M = np.array([[2, -1], [1, 1]])
print("\ndet M =", round(np.linalg.det(M), 3))
for nombre, A in [("M", M), ("R90", R90), ("S0", S0), ("H2", H2)]:
    print(f"{nombre:>3}: det = {np.linalg.det(A):6.2f}   área = {area(A @ T):6.2f}   (original: {area(T):.2f})")

# det(AB) = det(A) det(B)
print("\ndet(M R90) =", round(np.linalg.det(M @ R90), 3),
      "  det(M) det(R90) =", round(np.linalg.det(M) * np.linalg.det(R90), 3))
```

2. Córrelo:

```
# Windows
python transformaciones.py

# macOS y Linux
python3 transformaciones.py
```

En esta máquina, la salida fue:

```
R90 @ T (rotar):
 [[ 0.  0. -4.]
 [ 0.  6.  2.]]
S0 @ T (reflejar):
 [[ 0.  6.  2.]
 [ 0.  0. -4.]]
H2 @ T (ampliar):
 [[ 0. 12.  4.]
 [ 0.  0.  8.]]

reflejar y luego rotar:
 [[0. 0. 4.]
 [0. 6. 2.]]
rotar y luego reflejar:
 [[ 0.  0. -4.]
 [ 0. -6. -2.]]
¿Dan lo mismo? False
R90 @ S0 =
 [[0. 1.]
 [1. 0.]] 
S0 @ R90 =
 [[ 0. -1.]
 [-1.  0.]]

¿H2 conmuta con R90? True

S_60 @ S_15 =
 [[ 0. -1.]
 [ 1.  0.]]
R_90 =
 [[ 0. -1.]
 [ 1.  0.]]

det M = 3.0
  M: det =   3.00   área =  36.00   (original: 12.00)
R90: det =   1.00   área =  12.00   (original: 12.00)
 S0: det =  -1.00   área = -12.00   (original: 12.00)
 H2: det =   4.00   área =  48.00   (original: 12.00)

det(M R90) = 3.0   det(M) det(R90) = 3.0
```

**Qué observar:** reflejar y luego rotar no es lo mismo que rotar y luego reflejar: los triángulos finales son distintos y los productos $RS=\begin{pmatrix}0&1\\1&0\end{pmatrix}$ y $SR=\begin{pmatrix}0&-1\\-1&0\end{pmatrix}$ también, mientras que la homotecia sí conmuta con la rotación. El producto de las reflexiones en rectas a $15^\circ$ y $60^\circ$ es la rotación de $90^\circ$, como dice el teorema. Y el «área» de la reflexión sale con signo, $-12$: es la orientación invertida que se verá en la sección siguiente.

## El determinante como factor de área y orientación

La rotación y la reflexión no cambian el tamaño de una figura, la homotecia sí, y la cizalla del laboratorio 1 la deforma sin cambiar su área. Hay un único número que lo resume.

**Definición 8.9** (determinante). El **determinante** (*determinant*) de la matriz $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$ es $\det A=ad-bc$.

Los gestos conocidos dan $\det R_\theta=\cos^2\theta+\operatorname{sen}^2\theta=1$, $\det S_\alpha=-\cos^22\alpha-\operatorname{sen}^22\alpha=-1$ y $\det(kI)=k^2$. Lo que significa el número se ve en la imagen del cuadrado unitario, con vértices $(0,0)$, $(1,0)$, $(0,1)$ y $(1,1)$: por linealidad pasa al paralelogramo de lados las columnas $\vec u=(a,c)$ y $\vec v=(b,d)$.

**Teorema 8.10** (el determinante como factor de área). La imagen del cuadrado unitario por $A$ es un paralelogramo de área $\lvert\det A\rvert$. Más generalmente, $A$ multiplica el área de toda figura por $\lvert\det A\rvert$. Además, $\det A>0$ si la transformación conserva la orientación (de $A\vec e_1$ a $A\vec e_2$ se gira en el mismo sentido que de $\vec e_1$ a $\vec e_2$) y $\det A<0$ si la invierte.

La idea es tomar la base del paralelogramo y su altura con el producto escalar.

**Demostración · [Teorema 8.10](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-det-area).** La base es el lado $\vec u=(a,c)$, de longitud $\lVert\vec u\rVert$. Un vector unitario perpendicular a $\vec u$, a su izquierda, es $\vec n=\dfrac{(-c,a)}{\lVert\vec u\rVert}$. La altura es el valor absoluto de la proyección de $\vec v$ sobre $\vec n$ ([Definición 3.14](https://aaramirez.github.io/mate-geometria/03-vectores-en-el-plano.html#c03-proyeccion)): $\lvert\vec v\cdot\vec n\rvert=\dfrac{\lvert-bc+ad\rvert}{\lVert\vec u\rVert}$. El área es base por altura, $\lVert\vec u\rVert\cdot\dfrac{\lvert ad-bc\rvert}{\lVert\vec u\rVert}=\lvert\det A\rvert$.

Una figura que se pueda cubrir con cuadraditos de lado $\varepsilon$ (cualquiera con un área bien definida) se aproxima con ellos. Cada uno se transforma, por linealidad, en un paralelogramo semejante al del cuadrado unitario, de área $\lvert\det A\rvert\varepsilon^2$; sumando, el área total queda multiplicada por $\lvert\det A\rvert$ (el paso al límite, cuando $\varepsilon\to0$, es de Cálculo).

Para el signo: $\vec v\cdot\vec n=\det A/\lVert\vec u\rVert$, así que $\det A>0$ exactamente cuando $\vec v$ queda a la izquierda de $\vec u$, es decir, cuando de $\vec u$ a $\vec v$ se gira en sentido antihorario. Para la identidad ($\vec u=\vec e_1$, $\vec v=\vec e_2$) es así y $\det I=1$. $\blacksquare$

∎

*Diagrama: **El área sin productos escalares.** Con columnas $(3,1)$ y $(1,2)$, el paralelogramo cabe en un rectángulo de $4\times3$. Al rectángulo se le quitan seis piezas: dos triángulos de $ac/2$, dos de $bd/2$ y dos rectángulos de $b\times c$. Queda $12-3-2-2=5=3\cdot2-1\cdot1$.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-diagrama-7))

Dos consecuencias prácticas. Si $\det A=0$, las columnas son paralelas y todo el plano se aplasta sobre una recta (o un punto): la transformación no se puede deshacer. Si $\det A\ne0$, tiene inversa, $A^{-1}=\dfrac1{\det A}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$, y el determinante avisa de cuánto cambió el área. Con la matriz $\begin{pmatrix}2&-1\\1&1\end{pmatrix}$ del diagrama 3, $\det A=2\cdot1-(-1)\cdot1=3$, y por eso el triángulo de referencia pasaba de área 12 a 36 en el [Ejemplo 8.2](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-ej-t).

*Diagrama: **El signo es el sentido de giro.** Izquierda: la rotación de $90^\circ$ ($\det=+1$) gira la F pero se lee igual, y de $T(\vec e_1)$ a $T(\vec e_2)$ se sigue girando en sentido antihorario. Derecha: la reflexión en el eje $x$ ($\det=-1$) la deja como en un espejo y el sentido de giro se invierte.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-diagrama-8))

> **Laboratorio interactivo: Predice la orientación: aplica matrices a una letra F, apuesta si sale reflejada y mira el signo del determinante confirmarlo**
>
> La página propone una matriz de $2\times2$ con entradas enteras (la semilla visible permite que dos personas comparen). Apuesta si la letra F sale reflejada o no, y mira la imagen y la cuenta del determinante. La pista dibuja adónde van $\vec e_1$ y $\vec e_2$. Lleva el marcador de tus aciertos.
>
> Mira la matriz y apuesta antes de ver la imagen: ¿la F sale reflejada, como en un espejo, o solo girada y estirada? Si dudas, la pista dibuja a dónde van los dos vectores de la base.
>
> Se usa en la página: https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-lab-4

Falta una propiedad que se usó sin decirlo: el determinante del producto es el producto de los determinantes, es decir, componer multiplica los factores de área.

**Teorema 8.11** (el determinante del producto). Para matrices de $2\times2$, $\det(AB)=\det A\cdot\det B$.

**Demostración · [Teorema 8.11](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-det-producto).** Sean $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$ y $B=\begin{pmatrix}e&f\\g&h\end{pmatrix}$. Entonces $AB=\begin{pmatrix}ae+bg&af+bh\\ce+dg&cf+dh\end{pmatrix}$ y

$$
\det(AB)=(ae+bg)(cf+dh)-(af+bh)(ce+dg).
$$

Al desarrollar, los términos $acef$ y $bdgh$ se cancelan, y quedan $aedh+bgcf-afdg-bhce=ad(eh-fg)-bc(eh-fg)=(ad-bc)(eh-fg)$. $\blacksquare$

∎

Geométricamente es natural: si $B$ multiplica las áreas por $\lvert\det B\rvert$ y luego $A$ las multiplica por $\lvert\det A\rvert$, juntas las multiplican por el producto. El teorema agrega que el signo también se multiplica: dos reflexiones, $(-1)(-1)=1$, devuelven la orientación, como la rotación que resulta en el [Teorema 8.8](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-dos-reflexiones).

## Grupos de transformaciones: la idea que organiza esta parte

Las rotaciones se componen entre sí y dan rotaciones, la identidad es una rotación (de $0^\circ$) y cada rotación se deshace con otra. Esas tres propiedades aparecen en muchos conjuntos de transformaciones, y tienen nombre.

**Definición 8.12** (grupo de transformaciones). Un conjunto $G$ de transformaciones invertibles del plano es un **grupo** (*group*) si 1. **es cerrado**: si $T_1,T_2\in G$, entonces $T_2\circ T_1\in G$; 2. **tiene identidad**: la transformación $I$ que deja cada punto en su sitio está en $G$; 3. **tiene inversas**: si $T\in G$, entonces $T^{-1}\in G$.

La asociatividad, $(T_3T_2)T_1=T_3(T_2T_1)$, no se pide porque la composición de funciones siempre la cumple.

**Ejemplo 8.13** (grupos y no grupos). Son grupos: las rotaciones alrededor de $O$ ($R_\alpha R_\beta=R_{\alpha+\beta}$, la identidad es $R_0$ y la inversa de $R_\theta$ es $R_{-\theta}$); las traslaciones ($\tau_{\vec u}\tau_{\vec v}=\tau_{\vec u+\vec v}$); las transformaciones lineales invertibles, de $\det\ne0$ (cerrado por el [Teorema 8.11](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-det-producto)); y $\{I,S_\alpha\}$, de dos elementos. **No** es grupo el conjunto de las reflexiones: dos reflexiones dan una rotación, que no es una reflexión (falla ser cerrado). Tampoco lo son las matrices de determinante $2$: el producto de dos de ellas tiene determinante $4$.

*Diagrama: **Un grupo, tres condiciones.** Arriba, las tres propiedades con el ejemplo de las rotaciones. Abajo, a la izquierda, tres conjuntos que son grupos y, a la derecha, dos que no lo son y por qué.* ([ver el diagrama](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#08-diagrama-9))

Con esta palabra se puede plantear la pregunta de toda la parte 4. Cada grupo de transformaciones tiene sus **invariantes** (*invariants*), las propiedades que ninguna de sus transformaciones cambia. Las rotaciones y reflexiones conservan las distancias y los ángulos; las homotecias, solo los ángulos; la cizalla del laboratorio 1 conserva las áreas y el paralelismo, pero no los ángulos. Cuanto más grande es el grupo, menos propiedades sobreviven. El [capítulo 9](https://aaramirez.github.io/mate-geometria/09-isometrias.html) estudia el grupo de las que conservan distancias, el [capítulo 10](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html) el que resulta de juntar las lineales invertibles con las traslaciones y el [capítulo 11](https://aaramirez.github.io/mate-geometria/11-geometria-proyectiva.html) uno todavía mayor. Esa forma de ordenar las geometrías es la idea de Klein del [Definición 10.15](https://aaramirez.github.io/mate-geometria/10-geometria-afin.html#c10-klein). La teoría de grupos propiamente dicha está en [Álgebra abstracta](https://aaramirez.github.io/mate-algebra/temario.html); aquí basta la palabra y sus tres condiciones.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Escribe la matriz de la transformación lineal $T(x,y)=(x+2y,\ 3x-y)$ y calcula $T(1,1)$ y $T(2,-1)$.

**Pista.** Las columnas son $T(\vec e_1)=T(1,0)$ y $T(\vec e_2)=T(0,1)$.

**Solución.** $A=\begin{pmatrix}1&2\\3&-1\end{pmatrix}$. $T(1,1)=(3,2)$ y $T(2,-1)=(0,7)$.

**Ejercicio 8.2** ★☆☆. Escribe $R_{60^\circ}$ y $S_{30^\circ}$ y calcula $R_{60^\circ}(2,0)$ y $S_{30^\circ}(\vec e_1)$.

**Pista.** Con $\theta=60^\circ$, $\cos\theta=\tfrac12$ y $\operatorname{sen}\theta=\tfrac{\sqrt3}2$. Para $S_{30^\circ}$ se usa el ángulo doble, $60^\circ$.

**Solución.** $R_{60^\circ}=\begin{pmatrix}\frac12&-\frac{\sqrt3}2\\ \frac{\sqrt3}2&\frac12\end{pmatrix}$ y $S_{30^\circ}=\begin{pmatrix}\frac12&\frac{\sqrt3}2\\ \frac{\sqrt3}2&-\frac12\end{pmatrix}$. $R_{60^\circ}(2,0)=(1,\sqrt3)$ y $S_{30^\circ}(\vec e_1)=\bigl(\tfrac12,\tfrac{\sqrt3}2\bigr)$.

**Ejercicio 8.3** ★★☆. Decide cuáles son lineales y, en ese caso, da la matriz: (a) $T(x,y)=(x+1,\ y)$; (b) $T(x,y)=(xy,\ y)$; (c) $T(x,y)=(x-y,\ 2x)$.

**Pista.** Una lineal deja el origen fijo y cumple $T(2\vec u)=2T(\vec u)$.

**Solución.** (a) No: $T(0,0)=(1,0)$ (es una traslación). (b) No: $T(2,2)=(4,2)$ pero $2\,T(1,1)=(2,2)$. (c) Sí, con $\begin{pmatrix}1&-1\\2&0\end{pmatrix}$.

**Ejercicio 8.4** ★★☆. Con $A=\begin{pmatrix}1&2\\0&1\end{pmatrix}$ y $B=\begin{pmatrix}1&0\\3&1\end{pmatrix}$, calcula $BA$, $AB$ y sus determinantes. ¿Conmutan?

**Pista.** Cada columna de $BA$ es $B$ por la columna correspondiente de $A$.

**Solución.** $BA=\begin{pmatrix}1&2\\3&7\end{pmatrix}$ y $AB=\begin{pmatrix}7&2\\3&1\end{pmatrix}$. Ambos tienen determinante $1$, igual a $\det A\det B=1\cdot1$. No conmutan.

**Ejercicio 8.5** ★★☆. Se refleja una figura en la recta que forma $20^\circ$ con el eje $x$ y el resultado en la que forma $80^\circ$. ¿Qué transformación resulta? ¿Y si se invierte el orden?

**Pista.** Usa el [Teorema 8.8](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-dos-reflexiones) con $\alpha=20^\circ$ y $\beta=80^\circ$.

**Solución.** $S_{80^\circ}S_{20^\circ}=R_{2(80^\circ-20^\circ)}=R_{120^\circ}$, rotación de $120^\circ$ en sentido antihorario alrededor de $O$. En el otro orden es $R_{-120^\circ}$.

**Ejercicio 8.6** ★★☆. La matriz $M=\begin{pmatrix}3&1\\-1&2\end{pmatrix}$ se aplica al triángulo de referencia. ¿Cuál es el área de la imagen? ¿Se conserva la orientación?

**Pista.** El área del triángulo de referencia es $12$. Multiplícala por $\lvert\det M\rvert$ y mira el signo.

**Solución.** $\det M=3\cdot2-1\cdot(-1)=7$. El área pasa a $12\cdot7=84$, y como $7>0$ la orientación se conserva.

**Ejercicio 8.7** ★★★. Demuestra que $S_\alpha R_\theta S_\alpha=R_{-\theta}$.

**Pista.** Por el [Teorema 8.8](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-dos-reflexiones), $R_\theta=S_{\alpha+\theta/2}S_\alpha$, y $S_\alpha S_\alpha=I$.

**Solución.** $S_\alpha R_\theta S_\alpha=S_\alpha\bigl(S_{\alpha+\theta/2}S_\alpha\bigr)S_\alpha=\bigl(S_\alpha S_{\alpha+\theta/2}\bigr)\bigl(S_\alpha S_\alpha\bigr)=S_\alpha S_{\alpha+\theta/2}=R_{2(\alpha-\alpha-\theta/2)}=R_{-\theta}$. En palabras: reflejar, girar y reflejar de vuelta equivale a girar por el otro lado.

**Ejercicio 8.8** ★★★. Demuestra que las matrices de $2\times2$ con determinante $1$ forman un grupo.

**Pista.** Comprueba las tres condiciones del [Definición 8.12](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-grupo) con el [Teorema 8.11](https://aaramirez.github.io/mate-geometria/08-transformaciones-del-plano.html#c08-det-producto) y la fórmula de la inversa.

**Solución.** Cerrado: $\det(AB)=1\cdot1=1$. Identidad: $\det I=1$. Inversas: $A^{-1}=\tfrac1{\det A}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}=\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$ tiene determinante $da-bc=1$. Son las transformaciones lineales que conservan el área y la orientación; contienen todas las rotaciones y la cizalla $\begin{pmatrix}1&1\\0&1\end{pmatrix}$.

## Con la IA

### Prompt para la IA: Revisar mi matriz

```
Te paso una transformación del plano descrita con palabras (por ejemplo, «reflejar en la recta $y=2x$ y luego ampliar al triple») y la matriz que obtuve. No me des la respuesta: dime si el orden del producto es el correcto, si usé bien el ángulo doble de la reflexión y qué le pasa al área y a la orientación según el determinante.
```

### Prompt para la IA: Gestos que conmutan

```
Dame diez parejas de transformaciones del plano (rotaciones, reflexiones, homotecias, cizallas) y yo te digo cuáles conmutan. Corrige mis respuestas multiplicando las matrices en los dos órdenes y explícame por qué las rotaciones del mismo centro siempre conmutan y las reflexiones casi nunca.
```

## La idea clave

Una transformación lineal del plano queda determinada por lo que hace con los dos vectores de la base: su matriz, cuyas columnas son $T(\vec e_1)$ y $T(\vec e_2)$. Componer es multiplicar matrices (de derecha a izquierda y sin conmutar), el determinante $ad-bc$ es el factor por el que se multiplican las áreas y su signo dice si se conserva la orientación, y las transformaciones que se pueden componer y deshacer forman un grupo.

## Pruébate

### Pruébate

- **¿Qué lugar ocupan en la matriz de una transformación lineal las imágenes de $\vec e_1$ y $\vec e_2$?**
  Respuesta: Son sus columnas: $A=\bigl(T(\vec e_1)\ \ T(\vec e_2)\bigr)$.
- **¿Por qué la traslación no tiene matriz de $2\times2$?**
  Respuesta: No es lineal: lleva el origen a $\vec v\ne\vec0$, y una lineal siempre deja fijo el origen.
- **¿Qué matriz tiene la composición «primero $A$, luego $B$»?**
  Respuesta: $BA$, con $A$ a la derecha porque actúa primero.
- **¿Qué rotación resulta de reflejar en rectas por $O$ a $10^\circ$ y a $40^\circ$, en ese orden?**
  Respuesta: $R_{60^\circ}$, el doble del ángulo entre las rectas.
- **Si $\det A=-4$, ¿qué le pasa al área y a la orientación?**
  Respuesta: El área se multiplica por 4 y la orientación se invierte.
- **¿Por qué las reflexiones solas no forman un grupo?**
  Respuesta: Dos reflexiones dan una rotación, y una rotación no es una reflexión: no es cerrado.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un cuaternión y por qué los videojuegos y la robótica los usan para guardar rotaciones en el espacio?
   Pista: busca «quaternions and spatial rotation».
2. ¿Qué es el bloqueo de cardán (*gimbal lock*) y por qué aparece al describir rotaciones 3D con tres ángulos?
   Pista: busca «gimbal lock Euler angles».
3. ¿Qué es una cizalla y por qué una letra cursiva «falsa» se obtiene aplicando una cizalla horizontal a la letra normal?
   Pista: busca «shear transformation italic font».
4. ¿Qué papel juega el determinante de la matriz de derivadas (el jacobiano) en un cambio de variables de una integral?
   Pista: busca «Jacobian determinant change of variables».
5. ¿Cuántas transformaciones del plano llevan un cuadrado en sí mismo, y qué grupo forman?
   Pista: busca «dihedral group D4 symmetries of a square».

## Para saber más

### Para saber más

- [Linear map](https://en.wikipedia.org/wiki/Linear_map) · la definición y las propiedades de las transformaciones lineales, en inglés
- [Transformation matrix](https://en.wikipedia.org/wiki/Transformation_matrix) · las matrices de rotación, reflexión, homotecia y cizalla en el plano y el espacio, en inglés
- [Linear transformations and matrices, de 3Blue1Brown](https://www.3blue1brown.com/lessons/linear-transformations) · la idea de la matriz como lo que pasa con la base, con animaciones, en inglés
- [The determinant, de 3Blue1Brown](https://www.3blue1brown.com/lessons/determinant) · el determinante como factor de área y de orientación, con animaciones, en inglés
- [matrix() en CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/matrix) · cómo una página web aplica una matriz a un elemento, en inglés
- [Álgebra lineal con NumPy](https://numpy.org/doc/stable/reference/routines.linalg.html) · matmul, det, inv y las demás funciones que usa la práctica, en inglés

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
