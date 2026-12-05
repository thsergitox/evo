# Guion · Diapositivas 13, 15 y 16

Solo ejecución del algoritmo, demostración del fitness y supervivencia de esquemas con COX. Se conservan las explicaciones, fórmulas y fuentes del guion completo.

### Diapositiva 13 · Código y ejecución en vivo

**En pantalla.** Código Python completo a la izquierda. A la derecha: controles, explicación del paso, posiciones del cromosoma, fitness y mapa. La casilla pequeña es la posición de visita y el número grande es el ID del destino; un museo no cambia de coordenadas cuando se reordena la ruta.

**Decir.** “Ahora ejecutaremos el algoritmo. El primer clic inicializa cien rutas: conserva el inicio y baraja los destinos restantes. El segundo evalúa sus tres matrices, calcula el fitness y ordena la población. Las líneas resaltadas muestran la función que corresponde a esa operación. No estamos mostrando una animación prefabricada: el estado se calcula aquí, con los datos del caso seleccionado.”

**Demostrar el orden.** Pulsar de nuevo para el torneo: se sortean veinte candidatos y se eligen dos planes distintos. El siguiente paso aplica COX y muestra el primer hijo comparado con su padre; el centro dorado permanece intacto. Se repite selección y cruce para cincuenta parejas. Solo después se mutan los cien descendientes, se evalúan y se reemplaza la población con Top₁₀₀ de los doscientos candidatos. La etiqueta de pareja o hijo indica en qué repetición estamos: no confundimos una operación con una generación completa.

**Decir al ejecutar todo.** “Este botón continúa desde el estado actual hasta cien generaciones. Podemos pausarlo sin volver a sortear los pasos anteriores. La curva azul muestra la mejor aptitud y la verde discontinua el promedio, desde la evaluación inicial en la generación cero. Su forma proviene de los cálculos. Si se aplana, lo observamos; no lo imponemos. El mejor valor y el promedio no disminuyen por el reemplazo elitista, aunque cada hijo pueda empeorar.”

**Distinguir los entornos.** El panel muestra el archivo Python íntegro y descargable, pero el cálculo interactivo utiliza un motor JavaScript equivalente que se ejecuta localmente. El laboratorio genera una población nueva; `python3 algorithm.py experiment.json` carga la población inicial guardada del JSON. Ambos respetan el mismo orden de operadores y función objetivo, pero sus generadores aleatorios y poblaciones de partida pueden diferir. No se afirma igualdad de resultados ni reproducción exacta de la traza guardada de la diapositiva 11.

**Cuidado.** Reiniciar prepara una nueva corrida; Paso a paso realiza su inicialización. No se fija semilla ni se alteran las matrices. Una meseta en cien generaciones no demuestra un óptimo global. Terminada la ejecución, relacionar el reemplazo con la prueba de la diapositiva 15 y la conservación del centro con la diapositiva 16.

---

## Guion ampliado de cierre · Demostración del fitness

### Diapositiva 15 · Conservar lo mejor y mejorar cuando aparece una ruta superior

**En pantalla.** Mostrar la regla de reemplazo, la igualdad del mejor fitness, la ganancia y la tabla de ejemplos. Este cierre amplía el bloque de la Persona 3; su duración se puede ensayar por separado. Los valores de la tabla son didácticos. La fuente del principio elitista es Goldberg (1989), página impresa 115, página 133 del PDF, apartado “De Jong and Function Optimization”. La demostración siguiente se adapta al código de Atlas; no es una transcripción de una ecuación del libro.

“En esta diapositiva queremos responder una pregunta concreta: ¿qué podemos demostrar sobre el fitness a medida que avanza nuestro algoritmo? Nuestro objetivo es encontrar un orden de visita con una evaluación cada vez mayor. Cada individuo es una ruta completa que contiene todos los destinos una sola vez y mantiene el lugar de inicio. La función \(F(x)\) asigna una puntuación a la ruta \(x\), considerando el presupuesto, el costo de los traslados, la distancia y el tiempo normalizados. Durante una ejecución mantenemos las mismas matrices, el mismo presupuesto y la misma función de evaluación. Esto es necesario para comparar generaciones: si cambiáramos la regla con la que calificamos las rutas, dos puntuaciones de momentos distintos ya no tendrían el mismo significado. La propiedad que vamos a demostrar se refiere al mejor fitness de la población.”

“La base conceptual está en Goldberg, página 115. Allí se presenta el modelo elitista R2 de De Jong, cuya idea consiste en conservar al mejor individuo cuando podría perderse al pasar a la siguiente generación. Nuestro programa aplica ese principio mediante una competencia entre padres e hijos. El torneo elige los padres, COX combina sus órdenes de visita y la mutación puede introducir intercambios. Estos operadores producen nuevos candidatos, pero un candidato también puede resultar peor. El reemplazo es el paso que evita perder la mejor puntuación disponible. Por eso la demostración debe apoyarse en cómo elegimos a los supervivientes.”

