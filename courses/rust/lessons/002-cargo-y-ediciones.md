---
schemaVersion: 1
id: bd342f1d-b63f-4435-9218-df099ec96629
sequence: 2
course: rust
stepId: cargo-y-ediciones
title: Cargo, el compilador y las ediciones
publishedAt: 2026-12-27T09:57:55.821Z
generationDate: 2026-12-27
summary: Esta lección describe la arquitectura básica de un proyecto Rust
  gestionado con Cargo, explica la diferencia entre paquete, crate, binario y
  biblioteca, y clarifica el papel de las ediciones del lenguaje frente a la
  versión del compilador. Incluye un ejemplo completo de un paquete mínimo,
  muestra el contenido de Cargo.toml y src/main.rs, y detalla el funcionamiento
  de Cargo.lock y el proceso de compilación con rustc.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v7
  contextHash: 92b447d7b99c1e87ca4729fc6df840e97a246262a87c7a79406bdf4cf339c7a1
---

## Contexto y fundamentos

En el desarrollo de software, la reproducibilidad y la gestión de dependencias son requisitos críticos. Un proyecto escrito en Rust necesita, además de un compilador, una forma estructurada de describir sus unidades de compilación, sus dependencias y la configuración de la compilación. Sin una herramienta de gestión, el programador tendría que invocar manualmente `rustc` para cada archivo, mantener un registro de versiones de bibliotecas externas y actualizar los archivos de configuración cada vez que el proyecto evoluciona. Cargo, el gestor de paquetes oficial de Rust, responde a este problema proporcionando una capa de automatización que coordina la invocación del compilador, resuelve versiones compatibles y genera artefactos reproducibles. El concepto de *edición* del lenguaje permite introducir cambios de sintaxis o de comportamiento que no rompen la compatibilidad binaria, separando la evolución del lenguaje de la versión del compilador que se utiliza. Comprender cómo Cargo, rustc y las ediciones interactúan es esencial para distinguir los conceptos de *paquete* (conjunto de archivos y metadatos), *crate* (unidad de compilación), *binario* y *biblioteca* dentro del ecosistema Rust.

## Desarrollo

### Cargo como gestor de paquetes
Cargo actúa como una interfaz de alto nivel sobre `rustc`. Un proyecto se describe mediante un directorio raíz que contiene, como mínimo, un archivo `Cargo.toml` y un subdirectorio `src`. El archivo TOML declara el nombre del paquete, su versión, la edición del lenguaje y, opcionalmente, las dependencias externas. Cuando se ejecuta `cargo build`, Cargo genera un árbol de dependencias, descarga los crates necesarios desde crates.io (o un registro alternativo), escribe un archivo de bloqueo `Cargo.lock` y, finalmente, invoca `rustc` para compilar cada crate en el orden adecuado.

### Estructura mínima de un paquete
A continuación se muestra un paquete mínimo que implementa un binario llamado `catalogo`. La estructura de directorios es:
```
catalogo/
├─ Cargo.toml
└─ src/
   └─ main.rs
```

#### Cargo.toml
```toml
[package]
name = "catalogo"
version = "0.1.0"
edition = "2024"

# No hay dependencias externas en este ejemplo
```
* `name` identifica el paquete y será utilizado por Cargo para crear el nombre del crate.
* `version` sigue la convención semántica y permite a otras crates especificar requisitos de compatibilidad.
* `edition` indica que el código se compila bajo las reglas de la edición 2024 del lenguaje. La edición afecta a la resolución de nombres, a la inferencia de lifetimes en `async` y a otras mejoras que no alteran la ABI del binario generado.

#### src/main.rs
```rust
fn main() {
    // Catálogo de música ficticio
    let album = Album {
        titulo: "Sinfonía de la Aurora".to_string(),
        artista: "Orquesta del Alba".to_string(),
        pistas: 12,
    };
    println!("Album: {} – {} ({} pistas)", album.titulo, album.artista, album.pistas);
}

struct Album {
    titulo: String,
    artista: String,
    pistas: u32,
}
```
El ejemplo declara una estructura `Album` con tres campos. Cada campo tiene un tipo explícito (`String` para texto y `u32` para el número de pistas). En la función `main` se crea una instancia de `Album` y se imprime mediante la macro `println!`. La macro expande a código que llama a la biblioteca estándar para formatear la cadena y escribirla en la salida estándar. No se utilizan crates externos, por lo que el árbol de dependencias es trivial.

### Cargo.lock y la reproducibilidad
Al ejecutar `cargo build` por primera vez, Cargo crea `Cargo.lock`. En proyectos sin dependencias externas, este archivo contiene únicamente la información del propio crate y la versión del compilador utilizada. En proyectos con dependencias, `Cargo.lock` registra la versión exacta de cada crate y sus hash de verificación, garantizando que compilaciones posteriores en distintas máquinas utilicen los mismos artefactos. El archivo es parte del control de versiones en aplicaciones, mientras que las bibliotecas suelen excluirlo para permitir que los usuarios finales resuelvan sus propias versiones de dependencias.

