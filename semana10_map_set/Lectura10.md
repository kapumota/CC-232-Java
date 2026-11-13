### Lectura: Map, Set y elección de representación sobre búsqueda por clave

Esta lectura consolida y amplía las ideas trabajadas en la Semana 10 de CC232. Durante las nueve semanas anteriores hemos cambiado de representación, de invariante o de ADT cuando cambió la operación que queríamos favorecer. En la Semana 1 utilizamos un arreglo dinámico, en la Semana 2 nodos enlazados y en la Semana 3 ADT que restringen el acceso, `Stack`, `Queue` y `Deque`. En las Semanas 4 a 6 estudiamos árboles de búsqueda, su eliminación y AVL, donde un invariante de orden y de balance controla el costo de buscar. En la Semana 7 estudiamos el heap binario, que mantiene disponible el mínimo.

En la Semana 8 estudiamos hashing con encadenamiento separado, para localizar una clave exacta sin mantener orden global. En la Semana 9 estudiamos factor de carga, crecimiento y rehashing, para que esa localización siga siendo barata cuando `n` crece. La Semana 10 no construye otra tabla hash. Reutiliza esa representación para formular dos preguntas nuevas.

```text
¿cómo asociamos información a una clave?
    Map<K,V>      clave -> valor

¿cómo representamos solo la pertenencia, sin duplicados?
    Set<T>        elemento -> pertenece / no pertenece
```

La idea central de la semana es la siguiente.

```text
tabla hash
    localiza claves exactas de forma eficiente

Map
    usa la clave para localizar el valor asociado

Set
    usa la clave para representar pertenencia y unicidad
```

El objetivo no es memorizar la jerarquía de colecciones de Java ni una lista extensa de métodos. El objetivo es continuar la misma cadena conceptual de siempre, qué **ADT** queremos ofrecer, qué **representación** almacena el estado, qué **invariante** debe permanecer verdadero, qué **algoritmo** consulta o modifica ese estado, y cuánto trabajo exige, su **complejidad**. Al terminar deberías poder explicar cómo `Map` y `Set` reutilizan la búsqueda por clave, cómo algunas implementaciones de `Set` pueden apoyarse en un `Map` sin que esa representación forme parte del contrato del ADT, por qué `HashSet` y `TreeSet` representan el mismo ADT con propiedades distintas, y cómo elegir una estructura según la operación que se desea favorecer.

Esta lectura explica los mecanismos, las trazas y las especificaciones. Los dos archivos oficiales `Semana10_MapSet0.java` y `Semana10_MapSet1.java` contienen los métodos `frequencies` y `firstDuplicate` como ejercicios pendientes. Resuélvelos primero con ayuda de los invariantes de esta lectura. Las soluciones completas se conservan en un documento separado de referencia docente, no en esta lectura del estudiante.

### 1. De pertenencia a asociación

Al terminar la Semana 9 podíamos mantener una colección de claves dentro de una tabla hash con encadenamiento. Para localizar una clave `x` calculábamos su bucket y comparábamos solo dentro de él. La tabla resolvía muy bien preguntas como "¿está `x`?", "agrega `x`" y "elimina `x`".

Muchas aplicaciones necesitan algo más. Supongamos que tenemos códigos de estudiantes y queremos guardar una nota para cada código, `20260101 -> 15`, `20260102 -> 18`, `20260103 -> 12`. La clave sigue sirviendo para localizar. Lo nuevo es que cada clave tiene información asociada.

Una asociación puede entenderse como un par `(key, value)`, por ejemplo `("grafo", 3)`. La clave identifica la asociación y el valor contiene la información que queremos recuperar o actualizar. La separación importa porque el hashing se aplica a la clave y no al valor. Queremos localizar rápidamente `"grafo"` para recuperar `3`, y el valor puede cambiar de `2` a `3` sin que cambie la identidad de la clave.

### 2. El ADT Map<K,V>

`Map<K,V>` describe una colección de asociaciones entre claves de tipo `K` y valores de tipo `V`. Las operaciones de esta semana son las siguientes. Presta atención a lo que retorna cada una, porque ese valor de retorno es parte del comportamiento.

| Operación | Qué hace | Retorna | Efecto sobre `size()` |
|---|---|---|---|
| `get(key)` | consulta el valor asociado | el valor, o `null` si no hay asociación | ninguno |
| `containsKey(key)` | pregunta si existe la clave | `true` o `false` | ninguno |
| `put(key, value)` | crea o actualiza la asociación | el valor previo; `null` si no existía la clave o el valor previo era `null` | +1 si la clave era nueva, 0 si se actualizó |
| `remove(key)` | elimina la asociación | el valor eliminado; `null` si no existía la clave o el valor eliminado era `null` | -1 si existía |
| `size()` | cuenta asociaciones | número de claves distintas | ninguno |

