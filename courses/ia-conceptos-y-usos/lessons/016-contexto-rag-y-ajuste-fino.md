---
schemaVersion: 1
id: 4ae181fe-204f-470e-9264-2859a1ff2a9b
sequence: 16
course: ia-conceptos-y-usos
stepId: contexto-rag-y-ajuste-fino
title: Elegir entre contexto, RAG y ajuste fino
publishedAt: 2026-12-04T04:03:02.901Z
generationDate: 2026-12-03
summary: Esta lección guía al estudiante a seleccionar el enfoque más adecuado
  —consulta de contexto, Retrieval‑Augmented Generation (RAG) o ajuste fino—
  según el tamaño de los datos, la frecuencia de actualización y el
  comportamiento deseado. Se describen entradas, salidas y limitaciones de cada
  método, y se muestra un ejemplo comparativo que cubre tres problemas típicos
  del desarrollo con asistentes de IA.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: 96e9f44b03d8c1f2ba4e4894edcc7fa1f91db5223e35cb4f738ca15d27e6abcc
---

## Por qué ahora

En la práctica actual, los modelos de lenguaje se utilizan tanto para responder preguntas inmediatas como para integrar información externa que cambia con el tiempo. La proliferación de documentos digitales, manuales en constante revisión y conjuntos de datos etiquetados hace imprescindible decidir entre simplemente proporcionar contexto al modelo, emplear una arquitectura RAG que recupere fragmentos relevantes o entrenar un modelo mediante ajuste fino para especializar su comportamiento. Cada opción implica costos diferentes de infraestructura, mantenimiento y riesgo de desactualización. Elegir el método correcto hoy evita retrabajos costosos y garantiza respuestas coherentes y verificables en entornos profesionales donde la precisión es obligatoria.

## Explicación y ejemplo

### 1. Definiciones básicas

- **Contexto directo**: Se inserta el contenido relevante (por ejemplo, un párrafo de un PDF) dentro del prompt. El modelo lo procesa como parte de la entrada y genera la respuesta en función de esa información. No hay recuperación externa ni cambio de parámetros.
- **Retrieval‑Augmented Generation (RAG)**: El flujo se divide en dos etapas. Primero, un motor de recuperación (vector store o motor tradicional) busca fragmentos relevantes a partir de una consulta. Luego, esos fragmentos se concatenan al prompt y el modelo genera la respuesta. Los parámetros del modelo permanecen fijos, pero la base de conocimiento es actualizable de forma independiente.
- **Ajuste fino (Fine‑tuning)**: Se entrena el modelo con un conjunto de ejemplos etiquetados para que sus pesos incorporen el comportamiento deseado. Después del proceso, el modelo responde sin necesidad de incluir ejemplos en el prompt, pero cualquier cambio en la tarea requiere un nuevo ciclo de entrenamiento.

### 2. Comparación de entradas, salidas y límites
| Enfoque | Entrada típica | Salida típica | Límite principal |
|---|---|---|---|
| Contexto | Texto completo o fragmento (≤ k tokens) | Respuesta basada en ese texto | Longitud del prompt; información estática durante la sesión |
| RAG | Consulta + índice vectorial o base de datos | Respuesta basada en fragmentos recuperados | Calidad del índice; latencia de recuperación; fragmentos pueden quedar desfasados |
| Ajuste fino | Conjunto de pares (prompt, respuesta) | Respuesta generada directamente | Necesidad de datos etiquetados; coste computacional de entrenamiento; riesgo de sobre‑ajuste |

### 3. Caso práctico gradual
Supongamos que el alumno dispone de tres problemas concretos:

1. **Leer un PDF breve (≈ 5 páginas) y citar la página exacta**.
2. **Consultar un manual de API que se actualiza semanalmente**.
3. **Clasificar tickets de soporte en tres categorías a partir de ejemplos etiquetados**.

#### 3.1. Problema 1 – Contexto directo
Se extrae el texto del PDF (usando `PyPDF2` o `pdfplumber`) y se inserta en el prompt:
```python
prompt = f"""Responde a la pregunta y menciona la página.

{pdf_text[:3000]}  # límite de tokens

Pregunta: {question}"""
```
El modelo devuelve la respuesta y el alumno verifica la página citada comparando con el índice del PDF. Esta técnica funciona mientras el documento es pequeño y no cambia.

