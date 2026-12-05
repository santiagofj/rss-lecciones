---
schemaVersion: 1
id: 046523a1-2012-4adb-b0c3-71cbb0950dca
sequence: 18
course: ia-conceptos-y-usos
stepId: que-conecta-mcp
title: Qué conecta MCP
publishedAt: 2026-12-05T11:41:09.718Z
generationDate: 2026-12-05
summary: Esta lección describe el Model Context Protocol (MCP), sus componentes
  y el flujo de intercambio entre la aplicación cliente, el servidor MCP y el
  modelo de lenguaje. Se presentan entradas, salidas y limitaciones mediante un
  ejemplo reproducible que ilustra la consulta a una herramienta de documentos.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: c7fb36e97112de7cb657e577f088b52c1639b968434ec8971634f62f724b3f36
---

## Por qué ahora

El crecimiento de las arquitecturas Retrieval‑Augmented Generation ha puesto de relieve la necesidad de un mecanismo estándar para transportar contexto entre aplicaciones y modelos. Sin un protocolo definido, cada integración requiere código ad hoc, lo que incrementa la complejidad y el riesgo de errores. MCP ofrece una capa interoperable que permite a los desarrolladores conectar de forma segura herramientas de búsqueda, bases de datos o APIs externas con modelos de IA sin duplicar lógica de serialización ni gestión de permisos. Adoptar MCP ahora facilita la transición de pruebas locales a entornos productivos y prepara la infraestructura para futuros agentes autónomos que dependerán de intercambios estructurados de contexto.

## Explicación y ejemplo

### Definición de MCP
El Model Context Protocol es un convenio de mensajería basado en JSON que describe cómo una aplicación solicita al modelo información adicional (contexto) y cómo el servidor devuelve los fragmentos relevantes. El protocolo contempla tres roles claros:

* **Aplicación cliente**: genera la petición, incluye los datos de entrada del usuario y describe la herramienta que debe consultarse.
* **Servidor MCP**: interpreta la solicitud, ejecuta la herramienta autorizada, normaliza los resultados y los envía de vuelta al modelo.
* **Modelo de lenguaje**: recibe el contexto como parte de su prompt y produce la respuesta final.

### Diagrama textual del flujo
```
[Usuario] -> (prompt) -> [Aplicación cliente]
[Aplicación cliente] --JSON request--> [Servidor MCP]
[Servidor MCP] --invoca herramienta--> [Herramienta de documentos]
[Herramienta] --fragmentos--> [Servidor MCP]
[Servidor MCP] --JSON response (contexto)--> [Modelo IA]
[Modelo IA] --respuesta final--> [Aplicación cliente]
[Aplicación cliente] -> (output) -> [Usuario]
```

### Estructura de la petición
```json
{
  "request_id": "12345",
  "tool": "doc_search",
  "parameters": {
    "query": "Política de retención de datos",
    "source": "InformePrivado.pdf"
  },
  "metadata": {
    "user_id": "u789",
    "timestamp": "2026-12-05T10:12:00Z"
  }
}
```
*Entrada*: `query` y `source` describen la información buscada y el documento origen. `metadata` permite trazabilidad y control de acceso.

### Respuesta del servidor
```json
{
  "request_id": "12345",
  "status": "ok",
  "context": [
    {
      "page": 3,
      "snippet": "Los registros deben conservarse durante cinco años...",
      "score": 0.92
    },
    {
      "page": 7,
      "snippet": "Existen excepciones para datos anonimizados...",
      "score": 0.87
    }
  ],
  "limits": {
    "max_snippets": 2,
    "max_tokens": 300
  }
}
```
*Salida*: una lista de fragmentos ordenados por similitud (`score`). El campo `limits` informa al modelo cuántos tokens puede consumir sin exceder la cuota de contexto.

### Límites y consideraciones
1. **Tamaño máximo de fragmentos**: el servidor impone `max_tokens` para evitar que el prompt supere el límite del modelo.
2. **Privacidad**: la herramienta solo puede acceder a documentos marcados como permitidos para el `user_id`. Cualquier intento de leer un archivo fuera del alcance genera `status: error` y un mensaje de permiso.
3. **Latencia**: la llamada a la herramienta puede tardar varios cientos de milisegundos; la aplicación debe manejar tiempo de espera y reintentos.
4. **Formato de salida**: siempre se devuelve JSON estructurado; el modelo nunca recibe datos sin procesar.