En las aplicaciones de la semana no almacenamos `null` como contador. No obstante, el contrato general admite una ambigüedad: si la implementación permite valores `null`, tanto `get` como el retorno de `put` o `remove` pueden devolver `null` aunque la clave exista. `containsKey` permite comprobar la existencia con independencia del valor. La diferencia se ilustra de forma explícita en la sección 6.

`put` tiene dos comportamientos que conviene distinguir. Con la clave ausente, `put("avl", 1)` agrega una asociación nueva, retorna `null` y `size()` aumenta. Con la clave presente, `put("avl", 2)` actualiza la asociación, retorna `1` y `size()` no cambia. `size()` cuenta claves distintas, no cuántas veces se escribió cada una.

#### La unicidad de claves es un invariante de Map

Una propiedad central de `Map` es que cada clave aparece como máximo una vez, es decir, para toda clave `k` existe a lo más una asociación `(k, value)`. El siguiente estado no representa un `Map` válido.

```text
"grafo" -> 2
"grafo" -> 3
```

El estado correcto después de actualizar es `"grafo" -> 3`. Por tanto `put` debe preservar la unicidad, igual que `add(x)` rechazaba duplicados en la tabla de las Semanas 8 y 9.

### 3. Map no implica orden

`Map` describe comportamiento y no obliga a una única representación. Una representación mediante hashing favorece la búsqueda exacta por clave. Una representación mediante árbol balanceado puede mantener además el orden de las claves, el mínimo, el máximo, el predecesor y el sucesor.

En Java declaramos `Map<String, Integer> frequencies;`, y esa variable se expresa mediante el ADT. Después seleccionamos una implementación concreta. En el archivo `Semana10_MapSet0.java` se usa `new LinkedHashMap<>()`, que conserva el orden de primera inserción y por eso produce una salida determinista. Ese orden es una propiedad de la implementación, no del ADT. Estas dos presentaciones del mismo contenido lógico son equivalentes.

```text
{heap=2, grafo=3, tabla hash=1}
{grafo=3, tabla hash=1, heap=2}
```

La misma separación aparece desde la Semana 1, el ADT dice qué comportamiento prometemos, y la implementación decide cómo lo conseguimos y qué propiedades adicionales ofrece.

### 4. Cómo una tabla hash implementa Map

En las Semanas 8 y 9 cada bucket contenía claves. Para implementar un `Map`, cada bucket contiene entradas, donde una **entrada** guarda una clave y su valor. El hash se calcula solo sobre la clave.

```text
key  ->  hashCode  ->  función hash (con el d vigente)  ->  índice  ->  bucket de entradas
```

Usaremos la función hash multiplicativa de las Semanas 8 y 9, con `W = 32` y `Z = 0x9E3779B9`. Supongamos una tabla con `d = 3`, es decir, ocho buckets, que contiene cuatro asociaciones.

```text
d = 3, m = 8, n = 4, alpha = 0.5

0: [heap=2, tabla hash=1]
1: [ ]
2: [ ]
3: [ ]
4: [ ]
5: [ ]
6: [avl=1]
7: [grafo=3]
```

Cada elemento como `heap=2` representa una entrada con clave `"heap"` y valor `2`. Las claves `"heap"` y `"tabla hash"` colisionan en el bucket 0. Observa que `"tabla hash".hashCode()` es negativo, y aun así la transformación produce un índice válido. Veamos cuatro operaciones sobre esta tabla.

**`get("tabla hash")`.** Se calcula el bucket 0 y se comparan las claves de sus entradas. `"heap"` no es igual, `"tabla hash"` sí lo es, y el resultado es `1`. La colisión se resuelve dentro del bucket con `equals`.

**`containsKey("pila")`.** La clave `"pila"` también produce el bucket 0. Se comparan las entradas `heap` y `tabla hash`, ninguna coincide y el resultado es `false`. Llegar al bucket correcto no significa haber encontrado la clave.

**`put("grafo", 4)`.** Se calcula el bucket 7, se encuentra la entrada con clave `"grafo"` y se reemplaza su valor. Retorna `3` y `size()` sigue siendo 4.

**`put("lista", 1)`.** Se calcula el bucket 3, que está vacío, y se agrega la entrada. Retorna `null`, `size()` pasa a 5 y `alpha = 5/8 = 0.625`, así que no hay crecimiento.

