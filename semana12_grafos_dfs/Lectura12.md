### Lectura: DFS, estados de recorrido y componentes conexas

Esta lectura consolida y amplía las ideas trabajadas en la Semana 12 de CC-232. Durante las once semanas anteriores hemos cambiado de representación, de invariante, de ADT o de política de procesamiento cuando cambió la operación que queríamos favorecer. En la Semana 1 utilizamos un arreglo dinámico, en la Semana 2 nodos enlazados y en la Semana 3 estudiamos `Stack`, `Queue` y `Deque`, con dos disciplinas fundamentales, LIFO (último en entrar, primero en salir) y FIFO (primero en entrar, primero en salir). En las Semanas 4 a 7 estudiamos árboles de búsqueda, AVL y el heap binario, y en las Semanas 8 a 10 hashing, `Map` y `Set`.

En la Semana 11 introdujimos los grafos, la lista y la matriz de adyacencia, y BFS con `Queue`, `seen` y distancia en número de aristas. La Semana 12 no cambia el `Graph`. Cambia la **política de recorrido** y la información de estado que mantenemos durante la exploración.

```text
Semana 11
    Queue, FIFO
    BFS: anchura, niveles, distancia mínima no ponderada

Semana 12
    Stack o recursión, LIFO
    DFS: profundidad, camino activo, retroceso
```

Después usaremos un recorrido DFS para resolver un segundo problema, ¿cuántas regiones desconectadas existen en un grafo no dirigido? Esto conduce a las **componentes conexas**. El objetivo no es memorizar una función recursiva. El objetivo es continuar la misma cadena conceptual de siempre, qué **ADT** necesitamos, qué **representación** almacena el grafo y el estado auxiliar, qué **invariantes** deben permanecer verdaderos, qué **algoritmo** de exploración usamos, y cuánto trabajo total realiza, su **complejidad**.

Al terminar deberías poder explicar la diferencia entre BFS y DFS, formular y justificar los invariantes que hacen correcto a DFS, relacionar la recursión con una pila, explicar para qué sirven los tres estados WHITE, GRAY y BLACK, distinguir las variantes de un DFS iterativo según cuándo marcan un vértice, justificar `O(V + E)` con listas de adyacencia, y explicar por qué iniciar un DFS desde cada vértice no visto permite contar componentes en tiempo global `O(V + E)`.

Esta lectura explica los mecanismos, las trazas y las especificaciones de `Semana12_GrafoDFS0.java` y `Semana12_Componentes1.java`. Los métodos pendientes de implementación se reservan para la actividad. El solucionario docente y el paquete `Experimentos12.zip` se distribuyen por separado. Se recomienda resolver primero las actividades sin consultar el solucionario.

### 1. Continuidad desde la Semana 11

La Semana 11 resolvió representar un grafo con listas o matrices de adyacencia. Para recorrerlo desde `source` usamos `seen`, que recuerda qué vértices ya fueron descubiertos, la `Queue`, que guarda los descubiertos que siguen pendientes, y la política FIFO, que decide cuál se procesa después. El patrón de BFS fue descubrir, marcar y encolar, y después retirar, examinar vecinos y descubrir nuevos. La propiedad principal fue que, marcando al descubrir, cada vértice se encola como máximo una vez.

La Semana 12 conserva `Graph`, la lista de adyacencia, `source`, la alcanzabilidad, el estado de descubierto, la necesidad de no repetir vértices y el costo `O(V + E)`. Lo que cambia es el orden de exploración.

### 2. La nueva pregunta, anchura o profundidad

Considera el grafo siguiente.

```text
        0
       / \
      1   2
      |   |
      3   4
          |
          5
```

Desde `0`, BFS procesa por niveles, `0`, luego `1, 2`, luego `3, 4` y luego `5`. DFS usa otra idea, si descubro un vecino, continúo desde ese vecino antes de regresar. Un orden posible es `0, 1, 3, 2, 4, 5`. La diferencia esencial no está en las aristas del grafo. Está en la política que administra el trabajo pendiente.

### 3. BFS frente a DFS, y el ADT auxiliar

BFS pregunta qué vértice pendiente fue descubierto antes, y usa una `Queue` con política FIFO. DFS pregunta qué trabajo más reciente debo continuar, y usa una política LIFO, mediante una `Stack` o mediante la recursión.

| | BFS | DFS |
|---|---|---|
| Nombre | *Breadth-First Search*, búsqueda en anchura | *Depth-First Search*, búsqueda en profundidad |
| Pendientes | `Queue` | pila de llamadas o `Stack` explícita |
| Política | FIFO, procesa lo más antiguo | LIFO, procesa lo más reciente |
| Orden | por niveles | profundiza una rama antes de regresar |
| Propiedad especial | distancia mínima en grafos no ponderados | camino activo y estructura de exploración |

Este punto conecta la Semana 3 con la Semana 12, la estructura auxiliar no es un detalle de sintaxis, determina el orden de procesamiento. Hay una precisión que haremos en la sección 14, una pila explícita no basta para garantizar un DFS fiel al recursivo: también importa cómo se representan y procesan los vecinos pendientes.

### 4. DFS como estrategia

La estrategia de DFS puede describirse así. Se visita el vértice actual, se busca un vecino todavía no descubierto, y se continúa inmediatamente desde ese vecino, profundizando mientras sea posible. Cuando no queda un vecino nuevo, se **regresa**. DFS no abandona los vértices anteriores, los mantiene implícitamente pendientes mientras explora una rama.

```text
0 -> 1 -> 3
|
+-> 2 -> 4 -> 5
```

Desde `0` descubrimos `1`. En lugar de volver a `0` para explorar `2`, DFS continúa desde `1` y descubre `3`. Solo cuando `3` ya no ofrece un vecino nuevo regresamos, termina `3`, después `1`, y `0` continúa con `2`, `4` y `5`.

DFS se parece al recorrido recursivo de un árbol, donde procesamos un subárbol antes de regresar al padre. En un grafo hay una diferencia importante. Un vértice puede tener varias rutas de llegada y puede existir un ciclo, por eso DFS necesita recordar el estado de cada vértice.

### 5. WHITE, GRAY y BLACK

En BFS usamos `boolean[] seen`, que distingue no descubierto de descubierto. Para muchas aplicaciones de DFS también bastaría un booleano, y lo usaremos para las componentes. Pero el primer archivo quiere distinguir un estado adicional, un vértice descubierto pero todavía activo frente a uno descubierto y completamente procesado. Por eso define tres estados.

