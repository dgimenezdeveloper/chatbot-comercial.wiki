# Chatbot Inteligente de Atención y Gestión Comercial

> **Resolución de Issue:** Este documento da respuesta y cierre a la investigación técnica solicitada en el issue **[#14](https://github.com/dgimenezdeveloper/chatbot-comercial/issues/14)** 
> 
> Documento de investigación técnica para la Wiki del proyecto. Complementa la página [Backend](https://github.com/dgimenezdeveloper/chatbot-comercial/wiki/Backend), [Arquitectura](https://github.com/dgimenezdeveloper/chatbot-comercial/wiki/Arquitectura) y [Stack Técnico](https://github.com/dgimenezdeveloper/chatbot-comercial/wiki/Stack-T%C3%A9cnico).
 
## Índice
 
1. [Visión general del producto](#1-visión-general-del-producto)
2. [Arquitectura dual de usuarios](#2-arquitectura-dual-de-usuarios)
3. [FastAPI + Python 3.11+](#3-fastapi--python-311)
4. [PostgreSQL como base de datos persistente](#4-postgresql-como-base-de-datos-persistente)
5. [Redis como caché de estado conversacional](#5-redis-como-caché-de-estado-conversacional-hot)
6. [Docker + Docker Compose como entorno obligatorio](#6-docker--docker-compose-como-entorno-obligatorio)
7. [Integración con Google Calendar API](#7-integración-con-google-calendar-api)
8. [Arquitectura MCP y JSON-RPC para integración con LLMs](#8-arquitectura-mcp-model-context-protocol-y-json-rpc)
9. [Diagrama general de flujo de mensajes](#9-diagrama-general-de-flujo-de-mensajes)
10. [Referencias](#10-referencias)
---
 
## 1. Visión general del producto
 
El producto es un **chatbot comercial inteligente** que resuelve un problema concreto de emprendedores y pequeños negocios: la atención al cliente manual vía WhatsApp o redes sociales genera demoras, pérdida de ventas, desorganización y sobrecarga operativa.
 
La solución propuesta combina:
 
- Un **sitio web funcional** (home, "quiénes somos", problemática, solución) con **login para el emprendedor**.
- Un **panel de administración** donde el emprendedor gestiona su catálogo de productos/servicios, FAQ, datos del emprendimiento y calendario de turnos.
- Un **chatbot inteligente conectado a WhatsApp (WABA)** que atiende a los clientes finales del emprendedor: responde consultas, muestra catálogo, gestiona turnos, genera presupuestos básicos y deriva a atención humana cuando es necesario.
Esta arquitectura nace **con IA desde el día uno** (agentes/LLM + MCP), dejando atrás el modelo de bot de flujos estrictos tipo "opción 1, 2, 3".
 
---
 
## 2. Arquitectura dual de usuarios
 
El sistema contempla **dos tipos de usuario con experiencias completamente distintas**, que comparten el mismo backend y la misma base de datos, pero acceden por canales diferentes:
 
### (a) Emprendedor — Panel Web (Backoffice)
 
- **Acceso**: vía navegador, con **login** (registro + autenticación).
- **Funciones principales**:
  - Alta, edición y baja de **productos/servicios** (catálogo).
  - Configuración de **FAQ** del negocio (preguntas frecuentes y respuestas).
  - Gestión de **datos del emprendimiento** (nombre, descripción, horarios, contacto, dirección).
  - Gestión de **calendario / disponibilidad de turnos** (integración con Google Calendar).
  - Visualización de **historial de conversaciones**, leads capturados y métricas básicas (dashboard).
  - Configuración de reglas de derivación a atención humana.
- **Flujo (User flow)**: `INICIO → ¿Tiene cuenta? → (No) Registro → completar datos del negocio → validación → cuenta creada → DASHBOARD` / `(Sí) Login → validación de credenciales → DASHBOARD`.
### (b) Cliente del emprendedor — Chatbot WhatsApp
 
- **Acceso**: vía **WhatsApp** (WABA - WhatsApp Business Account, a través de WhatsApp Cloud API).
- **Funciones principales**:
  - Recibir **mensaje de bienvenida** y **menú principal interactivo**.
  - **Turnos**: reservar, ver próximos turnos, modificar o cancelar.
  - **Catálogo**: navegar categorías, ver productos/precios, consultar stock, confirmar pedido.
  - **FAQ / Consultas**: realizar preguntas en lenguaje natural, recibir respuesta generada (LLM + RAG sobre FAQ del negocio).
  - **Derivación a humano**: cuando el bot no puede resolver la consulta o el cliente lo solicita explícitamente.
- **Flujo conversacional**: `INICIO → Mensaje de bienvenida → Menú principal → [TURNOS | CATÁLOGO | FAQ | Hablar con representante] → ... → vuelta al Menú principal`.
### Por qué esta separación es clave para el backend
 
Ambos flujos **comparten entidades de datos** (usuario/negocio, catálogo, FAQ, turnos, conversaciones) pero requieren:
 
- **Autenticación distinta**: JWT/sesión web para el emprendedor vs. identificación por número de teléfono (WhatsApp ID) para el cliente final, sin login tradicional.
- **Modelos de permisos distintos**: el emprendedor tiene operaciones CRUD sobre "su" negocio; el cliente solo interactúa con el bot dentro del contexto de un negocio específico.
- **Canales de entrada distintos**: REST/WebSocket desde el frontend React (panel) vs. Webhooks de WhatsApp Cloud API (chatbot).
Esto se traduce en **dos grupos de endpoints** dentro de la misma API FastAPI (por ejemplo `/api/v1/admin/*` y `/api/v1/whatsapp/*` o `/api/v1/chatbot/*`), compartiendo la capa de servicios y de datos.
 
---
 
## 3. FastAPI + Python 3.11+
 
### Por qué FastAPI
 
FastAPI (sobre Python 3.11+) es el framework elegido como **orquestador principal del backend**, por las siguientes razones:
 
- **Estándar de facto para IA/LLM**: LangChain, SDKs de Anthropic/OpenAI y la mayoría de las herramientas de orquestación de agentes están escritas en Python y maduran primero en este ecosistema.
- **Async nativo**: maneja de forma eficiente WebSockets (chat en tiempo real con el panel) y llamadas concurrentes a servicios externos (LLM, WhatsApp Cloud API, Google Calendar API).
- **Tipado con Pydantic**: valida automáticamente request/response, reduciendo errores de contrato entre frontend y backend.
- **Documentación automática**: Swagger UI y ReDoc generados sin esfuerzo adicional, facilitando el trabajo de QA y Frontend.
- **Performance**: comparable a Node.js en benchmarks recientes, sin sacrificar productividad.
- **Despliegue ligero**: corre sobre Uvicorn (ASGI), apto para contenedores Docker pequeños.
### Python 3.11+
 
Se fija como mínimo Python 3.11 por:
 
- Mejoras de performance significativas respecto a 3.10 (hasta ~25% en benchmarks generales del intérprete).
- Mejor soporte de `asyncio` y manejo de excepciones en tareas concurrentes (`ExceptionGroup`), útil para múltiples llamadas paralelas (LLM + DB + Calendar API).
- Compatibilidad plena con las versiones recientes de FastAPI, Pydantic v2, SQLAlchemy 2.x y librerías del ecosistema LangChain.
### Estructura sugerida del servicio backend (dentro del monorepo)
 
```
backend/
├─ app/
│  ├─ api/
│  │  ├─ v1/
│  │  │  ├─ admin/        # endpoints del panel del emprendedor
│  │  │  ├─ chatbot/       # endpoints/webhooks del chatbot WhatsApp
│  │  │  ├─ catalog/
│  │  │  ├─ faq/
│  │  │  ├─ calendar/
│  │  │  └─ auth/
│  ├─ core/                # configuración, seguridad, settings
│  ├─ db/                   # modelos SQLAlchemy, sesiones, migraciones (Alembic)
│  ├─ services/             # lógica de negocio (catálogo, turnos, contexto conversacional)
│  ├─ mcp/                  # cliente MCP, definición de tools/resources/prompts
│  ├─ schemas/              # modelos Pydantic (request/response)
│  └─ main.py               # entrypoint FastAPI
├─ tests/
├─ requirements.txt
└─ Dockerfile
```
 
### Endpoints base sugeridos
 
| Grupo | Ejemplos de endpoints |
|---|---|
| Auth | `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh` |
| Negocio / Panel | `GET/PUT /business/me`, `GET/POST/PUT/DELETE /catalog/items`, `GET/POST/PUT/DELETE /faq` |
| Calendario | `GET /calendar/availability`, `POST /calendar/appointments`, `PUT/DELETE /calendar/appointments/{id}` |
| Chatbot / WhatsApp | `POST /whatsapp/webhook` (recepción), `POST /whatsapp/send` (envío), `GET /conversations/{user_id}` |
| MCP | `GET /mcp/tools`, `POST /mcp/invoke` |
 
---
 
## 4. PostgreSQL como base de datos persistente
 
### Rol en la arquitectura
 
PostgreSQL funciona como la **capa de persistencia (cold storage)** del sistema, almacenando todo lo que debe sobrevivir más allá de una sesión o conversación puntual:
 
- **Usuarios** (emprendedores) y sus credenciales.
- **Datos del negocio**: información del emprendimiento, configuración de FAQ.
- **Catálogo**: productos/servicios, precios, stock, categorías.
- **Conversaciones e interacciones**: historial completo de mensajes entre clientes y el chatbot.
- **Turnos / Citas**: registros de reservas, vinculados (opcionalmente) a eventos de Google Calendar.
- **Leads / Contactos**: datos capturados de potenciales clientes.
- **Métricas**: eventos para el dashboard de Data Analytics (consultas recibidas, derivaciones, productos consultados, etc.).
### Por qué PostgreSQL (y no Firebase/Firestore)
 
- Es una **base de datos relacional** robusta, ideal para un modelo de datos con relaciones claras (negocio → catálogo → productos; usuario → conversaciones → mensajes; negocio → turnos).
- Evita el **vendor lock-in** de soluciones propietarias como Firestore.
- Permite **consultas analíticas complejas** (joins, agregaciones) necesarias para el dashboard de métricas de Data.
- Se integra naturalmente con **ORMs** como SQLAlchemy 2.x (Python), facilitando el trabajo conjunto entre Backend y Data.
- Compatible con proveedores administrados como **Supabase**, simplificando el despliegue sin perder portabilidad (Supabase es PostgreSQL estándar).
### Modelo de datos — entidades principales (alto nivel)
 
```
business (id, name, description, schedule, contact_info, ...)
users (id, business_id, email, password_hash, role, ...)
catalog_items (id, business_id, category, name, price, stock, description)
faq (id, business_id, question, answer, category)
appointments (id, business_id, customer_phone, datetime, status, google_event_id)
conversations (id, business_id, customer_phone, started_at, last_interaction_at)
messages (id, conversation_id, sender, content, timestamp, message_type)
leads (id, business_id, name, contact, source_conversation_id, created_at)
metrics_events (id, business_id, event_type, payload, created_at)
```
 
Esta estructura debe trabajarse **codo a codo entre Backend y Data**, dado que el equipo de Data definirá el modelo relacional definitivo y el ORM a utilizar.
 
### Migraciones
 
Se recomienda **Alembic** (compañero natural de SQLAlchemy) para versionar el esquema de base de datos dentro del repositorio, asegurando que todos los entornos (local vía Docker, staging, producción) estén sincronizados.
 
---
 
## 5. Redis como caché de estado conversacional (HOT)
 
### Problema que resuelve
 
El **cuello de botella** de un chatbot conversacional es la **gestión de memoria/contexto**: el bot debe "recordar" el hilo de la conversación de cada usuario para responder de forma coherente, sin consultar la base de datos completa en cada mensaje.
 
### Arquitectura de 3 capas
 
1. **Capa de Caché (HOT) — Redis**
   - Guarda los **últimos N mensajes** (ej. 10–15) por usuario/conversación.
   - **TTL de 24 horas**: limpieza automática de conversaciones inactivas, evitando crecimiento indefinido de memoria.
   - Acceso ultra-rápido (microsegundos) para la mayoría de las respuestas del chatbot.
2. **Capa de Persistencia — PostgreSQL**
   - Guarda **todo el historial** de conversaciones, sin límite de tiempo.
   - Permite recuperación de contexto extendido cuando Redis no tiene los datos (cache miss o expiración por TTL).
   - Tabla `messages` indexada por `conversation_id` / `customer_phone` y `timestamp`.
3. **Preparación de contexto para el LLM**
   - Al recibir un mensaje nuevo, se recuperan los últimos N mensajes (de Redis, o de PostgreSQL si no están en caché).
   - Si la conversación es muy larga, se **resume o trunca** para no exceder el límite de tokens del modelo.
   - Se agrega información relevante del negocio/usuario (nombre del cliente, preferencias, datos del negocio).
### Flujo de gestión de contexto
 
```
1. Usuario envía mensaje (WhatsApp) → Backend recibe vía webhook.
2. Backend busca contexto reciente:
     - Intenta obtener los últimos N mensajes desde Redis.
     - Si no hay (cache miss / TTL expirado), consulta PostgreSQL y repuebla Redis.
3. Backend prepara el contexto:
     - Combina mensajes recientes + datos del negocio/usuario.
     - Resume/recorta si excede el límite de tokens.
4. Envía contexto + mensaje actual al LLM (vía MCP).
5. Recibe respuesta del LLM.
6. Persiste la interacción:
     - Inserta mensajes (usuario y bot) en PostgreSQL.
     - Actualiza Redis con los nuevos mensajes (y renueva TTL).
     - Actualiza timestamp de última interacción.
7. Responde al usuario por WhatsApp.
```
 
### Ventajas
 
- Respuestas **rápidas y coherentes**.
- **Escalabilidad**: Redis absorbe la carga de lectura/escritura frecuente, PostgreSQL queda libre para análisis e historial.
- **Limpieza automática** vía TTL evita acumulación de datos transitorios.
- Patrón **adaptable a cualquier LLM** o herramienta de IA futura.
### Estructura de claves sugerida en Redis
 
```
conv:{business_id}:{customer_phone}:messages   → lista (últimos N mensajes, JSON)
conv:{business_id}:{customer_phone}:state      → hash (estado actual del flujo: menú activo, paso de un wizard, etc.)
conv:{business_id}:{customer_phone}:last_seen  → timestamp (para TTL / analítica)
```
 
---
 
## 6. Docker + Docker Compose como entorno obligatorio
 
### Principio
 
> **Ningún desarrollador instala Python, bases de datos ni dependencias directamente en su máquina.** Todo el entorno de desarrollo corre containerizado.
 
### Justificación
 
- **Paridad dev/prod**: el mismo `Dockerfile` (o uno muy similar) que corre en desarrollo se usa como base para producción, reduciendo el clásico "funciona en mi máquina".
- **Onboarding rápido**: un nuevo integrante del equipo (15 personas, múltiples roles) solo necesita Docker instalado para levantar **todo el stack** (backend, frontend, PostgreSQL, Redis) con un solo comando.
- **Aislamiento de versiones**: evita conflictos entre versiones de Python, Node, PostgreSQL o Redis instaladas localmente por cada persona.
- **Consistencia para QA**: el equipo de QA puede levantar el mismo entorno exacto para testing end-to-end.
### docker-compose.yml — servicios mínimos sugeridos
 
```yaml
version: "3.9"
 
services:
  backend:
    build: ./backend
    ports:
      - "8000:8000"
    env_file: .env
    depends_on:
      - postgres
      - redis
    volumes:
      - ./backend:/app
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
 
  frontend:
    build: ./frontend
    ports:
      - "5173:5173"
    volumes:
      - ./frontend:/app
    depends_on:
      - backend
 
  postgres:
    image: postgres:16
    restart: always
    environment:
      POSTGRES_USER: chatbot
      POSTGRES_PASSWORD: chatbot
      POSTGRES_DB: chatbot_comercial
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
 
  redis:
    image: redis:7-alpine
    restart: always
    ports:
      - "6379:6379"
    command: redis-server --save "" --appendonly no
 
volumes:
  pgdata:
```
 
### Buenas prácticas
 
- Variables sensibles (API keys de WhatsApp, Google Calendar, LLM) **siempre en `.env`**, nunca commiteadas (incluir `.env.example`).
- Un único `docker-compose.yml` en la raíz del monorepo, con `Dockerfile` propio por servicio (`backend/Dockerfile`, `frontend/Dockerfile`).
- Para producción, evolucionar hacia **Kubernetes + Helm**, manteniendo Docker Compose solo para desarrollo local.
- CI/CD (GitHub Actions) debe construir y testear usando las **mismas imágenes Docker**, garantizando consistencia con el entorno local.
---
 
## 7. Integración con Google Calendar API
 
### Objetivo
 
Permitir que el **emprendedor** gestione su **disponibilidad de turnos** desde el panel web, y que el **chatbot** pueda:
 
- Consultar horarios disponibles.
- Crear, modificar o cancelar turnos en nombre del cliente final.
- Mantener sincronizado el calendario del negocio (Google Calendar) con la tabla `appointments` de PostgreSQL.
### Flujo general
 
```
Panel del emprendedor
   └─ Conecta su cuenta de Google (OAuth 2.0)
        └─ Backend almacena tokens (access/refresh) de forma segura
             └─ Backend usa Google Calendar API para:
                  - Leer eventos / disponibilidad
                  - Crear eventos (nuevos turnos)
                  - Actualizar / eliminar eventos (modificación / cancelación)
 
Chatbot (WhatsApp)
   └─ Cliente solicita "reservar turno"
        └─ Backend consulta disponibilidad (Calendar API + tabla appointments)
             └─ Backend ofrece horarios libres al cliente
                  └─ Cliente confirma → Backend crea evento en Google Calendar
                       └─ Backend guarda referencia (google_event_id) en appointments
```
 
### Autenticación
 
- **OAuth 2.0** con scopes mínimos necesarios (`https://www.googleapis.com/auth/calendar.events` y, si se requiere lectura de disponibilidad general, `calendar.readonly`).
- El **emprendedor** autoriza la conexión una sola vez desde el panel; el backend almacena `access_token` y `refresh_token` asociados a su cuenta de negocio, refrescando el token automáticamente cuando expira.
- Los tokens se almacenan cifrados en PostgreSQL, asociados a la entidad `business`.
### Consideraciones técnicas
 
- Usar la librería oficial `google-api-python-client` (o `google-auth` + llamadas REST directas) desde el backend FastAPI.
- Las llamadas a Google Calendar API son **síncronas/bloqueantes** por naturaleza; en FastAPI deben ejecutarse en threads (`run_in_threadpool`) o mediante tareas asíncronas (Celery) para no bloquear el event loop, especialmente si el chatbot necesita responder en tiempo real.
- Mapear cada turno reservado vía chatbot a un **evento de Google Calendar** (`google_event_id` guardado en `appointments`), permitiendo bidireccionalidad: si el emprendedor cancela el evento desde Google Calendar, el sistema debe poder detectarlo (vía sincronización periódica o `watch`/webhooks de Calendar API) y actualizar el estado del turno en PostgreSQL.
- Para el **MVP**, una alternativa más simple es manejar la disponibilidad únicamente con la tabla `appointments` en PostgreSQL, y sincronizar hacia Google Calendar de forma asíncrona (vía Celery) como mejora incremental, evitando que la integración con Google bloquee el flujo conversacional crítico.
---
 
## 8. Arquitectura MCP (Model Context Protocol) y JSON-RPC
 
### ¿Qué es MCP?
 
**Model Context Protocol (MCP)** es un protocolo que permite que un modelo de lenguaje (LLM) **descubra y use herramientas externas** (tools), acceda a **recursos** (resources) y reciba **prompts predefinidos**, de forma estandarizada e interoperable (compatible con Claude, ChatGPT, Cursor, VSCode, entre otros).
 
### JSON-RPC 2.0
 
MCP se comunica internamente mediante **JSON-RPC 2.0**, un protocolo ligero para invocar funciones remotas usando mensajes JSON:
 
- **JSON**: todas las peticiones y respuestas son objetos JSON.
- **RPC (Remote Procedure Call)**: permite invocar métodos en un servidor remoto como si fueran funciones locales.
- **Sin estado**: cada petición es independiente (el estado conversacional lo gestiona la capa de Redis/PostgreSQL descrita en la sección 5, no el protocolo MCP en sí).
- **Bidireccional**: soporta peticiones, respuestas y notificaciones (mensajes sin respuesta).
### Arquitectura MCP de 3 capas en este proyecto
 
```
┌───────────────────────────────────────────────────────────────────┐
│         MCP HOST (Backend FastAPI)                                │
│          - Gestiona el flujo conversacional                       │
│          - Mantiene el contexto del usuario (Redis + PostgreSQL)  │
└───────────────────────┬───────────────────────────────────────────┘
                        │ JSON-RPC 2.0
┌───────────────────────▼────────────────────────────────────┐
│         MCP CLIENT (integrado en el backend)               │
│          - Se conecta a servidores MCP                     │
│          - Descubre herramientas disponibles               │
└─────────┬─────────────────────────┬──────────────────┬─────┘
          │                         │                  │
     ┌────▼─────────────┐     ┌─────▼──────┐    ┌──────▼──────┐
     │  TOOLS  │        │     | RESOURCES  │    │   PROMPTS   │
     │ - Consultar FAQ  │     | - Datos    │    │ - System    │
     │ - Generar        │     |   productos│    │   prompts   │
     │   presupuesto    │     | - Esquema  │    │ - Few-shot  │
     │ - Registrar      │     |   BD       │    │   examples  │
     │   cliente        │     | - Historial│    │             │
     │ - Consultar      │     └────────────┘    │             │
     │   disponibilidad │                       │             │
     │   (Calendar)     │                       │             │
     └──────────────────┘                       └─────────────┘
```
 
### Mapeo a las funcionalidades del chatbot
 
| Componente MCP | Ejemplos concretos en este proyecto |
|---|---|
| **Tools** | `consultar_faq(pregunta)`, `consultar_catalogo(categoria)`, `consultar_disponibilidad(fecha)`, `crear_turno(...)`, `generar_presupuesto(items)`, `registrar_lead(nombre, contacto)`, `derivar_a_humano(motivo)` |
| **Resources** | Catálogo de productos/servicios del negocio, esquema de la base de datos (para queries controladas), historial reciente de la conversación |
| **Prompts** | System prompt con el tono comercial del negocio, ejemplos few-shot de respuestas FAQ, instrucciones de cuándo derivar a un humano |
 
### Ventajas para el proyecto
 
- **Descubrimiento dinámico de herramientas**: el LLM conoce en tiempo de ejecución qué acciones puede ejecutar (consultar catálogo, crear turno, etc.) sin necesidad de hardcodear flujos rígidos.
- **Seguridad**: se puede definir, por ejemplo, qué herramientas están disponibles para un negocio según su plan, o restringir acciones sensibles (ej. solo el emprendedor puede modificar precios, nunca el chatbot del cliente).
- **Escalabilidad**: agregar una nueva funcionalidad (ej. "consultar métodos de pago") implica agregar una nueva *tool* MCP, sin reescribir el flujo conversacional completo.
- **Interoperabilidad**: si en el futuro se cambia de proveedor de LLM (de Claude a otro modelo compatible con MCP), la capa de herramientas se reutiliza sin cambios mayores.
### Ubicación en el backend
 
Dentro de la estructura propuesta en la sección 3, el módulo `app/mcp/` concentra:
 
- Definición de **tools** (funciones Python decoradas, expuestas vía MCP).
- Definición de **resources** (acceso de solo lectura a catálogo, FAQ, esquema).
- Definición de **prompts** (system prompts versionados, por negocio o globales).
- El **cliente MCP** que el orquestador (FastAPI) usa para comunicarse con el LLM.
---
 
## 9. Diagrama general de flujo de mensajes
 
```
Cliente (WhatsApp)                         Emprendedor (Panel Web)
        │                                          │
        ▼                                          ▼
 WhatsApp Cloud API (WABA)                 Frontend React (login,
        │ webhook                          catálogo, FAQ, calendario)
        ▼                                          │
┌───────────────────────────────────────────────────────────┐
│                    Backend FastAPI                          │
│  ┌─────────────┐   ┌──────────────┐   ┌──────────────────┐ │
│  │ Auth /       │   │ Gestión de    │   │ Endpoints panel  │ │
│  │ Webhooks WA  │   │ contexto      │   │ (catálogo, FAQ,  │ │
│  │              │   │ (Redis/PG)    │   │ calendario)      │ │
│  └─────┬────────┘   └──────┬───────┘   └─────────┬────────┘ │
│        │                   │                     │          │
│        ▼                   ▼                     ▼          │
│   MCP Client  ───────► LLM (vía MCP) ◄────── Tools/Resources │
│        │                                                     │
└────────┼─────────────────────────────────────────────────────┘
         │
         ▼
 Respuesta → WhatsApp Cloud API → Cliente
                                                     │
                        ┌────────────────────────────┘
                        ▼
              PostgreSQL (persistencia) ◄──► Redis (HOT cache)
                        │
                        ▼
              Google Calendar API (turnos)
```
 
---
 
## 10. Referencias
 
- [WhatsApp Cloud API — Documentación oficial de Meta](https://developers.facebook.com/docs/whatsapp/cloud-api)
- [FastAPI — Documentación oficial](https://fastapi.tiangolo.com/)
- [PostgreSQL — Documentación oficial](https://www.postgresql.org/docs/)
- [Redis — Documentación oficial](https://redis.io/docs/)
- [Docker Compose — Documentación oficial](https://docs.docker.com/compose/)
- [Google Calendar API — Documentación oficial](https://developers.google.com/calendar/api/guides/overview)
- [Model Context Protocol (MCP) — Especificación](https://modelcontextprotocol.io/)
- [JSON-RPC 2.0 — Especificación](https://www.jsonrpc.org/specification)
- Páginas internas de la Wiki: [Backend](https://github.com/dgimenezdeveloper/chatbot-comercial/wiki/Backend), [Arquitectura](https://github.com/dgimenezdeveloper/chatbot-comercial/wiki/Arquitectura), [Stack Técnico](https://github.com/dgimenezdeveloper/chatbot-comercial/wiki/Stack-T%C3%A9cnico), [Whatsapp API Research](https://github.com/dgimenezdeveloper/chatbot-comercial/wiki/Whatsapp-API-Research)