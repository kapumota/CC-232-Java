### Ejercicios de la Semana 11: Grafos, representaciones y BFS

Los ejercicios son opcionales y no requieren entrega obligatoria. Elige aquellos que te permitan fortalecer los conceptos que todavía no dominas. Consulta la [Lectura 11](Lectura11.md) y los archivos [Semana11_GrafoRepresentacion0.java](Semana11_GrafoRepresentacion0.java) y [Semana11_GrafoBFS1.java](Semana11_GrafoBFS1.java).

Razona antes de ejecutar código. Cuando se solicite diseñar un algoritmo, identifica su contrato, los invariantes relevantes, su correctitud y su complejidad. Utiliza Java sin bibliotecas externas cuando se pida implementar una solución. No se requieren algoritmos de grafos posteriores a BFS.

### A. Consolidación conceptual

#### Ejercicio 1. Dos estados físicos, ¿un mismo grafo lógico?

Se tienen dos representaciones de un grafo dirigido sobre los vértices 0 a 5. El contrato no permite aristas duplicadas.

```text
Lista                       Matriz (filas: origen; columnas: destino)
0 -> [1,4]                     0 1 2 3 4 5
1 -> [2]                   0   0 1 0 0 1 0
2 -> []                    1   0 0 1 0 0 0
3 -> [1,5]                 2   0 0 0 0 0 0
4 -> [5]                   3   0 1 0 0 0 1
5 -> []                    4   0 0 0 0 1 0
                           5   0 0 0 0 0 0
```

1. Identifica todas las diferencias entre los conjuntos de aristas. Si la lista es la especificación de referencia, determina qué posiciones de la matriz deben cambiar.
2. Formula la función de abstracción y el invariante de representación de cada estructura. Explica por qué ambas pueden satisfacer sus propios invariantes y representar grafos distintos.
3. Calcula los grados de salida y distingue los vértices aislados de aquellos que solamente carecen de aristas salientes, usando el grafo de referencia.
4. Si reordenamos la lista de vecinos de 0 a `[4,1]`, ¿qué propiedades lógicas permanecen y qué resultados de un recorrido podrían cambiar? Justifica sin confundir igualdad de conjuntos con igualdad de secuencias.

#### Ejercicio 2. Elegir la representación según el patrón de operaciones

Una aplicación mantiene un grafo dirigido sin duplicados. Considera tres cargas de trabajo independientes:

| Sistema | Vértices | Características |
|---|---:|---|
| A | 500 | Grafo denso, millones de consultas `hasEdge`, pocas modificaciones. |
| B | 100 000 | Grado de salida promedio de 3, recorridos frecuentes de vecinos. |
| C | 2 000 | Grafo disperso, BFS repetidos desde distintos orígenes; el número de vértices alcanzados varía. |

1. Elige lista o matriz para cada sistema. Justifica mediante la operación dominante y el espacio, no mediante una preferencia general.
2. Compara `hasEdge`, `addEdge` sin duplicados y `outEdges` en ambas representaciones. Distingue obtener una vista de recorrer sus elementos.
3. En C, formula el costo de BFS en función de n, r y A_R, donde r es la cantidad de vértices alcanzados y A_R el número de entradas de adyacencia examinadas. Considera un origen aislado y otro que alcanza todos los vértices.
4. Describe un cambio concreto en la carga de trabajo de A o B que podría justificar cambiar de representación. Explica qué información adicional necesitarías para tomar una decisión práctica.

#### Ejercicio 3. Traza BFS con ciclos, rutas alternativas y vértices aislados

Grafo no dirigido de ocho vértices. Las aristas se agregan en el orden indicado y las listas conservan ese orden.

```text
0-2, 0-1, 2-3, 1-3, 1-4, 3-5, 4-5, 5-6
7 aislado
```

1. Traza BFS desde 0 indicando, después de cada iteración, el vértice procesado, la cola, los nuevos descubrimientos y sus distancias.
2. Identifica dos momentos en los que el recorrido examina una arista hacia un vértice ya descubierto. Explica por qué no debe volver a encolarlo.
3. Repite únicamente el orden final y el arreglo de distancias si se intercambian las dos primeras inserciones. Justifica qué resultados son independientes del orden de vecinos.
4. Si el origen pasa a ser 7, ¿qué trabajo realiza el algoritmo y qué resultado debe devolver? Distingue no descubierto durante la ejecución de inalcanzable al finalizar.

