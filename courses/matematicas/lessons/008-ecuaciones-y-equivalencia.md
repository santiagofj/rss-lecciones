---
schemaVersion: 1
id: 46f1bb1f-defd-4007-9807-4303a04b1281
sequence: 8
course: matematicas
stepId: ecuaciones-y-equivalencia
title: Expresiones, identidades y ecuaciones equivalentes
publishedAt: 2027-01-01T10:50:00.588Z
generationDate: 2027-01-01
summary: Se presentan los conceptos de expresión algebraica, identidad y
  ecuación, se establecen criterios para distinguirlos y se analizan
  transformaciones equivalentes. El desarrollo incluye una ecuación con
  radicales, la justificación del proceso de elevar al cuadrado y la
  identificación de soluciones extraneous mediante verificación en la ecuación
  original.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v7
  contextHash: a2de4a35e228d656ae7f6ff5edaead4d41bbb2f71dda4db13f3df3c8dddd7dbf
---

## Contexto y fundamentos

En el estudio de las funciones y de la resolución de problemas algebraicos, la capacidad de reconocer cuándo una igualdad representa una identidad y cuándo constituye una ecuación es esencial. Una identidad es una igualdad que se verifica para **todos** los valores del dominio permitido de la variable, mientras que una ecuación es una igualdad que se verifica **solo para ciertos valores** que se denominan soluciones. La distinción permite aplicar transformaciones que preservan el conjunto de soluciones y evitar manipulaciones que introduzcan valores que no satisfacen la igualdad original.

El tema se inserta después de haber introducido los números reales, su orden, el valor absoluto y las propiedades de las potencias y raíces. En esas lecciones se estableció que la raíz principal de un número no negativo es no negativa y que la igualdad √(x²)=|x| requiere la condición x∈ℝ. Estas nociones son prerequisitos para trabajar con ecuaciones que contienen radicales.

El objetivo de la lección es que el estudiante sea capaz de distinguir una identidad de una ecuación y de justificar cada transformación algebraica, en particular cuando se eleva al cuadrado una igualdad que contiene radicales, explicando por qué pueden aparecer soluciones que deben descartarse al volver a la ecuación original.

## Desarrollo

#### 1. Definiciones precisas

- **Expresión algebraica**: combinación finita de símbolos que incluye variables, constantes, operaciones aritméticas y, opcionalmente, funciones elementales, sin que se establezca una relación de igualdad.

- **Identidad**: igualdad entre dos expresiones algebraicas que es verdadera para **todo** valor de la variable dentro del dominio común de ambas expresiones. Formalmente, para una variable x con dominio D, la igualdad  f(x)=g(x)  es una identidad si \(\forall x\in D,\;f(x)=g(x)\).

- **Ecuación**: igualdad entre dos expresiones algebraicas que es verdadera **solo para algunos** valores de la variable. El conjunto de valores que verifican la igualdad se denomina conjunto solución.

- **Transformación equivalente**: sustitución de una igualdad por otra que posee el mismo conjunto solución. Se indica con la notación \(\Longleftrightarrow\). Una transformación es equivalente si y solo si, bajo las hipótesis explícitas, ambas direcciones son lógicamente válidas.

#### 2. Criterios para distinguir identidad y ecuación

1. **Universalidad del cuantificador**. Si al analizar la igualdad se observa que la condición "para todo x" es necesaria para su validez, la igualdad es una identidad.
2. **Dependencia de condiciones adicionales**. Cuando la igualdad solo se verifica bajo una condición restrictiva (por ejemplo, x>0), esa condición delimita el conjunto solución y la igualdad es una ecuación.
3. **Método de verificación**. Sustituir valores arbitrarios del dominio. Si la igualdad se mantiene sin excepción, es una identidad; si se rompe para algún valor, la igualdad es una ecuación.

#### 3. Transformaciones que preservan equivalencia

- **Operaciones algebraicas elementales**: suma o resta del mismo término a ambos miembros, multiplicación o división por un número distinto de cero, siempre que se indique la condición de no anulación del divisor.
- **Aplicación de funciones monótonas**: aplicar una función estrictamente creciente o decreciente a ambos miembros preserva la dirección de la desigualdad y la equivalencia de igualdad.
- **Elevación al cuadrado**: requiere especial atención. Si a una igualdad \(A = B\) se le eleva al cuadrado, se obtiene \(A^{2}=B^{2}\). La implicación \(A = B \Longrightarrow A^{2}=B^{2}\) es siempre válida. La recíproca \(A^{2}=B^{2} \Longrightarrow A = B\) sólo es válida bajo la condición adicional de que \(A\) y \(B\) tengan el mismo signo. Cuando esa condición no está garantizada, la elevación al cuadrado puede introducir soluciones extraneous.

#### 4. Ejemplo completo: ecuación con radicales

Consideremos la ecuación

```
√(x+3) = x - 1
```

**Dominio inicial**. El radical requiere \(x+3\ge 0\) → \(x\ge -3\). Además, el miembro derecho \(x-1\) debe ser no negativo porque es igual a una raíz principal no negativa: \(x-1\ge 0\) → \(x\ge 1\). El dominio de la ecuación es la intersección, es decir, \(x\ge 1\).

