### Ejercicios de la Semana 13: selección e integración de estructuras

Estos ejercicios son opcionales y no requieren una entrega obligatoria. La sección A reúne dos problemas de consolidación; la sección B propone retos de diseño, correctitud y análisis que integran las estructuras estudiadas hasta la Semana 13; la sección C contiene ampliaciones para quienes deseen profundizar. No se presupone que todos los problemas deban resolverse.

Para cada problema, identifica primero las operaciones necesarias, las propiedades que debe conservar el estado y las hipótesis de las que dependen los costos. Si propones una solución diferente de la sugerida, justifica su correctitud y su complejidad. No se exige implementar todas las propuestas: cada enunciado indica si requiere diseño, traza, demostración, pruebas o código.

### Herramientas y convenciones

Se pueden reutilizar arreglos, listas enlazadas, `ArrayList`, `Stack`, `Queue`, `Deque`, `HashMap`, `HashSet`, `TreeSet`, BST, AVL, heap binario y grafos con listas o matrices de adyacencia, según el contrato de cada ejercicio. No se requieren bibliotecas externas ni estructuras no estudiadas en clase. Las referencias a Quickselect y a un max-heap de tamaño `k` son ampliaciones opcionales.

Al analizar una operación, distingue entre tiempo de peor caso, tiempo esperado y costo amortizado cuando corresponda. Separa el almacenamiento persistente de una estructura del espacio auxiliar utilizado durante una llamada. En los grafos, V representa el número de vértices y E el de aristas; en colecciones, n representa la cantidad de elementos existentes, salvo indicación contraria. Las operaciones de hashing tienen costo constante esperado bajo las hipótesis habituales sobre dispersión; una llamada individual puede ser más costosa.

Usa nombres de métodos y estructuras consistentes con los archivos de la semana. Cuando un ejercicio introduzca un contrato distinto del original de `ServiceSystem`, debe quedar explícito. No se proporcionan soluciones de los métodos pendientes de implementación.

### A. Consolidación esencial

#### Ejercicio 1. Seleccionar una estructura a partir de una carga de trabajo

Una aplicación tendrá las siguientes necesidades. Cada caso es independiente:

| Caso | Necesidad dominante | Restricción adicional |
|---|---|---|
| A | Procesar eventos por orden de llegada | No se necesita buscar eventos antiguos |
| B | Deshacer la acción más reciente | Debe permitirse rehacer |
| C | Consultar pertenencia por identificador | El orden no importa |
| D | Consultar sucesor y predecesor | Mantener identificadores ordenados |
| E | Extraer repetidamente el trabajo de menor prioridad | No se requiere consultar trabajos por posición |
| F | Consultar registros por clave | Cada clave tiene un valor asociado |
| G | Modificar una secuencia cerca de un nodo ya localizado | Las referencias permanecen válidas |
| H | Recorrer vecinos de un grafo disperso | V = 100 000, grado promedio cercano a 4 |
| I | Consultar millones de veces `hasEdge(u,v)` en un grafo denso | V = 400 |
| J | Consultar por id y extraer por prioridad | Ninguna estructura única favorece ambas operaciones |

1. Para cada caso, identifica el ADT y una representación apropiada.
2. Indica el invariante principal y la operación que resulta favorecida.
3. Formula el costo relevante y señala si es de peor caso, esperado o amortizado.
4. Propón una alternativa y explica qué se pierde o encarece con ella.
5. En J, propone dos estructuras coordinadas y un invariante que relacione sus contenidos.
6. Explica por qué conocer solamente una tabla de complejidades no basta para seleccionar una estructura.

Concluye con una tabla que reúna operación dominante, representación, propiedad conservada, costo y principal limitación de cada elección.

#### Ejercicio 2. Costos y contratos de operaciones compuestas

Considera un sistema de trabajos que mantiene un heap de prioridad, un conjunto de ids atendidos y un acumulador de minutos. Supón que se atiende primero la menor prioridad numérica y, en caso de empate, el menor id. Los ids de tickets pendientes pueden repetirse, como ocurre en el contrato del archivo original.

Se ejecuta esta secuencia:

