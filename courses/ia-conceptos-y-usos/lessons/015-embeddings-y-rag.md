---
schemaVersion: 1
id: fd924e4a-89ce-4c3f-82a8-97128d98bbcf
sequence: 15
course: ia-conceptos-y-usos
stepId: embeddings-y-rag
title: Embeddings, recuperación semántica y RAG
publishedAt: 2026-12-03T01:51:29.422Z
generationDate: 2026-12-02
summary: En esta lección se describen los principios de los embeddings, la
  búsqueda por similitud y la arquitectura Retrieval‑Augmented Generation (RAG).
  El alumno aprenderá a identificar cada etapa del flujo, a interpretar los
  fragmentos recuperados y a localizar errores en la fase de recuperación o de
  generación mediante un ejemplo práctico basado en un documento PDF ficticio.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: 93754bb25dbc88b87193ee67fdab90ad7953ce3599eebd309707b8dfb84ee389
---

## Por qué ahora

El crecimiento de los modelos de lenguaje grandes ha ampliado su capacidad para generar texto coherente, pero sin acceso a fuentes externas pueden producir afirmaciones no verificables. Integrar un motor de recuperación permite anclar la respuesta a datos concretos y actualizar el conocimiento sin re‑entrenar el modelo. En entornos corporativos y académicos donde la precisión es obligatoria, la combinación de embeddings y RAG reduce la brecha entre la generación automática y la evidencia documental. Además, la disciplina de diagnosticar fallos en la cadena de recuperación es una habilidad diferenciadora para desarrolladores que trabajan con asistentes de programación y sistemas de soporte de decisiones.

## Explicación y ejemplo

### Embeddings como representaciones numéricas
Los embeddings son vectores de dimensión fija que capturan el significado semántico de un trozo de texto. Cada token, oración o párrafo se transforma mediante un modelo de incrustación (por ejemplo, un modelo basado en transformer). El vector resultante permite comparar textos mediante medidas de similitud como el coseno.

### Fragmentación del documento
Para que la búsqueda sea eficiente, el documento se divide en fragmentos de tamaño manejable (p. ej., 200‑300 palabras). Cada fragmento recibe su propio embedding y se almacena junto a un identificador que incluye la referencia de página o sección. La fragmentación controla dos límites críticos: pérdida de contexto cuando el fragmento es demasiado corto y exceso de ruido cuando es demasiado largo.

### Similitud y recuperación
Cuando el usuario formula una consulta, la consulta se incrusta y se compara contra los embeddings de los fragmentos. Los *k* fragmentos con mayor similitud son devueltos. La similitud se expresa como un valor entre ‑1 y 1; valores cercanos a 1 indican alta correspondencia semántica. En la práctica, se suele aplicar un umbral (por ejemplo, 0,75) para filtrar resultados irrelevantes.

### Arquitectura RAG
RAG combina la fase de recuperación con la generación:
1. **Recuperación** – el motor extrae los fragmentos relevantes y los pasa al modelo generador.
2. **Generación** – el modelo de lenguaje recibe la consulta y los fragmentos como contexto y produce la respuesta final.

El flujo completo es:
- Entrada: consulta del usuario.
- Embedding de la consulta.
- Búsqueda de fragmentos por similitud.
- Concatenación de fragmentos con la consulta.
- Generación de la respuesta.

### Caso de estudio
Supongamos un PDF ficticio titulado *"Guía de uso de la API de análisis de texto"* con 12 páginas. En la página 7 se describe la excepción `InvalidTokenError` y en la página 3 se explica la función `analyze_sentiment(text)`. El alumno formula la siguiente consulta:
> "¿Qué causa el error `InvalidTokenError` y cómo se puede manejar?"

**Paso 1 – Embedding de la consulta**
El vector de la consulta se genera con un modelo de embeddings de 768 dimensiones.

**Paso 2 – Recuperación**
Se comparan los vectores de la consulta con los embeddings de los 12 fragmentos (uno por página). Los resultados de similitud son:
- Página 7 (descripción de la excepción): 0,89
- Página 3 (uso de la función): 0,62
- Resto de páginas: <0,55
Se seleccionan los fragmentos con similitud >0,75, por lo que solo la página 7 pasa el filtro.

**Paso 3 – Generación**
El modelo recibe la consulta y el fragmento de la página 7:
```
Consulta: ¿Qué causa el error InvalidTokenError y cómo se puede manejar?
Fragmento recuperado:
"InvalidTokenError se lanza cuando el token de autorización no coincide con el esquema esperado. La solución consiste en validar el token antes de enviarlo o, en caso de error, capturar la excepción y reintentar con un token renovado."
```
El modelo genera la respuesta:
> "El `InvalidTokenError` ocurre porque el token de autorización no tiene el formato esperado. Para manejarlo, valide el token antes de la solicitud y, si la excepción se produce, capturela y renueve el token antes de volver a intentar la llamada."

