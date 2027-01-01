---
schemaVersion: 1
id: 6ced9050-ab82-4e0d-b93b-49e0f9608337
sequence: 7
course: rust
stepId: mover-copiar-y-clonar
title: Ownership, movimiento, copia y clonación
publishedAt: 2027-01-01T10:50:42.080Z
generationDate: 2027-01-01
summary: Análisis de la transferencia de propiedad, la distinción entre tipos
  que implementan Copy y la clonación explícita, con ejemplos concretos basados
  en valores primitivos y en String dentro de un catálogo de música ficticio.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v7
  contextHash: ba8ce23d0b9c63bfcbd4ec2665be8c6723abeabf668349b0f5288f86e62cf3eb
---

## Contexto y fundamentos

En Rust la gestión de recursos se basa en un modelo de propiedad que elimina gran parte de los errores comunes en lenguajes sin control de vida útil de los valores. El modelo surge como respuesta a dos problemas tradicionales: la necesidad de liberar manualmente memoria o recursos externos y la imposibilidad de detectar en tiempo de compilación el uso de un recurso después de haber sido liberado. En sistemas de gestión de catálogos, como el de música que se usa como caso de estudio, los datos pueden contener cadenas de texto y estructuras que poseen recursos dinámicos (por ejemplo, la ruta de un archivo de audio). El objetivo de esta lección es describir cómo Rust controla la transferencia de propiedad, cuándo un valor se copia de forma implícita mediante el rasgo `Copy` y cuándo la duplicación requiere una llamada explícita a `clone`. Se presentarán ejemplos que comparan el coste de cada operación y se mostrará un caso rechazado por el compilador para evidenciar la garantía de exclusividad de acceso.

## Desarrollo

### Transferencia de propiedad (ownership move)
La regla fundamental es que cada valor tiene un propietario único. Cuando el propietario sale del alcance, el valor se destruye automáticamente mediante el rasgo `Drop`. La transferencia de propiedad ocurre al asignar o pasar un valor a una función sin que el tipo implemente `Copy`. En el ejemplo siguiente se muestra la transferencia de un `String` que representa el nombre de una pista musical.
```rust
fn muestra_titulo(titulo: String) {
    println!("Título: {}", titulo);
    // `titulo` se destruye al final del bloque
}

fn main() {
    let pista = String::from("Sinfonía No.5");
    muestra_titulo(pista);
    // println!("{}", pista); // <-- error de compilación: uso de valor movido
}
```
Al llamar a `muestra_titulo`, el valor `pista` se mueve a la función. El compilador marca `pista` como *movido* y prohíbe su uso posterior. Esta restricción garantiza que no exista una segunda referencia que pudiera modificar o leer la memoria interna del `String` después de que su destructor haya sido ejecutado.

### Copia implícita mediante `Copy`
Los tipos escalares (enteros, flotantes, booleanos, caracteres) y algunos tipos compuestos que cumplen ciertos requisitos implementan el rasgo marker `Copy`. Para estos valores la transferencia de propiedad se realiza mediante una copia bit‑a‑bit que no implica coste de tiempo de ejecución ni de asignación de recursos externos. La regla es que el compilador permite seguir usando la variable original porque el valor se ha duplicado automáticamente.
```rust
fn duplica_veces(num: i32) -> i32 {
    // `num` se copia implícitamente al pasar a la función
    num * 2
}

fn main() {
    let contador = 42;
    let resultado = duplica_veces(contador);
    println!("original: {}, duplicado: {}", contador, resultado);
}
```
En este caso `contador` sigue disponible después de la llamada porque `i32` implementa `Copy`. No hay ninguna operación de liberación de recursos, por lo que el coste es estrictamente el de una copia de 32 bits.

### Clonación explícita con `Clone`
Cuando un tipo posee recursos dinámicos (por ejemplo, `String`, `Vec<T>` o estructuras que contienen referencias a memoria heap) no implementa `Copy`. Para duplicar su contenido sin transferir la propiedad, se debe invocar el método `clone()`, que está definido por el rasgo `Clone`. La operación realiza una copia profunda del contenido relevante; el coste depende del tamaño del dato y de la complejidad de sus componentes.
```rust
fn duplica_titulo(titulo: &String) -> String {
    titulo.clone() // copia profunda del texto
}

fn main() {
    let original = String::from("Moonlight Sonata");
    let copia = duplica_titulo(&original);
    println!("original: {}, copia: {}", original, copia);
}
```
En el contexto del catálogo musical, cada pista puede contener metadatos extensos (título, artista, álbum). Clonar un `String` implica alocar nueva memoria del mismo tamaño y copiar cada byte, lo que representa un coste O(n) respecto a la longitud del texto. Por contraste, la copia de un entero es O(1).

