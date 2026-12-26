---
schemaVersion: 1
steps:
  - id: por-que-rust
    unitId: fundamentos
    topicId: por-que-rust
    title: "Por qué Rust despierta tanto interés"
    objective: "Explicar la combinación de control de recursos, seguridad de memoria y herramientas que motiva la adopción de Rust."
    brief: "Abrir con la evidencia de interés y un caso documentado de adopción. Distinguir las métricas de la encuesta de Stack Overflow de la penetración de mercado. Desarrollar el contraste entre un String que se mueve y una referencia que se presta. Fuentes: https://survey.stackoverflow.co/2026/technology/data, https://blog.rust-lang.org/2026/03/02/2025-State-Of-Rust-Survey-results/ y https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html."
  - id: cargo-y-ediciones
    unitId: fundamentos
    topicId: cargo-y-ediciones
    title: "Cargo, el compilador y las ediciones"
    objective: "Distinguir paquete, crate, binario, biblioteca y edición."
    brief: "Presentar un paquete mínimo ya resuelto con Cargo.toml y src/main.rs. Explicar qué hace Cargo con el compilador y qué registra Cargo.lock en una aplicación. Distinguir la edición 2024 de la versión del compilador. Fuentes: https://doc.rust-lang.org/cargo/ y https://doc.rust-lang.org/edition-guide/rust-2024/index.html."
  - id: tipos-expresiones-y-bloques
    unitId: fundamentos
    topicId: tipos-expresiones-y-bloques
    title: "Tipos, variables y expresiones"
    objective: "Explicar inferencia de tipos, mutabilidad y el valor de un bloque."
    brief: "Desarrollar una función que devuelve un cálculo por ramas. Mostrar cómo el punto y coma cambia el valor de un bloque y por qué ambas ramas de una expresión if deben tener tipos coherentes."
  - id: funciones-y-alcance
    unitId: fundamentos
    topicId: funciones-y-alcance
    title: "Funciones, alcance y control de flujo"
    objective: "Relacionar parámetros, retorno y alcance léxico con la estructura del flujo."
    brief: "Analizar una función completa con una salida temprana y un bucle que calcula un resumen de datos. Explicar los tipos de entrada y salida y el alcance de sus variables."
  - id: modulos-y-visibilidad
    unitId: fundamentos
    topicId: modulos-y-visibilidad
    title: "Módulos, visibilidad y organización del código"
    objective: "Explicar cómo Rust delimita las responsabilidades dentro de un crate."
    brief: "Desarrollar la estructura de una aplicación con una biblioteca y un binario pequeño. Distinguir mod, use y pub mediante un ejemplo con una interfaz pública y detalles internos."
  - id: memoria-y-recursos
    unitId: memoria
    topicId: memoria-y-recursos
    title: "Memoria, alcance y liberación de recursos"
    objective: "Relacionar la duración de un valor con la gestión del recurso que posee."
    brief: "Describir pila y memoria dinámica mediante un String y un valor escalar, distinguiendo el modelo de su implementación. Explicar la limpieza al salir del alcance y anticipar Drop con un recurso sencillo."
  - id: mover-copiar-y-clonar
    unitId: memoria
    topicId: mover-copiar-y-clonar
    title: "Ownership, movimiento, copia y clonación"
    objective: "Distinguir transferir propiedad, copiar un valor Copy y clonar de forma explícita."
    brief: "Seguir un String y un entero al asignarlos y pasarlos a una función. Explicar qué encierra el costo de Clone según el tipo, sin equiparar una copia superficial con duplicar un recurso."
  - id: referencias-compartidas-y-mutables
    unitId: memoria
    topicId: referencias-compartidas-y-mutables
    title: "Borrowing y exclusividad de la mutación"
    objective: "Explicar la diferencia entre una referencia compartida y una referencia mutable."
    brief: "Mostrar sobre un vector qué accesos pueden convivir. Desarrollar un caso rechazado de referencias con usos superpuestos y una versión válida con alcances separados."
  - id: slices-y-utf8
    unitId: memoria
    topicId: slices-y-utf8
    title: "Slices, texto UTF-8 y límites válidos"
    objective: "Distinguir String, &str y slices de una secuencia de elementos."
    brief: "Desarrollar un caso de lectura de una porción de texto. Explicar longitud en bytes, puntos de código y límites válidos de UTF-8. Fuente: https://doc.rust-lang.org/book/ch08-02-strings.html."
  - id: lifetimes
    unitId: memoria
    topicId: lifetimes
    title: "Lifetimes y relaciones entre referencias"
    objective: "Interpretar una anotación de duración como una relación entre referencias."
    brief: "Explicar la firma de una función que devuelve una de dos referencias y el significado de 'a. Distinguir una anotación del tiempo de vida real de los datos y presentar un caso sencillo de elisión."
  - id: propiedad-en-diseno-de-api
    unitId: memoria
    topicId: propiedad-en-diseno-de-api
    title: "Diseñar una API con valores y referencias"
    objective: "Justificar cuándo una función recibe datos propios, compartidos o prestados con mutabilidad exclusiva."
    brief: "Comparar tres firmas que leen, modifican o almacenan una pequeña entrada de catálogo. Explicar cómo cambia el trabajo y la responsabilidad del llamador en cada operación."
  - id: structs-e-invariantes
    unitId: tipos
    topicId: structs-e-invariantes
    title: "Estructuras, métodos e invariantes"
    objective: "Modelar un concepto del dominio con un struct y un constructor."
    brief: "Desarrollar un identificador o registro validado. Explicar impl, self, métodos asociados y qué invariantes quedan protegidas por la visibilidad de los campos."
  - id: enums-y-patrones
    unitId: tipos
    topicId: enums-y-patrones
    title: "Enums, match y patrones exhaustivos"
    objective: "Representar alternativas que contienen datos distintos."
    brief: "Modelar tres estados de carga de un catálogo. Desarrollar cómo match extrae los datos y cómo la exhaustividad obliga a considerar cada variante al cambiar el modelo."
  - id: option-y-result
    unitId: tipos
    topicId: option-y-result
    title: "Option, Result y estados explícitos"
    objective: "Distinguir ausencia esperable de fallo durante una operación."
    brief: "Desarrollar una búsqueda con Option y una lectura con Result. Explicar cómo las variantes hacen visible lo que el código consumidor debe manejar."
  - id: errores-y-propagacion
    unitId: tipos
    topicId: errores-y-propagacion
    title: "Errores recuperables, propagación y pánico"
    objective: "Distinguir propagar un fallo, enriquecer su contexto y abortar una operación por un error de programación."
    brief: "Explicar el operador ? con Result en una función que lee y valida un registro. Mostrar por qué el mensaje al usuario y el error interno cumplen funciones distintas."
  - id: genericos-y-traits
    unitId: tipos
    topicId: genericos-y-traits
    title: "Genéricos, traits y restricciones"
    objective: "Usar genéricos para expresar una operación común a varios tipos."
    brief: "Presentar una función con un límite de trait. Explicar qué operaciones garantiza ese contrato y cómo se relaciona con una interfaz en otros lenguajes."
  - id: despacho-estatico-y-dinamico
    unitId: tipos
    topicId: despacho-estatico-y-dinamico
    title: "Despacho estático y dinámico"
    objective: "Distinguir decidir la implementación al compilar y decidirla durante la ejecución."
    brief: "Comparar una función genérica con el uso de un objeto trait en un caso acotado. Introducir monomorfización, costo de despacho y cuándo es útil cada diseño."
  - id: vectores-y-mapas
    unitId: datos
    topicId: vectores-y-mapas
    title: "Vectores y mapas hash"
    objective: "Relacionar cada colección con el patrón de acceso que favorece."
    brief: "Resolver un caso de catálogo que requiere mantener orden y buscar por identificador. Explicar asignaciones, propiedad de las entradas y costos relevantes sin prometer tiempos empíricos."
  - id: iteradores-y-closures
    unitId: datos
    topicId: iteradores-y-closures
    title: "Iteradores, closures y evaluación diferida"
    objective: "Distinguir recorrer datos por referencia, con mutación o consumiendo la colección."
    brief: "Desarrollar una transformación con iter, filter, map y collect. Explicar qué captura la closure, qué se evalúa al consumir el iterador y dónde se asigna memoria."
  - id: archivos-y-procesamiento-incremental
    unitId: datos
    topicId: archivos-y-procesamiento-incremental
    title: "Archivos, lectura con búfer y procesamiento incremental"
    objective: "Relacionar el modo de lectura con el uso de memoria y el manejo de errores."
    brief: "Contrastar cargar un archivo entero con recorrerlo línea por línea. Exponer un lector resuelto de registros de texto y la información que conserva cuando una línea falla."
  - id: pruebas-de-software
    unitId: datos
    topicId: pruebas-de-software
    title: "Pruebas de software y contratos"
    objective: "Explicar qué aporta una prueba automatizada al verificar una propiedad del código."
    brief: "Analizar un ejemplo completo de prueba unitaria y otro de integración sobre el parser del catálogo. Interpretar lo que verifican y sus límites. Las pruebas son código comentado dentro del capítulo."
  - id: hilos-y-concurrencia
    unitId: concurrencia
    topicId: hilos-y-concurrencia
    title: "Hilos, concurrencia y paralelismo"
    objective: "Distinguir intercalar tareas de ejecutar trabajo simultáneamente."
    brief: "Desarrollar un cálculo parcial separado en hilos y reunir los resultados. Explicar move en una closure y el sentido de esperar con join."
  - id: canales-y-estado-compartido
    unitId: concurrencia
    topicId: canales-y-estado-compartido
    title: "Canales, estado compartido y carreras de datos"
    objective: "Explicar dos modelos para coordinar hilos y relacionarlos con propiedad y acceso."
    brief: "Comparar pasar resultados por un canal con acumularlos en estado protegido. Introducir Arc, Mutex, Send y Sync en contexto y distinguir una carrera de datos de un interbloqueo."
  - id: async-y-futures
    unitId: concurrencia
    topicId: async-y-futures
    title: "Async, await y el modelo de futuros"
    objective: "Separar la suspensión de una tarea de la creación de un hilo."
    brief: "Explicar el papel de Future, del ejecutor y de la notificación de disponibilidad. Usar un caso conceptual de lectura de varias fuentes y distinguir espera de E/S y trabajo intensivo de CPU."
  - id: unsafe-y-fronteras
    unitId: concurrencia
    topicId: unsafe-y-fronteras
    title: "Safe Rust y fronteras de confianza"
    objective: "Explicar el contrato que debe sostener una abstracción segura al depender de operaciones no comprobadas por el compilador."
    brief: "Describir las obligaciones de validez en una interfaz de bajo nivel y en un enlace con otro lenguaje. Usar un análisis conceptual de precondiciones, encapsulación y revisión de garantías."
  - id: rendimiento-y-medicion
    unitId: concurrencia
    topicId: rendimiento-y-medicion
    title: "Rendimiento, asignaciones y medición"
    objective: "Identificar qué medir para justificar una mejora o una elección de arquitectura."
    brief: "Comparar casos con clonado innecesario y datos prestados. Explicar por qué una medición requiere compilación optimizada, carga representativa y separar el costo de E/S del cálculo."
  - id: rust-en-produccion
    unitId: aplicaciones
    topicId: rust-en-produccion
    title: "Rust en sistemas, servicios y herramientas"
    objective: "Relacionar casos documentados con requisitos técnicos concretos."
    brief: "Analizar el caso de Android y compararlo con un escenario de servidor y uno de herramienta local. Distinguir estudios observacionales de resultados generalizables. Fuente del caso: https://security.googleblog.com/2022/12/memory-safe-languages-in-android-13.html."
  - id: motor-de-catalogo
    unitId: aplicaciones
    topicId: motor-de-catalogo
    title: "Caso integrado. Un motor de catálogo local"
    objective: "Conectar modelos de dominio, lectura, filtrado y errores en una arquitectura pequeña."
    brief: "Desarrollar un núcleo que importa registros y devuelve resultados de búsqueda. Usar un catálogo de listas de música ficticio, explicar decisiones de propiedad y separar la lógica del dominio de su interfaz."
  - id: rust-y-la-interfaz
    unitId: aplicaciones
    topicId: rust-y-la-interfaz
    title: "Rust detrás de una aplicación de escritorio"
    objective: "Distinguir la lógica nativa de los costos y responsabilidades de la interfaz."
    brief: "Analizar el filtro de un catálogo desde una interfaz que sigue respondiendo mientras se cargan datos. Distinguir tiempo de arranque, memoria del proceso completo y latencia de búsqueda, sin asumir que el lenguaje determina por sí solo el resultado."
  - id: cuando-elegir-rust
    unitId: aplicaciones
    topicId: cuando-elegir-rust
    title: "Cuándo compensa elegir Rust"
    objective: "Evaluar la elección del lenguaje según restricciones y capacidades del equipo."
    brief: "Cerrar con un análisis razonado de automatización breve, aplicación nativa y servicio exigente. Considerar dependencia de bibliotecas, costo de compilación, aprendizaje, interoperabilidad, uso de memoria y mantenimiento. Responder a la pregunta inicial con criterios concretos."
