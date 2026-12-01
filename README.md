### CC-232: Estructuras de Datos en Java

Repositorio para el curso **CC-232: Algoritmos y Estructuras de Datos**.

El material utiliza Java sin Maven, Gradle ni dependencias externas. Cada archivo es autocontenido y concentra el estudio en la representación, los invariantes, las operaciones esenciales, las trazas y la complejidad.

#### Propósito

El repositorio proporciona lecturas, ejemplos, ejercicios y esqueletos de implementación para las sesiones del curso. Durante el laboratorio, el estudiante utiliza la computadora para leer, completar, compilar y probar el código.

Los controles, las prácticas calificadas y el examen parcial se desarrollan individualmente en hoja y papel. Se busca comprobar que el estudiante comprende la lógica de los algoritmos, puede seguir una traza, identifica invariantes y completa fragmentos esenciales sin depender del compilador ni de herramientas de inteligencia artificial.

La participación académica también se puntúa. En determinadas prácticas se solicitarán videos de explicación de las soluciones. El examen final se desarrolla mediante un proyecto integrador con exposición y sustentación técnica individual.

#### Convenciones del código

- Se recomienda Java 21 o posterior. La compatibilidad mínima del código se valida con Java 17.
- Cada archivo Java contiene una clase pública autocontenida.
- Los comentarios y las cadenas de texto están escritos en español.
- Las firmas de las funciones y los métodos están escritas en inglés.
- Los identificadores técnicos de Java se conservan en inglés.
- Los métodos marcados con `TODO(alumno)` deben completarse como parte del aprendizaje.
- Los ejemplos de `main()` son públicos.
- Las soluciones completas del docente son privadas.

#### Compilación y ejecución

Ejemplo para compilar y ejecutar el programa de BFS desde la raíz del repositorio:

```bash
javac semana11_grafos_bfs/Semana11_GrafoBFS1.java
java -cp semana11_grafos_bfs Semana11_GrafoBFS1
```

Los archivos que contienen métodos pendientes pueden compilar, pero requieren completar sus `TODO(alumno)` para obtener el comportamiento esperado.

#### Validación del repositorio

Todos los archivos Java pueden validarse de forma independiente desde Git Bash:

```bash
./scripts/validar_java.sh
```

La validación utiliza `javac --release 17`, compila cada archivo en un directorio temporal y no deja archivos `.class` dentro del repositorio.

Los detalles de la validación, el alcance de las comprobaciones y los diagnósticos esperados del IDE se encuentran en [VALIDACION.md](VALIDACION.md). Compilar correctamente no equivale a demostrar la correctitud de un algoritmo.

#### Contenidos y calendario de referencia 2026-2

| Semana | Fechas | Tema | Evaluación |
|---:|---|---|---|
| 1 | 31 de agosto y 4 de septiembre | ADT, complejidad y arreglos dinámicos | Sin evaluación programada |
| 2 | 7 y 11 de septiembre | Listas enlazadas | Control 1 |
| 3 | 14 y 18 de septiembre | Pilas, colas y deques | Práctica 1 |
| 4 | 21 y 25 de septiembre | BST, búsqueda, inserción y recorridos | Control 2 |
| 5 | 28 de septiembre y 2 de octubre | BST, eliminación y casos borde | Práctica 2 |
| 6 | 5 y 9 de octubre | AVL, balance y rotaciones | Sin evaluación programada |
| 7 | 12 y 16 de octubre | Heap y cola de prioridad | Sin evaluación programada |
| Parcial | 19 al 24 de octubre | Contenidos de las semanas 1 a 7 | Examen parcial |
| 8 | 26 y 30 de octubre | Hashing con encadenamiento | Sin evaluación programada |
| 9 | 2 y 6 de noviembre | Factor de carga y rehashing | Práctica 3 |
| 10 | 9 y 13 de noviembre | Map y Set | Control 2 |
| 11 | 16 y 20 de noviembre | Grafos, representación y BFS | Práctica 4 |
| 12 | 23 y 27 de noviembre | Grafos, DFS y componentes conexas | Sin evaluación programada |
| 13 | 30 de noviembre y 4 de diciembre | Selección e integración de estructuras | Práctica 5, según confirmación del docente |
| 14 | 7 y 11 de diciembre | Repaso integrador | Sin evaluación adicional programada |
| Final | 16 y 18 de diciembre | Entrega y sustentación del proyecto integrador | Examen final |

