---
schemaVersion: 1
id: 31d74a73-62ed-41f4-9f9d-0755a19bd4f0
sequence: 3
course: matematicas
stepId: enteros-y-divisibilidad
title: Enteros, divisibilidad y algoritmo de Euclides
publishedAt: 2026-12-27T09:57:15.570Z
generationDate: 2026-12-27
summary: En esta lección se introduce la extensión de los números naturales a
  los enteros, se define formalmente la divisibilidad, se prueban las
  propiedades básicas del máximo común divisor y se desarrolla el algoritmo de
  Euclides con el cálculo completo del MCD de 252 y 105.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v7
  contextHash: ce5a10fd1a5d4f85151c003e87237dff2690de9a09c5f4ade0c36dc304b181b0
---

## Contexto y fundamentos

Para poder trabajar con ecuaciones lineales y con la noción de resto en una división, los números naturales **ℕ = {0,1,2,…}** resultan insuficientes. La ausencia de elementos negativos impide expresar soluciones como *x = 5 – 8* o describir la idea de que dos números pueden dividirse entre sí sin producir un resto negativo. Por esta razón, en la teoría de números se introduce el conjunto de los **enteros** **ℤ**, que contiene a los naturales y a sus opuestos.

El paso de **ℕ** a **ℤ** se construye a partir de pares ordenados de naturales 

```
(a,b)  con  a,b∈ℕ
```

interpretados como la diferencia formal *a – b*. Dos pares 

```
(a,b)  y  (c,d)
```

representan el mismo entero si y solo si *a + d = b + c*. El conjunto de clases de equivalencia bajo esta relación se identifica con **ℤ**. En la práctica, basta con aceptar los símbolos **…,-3,-2,-1,0,1,2,3,…** y la regla de que *(-a) = 0 – a*.

Una vez disponible **ℤ**, se puede formalizar la noción de **divisibilidad**: para *a,b∈ℤ*, decimos que *a* divide a *b* (escribimos *a∣b*) si existe *k∈ℤ* tal que *b = a·k*. Esta definición incluye los casos en que *a* o *b* son negativos; la relación de divisibilidad es independiente del signo, pues *a∣b* implica *(-a)∣b* y *a∣(-b)*.

El estudio de la divisibilidad conduce al concepto de **máximo común divisor** (MCD). Dado *a,b∈ℤ* no simultáneamente cero, el conjunto de sus divisores comunes es finito y posee un mayor elemento respecto al orden de magnitud absoluta. El MCD, denotado *mcd(a,b)*, es ese divisor común de mayor valor absoluto. Su existencia y unicidad (hasta signo) dependen de propiedades elementales de los enteros que se demuestran a continuación.

El algoritmo de Euclides permite calcular *mcd(a,b)* mediante una sucesión de divisiones con resto. Su validez se basa en la conservación del conjunto de divisores comunes al pasar de *(a,b)* a *(b, r)*, donde *r* es el resto de la división euclídea de *a* entre *b*. Esta conservación será demostrada en la sección de desarrollo, seguida de un ejemplo completo con los números 252 y 105.

## Desarrollo

#### 1. Construcción de los enteros a partir de los naturales

Definición 1 (Enteros). Sea **ℕ** el conjunto de los naturales. Consideremos el conjunto 

```
ℕ×ℕ = {(a,b) | a∈ℕ, b∈ℕ}
```

Definimos una relación de equivalencia **≈** en **ℕ×ℕ** mediante

```
(a,b) ≈ (c,d)  ⇔  a + d = b + c.
```

Demostración de que **≈** es una relación de equivalencia:

- **Reflexividad**: (a,b) ≈ (a,b) porque a + b = b + a.
- **Simetría**: Si (a,b) ≈ (c,d) entonces a + d = b + c, lo que implica c + b = d + a, es decir, (c,d) ≈ (a,b).
- **Transitividad**: Si (a,b) ≈ (c,d) y (c,d) ≈ (e,f), entonces a + d = b + c y c + f = d + e. Sumando ambas ecuaciones y simplificando se obtiene a + f = b + e, de modo que (a,b) ≈ (e,f).

El conjunto de clases de equivalencia bajo **≈** se denota **ℤ** y se escribe *[a,b]* para la clase de (a,b). La notación habitual identifica *[a,0]* con *a* y *[0,b]* con *-b*. La operación de suma se define por

```
[a,b] + [c,d] = [a + c , b + d]
```

y la multiplicación por

```
[a,b]·[c,d] = [ac + bd , ad + bc].
```

Con estas operaciones, **ℤ** es un anillo conmutativo, unidad 1 = [1,0] y elemento neutro 0 = [0,0]. Todas las propiedades habituales de la suma y el producto se verifican mediante cálculos elementales en **ℕ**. Esta construcción muestra que los enteros surgen de manera lógica a partir de los naturales.

#### 2. Definición formal de divisibilidad

Definición 2 (Divisibilidad). Dados *a,b∈ℤ*, decimos que *a* divide a *b* (escribimos *a∣b*) si existe *k∈ℤ* tal que *b = a·k*.

Hipótesis: *a* y *b* son enteros arbitrarios.

Conclusión: La relación *∣* es reflexiva (*a∣a* pues a = a·1), transitiva (si *a∣b* y *b∣c* entonces *a∣c* porque c = b·m = a·(k·m)), y anti‑simétrica en valor absoluto (si *a∣b* y *b∣a* entonces |a| = |b|). Además, *a∣b* implica *(-a)∣b* y *a∣(-b)* porque *b = a·k* ⇔ *b = (-a)(-k)*.

