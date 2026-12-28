---
schemaVersion: 1
id: bd9d4685-00f3-44f4-b911-1b5992c09366
sequence: 4
course: matematicas
stepId: racionales-y-fracciones
title: Números racionales y equivalencia de fracciones
publishedAt: 2026-12-28T11:01:12.596Z
generationDate: 2026-12-28
summary: Introducción formal a los números racionales, demostración de la
  equivalencia de fracciones mediante productos cruzados, definición de suma con
  denominador común y análisis de la operación de inversión, con énfasis en las
  condiciones de validez y ejemplos detallados.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v7
  contextHash: dbf937d93878e52e190f4beda991e492d084a14878a892b1052d9f9129333b21
---

## Contexto y fundamentos

En los capítulos anteriores se estableció la estructura de los números enteros y se estudiaron conceptos de divisibilidad y el algoritmo de Euclides. Estos resultados permiten extender el conjunto numérico mediante la introducción de las fracciones, cuyo objetivo es representar la razón entre dos enteros. La necesidad de formalizar la noción de fracción surge al considerar divisiones exactas y al describir cantidades que no se encuentran en los enteros. El presente tema aborda la definición de número racional, la condición de equivalencia entre distintas representaciones fraccionarias y las operaciones elementales que se fundamentan en dicha equivalencia. Se asume como conocimiento previo la definición de entero, la noción de divisor y la propiedad de que el producto de enteros es entero.

## Desarrollo

### Definición de número racional
Sea \(a\) y \(b\) enteros con \(b\neq0\). La expresión \(\frac{a}{b}\) se denomina fracción y representa el número racional \(a\,b^{-1}\). El conjunto de todos los números racionales se define como
```
ℚ = { a/b  |  a ∈ ℤ ,  b ∈ ℤ \ {0} }
```
Cada elemento de \(ℚ\) está asociado a una pareja ordenada \((a,b)\) donde \(b\neq0\). La condición \(b\neq0\) es indispensable porque la operación de división por cero no está definida en los anillos de enteros ni en los cuerpos.

### Relación de equivalencia entre fracciones
Dos fracciones \(\frac{a}{b}\) y \(\frac{c}{d}\) se consideran representaciones del mismo número racional si y solo si se verifica la igualdad de productos cruzados:
```
a·d = b·c
```
Esta condición constituye una relación de equivalencia en el conjunto \(ℤ\times(ℤ\{0\})\). Demostración:
1. **Reflexividad**: para cualquier \((a,b)\), \(a·b = b·a\) por conmutatividad del producto, luego \(\frac{a}{b}\) es equivalente a sí misma.
2. **Simetría**: si \(a·d = b·c\) entonces, multiplicando ambos lados por \(1\), se obtiene \(c·b = d·a\), lo que muestra que \(\frac{c}{d}\) es equivalente a \(\frac{a}{b}\).
3. **Transitividad**: supongamos \(a·d = b·c\) y \(c·f = d·e\). Multiplicando la primera igualdad por \(f\) y la segunda por \(b\) se obtiene \(a·d·f = b·c·f\) y \(b·c·f = b·d·e\). Por la propiedad transitiva de la igualdad, \(a·d·f = b·d·e\). Cancelando el factor común \(d\neq0\) (el denominador nunca es cero) resulta \(a·f = b·e\), lo que establece la equivalencia entre \(\frac{a}{b}\) y \(\frac{e}{f}\).

### Consecuencia práctica: simplificación de fracciones
Si \(g = \gcd(a,b)\) es el máximo común divisor de \(a\) y \(b\), podemos escribir \(a = g·a'\) y \(b = g·b'\) con \(\gcd(a',b')=1\). Entonces
```
\frac{a}{b} = \frac{g·a'}{g·b'} = \frac{a'}{b'}
```
La igualdad se justifica porque al multiplicar ambos numerador y denominador por el mismo entero \(g\) se conserva la relación de equivalencia (producto cruzado: \(a·b' = b·a'\) se reduce a \(g·a'·b' = g·b'·a'\)). El cociente \(a'/b'\) es la forma irreducible de la fracción.

