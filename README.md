# Checkpoint 4: Sincronización del Cerebro Agéntico con Ecosistemas de Negocio

**Autor:** Jarrinson Agudelo Vivas
**Proyecto:** Orquestador multi-agente con memoria para una firma contable y tributaria
**Archivo:** `checkpoint4_jarrinson_agudelo.json`

## Herramientas conectadas (OAuth2)

| Rol | Herramienta | Operaciones |
|---|---|---|
| CRM | HubSpot | Buscar, crear y actualizar contactos |
| Casilla de correo | Gmail | Leer correos entrantes y crear borradores |
| Canal del equipo | Slack | Publicar un aviso |

## Flujo de correo

Gmail Trigger → IF anti auto-reply → Agente redactor → Set de limpieza → IF email válido → Look up en HubSpot → Update o Create → Create Draft → Set para Slack → Aviso en Slack

## Controles

1. **Anti bucle:** descarta auto-replies, out of office, undeliverable, no-reply@, donotreply@, mailer-daemon@ y correos con encabezado `auto-submitted`.
2. **Anti duplicados (error 409):** busca el contacto por email antes de crearlo.
3. **Human-in-the-loop:** el flujo solo crea borradores, no envía correos.
4. **Payload limpio (error 400):** nodo Set y validación del formato del email; Slack recibe solo un texto corto, sin adjuntos.

## Mínimo privilegio

Alcance operativo recomendado: contactos de HubSpot (lectura y escritura), lectura y borradores en Gmail y publicación de mensajes en Slack. Las conexiones administradas de n8n Cloud solicitan permisos predefinidos; para restringirlos se requiere una aplicación OAuth propia.

## Credenciales

![Credentials de n8n](credentials.png)

## Importación

En n8n: Import from File. Luego se deben asignar las credenciales propias. La rama de chat usa además los sub-workflows Worker 1 y Worker 2 y una base de Airtable.