El calendario registra la programación de referencia. Las fechas y evaluaciones efectivas se confirman mediante los canales oficiales del curso. La numeración de los controles se conserva conforme al calendario original.

##### Cierre de contenidos y materiales complementarios

El desarrollo presencial de contenidos nuevos concluye con el bloque de grafos de la semana 12. Los materiales de [selección e integración de la semana 13](semana13_integracion/) y de [repaso de la semana 14](semana14_repaso/) permanecen disponibles para el estudio autónomo y la preparación de cursos posteriores.

No se incorporan nuevas actividades obligatorias de laboratorio para esas dos semanas. La integración de las estructuras estudiadas se trabaja mediante el proyecto final, cuyo reglamento exige acreditar las 13 unidades académicas, incluida la selección e integración de estructuras, con el alcance correspondiente al número de integrantes.

#### Controles, prácticas calificadas y examen parcial

Los controles, las prácticas calificadas y el examen parcial son individuales, presenciales y se resuelven en hoja y papel.

| Componente | Puntaje | Evidencia principal |
|---|---:|---|
| Control | 8 | Trazas, diagramas, fragmentos de Java, invariantes y complejidad |
| Práctica Calificada | 12 | Representación, operaciones centrales, casos borde y análisis |
| Nota de cada PC | 20 | Suma del control y la práctica correspondiente |

El laboratorio se desarrolla en computadora y sirve para implementar, compilar y practicar. Durante la resolución presencial de los controles, las prácticas calificadas y el examen parcial no se utilizan computadoras, teléfonos, Internet ni asistentes de inteligencia artificial.

Las preguntas de código se formulan en Java. Los errores menores de sintaxis se valoran de manera proporcional cuando la lógica y el invariante son correctos.

#### Participación académica

La participación activa durante las sesiones del curso se puntúa de acuerdo con los criterios comunicados por el docente. Se valora la calidad del razonamiento y la comprensión de los conceptos, especialmente al:

- Formular preguntas pertinentes y resolver problemas.
- Explicar trazas, representaciones y operaciones.
- Justificar invariantes, correctitud y complejidad.
- Identificar errores y proponer alternativas de solución.
- Argumentar decisiones de diseño y comparar estructuras de datos.

La participación no se reduce a la asistencia ni al número de intervenciones. Los puntajes, las oportunidades de participación y su aplicación a la evaluación se comunicarán oportunamente conforme a las reglas del curso.

#### Videos de solución de evaluaciones

En determinadas prácticas calificadas se solicitará un video en el que el estudiante explique individualmente la solución de los problemas de la evaluación. Esta actividad complementa la evaluación escrita y permite revisar el razonamiento seguido, identificar dificultades y consolidar el aprendizaje.

Según la consigna, el estudiante deberá explicar con sus propias palabras:

- El problema y la estructura de datos seleccionada.
- La lógica del algoritmo y sus invariantes.
- Una traza, casos borde o pruebas relevantes.
- La complejidad temporal y espacial.
- Los errores identificados y la justificación de sus correcciones, cuando corresponda.

Explicar una solución obliga a organizar las ideas, hacer explícitas las decisiones y justificar por qué funciona el algoritmo. También permite desarrollar habilidades de comunicación técnica necesarias para la sustentación de proyectos y el ejercicio profesional. No basta leer código o mostrar una respuesta correcta.

Los videos constituyen evidencia complementaria de aprendizaje individual, pero no son por sí solos una prueba concluyente de autoría. Los ejercicios solicitados, los criterios de calificación, la duración, los plazos y las condiciones de entrega se comunicarán en cada práctica.

