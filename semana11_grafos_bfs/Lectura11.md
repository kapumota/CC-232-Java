### Semana 11:  Grafos, representaciones y búsqueda en anchura (BFS)

Esta lectura consolida y amplía los conceptos de la Semana 11. Su propósito no es memorizar una implementación de BFS, sino comprender cómo se deriva un algoritmo correcto a partir de un problema, un ADT, una representación y sus invariantes, y cómo se justifica el costo de ejecutarlo.

Los archivos de trabajo son [Semana11_GrafoRepresentacion0.java](Semana11_GrafoRepresentacion0.java), [Semana11_GrafoBFS1.java](Semana11_GrafoBFS1.java) y [ListaEjercicios11-CC232.md](ListaEjercicios11-CC232.md). Los enlaces relativos están preparados para que esta lectura se coloque en `semana11_grafos_bfs/`. Los dos métodos pendientes de implementación se estudian mediante contratos, ejemplos y preguntas; sus soluciones completas no forman parte de la lectura.

#### Antes de empezar

Durante las diez semanas anteriores hemos cambiado de representación o de invariante cuando cambiaron las operaciones que queríamos favorecer.

| Semana | Decisión estudiada | Idea que recuperamos hoy |
|---|---|---|
| 1. Arreglos dinámicos | Acceso directo por índice, tamaño y capacidad | Identificar vértices con enteros y representar estados mediante arreglos. |
| 2. Listas | Colecciones de elementos y recorridos locales | Almacenar los vecinos de cada vértice. |
| 3. Stack, Queue y Deque | Restringir el orden de acceso | Usar FIFO para explorar por niveles. |
| 4-5. BST | Invariante de orden y preservación durante modificaciones | Distinguir un estado válido de uno que solo parece funcionar. |
| 6. AVL | Mantener información adicional para controlar la eficiencia | Reconocer que las operaciones pueden necesitar varias modificaciones coherentes. |
| 7. Heap binario | Elegir una política de prioridad | Entender que la estructura auxiliar determina qué elemento se procesa después. |
| 8-9. Hashing y rehashing | Pertenencia, búsqueda local y costo amortizado | Analizar el trabajo local según el tamaño de una colección y no solo según el tamaño global. |
| 10. Map y Set | Asociación, unicidad y pertenencia | Representar el conjunto de vértices descubiertos y distinguir identificadores de objetos. |

Esta semana surge una necesidad diferente: representar objetos y las relaciones entre ellos.

```text
Problema -> ADT -> Representación -> Invariantes
                                         |
                                         v
                         Algoritmo -> Correctitud -> Complejidad
```

Al terminar, debes poder reconstruir un grafo a partir de cualquiera de sus representaciones, formular contratos e invariantes, justificar por qué BFS usa una cola, demostrar por qué obtiene distancias mínimas en número de aristas, diseñar contraejemplos y comparar los costos de distintas representaciones.

**Ruta de lectura.** Los bloques I-III desarrollan los mecanismos fundamentales. El bloque IV formaliza su correctitud y complejidad. Los bloques V-VI conectan la teoría con la práctica, las aplicaciones y la Semana 12. Conviene detenerse en las preguntas de comprobación antes de continuar.

### Bloque I. Modelar relaciones

#### 1. El problema que origina los grafos

Considera cinco computadoras identificadas como `0, 1, 2, 3, 4`. Saber que existen no es suficiente para describir una red. También necesitamos saber qué conexiones están permitidas.

Supongamos que `0` puede enviar información directamente a `1` y a `3`, que `1` puede enviarla a `2`, y que `3` puede enviarla a `4`.

Una secuencia `[0, 1, 2, 3, 4]` conserva los objetos, pero no conserva esas conexiones. Tampoco informa si existe una ruta indirecta desde `0` hasta `4`.

Un **grafo** abstrae precisamente esta información. En un grafo dirigido, escribimos `G = (V, E)`, donde `V` es el conjunto de vértices y `E` es el conjunto de aristas ordenadas. En nuestro ejemplo:

```text
V = {0, 1, 2, 3, 4}
E = {(0,1), (0,3), (1,2), (3,4)}

0 ---> 1 ---> 2
|
v
3 ---> 4
```

El dibujo permite razonar sobre el problema, pero no es la representación en memoria. Un vértice puede ser un entero, una cadena o un objeto; una arista puede ser una referencia, una entrada de una colección o una posición de una matriz.

En adelante, `n = |V|` indica el número de vértices y `m = |E|` el número de aristas lógicas. Usaremos también la notación habitual `O(V + E)` como abreviatura de `O(n + m)`, siempre que el significado de `E` esté claro.

#### 2. Dirección, simetría y multiplicidad

Una arista dirigida `u -> v` tiene un origen y un destino. Su existencia no implica `v -> u`. Por ejemplo, que el módulo A dependa de B no significa que B dependa de A.

En un grafo no dirigido, una arista `{u,v}` expresa una relación simétrica. Si almacenamos vecinos mediante listas, podemos representar una conexión entre vértices distintos guardando dos entradas: `v` en los vecinos de `u` y `u` en los vecinos de `v`.

```text
Dirigido:       0 ---> 1       1 no tiene por qué alcanzar a 0.
No dirigido:    0 ---- 1       Ambos son vecinos entre sí.
```

La simetría es una propiedad que las operaciones deben preservar; no aparece automáticamente por utilizar una lista de adyacencia.

Los archivos de esta semana adoptan dos modelos de almacenamiento ligeramente diferentes:

- En `Semana11_GrafoRepresentacion0.java`, las aristas dirigidas son únicas por par ordenado. Insertar dos veces la misma arista no debería cambiar el grafo después de la primera inserción. Se admiten lazos `u -> u`.
- En `Semana11_GrafoBFS1.java`, la clase de grafo no dirigido agrega entradas a las listas sin verificar duplicados. Una conexión repetida almacena entradas redundantes; un lazo agregado mediante `addUndirectedEdge(u,u)` almacena dos entradas en la misma lista.

Para BFS interpretaremos la existencia de una conexión independientemente de cuántas veces esté almacenada. Esta distinción entre una arista lógica y sus entradas físicas será importante al analizar costos.

#### 3. Identificadores, caminos y alcanzabilidad

En Java trabajaremos con identificadores compactos `0, 1, ..., n-1`. Esto permite acceder directamente a la colección de vecinos de un vértice y a su estado de descubrimiento. Por ejemplo, `adjacency.get(3)` y `seen[3]` localizan información asociada al mismo vértice.

Un camino de `u` a `v` conecta ambos vértices mediante aristas consecutivas, respetando su orientación cuando el grafo es dirigido. En sentido estricto, un camino simple no repite vértices; una sucesión que permite repeticiones es un paseo. Esta distinción no cambia las distancias mínimas no ponderadas: si un paseo repite un vértice, podemos eliminar el segmento cerrado entre ambas apariciones sin aumentar la longitud.

La longitud se mide en número de aristas, no en número de vértices. Por ejemplo, `0 -> 1 -> 2` tiene longitud 2. El camino trivial de un vértice a sí mismo tiene longitud 0.

Decimos que `v` es **alcanzable** desde `s` si existe un camino de `s` a `v`. La alcanzabilidad en un grafo dirigido no es necesariamente simétrica.