| Paso | Operación |
|---:|---|
| 1 | agregar ticket (id 8, prioridad 3, 9 min) |
| 2 | agregar ticket (id 4, prioridad 1, 5 min) |
| 3 | agregar ticket (id 6, prioridad 2, 7 min) |
| 4 | atender el siguiente ticket |
| 5 | agregar ticket (id 4, prioridad 1, 11 min) |
| 6 | atender el siguiente ticket |
| 7 | consultar pendientes y minutos acumulados |

1. Reconstruye el estado lógico del sistema después de cada paso.
2. Diferencia el contenido lógico del heap de su disposición física como arreglo.
3. Explica qué operaciones son compuestas y qué invariantes deben conservar al finalizar.
4. Identifica una operación cuya respuesta se calcula desde otra estructura sin mantener un campo redundante.
5. Describe un defecto que preserve el invariante del heap pero rompa la correctitud global.
6. Explica por qué un id atendido no debe aceptarse nuevamente según el contrato original, aunque el mismo id sí pudo haber estado pendiente más de una vez antes de ser atendido.
7. Establece una cota de tiempo para agregar y atender tickets, indicando las hipótesis del análisis.

### B. Retos integradores

#### Reto 1. Agenda de trabajos con índices coordinados

Un sistema registra trabajos con los campos `id`, `priority`, `owner` y `minutes`. Debe permitir agregar nuevos trabajos, extraer el de menor prioridad (desempate por menor id), consultar existencia por id y conocer cuántos trabajos pendientes pertenecen a cada responsable. Los ids pendientes y atendidos deben ser globalmente únicos.

Se proponen un min-heap, un `HashMap<Integer,Task>` y un `HashMap<String,Integer>` para contar trabajos por responsable, además de un acumulador de minutos pendientes.

1. Define el contrato de cada operación pública, incluidos rechazos y consultas vacías.
2. Formula el invariante del heap y la correspondencia exacta entre heap y mapa por id.
3. Formula los invariantes de las frecuencias por responsable y del acumulador.
4. Diseña conceptualmente `addTask` y `removeNext` sin escribir la implementación del heap.
5. Identifica todas las estructuras que deben cambiar para cada operación aceptada.
6. Construye dos contraejemplos mínimos en los que una actualización incompleta deje un estado global incorrecto.
7. Explica qué información persistente adicional hace falta para impedir la reutilización de un id ya atendido.
8. Analiza tiempo y almacenamiento persistente, distinguiendo costos esperados y amortizados.
9. Propón pruebas de propiedades que detecten divergencias entre las estructuras.

#### Reto 2. El índice por posición queda desincronizado

Se mantiene:

```java
List<Student> students;
Map<Integer,Integer> positionById;
```

El mapa asocia cada id con la posición actual del estudiante dentro de la lista. Supón que los ids son únicos y que la lista es un `ArrayList`.

Un programador implementa:

```java
void removeAt(int i) {
    students.remove(i);
}
```

1. Formula el invariante de correspondencia en ambas direcciones.
2. Construye el ejemplo más pequeño en el que una consulta por id retorne una posición incorrecta.
3. Explica por qué cada estructura puede conservar individualmente sus propiedades internas mientras falla el sistema completo.
4. Diseña una reparación que preserve el orden de la lista y analiza su costo.
5. Propón otra representación si se permite cambiar el orden al eliminar.
6. Compara los costos de búsqueda y eliminación de ambas alternativas.
7. Indica qué pruebas deberían ejecutarse después de cada eliminación.

#### Reto 3. Historial de cambios con deshacer, rehacer y unicidad

Una aplicación mantiene operaciones reversibles y documentos abiertos. Se exige que `undo` revierta la operación aplicada más reciente; `redo` reaplique la última deshecha; `open(id)` rechace un documento ya abierto; y `close(id)` retire un documento del conjunto de abiertos.

