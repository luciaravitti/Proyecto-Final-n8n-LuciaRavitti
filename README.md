# Asistente Inteligente de Atención al Cliente y Gestión de Tickets (E-commerce Indumentaria)

**Autora:** Lucía Ravitti  
**Curso:** Automatización de Flujos de Trabajo con n8n — Comisión 97445 (Coderhouse)  
**Fecha:** Diciembre 2026  

---

## 1. Problema de Negocio y Caso de Uso

En una tienda e-commerce de indumentaria, el equipo de soporte recibe diariamente un alto volumen de consultas repetitivas (tiempos y costos de envío, políticas de cambios, medios de pago y estado de pedidos), además de reclamos que sí requieren intervención humana (prendas con fallas, demoras críticas o casos fuera de política).

Atender todo de forma manual genera:
- Demoras en las respuestas de primera línea.
- Saturación del equipo humano con preguntas frecuentes.
- Falta de trazabilidad cuando un reclamo queda perdido en el chat sin registro formal.

**Solución implementada:** Un flujo automatizado en **n8n Cloud** que combina un **Agente de IA** con arquitectura **RAG** (`Simple Vector Store`), consulta en tiempo real a base de datos de pedidos (`Google Sheets`), enrutamiento condicional (`If`), registro automático de tickets de escalado y manejo de errores con salida de contingencia (*fallback*).

---

## 2. Arquitectura y Flujo de Trabajo

El workflow está organizado visualmente en **4 bloques** con *Sticky Notes* para facilitar su lectura y mantenimiento:

1. **Ingesta RAG (Bloque Verde):** Carga manual de políticas de la tienda y preguntas frecuentes (FAQ) vectorizadas mediante **Embeddings Google Gemini** dentro de `Simple Vector Store`.
2. **Agente + 2 Fuentes de Datos (Bloque Violeta):** Un `AI Agent` impulsado por **Google Gemini** que recibe los mensajes desde `When chat message received` y dispone de dos herramientas autónomas:
   - `Simple Vector Store1` (consulta semántica de políticas/FAQ vía RAG).
   - `Pedidos_Tienda` (`Google Sheets Tool` — `Get row(s) in sheet` para consultar estado y seguimiento de pedidos por número).
3. **Decisión y Enrutamiento (Bloque Rojo):** Nodo `If` que evalúa si la respuesta del agente contiene el marcador interno `DERIVAR_HUMANO: SI` (`Ignore Case` activo):
   - **Rama `True`:** Registra automáticamente una nueva fila en la hoja `Tickets_Soporte` (`Append row in sheet`) con `fecha`, `session_id`, `consulta_cliente`, `accion` (`DERIVAR_HUMANO`) y `estado` (`Pendiente`).
   - **Rama `False`:** Pasa por `Edit Fields2` para limpiar la etiqueta interna (`DERIVAR_HUMANO: NO`) y devolver una respuesta limpia al cliente sin escalar.
4. **Manejo de Error / Fallback (Bloque Naranja):** El nodo `AI Agent` está configurado con `On Error: Continue (using error output)`. Ante un timeout o fallo de API de Gemini/RAG, la salida `Error` deriva hacia `Edit Fields1`, devolviendo un mensaje de contingencia amigable sin interrumpir la ejecución del flujo.

### Capturas del Proyecto
- **Canvas completo en n8n:** `capturas/canvas-workflow.png` *(reemplazar por la ruta real de tu captura)*
- **Registro de ticket en Google Sheets (`Tickets_Soporte`):** `capturas/tickets-soporte.png` *(reemplazar por la ruta real de tu captura)*

---

## 3. Justificación Técnica: Nube vs. Local y Elección de Modelo

### n8n Cloud vs. n8n Local
Se eligió **n8n Cloud** porque:
- Ofrece disponibilidad continua (24/7) para atender consultas de clientes sin depender de una PC encendida ni de túneles locales (`ngrok`).
- Simplifica la gestión de credenciales OAuth con Google Sheets y webhooks/chat en producción.
- Reduce la fricción de mantenimiento para una tienda e-commerce pequeña o mediana.