#### 3. Máximo común divisor y sus propiedades

Definición 3 (MCD). Sea *a,b∈ℤ*, no ambos cero. El conjunto de divisores comunes es

```
D = { d∈ℤ | d∣a  y  d∣b }.
```

El **máximo común divisor** de *a* y *b*, denotado *g = mcd(a,b)*, es el único elemento de *D* que satisface |g| ≥ |d| para todo *d∈D*. La unicidad está garantizada porque si *g₁* y *g₂* cumplen la condición, entonces *g₁∣g₂* y *g₂∣g₁*, lo que implica |g₁| = |g₂|.

Proposición 1 (Existencia de combinación lineal). Para cualesquiera *a,b∈ℤ* existen *x,y∈ℤ* tales que

```
g = mcd(a,b) = a·x + b·y.
```

Esta afirmación es conocida como el **teorema de Bézout**. Su demostración se realiza mediante inducción sobre el número de pasos del algoritmo de Euclides; se omite aquí la demostración completa, pero se señalará que la igualdad se conserva en cada paso del algoritmo.

#### 4. Algoritmo de Euclides

Algoritmo (cálculo del MCD). Dados *a,b∈ℤ* con *a≥b≥0*, se ejecuta el siguiente proceso:

1. Dividir *a* entre *b* obteniendo cociente *q₀* y resto *r₀* con 0 ≤ *r₀* < *b*;
2. Si *r₀ = 0*, el algoritmo termina y *b* es el MCD.
3. En caso contrario, sustituir *a←b*, *b←r₀* y repetir.

**Demostración de corrección**. Sea *r* el resto de la división euclídea *a = b·q + r* con 0 ≤ r < |b|. Un entero *d* divide a *a* y a *b* si y solo si divide a *r*. En efecto, si *d∣a* y *d∣b*, entonces *d∣(a - b·q) = r*. Recíprocamente, si *d∣b* y *d∣r*, entonces *d∣(b·q + r) = a*. Por lo tanto, los conjuntos de divisores comunes de *(a,b)* y *(b,r)* coinciden, y su máximo absoluto también coincide. Repetir el paso conserva el MCD hasta llegar a un resto nulo, momento en que el divisor no nulo restante es precisamente el MCD.

#### 5. Ejemplo completo: cálculo de mcd(252,105)

Aplicamos el algoritmo paso a paso.

```
252 = 105·2 + 42   (q₀=2, r₀=42)
105 = 42·2 + 21    (q₁=2, r₁=21)
42  = 21·2 + 0     (q₂=2, r₂=0)
```

- **Primer paso**: 252 dividido por 105 da cociente 2 y resto 42. Los divisores comunes de 252 y 105 son los mismos que los de 105 y 42.
- **Segundo paso**: 105 dividido por 42 da cociente 2 y resto 21. Ahora los divisores comunes de 105 y 42 coinciden con los de 42 y 21.
- **Tercer paso**: 42 dividido por 21 da resto 0, por lo que el divisor no nulo restante, 21, es el MCD.

Conclusión parcial: *mcd(252,105) = 21*.

Para ilustrar el teorema de Bézout, retrocedemos usando los restos calculados:

1. De la segunda ecuación: *21 = 105 – 42·2*.
2. Sustituimos *42* de la primera ecuación: *42 = 252 – 105·2*.
3. Reemplazando en (1):
   
   *21 = 105 – (252 – 105·2)·2 = 105 – 2·252 + 4·105 = 5·105 – 2·252*.

Así, *21 = (-2)·252 + 5·105*, lo que muestra explícitamente una combinación lineal que produce el MCD, en concordancia con el teorema de Bézout.

#### 6. Contraejemplo y alcance de la hipótesis

Si se omite la condición de que el resto sea estrictamente menor que el divisor, la conservación de los divisores comunes puede fallar. Por ejemplo, si en el primer paso se aceptara un resto *r = 105* (es decir, usar cociente 1 y resto 147), entonces el par *(105,147)* tendría divisores comunes diferentes a los del par original *(252,105)*, y el algoritmo no produciría el MCD. Este contraejemplo subraya la necesidad de la condición *0 ≤ r < |b|* en cada división.

### Resumen del procedimiento

1. Partir de dos enteros positivos *a ≥ b*.
2. Repetir la división euclídea, guardando cocientes y restos.
3. Detenerse cuando el resto sea cero; el divisor en esa etapa es el MCD.
4. Opcionalmente, usar la retro‑substitución para obtener la identidad de Bézout.

Este proceso es finito porque los restos forman una sucesión estrictamente decreciente de valores naturales no negativos.

---

En la práctica, el algoritmo de Euclides sirve como herramienta fundamental para simplificar fracciones, resolver ecuaciones diofánticas y factorizar números mediante la descomposición en primos.

## Cierre

La extensión de los naturales a los enteros permite formular la noción de divisibilidad de forma universal, sin restricciones de signo. A partir de la definición de divisibilidad se construye el concepto de máximo común divisor, cuya existencia y unicidad se fundamentan en propiedades elementales de los enteros. El algoritmo de Euclides, basado en la conservación de los divisores comunes al pasar de *(a,b)* a *(b,r)*, ofrece un método finito y efectivo para calcular el MCD, como se demostró con los números 252 y 105. Además, la retro‑substitución muestra cómo el MCD puede expresarse como combinación lineal de los operandos, cumpliendo el teorema de Bézout. Estas herramientas constituyen la base para posteriores temas de teoría de números, como la factorización, los residuos y la criptografía, y se integran coherentemente en el recorrido del curso, que avanza desde los fundamentos hasta estructuras más avanzadas.
