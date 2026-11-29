### Ejercicios de la Semana 12

**DFS, invariantes de recorrido y componentes conexas**

Estos ejercicios son opcionales y no requieren entrega obligatoria. Complementan las actividades de clase mediante problemas de razonamiento algorítmico, diseño de contraejemplos, integración de estructuras de datos y análisis de complejidad. Se recomienda formular primero una solución razonada y después utilizar Java para comprobarla.

En los ejercicios de recorrido, las listas de adyacencia se examinan de izquierda a derecha, salvo indicación contraria. Si se permiten aristas repetidas, se contabiliza cada ocurrencia al analizar el trabajo. Los grafos son finitos y permanecen estables durante cada recorrido. V representa el número de vértices y E el número de aristas (con multiplicidad si corresponde); en grafos no dirigidos se cuenta cada arista lógica una sola vez, aunque esté representada mediante dos entradas de adyacencia. Las cotas espaciales excluyen el almacenamiento del grafo de entrada, y deben indicar si incluyen la salida. Cuando se utilicen cotas esperadas o amortizadas, deberán justificarse las hipótesis correspondientes.

#### A. Consolidación esencial

##### Ejercicio 1. Un mismo grafo, dos políticas de exploración

Sea el siguiente grafo dirigido, representado mediante listas de adyacencia ordenadas:

| Vértice | Vecinos salientes |
|---:|---|
| 0 | 1, 2 |
| 1 | 3, 4 |
| 2 | 4 |
| 3 | 5 |
| 4 | 5 |
| 5 | Ninguno |
| 6 | Ninguno |

1. Desde `0`, traza BFS y DFS recursivo. Registra la cola de BFS después de cada expansión y la pila de llamadas de DFS después de cada entrada o retorno. Indica por separado los órdenes de descubrimiento y, para DFS, de finalización.
2. Identifica los vértices que tienen varias rutas de llegada. Justifica, mediante un invariante de cada algoritmo, por qué no se expanden más de una vez.
3. Determina qué vértices quedan sin visitar y qué distancias mínimas obtiene BFS. ¿El árbol de descubrimiento de DFS proporciona las mismas distancias? Justifica tu respuesta.
4. Intercambia el orden de los vecinos de `0` y predice qué resultados pueden cambiar y cuáles deben permanecer invariantes.
5. Cuenta las entradas de adyacencia examinadas desde `0` y distingue el costo de explorar los alcanzables del costo de inicializar los arreglos auxiliares para todo el grafo.

##### Ejercicio 2. Reconstrucción del estado de un DFS

Sea un grafo dirigido con las siguientes listas de adyacencia:

| Vértice | Vecinos salientes |
|---:|---|
| 0 | 1, 2 |
| 1 | 2, 3 |
| 2 | 0, 4 |
| 3 | 4 |
| 4 | Ninguno |

Se ejecuta DFS recursivo desde `0`, examinando las listas en el orden indicado.

1. Construye una traza de las transiciones de entrada y salida, registrando los colores, el camino activo y los órdenes de descubrimiento y finalización. Registra también los encuentros con vecinos `GRAY` y `BLACK`.
2. Verifica en cada punto de control si se cumple el invariante del camino activo y si existe alguna arista desde un vértice `BLACK` hacia uno `WHITE`.
3. Identifica una arista que demuestra la existencia de un ciclo dirigido y reconstruye dicho ciclo utilizando el camino activo. Explica por qué encontrar un vecino `BLACK` no proporciona por sí solo la misma evidencia.
4. Formula un argumento breve de terminación y otro de ausencia de duplicados en el orden de descubrimiento.
5. Supón que el recorrido se detiene inmediatamente después de descubrir `4`. ¿Qué propiedades siguen siendo válidas y qué postcondiciones de un recorrido completo todavía no pueden afirmarse?

#### B. Retos integradores

##### Reto 1. Una salida correcta con un invariante incorrecto

Un estudiante propone la siguiente implementación:

```java
static void dfsVisit(Graph graph, int vertex,
                     byte[] color, List<Integer> order) {
    color[vertex] = GRAY;
    order.add(vertex);
    color[vertex] = BLACK;

    for (int neighbor : graph.outEdges(vertex)) {
        if (color[neighbor] == WHITE) {
            dfsVisit(graph, neighbor, color, order);
        }
    }
}
```

