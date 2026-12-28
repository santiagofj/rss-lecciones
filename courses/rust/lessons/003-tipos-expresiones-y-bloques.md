---
schemaVersion: 1
id: 3019a47b-64ba-4f18-917c-60a74f71bac8
sequence: 3
course: rust
stepId: tipos-expresiones-y-bloques
title: Tipos, variables y expresiones
publishedAt: 2026-12-28T11:01:55.343Z
generationDate: 2026-12-28
summary: En esta lección se analizan la inferencia de tipos, la mutabilidad y el
  valor de los bloques en Rust, mostrando cómo el punto y coma altera el
  resultado y por qué las ramas de una expresión if deben coincidir en tipo.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v7
  contextHash: 19176c64b8676176dda7ee5c45e5f6d4399894fdf49f4eae6b73b47f67b7aa0b
---

## Contexto y fundamentos

El manejo de datos en sistemas críticos requiere que el tipo de cada valor sea conocido en tiempo de compilación y que la mutabilidad se controle explícitamente. En lenguajes sin verificación estática, una operación que modifica un recurso puede producir efectos secundarios inesperados o errores de tiempo de ejecución. Rust aborda este problema mediante la inferencia de tipos, que permite escribir código conciso sin perder la garantía de que cada expresión tiene un tipo determinado, y mediante la mutabilidad explícita, que obliga al programador a declarar cuándo un valor puede cambiar. Además, el lenguaje define que el valor de un bloque es la última expresión sin punto y coma, lo que permite construir cálculos locales sin introducir variables temporales. Entender estos mecanismos es esencial antes de avanzar a estructuras de datos más complejas, como los catálogos de música que se usarán en lecciones posteriores.

## Desarrollo

### Inferencia de tipos y mutabilidad
En Rust la declaración de una variable puede omitir el tipo explícito cuando el compilador puede deducirlo a partir del contexto. La sintaxis básica es `let nombre = expresión;`. Si la variable debe modificarse después de su creación, se añade el calificativo `mut`: `let mut contador = 0;`. La inferencia no se extiende a la mutabilidad; el cualificador `mut` es siempre explícito, lo que impide que un valor sea modificado inadvertidamente.

Ejemplo concreto de un cálculo de precios en un catálogo ficticio de música:
```rust
fn precio_total(canciones: u32, precio: f64) -> f64 {
    let subtotal = canciones as f64 * precio; // `subtotal` inferido como f64
    let impuesto = 0.10; // inferido como f64
    subtotal + subtotal * impuesto // expresión sin punto y coma, valor de retorno
}
```
*Tipos inferidos*: `canciones` y `precio` son parámetros con tipos declarados; `subtotal` y `impuesto` son inferidos como `f64`. La función devuelve explícitamente `f64`, lo que permite al compilador verificar la coherencia.

### Valor de un bloque y efecto del punto y coma
Un bloque `{ … }` es una expresión cuyo valor es la última expresión que no termina en punto y coma. Si la última línea lleva `;`, el bloque produce el valor unitario `()`, descartando el resultado previo.

Ejemplo donde el bloque devuelve la suma:
```rust
let valor = {
    let a = 2;
    let b = 3;
    a + b // sin punto y coma, este es el valor del bloque
};
```
`valor` contiene `5` de tipo `i32`.

Ejemplo donde el punto y coma elimina el valor:
```rust
let valor = {
    let a = 2;
    let b = 3;
    a + b; // punto y coma descarta el resultado
};
```
En este caso `valor` tiene el tipo `()` y su contenido es el unitario, ya que el bloque no produce una expresión final sin `;`.

Este comportamiento permite usar bloques para crear alcances temporales sin introducir variables auxiliares, y al mismo tiempo controlar explícitamente cuándo se desea conservar un resultado.

### Expresión condicional con tipos coherentes
Una expresión `if` es una forma de rama que produce un valor. Ambas ramas deben evaluar a tipos idénticos o a tipos que el compilador pueda unificar mediante coerción. De lo contrario, la compilación falla.

Ejemplo aplicado a la clasificación de la duración de una pista musical:
```rust
fn clasificar_duracion(segundos: u32) -> &'static str {
    if segundos < 180 {
        "corta"
    } else {
        "larga"
    }
}
```
Las dos ramas retornan una referencia a cadena estática `&'static str`, por lo que la expresión completa tiene ese tipo y puede usarse directamente como valor de retorno.

### Ejemplo rechazado por el compilador
Cuando las ramas de un `if` no comparten tipo, el compilador emite un error que evidencia la propiedad de tipado estático.
```rust
fn error() -> i32 {
    if true {
        42
    } else {
        "error"
    }
}
```
En este caso la rama `true` produce un `i32` y la rama `false` produce `&str`. Rust verifica que ambas ramas deben coincidir; al no hacerlo, el compilador informa: *mismatched types: expected `i32`, found `&str`*. Esta comprobación garantiza que el programa no pueda entrar en un estado donde el tipo de retorno sea indeterminado en tiempo de ejecución.

### Costos asociados
* **Costo de inferencia**: la deducción de tipos ocurre en tiempo de compilación y no genera sobrecarga en tiempo de ejecución. Sin embargo, la ausencia de anotaciones explícitas puede dificultar la lectura en código complejo, lo que implica un costo cognitivo.
* **Costo de mutabilidad explícita**: declarar `mut` aumenta la claridad del programa, pero implica que el compilador debe rastrear préstamos mutables, lo que puede limitar la concurrencia en ciertos escenarios.
* **Costo de bloques sin valor**: usar `;` para descartar resultados es barato, pero si se hace indiscriminadamente se pueden perder cálculos intermedios que el compilador no advertirá, generando errores lógicos que deben detectarse mediante pruebas.

En conjunto, Rust ofrece garantías de seguridad de memoria y de tipado sin sacrificar el rendimiento del código generado, siempre que el programador respete las reglas de mutabilidad y coherencia de tipos.

## Cierre

La inferencia de tipos, la mutabilidad explícita y el valor de los bloques constituyen los pilares que permiten a Rust combinar expresividad y seguridad. El análisis de ejemplos muestra cómo el compilador verifica la coherencia de tipos en expresiones condicionales y cómo el punto y coma controla el valor retornado por un bloque. Estas propiedades forman la base sobre la que se construyen estructuras de datos más elaboradas, como el catálogo de música que se explorará en lecciones posteriores. Comprenderlas antes de introducir conceptos avanzados garantiza que el lector pueda razonar sobre el comportamiento del programa con la confianza de que el compilador ha validado los requisitos esenciales de tipo y propiedad.
