# Guion de exposición: representación binaria, permutaciones y fundamento de COX

Las indicaciones entre paréntesis señalan qué mostrar durante la exposición. Los ejemplos de cinco destinos son didácticos; los identificadores del centro [4, 7, 2] corresponden a la diapositiva de Lima.

## Guion para explicar la diapositiva

“En esta diapositiva buscamos explicar por qué representamos nuestros itinerarios mediante permutaciones y qué conserva el operador Copy Order Crossover, o COX. En Lima tenemos veinte museos y queremos decidir en qué orden visitarlos. Cada candidato contiene los mismos destinos, pero cambia su secuencia. Ese cambio modifica los traslados y, por tanto, la distancia, el tiempo y el costo del recorrido. Necesitamos combinar dos rutas sin repetir museos ni dejar alguno fuera. Para entender la elección de COX, primero podemos compararla con la representación binaria que hemos estudiado en clase.”

“En una representación binaria, el cromosoma es una secuencia de ceros y unos. Cada posición contiene un bit y su significado lo establece la decodificación. Por ejemplo, si interpretamos `101` como un entero binario sin signo, representa el número cinco. Si utilizamos esos bits para codificar una variable real, debemos aplicar la transformación correspondiente al intervalo del problema. Por eso, el significado de un cromosoma no depende solamente de sus símbolos: también depende de cómo los interpretamos y de qué soluciones admite el problema.”

“En nuestra representación, cada gen contiene directamente el identificador de un museo y su posición indica el orden de visita. El cromosoma [1, 4, 7, 2] significa empezar en el destino 1, seguir al 4, después al 7 y terminar en el 2. Los números funcionan como etiquetas. El museo 7 no tiene siete unidades de distancia ni una aptitud mayor que el museo 4 por tener un identificador más grande. Lo que se evalúa es el recorrido que determina la secuencia. En Goldberg, la página impresa 170 presenta esta representación por permutaciones para el TSP, y la 171 explica que su evaluación depende del orden.”

“Podríamos escribir los identificadores utilizando bits, pero todavía tendríamos que respetar la condición de visitar cada museo exactamente una vez. Consideremos un ejemplo pequeño de cinco destinos. El recorrido [1, 2, 3, 4, 5] se puede escribir con tres bits por identificador como `001 010 011 100 101`. Si cambiamos el último bit del bloque `100`, el destino 4 se convierte en el 5 y obtenemos [1, 2, 3, 5, 5]. La cadena sigue conteniendo solamente ceros y unos, pero la ruta repite el museo 5 y omite el 4. La validez del alfabeto binario no garantiza la validez del itinerario.”

“El mismo cuidado se necesita con el cruzamiento. Si tomamos dos rutas válidas, [1, 2 | 3, 4, 5] y [1, 4 | 5, 2, 3], y simplemente intercambiamos sus colas, aparecen [1, 2, 5, 2, 3] y [1, 4, 3, 4, 5]. El primer hijo repite el destino 2 y el segundo repite el 4. Esto ocurre incluso si el corte respeta los límites entre los códigos binarios de cada museo. Por eso, para una permutación necesitamos operadores que conserven la aparición única de los identificadores o algún procedimiento de reparación o decodificación que imponga esa condición.”

“La comparación también se puede hacer con los esquemas binarios. En clase, un esquema como `1*0**` describe cadenas con un uno en la primera posición y un cero en la tercera. Los asteriscos permiten cualquier bit en las demás posiciones. Ese esquema tiene orden dos porque fija dos bits, y longitud definitoria dos porque la última posición fija es la tres y la primera es la uno. En una ruta, nos interesa estudiar qué posiciones y relaciones de orden mantienen determinados museos. Por ejemplo, que el destino 4 sea seguido por el 7 y después por el 2. Ambos análisis permiten estudiar estructuras presentes en los cromosomas, pero debemos definir la estructura y analizar el operador que realmente utilizamos. La fórmula clásica de supervivencia bajo cruce binario de un punto no se traslada automáticamente a COX.”

“(Señalar la fórmula de la izquierda). Goldberg estudia la distribución de las posiciones de genes de interés en una permutación aleatoria en la página impresa 175, que corresponde a la 193 del PDF. Nuestra diapositiva utiliza una derivación combinatoria basada en esa idea y adaptada al inicio fijo de nuestro recorrido. La pregunta es la siguiente: si fijamos de antemano ciertos museos y permutamos uniformemente las posiciones libres, ¿con qué probabilidad quedarán separados por una longitud determinada? Este cálculo ayuda a comprender una agrupación dentro del cromosoma.”