1. Selecciona las estructuras auxiliares y justifica cada elección.
2. Determina qué ocurre con el historial de rehacer después de una nueva edición.
3. Traza `edit A`, `edit B`, `undo`, `edit C`, `redo` e indica qué operaciones tienen éxito.
4. Formula los invariantes de ambas pilas y del conjunto de documentos abiertos.
5. Explica qué errores introduciría reemplazar la pila de deshacer por una cola FIFO.
6. Analiza el costo de las operaciones y distingue los requisitos de orden de llegada, orden de deshacer y orden de visualización.
7. Extiende el contrato para listar documentos en orden creciente e identifica el cambio de representación necesario.

#### Reto 4. Frecuencias y cambios de prioridad

Se recibe un flujo de enteros. Se desea conocer la frecuencia de cada valor, la cantidad de valores diferentes y un valor de frecuencia máxima. No es necesario conservar la secuencia original. El número de valores diferentes es u y se permite almacenar O(u) estados persistentes, pero no volver a recorrer todas las u claves en cada inserción.

1. Diseña una representación principal para las frecuencias.
2. Decide cómo mantener el número de claves diferentes en tiempo constante.
3. Propón una forma de consultar la frecuencia máxima sin recorrer todo el mapa en cada consulta.
4. Si utilizas un heap, explica qué ocurre con la prioridad de una clave cuando aumenta su frecuencia.
5. Distingue entre actualizar una entrada existente y agregar una nueva entrada potencialmente obsoleta.
6. Explica por qué una estrategia de duplicar entradas de heap puede superar el presupuesto persistente O(u) después de muchas actualizaciones.
7. Propón una política que cumpla el presupuesto, o explica qué operación adicional exige a la estructura de prioridad elegida.
8. Formula invariantes y costos para tu propuesta; aclara cualquier operación que pueda costar O(u).
9. Compara con la alternativa sencilla de mantener solo un mapa y buscar el máximo cuando se solicite.

#### Reto 5. Tres cargas de trabajo sobre un conjunto ordenable

Se almacenan identificadores únicos.

| Carga | Consultas de pertenencia | Inserciones | Predecesor y sucesor | Recorridos ordenados |
|---|---:|---:|---:|---:|
| A | 90 % | 10 % | 0 % | 0 % |
| B | 40 % | 20 % | 40 % | 0 % |
| C | 20 % | 10 % | 0 % | 70 % |

1. Compara `HashSet`, `TreeSet` y AVL propio para cada carga.
2. Justifica la elección desde las operaciones disponibles, no solo desde una cifra de complejidad.
3. Explica qué soporte adicional se necesitaría para obtener predecesor y sucesor usando una tabla hash.
4. Distingue O(1) esperado de O(log n) garantizado para las implementaciones apropiadas.
5. Estudia cómo cambiaría tu respuesta si las actualizaciones fueran mucho más frecuentes.
6. Define un experimento reproducible para comparar tus alternativas, incluyendo tamaños, distribuciones de claves y métricas.

#### Reto 6. Heap válido con una política de prioridad equivocada

El requisito exige atender primero la **mayor** prioridad numérica y desempatar por menor id. Un programador reutiliza:

```java
boolean less(Task a, Task b) {
    if (a.priority != b.priority) {
        return a.priority < b.priority;
    }
    return a.id < b.id;
}
```

1. Construye tres tickets que permitan observar un orden de atención contrario al contrato.
2. Distingue invariante estructural respecto del comparador utilizado y correctitud semántica respecto del requisito.
3. Especifica conceptualmente la relación de prioridad correcta.
4. Explica por qué la reparación no exige reemplazar `bubbleUp` ni `trickleDown` si ambos respetan la relación elegida.
5. Explica qué ocurre si se permite empatar también el id.
6. Compara orden determinista, estabilidad de llegada y unicidad de identificadores.
7. Propón pruebas que detecten tanto un comparador equivocado como una reparación incorrecta del heap.

#### Reto 7. Rehashing correcto, contador incorrecto

Una tabla hash por encadenamiento conserva buckets, capacidad y un campo `size` que representa el número de claves almacenadas. Después de un `resize`, todas las claves siguen en el bucket correcto, pero `size` se establece en cero y nunca se restaura.

