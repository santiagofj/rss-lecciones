---
schemaVersion: 1
id: 703cafcd-a032-4010-a78b-4cd3d6a56cb5
sequence: 21
course: ia-conceptos-y-usos
stepId: errores-plausibles-y-evidencia
title: Errores plausibles, pruebas y fuentes primarias
publishedAt: 2026-12-08T14:02:52.041Z
generationDate: 2026-12-08
summary: Esta lección muestra cómo identificar respuestas convincentes pero
  erróneas, contrastar versiones incompatibles y validar afirmaciones mediante
  pruebas reproducibles y referencias a fuentes primarias, proporcionando un
  marco metodológico para detectar alucinaciones sin atribuir intenciones al
  modelo.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: 2ebd6fdb9faf0f7f54dd593664bfc31eb7db251a104b09e875f9aef94d583887
---

## Por qué ahora

En la práctica cotidiana de los asistentes de IA, los resultados convincentes pueden ocultar errores sutiles que no se detectan sin una verificación independiente. La capacidad de distinguir información basada en evidencia de afirmaciones sin soporte es esencial para evitar decisiones basadas en alucinaciones del modelo. Además, la auditoría de código y de documentos permite identificar discrepancias entre respuestas conflictivas y establecer una metodología reproducible de validación. Implementar estas competencias ahora fortalece la confianza en sistemas automatizados y reduce riesgos operacionales antes de integrar procesos críticos.

## Explicación y ejemplo

### Concepto de error plausible
Un *error plausible* es una respuesta que parece correcta a primera vista, pero contiene información incorrecta o no verificable. Los modelos de lenguaje generan texto basándose en patrones estadísticos; no consultan bases de datos en tiempo real a menos que se les indique explícitamente. Por ello, pueden producir afirmaciones que coinciden con la forma esperada de una respuesta, aunque carezcan de soporte factual.

### Ejemplo de dos respuestas incompatibles
Supongamos que el alumno consulta al asistente:

> **Consulta:** "¿Cuál es la complejidad temporal del algoritmo de búsqueda binaria en Python y cuál es la salida del siguiente fragmento de código?\n```python\ndef buscar(lista, objetivo):\n    bajo, alto = 0, len(lista) - 1\n    while bajo <= alto:\n        medio = (bajo + alto) // 2\n        if lista[medio] == objetivo:\n            return medio\n        elif lista[medio] < objetivo:\n            bajo = medio + 1\n        else:\n            alto = medio - 1\n    return -1\n\nprint(buscar([1,3,5,7,9], 6))\n```" 

#### Respuesta A (incorrecta pero plausible)
- La complejidad temporal es **O(n)** porque el algoritmo recorre la lista completa.
- La salida del programa es **2**, pues el valor 6 se encuentra en la posición intermedia.

#### Respuesta B (correcta)
- La complejidad temporal del algoritmo de búsqueda binaria es **O(log n)** en el caso promedio y peor.
- El fragmento devuelve **-1**, ya que el número 6 no está presente en la lista y el algoritmo recorre los intervalos hasta agotar la búsqueda.

Ambas respuestas son compatibles con la sintaxis esperada, pero solo la segunda refleja el comportamiento real del código.

### Verificación del fragmento de código
1. **Caso normal**: objetivo presente.
   ```python\nprint(buscar([1,3,5,7,9], 7))  # → 3\n``` 
   La salida esperada es el índice `3` (posición del elemento `7`).
2. **Caso límite**: lista vacía.
   ```python\nprint(buscar([], 1))  # → -1\n``` 
   El algoritmo debe devolver `-1` inmediatamente porque `alto = -1` y la condición `bajo <= alto` es falsa.
3. **Caso límite**: objetivo menor que todos los elementos.
   ```python\nprint(buscar([10,20,30], 5))  # → -1\n``` 
   El bucle termina sin encontrar coincidencias, devolviendo `-1`.

### Verificación documental
Supongamos que el alumno tiene un documento ficticio titulado *"Guía de algoritmos de búsqueda"* que incluye el siguiente pasaje:
> "La búsqueda binaria recorre la mitad del rango en cada iteración, logrando una complejidad de `O(log n)`. Cuando el elemento no está presente, la función devuelve `-1`."
Este pasaje constituye una **fuente primaria** para contrastar la afirmación de la Respuesta A. La ausencia de referencia a una fuente en la Respuesta A indica una alucinación.