\[
P(D=\delta)=
\frac{(\ell-\delta)\binom{\delta-1}{o-2}}
{\binom{\ell}{o}}.
\]

“Aquí, P significa probabilidad. La letra ele, \(\ell\), cuenta las posiciones libres. En Lima vale diecinueve porque el destino 1, MALI, permanece fijo al comienzo de una ruta de veinte museos. La letra o, \(o\), cuenta los museos concretos que estamos estudiando; no es el número cero. D es una variable que mide la posición del último de esos museos menos la posición del primero. En esta expresión, D mide separación dentro del cromosoma, no kilómetros. Delta, \(\delta\), es el valor específico de esa separación cuya probabilidad queremos calcular. La expresión se utiliza para dos o más museos de interés, con \(2\le o\le\ell\) y \(o-1\le\delta\le\ell-1\). Los museos estudiados pertenecen a la cola y no incluyen el inicio fijo.”

“(Señalar los tres genes dorados). En el ejemplo, los museos [4, 7, 2] ocupan las posiciones siete, ocho y nueve del cromosoma completo. La longitud definitoria es \(9-7=2\). Tenemos tres museos, pero una separación de dos posiciones entre los extremos. Si esos mismos destinos ocuparan las posiciones siete, nueve y doce, la separación sería \(12-7=5\). Si numeramos únicamente la cola, todas esas posiciones disminuyen en uno, pero la diferencia entre la última y la primera permanece igual. Así podemos aplicar el conteo a las diecinueve posiciones libres.”

“Para leer la fórmula, comenzamos por el denominador. La combinación \(\binom{\ell}{o}\) cuenta todos los conjuntos de posiciones que podrían ocupar los museos de interés. Se lee ‘combinaciones de ele elementos tomados de o en o’. En el numerador, \(\ell-\delta\) cuenta las ubicaciones posibles del primer extremo cuando el último debe estar exactamente delta posiciones después. Entre esos extremos quedan \(\delta-1\) posiciones interiores. Como dos museos ya ocupan los extremos, faltan \(o-2\) museos por ubicar dentro. La combinación \(\binom{\delta-1}{o-2}\) cuenta esas posibilidades. Multiplicamos para contar los casos favorables y dividimos entre todos los conjuntos de posiciones posibles. El supuesto uniforme permite dar el mismo peso a cada conjunto de posiciones.”

“En nuestro ejemplo fijamos tres museos, por lo que \(o=3\), y preguntamos por posiciones consecutivas, de modo que \(\delta=2\). Con diecinueve posiciones libres existen \(\binom{19}{3}=969\) conjuntos posibles de tres posiciones. Los conjuntos consecutivos son [1, 2, 3], [2, 3, 4] y así sucesivamente hasta [17, 18, 19]. Hay diecisiete casos favorables. La posición interior queda determinada porque solo existe una posición entre los extremos. Por eso obtenemos el siguiente resultado.”

\[
P(D=2)=
\frac{(19-2)\binom{1}{1}}{\binom{19}{3}}
=\frac{17}{969}
\approx 1.75\,\%.
\]

“El 1,75 % corresponde a tres museos concretos que quedan consecutivos en cualquier orden, bajo una permutación uniforme de la cola. Incluye tanto [4, 7, 2] como [2, 4, 7] y los demás órdenes de esos tres identificadores. No corresponde exclusivamente a la secuencia [4, 7, 2]. Tampoco es la probabilidad de que COX mejore el fitness ni la probabilidad de que copie el centro. Los padres seleccionados y los hijos de COX no siguen necesariamente este modelo uniforme. El cálculo es una referencia para estudiar agrupaciones; la conservación del centro se demuestra examinando el operador.”

“(Señalar Padre propio e Hijo 1). En esta demostración hacemos cortes después de las posiciones seis y nueve. Los bloques son izquierda, centro y derecha, y el centro contiene [4, 7, 2]. COX copia ese bloque en las mismas posiciones del hijo. Por tanto, conserva sus identificadores, su orden y su longitud definitoria, que sigue siendo dos. Los cortes se han elegido para que el ejemplo tenga tres museos centrales; no significa que todos los cruces de la ejecución tengan siempre un centro de tres genes. Una vez elegidos los padres y los cortes, copiar el centro es una propiedad del operador.”

