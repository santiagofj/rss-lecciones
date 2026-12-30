---
schemaVersion: 1
id: 3aa494a7-5fd4-4325-b9a2-8a9e28e6e6ea
sequence: 5
course: rust
stepId: modulos-y-visibilidad
title: Módulos, visibilidad y organización del código en Rust
publishedAt: 2026-12-30T10:27:47.698Z
generationDate: 2026-12-30
summary: Esta lección describe cómo Rust delimita responsabilidades dentro de un
  crate mediante módulos, la palabra clave pub y la declaración use. Se presenta
  una aplicación ficticia de catálogo musical compuesta por una biblioteca y un
  binario, se analizan los costes de compilación asociados a la verificación de
  privacidad y se muestra un caso rechazado por el compilador para ilustrar la
  garantía de encapsulación.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v7
  contextHash: 90630e09339f99987b21e3866077ce750f60f9cbc84b7f57e6abfd4f13c487be
---

## Contexto y fundamentos

En proyectos de software de tamaño no trivial, la proliferación de nombres y la necesidad de separar la lógica interna de la interfaz pública generan conflictos y dificultan el mantenimiento. En lenguajes sin un mecanismo explícito de organización, los símbolos se exportan implícitamente o se confían en convenciones de nombres, lo que aumenta el riesgo de acoplamiento accidental. Rust responde a este problema con un sistema de módulos jerárquico que mapea directamente a la estructura de directorios y que permite declarar de forma explícita qué elementos son visibles fuera del módulo mediante la palabra clave **pub**. La visibilidad se verifica en tiempo de compilación, lo que evita que código externo invoque accidentalmente una función interna o que una biblioteca exponga más de lo deseado. El objetivo de la lección es explicar cómo, mediante **mod**, **pub** y **use**, un crate puede organizar sus componentes, limitar la superficie de su API y mantener una separación clara entre la lógica de dominio y los detalles de implementación. El ejemplo se basa en un catálogo musical ficticio que contiene pistas y álbumes; la biblioteca ofrece una API pública para gestionar el catálogo, mientras que los módulos internos encapsulan la representación de los datos y las funciones auxiliares.

## Desarrollo

### Estructura del proyecto
Se parte de un paquete Cargo llamado **music_manager** que contiene dos crates:
- **music_lib** (tipo `lib`) que implementa la lógica del catálogo.
- **music_app** (tipo `bin`) que consume la biblioteca y ofrece una pequeña interfaz de línea de comandos.
La disposición de archivos es la siguiente:
```
music_manager/
├─ Cargo.toml                # paquete raíz
├─ music_lib/
│  ├─ Cargo.toml            # crate biblioteca
│  └─ src/
│     ├─ lib.rs             # raíz de la biblioteca
│     ├─ catalog.rs         # módulo público `catalog`
│     ├─ track.rs           # módulo público `track`
│     └─ utils.rs           # módulo privado `utils`
└─ music_app/
   ├─ Cargo.toml            # crate binario
   └─ src/
      └─ main.rs            # punto de entrada del ejecutable
```
El archivo `Cargo.toml` del paquete raíz declara los miembros del workspace:
```toml
[workspace]
members = ["music_lib", "music_app"]
```
Esta organización permite que Cargo compile ambos crates de forma independiente y que el binario enlace contra la biblioteca mediante la ruta de paquete.

### Declaración de módulos y visibilidad
En `music_lib/src/lib.rs` se declara la jerarquía de módulos y se reexporta la API pública:
```rust
// music_lib/src/lib.rs
mod catalog;          // módulo público implícitamente privado fuera de lib.rs
mod track;            // idem
mod utils;            // módulo privado, no se reexporta

pub use catalog::Catalog; // reexporta el tipo `Catalog` como parte de la API pública
pub use track::Track;     // reexporta el tipo `Track`
```
Los módulos `catalog.rs` y `track.rs` se marcan como **pub** únicamente a través de la reexportación explícita; dentro del archivo `lib.rs` permanecen privados, lo que significa que código externo no puede referenciar `music_lib::catalog` directamente, pero sí `music_lib::Catalog`.