“Leamos ahora la primera fórmula: \(P_{t+1}=\operatorname{Top}_{100}(P_t\uplus O_t)\). La letra \(t\) representa el número de generación; \(t+1\) es la siguiente. \(P_t\) representa la población actual de cien rutas, que aquí llamamos padres. \(O_t\) representa los cien hijos después del cruce y de la mutación. El símbolo \(\uplus\) indica que concatenamos ambas listas, conservando las repeticiones si existen. Tenemos, por tanto, doscientos candidatos. \(\operatorname{Top}_{100}\) significa ordenar esos candidatos por fitness de mayor a menor y conservar los cien primeros. El resultado es \(P_{t+1}\), la nueva población. El número cien corresponde al tamaño de población que utiliza esta implementación; el mismo razonamiento funcionaría con cualquier tamaño positivo \(N\) si conserváramos los \(N\) mejores.”

“Para expresar qué ocurre con la mejor puntuación definimos dos cantidades. La primera es \(b_t=\max_{x\in P_t}F(x)\): \(b_t\) es el mayor fitness entre los padres. En esa expresión, \(x\in P_t\) significa que recorremos los individuos de la población y \(\max\) significa que elegimos la puntuación más alta. La segunda cantidad es \(y_t=\max_{x\in O_t}F(x)\), el mayor fitness entre los hijos ya mutados. Tanto \(b_t\) como \(y_t\) son números, no rutas ni promedios. La ruta que logra ese máximo puede cambiar y también puede haber varias rutas empatadas. Para la prueba basta con conservar al menos una que alcance la mejor puntuación.”

“La demostración parte de una observación: el mejor padre sigue presente entre los doscientos candidatos. No lo eliminamos antes de evaluar a los hijos. El candidato con mayor fitness de toda la lista combinada debe pertenecer a uno de los dos grupos; por tanto, su puntuación es exactamente \(\max(b_t,y_t)\). Al conservar los cien candidatos con mayor fitness, necesariamente conservamos ese máximo. Así obtenemos \(b_{t+1}=\max(b_t,y_t)\). Como el máximo entre dos números nunca es menor que el primero, concluimos \(b_{t+1}\ge b_t\). Se lee: el mejor fitness de la siguiente generación es mayor o igual que el mejor fitness de la actual. La igualdad está permitida, de modo que también hemos explicado por qué la curva puede presentar mesetas. El argumento funciona incluso cuando hay fitness negativos, porque ordenar de mayor a menor sigue siendo una comparación válida.”

“Para distinguir una mejora de un empate introducimos la ganancia \(\Delta b_t=b_{t+1}-b_t\). La letra griega delta, \(\Delta\), indica un cambio; aquí restamos la mejor puntuación anterior de la nueva. Sustituyendo la igualdad que acabamos de demostrar obtenemos \(\Delta b_t=\max(0,y_t-b_t)\). Hay dos casos. Si el mejor hijo supera al mejor padre, la diferencia \(y_t-b_t\) es positiva y la conservamos. Si el mejor hijo empata o queda por debajo, la ganancia es cero porque mantenemos el mejor valor anterior. Por eso podemos afirmar una condición exacta: \(b_{t+1}>b_t\) si y solo si \(y_t>b_t\). No hace falta que todos los hijos mejoren; basta con que al menos uno supere al mejor padre.”

“Veamos la tabla con valores didácticos. Si el mejor padre tiene fitness \(0.10\) y el mejor hijo alcanza \(0.12\), el nuevo mejor será \(0.12\) y la ganancia será \(0.02\). Si el mejor padre tiene \(0.10\) y los hijos solo llegan a \(0.08\), la nueva población conserva un individuo con \(0.10\), de modo que no hay retroceso. El tercer ejemplo muestra por qué esto también funciona con números negativos: pasar de \(-0.02\) a \(-0.01\) constituye una mejora de \(0.01\), porque \(-0.01\) es mayor. Estos ejemplos explican la regla; no son resultados adicionales de nuestra corrida. La prueba conserva el mejor valor, aunque un individuo particular pueda empeorar al cruzarse o mutar.”

