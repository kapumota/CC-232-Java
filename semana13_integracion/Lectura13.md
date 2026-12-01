### Lectura: selección de estructuras e integración de invariantes

Esta lectura consolida y amplía las ideas trabajadas en la Semana 13 de CC-232. Durante las doce semanas anteriores cada tema apareció porque cambió la operación que queríamos favorecer. Estudiamos un arreglo dinámico, nodos enlazados, `Stack`, `Queue` y `Deque`, árboles de búsqueda y AVL, el heap binario, tablas hash, `Map` y `Set`, grafos, BFS y DFS. En cada caso la representación cambiaba, y la forma de razonar permanecía.

La Semana 13 cambia la pregunta. Dado un problema, ¿qué estructura conviene utilizar? Si una sola no basta, ¿cómo coordinamos varias estructuras dentro de un mismo sistema? La idea central de la semana es la siguiente:

```text
problema -> operaciones dominantes -> ADT -> representación
         -> invariante -> algoritmo -> complejidad
```

El objetivo no es memorizar tres soluciones independientes ni copiar una implementación de heap. El objetivo es aprender a justificar una elección, y a mantener varios invariantes compatibles cuando el estado de un sistema vive en más de una estructura. Al terminar deberías poder elegir una estructura a partir de la operación dominante, formular y justificar los invariantes de cada solución, distinguir estado primario de estado derivado, escribir con precisión el contrato de un sistema que coordina varias estructuras, y justificar el costo de cada operación.