```java
static final byte WHITE = 0;
static final byte GRAY = 1;
static final byte BLACK = 2;
```

| Estado | Significado | En la versión recursiva |
|---|---|---|
| `WHITE` | no descubierto, todavía puede ser elegido | `dfsVisit(v)` no ha comenzado |
| `GRAY` | descubierto, exploración todavía activa | entre la transición de entrada y la de salida de `dfsVisit(v)` |
| `BLACK` | exploración terminada, todos sus vecinos fueron considerados | se completó la transición de salida de `dfsVisit(v)` |

`BLACK` no significa "alguna vez vi `v`", significa "ya terminé de explorar desde `v`". Estos colores no son decoración, representan el estado lógico del recorrido. La transición válida es `WHITE -> GRAY -> BLACK`. Un vértice no vuelve a `WHITE` después de descubierto, ni de `BLACK` a `GRAY` durante el mismo recorrido, es decir, la transición es **monótona**. En la sección 9 veremos para qué sirve distinguir `GRAY` de `BLACK`.

### 6. dfsOrder y dfsVisit, especificación

El primer archivo ofrece `static List<Integer> dfsOrder(Graph graph, int source)`. Crea el arreglo `color`, crea la lista `order`, inicia el DFS desde `source` y retorna el orden de descubrimiento. No intenta visitar todo el grafo, visita los vértices alcanzables desde `source`, igual que el BFS de la Semana 11. El método central es el siguiente; su implementación corresponde a la actividad.

```java
static void dfsVisit(Graph graph, int vertex,
                     byte[] color, List<Integer> order) {
    // TODO: implementar a partir de las propiedades de la sección 8.
    throw new UnsupportedOperationException("TODO: implementar el método dfsVisit");
}
```

Su especificación distingue el contrato público de `dfsOrder` y el contrato interno de `dfsVisit`.

**Precondiciones de `dfsOrder`:** el grafo es finito, no nulo y permanece estable durante el recorrido; los identificadores de sus vértices y vecinos pertenecen a `0..V-1`; `source` es un identificador válido. El archivo de clase no valida explícitamente todas estas condiciones: son requisitos del contrato.

**Postcondición de `dfsOrder`:** la lista devuelta contiene exactamente los vértices alcanzables desde `source`, sin repeticiones y en el orden de descubrimiento DFS determinado por las listas de adyacencia.

**Precondiciones de `dfsVisit`:** además de las propiedades del grafo, `color.length == graph.nVertices()`, `vertex` es válido y `color[vertex] == WHITE`. Los colores y `order` representan un estado coherente de la exploración: la lista contiene exactamente una vez los vértices ya descubiertos y conserva su orden; los `GRAY` de las llamadas anteriores forman el camino activo.

**Postcondiciones de `dfsVisit`:** al retorno normal, `vertex` y todos los vértices descubiertos por esa llamada y sus descendientes quedan `BLACK`. El prefijo previo de `order` se conserva y cada nuevo descubrimiento se agrega exactamente una vez. Los estados de los vértices ya descubiertos antes de la llamada no son modificados por ella. No se exige volver a explorar vértices que ya eran `GRAY` o `BLACK`.

`order` representa descubrimiento, no finalización. El contrato supone recursos suficientes para completar la ejecución; la sección 13 distingue esta hipótesis de las limitaciones de Java.

Hay tres razones de diseño que conviene poder explicar sin memorizar líneas. Si `vertex` no se marca como descubierto antes de explorar sus vecinos, en el grafo `0 -> 1`, `1 -> 0` la exploración volvería a `0` desde `1` como si fuera nuevo, y la recursión no terminaría. Solo deben seguirse recursivamente los vecinos `WHITE`, porque uno `GRAY` ya forma parte de una exploración activa y uno `BLACK` ya terminó. Y el estado `BLACK` solo corresponde después de examinar todos los vecinos, si se marcara antes se perdería la distinción entre activo y terminado.

### 7. Orden de descubrimiento y orden de finalización

En DFS hay al menos dos órdenes interesantes. En la cadena `0 -> 1 -> 3`, el orden de descubrimiento es `0, 1, 3` y el de finalización es `3, 1, 0`. No son el mismo orden. Con una analogía con los árboles, el descubrimiento se parece al preorden y la finalización al postorden. No necesitamos tiempos formales de descubrimiento y finalización, pero la distinción ayuda a leer la recursión.

### 8. Invariantes y correctitud de DFS

Un invariante es una propiedad que se mantiene en puntos definidos de la ejecución. No es simplemente una descripción del resultado esperado. Debemos justificar su inicialización y su preservación, y utilizarlo para deducir la postcondición.

#### 8.1. La pila de llamadas y el camino activo

Cuando Java ejecuta `dfsVisit(0)`, que llama a `dfsVisit(1)`, que llama a `dfsVisit(3)`, mantiene una pila de llamadas. La llamada más reciente es la primera que puede terminar.

```text
tope
  3
  1
  0
```

El método no declara una `Stack<Integer>`, pero el entorno de ejecución mantiene marcos de llamada. El retorno permite continuar la exploración del vértice anterior: eso es el retroceso.

> **Invariante del camino activo.** En los puntos de control de la exploración (después de la transición de entrada y antes de la transición de salida de cada llamada), los vértices `GRAY`, ordenados por sus llamadas, forman exactamente el camino activo `source = v0 -> v1 -> ... -> vk`.

Aquí consideramos la entrada y la salida como transiciones abstractas. No afirmamos una identidad literal con cada instrucción de Java: después de asignar `BLACK` y antes de retornar, el marco de llamada todavía existe. El arreglo de colores representa el estado lógico; la pila de llamadas es un mecanismo de ejecución.

**Inicialización:** antes de comenzar no hay vértices `GRAY`. Al entrar en `source` y marcarlo, el camino activo contiene solo el origen.

**Preservación:** una llamada nueva se realiza desde el vértice actual `u` a un vecino `w` que es `WHITE`. La arista `u -> w` extiende el camino sin repetir vértices. Al finalizar `w`, su transición a `BLACK` retira ese extremo del camino lógico y se reanuda la exploración de `u`.

#### 8.2. Invariante de cierre

> Ninguna arista sale de un vértice `BLACK` hacia un vértice `WHITE`.