“Podemos dar un paso más y hablar de mejora esperada, pero tenemos que declarar una condición. Dado todo el estado actual del algoritmo, incluyendo la población y la tasa de mutación vigente, sea \(\varepsilon>0\) una ganancia de referencia. La letra griega épsilon, \(\varepsilon\), representa cuánto exigimos superar al mejor fitness actual. Sea \(q_t\) la probabilidad de que los operadores generen al menos un hijo con fitness mayor o igual que \(b_t+\varepsilon\). El subíndice \(t\) recuerda que esa probabilidad puede cambiar entre generaciones. No hemos calculado un valor de \(q_t\) para nuestra corrida ni lo suponemos positivo para toda población. Tampoco es la tasa de mutación \(\mu\), ni la probabilidad \(\mu^n\) de activar una fila de intercambios.”

“Con esas definiciones, la expresión \(\mathbb E[\Delta b_t\mid\text{estado actual}]\ge q_t\varepsilon\) se entiende por dos casos. El símbolo \(\mathbb E\) representa una esperanza matemática: el promedio probabilístico de la ganancia sobre las posibles continuaciones del estado actual. La barra vertical significa ‘condicionado al estado actual’. En el evento favorable, cuya probabilidad es \(q_t\), la ganancia es al menos \(\varepsilon\). Fuera de ese evento, la ganancia sigue siendo al menos cero gracias al elitismo. Si llamamos \(I_t\) al indicador que vale uno cuando ocurre ese evento y cero cuando no ocurre, tenemos \(\Delta b_t\ge\varepsilon I_t\). Al tomar esperanza condicional, el promedio de ese indicador es precisamente \(q_t\), y queda la cota \(q_t\varepsilon\). Si \(q_t>0\) y \(\varepsilon>0\), ese producto es positivo y la mejora esperada también lo es. Es una conclusión condicional; no permite afirmar que cada ejecución mejore en cada generación.”

“Nuestra conclusión es que el algoritmo conserva la mejor puntuación alcanzada y la aumenta cuando descubre un descendiente superior. COX y la mutación aportan candidatos; la evaluación determina su calidad y el reemplazo elitista conserva las mejoras. El principio de conservación se apoya en Goldberg y la igualdad se demuestra a partir del reemplazo que ejecuta nuestro código. La curva puede quedarse constante porque no apareció una alternativa superior, y esa meseta no demuestra por sí misma que se haya alcanzado el óptimo global. Podemos defender matemáticamente la no disminución del mejor fitness y describir exactamente cuándo ocurre una mejora estricta; para garantizar que se llegará al óptimo harían falta condiciones adicionales de exploración que aquí no estamos suponiendo.”

### Ampliación formal · Hipótesis, dominación y convergencia

La notación numérica siguiente ilustra Lima (n = 20, s = 1); en la web se adapta al caso seleccionado. Las demostraciones valen para cualquier n y N que satisfagan las hipótesis. Las fórmulas son deducciones para el programa; Goldberg p. 115 respalda el principio elitista.

#### Hipótesis: dominio finito y una evaluación fija

Una ruta es una permutación de 20 destinos con inicio 1. Las matrices y B no cambian. Exigimos B, Dmáx y Tmáx positivos y A(x) > 0 en toda ruta admitida; así F(x) es real y finito, aunque pueda ser negativo.

D(x), T(x) y C(x) suman los n − 1 traslados de la ruta abierta. Dmáx y Tmáx son los máximos de sus matrices; B es el presupuesto. La existencia de un máximo global se deduce de la finitud, no del éxito del algoritmo.

\[
\Omega_s=\{x\in\mathfrak S_n:x_1=s\},\quad |\Omega_s|=(n-1)!=19!
\]

\[
A(x)=\frac{D(x)}{D_{\max}}+\frac{T(x)}{T_{\max}}>0,\quad F(x)=\frac{1-C(x)/B}{A(x)}
\]

\[
\mathcal V=F(\Omega_s),\quad F^*=\max_{x\in\Omega_s}F(x)\in\mathbb R
\]

𝔖ₙ es el conjunto de permutaciones; Ωₛ, las que empiezan en s. 𝒱 es el conjunto finito de valores posibles de fitness. No se exige F(x) ≥ 0.

#### Prueba: dominación de cada posición y del promedio

Ordenemos los N = 100 fitness de los padres como r₁ ≥ ⋯ ≥ r_N. N es el tamaño de población; n es la cantidad de destinos. Llamemos zᵢ al i-ésimo mayor fitness de los supervivientes. Toda suma sobre Pₜ ⊎ Oₜ cuenta las ocurrencias con multiplicidad, incluidas las rutas repetidas.

Para cada i ya existen i padres con fitness ≥ rᵢ. Esos padres pertenecen a la lista combinada; por tanto, su i-ésimo mayor valor no puede ser menor que rᵢ. Esta prueba vale para cada realización de los hijos, sin suponer independencia ni una distribución particular.

\[
r_1\ge\cdots\ge r_N,\quad P_{t+1}=\operatorname{Top}_N(P_t\uplus O_t)
\]