### Coste relativo de `Copy` y `Clone`
| Tipo | Implementa `Copy` | Necesita `clone()` | Coste aproximado |
|------|-------------------|--------------------|------------------|
| `i32` | sí | no | constante |
| `bool` | sí | no | constante |
| `String` | no | sí | proporcional al número de bytes |
| `Vec<T>` (con `T: Clone`) | no | sí | proporcional a `len * coste(T.clone())` |

El modelo permite al programador elegir entre la ligereza de la copia implícita y la seguridad de la clonación explícita, siempre bajo la vigilancia del compilador.

### Caso rechazado por el compilador: doble préstamo mutable
El siguiente fragmento ilustra una violación de la regla de exclusividad que el compilador detecta en tiempo de compilación.
```rust
fn modifica_titulo(titulo: &mut String) {
    titulo.push_str(" (Remix)");
}

fn main() {
    let mut pista = String::from("Imagine");
    let r1 = &mut pista;
    let r2 = &mut pista; // <-- error: se intentan dos préstamos mutables simultáneos
    modifica_titulo(r1);
    modifica_titulo(r2);
}
```
Rust garantiza que en cualquier punto del programa solo exista una referencia mutable a un valor. El error demuestra que el compilador verifica la propiedad de exclusividad antes de generar código, evitando condiciones de carrera y corrupción de datos.

### Interacción con el alcance léxico
El alcance (`scope`) determina cuándo se ejecuta el destructor de un valor. En el caso de un `String` movido a una función, el destructor se ejecuta al final del bloque de esa función. Cuando se clona, ambos valores tienen ciclos de vida independientes; el original se destruye al salir de su propio bloque, y la copia al salir del bloque donde se creó.
```rust
fn procesa(pista: String) {
    println!("Procesando: {}", pista);
} // `pista` se destruye aquí

fn main() {
    let original = String::from("Hey Jude");
    let copia = original.clone();
    procesa(original); // movimiento, `original` ya no está disponible
    println!("copia sigue viva: {}", copia); // `copia` sigue válida
}
```
Este orden de destrucción es determinista y permite planificar la liberación de recursos sin necesidad de un recolector de basura.

### Resumen de garantías y costos
* **Propiedad única**: el compilador asegura que cada recurso tiene un único propietario en tiempo de compilación.
* **Movimiento**: transfiere la responsabilidad de liberar sin copia de datos; coste O(1).
* **Copy**: se permite copiar valores triviales sin coste adicional de gestión de recursos; coste O(1).
* **Clone**: duplica datos que poseen recursos dinámicos; coste O(n) en función del tamaño del recurso.
* **Exclusividad de préstamos**: el compilador rechaza simultáneamente dos préstamos mutables o un préstamo mutable y uno inmutable.
Estas garantías son inherentes al lenguaje y no dependen de bibliotecas externas ni de decisiones de implementación del compilador más allá de la verificación de préstamos.

## Cierre

El concepto de ownership, movimiento, copia y clonación constituye la base sobre la que Rust construye sus garantías de seguridad de memoria y ausencia de condiciones de carrera. Al distinguir entre una transferencia de propiedad (movimiento), una copia implícita de tipos triviales (`Copy`) y una clonación explícita de recursos dinámicos (`Clone`), el programador adquiere control preciso sobre el coste de cada operación y la vida útil de los valores. En el caso del catálogo de música, esta distinción permite gestionar eficientemente cadenas de texto y colecciones sin sacrificar la seguridad de acceso. La verificación estática de la exclusividad de préstamos refuerza la integridad del programa antes de la ejecución, lo que elimina una categoría importante de errores en sistemas de producción. Esta comprensión prepara al estudiante para avanzar a los módulos y a la gestión explícita de recursos que se tratarán en las lecciones siguientes.
