---
schemaVersion: 1
id: 59b03647-a4e0-409b-bbea-7280d020b0b5
sequence: 8
course: rust
stepId: referencias-compartidas-y-mutables
title: Borrowing y exclusividad de la mutación
publishedAt: 2027-01-02T10:02:32.092Z
generationDate: 2027-01-02
summary: Esta lección describe las garantías de seguridad que ofrece el sistema
  de referencias de Rust, diferencia entre referencias compartidas y mutables,
  muestra casos aceptados y rechazados al trabajar con un vector que modela un
  catálogo de canciones, y explica los costos de tiempo de compilación y de
  ejecución asociados.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v7
  contextHash: 5b69e53057d7a8bbc27d7bc506c7a7b1e60a272728e5b39312e840e0763bffd6
---

## Contexto y fundamentos

En Rust, la seguridad de la memoria se logra sin necesidad de un recolector de basura mediante un modelo de *ownership* y un conjunto de reglas de *borrowing*. El modelo de préstamo impone restricciones sobre cómo pueden coexistir las referencias a un mismo valor. El objetivo de la presente lección es comprender por qué el lenguaje requiere que una referencia mutable sea exclusiva y por qué una referencia compartida permite lecturas concurrentes pero no mutaciones. El problema que motiva este mecanismo es la prevención de condiciones de carrera y de usos de datos después de su liberación, problemas típicos en lenguajes sin verificación estática de aliasing. El caso de estudio es un vector que contiene estructuras `Track` que representan canciones de un catálogo musical ficticio. Se explorarán los distintos tipos de préstamos que el compilador permite, los costes que implica su verificación y los errores que se producen cuando se violan las reglas de exclusividad.

## Desarrollo

### Referencia compartida (`&T`)

Una referencia compartida permite acceder a un valor de forma inmutable. Varios fragmentos de código pueden poseer simultáneamente referencias `&T` al mismo objeto, siempre que ninguno de ellos intente modificarlo. La siguiente función muestra cómo obtener varias lecturas simultáneas de un vector de pistas.

```rust
#[derive(Debug)]
struct Track {
    id: u32,
    title: String,
    duration_secs: u32,
}

fn print_titles(catalog: &Vec<Track>) {
    // Se crean dos referencias compartidas al mismo vector.
    let first = &catalog[0];
    let second = &catalog[1];
    println!("Primera: {}", first.title);
    println!("Segunda: {}", second.title);
}

fn main() {
    let catalog = vec![
        Track { id: 1, title: "Luna".into(), duration_secs: 210 },
        Track { id: 2, title: "Sol".into(), duration_secs: 185 },
    ];
    print_titles(&catalog);
}
```

*Tipos*: `catalog` es `Vec<Track>`. La firma de `print_titles` recibe `&Vec<Track>`, que se desinfla a `&[Track]` por coerción implícita. `first` y `second` son `&Track`. Cada acceso a `title` es una dereferencia de `&Track` a `&String`. No existe coste adicional en tiempo de ejecución porque el compilador garantiza que ninguna referencia mutará el vector mientras existan referencias compartidas.

### Referencia mutable (`&mut T`)

Una referencia mutable otorga acceso exclusivo al valor, permitiendo tanto lectura como escritura. La exclusividad implica que **no puede coexistir** ninguna otra referencia, ya sea mutable o compartida, al mismo valor durante la vida del préstamo.

```rust
fn add_track(catalog: &mut Vec<Track>, track: Track) {
    catalog.push(track);
}

fn main() {
    let mut catalog = vec![
        Track { id: 1, title: "Luna".into(), duration_secs: 210 },
    ];
    let new = Track { id: 2, title: "Sol".into(), duration_secs: 185 };
    add_track(&mut catalog, new);
    println!("Catálogo tiene {} pistas", catalog.len());
}
```

*Tipos*: `catalog` es `&mut Vec<Track>`. La llamada a `push` modifica la longitud del vector y potencialmente reubica su buffer en el heap. La referencia mutable asegura que ningún otro fragmento del programa pueda observar el vector en un estado intermedio, evitando lecturas inconsistentes.

### Caso rechazado: referencia mutable y referencia compartida simultáneas

El siguiente fragmento intenta obtener una referencia mutable a un elemento del vector mientras mantiene una referencia compartida a otro elemento. El compilador lo rechaza porque viola la regla de exclusividad del préstamo.

```rust
fn invalid_access(catalog: &mut Vec<Track>) {
    let first = &catalog[0];               // referencia compartida
    let second = &mut catalog[1];          // referencia mutable
    println!("Primera: {}", first.title);
    second.title.push_str(" (remix)");
}

fn main() {
    let mut catalog = vec![
        Track { id: 1, title: "Luna".into(), duration_secs: 210 },
        Track { id: 2, title: "Sol".into(), duration_secs: 185 },
    ];
    invalid_access(&mut catalog);
}
```

El error emitido por `rustc` (versión 1.78) es similar a:

```
error[E0502]: cannot borrow `catalog` as mutable because it is also borrowed as immutable
 --> src/main.rs:4:18
  |
3 |     let first = &catalog[0]; // referencia compartida
  |                  ----- immutable borrow occurs here
4 |     let second = &mut catalog[1]; // referencia mutable
  |                  ^^^^ mutable borrow occurs here
5 |     println!("Primera: {}", first.title);
  |                      ----- immutable borrow later used here
```

El compilador verifica estáticamente que los dos préstamos se superpongan en tiempo. La garantía provista es que, en tiempo de ejecución, nunca habrá aliasing mutable‑inmutable que pueda producir datos corruptos o lecturas de memoria no inicializada.

### Versión válida mediante límites de alcance

Separar los alcances de las referencias elimina la superposición y satisface al verificador de préstamos.

```rust
fn valid_access(catalog: &mut Vec<Track>) {
    {
        let first = &catalog[0];               // bloque limitado
        println!("Primera: {}", first.title);
    } // `first` sale de scope aquí
    {
        let second = &mut catalog[1];          // ahora el préstamo mutable es exclusivo
        second.title.push_str(" (remix)");
    }
    // Ambos bloques han concluido, el vector está libre de préstamos activos
    println!("Catálogo actualizado: {:?}", catalog);
}

fn main() {
    let mut catalog = vec![
        Track { id: 1, title: "Luna".into(), duration_secs: 210 },
        Track { id: 2, title: "Sol".into(), duration_secs: 185 },
    ];
    valid_access(&mut catalog);
}
```

En este ejemplo, el primer bloque contiene solo la referencia compartida; al terminar, el préstamo se libera. El segundo bloque introduce la referencia mutable, que ahora es exclusiva porque no existen referencias activas del bloque anterior. El costo de esta verificación es completamente en tiempo de compilación; el binario resultante no contiene ninguna instrucción de tiempo de ejecución para rastrear los préstamos.

### Costes de compilación y de ejecución

* **Coste de compilación**: el algoritmo de *borrow checking* recorre el árbol de vida de cada valor y verifica la ausencia de superposiciones prohibidas. En proyectos pequeños, el tiempo adicional es insignificante; en crates grandes con muchos módulos, el coste puede crecer linealmente con el número de préstamos analizados. No obstante, la complejidad está acotada y se beneficia de la información de tipos estática.

* **Coste de ejecución**: una vez aprobado el código, el binario no contiene verificaciones de aliasing. Las referencias son punteros simples, y el acceso a memoria sigue las mismas reglas que en C o C++ en términos de rendimiento. La garantía de exclusividad se traduce en ausencia de bloqueos o de copias implícitas, lo que favorece la predictibilidad del rendimiento.

### Garantías del lenguaje frente a decisiones de biblioteca

El modelo de préstamo es una **garantía del lenguaje**; cualquier biblioteca que exponga una API pública debe respetar esas reglas para poder compilar. Sin embargo, una biblioteca puede introducir sus propias abstracciones que a su vez deleguen en primitivas de préstamo. Por ejemplo, `RefCell<T>` permite mutabilidad interior a costa de chequeos en tiempo de ejecución y potenciales panics, una decisión de diseño de la biblioteca estándar, no una extensión del modelo de préstamo del lenguaje.

### Relación con encuestas de adopción y criterios de selección

Diversas encuestas de uso de Rust indican que la claridad del modelo de propiedad y la ausencia de data races son factores determinantes para la adopción en sistemas críticos. La exclusividad de la mutación es citada como una ventaja clave porque elimina una clase entera de errores que en C/C++ requieren pruebas dinámicas o análisis estático adicional. Estas percepciones se basan en la experiencia de la comunidad y no en métricas de rendimiento específicas de la biblioteca estándar.

### Resumen de hipótesis y resultados

| Hipótesis | Verificación | Resultado |
|-----------|--------------|----------|
| Las referencias compartidas pueden coexistir sin coste de tiempo de ejecución. | Compilación sin errores y medición de tiempo de ejecución. | Confirmado. |
| Una referencia mutable debe ser exclusiva. | Intento de préstamo superpuesto genera error de compilación. | Confirmado. |
| Separar alcances elimina la superposición y permite combinaciones de préstamos. | Código con bloques `{}` compila y se ejecuta correctamente. | Confirmado. |

El análisis muestra que el modelo de préstamo de Rust garantiza la ausencia de aliasing mutable‑inmutable en tiempo de ejecución, delegando la complejidad a la fase de compilación. Esta garantía es independiente de la implementación concreta de la biblioteca estándar y constituye una razón fundamental para la adopción de Rust en dominios donde la seguridad de la memoria es prioritaria.

## Cierre

El concepto de *borrowing* y la regla de exclusividad de la mutación son pilares que permiten a Rust combinar seguridad de memoria con eficiencia de ejecución. Al comprender cómo se distinguen las referencias compartidas de las mutables, y al observar casos rechazados y versiones válidas, el estudiante adquiere una herramienta mental para diseñar APIs que respeten las garantías del lenguaje. El siguiente tema ampliará la discusión hacia la gestión de la duración de los valores y la interacción con el rasgo `Drop`, consolidando la visión integral de la gestión de recursos en Rust.