1. Formula el invariante entre `size` y el conjunto de entradas presentes.
2. Construye una ejecución con cinco claves que produzca la inconsistencia.
3. Identifica qué consultas pueden seguir devolviendo respuestas correctas.
4. Explica qué decisiones posteriores de crecimiento o estadísticas pueden resultar incorrectas.
5. Distingue reinserción física de una clave existente y aumento lógico del tamaño.
6. Diseña una reparación que no altere indebidamente el número de elementos.
7. Justifica el tiempo del redimensionamiento y el costo amortizado de una secuencia de inserciones bajo crecimiento geométrico.

#### Reto 8. Nombres externos e identificadores internos en una red

Una red no dirigida de colaboración utiliza nombres de personas, pero el grafo almacena ids enteros compactos. El sistema debe responder alcanzabilidad, distancia mínima en número de aristas, componentes conexas y resultados expresados nuevamente mediante nombres.

Se mantienen:

```java
Map<String,Integer> nameToId;
List<String> idToName;
Graph graph;
```

1. Especifica el invariante de correspondencia entre los nombres y sus ids.
2. Distingue qué operaciones requieren BFS y cuáles permiten BFS o DFS.
3. Elige una representación de grafo adecuada para una red dispersa.
4. Diseña el manejo de nombres inexistentes y de personas aisladas.
5. Explica qué ocurre si se elimina un nombre del arreglo de ids sin actualizar el grafo.
6. Analiza por separado el costo del mapeo esperado y el costo del recorrido.
7. Construye un ejemplo donde DFS encuentre primero un camino más largo que el mínimo.
8. Diseña pruebas que validen tanto las respuestas del grafo como la traducción de ids a nombres.

#### Reto 9. Componentes bajo inserciones de aristas

Se tiene un grafo no dirigido con V vértices. Inicialmente se calcula un identificador de componente para cada vértice. Luego se agregan aristas y nunca se eliminan.

1. Explica cuándo una inserción deja intacto el número de componentes y cuándo lo reduce exactamente en uno.
2. Analiza la estrategia de recomputar todas las componentes después de cada arista nueva.
3. Propón una estrategia de mantenimiento simple utilizando el arreglo de componentes y recorridos ya estudiados.
4. Explica cómo cambia el costo si una fusión obliga a renombrar muchos vértices.
5. Formula un invariante sobre las etiquetas de componentes después de cada actualización.
6. Compara los costos acumulados de ambas estrategias para q inserciones.
7. Indica qué operaciones abstractas serían útiles en una estructura especializada futura, sin implementarla.

#### Reto 10. Profundidad de DFS y memoria disponible

Compara dos grafos dirigidos sobre V vértices, con exactamente V - 1 aristas en cada uno: A es una cadena desde 0 hasta V - 1 y B es una estrella dirigida desde 0 hacia todos los demás vértices.

1. Determina la profundidad máxima de llamadas recursivas desde 0 en cada caso.
2. Explica por qué sus tiempos de recorrido tienen el mismo orden asintótico.
3. Compara el riesgo práctico de desbordar la pila de llamadas.
4. Explica las diferencias entre una pila explícita de ids y una pila de marcos que conserva el siguiente vecino por examinar.
5. Construye un grafo pequeño en que marcar al retirar origine inserciones redundantes.
6. Distingue correctitud de alcanzabilidad, reproducción fiel de DFS y uso de memoria.
7. Establece las cotas temporales y espaciales para las variantes que elijas, justificando cuándo pueden repetirse ids.

#### Reto 11. Una eliminación compuesta con costo oculto

Un sistema mantiene:

```java
Map<Integer,Student> byId;
List<Student> orderedByArrival;
```

La lista es un `ArrayList` y contiene las mismas referencias almacenadas en el mapa. El método elimina primero por id en el mapa y después busca y elimina el mismo objeto en la lista.

1. Analiza el costo esperado de la eliminación por clave en el mapa.
2. Analiza por separado la búsqueda y el desplazamiento en la lista.
3. Obtén el costo asintótico de la operación compuesta.
4. Propón una alternativa que conserve estrictamente el orden de llegada.
5. Propón otra que permita cambiar ese orden a cambio de eliminar más rápido.
6. Especifica los invariantes que cada alternativa debe conservar.
7. Diseña una prueba que detecte la ausencia de actualización de una de las representaciones.

