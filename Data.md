# Chatbot Comercial — Wiki de Métricas y Analítica de Datos

> **Versión:** julio 2026 

---

## 📊 Visión General del Sistema de Métricas

El chatbot comercial cuenta con **50 métricas implementadas** que permiten medir el rendimiento del bot, la conversión de turnos, la satisfacción del cliente y el impacto en el negocio. Están organizadas en **12 críticas (MVP)** y **38 extendidas** distribuidas en 9 casos de uso.

### Flujo de Datos

```
Conversaciones (WhatsApp/Web)
        ↓
   10 eventos instrumentados
        ↓
   PostgreSQL (tablas: event, feedback, appointment, session)
        ↓
   50 queries de métricas
        ↓
   API REST de consulta
```

---

## 🎯 12 Métricas Críticas (MVP)

Estas métricas definen si el producto funciona. Sin ellas, no hay negocio.

| # | Métrica | ¿Qué mide? | Fórmula | Umbral de alerta |
|---|---------|-----------|---------|-----------------|
| 1 | **Tasa de conversión inicio → turno** | De cada 100 personas que escriben, cuántas agendan | `turnos_creados / conversaciones_iniciadas` | < 20% |
| 2 | **% turnos creados por bot** | ¿El bot agenda solo o necesita ayuda humana? | `turnos_via_bot / total_turnos` | < 40% |
| 3 | **Tasa de abandono por paso** | ¿En qué paso del flujo se pierde la gente? | `usuarios_que_no_avanzan / usuarios_en_paso` | > 40% |
| 4 | **Tasa de fallback** | ¿Cada cuánto el bot no entiende un mensaje? | `fallbacks / total_mensajes` | > 25% |
| 5 | **Top 10 mensajes con fallback** | ¿Qué es lo que la gente pregunta y el bot no entiende? | Ranking de textos no entendidos | Cualquier cambio |
| 6 | **% turnos nocturnos (20-8hs)** | ¿Cuántos turnos se reservan fuera del horario comercial? | `turnos_creados_20a8 / total_turnos` | < 30% |
| 7 | **Tasa de resolución autónoma** | ¿El bot resuelve solo sin necesidad de humano? | `(turnos + consultas_resueltas) / total` | < 50% |
| 8 | **Tasa de cancelación** | ¿Cuántos turnos se cancelan? | `cancelados / total_turnos` | > 20% |
| 9 | **Tasa de no-show** | ¿Cuántos clientes no asisten al turno? | `no_asistieron / total_turnos` | > 15% |
| 10 | **Tasa de confirmación de recordatorio** | ¿Cuántos confirman que van a venir? | `confirmaciones / recordatorios_enviados` | < 50% |
| 11 | **Servicios más reservados** | ¿Qué es lo que más pide la gente? | Ranking por volumen de turnos | Accionable |
| 12 | **CSAT promedio** | ¿Qué puntaje dan los clientes (1 a 5)? | Media de scores post-conversación | < 3.5 |

---

## 📡 10 Eventos Instrumentados

Cada conversación genera eventos que se almacenan en PostgreSQL y alimentan las métricas.

| Evento | Cuándo ocurre | Datos que captura |
|--------|--------------|-------------------|
| `conversation_started` | El usuario escribe su primer mensaje | ¿Es nuevo usuario?, canal (WhatsApp/Web) |
| `menu_option_selected` | El usuario elige una opción del menú | Qué opción eligió |
| `service_selected` | El usuario confirma un servicio | ID del servicio, nivel de confianza |
| `fallback_triggered` | El bot no entiende un mensaje | Texto original del mensaje, número de intento |
| `appointment_created` | Se confirma un turno | ID del turno, si fue de noche, si lo creó el bot |
| `escalation_to_human` | La conversación pasa a un humano | Motivo, cuántos fallbacks hubo antes |
| `csat_submitted` | El usuario califica la atención | Puntaje (1-5), resultado de la conversación |
| `reminder_sent` | Se envía recordatorio T-24hs | ID del turno, canal de envío |
| `reminder_response` | El usuario responde al recordatorio | Tipo de respuesta (confirmo/cancelo/cambio) |
| `conversation_closed` | Termina la conversación | Duración, cantidad de mensajes, resultado final |

