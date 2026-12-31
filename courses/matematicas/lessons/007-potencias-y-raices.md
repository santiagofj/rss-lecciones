---
schemaVersion: 1
id: c90c57bc-179e-458e-a8d4-c5048ad3237f
sequence: 7
course: matematicas
stepId: potencias-y-raices
title: Potencias, raíces y reglas de los exponentes
publishedAt: 2026-12-31T10:25:17.576Z
generationDate: 2026-12-31
summary: Se presentan las definiciones formales de potencia con exponentes
  enteros y racionales, se establecen las reglas de los exponentes, se introduce
  la raíz principal y se demuestra que √(x²)=|x|, indicando claramente los
  dominios de validez y los razonamientos subyacentes.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v7
  contextHash: 6392f4f71475844a3d070823fecbb1d652d24971da91d815f8bf40275616f9de
---

## Contexto y fundamentos

En el estudio de los números reales, la noción de potencia permite describir de forma compacta iteraciones de multiplicación y, mediante su extensión, raíces y fracciones de exponentes. Antes de introducir las reglas, es necesario recordar los conceptos que ya se han construido: los números racionales, el orden en la recta real, el valor absoluto y la noción de igualdad de expresiones mediante razonamientos algebraicos. Estas ideas garantizan que las operaciones que se presentarán sean coherentes con la estructura del cuerpo ℝ. El objetivo de esta lección es deducir sistemáticamente las reglas de los exponentes y precisar los dominios en los que son válidas, con especial atención a la raíz principal y a la igualdad √(x²)=|x|. Se trabajará con ejemplos completos que evidencian cada paso del razonamiento, diferenciando entre evidencia empírica y demostración general.

## Desarrollo

### Definición de potencia con exponente entero

Sea **a** un número real y **n** un entero positivo. Se define

```
aⁿ = a·a·…·a   (n factores)
```

Con la convención de que a⁰ = 1 para todo a≠0. Para exponentes negativos se define

```
a⁻ⁿ = 1 / aⁿ   (n>0, a≠0)
```

Estas definiciones requieren que la base sea distinta de cero cuando el exponente es negativo, pues la división por cero no está definida en ℝ.

### Reglas de los exponentes para enteros

A partir de la definición anterior se pueden deducir, mediante sustitución y propiedades de la multiplicación, las siguientes reglas, siempre bajo las condiciones explícitas indicadas:

1. **Producto de potencias con misma base**
   
   Si m y n son enteros y a≠0 cuando alguno es negativo, entonces
   
   ```
a^m · a^n = a^{m+n}
   ```
   
   *Demostración*: Escriba cada potencia como producto de m y n factores de a, luego agrupe los factores. La condición a≠0 garantiza la validez cuando m o n son negativos, pues cada factor 1/a aparece en la forma recíproca.

2. **Potencia de una potencia**
   
   ```
   (a^m)^n = a^{m·n}
   ```
   
   *Demostración*: Reemplace a^m por su producto de m factores y repita n veces. El recuento total de factores es m·n. La condición a≠0 es necesaria si m o n son negativos.

3. **Cociente de potencias con misma base**
   
   ```
   a^m / a^n = a^{m-n}
   ```
   
   *Demostración*: Multiplique numerador y denominador por a^{-n} y aplique la regla del producto. Se requiere a≠0 para evitar división por cero.

4. **Potencia de un producto**
   
   ```
   (ab)^n = a^n b^n
   ```
   
   *Demostración*: Expandir (ab)^n como producto de n factores ab y reordenar usando la conmutatividad y asociatividad de la multiplicación. No se necesita restricción sobre a o b, salvo que n sea negativo, en cuyo caso ambos deben ser distintos de cero para que (ab)^{-n}=1/(ab)^n esté bien definido.

5. **Potencia de un cociente**
   
   ```
   (a/b)^n = a^n / b^n
   ```
   
   *Demostración*: Aplicar la regla anterior al cociente considerado como producto a·b^{-1}. Se requiere b≠0 y, si n<0, también a≠0.

### Extensión a exponentes racionales

Un número racional **r** se escribe como p/q con p∈ℤ, q∈ℕ, q>0. Se define la potencia a^{p/q} para **a>0** mediante la raíz principal:

```
a^{p/q} = \sqrt[q]{a^{p}} = (\sqrt[q]{a})^{p}
```

La condición a>0 es esencial porque la raíz q‑ésima principal sólo está definida en ℝ para radicandos positivos cuando q es par; si q es impar, la raíz existe para todo a, pero la definición elegida mantiene la coherencia con la notación de exponentes racionales y evita ambigüedades de signo.