**Comprueba tu comprensión.** En el ejemplo de la sección 1, ¿es alcanzable `4` desde `0`? ¿Es alcanzable `0` desde `4`? ¿Por qué no basta conocer el conjunto de vértices para responder?

#### 4. Ciclos y el problema de repetir trabajo

Un grafo puede contener ciclos. Por ejemplo:

```text
0 ---> 1
^      |
|      v
3 <--- 2
```

Si seguimos vecinos sin recordar los vértices ya descubiertos, podemos repetir indefinidamente `0, 1, 2, 3, 0, ...`. Incluso en un árbol no dirigido, la arista que lleva de un hijo a su padre puede provocar retrocesos repetidos si se recorren todos los vecinos sin control.

En un árbol dirigido desde la raíz, donde cada vértice distinto de la raíz tiene un único padre y solo se exploran hijos, no necesitamos necesariamente ese control. En un grafo general no podemos asumir esta estructura.

La pregunta fundamental es: ¿cómo evitamos procesar indefinidamente el mismo trabajo sin perder vértices alcanzables?

### Bloque II. ADT, representación e invariantes

#### 5. El ADT Graph y sus contratos

Antes de decidir cómo almacenar las aristas, establecemos las operaciones del grafo dirigido de la primera actividad. La interfaz del archivo es:

```java
interface Graph {
    int nVertices();
    void addEdge(int source, int destination);
    void removeEdge(int source, int destination);
    boolean hasEdge(int source, int destination);
    List<Integer> outEdges(int vertex);
    int outDegree(int vertex);
}
```

La interfaz define firmas; el contrato establece su significado. Dos clases pueden implementar las mismas firmas y aun así comportarse de manera distinta si no respetan el contrato.

| Operación | Comportamiento lógico esperado |
|---|---|
| `nVertices()` | Devuelve el número fijo de vértices. |
| `addEdge(u,v)` | Al terminar, la arista `u -> v` existe exactamente una vez. |
| `removeEdge(u,v)` | Al terminar, la arista `u -> v` no existe; si no existía, el grafo no cambia. |
| `hasEdge(u,v)` | Devuelve si existe la arista dirigida `u -> v`. |
| `outEdges(u)` | Devuelve los destinos de las aristas salientes de `u`, sin duplicados en este ADT. |
| `outDegree(u)` | Devuelve la cantidad de destinos de las aristas salientes de `u`. |

En el modelo de la primera actividad, los argumentos que identifican vértices deben satisfacer `0 <= vertex < nVertices()`. El orden de `outEdges(u)` no está especificado por el contrato lógico. Además, las operaciones de inserción y eliminación no deben cambiar las demás aristas.

Distingue tres conceptos:

| Concepto | Pregunta que responde | Ejemplo |
|---|---|---|
| Precondición | ¿Qué debe ser cierto de los argumentos para una ejecución normal? | `u` y `v` son identificadores válidos. |
| Invariante de representación (RI) | ¿Qué debe ser cierto del estado interno en los puntos estables? | Toda entrada almacenada es un identificador válido. |
| Postcondición | ¿Qué garantiza la operación al retornar normalmente? | Después de `addEdge(u,v)`, la arista existe. |

Una operación puede detectar que no se cumple la condición de argumentos válidos y lanzar una excepción en lugar de realizar el cambio. En la primera actividad, `checkVertex` cumple esa función para la mayoría de los métodos; comprueba ambos extremos cuando corresponde. El `outDegree` de la matriz accede directamente a la fila y Java rechaza índices inválidos mediante una excepción de arreglo.

No confundas un argumento válido con un estado válido. El primero es una condición de la llamada; el segundo debe preservarse durante toda la vida útil del objeto, al menos en los límites de sus operaciones públicas.

#### 6. Un mismo grafo en dos representaciones

Utilicemos el ejemplo dirigido de cinco vértices de la sección 1. La lista de adyacencia y la matriz representan exactamente las mismas cuatro relaciones.

```text
Lista de adyacencia           Matriz de adyacencia
                               destino
0 -> [1, 3]                    0 1 2 3 4
1 -> [2]                   0   0 1 0 1 0
2 -> []                    1   0 0 1 0 0
3 -> [4]                   2   0 0 0 0 0
4 -> []                    3   0 0 0 0 1
                           4   0 0 0 0 0
                         origen (filas)
```

Cada lista interior contiene los vecinos salientes del vértice correspondiente. La fila `0 -> [1,3]` no representa el camino `0 -> 1 -> 3`. Representa dos aristas independientes que tienen el mismo origen.

En la matriz, `matrix[u][v]` contiene la información correspondiente a `u -> v`; no debemos intercambiar filas y columnas.

Un vértice puede tener grado de salida cero sin estar aislado: `4` recibe una arista de `3`, aunque su lista saliente está vacía.

**Comprueba tu comprensión.** Sin escribir código, determina `hasEdge(3,4)`, `hasEdge(4,3)`, `outDegree(0)` y `outDegree(4)`. ¿Qué cambiaría en las dos representaciones si eliminamos `0 -> 3`?

#### 7. Lista de adyacencia: representación, invariantes y operaciones

`AdjacencyListGraph` utiliza:

```java
private final List<List<Integer>> adjacency;
```

La implementación concreta utiliza `ArrayList` tanto para la colección exterior como para las interiores. Por ello, localizar `adjacency.get(u)` cuesta tiempo constante. Buscar un valor dentro de esa lista interior, en cambio, depende de cuántos vecinos contiene.

Sea `A[u]` la lista correspondiente al vértice `u`. El RI incluye:

1. Existen exactamente `n` listas interiores, todas inicializadas.
2. Cada entrada de cada lista es un identificador válido: `0 ≤ v < n`.
3. Ningún destino aparece repetido dentro de una misma lista.

La **función de abstracción** interpreta el estado interno como el conjunto de aristas:

`E = {(u, v) : v ∈ A[u]}`.

Esta correspondencia explica el significado de las listas. No es idéntica al RI: el RI describe qué estados físicos son admisibles y la función de abstracción explica qué grafo representa cada estado admisible.

El TODO `addEdge(source,destination)` tiene una obligación concreta: cumplir la postcondición de inserción sin romper el RI ni alterar aristas distintas. Antes de programar, analiza qué debe ocurrir en dos casos: el destino ya existe y el destino todavía no existe. Pregúntate en qué momento deben validarse los argumentos y qué operación permite consultar pertenencia a una lista. No uses el ejemplo del `main` como sustituto de esta especificación.

El método existente `removeEdge` utiliza:

```java
adjacency.get(source).remove(Integer.valueOf(destination));
```

En una `List<Integer>`, `remove(int)` elimina por posición, mientras que `remove(Object)` elimina por valor. Esta diferencia de sobrecarga es esencial: si la lista contiene `[2, 7, 4]`, `remove(2)` elimina el elemento de índice 2 (el valor 4), mientras que `remove(Integer.valueOf(2))` elimina el valor 2.

`outEdges` devuelve una vista no modificable mediante `Collections.unmodifiableList(...)`. La vista impide que el cliente modifique la colección a través de ella, pero no es una copia independiente: puede reflejar cambios posteriores realizados por el grafo. La clase mantiene así el control de sus modificaciones.