1. Construye un grafo mínimo, sin lazos, donde el código viole el invariante de cierre o del camino activo. Señala la instrucción y el punto de control donde se produce la violación.
2. Construye otro grafo con un ciclo dirigido en el que este defecto impida identificar una arista de regreso mediante el color `GRAY`.
3. ¿Puede esta implementación seguir produciendo el orden de descubrimiento correcto para todos los grafos válidos, si solo se observa `order` y no se usan los colores para otros fines? Argumenta tu respuesta a partir de las condiciones de recursión.
4. Propón una corrección mínima y justifica por qué restaura ambos invariantes.
5. Diseña una prueba instrumentada que detecte el defecto aunque la lista final de descubrimiento sea correcta.

##### Reto 2. Correctitud parcial, terminación y marcado tardío

Analiza el siguiente método:

```java
static void visit(Graph graph, int vertex, boolean[] seen) {
    for (int neighbor : graph.outEdges(vertex)) {
        if (!seen[neighbor]) {
            visit(graph, neighbor, seen);
        }
    }
    seen[vertex] = true;
}
```

1. Construye el contraejemplo mínimo en un grafo dirigido sin lazos donde la recursión no termina en el modelo abstracto. Repite el razonamiento si se permiten lazos.
2. Determina si, para un grafo dirigido acíclico y un arreglo inicialmente falso, el método termina y marca exactamente los alcanzables. Justifica separadamente ambas propiedades.
3. Explica qué hipótesis sobre el grafo permiten establecer la terminación de esta variante y por qué no son necesarias en un DFS que marca al entrar.
4. Corrige la política de marcado. Formula una medida que disminuya con cada nueva llamada y explica por qué, junto con la finitud de las adyacencias, garantiza terminación.
5. Distingue la terminación abstracta de una ejecución real en Java que produce `StackOverflowError`.

##### Reto 3. Una pila no basta para reproducir DFS

Considera un grafo dirigido con las listas `0: [1, 2]`, `1: [2, 3]`, `2: [3]` y `3: []`.

Compara el DFS recursivo con tres recorridos iterativos. En A y B se marca al retirar y se descartan entradas duplicadas; A apila los vecinos en orden inverso y B en orden directo. En C se marca al insertar todos los vecinos pendientes, en orden inverso. En las tres variantes iterativas se registra el vértice cuando se retira para expandirlo.

1. Traza las cuatro ejecuciones. Para cada variante iterativa registra tanto el orden de marcado como el de expansión, el contenido de la pila y las extracciones descartadas. Para C, marca también el origen al insertarlo por primera vez.
2. Determina cuáles reproducen el orden de descubrimiento recursivo con las mismas listas. ¿Cuáles garantizan alcanzabilidad aunque no reproduzcan ese orden?
3. Construye un ejemplo no dirigido donde asignar el padre durante el marcado anticipado de C produzca un árbol que no puede ser un árbol DFS del grafo.
4. Diseña una cuarta variante mediante marcos que almacenan un vértice y la posición del siguiente vecino. Explica cómo se preserva el punto de continuación y cómo se obtienen los eventos de finalización.
5. Compara las cuatro variantes en tiempo, memoria y propiedades garantizadas. No confundas el orden de expansión con el orden de descubrimiento.

##### Reto 4. Cuánto cuesta apilar varias veces el mismo vértice

Usa un grafo no dirigido con estas listas de adyacencia, en el orden dado:

| Vértice | Vecinos |
|---:|---|
| 0 | 1, 2 |
| 1 | 0, 3, 4 |
| 2 | 0, 3, 4 |
| 3 | 1, 2 |
| 4 | 1, 2 |

Se inicia en `0`. Compara dos recorridos LIFO: uno marca al insertar cada vecino y el otro marca al retirar y descarta repetidos. Ambos apilan en orden directo y registran los vértices al expandirlos. En la primera variante, marca también el origen al insertarlo.

1. Predice y registra los `push`, los `pop`, las expansiones útiles y el tamaño máximo de cada pila. Incluye la inserción inicial del origen.
2. Formula un invariante para cada recorrido que justifique por qué ningún alcanzable se omite y por qué cada vértice se expande como máximo una vez.
3. Explica por qué la cantidad total de entradas de adyacencia examinadas puede ser igual aunque el trabajo de la pila sea distinto.
4. Generaliza a grafos completos Kₙ, para n ≥ 2. Deduce una recurrencia para el tamaño de la pila del recorrido que marca al retirar y demuestra una cota ajustada para su máximo. Compara con la variante que marca al insertar.
5. Diseña un pequeño experimento que contraste tus predicciones para varios tamaños, sin utilizar el tiempo de ejecución como sustituto del conteo de operaciones.

