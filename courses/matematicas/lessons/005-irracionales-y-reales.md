---
schemaVersion: 1
id: 9c2342b7-eacc-4929-ab46-952d8fc3fe1d
sequence: 5
course: matematicas
stepId: irracionales-y-reales
title: Irracionales y la recta real
publishedAt: 2026-12-29T10:38:19.330Z
generationDate: 2026-12-29
summary: Explicación de por qué los números racionales no cubren todas las
  longitudes, demostración de la irracionalidad de √2 y relación con la
  completitud de la recta real.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v7
  contextHash: 4d996bf020e12198073a06a0079173a0781c7abe0ec3ff4a9b185bfe4737ced7
---

## Contexto y fundamentos

El conjunto \(\mathbb{Q}\) de los números racionales, definido como cocientes \(a/b\) con \(a\in\mathbb{Z}\) y \(b\in\mathbb{N}\), es denso en la recta real: entre cualesquiera dos reales existen infinitos racionales. Esta propiedad sugiere que \(\mathbb{Q}\) podría ser suficiente para describir cualquier longitud. Sin embargo, la construcción geométrica de un cuadrado unitario muestra que la longitud de su diagonal no se puede expresar como un número racional. La imposibilidad de representar esa longitud dentro de \(\mathbb{Q}\) lleva a la introducción de los números irracionales y, a su vez, a la necesidad de un conjunto de números que sea completo, es decir, que no presente “huecos”. El objetivo de esta lección es demostrar formalmente la irracionalidad de \(\sqrt{2}\) mediante reducción al absurdo, contrastar la densidad de los racionales con la ausencia de huecos en los reales, y explicar cómo estos resultados fundamentan la completitud de la recta real.

## Desarrollo

### Densidad de los racionales

La densidad de \(\mathbb{Q}\) se formula así: para cualesquiera reales \(x<y\) existe \(r\in\mathbb{Q}\) tal que \(x<r<y\). La prueba utiliza la propiedad arquimediana: dado \(x<y\) el número \(n=\lceil 1/(y-x)\rceil\) pertenece a \(\mathbb{N}\). Entonces \(k=\lfloor nx\rfloor+1\) satisface \(x<k/n<y\) y \(k/n\) es racional. Por ejemplo, entre \(0.7\) y \(0.8\) tomamos \(n=10\), \(k=8\) y obtenemos \(8/10=4/5=0.8\) que se aproxima al límite superior; con \(k=7\) se tiene \(7/10=0.7\). De manera similar, siempre se puede construir un racional arbitrariamente cercano a cualquier punto real.

### Ausencia de huecos y completitud

La completitud de los reales se expresa mediante el axioma del supremo: todo subconjunto no vacío de \(\mathbb{R}\) que esté acotado superiormente posee un mínimo superior (supremo) que pertenece a \(\mathbb{R}\). Este axioma no se verifica en \(\mathbb{Q}\). Considere el conjunto

```
S = { q ∈ ℚ  |  q² < 2 }
```

El conjunto \(S\) está acotado superiormente (por ejemplo, por \(2\)). En \(\mathbb{R}\) el supremo de \(S\) es \(\sqrt{2}\). Sin embargo, no existe ningún racional cuyo cuadrado sea exactamente \(2\); por tanto, no hay un supremo racional para \(S\). La falta de este supremo indica un “hueco” en \(\mathbb{Q}\). La completitud de \(\mathbb{R}\) elimina esos huecos al añadir los límites de todas las sucesiones de Cauchy, entre ellos los que convergen a \(\sqrt{2}\).

### Demostración de la irracionalidad de \(\sqrt{2}\)

**Hipótesis.** Supongamos, por reducción al absurdo, que \(\sqrt{2}\) es racional. Entonces existen enteros coprimos \(a,b\) con \(b>0\) tales que

```
√2 = a / b
```

**Paso 1.** Elevar al cuadrado ambas partes produce

```
a² = 2 b²
```

De aquí se deduce que \(a²\) es par, pues es múltiplo de \(2\). En los números enteros, si el cuadrado de un número es par, entonces el número mismo es par (propiedad demostrada previamente en la lección sobre enteros). Por lo tanto, \(a\) es par y puede escribirse como \(a = 2k\) con \(k\in\mathbb{Z}\).

**Paso 2.** Sustituir \(a=2k\) en la igualdad anterior:

```
(2k)² = 2 b²  →  4k² = 2 b²  →  b² = 2 k²
```

Nuevamente, \(b²\) es par, lo que implica que \(b\) es par.

**Paso 3.** Si tanto \(a\) como \(b\) son pares, comparten al menos el factor \(2\), lo que contradice la suposición de que \(a\) y \(b\) son coprimos.

**Conclusión.** La hipótesis de que \(\sqrt{2}\) sea racional lleva a una contradicción; por lo tanto, \(\sqrt{2}\) es irracional.

**Observación sobre la hipótesis.** La condición de que la fracción \(a/b\) esté en su forma reducida es esencial. Si se permitiera una fracción no reducida, la conclusión de que \(a\) y \(b\) son ambos pares no sería contradictoria, porque podrían compartir factores comunes. La reducción garantiza que la contradicción sea real.

### Consecuencias para la recta real

La irracionalidad de \(\sqrt{2}\) muestra explícitamente que existen puntos de la recta que no pueden asociarse a ningún número racional. La recta real se modela entonces como el conjunto \(\mathbb{R}=\mathbb{Q}\cup\mathbb{I}\), donde \(\mathbb{I}\) denota los irracionales. Además, los irracionales son también densos: entre cualesquiera dos reales existen infinitos irracionales. Por ejemplo, entre \(1.4\) y \(1.5\) el número \(1.41421356…=\sqrt{2}\) se ubica, y también \(1.4142\) (aproximación truncada) pertenece a \(\mathbb{Q}\) pero se acerca arbitrariamente al irracional.

Esta densidad dual permite que la recta real sea continua: no hay brechas ni intervalos vacíos. En análisis posterior, la completitud será utilizada para definir límites, continuidad y derivadas. La diagonal del cuadrado unitario, cuya longitud es \(\sqrt{2}\), constituye un caso concreto que ilustra cómo la geometría requiere los irracionales para describir exactamente todas las magnitudes.

### Resumen de la argumentación

1. Los racionales son densos pero carecen de supremos para ciertos subconjuntos acotados.
2. La reducción al absurdo demuestra que \(\sqrt{2}\) no pertenece a \(\mathbb{Q}\).
3. La existencia de \(\sqrt{2}\) y de otros irracionales llena los huecos de \(\mathbb{Q}\) y justifica el axioma de completitud de \(\mathbb{R}\).
4. La recta real, al ser completa, sirve como modelo único para medir longitudes sin ambigüedades.

Con estos resultados, el estudiante comprende por qué el conjunto de los racionales no basta para describir todas las longitudes y cómo la ampliación a los reales garantiza la ausencia de huecos.

## Cierre

La demostración de la irracionalidad de \(\sqrt{2}\) y el análisis de la densidad versus la completitud establecen una distinción fundamental entre \(\mathbb{Q}\) y \(\mathbb{R}\). Mientras que los racionales permiten aproximaciones arbitrarias, sólo los reales, al incorporar los irracionales, ofrecen una línea sin interrupciones que soporta el desarrollo de cálculo, análisis y geometría avanzada. Este entendimiento será esencial en los capítulos posteriores, donde se estudiarán límites, continuidad y la construcción de los números reales a partir de sucesiones de Cauchy.
