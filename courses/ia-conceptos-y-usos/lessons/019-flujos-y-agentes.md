---
schemaVersion: 1
id: dc23fdde-bec2-42f5-80cf-7a3a1ed40cee
sequence: 19
course: ia-conceptos-y-usos
stepId: flujos-y-agentes
title: Flujos definidos y agentes con decisiones delegadas
publishedAt: 2026-12-06T11:34:19.654Z
generationDate: 2026-12-06
summary: En esta lección el alumno aprenderá a distinguir entre automatizaciones
  con flujo predefinido y agentes capaces de decidir dinámicamente el siguiente
  paso. Se describirán entradas, salidas y límites de ambos enfoques, y se
  mostrará cómo observar el ciclo de acción, los criterios de finalización y las
  restricciones de permisos.
generation:
  model: openai/gpt-oss-120b
  promptVersion: v5
  contextHash: 1df48c8b441347b2e51141c4b39627e311811d73f5eba6f0705f8e4e2be91de1
---

## Por qué ahora

Los entornos de desarrollo y soporte técnico están evolucionando hacia arquitecturas híbridas donde parte del proceso sigue un guion rígido y otra parte se delega a agentes de IA que pueden elegir recursos en tiempo real. Esta tendencia responde a la necesidad de escalar la atención sin perder control sobre la seguridad y la trazabilidad. En el momento actual, los marcos de permisos y los protocolos de auditoría están lo suficientemente maduros como para permitir que los agentes actúen con autonomía limitada, lo que genera un punto de inflexión para los profesionales que ya utilizan asistentes de programación. Comprender cómo clasificar y gestionar estos dos tipos de flujo es esencial para diseñar soluciones robustas y auditables.

## Explicación y ejemplo

### Conceptos básicos

- **Flujo definido**: secuencia estática de pasos cuya lógica no cambia durante la ejecución. Cada paso tiene entradas y salidas bien especificadas y el control pasa de forma predecible de un paso al siguiente.
- **Agente con decisiones delegadas**: componente de IA que, al recibir una solicitud, evalúa el contexto y elige entre varias acciones posibles. La elección se basa en criterios aprendidos o en reglas explícitas y está sujeta a límites de permiso establecidos por la aplicación.

### Comparación de procesos

| Característica | Soporte con flujo predefinido | Asistente con decisiones delegadas |
|----------------|------------------------------|------------------------------------|
| **Entradas** | Tipo de incidencia, datos del cliente, SLA | Consulta del usuario, metadatos del documento, historial de interacción |
| **Salidas** | Estado de ticket, registro de acciones, respuesta estándar | Acción seleccionada (p.ej. buscar documento, escalar a humano), respuesta generada dinámicamente |
| **Límites** | No puede desviarse del guion; cualquier excepción requiere intervención manual | Limitado a operaciones permitidas por el *policy engine*; no puede ejecutar acciones fuera del alcance definido |
| **Observabilidad** | Registro lineal de eventos; fácil de auditar | Necesita trazado de decisiones (log de razonamiento, puntuaciones) para auditoría |

### Caso práctico gradual

1. **Escenario**: Un equipo de soporte recibe una petición de un cliente que necesita información sobre la política de privacidad. El proceso tradicional tendría los siguientes pasos:
   1. El agente de soporte abre el ticket y selecciona la categoría *Política*. 
   2. Se sigue una plantilla de respuesta estática que incluye un enlace fijo al documento oficial.
   3. El ticket se cierra.
   Este flujo es totalmente predefinido; cualquier variación (por ejemplo, el cliente solicita la versión más reciente) exige intervención manual.

2. **Escenario con agente delegante**: El mismo ticket se entrega a un asistente de IA con permiso para consultar un repositorio de documentos. El agente realiza:
   1. **Entrada**: Texto de la petición y metadatos del cliente.
   2. **Decisión**: Evalúa que la respuesta depende de la versión del documento. Según una regla de política, puede **consultar** la última versión mediante una llamada RAG.
   3. **Acción**: Invoca la herramienta *BuscarDocumento* con el prompt "política de privacidad" y un filtro de fecha.
   4. **Salida**: Obtiene el enlace a la versión más reciente y genera una respuesta personalizada.
   5. **Criterio de finalización**: El agente verifica que el enlace se haya entregado y que el cliente haya confirmado la recepción; si falla, escalará a un humano.

### Ciclo de acción y observación

- **Recepción** → *input* del usuario.
- **Evaluación** → agente decide entre *paso estático* o *consulta dinámica*.
- **Ejecución** → llamada a herramienta o uso de plantilla.
- **Verificación** → revisión del resultado (código de estado, presencia de datos esperados).
- **Registro** → log estructurado que incluye: `decision`, `tool_used`, `output_summary`, `permissions_checked`.

### Límites de permisos

Un agente solo puede ejecutar acciones cuyo *scope* está declarado en el *policy file* del proyecto. Por ejemplo, el agente puede leer documentos públicos pero no modificar bases de datos. Si la decisión implica una acción fuera del alcance, el motor de políticas devuelve un error `PermissionDenied`, y el agente debe delegar la tarea a un operador humano.