### Diferencia entre edición y versión del compilador
Una edición define un conjunto de características del lenguaje que se consideran estables para el ciclo de vida de la edición. Por ejemplo, la edición 2024 introduce la sintaxis `into_iter()` sobre arrays sin ambigüedad y cambia la inferencia de lifetimes en `async fn`. Estas mejoras pueden requerir cambios en el compilador, pero no alteran la ABI de los crates ya compilados bajo una edición anterior. La versión del compilador (`rustc 1.78.0`, por ejemplo) indica la implementación concreta que está disponible y puede contener correcciones de bugs o nuevas APIs de la biblioteca estándar. Un crate puede especificar una edición sin fijar una versión mínima del compilador; sin embargo, para compilar bajo una edición nueva, el compilador debe ser al menos tan reciente como la versión que introdujo dicha edición.

### Proceso de compilación paso a paso
1. `cargo build` lee `Cargo.toml` y determina la edición requerida.
2. Cargo verifica que la versión de `rustc` instalada sea compatible con la edición.
3. Se resuelven las dependencias y se escribe/actualiza `Cargo.lock`.
4. Cargo invoca `rustc` para cada crate, pasando la opción `--edition=2024`.
5. `rustc` traduce el código fuente a MIR (Mid-level IR), aplica borrow checking y optimizaciones, y genera artefactos objeto.
6. Los objetos se enlazan para producir el binario ejecutable `target/debug/catalogo`.

### Garantías del lenguaje frente a decisiones de bibliotecas
La edición 2024 garantiza, por medio del borrow checker, que el código anterior compila sin violaciones de aliasing mutable. Estas garantías son independientes de la biblioteca estándar; por ejemplo, la macro `println!` es una abstracción que delega en `std::io::Write`. Cambiar a una biblioteca de registro alternativa no afecta la validez del análisis de borrow checking, aunque sí puede introducir costos de rendimiento diferentes. De manera análoga, la decisión de usar `String` frente a `&'static str` influye en la gestión de memoria, pero el compilador verifica que el ciclo de vida de los valores sea correcto según las reglas de lifetimes.

### Ejemplo de error rechazado por el compilador
Si se modifica la definición de `Album` para que el campo `pistas` sea una referencia mutable a `u32` y se intenta mover el valor fuera de la estructura, el compilador emitirá un error de préstamo:
```rust
struct Album<'a> {
    titulo: String,
    artista: String,
    pistas: &'a mut u32,
}

fn main() {
    let mut n = 12;
    let album = Album { titulo: "X".to_string(), artista: "Y".to_string(), pistas: &mut n };
    // Intento de mover la referencia fuera del struct
    let p = album.pistas; // error: cannot move out of `album.pistas` which is behind a mutable reference
}
```
El compilador rechaza la extracción porque `pistas` está detrás de una referencia mutable; la propiedad de *no mover* valores a través de referencias garantiza que no se invalide la ubicación original.

### Resumen de conceptos clave
- **Paquete**: conjunto de archivos y metadatos gestionado por Cargo.
- **Crate**: unidad de compilación que produce un binario o una biblioteca.
- **Binario vs Biblioteca**: los crates con una función `main` generan ejecutables; los crates sin `main` generan bibliotecas que pueden ser reutilizadas.
- **Edición**: conjunto de reglas de lenguaje que se aplican de forma retrocompatible.
- **Cargo.lock**: archivo de bloqueo que asegura reproducibilidad al fijar versiones de dependencias.
- **rustc**: compilador que realiza análisis de tipos, borrow checking y generación de código máquina.

### Implicaciones de costos
Adoptar Cargo implica un costo inicial de aprendizaje y una dependencia de la infraestructura de crates.io. Las ediciones pueden requerir actualizar el compilador, lo que a su vez implica tiempo de integración y pruebas. Sin embargo, los costos se compensan con la reducción de errores de memoria, la claridad de la configuración declarativa y la capacidad de reproducir entornos de compilación de forma automática.

## Cierre

Esta lección ha presentado la arquitectura mínima de un proyecto Rust gestionado con Cargo, ha diferenciado los conceptos de paquete, crate, binario y biblioteca, y ha aclarado la relación entre ediciones del lenguaje y versiones del compilador. El ejemplo completo muestra cómo Cargo genera y mantiene `Cargo.lock`, garantizando reproducibilidad, y cómo la edición 2024 afecta al proceso de compilación sin alterar la ABI. Al comprender estos elementos, el estudiante está preparado para organizar proyectos Rust de forma estructurada, evaluar los costos de adopción y aprovechar las garantías de seguridad que ofrece el compilador. El conocimiento de estas bases será fundamental al avanzar hacia la gestión de dependencias externas y la configuración de perfiles de compilación avanzados.