### B. Retos de representación e invariantes

#### Reto 1. Validar antes de modificar

Dos estudiantes implementan operaciones de grafos de cinco vértices:

```java
// Grafo dirigido
void addEdge(int u, int v) {
    checkVertex(u);
    if (!adjacency.get(u).contains(v)) {
        adjacency.get(u).add(v);
    }
}

// Grafo no dirigido
void addUndirectedEdge(int a, int b) {
    adjacency.get(a).add(b);
    adjacency.get(b).add(a);
}
```

1. Partiendo de grafos vacíos, analiza respectivamente las llamadas `addEdge(0,7)` y `addUndirectedEdge(0,7)`. Describe el estado que queda, si se produce una excepción y qué invariante se viola.
2. Construye una secuencia de operaciones posteriores que haga observable cada defecto. No basta afirmar que el argumento es inválido.
3. Especifica las precondiciones, la postcondición normal y la garantía de que el estado no cambia al rechazar argumentos inválidos. Explica cómo ordenar las validaciones para obtener esa garantía.
4. Diseña pruebas para rango negativo, rango superior y simetría. Indica por qué una excepción, por sí sola, no demuestra que el estado siga siendo válido.

#### Reto 2. Unicidad, grado y estado redundante

El contrato del grafo dirigido establece que cada arista aparece una sola vez. Sin embargo, se observa el siguiente estado:

```text
adjacency[0] = [1,1,1,2]
adjacency[1] = []
adjacency[2] = []
degree = [2,0,0]
```

1. Determina qué respuestas darían `hasEdge(0,1)`, `outEdges(0)` y dos versiones de `outDegree(0)`: una que consulta `size()` y otra que usa `degree[0]`. ¿Qué respuestas serían compatibles con el grafo lógico y cuáles con su estado físico?
2. Formula los invariantes necesarios para garantizar unicidad y coherencia entre `degree` y las listas. Explica por qué mantener el contador no resuelve por sí mismo la presencia de duplicados.
3. Compara el BFS desde 0 sobre este estado y sobre el mismo conjunto lógico de aristas sin redundancia. Cuenta encolados y entradas examinadas, y explica qué propiedad puede mantenerse aunque el RI del ADT se haya violado.
4. ¿Conviene mantener `degree[]` si `ArrayList.size()` ya cuesta Θ(1)? Contrasta con la altura almacenada en un AVL y explica cuándo una metadata adicional sí aporta valor.

#### Reto 3. Conversiones y costo de inicialización

Se recibe una lista de adyacencia válida de un grafo dirigido:

```text
0 -> [2,5]
1 -> [0]
2 -> [3]
3 -> [1,4]
4 -> []
5 -> [4]
```

Diseña las operaciones `toMatrix` y `toAdjacencyLists`, que construyen representaciones nuevas sin alterar la entrada.

1. Formula el contrato común de preservación de aristas y construye manualmente la matriz del ejemplo.
2. Escribe pseudocódigo para ambas conversiones. Indica qué debe ocurrir con una entrada inválida, una fila vacía o una dimensión incorrecta.
3. Deriva el costo temporal y espacial de cada conversión en función de n y m. En particular, distingue inicializar `new boolean[n][n]` de recorrer las aristas existentes.
4. Diseña una prueba de ida y vuelta que detecte pérdida de aristas, inversión de dirección y duplicados indebidos. ¿Por qué la igualdad de conjuntos de aristas no garantiza la igualdad del orden de enumeración?

#### Reto 4. Dos representaciones sincronizadas

Un sistema mantiene simultáneamente `List<List<Integer>> adjacency` y `boolean[][] matrix` para responder consultas de aristas y recorrer vecinos. El grafo es dirigido, de tamaño fijo y sin duplicados.