#### 8. Matriz de adyacencia: representación, invariantes y operaciones

`AdjacencyMatrixGraph` utiliza:

```java
private final boolean[][] matrix;
```

El RI exige que existan `n` filas, cada una de longitud `n`. Cada posición almacena un booleano. La función de abstracción es:

`E = {(u, v) : matrix[u][v] = true}`.

Una matriz booleana representa por construcción una sola presencia por par ordenado; las posiciones de la diagonal representan lazos. Agregar dos veces una arista equivale a escribir `true` en la misma posición. Eliminarla equivale a escribir `false`.

Consultar una arista específica requiere un acceso directo. Sin embargo, enumerar todos los vecinos exige examinar cada posición de la fila, aunque solo haya una arista presente.

El `outEdges` de esta implementación construye una lista nueva de destinos; no devuelve una vista de la matriz. El `outDegree` real del archivo cuenta directamente los booleanos de la fila, sin construir esa lista temporal.

Para modelar un grafo no dirigido mediante esta representación, el RI incluiría la simetría `matrix[u][v] == matrix[v][u]`. Esa condición no se exige en el archivo de representación dirigido que estamos utilizando.

#### 9. Elegir la representación según el trabajo

Sea `k` el número de vecinos salientes de un vértice `u` en el grafo dirigido de la primera actividad. Estos son los costos de las implementaciones concretas, considerando operaciones elementales y el modelo usual de arreglos dinámicos.

| Operación | Lista de adyacencia | Matriz de adyacencia |
|---|---:|---:|
| Construir un grafo vacío con `n` vértices | `Θ(n)` | `Θ(n²)` |
| `nVertices()` | `Θ(1)` | `Θ(1)` |
| `hasEdge(u,v)` | `O(1 + k)` | `Θ(1)` |
| `addEdge(u,v)` sin duplicados | `O(1 + k)` en el peor caso | `Θ(1)` |
| `removeEdge(u,v)` | `O(1 + k)` | `Θ(1)` |
| Obtener `outEdges(u)` | `Θ(1)` (vista) | `Θ(n)` |
| Enumerar vecinos mediante `outEdges(u)` | `Θ(1 + k)` | `Θ(n)` |
| `outDegree(u)` | `Θ(1)` | `Θ(n)` |
| Espacio lógico de almacenamiento | `Θ(n + m)` | `Θ(n²)` |

Las cotas incluyen el trabajo constante aun cuando `k = 0`. Para `hasEdge`, la búsqueda puede terminar antes, pero en el peor caso examina los `k` destinos. En `addEdge`, buscar duplicados cuesta hasta `O(1 + k)`; agregar al final de `ArrayList` cuesta `O(1)` amortizado y puede costar `O(1 + k)` si requiere crecimiento. En `removeEdge`, buscar y desplazar referencias pueden requerir trabajo lineal en `k`.

La memoria de la lista se expresa según vértices y entradas almacenadas, sin contar sobrecapacidad histórica. En Java, un `ArrayList` que ha crecido y después ha sufrido eliminaciones puede conservar una capacidad superior a su tamaño. El espacio físico reservado puede depender de esas capacidades, no solo del número actual de aristas. No confundas entradas lógicas con bytes exactos de la JVM.

Un grafo disperso tiene pocas aristas en relación con las posiciones posibles. Uno denso tiene una cantidad del orden de `n²` aristas. La matriz reserva `n²` posiciones incluso si no existe ninguna arista; la lista conserva principalmente las relaciones existentes. Sin embargo, si dominan las consultas exactas `hasEdge(u,v)` y la memoria es suficiente, una matriz puede ser una buena decisión.

**Comprueba tu comprensión.** Si cada vértice tiene como máximo tres vecinos, ¿la consulta `hasEdge` sobre la lista sigue teniendo que crecer necesariamente con `n`? ¿Qué se gana y qué se pierde si se reemplazan las listas interiores por conjuntos hash? Recuerda que los costos esperados de hashing no son garantías de peor caso y que el orden de recorrido puede cambiar.

### Bloque III. Construir la búsqueda en anchura

#### 10. De almacenar relaciones a explorar lo alcanzable

El segundo archivo, `Semana11_GrafoBFS1.java`, utiliza una clase interna `Graph` más pequeña, con `nVertices()`, `outEdges(vertex)` y `addUndirectedEdge(a,b)`. Su objetivo es estudiar el recorrido, no repetir todas las operaciones de la primera actividad.

BFS (*Breadth-First Search*, búsqueda en anchura o amplitud) parte de un vértice origen `source`. Necesitamos resolver tres preguntas:

- ¿Qué vértices son alcanzables desde el origen?
- ¿En qué orden podemos explorar esos vértices por niveles?
- ¿Cuál es la distancia mínima en número de aristas hasta cada vértice alcanzable?

Durante la exploración distinguimos los vértices no descubiertos, los descubiertos pendientes de procesamiento y los ya procesados. Mientras se ejecuta el cuerpo del bucle existe además un vértice actual cuyos vecinos se están examinando.

#### 11. `seen`: pertenencia mediante acceso directo

La pregunta repetida de BFS es: ¿ya descubrimos este vértice? Lógicamente necesitamos pertenencia a un conjunto, un concepto de la Semana 10. Como los identificadores son compactos, podemos representarlo mediante un arreglo:

```java
boolean[] seen = new boolean[graph.nVertices()];
```

En Java, las posiciones comienzan en `false`. Consultar o modificar `seen[v]` cuesta tiempo constante. No necesitamos calcular un hash para una clave que ya es un índice válido.

| Estado | `seen[v]` | ¿Está en la cola? |
|---|---|---|
| No descubierto | `false` | No |
| Descubierto pendiente | `true` | Sí |
| Procesado | `true` | No |

Esta tabla describe los límites de las iteraciones de BFS; el vértice que se está procesando durante una iteración también tiene `seen[v] == true`, pero ya salió de la cola. Por eso `seen` no significa necesariamente "procesado".

#### 12. ¿Por qué una Queue y no una Stack?

Descubrir un vértice no significa procesar inmediatamente sus vecinos. Necesitamos mantener trabajo pendiente y determinar cuál será el próximo elemento.

```java
Queue<Integer> queue = new ArrayDeque<>();
```

La política FIFO establece que el primer pendiente en llegar es el primero en salir. Si procesamos el origen `0` y descubrimos primero `1` y luego `2`, ambos deben quedar delante de los vértices que se descubran a partir de ellos.

```text
            0                 nivel 0
           / \
          1   2               nivel 1
          |   |
          3   4               nivel 2
              |
              5               nivel 3
```

Después de procesar `1`, la cola contiene `[2,3]`. El vértice `2`, que pertenece al nivel de `1`, será procesado antes que `3`, perteneciente al siguiente nivel.

La estructura auxiliar no es una decisión sintáctica. FIFO controla el orden de exploración. Una pila con política LIFO no garantiza este orden por capas y, si se fija una distancia al descubrir por primera vez un vértice, puede registrar un camino más largo que el mínimo.

#### 13. El mecanismo de descubrimiento

El siguiente pseudocódigo expresa el patrón de `bfsOrder` del archivo, sin sustituir la actividad de `bfsDistances`:

```text
registrar el origen como descubierto y pendiente
mientras existan pendientes:
    retirar el pendiente más antiguo
    registrar su procesamiento
    examinar sus vecinos
    para cada vecino todavía no descubierto:
        marcarlo como descubierto
        agregarlo al final de la cola
```

El archivo real agrega inicialmente `source` a la cola y lo marca inmediatamente después, antes de comenzar el bucle. Como no hay procesamiento entre esas dos instrucciones, el estado al entrar en el bucle es correcto. Para los demás vértices marca antes de encolar. Esta lectura usa la política equivalente de marcar y luego encolar como una única acción lógica de descubrimiento.

Cada vértice nuevo se registra antes de que se pueda volver a considerar como candidato a entrar en la cola. Esta decisión garantiza una única inserción por vértice.

#### 14. Un contraejemplo y tres políticas de marcado

Considera el rombo no dirigido `0-1`, `0-2`, `1-3`, `2-3`, con vecinos examinados en ese orden. Si no se marca `3` cuando se descubre desde `1`, el vértice `2` puede volver a encolarlo.

```text
    0
   / \
  1   2
   \ /
    3
```

| Paso | Marcado al descubrir | Marcado tardío con duplicados pendientes |
|---|---|---|
| Procesar 0 | `[1,2]` | `[1,2]` |
| Procesar 1 | `[2,3]` | `[2,3]` |
| Procesar 2 | `[3]` | `[3,3]` |

No todo marcado tardío es incorrecto. Si cada extracción comprueba si el vértice ya fue procesado, descarta repetidos y solo expande sus vecinos la primera vez, es posible conservar un recorrido BFS válido. Para obtener distancias se puede guardar con cada entrada su nivel candidato y fijar la distancia definitiva en la primera extracción. La cola, sin embargo, puede crecer proporcionalmente al número de entradas de adyacencia examinadas.

Una variante distinta, que asigna la distancia cada vez que encuentra un vecino no marcado y solo lo marca al retirarlo, puede sobrescribir distancias correctas. El siguiente triángulo basta para demostrarlo:

```text
    0
   / \
  1---2
```

| Después de procesar | Política de esta semana: distancias; cola | Variante que sobrescribe: distancias; cola |
|---|---|---|
| 0 | `[0,1,1]`; `[1,2]` | `[0,1,1]`; `[1,2]` |
| 1 | `[0,1,1]`; `[2]` | `[0,1,2]`; `[2,2]` |
| Primera extracción de 2 | `[0,1,1]`; `[]` | `[0,1,2]`; `[2]` |

En la última columna queda una extracción adicional de `2`, que puede descartarse si existe esa comprobación. Descartarla no corrige por sí solo la distancia ya sobrescrita. El resultado correcto es `[0,1,1]`.

La conclusión es que una ejecución puede terminar y descubrir los vértices adecuados, pero obtener distancias incorrectas. También puede obtener distancias correctas y realizar trabajo redundante. Correctitud y eficiencia deben verificarse por separado.

**Comprueba tu comprensión.** ¿Por qué el rombo detecta inserciones repetidas, pero no necesariamente una distancia incorrecta? ¿Qué propiedad adicional del triángulo permite detectar ese defecto?

### Bloque IV. Correctitud y complejidad

#### 15. El contrato de `bfsDistances`

El método pendiente de la segunda actividad tiene la firma:

```java
static int[] bfsDistances(Graph graph, int source)
```

Su ejecución normal presupone un grafo válido, un origen válido y ausencia de modificaciones del grafo durante el recorrido. El arreglo retornado debe tener longitud `graph.nVertices()` y cumplir:

- La posición del origen contiene `0`.
- Cada vértice alcanzable contiene la mínima cantidad de aristas necesaria para llegar desde el origen.
- Cada vértice no alcanzable contiene `-1`.

La marca `-1` es adecuada porque una distancia válida en número de aristas nunca es negativa. Mientras se ejecuta el recorrido, `-1` significa todavía no descubierto; al terminar, significa inalcanzable. No confundas estas dos interpretaciones temporales.

Podemos reutilizar el mismo arreglo como representación del estado de descubrimiento. Si `distance[v] >= 0`, el vértice ya recibió un nivel. Si descubrimos `v` desde un vértice `u` con nivel conocido, el camino que justifica ese descubrimiento tiene una arista adicional.

La pregunta que debes resolver en la actividad es cómo adaptar el mecanismo de `bfsOrder` para que ese nivel se registre una sola vez y permanezca asociado al vértice correcto. Decide cómo inicializar los valores, cómo representar pertenencia y en qué momento fijar la distancia. No hace falta inventar un recorrido distinto.

#### 16. Invariantes de bucle y terminación

Denotemos por `d[v]` el nivel calculado por el algoritmo. Todavía no suponemos que sea la distancia mínima real.

Consideremos los siguientes invariantes en el inicio de cada iteración del bucle, antes de retirar el siguiente vértice:

1. Cada vértice descubierto tiene un nivel no negativo y un camino desde el origen de exactamente esa longitud, formado exclusivamente por vértices ya descubiertos. El origen tiene nivel cero.
2. La cola contiene exactamente los vértices descubiertos que todavía no se han procesado. Cada uno aparece una sola vez.
3. Si el frente tiene nivel `h`, los niveles en la cola son no decrecientes y pertenecen a `{h, h + 1}`. La cola vacía satisface la propiedad de manera trivial.
4. Todos los vértices procesados tienen niveles no mayores que el del frente, cuando existe un frente.

**Inicialización.** Antes de comenzar el bucle solo está descubierto el origen. Su camino tiene cero aristas y es el único elemento de la cola. Todos los invariantes se cumplen.

**Mantenimiento.** Supongamos que los invariantes se cumplen y que retiramos un vértice `u` de nivel `h`. Cada nuevo vecino `v` recibe nivel `h + 1`. Existe un camino de esa longitud: se prolonga el camino que justifica el nivel de `u` mediante la arista `u -> v`. Como `v` aún no estaba descubierto, no figuraba en ese camino y no se introduce ninguna repetición. Los vecinos ya descubiertos no vuelven a encolarse ni cambian de nivel. Los pendientes que quedan tienen nivel `h` o `h + 1`; añadir al final elementos de nivel `h + 1` conserva el orden. Al terminar de examinar los vecinos de `u`, este queda procesado. Si la cola sigue teniendo elementos de nivel `h`, su frente continúa en ese nivel; de lo contrario, el nuevo frente tiene nivel `h + 1`. El nivel de los procesados no supera el del nuevo frente.

Por tanto, los invariantes se conservan. En particular, los niveles de los vértices extraídos de la cola forman una secuencia no decreciente. No hemos utilizado todavía ninguna propiedad de las distancias mínimas reales.

**Terminación.** Cada vértice entra como máximo una vez en la cola, y hay `n` vértices. Cada iteración retira un elemento y procesa una colección finita de vecinos. Por tanto, se ejecutan como máximo `n` iteraciones y el bucle termina. Una función variante en los límites de las iteraciones es el número de vértices todavía no procesados, incluyendo los no descubiertos: disminuye en uno por cada iteración y nunca es negativa.

Esto establece la terminación y parte del comportamiento del recorrido. Falta probar que descubre exactamente lo alcanzable y que sus niveles son óptimos.

