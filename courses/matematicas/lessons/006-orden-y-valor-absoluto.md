---
schemaVersion: 1
id: 68a37cb0-14af-4649-ad2d-ea551e0d4e8f
sequence: 6
course: matematicas
stepId: orden-y-valor-absoluto
title: Orden, intervalos y valor absoluto
publishedAt: 2026-12-30T10:26:53.293Z
generationDate: 2026-12-30
summary: En esta lección se introduce la noción de orden en la recta real, se
  describen los distintos tipos de intervalos, se define el valor absoluto como
  distancia a cero y se demuestra la desigualdad triangular. Además se resuelve
  e interpreta una desigualdad del tipo |x−a|<r, relacionando su solución con un
  intervalo abierto.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v7
  contextHash: 64c88cd5d783d5fed2d513640efde4a71db4ab41db69368c7198d0ea307dadd3
---

## Contexto y fundamentos

El estudio de la recta real requiere comprender cómo los números se sitúan respecto a un origen y cómo comparar magnitudes. Las lecciones anteriores ampliaron los conjuntos numéricos desde los naturales hasta los irracionales, estableciendo la completitud de ℝ. Para interpretar desigualdades en ℝ es necesario disponer de una medida de distancia entre puntos y de una notación que describa subconjuntos continuos. El objetivo de la presente lección es interpretar geométricamente las desigualdades mediante intervalos y el valor absoluto, de manera que el alumno pueda traducir una expresión algebraica como |x−a|<r en una región del eje real.

## Desarrollo

### Definición de orden y intervalos

En ℝ se define una relación total de orden ≤ que satisface reflexividad, antisimetía, transitividad y totalidad. Dado a,b∈ℝ, la notación a<b significa a≤b y a≠b. Con esta relación se describen los intervalos:

- **Abierto** (a,b)= {x∈ℝ | a<x<b}
- **Cerrado** [a,b]= {x∈ℝ | a≤x≤b}
- **Semiabierto** (a,b]= {x∈ℝ | a<x≤b}
- **Semiabierto** [a,b)= {x∈ℝ | a≤x<b}

Los extremos a y b pueden ser finitos o infinitos; cuando uno es ±∞ se emplean notaciones como (a,∞) o (−∞,b]. Los intervalos representan subconjuntos conexos de ℝ y, geométricamente, segmentos de la recta que pueden incluir o excluir sus extremos.

### Valor absoluto y distancia

El valor absoluto de un número real x se define por

|x| = { x, si x≥0 ; −x, si x<0 }.

Esta definición implica que |x|≥0 y que |x|=0 ⇔ x=0. Además, para cualesquiera a,b∈ℝ se tiene

|a−b| = distancia entre los puntos a y b en la recta real.

La igualdad se interpreta como la longitud del segmento que une a y b, sin importar el orden de los puntos. Por lo tanto, |a−b|=|b−a|.

### Propiedades básicas del valor absoluto

Para todo x,y∈ℝ se verifican:

1. |x| ≥ 0 y |x|=0 ⇔ x=0.
2. |−x| = |x|.
3. |xy| = |x|·|y|.
4. |x/y| = |x|/|y|, siempre que y≠0.
5. |x| ≤ r ⇔ −r ≤ x ≤ r, con r≥0.

**Demostración de la propiedad 5.** Si |x| ≤ r y r≥0, por definición de valor absoluto se tiene −r ≤ x ≤ r. Recíprocamente, si −r ≤ x ≤ r, entonces |x| ≤ r.

### Desigualdad triangular

**Enunciado.** Para todo a,b,c∈ℝ se cumple

|a−c| ≤ |a−b| + |b−c|.

**Demostración.** Partimos de la identidad algebraica

(a−c) = (a−b) + (b−c).

Aplicando la desigualdad triangular del valor absoluto, que establece |u+v| ≤ |u|+|v| para cualesquiera u,v∈ℝ, obtenemos

|a−c| = |(a−b)+(b−c)| ≤ |a−b| + |b−c|.

El paso utiliza la propiedad de la norma |·| en ℝ. La desigualdad es estricta cuando los términos (a−b) y (b−c) tienen el mismo signo; si sus signos son opuestos, la igualdad puede alcanzarse.

**Alcance.** La desigualdad triangular es válida para cualquier tripleta de números reales y constituye la base para muchas estimaciones en análisis. No depende de la finitud ni de la positividad de los argumentos; sin embargo, la igualdad se verifica únicamente cuando (a−b)(b−c)≥0.

### Resolución e interpretación de |x−a|<r

Sea a∈ℝ y r>0. Consideremos la desigualdad

|x−a| < r.

**Hipótesis.** r debe ser estrictamente positivo; si r≤0 el conjunto solución sería vacío o, en el caso r=0, el punto x=a.

**Transformación algebraica.** Por la definición de valor absoluto, la desigualdad equivale a dos condiciones simultáneas:

−r < x−a < r.

Sumando a a cada parte se obtiene

a−r < x < a+r.

Por lo tanto, el conjunto de soluciones es el intervalo abierto (a−r, a+r).

**Ejemplo completo.** Resolver |x−3| < 2.

1. Identificar a=3 y r=2 (r>0, condición satisfecha).
2. Aplicar la transformación: −2 < x−3 < 2.
3. Sumar 3: 1 < x < 5.
4. El conjunto solución es (1, 5).

Interpretación geométrica: en la recta real, todos los puntos cuya distancia a 3 es menor que 2 forman el segmento abierto entre 1 y 5. El punto 3 es el centro del intervalo y r representa el radio.

**Contraejemplo que muestra la necesidad de r>0.** Considere la desigualdad |x−4| < 0. La condición r>0 no se cumple; la única solución posible sería |x−4|<0, pero |·| es siempre no negativa, de modo que no existe x que satisfaga la desigualdad. Si la desigualdad fuera ≤ 0, la solución sería el punto único x=4. Este ejemplo ilustra que el signo de r determina si el conjunto solución es vacío, un punto o un intervalo abierto.

**Relación con la distancia.** La desigualdad |x−a|<r expresa exactamente que la distancia entre x y a es menor que r. Por lo tanto, cualquier desigualdad de esta forma se puede visualizar como un “vecindario abierto” de radio r alrededor del punto a.

**Extensión a desigualdades no estrictas.** Si la desigualdad es ≤ r, el proceso es análogo y el conjunto solución es el intervalo cerrado [a−r, a+r]. La inclusión de los extremos corresponde a permitir que la distancia sea exactamente r.

**Aplicación a la desigualdad triangular.** Tomando b como punto intermedio entre a y c, la desigualdad |a−c| ≤ |a−b|+|b−c| se interpreta como la afirmación de que la distancia directa entre a y c no excede la suma de las distancias a través de cualquier punto intermedio b.

## Cierre

Se ha establecido el orden total en ℝ y se ha formalizado la descripción de intervalos mediante desigualdades. El valor absoluto se ha identificado con la distancia a cero, lo que permite interpretar cualquier expresión |x−a|<r como un intervalo abierto centrado en a. La desigualdad triangular ha proporcionado el fundamento para comparar distancias indirectas y directas. Estas herramientas son esenciales para el estudio posterior de funciones continuas, límites y métricas en espacios más generales, y permiten traducir problemas algebraicos en razonamientos geométricos sobre la recta real.