\[
\sum_{x\in P_t\uplus O_t}\mathbf1_{\{F(x)\ge r_i\}}\ge i\ \Longrightarrow\ z_i\ge r_i\quad(1\le i\le N)
\]

\[
\bar F_{t+1}-\bar F_t=\frac1N\sum_{i=1}^N(z_i-r_i)\ge0
\]

\[
b_{t+1}=\max(b_t,y_t),\qquad\Delta b_t=(y_t-b_t)_+
\]

\[
\Delta b_t>0\iff y_t>b_t,\quad\bar F_{t+1}>\bar F_t\iff y_t>c_t
\]

bₜ = r₁, cₜ = r_N y yₜ es el mejor hijo. (u)₊ = max(0,u). Si yₜ > cₜ, reemplazar al peor padre por ese hijo ya aumenta la suma y Top_N no puede hacerlo peor. Si yₜ ≤ cₜ, los N padres siguen siendo una selección óptima y la suma no cambia. El promedio puede mejorar sin que cambie el máximo; la identidad de las rutas también puede cambiar.

#### Esperanza: identidad exacta y condición de mejora

ℱₜ representa toda la información disponible antes de generar los hijos: población, matrices, presupuesto y tasa de mutación vigente. Yₜ es el mejor fitness de los hijos como variable aleatoria; yₜ es su valor observado. Condicionamos a ℱₜ para no suponer una probabilidad fija entre generaciones.

Como la ganancia es no negativa y toma valores en un conjunto finito, su esperanza es positiva exactamente cuando hay probabilidad positiva de una mejora estricta. Para ε > 0 fijado, qₜ(ε) mide la probabilidad de ganar al menos ε.

\[
\mathbb E[\Delta b_t\mid\mathcal F_t]=\sum_{\substack{v\in\mathcal V\\v>b_t}}(v-b_t)\,P(Y_t=v\mid\mathcal F_t)
\]

\[
\mathbb E[\Delta b_t\mid\mathcal F_t]>0\iff P(Y_t>b_t\mid\mathcal F_t)>0
\]

\[
q_t(\varepsilon)=P(Y_t\ge b_t+\varepsilon\mid\mathcal F_t),\quad I_t=\mathbf1_{\{Y_t\ge b_t+\varepsilon\}}
\]

\[
\Delta b_t\ge\varepsilon I_t\ \Longrightarrow\ \mathbb E[\Delta b_t\mid\mathcal F_t]\ge\varepsilon q_t(\varepsilon)
\]

Iₜ vale 1 si ocurre ese evento y 0 en otro caso. La esperanza del indicador, condicionada a ℱₜ, es qₜ(ε). La cota es estrictamente positiva si qₜ(ε) > 0. Esa accesibilidad no está demostrada para toda población; qₜ no es μ ni μⁿ.

#### Convergencia: qué se demuestra y qué queda abierto

Si prolongáramos el ciclo indefinidamente, el mejor valor sería no decreciente, acotado por F* y perteneciente al conjunto finito 𝒱. Por ello solo puede experimentar un número finito de aumentos estrictos. En cada trayectoria termina siendo constante, aunque no conocemos de antemano la generación de estabilización.

El límite de valores no implica que la población completa se vuelva constante. Tampoco implica b∞ = F*: pueden faltar transiciones capaces de generar una ruta superior. Cien generaciones no certifican ni estabilización definitiva ni optimalidad.

\[
b_t\le b_{t+1}\le F^*,\quad b_t\in\mathcal V,\quad |\mathcal V|\le(n-1)!
\]

\[
\#\{t:b_{t+1}>b_t\}\le|\mathcal V|-1
\]

\[
\exists\,T<\infty:\quad b_t=b_\infty\le F^*\quad\forall t\ge T
\]

T puede depender de la trayectoria aleatoria. La cota cuenta aumentos estrictos, no generaciones de espera. Estas son deducciones para nuestro reemplazo; Goldberg p. 115 aporta el principio de conservación elitista, no una prueba específica de COX.

---

## Guion ampliado de cierre · Supervivencia de esquemas con COX

### Diapositiva 16 · Un centro intacto y un esquema que sobrevive

**En pantalla.** Mostrar el esquema posicional del padre real, las dos rutas parentales y el hijo cuyo centro procede del primer padre. El ejemplo usa un centro de tres destinos. El porcentaje es una cota matemática calculada con la distribución de cortes del programa; no es una frecuencia de éxito medida. Los desplegables desarrollan la definición, la condición suficiente, la probabilidad total y la cuenta de los cortes. Este guion amplía el cierre de la Persona 3 y puede ensayarse después de la demostración del fitness.

### 1. Qué pregunta responde esta prueba