---

# Rust — Fundamentos y programación de sistemas

Curso universitario introductorio para personas que ya conocen programación. El recorrido explica qué problemas motivan el diseño de Rust, cómo se expresan sus garantías y en qué proyectos compensan sus costos.

## Por qué Rust y cómo se organiza un programa

- Por qué Rust despierta tanto interés
- Cargo, el compilador y las ediciones
- Tipos, variables y expresiones
- Funciones, alcance y control de flujo
- Módulos, visibilidad y organización del código

## Propiedad, referencias y memoria

- Memoria, alcance y liberación de recursos
- Ownership, movimiento, copia y clonación
- Borrowing y exclusividad de la mutación
- Slices, texto UTF-8 y límites válidos
- Lifetimes y relaciones entre referencias
- Diseñar una API con valores y referencias

## Modelado, errores y abstracciones

- Estructuras, métodos e invariantes
- Enums, match y patrones exhaustivos
- Option, Result y estados explícitos
- Errores recuperables, propagación y pánico
- Genéricos, traits y restricciones
- Despacho estático y dinámico

## Colecciones y procesamiento de datos

- Vectores y mapas hash
- Iteradores, closures y evaluación diferida
- Archivos, lectura con búfer y procesamiento incremental
- Pruebas de software y contratos

## Concurrencia y sistemas

- Hilos, concurrencia y paralelismo
- Canales, estado compartido y carreras de datos
- Async, await y el modelo de futuros
- Safe Rust y fronteras de confianza
- Rendimiento, asignaciones y medición

## Aplicaciones y criterio de elección

- Rust en sistemas, servicios y herramientas
- Caso integrado. Un motor de catálogo local
- Rust detrás de una aplicación de escritorio
- Cuándo compensa elegir Rust
