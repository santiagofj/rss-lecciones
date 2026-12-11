---
schemaVersion: 1
id: ebd34887-a7bb-482d-b65a-67f0550e51ce
sequence: 24
course: ia-conceptos-y-usos
stepId: integrar-y-evaluar-un-asistente
title: "Integración: elegir y evaluar un asistente para una tarea propia"
publishedAt: 2026-12-11T19:10:31.023Z
generationDate: 2026-12-11
summary: Esta lección guía al alumno a diseñar, seleccionar y comparar de forma
  estructurada un asistente de IA para una tarea concreta, describiendo fuentes,
  permisos, criterios de éxito y métricas de prueba, con el fin de documentar
  decisiones antes de automatizar acciones externas.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: 272e7f3de5191b6249c340d6e11a9b00fc05e727a55771748d76e4fa53560232
---

## Por qué ahora

El entorno de desarrollo de asistencia basada en IA está consolidado y ofrece opciones tanto locales como en la nube. Los modelos presentan diferencias notables en calidad, latencia, costos operativos y requisitos de privacidad, lo que implica decisiones de arquitectura que impactan directamente en la confianza del usuario y en el cumplimiento normativo. Además, la creciente disponibilidad de datos de referencia y la madurez de los marcos de evaluación permiten comparar alternativas de manera reproducible. Elegir y validar un asistente en el momento actual evita retro‑ingeniería posterior y reduce riesgos de integración, especialmente cuando la tarea involucra acceso a documentación propietaria o ejecución de código externo.

## Explicación y ejemplo

### Marco de referencia

Un asistente de IA se define por tres componentes esenciales: **modelo** (arquitectura y pesos), **entorno de ejecución** (local, servidor dedicado, API gestionada) y **conjunto de herramientas** (búsqueda en documentos, ejecución de código, acceso a bases de datos). Cada componente aporta atributos que deben ser medidos y comparados.

### Identificación de entradas y salidas

- **Entrada**: descripción de la tarea, contexto del proyecto, documentos de referencia (por ejemplo, un manual de API), y restricciones de permisos (por ejemplo, prohibición de envío de datos sensibles fuera de la red interna).
- **Salida esperada**: solución de código, fragmento de documentación sintetizada, o plan de acción que incluya pasos verificables.
- **Límites**: capacidad del modelo para manejar datos estructurados, tiempo máximo de respuesta, y nivel de confidencialidad garantizado.

### Selección de criterios de éxito

| Criterio | Métrica | Umbral sugerido |
|----------|---------|-----------------|
| Calidad de respuesta | Exactitud frente a pruebas unitarias o comparación con la documentación oficial | ≥ 90 % de aciertos en casos de prueba críticos |
| Privacidad | % de datos que permanecen en entorno controlado | 100 % (ningún dato enviado a servicio externo) |
| Costo estimado | USD por mil tokens o por hora de ejecución | ≤ 0,02 USD/1 000 tokens para pruebas de escala pequeña |
| Latencia | Tiempo medio de respuesta | ≤ 2 s para consultas de menos de 200 tokens |

### Ejemplo paso a paso

**Tarea**: generar una función Python que consuma la API pública `https://api.ejemplo.com/v1/items`, extraiga los campos `id` y `name`, y los guarde en un archivo CSV.

1. **Definir fuentes**
   - Documentación oficial de la API (PDF ficticio `API_Ejemplo.pdf`).
   - Especificación de formato CSV (norma RFC 4180). 
   - Política interna que prohíbe enviar tokens de autenticación a servicios externos.
2. **Criterios de éxito**
   - La función debe compilar sin errores y crear un archivo `items.csv` con al menos 10 filas de datos simulados.
   - No se debe realizar ninguna petición HTTP real durante la prueba; se empleará una simulación (`unittest.mock`).
3. **Selección de modelos y entornos**
   - **Modelo A**: modelo de lenguaje grande ejecutado localmente (GPU disponible). No envía datos fuera de la red.
   - **Modelo B**: servicio API gestionado, latencia típica 1 s, costo 0,001 USD por token, permite envío de datos.
   - **Herramienta de extracción**: plugin de búsqueda semántica que indexa `API_Ejemplo.pdf` y devuelve fragmentos relevantes.
4. **Diseño del flujo de prueba**
   - **Paso 1**: solicitar al asistente una explicación del esquema de la API basada en el PDF.
   - **Paso 2**: pedir la generación del código Python con la condición de usar `unittest.mock` para la llamada HTTP.
   - **Paso 3**: ejecutar el código en un entorno controlado y comparar la salida con el archivo esperado usando `difflib`.
