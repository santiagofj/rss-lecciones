---
schemaVersion: 1
id: ec61e38c-9e1f-417c-9a23-198bba2bd761
sequence: 22
course: ia-conceptos-y-usos
stepId: casos-de-evaluacion
title: Diseñar casos de evaluación para código y documentos
publishedAt: 2026-12-09T16:07:50.924Z
generationDate: 2026-12-09
summary: Esta lección guía al alumno en la creación de casos de evaluación
  estructurados que cubren entradas típicas, ambiguas y límite, definiendo
  resultados esperados y criterios de aceptación. Se diferencian verificaciones
  automáticas de revisiones humanas y se registra cómo manejar desacuerdos,
  proporcionando una base reproducible para validar tanto código como procesos
  de extracción de información de documentos.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: 159c3e5a06d5b1580f3639afd4e7adcccbf5185d5817fb65576fc223a0185609
---

## Por qué ahora

En la fase de desarrollo de sistemas basados en IA, la capacidad de validar resultados de manera consistente es esencial para garantizar que el modelo se comporte según lo esperado y para detectar desviaciones antes de su despliegue. Los casos de evaluación estructurados permiten comparar entradas, salidas esperadas y criterios de aceptación de forma automatizable, mientras que la inclusión de escenarios ambiguos o de ausencia de datos ayuda a observar la gestión de incertidumbre del modelo. Dado que los flujos de trabajo actuales combinan decisiones automatizadas y aprobaciones humanas, disponer de pruebas claras facilita la integración de revisiones manuales y la trazabilidad de discrepancias. Por ello, diseñar casos de evaluación ahora es un paso crítico para consolidar la calidad y la confianza en los sistemas de IA.

## Explicación y ejemplo

### Concepto y componentes

Un caso de evaluación está compuesto por cuatro elementos básicos:

1. **Entrada** – datos que alimentan al modelo o al fragmento de código. Puede ser texto, código fuente, archivo JSON, etc.
2. **Salida esperada** – el resultado que se considera correcto bajo condiciones normales. Se expresa de forma determinista (por ejemplo, una cadena exacta) o como un rango/criterio (por ejemplo, "el resumen debe contener al menos 3 de las 5 palabras clave").
3. **Criterio de aceptación** – reglas que determinan si la salida real cumple la expectativa. Incluye tolerancias, métricas de similitud y condiciones de incertidumbre.
4. **Condición límite** – situación que pone a prueba los bordes del comportamiento: datos ausentes, ambigüedad, entradas fuera del dominio esperado.

### Diferenciación entre verificación automática y revisión humana

- **Verificación automática**: compara la salida con la esperada usando algoritmos (comparación de strings, métricas de distancia, pruebas unitarias). Es rápida y reproducible, pero asume que la expectativa es completa y no ambigua.
- **Revisión humana**: un evaluador inspecciona la salida cuando el criterio automático indica una discrepancia o cuando la salida contiene incertidumbre (por ejemplo, "No puedo determinar la respuesta con la información disponible"). La revisión permite registrar desacuerdos y refinar los criterios.

### Ejemplo gradual

Supongamos que el alumno está desarrollando una función `extraer_resumen(documento)` que recibe un texto y devuelve un párrafo de máximo 150 palabras que sintetiza el contenido. El objetivo es diseñar tres casos de evaluación:

1. **Caso típico**
   - **Entrada**: documento con 500 palabras sobre "beneficios de la IA en la medicina".
   - **Salida esperada**: un resumen que mencione al menos tres beneficios (diagnóstico precoz, tratamiento personalizado, investigación acelerada).
   - **Criterio de aceptación**: la salida debe contener las tres palabras clave y no exceder 150 palabras. La verificación automática puede implementarse con una expresión regular que busque cada palabra clave.
2. **Caso ambiguo**
   - **Entrada**: documento que discute tanto ventajas como riesgos de la IA, sin separar claramente los temas.
   - **Salida esperada**: un resumen que incluya al menos una ventaja y una limitación.
   - **Criterio de aceptación**: la salida debe contener al menos una palabra de la lista de ventajas (`diagnóstico`, `personalizado`, `acelerada`) y una de la lista de riesgos (`sesgo`, `privacidad`, `costo`). Dado que la combinación es flexible, la verificación automática comprueba la presencia de al menos una palabra de cada lista; la ausencia de coincidencia requiere revisión humana para decidir si el resumen es aceptable.