##### Reto 5. ¿Cuánta información necesita el recorrido?

Se quiere utilizar un `HashSet<Integer>` en lugar de `byte[] color` para almacenar los vértices descubiertos.

1. Determina si basta para obtener los alcanzables, registrar el orden de descubrimiento, contar componentes conexas e identificar aristas dirigidas hacia el camino activo. Justifica cada decisión.
2. Construye dos situaciones de exploración que tengan el mismo conjunto de descubiertos, pero en una el vecino examinado esté activo y en la otra haya finalizado. Explica por qué el conjunto no distingue ambas situaciones.
3. Diseña una representación basada en dos conjuntos que permita recuperar los tres estados. Formula las relaciones de inclusión y disjunción que deben mantenerse.
4. Compara esta representación con `byte[]` cuando los identificadores son compactos y cuando proceden de un espacio de claves muy disperso. Considera el costo esperado de hashing, la inicialización y la memoria realmente necesaria para los estados.
5. Selecciona la representación apropiada para una exploración que alcanza muy pocos vértices de un grafo muy grande. Declara qué hipótesis necesitas para justificar tu elección.

##### Reto 6. La misma complejidad, distinta profundidad

Para V ≥ 2, compara dos grafos dirigidos: una cadena `0 → 1 → … → V−1` y una estrella con aristas desde `0` hacia todos los demás vértices. En la estrella, los vecinos se almacenan por identificador creciente.

1. Calcula el número de aristas, la cantidad de llamadas recursivas y la profundidad máxima, contando el marco correspondiente al origen.
2. Compara el tamaño máximo de una pila de identificadores que marca al retirar, y el de una pila de marcos que examina un vecino a la vez.
3. Justifica por qué el tiempo puede ser del mismo orden asintótico y, sin embargo, las necesidades concretas de pila ser diferentes.
4. Diseña un experimento con distintas opciones `-Xss` de Java. Registra la versión de la JVM, el tamaño del grafo, el resultado y la configuración. Utiliza un proceso independiente de Java por configuración. Distingue una observación particular de un límite universal.
5. Si el requisito es evitar llamadas recursivas profundas y reproducir los eventos del DFS recursivo, selecciona una variante y justifica su espacio auxiliar.

##### Reto 7. Un estado global que desaparece

Se propone esta implementación para contar componentes de un grafo no dirigido:

```java
static int countConnectedComponents(Graph graph) {
    int components = 0;

    for (int v = 0; v < graph.nVertices(); v++) {
        boolean[] seen = new boolean[graph.nVertices()];
        if (!seen[v]) {
            components++;
            markComponent(graph, v, seen);
        }
    }
    return components;
}
```

1. Predice el resultado para un grafo conectado de V vértices y para V vértices aislados. ¿Cuál de estas entradas permite detectar el defecto y cuál puede ocultarlo?
2. Formula el invariante del bucle exterior respecto a los identificadores ya examinados y las componentes representadas por `seen`. Señala dónde se rompe.
3. Para un grafo conectado, deduce el costo temporal de esta implementación incluyendo la inicialización de los arreglos. Para un grafo de aislados, explica si el costo sigue siendo lineal.
4. Generaliza el costo defectuoso a un grafo con componentes de tamaños Vᵢ y cantidades de aristas Eᵢ. Considera tanto las exploraciones repetidas como las inicializaciones.
5. Propón la corrección mínima y demuestra por qué el costo total vuelve a ser Θ(1 + V + E).

##### Reto 8. De un contador a un índice de componentes

Diseña un método `int[] connectedComponentIds(Graph graph)` para un grafo no dirigido. Dos vértices deben tener la misma etiqueta si y solo si pertenecen a la misma componente. Las etiquetas se asignan consecutivamente desde cero, examinando los posibles orígenes en orden creciente.

Considera ocho vértices y las aristas `(0,3)`, `(3,5)`, `(1,4)`, `(4,6)` y `(6,1)`. Los vértices `2` y `7` están aislados.