### Nomenclatura de alucinaciones
Para describir estos fallos sin atribuir intención al modelo, se pueden usar los siguientes términos:
- **Alucinación factual**: información incorrecta presentada como verídica (ej. complejidad O(n)).
- **Alucinación de salida**: resultado de ejecución de código erróneo (ej. salida 2). 
- **Alucinación sin referencia**: afirmación que no está respaldada por una fuente documental citada.

Al identificar estos tipos, el alumno gana una taxonomía clara para reportar y corregir errores plausibles.

### Proceso de verificación independiente
1. **Reproducir el código** en un entorno controlado y observar la salida.
2. **Analizar la complejidad** mediante razonamiento teórico o herramientas de análisis de algoritmos.
3. **Buscar la fuente primaria** que respalde cada afirmación; si falta, marcarla como alucinación.
4. **Documentar** la discrepancia con evidencia (captura de pantalla, logs, citas).

Este proceso garantiza que cualquier respuesta que parezca convincente sea sometida a una auditoría objetiva antes de su adopción.

### Aplicación a flujos de trabajo automatizados
En sistemas que integran modelos de IA para generar código o decidir acciones, la verificación descrita se inserta como un **paso de validación** antes de la ejecución automática. Si la salida falla la comprobación, el flujo debe detenerse y solicitar intervención humana, siguiendo el patrón de aprobación visto en la lección anterior.

### Resumen del método
- Identificar respuestas incompatibles.
- Ejecutar código y observar casos normales y límite.
- Contrastar afirmaciones con fuentes primarias.
- Categorizar la alucinación según su naturaleza.
- Registrar evidencia y, si es necesario, escalar a revisión humana.

## Práctica

#### Tarea práctica
1. Copie el fragmento de código de la sección anterior en su entorno de desarrollo favorito (por ejemplo, un cuaderno Jupyter o un script Python). Ejecute los tres casos de prueba indicados (valor presente, lista vacía y valor menor que todos los elementos) y anote las salidas reales.
2. Redacte una breve tabla que compare las salidas obtenidas con las afirmaciones de la **Respuesta A** y la **Respuesta B**. Indique claramente cuál de las dos respuestas coincide con la ejecución real.
3. Consulte el documento ficticio *"Guía de algoritmos de búsqueda"* proporcionado en la lección (puede crear un archivo de texto con el pasaje citado). Verifique si la afirmación sobre la complejidad temporal está respaldada por esa fuente.
4. Clasifique cada discrepancia encontrada usando la taxonomía de alucinaciones (factual, de salida, sin referencia). Para cada caso, escriba una frase que explique por qué la respuesta es una alucinación y cómo debería corregirse.
5. Finalmente, agregue al final de su reporte una sección **"Pasos de integración"** donde describa cómo incorporaría un paso de validación automática en un flujo de trabajo que genere código con IA, basándose en el proceso descrito en la lección.

Entregue el informe en un archivo Markdown llamado `verificacion_errores.md`. El informe debe contener:
- Código ejecutado y resultados.
- Tabla comparativa.
- Clasificación de alucinaciones.
- Propuesta de paso de validación.

Esta tarea permite observar de forma directa la diferencia entre una respuesta plausible pero errónea y la respuesta correcta, así como practicar la documentación de evidencias y la planificación de controles de calidad.

## Comprobaciones

1. ¿Cuál es la salida real del fragmento `buscar([1,3,5,7,9], 6)`?
Respuesta: -1
2. Según la *Guía de algoritmos de búsqueda*, ¿cuál es la complejidad temporal de la búsqueda binaria?
Respuesta: O(log n)

## Cierre

Con esta práctica el alumno consolida la metodología de verificación independiente y la clasificación de alucinaciones. En la siguiente lección se abordarán técnicas para automatizar la detección de errores plausibles en flujos de trabajo con agentes, ampliando la capacidad de auditoría sin intervención manual directa.
