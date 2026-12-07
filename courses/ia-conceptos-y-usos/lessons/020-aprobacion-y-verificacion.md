---
schemaVersion: 1
id: d54db164-5db4-4f8d-9dd4-0bffa38537aa
sequence: 20
course: ia-conceptos-y-usos
stepId: aprobacion-y-verificacion
title: Diseñar un flujo con aprobación humana
publishedAt: 2026-12-07T12:53:03.578Z
generationDate: 2026-12-07
summary: Esta lección muestra cómo estructurar un proceso automatizado que se
  detiene para solicitar la intervención humana antes de ejecutar una acción
  crítica, como el envío de un correo electrónico. Se describen los puntos de
  decisión, los mecanismos de verificación y la forma de evitar duplicidades al
  reintentar operaciones.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: 978fbfa4a1d40d3574a7ae858f35db470c8415deff6282c7c094dc0443f1ac6a
---

## Por qué ahora

En entornos donde la precisión de la información es esencial, delegar decisiones a un modelo de IA sin supervisión puede generar errores costosos, como el envío de correos incompletos o a destinatarios incorrectos. La creciente adopción de agentes autónomos en la gestión de comunicaciones exige un control explícito que garantice la responsabilidad humana. Integrar un punto de aprobación permite al usuario validar el contenido, confirmar la intención y registrar la decisión, reduciendo el riesgo de errores y facilitando auditorías posteriores. Además, la práctica de detener flujos en momentos críticos es una competencia transversal aplicable a procesos de despliegue de código, gestión de datos confidenciales y automatización de tareas operativas.

## Explicación y ejemplo

### 1. Componentes del flujo con aprobación

1. **Generación del borrador** – Una herramienta de redacción con permiso de *escritura* crea el contenido del correo a partir de una plantilla y datos de entrada proporcionados por el usuario.
2. **Revisión preliminar** – Un segundo módulo, con permiso de *lectura* y *modificación*, permite al asistente sugerir mejoras o detectar inconsistencias sin enviarlo.
3. **Punto de aprobación humana** – Un paso explícito que muestra el borrador final al usuario y solicita una respuesta binaria (`aprobar` / `rechazar`).
4. **Confirmación de acción** – Si la respuesta es `aprobar`, el sistema verifica que no exista una operación idéntica previa (por ejemplo, un correo con el mismo asunto y destinatario enviado en los últimos 5 min). Esta verificación se realiza consultando el registro de envíos mediante una API de auditoría.
5. **Ejecución y observación** – La herramienta de envío, con permiso de *ejecución*, envía el correo y devuelve un objeto de respuesta que incluye `status`, `messageId` y, en caso de error, un código de error.
6. **Manejo de resultados** – El flujo registra el resultado, notifica al usuario y, si ocurre un error, ofrece opciones de reintento o abortar.

### 2. Entrada y salida de cada etapa
| Etapa | Entrada | Salida | Límite |
|-------|---------|--------|--------|
| Generación | Plantilla, datos del usuario | Borrador sin formato final | No se debe incluir datos personales sin anonimizar |
| Revisión | Borrador, reglas de estilo | Borrador revisado | Herramienta no modifica contenido fuera de los límites definidos |
| Aprobación | Borrador final | Decisión (`aprobar`/`rechazar`) | El usuario debe responder dentro de un plazo razonable (p.ej., 2 min) |
| Confirmación | Decisión `aprobar`, historial de envíos | Confirmación de unicidad o señal de duplicado | Sólo se consideran envíos con el mismo `subject` y `to` dentro de la ventana temporal |
| Ejecución | Borrador aprobado, confirmación | Respuesta de API (`status: success|error`) | La API puede rechazar por límites de tasa o errores de formato |
| Registro | Respuesta de API | Entrada en log de auditoría | El registro debe conservarse según la política de retención |

### 3. Ejemplo concreto

Supongamos que el asistente debe enviar una solicitud de revisión de documento a un equipo externo. La plantilla incluye:

```json
{
  "subject": "[Revisión] Informe trimestral",
  "body": "Estimado equipo,\nAdjunto el borrador del informe trimestral. Por favor, revisen y devuelvan sus comentarios antes del viernes.\nSaludos,\n{{author}}"
}
```

1. **Generación** – El asistente recibe `author = "Ana Martínez"` y produce el borrador con el cuerpo completado.
2. **Revisión** – Se aplica una regla que verifica que el cuerpo no exceda 500 palabras y que el asunto incluya la etiqueta `[Revisión]`. El borrador pasa.
3. **Aprobación humana** – La UI muestra el borrador y el usuario pulsa **Aprobar**.
4. **Confirmación de unicidad** – El sistema consulta el registro de envíos y detecta que no existe ningún mensaje con `subject = "[Revisión] Informe trimestral"` y `to = "equipo@externo.com"` en los últimos 5 min, por lo que autoriza el envío.
5. **Ejecución** – La herramienta de envío llama a la API `POST /mail/send` con el borrador. La respuesta es `{ "status": "success", "messageId": "msg-12345" }`.
6. **Registro** – Se almacena `{ "messageId": "msg-12345", "subject": "[Revisión] Informe trimestral", "to": "equipo@externo.com", "timestamp": "2026-12-07T10:15:00Z" }`.

