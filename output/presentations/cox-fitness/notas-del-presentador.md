# 1. Qué conserva COX y por qué el fitness puede mejorar

Esta presentación separa dos preguntas matemáticas. Primero, qué estructura de una permutación conserva el cruce COX. Segundo, por qué el reemplazo de AtlasGA impide que baje la mejor puntuación, y también el promedio de los supervivientes. La primera prueba usa el segmento que el propio operador copia. La segunda usa Top_N aplicado a padres e hijos ya mutados. Ninguna de las dos permite atribuir una mejora de fitness a conservar un bloque por sí solo.

Las deducciones son propias, adaptadas a la implementación de AtlasGA. Las referencias se identifican por página impresa y, cuando corresponde, por página del PDF. Las notas amplían cada paso para que el archivo sirva como material de estudio.

# 2. Una función fija sobre un dominio finito

Una ruta x contiene cada destino una sola vez y fija su primer destino en s. Por eso Ω_s tiene (n−1)! rutas: se permuta únicamente la cola. En Lima n=20 y s=1, MALI. En el otro caso de la aplicación n=12 y s=6. La prueba se formula para cualquier n y cualquier inicio fijo que cumplan las hipótesis.

D(x), T(x) y C(x) suman los n−1 traslados de una ruta abierta. D_máx y T_máx son máximos de las matrices correspondientes, no cotas de las sumas de una ruta. Durante una ejecución las matrices y el presupuesto B permanecen fijos. Suponemos B>0, D_máx>0, T_máx>0 y A(x)>0 en todo el dominio admitido. Entonces F(x) es real y finito. Puede resultar negativo si C(x)>B. La finitud de Ω_s garantiza un máximo F*, aunque el algoritmo no lo alcance.

Fuente de implementación: atlas-ga-lima/data/algorithm.py, evaluate, initial_population y execute. Desarrollo formal: docs/guide-fitness-proof.md, “Hipótesis”.

# 3. Un esquema depende de qué estructura fijamos

En una codificación binaria un esquema utiliza 0, 1 y comodín. Para una permutación hay que declarar qué relación se conserva antes de aplicar una teoría de supervivencia. Un esquema de posición absoluta fija IDs en determinadas posiciones. Un esquema de orden fija una relación de precedencia relativa, aunque cambien las posiciones. Una condición de adyacencia fija vecinos consecutivos. No se deben intercambiar sus probabilidades.

En las pruebas siguientes H fija las posiciones consecutivas u,…,v. Por ejemplo, en Lima, H exige x_7=4, x_8=7 y x_9=2. Es una condición posicional absoluta. Al copiar íntegramente esas posiciones, COX también conserva su orden y las conexiones internas, pero no necesariamente los traslados que conectan ese bloque con el resto.

Goldberg (1989), pp. 177–179, diferencia esquemas adecuados a operadores de reordenamiento. La p. 179 analiza supervivencia de o-schemata para PMX. Aquí definimos H expresamente para COX y no lo tratamos como una cadena binaria.

# 4. El análisis original de PMX separa casos

Goldberg y Lingle (1985), “Alleles, Loci, and the Traveling Salesman Problem”, pp. 154–159, introducen el análisis de esquemas para la representación por permutaciones y PMX. La discusión de esquemas está en p. 156. En p. 157, página 164 del PDF ICGA, descomponen la supervivencia según tres eventos: W, esquema completamente dentro de la sección de emparejamiento; O, completamente fuera; C, cortado por un punto de cruce. La ley de probabilidad total es exacta si esos eventos forman la partición considerada.

Después el artículo emplea aproximaciones, como P(S|C)≈0 y una longitud grande, para estimar PMX. Eso no constituye un teorema de mejora de fitness y no autoriza trasladar su expresión aproximada al COX. Tomamos del trabajo el método: definir esquema, definir operador, clasificar eventos y calcular o acotar su supervivencia.

Goldberg (1989), p. 179, página 197 del PDF, retoma la supervivencia de o-schemata bajo PMX. Fuente original: https://gpbib.cs.ucl.ac.uk/icga/icga1985-ocr.pdf#page=164. La aproximación de PMX no se utiliza en nuestras cotas.