**Inicialización:** todos los vértices son `WHITE`, por lo que no existe un origen `BLACK` que viole la propiedad.

**Preservación:** cuando `u` pasa a `BLACK`, todos sus vecinos fueron examinados. Si un vecino era `WHITE`, se inició una llamada que lo dejó `BLACK` al retornar normalmente. Si ya estaba descubierto, sigue siendo no `WHITE` por la monotonía de los colores. Como ningún color retrocede a `WHITE`, la propiedad se conserva para los demás vértices `BLACK`.

#### 8.3. Invariante de unicidad

Cada vértice cambia de `WHITE` a `GRAY` a lo más una vez. Se registra una sola vez, en esa transición, y únicamente se llama recursivamente a vecinos `WHITE`. Por tanto, `order` no contiene duplicados y, una vez completadas las acciones de entrada, representa exactamente los descubrimientos realizados hasta ese punto.

#### 8.4. Demostración de correctitud de `dfsOrder`

Sea R el conjunto de vértices alcanzables desde `source`.

- **No se descubren vértices ajenos a R.** El origen pertenece a R; cada descubrimiento posterior sigue una arista desde un vértice que ya pertenece a R. Por inducción sobre los descubrimientos, todos son alcanzables.
- **No se omiten vértices de R.** Al retorno normal de la llamada inicial, no hay vértices `GRAY`. Supongamos que existe un alcanzable todavía `WHITE`. En un camino desde `source` hasta ese vértice debe existir una primera arista que cruza de un vértice `BLACK` a uno `WHITE`. Esto contradice el invariante de cierre.
- **No se repiten vértices.** Se aplica el invariante de unicidad.
- **Orden.** Cada llamada completa la exploración de un vecino nuevo antes de continuar con el siguiente vecino; el registro al descubrir produce el orden DFS especificado.

Estas propiedades prueban la correctitud parcial: si la ejecución termina normalmente, devuelve exactamente R, sin duplicados y en el orden requerido.

#### 8.5. Terminación y correctitud total

En el modelo abstracto, el grafo es finito y cada lista de adyacencia también. Cada llamada nueva consume un vértice `WHITE`; por tanto, se inician como máximo V llamadas. Cada llamada examina un número finito de vecinos. Por ello el algoritmo termina. Una vez demostradas la correctitud parcial y la terminación bajo esas hipótesis, obtenemos la **correctitud total** del algoritmo abstracto.

En Java, la pila de ejecución tiene capacidad finita. Un `StackOverflowError` es una terminación anormal y no satisface la postcondición de retorno normal. La demostración algorítmica no es una garantía de recursos ilimitados para la implementación. Volveremos a este punto en la sección 13.

### 9. Para qué sirve distinguir GRAY de BLACK

El primer archivo solo registra el orden, y para eso un booleano habría bastado. La distinción entre `GRAY` y `BLACK` es esencial en otra pregunta, ¿tiene un grafo dirigido un ciclo? Sea `v -> u` una arista que DFS examina. Si `u` está `GRAY`, entonces `u` pertenece al camino activo (invariante del camino activo), y desde `u` se llegó a `v`, así que `v -> u` cierra un ciclo. Si `u` está `BLACK`, su exploración ya terminó; esa arista no es, por sí sola, evidencia de un ciclo. Puede pertenecer a un ciclo que ya fue detectado por otra arista.

```text
ciclo dirigido        0 -> 1 -> 2 -> 0
rombo sin ciclos      0 -> 1, 0 -> 2, 1 -> 3, 2 -> 3
```

En el ciclo, al examinar `2 -> 0`, el vértice `0` está `GRAY`, porque la llamada sobre `0` sigue activa. En el rombo, DFS recorre `0, 1, 3`, termina `3` y `1`, y luego entra a `2`. Al examinar `2 -> 3`, el vértice `3` ya está `BLACK`. Es un vértice ya terminado alcanzado por otra ruta, no un ciclo. Con un solo booleano `seen`, encontrar un vecino ya visto no permite distinguir ambos casos.

| Grafo | Detección con tres colores | Regla incorrecta: cualquier vecino visto implica ciclo |
|---|---|---|
| ciclo `0 -> 1 -> 2 -> 0` | hay ciclo | hay ciclo |
| rombo dirigido sin ciclos | no hay ciclo | hay ciclo, falso positivo |

Esta aplicación no se implementa en los archivos de la semana. Se presenta para justificar por qué el primer archivo usa tres estados. El paquete experimental separado contiene ambas versiones. Para decidir si existe un ciclo en todo un grafo dirigido hay que iniciar DFS desde cada vértice todavía `WHITE`; un recorrido desde un solo origen solo cubre su región alcanzable. En un DFS completo de un grafo dirigido hay un ciclo si y solo si se encuentra una arista hacia un vértice `GRAY`. La implicación inversa puede justificarse eligiendo el primer vértice descubierto de un ciclo: antes de terminar su exploración se alcanza el predecesor de ese vértice en el ciclo, cuya arista de regreso apunta a un `GRAY`.

Hay una advertencia sobre los grafos no dirigidos. En un grafo no dirigido, la arista `0 -- 1` se almacena en las dos direcciones. Al explorar `1` desde `0`, el vecino `0` está `GRAY`, pero es el vértice de donde se llegó, no un ciclo. La regla de arriba solo vale tal cual en grafos dirigidos. En un grafo no dirigido simple se debe ignorar la arista de regreso hacia el padre; si se permiten aristas paralelas se necesita distinguir la identidad de las aristas. La detección completa no es objetivo de esta semana.

### 10. El orden de DFS depende del orden de los vecinos

DFS no tiene un único orden concreto. Si `outEdges(0) = [1, 2]`, podemos entrar primero a `1`. Si `outEdges(0) = [2, 1]`, entramos primero a `2`. Ser DFS no implica un orden único de vértices, el orden depende de la estrategia y del orden de las listas de adyacencia, y no debe memorizarse como definición universal. El grafo de `Semana12_GrafoDFS0.java` tiene las aristas `0 -> 1`, `0 -> 2`, `1 -> 3`, `2 -> 4` y `4 -> 5`, y con las listas en el orden construido espera `[0, 1, 3, 2, 4, 5]`.

### 11. Traza del primer archivo

La siguiente tabla muestra, paso a paso, los colores de los vértices `0` a `5`, la pila de llamadas y los dos órdenes. `W`, `G` y `B` abrevian `WHITE`, `GRAY` y `BLACK`.

