---
schemaVersion: 1
id: 9bd88c0d-69df-4ceb-9ec4-c3d38549f81c
sequence: 17
course: ia-conceptos-y-usos
stepId: herramientas-y-permisos
title: Herramientas y permisos para redactar, revisar y enviar
publishedAt: 2026-12-04T04:08:16.838Z
generationDate: 2026-12-04
summary: Esta lección muestra cómo separar y controlar cada paso de la
  redacción, revisión, confirmación y envío de un correo electrónico mediante
  herramientas con permisos explícitos, y cómo observar el resultado de la API,
  incluyendo la gestión de errores de envío.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: c1ad6943632066551f88c691d18e808fad38b2d9bdc8b2b344b5fde0785c05cb
---

## Por qué ahora

En los entornos de desarrollo asistido por IA, la automatización de tareas de comunicación es cada vez más frecuente. Sin embargo, la falta de claridad sobre qué acción ejecuta cada herramienta genera riesgos de información no deseada, violaciones de privacidad o fallos silenciosos. Distinguír los componentes – generación de texto, revisión, solicitud de envío y confirmación – permite auditar el proceso, cumplir con políticas de seguridad y depurar problemas rápidamente. Además, la normativa de protección de datos exige que los sistemas indiquen cuándo se actúa sobre datos personales y bajo qué permiso, por lo que entender y controlar estos pasos es imprescindible en el momento actual.

## Explicación y ejemplo

### Separación de responsabilidades

En una arquitectura basada en IA, cada herramienta expone un *permiso* que indica la acción que puede ejecutar. Para la redacción y envío de correos, normalmente se definen al menos tres permisos:

1. **redactar** – genera el cuerpo del mensaje a partir de una instrucción.
2. **revisar** – aplica transformaciones (corrección ortográfica, estilo, detección de información sensible).
3. **enviar** – llama a la API de correo con los parámetros `destinatario`, `asunto` y `cuerpo`.

Cada permiso se activa mediante una llamada explícita. El código de orquestación mantiene el control de flujo y registra el resultado de cada paso.

### Flujo típico

```text
entrada_usuario → herramienta redactar → texto_bruto
texto_bruto → herramienta revisar → texto_limpio
texto_limpio + metadata → herramienta enviar → respuesta_API
```

- **Entrada**: instrucción del usuario (p.ej., "Redacta un correo para solicitar revisión de contrato").
- **Salida de redactar**: cadena de texto sin sanitización.
- **Salida de revisar**: texto corregido y con marcas de datos personales protegidos.
- **Salida de enviar**: objeto JSON con `status` (`success` o `error`) y, en caso de error, un `código` y `mensaje` descriptivo.

### Observabilidad del resultado

El módulo que invoca `enviar` debe registrar la respuesta y, si `status` es `error`, ejecutar una ruta de recuperación (reintento, notificación al usuario, registro de auditoría). Esta observación es esencial para detectar fallos como destinatario inexistente, límite de cuota o rechazo por contenido sospechoso.

### Caso práctico: simulación de un correo ficticio

Supongamos que se dispone de un asistente con los siguientes endpoints simulados:

- `POST /tools/redactar` → `{"texto":"..."}`
- `POST /tools/revisar` → `{"texto":"..."}`
- `POST /tools/enviar` → `{"status":"success"}` o `{"status":"error","codigo":403,"mensaje":"Permiso denegado"}`

El proceso se implementa en pseudocódigo Python:

```python
import requests

def redactar(instruccion):
    r = requests.post('https://api/tools/redactar', json={'instruccion': instruccion})
    return r.json()['texto']

def revisar(texto):
    r = requests.post('https://api/tools/revisar', json={'texto': texto})
    return r.json()['texto']

def enviar(destinatario, asunto, cuerpo):
    payload = {'destinatario': destinatario, 'asunto': asunto, 'cuerpo': cuerpo}
    r = requests.post('https://api/tools/enviar', json=payload)
    return r.json()

# Orquestación
instruccion = "Redacta un correo solicitando revisión del contrato de proyecto X a juan.perez@example.com"
texto_bruto = redactar(instruccion)
texto_limpio = revisar(texto_bruto)
respuesta = enviar('juan.perez@example.com', 'Solicitud de revisión de contrato', texto_limpio)

if respuesta['status'] == 'success':
    print('Correo enviado correctamente')
else:
    print(f"Error al enviar: {respuesta['codigo']} – {respuesta['mensaje']}")
```