```text
d = 3, m = 8, n = 5, alpha = 0.625

0: [heap=2, tabla hash=1]
1: [ ]
2: [ ]
3: [lista=1]
4: [ ]
5: [ ]
6: [avl=1]
7: [grafo=4]
```

### 5. hashCode localiza, equals confirma

Este punto conserva la distinción estudiada en la Semana 8. El `hashCode` reduce la región de búsqueda y `equals` confirma cuál clave es la buscada. Dos claves distintas pueden terminar en el mismo bucket, y las colisiones siguen siendo normales.

#### El contrato exacto

Si `x.equals(y)` es verdadero, entonces `x.hashCode() == y.hashCode()`. El recíproco no vale, dos claves distintas pueden compartir `hashCode`. Esta regla es consecuencia del invariante de ubicación, que dice que la entrada de la clave `k` vive en el bucket que produce `k`. Si dos claves iguales según `equals` tuvieran `hashCode` distintos, `put(k1, v)` guardaría la entrada en un bucket y `get(k2)`, con `k2` igual a `k1`, buscaría en otro y retornaría `null`. Por eso una clase que sobrescribe `equals` debe sobrescribir también `hashCode`.

#### Las claves no deben modificarse mientras están almacenadas

El mismo razonamiento tiene otra consecuencia. Supongamos una clave mutable cuyo `hashCode` es el valor de un campo `x`. Con `d = 2`, la función de esta lectura envía el `hashCode` 1 al bucket 2 y el `hashCode` 2 al bucket 0.

```text
antes de mutar     x = 1    la entrada está en el bucket 2
después de mutar   x = 2    la búsqueda se dirige al bucket 0
```

La entrada sigue en el bucket 2, pero toda consulta mira el bucket 0. `containsKey` retorna `false`, aunque `size()` sigue contando esa entrada. El invariante de ubicación queda roto sin que la estructura se entere. Ocurre igual con `HashMap` y `HashSet`. Por eso las claves deben ser inmutables o, al menos, no modificarse mientras estén almacenadas.

### 6. Aplicación, conteo de frecuencias

Considera la secuencia `heap, grafo, tabla hash, grafo, heap, grafo`. Queremos obtener `heap -> 2`, `grafo -> 3`, `tabla hash -> 1`. Para cada palabra la pregunta es si es la primera vez que aparece o si ya existe una asociación para ella.

```text
para cada palabra w
    localizar w en el Map
    si w no estaba    crear w -> 1
    si w ya estaba    actualizar w -> contador anterior + 1
```

La traza completa es la siguiente.

| Paso | Palabra | ¿Existía? | Acción | Estado después |
|---|---|---|---|---|
| 1 | heap | no | crear con 1 | {heap=1} |
| 2 | grafo | no | crear con 1 | {heap=1, grafo=1} |
| 3 | tabla hash | no | crear con 1 | {heap=1, grafo=1, tabla hash=1} |
| 4 | grafo | sí | 1 + 1 | {heap=1, grafo=2, tabla hash=1} |
| 5 | heap | sí | 1 + 1 | {heap=2, grafo=2, tabla hash=1} |
| 6 | grafo | sí | 2 + 1 | {heap=2, grafo=3, tabla hash=1} |

El algoritmo no ordena las palabras ni compara cada una con todas las anteriores. Usa búsqueda exacta por clave. Su correctitud se justifica con un invariante del recorrido. Antes de procesar `words[i]`, el `Map` contiene, para cada palabra de `words[0..i-1]`, exactamente su número de apariciones, y no contiene otras claves. Al inicio el prefijo está vacío y el mapa también. Cada paso preserva el enunciado para el prefijo siguiente.

Este es el algoritmo de `frequencies(String[] words)` en `Semana10_MapSet0.java`. La decisión importante no es qué método abreviado ofrece Java, sino distinguir la primera aparición de una aparición repetida.

#### get y containsKey no expresan la misma pregunta

`containsKey` pregunta si existe la clave y `get` pregunta qué valor está asociado a ella. En el conteo, los valores almacenados son enteros positivos y nunca se almacena `null`, así que un `null` retornado por `get` es una señal válida de ausencia. En una aplicación general debemos distinguir clave ausente de clave presente con valor `null`.