# 5. COX conserva el centro de cada padre

El programa produce dos descendientes. Para h_1 divide p_1 en izquierda p_1[:a], centro p_1[a:b] y derecha p_1[b:]. Copia el centro sin cambios. Ordena los IDs de cada extremo según las posiciones que tienen en p_2, y vuelve a concatenar. Para h_2 intercambia los papeles de los padres. El conjunto de IDs de cada extremo se mantiene. Como izquierda, centro y derecha eran disjuntos y contenían todos los destinos, la concatenación sigue siendo una permutación.

Los cortes son índices de Python: a:b contiene a,…,b−1 en base cero. En posiciones humanas, base uno, corresponde a a+1,…,b. En el ejemplo los cortes (6,9) copian las posiciones 7,8,9. Los dos padres reales guardados empiezan en 1 y la ordenación del extremo izquierdo mantiene ese inicio común primero.

Los genes de la diapositiva provienen de data/experiment.json, run.crossover.parents. El código equivalente está en data/algorithm.py, copy_order y crossover, y src/algorithm/operators.js. COX está descrito en Şehab y Turan (2024), DOI 10.7717/peerj-cs.2340, pp. 18–20.

# 6. La copia del centro da una prueba exacta

Sea p un padre que pertenece a H, donde H fija los IDs en posiciones u,…,v. Sea h el hijo que copia el centro de ese padre. Si a<u y b≥v, todo el intervalo de posiciones fijas está incluido en a+1,…,b. Por definición de COX, para cada j en u,…,v se cumple h_j=p_j. Como p pertenece a H, p_j=g_j. Por transitividad h_j=g_j para todas las posiciones fijas. Esto prueba h∈H.

La implicación es determinista una vez fijados los cortes y antes de aplicar mutación. Los extremos reordenados no pueden modificar las posiciones del centro. El evento E={a<u,b≥v} es SUFICIENTE, no necesario. Algunos cortes distintos también pueden producir un hijo compatible, dependiendo del otro padre y de los IDs. Por eso P(h∈H|p∈H)≥P(E) y no declaramos una igualdad para la supervivencia total.

Esta es una demostración propia adaptada a copy_order. Conservar H no da información suficiente sobre F(h), porque la evaluación depende de la ruta completa, incluidos los enlaces con el exterior.

# 7. La cota respeta los sorteos reales de los cortes

El código primero sortea a uniformemente en {2,…,n−2}, que tiene n−3 posibilidades. Dado a, sortea b uniformemente en {a+1,…,n−1}, que tiene n−1−a posibilidades. Así, las parejas (a,b) no tienen todas la misma probabilidad: las filas de a grandes contienen menos b posibles. Suponer parejas equiprobables produciría una cota incorrecta para esta implementación.

Para E={a<u,b≥v}, solo contribuyen a=2,…,min(u−1,n−2). Para cada uno, como a<u≤v, los valores favorables de b son v,…,n−1, exactamente n−v posibilidades. Entonces P(E)=Σ_a [1/(n−3)] [(n−v)/(n−1−a)]. Al extraer el factor común obtenemos la expresión de pantalla. Si el límite superior es menor que 2, la suma es vacía y vale cero. Si v=n, el factor n−v es cero. Que la cota sea cero no significa que H nunca sobreviva: solo que este evento suficiente no aporta probabilidad.

Se condiciona a un padre p∈H antes del cruce. La prueba vale para el hijo que copia el centro de p. La mutación puede romperlo después. Fuente del sorteo: data/algorithm.py, crossover.

# 8. Lima: el bloque 4, 7, 2 sobrevive en el centro

El padre guardado de Lima comienza con 1,19,16,15,10,8,4,7,2,… y contiene veinte destinos. El esquema H fija x_7=4, x_8=7 y x_9=2. Para los cortes didácticos a=6 y b=9, COX copia exactamente esas tres posiciones. La implicación anterior da supervivencia igual a 1 condicional a esos cortes, a ese padre y antes de la mutación. No estamos afirmando que los cortes aleatorios siempre sean (6,9).