#### catalog.rs
```rust
// music_lib/src/catalog.rs
use crate::track::Track; // `use` interno para acceder al tipo público `Track`

/// Representa un catálogo de pistas musicales.
pub struct Catalog {
    tracks: Vec<Track>, // campo privado, no accesible fuera del módulo
}

impl Catalog {
    /// Crea un catálogo vacío.
    pub fn new() -> Self {
        Catalog { tracks: Vec::new() }
    }

    /// Añade una pista al catálogo.
    pub fn add_track(&mut self, track: Track) {
        self.tracks.push(track);
    }

    /// Devuelve la cantidad de pistas almacenadas.
    pub fn len(&self) -> usize {
        self.tracks.len()
    }

    // Función interna que no forma parte de la API pública.
    fn total_duration(&self) -> u32 {
        self.tracks.iter().map(|t| t.duration_secs).sum()
    }
}
```
Observaciones:
- `Catalog` y sus métodos `new`, `add_track` y `len` son **pub**, por lo que cualquier crate que importe `music_lib::Catalog` puede utilizarlos.
- El campo `tracks` es privado; el compilador impide el acceso directo fuera del módulo, garantizando la invariancia interna.
- `total_duration` es privado (`fn` sin `pub`). El compilador rechaza cualquier intento de llamarla desde fuera del módulo, demostrando la propiedad de encapsulación.

#### track.rs
```rust
// music_lib/src/track.rs
/// Representa una pista individual.
#[derive(Debug, Clone)]
pub struct Track {
    pub title: String,      // campo público, accesible directamente
    pub artist: String,     // campo público
    pub duration_secs: u32, // duración en segundos, campo público
}

impl Track {
    /// Crea una nueva pista.
    pub fn new<T: Into<String>>(title: T, artist: T, duration_secs: u32) -> Self {
        Track {
            title: title.into(),
            artist: artist.into(),
            duration_secs,
        }
    }
}
```
En este módulo se opta por hacer públicos los campos de `Track`. Esta decisión implica un coste de mantenimiento porque cualquier cambio estructural afecta a los usuarios de la biblioteca. Alternativamente, los campos podrían ser privados y exponerse mediante getters, lo que aumentaría la carga de código pero preservaría la flexibilidad de evolución interna.

#### utils.rs (módulo privado)
```rust
// music_lib/src/utils.rs
/// Función auxiliar que formatea la duración en minutos y segundos.
pub(crate) fn format_duration(secs: u32) -> String {
    let minutes = secs / 60;
    let seconds = secs % 60;
    format!("{:02}:{:02}", minutes, seconds)
}
```
El atributo `pub(crate)` permite que cualquier módulo dentro del crate `music_lib` use la función, pero sigue prohibiendo su acceso desde `music_app`. De esta manera, la biblioteca mantiene una capa interna reutilizable sin exponerla a los consumidores.

### Uso del crate desde el binario
En `music_app/src/main.rs` se muestra cómo consumir la API pública:
```rust
// music_app/src/main.rs
use music_lib::{Catalog, Track}; // `use` externo que importa los símbolos reexportados

fn main() {
    let mut catalog = Catalog::new();
    let track1 = Track::new("Luz de Luna", "Aurora", 210);
    let track2 = Track::new("Caminos", "Silencio", 185);

    catalog.add_track(track1);
    catalog.add_track(track2);

    println!("Número de pistas: {}", catalog.len());
    // La siguiente línea intentaría acceder a `total_duration`, pero está prohibida:
    // println!("Duración total: {}", catalog.total_duration()); // <-- error de compilación
}
```
Al compilar, el compilador verifica que `catalog.total_duration` no es accesible porque la función es privada al módulo `catalog`. El mensaje de error típico es:
```
error[E0616]: field `total_duration` of struct `Catalog` is private
 --> src/main.rs:14:33
  |
14 |     println!("Duración total: {}", catalog.total_duration());
  |                                 ^^^^^^^^^^^^^^^ private field
```
Este rechazo ilustra la **propiedad** que el compilador comprueba: la visibilidad de los ítems está respetada según las reglas de módulo.

### Costes asociados a la verificación de visibilidad
La comprobación de privacidad ocurre en la fase de *name resolution* del compilador. El coste es lineal respecto al número de ítems y a la profundidad de la jerarquía de módulos; en proyectos típicos el impacto es despreciable frente a la generación de código y a la optimización LLVM. Sin embargo, una estructura de módulos excesivamente profunda o con reexportaciones masivas puede ralentizar ligeramente la fase de análisis porque el compilador debe seguir cada ruta de acceso para determinar la visibilidad efectiva.

### Ejemplo rechazado por diseño
Supongamos que se intenta importar directamente el módulo privado `utils` desde el binario:
```rust
use music_lib::utils; // <-- error
```
El compilador produce:
```
error[E0603]: module `utils` is private
 --> src/main.rs:2:5
  |
2 | use music_lib::utils;
  |     ^^^^^^^^^^^^^^^ private module
```
Esta restricción asegura que la biblioteca no exponga accidentalmente funciones auxiliares que podrían considerarse parte de la implementación interna. El coste adicional es una verificación de acceso que se realiza en tiempo de compilación sin generar código extra.

