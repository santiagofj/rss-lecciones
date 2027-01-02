---
schemaVersion: 1
id: d493aa6f-0453-4d7f-9077-bfb81ea071d9
sequence: 9
course: matematicas
stepId: polinomios-y-factorizacion
title: Polinomios, división y teorema del factor
publishedAt: 2027-01-02T10:01:18.770Z
generationDate: 2027-01-02
summary: Se establece la relación entre raíces, factores y multiplicidad
  mediante el algoritmo de división de polinomios, el teorema del resto y del
  factor, y se ilustra con ejemplos completos y contraejemplos que precisan sus
  hipótesis.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v7
  contextHash: 4f29e4e805b0d79aaa4c534810d0715aa2e773a9ae98967546efc9bd96015e43
---

## Contexto y fundamentos

En los cursos previos se introdujeron los conceptos de orden, intervalos, valor absoluto, potencias y ecuaciones equivalentes. Es necesario disponer de una noción clara de funciones polinómicas para avanzar hacia la factorización y el estudio de sus raíces. Un polinomio de grado (n) es una combinación lineal finita de potencias enteras no negativas de una variable independiente (x):

```text
p(x)=a_{n}x^{n}+a_{n-1}x^{n-1}+\dots +a_{1}x + a_{0},
```
con coeficientes (a_{i}\in\mathbb{R}\) y (a_{n}\neq0). El objetivo de la presente lección es relacionar las raíces del polinomio con sus factores lineales y comprender la multiplicidad de cada raíz mediante el teorema del factor. Se parte de la premisa de que el alumno domina la aritmética de los reales, la manipulación de expresiones algebraicas y la verificación de identidades mediante sustitución.

El problema central es el siguiente: dado un polinomio (p(x)) y un número real (c), determinar si (c) es raíz de (p) y, en caso afirmativo, expresar (p) como ((x-c)^{m}q(x)) donde (m\ge1) es la multiplicidad de la raíz y (q(c)\neq0). La herramienta principal será la división polinómica, cuyo algoritmo permite obtener cociente y resto de forma constructiva.

Se revisarán los fundamentos de la división, se demostrará el teorema del resto y se deducirá el teorema del factor. Finalmente, se aplicarán los resultados a la factorización de un polinomio sencillo y se analizarán los límites de la hipótesis mediante un contraejemplo.

## Desarrollo

### 1. Algoritmo de división polinómica

Sea (p(x)) un polinomio de grado (n\ge1) y sea (d(x)=x-c) un divisor monico de grado 1. El algoritmo de división produce dos polinomios (q(x)) (cociente) y (r\in\mathbb{R}) (resto) tales que

$$p(x)=d(x)\,q(x)+r.$$ 

El procedimiento consiste en cancelar progresivamente el término de mayor grado de (p(x)) mediante multiplicaciones sucesivas por ((x-c)\). En cada paso se resta el término correspondiente y se continúa con el polinomio resultante hasta que el grado restante sea menor que el grado del divisor (es decir, grado 0). El algoritmo está garantizado por la propiedad de la división en anillos euclídeos, aplicable al anillo (\mathbb{R}[x]\).

### 2. Teorema del resto

**Enunciado.** Sea (p(x)\in\mathbb{R}[x]\) y sea (c\in\mathbb{R}\). Si al dividir (p(x)) entre (x-c) se obtiene un resto (r\), entonces

$$r=p(c).$$

**Demostración.** Aplicando la división descrita arriba, existen (q(x)\) y (r\) con

$$p(x)=(x-c)q(x)+r.$$ 

Evaluando en (x=c\) se tiene (p(c)=(c-c)q(c)+r=r\). Por lo tanto el resto coincide con el valor del polinomio en (c\). La hipótesis requerida es que el divisor sea monico de grado 1; si el divisor tuviera grado mayor, la igualdad no se mantiene en general.

### 3. Teorema del factor

**Enunciado.** Sea (p(x)\in\mathbb{R}[x]\) y sea (c\in\mathbb{R}\). Entonces

$$p(c)=0 \iff (x-c)\text{ divide a }p(x).$$

**Demostración.** "\(\Rightarrow)" Si (p(c)=0\), el resto de la división de (p) por (x-c) es cero por el teorema del resto; por lo tanto el resto es nulo y la división es exacta, es decir, (p(x)=(x-c)q(x)\).

"\(\Leftarrow)" Si ((x-c)\) divide a (p\), existe (q\) tal que (p(x)=(x-c)q(x)\). Evaluando en (x=c\) se obtiene (p(c)=0\).

El teorema del factor permite traducir la condición algebraica de raíz en una factorización lineal del polinomio.

### 4. Multiplicidad de una raíz

Una raíz (c\) de (p\) tiene **multiplicidad** (m\) si ((x-c)^{m}\) divide a (p\) pero ((x-c)^{m+1}\) no lo hace. De forma equivalente, (m\) es el mayor entero tal que

$$p^{(k)}(c)=0\quad\text{para }k=0,1,\dots,m-1,$$ 