1. Determina el arreglo de etiquetas esperado y formula el significado del valor inicial de cada entrada.
2. Diseña un recorrido que asigne etiquetas sin necesitar un arreglo `seen` adicional. Especifica cuándo aumenta la etiqueta y cómo se mantiene la unicidad de asignación.
3. Demuestra ambas direcciones de la equivalencia entre igualdad de etiquetas y conectividad.
4. Diseña operaciones de consulta para obtener el tamaño de una componente y decidir si dos vértices están conectados. Analiza el costo de construir un arreglo de tamaños y el de responder cada consulta.
5. Compara esta estrategia de preprocesamiento con ejecutar un recorrido independiente por consulta. Determina cuándo conviene construir el índice y qué sucede si se modifica el grafo.

##### Reto 9. Construir una red conexa con el mínimo de aristas

Un grafo no dirigido y no vacío tiene c componentes conexas. Se permite agregar una arista entre cualquier par de vértices existentes.

1. Demuestra que una sola arista nueva reduce el número de componentes como máximo en uno. Deduce una cota inferior para el número de aristas necesarias para conectar todo el grafo.
2. Diseña una estrategia que alcance la cota inferior utilizando un representante de cada componente. Demuestra que el resultado es conexo.
3. Aplica la estrategia a las componentes `{0,1,2}`, `{3,4}`, `{5,6,7}` y `{8}`. Propón las aristas y justifica cada una.
4. Formula el invariante que debe conservarse mientras se agregan aristas. Analiza el costo de obtener representantes y producir las nuevas aristas utilizando únicamente estructuras y recorridos ya estudiados.
5. Explica cómo tratarías un grafo de un solo vértice y uno vacío. Declara la convención utilizada para la conectividad del grafo vacío.

##### Reto 10. Invariantes coordinados en una red con nombres

Una red no dirigida contiene seis personas y las conexiones `(ana, beto)`, `(beto, carla)`, `(diego, elena)` y `(ana, carla)`. La persona `fabio` no tiene conexiones. Se mantienen tres representaciones:

```java
Map<String, Integer> nameToId;
List<String> idToName;
Graph graph;
```

1. Asigna identificadores compactos en el orden `ana`, `beto`, `carla`, `diego`, `elena`, `fabio`. Formula los invariantes que relacionan el mapa, la lista y las adyacencias simétricas del grafo.
2. Diseña una operación que retorne los grupos de nombres por componente. Decide qué orden de salida formará parte del contrato y qué orden no es necesario garantizar.
3. Supón que una actualización cambia el identificador asociado a `carla` en el mapa sin modificar la lista ni el grafo. Construye una consulta que revele el defecto aunque cada estructura por separado parezca válida.
4. Diseña una comprobación general de los invariantes coordinados. Analiza su costo y distingue el costo del mapeo mediante hashing del costo del recorrido del grafo.
5. Explica cómo evitar asignar dos identificadores a un mismo nombre al construir la red.

##### Reto 11. Elegir el algoritmo a partir del contrato

Para cada requisito, selecciona BFS, DFS recursivo, DFS iterativo con marcos o un recorrido de alcanzabilidad con pila de identificadores. Puede haber varias opciones válidas, o ninguna por sí sola.

| Caso | Requisito |
|---|---|
| A | Saber si un servidor es alcanzable desde otro en una red dirigida. |
| B | Obtener una ruta con el menor número de conexiones. |
| C | Agrupar dispositivos de una red no dirigida en regiones conectadas. |
| D | Registrar entradas, salidas y retrocesos de una exploración profunda sin recursión. |
| E | Detectar si existe un ciclo en cualquier región de un grafo dirigido. |
| F | Obtener una ruta de costo mínimo cuando las conexiones tienen pesos positivos distintos. |

1. Especifica la postcondición de cada caso y justifica qué propiedad del algoritmo seleccionado permite satisfacerla.
2. Identifica el estado auxiliar mínimo para cada solución y, cuando corresponda, qué información adicional se necesita para reconstruir una ruta.
3. Construye un contraejemplo donde DFS no encuentre una ruta con el menor número de aristas, y otro donde minimizar el número de aristas no minimice el costo ponderado.
4. Explica cómo modificarías el alcance de un recorrido para examinar todas las regiones del grafo. No es necesario implementar un algoritmo de caminos ponderados.

##### Reto 12. El costo depende de la representación y del alcance