1. Formula un RI que relacione las dos representaciones, incluyendo rango, dimensiones y unicidad.
2. Diseña `addEdge` y `removeEdge` de modo que las dos representaciones permanezcan sincronizadas al retornar normalmente. Considera inserciones repetidas y eliminaciones de aristas ausentes; valida los argumentos antes de modificar.
3. Construye dos ejecuciones defectuosas, una que modifica solo la lista y otra que modifica solo la matriz. Indica qué combinación de consultas permite distinguirlas.
4. Analiza el tiempo de consulta, inserción, eliminación y enumeración de vecinos, así como el espacio total. ¿Puede la matriz evitar la búsqueda de duplicados al insertar? ¿Elimina también el costo de localizar y borrar un vecino de un `ArrayList`?
5. Justifica en qué carga de trabajo aceptarías la memoria y el mantenimiento adicionales. Limita tu análisis a ejecución secuencial normal y rechazo de argumentos inválidos; no se requiere recuperación ante fallos de memoria ni concurrencia.

#### Reto 5. Identificadores externos y estructuras de búsqueda

Un sistema recibe módulos identificados por nombres y dependencias dirigidas:

```text
UNI -> FC
FC  -> CC
FC  -> MAT
UNI -> FIS
MAT -> CC
```

Se desea conservar internamente identificadores consecutivos desde 0. La lista de nombres es fija una vez construido el grafo.

1. Diseña una representación que combine `Map<String,Integer>`, `List<String>` y `Graph`. Formula los invariantes de correspondencia entre las tres estructuras y asigna identificadores a los módulos.
2. Explica cómo convertir una consulta BFS desde un nombre a identificadores internos y transformar las distancias y el orden resultantes nuevamente en nombres. Especifica el comportamiento para un nombre desconocido.
3. Compara los costos de consultar un nombre mediante búsqueda lineal, `HashMap` y una estructura de búsqueda balanceada. Distingue costo esperado y peor caso; indica qué supuesto haces sobre el costo de comparar o calcular el hash de un nombre.
4. Analiza qué ocurriría si dos nombres distintos se asignaran al mismo identificador. Diseña una prueba que detecte esa inconsistencia incluso cuando el grafo de enteros tenga vecinos válidos.

#### Reto 6. Vecinos mediante listas, HashSet o TreeSet

Se propone que cada vértice almacene sus vecinos en un `ArrayList<Integer>`, un `HashSet<Integer>` o un `TreeSet<Integer>`. El contrato lógico es el mismo: aristas únicas, sin un orden obligatorio. Supón que los identificadores enteros tienen operaciones de igualdad, comparación y hash de costo constante.

1. Compara consulta de arista, inserción sin duplicados, eliminación y enumeración de vecinos en función de k, el número de vecinos del origen. Para `HashSet`, considera el costo esperado bajo una distribución adecuada y que recorrerlo puede depender también de su capacidad interna.
2. Explica cómo cambia la preservación de unicidad en cada diseño y qué adaptaciones necesita la firma `List<Integer> outEdges(int u)` si se usan conjuntos.
3. Determina qué garantías de orden ofrece cada representación y cómo pueden afectar a `bfsOrder`, pero no a las distancias mínimas.
4. Elige una representación para dos escenarios: muchas consultas exactas con pocas enumeraciones, y recorridos repetidos que requieren orden creciente de vecinos. Justifica tiempo, memoria e invariantes, incluyendo el costo de construir una lista de salida cuando sea necesario.

### C. Retos de correctitud, complejidad y verificación de BFS

#### Reto 7. Marcar tarde: correctitud no equivale a eficiencia

Considera esta variante conceptual, con `seen` inicialmente falso:

```java
queue.add(source);
while (!queue.isEmpty()) {
    int u = queue.remove();
    if (seen[u]) continue;
    seen[u] = true;
    for (int v : graph.outEdges(u)) {
        if (!seen[v]) queue.add(v);
    }
}
```

Utiliza primero el rombo no dirigido con aristas `0-1, 0-2, 1-3, 2-3`, en ese orden.