3. **Caso límite – ausencia de datos**
   - **Entrada**: cadena vacía o documento que solo contiene una tabla sin texto descriptivo.
   - **Salida esperada**: la función debe devolver la frase "Información insuficiente para generar un resumen".
   - **Criterio de aceptación**: coincidencia exacta de la frase. Aquí se evalúa la capacidad del modelo para reconocer la falta de contexto y expresar incertidumbre de forma explícita.

### Registro de desacuerdos

Cada vez que la verificación automática falla, el alumno anotará:
- **ID del caso**
- **Salida obtenida**
- **Observación del revisor** (por ejemplo, "el resumen omitió la ventaja de diagnóstico precoz")
- **Acción correctiva** (ajuste de la función, ampliación del prompt, etc.)

Este registro permite analizar patrones de error y refinar tanto la función como los criterios de aceptación.

### Límites del enfoque

- La precisión de la verificación automática depende de la exhaustividad de las palabras clave; conceptos semánticos más sutiles pueden escaparse.
- La revisión humana introduce variabilidad; por eso es importante definir protocolos claros (p. ej., dos revisores independientes y consenso).
- En casos donde la salida es probabilística (modelos generativos), es posible obtener múltiples respuestas correctas; el criterio debe aceptar variaciones dentro de un margen definido.

Al combinar ambos tipos de verificación, el alumno obtiene una visión completa del comportamiento del sistema y establece una base para la mejora continua.

## Práctica

#### Tarea práctica

1. **Implementar la función** `extraer_resumen(documento: str) -> str`. Use una biblioteca ligera de procesamiento de lenguaje natural (por ejemplo, spaCy o NLTK) para dividir el texto en oraciones y seleccionar aquellas que contengan palabras clave de la lista de beneficios de la IA. Limite la longitud total a 150 palabras concatenando las oraciones seleccionadas.
2. **Definir tres casos de evaluación** siguiendo el esquema del ejemplo:
   - **Caso típico**: prepare un documento de al menos 400 palabras que describa tres beneficios claros. Anote las palabras clave esperadas.
   - **Caso ambiguo**: prepare un documento que mezcle ventajas y riesgos. Defina dos listas de palabras clave (una para ventajas, otra para riesgos) y establezca el criterio de presencia mínima.
   - **Caso límite**: use una cadena vacía como documento.
3. **Escribir pruebas automatizadas** (por ejemplo, usando `pytest`). Cada prueba debe:
   - Proveer la entrada al algoritmo.
   - Comparar la salida con la expectativa usando los criterios descritos.
   - En caso de falla, registrar la salida y marcar el caso para revisión humana.
4. **Realizar una revisión manual** de los resultados que no pasen la verificación automática. Anote en una tabla los campos: ID del caso, salida obtenida, observación del revisor y propuesta de ajuste.
5. **Documentar** el proceso en un archivo `README.md` que incluya:
   - Descripción de la función.
   - Lista de casos de evaluación con sus criterios.
   - Instrucciones para ejecutar las pruebas y para realizar la revisión humana.

Esta actividad debe completarse en una sesión de trabajo, de modo que el alumno tenga un repositorio funcional con código, pruebas y registro de discrepancias listo para ser ampliado en lecciones posteriores.

## Comprobaciones

1. ¿Qué elemento del caso de evaluación se verifica de forma automática cuando la salida esperada es una frase exacta?
Respuesta: Se compara la salida obtenida con la frase esperada mediante una igualdad de cadena (comparación directa de texto).
2. ¿Cuál es el criterio de aceptación para el caso ambiguo descrito en la explicación?
Respuesta: La salida debe contener al menos una palabra de la lista de ventajas y al menos una palabra de la lista de riesgos; la verificación automática comprueba la presencia de esas palabras y, si no se cumplen, se solicita una revisión humana.

## Cierre

Con estos casos de evaluación el alumno dispone de una base estructurada para validar tanto la lógica del código como la capacidad del modelo de expresar incertidumbre. El siguiente paso será incorporar estos casos en un flujo de trabajo que incluya una aprobación humana antes de ejecutar acciones críticas, lo que permitirá observar cómo se coordinan la automatización y la intervención manual.