### Gestión de errores de envío

El bloque `else` muestra cómo observar el fallo. En una aplicación real, se podrían añadir:

- **Reintento exponencial** si el error es temporal (código 429).
- **Alerta** al operador si el código indica falta de permiso (403).
- **Registro de auditoría** con `timestamp`, `destinatario` y `cuerpo` (sin datos sensibles).

Este patrón garantiza que el alumno comprenda no solo la generación del contenido, sino también la necesidad de validar cada permiso y de manejar de forma explícita los resultados de la API.

### Límite de permisos

Los permisos son atómicos: la herramienta `enviar` no debe tener capacidad de redactar ni de revisar. Si una integración combina varios permisos, se pierde trazabilidad y aumenta el riesgo de ejecutar acciones no autorizadas. Por ello, la arquitectura modular y la separación de responsabilidades son principios de diseño fundamentales para aplicaciones seguras basadas en IA.

## Práctica

#### Tarea práctica

1. **Configura un entorno de pruebas** con tres scripts o funciones que simulen los endpoints `redactar`, `revisar` y `enviar`. Cada uno debe devolver una respuesta JSON estática que siga los formatos mostrados en la lección.
2. **Implementa la orquestación** en el lenguaje de tu preferencia (por ejemplo, Python, JavaScript o Bash). El flujo debe:
   - Tomar una instrucción escrita por ti que describa el objetivo del correo.
   - Llamar a la función `redactar` y capturar su salida.
   - Pasar esa salida a `revisar` y almacenar el texto corregido.
   - Invocar `enviar` con un destinatario ficticio y el asunto que elijas.
   - Imprimir en consola un mensaje que indique si el envío fue exitoso o, en caso contrario, el código y la descripción del error.
3. **Introduce un error deliberado** cambiando el permiso de `enviar` para que devuelva `{"status":"error","codigo":403,"mensaje":"Permiso denegado"}`. Ejecuta el script y verifica que el bloque de manejo de errores se active y muestre la información esperada.
4. **Documenta** brevemente (máximo 150 palabras) cómo cada paso del proceso está asociado a un permiso explícito y cómo el registro del resultado ayuda a cumplir con buenas prácticas de auditoría.

Entrega el código fuente y la captura de pantalla de la salida tanto del caso exitoso como del caso con error. La evidencia debe permitir a otro estudiante reproducir el mismo flujo sin ambigüedades.

#### Criterios de evaluación

- Correcta separación de funciones según permisos.
- Manejo apropiado de la respuesta de `enviar`.
- Claridad de la documentación que vincula permisos y observabilidad.
- Reproducibilidad del ejercicio en un entorno limpio.

Completa la tarea antes de la próxima sesión para consolidar la comprensión del control de permisos y la observación de resultados en flujos asistidos por IA.

## Comprobaciones

1. ¿Cuál es el objetivo principal de separar los permisos en herramientas como redactar, revisar y enviar?
Respuesta: Garantizar trazabilidad, limitar la superficie de acción de cada herramienta y permitir la observación explícita de resultados para auditoría y manejo de errores.
2. Si la respuesta de la herramienta enviar es {"status":"error","codigo":403,"mensaje":"Permiso denegado"}, ¿qué acción debe ejecutar el código de orquestación?
Respuesta: Debe entrar en la rama de manejo de errores, registrar el código y mensaje, notificar al usuario y, según la política, detener el flujo o intentar una alternativa segura.

## Cierre

Esta lección ha consolidado el control de permisos y la observación de resultados en un flujo de correo asistido por IA. En la siguiente etapa se abordará la búsqueda en la web y la verificación de fuentes, ampliando la capacidad de validar la información generada antes de su uso.