“Los extremos se construyen utilizando el orden del otro padre. La izquierda del padre propio es [1, 19, 16, 15, 10, 8]. Si buscamos esos mismos identificadores en el otro padre, aparecen en el orden [1, 16, 19, 15, 10, 8]. Esa será la izquierda del hijo. El extremo derecho mantiene sus propios identificadores y se reordena por separado con el mismo criterio. Después concatenamos izquierda reordenada, centro conservado y derecha reordenada. Para generar el segundo hijo intercambiamos los papeles de los padres y mantenemos los cortes. Por eso el nombre correcto es Copy Order Crossover: copiamos el centro y utilizamos información de orden para los extremos.”

“La validez del hijo se demuestra a partir de los bloques. Izquierda, centro y derecha contienen conjuntos disjuntos de identificadores, y su unión reúne todos los museos. Reordenar un extremo no introduce ni elimina elementos; copiar el centro tampoco. La concatenación mantiene exactamente una aparición de cada destino. El inicio también queda fijo: el destino 1 pertenece al bloque izquierdo y aparece primero en ambos padres, así que permanece primero cuando ordenamos según el otro padre. Ese es el significado de la comprobación que muestra la diapositiva: veinte identificadores distintos, inicio 1 y centro intacto.”

“Conservar [4, 7, 2] tiene una consecuencia concreta sobre el recorrido. Mantiene los tramos dirigidos 4 hacia 7 y 7 hacia 2. Como las matrices no cambian durante la ejecución, se mantienen las contribuciones de esos dos tramos a la distancia, al tiempo y al costo. Las conexiones que entran y salen del bloque pueden cambiar, igual que las de los extremos. Por eso necesitamos evaluar el hijo completo. Seleccionar un padre con buen fitness no demuestra que cada fragmento suyo sea bueno por separado. COX permite conservar una estructura y explorar otras conexiones, pero el efecto final depende del recorrido completo.”

“La elección de la representación y del operador responde a la decisión que estamos optimizando. El genotipo es una permutación de identificadores porque buscamos un orden de visita con aparición única de cada museo. COX trabaja directamente sobre esa estructura y conserva su validez. Una codificación binaria también podría utilizarse con reglas apropiadas de decodificación, reparación u operadores, pero ese sería otro diseño del algoritmo. Después de generar los hijos, la función de fitness determina su calidad y el reemplazo decide cuáles continúan. Esta diapositiva justifica cómo conservamos estructura y factibilidad de visita única; la mejora del fitness debe analizarse con la evaluación y el mecanismo de selección de supervivientes.”

## Comparación para estudiar antes de exponer

| Aspecto | Representación binaria | Permutación de destinos utilizada |
|---|---|---|
| Símbolos del genotipo | Bits 0 y 1. | Identificadores de museos. |
| Significado | Lo establece la decodificación: puede representar decisiones, enteros u otras variables. | El valor identifica un museo y su posición establece cuándo se visita. |
| Repeticiones | Se pueden repetir bits; las restricciones adicionales dependen del problema. | Cada identificador debe aparecer exactamente una vez. |
| Cruce simple | Produce nuevas cadenas de bits; eso no garantiza cumplir restricciones externas del problema. | Intercambiar colas directamente puede repetir y omitir destinos. |
| Mutación ilustrativa | Cambiar un bit modifica la información decodificada. | Intercambiar posiciones modifica el orden sin cambiar el conjunto de destinos. |
| Estructura estudiada | Un esquema binario fija bits y deja otras posiciones libres. | Podemos estudiar posiciones, orden relativo y conexiones entre destinos. |
| Operador usado en Atlas | No se aplica un cruce binario al genotipo. | COX copia el centro y reordena cada extremo según el otro padre. |
| Evaluación | Se evalúa la solución decodificada. | Se suman los tramos del itinerario y se calcula el fitness. |

La comparación se refiere a la representación conceptual y a sus operadores. En una computadora, los identificadores enteros también se almacenan mediante bits. Eso no convierte a COX en un cruzamiento binario: el algoritmo interpreta y reordena identificadores completos.

## Ejemplo didáctico de cruce simple que produce rutas inválidas

Cada grupo de tres bits representa un identificador entre 1 y 5. La barra señala el mismo corte, después del segundo destino, en ambos padres.

```text
Padre 1: 001 010 | 011 100 101  ->  [1, 2 | 3, 4, 5]
Padre 2: 001 100 | 101 010 011  ->  [1, 4 | 5, 2, 3]

Hijo 1:  001 010 | 101 010 011  ->  [1, 2, 5, 2, 3]
Hijo 2:  001 100 | 011 100 101  ->  [1, 4, 3, 4, 5]
```

El primer hijo repite 2 y omite 4. El segundo repite 4 y omite 2. Las cadenas binarias están bien formadas y los cortes respetan identificadores completos, pero los resultados no son permutaciones del conjunto de destinos. Escribir los IDs en binario no resuelve por sí mismo la restricción de visita única.