#### 17. Demostración de alcanzabilidad y distancia mínima

Sea `δ(s, v)` la distancia mínima real desde el origen `s` hasta `v`, medida en aristas. Si no existe un camino, consideramos que `δ(s, v)` es infinita; el programa utiliza `-1` para representar esa situación.

**Alcanzabilidad.** Todo vértice descubierto es alcanzable porque, por el invariante 1, su descubrimiento está justificado por un camino desde `s`. Para probar la otra dirección, toma cualquier camino desde `s` hasta `v`. El origen se descubre al inicio. Si un vértice de ese camino fue descubierto, terminará siendo procesado, porque BFS termina con la cola vacía. Al examinar la arista hacia el siguiente vértice, este ya estará descubierto o se descubrirá en ese momento. Repetir este argumento a lo largo del camino demuestra que también se descubre `v`.

**Primera desigualdad.** Para un vértice descubierto, el algoritmo tiene un camino de longitud `d[v]`. Como `δ(s, v)` es la mínima longitud posible:

`δ(s, v) ≤ d[v]`.

No podemos concluir igualdad solo a partir de la existencia de un camino.

**Segunda desigualdad.** Cuando se procesa `u`, para cada arista `u -> v` se cumple que el nivel definitivo de `v` es como máximo `d[u] + 1`. Si `v` no estaba descubierto, recibe exactamente ese nivel. Si ya estaba descubierto, o bien es el origen, o bien recibió su nivel durante el procesamiento de un vértice anterior o durante la iteración actual. Como los niveles de procesamiento son no decrecientes, aquel nivel no puede superar `d[u] + 1`. Los niveles asignados no se sobrescriben.

Tomemos ahora un camino mínimo desde `s` hasta un vértice alcanzable `v`, de longitud `k = δ(s, v)`:

`s = x₀, x₁, …, xₖ = v`.

Todos sus vértices serán procesados, según la propiedad de alcanzabilidad. Tenemos `d[x₀] = 0` y, para cada arista consecutiva, `d[xᵢ] ≤ d[xᵢ₋₁] + 1`. Por inducción sobre `i`, se obtiene `d[xᵢ] ≤ i`. En particular:

`d[v] ≤ k = δ(s, v)`.

Las dos desigualdades permiten concluir:

`d[v] = δ(s,v)`

para todo vértice alcanzable. Los restantes nunca son descubiertos y conservan `-1` al terminar.

La correctitud total combina terminación y cumplimiento de la postcondición. Observa que el argumento no depende del orden particular de los vecinos dentro de cada lista, sino de la política FIFO, la estabilidad del nivel asignado y el examen de todas las aristas salientes de los vértices alcanzables.

**Comprueba tu comprensión.** ¿Cuál de las dos desigualdades puede fallar si sustituimos FIFO por LIFO? ¿Por qué demostrar únicamente que cada valor calculado corresponde a un camino real no demuestra que sea mínimo?

#### 18. Complejidad derivada del trabajo real

En lugar de memorizar `O(V + E)`, contemos qué realiza BFS. Sean:

- `n`: número total de vértices.
- `R`: conjunto de vértices alcanzables desde el origen; `r = |R|`.
- `a(u)`: número de entradas físicas en la lista de vecinos de `u`.
- `A_R = Σ[u ∈ R] a(u)`: número de entradas de adyacencia examinadas en el recorrido.

En el grafo dirigido sin duplicados, `a(u)` es el grado de salida de `u`. En la clase del segundo archivo, las entradas repetidas también cuentan, porque deben examinarse aunque no provoquen nuevos descubrimientos.

**Con listas de adyacencia:** inicializar un arreglo de longitud `n` cuesta `Θ(n)`. Cada vértice alcanzado se encola y desencola una vez: `Θ(r)` de trabajo agregado en la cola bajo el modelo amortizado de `ArrayDeque`. Examinar las entradas cuesta `Θ(A_R)` cuando hay entradas, más el costo constante por lista, ya incluido en `Θ(r)`. Así:

`T_lista = Θ(n + r + A_R) = Θ(n + A_R)`.

Como `r ≤ n`, el término `r` queda absorbido por `n`.

Para un grafo dirigido sin duplicados, la suma de grados de salida de todos los vértices es `m`: cada arista tiene un único origen. Para un grafo no dirigido con dos entradas por arista lógica, la suma de las longitudes de las listas es `2m`, contando dos veces cada lazo si se admiten lazos mediante ese esquema. En ausencia de duplicados adicionales, obtenemos la cota habitual `O(n + m)`. Cuando todos los vértices son alcanzables, obtenemos además la cota ajustada `Θ(n + m)`.

**Con matriz de adyacencia:** si adaptamos el mismo recorrido para usar la interfaz de la primera actividad, enumerar los vecinos de cada vértice alcanzado examina `n` posiciones. Por tanto:

`T_matriz = Θ(n + r·n)`.

En el peor caso `r = n`, lo que da `Θ(n²)`. Si el origen está aislado, `r = 1` y ambas versiones requieren `Θ(n)` de tiempo en este modelo, debido a la inicialización y, en la matriz, a la exploración de una fila. El segundo archivo implementa BFS con listas; el caso de matriz es un análisis de una adaptación, no una afirmación de que el código actual ejecute BFS sobre ambas representaciones.

**Espacio auxiliar:** la marca de descubrimiento o el arreglo de distancias requiere `Θ(n)`. La cola y el resultado de `bfsOrder` contienen como máximo `r` vértices. Si se adapta BFS a una matriz con el método `outEdges` existente, la lista temporal de vecinos de un vértice contiene como máximo `n` elementos. El espacio auxiliar máximo es `Θ(n)`, excluyendo el grafo de entrada e incluyendo los arreglos de resultado. Los bytes de cada objeto y las capacidades internas son detalles físicos; en estas colecciones auxiliares recién creadas, la cantidad máxima de elementos durante la ejecución sigue acotada por `n`.

| Escenario | Lista | Matriz |
|---|---|---|
| Todos alcanzables, sin duplicados redundantes | `Θ(n + m)` | `Θ(n²)` |
| Origen aislado, sin lazos | `Θ(n)` | `Θ(n)` |
| Entradas repetidas en listas | `Θ(n + A_R)` | No hay entradas repetidas por par en una matriz booleana |
| Espacio auxiliar de BFS | `Θ(n)` | `Θ(n)` |

**Nota sobre notación.** `O` expresa una cota superior y `Θ` expresa una cota ajustada por arriba y por abajo. Una cota superior válida no siempre describe con precisión el trabajo de una entrada particular. Las expresiones ajustadas anteriores cuentan trabajo en el modelo indicado; no predicen directamente segundos de ejecución.

### Bloque V. Trazas, verificación y aplicaciones

#### 19. Traza completa: el grafo de la actividad

El `main` de `Semana11_GrafoBFS1.java` construye un grafo no dirigido con siete vértices y las aristas `0-1`, `0-2`, `1-3`, `2-4` y `4-5`, agregadas en ese orden. El vértice `6` permanece aislado.

```text
         0
        / \
       1   2
       |   |
       3   4
           |
           5          6 (aislado)
```

| Vértice | Lista de vecinos |
|---:|---|
| 0 | `[1,2]` |
| 1 | `[0,3]` |
| 2 | `[0,4]` |
| 3 | `[1]` |
| 4 | `[2,5]` |
| 5 | `[4]` |
| 6 | `[]` |