### Observabilidad práctica

```json
{
  "ticket_id": "T-8421",
  "decision": "consultar_documento",
  "tool": "BuscarDocumento",
  "output": "https://docs.example.com/politica-privacidad/v2.3.pdf",
  "permissions": "read_documents",
  "status": "exitoso"
}
```

Este registro permite rastrear quién tomó la decisión, qué recurso se utilizó y bajo qué permiso, facilitando auditorías posteriores.

### Resumen del flujo

- **Flujo definido**: secuencia rígida, bajo control total del diseñador, bajo observabilidad simple.
- **Agente delegante**: flexibilidad para elegir recursos, requerimiento de política de permisos y trazado de decisiones para mantener la auditabilidad.

Ambos enfoques pueden coexistir: etapas críticas pueden permanecer estáticas, mientras que pasos que requieran adaptación a datos cambiantes pueden delegarse al agente.

## Práctica

#### Objetivo de la práctica
Desarrollar una pequeña aplicación en Python que simule la clasificación de dos tipos de automatizaciones: una con flujo definido y otra con agente que decide qué documento consultar. El alumno debe observar el registro de decisiones y comprobar que se respetan los límites de permiso.

#### Paso a paso
1. **Preparar el entorno**
   ```bash
   python - <<'PY'
   import json
   from datetime import datetime
   
   # Simulación de política de permisos
   PERMISSIONS = {"read_documents": True, "modify_documents": False}
   
   # Plantilla estática para soporte
   def flujo_definido(ticket):
       response = {
           "ticket_id": ticket["id"],
           "action": "usar_plantilla",
           "output": "https://docs.example.com/politica-privacidad/v1.0.pdf",
           "status": "exitoso",
           "timestamp": datetime.utcnow().isoformat()
       }
       return response
   
   # Simulación de herramienta de búsqueda de documento
   def buscar_documento(consulta):
       # En un caso real se llamaría a un motor RAG; aquí devolvemos una URL ficticia
       return f"https://docs.example.com/{consulta.replace(' ', '-')}/v2.3.pdf"
   
   # Agente con decisión delegada
   def agente_delegante(ticket):
       # Decisión simple basada en la categoría del ticket
       if ticket["category"] == "politica_privacidad":
           if not PERMISSIONS.get("read_documents"):
               return {"error": "PermissionDenied"}
           doc_url = buscar_documento("politica privacidad")
           decision = {
               "ticket_id": ticket["id"],
               "action": "consultar_documento",
               "output": doc_url,
               "status": "exitoso",
               "timestamp": datetime.utcnow().isoformat()
           }
           return decision
       else:
           # Caída a flujo definido para otras categorías
           return flujo_definido(ticket)
   
   # Conjunto de tickets de ejemplo
   tickets = [
       {"id": "T-1001", "category": "politica_privacidad", "text": "Necesito la política de privacidad actualizada."},
       {"id": "T-1002", "category": "reset_password", "text": "Olvidé mi contraseña."}
   ]
   
   # Procesar cada ticket y registrar la salida
   logs = []
   for t in tickets:
       result = agente_delegante(t)
       logs.append(result)
   
   print(json.dumps(logs, indent=2, ensure_ascii=False))
   PY
   ```
2. **Ejecutar el script** y observar la salida JSON. El primer ticket debe contener una URL generada dinámicamente; el segundo debe usar la plantilla estática.
3. **Modificar la política** cambiando `PERMISSIONS["read_documents"]` a `False` y volver a ejecutar. El agente debe devolver un error `PermissionDenied` para el primer ticket, demostrando que el límite de permiso se respeta.
4. **Registrar los resultados** en un archivo `log.json` y verificar manualmente que cada registro incluya los campos `ticket_id`, `action`, `output` (o `error`), `status` y `timestamp`.

#### Criterios de evaluación
- El script se ejecuta sin errores.
- Los dos tickets producen salidas diferentes según el modelo de flujo.
- El control de permisos impide la consulta cuando está deshabilitado.
- El registro contiene la información requerida para auditoría.

Al completar la práctica, el alumno habrá implementado una comparación concreta entre flujos estáticos y decisiones delegadas, y habrá observado cómo los permisos influyen en el comportamiento del agente.

## Comprobaciones

1. ¿Qué acción realiza el agente cuando la categoría del ticket es "politica_privacidad" y el permiso `read_documents` está habilitado?
Respuesta: Ejecuta la herramienta `buscar_documento` y devuelve una URL del documento más reciente.
2. Si se desactiva el permiso `read_documents`, ¿qué resultado devuelve el agente para el mismo ticket?
Respuesta: Devuelve un diccionario con la clave `error` y el valor "PermissionDenied".

## Cierre

Esta lección ha permitido diferenciar claramente entre flujos predefinidos y agentes con decisiones delegadas, así como observar el impacto de los permisos en la ejecución. En la próxima lección se explorará la evaluación de la calidad de las decisiones del agente mediante métricas de precisión y cobertura, sin entrar aún en la optimización de los modelos.
