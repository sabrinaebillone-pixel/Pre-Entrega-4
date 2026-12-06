# Pre-Entrega 4 — Sincronización del Cerebro Agéntico con Ecosistemas de Negocio

**Autora:** Sabrina Elizabeth Billone  
**Workflow:** `Pre-Entrega4 Auto Av.` (`checkpoint4_sabrina_billone.json`)

## Arquitectura e Integraciones
- **Casilla de correo (Gmail):** `1. Gmail Trigger` (correos no leídos) y `10. Gmail Create Draft (HITL)` (generación de borrador para revisión humana antes del envío).
- **CRM (Airtable — Base `TRABAJOS`, Tabla `CRM_Checkpoint4`):** `7. Airtable Look Up` por `{Email}`, bifurcación en `8. IF Existe en Airtable` y escritura idempotente vía `9a. Airtable Update` o `9b. Airtable Create`.
- **Canal del equipo (Telegram):** `11. Set Filtro Telegram` y `12. Telegram Notificar Equipo` con payload limpio y resumido.
- **Agente de IA y Memoria:** `5. AI Agent` con `Groq Chat Model` y `Simple Memory` indexada por email del remitente.

## Controles Clave Implementados
1. **Corte de bucle infinito (`2. IF Anti Auto-Reply`):** descarta respuestas automáticas (`Auto-reply`, `Out of office`, `Undeliverable`) y remitentes `no-reply@`.
2. **Prevención de duplicados / Error 409 (`7. Airtable Look Up` + `8. IF Existe en Airtable`):** busca el contacto antes de crear un registro nuevo; si ya existe, actualiza.
3. **Barrera Human-in-the-Loop (`10. Gmail Create Draft (HITL)`):** crea un borrador en Gmail en lugar de enviar respuestas automáticas sin supervisión.
4. **Limpieza y validación de payload (`3. Set Limpieza Inicial`, `4. IF Validar Payload (Anti-400)`, `6. Set Payload Limpio`, `11. Set Filtro Telegram`):** normaliza campos, valida que el correo no esté vacío y evita enviar datos pesados o sin depurar.

## Capturas de Credenciales y Ejecución
### Conexiones y Credenciales Activas en n8n
![Credenciales en n8n](credenciales.png)

### Ejecución del Flujo (Alta y Actualización en Airtable)
![Ejecución en n8n](ejecucion-crear.png)

### Borradores en Gmail (HITL) y Notificación en Telegram
![Borradores en Gmail](borradores-gmail.png)
![Notificación en Telegram](telegram.png)