Por ejemplo, en un `Map<String, Integer>` que permite valores nulos, supongamos que se ha ejecutado `put("A", null)` y que nunca se insertó la clave `"B"`. Entonces `get("A")` y `get("B")` retornan ambos `null`. Sin embargo, `containsKey("A")` retorna `true` y `containsKey("B")` retorna `false`. El resultado de `get` no basta por sí solo para decidir si existe una clave cuando el valor asociado puede ser nulo. Este ejemplo es conceptual; en `frequencies` nunca guardaremos contadores `null`.

### 7. Recorrer asociaciones y mostFrequent

Algunas operaciones necesitan examinar todas las asociaciones, por ejemplo "¿qué palabra tiene la frecuencia más alta?". Java representa una asociación individual con `Map.Entry<K, V>`, que permite consultar `getKey()` y `getValue()`. El método `entrySet()` entrega el conjunto de entradas del mapa. El recorrido mantiene dos datos, `best`, la clave de la mejor entrada encontrada hasta ahora, y `bestCount`, la mayor frecuencia encontrada hasta ahora.

Su invariante es el siguiente. Después de examinar un grupo de entradas, `bestCount` es la mayor frecuencia entre ellas y `best` es una clave que la alcanza. Al terminar, todas las entradas fueron examinadas, así que `best` corresponde a una frecuencia máxima. Con las frecuencias del ejemplo anterior la traza es la siguiente.

| Entrada examinada | ¿Supera a `bestCount`? | `best` | `bestCount` |
|---|---|---|---|
| (estado inicial) | | `null` | -1 |
| heap=2 | sí | heap | 2 |
| grafo=3 | sí | grafo | 3 |
| tabla hash=1 | no | grafo | 3 |

#### Con empates, el resultado depende del orden de recorrido

La comparación es estrictamente mayor, así que ante un empate se conserva la primera entrada máxima que se encuentra. Entonces el resultado depende del orden en que `entrySet()` entrega las entradas. Considera las palabras `tabla hash, heap, grafo, avl, heap, grafo, avl, tabla hash`, donde las cuatro aparecen dos veces.

| Implementación | Orden de recorrido observado | Resultado |
|---|---|---|
| `LinkedHashMap` | tabla hash, heap, grafo, avl | tabla hash |
| `HashMap` (una ejecución con Java 17) | avl, tabla hash, heap, grafo | avl |

El orden de un `HashMap` no está especificado, así que no podemos prometer qué empatado se retorna. Para `frequencies` el orden no importa, porque el contenido lógico es el mismo. Para `mostFrequent` sí importa cuando hay empates. Por eso conviene fijar la regla, por ejemplo con `LinkedHashMap`, que desempata a favor de la primera palabra insertada. También hay que definir el caso del mapa vacío. En `Semana10_MapSet0.java`, `bestCount` comienza en `-1` y `best` en `null`; de este modo, con el mapa vacío no se ejecuta el recorrido y el resultado es `null`. Para el ejercicio, todos los contadores producidos por `frequencies` son positivos. La versión que deben estudiar los alumnos conserva exactamente esta inicialización del repositorio.

### 8. Costo de las operaciones por clave

En una tabla hash con encadenamiento, una operación por clave calcula el hash, localiza el bucket y trabaja dentro de él. Si el bucket contiene `k` entradas, el costo local es `O(1 + k)`. El término constante cubre calcular el índice y acceder al bucket, y importa cuando `k = 0`. En el peor caso todas las claves caen en un bucket, `k = n`, y el costo es `O(n)`.

Para hablar de costo esperado usamos el modelo de hashing uniforme simple de la Semana 9: cada clave tiene la misma probabilidad de caer en cualquiera de los `m` buckets, independientemente de las otras. Bajo ese modelo, la longitud esperada del bucket examinado es del orden de `alpha = n/m`, y la operación local cuesta `O(1 + alpha)`. Si nuestra tabla didáctica mantiene `alpha <= 1`, el costo esperado es `O(1)`. Esta conclusión depende de las hipótesis de dispersión y carga; no representa una garantía de peor caso. Las implementaciones reales usan políticas propias; `HashMap` de Java tiene por defecto un factor de carga de 0.75.

La tabla siguiente resume el **modelo didáctico de encadenamiento separado** estudiado en las semanas 8 y 9. No pretende describir todas las optimizaciones internas de las bibliotecas Java. Además, presupone que calcular el hash y comparar claves cuestan `O(1)`. Para cadenas largas, procesar los caracteres puede tener un costo adicional que debe incluirse si se analiza el tiempo real en función de su longitud.

