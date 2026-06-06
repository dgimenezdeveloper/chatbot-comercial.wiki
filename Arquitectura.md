# Arquitectura Backend — Decisiones y Justificación

Este documento documenta las decisiones técnicas y operativas tomadas para el backend del chatbot comercial.

## Resumen del Stack Aprobado

- Runtime: `python:3.11-slim` (contenedor)
- Framework: `FastAPI` (async) + `Pydantic v2` + `pydantic-settings`
- ASGI: `uvicorn[standard]`
- ORM: `SQLAlchemy 2.x` en modo `async` + driver `asyncpg`
- DB persistente: `PostgreSQL 16` (servicio `db` en compose)
- Caché/Estado: `Redis 7` (servicio `redis` en compose) — TTL 24h para contexto conversacional
- Mensajería: `WhatsApp Business API (WABA)` — canal oficial (Meta)
- Calendario: `Google Calendar API v3` (OAuth2)
- Contenerización: `Docker` + `Docker Compose` (obligatorio)
- LLM integration / orchestration: `MCP (Model Context Protocol)` + `JSON-RPC` para herramientas

## Por qué estas elecciones (breve)

- FastAPI: ecosistema IA maduro (LangChain, Transformers), async nativo y documentación automática (Swagger/OpenAPI).
- Pydantic v2: rendimiento y API de validación renovada; usar `pydantic-settings` para configuración tipada.
- SQLAlchemy 2.x + asyncpg: soporte async completo, recomendado para apps ASGI.
- Redis: acceso ultrarrápido a los últimos mensajes (HOT cache); TTL 24h para limpieza automática.
- WABA: solución oficial, webhooks nativos y modelo de precios compatible con flujo cliente-inicia (CSW 24h → gratis).

## Arquitectura de Contexto Conversacional (detallada)

1. Ingesta: mensajes entrantes llegan por webhook WABA → `POST /api/v1/webhook`.
2. Lookup rápido: backend intenta `GET` de la clave `conv:{user_id}:recent` en Redis (lista/LPUSH).
3. Fallback: si no hay caché, consultar PostgreSQL por `conversations` (indexadas) y recuperar últimos N mensajes; escribirlos a Redis.
4. Preparación de contexto: aplicar políticas de truncado o resumen (usar LLM o función de resumen) antes de enviar al proveedor LLM.
5. LLM call: enviar `context + prompt` al modelo (vía cliente OpenAI/Anthropic/Llama/agent) — preferir llamadas async.
6. Persistencia y cache update: insertar ambos mensajes en PostgreSQL y actualizar lista Redis con nuevo TTL de 24h.

Ejemplo de TTL en Redis (pseudo-Python):

```python
from redis.asyncio import Redis

redis = Redis.from_url(settings.REDIS_URL)

async def push_message(user_id: str, message: dict):
    key = f"conv:{user_id}:recent"
    await redis.lpush(key, json.dumps(message))
    await redis.expire(key, 24 * 3600)  # TTL 24h

async def get_recent(user_id: str, n: int = 15):
    key = f"conv:{user_id}:recent"
    items = await redis.lrange(key, 0, n - 1)
    return [json.loads(x) for x in items]
```

## Recomendaciones de implementación

- Usar SQLAlchemy 2.x en modo async y `asyncpg` como driver:

```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from sqlalchemy.orm import sessionmaker

engine = create_async_engine(settings.DATABASE_URL.replace("postgresql://", "postgresql+asyncpg://"))
AsyncSessionLocal = sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)
```

- Separar schemas Pydantic (API) de modelos ORM.
- Tests: usar `httpx.AsyncClient` y `pytest` para pruebas async.

## WhatsApp (WABA) — detalles operativos

- Webhook: `GET` para verificación (`hub.challenge`) y `POST` para recibir mensajes; validar signatures si aplica.
- Envío: `POST https://graph.facebook.com/{META_API_VERSION}/{PHONE_NUMBER_ID}/messages` con Bearer token (`WHATSAPP_TOKEN`).
- Auditar `pricing` en webhooks (`statuses`) para detectar cargos (`pricing.billable`).
- Tokens: generar un System User Token de larga duración (permanente) para evitar expiraciones en desarrollo.

## MCP y JSON-RPC

- MCP es el estándar recomendado para exponer herramientas y datos al LLM. Implementar un servidor MCP/JSON-RPC que permita acciones como `create_event`, `query_db`, `send_whatsapp`.
- JSON-RPC facilita llamadas remotas y descubrimiento de métodos por parte del LLM. Mantener esquema de seguridad y límites por método.

Ejemplo (conceptual) de método JSON-RPC expuesto al LLM:

```json
{
  "jsonrpc": "2.0",
  "method": "create_event",
  "params": {"turno_id": 123, "fecha_hora": "2026-06-08T10:00:00"},
  "id": 1
}
```

## Google Calendar — flujo resumido

- Librerías: `google-auth`, `google-auth-oauthlib`, `google-api-python-client`.
- Flujo: Oauth2 (autorizar emprendedor) → almacenar credenciales cifradas (DB) → `service.events().insert()` para crear eventos.
- Manejar scopes y refresh tokens; implementar modo mock si no hay credenciales.

## Docker / Dev workflow

- `Dockerfile` basado en `python:3.11-slim` con `PYTHONDONTWRITEBYTECODE=1` y `PYTHONUNBUFFERED=1`.
- `docker-compose.yml` con servicios `api`, `db` (Postgres 16), `redis` (Redis 7).
- Volúmenes mapeados para `api` (live reload) y volúmenes persistentes para `db` y `redis`.

Comandos rápidos:

```bash
cd backend
cp .env.example .env
docker compose up --build
```

## Enlaces y referencias internas

- Investigación WABA: [WhatsApp API Research](https://github.com/dgimenezdeveloper/chatbot-comercial/wiki/Backend:-Whatsapp-API-Research) 
- Docker-first templates: [Preparar Entorno de Desarrollo Issue #15](https://github.com/dgimenezdeveloper/chatbot-comercial/issues/15)
- Endpoints y schemas: [Definir Endpoints Issue #16](https://github.com/dgimenezdeveloper/chatbot-comercial/issues/16)


---

Para cambios en la arquitectura o nuevas integraciones, actualizar este archivo y `backend/README.md`.