Cuando los cortes se sortean con la distribución del programa, n=20,u=7,v=9. Se calcula P(E)=(11/17)(1/17+1/16+1/15+1/14+1/13)=0.21763295816063985… Por eso la supervivencia es AL MENOS 21.763 %. El número representa una cota de probabilidad de conservar el esquema, no un porcentaje de mejora del fitness ni una frecuencia observada en la corrida. Puede haber supervivencia con cortes fuera del evento suficiente.

IDs y padre real: data/experiment.json. Cortes (6,9) elegidos con propósito didáctico. El primer corte real del código tiene 17 valores posibles, y los cinco valores favorables de a son 2,3,4,5,6.

# 9. Sobrevivir no determina la calidad de una ruta

La conservación del bloque fija IDs, posiciones, orden y conexiones internas. Aun así COX cambia potencialmente el resto de la ruta y los enlaces que entran y salen del bloque. El fitness usa sumas de distancia, tiempo y costo de toda la ruta. Por eso ninguna implicación anterior permite concluir F(h)≥F(p). Debe evaluarse cada hijo.

La mutación se aplica después y puede modificar el bloque. En esta implementación la condición que activa una fila de intercambios usa una fila completa de indicadores aleatorios y no debe confundirse con la probabilidad de mejorar. La cota de la diapositiva anterior está expresamente situada antes de mutar. Para la prueba de fitness definimos O_t como los hijos DESPUÉS de COX y de la mutación.

El reparto lógico es: selección y operadores producen candidatos, evaluate calcula su puntuación, y Top_N elige supervivientes de entre padres y candidatos. La garantía matemática de que el mejor fitness no baja proviene de esta última regla. Fuente: execute en data/algorithm.py y guide-fitness-proof.md.

# 10. TopN conserva el máximo de padres e hijos

Sea P_t la lista de N padres y O_t la lista de N hijos ya mutados. En AtlasGA N=100. El símbolo ⊎ representa concatenación con multiplicidad: rutas iguales siguen ocupando plazas separadas. La siguiente población conserva los N candidatos de mayor F en la lista combinada. Definimos b_t=max F entre padres y y_t=max F entre hijos.

El mejor padre continúa disponible en la unión. El mayor valor de toda la lista es exactamente max(b_t,y_t). Al seleccionar los N primeros con N≥1, necesariamente se conserva al menos una ocurrencia de ese valor máximo. Así b_(t+1)=max(b_t,y_t)≥b_t. Esto vale para cualquier realización de los hijos, también con puntuaciones negativas y con empates.

Restar b_t da Δb_t=max(0,y_t−b_t). Por ello una mejora estricta ocurre si y solo si al menos un hijo supera al mejor padre. No hacen falta hijos independientes ni una distribución específica. Goldberg (1989), p. 115, página 133 del PDF, describe el principio elitista R2 de De Jong. La igualdad precisa de esta diapositiva es una deducción propia para el Top_N del programa.

# 11. Cada rango mejora o empata, y también el promedio

Ordenemos los fitness de los padres como r_1≥…≥r_N y los de los N supervivientes como z_1≥…≥z_N. Para cualquier i ya existen i padres con valor al menos r_i. Todos ellos están en la lista combinada. Por tanto, el i-ésimo mayor valor de la unión no puede ser menor que r_i. Top_N conserva esos primeros N valores y queda z_i≥r_i para cada i.

Al sumar las N desigualdades y dividir entre N obtenemos promedio_(t+1)−promedio_t=(1/N)Σ_i(z_i−r_i)≥0. Es una propiedad de este reemplazo con padres incluidos, no de cualquier algoritmo genético elitista. Las ocurrencias repetidas cuentan con multiplicidad. No suponemos independencia ni positividad del fitness.

Si c_t=r_N es el peor fitness de los padres e y_t es el mejor hijo, el promedio aumenta estrictamente si y solo si y_t>c_t. Si hay un hijo superior al peor padre, reemplazar esa sola plaza ya aumenta la suma, y Top_N hace al menos lo mismo. Si ningún hijo supera c_t, los padres forman una selección óptima de N valores y la suma no cambia. El ejemplo didáctico muestra que puede mejorar el promedio sin mejorar el máximo.

# 12. La mejora esperada exige una probabilidad positiva