| Paso | Evento | `color` | Pila de llamadas | Descubrimiento | Finalización |
|---|---|---|---|---|---|
| inicio | | `[W, W, W, W, W, W]` | `[ ]` | `[ ]` | `[ ]` |
| 1 | entra 0 | `[G, W, W, W, W, W]` | `[0]` | `[0]` | `[ ]` |
| 2 | entra 1 | `[G, G, W, W, W, W]` | `[0, 1]` | `[0, 1]` | `[ ]` |
| 3 | entra 3 | `[G, G, W, G, W, W]` | `[0, 1, 3]` | `[0, 1, 3]` | `[ ]` |
| 4 | termina 3 | `[G, G, W, B, W, W]` | `[0, 1]` | `[0, 1, 3]` | `[3]` |
| 5 | termina 1 | `[G, B, W, B, W, W]` | `[0]` | `[0, 1, 3]` | `[3, 1]` |
| 6 | entra 2 | `[G, B, G, B, W, W]` | `[0, 2]` | `[0, 1, 3, 2]` | `[3, 1]` |
| 7 | entra 4 | `[G, B, G, B, G, W]` | `[0, 2, 4]` | `[0, 1, 3, 2, 4]` | `[3, 1]` |
| 8 | entra 5 | `[G, B, G, B, G, G]` | `[0, 2, 4, 5]` | `[0, 1, 3, 2, 4, 5]` | `[3, 1]` |
| 9 | termina 5 | `[G, B, G, B, G, B]` | `[0, 2, 4]` | `[0, 1, 3, 2, 4, 5]` | `[3, 1, 5]` |
| 10 | termina 4 | `[G, B, G, B, B, B]` | `[0, 2]` | `[0, 1, 3, 2, 4, 5]` | `[3, 1, 5, 4]` |
| 11 | termina 2 | `[G, B, B, B, B, B]` | `[0]` | `[0, 1, 3, 2, 4, 5]` | `[3, 1, 5, 4, 2]` |
| 12 | termina 0 | `[B, B, B, B, B, B]` | `[ ]` | `[0, 1, 3, 2, 4, 5]` | `[3, 1, 5, 4, 2, 0]` |

La tabla ilustra los invariantes. En cada fila, los vértices `G` son exactamente los de la pila de llamadas, y nunca aparece una arista de un `B` hacia un `W`. El orden de descubrimiento es `[0, 1, 3, 2, 4, 5]`, y el de finalización es `[3, 1, 5, 4, 2, 0]`, y son distintos.

### 12. Complejidad temporal y espacial de DFS

Sean V el número de vértices, E el número de aristas almacenadas (contando cada arista no dirigida una sola vez), R el conjunto alcanzable desde `source`, Vᵣ su cardinalidad y Aᵣ la suma de las longitudes de las listas de adyacencia de los vértices de R. Contamos las entradas realmente almacenadas, incluidas las repetidas si la representación las permite.

Con listas de adyacencia, cada vértice alcanzable se descubre una sola vez y su lista se examina una sola vez. Las operaciones por entrada son de costo constante en el modelo usual y agregar al final de `ArrayList` tiene costo amortizado constante. Por tanto:

**T_exploración = Θ(Vᵣ + Aᵣ).**

El método `dfsOrder` inicializa además un arreglo de colores de longitud V. Así, para el método completo:

**T_dfsOrder = Θ(V + Vᵣ + Aᵣ) = Θ(V + Aᵣ).**

En un recorrido de todo el grafo, la suma de las longitudes de las listas es E en un grafo dirigido y 2E en la representación no dirigida habitual. Por tanto el recorrido completo cuesta Θ(V + E). Desde un solo origen, O(V + E) es una cota superior válida, pero puede no ser ajustada para una instancia particular.

Si se usa una matriz de adyacencia, enumerar los vecinos de cada alcanzado exige examinar V posiciones. El costo de `dfsOrder` en ese modelo sería Θ(V + Vᵣ · V); para todo el grafo, Θ(V²).

**Notación:** O expresa una cota superior, Ω una cota inferior y Θ una cota superior e inferior del mismo orden. No son sinónimos de peor caso, mejor caso y caso promedio: primero se define qué función de costo se analiza y luego se acota.

**Espacio auxiliar.** El arreglo `color` ocupa Θ(V); la profundidad de la pila es a lo más Vᵣ y puede alcanzar V en una cadena. La lista de salida `order` ocupa Θ(Vᵣ); aun excluyéndola, el arreglo de colores hace que el espacio auxiliar total sea Θ(V) en esta implementación. No se incluye el almacenamiento del grafo de entrada.

La representación y el algoritmo determinan conjuntamente el costo.

### 13. StackOverflowError y DFS iterativo

La pila de llamadas de Java tiene capacidad finita. Una cadena suficientemente profunda puede provocar `StackOverflowError`. No existe un número universal de vértices a partir del cual ocurre: depende de la JVM, las opciones de ejecución (por ejemplo, `-Xss`), los marcos de llamada y el estado de compilación JIT.

El paquete experimental incluye un programa reproducible que recorre una cadena de 8 400 vértices con distintas opciones `-Xss`. En una ejecución independiente con OpenJDK 21.0.12.1, se produjo `StackOverflowError` con `-Xss256k` y `-Xss1m`, mientras que con `-Xss4m` el recorrido terminó normalmente. Son observaciones de una ejecución por configuración, no una medición de la profundidad máxima ni un umbral universal. El registro y el código del experimento permiten repetirlo.

Una pila explícita permite almacenar pendientes en memoria administrada por la JVM en lugar de depender de una llamada recursiva por vértice. En Java se puede declarar `Deque<Integer> stack = new ArrayDeque<>();`. Las operaciones `push` y `pop` en el mismo extremo implementan LIFO. `Deque` es el tipo de interfaz y `ArrayDeque` su implementación; Stack es el comportamiento que estamos utilizando.

| | DFS recursivo | DFS iterativo fiel con marcos |
|---|---|---|
| Pendientes | pila de llamadas | pila explícita de marcos |
| Avance | llamada a un vecino nuevo | apilar su marco |
| Continuación | reanudar el bucle del padre | consultar el siguiente vecino del marco superior |
| Retroceso | retorno | retirar el marco terminado |