### Ejemplo reproducible en Python
```python
import json, requests

# Paso 1: construir la petición MCP
payload = {
    "request_id": "demo001",
    "tool": "doc_search",
    "parameters": {
        "query": "Política de retención de datos",
        "source": "InformePrivado.pdf"
    },
    "metadata": {
        "user_id": "estudiante",
        "timestamp": "2026-12-05T10:00:00Z"
    }
}

# Paso 2: enviar la petición al servidor local (simulado)
response = requests.post("http://localhost:8000/mcp", json=payload)

# Paso 3: procesar la respuesta del servidor
if response.status_code == 200:
    data = response.json()
    if data["status"] == "ok":
        context = " ".join([c["snippet"] for c in data["context"]])
        # Paso 4: ensamblar el prompt para el modelo
        prompt = f"Utiliza el siguiente contexto para responder la pregunta del usuario.\n\nContexto: {context}\n\nPregunta: {payload['parameters']['query']}"
        print(prompt)
    else:
        print("Error del servidor MCP:", data.get("error"))
else:
    print("Fallo de comunicación con el servidor MCP")
```
En este script la aplicación cliente envía una petición JSON al endpoint `/mcp`. El servidor devuelve dos fragmentos relevantes, que el cliente concatena y coloca dentro del prompt del modelo. El proceso es totalmente observable: el alumno puede inspeccionar tanto la petición como la respuesta en la consola.

### Observabilidad del resultado
Para validar que el contexto se ha incorporado correctamente, el alumno debe comparar el prompt generado con los fragmentos originales. Si el modelo responde con información que coincide con los snippets, el flujo ha funcionado según lo esperado. En caso contrario, revisar los campos `score` y `limits` ayuda a identificar si el modelo recibió demasiado o muy poco contexto.

## Práctica

**Objetivo**: implementar un cliente MCP mínimo que consulte una herramienta ficticia de búsqueda de documentos y que muestre el prompt final que será enviado al modelo.

**Pasos**
1. Crear un archivo `client_mcp.py`.
2. Copiar el fragmento de código del apartado anterior.
3. Reemplazar la URL `http://localhost:8000/mcp` por `https://httpbin.org/post` para simular la respuesta del servidor (httpbin devuelve la petición tal cual). 
4. Modificar la lógica de procesamiento de la respuesta para usar una estructura estática que emule la salida del servidor MCP, por ejemplo:
   ```python
   data = {
       "request_id": "demo001",
       "status": "ok",
       "context": [
           {"page": 3, "snippet": "Los registros deben conservarse durante cinco años.", "score": 0.92},
           {"page": 7, "snippet": "Existen excepciones para datos anonimizados.", "score": 0.87}
       ],
       "limits": {"max_snippets": 2, "max_tokens": 300}
   }
   ```
5. Ejecutar el script y observar la salida en la consola. Verificar que el prompt contiene ambos fragmentos y que la longitud total no supera los 300 tokens (aproximar 1 token ≈ 4 caracteres).
6. Añadir una impresión de los valores de `score` para demostrar la ordenación por similitud.

**Entregable**
- El script `client_mcp.py` debe ejecutarse sin errores.
- La consola debe mostrar el prompt completo y una tabla sencilla con los scores.
- Documentar en comentarios breves cuál sería la diferencia si el servidor devolviera `status: error`.

Esta práctica permite al alumno experimentar con la serialización JSON, la gestión de respuestas estructuradas y la generación de prompts que incluyen contexto, todo con recursos accesibles sin necesidad de una instalación real de MCP.

## Comprobaciones

1. ¿Cuál es el campo que identifica de forma única cada solicitud dentro del protocolo MCP?
Respuesta: request_id
2. ¿Qué información del servidor indica al modelo cuántos tokens puede consumir en el contexto?
Respuesta: limits.max_tokens

## Cierre

Conocer el flujo de MCP permite integrar de forma segura herramientas externas en aplicaciones que usan modelos de lenguaje. En la siguiente lección se abordará la composición de agentes que combinan múltiples herramientas bajo políticas de permisos explícitos, ampliando la arquitectura presentada aquí.
