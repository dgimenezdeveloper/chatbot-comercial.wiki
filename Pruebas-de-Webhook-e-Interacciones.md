
Esta guía documenta los **escenarios de prueba actualizados** para auditar el flujo conversacional del chatbot de WhatsApp de **Pymio**, la máquina de estados en Redis, la sincronización con PostgreSQL y Google Calendar, y la integración con el Dashboard Administrativo.

---

### 📌 Datos de Configuración para el Equipo de QA

| Entorno / Componente | Dirección / Valor |
| :--- | :--- |
| **Plataforma Web (Admin)** | `https://pymebot-chat.azurewebsites.net` |
| **API Backend** | `https://pymebot.azurewebsites.net/api/v1` |
| **Zona Horaria Oficial** | `America/Argentina/Buenos_Aires` (GMT-3) |
| **Teléfono Dueño (Operador)** | Configurado en *Dashboard -> Configuración* (ej: `+54 9 11 6219-3426`) |

---

### 📋 Matriz de Escenarios de Prueba

---

#### 🟢 Escenario 1: Inicialización y Menú Principal
Valida el saludo automático, la lectura de clientes conocidos y la máquina de estados inicial.

* [ ] **Paso 1.1:** Envía la palabra `Hola`, `Menú` o `Comenzar` por WhatsApp.
  * **Resultado esperado:** Mensaje de bienvenida indicando el nombre del comercio (*Salon Belén*). Si el cliente ya agendó previamente, lo saluda por su nombre de pila. Muestra **3 botones interactivos**: `📅 Gestión de Turnos`, `🛍️ Catálogo` y `❓ Consultas`.

<img width="493" height="268" alt="image" src="https://github.com/user-attachments/assets/53234fe9-2431-47c1-bbf9-0112c2cd3473" />


---

#### 📅 Escenario 2: Agenda y Reserva de Múltiples Servicios
Valida la selección acumulativa de servicios, la paginación de fechas/horarios en GMT-3 y el agendamiento.

* [ ] **Paso 2.1:** Presiona el botón `📅 Gestión de Turnos`.
  * **Resultado esperado:** Mensaje de la agenda con el botón de lista desplegable **Ver Opciones 📋**.

<img width="488" height="295" alt="image" src="https://github.com/user-attachments/assets/41ab3c1d-5f35-4ad7-993d-658f93e4cd46" />


* [ ] **Paso 2.2:** Presiona el botón **Ver Opciones 📋**.
  * **Resultado esperado:** Menú desplegable con las secciones:
    1. *Selecciona un Servicio* (ej. `Corte de Cabello`, `Corte de Barba`).
    2. *Mi Cuenta* (`👀 Ver mi próximo turno`, `❌ Cancelar turno`).
    3. *Navegación* (`🔙 Menú Principal`).

<img width="397" height="590" alt="image" src="https://github.com/user-attachments/assets/e3d44576-78f7-4e97-84a4-87ca4e5a4b1c" />


<img width="397" height="323" alt="image" src="https://github.com/user-attachments/assets/56f65a3b-cebd-4344-b981-1abdcbfb4000" />


* [ ] **Paso 2.3:** Selecciona un primer servicio (ej. `Corte de Cabello`).
  * **Resultado esperado:** El bot calcula la duración y precio acumulado y despliega **2 botones**: `➕ Agregar otro` y `✅ Continuar`.

<img width="500" height="196" alt="image" src="https://github.com/user-attachments/assets/922f81e3-674b-4db4-81cd-1ebde345294c" />


* [ ] **Paso 2.4:** Presiona `➕ Agregar otro` y selecciona un segundo servicio (ej. `Corte de Barba`).
  * **Resultado esperado:** El bot actualiza el desglose acumulado (*ej: Corte de Cabello, Corte de Barba | 50 min | $8.500*) y vuelve a mostrar `➕ Agregar otro` y `✅ Continuar`.

<img width="478" height="291" alt="image" src="https://github.com/user-attachments/assets/9e7a6913-aea5-4ecd-9fa3-d4fcf2dc726b" />


<img width="481" height="483" alt="image" src="https://github.com/user-attachments/assets/5447adbe-24c2-4395-b03e-ec550fe8ce94" />


* [ ] **Paso 2.5:** Presiona `✅ Continuar`.
  * **Resultado esperado:** Desplegable **Ver Fechas 📅** con los próximos días disponibles ordenados (*Hoy 31 de julio*, *Mañana 1 de agosto*, etc.).

<img width="487" height="310" alt="image" src="https://github.com/user-attachments/assets/d37f2cde-2690-4878-974b-ff7dd1cf93ed" />