### Google Gemini como LLM y Embeddings
Se seleccionó **Google Gemini** (tanto para el modelo conversacional como para los embeddings en el RAG) por:
- Excelente relación costo/rendimiento (con capa gratuita ideal para prototipado y pruebas de integración).
- Buen desempeño en español para clasificación de intenciones y uso de herramientas (*tool calling*).
- Integración nativa dentro de los nodos de IA de n8n.

---

## 4. Base de Datos en Google Sheets (`Tienda_Ropa_Automatizacion`)

El documento de Google Sheets cuenta con dos pestañas:

- **`Pedidos_Tienda` (Lectura / Tool del Agente):** Contiene el listado de pedidos (`1001`, `1002`, etc.) con su estado y datos de seguimiento para que el agente responda consultas en tiempo real.
- **`Tickets_Soporte` (Escritura / Escalado):** Registra cada caso que requiere atención humana con las columnas:
  - `fecha` (`{{ $now.toISO() }}`)
  - `session_id` (`{{ $('When chat message received').item.json.sessionId }}`)
  - `consulta_cliente` (`{{ $('When chat message received').item.json.chatInput }}`)
  - `accion` (`DERIVAR_HUMANO`)
  - `estado` (`Pendiente`)

---

## 5. System Prompt del AI Agent

```text
Sos el asistente virtual de atención al cliente de una tienda e-commerce de indumentaria.
Respondé siempre en español, de forma clara, amable y concisa.

Reglas de operación:
1. Para consultas sobre envíos, tiempos de entrega, medios de pago, talles o políticas de cambio, utilizá la herramienta de base de conocimiento (RAG / Simple Vector Store).
2. Si el cliente consulta por el estado o seguimiento de un pedido con número (ej. 1001, 1002), utilizá la herramienta de Google Sheets (Pedidos_Tienda) para buscarlo y devolver su estado real.
3. Si el cliente presenta un reclamo (ej. prenda fallada/manchada), consulta por un pedido inexistente o realiza una pregunta fuera de la documentación disponible, indicá que lo vas a derivar con un representante humano y agregá al final, en una línea aparte:
DERIVAR_HUMANO: SI
4. En cualquier otro caso resuelto correctamente sin necesidad de escalar, agregá al final, en una línea aparte:
DERIVAR_HUMANO: NO
```

---

## 6. Análisis de ROI (Retorno de Inversión Estimado)

Suponiendo un escenario conservador para una tienda online en crecimiento:

| Métrica | Antes (100% manual) | Después (Con n8n + IA) |
| :--- | :--- | :--- |
| Consultas mensuales | ~300 mensajes | ~300 mensajes |
| Tiempo promedio por respuesta | 4 minutos | Automático (instantáneo en ~75% de casos) |
| Horas operativas invertidas/mes | ~20 horas | ~5 horas (solo casos escalados) |
| Trazabilidad de reclamos | Manual / dispersa en el chat | 100% registrada en `Tickets_Soporte` |

- **Ahorro estimado:** ~15 horas mensuales de atención operativa.
- **Impacto directo:** Respuestas inmediatas 24/7 para consultas frecuentes y estado de pedidos, liberando al equipo humano para resolver únicamente reclamos y casos complejos con información ya estructurada.

---

## 7. Manejo de Errores, Pruebas Realizadas y Estructura del Repositorio

### Casos de prueba validados
1. **Consulta FAQ (RAG):** *"¿Cuánto tarda el envío a CABA?"* → Resuelto con base de conocimiento, rama `False` (sin ticket nuevo).
2. **Consulta de pedido (Sheets Tool):** *"¿Dónde está mi pedido 1001?"* → Consulta en `Pedidos_Tienda`, rama `False` (respuesta limpia con estado y seguimiento).
3. **Reclamo / Escalado humano:** *"Quiero hacer un reclamo porque la remera vino fallada"* → Rama `True`, registro automático exitoso en `Tickets_Soporte` con `accion: DERIVAR_HUMANO` y `estado: Pendiente`.
4. **Contingencia (Error output):** `AI Agent` configurado con `Continue (using error output)` conectado a `Edit Fields1` para evitar la caída del flujo ante fallos de red o límites de API.

### Estructura del repositorio
```text
├── README.md
├── workflow/
│   └── Proyecto Final - Lucia Ravitti.json
└── capturas/
    ├── captura_tickets_soporte.png
    └── captura_tickets_soporte.png
```