| Operación | Local | Esperado (hashing uniforme simple) | Peor caso |
|---|---|---|---|
| `get`, `put`, `containsKey`, `remove` | O(1 + k) | O(1 + alpha), y con `alpha <= 1` es O(1) | O(n) |
| `frequencies` con `n` palabras | n operaciones por clave | O(n) | O(n^2) |
| `mostFrequent` con `k` claves distintas | recorre `k` entradas | O(k) | O(k) |

Como `k <= n`, construir las frecuencias y encontrar la máxima requiere `O(n)` esperado bajo las hipótesis anteriores, sin necesidad de ordenar. La solución utiliza `O(k)` espacio adicional para las `k` palabras distintas. Si los costos de hashing o comparación de cadenas dependen de la longitud de las palabras, no corresponde afirmar un límite temporal exclusivamente lineal en `n` sin contabilizar también esos costos.

Dos ideas de costo conviven y no deben confundirse. El costo **esperado** depende de la distribución de las claves, de la longitud de los buckets y del factor de carga. El costo **amortizado** reparte entre muchas operaciones el costo de reconstrucciones ocasionales, como el `resize` de la Semana 9, que cuesta `O(n)` pero no ocurre en cada inserción. Una operación de `Map` sobre una tabla hash puede involucrar ambas.

### 9. Del Map al Set

Ahora consideremos otra necesidad. Supongamos que solo queremos responder "¿ya apareció este valor?". No necesitamos asociar un contador ni otro dato, solo representar pertenece o no pertenece. Esta necesidad conduce al ADT `Set<T>`, una colección de elementos únicos. Conceptualmente `{7, 2, 9, 4}` representa solo la presencia de cada elemento.

| Operación | Retorna | Efecto |
|---|---|---|
| `add(x)` | `true` si `x` no pertenecía, `false` si ya pertenecía | el conjunto cambia solo si retorna `true` |
| `contains(x)` | `true` o `false` | ninguno |
| `remove(x)` | `true` si `x` pertenecía | el conjunto cambia solo si retorna `true` |
| `size()` | número de elementos distintos | ninguno |

La propiedad fundamental de `Set` es que cada elemento aparece como máximo una vez. Ejecutar `add(7)` dos veces no produce `{7, 7}`, el estado sigue siendo `{7}`. Esta propiedad ya existía en la tabla hash de las Semanas 8 y 9, donde la inserción comprobaba primero si la clave estaba presente. Esa tabla ya se comportaba como un conjunto.

El resultado booleano de `add(x)` es especialmente útil, porque informa si la inserción cambió el conjunto. Permite reconocer una repetición sin hacer dos preguntas separadas, `contains(x)` seguido de `add(x)`. Esa propiedad será la base de `firstDuplicate`.

### 10. Relación entre Set y Map: una implementación puede apoyarse en un mapa

Los dos ADT están relacionados, pero ninguno exige una representación interna única. En las implementaciones habituales de Java, `HashSet` utiliza internamente un `HashMap` y `TreeSet` utiliza un `TreeMap`. Los elementos del conjunto se utilizan como claves y se asocian con un valor auxiliar fijo, sin significado para el usuario del `Set`. Así pueden implementarse sus operaciones mediante las del mapa de respaldo. Esta es una **decisión de implementación de Java**, no una definición obligatoria del ADT `Set`.

| Operación de `Set` | Equivale en el `Map` interno a |
|---|---|
| `add(x)` | `put(x, PRESENTE)` retornó `null` |
| `contains(x)` | `containsKey(x)` |
| `remove(x)` | `remove(x)` retornó algo distinto de `null` |
| `size()` | `size()` |

En estos respaldos, el retorno de `put` permite saber si la clave estaba ausente, porque el valor auxiliar nunca es `null`. Del mismo modo, `Map.keySet()` ofrece una vista de las claves del mapa, y eliminar de esa vista elimina la asociación correspondiente si la operación está permitida. La relación conceptual es útil: un `Set` conserva pertenencia y un `Map` añade un valor asociado a cada clave. No debemos concluir que cualquier implementación de `Set` esté obligada a utilizar un mapa.

Todo lo que estudiamos de hashing se hereda. `HashSet` reutiliza colisiones, buckets, factor de carga, rehashing y costo esperado. La diferencia es el comportamiento que exponemos al usuario.

### 11. firstDuplicate y el invariante de seen

Considera `7, 2, 9, 4, 2, 8`. Queremos retornar `2`, el primer valor que vuelve a aparecer al recorrer de izquierda a derecha. No preguntamos cuál es el menor valor repetido ni cuáles valores aparecen más de una vez. Mantenemos un conjunto `seen` con los valores ya observados y usamos el resultado de `add`.