El límite de la pila recursiva no desaparece por arte de magia: la variante iterativa también requiere memoria suficiente, pero permite controlar de manera explícita la representación de los pendientes.

### 14. La política de marcado en los recorridos iterativos

`markComponent` del archivo `Semana12_Componentes1.java` usa una pila de identificadores y marca al retirar. Su objetivo es encontrar los alcanzables, no registrar todos los eventos de un DFS recursivo.

```text
push(source)

mientras la pila no esté vacía
    vertex = pop()
    si vertex ya está visto, continuar
    marcar vertex como visto
    insertar los vecinos no vistos
```

Un vértice puede insertarse varias veces antes de su primera extracción. La condición `if (seen[vertex]) continue;` evita expandirlo nuevamente.

| Variante | Política | Orden de descubrimiento con respecto al DFS recursivo | Espacio de la pila |
|---|---|---|---|
| A | marcar al retirar; insertar vecinos en orden inverso | coincide para las mismas listas y origen | O(1 + E) |
| B (`markComponent`) | marcar al retirar; insertar en orden directo | puede diferir; equivale al DFS con vecinos en orden inverso | O(1 + E) |
| C | marcar al insertar todos los vecinos pendientes | no garantiza un orden ni un árbol DFS válidos | O(V) |
| D | pila de marcos; marcar al entrar y explorar un vecino a la vez | reproduce descubrimiento, finalización y retroceso | O(V) |

La variante A reproduce el **preorden** recursivo: apilar en orden inverso deja al primer vecino en el tope; las entradas de los vecinos posteriores quedan pendientes hasta que termine esa rama, y se descartan si ya fueron descubiertas. Esto no significa que la pila de identificadores sea idéntica a la pila de llamadas, ni que proporcione automáticamente los eventos de finalización.

#### 14.1. Contraejemplo al marcado anticipado

Considera las listas de un grafo dirigido:

```text
0: [1, 2]
1: [2, 3]
2: []
3: []
```

| Algoritmo | Orden de procesamiento (registro al retirar en A, B y C) |
|---|---|
| DFS recursivo | `[0, 1, 2, 3]` |
| Variante A | `[0, 1, 2, 3]` |
| Variante B | `[0, 2, 1, 3]` |
| Variante C, inserción en orden inverso | `[0, 1, 3, 2]` |
| Variante D | `[0, 1, 2, 3]` |

En C se marcan `1` y `2` al apilarlos desde `0`. Cuando se procesa `1`, el vértice `2` ya está marcado, por lo que se omite su exploración desde `1`. Además, en C el marcado y el registro de procesamiento son eventos diferentes: su orden de marcado puede diferir del de extracción. El resultado no reproduce el DFS recursivo con esas listas.

En un triángulo no dirigido, si se asigna como padre al vértice que apila por primera vez a cada vecino, C puede asignar a `1` y `2` como hijos de `0`, aunque exista una arista entre `1` y `2`. Ese árbol no es un árbol DFS del triángulo: un DFS debe profundizar por uno de los vecinos hasta descubrir al otro antes de regresar al origen.

C sigue siendo un algoritmo válido de alcanzabilidad y de marcado de componentes. El problema no es marcar al insertar en sí, sino marcar anticipadamente todos los vecinos sin conservar el estado de exploración.

#### 14.2. DFS iterativo fiel con marcos

Un marco almacena el vértice y la posición (o un iterador) del próximo vecino por examinar. Se marca al entrar, se apila un solo vecino nuevo y se suspende el marco actual hasta que termine la exploración de ese vecino. Cuando no quedan vecinos, se marca `BLACK` y se retira el marco. De esta forma se reproducen los eventos de entrada, salida y retroceso del algoritmo recursivo.

El invariante es que los marcos de la pila forman el camino activo y cada marco conserva exactamente el punto del recorrido de adyacencias en el que se reanudará. Con listas indexables de acceso constante, o iteradores adecuados, cada entrada se examina una vez y se conserva la complejidad temporal lineal. Cada vértice tiene como máximo un marco activo; la pila requiere O(V) espacio. Esta variante es una ampliación conceptual y no reemplaza `markComponent` en la actividad.

#### 14.3. Espacio de la pila con duplicados

En A y B, cada entrada de adyacencia examinada puede generar a lo más un `push`, además del `push` inicial. En un recorrido completo, hay O(1 + E) inserciones y extracciones en un grafo no vacío; con V vértices y listas de adyacencia, el costo temporal total es O(V + E). La pila puede contener muchos identificadores repetidos y alcanzar Θ(E) entradas en familias de grafos densos.

Para el grafo completo no dirigido Kₙ, con n ≥ 2 y la variante B, las alturas máximas de la pila son:

| n | E | Máximo de entradas |
|---:|---:|---:|
| 5 | 10 | 7 |
| 10 | 45 | 37 |
| 20 | 190 | 172 |
| 40 | 780 | 742 |

La tabla puede deducirse matemáticamente, no solo observarse con un experimento. Antes de expandir el k-ésimo vértice nuevo, la pila contiene al menos un identificador no expandido. En Kₙ, tras expandirlo, se agregan los n-k vértices todavía no vistos. Mientras k < n, el tope después de la expansión es un vértice nuevo, por lo que no se descarta ningún duplicado antes de descubrir el último vértice. Así, si Sₖ es el tamaño de la pila inmediatamente después de la k-ésima expansión:

**S₀ = 1;    Sₖ = Sₖ₋₁ − 1 + (n − k).**

La variación es n-k-1; es positiva hasta k=n-2, cero en k=n-1 y negativa en k=n. El máximo es:

**Sₘₐₓ = 1 + [(n − 1)(n − 2)] / 2.**

Como E=n(n-1)/2, se obtiene Sₘₐₓ = Θ(E) para esta familia cuando n crece. El arreglo de visitados ocupa Θ(V); el espacio auxiliar total de A y B está acotado por O(V+E) y esa cota se alcanza en familias densas. Para un grafo sin aristas pero con un origen válido, la pila contiene una entrada inicialmente, de ahí el término 1 en O(1+E).

**Conclusión:** una política que evita duplicados puede reducir memoria, pero debe respetar la especificación requerida. No confundamos correctitud de alcanzabilidad, fidelidad al DFS y eficiencia espacial.

### 15. Del recorrido desde source al recorrido de todo el grafo

Hasta ahora preguntábamos qué vértices son alcanzables desde `source`. Pero un grafo puede tener varias regiones desconectadas.

