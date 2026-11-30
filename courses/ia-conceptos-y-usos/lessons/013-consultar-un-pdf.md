---
schemaVersion: 1
id: 5b127408-1ba6-4628-92e4-f037fa4a0596
sequence: 13
course: ia-conceptos-y-usos
stepId: consultar-un-pdf
title: Consultar un PDF y comprobar las páginas citadas
publishedAt: 2026-11-30T13:11:00.256Z
generationDate: 2026-11-30
summary: Esta lección enseña a preparar una consulta sobre un documento PDF
  ficticio, extraer la información solicitada, citar la página de origen y
  verificar la exactitud de la respuesta. Se analizan casos con capa de texto y
  con página escaneada que requiere OCR, se discuten los permisos para cargar
  documentos privados y se provee una práctica reproducible.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: 453bebc6c826fcfbfe59fc5863fb4475e0391a5dd0a907da8155da3460e2a1af
---

## Por qué ahora

En entornos profesionales la información documental suele estar archivada en PDFs, tanto en formato digital con texto seleccionable como en versiones escaneadas que requieren reconocimiento óptico de caracteres (OCR). La capacidad de consultar dichos archivos y validar que la respuesta provenga de la página indicada es esencial para auditorías, cumplimiento normativo y generación de informes confiables. Además, el manejo responsable de documentos privados implica comprender los permisos de carga y el alcance del procesamiento por parte de los modelos de IA. Dominar estas habilidades ahora permite al estudiante integrar la verificación documental en flujos de trabajo automatizados sin depender de procesos manuales costosos.

## Explicación y ejemplo

### Entrada y salida del proceso

1. **Entrada**: un archivo PDF compuesto por dos páginas. La primera contiene texto digital (capa de texto) y la segunda es una imagen escaneada sin texto incorporado. El alumno debe cargar el archivo en la herramienta de IA que admite análisis de PDFs y OCR.

2. **Salida esperada**: una respuesta estructurada que incluya:
   - La información solicitada (por ejemplo, la definición de "modelo de lenguaje").
   - La cita de la página de origen (p. ej., "Página 1").
   - Un indicador de si la información proviene de texto procesable directamente o de OCR.

### Paso a paso

#### 1. Preparar el PDF ficticio

- **Página 1 (texto)**: "Los modelos de lenguaje son sistemas entrenados para predecir la siguiente palabra en una secuencia, permitiendo generar texto coherente."
- **Página 2 (imagen escaneada)**: una captura de una tabla que indica "Precisión del modelo: 92 %". No hay capa de texto.

#### 2. Cargar el documento

Utilice la función `upload_file` de la API del modelo, especificando que el archivo es privado y que se permite el procesamiento de OCR. La solicitud incluye el flag `ocr:true` para que el motor realice reconocimiento de texto en la segunda página.

#### 3. Formular la consulta

Ejemplo de prompt:
```
Consulta: ¿Qué es un modelo de lenguaje?
Cita la página del PDF donde se encuentre la definición.
```
El modelo debe buscar en ambas páginas. En la página 1 encontrará la definición directamente; en la página 2 sólo encontrará datos numéricos.

#### 4. Interpretar la respuesta

Respuesta esperada del modelo:
```
Los modelos de lenguaje son sistemas entrenados para predecir la siguiente palabra en una secuencia, permitiendo generar texto coherente. (Página 1, texto digital).
```
Si el modelo devuelve información de la página 2, la respuesta debe incluir el marcador "(página 2, OCR)" y, si la información no está presente, debe indicar explícitamente la ausencia de evidencia.

#### 5. Verificar la cita

Para comprobar la exactitud, abra el PDF y compare la frase citada con el contenido de la página indicada. En el caso de OCR, revise la transcripción generada por la herramienta y valide que coincida con la imagen escaneada.

#### 6. Manejo de permisos y privacidad

- **Permiso de carga**: la API debe recibir un token de autenticación que limite el acceso al archivo a la sesión actual.
- **Retención del documento**: después de la consulta, solicite la eliminación segura del archivo mediante la llamada `delete_file`.
- **Minimización de datos**: envíe al modelo únicamente la porción requerida del PDF (por ejemplo, mediante rangos de bytes) cuando la herramienta lo permita.

### Límites del proceso

- La precisión del OCR depende de la calidad de la imagen; errores comunes incluyen caracteres confundidos ("0" vs "O").
- Los modelos de IA pueden inventar citas ("hallucination") si la información no está presente; por eso es crucial exigir una declaración explícita de ausencia cuando no haya evidencia.
- Los permisos de privacidad no garantizan que el proveedor del modelo no almacene temporalmente la información; revise la política de retención de datos del servicio.