### Relación con conceptos previos
- **Crate vs paquete**: la biblioteca `music_lib` es un crate dentro del workspace; el binario `music_app` depende de él mediante la ruta de paquete.
- **Ediciones**: el código presentado es compatible con la edición 2021, que introdujo mejoras en la resolución de `use` y en la ergonomía de los módulos.
- **Cargo**: la compilación se invoca con `cargo build --workspace`; Cargo gestiona las dependencias entre los dos crates y garantiza que la versión de la biblioteca utilizada sea la declarada en `music_app/Cargo.toml`.

### Buenas prácticas de organización
1. **Reexportar la API pública** en `lib.rs` para ofrecer una única puerta de entrada.
2. **Mantener los módulos internos privados** a menos que exista una necesidad explícita de exposición a todo el crate (`pub(crate)`).
3. **Evitar campos públicos en estructuras de dominio** cuando se prevea que la representación interna pueda cambiar.
4. **Documentar la visibilidad** de cada ítem con comentarios, facilitando la revisión y el mantenimiento.

### Impacto en la mantenibilidad
Al delimitar claramente qué símbolos forman parte de la API, los mantenedores pueden refactorizar módulos internos sin romper código de los clientes. El compilador actúa como guardián de la frontera pública, detectando accesos no autorizados antes de la ejecución. Este mecanismo reduce la carga de pruebas de integración porque muchos errores de encapsulación se detectan en tiempo de compilación.

### Resumen de la verificación de privacidad
| Ítem                | Visibilidad | Acceso desde otro crate | Comentario |
|--------------------|------------|------------------------|------------|
| `pub struct`      | Pública    | Sí                     | Forma parte de la API |
| `struct` (sin pub)| Privada    | No                     | Sólo accesible dentro del módulo |
| `pub(crate) fn`   | Crate-wide | Sí (mismo crate)       | No exportado fuera del crate |
| `pub(super) fn`   | Módulo padre| Sí (padre)            | Útil para compartir entre sub‑módulos |
| `fn` sin pub      | Privada    | No                     | Sólo dentro del módulo donde se declara |

### Código completo de la biblioteca
```rust
// music_lib/src/lib.rs
mod catalog;
mod track;
mod utils;

pub use catalog::Catalog;
pub use track::Track;
```
```rust
// music_lib/src/catalog.rs
use crate::track::Track;

pub struct Catalog {
    tracks: Vec<Track>,
}

impl Catalog {
    pub fn new() -> Self { Catalog { tracks: Vec::new() } }
    pub fn add_track(&mut self, track: Track) { self.tracks.push(track); }
    pub fn len(&self) -> usize { self.tracks.len() }
    fn total_duration(&self) -> u32 { self.tracks.iter().map(|t| t.duration_secs).sum() }
}
```
```rust
// music_lib/src/track.rs
#[derive(Debug, Clone)]
pub struct Track {
    pub title: String,
    pub artist: String,
    pub duration_secs: u32,
}

impl Track {
    pub fn new<T: Into<String>>(title: T, artist: T, duration_secs: u32) -> Self {
        Track { title: title.into(), artist: artist.into(), duration_secs }
    }
}
```
```rust
// music_lib/src/utils.rs
pub(crate) fn format_duration(secs: u32) -> String {
    let minutes = secs / 60;
    let seconds = secs % 60;
    format!("{:02}:{:02}", minutes, seconds)
}
```

### Código completo del binario
```rust
// music_app/src/main.rs
use music_lib::{Catalog, Track};

fn main() {
    let mut catalog = Catalog::new();
    catalog.add_track(Track::new("Luz de Luna", "Aurora", 210));
    catalog.add_track(Track::new("Caminos", "Silencio", 185));
    println!("Número de pistas: {}", catalog.len());
    // catalog.total_duration(); // <-- error de compilación, función privada
}
```

## Cierre

Los módulos, la palabra clave pub y la declaración use constituyen la columna vertebral de la organización de código en Rust. Al delimitar explícitamente la visibilidad de tipos, funciones y módulos, el lenguaje ofrece garantías de encapsulación que se hacen cumplir en tiempo de compilación, lo que evita dependencias inesperadas y facilita la evolución interna de una biblioteca. En el ejemplo del catálogo musical, la biblioteca expone sólo los tipos y métodos necesarios (`Catalog` y `Track`), mientras que los detalles de implementación (el vector interno y la función de cálculo de duración) permanecen privados. El binario, al importar la API pública, interactúa con el catálogo sin poder romper su invariancia interna. Esta separación de responsabilidades permite que los equipos trabajen de forma paralela, que los cambios internos no rompan código de cliente y que el compilador actúe como verificador de fronteras. En lecciones posteriores, la claridad de la interfaz facilitada por los módulos será esencial al diseñar la concurrencia y los patrones de propiedad que caracterizan a Rust.