#### Caso de rechazo de aprobación
Si el usuario pulsa **Rechazar**, el flujo finaliza sin intentar la confirmación ni el envío. El borrador queda disponible para edición posterior.

#### Caso de duplicado detectado
Si, al consultar el historial, se encuentra un envío idéntico realizado 2 min antes, la etapa de confirmación devuelve un error de duplicado. El sistema notifica al usuario y ofrece dos opciones: **Reintentar con asunto modificado** o **Abortar**. Esta verificación evita correos repetidos que puedan confundir al destinatario.

### 4. Observabilidad del resultado
* Cada llamada a la API de envío debe registrar `status` y `messageId`.
* Los errores deben capturarse y presentar al usuario el código y la descripción (`rate_limit`, `invalid_recipient`).
* El registro de auditoría permite reproducir el flujo completo y verificar que la aprobación humana ocurrió antes del envío.

Este enfoque combina automatización y control humano, garantizando que las decisiones críticas sean visibles y auditables, mientras se mantiene la eficiencia del asistente para tareas repetitivas.

## Práctica

**Objetivo de la práctica**

Implementar un flujo de envío de correo con punto de aprobación humana usando pseudocódigo y una herramienta de simulación de API. Se trabajará con datos ficticios para no involucrar información real.

**Pasos**

1. **Definir la plantilla**
   ```json
   {
     "subject": "[Aprobación] Informe de pruebas",
     "body": "Hola,\nAdjunto el informe de pruebas automatizado. Por favor, confirme su envío.\nSaludos,\n{{author}}"
   }
   ```
2. **Crear la función `generateDraft(author)`** que reemplace `{{author}}` y devuelva el borrador.
3. **Implementar `reviewDraft(draft)`** que verifique que el asunto contenga la etiqueta `[Aprobación]` y que el cuerpo no supere 300 palabras. La función debe lanzar una excepción si alguna regla falla.
4. **Simular la UI de aprobación**: escribir una función `requestApproval(draft)` que imprima el borrador y devuelva `true` si el usuario escribe `yes`, `false` en cualquier otro caso.
5. **Construir `checkDuplicate(subject, to)`** que consulte una lista en memoria `sentLog` y devuelva `true` si existe un registro con los mismos valores en los últimos 5 min (simular timestamps con valores numéricos). Si se detecta duplicado, la función debe regresar `false`.
6. **Crear `sendMail(draft, to)`** que simule una llamada a una API devolviendo un objeto `{status: "success", messageId: "msg-<rand>"}` o, aleatoriamente, un error `rate_limit`.
7. **Registrar el envío** en `sentLog` con `subject`, `to`, `messageId` y `timestamp`.
8. **Ejecutar el flujo completo** llamando a las funciones en el orden: `generateDraft → reviewDraft → requestApproval → checkDuplicate → sendMail → log`. Añadir manejo de errores que permita reintentar el paso de envío si se produce un error de `rate_limit`, pero solo después de volver a solicitar la aprobación.

**Entrega**

- Copiar el código completo en un archivo `flow_approval.py`.
- Ejecutar el script y documentar, en un archivo `README.md`, los resultados de tres ejecuciones:
  1. Aprobación aceptada y envío exitoso.
  2. Aprobación rechazada.
  3. Duplicado detectado y reintento con asunto modificado.
- Verificar que `sentLog` contiene los registros esperados y que los mensajes de error aparecen según lo previsto.

Esta práctica permite observar el comportamiento del flujo, validar la lógica de aprobación y comprobar que el mecanismo de detección de duplicados funciona antes de intentar re‑enviar.

## Comprobaciones

1. ¿Qué información se verifica en el paso de *confirmación de unicidad* antes de permitir el envío?
Respuesta: Se comprueba que no exista un correo con el mismo asunto y destinatario en el registro de envíos dentro de una ventana temporal (por ejemplo, los últimos 5 min), evitando duplicados.
2. Si la API de envío devuelve un error `rate_limit`, ¿qué acciones debe ejecutar el flujo según la lección?
Respuesta: El flujo debe notificar al usuario, volver a solicitar la aprobación humana y, tras obtenerla, reintentar la llamada a la API, respetando los límites de tasa.

## Cierre

Con este flujo el alumno ha integrado control humano, verificación de duplicados y manejo robusto de errores en una cadena automatizada. El siguiente paso será explorar cómo un agente autónomo puede decidir dinámicamente cuándo solicitar la aprobación, sustituyendo la interacción estática con el usuario.