```text
0 -- 1 -- 2

3 -- 4

5 -- 6

7
```

Desde `0` no alcanzamos `3`, `4`, `5`, `6` ni `7`. Un solo DFS no basta para recorrer todo el grafo. En `Semana12_Componentes1.java` trabajamos con `addUndirectedEdge(a, b)`, que almacena la arista lógica `a -- b` simétricamente. En un grafo no dirigido, si existe un camino de `u` a `v`, existe también uno de `v` a `u`, porque cada arista está en las dos direcciones. Por eso hablamos de conectividad mutua dentro de una misma región.

### 16. Componente conexa

En un grafo no dirigido, una **componente conexa** es un conjunto **maximal respecto de la inclusión** de vértices conectados entre sí mediante caminos. En el grafo anterior las componentes son `{0, 1, 2}`, `{3, 4}`, `{5, 6}` y `{7}`. Maximal significa que no se puede agregar ningún otro vértice manteniendo la conectividad. No significa que tenga cardinalidad máxima: componentes de tamaños diferentes pueden ser maximales. Si `{0, 1}` está conectado pero `2` también está conectado con `1`, entonces `{0, 1}` no es una componente, la componente es `{0, 1, 2}`. Un vértice aislado, como `7`, también forma una componente por sí solo.

El conjunto de vértices alcanzables desde `v` es exactamente la componente de `v`. Cualquier par de vértices alcanzables desde `v` queda conectado a través de `v`, gracias a la simetría, y cualquier vértice conectado con uno de ellos es alcanzable desde `v`, así que el conjunto es maximal. Si `seen` representa una unión de componentes ya marcadas, una llamada a `markComponent(graph, v, seen)` desde un vértice no visto marca exactamente su componente, que es nueva. Esta hipótesis es esencial: con un arreglo `seen` arbitrario, un vértice previamente marcado podría bloquear el acceso a otros alcanzables.

### 17. Contar componentes

Queremos `static int countConnectedComponents(Graph graph)`, y no conocemos de antemano dónde comienza cada componente. El método recorre los vértices `0..V-1` y usa `seen` como memoria global. La implementación corresponde a la actividad.

```java
static int countConnectedComponents(Graph graph) {
    // TODO: devolver el número de componentes conexas
    // del grafo no dirigido, reutilizando markComponent.
    throw new UnsupportedOperationException("TODO: implementar el método countConnectedComponents");
}
```

Para componentes basta `boolean[] seen`, porque solo necesitamos saber si un vértice ya pertenece a una componente marcada, no distinguir activo de terminado. La representación auxiliar cambia porque cambia la información requerida, `byte[] color` en el primer archivo y `boolean[] seen` en el segundo.

El invariante del bucle exterior es el siguiente. Antes de examinar el vértice `v`, `seen` representa exactamente la unión de las componentes que contienen al menos un identificador menor que `v`; `components` cuenta exactamente esas componentes.

**Inicialización:** para `v = 0`, ninguna componente ha sido contada y todas las entradas de `seen` son falsas.

**Preservación:** `markComponent` inicia un recorrido desde un vértice no marcado. Cada nueva expansión marca un alcanzable y examina todos sus vecinos; los vecinos no marcados quedan pendientes en la pila. Al vaciarse la pila no puede quedar una arista que salga de la región recién marcada hacia un alcanzable no marcado. Como las componentes previamente marcadas están cerradas bajo alcanzabilidad, el recorrido marca exactamente la nueva componente, sin modificar las anteriores. Cada vértice se expande a lo más una vez y hay un número finito de entradas de adyacencia, por lo que el recorrido termina. El contador aumenta una sola vez. Si `v` ya estaba marcado, no es necesaria ninguna modificación.

**Terminación:** el bucle exterior tiene V iteraciones. Al terminar, todas las componentes contienen algún identificador examinado, por lo que todas fueron contadas exactamente una vez.

La unidad que se cuenta es un nuevo recorrido iniciado, no un vértice encontrado. Sea el grafo de la sección 15, con aristas `0-1`, `1-2`, `3-4` y `5-6`.

| `v` | `seen[v]` al llegar | Acción | `components` | Vértices marcados |
|---|---|---|---|---|
| 0 | `false` | inicia una componente | 1 | `{0, 1, 2}` |
| 1 | `true` | ninguna | 1 | |
| 2 | `true` | ninguna | 1 | |
| 3 | `false` | inicia una componente | 2 | `{3, 4}` |
| 4 | `true` | ninguna | 2 | |
| 5 | `false` | inicia una componente | 3 | `{5, 6}` |
| 6 | `true` | ninguna | 3 | |
| 7 | `false` | inicia una componente | 4 | `{7}` |

El resultado es 4.

### 18. Costo de contar componentes, análisis acumulado

No debemos multiplicar el número de llamadas por el costo de recorrer
todo el grafo, porque todas comparten `seen` y procesan regiones disjuntas.

Sea k el número de componentes conexas de un grafo no dirigido,
Vᵢ la cantidad de vértices y Eᵢ la cantidad de aristas de la
componente i.

La inicialización del arreglo y el bucle exterior cuestan Θ(V)
para un grafo no vacío.

Cada llamada a `markComponent` expande una vez cada vértice de su
componente y examina sus adyacencias. Aunque haya inserciones
redundantes, cada una procede de una entrada de adyacencia examinada,
más la inserción inicial por componente.

Por tanto, el costo de procesar la componente i es:

**Tᵢ = Θ(Vᵢ + Eᵢ)**

Como las componentes forman una partición de los vértices y las aristas,
se cumple:

**∑ (i = 1,…,k) Vᵢ = V**

**∑ (i = 1,…,k) Eᵢ = E**

El costo total del algoritmo es:

**T(V, E) = Θ(V) + ∑ (i = 1,…,k) Θ(Vᵢ + Eᵢ)**

Utilizando cotas uniformes para el costo de procesar cada componente:

**T(V, E) = Θ(V + ∑ (i = 1,…,k) Vᵢ + ∑ (i = 1,…,k) Eᵢ)**

Sustituyendo las sumatorias:

**T(V, E) = Θ(V + V + E)**

Finalmente, para grafos no vacíos:

**T(V, E) = Θ(V + E)**

Para el grafo vacío, el resultado es 0 con costo constante.
Una expresión que incluye también este caso es:

**T(V, E) = Θ(1 + V + E)**