* [ ] **Paso 2.6:** Selecciona una fecha (ej. `Hoy 31 de julio`).
  * **Resultado esperado:** Lista desplegable **Ver Horarios ⏰** mostrando bloques disponibles paginados de a 8 opciones. Si hay más horarios, incluye la opción `➡️ Más horarios`. No muestra horarios pasados.

<img width="410" height="821" alt="image" src="https://github.com/user-attachments/assets/059d3d27-eede-4fd7-a9cf-0bff0e0e08e9" />


* [ ] **Paso 2.7:** Selecciona un horario (ej. `15:30 hs`).
  * **Resultado esperado:** 
    * Si es **cliente recurrente**: Confirma la cita inmediatamente.
    * Si es **cliente nuevo**: Solicita escribir Nombre y Apellido por teclado.

<img width="410" height="821" alt="image" src="https://github.com/user-attachments/assets/c54348a7-cb14-4e81-81a3-eb04f8c8f6bf" />


* [ ] **Paso 2.8:** (Solo clientes nuevos) Escribe el Nombre y Apellido (ej. `Dario Gimenez`).
  * **Resultado esperado:** Mensaje estructurado de confirmación: **🎉 ¡Turno Confirmado!** detallando el cliente, la lista de servicios seleccionados, la fecha y la hora de inicio en hora local. El turno se registra en PostgreSQL, se sincroniza con Google Calendar y aparece en el Dashboard (`/dashboard/agenda` y `/dashboard`).

<img width="497" height="340" alt="image" src="https://github.com/user-attachments/assets/017ea3bd-8c21-44e0-91f5-3f0bda070dc2" />

---

#### 🔄 Escenario 3: Consulta, Modificación y Cancelación de Turnos
Valida la agrupación de servicios de una misma visita y el flujo de reprogramación/liberación.

* [ ] **Paso 3.1:** Ve a `Gestión de Turnos` -> **Ver Opciones 📋** -> `👀 Ver mi próximo turno`.
  * **Resultado esperado:** Muestra la tarjeta del turno agrupando todos los servicios agendados para esa visita en el horario de inicio correcto (*15:30 hs*) con **3 botones interactivos**: `🔄 Modificar Turno`, `❌ Cancelar Turno` y `🔙 Volver al Menú`.

<img width="495" height="810" alt="image" src="https://github.com/user-attachments/assets/29a91345-eef2-45d4-8455-b85391dd6327" />


* [ ] **Paso 3.2:** Presiona `🔄 Modificar Turno`.
  * **Resultado esperado:** Libera el turno anterior en la base de datos y Google Calendar, conserva los servicios elegidos e inicia la selección de nueva fecha/hora.

<img width="495" height="518" alt="image" src="https://github.com/user-attachments/assets/bb637cc2-a6a1-4861-b6d3-a590d4482883" />

<img width="495" height="862" alt="image" src="https://github.com/user-attachments/assets/16194e20-5b6e-4891-906f-f6f162a8e61c" />


* [ ] **Paso 3.3:** Ve a `Gestión de Turnos` -> `❌ Cancelar turno`.
  * **Resultado esperado:** Muestra la confirmación de cancelación (`SÍ, Cancelar ❌` / `NO, Volver 🔙`). Al confirmar, cancela todos los servicios vinculados a esa visita, libera el espacio en el calendario y confirma el éxito al usuario.

<img width="495" height="862" alt="image" src="https://github.com/user-attachments/assets/e1c5730c-bc48-4bfd-8a01-b226c1675ede" />


<img width="495" height="417" alt="image" src="https://github.com/user-attachments/assets/35f58a1b-6043-44b4-a50b-b2632914e301" />


---

#### 🛍️ Escenario 4: Catálogo de Productos y Carrito de Compras
Valida la reserva de productos con cálculo de total y horario de retiro.

* [ ] **Paso 4.1:** Desde el menú principal, presiona `🛍️ Catálogo` -> **Ver Productos 🛍️**.
  * **Resultado esperado:** Desplegable con los productos activos, stock y precios.

<img width="495" height="528" alt="image" src="https://github.com/user-attachments/assets/e8a39e1c-1be7-4bc7-9548-94a32f9c9ce6" />


<img width="412" height="806" alt="image" src="https://github.com/user-attachments/assets/8a13f6ff-670e-41b0-b383-53efa330ac65" />


* [ ] **Paso 4.2:** Selecciona un producto (ej. `Acondicionador Nutritivo`).
  * **Resultado esperado:** Desglose del carrito actual con el monto total y **2 botones**: `➕ Agregar otro` y `✅ Finalizar pedido`.

<img width="492" height="806" alt="image" src="https://github.com/user-attachments/assets/2f0a4c8c-cd14-4d42-a4a9-7fbc0e57e87e" />