---

## 🔔 Recordatorios Automáticos

El sistema envía recordatorios automáticos una vez por día. Si no puede notificar al cliente, intenta hasta 4 caminos distintos antes de avisar al dueño del negocio.

**Canales de envío (en orden de prioridad):**
1. Template pago de Meta (sin límite de 24 horas)
2. WhatsApp normal (si el cliente escribió en las últimas 24h)
3. Canal alternativo (SMS o email si está configurado)
4. Notificación al dueño con los datos del turno

**Trazabilidad:** Cada intento queda registrado con su resultado (enviado, fallido, fuera de ventana, canal alternativo).

---

## 🗄️ Tablas de Base de Datos (12)

| Tabla | ¿Qué contiene? | Relación con métricas |
|-------|---------------|----------------------|
| `business` | Negocios registrados | Base multi-tenant |
| `user` | Usuarios del sistema | Roles y permisos |
| `service` | Catálogo de servicios | Rankings de servicios |
| `appointment` | Turnos agendados | Conversión, cancelaciones, no-show, nocturnos |
| `event` | Eventos instrumentados | Fuente principal de métricas |
| `session` | Sesiones de conversación | Abandono, duración, mensajes |
| `feedback` | Calificaciones CSAT | Satisfacción del cliente |
| `reminder_log` | Trazabilidad de recordatorios | Confirmaciones, entregas |
| `metric_threshold` | Umbrales de alerta | Configuración de semáforos |
| `product` | Productos vendibles | (futuro) |
| `faq` | Preguntas frecuentes | (soporte) |
| `turno_apuesta` | Gamificación | (funcionalidad específica) |

---

## 🎛️ Umbrales de Alerta Configurables

Cada negocio puede definir sus propios límites para el semáforo de cada métrica:

- **Valor warning (amarillo):** Cuando la métrica empieza a preocupar
- **Valor critical (rojo):** Cuando hay que actuar urgente

Ejemplo: Una peluquería puede aceptar 15% de no-show, mientras que un consultorio médico puede querer la alerta roja al 5%.

Los umbrales por defecto del sistema son:

| Métrica | Warning | Critical |
|---------|---------|----------|
| Tasa de conversión | < 20% | < 10% |
| Turnos creados por bot | < 40% | < 25% |
| Tasa de abandono | > 30% | > 40% |
| Tasa de fallback | > 15% | > 25% |
| Turnos nocturnos | > 10% | > 30% |
| Resolución autónoma | < 70% | < 50% |
| Cancelación | > 15% | > 20% |
| No-show | > 10% | > 15% |
| Confirmación recordatorio | < 60% | < 50% |
| CSAT promedio | < 4.0 | < 3.5 |

---

## 🌱 Datos de Prueba

### Básico (idempotente — se puede ejecutar varias veces)
Crea datos base sin datos transaccionales: 1 negocio, 8 servicios, 4 productos, 6 FAQs, 13 umbrales, 1 admin.

### Enriquecido (30 días de datos realistas)
Genera datos masivos para probar todas las métricas:
- ~500 conversaciones simuladas
- ~3.200 eventos instrumentados
- ~280 turnos (con cancelaciones, nocturnos, no-shows)
- ~90 calificaciones CSAT
- ~150 registros de recordatorios

---

## 📐 Diagrama de Arquitectura de Métricas

El diagrama completo del flujo de datos se encuentra en [digrama full](https://github.com/dgimenezdeveloper/chatbot-comercial/blob/69ba26d3a628f0f974bd0aa790df4af36bfc75ea/data_analyst/diagrama_fullstack.mmd) (formato Mermaid v2.1).

---

*Documento generado para la wiki del proyecto. Contiene solo información de analítica de datos. Actualizado al 23 de julio 2026.*