#### Examen final: proyecto integrador

El examen final del ciclo 2026-2 consiste en el desarrollo de un proyecto integrador de Algoritmos y Estructuras de Datos en Java, acompañado de un video de demostración y una exposición con sustentación técnica presencial al finalizar el curso.

El proyecto evalúa la selección y coordinación de estructuras de datos, la formulación de contratos e invariantes, la correctitud, el análisis de complejidad, la experimentación reproducible y la investigación de una extensión avanzada según el enunciado asignado. Se exige acreditar las 13 unidades académicas conforme al reglamento y al alcance de cada proyecto.

Cada estudiante debe demostrar su contribución técnica individual, incluso cuando trabaje en un equipo de dos o tres integrantes.

##### Calificación del examen final

| Componente | Puntaje |
|---|---:|
| Trabajo: correctitud, integración, aporte individual, pruebas y reproducibilidad | 4 |
| Video: demostración integrada, explicación del aporte individual y decisión algorítmica | 4 |
| Sustentación técnica individual | 12 |
| **Total** | **20** |

##### Entrega y sustentación

- Entrega individual en Moodle: miércoles 16 de diciembre de 2026, hasta las 23:59 (hora de Lima).
- Sustentación presencial: viernes 18 de diciembre de 2026, desde las 08:00, según los turnos comunicados por el docente.
- Duración: 15 minutos evaluables por estudiante.
- Cada integrante mantiene un repositorio personal privado con acceso de lectura para el docente. Los equipos de dos o tres integrantes mantienen además un repositorio integrado. En proyectos individuales basta un repositorio.
- Cada estudiante registra en Moodle los enlaces, las versiones identificadas por SHA y los entregables exigidos en la guía de entrega.

Durante la sustentación se podrán solicitar trazas nuevas, justificación de contratos e invariantes, análisis de complejidad, interpretación de resultados, ejecución de pruebas, modificaciones de código y explicaciones de módulos diferentes del proyecto. Se permiten herramientas locales y apoyos de accesibilidad autorizados; no se permite Internet, inteligencia artificial ni ayuda de otros integrantes.

El reglamento, la guía de entrega y el enunciado del proyecto establecen la rúbrica, los requisitos completos, las restricciones de implementación y las condiciones de uso de inteligencia artificial. Estos documentos prevalecen sobre el presente resumen.

#### Bloque de grafos basado en Morin

Las semanas 11 y 12 adaptan las ideas de `Graph`, `AdjacencyLists`, `AdjacencyMatrix` y los recorridos de `Algorithms.java`, de Pat Morin.

El bloque incluye:

- Vértices identificados con valores de `0` a `n - 1`.
- Listas y matrices de adyacencia.
- Consulta de aristas y grado de salida.
- BFS con una cola y marcado al encolar.
- DFS con estados blanco, gris y negro.
- Componentes conexas mediante recorridos repetidos.

Las adaptaciones eliminan `package ods`, las fábricas, los iteradores no esenciales y las dependencias entre archivos. El resultado son programas independientes y apropiados para una sesión de laboratorio.

#### Material adicional

La carpeta `adicionales/` contiene demostraciones breves que no forman parte de las evaluaciones obligatorias.

La carpeta `adicionales_avanzados/` conserva Fenwick Tree, Segment Tree, Lazy Propagation, Sparse Table, Suffix Array, B-Tree y algoritmos de texto. Estos temas se reservan para cursos posteriores o para ampliación voluntaria.

#### Bibliografía

**Texto principal:**

- Pat Morin, [*Open Data Structures* (edición Java)](https://opendatastructures.org/ods-java/).

**Referencias complementarias:**

- Mark Allen Weiss, *Data Structures and Algorithm Analysis in Java*.
- Robert Sedgewick y Kevin Wayne, *Algorithms*.
- Michael T. Goodrich, Roberto Tamassia y Michael H. Goldwasser, *Data Structures and Algorithms in Java*.
