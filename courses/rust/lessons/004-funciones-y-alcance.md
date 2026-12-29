---
schemaVersion: 1
id: dad8f31c-37bf-47e7-a6d8-d89770226605
sequence: 4
course: rust
stepId: funciones-y-alcance
title: Funciones, alcance y control de flujo
publishedAt: 2026-12-29T10:39:04.931Z
generationDate: 2026-12-29
summary: Análisis de la relación entre parámetros, tipo de retorno y alcance
  léxico en una función que combina un retorno temprano y un bucle de resumen de
  datos, usando como caso de estudio un catálogo de música ficticio.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v7
  contextHash: 642aa6232cabb95f7082a93dfe01ddebd62224b7f061496b0e99b1c7eba1203a
---

## Contexto y fundamentos

En la mayoría de los sistemas de información se necesita procesar colecciones de elementos para obtener métricas agregadas. En un catálogo de música, por ejemplo, es frecuente calcular la duración total de las pistas que pertenecen a un álbum o a una lista de reproducción. El problema plantea dos requisitos fundamentales: detectar de forma inmediata la ausencia de datos para evitar cálculos innecesarios, y, en caso de que existan datos, recorrer la colección acumulando el valor buscado.

En Rust, la construcción de una función que cumpla estos requisitos implica decidir la forma de los parámetros (propiedad, préstamo o referencia mutable), el tipo de valor devuelto y el alcance de cada variable interna. Cada decisión tiene implicaciones de seguridad, coste en tiempo de compilación y sobrecarga de ejecución. El objetivo de esta lección es describir con detalle cómo los conceptos de parámetros, retorno y alcance léxico interactúan con el flujo de control, y cómo el compilador verifica que las garantías de propiedad y vida útil se mantengan.

El ejemplo se basa en una estructura `Track` que representa una pista musical y en una función `total_duration` que recibe una referencia a una porción (`slice`) de pistas y devuelve la duración total en segundos. La función incorpora una salida temprana (`early return`) cuando la colección está vacía y, de lo contrario, recorre los elementos con un bucle `for` acumulando la duración. El caso permite observar cómo el compilador infiere tipos, controla los alcances y evita errores comunes como devolver referencias a datos locales.

## Desarrollo

### Definición de la función y de los tipos involucrados

```rust
#[derive(Debug)]
struct Track {
    title: String,
    duration_secs: u32,
}

/// Calcula la duración total (en segundos) de una lista de pistas.
///
/// * `tracks` – Porción inmutable de `Track`. El uso de `&[Track]` evita
///   la transferencia de propiedad y permite que la función sea llamada
///   con cualquier colección que pueda ser convertida a un slice.
///
/// Devuelve `0` si la colección está vacía; de lo contrario, la suma de
/// `duration_secs` de cada pista.
fn total_duration(tracks: &[Track]) -> u32 {
    // Salida temprana cuando no hay pistas.
    if tracks.is_empty() {
        return 0;
    }

    // Variable de acumulación con alcance limitado al bucle.
    let mut sum: u32 = 0;
    for track in tracks {
        // `track` es una referencia inmutable a cada elemento del slice.
        sum += track.duration_secs;
    }
    sum
}
```

**Tipos y propiedades**
- `Track` es una estructura con dos campos: `title` (`String`) y `duration_secs` (`u32`). `String` posee datos en el heap, por lo que `Track` no implementa `Copy`. Cada pista, por tanto, se maneja mediante referencias para evitar copias costosas.
- El parámetro `tracks: &[Track]` es un *slice* de referencias inmutables. El slice mismo es una referencia (`&`) a una porción contigua de memoria, lo que implica que la función no adquiere la propiedad de los `Track`. El coste es una única referencia de dos palabras (puntero y longitud) y ninguna copia de los datos internos.
- El tipo de retorno `u32` es una copia de 32 bits; su coste es marginal y el valor se devuelve por registro.

**Alcance léxico**
- La variable `sum` se declara dentro del cuerpo de la función y su alcance se extiende hasta el final del bloque que contiene la función. Su vida útil comienza al entrar en la función y termina al salir, garantizando que no persista después de que el valor sea devuelto.
- La variable `track` del bucle `for` tiene alcance limitado al bloque del bucle; su vida dura una iteración y se reutiliza en la siguiente.

### Control de flujo: retorno temprano

El primer `if` evalúa `tracks.is_empty()`. La llamada a `is_empty` es una operación constante de tiempo O(1) que inspecciona la longitud del slice. Si la condición es verdadera, la instrucción `return 0;` finaliza la ejecución de la función antes de crear la variable `sum`. Esta estrategia ahorra el coste de inicializar y recorrer un bucle cuando no hay datos, y además evita una posible división por cero o lógica de acumulación sin elementos.