#### Reto 12. Pruebas de propiedades entre estructuras distintas

Una biblioteca educativa contiene un arreglo dinámico, un AVL, un heap binario, una tabla hash por encadenamiento y un grafo no dirigido con listas de adyacencia.

Se sospechan estos defectos:

| Estructura o algoritmo | Defecto potencial |
|---|---|
| Arreglo dinámico | Un redimensionamiento omite el último elemento |
| AVL | Una rotación deja una altura almacenada incorrecta |
| Heap | `removeMin` devuelve bien el mínimo, pero rompe el heap restante |
| Tabla hash | Rehashing deja una clave en un bucket incorrecto |
| Grafo | Una inserción no dirigida modifica solo una lista |
| BFS | El mismo vértice puede encolarse innecesariamente varias veces |
| DFS | Se marca `BLACK` antes de completar el procesamiento de los vecinos |

1. Para cada defecto, diseña un estado inicial pequeño y la mínima secuencia de operaciones que podría revelarlo.
2. Identifica el invariante que se intenta falsar.
3. Separa observaciones de salida pública de inspecciones de estado permitidas en una versión de pruebas.
4. Explica por qué una única salida final correcta no demuestra la preservación de los invariantes.
5. Propón una propiedad que pueda verificarse después de cada operación en vez de esperar al final.

#### Reto 13. Misma cota, diferente cantidad de trabajo

Compara estas situaciones:

| Caso | Operación y condición |
|---|---|
| A | Insertar en la posición inicial de un `ArrayList` con n = 100 000 |
| B | Agregar al final de ese arreglo con capacidad disponible |
| C | Buscar en un AVL de altura 17 |
| D | Insertar en un heap sin realizar intercambios |
| E | Insertar en un heap y ascender hasta la raíz |
| F | Buscar en un bucket de longitud 1 |
| G | Buscar en un bucket de longitud 25 |
| H | BFS con V = 100 000 y E = 100 005 |
| I | BFS con V = 100 000 y E = 9 000 000 |

1. Indica la cota asintótica adecuada para cada situación.
2. Identifica qué operaciones elementales dominan el trabajo real.
3. Da una estimación de conteos, sin confundirlos con segundos de ejecución.
4. Explica por qué dos costos expresados como O(log n) pueden implicar números de comparaciones muy distintos.
5. Explica por qué O(V + E) puede representar recorridos con cargas muy distintas.
6. Propón un diseño experimental que controle calentamiento, tamaños y distribución de entradas.

#### Reto 14. Dos índices sobre libros que pueden divergir

Un catálogo almacena libros con `isbn`, `year` y `title`. Debe buscar rápidamente por ISBN, recorrer libros por año e impedir ISBN duplicados. Se proponen:

```text
HashMap<String,Book> byIsbn
AVL<Book> byYear, ordenado por (year, isbn)
```

1. Formula el invariante entre ambos índices y la política de unicidad.
2. Diseña conceptualmente `addBook`, `removeByIsbn` y una operación que cambie el año de publicación.
3. Demuestra con un contraejemplo por qué modificar `year` directamente dentro de un objeto ya indexado puede romper el orden del AVL.
4. Analiza los costos esperados y de peor caso de las operaciones compuestas.
5. Distingue entre recuperación ante un fallo lógico de validación y una interrupción inesperada a mitad de una actualización.
6. Propón qué estado debería observarse antes y después de cada operación para detectar inconsistencias.
7. Explica qué restricciones necesitaría el sistema para garantizar atomicidad; no es necesario implementar transacciones.

#### Reto 15. Arquitectura integrada de una plataforma académica

Una plataforma académica debe administrar estudiantes, cursos, solicitudes de matrícula, historial de atención y relaciones de prerrequisitos. Además, debe listar determinados identificadores en orden, permitir deshacer la última modificación administrativa y analizar una red no dirigida de colaboración.