“En la diapositiva anterior demostramos que el reemplazo conserva o mejora la mejor puntuación de la población. Ahora hacemos una pregunta diferente: cuando cruzamos dos rutas, ¿qué información de uno de los padres podemos garantizar que se conserve en un hijo? Una ruta puede cambiar su evaluación aunque conserve algunas posiciones. También puede mejorar aunque pierda esas posiciones. Por eso necesitamos definir exactamente qué información estamos siguiendo. En esta prueba seguimos un esquema: una condición que exige ciertos destinos en determinadas posiciones de la ruta. Después calculamos una cota inferior para la probabilidad de que el cruce conserve esa condición.”

“La diferencia entre una garantía condicional y una probabilidad es fundamental. Si los cortes encierran todas las posiciones que nos interesan, la copia del centro garantiza su conservación. Pero los cortes se sortean y no siempre encierran esas posiciones. Calcularemos la probabilidad de ese evento favorable. Esa probabilidad será una cota de supervivencia, porque también podrían existir otros cortes que conserven el esquema. No vamos a tratar como destrucción todos los casos que no hemos analizado.”

### 2. Qué tomamos de Goldberg y Lingle

“La referencia histórica es Goldberg y Lingle, en el trabajo *Alleles, loci, and the traveling salesman problem*, publicado en 1985. En las páginas impresas 156 y 157, páginas 163 y 164 del PDF de las actas, presentan esquemas de ordenación, u o-schemata, y estudian su supervivencia bajo PMX. Estos esquemas fijan elementos de una permutación en posiciones concretas. El análisis separa casos según la ubicación del esquema respecto al tramo de cruce y utiliza probabilidades condicionales. Esa separación es el método matemático que recuperamos aquí.”

“El operador de aquel análisis es PMX. Nuestro programa ejecuta COX: copia un centro y reordena por separado los extremos. En consecuencia, no podemos trasladar una fórmula de supervivencia de PMX a COX como si ambos modificaran las mismas posiciones. Además, el desarrollo de 1985 presenta una estimación para PMX que descarta un término de supervivencia por corte y trabaja con supuestos de aproximación. Nuestra deducción siguiente no necesita esas aproximaciones: usa la copia exacta del centro de COX y la distribución finita de cortes que encontramos en `python/operators.py`.”

“Goldberg vuelve a señalar en su libro de 1989, página impresa 179, página 197 del PDF, que el análisis de supervivencia debe ajustarse al operador y al tipo de esquema. Por tanto, la atribución correcta es: adaptamos a COX el método de probabilidades condicionales de Goldberg y Lingle. La cota concreta que mostramos se deduce para nuestro código. No afirmamos que el artículo de 1985 haya demostrado este COX ni que nuestra expresión sea una ecuación textual de aquella publicación.”

### 3. Qué significan las letras y los asteriscos

“Llamamos \(p\) al padre del que se copia el centro y \(q\) a su pareja. Ambos son permutaciones de los mismos \(n\) destinos: contienen cada ID una sola vez. Además, comparten el mismo destino inicial. La letra \(n\) es la longitud de la ruta, incluyendo ese inicio. En Lima tenemos \(n=20\); en los dos casos de Estambul tenemos \(n=12\). Estas letras representan rutas completas, no puntuaciones ni probabilidades.”

“La letra \(H\) representa el esquema que vamos a seguir. Por ejemplo, si exigimos el destino 4 en la posición 7, el destino 7 en la posición 8 y el destino 2 en la posición 9, hemos definido tres restricciones posicionales. Dejamos las demás posiciones con un asterisco. Aquí el asterisco permite cualquier destino restante que mantenga una permutación válida. No permite repetir el destino 4 en otra casilla ni añadir un destino inexistente. Este patrón usa IDs de destinos, por lo que no es un esquema binario de ceros y unos.”

“Escribimos \(p\in H\), que se lee: el padre p pertenece al esquema H. Significa que p cumple todas sus restricciones. La diapositiva construye H a partir de tres posiciones del padre guardado, de modo que esta pertenencia se verifica directamente. Nuestro esquema es absoluto: exige IDs en posiciones concretas. Decir solamente que 4 aparece antes que 7 y que 7 aparece antes que 2 definiría una condición de orden relativo diferente. La prueba visible utiliza posiciones absolutas.”

“La letra \(u\) identifica la primera posición fijada por H y \(v\) la última. Contamos las posiciones desde uno para leerlas en pantalla. Para el ejemplo de Lima son \(u=7\) y \(v=9\). El orden del esquema es tres porque fija tres posiciones, y su longitud definitoria es \(v-u=2\). No confundimos esa longitud con la cantidad de destinos fijados. El inicio fijo es común a todas las rutas válidas y se conserva por la construcción de COX; lo omitimos al definir las restricciones adicionales de H.”