No se necesitan hipótesis probabilísticas sobre el grafo. Se trata de
un análisis agregado del trabajo total, relacionado con la amortización
estudiada en las semanas 1 y 9, no de un análisis de caso promedio.

#### Complejidad espacial

El arreglo `seen` ocupa espacio proporcional al número de vértices:

**S_seen = Θ(V)**

La pila de la variante B puede contener entradas redundantes y alcanzar:

**S_stack = O(1 + E)**

Por tanto, el espacio auxiliar total satisface:

**S_aux = O(1 + V + E)**

Esta cota es ajustada en determinadas familias de grafos densos,
como los grafos completos.

Si se utiliza un recorrido que marca al insertar todos los vecinos
(para determinar alcanzabilidad), o un DFS iterativo mediante marcos
de ejecución, basta un espacio auxiliar de:

**S_aux = O(1 + V)**

No es necesario modificar el archivo de la semana para estudiar
conceptualmente estas alternativas.

### 19. Componentes con BFS, árbol DFS y parent

Una componente conexa no pertenece exclusivamente a DFS. Si en el bucle exterior se usa un BFS en lugar de `markComponent`, también se marca la componente completa. La propiedad buscada, componente conexa, y el recorrido elegido, BFS o DFS, son decisiones distintas. La Semana 12 usa DFS porque quiere consolidarlo y mostrar una aplicación natural. El patrón de recorrer todos los vértices e iniciar un nuevo recorrido desde uno no descubierto aparecerá en otros algoritmos.

Cuando DFS descubre un vértice nuevo desde otro, podemos imaginar la relación padre-hijo. Las aristas responsables de nuevos descubrimientos forman un **árbol DFS** dentro de la región alcanzada, y varios DFS en un grafo con varias componentes forman un **bosque DFS**. Un arreglo `parent[]` con `parent[v] = u` permitiría reconstruir ese árbol. Los archivos de la semana no lo necesitan, es una ampliación y no un requisito.

### 20. BFS y DFS responden preguntas distintas

Con la misma lista de adyacencia se pueden ejecutar ambos algoritmos. Para decidir si `v` es alcanzable desde `source`, ambos sirven, con costo `O(V + E)` en el peor caso. La elección depende de lo que queramos obtener además.

| Pregunta | Recorrido adecuado |
|---|---|
| ¿es `v` alcanzable desde `source`? | BFS o DFS |
| ¿cuántas aristas separan `source` de `v`, en grafos no ponderados? | BFS |
| ¿cuántas componentes conexas hay? | BFS o DFS |
| ¿hay un ciclo dirigido? | bosque DFS, con tres estados (para cubrir todo el grafo) |
| ¿cuál es la estructura de exploración activa y el retroceso? | DFS |

DFS no garantiza encontrar el camino más corto. Sea el grafo `0 -> 1 -> 2 -> 3` con la arista adicional `0 -> 3`, y `outEdges(0) = [1, 3]`.

```text
0 -> 1 -> 2 -> 3
|
+-----------> 3
```

DFS entra primero a `1`, luego a `2`, y descubre `3` por la cadena, a tres aristas de `0`. Pero existe la arista `0 -> 3`, de una sola arista. El primer camino hallado por DFS no implica camino mínimo, y esa es una propiedad de BFS en grafos no ponderados.

### 21. Casos borde y vectores de prueba

Una implementación correcta no debe funcionar solo con el ejemplo principal. Para `dfsOrder`, con listas en el orden en que se agregan las aristas, los resultados son los siguientes.

| Caso | `dfsOrder` |
|---|---|
| grafo del archivo, `0 -> 1`, `0 -> 2`, `1 -> 3`, `2 -> 4`, `4 -> 5`, desde 0 | `[0, 1, 3, 2, 4, 5]` |
| el mismo grafo con `0 -> 2` agregada antes que `0 -> 1` | `[0, 2, 4, 5, 1, 3]` |
| el mismo grafo desde 3, vértice sin aristas salientes | `[3]` |
| un solo vértice | `[0]` |
| origen aislado, `n = 3` y solo la arista `1 -> 2` | `[0]` |
| ciclo `0 -> 1 -> 2 -> 0` desde 0 | `[0, 1, 2]` |
| rombo dirigido `0 -> 1`, `0 -> 2`, `1 -> 3`, `2 -> 3` desde 0 | `[0, 1, 3, 2]` |
| grafo desconectado, `0 -> 1` y `2 -> 3`, desde 0 | `[0, 1]` |
| cadena `0 -> 1 -> 2 -> 3` con `0 -> 3` y `outEdges(0) = [1, 3]` | `[0, 1, 2, 3]` |
| `source` fuera de rango | fuera del contrato; el archivo no valida explícitamente el origen y el acceso al arreglo produce una excepción de índice en la implementación completada |

Para `countConnectedComponents`, sobre grafos no dirigidos.

| Caso | Resultado |
|---|---|
| grafo vacío, 0 vértices | 0 |
| un solo vértice | 1 |
| cinco vértices aislados | 5 |
| cadena conectada `0-1-2-3` | 1 |
| grafo de la sección 15, ocho vértices | 4 |
| el mismo grafo con la arista `2-3` agregada | 3 |
| triángulo `0-1-2` y arista `3-4`, componente con ciclo | 2 |
| grafo completo de cuatro vértices | 1 |
| un vértice con una arista a sí mismo | 1 |

Agregar una arista entre dos componentes distintas reduce el contador en uno. Para verificar `dfsVisit` conviene comprobar que `source` aparece primero, que un ciclo termina, que todo vértice alcanzable aparece, que un vértice no alcanzable queda fuera, que el orden sigue las listas de adyacencia, que todos los alcanzados terminan `BLACK`, y que ningún vértice se agrega dos veces a `order`.

### 22. Errores conceptuales frecuentes