| Posición | Valor | `seen` antes | `add` retorna | `seen` después |
|---|---|---|---|---|
| 0 | 7 | {} | `true` | {7} |
| 1 | 2 | {7} | `true` | {7, 2} |
| 2 | 9 | {7, 2} | `true` | {7, 2, 9} |
| 3 | 4 | {7, 2, 9} | `true` | {7, 2, 9, 4} |
| 4 | 2 | {7, 2, 9, 4} | `false` | no cambia, se retorna 2 |

El conjunto `seen` tiene un significado preciso. Antes de procesar `values[i]`, `seen` contiene exactamente los valores que aparecen en `values[0..i-1]`. Al inicio no hay elementos anteriores y `seen` está vacío. Si `values[i]` no está en `seen`, lo agregamos y el enunciado vale para el prefijo siguiente. Si ya está, apareció antes, y como recorremos de izquierda a derecha y terminamos en la primera repetición, es el primer valor que reaparece. Con `[4, 1, 1, 4]` el resultado es `1`, no `4`, porque `1` reaparece antes de que `4` lo haga.

Este es el algoritmo de `firstDuplicate(int[] values)` en `Semana10_MapSet1.java`, que retorna `null` si no hay repetición.

#### Memoria auxiliar a cambio de tiempo

Sin un `Set`, para cada posición `i` buscaríamos `values[i]` entre `values[0..i-1]`. En el peor caso se examinan `0 + 1 + 2 + ... + (n - 1)` valores, que es `O(n^2)`. El algoritmo es correcto, pero no usa una representación que favorezca la pregunta de pertenencia. Con `HashSet`, cada valor se procesa una vez con costo esperado `O(1)`, y el total es `O(n)` esperado, con espacio adicional `O(n)` si todos los valores son distintos. Es una decisión clásica, más memoria auxiliar a cambio de evitar búsquedas repetidas. Volverá a aparecer en grafos, procesamiento de texto, cachés e indexación.

### 12. Set no implica orden, TreeSet y la noción de igualdad

El ADT `Set` exige unicidad y no exige orden. De `{7, 2, 9, 4}` no podemos inferir que una implementación general deba recorrerlo como `2, 4, 7, 9`. El orden es una propiedad adicional de ciertas implementaciones.

`TreeSet` implementa el mismo ADT con un árbol de búsqueda balanceado, y por eso conserva orden, como en la Semana 6. Con `uniqueSorted(int[] values)` sobre `7, 2, 9, 4, 2, 8` el resultado es `[2, 4, 7, 8, 9]`. Conviene separar dos propiedades. La unicidad, el `2` aparece una sola vez, pertenece al ADT `Set`. El orden pertenece a la implementación `TreeSet`. No debemos concluir que todo `Set` está ordenado.

#### Ampliación opcional: igualdad y orden con BigDecimal

Este contraste no es necesario para resolver los dos métodos Java de la semana, pero profundiza la elección de representación. Hay una diferencia menos visible. `HashSet` decide si dos elementos son el mismo con `equals` y `hashCode`. `TreeSet` lo decide con `compareTo`, o con un `Comparator`, y considera iguales dos elementos cuya comparación da 0. Un ejemplo lo muestra. Los números `1.0` y `1.00` como `BigDecimal` no son iguales según `equals`, porque tienen escala distinta, pero su `compareTo` da 0.

```text
HashSet con 1.0 y 1.00     ->  2 elementos
TreeSet con 1.0 y 1.00     ->  1 elemento
```

Es el mismo ADT con una noción distinta de igualdad, porque cada implementación usa un criterio diferente para aplicar la unicidad. Por eso `compareTo` debería ser coherente con `equals`.

| | `HashSet` | `TreeSet` |
|---|---|---|
| Respaldo | `HashMap`, tabla hash | `TreeMap`, árbol balanceado |
| La unicidad se decide con | `equals` y `hashCode` | `compareTo` o `Comparator` |
| Orden de recorrido | no garantizado | creciente |
| `add`, `contains`, `remove` | O(1 + alpha) esperado | O(log n) |
| Operaciones adicionales | ninguna de orden | mínimo, máximo, sucesor, predecesor |

La comparación del cuadro anterior resume los mecanismos fundamentales. El ejemplo opcional de `BigDecimal` recuerda que, si se utiliza un comparador, su criterio de equivalencia debe ser coherente con la semántica de igualdad exigida por la aplicación. Ninguna implementación es mejor en términos absolutos: depende de qué operación domine el problema.