### 4. Qué hace exactamente COX

“Los cortes del código se llaman \(a\) y \(b\). Son índices de slicing de Python. El padre queda dividido en el extremo izquierdo \(L_p=p[:a]\), el centro \(M_p=p[a:b]\) y el extremo derecho \(R_p=p[b:]\). La notación \(\operatorname{ord}_q\) significa ordenar los IDs de un bloque según su aparición en q. El símbolo \(\Vert\) significa concatenar bloques, conservando el número de elementos de cada uno.”

\[
h=\operatorname{ord}_q(L_p)\;\Vert\;M_p\;\Vert\;\operatorname{ord}_q(R_p).
\]

“La letra h designa al hijo cuyo centro procede de p. El extremo izquierdo conserva sus mismos IDs, aunque cambie su orden interno. Lo mismo ocurre con el extremo derecho. El centro se copia directamente y los tres tamaños permanecen iguales. Por eso el bloque central ocupa las mismas posiciones que ocupaba en p. Este es el hecho estructural en el que se apoya toda la demostración. No necesitamos suponer que q tenga un fitness elevado ni que el hijo resulte mejor.”

“Python empieza a contar desde cero y excluye el extremo derecho del slice. Por tanto, p[a:b] comprende los índices a hasta b−1, que corresponden a las posiciones a+1 hasta b al contar desde uno. Con a=6 y b=9, el centro tiene las posiciones 7, 8 y 9. No comprende las posiciones 6 a 9. Escribir correctamente esta equivalencia evita un desplazamiento de una casilla que cambiaría la condición favorable y la probabilidad calculada.”

“COX genera un segundo hijo con los mismos cortes y los papeles parentales invertidos. Nuestra prueba se refiere al hijo que copia el centro del padre p que pertenece a H. Para el otro hijo se puede repetir el razonamiento tomando como referencia su propio padre y un esquema que ese padre satisfaga. No afirmamos que ambos hijos hereden necesariamente las posiciones de H definido a partir de p.”

### 5. La condición que garantiza supervivencia

“Definimos el evento \(S=\{h\in H\}\). S ocurre cuando el hijo conserva todas las posiciones exigidas por H. Definimos también el evento \(W=\{a<u,\ b\ge v\}\). W ocurre cuando el centro contiene desde la primera hasta la última posición fijada. La desigualdad a<u equivale a a+1≤u, y b≥v asegura que el centro llega hasta la última restricción. Aunque hubiera asteriscos entre posiciones fijadas, cubrir todo ese intervalo seguiría siendo suficiente.”

“Si ocurre W, cada posición fijada pertenece al centro. Ese centro se copia sin reordenarse ni desplazarse. Como p cumplía H, el hijo cumple exactamente esas mismas restricciones. Hemos demostrado la implicación \(W\Rightarrow S\). En lenguaje probabilístico escribimos \(P(S\mid W)=1\): dado que W ocurrió, la supervivencia es segura. La barra vertical significa ‘condicionado a’. Este uno corresponde a una condición específica sobre los cortes; no significa que todo cruce preserve H.”

“Durante esta deducción mantenemos fijos a p y q y suponemos p∈H. La única aleatoriedad que contamos procede del sorteo de a y b. Para simplificar la escritura, omitimos esas condiciones fijas dentro de cada P. También nos detenemos inmediatamente después de COX y antes de la mutación. Así queda claro qué experimento aleatorio estamos analizando.”

### 6. De la implicación a una cota de probabilidad

“El complemento \(W^c\) reúne todos los cortes que no satisfacen W. W y su complemento no se superponen y cubren todos los resultados posibles. Aplicando la ley de probabilidad total obtenemos la primera igualdad. Después sustituimos la supervivencia condicional dentro del centro por uno.”

\[
\begin{aligned}
P(S)&=P(S\mid W)P(W)+P(S\mid W^c)P(W^c)\\
&=P(W)+P(S\mid W^c)P(W^c)\\
&\ge P(W).
\end{aligned}
\]

“La última desigualdad usa una propiedad elemental: las probabilidades son no negativas, de modo que el segundo producto no puede restar. Este paso es exacto. No hemos supuesto que el esquema siempre muera fuera del centro. Si un extremo ya tiene el orden adecuado en la pareja, por ejemplo, podría conservar sus posiciones incluso al reordenarlo. Por eso presentamos P(W) como cota inferior. Llamamos \(q_H=P(W)\) a esa cota, usando H como subíndice para recordar que depende de las posiciones fijadas por el esquema.”