Desde `0`, cada fila de la siguiente tabla representa el estado al terminar de procesar el vértice indicado. El frente de la cola se muestra a la izquierda.

| Paso | Procesado en este paso | Descubiertos en este paso | Cola después | `distance` |
|---:|---|---|---|---|
| 0 | - | 0 | `[0]` | `[0,-1,-1,-1,-1,-1,-1]` |
| 1 | 0 | 1, 2 | `[1,2]` | `[0,1,1,-1,-1,-1,-1]` |
| 2 | 1 | 3 | `[2,3]` | `[0,1,1,2,-1,-1,-1]` |
| 3 | 2 | 4 | `[3,4]` | `[0,1,1,2,2,-1,-1]` |
| 4 | 3 | - | `[4]` | `[0,1,1,2,2,-1,-1]` |
| 5 | 4 | 5 | `[5]` | `[0,1,1,2,2,3,-1]` |
| 6 | 5 | - | `[]` | `[0,1,1,2,2,3,-1]` |

Detengámonos en el paso 2. El vértice `2` está en la cola con distancia 1 y el vértice `3` con distancia 2. Este estado permite observar directamente el invariante por niveles de la sección 16. El vértice `3` no puede adelantarse al `2`, aunque acabe de descubrirse.

El orden de procesamiento es `[0,1,2,3,4,5]`. Las distancias forman el arreglo `[0,1,1,2,2,3,-1]`. Los dos resultados tienen significados distintos: el primero es una secuencia de procesamiento y el segundo responde una consulta por identificador.

En un grafo no dirigido, un BFS desde `0` explora la región alcanzable desde ese origen, no necesariamente todas las regiones del grafo. El vértice `6` no aparece en el orden y conserva `-1` en el arreglo. No es un error del algoritmo.

**El orden exacto no es una garantía universal.** En el rombo de la sección 14, si se invierte el orden de inserción de las aristas `0-1` y `0-2`, puede obtenerse `[0,2,1,3]` en lugar de `[0,1,2,3]`. Ambos recorridos son válidos y ambos asignan `[0,1,1,2]` como distancias. Una prueba que exige exactamente una secuencia solo es apropiada si se ha fijado también el orden de enumeración de vecinos.

#### 20. Verificar contratos y detectar defectos

Una prueba comprueba una propiedad en una ejecución concreta; una demostración establece una propiedad para todas las entradas que satisfacen las condiciones del algoritmo. Ambas son necesarias para desarrollar y evaluar una estructura de datos con rigor.

**20.1. Pruebas de la representación**

Usa una instancia nueva del grafo dirigido de la sección 6 para cada fila, salvo cuando se indique un estado diferente. Los resultados son expectativas del contrato de la primera actividad, una vez que se haya implementado el TODO.

| Caso | Resultado esperado | Propiedad verificada |
|---|---|---|
| `hasEdge(0,1)` y `hasEdge(1,0)` | `true`, `false` | Dirección de las aristas. |
| `outEdges(0)` | Contiene exactamente 1 y 3 | Correspondencia entre estado lógico y físico. |
| `outDegree(4)` | `0` | Grado de salida, distinto del grado de entrada. |
| Insertar nuevamente `0 -> 1` | Vecinos de 0 sin cambios; grado 2 | Unicidad e idempotencia. |
| Eliminar `0 -> 3` | `hasEdge(0,3)` falso; `hasEdge(0,1)` verdadero | Eliminación y preservación de las demás aristas. |
| Eliminar `2 -> 4` | Estado lógico sin cambios | Eliminación de una arista ausente. |
| Insertar `0 -> 5` | `IndexOutOfBoundsException`; estado sin cambios | Validar destino antes de modificar. |
| Insertar `-1 -> 0` | `IndexOutOfBoundsException`; estado sin cambios | Validar origen. |
| Insertar `2 -> 2` | `hasEdge(2,2)` verdadero; grado de 2 igual a 1 | Política de lazos del grafo dirigido. |
| Construir un grafo con cero vértices | `nVertices() == 0`; ningún identificador válido | Límite inferior del tamaño. |

Una prueba cruzada consiste en crear el mismo grafo dirigido mediante ambas implementaciones y comparar `hasEdge(u,v)` para todos los pares válidos. Si difieren, al menos una implementación incumple la correspondencia esperada. Si coinciden, eso no prueba que ambas sean correctas: podrían compartir el mismo defecto. Por ello también se necesita un conjunto de aristas esperado, independiente de las implementaciones.

Al comparar `outEdges`, utiliza el conjunto de destinos como criterio lógico cuando no se haya especificado orden; comprueba también ausencia de duplicados y concordancia con `outDegree`. Comparar solamente conjuntos ocultaría entradas repetidas indebidas.

**20.2. Pruebas de BFS**

Para los grafos no dirigidos de la tabla, las aristas se agregan en el orden indicado. Los resultados de `bfsDistances` son las expectativas que debe satisfacer el método una vez implementado; no se afirma que el TODO actual produzca esas salidas.

| Grafo/origen | Orden esperado con ese almacenamiento | Distancias obligatorias |
|---|---|---|
| Grafo de la sección 19, desde 0 | `[0,1,2,3,4,5]` | `[0,1,1,2,2,3,-1]` |
| Mismo grafo, desde 3 | `[3,1,0,2,4,5]` | `[2,1,3,0,4,5,-1]` |
| Un solo vértice, desde 0 | `[0]` | `[0]` |
| Tres vértices, solo `1-2`, desde 0 | `[0]` | `[0,-1,-1]` |
| Ciclo `0-1,1-2,2-3,3-0`, desde 0 | `[0,1,3,2]` | `[0,1,2,1]` |
| Rombo `0-1,0-2,1-3,2-3`, desde 0 | `[0,1,2,3]` | `[0,1,1,2]` |
| Rombo `0-2,0-1,1-3,2-3`, desde 0 | `[0,2,1,3]` | `[0,1,1,2]` |
| Triángulo `0-1,0-2,1-2`, desde 0 | `[0,1,2]` | `[0,1,1]` |
| `0-1` dos veces, luego `1-2`, desde 0 | `[0,1,2]` | `[0,1,2]` |
| Lazo `0-0`, luego `0-1`, desde 0 | `[0,1]` | `[0,1]` |

Los casos de rombo y triángulo tienen funciones diferentes. Para detectar exceso de inserciones en la cola se necesita una observación interna o un contador de encolados; una salida correcta por sí sola no permite inferir cuántas inserciones ocurrieron. Para detectar sobrescritura de distancias, el triángulo permite observar directamente un resultado incorrecto.

Prueba también orígenes fuera de rango y el grafo vacío. El método existente `bfsOrder` no valida explícitamente el origen mediante un método auxiliar; el acceso a `seen[source]` rechaza un índice fuera de rango con `ArrayIndexOutOfBoundsException`, subtipo de `IndexOutOfBoundsException`. El método `bfsDistances` aún está pendiente de implementación. Es importante distinguir el contrato que se desea verificar de las garantías explícitas que ofrece el código disponible.

**20.3. Un defecto de representación que una excepción no corrige**

El segundo archivo contiene realmente este método:

```java
void addUndirectedEdge(int a, int b) {
    adjacency.get(a).add(b);
    adjacency.get(b).add(a);
}
```

Supongamos que el grafo tiene cinco vértices y se llama `addUndirectedEdge(0,7)` sobre un estado inicialmente vacío. La primera instrucción puede almacenar 7 como vecino de 0. La segunda falla porque no existe la lista de índice 7. Java no deshace automáticamente la primera modificación.

```text
Estado inicial:            0 -> []
Después del primer cambio: 0 -> [7]
Segundo cambio:            excepción
Estado restante:           0 -> [7] (inválido)
```

Se ha violado el RI de rango y el grafo ya no representa una relación simétrica válida sobre sus vértices. Que se haya lanzado una excepción no implica que el estado sea correcto. Una modificación robusta debe validar ambos extremos antes de realizar cualquiera de las dos inserciones.

Además, la clase devuelve directamente la lista interna en `outEdges`. Un cliente que modifique esa lista puede romper el RI de rango o simetría. La primera actividad ofrece una vista no modificable para evitar ese tipo de alteración a través de su API.

Estas son limitaciones del ejemplo mínimo de BFS; no se deben ocultar ni confundir con defectos del algoritmo BFS bajo sus precondiciones. Las actividades de la semana conservan sus objetivos originales.

#### 21. Tres aplicaciones: modelar antes de programar

**21.1. Redes de computadoras: distancia en saltos**

Supongamos que una aplicación mantiene una topología de dispositivos y enlaces. Queremos identificar qué dispositivos pueden alcanzarse desde un servidor y cuántos saltos mínimos los separan.

```text
Servidor -- R1 -- R2 -- Equipo A
    |                    |
    +-------- R3 --------+
              |
           Equipo B
```

Los vértices son dispositivos; las aristas indican conexiones utilizables en el modelo. Si el enlace es bidireccional, puede representarse mediante dos entradas de adyacencia. Un `Map<String,Integer>` puede asociar nombres de dispositivos con identificadores compactos, permitiendo reutilizar arreglos para las marcas y distancias.

Para una topología dispersa, las listas de adyacencia evitan recorrer pares sin conexión. BFS desde el servidor permite identificar equipos alcanzables y calcular el mínimo número de saltos. Deben conservarse la correspondencia entre identificadores y dispositivos, el rango de los vecinos y la simetría cuando el modelo la exige.

La cantidad de saltos no equivale a latencia, congestión ni ancho de banda. BFS tampoco sustituye los protocolos reales de enrutamiento: resuelve una consulta concreta sobre la topología que se le proporciona.

**21.2. Ingeniería de software: dependencias directas e indirectas**

Una aplicación mantiene módulos y relaciones de dependencia. Si `A -> B` significa "A requiere B", un recorrido desde A identifica dependencias transitivas alcanzables.

```text
A -> B -> D
|         ^
v         |
C --------+
|
v
E
```

B y C tienen distancia 1 desde A. D y E tienen distancia 2. D se descubre desde una de las dos rutas posibles, pero no debe procesarse dos veces por ese motivo.

El modelo es dirigido. Invertir las aristas cambiaría la pregunta: podríamos buscar qué módulos dependen, directa o indirectamente, de un módulo dado. En un grafo disperso, las listas permiten que el recorrido se concentre en las dependencias almacenadas.

La distancia expresa la cadena de dependencias de menor longitud, no el número total de dependencias ni el orden correcto de compilación. Este último problema requiere condiciones y algoritmos diferentes que no se estudian esta semana.

**21.3. Redes sociales: grados de separación**

Si una relación de amistad se considera mutua, un grafo no dirigido permite representar conexiones entre usuarios. Desde un usuario inicial, BFS calcula qué otros usuarios están a uno, dos o más grados de separación.

La aplicación puede construir un histograma que asocie cada distancia con el número de usuarios de ese nivel. Esto conecta `bfsDistances` con el ADT `Map` de la Semana 10. Una distribución por niveles permite describir la región alcanzable, sin confundir la distancia de conexión con afinidad, confianza o influencia social.

En redes grandes y dispersas, una matriz densa puede exigir una cantidad prohibitiva de posiciones. Las listas son una alternativa natural si dominan los recorridos de vecinos. La elección sigue dependiendo del patrón de operaciones, no solamente del nombre de la aplicación.

#### 22. Del análisis teórico al conteo de operaciones

Considera una familia de grafos dirigidos con `n ≥ 4`, donde cada vértice `u` tiene tres vecinos: `(u+1)%n`, `(u+2)%n` y `(u+3)%n`. Estas aristas son distintas y la primera permite llegar a todos los vértices desde cualquier origen. Por tanto, `m = 3n` y `r = n`.

En una ejecución BFS que examina todos los vecinos:

| Número de vértices | Entradas examinadas con lista | Posiciones examinadas con matriz | Cociente matriz/lista |
|---:|---:|---:|---:|
| 100 | 300 | 10 000 | 33,33 |
| 1 000 | 3 000 | 1 000 000 | 333,33 |
| 10 000 | 30 000 | 100 000 000 | 3 333,33 |

Estos valores son resultados de un conteo matemático, no mediciones de ejecución. La comparación excluye inicialización de estructuras y otras operaciones del algoritmo. Tampoco equivale a una relación de tiempos de reloj: examinar una entrada de lista y una posición de matriz puede tener costos físicos diferentes.

**Práctica de instrumentación opcional.** Una vez resueltas las actividades, agrega contadores temporales de inserciones en la cola y de entradas de vecinos examinadas. Si adaptas el recorrido a la matriz, cuenta las posiciones examinadas dentro de `outEdges`, no solamente los vecinos que devuelve. Comienza con tamaños pequeños; no es necesario reservar una matriz de 100 millones de posiciones para comprobar la fórmula. El informe debe distinguir predicción teórica, conteo observado y posibles diferencias. No se requiere utilizar bibliotecas externas ni realizar un benchmark de tiempos.

Si duplicas cada arista de una representación por lista, el conjunto lógico de conexiones no cambia. Predice qué ocurre con las distancias, la cantidad de encolados y el número de entradas examinadas. Ese experimento permite separar correctitud lógica de eficiencia física.

### Bloque VI. Integración y síntesis

#### 23. Reconstrucción de los algoritmos y errores frecuentes

La primera actividad solicita implementar `AdjacencyListGraph.addEdge`. La segunda solicita implementar `bfsDistances`. Antes de escribir cada método, identifica el contrato, los invariantes que debe preservar, las operaciones que necesita y las pruebas que podrían refutar tu implementación.

Para `addEdge`, verifica el rango, la unicidad y la correspondencia de las aristas sin alterar otras relaciones. Para `bfsDistances`, establece qué representa cada valor del arreglo, qué garantiza la cola, cuándo una distancia puede asignarse por primera vez y por qué no debe sobrescribirse. Utiliza las trazas y contraejemplos de esta lectura para comprobar tu razonamiento. No se requiere cambiar los archivos para introducir bibliotecas avanzadas.

