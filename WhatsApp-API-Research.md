# Investigación Oficial: WhatsApp Cloud API (Meta)
**Stack:** Python 3.11+ + FastAPI  
**Fuente:** [Documentación oficial de Meta](https://developers.facebook.com/docs/whatsapp) — Última actualización: 21 may 2026

---

## Resumen Ejecutivo

> ✅ **La WhatsApp Cloud API es GRATUITA para desarrollo y demo** bajo las condiciones que se explican en este documento. Es posible presentar la demo en agosto.

---

## 1. ¿Qué es la WhatsApp Cloud API?

La **WhatsApp Cloud API** es la solución oficial de Meta para que empresas puedan enviar y recibir mensajes de WhatsApp de forma programática. Es la alternativa **oficial, estable y gratuita** para desarrolladores frente a soluciones no oficiales como Baileys o WhatsApp-web.js.

| Característica | WhatsApp Cloud API (Meta) | Baileys / WhatsApp-web.js |
|---|---|---|
| **Oficialidad** | ✅ Oficial de Meta | ❌ No oficial (scraping) |
| **Estabilidad** | ✅ Alta | ⚠️ Puede romperse con updates de WA |
| **Riesgo de baneo** | ✅ Ninguno | ⚠️ Alto riesgo de baneo |
| **Costo** | ✅ Gratis en desarrollo | ✅ Gratis |
| **Webhooks** | ✅ Nativos | ⚠️ Workarounds |
| **Velocidad** | ✅ 80 msgs/seg | Variable |
| **Producción** | ✅ Recomendado | ❌ No recomendado |
| **Número de prueba** | ✅ Incluido (Meta lo provee) | ❌ Requiere número real |

**Conclusión: usar WhatsApp Cloud API para este proyecto.**

---

## 2. Modelo de Precios (Actualizado al 1 jul 2025)

Meta cambió su modelo de precios a **precio por mensaje** (antes era por conversación). Los detalles oficiales:

### 2.1 ¿Qué es GRATUITO?

| Tipo de mensaje | ¿Gratis? | Condición |
|---|---|---|
| Mensajes regulares (texto, imagen, etc.) | ✅ **SIEMPRE GRATIS** | Dentro de la Ventana de Atención al Cliente (CSW) |
| Plantillas de utilidad | ✅ **GRATIS** | Dentro de la CSW |
| Mensajes de "Service" | ✅ **SIEMPRE GRATIS** | Cualquier mensaje (template o no) entregado dentro del CSW; en webhooks aparece como `"category": "service"` |
| Mensajes durante desarrollo/prueba | ✅ **SIEMPRE GRATIS** | Usando el número de prueba de Meta |
| Mensajes en Ventana Gratuita de Punto de Acceso | ✅ **GRATIS 72 hs** | Si el usuario entra por un anuncio Click-to-WhatsApp |

### 2.2 ¿Qué tiene costo?

Las **únicas** categorías de plantilla (`type: "template"`) que tienen costo son:

| Tipo de mensaje | ¿Tiene costo? | Condición |
|---|---|---|
| Plantillas de Marketing | 💲 Sí | Siempre (fuera y dentro del CSW) |
| Plantillas de Utilidad | 💲 Sí | Solo si se envían **fuera** del CSW |
| Plantillas de Autenticación | 💲 Sí | Fuera del CSW |

> **⚠️ Aclaración importante sobre "Service"**: En la página de tarifas de Meta aparece una opción "Service" con un precio (ej: ARS89.5620). PERO "Service" **NO es una categoría de plantilla cobrable**. "Service" es solo el nombre que aparece en los webhooks (`"category": "service"`) para los mensajes **GRATIS** que envías dentro del CSW. La interfaz de Meta permite ver ese selector, pero nunca se cobra por mensajes de Service porque siempre están dentro de ventanas gratuitas.

### 2.3 La Ventana de Atención al Cliente (CSW)

> **Este es el concepto clave para que el chatbot de la peluquería sea gratuito.**

- **Duración**: 24 horas
- **Se activa**: cuando el **cliente** te envía un mensaje
- **Mientras está activa**: TODOS los mensajes que el chatbot envíe son **GRATUITOS**
- **Para la peluquería**: como los clientes son quienes inician la conversación (escriben para pedir turno), el chatbot puede responder libremente durante 24hs sin costo

```
Cliente escribe a la peluquería
       ↓
Se abre CSW de 24 horas
       ↓
El chatbot puede responder con:
  - Mensajes de texto ✅ GRATIS
  - Imágenes/catálogo ✅ GRATIS
  - Menús interactivos ✅ GRATIS
  - Confirmación de turno ✅ GRATIS
  - Preguntas frecuentes ✅ GRATIS
       ↓
Si pasan 24hs sin respuesta del cliente → CSW se cierra
(Solo entonces se cobraría enviar plantillas de seguimiento)
```

### 2.4 Estrategia para la Demo (Costo $0)

Durante el desarrollo y la demo de agosto:
1. Usar el **número de prueba** que Meta provee automáticamente → **100% gratis**
2. Los clientes escriben primero → se abre CSW → todas las respuestas son gratis
3. No se necesita tarjeta de crédito para el entorno de desarrollo

### 2.5 Notas técnicas de facturación (webhooks y análisis)

#### ¿Cuándo exactamente Meta cobra?

Meta cobra **por mensaje entregado** (confirmación de que el mensaje llegó al dispositivo del destinatario), no por intento de envío. La aclaración importante:

- **"Mensaje entregado"** = Meta confirmó que el mensaje llegó al dispositivo del usuario.
- **Cuándo se aplica costo**:
  - ✅ **Se cobra**: plantillas (`type: "template"`) de **Marketing** (siempre), **Authentication** (normalmente), **Utility** (solo fuera del CSW).
  - ✅ **Se cobra**: plantillas entregadas cuando están fuera de ventanas gratuitas (CSW o FEP).
  - ❌ **No se cobra**: mensajes regulares (texto, imagen, interactivo, etc.) entregados dentro del CSW.
  - ❌ **No se cobra**: cualquier mensaje (incluidas plantillas) entregado durante FEP (72 horas).
  - ❌ **No se cobra**: cualquier mensaje entregado usando el número de prueba de Meta.

- **Detección programática**: En los webhooks de estado de mensajes Meta incluye un objeto `pricing` que indica si ese mensaje es facturable. Ejemplo de mensaje **GRATIS** (dentro de CSW):

```json
"pricing": {
  "billable": false,
  "pricing_model": "PMP",
  "type": "free_customer_service",
  "category": "service"
}
```

Ejemplo de mensaje **COBRABLE** (plantilla de Marketing fuera de CSW):

```json
"pricing": {
  "billable": true,
  "pricing_model": "PMP",
  "type": "regular",
  "category": "marketing"
}
```

**Regla simple**: Si `pricing.billable == true`, ese mensaje generó un cargo según `pricing.category`. Si es `false` con `category: "service"`, **nunca se cobra**, independientemente de lo que muestre la página de tarifas.

#### Código para registrar cargos en tiempo real

Agregar esta lógica en tu webhook POST para auditar/contabilizar consumos:

```python
# app/routers/webhook.py (en process_webhook_body)

async def process_webhook_body(body: dict):
    for entry in body.get("entry", []):
        for change in entry.get("changes", []):
            # Procesar cambios de estado de mensajes (facturación)
            if change.get("field") == "messages":
                value = change.get("value", {})
                statuses = value.get("statuses", [])
                
                for status in statuses:
                    pricing = status.get("pricing", {})
                    is_billable = pricing.get("billable", False)
                    category = pricing.get("category")  # "service", "marketing", "authentication", "utility"
                    
                    # ⚠️ "service" NUNCA se cobra, siempre es dentro de CSW
                    if is_billable and category != "service":
                        # Este mensaje fue facturado — registrar en BD
                        message_id = status.get("id")
                        recipient_id = status.get("recipient_id")
                        timestamp = status.get("timestamp")
                        
                        print(f"💲 CARGO: {message_id} → {recipient_id} | Categoría: {category} | Timestamp: {timestamp}")
                        
                        # TODO: guardar en BD para auditoría
                        # await db.create_charge_log({
                        #     "message_id": message_id,
                        #     "recipient": recipient_id,
                        #     "category": category,
                        #     "timestamp": timestamp,
                        #     "pricing_model": pricing.get("pricing_model"),
                        # })
                    elif category == "service":
                        # Mensaje de respuesta en CSW — gratis, registrar para estadísticas
                        print(f"✅ GRATIS (CSW): {status.get('id')} → {recipient_id}")
```

- Usa `pricing_analytics` (API / webhooks) para obtener desglose por categoría/mercado y seguimiento de niveles de volumen.
- Meta envía webhooks `account_update` con el evento `VOLUME_BASED_PRICING_TIER_UPDATE` cuando tu WABA alcanza un nuevo nivel de volumen; esto permite automatizar alertas para cambios en tarifas por nivel.

#### Resumen ejecutivo de facturación — Resolución de la confusión "¿Gratis o cobran?"

**La aparente contradicción**: La página de tarifas de Meta muestra un precio para "Service" (ej. ARS89.5620), pero Meta también dice que los mensajes en CSW son "sin costo alguno".

**La realidad**:
- Meta cobra **solo** por mensajes de plantilla (`type: "template"`) de las categorías: **Marketing**, **Utility**, **Authentication**
- **Service NO es una categoría de plantilla cobrable** — es solo el nombre que Meta usa en los webhooks (`"category": "service"`) para los mensajes **gratis** que envías dentro de CSW
- La interfaz de tarifas de Meta permite seleccionar "Service" para referencia, pero **nunca** hay un cargo asociado; siempre verás `"billable": false` con `"category": "service"` en los webhooks
- **La prueba**: cuando veas `"billable": true`, la categoría será "marketing", "utility" o "authentication"—nunca "service"

**Para la peluquería**:
- El flujo principal (cliente escribe → bot responde en CSW de 24h) es **100% gratis**, con `"category": "service"`
- Los únicos cargos posibles son recordatorios proactivos fuera del CSW (categoría Utility) o campañas de marketing (categoría Marketing)
- Auditoría: siempre revisá `pricing.billable` en los webhooks; ese es el indicador de verdad

---

## 3. Configuración Inicial — Paso a Paso

### Requisitos previos
- Cuenta de Facebook/Meta
- Dispositivo con WhatsApp para recibir mensajes de prueba

> **Aclaración importante — Portfolio vs Verificación:**
>
> | Concepto | Qué es | ¿Cuándo se necesita? |
> |---|---|---|
> | **Tener un Portfolio Comercial** | Contenedor de activos Meta (WABA, app) | ✅ Para desarrollo — se crea automáticamente al crear la app |
> | **Verificar el Portfolio** | Meta valida legalmente tu empresa | ❌ Solo para producción con cliente real — lo hace el cliente |
>
> Para las 10 semanas de desarrollo **solo se necesita tener** el portfolio, no verificarlo. La verificación sube límites de mensajes y da acceso a cuenta oficial, pero no es necesaria para funcionar.

### Paso 1: Crear App en Meta

1. Ir a [Panel de Apps de Meta](https://developers.facebook.com/apps)
2. Click en **"Crear app"**
3. Ingresar nombre de la app y email
4. Seleccionar caso de uso: **"Conectarse con los clientes a través de WhatsApp"**
5. Click en **"Siguiente"** → seleccionar o crear un portfolio comercial
6. Click en **"Crear app"**

> ⚠️ Al crear la app, Meta genera automáticamente:
> - Una **cuenta de WhatsApp Business (WABA)**
> - Un **número de prueba gratuito**  
> - No requiere tarjeta de crédito

### Paso 2: Obtener credenciales iniciales

En el panel de la app → **WhatsApp → Configuración de la API**:

- `PHONE_NUMBER_ID` → ID del número de prueba (necesario para enviar mensajes)
- `WHATSAPP_BUSINESS_ACCOUNT_ID` → ID de la WABA
- **Token de acceso visible** → ⚠️ este token es **temporal (caduca en pocas horas)**, solo sirve para el primer mensaje de prueba. **NO usarlo para desarrollo**.

### Paso 3: Tipos de tokens — cuál usar y cuándo

> **Este es el punto crítico para poder desarrollar las 10 semanas sin interrupciones.**

Meta ofrece tres tipos de tokens relevantes:

| Tipo | Duración | Cuándo usarlo |
|---|---|---|
| **Token de usuario** (panel de dev) | Pocas horas | Solo primer mensaje de prueba — **NO para desarrollo** |
| **Token de Usuario del Sistema** | Configurable: 60 días o **nunca expira** | ✅ **Para desarrollo y producción** |
| **Token de integración comercial** | Larga duración | Solo para proveedores de tecnología/soluciones |

**Para este proyecto: Token de Usuario del Sistema con expiración "nunca".**

### Paso 4: Crear Token de Usuario del Sistema (permanente)

> **Prerequisito**: la app debe estar vinculada a un Portfolio Comercial (Meta Business). Esto es diferente a *verificar* el portfolio — solo se necesita tenerlo, no verificarlo.

1. Ir a [Meta Business Suite → Configuración del Negocio](https://business.facebook.com/settings/) → **Usuarios del sistema**
2. Click en **"+Agregar"** → ingresar nombre (ej: `chatbot-dev`) → rol: **Administrador**
3. Click en el nombre del usuario creado → **"Asignar activos"**:
   - Seleccionar **tu app** → activar **"Administrar app"** (Control total)
   - Seleccionar **tu cuenta WhatsApp (WABA)** → activar **"Administrar cuentas de WhatsApp Business"**
4. Click en **"Generar token"** → seleccionar tu app → elegir expiración: **"Nunca"** → asignar permisos:

#### Permisos necesarios para el System User

| Permiso | Descripción | Necesario |
|---|---|---|
| `business_management` | Acceso general a recursos del negocio (WABA, números de teléfono) | ✅ **Sí** |
| `whatsapp_business_messaging` | Enviar y recibir mensajes de WhatsApp (lo más importante) | ✅ **Sí** |
| `whatsapp_business_management` | Crear y administrar plantillas de mensajes | ✅ **Sí** |
| `read_insights` | Opcional: leer estadísticas y análitica | ⭕ Opcional |
| `manage_templates` | Opcional: acceso avanzado a plantillas | ⭕ Opcional |

**Para desarrollo (10 semanas): los 3 primeros son obligatorios.**

5. Copiar y guardar el token → **es el único momento en que se muestra completo**

> ✅ Este token no caduca. Una vez configurado, el backend puede funcionar las 10 semanas sin intervención manual.

### Paso 5: Variables de entorno

```env
# WhatsApp Cloud API
WHATSAPP_PHONE_NUMBER_ID=123456789012345
WHATSAPP_BUSINESS_ACCOUNT_ID=123456789012345
WHATSAPP_ACCESS_TOKEN=EAABs0i...
WHATSAPP_VERIFY_TOKEN=mi_token_verificacion_secreto

# App Meta
META_APP_ID=123456789
META_APP_SECRET=abc123...
```

### Paso 6: Configurar Webhook

El webhook es el endpoint de tu backend que recibe los mensajes de los clientes. Necesita:
- URL pública con HTTPS
- Para desarrollo local: usar [ngrok](https://ngrok.com) o [localtunnel](https://localtunnel.me)

```bash
# Instalar y usar ngrok para desarrollo local
npx ngrok http 3000
# Esto genera una URL como: https://abc123.ngrok.io
```

En el panel de Meta → WhatsApp → Configuración → **Webhooks**:
- URL del webhook: `https://abc123.ngrok.io/api/v1/webhook`
- Token de verificación: el mismo que `WHATSAPP_VERIFY_TOKEN`
- Suscribir a: `messages`

### Opt-in y consentimiento

> **Referencia oficial** (actualizado 21 may 2026): https://developers.facebook.com/documentation/business-messaging/whatsapp/getting-opt-in

#### ¿Qué es el opt-in?

El **opt-in** (o aceptación) es el permiso explícito que un usuario otorga a una empresa para recibir mensajes por WhatsApp. Según la [Política de Mensajes de WhatsApp Business](https://business.whatsapp.com/policy) (actualización de noviembre de 2024), antes de enviar mensajes por WhatsApp las empresas deben obtener ese permiso. Puede ser general (no específico para WhatsApp) siempre que se cumpla con las leyes locales.

**Condiciones mínimas para que una empresa contacte a un usuario:**
1. El usuario dio su número de teléfono celular.
2. La empresa obtuvo el permiso de aceptación para recibir mensajes/llamadas de esa empresa.

#### Por qué es importante

- **Obligación legal y de políticas:** enviar mensajes sin opt-in válido puede derivar en la suspensión de la WABA (cuenta de WhatsApp Business) y penalizaciones de Meta.
- **Calidad de la cuenta:** Meta monitoriza los mensajes bloqueados o reportados como spam. Si muchos usuarios reportan o bloquean la empresa, Meta puede limitar la frecuencia de envío o desactivar el número.
- **Sin costo directo:** el opt-in **no tiene costo en sí mismo** — obtener consentimiento es gratuito. El costo surge cuando se envían plantillas de marketing o autenticación fuera del CSW (ver sección de precios). Un opt-in mal gestionado sí tiene costo indirecto: cuenta suspendida = cero ingresos.
- **Protección del negocio:** cumplir con las leyes locales (Argentina: Ley 25.326 de Protección de Datos Personales, RNBD) evita multas regulatorias.

#### Requisitos oficiales de Meta para el opt-in

Según la documentación oficial, el proceso de aceptación debe cumplir:
1. **Manifestar con claridad** que la persona acepta recibir mensajes de la empresa.
2. **Indicar el nombre de la empresa** de la que acepta recibir mensajes.
3. **Cumplir con las leyes aplicables** del país del usuario.

#### Métodos de opt-in aceptados

| Método | Ejemplo práctico |
|---|---|
| **Sitio web** | Checkbox en formulario de reservas: _"Acepto recibir confirmaciones y recordatorios de [Peluquería X] por WhatsApp"_ |
| **Click-to-WhatsApp** | Anuncio de Meta → usuario hace clic y escribe → su primer mensaje ES el opt-in de hecho |
| **SMS** | El cliente responde "SÍ" a un SMS previo que explica los mensajes que recibirá |
| **Teléfono (IVR)** | El cliente acepta durante una llamada automatizada |
| **En persona / papel** | El cliente firma un formulario físico en la peluquería |

#### El flujo del chatbot de la peluquería YA incluye el opt-in implícito

Este es el punto más importante para el proyecto:

```
┌─────────────────────────────────────────────────────────────┐
│  CUANDO EL CLIENTE ESCRIBE PRIMERO AL WHATSAPP DEL NEGOCIO  │
│  ─────────────────────────────────────────────────────────  │
│  El cliente:                                                  │
│    1. Guardó el número de la peluquería en su celular        │
│    2. Abre WhatsApp y ESCRIBE por iniciativa propia          │
│    3. Ese acto ES la demostración práctica de consentimiento │
│                                                               │
│  Esto abre el CSW (Intervalo de Atención al Cliente):        │
│   - El chatbot puede responder GRATIS durante 24hs           │
│   - No se necesita plantilla para el flujo de reserva        │
│   - El cliente espera recibir la respuesta → no es spam      │
└─────────────────────────────────────────────────────────────┘
```

Sin embargo, para enviar mensajes **proactivos** (recordatorios de turno, campañas de marketing) donde el negocio contacta primero, se necesita un opt-in explícito documentado.

#### Recomendaciones concretas para la peluquería

**1. En el chatbot mismo (al confirmar un turno):**
```
El bot puede preguntar:
"¿Querés que te recordemos tu turno 24hs antes por WhatsApp?
✅ Sí, confirmame el turno
❌ No, gracias"

→ Si el cliente elige ✅ = opt-in documentado para recordatorios
→ Guardar en base de datos: número, fecha, tipo de consentimiento
```

**2. En el bio de Instagram / Google My Business:**
```
"Reservá tu turno por WhatsApp [link] — al escribirnos
aceptás recibir confirmaciones de reserva."
```

**3. En la peluquería (QR físico):**
- Un cartel con QR que abre WhatsApp con mensaje prellenado: _"Hola, quiero reservar y recibir novedades por WhatsApp"_

**4. En la web de la peluquería (si existe):**
- Formulario con checkbox explícito antes de enviar datos.

#### Buenas prácticas adicionales

- Obtener consentimiento **por categoría**: un opt-in para confirmaciones no implica opt-in para marketing.
- Ofrecer siempre la opción de **darse de baja** ("Respondé STOP para dejar de recibir mensajes").
- Supervisar la **calificación de calidad** de la cuenta en el Meta Business Manager, especialmente al lanzar nuevas campañas.
- Registrar en base de datos: número, fecha/hora, canal de opt-in, tipo de mensajes aceptados.

#### Impacto en costos

| Escenario | Costo implicado |
|---|---|
| Cliente escribe → chatbot responde dentro de CSW | **$0** |
| Envío de recordatorio de turno a cliente con opt-in (utilidad, dentro CSW) | **$0** |
| Recordatorio proactivo enviado **fuera** de CSW (utilidad) | Tarifa utilidad Argentina — ver Sección 10 |
| Campaña de marketing a lista con opt-in | Tarifa marketing Argentina — ver Sección 10 |
| Envío sin opt-in → cuenta suspendida | Pérdida total del canal |

---

## 4. Límites de la API

### Límite de mensajes (nuevas cuentas)
- **250 usuarios únicos / 24 horas** fuera del CSW (al inicio)
- Se puede subir a **2.000** verificando el negocio o enviando suficientes mensajes
- **Para la demo**: más que suficiente

### Rate limiting por usuario
- **1 mensaje cada 6 segundos** por usuario (0.17 msgs/seg)
- **10 mensajes / minuto** por usuario
- **600 mensajes / hora** por usuario

### Velocidad total del número
- **80 mensajes / segundo** por defecto

### Número de prueba (sandbox)
- Evita la mayoría de los límites de mensajes
- **Hasta 5 números de contacto** registrados para pruebas
- No requiere método de pago

---

## 5. Implementación en Python (FastAPI)

### 5.1 Estructura de archivos sugerida

```
backend/
├── app/
│   ├── routers/
│   │   └── webhook.py          # Endpoints GET y POST /webhook
│   ├── services/
│   │   └── whatsapp_service.py # Lógica de envío de mensajes
│   ├── handlers/
│   │   └── message_handler.py  # Procesamiento de mensajes entrantes
│   └── main.py
├── .env
└── requirements.txt
```

### 5.2 Dependencias

```txt
# requirements.txt
fastapi>=0.111.0
uvicorn[standard]>=0.29.0
httpx>=0.27.0
python-dotenv>=1.0.0
```

```bash
pip install -r requirements.txt
```

### 5.3 Aplicación principal

```python
# app/main.py
from fastapi import FastAPI
from app.routers import webhook
from dotenv import load_dotenv

load_dotenv()

app = FastAPI(title="Chatbot Peluquería - WhatsApp API")

app.include_router(webhook.router, prefix="/api/v1")
```

### 5.4 Endpoint de verificación del webhook (GET)

```python
# app/routers/webhook.py
from fastapi import APIRouter, Query, HTTPException, Request, BackgroundTasks
from fastapi.responses import PlainTextResponse
import os

from app.handlers.message_handler import handle_incoming_message, handle_interactive_reply

router = APIRouter()


@router.get("/webhook", response_class=PlainTextResponse)
async def verify_webhook(
    hub_mode: str = Query(None, alias="hub.mode"),
    hub_verify_token: str = Query(None, alias="hub.verify_token"),
    hub_challenge: str = Query(None, alias="hub.challenge"),
):
    """Meta llama a este endpoint una única vez al configurar el webhook."""
    if hub_mode == "subscribe" and hub_verify_token == os.getenv("WHATSAPP_VERIFY_TOKEN"):
        print("✅ Webhook verificado por Meta")
        return hub_challenge
    raise HTTPException(status_code=403, detail="Token de verificación inválido")
```

### 5.5 Endpoint de recepción de mensajes (POST)

```python
# app/routers/webhook.py (continuación)

@router.post("/webhook")
async def receive_message(request: Request, background_tasks: BackgroundTasks):
    """Recibe todos los eventos de WhatsApp (mensajes, estados, etc.)"""
    body = await request.json()

    # Verificar que es un evento de WhatsApp Business
    if body.get("object") != "whatsapp_business_account":
        raise HTTPException(status_code=404)

    # IMPORTANTE: Meta requiere respuesta 200 inmediata.
    # Procesamos los mensajes en background para no bloquear la respuesta.
    background_tasks.add_task(process_webhook_body, body)

    return {"status": "ok"}


async def process_webhook_body(body: dict):
    for entry in body.get("entry", []):
        for change in entry.get("changes", []):
            if change.get("field") != "messages":
                continue

            value = change.get("value", {})
            messages = value.get("messages", [])

            for message in messages:
                phone: str = message["from"]
                msg_type: str = message["type"]

                if msg_type == "text":
                    text = message["text"]["body"]
                    await handle_incoming_message(phone, text)
                elif msg_type == "interactive":
                    await handle_interactive_reply(phone, message["interactive"])
```

### 5.6 Servicio de envío de mensajes

```python
# app/services/whatsapp_service.py
import httpx
import os
from typing import Any


def _get_api_url() -> str:
    phone_number_id = os.getenv("WHATSAPP_PHONE_NUMBER_ID")
    return f"https://graph.facebook.com/v23.0/{phone_number_id}/messages"


async def send_message(payload: dict) -> dict:
    """Función base para enviar cualquier tipo de mensaje a la API de Meta."""
    headers = {
        "Authorization": f"Bearer {os.getenv('WHATSAPP_ACCESS_TOKEN')}",
        "Content-Type": "application/json",
    }
    async with httpx.AsyncClient() as client:
        response = await client.post(_get_api_url(), json=payload, headers=headers)
        response.raise_for_status()
        return response.json()


async def send_text_message(to: str, text: str) -> dict:
    payload = {
        "messaging_product": "whatsapp",
        "recipient_type": "individual",
        "to": to,
        "type": "text",
        "text": {"body": text},
    }
    return await send_message(payload)


async def send_list_message(
    to: str,
    header: str,
    body: str,
    button_text: str,
    sections: list[dict],
) -> dict:
    """Menú de lista interactiva (hasta 10 secciones, 10 filas en total)."""
    payload = {
        "messaging_product": "whatsapp",
        "recipient_type": "individual",
        "to": to,
        "type": "interactive",
        "interactive": {
            "type": "list",
            "header": {"type": "text", "text": header},
            "body": {"text": body},
            "action": {"button": button_text, "sections": sections},
        },
    }
    return await send_message(payload)


async def send_button_message(
    to: str,
    body_text: str,
    buttons: list[dict],  # máx 3 botones: [{"id": "...", "title": "..."}]
) -> dict:
    """Mensaje con botones de respuesta rápida (máx 3 botones)."""
    payload = {
        "messaging_product": "whatsapp",
        "recipient_type": "individual",
        "to": to,
        "type": "interactive",
        "interactive": {
            "type": "button",
            "body": {"text": body_text},
            "action": {
                "buttons": [
                    {"type": "reply", "reply": {"id": btn["id"], "title": btn["title"]}}
                    for btn in buttons
                ]
            },
        },
    }
    return await send_message(payload)
```

---

## 6. Flujo del Chatbot para la Peluquería

### Flujo conversacional sugerido

```
Cliente escribe: "Hola"
       ↓
Chatbot responde con menú interactivo:

┌─────────────────────────────┐
│ 💈 ¡Hola! Soy el asistente  │
│ de la Peluquería [Nombre].  │
│ ¿En qué te puedo ayudar?   │
│                             │
│ [Ver Servicios y Precios]   │ ← botón
│                             │
│ Seleccioná una opción:      │
│ 📅 Reservar turno           │
│ 💇 Ver servicios            │
│ 🛍️ Ver productos            │
│ ❓ Preguntas frecuentes     │
│ 👤 Hablar con un humano     │
└─────────────────────────────┘
```

### Ejemplo de código: Menú principal

```python
# app/handlers/message_handler.py
from app.services.whatsapp_service import send_list_message, send_text_message


GREETINGS = {"hola", "buenas", "buenos dias", "buenas tardes", "hi", "hey", "buen dia"}


async def send_main_menu(phone: str) -> None:
    sections = [
        {
            "title": "Turnos y Servicios",
            "rows": [
                {
                    "id": "reservar_turno",
                    "title": "📅 Reservar turno",
                    "description": "Elegí día y horario",
                },
                {
                    "id": "ver_servicios",
                    "title": "💇 Ver servicios",
                    "description": "Corte, barba, tintura...",
                },
            ],
        },
        {
            "title": "Productos e Info",
            "rows": [
                {
                    "id": "ver_productos",
                    "title": "🛍️ Ver productos",
                    "description": "Catálogo de productos",
                },
                {
                    "id": "faq",
                    "title": "❓ Preguntas frecuentes",
                    "description": "Horarios, precios, ubicación",
                },
                {
                    "id": "humano",
                    "title": "👤 Hablar con peluquero/a",
                    "description": "Atención personalizada",
                },
            ],
        },
    ]

    await send_list_message(
        to=phone,
        header="💈 Peluquería [Nombre]",
        body="¡Hola! Soy el asistente virtual. ¿En qué te puedo ayudar?",
        button_text="Ver opciones",
        sections=sections,
    )


async def handle_incoming_message(phone: str, text: str) -> None:
    normalized = text.lower().strip()

    if any(g in normalized for g in GREETINGS):
        await send_main_menu(phone)
    # TODO: agregar más casos (flujo de turnos, servicios, etc.)


async def handle_interactive_reply(phone: str, interactive: dict) -> None:
    if interactive.get("type") == "list_reply":
        selected_id: str = interactive["list_reply"]["id"]

        match selected_id:
            case "reservar_turno":
                await handle_reservar_turno(phone)
            case "ver_servicios":
                await handle_ver_servicios(phone)
            case "ver_productos":
                await handle_ver_productos(phone)
            case "faq":
                await handle_faq(phone)
            case "humano":
                await send_text_message(
                    phone,
                    "👤 Te estamos conectando con un peluquero/a. "
                    "En breve te atenderán. "
                    "Horario: lunes a sábados de 9:00 a 19:00 hs.",
                )
```

---

## 7. Tipos de Mensajes Disponibles (Todos Gratis en CSW)

| Tipo | Descripción | Uso en el chatbot |
|---|---|---|
| `text` | Texto simple | Respuestas, confirmaciones |
| `interactive.list` | Lista de hasta 10 opciones (10 filas) | Menú principal, selección de servicios |
| `interactive.button` | Hasta 3 botones de respuesta rápida | Confirmación Sí/No, acciones rápidas |
| `image` | Imagen con caption | Catálogo visual, fotos de servicios |
| `document` | PDF, doc | Lista de precios en PDF |
| `template` | Mensaje predefinido aprobado por Meta | Recordatorios de turno (fuera del CSW) |

---

## 8. Prueba con el Número de Prueba de Meta

### ¿Cómo funciona el sandbox?

1. Al crear la app, Meta te asigna automáticamente un **número de prueba**
2. Podés registrar hasta **5 números reales** como contactos de prueba
3. Para agregar un número de prueba:
   - Panel de Apps → WhatsApp → Configuración de la API
   - Sección "Para" → agregar tu número de WhatsApp personal
   - Recibirás un mensaje de verificación en WhatsApp
4. Una vez verificado, podés enviar y recibir mensajes de prueba

### Comando cURL de prueba

> El cURL completo con variables y ejemplo de plantilla está en la [sección 10 — Plantillas](#10-plantillas-de-mensaje-templates--guía-completa).

```bash
# Enviar primer mensaje de prueba con la plantilla hello_world
curl 'https://graph.facebook.com/v23.0/<PHONE_NUMBER_ID>/messages' \
-H 'Content-Type: application/json' \
-H 'Authorization: Bearer <ACCESS_TOKEN>' \
-d '{
  "messaging_product": "whatsapp",
  "to": "+54911XXXXXXXX",
  "type": "template",
  "template": { "name": "hello_world", "language": { "code": "en_US" } }
}'
```

---

## 9. Limitaciones a Tener en Cuenta

### Durante el desarrollo (número de prueba)
- Solo hasta 5 contactos de prueba registrados
- Perfecto para el equipo de desarrollo y demos internas

### Para la demo al cliente (número real)
- Necesitarás un número de teléfono real (celular o fijo) **que no esté en uso en WhatsApp**
- El número se vincula a la API y **no puede usarse en WhatsApp personal** simultáneamente
- El portfolio comercial nuevo empieza con límite de **250 conversaciones/24hs** (suficiente para demo)

### Plantillas (si se necesitan en el futuro)
- Para enviar mensajes de seguimiento fuera del CSW (recordatorios de turno), se necesitan **plantillas de mensaje** aprobadas por Meta
- El proceso de aprobación suele tardar de minutos a horas
- Las plantillas de **marketing** tienen costo; las de **utilidad** son gratis dentro del CSW

---

## 10. Plantillas de Mensaje (Templates) — Guía Completa

> Esta es una de las partes más confusas de la API. Se explica en detalle para evitar gastos inesperados.

### ¿Qué es una plantilla?

Una **plantilla** es un mensaje con formato fijo y texto predefinido que debe ser **aprobado por Meta** antes de poder enviarlo. Son la **única forma** de:

1. **Iniciar una conversación** con un cliente que nunca te escribió
2. **Recontactar** a un cliente después de que venció la CSW de 24hs

Todo mensaje que envíe el chatbot **dentro** de una CSW activa (es decir, dentro de 24hs de que el cliente escribió) puede ser texto libre, imagen, menú interactivo, etc. — **sin plantilla, sin costo**.

### ¿Cuándo son OBLIGATORIAS?

```
┌─────────────────────────────────────────────────────────────┐
│             ¿Cuándo necesito una plantilla?                 │
│                                                             │
│  SÍ necesito plantilla:                                     │
│  - La peluquería quiere escribirle PRIMERO al cliente       │
│    (ej: "Hola, ¿querés reservar turno para esta semana?")   │
│  - Pasaron más de 24hs sin que el cliente responda          │
│    (ej: recordatorio automático al día siguiente)           │
│  - Cualquier mensaje de marketing o promoción               │
│                                                             │
│  NO necesito plantilla (texto libre):                       │
│  - El cliente escribe primero → yo respondo                 │
│  - Sigo respondiendo mientras dure la CSW (24hs)            │
│  - Cualquier mensaje dentro de esa ventana de 24hs          │
└─────────────────────────────────────────────────────────────┘
```

### Categorías de plantillas y su costo

Meta tiene 3 categorías. Las tarifas son **por mensaje entregado** y varían según el número de teléfono del destinatario (código de país +54 para Argentina).

#### Argentina como mercado independiente (desde abril 2026)

- Desde el **1 de abril de 2026**, Argentina tiene su propio código de divisa **ARS** en la hoja de tarifas de Meta. Ya no queda agrupada bajo "Resto de Latinoamérica".
- Las tarifas ARS se actualizan trimestralmente (1 enero, 1 abril, 1 julio, 1 octubre). Con al menos 1 mes de preaviso.
- Desde el **1 de octubre de 2025**, Meta aplicó una **reducción** en las tarifas de utilidad y autenticación para Argentina.

#### Hoja de tarifas — Argentina (ARS / USD — vigente desde 1 abr 2026)

> ⚠️ **Los precios cambian trimestralmente.** Los valores en ARS varían además con el tipo de cambio.
> Siempre verificar la tarifa actualizada en:
> - Hoja interactiva: https://business.whatsapp.com/products/platform-pricing
> - Hojas oficiales en PDF/CSV: https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing#rate-cards

| Categoría | ¿Para qué sirve? | ¿Facurable? | ¿Gratis dentro de CSW? |
|---|---|---|---|
| **Marketing** | Promociones, ofertas, novedades, campañas | ✅ **Siempre (fuera y dentro de CSW)** | ❌ |
| **Utilidad** | Confirmaciones de turno, recordatorios, actualizaciones de pedido | Solo fuera del CSW | ✅ Gratis dentro del CSW |
| **Autenticación** | Códigos OTP / verificación de identidad | ✅ **Siempre** (salvo en FEP) | ❌ |
| **Servicio** (sin plantilla) | Mensajes de texto/imagen/interactivos en respuesta al usuario | ❌ **Siempre gratuito** | ✅ Solo válidos dentro del CSW |

**Estructura de precios oficial** (en webhook de mensaje facturado):
```json
"pricing": {
  "billable": true,
  "pricing_model": "PMP",
  "type": "regular",
  "category": "marketing"   // o "utility" / "authentication"
}
```

**Mensaje NO facturado** (gratuito dentro de CSW):
```json
"pricing": {
  "billable": false,
  "pricing_model": "PMP",
  "type": "free_customer_service",
  "category": "service"     // o "utility" si es plantilla de utilidad dentro de CSW
}
```

#### Niveles de volumen (descuentos por volumen)

Para utilidad y autenticación, Meta aplica tarifas decrecientes conforme aumenta el volumen mensual:

| Nivel | Rango de mensajes/mes | Tarifa aplicada |
|---|---|---|
| Lista (base) | 0 → umbral 1 | Tarifa base completa |
| Nivel 1 | umbral 1 → umbral 2 | Tarifa reducida 1 |
| Nivel 2+ | más de umbral 2 | Tarifa reducida 2+ |

> Los umbrales y tarifas exactos por nivel para Argentina ARS están en la hoja de tarifas oficial (link arriba). Para un chatbot de peluquería con volúmenes bajos/medios, aplica siempre la tarifa base ("lista").

> Los mensajes de **marketing no tienen niveles de volumen** — se cobra tarifa fija por mensaje.

#### Referencia oficial de cambios recientes para Argentina

| Fecha | Cambio |
|---|---|
| 1 abr 2026 | Argentina incorporada como mercado independiente con moneda ARS propia |
| 1 oct 2025 | Reducción de tarifas de utilidad y autenticación en Argentina |
| 1 jul 2025 | Cambio de modelo: de precio por conversación a **precio por mensaje** |

> Fuente oficial: https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing

**Reglas oficiales clave (resumen):**

- A partir del 1 de julio de 2025 Meta factura por mensaje y **solo los mensajes de tipo `template` son facturables**. Los mensajes que no son plantillas (`text`, `image`, `interactive`, etc.) **son gratuitos** siempre que se envíen dentro de un Intervalo de Atención al Cliente (CSW) abierto.
- Las plantillas de utilidad enviadas **dentro** de un CSW se marcan como no facturables en los webhooks (`pricing.type = "free_customer_service"` y `pricing.category = "utility"`).
- Si un usuario inicia contacto a través de un punto de acceso gratuito (p. ej. Click-to-WhatsApp), se abre un Intervalo gratuito desde punto de acceso (FEP) de **72 horas**: durante el FEP **todos** los mensajes (incluidas plantillas) son gratuitos.
- **Tiempo de validez (TTL):** por defecto 30 días para la mayoría de los mensajes; **10 minutos** para plantillas de autenticación. Configurable al crear la plantilla.
- Para monitorizar costos y niveles de volumen usa `pricing_analytics` y suscríbete a webhooks `account_update` (evento `VOLUME_BASED_PRICING_TIER_UPDATE`) que informan cuando alcanzas un nuevo nivel de volumen.

#### Ejemplo de escenarios de costo para la peluquería

| Escenario | Tipo de mensaje | ¿Costo? |
|---|---|---|
| Cliente escribe "Hola quiero turno" → bot responde con menú | Texto/interactivo dentro de CSW | **Gratis** |
| Bot confirma turno dentro de la misma sesión | Cualquier tipo dentro de CSW | **Gratis** |
| Bot envía recordatorio de turno al día siguiente (cliente escribió primero, CSW sigue abierta) | Plantilla utilidad dentro de CSW | **Gratis** |
| Bot envía recordatorio proactivo a cliente que no escribió en >24hs (fuera de CSW) | Plantilla utilidad fuera de CSW | **Tarifa utilidad ARS** (ver hoja oficial) |
| Campaña "Esta semana 20% off coloración" a lista de clientes | Plantilla marketing | **Tarifa marketing ARS** (ver hoja oficial) |
| Código OTP para verificación de cuenta | Plantilla autenticación | **Tarifa autenticación ARS** (ver hoja oficial) |
| Cliente entra por Click-to-WhatsApp → cualquier mensaje en primeras 72hs | Cualquier tipo (FEP abierto) | **Gratis** |

> 💡 **Conclusión clave para la peluquería**: El flujo principal (cliente escribe primero para reservar → bot responde dentro del CSW de 24hs) es **completamente gratuito**. El costo solo aparece en recordatorios proactivos fuera del CSW y en campañas de marketing. Para obtener las tarifas exactas en ARS vigentes, consultar la hoja oficial interactiva.

### ¿Cómo EVITAR el costo de plantillas?

**Estrategia principal: que el cliente siempre escriba primero** (que es el flujo natural de la peluquería).

```
✅ Flujo sin costo:
Cliente: "Hola, quiero reservar turno" → CSW abierta → chatbot responde gratis
                                          ↓
                         El bot puede confirmar, pedir datos,
                         enviar menús, etc. durante 24hs SIN costo
                                          ↓
                    Si el cliente confirmó el turno dentro de esa sesión
                    → no se necesita recordatorio externo
```

**Tácticas concretas para el chatbot de la peluquería:**

1. **Confirmación del turno dentro de la sesión**: cuando el cliente reserva, el bot confirma el turno en el mismo momento (dentro de la CSW). No se necesita plantilla.

2. **Recordatorio "opt-in"**: al finalizar la reserva, el bot puede preguntar:  
   *"¿Querés que te avise 1 hora antes de tu turno? Respondé SÍ para activarlo."*  
   Si el cliente responde SÍ, abre otra CSW → el recordatorio al día siguiente puede caer dentro de esa ventana si el horario lo permite. Si no alcanza, se necesita plantilla de utilidad (~$0.015 USD).

3. **No hacer marketing proactivo**: no enviar promociones masivas a clientes que no escribieron. Usar Instagram/WhatsApp Status para eso (es gratis y fuera de la API).

4. **Botón de WhatsApp en la web/redes**: poner un botón "Reservar turno por WhatsApp" en la bio de Instagram o en la web. El cliente hace click → escribe primero → CSW abierta → todo gratis.

### Cómo crear una plantilla (cuando sea necesario)

1. Ir a [Administrador de WhatsApp Business](https://business.facebook.com/wa/manage/message-templates/)
2. Click en **"Crear plantilla"**
3. Elegir categoría (Marketing / Utilidad / Autenticación)
4. Escribir el mensaje con variables entre dobles llaves: `{{1}}`, `{{2}}`
5. Agregar botones opcionales (hasta 3 botones de llamada a la acción o respuesta rápida)
6. Enviar para aprobación → Meta la revisa (minutos a horas)

#### Ejemplo de plantilla de utilidad para recordatorio de turno

```
Nombre: recordatorio_turno
Categoría: UTILITY
Idioma: es_AR

Cuerpo del mensaje:
"Hola {{1}} 👋 Te recordamos que tenés turno mañana {{2}} a las {{3}} hs 
en Peluquería [Nombre]. Si necesitás cancelar o reprogramar, escribinos."

Variables:
  {{1}} = nombre del cliente
  {{2}} = día (ej: "martes 3 de junio")
  {{3}} = hora (ej: "10:30")
```

#### Código Python para enviar una plantilla

```python
# app/services/whatsapp_service.py (función adicional)

async def send_template_message(
    to: str,
    template_name: str,
    language_code: str,
    components: list[dict] | None = None,
) -> dict:
    """
    Enviar una plantilla aprobada por Meta.
    Solo usar cuando la CSW está cerrada o para iniciar conversación.
    Tiene costo según la categoría de la plantilla.
    """
    payload = {
        "messaging_product": "whatsapp",
        "recipient_type": "individual",
        "to": to,
        "type": "template",
        "template": {
            "name": template_name,
            "language": {"code": language_code},
        },
    }
    if components:
        payload["template"]["components"] = components

    return await send_message(payload)


# Ejemplo de uso: enviar recordatorio de turno
async def send_appointment_reminder(
    phone: str,
    client_name: str,
    appointment_day: str,
    appointment_time: str,
) -> dict:
    components = [
        {
            "type": "body",
            "parameters": [
                {"type": "text", "text": client_name},
                {"type": "text", "text": appointment_day},
                {"type": "text", "text": appointment_time},
            ],
        }
    ]
    return await send_template_message(
        to=phone,
        template_name="recordatorio_turno",  # nombre exacto definido en Meta
        language_code="es_AR",
        components=components,
    )
```

### Plantilla de prueba incluida por Meta

Meta incluye por defecto una plantilla llamada `hello_world` (en inglés) para el primer test:

```bash
# Primer mensaje de prueba con la plantilla hello_world
curl 'https://graph.facebook.com/v23.0/<PHONE_NUMBER_ID>/messages' \
-H 'Authorization: Bearer <ACCESS_TOKEN>' \
-H 'Content-Type: application/json' \
-d '{
  "messaging_product": "whatsapp",
  "to": "+54911XXXXXXXX",
  "type": "template",
  "template": {
    "name": "hello_world",
    "language": { "code": "en_US" }
  }
}'
```

---

## 11. Stack Recomendado para el Backend


```
Python 3.11 + FastAPI  ←→  WhatsApp Cloud API  ←→  Webhook (ngrok en dev, Railway/Render en prod)
           ↓
   PostgreSQL / Firebase Firestore
   (mensajes, usuarios, turnos, FAQ)
```

### Dependencias Python

```bash
pip install fastapi uvicorn[standard] httpx python-dotenv
```

```txt
# requirements.txt
fastapi>=0.111.0
uvicorn[standard]>=0.29.0
httpx>=0.27.0          # HTTP async para llamadas a la API de Meta
python-dotenv>=1.0.0   # Variables de entorno
```

### Arrancar el servidor en desarrollo

```bash
uvicorn app.main:app --reload --port 3000
```

---

## 12. Estrategia de Testing Distribuido (Limitación: 5 números para 6 personas)

### El problema

Meta permite agregar **máximo 5 números de prueba** por WABA. El equipo que necesita probar integración real con WhatsApp es:

- **3 devs backend** (quienes implementan la API)
- **3 QA** (quienes hacen pruebas end-to-end)

**Total: 6 personas, 5 números.**

### Distribución de números

```
NÚMEROS: 1, 2, 3, 4, 5

  Números 1-2 → Ambiente DEV local (2 devs backend rotan acá)
  Números 3-4 → Ambiente STAGING (2 QA rotan acá)
  Número  5   → RESERVA (bugs críticos / validación final)
```

### Rotación alineada al plan de sprints

| Sprint | Semanas | Fase | Quién usa números reales | Quién usa mocks |
|---|---|---|---|---|
| **Sprint 1 – Exploración** | 1-2 | Research / arquitectura | ❌ Nadie necesita números aún | Todos: solo análisis y definición |
| **Sprint 2 – Ideación** | 3-4 | Diseño / wireframes / mocks | Backend usa Número 1 (pruebas básicas) | QA + resto del backend → mocks |
| **Sprint 3 – Desarrollo** | 5-6 | Implementación real del chatbot | Dev 1 + Dev 2 → Números 1-2 | Dev 3 + QA 1 → mocks |
| **Sprint 3 – Desarrollo** | 5-6 | Validación QA inicial | QA 2 + QA 3 → Números 3-4 | QA 1 → mocks |
| **Sprint 4 – Desarrollo** | 7-8 | Derivación humana + leads | Dev 2 + Dev 3 → Números 1-2 (rotación) | Dev 1 → mocks |
| **Sprint 4 – Desarrollo** | 7-8 | QA flujos de leads y derivación | QA 1 + QA 2 → Números 3-4 (rotación) | QA 3 → mocks |
| **Sprint 5 – Iterar** | 9-10 | Optimización y bugs | Dev 1 + Dev 3 → Números 1-2 | Dev 2 → mocks |
| **Sprint 5 – Iterar** | 9-10 | QA testing general | QA 2 + QA 3 → Números 3-4 | QA 1 → mocks |
| **Sprint 6 – Cierre** | 11-12 | Deploy + Demo Day | **Todos** → Números 1-5 (producción) | — |

> **Regla general:** En Sprints 1-2 nadie necesita números reales (solo research y diseño). A partir del Sprint 3, los números se rotan por semana entre 2 devs + 2 QA activos, el resto usa mocks.

### Cuando no hay número asignado: trabajo con mocks

```python
# tests/mock_webhook.py — Para quienes no tienen número asignado esa semana

from app.handlers.message_handler import handle_incoming_message

# Simular un cliente escribiendo "Quiero un turno"
def test_flujo_turno():
    payload = {
        "entry": [{
            "changes": [{
                "value": {
                    "messages": [{
                        "from": "5491112345678",
                        "type": "text",
                        "text": {"body": "Quiero reservar un turno"},
                        "id": "wamid.mock_001"
                    }]
                }
            }]
        }]
    }
    respuesta = handle_incoming_message(payload)
    assert respuesta is not None
    print(f"✅ Bot respondió: {respuesta}")
```

**Con mocks se puede:**
- ✅ Desarrollar y documentar test cases
- ✅ Detectar bugs de lógica antes de probar en vivo
- ✅ Trabajar en paralelo sin bloquear a nadie

**Con mocks NO se puede:**
- ❌ Validar entrega real en WhatsApp
- ❌ Probar latencia real del webhook
- ❌ Confirmar que los mensajes llegan al celular

### Tabla de restricciones conocidas

| Restricción | Límite | Impacto en el equipo |
|---|---|---|
| Números de prueba | **5 máximo** por WABA | Máx. 4 testers activos simultáneos (el 5° es reserva) |
| Rate limit al mismo usuario | 1 msg / 6 seg | Esperar entre pruebas al mismo número |
| Mensajes de prueba | Ilimitados en dev | Aprovechar para documentar todos los casos |
| Plantillas en dev | Sin aprobación requerida | No hay burocracia hasta producción |

### Checklist de rotación (responsabilidad del Tech Lead)

```markdown
INICIO DE CADA SPRINT (Sprints 3 al 5):
- [ ] Asignar: Dev 1+2 → Números 1-2 / QA 1+2 → Números 3-4
- [ ] Comunicar en canal del equipo quién tiene qué número esta semana
- [ ] Número 5 queda reservado — no usar para pruebas de rutina

DURANTE LA SEMANA:
- [ ] Quienes no tienen número: desarrollan con mocks y documentan test cases
- [ ] Quienes tienen número: prueban 2-3 flujos completos antes de cada PR
- [ ] QA reporta bugs etiquetados como "WhatsApp-real" o "WhatsApp-mock"

CAMBIO DE SPRINT (rotación):
- [ ] Semana 5→7: Dev 1 libera número, Dev 3 lo toma
- [ ] Semana 7→9: Dev 2 libera número, Dev 1 lo retoma
- [ ] QA rota en el mismo ciclo: QA3 toma lugar de QA1 en semana 7, etc.

SPRINT 6 (Semanas 11-12):
- [ ] Todos los números disponibles para testing en producción
- [ ] Número 5 se activa para validaciones finales pre-Demo Day
```

---

## 13. Links Oficiales de Referencia

| Recurso | URL |
|---|---|
| Primeros pasos (Quick Start) | [https://developers.facebook.com/docs/whatsapp/cloud-api/get-started](https://developers.facebook.com/docs/whatsapp/cloud-api/get-started) |
| Precios actualizados | [https://developers.facebook.com/docs/whatsapp/pricing](https://developers.facebook.com/docs/whatsapp/pricing) |
| Límites de mensajes | [https://developers.facebook.com/docs/whatsapp/messaging-limits](https://developers.facebook.com/docs/whatsapp/messaging-limits) |
| Enviar mensajes (todos los tipos) | [https://developers.facebook.com/docs/whatsapp/cloud-api/messages](https://developers.facebook.com/docs/whatsapp/cloud-api/messages) |
| Mensajes de lista interactiva | [https://developers.facebook.com/docs/whatsapp/cloud-api/messages/interactive-list-messages](https://developers.facebook.com/docs/whatsapp/cloud-api/messages/interactive-list-messages) |
| Mensajes con botones | [https://developers.facebook.com/docs/whatsapp/cloud-api/messages/interactive-buttons-messages](https://developers.facebook.com/docs/whatsapp/cloud-api/messages/interactive-buttons-messages) |
| Webhooks (configuración) | [https://developers.facebook.com/docs/whatsapp/cloud-api/webhooks/getting-started](https://developers.facebook.com/docs/whatsapp/cloud-api/webhooks/getting-started) |
| Panel de Apps Meta | [https://developers.facebook.com/apps](https://developers.facebook.com/apps) |
| Administrador de WhatsApp | [https://business.facebook.com/wa/manage/home/](https://business.facebook.com/wa/manage/home/) |
| Colección de Postman (oficial) | [https://www.postman.com/meta/whatsapp-business-platform/](https://www.postman.com/meta/whatsapp-business-platform/) |

---