### Suma de fracciones con denominador común
Para sumar dos fracciones \(\frac{a}{b}\) y \(\frac{c}{d}\) se busca un denominador común. El producto \(b·d\) siempre sirve, aunque no sea el menor común múltiplo. La definición de suma se basa en la equivalencia:
```
\frac{a}{b} = \frac{a·d}{b·d},   \frac{c}{d} = \frac{c·b}{d·b}
```
Ambas fracciones ahora tienen denominador \(b·d\) y pueden combinarse:
```
\frac{a·d}{b·d} + \frac{c·b}{d·b} = \frac{a·d + c·b}{b·d}
```
Esta expresión es válida porque la igualdad de fracciones se mantiene al multiplicar numerador y denominador por el mismo entero no nulo. Ejemplo completo:
```
Calcular  \frac{3}{4} + \frac{5}{6}.
Denominador común: 4·6 = 24.
Convertimos:
  \frac{3}{4} = \frac{3·6}{24} = \frac{18}{24}
  \frac{5}{6} = \frac{5·4}{24} = \frac{20}{24}
Suma: \frac{18+20}{24} = \frac{38}{24}.
Simplificamos dividiendo por \gcd(38,24)=2:
  \frac{38}{24}=\frac{19}{12}.
Resultado final:  \frac{19}{12}.
```
Cada paso respeta la definición de equivalencia y la propiedad distributiva del producto sobre la suma.

### Inversión de una fracción
La operación de invertir una fracción consiste en intercambiar numerador y denominador:
```
\operatorname{inv}\left(\frac{a}{b}\right) = \frac{b}{a}
```
Esta definición está condicionada a que \(a\neq0\), pues el denominador resultante no puede ser cero. Si \(a=0\) la fracción original representa el número cero y su inversa no está definida en \(ℚ\). La validez de la inversión se verifica mediante el producto cruzado:
```
\frac{a}{b} = \frac{c}{d} \iff a·d = b·c.
```
Al invertir ambos lados, obtenemos \(\frac{b}{a} = \frac{d}{c}\) siempre que \(a,c\neq0\). Por tanto, la inversión preserva la equivalencia siempre que el numerador original no sea cero.

#### Ejemplo de inversión
```
Invertir  \frac{7}{-3}.
Numerador 7 ≠ 0, denominador -3 ≠ 0.
Inversa: \frac{-3}{7}.
Comprobación mediante producto cruzado con la fracción original:
  7·7 = 49,   (-3)·(-3) = 9.
Los productos no coinciden, lo que indica que \frac{7}{-3} y \frac{-3}{7} no son iguales; sin embargo, son inversas según la definición, pues \frac{7}{-3}\cdot\frac{-3}{7}=\frac{7·(-3)}{-3·7}=1.
```
El cálculo muestra que el producto de una fracción y su inversa siempre es 1, condición esencial de la inversa multiplicativa.

### Imposibilidad de denominador cero
La restricción \(b\neq0\) es fundamental. Si se intentara definir \(\frac{a}{0}\), cualquier intento de verificar la equivalencia mediante producto cruzado produciría una igualdad de la forma \(a·d = 0·c = 0\). Esto obligaría a \(a·d=0\) para todo \(c,d\), lo cual es imposible salvo que \(a=0\) y \(d\) sea arbitrario, pero entonces la expresión carecería de unicidad y violaría la propiedad de existencia del inverso multiplicativo. Por consiguiente, la convención de excluir el cero del conjunto de denominadores garantiza la consistencia del cuerpo \(ℚ\).

#### Contraejemplo de denominador cero
Considere la igualdad tentativa \(\frac{2}{0}=\frac{5}{0}\). Aplicando la regla de productos cruzados se obtiene \(2·0 = 0·5\), es decir, \(0=0\), una igualdad siempre verdadera que no permite distinguir entre \(\frac{2}{0}\) y \(\frac{5}{0}\). La ausencia de distinción muestra que la expresión no puede representar un número bien definido.

### Resumen de propiedades utilizadas
- Conmutatividad y asociatividad del producto en \(ℤ\).
- Propiedad de cancelación: si \(x·y = x·z\) y \(x\neq0\) entonces \(y = z\).
- Definición de máximo común divisor y simplificación.
- Distribución del producto sobre la suma para la suma de fracciones.
- Definición de inversa multiplicativa y condición de no nulidad del numerador.

Estas propiedades son axiomas o teoremas previamente demostrados en los capítulos de enteros y divisibilidad.

## Cierre

Se ha establecido formalmente el conjunto de los números racionales como pares ordenados de enteros con denominador distinto de cero, se ha demostrado que la igualdad entre fracciones se caracteriza por la igualdad de productos cruzados y se ha derivado la regla de suma mediante denominador común. Asimismo, se ha analizado la operación de inversión y se ha justificado la prohibición del cero como denominador mediante un contraejemplo que evidencia la pérdida de unicidad. Estas nociones proporcionan la base algebraica necesaria para avanzar hacia operaciones más complejas, como la multiplicación y la división de racionales, y para introducir conceptos de equivalencia de clases en construcciones posteriores.