“El estudio original escribe una descomposición en tres eventos, W, O y C, relativos al tramo de cruce. Nuestra partición entre W y su complemento agrupa los casos restantes. Esa agrupación basta para demostrar la cota de COX y evita asignar probabilidades aproximadas a supervivencias que no hemos calculado. Si se quisiera obtener P(S) exacta para una pareja concreta, habría que comprobar también los hijos producidos por los cortes de Wᶜ y sumar sus probabilidades reales.”

### 7. Cómo se sortean los cortes en el programa

“El código exige n≥4 para disponer del rango de cortes utilizado. Primero sortea a uniformemente entre 2 y n−2, incluyendo ambos extremos. Hay \((n-2)-2+1=n-3\) posibilidades. Después, una vez conocido a, sortea b uniformemente entre a+1 y n−1. Para ese a hay \((n-1)-(a+1)+1=n-1-a\) posibilidades. Por la regla del producto, la probabilidad de un par permitido es la siguiente.”

\[
P(a,b)=P(a)P(b\mid a)=\frac{1}{n-3}\frac{1}{n-1-a}.
\]

“Los pares no son equiprobables. Cuando a es pequeño hay más segundos cortes posibles y la probabilidad de cada par es menor. Cuando a es grande hay menos segundos cortes y cada par recibe más peso. Contar simplemente ‘pares favorables entre pares totales’ daría la distribución de otro procedimiento de sorteo. En una demostración adaptada al programa debemos conservar su sorteo secuencial.”

“Para que W ocurra necesitamos a<u. Junto con el rango del código, esto deja a entre 2 y min(u−1,n−2). Para cada a favorable, b puede tomar los valores v,v+1,…,n−1. Son n−v valores. Como a<u≤v, esos b también respetan b>a. Multiplicamos el número de segundos cortes favorables por el peso de cada par y sumamos sobre los primeros cortes favorables.”

\[
q_H=P(W)=\frac{n-v}{n-3}
\sum_{a=2}^{\min(u-1,n-2)}\frac{1}{n-1-a}.
\]

“La letra griega sigma indica una suma: sustituimos a sucesivamente por los enteros del rango y añadimos cada fracción. Si el rango está vacío, la suma vale cero. Si H fija una posición que el centro nunca puede incluir, esta condición suficiente tampoco ofrece una probabilidad positiva. Por ejemplo, el centro no incluye la última posición n porque b≤n−1. Una cota cero no demuestra destrucción segura: informa que esta prueba basada en cubrir todo el esquema no acredita supervivencia positiva.”

“La igualdad condicional P(S|W)=1 se utiliza cuando P(W)>0, como ocurre en los ejemplos de la pantalla. Si W tiene probabilidad cero, esa probabilidad condicional elemental no está definida. En ese caso usamos directamente la inclusión de eventos W⊆S para concluir P(S)≥P(W)=0. La cota general sigue siendo válida sin dividir por una probabilidad nula.”

### 8. Ejemplo de Lima con los datos guardados

“En Lima usamos n=20 y construimos H con las posiciones 7, 8 y 9 del primer padre real de la corrida. Sus IDs son 4, 7 y 2. Así, u=7 y v=9. Los primeros cortes favorables son a=2,3,4,5,6. Para cada uno hay once segundos cortes favorables, desde b=9 hasta b=19. Pero sus denominadores son diferentes porque hay respectivamente 17,16,15,14 y 13 segundos cortes posibles.”

\[
q_H=\frac{11}{17}\left(\frac1{17}+\frac1{16}+\frac1{15}+\frac1{14}+\frac1{13}\right)
=\frac{1373647}{6311760}\approx0.2176329582.
\]

“Multiplicar por cien permite expresar la cota como aproximadamente 21.76 %. La diapositiva usa coma decimal según el formato local. Esto significa que, condicionado a ese padre que cumple H y a una pareja válida, al menos esa probabilidad del sorteo de cortes conserva H en el hijo estudiado antes de mutación. No significa que el fitness aumente un 21.76 %, ni que el 21.76 % de una población concreta vaya a conservar H exactamente. Una probabilidad y un conteo observado tienen unidades distintas.”

### 9. Cómo se adapta a Estambul

“Para n=12 escogemos u=5 y v=7. En el caso de las matrices del paper, las posiciones del primer padre guardado contienen los IDs 10,4,12. En el caso Estambul ORS contienen 12,2,10. La diapositiva consulta el padre del caso activo; no reutiliza los IDs de Lima. La cota basada en el centro es la misma para estos dos casos porque ambos tienen n=12 y las mismas posiciones u y v.”

\[
q_H=\frac5{9}\left(\frac1{9}+\frac1{8}+\frac1{7}\right)
=\frac{955}{4536}\approx0.2105379189.
\]

