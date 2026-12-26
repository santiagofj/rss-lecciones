---
schemaVersion: 1
id: e08b893e-6064-407e-9459-1388852857c0
sequence: 1
course: rust
stepId: por-que-rust
title: Por qué Rust despierta tanto interés
publishedAt: 2026-12-26T11:28:06.261Z
generationDate: 2026-12-26
summary: La propiedad y los préstamos permiten controlar recursos con garantías
  que comprueba el compilador. Un ejemplo con texto y datos de adopción explican
  qué atrae de Rust y qué cuesta incorporarlo.
generation:
  model: Codex
  promptVersion: v7
  contextHash: a2c0bcf1027e46f3492491b75b5998a86844c80496170144b0ed6205f689702d
---

## Contexto y fundamentos

Rust se diseñó para escribir programas que necesitan controlar cómo usan la memoria y otros recursos, con reglas que el compilador puede comprobar antes de ejecutar el programa. Esa combinación explica buena parte del interés por el lenguaje. En una aplicación pequeña, la distinción entre poseer un dato y tener permiso para consultarlo puede parecer un detalle. En una biblioteca que procesa datos de muchas fuentes o en un servicio que reparte trabajo entre hilos, esa distinción empieza a determinar cómo se puede razonar sobre el programa.

El interés se puede medir de varias maneras. En la encuesta de Stack Overflow de 2026, el 26,3 % aparece en la métrica de personas que quieren usar Rust y el 67,4 % en la de quienes lo usaron y quieren seguir usándolo. Las dos cifras responden a preguntas distintas dentro de una encuesta, con sus propios denominadores. El proyecto Rust también encuesta a su comunidad y recoge motivos para elegirlo, entre ellos el rendimiento y el control de la ejecución. [Encuesta de Stack Overflow 2026](https://survey.stackoverflow.co/2026/technology/data) · [Encuesta anual del proyecto Rust](https://blog.rust-lang.org/2026/03/02/2025-State-Of-Rust-Survey-results/)

## Desarrollo

### El problema de controlar la memoria

Imaginemos un programa que lee el nombre de una lista de música. El texto ocupa memoria. Una función puede crear ese texto, otra puede leerlo y una tercera puede guardarlo dentro de un catálogo. El programa necesita conservar la memoria mientras exista quien pueda acceder a ella, y recuperarla cuando haya dejado de hacer falta. Acceder a una región que ya se liberó sería un error de seguridad de memoria. La lógica de negocio puede fallar de otras maneras, aun cuando todos los accesos a memoria sean válidos.

Los lenguajes resuelven esa gestión de distintas formas. En entornos habituales de JavaScript, un recolector identifica en tiempo de ejecución los objetos que ya no son alcanzables. En C, el código que obtiene memoria dinámica debe respetar un protocolo para liberarla cuando dejan de ser necesarios todos sus usos. Rust incorpora la **propiedad** al significado de los tipos y las operaciones. Cada valor tiene un propietario. Para un valor como `String`, el fin de la vida del propietario determina cuándo se libera el búfer, a menos que el valor se haya transferido a otro propietario. Las referencias permiten que otras partes del programa accedan a datos bajo condiciones que el compilador verifica. [Capítulo sobre propiedad del libro oficial](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html)

### Un ejemplo resuelto. Mover el texto o prestarlo

En el siguiente programa, `String::from` crea un texto propio a partir del literal «música». La función `cantidad_bytes` declara que recibe un `String` por valor y devuelve un `usize`, el tipo entero sin signo usado para longitudes e índices. El cuerpo termina con la expresión `texto.len()`, que aporta el valor devuelto.

```rust
fn cantidad_bytes(texto: String) -> usize {
    texto.len()
}

fn main() {
    let nombre = String::from("música");
    let bytes = cantidad_bytes(nombre);
    println!("{nombre}: {bytes} bytes");
}
```

El compilador rechaza la última línea con el error E0382. Al pasar `nombre` a `cantidad_bytes`, el propietario del `String` pasa a ser el parámetro `texto`. Leer la longitud produce un entero. Al terminar la función se descarta el `String` que esa función poseía, y la variable original ya no puede usarse para imprimirlo. El movimiento expresa una transferencia de propiedad y puede realizarse sin copiar los bytes del texto. [Diagnóstico E0382 de Rust](https://doc.rust-lang.org/error_codes/E0382.html)

Para medir la longitud basta con poder leer el texto. La firma puede expresar ese requisito con `&str`, una referencia compartida a texto UTF-8. La llamada usa `&nombre` para prestar el dato. Rust adapta la referencia al `String` a una referencia a su contenido.

```rust
fn cantidad_bytes(texto: &str) -> usize {
    texto.len()
}

fn main() {
    let nombre = String::from("música");
    let bytes = cantidad_bytes(&nombre);
    println!("{nombre}: {bytes} bytes");
}
```

La segunda versión imprime `música: 7 bytes`. El carácter «ú» ocupa dos bytes en UTF-8 y los otros cinco ocupan uno cada uno. La firma explica también un efecto que no aparece en la salida. `main` conserva la propiedad de la cadena y puede seguir usándola después de la llamada. El sistema de préstamos comprueba que la referencia permanezca válida mientras se la usa. En un catálogo, una función que almacena un nombre puede recibirlo por valor. Una que lo inspecciona puede expresar su intención con una referencia. El compilador comprueba que cada llamada respete el contrato elegido. [Referencias y préstamos](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html) · [Texto UTF-8 en Rust](https://doc.rust-lang.org/book/ch08-02-strings.html)

### Qué impulsa la adopción y qué cuesta

En Android, Google documentó el uso de Rust en componentes como Keystore2 y partes del sistema de virtualización. Estos son casos donde importan el control de recursos, la interoperabilidad con un sistema existente y la robustez del código que procesa entradas. Una aplicación local puede aprovechar las mismas ideas a otra escala. Si una búsqueda consulta un catálogo grande, la separación entre poseer el catálogo y prestar datos para filtrarlos ayuda a razonar sobre las copias y asignaciones. La latencia de la aplicación completa también depende de la interfaz, la E/S y las estructuras de datos elegidas. [Uso de Rust en Android 13](https://security.googleblog.com/2022/12/memory-safe-languages-in-android-13.html)

Cargo complementa el diseño del lenguaje con una herramienta común para declarar dependencias y compilar paquetes. La contrapartida aparece cuando una estructura de datos obliga a precisar quién conserva cada valor o durante cuánto tiempo se puede prestar. Diseñar esas relaciones exige aprendizaje y puede llevar a reorganizar una solución inicialmente sencilla. El tiempo de compilación, las bibliotecas disponibles y la experiencia del equipo también forman parte de la decisión. La ventaja resulta especialmente pertinente cuando verificar esas relaciones antes de ejecutar el programa reduce incertidumbre en una parte importante del sistema. [Manual de Cargo](https://doc.rust-lang.org/cargo/)

## Cierre

El ejemplo de la cadena muestra el mecanismo que hace distintivo a Rust. Una firma puede expresar quién se queda con el dato y quién tiene acceso temporal, y el compilador puede contrastarla con los usos posteriores. En la siguiente lección, Cargo permitirá situar ese código dentro de un paquete y distinguir las funciones del compilador, el gestor de dependencias y la edición del lenguaje.