Un grafo no dirigido tiene V = 20 000 vértices y E = 30 000 aristas. Desde un origen dado solo son alcanzables 50 vértices, cuya suma de grados es 120. Considera una lista de adyacencia y una matriz de adyacencia de V por V.

1. Calcula cuántas entradas de vecindad se examinan al explorar la región alcanzable con cada representación, suponiendo que enumerar vecinos en la matriz exige revisar la fila completa.
2. Repite el cálculo para recorrer todo el grafo. Incluye el costo de inicializar un arreglo de estados de longitud V y distingue estos conteos del tiempo real de ejecución.
3. Compara el espacio de almacenamiento de ambas representaciones en unidades estructurales, sin suponer un tamaño de byte por entrada ni ignorar los objetos auxiliares de Java.
4. Expresa cotas ajustadas para el recorrido desde el origen utilizando Vᵣ y Aᵣ, número de alcanzables y suma de sus longitudes de adyacencia, respectivamente. Justifica por qué una cota superior global puede ser poco informativa.
5. Explica si sustituir DFS por BFS cambia la diferencia fundamental entre las representaciones y elige una para el escenario descrito.

##### Reto 13. Conectividad bajo cambios del grafo

Un grafo no dirigido sobre los vértices `0` a `6` contiene inicialmente las aristas `(0,1)`, `(2,3)` y `(5,6)`. A continuación se agregan `(1,2)`, `(4,5)`, `(0,3)` y `(3,4)`, en ese orden.

1. Determina la partición y el contador de componentes después de cada operación. Identifica las inserciones que no modifican la partición.
2. Diseña una operación que determine, antes de insertar una arista, si sus extremos pertenecen a componentes diferentes. Emplea únicamente recorridos ya estudiados y analiza su peor costo.
3. Supón que mantienes un arreglo de etiquetas de componentes. Explica por qué utilizarlo después de una inserción sin actualizarlo puede producir una respuesta incorrecta.
4. Diseña una estrategia correcta de actualización mediante recálculo. Si se realizan q inserciones, expresa el costo acumulado en función de V y de Eᵢ, la cantidad de aristas después de cada inserción.
5. Propón una propiedad de prueba que relacione los contadores de dos estados consecutivos. Razona también qué puede ocurrir al eliminar una arista.

##### Reto 14. Verificación mediante propiedades, no solo ejemplos

Se dispone de una implementación desconocida de `dfsOrder`. Su contrato exige retornar todos y únicamente los vértices alcanzables desde un origen válido, una sola vez y en el orden DFS inducido por las listas de adyacencia.

1. Diseña entradas pequeñas que permitan detectar omisiones, duplicados, inclusión de vértices no alcanzables y errores ante ciclos, lazos o aristas repetidas. Para cada caso especifica la propiedad y el resultado esperado.
2. Propón un verificador independiente de alcanzabilidad mediante BFS. Explica cómo comparar conjuntos sin perder la capacidad de detectar duplicados de la lista devuelta.
3. Construye una salida incorrecta que supere las comprobaciones de pertenencia, unicidad y origen primero, pero no respete el DFS especificado. Diseña una comprobación adicional para el orden.
4. Propón dos transformaciones de la entrada: renombrar los identificadores mediante una permutación y reordenar las adyacencias. Indica qué resultados deben conservarse y cuáles pueden cambiar.
5. Explica por qué pasar todas estas pruebas no sustituye una demostración de correctitud. Diferencia qué propiedades son observables en la lista final y cuáles requieren instrumentar las transiciones internas.

##### Reto 15. Diseñar pruebas que distingan implementaciones defectuosas

Se quiere evaluar `countConnectedComponents` mediante pruebas que detecten defectos concretos, no solamente que confirmen el ejemplo de clase.

| Defecto hipotético | Entrada mínima propuesta | Resultado esperado | Resultado del método defectuoso |
|---|---|---|---|
| Reinicia `seen` dentro del bucle exterior. | Por determinar | Por determinar | Por determinar |
| Incrementa el contador por cada vértice, incluso si ya está visto. | Por determinar | Por determinar | Por determinar |
| Omite los vértices aislados. | Por determinar | Por determinar | Por determinar |
| Solo marca el origen y sus vecinos inmediatos. | Por determinar | Por determinar | Por determinar |
| Reinicia el contador cada vez que inicia una componente nueva. | Por determinar | Por determinar | Por determinar |