<img width="492" height="806" alt="image" src="https://github.com/user-attachments/assets/9ecf0f3e-9982-4ddd-ba4d-1bd328996fa0" />



* [ ] **Paso 4.3:** Presiona `✅ Finalizar pedido`.
  * **Resultado esperado:** Mensaje **✅ ¡Pedido Guardado!** con el resumen de la compra, monto total e indicando los horarios de atención del local para el retiro presencial.

<img width="492" height="806" alt="image" src="https://github.com/user-attachments/assets/722ebe39-6d1f-4d35-a3ab-e73acf634e56" />

---

#### ❓ Escenario 5: Consultas Frecuentes (FAQ Dinámicas)
Valida la lectura en tiempo real de la información del comercio desde la base de datos.

* [ ] **Paso 5.1:** Presiona `❓ Consultas` -> **Ver Info ❓**.
  * **Resultado esperado:** Desplegable con opciones dinámicas: `⏰ Horarios`, `📞 Contacto`, `💳 Métodos de pago`, preguntas frecuentes registradas y la opción `👤 Hablar con un humano`.

<img width="492" height="592" alt="image" src="https://github.com/user-attachments/assets/e160c81e-7815-47d1-b9cf-8f78a3f74e80" />


<img width="492" height="885" alt="image" src="https://github.com/user-attachments/assets/dd576e15-5ba5-460b-a7d4-b596f959e386" />



---

#### 🚨 Escenario 6: Protocolo de Atención Humana (Handover Proxy)
Valida la transferencia a un operador humano usando el puente de privacidad con ID corto de 3 dígitos.

* [ ] **Paso 6.1:** Envia el texto libre *"quiero hablar con un representante"* o selecciona `👤 Hablar con un humano`.
  * **Resultado esperado:**
    1. **Cliente:** Recibe confirmación de transferencia y el botón `[ 🔙 Cancelar y Volver ]`.
    2. **Dueño:** Recibe una alerta por WhatsApp: `🚨 Atención Requerida [#101] Cliente: Dario Gimenez...`.

<img width="492" height="430" alt="image" src="https://github.com/user-attachments/assets/074fdf61-a99d-44c1-840b-a9da528f2869" />


* [ ] **Paso 6.2:** Desde el WhatsApp del dueño, responde: `101 Hola, ¿en qué te puedo ayudar?`.
  * **Resultado esperado:** El cliente recibe el mensaje *"Hola, ¿en qué te puedo ayudar?"* desde la cuenta oficial del bot. **El cliente nunca ve el número personal del dueño.**

*(Adjuntar captura)*

* [ ] **Paso 6.3:** Desde el WhatsApp del dueño, envía: `101 #fin`.
  * **Resultado esperado:** El dueño recibe confirmación de cierre, el cliente es notificado de la reactivación del asistente virtual y el proxy en Redis se elimina.

*(Adjuntar captura)*

---

#### ⏰ Escenario 7: Sistema de Recordatorios Automáticos
Valida las tareas programadas de Celery para avisos preventivos.

* [ ] **Paso 7.1:** Ejecución del aviso T-24hs (Celery Beat diario 9:00 AM).
  * **Resultado esperado:** El cliente recibe un recordatorio interactivo con **3 botones**: `✅ Confirmar`, `🔄 Modificar` y `❌ Cancelar`.

*(Adjuntar captura)*

* [ ] **Paso 7.2:** Presiona `✅ Confirmar`.
  * **Resultado esperado:** Actualiza el estado a `confirmed_yes` en la base de datos y envía un mensaje de agradecimiento.

*(Adjuntar captura)*

* [ ] **Paso 7.3:** Ejecución del aviso T-2hs (Celery Beat cada 15 minutos).
  * **Resultado esperado:** El cliente recibe un mensaje de texto plano recordando que su turno es en 2 horas.

*(Adjuntar captura)*

---

#### 🛡️ Escenario 8: Protección de Estados (Stale Guard y Fallback)
Valida la resiliencia contra clics fuera de tiempo o texto ambiguo.

* [ ] **Paso 8.1:** Haz clic en un botón interactivo de un mensaje antiguo enviado con anterioridad.
  * **Resultado esperado:** El bot activa la protección de estado y responde: `⚠️ Esta opción corresponde a un mensaje anterior y ya no está activa.` adjuntando el botón `[ 🔙 Menú Principal ]`.

*(Adjuntar captura)*

* [ ] **Paso 8.2:** Escribe un texto incomprensible 2 veces consecutivas (ej. *"qwerty"* -> *"zxcvb"*).
  * **Resultado esperado:** Al segundo fallo consecutivo, el bot deriva la conversación a un operador humano notificando al dueño.

*(Adjuntar captura)*