ℱ_t reúne la información disponible antes de producir los hijos: población, matrices, presupuesto y tasa de mutación vigente. Y_t es el mejor fitness de los futuros hijos como variable aleatoria. Se distingue de y_t, el valor observado al finalizar esa generación. Como Δb_t=(Y_t−b_t)_+ y el conjunto 𝒱 de valores posibles es finito, su esperanza condicional es exactamente Σ_{v∈𝒱,v>b_t}(v−b_t)P(Y_t=v|ℱ_t). Todos los términos son no negativos. La suma es positiva exactamente cuando existe probabilidad positiva de superar b_t.

Para un umbral ε>0 definimos q_t(ε)=P(Y_t≥b_t+ε|ℱ_t). Si I_t indica ese evento, se cumple Δb_t≥ε I_t: en el evento la ganancia es al menos ε y fuera de él es al menos cero por Top_N. Al tomar esperanza condicional, E[I_t|ℱ_t]=q_t(ε), de modo que E[Δb_t|ℱ_t]≥εq_t(ε). Si q_t(ε)>0, la cota es positiva.

No hemos demostrado q_t(ε)>0 para todo estado ni estimado su valor para la corrida. No se identifica con μ ni con μ^n, que describe otro evento de la mutación. La conclusión es condicional y no promete mejora estricta en cada generación. Desarrollo propio: guide-fitness-proof.md, “Esperanza”.

# 13. Un límite del mejor valor no certifica óptimo global

El mejor valor es no decreciente y está acotado por F*. Además pertenece al conjunto finito 𝒱=F(Ω_s). En cada trayectoria solo puede saltar a un valor distinto una cantidad finita de veces, como máximo |𝒱|−1. Si hay aumentos, cada uno ocurre en una generación finita. Como hay un número finito de ellos, existe un último aumento y un instante T finito a partir del cual b_t es constante. T depende de la trayectoria y no conocemos una cota uniforme de tiempo de espera.

Este resultado es más fuerte que simplemente existencia de un límite numérico, pues los valores están en un conjunto finito. Pero no prueba que b_infinito=F*. Puede estabilizarse en un valor inferior si no aparece una ruta mejor. La población completa puede seguir cambiando por empates aunque el mejor valor sea constante. Cien generaciones tampoco certifican que una meseta vaya a durar para siempre.

Para una garantía de alcanzar el óptimo harían falta hipótesis adicionales de accesibilidad y probabilidad de exploración, verificadas para los operadores reales. Aquí no se afirman. Las pruebas propias dependen del dominio finito, F fija y Top_N con padres disponibles.

# 14. Fuentes y qué respalda cada una

Bibliografía y alcance de atribución. Goldberg, D. E. (1989). Genetic Algorithms in Search, Optimization, and Machine Learning. Addison-Wesley. Página impresa 115, PDF 133: modelo elitista R2 de De Jong. Páginas impresas 177–179, en particular p. 179 / PDF 197: o-schemata y supervivencia bajo PMX. No proporciona una demostración específica de COX ni la igualdad del Top_N de AtlasGA.

Goldberg, D. E., y Lingle, R. (1985). Alleles, Loci, and the Traveling Salesman Problem. Proceedings of the First International Conference on Genetic Algorithms and Their Applications, pp. 154–159. P. 156: esquemas para la representación. P. 157 / PDF 164: partición W,O,C y análisis de probabilidad de supervivencia con aproximaciones para PMX. https://gpbib.cs.ucl.ac.uk/icga/icga1985-ocr.pdf#page=164

Şehab, M., y Turan, M. (2024). PeerJ Computer Science 10:e2340. DOI https://doi.org/10.7717/peerj-cs.2340. Pp. 18–20: COX. Se usa como referencia del operador, no como origen de las pruebas matemáticas propias.

Código auditado: atlas-ga-lima/data/algorithm.py (evaluate, copy_order, crossover, execute), src/algorithm/operators.js y data/experiment.json. Desarrollo adaptado: docs/guide-fitness-proof.md y src/presentation/fitness-proof-content.js. La prueba determinista del centro, la cota bajo los cortes reales, la dominación por rangos y las conclusiones condicionales se presentan como deducciones para AtlasGA.