1. Completa la tabla con grafos válidos de tamaño reducido, justificando cómo se manifiesta cada defecto. Si dos defectos no pueden distinguirse observando únicamente el contador para ninguna entrada válida, explica por qué.
2. Incluye casos de grafo vacío, una componente con ciclo, componentes de tamaños diferentes y aristas repetidas.
3. Construye un oráculo independiente basado en BFS o en etiquetas calculadas mediante BFS. Explica qué aspectos comparte con la implementación evaluada y qué defectos todavía podrían coincidir en ambas.
4. Formula propiedades para verificar que renombrar vértices, reordenar vecinos o agregar una arista interna no modifica el contador. Formula otra propiedad para la inserción entre componentes distintas.
5. Diseña una campaña para medir expansiones, entradas de adyacencia examinadas, inserciones y extracciones de pila. Explica qué mediciones respaldarían la cota Θ(1 + V + E) y qué trabajo redundante podría pasar inadvertido si solo se mide el tiempo.

#### C. Ampliaciones opcionales

##### Ampliación 1. Árbol de descubrimiento y reconstrucción de caminos

Incorpora un arreglo `parent[]` a un DFS recursivo sobre un grafo dirigido. Registra el padre de cada vértice al descubrirlo desde otro.

1. Especifica cómo se distinguen el origen, los no alcanzables y los vértices con padre. Formula el invariante que relaciona cada padre con una arista real y con el orden de descubrimiento.
2. Demuestra por qué seguir padres no puede producir un ciclo y por qué la cadena de un alcanzable termina en el origen.
3. Diseña una función que reconstruya el camino desde el origen hasta un destino, utilizando `Deque` cuando corresponda. Analiza el costo en función de la longitud del camino y no solo de V.
4. Construye un ejemplo donde los árboles producidos por BFS y DFS conduzcan a caminos de diferente longitud. Explica qué garantiza cada algoritmo.

##### Ampliación 2. Detectar ciclos dirigidos y justificar el resultado

Diseña conceptualmente `boolean hasDirectedCycle(Graph graph)` para un grafo dirigido que puede tener varias regiones. Utiliza los tres colores de DFS; no se requiere clasificar formalmente todas las aristas.

1. Especifica qué significa retornar `true` y qué significa retornar `false`. Justifica por qué examinar solamente los alcanzables desde un origen es insuficiente.
2. Demuestra que una arista hacia un vértice `GRAY` del camino activo implica un ciclo. Argumenta también por qué, si existe un ciclo, un DFS completo encontrará una arista de ese tipo.
3. Propón una ampliación que retorne un ciclo concreto mediante el arreglo de padres, en lugar de limitarse a un booleano.
4. Diseña pruebas para un grafo acíclico con caminos convergentes, un lazo, un ciclo fuera de la región del primer origen y un grafo vacío. Analiza tiempo y espacio auxiliar en el peor caso.

##### Ampliación 3. Diseñar un recorrido a partir de una política de pendientes

En un sistema de análisis de dependencias se procesan tareas alcanzables desde una tarea inicial. Una tarea puede tener un conjunto de sucesoras, y varias tareas pueden apuntar a una misma sucesora.

1. Diseña un motor conceptual que separe el grafo, la información de estado y la política de selección de pendientes. Compara Queue, Stack y Priority Queue en cuanto al orden de extracción.
2. Define un contrato que solo exija alcanzabilidad y unicidad de expansión. Establece qué condiciones debe cumplir la política para garantizar terminación y no omitir pendientes.
3. Identifica qué información adicional se necesita para obtener las garantías específicas de BFS y del DFS recursivo. Explica por qué sustituir una cola por una pila o una cola de prioridad no basta, por sí solo, para resolver cualquier problema de caminos mínimos o reproducir eventos DFS.
4. Compara el costo de las operaciones de pendientes usando una cola o pila de costo constante amortizado y una cola de prioridad basada en un heap. Declara cuántas inserciones y extracciones supones y justifica la cota obtenida.

#### Criterio de autoevaluación

Una solución bien fundamentada identifica la especificación, formula los invariantes pertinentes, justifica su inicialización y preservación, establece terminación, deriva las cotas temporales y espaciales a partir del trabajo realizado y propone pruebas capaces de revelar errores. Las trazas y las ejecuciones son evidencia complementaria: no sustituyen el razonamiento general.