| Afirmación problemática | Corrección conceptual |
|---|---|
| Un grafo es un dibujo. | El dibujo visualiza una estructura lógica de vértices y aristas. |
| `u -> v` implica `v -> u`. | Solo si el modelo es no dirigido o ambas aristas están presentes. |
| Una lista de vecinos representa un camino. | Representa relaciones independientes con un origen común. |
| Validar un argumento y preservar un RI es lo mismo. | Una condición se refiere a la llamada y la otra al estado interno. |
| La lista siempre permite `addEdge` y `hasEdge` en tiempo constante. | En esta implementación la búsqueda de pertenencia depende del grado. |
| La matriz siempre es peor. | Puede favorecer las consultas directas cuando la memoria lo permite. |
| `seen[v]` significa que `v` ya fue procesado. | Significa descubierto; puede estar pendiente. |
| Marcar al retirar siempre produce resultados incorrectos. | Algunas variantes son válidas, pero pueden generar duplicados pendientes. |
| Si BFS termina, sus distancias necesariamente son mínimas. | La optimalidad requiere una demostración adicional. |
| BFS siempre visita todos los vértices. | Solo los alcanzables desde el origen. |
| Existe un único orden BFS correcto. | Puede variar según la enumeración de vecinos; las distancias son invariantes. |
| El costo de BFS siempre es `O(V + E)`. | Depende de la representación y de cuántas entradas físicas se examinan. |
| BFS minimiza cualquier costo de un camino. | Minimiza número de aristas, no pesos arbitrarios. |
| `remove(v)` en `List<Integer>` siempre elimina por valor. | Si `v` es un `int`, selecciona la sobrecarga por índice. |
| Si se lanza una excepción, el estado anterior se conserva automáticamente. | Debe analizarse el orden de modificaciones y validaciones. |

**Límite del problema de caminos mínimos.** Si `0 -> 1` tiene peso 10 y `0 -> 2 -> 1` tiene pesos 1 y 1, BFS prefiere el camino de una arista cuando mide número de aristas. Sin embargo, el camino de dos aristas tiene peso total 2 y es más barato. El resultado de BFS no es incorrecto: responde una pregunta diferente. Los algoritmos de caminos mínimos ponderados quedan fuera de esta semana.

#### Autoevaluación antes de pasar a los retos

Responde sin ejecutar código y consulta la sección correspondiente si no puedes justificar tu respuesta.

1. ¿Por qué el grado de salida de un vértice puede ser cero aunque no esté aislado?
2. ¿Qué distingue un RI de una función de abstracción?
3. ¿Por qué el costo de insertar en un `ArrayList` al final no determina por sí solo el costo de `addEdge`?
4. ¿Qué garantiza FIFO sobre los niveles de la cola que una pila no garantiza?
5. ¿Por qué una prueba que contiene un árbol dirigido desde su raíz podría no detectar la ausencia de `seen`?
6. ¿Qué diferencia hay entre demostrar terminación, alcanzabilidad y optimalidad?
7. Si `n = 10 000` y el origen está aislado, ¿por qué inicializar `distance` sigue costando `Θ(n)`?
8. Si el grafo lógico no cambia al duplicar entradas de vecinos, ¿por qué puede aumentar el costo de BFS?
9. ¿Qué prueba detectaría un `addEdge` que modifica la lista equivocada aunque `hasEdge` parezca funcionar en un ejemplo particular?
10. ¿Qué información adicional necesitarías conservar para reconstruir un camino mínimo concreto y no solamente su longitud?

La última pregunta prepara una ampliación opcional de la lista de ejercicios. No es una exigencia de los métodos de la actividad.

#### 24. Síntesis y puente hacia la Semana 12

```text
Graph                   comportamiento lógico
  |
  +-- lista             vecinos almacenados
  |     RI: rango, unicidad (primer archivo)
  |     costo local: grado de salida
  |
  +-- matriz            una posición por par
        RI: dimensiones y booleanos
        costo de vecinos: recorrer una fila

BFS                     recorrer desde un origen
  +-- seen/distance   pertenencia y nivel calculado
  +-- Queue/FIFO      orden no decreciente por niveles
  +-- invariantes       descubrimiento único y caminos testigo
  +-- demostración      terminación, alcanzabilidad, distancia mínima
  +-- costo             depende de la representación y del trabajo real
```

La enseñanza central no es que siempre debamos usar una lista ni que cualquier algoritmo con una cola sea BFS. Es que la representación, la política de acceso, los invariantes, la correctitud y la complejidad son decisiones relacionadas.

BFS es el resultado de combinar dos ideas conocidas: pertenencia para evitar trabajo repetido y FIFO para determinar el orden de exploración. El almacenamiento por índice permite que ambas se utilicen de manera eficiente. La prueba de correctitud permite explicar por qué funciona el algoritmo más allá del ejemplo ejecutado.

En la Semana 12 podremos preguntar qué ocurre cuando se exploran ramas en profundidad en lugar de procesar todos los vértices por capas y cómo reconocer las regiones desconectadas de un grafo no dirigido. Las ideas de representación, alcanzabilidad y estado de descubrimiento se mantienen; la política de exploración cambia.

**Alcance.** No se requiere estudiar todavía DFS como algoritmo completo, componentes conexas, componentes fuertemente conexas, clasificación de aristas, ordenamiento topológico, árboles de expansión mínima, Dijkstra, Bellman-Ford, Floyd-Warshall, A*, flujos, coloración ni representaciones especializadas como CSR. El objetivo de esta semana es dominar los fundamentos que permitirán estudiarlos posteriormente.

#### Referencias y lecturas complementarias

Los archivos Java del curso indican que fueron adaptados didácticamente de las estructuras y algoritmos de Pat Morin. La presente lectura utiliza esas implementaciones como referencia y distingue sus decisiones concretas de las propiedades generales de los grafos y de BFS.

1. Pat Morin. *Open Data Structures: An Introduction*. Capítulo 12, Graphs. [Libro abierto y versiones disponibles](https://opendatastructures.org/). Consultar las secciones 12.1-12.3, especialmente listas, matrices y búsqueda en anchura. Es la referencia principal para las representaciones utilizadas en la actividad.
2. Pat Morin. *Graph Traversal*, sección 12.3 de *Open Data Structures*. [Versión HTML en LibreTexts](https://eng.libretexts.org/Bookshelves/Computer_Science/Databases_and_Data_Structures/Open_Data_Structures_-_An_Introduction_%28Morin%29/12%3A_Graphs/12.03%3A_Graph_Traversal). Complementa el razonamiento sobre las estructuras auxiliares y el costo del recorrido.
3. Robert Sedgewick y Kevin Wayne. *Algorithms*, 4.ª edición. Sección 4.1, Undirected Graphs. [Material complementario de Princeton](https://algs4.cs.princeton.edu/41graph/index.php). Centrarse en BFS, sus niveles y sus aplicaciones. No es necesario estudiar todavía los otros algoritmos de esa sección.
4. Jeff Erickson. *Algorithms* (2019). Capítulo Basic Graph Algorithms. [Libro de acceso libre](https://jeffe.cs.illinois.edu/teaching/algorithms/). Lectura de ampliación para fortalecer el razonamiento algorítmico y la relación entre estructuras auxiliares y recorridos.

Las referencias son complementarias, no reemplazan los contratos de los archivos del curso. En particular, si una fuente utiliza otra política de duplicados o una representación diferente, sus costos deben interpretarse dentro de ese modelo.
