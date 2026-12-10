---
schemaVersion: 1
id: f6061945-1b87-4608-bb07-a3cf736d8a93
sequence: 23
course: ia-conceptos-y-usos
stepId: calidad-privacidad-costo-latencia
title: Comparar calidad, privacidad, costo y latencia
publishedAt: 2026-12-10T17:52:40.740Z
generationDate: 2026-12-10
summary: En esta lección el alumno aprenderá a evaluar y seleccionar la opción
  de ejecución de un modelo de IA (local o servicio API) considerando calidad de
  respuesta, protección de datos, costo estimado y tiempo de respuesta, con
  datos cuantitativos y criterios de decisión.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: 814383ba1d5029f9e7ce7b4a813fc4eebb0e69129311c1eaeeee1176124db3bd
---

## Por qué ahora

El crecimiento de aplicaciones que integran modelos de lenguaje hace imprescindible decidir cómo y dónde ejecutar esos modelos. La elección impacta directamente en la calidad percibida por el usuario, la exposición de datos sensibles, el presupuesto del proyecto y la capacidad de respuesta en tiempo real. Con la disponibilidad de hardware local potente y de servicios API de bajo coste, el criterio de selección ya no es trivial. Evaluar cada dimensión antes de implementar evita reprocesos, vulnerabilidades y gastos inesperados. Esta lección aporta una metodología cuantitativa que permite al estudiante justificar la opción más adecuada para una tarea concreta.

## Explicación y ejemplo

### Calidad de la respuesta
La calidad se mide habitualmente con métricas como exactitud, fluidez y pertinencia al contexto. Un modelo ejecutado localmente suele estar basado en una versión estática que no recibe actualizaciones frecuentes, lo que puede limitar la incorporación de datos recientes. En cambio, una API suele ofrecer la última versión del modelo, mejorando la capacidad de respuesta a consultas con información actual.

### Privacidad y control de datos
Cuando el modelo se ejecuta en una máquina local, los datos de entrada nunca abandonan el entorno del usuario; el proceso se mantiene bajo control total y se pueden aplicar políticas de retención o borrado inmediatas. Con una API, los datos se transmiten a servidores externos; aunque los proveedores afirmen que no almacenan la información, el riesgo de exposición depende de la configuración de cifrado y de los acuerdos contractuales.

### Costo operativo
El costo se descompone en dos componentes principales: **costo de infraestructura** (hardware, energía, mantenimiento) y **costo por uso** (tarifa por token o por segundo de procesamiento). En un escenario hipotético, un servidor con GPU cuesta 0,30 USD por hora y consume 12 USD al día de operación continua. Una API ficticia cobra 0,0005 USD por token generado. Si una tarea procesa 10 000 tokens, el gasto por invocación será 5 USD.

### Latencia de respuesta
La latencia incluye el tiempo de transferencia de datos y el tiempo de cálculo del modelo. En una ejecución local, la transferencia es prácticamente nula; la latencia se reduce al tiempo de inferencia, que en una GPU moderna puede ser de 150 ms para una generación de 100 tokens. En una API, además del tiempo de inferencia (similar o ligeramente mayor), se añaden los 40 ms típicos de ida‑y‑vuelta de red y posibles colas en el servidor, resultando en una latencia total de alrededor de 300 ms.

### Ejemplo comparativo
Supongamos una tarea de resumen de documentos confidenciales de 5 KB, con los siguientes datos ficticios:

| Métrica                | Ejecución local | API externa |
|------------------------|----------------|------------|
| Calidad (puntaje)      | 0,84           | 0,89       |
| Datos que salen del equipo | Ninguno        | Sí (texto original) |
| Costo por ejecución    | 0,05 USD (energía) | 0,025 USD (tokens) |
| Latencia promedio       | 180 ms         | 320 ms |
| Mantenimiento requerido| Actualizaciones manuales, monitoreo de hardware | Gestión automática por el proveedor |

En este caso, la API ofrece una ligera ventaja en calidad y costo, pero sacrifica privacidad y añade mayor latencia. La decisión dependerá del peso relativo que el proyecto asigne a cada dimensión.

### Metodología de decisión
1. **Definir requisitos**: asignar una ponderación numérica a cada criterio (por ejemplo, 40 % calidad, 30 % privacidad, 20 % costo, 10 % latencia).
2. **Recopilar métricas**: usar datos de pruebas propias o especificaciones del proveedor.
3. **Calcular puntuación ponderada**: multiplicar cada métrica normalizada por su ponderación y sumar.
4. **Seleccionar la opción con mayor puntuación**.

Este proceso permite justificar la elección con datos observables y reproducibles, alineado con los principios de evaluación introducidos en lecciones anteriores.

## Práctica

#### Tarea práctica
1. Seleccione una tarea de generación de texto que sea relevante para su trabajo actual, por ejemplo, crear un resumen de un informe interno de 3 páginas.
2. Anote los requisitos de la tarea en una tabla con las siguientes columnas: **Calidad requerida**, **Sensibilidad de los datos**, **Presupuesto disponible**, **Tiempo máximo de respuesta**. Asigne una escala de 1 a 5 a cada criterio, donde 5 representa la mayor prioridad.
3. Utilice los datos hipotéticos del ejemplo anterior (calidad, costo, latencia, privacidad) para rellenar una segunda tabla que compare **Ejecución local** y **API externa**.
4. Normalice cada métrica al rango 0‑1 (por ejemplo, calidad 0,84 → 0,84; costo 0,05 USD → 0,05/0,10 si 0,10 USD es el costo máximo aceptable, etc.).
5. Multiplique cada valor normalizado por la ponderación definida en el paso 2 y sume los resultados para obtener una puntuación total para cada opción.
6. Documente el cálculo en un archivo Markdown llamado `decision.md` y justifique la opción elegida con una breve reflexión de 150‑200 palabras.

**Resultado esperado**: un documento que muestre claramente los pasos de cálculo, la tabla comparativa y una conclusión que indique cuál opción se implementará y por qué. El alumno debe poder reproducir el proceso con otros conjuntos de datos o ajustar las ponderaciones sin modificar la lógica del cálculo.

## Comprobaciones

1. ¿Cuál es la latencia total estimada para la ejecución local en el ejemplo comparativo?
Respuesta: 180 ms.
2. Si la privacidad tiene una ponderación del 30 % y la API externa no garantiza que los datos permanezcan en el equipo, ¿cómo afecta esa ponderación al puntaje total de la API?
Respuesta: La falta de privacidad reduce la puntuación de la API en 0,30 × 0 (valor normalizado de privacidad), lo que disminuye su puntaje total respecto a la ejecución local.

## Cierre

La evaluación de calidad, privacidad, costo y latencia constituye la base para decisiones informadas en proyectos de IA. En la siguiente lección se profundizará en la monitorización continua de los criterios seleccionados, con herramientas que permiten ajustar la configuración en producción sin interrumpir el servicio.