Esta lectura se basa en los archivos [Semana13_Seleccion0.java](https://github.com/kapumota/CC-232-Java/blob/main/semana13_integracion/Semana13_Seleccion0.java) y [Semana13_Integracion1.java](https://github.com/kapumota/CC-232-Java/blob/main/semana13_integracion/Semana13_Integracion1.java) del repositorio. Los cinco métodos pendientes de implementación se reservan para las actividades. Aquí se desarrollan sus contratos, invariantes, trazas y modelos de costo, sin incluir sus implementaciones completas. Las estrategias alternativas se presentan como ampliaciones. El código de referencia y las pruebas reproducibles se distribuyen por separado.

#### 1. Elegir una estructura a partir de las operaciones dominantes

Antes de escribir código se debe determinar qué operaciones requiere el problema, con qué frecuencia se ejecutan y qué propiedades debe conservar el estado. Una estructura puede ser adecuada para una consulta e inadecuada para otra. El siguiente mapa sintetiza las doce semanas anteriores.

| Operación dominante | ADT | Representación y semana | Costo bajo las condiciones indicadas | Cuándo no conviene |
|---|---|---|---|---|
| Acceso por índice; agregar al final | Secuencia | Arreglo dinámico (1) | Acceso Θ(1); inserción final O(1) amortizado | Inserciones y eliminaciones interiores, O(n) |
| Modificación local | Secuencia | Lista enlazada (2) | O(1) si se dispone de las referencias necesarias, incluido el predecesor cuando corresponde | Acceso por índice o búsqueda, O(n) |
| Último elemento pendiente | Stack | Arreglo dinámico, lista enlazada (3) | O(1) amortizado con arreglo dinámico; O(1) con lista apropiada | Búsqueda arbitraria |
| Primer elemento pendiente | Queue, Deque | Arreglo circular, lista con referencias a extremos (3) | O(1) amortizado si hay redimensionamiento; O(1) con lista apropiada | Búsqueda arbitraria |
| Buscar, insertar, eliminar por clave ordenada | Conjunto o mapa ordenado | BST sin balance (4 y 5) | O(1 + h), con h altura medida en aristas; puede llegar a O(n) | Cuando se requiere una garantía logarítmica |
| Búsqueda ordenada con altura controlada | Conjunto o mapa ordenado | AVL (6); `TreeSet` (10) es otro ejemplo de árbol balanceado | O(log(n + 1)) para búsqueda, inserción y eliminación | Si solo interesa pertenencia exacta y no se necesita orden |
| Consultar o extraer el mínimo repetidamente | Priority Queue | BinaryHeap (7) | Mínimo Θ(1); inserción O(log(n + 1)) amortizado si crece el arreglo; extracción O(log(n + 1)) | Buscar una clave arbitraria, O(n) |
| Pertenencia y búsqueda exacta | Set, Map | Tabla hash por encadenamiento (8 y 9); `HashSet`, `HashMap` (10) | O(1 + α) esperado para encadenamiento con buena dispersión; crecimiento amortizado | Orden, rangos y sucesor; una cadena puede tener longitud O(n) |
| Recorrer vecinos | Graph | Lista de adyacencia (11) | Θ(1 + grado de salida) para enumerarlos; espacio O(V + E) | Consultas de arista que exijan acceso directo sin buscar en vecinos |
| Consultar si existe una arista | Graph | Matriz de adyacencia (11) | Θ(1) para consultar arista; Θ(V) para enumerar vecinos; espacio Θ(V²) | Grafos grandes y dispersos |
| Alcanzabilidad, distancia no ponderada, componentes no dirigidas o ciclos dirigidos | Graph, Queue o Stack | BFS y DFS sobre listas (11 y 12) | Recorrido completo Θ(V + E); desde un origen, O(V + E) | No resuelven por sí solos caminos mínimos con pesos arbitrarios |

Aquí n representa la cantidad de elementos, h la altura y α el factor de carga. V y E representan vértices y aristas. Para la lista de adyacencia se cuentan las entradas almacenadas; en la representación no dirigida habitual, una arista aporta dos entradas. La notación O expresa una cota superior; Θ expresa una cota ajustada. El carácter esperado o amortizado de un costo debe declararse por separado.

La tabla no es una clasificación absoluta. `Map` y `Set` especifican comportamientos, mientras que hashing y árboles balanceados son alternativas de representación. BFS y DFS son algoritmos, no tipos abstractos de datos. El criterio de selección debe considerar también memoria, orden, duplicados y garantías requeridas.

##### La carga de trabajo importa

Una **carga de trabajo** es una secuencia de operaciones con tamaños y frecuencias determinados. No basta elegir una estructura por una operación aislada.

| Carga de trabajo | Alternativa razonable | Restricción que debe verificarse |
|---|---|---|
| Muchas consultas exactas y pocas actualizaciones | Tabla hash | Distribución de claves, memoria y factor de carga |
| Consultas por rango y listados ordenados | AVL o árbol balanceado | Costo de mantener el orden en cada modificación |
| Extracciones frecuentes del mínimo | Min-heap | No ofrece búsqueda arbitraria rápida |
| Pertenencia exacta y prioridad | HashSet + heap | Ambos deben representar conjuntos compatibles |
| Identificadores externos y relaciones | Map + Graph | Correspondencia entre nombres e índices internos |
| Consultas repetidas de un acumulado | Estado principal + resumen | Actualizar el resumen en todas las operaciones pertinentes |

Como ejemplo, supongamos un conjunto de n claves distintas con Q consultas exactas y ninguna actualización durante la fase de consulta. Una lista sin índice puede requerir O(Q·n) comparaciones en el peor caso. Construir una tabla hash y realizar las consultas puede costar O(n + Q) esperado bajo las hipótesis de hashing, con O(n) de almacenamiento adicional. Si la carga cambia y se necesitan consultas de rango, la comparación debe rehacerse. El costo de construir y mantener un índice también forma parte del análisis.

#### 2. balanced, cuando el problema exige LIFO

El primer problema de `Semana13_Seleccion0.java` es `static boolean balanced(String expression)`. Debe verificar los delimitadores `()`, `[]` y `{}`. Como decisión explícita para esta lectura y la actividad, se exige una cadena no nula, se ignoran los demás caracteres y la cadena vacía es balanceada. El archivo original no especifica estos casos; esta convención completa su contrato. Durante el recorrido deben cumplirse dos condiciones. Ningún cierre puede aparecer sin una apertura pendiente, y cada cierre debe corresponder a la apertura pendiente más reciente.

`{[()]}` es válida y `([)]` no lo es. En `([)]` no falta ninguna apertura, y hay exactamente una de cada tipo. El problema es que `)` intenta cerrar `(` cuando la apertura pendiente más reciente es `[`. Por eso contar delimitadores de cada tipo no basta, los contadores ignoran el orden. La expresión "la más reciente" conduce directamente a LIFO, y por tanto a una pila. En Java se usa un `ArrayDeque<Character>` con `push` y `pop`.

> **Invariante.** Después de procesar cualquier prefijo que no haya sido rechazado, la pila contiene exactamente las aperturas todavía no cerradas, en el orden en que aparecieron, con la más reciente en el tope.

Tres cadenas fallan por razones distintas, y una buena implementación debe distinguirlas.

| Cadena | Qué falla | Resultado |
|---|---|---|
| `)` | cierre sin apertura pendiente, la pila está vacía | `false` |
| `([)]` | cierre incompatible con el tope | `false` |
| `(([` | no hay cierres incorrectos, pero quedan aperturas pendientes al terminar | `false` |

Por eso el resultado depende también de que la pila esté vacía al final. Las trazas muestran el invariante en acción.

| Símbolo | Acción | Pila, de la base al tope |
|---|---|---|
| `(` | apertura | `(` |
| `[` | apertura | `( [` |
| `)` | cierre, el tope es `[` y no coincide | termina con `false` |

Para `{[()]}` el resultado es `true`.

| Símbolo | Acción | Pila, de la base al tope |
|---|---|---|
| `{` | apertura | `{` |
| `[` | apertura | `{ [` |
| `(` | apertura | `{ [ (` |
| `)` | cierre, el tope `(` coincide | `{ [` |
| `]` | cierre, el tope `[` coincide | `{` |
| `}` | cierre, el tope `{` coincide | `vacía` |

Se examina cada carácter como máximo una vez. Con operaciones de pila de costo amortizado constante, el tiempo es O(n), y Θ(n) en el peor caso. El espacio auxiliar es `O(n)` en el peor caso, una cadena como `((((((` deja todas las aperturas en la pila.

#### 3. firstDuplicate, pertenencia antes que orden

El segundo problema es `static Integer firstDuplicate(int[] values)`. El arreglo debe ser no nulo. El resultado es el valor cuya segunda aparición tiene el menor índice; si no hay repetidos, retorna `null`. La entrada no se modifica. Para `[4, 1, 7, 2, 7, 4]` la respuesta es `7`. La operación dominante es "¿este valor ya apareció antes?". No necesitamos orden, ni mínimo, ni máximo, necesitamos pertenencia, y esa fila del mapa es un `Set` con hashing, `HashSet<Integer>`.

> **Invariante.** Antes de procesar `values[i]`, `seen` contiene exactamente los valores de `values[0..i-1]`.

| Posición | Valor | `seen` antes | `add` retorna | `seen` después |
|---|---|---|---|---|
| 0 | 4 | `{ }` | `true` | `{4}` |
| 1 | 1 | `{4}` | `true` | `{4, 1}` |
| 2 | 7 | `{4, 1}` | `true` | `{4, 1, 7}` |
| 3 | 2 | `{4, 1, 7}` | `true` | `{4, 1, 7, 2}` |
| 4 | 7 | `{4, 1, 7, 2}` | `false` | no cambia, se retorna 7 |

Si se examinan t elementos y se han visto u valores distintos, con una tabla hash bien distribuida y crecimiento geométrico el costo acumulado es O(1 + t) esperado, incluyendo el costo amortizado del crecimiento. El espacio lógico adicional es O(1 + u). En el peor caso de tamaño de entrada n se examinan n elementos y se guardan hasta n valores. La cota esperada no es una garantía para cada clave o cada inserción individual.

##### Por qué no ordenar

Ordenar agrupa los valores iguales, pero destruye la información que define la palabra "primer". Sea `[3, 5, 5, 3, 1, 1]`. El primer valor que reaparece al recorrer de izquierda a derecha es `5`, que reaparece en la posición 2. Si se ordena y se busca el primer par adyacente igual, se obtiene `1`. Además, ordenar por comparaciones con un algoritmo eficiente cuesta O(n log(n + 1)), frente a O(n) esperado para la estrategia con hashing. La elección correcta no depende solo del costo, también depende de conservar la semántica de la consulta.

#### 4. kthSmallest, selección frente a ordenamiento

El tercer problema es `static int kthSmallest(int[] values, int k)`. Debe retornar el elemento que ocuparía la posición `k` si el arreglo estuviera ordenado de forma no decreciente, contando multiplicidades. Se requiere un arreglo no nulo y `k` dentro de `1..n`. Para esta lectura se adopta el contrato de no modificar el arreglo recibido. La actividad puede documentar una excepción para entradas inválidas; el archivo original no prescribe su tipo. Para `[9, 1, 8, 2, 7, 3]` y `k = 3`, la respuesta es `3`. Ordenar todo daría `[1, 2, 3, 7, 8, 9]`, pero el archivo pide evitar esa estrategia, y la razón es conceptual.

```text
ordenamiento    necesita establecer el orden total
selección       necesita identificar una posición de orden
```

No conviene calcular más información de la necesaria.

##### La propiedad correcta con valores repetidos

Con duplicados hay que formular el resultado con cuidado. El valor `v` es el `k`-ésimo menor si y solo si

```text
#(elementos < v)  <  k  <=  #(elementos <= v)
```

Con `[1, 2, 2, 3]` y `k = 3` el resultado es `2`, porque hay un elemento menor que `2` y tres menores o iguales, y `1 < 3 <= 3`. Decir que hay "exactamente `k-1` elementos menores o iguales que `v`" es falso, hay tres. En la secuencia ordenada, la ocurrencia ubicada en la posición k tiene exactamente k − 1 posiciones anteriores. Algunas pueden contener el mismo valor. La propiedad de rango caracteriza el valor sin distinguir ocurrencias iguales.

| Entrada | `k` | Resultado |
|---|---|---|
| `[9, 1, 8, 2, 7, 3]` | 3 | 3 |
| `[2, 2, 2]` | 2 | 2 |
| `[1, 2, 2, 3]` | 3 | 2 |
| `[-5, 3, -5, 0]` | 2 | -5 |
| `[4]` | 1 | 4 |

##### Cuatro estrategias

La estrategia coherente con la Semana 7 es un min-heap construido sobre una copia del arreglo. La construcción de abajo hacia arriba tiene costo O(n) y el costo de retirar el mínimo está acotado por O(log(n + 1)). Para obtener el rango k interesa el invariante de conservación de multiplicidades: el heap contiene las ocurrencias que todavía no fueron retiradas; las extraídas forman un prefijo no decreciente del orden de selección. No se exige ordenar todo el heap.

| Estrategia | Tiempo | Espacio auxiliar | ¿Modifica la entrada? |
|---|---|---|---|
| Ordenamiento por comparaciones, luego consulta por índice | O(n log(n + 1)) con heapsort, por ejemplo | O(1) en sitio con heapsort iterativo; O(n) con copia | Sí en sitio; no sobre copia |
| Min-heap con k extracciones | O(n + k log(n + 1)) | O(1) en sitio con reparación iterativa; O(n) con copia | Sí en sitio; no sobre copia |
| Max-heap de hasta k elementos | O(n log(k + 1)) | O(k) | No |
| Quickselect aleatorizado, claves distintas y partición de dos vías | O(n) esperado; O(n²) peor caso | O(1) iterativo en sitio; O(n) con copia | Sí en sitio; no sobre copia |
| Quickselect de dos vías con comparación estricta y duplicados arbitrarios | O(n²) peor caso, incluso con pivotes aleatorios en ciertas entradas | O(1) iterativo en sitio; O(n) con copia | Sí en sitio; no sobre copia |
| Quickselect aleatorizado con partición de tres vías | O(n) esperado; O(n²) peor caso, admite duplicados | O(1) iterativo en sitio; O(n) con copia | Sí en sitio; no sobre copia |

El costo del max-heap incluye examinar todos los n elementos, incluso cuando k = 1. La expresión O(n log(k + 1)) cubre ese caso, en el que basta encontrar el mínimo en tiempo Θ(n). Su invariante es conservar las k menores ocurrencias del prefijo procesado, o todas si aún no hay k. Si hay empates, basta conservar la multiplicidad necesaria, no una identidad particular de las ocurrencias.

Las cotas de espacio suponen implementaciones iterativas y excluyen el arreglo de entrada. Copiar el arreglo exige Θ(n) tiempo y espacio. Una implementación recursiva de Quickselect puede consumir memoria adicional de pila. Las alternativas no cambian el contrato de rango, pero sí la representación, el costo y los efectos laterales.

##### Traza de la estrategia con min-heap

Para `[9, 1, 8, 2, 7, 3]` con `k = 3`, `heapify` produce el heap siguiente.

```text
        1
      /   \
     2     3
    / \   /
   9   7 8
```

| Paso | Retorna | Heap, en orden del arreglo |
|---|---|---|
| `heapify` | | `[1, 2, 3, 9, 7, 8]` |
| extracción 1 | 1 | `[2, 7, 3, 9, 8]` |
| extracción 2 | 2 | `[3, 7, 8, 9]` |
| extracción 3 | 3 | `[7, 9, 8]` |

El rango solicitado corresponde al tercer valor extraído. El arreglo del heap nunca está completamente ordenado, `[2, 7, 3, 9, 8]` cumple padre menor o igual que hijos sin ser creciente.

##### Quickselect y los valores repetidos

Quickselect particiona como Quicksort y continúa por la región que contiene la posición buscada. Elegir pivotes uniformemente al azar permite obtener tiempo esperado O(n) con claves distintas; una partición de tres vías que separe menores, iguales y mayores conserva esa cota esperada con duplicados arbitrarios.

En cambio, con una partición simple que mueve solo valores estrictamente menores al lado izquierdo, si todos los elementos son iguales, el pivote queda al inicio de la región y cada ronda descarta una sola ocurrencia. Aleatorizar el pivote no cambia ese hecho.

Si n es el tamaño del arreglo y se busca el rango k, la cantidad de comparaciones con el pivote en ese caso es:

**C(n, k) = (n − 1) + (n − 2) + … + (n − k)**

La suma de esos k términos es:

**C(n, k) = k(2n − k − 1) / 2**

Para n par y k = n/2:

**C(n, n/2) = (3n² − 2n) / 8**

| n | k | Comparaciones de la partición |
|---:|---:|---:|
| 500 | 250 | 93 625 |
| 1 000 | 500 | 374 750 |
| 2 000 | 1 000 | 1 499 500 |

Estos valores se deducen del modelo de costo; no son tiempos de reloj. Se puede comprobar la predicción instrumentando una implementación. Para k proporcional a n, la cantidad de comparaciones crece como Θ(n²). Para k = 1, en este ejemplo solo hay una ronda. No todo valor de k produce el mismo costo.

Este contraejemplo ilustra que el diseño de la partición es parte de la especificación algorítmica. Quickselect y la partición de tres vías son ampliaciones conceptuales, no implementaciones obligatorias en la actividad.

##### Espacio y efectos sobre la entrada

Una estrategia que reordena la entrada tiene un efecto colateral que el contrato del método debe declarar. El contrato adoptado en esta lectura exige preservar la entrada. Una copia ocupa Θ(n) espacio adicional. Cambiar esa decisión es legítimo, pero cambia el contrato, no solo el costo.

##### Conexión con la biblioteca de Java

`java.util.PriorityQueue` es una cola de prioridad respaldada por un heap binario, y recibe un `Comparator` que define cuál es el menor. El curso construye el heap a mano para poder razonar sobre sus invariantes. Una cola de prioridad de biblioteca satisface el mismo contrato abstracto de mínimo y extracción. Su costo de construcción depende de cómo se inicialice: insertar n elementos uno por uno no equivale necesariamente a construir mediante heapify lineal. El heap propio sigue siendo el objetivo de la actividad.

#### 5. De una estructura a varias estructuras coordinadas

`Semana13_Integracion1.java` presenta un problema distinto. Un sistema de atención recibe tickets. Cada `Ticket` tiene `id`, `priority` y `minutes`. El sistema debe responder cuatro preguntas, y ninguna estructura favorece todas.

| Pregunta | Componente que la responde |
|---|---|
| ¿qué ticket debe atenderse ahora? | `heap`, un `List<Ticket>` usado como min-heap |
| ¿un id ya fue atendido? | `served`, un `Set<Integer>` |
| ¿cuántos minutos se han acumulado? | `totalMinutes`, un entero |
| ¿cuántos tickets siguen pendientes? | `pending()`, calculado desde `heap` |

`ServiceSystem` combina `List<Ticket> heap`, `Set<Integer> served` y `int totalMinutes`. Cada componente tiene una responsabilidad distinta, y la correctitud del sistema ya no depende de una sola estructura. Depende de que varias representaciones del estado permanezcan consistentes.

#### 6. El orden de atención, less y Comparator

El método `less(Ticket a, Ticket b)` define el criterio de prioridad. Se atiende primero el ticket de menor `priority`; si hay empate, el de menor `id`. Equivale a este comparador.

```java
Comparator<Ticket> byPriorityThenId =
    Comparator.comparingInt((Ticket t) -> t.priority)
              .thenComparingInt(t -> t.id);
```

El comparador define la relación utilizada por el invariante del heap. No basta afirmar "esto es un min-heap", hay que preguntar mínimo según qué relación. El invariante correcto es el siguiente.

> **Invariante del heap.** Ningún hijo precede a su padre según `less`.

Con ids únicos, `less` define un orden total estricto sobre los tickets pendientes. Un `PriorityQueue<Ticket>` con este comparador atiende los tickets en exactamente el mismo orden que `ServiceSystem` para la misma secuencia de operaciones y tickets aceptados. No implica que un ticket futuro pueda alterar una atención pasada. Cuando los ids pueden repetirse hay empates completos, y entonces el orden depende de la estructura interna del heap. Lo estudiamos en la sección 10.

`bubbleUp` y `trickleDown` repiten el mecanismo de la Semana 7. Su costo de reparación está acotado por O(1 + log(n + 1)), contando las comprobaciones iniciales. Al insertar al final, la forma de árbol completo se conserva y la única violación posible está en el camino hacia el padre, por eso se repara hacia arriba. Al extraer la raíz y llevar el último elemento a la posición 0, la violación posible queda hacia abajo, por eso se repara hacia abajo. Para i mayor que cero, el índice del padre es `parent(i) = (i - 1)/2` con división entera; `left(i) = 2*i + 1` y `right(i) = 2*i + 2`.

#### 7. serveNext como operación compuesta

Atender un ticket no modifica solo el heap. Su especificación es la siguiente.

| Caso | Resultado de `serveNext()` |
|---|---|
| `pending() == 0` | retorna `null` y no cambia ningún componente |
| `pending() > 0` | retorna el ticket mínimo según `less` entre los pendientes |

En el segundo caso, al terminar se cumplen estas postcondiciones. El ticket retornado ya no está en el heap y `pending()` bajó en 1. `wasServed(ticket.id)` es `true`. `totalMinutes()` aumentó exactamente en `ticket.minutes`. El heap sigue cumpliendo el invariante del orden. Ese es el punto central de la integración, una sola operación pública modifica tres componentes, y la correctitud exige que los tres queden coherentes entre sí. El contrato describe lo que debe cumplirse, no el orden de instrucciones de la implementación. Los métodos `serveNext` y `trickleDown` quedan pendientes para la actividad.

#### 8. Invariantes coordinados y fuente de verdad

El estado de un sistema no siempre tiene una única representación de toda su información. En este ejemplo, el heap guarda los pendientes, pero el sistema no conserva los tickets ya atendidos en una lista histórica completa.

| Componente | Tipo de estado | Fuente o significado |
|---|---|---|
| `heap` | Estado primario actual | Colección de tickets pendientes y su orden de heap |
| `served` | Resumen histórico almacenado | Conjunto de ids atendidos; no conserva multiplicidades ni minutos |
| `totalMinutes` | Acumulador histórico | Suma incremental de los minutos de los tickets atendidos |
| `pending()` | Estado derivado calculado | Tamaño actual del heap, `heap.size()` |
| `pendingIds` (contrato B) | Estado derivado almacenado | Índice de los identificadores presentes en el heap |

Una **fuente de verdad** es la representación autorizada de una información. Para los pendientes, la fuente es el heap. Para saber si un id fue atendido, la fuente disponible es `served`; para consultar los minutos históricos, es `totalMinutes`. No es posible reconstruir el historial completo ni los minutos acumulados a partir de `served` y `heap`. Los dos resúmenes se relacionan con la historia abstracta de operaciones, aunque esta no se almacene completa en el sistema.

`pending()` coincide con `heap.size()` por definición de la consulta. No existe un contador independiente que sincronizar. En cambio, almacenar `pendingIds` introduce una nueva obligación de mantenimiento porque esa información sí puede reconstruirse desde el heap. Esta distinción explica por qué una consulta calculada puede evitar inconsistencias redundantes, mientras que un índice almacenado requiere actualizaciones coordinadas.

##### Invariantes del contrato A

Consideremos H como la secuencia abstracta de tickets atendidos con éxito y P como la colección de ocurrencias aceptadas que siguen pendientes. H y P sirven para especificar y probar el sistema; no es necesario añadir dos estructuras al código.

- El heap contiene exactamente las ocurrencias de P y satisface el orden definido por `less`.
- `served` contiene exactamente los ids de los tickets de H, sin conservar multiplicidad.
- `totalMinutes` es la suma de los minutos de todas las ocurrencias de H.
- Cada ocurrencia aceptada está exactamente en P o en H, sin pérdida ni duplicación de ocurrencias.

Estas propiedades se exigen después de toda operación pública completada normalmente. Durante una actualización interna pueden existir estados transitorios. El modelo supone ejecución secuencial, sin concurrencia y con recursos suficientes. Una garantía frente a excepciones durante una operación requeriría un contrato adicional.

##### El límite de un acumulador entero

El archivo real usa `int totalMinutes`. Java puede desbordar ese tipo sin emitir una excepción en una suma ordinaria. Para interpretar el acumulador como una suma matemática, se adopta como precondición de las actividades que los minutos sean no negativos y que el total histórico no exceda `Integer.MAX_VALUE` (2 147 483 647). Los tickets deben ser no nulos. El archivo no valida todas estas condiciones.

Usar `long` amplía el rango, pero no elimina el problema en general. `Math.addExact` permite detectar el desbordamiento; si se introduce una política de rechazo, debe comprobarse antes de modificar el heap o el historial, o garantizar la reversión de todas las modificaciones. Esta mejora de robustez es una ampliación y no requiere cambiar el código de clase.

##### Correctitud local frente a correctitud global

| Defecto | Lo que todavía puede ser correcto | Propiedad global que falla |
|---|---|---|
| Omitir la actualización de `totalMinutes` | Orden del heap | Suma histórica |
| Omitir la actualización de `served` | Heap y acumulador | Consulta de atención previa |
| No retirar un id de `pendingIds` | Heap y `served` | Correspondencia con el índice |
| Permitir ids duplicados bajo el contrato B | Orden del heap | Unicidad de identificadores |
| Elegir un comparador diferente del requerido | Orden del heap según ese comparador | Política de atención |

Una estructura localmente válida no garantiza que el sistema completo satisfaga su contrato.

#### 9. Traza del sistema integrado

Sea un sistema vacío y la siguiente secuencia de operaciones, con ids únicos. El heap se muestra en el orden del arreglo, y cada ticket se escribe `id(prioridad)`.

| Paso | Operación | Retorna | `heap` | `served` | `totalMinutes` | `pending()` |
|---|---|---|---|---|---|---|
| 1 | `addTicket(id 101, prioridad 3, 10 min)` | `true` | `[101(3)]` | `{ }` | 0 | 1 |
| 2 | `addTicket(id 102, prioridad 1, 5 min)` | `true` | `[102(1), 101(3)]` | `{ }` | 0 | 2 |
| 3 | `addTicket(id 103, prioridad 2, 8 min)` | `true` | `[102(1), 101(3), 103(2)]` | `{ }` | 0 | 3 |
| 4 | `addTicket(id 104, prioridad 1, 6 min)` | `true` | `[102(1), 104(1), 103(2), 101(3)]` | `{ }` | 0 | 4 |
| 5 | `serveNext()` | ticket 102 | `[104(1), 101(3), 103(2)]` | `{102}` | 5 | 3 |
| 6 | `addTicket(id 105, prioridad 1, 4 min)` | `true` | `[104(1), 105(1), 103(2), 101(3)]` | `{102}` | 5 | 4 |
| 7 | `serveNext()` | ticket 104 | `[105(1), 101(3), 103(2)]` | `{102, 104}` | 11 | 3 |
| 8 | `serveNext()` | ticket 105 | `[103(2), 101(3)]` | `{102, 104, 105}` | 15 | 2 |
| 9 | `serveNext()` | ticket 103 | `[101(3)]` | `{102, 103, 104, 105}` | 23 | 1 |
| 10 | `serveNext()` | ticket 101 | `[ ]` | `{101, 102, 103, 104, 105}` | 33 | 0 |
| 11 | `serveNext()` | `null` | `[ ]` | `{101, 102, 103, 104, 105}` | 33 | 0 |

La tabla permite revisar cada invariante fila por fila. En el paso 5, `[104(1), 101(3), 103(2)]` no está ordenado como secuencia, pero satisface el orden de heap: su raíz precede a ambos hijos. En el paso 5 se atiende `102` y no `104`, porque ambos tienen prioridad 1 y el menor id gana. `totalMinutes` va sumando `5`, `6`, `4`, `8` y `10`, y el paso 11 muestra que atender con el sistema vacío no cambia nada.

#### 10. El contrato de los ids

En el archivo, `addTicket` rechaza un ticket solo si su id ya fue atendido, `if (served.contains(ticket.id)) return false;`. Pero `served` no representa los ids actualmente pendientes. Lo llamaremos **contrato A**. No es necesariamente un error, es una decisión de modelo, pero tiene consecuencias que hay que conocer. Sean dos tickets con el mismo id.

| Paso | Operación | Retorna | `pending()` | `served` | `wasServed(7)` | `totalMinutes` |
|---|---|---|---|---|---|---|
| 1 | `addTicket(id 7, prioridad 2, 15 min)` | `true` | 1 | `{ }` | `false` | 0 |
| 2 | `addTicket(id 7, prioridad 5, 25 min)` | `true` | 2 | `{ }` | `false` | 0 |
| 3 | `serveNext()` | ticket `(7, p2)` | 1 | `{7}` | `true` | 15 |
| 4 | `serveNext()` | ticket `(7, p5)` | 0 | `{7}` | `true` | 40 |
| 5 | `addTicket(id 7, prioridad 1, 1 min)` | `false` | 0 | `{7}` | `true` | 40 |

El paso 3 muestra que `wasServed(7)` es `true` mientras todavía hay un ticket con id 7 pendiente. El paso 4 muestra que se atendieron dos tickets y `served` tiene un solo elemento, así que `served.size()` no cuenta tickets atendidos. Hay una tercera consecuencia, sobre el orden. Sean tres tickets con el mismo id y la misma prioridad, que llegan con 10, 20 y 30 minutos.

| Orden de llegada, por `minutes` | Orden de atención, por `minutes` |
|---|---|
| 10, 20, 30 | 10, 30, 20 |

El heap binario no garantiza estabilidad. El desempate por id garantiza un mínimo único si los ids son únicos. También puede haber un mínimo único con ids repetidos y prioridades distintas; solo cuando coinciden prioridad e id aparecen empates completos. La secuencia 10, 30, 20 se obtiene con la implementación de referencia, que no intercambia elementos equivalentes durante las reparaciones. El archivo de clase deja la extracción y la reparación descendente como TODO. No es un requisito del contrato A.

##### El contrato B, ids únicos

Si el requisito fuera que ningún id se repita, ni pendiente ni atendido, `served` no alcanza. Una alternativa eficiente es un conjunto adicional, `pendingIds`, con los ids presentes en el heap. Buscar esos ids directamente en el heap también sería posible, pero con costo lineal en el peor caso.

Además de los invariantes del contrato A, se exigen las siguientes propiedades:

- `pendingIds` es exactamente el conjunto de ids de los tickets del heap.
- `pendingIds.size() == heap.size()`, de modo que no hay ids repetidos entre pendientes.
- `pendingIds` y `served` son disjuntos.
- `served.size()` coincide con la cantidad de tickets atendidos en H.
- La unión de `pendingIds` y `served` contiene exactamente los ids aceptados desde la inicialización.

La primera propiedad no implica la segunda. Un heap con dos tickets de id 7 y un conjunto `{7}` satisface la correspondencia entre conjuntos de ids, pero viola la unicidad. Se necesita también la igualdad de cardinalidades.

`addTicket` rechaza un id presente en `served` o en `pendingIds`, y `serveNext` mueve el id de `pendingIds` a `served`. Son exactamente los dos lugares donde cambia el estado. Con el mismo caso de antes.

| Paso | Operación | Retorna | `pending()` | `pendingIds` | `served` | `totalMinutes` |
|---|---|---|---|---|---|---|
| 1 | `addTicket(id 7, prioridad 2, 15 min)` | `true` | 1 | `{7}` | `{ }` | 0 |
| 2 | `addTicket(id 7, prioridad 5, 25 min)` | `false` | 1 | `{7}` | `{ }` | 0 |
| 3 | `serveNext()` | ticket `(7, p2)` | 0 | `{ }` | `{7}` | 15 |
| 4 | `addTicket(id 7, prioridad 5, 25 min)` | `false` | 0 | `{ }` | `{7}` | 15 |

Con ids únicos desaparecen los empates completos entre pendientes. El índice requiere Θ(n) entradas lógicas adicionales y operaciones de hashing para consultar, insertar o retirar ids. Bajo las hipótesis de hashing y crecimiento amortizado, la cota asintótica por operación se conserva. No es una garantía de que cada operación individual tenga el mismo costo. La lección es que una estructura solo puede garantizar la propiedad que realmente representa. Si el contrato exige unicidad entre pendientes, algún componente debe representar a los pendientes.

#### 11. Correctitud de las operaciones compuestas

La metodología de la Semana 12 se aplica ahora a secuencias de operaciones públicas. Se demuestra por inducción que cada operación conserva los invariantes de representación y la correspondencia con la historia abstracta.

##### Inicialización y preservación

| Situación | Obligación de correctitud |
|---|---|
| Inicialización | P y H vacías; heap y conjuntos vacíos; suma cero |
| `addTicket` aceptado | P gana exactamente una ocurrencia; H y los resúmenes históricos no cambian; el heap sigue válido |
| `addTicket` rechazado | P, H y todos los componentes conservan su estado |
| `serveNext` sobre sistema no vacío | P pierde una ocurrencia mínima; H gana esa misma ocurrencia; se preserva el heap; los resúmenes coinciden con H |
| `serveNext` sobre sistema vacío | Retorna `null` y no modifica el estado |
| Consultas | Devuelven la información definida y no modifican el estado |

En el contrato B, una inserción aceptada solo puede introducir un id nuevo. La transferencia de un ticket pendiente al historial debe preservar simultáneamente la correspondencia con `pendingIds`, la disjunción de conjuntos y sus cardinalidades. Una operación rechazada no puede producir modificaciones parciales.

**Argumento inductivo.** El estado inicial satisface los invariantes. Si el estado anterior a una operación los satisface, y la operación cumple las obligaciones de su fila, el estado posterior también los satisface. Por inducción sobre el número de operaciones completadas normalmente, el sistema conserva las propiedades para toda secuencia válida. La prueba de preservación de las reparaciones del heap es una obligación adicional de la implementación; no se deduce solo de que la secuencia de atención de un ejemplo sea correcta.

##### Terminación

Cada reparación del heap recorre una trayectoria de altura finita: hacia los ancestros al insertar o hacia los descendientes al retirar. La distancia que falta recorrer disminuye en cada intercambio. Las consultas y las operaciones sobre conjuntos terminan bajo el modelo de estructuras finitas y recursos suficientes. Así se separa correctitud parcial de terminación, como en la Semana 12. La demostración de una implementación concreta debe verificar ambos aspectos.

#### 12. Complejidad por operación

En los problemas de selección, n indica la longitud de la entrada. En el sistema de atención, n es la cantidad de tickets pendientes antes de la operación y m es la cantidad de ids distintos atendidos. Estas cantidades pueden ser muy diferentes.

| Operación | Tiempo en el modelo de costo indicado | Espacio de trabajo habitual |
|---|---|---|
| `balanced` | O(n) amortizado; peor caso de longitud Θ(n) | O(n) |
| `firstDuplicate` | O(n) esperado y amortizado, para n no vacío | O(n), según valores distintos |
| `kthSmallest` con min-heap sobre copia | O(n + k log(n + 1)) | Θ(n) |
| `addTicket` (A o B) | O(1 + log(n + 1)) esperado y amortizado | O(1) fuera del crecimiento de contenedores |
| `serveNext` (A o B) | O(1 + log(n + 1)) esperado y amortizado | O(1) fuera del crecimiento de contenedores |
| `wasServed` | O(1) esperado, depende de la tabla de m ids | O(1) |
| `totalMinutes`, `pending` | Θ(1) en el peor caso | Θ(1) |

Las cotas de reparación del heap son logarítmicas por la altura. Las cotas de las operaciones compuestas incluyen la dispersión de hashing y el costo amortizado de insertar en contenedores dinámicos. Una llamada particular a `addTicket` puede requerir copiar el arreglo de pendientes; una llamada a `serveNext` puede redimensionar el conjunto `served`. En el modelo general de hashing por encadenamiento, una consulta con mala dispersión puede examinar O(m) entradas del historial (o O(n) del índice de pendientes). No se promete un costo logarítmico de peor caso para toda llamada. Los detalles de colisiones de `HashSet` dependen de su implementación.

##### Espacio persistente y espacio auxiliar

| Estado | Cantidad de entradas lógicas |
|---|---:|
| `heap` | n |
| `served` | m |
| `totalMinutes` | 1 |
| `pendingIds` (solo B) | n |
| `pending()` | Ningún campo adicional |

Ambos contratos requieren Θ(1 + n + m) de almacenamiento lógico. El contrato B aumenta el consumo de memoria aunque no cambie el orden asintótico. Esta cuenta no incluye la capacidad sobrante de los contenedores, que puede depender del máximo tamaño histórico. Una operación normalmente necesita O(1) espacio de trabajo para reparar el heap de manera iterativa, pero durante el redimensionamiento puede coexistir el almacenamiento viejo y el nuevo. No se debe confundir ese pico de memoria con el tamaño lógico del estado ni con el espacio de una consulta.

##### Costo de una secuencia completa

Supongamos un sistema inicialmente vacío, N tickets con ids únicos aceptados, seguidos de N atenciones. En cada inserción y extracción, el tamaño del heap es a lo más N. Las reparaciones acumulan a lo más O(N log(N + 1)) operaciones. Con crecimiento geométrico y hashing bajo las hipótesis anteriores, las actualizaciones de conjuntos y listas aportan O(N) esperado y amortizado.

**T(N) = O(N log(N + 1))**, para N positivo.

Es una cota superior del trabajo total, no una afirmación de que cada secuencia necesite exactamente ese tiempo. Por ejemplo, insertar prioridades que ya respetan el orden de heap puede requerir menos intercambios que insertar prioridades en orden decreciente. El análisis esperado depende de un modelo probabilístico; el amortizado distribuye el costo de una secuencia de operaciones, sin requerir por sí mismo hipótesis probabilísticas.

No existe una única complejidad para todo el sistema sin especificar la carga de trabajo.

#### 13. Casos borde y vectores de prueba

Los casos borde no son pruebas decorativas. Obligan a identificar qué afirma exactamente cada invariante. Para `balanced`.

| Entrada | Resultado |
|---|---|
| `""` | `true` |
| `"("` | `false` |
| `")"` | `false` |
| `"([])"` | `true` |
| `"([)]"` | `false` |
| `"{[()]}"` | `true` |
| `"(()"` | `false` |
| `"())"` | `false` |
| `")("` | `false` |
| `"a(b)c"`, con caracteres ignorados | `true` |
| `"{[("` | `false` |

Para `firstDuplicate` y `kthSmallest`.

| Llamada | Resultado |
|---|---|
| `firstDuplicate([])` | `null` |
| `firstDuplicate([5])` | `null` |
| `firstDuplicate([1, 2, 3])` | `null` |
| `firstDuplicate([5, 5])` | `5` |
| `firstDuplicate([4, 1, 7, 2, 7, 4])` | `7` |
| `firstDuplicate([4, 1, 1, 4])` | `1` |
| `firstDuplicate([3, 5, 5, 3, 1, 1])` | `5` |
| `kthSmallest([9, 1, 8, 2, 7, 3], 3)` | `3` |
| `kthSmallest([2, 2, 2], 2)` | `2` |
| `kthSmallest([1, 2, 2, 3], 3)` | `2` |
| `kthSmallest([-5, 3, -5, 0], 2)` | `-5` |
| `kthSmallest([4], 1)` | `4` |
| `kthSmallest(values, 0)` o `k` mayor que `n` | entrada inválida |

Con `k = 1` el resultado es el mínimo, y con `k = n` el máximo. Para el sistema de atención, con el contrato A.

| Caso | Resultado esperado |
|---|---|
| sistema vacío, `serveNext()` | `null` |
| sistema vacío, `pending()` y `totalMinutes()` | 0 y 0 |
| sistema vacío, `wasServed(1)` | `false` |
| un ticket atendido | `pending()` es 0 y `wasServed(id)` es `true` |
| `addTicket` con un id ya atendido | `false` |
| dos tickets con la misma prioridad, ids 9 y 4 | se atiende primero el id 4 |
| dos tickets con prioridades 3 y 1 | se atiende primero el de prioridad 1 |
| dos tickets con el mismo id pendientes | ambos se aceptan, y `served.size()` no cuenta los atendidos |

Con el contrato B, `addTicket` con un id pendiente o atendido retorna `false` sin modificar ningún componente. También deben probarse la transición de un único ticket a un heap vacío, un id repetido bajo A, varios tickets con empate completo, y la suma histórica cercana al límite de `int`. Superar el límite queda fuera del contrato adoptado; puede estudiarse como prueba de robustez de una extensión.

#### 14. Probar propiedades, no solo ejemplos

Un `main()` con una salida esperada es útil, pero una implementación debe conservar propiedades generales. Un **oráculo** es una referencia independiente utilizada para decidir cuál debería ser el resultado. Para evaluar una solución eficiente, el oráculo puede ser deliberadamente más lento y sencillo, siempre que no forme parte de la solución entregada.

| Método | Propiedad u oráculo independiente |
|---|---|
| `balanced` | Generar expresiones correctamente anidadas; eliminar un delimitador de una expresión válida la vuelve inválida. Verificar también prefijos incorrectos y caracteres ignorados |
| `firstDuplicate` | Comparar con búsqueda directa de repeticiones en cada prefijo, incluyendo el caso `null`. Verificar que se devuelve la primera segunda aparición |
| `kthSmallest` | Ordenar una copia para obtener el valor de referencia; verificar la desigualdad de rango y que la entrada no cambia |
| `ServiceSystem` | Mantener un modelo de pendientes y un historial de atenciones; comparar la política de mínimo, los rechazos, la suma histórica y el número de pendientes |

Para `ServiceSystem`, con ids únicos, también se puede usar una `PriorityQueue` con el comparador de la sección 6 como oráculo de atención. Debe recibir solo los tickets aceptados y las mismas operaciones intercaladas. Si se permiten empates completos, el oráculo debe aceptar cualquier ticket mínimo que esté pendiente, y registrar la identidad de la ocurrencia realmente atendida antes de verificar minutos y otras consultas. No debe imponer un orden estable inexistente en el contrato A.

Después de cada operación se comprueban los invariantes, no solamente el resultado final. Con el contrato B se verifican todas las propiedades de la sección 10, incluida la igualdad de cardinalidades entre el heap y `pendingIds`. Con el contrato A no se exige que `served.size()` cuente todos los tickets atendidos.

#### 15. Del análisis teórico al experimental

La complejidad explica cómo crece el trabajo. Una medición concreta permite contrastar ese modelo bajo determinadas entradas. Para la semana se propone medir primero **operaciones elementales**, no tiempo de reloj.

| Pregunta | Variable controlada | Métrica principal |
|---|---|---|
| ¿Cómo cambia el costo de mantener el mínimo? | Tamaño n y orden de prioridades | Comparaciones de `less`, intercambios |
| ¿Qué efecto tiene la posición buscada? | n fijo, k pequeño, intermedio o cercano a n | Comparaciones y extracciones |
| ¿Cómo afectan los duplicados a la selección? | Proporción de valores repetidos, misma longitud | Comparaciones de partición o heap |
| ¿Qué obliga a mantener un índice? | Misma secuencia de tickets bajo A y B | Operaciones de conjuntos, cantidad de entradas almacenadas, rechazos |

Para una comparación válida entre A y B, primero debe utilizarse una carga que ambos contratos acepten igualmente (ids únicos). Una carga con duplicados sirve para estudiar diferencias semánticas, no para atribuir directamente una diferencia de rendimiento a una representación. Registrar tamaño, semilla cuando corresponda, datos de entrada y criterio de conteo. Las mediciones deben distinguirse de las cotas matemáticas; un conjunto finito de pruebas no demuestra una propiedad universal.

El propósito no es incorporar una nueva biblioteca de benchmarking, sino aprender a diseñar una evaluación reproducible que responda una pregunta algorítmica.

#### 16. Síntesis y alcance

La semana puede resumirse en dos preguntas. Primera, qué estructura favorece la operación dominante, y la respuesta sale del mapa de la sección 1. Segunda, si necesito varias operaciones distintas, cómo coordino varias estructuras sin romper sus invariantes. Esa respuesta exige distinguir el estado primario del derivado, nombrar la fuente de verdad, escribir el contrato con precisión y mantener cada estado derivado almacenado en todos los lugares donde cambia su fuente. La integración exige demostrar que las representaciones cooperan para cumplir el contrato global.

La habilidad final no consiste en reconocer una palabra clave y copiar una estructura. Consiste en poder justificar por qué esta estructura, por qué este invariante, por qué este algoritmo y por qué este costo. Eso convierte el estudio de estructuras de datos en una herramienta para diseñar soluciones.

Para esta semana, el max-heap de tamaño `k`, Quickselect, `java.util.PriorityQueue` y los comparadores más generales son ampliaciones útiles para comparar, no contenido obligatorio. Tampoco se requieren Fibonacci Heap, Binomial Heap, Median of Medians, particiones de tres vías ni una implementación completa de Quickselect. Pueden estudiarse después.

##### Preguntas de cierre

- ¿Qué ocurre si una consulta derivada pasa a almacenarse como un campo independiente?
- ¿Por qué un heap válido no demuestra la correctitud de `ServiceSystem`?
- ¿Qué propiedad distingue un índice de ids de una garantía de unicidad?
- ¿Qué hipótesis se necesitan para una cota esperada y amortizada?
- ¿Por qué la selección de rango requiere considerar multiplicidades?

#### Referencias

Los textos se mantienen como referencias del curso; no constituyen lecturas obligatorias adicionales.

**Texto principal.** Pat Morin, [Open Data Structures (in Java)](https://opendatastructures.org/ods-java/). Revisar de manera selectiva los capítulos sobre `ArrayStack`/`ArrayDeque`, tablas hash y `BinaryHeap`.

**Referencias complementarias.** Michael T. Goodrich, Roberto Tamassia y Michael H. Goldwasser, *Data Structures and Algorithms in Java*. Revisar selectivamente Stacks, Queues and Deques, Priority Queues, Maps, Hash Tables and Sets, y Sorting and Selection.

Robert Sedgewick y Kevin Wayne, [Algorithms](https://algs4.cs.princeton.edu/home/). Consultar como apoyo Stacks and Queues, Priority Queues y Hash Tables.