5. **Ejecución y registro**
   - Para el **Modelo A**, la generación ocurre en 1,8 s, el archivo resultante coincide al 100 % con la referencia y no se incurre en costos externos.
   - Para el **Modelo B**, la generación tarda 0,9 s, pero la respuesta incluye una petición explícita a la URL real, violando la política de privacidad. Además, el costo estimado para la interacción es 0,0004 USD.
6. **Análisis**
   - **Calidad**: ambos modelos producen código correcto; sin embargo, el Modelo B introduce comportamiento no permitido.
   - **Privacidad**: el Modelo A cumple completamente; el Modelo B falla.
   - **Costo**: el gasto del Modelo B es marginal, pero el riesgo de fuga de datos supera el beneficio.
   - **Latencia**: el Modelo B es ligeramente más rápido, pero la diferencia es menor que el umbral crítico de 2 s.

### Conclusión del caso

El proceso muestra cómo, al combinar criterios cuantitativos y cualitativos, se puede justificar la selección del Modelo A para esta tarea concreta, a pesar de una latencia ligeramente superior. La documentación generada incluye los motivos de la decisión, los resultados de la prueba y los elementos pendientes, como la evaluación de la escalabilidad a volúmenes mayores de datos.

### Generalización del proceso

1. **Definir la tarea y sus fuentes** con precisión documental.
2. **Establecer criterios de éxito** medibles y alineados con la política de la organización.
3. **Seleccionar al menos dos alternativas** que cubran distintos ejes (local vs cloud, costo vs privacidad).
4. **Diseñar pruebas reproducibles** que incluyan entradas típicas, ambiguas y de límite.
5. **Ejecutar, registrar y comparar** resultados siguiendo la tabla de criterios.
6. **Documentar la decisión** indicando qué información falta para una automatización completa.

Este esquema es reutilizable para cualquier tarea de programación o extracción de información, y sirve como base para la automatización gradual de procesos mediante agentes de IA.

## Práctica

#### Actividad práctica

1. Selecciona una tarea personal que requiera interacción con una API o la extracción de información de un documento. Puede ser, por ejemplo, generar un script que lea un archivo JSON con configuraciones de despliegue y produzca un archivo `docker-compose.yml`.
2. Reúne al menos dos fuentes documentales relevantes (un PDF, una página web, o un fragmento de código). Anota la ubicación y el tipo de contenido.
3. Define tres criterios de éxito concretos, uno para cada dimensión: calidad (por ejemplo, validación contra un esquema), privacidad (ningún dato sensible enviado fuera de la red) y latencia (tiempo máximo de generación).
4. Elige dos opciones de asistente de IA: una que se ejecute localmente y otra basada en un servicio API. Anota las características técnicas (modelo, hardware, costos estimados, política de datos).
5. Redacta dos prompts estructurados:
   - Prompt A: solicita al asistente que explique la estructura de la fuente documental y enumere los campos clave.
   - Prompt B: pide la generación del script con la condición de usar `unittest.mock` o equivalente para evitar llamadas reales.
6. Ejecuta ambos prompts en los dos asistentes seleccionados. Registra:
   - Tiempo de respuesta.
   - Si la respuesta incluye alguna petición externa.
   - El código generado.
7. Ejecuta el código en un entorno controlado (por ejemplo, una máquina virtual aislada). Verifica que el archivo resultante cumpla con el esquema esperado usando una herramienta de validación (por ejemplo, `yamllint`).
8. Completa una tabla de comparación que incluya todas las métricas definidas en el paso 3 y una breve reflexión sobre cualquier información faltante que impida una automatización completa.

Entrega un documento Markdown que contenga la tabla, los prompts utilizados y el registro de resultados. Este documento será la base para la siguiente lección, donde se diseñarán casos de evaluación automatizados.

## Comprobaciones

1. ¿Cuál es el umbral recomendado para la latencia máxima en una respuesta de asistente según la tabla de criterios?
Respuesta: 2 s.
2. ¿Qué elemento debe evitarse en la salida del modelo cuando la política de privacidad prohíbe enviar datos fuera de la red?
Respuesta: cualquier petición HTTP real o transmisión de tokens de autenticación a servicios externos.

## Cierre

El proceso descrito permite documentar una decisión informada y reproducible. En la siguiente lección se profundizará en la creación de casos de evaluación automatizados que integren pruebas unitarias y validación humana. Se abordará también la gestión de discrepancias entre resultados esperados y obtenidos.
