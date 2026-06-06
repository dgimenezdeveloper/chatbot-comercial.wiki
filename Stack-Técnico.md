# Backend — Chatbot Comercial (FastAPI + Docker-first)

Este backend implementa la API del chatbot comercial (canal WhatsApp WABA) y el panel web del emprendedor. Todas las decisiones de stack están validadas y documentadas.

**Resumen rápido**
- Runtime: Python 3.11 (en contenedor Docker)
- Framework: FastAPI (async) + Pydantic v2
- ASGI: Uvicorn[standard]
- Base de datos: PostgreSQL 16 (persistencia histórica)
- Caché / Estado: Redis 7 (capa HOT, TTL 24h)
- ORM/Migrations: SQLAlchemy 2.x (modo async) + Alembic
- Mensajería: WhatsApp Business API (Meta WABA) — OFICIAL (Baileys descartado)
- Calendario: Google Calendar API (OAuth2)
- Contenerización: Docker + Docker Compose (obligatorio)
- LLM integration: MCP (Model Context Protocol) / JSON-RPC for tools

## Principios clave

- Docker-first: ningún desarrollador instala Python, PostgreSQL ni Redis localmente. Levantar todo con `docker compose up --build`.
- Estado conversacional: Redis como cache HOT (últimos mensajes, TTL 24h) → PostgreSQL para historial y auditoría → ensamblado de contexto para el LLM.
- Canal oficial: WhatsApp Cloud API (WABA) de Meta. Evitar soluciones no oficiales (Baileys/whatsapp-web.js) por riesgo de baneo y ToS.

## Stack aprobado y justificación

- **FastAPI (Python 3.11+)**: estándar para servicios IA en 2026; async nativo, integración con Pydantic v2, ecosistema (LangChain, Transformers, OpenAI SDK).
- **Pydantic v2 + pydantic-settings**: validación y settings tipadas, recomendado para separar schemas y configuraciones.
- **Uvicorn[standard]**: servidor ASGI ligero y recomendado para producción/local con `--reload` en dev.
- **SQLAlchemy 2.x (async) + asyncpg**: acceso relacional async, soporte oficial para migraciones con Alembic.
- **PostgreSQL 16**: persistencia ACID para historial de conversaciones, índices por user_id + timestamp.
- **Redis 7**: caché para estado conversacional, streams/pubsub y opcional vector DB (RedisVector) para RAG.
- **WhatsApp Business API (WABA)**: webhooks nativos, tokens Bearer, sandbox de desarrollo; modelo de precios compatible con flujo cliente-inicia (CSW 24h → gratis).
- **Google Calendar API (v3)**: OAuth2 para sincronizar turnos/reservas del panel admin.
- **MCP / JSON-RPC**: protocolo estándar para exponer herramientas y contextos al LLM (compatible con Claude, ChatGPT y otros).

## Arquitectura de contexto conversacional (resumen)

1. Al recibir mensaje → intentar recuperar últimos N mensajes desde Redis.
2. Si no hay caché, leer desde PostgreSQL y poblar Redis.
3. Preparar contexto (resumir/truncar si excede tokens) → enviar al LLM.
4. Guardar interacción en PostgreSQL + actualizar Redis (TTL 24h).

Beneficios: latencia baja, persistencia histórica y escalabilidad.

## Endpoints y roles (arquitectura dual)

- Panel emprendedor (admin): rutas protegidas JWT bajo `/api/v1/admin/*` — gestión servicios/productos/FAQ/turnos/calendario.
- Chatbot cliente final: `/api/v1/chat` (entrada) y `/api/v1/webhook` (WABA webhook) — público o autenticado por WABA.

## Google Calendar — integración

- Uso: `google-auth`, `google-auth-oauthlib`, `google-api-python-client`.
- Flujo: OAuth2 (user consent) para que el emprendedor vincule su calendario → crear/listar/cancelar eventos desde `app/services/calendar_service.py`.
- Modo mock: si no hay credenciales, crear eventos en modo mock para permitir desarrollo local.

## WhatsApp (WABA) — decisiones operativas

- Usar WhatsApp Cloud API (Meta) desde el inicio; las webhooks y tokens Bearer son estándar.
- Baileys y otras librerías basadas en WhatsApp Web están descartadas por violación de ToS y riesgo de baneo.
- Guardar en `.env` variables: `WHATSAPP_TOKEN`, `WHATSAPP_VERIFY_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_BUSINESS_ACCOUNT_ID`, `META_API_VERSION`.


## Archivos y recursos importantes

- Plantillas y ejemplos de `Dockerfile` y `docker-compose.yml`: ver [Preparar Entornor del Backend Issue #15](https://github.com/dgimenezdeveloper/chatbot-comercial/issues/15).
- Investigación WABA y tokens: [WhatsApp API Reasearch](https://github.com/dgimenezdeveloper/chatbot-comercial/wiki/Whatsapp-API-Research).
- Arquitectura detallada y decisiones: [Arquitectura] (https://github.com/dgimenezdeveloper/chatbot-comercial/wiki/Arquitectura).

---

Para detalle completo de la arquitectura y justificaciones técnicas consulte [Arquitectura](https://github.com/dgimenezdeveloper/chatbot-comercial/wiki/Arquitectura).