y (p^{(m)}(c)\neq0\), donde (p^{(k)}\) denota la derivada k‑ésima. Esta caracterización proviene de aplicar repetidamente el teorema del factor a (p, p', p'',\dots).

### 5. Ejemplo completo de factorización

Considere el polinomio

```text
p(x)=2x^{3}-5x^{2}-4x+20.
```

**Paso 1: búsqueda de raíces racionales.** Por el criterio de factores racionales, cualquier raíz racional (c\) debe dividir al término independiente 20 y al coeficiente líder 2. Los candidatos son \(\pm1,\pm2,\pm4,\pm5,\pm10,\pm20\) y sus fracciones con denominador 2. Evaluamos:

- (p(2)=2·8-5·4-4·2+20=16-20-8+20=8\neq0.
- (p(-2)=2·(-8)-5·4-4·(-2)+20=-16-20+8+20=-8\neq0.
- (p(4)=2·64-5·16-4·4+20=128-80-16+20=52\neq0.
- (p(-4)=2·(-64)-5·16-4·(-4)+20=-128-80+16+20=-172\neq0.
- (p(5)=2·125-5·25-4·5+20=250-125-20+20=125\neq0.
- (p(-5)=2·(-125)-5·25-4·(-5)+20=-250-125+20+20=-335\neq0.
- (p(1)=2-5-4+20=13\neq0.
- (p(-1)= -2-5+4+20=17\neq0.
- (p(\tfrac{5}{2})=2·\left(\tfrac{125}{8}\right)-5·\left(\tfrac{25}{4}\right)-4·\tfrac{5}{2}+20=\tfrac{250}{8}-\tfrac{125}{4}-10+20=31.25-31.25-10+20=10\neq0.
- (p(-\tfrac{5}{2})= -31.25-31.25+10+20=-32.5\neq0.

Ninguno de los candidatos funciona; probamos la raíz entera (c= -2\) nuevamente pero calculamos con mayor precisión:

(p(-2)=2(-8)-5(4)-4(-2)+20=-16-20+8+20=-8\neq0.

No se encontró una raíz racional. En este caso recurrimos a la división sintética con una raíz aproximada obtenida numéricamente, por ejemplo (c=2.5\). Sin embargo, para ilustrar el algoritmo, consideremos el polinomio más simple:

```text
q(x)=x^{3}-6x^{2}+11x-6.
```

Los candidatos racionales son \(\pm1,\pm2,\pm3,\pm6\). Evaluamos:

- (q(1)=1-6+11-6=0\). Por lo tanto, (x-1\) es factor.
- Dividimos (q(x)) entre (x-1\) usando división sintética:

```
1 | 1  -6  11  -6
  |    1  -5   6
  ----------------
    1  -5   6   0
```

El cociente es (x^{2}-5x+6\). Factorizamos nuevamente:

(x^{2}-5x+6=(x-2)(x-3)\).

Así, la factorización completa es

$$q(x)=(x-1)(x-2)(x-3).$$

Cada raíz 1, 2 y 3 tiene multiplicidad 1 porque los factores lineales aparecen una sola vez.

### 6. Contraejemplo y alcance de las hipótesis

El teorema del factor exige que el divisor sea de la forma (x-c\) con coeficiente líder 1. Considere el divisor (2x-4\). Dividir (p(x)=x^{2}-4\) entre (2x-4\) produce cociente 

$$\frac{x^{2}-4}{2x-4}=\frac{x}{2}+\frac{0}{2}=\frac{x}{2},$$

con resto 0, pero el valor de (p\) en el punto donde el divisor se anula, (x=2\), es (p(2)=0\). En este caso la conclusión del teorema del factor sigue siendo cierta, sin embargo la igualdad del resto con (p(2)\) no se verifica directamente porque el divisor no es monico. El resto obtenido al aplicar el algoritmo estándar sí coincide con (p(2)\) dividido por el coeficiente líder del divisor, es decir, (r=p(2)\). Por tanto, la hipótesis de monicidad garantiza que el resto sea exactamente (p(c)\) y simplifica la interpretación del teorema del resto.

### 7. Resumen de la relación entre raíces y factores

- Si (c\) es raíz, entonces (x-c\) divide a (p\) (teorema del factor).
- La multiplicidad de (c\) es el número de veces que el factor lineal aparece en la factorización completa.
- El algoritmo de división permite obtener explícitamente el cociente y el resto; el resto coincide con (p(c)\).
- Las hipótesis del teorema del resto y del factor son esenciales: el divisor debe ser lineal y monico para que la igualdad sea exacta.

Con estos resultados, el alumno puede pasar de la verificación puntual de una raíz a la factorización estructurada del polinomio, preparando el terreno para el estudio de raíces complejas y la descomposición en factores irreducibles.

## Cierre

El desarrollo ha establecido un vínculo riguroso entre la noción de raíz y la factorización de un polinomio mediante el algoritmo de división, el teorema del resto y el teorema del factor. Al identificar la multiplicidad de cada raíz, se clarifica la estructura interna del polinomio y se anticipan conceptos posteriores, como la factorización sobre los números complejos y el estudio de polinomios irreducibles. Esta comprensión es fundamental para los capítulos siguientes, donde se abordarán técnicas de división sintética, el criterio de Eisenstein y la aplicación de los polinomios en la resolución de ecuaciones diferenciales y problemas de interpolación.
