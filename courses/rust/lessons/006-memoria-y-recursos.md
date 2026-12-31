---
schemaVersion: 1
id: d3881694-3719-4e27-b22c-592b47daa7b6
sequence: 6
course: rust
stepId: memoria-y-recursos
title: Memoria, alcance y liberación de recursos
publishedAt: 2026-12-31T10:25:53.355Z
generationDate: 2026-12-31
summary: Esta lección describe cómo Rust gestiona la duración de los valores en
  la pila y en la memoria dinámica, explica el proceso de limpieza al salir del
  alcance y muestra, mediante ejemplos autocontenidos, cómo anticipar la llamada
  a `Drop` para liberar recursos de forma determinista.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v7
  contextHash: ed2ccce32ba1162e823dbcb85ae8c1e1d6c036bbbd0b41245859e775ddc63cba
---

## Contexto y fundamentos

En los lenguajes tradicionales que permiten la gestión manual de memoria, el programador debe equilibrar explícitamente cada asignación con una liberación correspondiente. El olvido de una `free` o la liberación doble conduce a fugas de memoria o a corrupción del heap, problemas que se manifiestan en fallos de tiempo de ejecución y vulnerabilidades de seguridad. Por el contrario, los lenguajes con recolector de basura (GC) delegan la liberación a un proceso en segundo plano; aunque simplifica la escritura de código, introduce pausas indeterministas y costes de tiempo y espacio que pueden ser inaceptables en sistemas embebidos o en entornos de alta concurrencia.

Rust propone un modelo intermedio: la **propiedad** (`ownership`) garantiza que cada valor tiene un único propietario y que la vida del valor está vinculada al alcance léxico del propietario. Cuando el propietario sale del alcance, el compilador inserta automáticamente una llamada a `Drop`, el cual libera de forma segura los recursos asociados. Este enfoque elimina la necesidad de un GC, mantiene una complejidad de tiempo constante y permite a los programadores razonar sobre los costes de gestión de memoria con precisión.

El objetivo de la lección es relacionar la duración de un valor con la gestión del recurso que posee. Se abordará la distinción entre datos almacenados en la **pila** (stack) y en la **memoria dinámica** (heap) mediante dos ejemplos concretos: un entero escalar y una cadena `String`. Además, se explicará cómo anticipar la ejecución de `Drop` cuando el recurso es costoso o necesita una ordenación explícita de liberación. Todos los ejemplos utilizan únicamente la biblioteca estándar y están diseñados para compilar con Rust 2024.

---

## Desarrollo

### Pila versus heap en Rust

En Rust, los tipos con tamaño conocido en tiempo de compilación (por ejemplo, `i32`, `bool`, `char`) se almacenan directamente en la pila. La pila es una región de memoria contigua gestionada mediante un puntero de pila que avanza y retrocede en O(1) al entrar y salir de bloques. Por su naturaleza, los valores en la pila se destruyen de forma automática cuando su bloque léxico finaliza.

```rust
fn main() {
    let contador: i32 = 42; // 4 bytes en la pila
    println!("contador = {}", contador);
} // `contador` sale del alcance y su espacio se marca como libre
```

En este fragmento, `contador` ocupa 4 bytes en la pila. No hay lógica de liberación explícita porque el tipo primitivo no posee recursos externos.

Los tipos que pueden variar de tamaño en tiempo de ejecución, como `String`, `Vec<T>` o estructuras que contengan punteros, almacenan su **cuerpo** (metadata) en la pila y el **contenido** real en el heap. La pila contiene, por ejemplo, la longitud, la capacidad y un puntero al bloque de datos del heap.

```rust
fn main() {
    let saludo = String::from("Hola Rust"); // cuerpo en pila, datos "Hola Rust" en heap
    println!("{} (len={})", saludo, saludo.len());
} // al final, `saludo` se destruye y su `Drop` libera el heap
```

### El rol de `Drop`

El trait `std::ops::Drop` define una única función `fn drop(&mut self)`. Cuando el compilador detecta que un valor está a punto de salir del alcance, genera una llamada implícita a `drop`. Para los tipos de la biblioteca estándar, la implementación libera los recursos asociados (por ejemplo, el bloque del heap para `String`).

```rust
use std::ops::Drop;

struct RecursoPesado {
    nombre: String,
}

impl Drop for RecursoPesado {
    fn drop(&mut self) {
        println!("Liberando recurso: {}", self.nombre);
    }
}

fn main() {
    let r = RecursoPesado { nombre: String::from("audio.wav") };
    println!("Recurso creado");
    // `r` será destruido al final del bloque
}
```

Al ejecutar, la salida será:
```
Recurso creado
Liberando recurso: audio.wav
```
Esto muestra que la llamada a `drop` ocurre **después** de que el último uso de `r` se haya completado, garantizando que cualquier operación posterior no acceda a recursos ya liberados.