| Error | Corrección |
|---|---|
| "DFS usa `Queue`" | DFS usa LIFO, mediante recursión o `Stack` explícita |
| "una pila explícita siempre produce un DFS" | una pila por sí sola no basta; marcar todos los vecinos anticipadamente no garantiza un DFS fiel; los marcos permiten marcar al entrar |
| "el DFS iterativo siempre produce el mismo orden que el recursivo" | con inserción en orden directo puede diferir. Con orden inverso y marcado al retirar, coincide el orden de descubrimiento |
| "el DFS iterativo usa `O(V)` de espacio" | con marcado al retirar la pila puede alcanzar Θ(E) entradas en familias densas |
| "`GRAY` significa visitado completamente" | descubierto y todavía activo |
| "`BLACK` significa no visitado" | procesamiento terminado |
| "hay que llamar recursivamente a todos los vecinos" | solo a los vecinos `WHITE` |
| "un ciclo hace que DFS nunca termine" | el estado evita volver a iniciar DFS sobre vértices ya descubiertos |
| "una arista hacia un vértice ya visto es un ciclo" | una arista hacia `GRAY` prueba un ciclo dirigido; una hacia `BLACK` no basta para inferirlo |
| "en un grafo no dirigido, un vecino `GRAY` indica ciclo" | la arista hacia el padre no prueba un ciclo en un grafo no dirigido simple |
| "orden de descubrimiento igual al de finalización" | pueden ser distintos |
| "DFS produce un único orden independiente de las adyacencias" | depende también del orden de las adyacencias |
| "una componente conexa necesita al menos dos vértices" | un vértice aislado también es una componente |
| "`components` aumenta por cada vértice" | aumenta por cada nuevo recorrido iniciado desde un vértice no visto |
| "varias llamadas DFS implican `O(V(V + E))`" | `seen` evita repetir componentes y el costo acumulado es `O(V + E)` |
| "solo DFS puede encontrar componentes" | BFS también puede marcar una componente completa |
| "DFS encuentra la distancia mínima" | esa es una propiedad de BFS en grafos no ponderados |
| "WHITE, GRAY y BLACK son propiedades del `Graph`" | son estado auxiliar del recorrido |

### 23. Dos patrones generales y puente

La Semana 12 refuerza dos patrones. El primero es que la colección de pendientes y la regla para elegir el siguiente elemento pueden determinar el comportamiento de un algoritmo completo.

| ADT auxiliar | Política | Algoritmo |
|---|---|---|
| `Queue` | FIFO, procesa lo más antiguo | BFS, Semana 11 |
| `Stack` | LIFO, procesa lo más reciente | DFS, Semana 12 |
| `Priority Queue` | según prioridad | recorridos que eligen el siguiente por costo o prioridad |

Esta observación conecta estructuras de datos con diseño de algoritmos. El segundo patrón es el análisis acumulado de la sección 18, la complejidad depende de cuánto trabajo nuevo realiza realmente cada etapa. La Semana 12 deja disponibles el `Graph`, la representación de vecinos, el estado de visitado, los dos recorridos básicos y las componentes, que son las piezas sobre las que se pueden construir los algoritmos de grafos siguientes.

### 24. Síntesis y alcance

La Semana 12 conserva `Graph` y la lista de adyacencia y cambia la política de recorrido. BFS usa FIFO y explora por niveles. DFS usa LIFO, mediante recursión o una pila explícita, y profundiza una rama antes de regresar. `WHITE`, `GRAY` y `BLACK` representan estado auxiliar del recorrido, con transición monótona `WHITE -> GRAY -> BLACK`. La demostración de correctitud combina los invariantes del camino activo, del cierre y de unicidad con un argumento de alcanzabilidad y terminación. Así se justifica que DFS visita exactamente los alcanzables, sin duplicados. La distinción entre `GRAY` y `BLACK` permite detectar ciclos dirigidos sin falsos positivos; para cubrir todo el grafo se requiere un bosque DFS.

```text
DFS recursivo
    O(V + E) tiempo
    O(V) espacio, pila de llamadas hasta V

DFS iterativo con pila de identificadores, marca al retirar
    O(V + E) tiempo para un origen válido
    O(V + E) espacio auxiliar, puede acumular duplicados
    orden de descubrimiento recursivo si se insertan vecinos en orden inverso

Recorrido LIFO, marca todos los vecinos al insertar
    O(V + E) tiempo, O(V) espacio para un origen válido
    correcto para alcanzabilidad; no garantiza un DFS fiel

DFS iterativo con marcos
    O(V + E) tiempo, O(V) espacio para un origen válido
    marca al entrar y conserva la continuación de cada llamada

componentes conexas
    un recorrido nuevo por cada vértice no visto
    O(V + E) en total, análisis acumulado
```

Una componente conexa de un grafo no dirigido es una región maximal de vértices conectados por caminos, y un vértice aislado también es una componente. El orden concreto de un DFS depende de las listas de adyacencia, el orden de descubrimiento y el de finalización pueden ser distintos, y el primer camino hallado por DFS no es necesariamente el más corto.

Para esta semana no se requiere estudiar la clasificación de aristas (`TREE`, `BACKWARD`, `FORWARD`, `CROSS`), los tiempos formales de descubrimiento y finalización, ni los intervalos activos. Tampoco ordenamiento topológico, componentes fuertemente conexas, puntos de articulación, puentes, detección de ciclos en grafos no dirigidos como algoritmo completo, ni algoritmos de caminos mínimos ponderados.

### 25. Lecturas complementarias y preparación para el siguiente curso

- [Pat Morin, Open Data Structures (Java), capítulo 12: Graphs](https://opendatastructures.org/ods-java/12_Graphs.html). Referencia principal sobre representaciones y recorridos.
- [David Eppstein, Stack-based graph traversal](https://11011110.github.io/blog/2013/12/17/stack-based-graph-traversal.html). Diferencias entre estrategias de recorrido con pila y DFS.
- [Cornell University, Abstraction Functions and Representation Invariants](https://www.cs.cornell.edu/courses/cs3110/2014fa/lectures/11/lec11.html). Funciones de abstracción e invariantes de representación.
- [CP-Algorithms, Depth First Search](https://cp-algorithms.com/graph/depth-first-search.html). Ampliación hacia aplicaciones y clasificación de aristas.
- [Robert Tarjan, Depth-First Search and Linear Graph Algorithms (1972)](https://doi.org/10.1137/0201010). Artículo científico clásico sobre aplicaciones lineales de DFS; el DOI puede requerir acceso institucional.

**Preguntas de cierre:** ¿qué diferencia existe entre el invariante de un ADT y el invariante de un algoritmo? ¿Qué contraejemplo demuestra que una pila no basta para definir DFS? ¿Qué hipótesis permiten deducir la correctitud total? ¿Por qué la cota de espacio de la variante B no se deduce solamente del número de vértices? ¿Por qué analizar el trabajo acumulado evita una cota multiplicativa incorrecta?