### 13. Elegir la estructura según la operación

Una forma disciplinada de resolver problemas es decidir dos cosas en orden. Primero, qué comportamiento necesito. Segundo, qué representación ofrece ese comportamiento con el costo y las propiedades apropiadas. La clase concreta aparece después de comprender el problema.

| Necesito | ADT | Representación razonable |
|---|---|---|
| código de estudiante -> nota | `Map` | tabla hash |
| ¿ya procesé este código? | `Set` | `HashSet` |
| códigos únicos recorridos en orden | `Set` ordenado | `TreeSet` |
| sucesor, predecesor, mínimo y máximo de claves | conjunto ordenado | árbol balanceado |
| retirar siempre el mínimo | `Priority Queue` | `BinaryHeap` |

El método `uniqueSorted(int[] values)` del repositorio visita los `n` elementos y llama a `TreeSet.add` para cada uno. Como cada inserción cuesta `O(log n)` en el peor caso, construir el conjunto ordenado completo cuesta `O(n log n)` en el peor caso; necesita `O(u)` espacio adicional para los `u` valores distintos. En cambio, la detección del primer duplicado mediante `HashSet` tiene costo esperado `O(n)` y no mantiene un orden que el problema no requiere.

Las tres estructuras siguientes mantienen información distinta y favorecen operaciones diferentes.

| Estructura | Mantiene | Favorece | Buscar una clave exacta |
|---|---|---|---|
| tabla hash | la correspondencia clave -> bucket | clave exacta | O(1 + alpha) esperado |
| árbol balanceado | orden global y altura O(log n) | búsqueda, recorrido ordenado, sucesor | O(log n) |
| `BinaryHeap` | padre <= hijos | el mínimo en O(1) | O(n) |

La pregunta correcta antes de escoger una clase es qué operación domina el problema.

### 14. Casos borde y vectores de prueba

Una implementación correcta no debe funcionar solo para el ejemplo principal. Los siguientes casos ayudan a comprobar que los invariantes formulados describen realmente cada algoritmo.

| Método | Entrada | Resultado esperado |
|---|---|---|
| `frequencies` | `[]` | `{}` |
| `frequencies` | `["heap"]` | `{heap=1}` |
| `frequencies` | `["avl", "avl", "avl"]` | `{avl=3}` |
| `frequencies` | `["array", "lista", "heap"]` | `{array=1, lista=1, heap=1}` |
| `frequencies` | `["heap", "grafo", "tabla hash", "grafo", "heap", "grafo"]` | `{heap=2, grafo=3, tabla hash=1}` |
| `mostFrequent` | las frecuencias del ejemplo anterior | `"grafo"` |
| `mostFrequent` | mapa vacío | `null` |
| `mostFrequent` | las cuatro palabras empatadas de la sección 7, con `LinkedHashMap` | `"tabla hash"` |
| `firstDuplicate` | `[]` | `null` |
| `firstDuplicate` | `[5]` | `null` |
| `firstDuplicate` | `[5, 5]` | `5` |
| `firstDuplicate` | `[1, 2, 3, 1]` | `1` |
| `firstDuplicate` | `[1, 2, 3]` | `null` |
| `firstDuplicate` | `[7, 2, 9, 4, 2, 8]` | `2` |
| `firstDuplicate` | `[4, 1, 1, 4]` | `1` |
| `uniqueSorted` | `[7, 2, 9, 4, 2, 8]` | `[2, 4, 7, 8, 9]` |
| `uniqueSorted` | `[]` | `[]` |

### 15. Errores conceptuales frecuentes

| Error | Corrección |
|---|---|
| "una tabla hash siempre cuesta O(1)" | O(1 + alpha) esperado bajo hashing uniforme, O(n) en el peor caso |
| "`hashCode` es el índice final" | clave -> `hashCode` -> transformación -> índice |
| "si dos claves tienen el mismo hash son iguales" | pueden colisionar, `equals` confirma la igualdad |
| "basta sobrescribir `equals`" | también hay que sobrescribir `hashCode`, o claves iguales irán a buckets distintos |
| "modificar una clave almacenada es inofensivo" | cambia su `hashCode` y la entrada queda inalcanzable |
| "`put` sobre una clave existente agrega otra clave" | actualiza la asociación y retorna el valor previo |
| "`put` retorna el valor nuevo" | retorna el valor previo, o `null` si la clave era nueva |
| "`Set` cuenta cuántas veces aparece un valor" | `Set` solo conserva pertenencia, para contar se usa `Map<valor, contador>` |
| "todo `Set` está ordenado" | `Set` exige unicidad, `TreeSet` añade orden |
| "`HashSet` y `TreeSet` deciden la unicidad igual" | uno usa `equals` y `hashCode`, el otro `compareTo` |
| "`TreeSet` es siempre mejor porque mantiene más información" | mantener propiedades que el problema no usa implica trabajo adicional |
| "`mostFrequent` siempre da el mismo resultado" | con empates depende del orden de recorrido |
| "`HashSet` y `BinaryHeap` resuelven el mismo problema" | uno favorece pertenencia exacta, el otro el mínimo |

