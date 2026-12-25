---
schemaVersion: 1
id: 2d8ced02-85cd-4ebd-8864-1ea9214985e5
sequence: 1
course: matematicas
stepId: naturales-y-sucesor
title: Los números naturales y el principio de inducción
publishedAt: 2026-12-25T13:42:05.314Z
generationDate: 2026-12-25
summary: El cero y el sucesor dan estructura a los números naturales. El
  principio de inducción permite demostrar, entre otros resultados, la fórmula
  que suma los naturales del 1 al n.
generation:
  model: Codex
  promptVersion: v7
  contextHash: 8fa39e44b85f12cec6d173ebf7f8194f09fb7f1618c95ea91041d7cff4d72821
---

## Contexto y fundamentos

Un número natural permite expresar una cantidad sin conservar la identidad de los objetos contados. Tres personas y tres libros tienen el mismo cardinal porque se puede establecer una correspondencia que empareje cada persona con un libro y agote ambos grupos. El símbolo «3», la palabra «tres» y el numeral romano «III» representan esa misma cantidad. La distinción entre un objeto matemático y su notación será importante cuando aparezcan distintas representaciones de una fracción, una función o un vector.

En este curso, ℕ designa el conjunto de los números naturales e incluye el cero: ℕ = {0, 1, 2, 3, …}. Existen convenciones que comienzan en 1. Incluir el cero permite representar la cantidad de elementos de un conjunto vacío y tomar como punto de partida la suma de una lista vacía. La estructura de ℕ se puede describir a partir de ese punto inicial y de una regla para pasar al número siguiente.

## Desarrollo

### Cero y sucesor

El **sucesor** de un natural n, escrito S(n), es el natural que lo sigue. Así, S(0) = 1, S(1) = 2 y S(2) = 3. Una formulación axiomática toma el cero y el sucesor como datos iniciales. Un axioma fija una propiedad de la estructura a partir de la cual se deducen otras. Entre las propiedades del sucesor están que cada natural tiene un sucesor, que cero no es sucesor de ningún natural y que dos naturales distintos tienen sucesores distintos.

Esta última propiedad recibe el nombre de **inyectividad**. Si S(a) = S(b), entonces a = b. Junto con la condición sobre el cero, impide que la sucesión que empieza en cero vuelva a un número ya visitado. Si dos posiciones distintas coincidieran tras aplicar el sucesor repetidas veces, se podría cancelar el mismo número de aplicaciones a ambos lados hasta obtener que cero es un sucesor. Eso contradice una de las propiedades iniciales.

Estas reglas describen el avance desde cero. Para afirmar que el recorrido abarca todos los naturales se añade el **principio de inducción**. En términos de conjuntos, si un subconjunto de ℕ contiene a cero y al sucesor de cada uno de sus elementos, ese subconjunto es todo ℕ. El principio permite pasar de una propiedad del primer número y una regla de propagación a una afirmación sobre el conjunto entero.

### Qué demuestra una inducción

Supóngase que P(n) es una proposición cuyo enunciado depende del natural n. Por ejemplo, P(n) podría afirmar que una fórmula da la suma de los primeros n términos de una sucesión. El **caso inicial** establece P(0). El **paso inductivo** establece, para un k arbitrario, que si P(k) es verdadera, entonces P(k + 1) también lo es. A la afirmación P(k), que se supone de manera provisional dentro de ese paso, se la llama **hipótesis inductiva**.

La hipótesis inductiva permite demostrar una implicación. Su uso no presupone la conclusión general. El caso inicial proporciona el primer valor para el cual la hipótesis se cumple, y la implicación permite extenderla a cada sucesor. Puede formularse también con un caso inicial en 1 si la proposición se restringe a los naturales positivos.

La separación entre ambos pasos es necesaria. La propiedad «n ≥ 1» se transmite del natural k al natural k + 1, pero no vale en cero. Ese ejemplo muestra por qué la propagación por sí sola no establece una propiedad para todo ℕ. Del mismo modo, verificar una fórmula en diez valores concretos sólo prueba esos diez casos si todavía falta el argumento que conecta un valor arbitrario con su sucesor.

### Ejemplo resuelto. La suma de los primeros naturales

Sea T(n) la suma de los naturales del 1 al n. Definimos T(0) = 0, porque en ese caso la suma es vacía. El paso de n a n + 1 tiene una descripción exacta: la nueva lista añade su último término a la lista anterior. En símbolos, T(n + 1) = T(n) + (n + 1).

La fórmula que se quiere demostrar es T(n) = n(n + 1)/2. Su forma se puede descubrir al escribir una suma en ambos órdenes. Para n = 5, una fila empieza con 1 y termina en 5, y la otra empieza con 5 y termina en 1. Cada pareja vertical suma 6, de modo que las dos filas juntas suman 5 × 6 = 30. La suma de una fila es 15. En general, una fila de n términos da n parejas de suma n + 1 y, al dividir el total por dos, aparece la fórmula.

La inducción ofrece una segunda justificación que muestra cómo la fórmula se conserva al añadir un término. El caso inicial es T(0) = 0 = 0 × 1/2. Para el paso inductivo, supongamos que T(k) = k(k + 1)/2 para un natural k. Al sumar el término siguiente se obtiene:

```
T(k + 1) = T(k) + (k + 1)
         = k(k + 1)/2 + (k + 1)
         = (k + 1)(k + 2)/2
```

La segunda igualdad usa la hipótesis inductiva. La tercera pone ambos sumandos sobre denominador 2 y extrae el factor común k + 1. La expresión resultante coincide con la fórmula evaluada en k + 1: el primer factor es k + 1 y el segundo es su sucesor, k + 2. Por el principio de inducción, la fórmula es válida para todo n en ℕ.

Como aplicación, la suma del 1 al 100 es 100 × 101/2 = 5050. El resultado es entero: entre n y n + 1, uno de los factores es par. La aplicación muestra cómo se lee el resultado general en un caso concreto y la observación sobre la paridad explica por qué la división por 2 es exacta aun cuando n sea impar.

## Cierre

El cero y el sucesor permiten describir los naturales como una estructura, y la inducción convierte esa descripción en un recurso para demostrar afirmaciones generales. La demostración de la suma usó una definición, una hipótesis provisional y una conclusión con un alcance preciso. La próxima lección desarrollará el papel de esas piezas en otros tipos de argumentos, incluidos la contraposición y el uso de contraejemplos.