### Resumen del flujo

1. Crear PDF ficticio con texto y escaneo.
2. Cargar con OCR habilitado.
3. Preguntar y solicitar cita de página.
4. Recibir respuesta estructurada.
5. Verificar visualmente la cita.
6. Eliminar el archivo y registrar la conclusión.

Este flujo permite al alumno observar de forma tangible cómo la IA extrae información, cómo se refleja la procedencia de los datos y cómo se controla la confidencialidad del documento.

## Práctica

#### Objetivo de la práctica
El alumno debe reproducir el flujo descrito, utilizando un entorno de desarrollo local (por ejemplo, Python con la librería `requests` y un modelo de IA que acepte PDFs). Se proporcionan instrucciones paso a paso.

#### Paso 1 – Generar el PDF ficticio
Utilice la librería `reportlab` para crear `documento.pdf` con dos páginas:
```python
from reportlab.lib.pagesizes import LETTER
from reportlab.pdfgen import canvas

c = canvas.Canvas('documento.pdf', pagesize=LETTER)
# Página 1 – texto
c.drawString(72, 720, 'Los modelos de lenguaje son sistemas entrenados para predecir la siguiente palabra en una secuencia, permitiendo generar texto coherente.')
c.showPage()
# Página 2 – imagen escaneada (simulada con un rectángulo y texto)
c.rect(72, 500, 400, 200, fill=0)
c.drawString(80, 650, 'Precisión del modelo: 92 %')
c.save()
```
Esta última página se guarda como imagen PNG y luego se inserta en el PDF para que no contenga capa de texto.

#### Paso 2 – Subir el archivo
Configure una solicitud POST a la API del modelo:
```python
import requests

url = 'https://api.ejemplo.com/v1/upload'
files = {'file': open('documento.pdf','rb')}
data = {'ocr': 'true', 'private': 'true'}
headers = {'Authorization': 'Bearer TU_TOKEN'}
resp = requests.post(url, files=files, data=data, headers=headers)
file_id = resp.json()['file_id']
```
Guarde `file_id` para la consulta posterior.

#### Paso 3 – Realizar la consulta
```python
query = {
    'file_id': file_id,
    'prompt': '¿Qué es un modelo de lenguaje? Cita la página del PDF donde se encuentre la definición.'
}
resp = requests.post('https://api.ejemplo.com/v1/query', json=query, headers=headers)
answer = resp.json()['answer']
print(answer)
```
Observe que la respuesta debe incluir "Página 1" y la marca "texto digital".

#### Paso 4 – Verificar la cita
Abra `documento.pdf` con cualquier visor y navegue a la página indicada. Compare la frase exacta con la respuesta del modelo. Si la respuesta menciona la página 2, registre la discrepancia y anote que la información no estaba presente.

#### Paso 5 – Limpieza
```python
requests.delete(f'https://api.ejemplo.com/v1/files/{file_id}', headers=headers)
```
Confirme que el archivo ha sido eliminado revisando la lista de archivos del usuario.

#### Entregable
Redacte un breve informe (máximo 300 palabras) que incluya:
- Captura de pantalla de la respuesta del modelo.
- Evidencia visual de la coincidencia (o falta) en la página citada.
- Comentario sobre la precisión del OCR y cualquier error observado.
- Confirmación de la eliminación del archivo.
Este informe servirá como evidencia de que el alumno ha completado el proceso de forma reproducible.

#### Criterios de evaluación
- El PDF contiene ambas capas (texto y escaneo).
- La solicitud a la API incluye `ocr:true` y `private:true`.
- La respuesta del modelo cita la página correcta y especifica el tipo de capa.
- El alumno verifica manualmente la cita y elimina el archivo.
Cumplir estos criterios garantiza la comprensión de los conceptos de extracción, citación y privacidad.

## Comprobaciones

1. ¿En qué página del PDF se encuentra la definición de "modelo de lenguaje" y qué tipo de capa posee?
Respuesta: Página 1, capa de texto digital.
2. Si el modelo indica una cita de la página 2 para la definición, ¿qué debe hacer el alumno?
Respuesta: Señalar que la información no está presente, indicar ausencia de evidencia y registrar la discrepancia.

## Cierre

Con esta práctica el alumno ha experimentado la extracción de información estructurada a partir de documentos con diferentes tipos de contenido y ha comprobado la validez de las citas. El siguiente paso será aplicar el mismo enfoque a documentos más extensos y combinar varias consultas para construir resúmenes automáticos sin perder trazabilidad de fuentes.