### Localización de fallos
Si la respuesta contiene información incorrecta, el alumno debe determinar en qué etapa se originó el error:
- **Fallo de recuperación**: el fragmento seleccionado no contiene la información requerida o el umbral de similitud excluyó un fragmento pertinente (por ejemplo, la página 3 que explica cómo capturar la excepción). En este caso, la respuesta carecerá de la solución concreta.
- **Fallo de generación**: el fragmento correcto fue entregado, pero el modelo omitió o distorsionó parte del contenido. La respuesta puede ser parcialmente correcta pero incompleta.

Para diagnosticar, se compara la respuesta generada con los fragmentos recuperados. Si la información clave está ausente, se revisa el listado de fragmentos retornados. Si el fragmento contiene la información pero la respuesta no la refleja, el problema está en la generación.

### Límites del enfoque
- **Cobertura del índice**: los embeddings solo representan lo que se ha indexado; documentos no fragmentados o no cargados quedan fuera del proceso.
- **Exactitud de similitud**: palabras raras o sinónimos pueden reducir la similitud aunque el contenido sea relevante.
- **Capacidad del modelo generador**: aunque el contexto incluya datos precisos, el modelo puede alucinar si la instrucción no es suficientemente restrictiva.

Este análisis gradual muestra cómo cada componente influye en la calidad final y proporciona una metodología sistemática para detectar y corregir errores en una cadena RAG.

## Práctica

**Objetivo**: reproducir el flujo RAG con un documento PDF ficticio y localizar un posible fallo.

1. **Crear el documento**
   - Utilice un editor de texto para generar un archivo llamado `api_guide.pdf` con 5 páginas simuladas. Cada página debe contener un bloque de texto distinto. Por ejemplo:
     - *Página 1*: Introducción a la API.
     - *Página 2*: Descripción de la función `process_image(image)`.
     - *Página 3*: Detalle de la excepción `ImageTooLargeError`.
     - *Página 4*: Ejemplo de manejo de excepciones.
     - *Página 5*: Buenas prácticas y límites de cuota.
   - Guarde el archivo en una ubicación accesible.
2. **Fragmentar y crear embeddings**
   - Emplee una biblioteca de Python como `langchain` o `sentence‑transformers` para dividir el PDF en fragmentos por página.
   - Genere un embedding para cada fragmento con un modelo abierto (por ejemplo, `all-MiniLM-L6-v2`).
   - Almacene los vectores en una estructura sencilla, como una lista de diccionarios `{"page": n, "text": ..., "embedding": [...]}`.
3. **Formular la consulta**
   - Use la siguiente pregunta: "¿Cuál es la causa del `ImageTooLargeError` y cómo debe capturarse?"
   - Incruste la consulta con el mismo modelo de embeddings.
4. **Recuperar fragmentos**
   - Calcule la similitud coseno entre el vector de la consulta y cada fragmento.
   - Seleccione los fragmentos con similitud > 0,75.
   - Anote las páginas seleccionadas y los valores de similitud.
5. **Generar la respuesta**
   - Concatenar la consulta y los fragmentos seleccionados.
   - Envíe el prompt a un modelo generador (por ejemplo, `gpt‑2‑medium` en modo local) con la instrucción: "Responde con precisión, citando la página de origen entre corchetes."
6. **Comprobar el resultado**
   - Compare la respuesta con el contenido original de la página 3.
   - Si la respuesta omite la causa o la forma de captura, registre cuál de los pasos anteriores falló (recuperación insuficiente o generación imprecisa).
   - Documente el hallazgo en un archivo `rag_diagnosis.md` indicando:
     - Páginas recuperadas y sus similitudes.
     - Texto del fragmento que contiene la respuesta esperada.
     - Texto generado por el modelo.
     - Diagnóstico del fallo.

Esta práctica puede completarse en una sesión de 45 minutos y no requiere datos externos ni acceso a servicios en la nube.

**Resultado observable**: un diagrama sencillo (en texto) que muestra el flujo de la consulta, los fragmentos recuperados y la ubicación del error, acompañado de la respuesta verificada.

```mermaid
flowchart TD
    A[Consulta del usuario] --> B[Embedding de la consulta]
    B --> C[Comparación con embeddings de fragmentos]
    C --> D[Selección de fragmentos (páginas)]
    D --> E[Generación de respuesta]
    E --> F[Respuesta al usuario]
    style F fill:#f9f,stroke:#333,stroke-width:2px
```

## Comprobaciones

1. ¿Cuál fue la página que contenía la descripción de la excepción `ImageTooLargeError`?
Respuesta: Página 3.
2. Si la respuesta generada no menciona la causa del error, ¿en qué etapa del flujo RAG es más probable que se haya producido el fallo?
Respuesta: En la etapa de recuperación, porque el fragmento relevante no fue seleccionado.

## Cierre

Esta lección ha cerrado el ciclo de análisis de un flujo RAG, desde la fragmentación hasta la detección de fallos. El siguiente paso ampliará el concepto introduciendo agentes que orquestan múltiples llamadas a recuperadores y generadores para tareas más complejas.