1. Traza las inserciones y extracciones desde 0. Compara con el marcado al descubrir, incluyendo el número de entradas repetidas. ¿Qué significa `seen` en cada variante?
2. Construye una familia de grafos con un origen, k vértices de nivel 1 y k vértices de nivel 2, donde cada vértice del nivel 1 se conecta a todos los del nivel 2 y el origen se conecta a cada vértice del nivel 1. Cuenta las inserciones hasta terminar de procesar el nivel 1 para ambas variantes y analiza el máximo tamaño de la cola.
3. Argumenta por qué la variante dada termina y alcanza los vértices correctos, aun cuando no conserva la unicidad de entradas pendientes.
4. Si se incorpora `distance[v]` y se sobrescribe cada vez que se encola un vecino no marcado, construye un contraejemplo que produzca una distancia errónea. Explica qué debe garantizar una variante de marcado tardío para obtener distancias correctas.

#### Reto 8. ¿Es suficiente tener una cola? ¿Y si usamos una pila?

Considera estas entradas:

```text
A: árbol dirigido desde la raíz
   0->1, 0->2, 1->3, 2->4
B: grafo dirigido acíclico con rutas convergentes
   0->1, 0->2, 1->3, 2->3
C: grafo dirigido con ciclo
   0->1, 1->2, 2->0
D: grafo dirigido con caminos de longitudes distintas
   0->1, 0->2, 1->4, 2->3, 3->4
```

1. Analiza qué ocurre al recorrer A, B y C con una cola pero sin marcas de descubrimiento. Distingue procesamiento único, repetición finita y no terminación.
2. En D sustituye la cola por una pila, agrega los vecinos en el orden indicado y marca al introducirlos en la pila. Asigna el nivel de un vecino nuevo como el nivel del vértice que lo descubre más uno. Traza el resultado desde 0 y compáralo con BFS.
3. Identifica el invariante que deja de cumplirse al usar LIFO. Explica por qué la existencia de un camino que justifica una distancia no basta para demostrar que es mínima.
4. Formula las condiciones bajo las cuales un recorrido sin `seen` sería suficiente en un árbol dirigido. Explica por qué no puedes trasladar directamente esas condiciones a cualquier grafo.

#### Reto 9. Demostrar una propiedad de BFS, no repetir la prueba de la lectura

Sea d[v] el nivel definitivo calculado por BFS desde s y δ(s,v) la distancia mínima real. El grafo no se modifica durante el recorrido. Se cumple que cada nivel se fija una sola vez y que la cola procesa niveles no decrecientes.

1. Formula un invariante de bucle que relacione los vértices descubiertos, los procesados y los pendientes. Indica exactamente en qué momento de una iteración se evalúa.
2. Demuestra que al finalizar, para toda arista `u -> v` cuyo origen sea alcanzable, se cumple `d[v] ≤ d[u] + 1`. Trata por separado el caso en que `v` ya estaba descubierto al examinar esa arista.
3. Un estudiante propone verificar solo esa desigualdad, `d[s] = 0` y que todos los vértices alcanzables tienen niveles no negativos. Construye un arreglo incorrecto que satisfaga esas propiedades en algún grafo pequeño.
4. Determina qué garantía adicional sobre caminos testigo permite descartar tu contraejemplo. Explica cómo combinar ambas propiedades para probar igualdad con δ(s,v) y qué argumento independiente asegura la terminación.

#### Reto 10. Complejidad ajustada y medición mediante contadores

Se tiene un grafo no dirigido con n = 10 000 y m = 20 000 aristas lógicas distintas, sin lazos. Desde un origen s se alcanzan r = 100 vértices, cuyas listas contienen en conjunto 300 entradas. Las demás aristas se encuentran fuera de esa región. Compara con una matriz booleana del mismo grafo.

1. Determina cuántas entradas de vecinos examina BFS con la lista y cuántas posiciones examina con la matriz. Separa este trabajo del costo de inicializar `distance` y de las operaciones de cola.
2. Deriva cotas ajustadas en función de n, r y A_R. Contrasta con las cotas generales O(n + m) y O(n²), indicando sus supuestos.
3. Si se duplican todas las entradas de adyacencia en las listas, calcula el nuevo número de entradas examinadas desde s. Explica qué ocurre con el número de encolados y las distancias.
4. Diseña una instrumentación Java que cuente inserciones, extracciones y entradas examinadas. Indica dónde colocar cada contador, cómo comprobar los valores teóricos en grafos pequeños y por qué estos conteos no equivalen necesariamente a tiempos de reloj.