## Respuestas para posibles preguntas del profesor

**¿Un algoritmo genético tiene que trabajar con ceros y unos?** La representación debe definir cómo se codifican las soluciones y qué operadores las transforman. Goldberg presenta explícitamente permutaciones para el TSP en las pp. 170–171. En nuestro problema, el genotipo contiene identificadores y la búsqueda modifica su orden.

**¿Por qué no usar un bit por museo?** Un bit por museo puede representar inclusión o exclusión, pero no establece por sí solo el orden de visita. Si los veinte bits fueran uno, indicaría que se incluyen todos los destinos; todavía faltaría decidir su secuencia. Esa codificación podría formar parte de un modelo que también elija qué destinos visitar, acompañado de una representación del orden, pero no es la decisión implementada aquí.

**¿Podríamos codificar cada ID en binario?** Sí. Para los identificadores del 1 al 20, cinco bits permiten representar cada uno, ya que cuatro bits solo proporcionan dieciséis patrones y cinco proporcionan treinta y dos. Sin embargo, asignar bloques binarios independientes no garantiza que todos los IDs sean válidos ni distintos. Habría que imponer esas condiciones mediante el diseño de la codificación, su decodificación, reparaciones u operadores apropiados. Esa alternativa no está implementada en Atlas.

**¿Conservar un grupo significa que mejorará el fitness?** No necesariamente. En el ejemplo se conservan dos conexiones internas, pero pueden cambiar las demás y empeorar el total. Se demuestra que el hijo mantiene una ruta válida y cierta estructura del padre; su calidad se determina al evaluarlo.

**¿El 1,75 % es la probabilidad de obtener ese hijo?** No. Es la probabilidad de que tres destinos concretos, fijados antes del sorteo, ocupen posiciones consecutivas en cualquier orden bajo una cola uniformemente permutada. No calcula la probabilidad de producir un hijo específico, de mejorar ni de alcanzar el óptimo.

## Fuentes y alcance de la fórmula

- [Goldberg (1989), *Genetic Algorithms in Search, Optimization, and Machine Learning*](/home/sergi/Documents/semesters/nine/dl/evo/Goldberg_Genetic_Algorithms_in_Search.pdf): pp. impresas **170–171**, páginas **188–189 del PDF**, para representación por permutaciones y dependencia del orden; pp. **175–179**, páginas **193–197 del PDF**, para teoría de reordenamiento y esquemas de orden. La discusión binaria de pertenencia, orden y longitud definitoria aparece en las pp. **28–29**, páginas **46–47 del PDF**.
- [Şehab y Turan (2024), *An enhanced genetic algorithm solution for itinerary recommendation considering various constraints*](/home/sergi/Documents/semesters/nine/dl/evo/proyecto/peerj-cs-10-2340.pdf): p. **10**, Figura 5, para cromosoma con identificadores sin repetición; pp. **18–20**, para descripción y ejemplo de COX.
- [*A Comparative Study of Adaptive Crossover Operators for Genetic Algorithms to Resolve the Traveling Salesman Problem*](/home/sergi/Documents/semesters/nine/dl/evo/1203.3097v1.pdf): p. impresa **52**, página **4 del PDF**, sección **4.1**, para representación del recorrido mediante un arreglo de enteros.
- [Operadores de la implementación](/home/sergi/Documents/semesters/nine/dl/evo/atlas-ga-lima/src/algorithm/operators.js): `copyOrder` y `crossover` muestran cómo se reordenan los extremos y se copia el centro. El ejemplo de tres genes usa cortes didácticos sobre los padres de la ejecución guardada.

La fórmula mostrada en la diapositiva es una derivación de conteo con la convención \(D=\text{última posición}-\text{primera posición}\). No se presenta como una transcripción literal de la expresión impresa en Goldberg p. 175. Esa expresión utiliza una forma de conteo con ancho inclusivo y muestra \(\binom{\ell}{\delta}\) en el denominador, que no normaliza en general como distribución. Para un ancho inclusivo \(s=D+1\), el conteo de posiciones es:

\[
P(D=s-1)=
\frac{(\ell-s+1)\binom{s-2}{o-2}}
{\binom{\ell}{o}}.
\]

Al sustituir \(s=\delta+1\), se obtiene la fórmula explicada en el guion. Este conteo estudia dónde quedan los museos de interés bajo un orden uniforme; no modela la supervivencia de un esquema bajo COX ni prueba convergencia del algoritmo.