### 16. Qué aprendimos hasta ahora y el puente hacia grafos

La representación cambia en cada semana y la forma de razonar permanece, ADT, representación, invariante, algoritmo, complejidad.

| Semana | Estructura | Idea central |
|---|---|---|
| 1 | arreglo dinámico | posición lógica -> posición física, tamaño, capacidad, costo amortizado |
| 2 | listas enlazadas | referencia -> siguiente nodo, modificación local |
| 3 | `Stack`, `Queue`, `Deque` | el ADT restringe las posiciones de acceso |
| 4 | BST | comparación -> rama |
| 5 | eliminación en BST | clasificar el nodo y reconectar |
| 6 | AVL | altura, balance y rotaciones |
| 7 | `BinaryHeap` | índice del arreglo -> posición en un árbol completo |
| 8 | tabla hash | clave -> hash -> bucket |
| 9 | rehashing | carga creciente -> `resize` |
| 10 | `Map` y `Set` | clave -> valor, elemento -> pertenencia |

La Semana 11 introduce grafos, que cambian de nuevo la pregunta, ya no una secuencia, un conjunto o una asociación, sino vértices y relaciones entre vértices. Los recorridos reutilizarán ideas de esta semana y de las anteriores.

| Idea | Cómo reaparece en grafos |
|---|---|
| `Queue` (FIFO) | la frontera de vértices pendientes en BFS |
| `seen` como `Set` | los vértices ya visitados, con vértices `0..n-1` puede usarse `boolean[]` |
| `Map` | `vértice -> colección de vecinos`, cuando los vértices no son enteros compactos |

### 17. Síntesis y alcance

`Map<K,V>` representa asociaciones `clave -> valor`, con claves únicas, y `put` sobre una clave existente actualiza y retorna el valor previo. Una tabla hash lo implementa guardando entradas en buckets y calculando el hash solo sobre la clave. `hashCode` reduce la región de búsqueda y `equals` confirma la clave. El contrato exige que claves iguales tengan el mismo `hashCode`, y las claves no deben modificarse mientras estén almacenadas.

`Set<T>` representa pertenencia y unicidad. Algunas implementaciones Java lo respaldan con un mapa cuyas claves son los elementos del conjunto; esa elección interna no define el ADT. El booleano de `add` informa si el conjunto cambió. `HashSet` aprovecha hashing y `TreeSet` aprovecha un árbol balanceado, con distinta noción de igualdad y con orden solo en el segundo. Ni `Map` ni `Set` implican orden, y con empates `mostFrequent` depende del orden de recorrido.

El costo es `O(1 + k)` por operación local, `O(1 + alpha)` esperado bajo hashing uniforme, `O(1)` con `alpha <= 1`, y `O(n)` en el peor caso. El conteo de frecuencias y la detección del primer duplicado cuestan `O(n)` esperado, frente a `O(n^2)` de una búsqueda directa repetida, bajo las hipótesis de costo constante para hashing y comparación. Construir elementos únicos ordenados con `TreeSet` cuesta `O(n log n)` en el peor caso.

```text
Map          clave -> valor
Set          elemento -> pertenencia
HashSet      Set + hashing
TreeSet      Set + orden
BinaryHeap   Priority Queue + mínimo eficiente

no existe una estructura universalmente mejor
la representación adecuada depende de las operaciones que queremos favorecer
```

Para esta semana no se requiere estudiar internamente `HashMap`, `LinkedHashMap`, `TreeMap` ni `TreeSet`. Los respaldos mencionados en la sección 10 son decisiones de implementación de Java que ayudan a relacionar `Map` y `Set`, no mecanismos que haya que reproducir. Tampoco se requieren árboles rojo-negro, `ConcurrentHashMap`, `WeakHashMap`, `EnumMap`, la jerarquía completa de `Collections`, `Streams`, `Collectors`, `compute`, `merge`, `putIfAbsent`, `open addressing`, `cuckoo hashing` ni `Robin Hood hashing`.
