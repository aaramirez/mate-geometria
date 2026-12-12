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