#### Reto 11. Diseñar un verificador de distancias

Se recibe un grafo dirigido válido y un arreglo `distance` producido por una implementación desconocida de BFS. No puedes observar la cola de esa implementación. Quieres verificar el arreglo sin ejecutar otro BFS.

Considera como candidato a verificación el siguiente conjunto de condiciones:

- El arreglo tiene longitud n; la distancia de s es 0; las demás posiciones son -1 o enteros positivos menores que n.
- Para todo vértice v con distancia positiva, existe una arista entrante `u -> v` con distancia de u no negativa y exactamente una unidad menor.
- Para cada arista `u -> v` con distancia de u no negativa, la distancia de v también es no negativa y no supera la de u más uno.

1. Explica qué defecto podría escapar si se omite cada una de las tres condiciones. Construye contraejemplos independientes, con el menor número de vértices que consideres suficiente.
2. Demuestra que las condiciones juntas son suficientes para verificar las distancias mínimas y los vértices inalcanzables. Utiliza la disminución de niveles y el recorrido conceptual de un camino mínimo.
3. Diseña pseudocódigo para verificarlas recorriendo las listas salientes una sola vez, después de validar el arreglo. No se requiere construir listas de aristas entrantes; considera un arreglo auxiliar de marcas.
4. Analiza el costo temporal y espacial. Explica por qué verificar una salida en este problema puede ser una tarea distinta de comprobar que el algoritmo encoló cada vértice una sola vez.

#### Reto 12. Pruebas adversariales del ADT y de BFS

Dispones de una implementación desconocida de `Graph` y de los métodos `bfsOrder` y `bfsDistances`. El contrato del grafo dirigido prohíbe duplicados. Para las pruebas de BFS puedes utilizar grafos no dirigidos válidos.

1. Diseña una secuencia corta de operaciones que permita detectar: dirección invertida, inserciones duplicadas, eliminación de una arista equivocada y modificación parcial al rechazar un vértice inválido. Define estados iniciales y resultados observables.
2. Diseña grafos pequeños que revelen estos defectos de BFS: ausencia de marcas, inicialización incorrecta del arreglo, falta de incremento del nivel y sobrescritura de distancias. Para una posible no terminación, indica cómo limitarías la ejecución o el número de operaciones durante la prueba.
3. Propón una prueba basada en reordenar vecinos y otra basada en duplicar entradas en la clase mínima de BFS que admite redundancia. Identifica qué resultados deben permanecer invariantes y cuáles pueden variar.
4. Explica qué defectos no pueden detectarse únicamente comparando los resultados externos. Indica cómo comprobarías el número de encolados y la validez de los estados internos, sin confundir pruebas con demostración de correctitud.

### D. Aplicaciones e integración

#### Reto 13. Niveles de dependencia en un proyecto de software

Los módulos y sus dependencias directas se representan por aristas `A -> B`, que significan que A requiere B:

```text
A -> B, A -> C, B -> D, C -> D, C -> E,
D -> F, E -> F, F -> C, G -> E
```

1. Modela el grafo con identificadores compactos y calcula las distancias desde A. Distingue dependencias directas, indirectas y módulos inalcanzables.
2. Diseña una operación `levelHistogram` que devuelva un `Map<Integer,Integer>` asociando cada nivel alcanzable con su cantidad de módulos. Especifica qué ocurre con la distancia -1.
3. Diseña una operación que devuelva los módulos a distancia exactamente k. Compara construir primero todo el arreglo de distancias con detener la expansión cuando se alcanza el nivel k; indica por qué la segunda estrategia puede ser correcta.
4. Analiza el costo de ambas operaciones bajo una representación por listas. Explica por qué las distancias de BFS no proporcionan un orden válido de compilación y qué revela el ciclo sobre la interpretación del resultado.

#### Reto 14. Una ruta con pocos saltos no siempre es la más barata