### Anticipar la liberación con `std::mem::drop`

En algunos casos es deseable liberar un recurso antes de que termine el bloque léxico, por ejemplo, cuando se abre un archivo y se necesita cerrarlo para que otro proceso lo acceda. Rust permite invocar explícitamente `std::mem::drop` para forzar la llamada a `Drop`.

```rust
use std::fs::File;
use std::io::{self, Write};

fn escribir_temporal() -> io::Result<()> {
    let mut archivo = File::create("temp.txt")?; // archivo abierto, recurso del OS
    writeln!(archivo, "datos temporales")?;
    // Liberamos el archivo antes de continuar
    std::mem::drop(archivo);
    // En este punto el descriptor está cerrado y podemos volver a crear el mismo archivo
    let mut archivo2 = File::create("temp.txt")?;
    writeln!(archivo2, "nuevo contenido")?;
    Ok(())
}
```

Sin la llamada a `drop`, `archivo2` fallaría con `ErrorKind::AlreadyExists` en algunos sistemas porque el descriptor todavía estaría activo. La anticipación de la liberación, por tanto, es un mecanismo de control de recursos explícito que no depende de un recolector.

### Caso rechazado por el compilador: doble `drop`

Rust prohíbe la **doble liberación** porque violaría la garantía de seguridad de memoria. Considere el siguiente intento:

```rust
fn main() {
    let s = String::from("duplicado");
    let ptr = s.as_ptr(); // obtención de puntero crudo
    unsafe { std::ptr::drop_in_place(&mut s as *mut String) }; // liberación manual
    // `s` sigue estando en scope y el compilador intentará liberar de nuevo al salir
}
```

El compilador genera el error *“use of moved value: `s`”* porque la llamada a `drop_in_place` mueve la lógica de destrucción y deja a `s` en un estado **invalidado**. El compilador verifica que no haya una segunda llamada implícita a `Drop`, cumpliendo la **propiedad de unicidad de propietario**. Este ejemplo ilustra la garantía del lenguaje de que no se pueden liberar recursos dos veces, independientemente de la intención del programador.

### Relación con el catálogo de música ficticio

Imaginemos una estructura que representa una canción cargada en memoria:

```rust
struct Cancion {
    titulo: String,
    duracion_seg: u32,
}

impl Drop for Cancion {
    fn drop(&mut self) {
        println!("Liberando canción: {}", self.titulo);
    }
}

fn cargar_catalogo() {
    let pista1 = Cancion { titulo: String::from("Sinfonía No.5"), duracion_seg: 330 };
    let pista2 = Cancion { titulo: String::from("Jazz Fusion"), duracion_seg: 210 };
    println!("Catalogo cargado: {} y {}", pista1.titulo, pista2.titulo);
    // Liberamos anticipadamente la primera pista porque ya no se necesita
    std::mem::drop(pista1);
    println!("Primera pista liberada, permanecen {}", pista2.titulo);
} // `pista2` se libera al final del bloque
```

La salida muestra claramente cuándo cada recurso se libera, facilitando el razonamiento sobre la vida de los objetos en una aplicación real de gestión de audio.

### Costes asociados

* **Pila**: inserción y extracción O(1), sin fragmentación. El coste es la gestión de un puntero simple.
* **Heap**: asignación mediante el asignador global (`alloc::alloc::alloc`) con complejidad amortizada O(1) pero con sobrecarga de metadatos (capacidad, alineación) y posibles fragmentaciones. La liberación ocurre cuando `Drop` llama a `dealloc`, cuyo coste depende del algoritmo del asignador (por ejemplo, jemalloc o el asignador de la plataforma).
* **`Drop` explícito**: la llamada a `std::mem::drop` es una operación sin coste de tiempo perceptible; el trabajo real recae en la implementación de `drop` del tipo. En recursos costosos (p.ej., cierre de sockets, sincronización de archivos), el coste está en la lógica del `drop` y no en la propia llamada.

---

## Cierre

La gestión de memoria en Rust se basa en la propiedad y en la determinación estática del alcance de cada valor. Los datos escalar se almacenan en la pila y se liberan sin intervención adicional, mientras que los tipos dinámicos, como `String`, combinan un cuerpo en pila con contenido en el heap y dependen del trait `Drop` para la liberación. Anticipar la ejecución de `Drop` mediante `std::mem::drop` permite controlar explícitamente el momento de liberación de recursos costosos, evitando bloqueos o conflictos con el sistema operativo. El modelo garantiza la ausencia de dobles liberaciones y fugas, proporcionando una base segura y predecible para aplicaciones como el catálogo de música ficticio. Estas garantías son inherentes al lenguaje y no dependen de bibliotecas externas ni de decisiones de implementación, lo que constituye la principal ventaja de Rust frente a enfoques de GC o gestión manual tradicional.