Desde el punto de vista del compilador, el retorno temprano no genera código de desbordamiento; la rama de retorno es una ruta directa que devuelve el literal `0`. La verificación de exhaustividad del flujo garantiza que **todas** las rutas posibles de la función terminan con una expresión que produce un `u32`, cumpliendo la regla de retorno implícito del lenguaje.

### Bucle de acumulación y coste de ejecución

El bucle `for track in tracks` itera sobre una referencia a cada `Track`. Internamente, el compilador traduce este bucle a una iteración sobre el slice mediante el trait `IntoIterator`. Cada iteración implica:
1. Lectura del puntero y la longitud del slice (ya almacenados en `tracks`).
2. Acceso a la dirección del elemento actual sin mover la propiedad del `Track`.
3. Lectura del campo `duration_secs`, que es una operación de carga de 32 bits.
4. Suma de `sum` y `track.duration_secs`, operando en registros de CPU.

El coste total es lineal O(n) respecto al número de pistas, con una sobrecarga mínima de iteración y sin asignaciones de memoria dinámicas. La variable `sum` se mantiene en un registro durante la mayor parte del bucle, lo que permite que el código optimizado por LLVM elimine prácticamente cualquier acceso a memoria adicional.

### Ejemplo rechazado por el compilador

```rust
fn invalid_total(tracks: &[Track]) -> &u32 {
    let mut sum: u32 = 0;
    for track in tracks {
        sum += track.duration_secs;
    }
    &sum // Error: devuelve referencia a variable local
}
```

El compilador emite el error **cannot return reference to local variable `sum`** porque `sum` se destruye al salir del bloque de la función. La regla de vida útil (`lifetime`) garantiza que no se pueda devolver una referencia a un valor cuya duración de vida es más corta que la del llamador. La corrección consiste en devolver el valor por copia (`u32`) en lugar de una referencia, como se muestra en la versión válida `total_duration`.

### Distinción entre garantías del lenguaje y decisiones de biblioteca

- **Garantías del lenguaje**: El compilador verifica la corrección de los tipos, la ausencia de referencias colgantes y la exhaustividad de los retornos. Estas garantías son independientes de cualquier biblioteca externa.
- **Decisiones de biblioteca**: La elección de usar `Vec<Track>` como contenedor, o de proporcionar un método `total_duration` como función libre, pertenece a la capa de biblioteca. La API de la biblioteca puede decidir exponer iteradores, métodos de consumo o adaptadores, pero el compilador no impone esas decisiones.

### Relación con encuestas de adopción y costos de aprendizaje

Los datos de encuestas indican que la claridad de las reglas de propiedad y la predictibilidad del coste de ejecución son factores críticos para la adopción de Rust en proyectos de sistemas. La función `total_duration` ejemplifica cómo el modelo de préstamos elimina la necesidad de gestión manual de memoria, a costa de una curva de aprendizaje asociada al razonamiento sobre alcances y lifetimes. Sin embargo, el coste de compilación es marginal: el análisis de flujo y de lifetimes se realiza en tiempo de compilación y no afecta el rendimiento en tiempo de ejecución.

### Resumen paso a paso del ejemplo
1. **Firma**: `fn total_duration(tracks: &[Track]) -> u32` define un contrato claro: recibe una referencia a un slice y devuelve un entero sin mover datos.
2. **Retorno temprano**: `if tracks.is_empty() { return 0; }` evita trabajo innecesario y garantiza una ruta de salida válida.
3. **Inicialización de `sum`**: `let mut sum: u32 = 0;` crea una variable mutable de tipo `u32` con vida limitada a la función.
4. **Iteración**: `for track in tracks { sum += track.duration_secs; }` recorre cada pista sin copiar ni mutar los datos originales.
5. **Valor de retorno**: `sum` se devuelve por valor, cumpliendo la expectativa de tipo y evitando referencias a datos locales.

Cada paso está respaldado por las reglas de tipo y de lifetimes de Rust, lo que permite al compilador detectar errores estáticos antes de la ejecución.

## Cierre

La función presentada integra los conceptos de parámetros, tipo de retorno y alcance léxico dentro de un patrón de control de flujo que combina retorno temprano y bucle de acumulación. La definición de los tipos (`&[Track]` y `u32`) ilustra cómo Rust permite describir de forma precisa la interacción entre datos de entrada y salida, mientras que el manejo de alcances garantiza que las variables locales no escapen su contexto ni provoquen referencias inválidas. El análisis de coste muestra que la seguridad proporcionada por el compilador no implica penalizaciones de rendimiento significativas; en cambio, la claridad de las garantías evita errores comunes de gestión de memoria.

Al comprender cómo estos elementos se combinan, el estudiante podrá diseñar funciones que sean seguras, eficientes y fáciles de razonar, tanto en ejemplos académicos como en aplicaciones reales como la gestión de catálogos de música. La lección refuerza la relación entre la teoría de la propiedad y los mecanismos concretos de control de flujo, sentando las bases para explorar estructuras más complejas y patrones de concurrencia en los siguientes temas.