Una topología dirigida tiene enlaces con los siguientes pesos, interpretados como costos de transmisión:

```text
S -> A : 9
S -> B : 1
B -> C : 1
C -> A : 1
A -> T : 1
B -> T : 8
```

1. Calcula las distancias en número de aristas desde S. Identifica todos los caminos de longitud mínima hasta T y compara su costo total con el de otros caminos posibles.
2. Construye un ejemplo en el que todos los pesos sean positivos y el único camino con menos aristas sea más caro que otro camino. Puedes modificar la topología anterior.
3. Explica qué parte de la demostración de BFS garantiza minimalidad en número de aristas y por qué esa garantía no se traslada automáticamente a costos ponderados.
4. Propón una interfaz que distinga una consulta de distancia en saltos de una consulta de costo mínimo. No implementes un algoritmo de caminos mínimos ponderados; delimita exactamente qué operación puede resolver BFS.

### E. Ampliaciones opcionales

#### Ampliación 1. Reconstruir un camino mínimo mediante `parent[]`

Además de `distance[]`, queremos devolver un arreglo `parent[]`. El grafo es no ponderado y el origen es válido.

1. Define el contrato de `parent` para el origen, los alcanzables y los inalcanzables. Formula la relación entre padre, arista y distancia.
2. Diseña cómo incorporar esa información al descubrimiento de BFS y cómo reconstruir un camino hasta un destino sin repetir la búsqueda. Puedes usar una pila o una lista recorrida en sentido inverso.
3. Demuestra que seguir padres termina y produce un camino de longitud mínima. Analiza el costo de reconstruirlo en función de su longitud.
4. Construye un grafo donde dos órdenes válidos de BFS produzcan padres diferentes, pero distancias idénticas. ¿Es el grafo original necesariamente un árbol? Justifica.

#### Ampliación 2. Grafo inverso y consultas de dependencias

Para un grafo dirigido sin duplicados, `reverse(G)` debe construir otro grafo donde cada arista cambia de dirección.

1. Formula el contrato y explica cómo preservar los vértices, la unicidad y los lazos sin modificar el grafo original.
2. Diseña un algoritmo mediante `outEdges`. Compara el costo si cada arista se agrega con el `addEdge` de lista que verifica duplicados, frente a una construcción interna controlada que agrega directamente bajo la precondición de unicidad. Justifica cuándo es posible obtener Θ(n + m).
3. Demuestra que invertir dos veces recupera el mismo grafo lógico. Diseña una prueba que compare aristas y no órdenes de almacenamiento.
4. Explica cómo BFS sobre el grafo inverso permite identificar qué módulos dependen transitivamente de un módulo dado. Delimita qué significa la distancia obtenida.

#### Ampliación 3. BFS con varias fuentes

Una red no dirigida tiene vértices 0 a 8 y aristas:

```text
0-1, 1-2, 2-3, 3-4, 4-5, 5-6, 2-7, 7-5
8 aislado
```

Las fuentes son 0 y 6. Se busca la distancia mínima de cada vértice a cualquiera de ellas.

1. Calcula manualmente las distancias esperadas y especifica cómo se representa un vértice inalcanzable desde todas las fuentes.
2. Diseña un BFS con inicialización multifuente. Formula el invariante de niveles y explica cómo tratar fuentes repetidas, fuentes inválidas y el conjunto vacío.
3. Justifica por qué se obtiene la mínima distancia sobre todas las fuentes, sin ejecutar un recorrido completo por cada una. Puedes usar el razonamiento por niveles o un origen auxiliar conceptual conectado a todas las fuentes.
4. Compara el costo con ejecutar BFS independiente desde cada fuente. Si además se quiere identificar una fuente más cercana, explica qué información adicional guardar y cómo manejar los empates.

### Sugerencia de práctica

Si dispones de poco tiempo, selecciona los ejercicios 1 y 3, los retos 1, 7, 9 y 10, y una aplicación. Si ya dominas esos problemas, dedica más tiempo al verificador de distancias, las pruebas adversariales y las ampliaciones. Las soluciones deben justificarse; una salida de consola correcta no sustituye el razonamiento.