#### 3.2. Problema 2 – RAG
Se crea un índice de embeddings con `sentence‑transformers` y se almacena en una base `FAISS`:
```python
from sentence_transformers import SentenceTransformer
from faiss import IndexFlatL2

model = SentenceTransformer('all-MiniLM-L6-v2')
chunks = split_manual(manual_text, size=500)
emb = model.encode(chunks)
index = IndexFlatL2(emb.shape[1])
index.add(emb)
```
En tiempo de consulta, se recuperan los `k` fragmentos más cercanos y se añaden al prompt:
```python
query_emb = model.encode([user_query])
D, I = index.search(query_emb, k=3)
retrieved = "\n---\n".join([chunks[i] for i in I[0]])
prompt = f"""Con base en los fragmentos siguientes, responde a la pregunta.

{retrieved}

Pregunta: {user_query}"""
```
Este enfoque permite actualizar el manual simplemente re‑indexando los nuevos capítulos; la lógica del modelo no cambia.

#### 3.3. Problema 3 – Ajuste fino
Se dispone de 150 tickets etiquetados. Se usa `OpenAI` o `HuggingFace` para entrenar un modelo pequeño (por ejemplo, `distilbert-base-uncased`) con `Trainer`:
```python
from transformers import AutoModelForSequenceClassification, Trainer, TrainingArguments
model = AutoModelForSequenceClassification.from_pretrained('distilbert-base-uncased', num_labels=3)
args = TrainingArguments(output_dir='out', num_train_epochs=3, per_device_train_batch_size=8)
trainer = Trainer(model=model, args=args, train_dataset=train_ds, eval_dataset=val_ds)
trainer.train()
```
Una vez entrenado, el modelo clasifica nuevos tickets sin necesidad de incluir ejemplos en el prompt, lo que reduce la latencia y evita errores de *prompt injection*.

### 4. Decisión basada en criterios
| Criterio | Contexto | RAG | Ajuste fino |
|---|---|---|---|
| Tamaño del conjunto de datos | Pequeño, estático | Mediano‑grande, indexable | Mediano‑grande, etiquetado |
| Frecuencia de actualización | Ninguna | Alta (re‑indexar) | Baja (re‑entrenar) |
| Necesidad de personalización del comportamiento | Baja | Media (prompt engineering) | Alta (cambio de pesos) |
| Recursos computacionales | Mínimos | Moderados (vector store) | Altos (GPU para entrenamiento) |

Con esta tabla el estudiante puede mapear cada problema a la solución más eficiente.

## Práctica

### Tarea práctica
1. **Descarga el archivo ficticio** `informe.pdf` (5 páginas) y extrae su contenido con cualquier biblioteca de Python.
2. **Implementa tres scripts** siguiendo los patrones descritos:
   - `contexto.py`: inserta todo el texto del PDF (o los primeros 3000 tokens) en un prompt y genera una respuesta usando la API de un modelo de lenguaje abierto (por ejemplo, `ollama` o `OpenAI` con modelo `gpt-3.5-turbo`). Verifica que la respuesta cite la página correcta.
   - `rag.py`: divide el mismo PDF en fragmentos de 500 caracteres, crea embeddings con `sentence‑transformers`, los indexa en `FAISS` y realiza una consulta que recupere los fragmentos más relevantes antes de generar la respuesta.
   - `ajuste_fino.py`: genera un pequeño conjunto de 30 pares pregunta‑respuesta a partir del PDF (por ejemplo, “¿Cuál es la definición de X?”). Entrena un modelo de clasificación binaria con `transformers` para predecir si una respuesta extraída del PDF es correcta o no. Usa el modelo entrenado para validar la salida de `contexto.py`.
3. **Documenta** en un archivo `informe_resultados.md` los siguientes puntos para cada script:
   - Entrada utilizada (texto, embeddings, pares de entrenamiento).
   - Salida obtenida (respuesta, fragmentos recuperados, precisión del clasificador).
   - Observaciones sobre limitaciones observadas (p. ej., pérdida de información por truncamiento, latencia de recuperación, sobre‑ajuste).
4. **Comprueba** que los resultados son reproducibles ejecutando los scripts en un entorno limpio (por ejemplo, un contenedor Docker) y guardando los logs.

Entrega los cuatro archivos (`informe.pdf`, los tres scripts y el markdown) en el repositorio asignado. La tarea debe completarse en una sola jornada de trabajo.

## Comprobaciones

1. ¿Qué criterio principal diferencia el uso de RAG de un simple contexto directo?
Respuesta: RAG incorpora una etapa de recuperación de información externa mediante un índice, mientras que el contexto directo inserta todo el material relevante en el propio prompt.
2. Si el manual de API se actualiza semanalmente, ¿cuál de los tres enfoques requiere menos intervención para mantener la precisión?
Respuesta: RAG, porque basta con volver a indexar los nuevos capítulos sin volver a entrenar el modelo.

## Cierre

En la próxima lección se introducirá la evaluación sistemática de los resultados obtenidos con cada enfoque, incluyendo métricas de precisión, cobertura y coste computacional. Esta revisión permitirá afinar la selección de método según los requisitos del proyecto.