Con esta definición se pueden verificar que las reglas 1‑5 continúan siendo válidas siempre que todas las bases involucradas sean positivas (o distintas de cero cuando el exponente es negativo). Por ejemplo, para a>0 y r₁=p₁/q₁, r₂=p₂/q₂ se tiene

```
a^{r₁}·a^{r₂}=a^{r₁+r₂}
```

porque

```
a^{p₁/q₁}·a^{p₂/q₂}=\sqrt[q₁]{a^{p₁}}·\sqrt[q₂]{a^{p₂}}
```

y al expresar ambos radicandos con un denominador común q₁q₂ se llega a a^{(p₁q₂+p₂q₁)/(q₁q₂)}.

### Definición de raíz principal

Para n∈ℕ, n≥2, la **raíz n‑ésima principal** de un número real a≥0 se denota \sqrt[n]{a} y se define como el único número b≥0 tal que b^{n}=a. La unicidad proviene del hecho de que la función f(b)=b^{n} es estrictamente creciente en [0,∞). Cuando a<0 y n es impar, se define la raíz n‑ésima como el único número real b tal que b^{n}=a; sin embargo, en el contexto de exponentes racionales se conserva la convención de trabajar con a>0 para evitar cambios de signo inesperados.

### Demostración de \sqrt{x^{2}} = |x|

**Hipótesis**: x∈ℝ.

**Definición**: |x| = x si x≥0, y |x| = -x si x<0.

**Demostración**:
1. Considere el número no negativo y^{2}=x^{2}. Por definición de valor absoluto, |x|≥0.
2. Si x≥0, entonces x^{2}= (|x|)^{2} y, por la unicidad de la raíz principal, \sqrt{x^{2}} = |x|.
3. Si x<0, entonces |x| = -x>0 y (|x|)^{2}=(-x)^{2}=x^{2}. De nuevo, la raíz principal de x^{2} es el número no negativo cuyo cuadrado es x^{2}, es decir |x|.
4. En ambos casos se concluye \sqrt{x^{2}} = |x|.

**Alcance**: La igualdad es válida para todo número real x. No se extiende a radicandos negativos porque la raíz cuadrada principal no está definida en ℝ para argumentos <0.

### Ejemplos completos

**Ejemplo 1**: Calcular 8^{2/3}.

1. Escriba 8^{2/3}=\sqrt[3]{8^{2}}.
2. 8^{2}=64.
3. La raíz cúbica de 64 es 4, pues 4^{3}=64.
4. Resultado: 8^{2/3}=4.

**Ejemplo 2**: Verificar la regla (a^{m})^{n}=a^{mn} con a=5, m=-2, n=3.

1. a^{m}=5^{-2}=1/5^{2}=1/25.
2. (a^{m})^{n}=(1/25)^{3}=1/25^{3}=1/15625.
3. a^{mn}=5^{(-2)·3}=5^{-6}=1/5^{6}=1/15625.
4. Los dos resultados coinciden, confirmando la regla bajo la condición a≠0.

**Ejemplo 3**: Demostrar que \sqrt[4]{16}=2 y que \sqrt{(-3)^{2}}=| -3 | =3.

1. 16=2^{4}, por lo que la raíz cuarta principal es 2.
2. (-3)^{2}=9. La raíz cuadrada principal de 9 es 3, que coincide con el valor absoluto de -3.

Estos ejemplos ilustran cómo aplicar las definiciones y reglas, respetando siempre los dominios de validez indicados.

### Observaciones sobre los dominios

- Para exponentes enteros negativos, la base debe ser distinta de cero.
- Para exponentes racionales p/q con q par, la base debe ser estrictamente positiva.
- La raíz principal está definida únicamente para radicandos no negativos; cuando el radicando es negativo y el índice es impar, la raíz es real pero no se considera la *principal* en la convención utilizada para exponentes racionales.

### Relación con conceptos previos

El valor absoluto, introducido en la lección sobre orden, aparece como el resultado de la raíz cuadrada de un cuadrado. Asimismo, la noción de igualdad mediante productos cruzados, empleada en la lección de fracciones equivalentes, subyace en la demostración de la regla de cociente de potencias.

---

## Cierre

Se ha establecido una base formal para trabajar con potencias de exponentes enteros y racionales, se han demostrado las reglas de los exponentes con sus condiciones de validez y se ha justificado la igualdad √(x²)=|x| mediante la unicidad de la raíz principal. Estos resultados permiten manipular expresiones algebraicas de forma rigurosa y sirven como fundamento para el desarrollo posterior de funciones exponenciales y logarítmicas, donde la extensión a exponentes reales y complejos requerirá conceptos adicionales de continuidad y derivación.