**Primer paso: elevar al cuadrado**

Aplicamos la operación permitida bajo la condición de que ambos miembros sean no negativos (ya garantizada por el dominio). Obtención:

```
(√(x+3))^2 = (x-1)^2
x + 3 = x^2 - 2x + 1
```

**Reordenamiento**

```
x^2 - 3x - 2 = 0
```

**Resolución de la cuadrática**

Factorizamos o usamos la fórmula general:

```
x = [3 \pm √(9 + 8)] / 2 = [3 \pm √17] / 2
```

Obtenemos dos posibles valores:

- \(x_1 = (3 + √17)/2\) ≈ 3.56
- \(x_2 = (3 - √17)/2\) ≈ -0.56

**Verificación en el dominio**

El dominio exige \(x\ge 1\). El valor \(x_2\) no cumple la condición, por lo que se descarta inmediatamente sin necesidad de sustitución adicional.

**Comprobación de la solución restante**

Sustituimos \(x_1\) en la ecuación original:

```
√(x_1+3) = √((3+√17)/2 + 3) = √((3+√17+6)/2) = √((9+√17)/2)
```

El miembro derecho es \(x_1-1 = (3+√17)/2 - 1 = (1+√17)/2\).

Elevando al cuadrado ambas expresiones (solo para comprobación) se recupera la igualdad cuadrática ya verificada, y la igualdad de los valores positivos se confirma porque ambas cantidades son no negativas. Por lo tanto, \(x_1\) es solución válida.

#### 5. Análisis del origen de la solución extraneous

El paso crítico fue la elevación al cuadrado. La equivalencia \(A = B \Longleftrightarrow A^{2}=B^{2}\) sólo es válida cuando \(A\) y \(B\) comparten signo. En nuestro caso, antes de elevar, el dominio garantizaba \(A=√(x+3)\ge 0\) y \(B=x-1\ge 0\). Sin embargo, al resolver la ecuación cuadrática se obtuvo un valor \(x_2\) que hace que \(B\) sea negativo (\(x_2-1<0\)). Esa raíz satisface la ecuación cuadrática, pero no la igualdad original porque la condición de signo no se verifica. La verificación posterior en el dominio elimina esa solución.

#### 6. Generalización del procedimiento

Para cualquier ecuación que contenga una raíz (u otra función no inyectiva), el algoritmo seguro es:

1. Determinar el dominio imponiendo las restricciones intrínsecas (radicandos, denominadores, argumentos de logaritmos, etc.).
2. Aplicar la transformación algebraica (por ejemplo, elevar al cuadrado) bajo la garantía de que las hipótesis necesarias se cumplen en todo el dominio.
3. Resolver la ecuación resultante.
4. Descarta los candidatos que violen el dominio original o las hipótesis de la transformación.
5. Verificar explícitamente los candidatos restantes sustituyéndolos en la ecuación original.

Este procedimiento asegura que el conjunto solución final sea idéntico al conjunto solución de la ecuación inicial.

#### 7. Distinción entre identidad y ecuación en el ejemplo

La igualdad \(x^{2}=x^{2}\) es una **identidad** porque se verifica para todo \(x\in\mathbb{R}\). En cambio, la ecuación \(√(x+3)=x-1\) es una **ecuación** porque sólo se verifica para \(x=(3+√17)/2\) dentro de su dominio.

#### 8. Contraejemplo que ilustra la necesidad de la condición de signo

Considérese la igualdad \(A = -A\). Elevando al cuadrado se obtiene \(A^{2}=A^{2}\), que es una identidad válida para cualquier \(A\). Sin embargo, la igualdad original sólo se verifica cuando \(A=0\). Este contraejemplo muestra que la recíproca de la elevación al cuadrado falla sin la condición de signo, reforzando la necesidad de verificar las hipótesis antes de aceptar soluciones extra.

### Cierre

Se ha establecido una distinción formal entre identidad y ecuación, se han descrito los criterios de equivalencia y se ha demostrado, mediante un ejemplo completo, cómo elevar al cuadrado puede generar soluciones que no satisfacen la igualdad original. El proceso de determinar el dominio, aplicar transformaciones bajo sus hipótesis y validar las soluciones obtenidas constituye una metodología central en el análisis algebraico. El dominio restringido y la verificación posterior garantizan la corrección del razonamiento y evitan conclusiones falsas. Este enfoque será recurrente en la resolución de ecuaciones más complejas y en la construcción de pruebas posteriores en el curso.

## Cierre

La capacidad de diferenciar una identidad de una ecuación y de justificar cada paso algebraico permite manejar con rigor ecuaciones que involucran radicales y otras funciones no inyectivas. El ejemplo trabajado muestra cómo la elevación al cuadrado, aunque útil, introduce la posibilidad de soluciones extraneous que deben ser eliminadas mediante la verificación en la ecuación original y el respeto de las condiciones de dominio. Estas herramientas forman la base para el estudio de ecuaciones más avanzadas, como las que aparecen en cálculo y análisis real, y garantizan que el razonamiento matemático se mantenga preciso y confiable.
