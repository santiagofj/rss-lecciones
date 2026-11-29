---
schemaVersion: 1
id: a366f35a-0edd-4464-9c74-780bdd7cb4f0
sequence: 12
course: ia-conceptos-y-usos
stepId: transcripcion-sintesis-y-audio
title: Transcribir, sintetizar y analizar audio
publishedAt: 2026-11-29T11:41:38.324Z
generationDate: 2026-11-29
summary: Esta lección enseña a convertir una grabación sonora en texto, generar
  una salida de voz a partir del mismo contenido y extraer información
  estructurada del audio. El alumno aprenderá a identificar entradas, salidas y
  limitaciones de cada proceso, y a combinar los resultados en una ficha que
  incluya una imagen, la transcripción y un objeto JSON verificable.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: 6bfc31a1b7342d1e1a334fd07e564870d0d2ac513bd478c101f756de7b78e126
---

## Por qué ahora

En la actualidad los flujos de trabajo que combinan texto y sonido son cada vez más frecuentes en entornos de desarrollo, atención al cliente y análisis de datos. Los asistentes de programación ya pueden reconocer voz y generar respuestas habladas, lo que permite crear interfaces más naturales. Dominar la cadena completa – reconocimiento automático de voz (ASR), síntesis de voz (TTS) y análisis de contenido – permite al profesional validar datos extraídos de reuniones, llamadas o podcasts sin depender de procesos manuales. Además, la capacidad de producir un JSON estructurado a partir del audio abre la puerta a la indexación automática y a la recuperación basada en recuperación aumentada (RAG). Por estas razones, el manejo integral de audio es una competencia esencial en este momento.

## Explicación y ejemplo

### Reconocimiento automático de voz (ASR)

El primer paso consiste en transformar la señal acústica en una secuencia de palabras. Un modelo de ASR recibe como **entrada** un archivo de audio (formato WAV, MP3 o similar) y devuelve como **salida** una cadena de texto. Las limitaciones típicas incluyen la calidad de la grabación, la presencia de ruido de fondo y la capacidad del modelo para reconocer nombres propios o números.

**Ejemplo práctico**
```python
import whisper
model = whisper.load_model('base')
audio_path = 'reunion.wav'  # archivo de ejemplo
result = model.transcribe(audio_path, language='es')
transcript = result['text']
print(transcript)
```
Si el archivo contiene la frase "María compró 42 libros durante la reunión", la salida será exactamente esa cadena, siempre que la calidad sea suficiente.

### Síntesis de voz (TTS)

Una vez obtenido el texto, es posible generar una salida de audio que reproduzca el contenido con una voz sintética. La **entrada** es la cadena de texto y la **salida** es un archivo de audio. Los sistemas TTS pueden variar en naturalidad, velocidad y capacidad de personalizar la voz. Las limitaciones incluyen la pronunciación de nombres poco comunes y la longitud del texto (algunos servicios imponen un máximo por solicitud).

**Ejemplo práctico**
```python
import pyttsx3
engine = pyttsx3.init()
engine.setProperty('rate', 150)  # velocidad de habla
engine.save_to_file(transcript, 'sintesis.wav')
engine.runAndWait()
```
El archivo `sintesis.wav` reproduce la frase transcrita, lo que permite comparar la versión original con la generada y observar posibles desviaciones de pronunciación.

### Análisis de contenido sonoro

Más allá de la transcripción, el audio puede contener metadatos útiles: identificación de hablantes, detección de entonación, duración de segmentos y eventos acústicos. La **entrada** sigue siendo el archivo de audio y la **salida** es una estructura que describe esos atributos. Herramientas como `librosa` o `pyannote.audio` permiten extraer estos datos. Las limitaciones habituales son la necesidad de modelos entrenados para diarización de hablantes y la sensibilidad a ruidos.