“El resultado es aproximadamente 21.05 %. Cambiar los IDs de las tres posiciones no cambia la probabilidad de que el centro las cubra. Sin embargo, sí podría cambiar la supervivencia adicional fuera de W, porque esa parte depende del orden de los padres. Por eso dos parejas con la misma cota no tienen por qué tener la misma probabilidad total de supervivencia. Tampoco inferimos que una cota mayor implique mejores rutas: aquí medimos conservación de restricciones, no calidad de la evaluación.”

### 10. Cómo se relaciona con selección, mutación y elitismo

“Nuestra afirmación comienza cuando ya tenemos padres válidos y p pertenece a H. No calcula la probabilidad de elegir a ese padre mediante torneo. El teorema habitual de esquemas con selección proporcional contiene un cociente entre la aptitud media del esquema y la de la población. Nuestro programa usa torneo y puede tener fitness negativos; no podemos insertar ese cociente sin demostrar las hipótesis de otro modelo. La cota mostrada describe la fase de COX, no todo el ciclo generacional.”

“Después del cruce se aplica mutación. Un intercambio puede mover un destino fijado y hacer que el hijo deje de cumplir H. Por tanto, la cota anterior no pasa automáticamente a los hijos mutados. Para estudiar esa etapa habría que incorporar su distribución real y qué intercambios afectan las posiciones fijadas. La tasa de mutación no debe añadirse por intuición a una fórmula de otro operador.”

“El reemplazo Top₁₀₀ conserva a los cien candidatos de mayor fitness entre padres e hijos. La prueba anterior demuestra conservación de puntuaciones ordenadas y, en particular, del mejor fitness. Eso no garantiza que cualquier esquema H conserve representantes. Si sus portadores quedan por debajo de los candidatos retenidos, puede perderse. Incluso cuando se conserva una puntuación por un empate, la ruta retenida podría pertenecer a otro esquema. La supervivencia de información y el elitismo del fitness son propiedades distintas que debemos explicar con sus propias condiciones.”

### 11. Preguntas para defender el razonamiento

“Si preguntan por qué la supervivencia condicional vale uno, responderemos que COX copia literalmente el centro y mantiene las longitudes de los extremos; así ninguna posición fija del centro cambia de ID ni de índice. Si preguntan por qué aparece una desigualdad y no una igualdad para P(S), responderemos que solo contamos un subconjunto de los cortes que podrían preservar H. El término de supervivencia fuera de W es no negativo y puede aportar más probabilidad.”

“Si preguntan por qué no basta con contar cortes favorables, mostraremos el sorteo en dos etapas: la cantidad de b posibles depende de a. Si preguntan qué parte pertenece a Goldberg y Lingle, distinguiremos la definición de o-schemata y el método condicional para PMX de nuestra cota exacta del evento W para COX. Si preguntan si esto demuestra convergencia al óptimo, responderemos que una conservación local de posiciones no prueba calidad del esquema ni exploración de todas las rutas. Tampoco cien generaciones constituyen una garantía de óptimo global.”

“La conclusión que sí hemos establecido es precisa: para un padre que cumple H, COX conserva H en el hijo correspondiente siempre que el centro cubra sus posiciones fijas. Con el sorteo real del código, la probabilidad de ese evento es q_H y la supervivencia total es al menos q_H. Esa es la conexión rigurosa entre una instrucción concreta del programa, una propiedad de la representación y una afirmación probabilística defendible.”

### Fuentes y alcance

Goldberg, D. E., y Lingle, R., Jr. (1985). *Alleles, loci, and the traveling salesman problem*. Actas de la International Conference on Genetic Algorithms and Their Applications, pp. 154–159. Definición posicional y análisis de supervivencia bajo PMX: pp. 156–157 impresas, pp. 163–164 del [PDF de las actas](https://gpbib.cs.ucl.ac.uk/icga/icga1985-ocr.pdf#page=163). La descomposición por casos es la referencia metodológica; la estimación PMX de ese trabajo no se presenta como nuestra fórmula COX.

Goldberg, D. E. (1989). *Genetic Algorithms in Search, Optimization, and Machine Learning*. Discusión de supervivencia de esquemas de ordenación y ajuste al operador: p. 179 impresa, p. 197 del [PDF del libro](https://www2.fiit.stuba.sk/~kvasnicka/Free%20books/Goldberg_Genetic_Algorithms_in_Search.pdf#page=197).

Implementación auditada: `python/operators.py`, funciones `copy_order` y `crossover`; equivalente visual en `src/algorithm/operators.js`, función `copyOrder`. Los ejemplos numéricos usan los padres de `data/experiment.json`, `data/paper/experiment.json` y `data/istanbul/experiment.json`. La expresión de q_H y su aplicación a COX son una deducción propia sobre ese código.