Las operaciones son: buscar estudiantes por código; impedir duplicados; atender solicitudes por prioridad; saber si una solicitud fue atendida; acumular minutos; representar relaciones entre cursos; consultar alcanzabilidad; obtener grupos conectados en la red de colaboración; listar códigos ordenados; y deshacer cambios recientes.

1. Identifica los ADT y las representaciones necesarias para atender todas las operaciones.
2. Define qué información constituye estado primario y qué información es derivada o histórica.
3. Formula al menos cinco invariantes, incluyendo tres que relacionen estructuras diferentes.
4. Propón el contrato de una inserción, una eliminación, una atención y una operación de deshacer.
5. Establece cómo se tratarán identificadores repetidos y solicitudes inválidas.
6. Diseña una secuencia de al menos ocho operaciones que permita comprobar el estado global.
7. Construye dos contraejemplos de inconsistencias producidas por actualizaciones incompletas.
8. Analiza tiempo y espacio de las operaciones, diferenciando costos esperados, amortizados y de peor caso.
9. Explica qué estructuras reutilizan BFS, DFS, `Map`, `Set`, heaps y pilas.
10. Identifica un requisito que obligaría a cambiar una representación elegida.
11. Presenta una tabla final con necesidad, ADT, representación, invariante, operación dominante y costo.

No se pide una implementación completa ni el uso de bibliotecas externas.

### C. Ampliaciones opcionales

#### Ampliación 1. Selección con max-heap de tamaño k

Se recibe una secuencia de n enteros y se desea calcular el k-ésimo menor conservando como máximo O(k) elementos auxiliares. No se puede ordenar todo el flujo ni conservar la entrada completa.

1. Explica qué representan los elementos del max-heap después de procesar cada prefijo.
2. Formula un invariante que admita valores repetidos.
3. Especifica qué debe ocurrir cuando el valor entrante es mayor, igual o menor que la raíz.
4. Demuestra que el resultado final es el k-ésimo menor contando multiplicidades.
5. Analiza tiempo y espacio utilizando una cota válida también para k = 1.
6. Compara el costo con construir un min-heap de n elementos cuando la entrada sí puede almacenarse.
7. Explica para qué relaciones entre k y n puede convenir cada alternativa.

#### Ampliación 2. Quickselect y el efecto de los duplicados

Se desea seleccionar el elemento de rango k mediante particiones, sin ordenar completamente el arreglo. Utiliza como ejemplo `[11, 4, 8, 2, 15, 7, 3, 10]` y pivote 7.

1. Realiza una partición correcta e indica la posición definitiva del pivote.
2. Determina qué región puede descartarse para encontrar el tercer menor.
3. Justifica por qué no es necesario ordenar la región descartada.
4. Construye una secuencia de pivotes que provoque un comportamiento desfavorable.
5. Explica el problema de usar una partición de dos vías con un arreglo de elementos iguales.
6. Compara conceptualmente una partición de dos vías y una de tres vías.
7. Formula el resultado del k-ésimo menor con duplicados usando conteos de valores estrictamente menores y menores o iguales.
8. Compara tiempos, espacio y modificación de entrada frente a las estrategias basadas en heaps.

No se requiere implementar Quickselect.

#### Ampliación 3. Tres índices y la cardinalidad de los responsables

Un sistema mantiene tareas con `id`, `priority` y `owner`. Debe buscar por id, extraer la tarea de mayor prioridad y listar responsables ordenados sin repetidos.

Se propone mantener:

```text
HashMap<Integer,Task> byId
BinaryHeap<Task> heap
TreeSet<String> owners
```

1. Identifica la responsabilidad de cada índice.
2. Formula un invariante de correspondencia entre el mapa y el heap.
3. Construye un contraejemplo donde retirar una tarea no permite retirar a su responsable del conjunto.
4. Propón un contador de tareas pendientes por responsable y formula su invariante.
5. Diseña conceptualmente las operaciones de inserción y extracción.
6. Identifica qué estructuras deben modificarse en cada operación aceptada.
7. Analiza las complejidades con hashing y árbol ordenado.
8. Explica cuándo vale la pena mantener un índice adicional y qué riesgos introduce.