**Ejemplo práctico**
```python
import librosa
y, sr = librosa.load(audio_path, sr=None)
duration = librosa.get_duration(y=y, sr=sr)
print('Duración total (s):', duration)
```
Para el caso de la reunión, podríamos determinar que la frase de María aparece entre los segundos 12.4 y 14.8.

### Integración de los resultados

El objetivo del bloque es combinar los tres resultados en una ficha única:
1. **Imagen** que represente el contexto (por ejemplo, una captura de pantalla de la agenda).
2. **Transcripción** obtenida por ASR.
3. **JSON** que contenga nombre, número y marcas de tiempo.

```json
{
  "nombre": "María",
  "cantidad": 42,
  "inicio": 12.4,
  "fin": 14.8
}
```
Esta estructura es fácilmente validable y sirve de entrada para módulos posteriores de RAG o de agentes que necesiten datos precisos extraídos de audio.

### Observaciones sobre entradas, salidas y límites
- **ASR**: Entrada → archivo de audio; Salida → texto. Límite: calidad y vocabulario.
- **TTS**: Entrada → texto; Salida → audio. Límite: pronunciación de nombres y longitud.
- **Análisis**: Entrada → audio; Salida → métricas (duración, timestamps, diarización). Límite: disponibilidad de modelos de diarización y robustez frente a ruido.

Al comprender cada componente, el alumno podrá seleccionar la herramienta adecuada según el caso de uso y combinar los resultados de forma reproducible.

## Práctica

#### Tarea práctica
1. Descarga el archivo de audio ficticio `ejemplo.wav`. El archivo contiene una frase que menciona un nombre propio y una cifra (por ejemplo, "Luis reservó 7 boletos para el concierto").
2. Utiliza el modelo Whisper (o cualquier motor ASR disponible) para transcribir el audio y guarda la cadena en una variable `transcript`.
3. Con la transcripción obtenida, genera un archivo de voz `sintesis.wav` usando `pyttsx3` u otro motor TTS.
4. Emplea `librosa` para calcular la duración total del audio y localiza, mediante búsqueda de texto, los timestamps de inicio y fin de la frase que contiene el nombre y la cifra.
5. Construye un objeto JSON con los campos `nombre`, `cantidad`, `inicio` y `fin` siguiendo el formato del ejemplo anterior. Guarda el JSON en `resultado.json`.
6. Crea una pequeña ficha en formato Markdown que incluya:
   - Una imagen de referencia (puede ser un placeholder como `![imagen](placeholder.png)`).
   - La transcripción completa.
   - El bloque de código con el JSON resultante.
   - Un enlace al archivo `sintesis.wav`.
7. Verifica que el JSON sea válido mediante la herramienta `jsonschema` o cualquier validador online. Documenta cualquier discrepancia encontrada y corrígela.

Esta práctica debe completarse en una sola sesión de trabajo. El alumno dispondrá de los scripts y los archivos de muestra en el repositorio del curso, por lo que la ejecución será reproducible sin necesidad de datos externos.

## Comprobaciones

1. ¿Cuál es la estructura exacta del JSON que debe producirse a partir del audio de ejemplo?
Respuesta: {
  "nombre": "Luis",
  "cantidad": 7,
  "inicio": <tiempo_de_inicio_en_segundos>,
  "fin": <tiempo_de_fin_en_segundos>
}
2. ¿Cómo se comprueba que la transcripción contiene el nombre y la cifra correctos?
Respuesta: Se busca la cadena del nombre y la cifra dentro de la variable `transcript` utilizando una expresión regular o la función `in` de Python; si ambas coincidencias se encuentran, la verificación es positiva.

## Cierre

La integración de ASR, TTS y análisis sonoro permite crear fichas de datos estructurados a partir de cualquier grabación. En la siguiente lección se abordará cómo conectar esas fichas con un motor de recuperación aumentada, de modo que la información extraída de audio pueda ser consultada mediante prompts de lenguaje natural.
