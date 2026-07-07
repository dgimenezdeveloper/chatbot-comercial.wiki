#### Escenario 1: Inicialización y Menú Principal
Este flujo valida la bienvenida automática y la lectura del estado inicial [4.3].
* [x] **Paso 1.1:** Envía la palabra `Hola` (o `menú`) por chat.
  * **Resultado esperado:** Mensaje de bienvenida de la peluquería con **3 botones interactivos**: `📅 Turnos`, `🛍️ Catálogo` y `❓ FAQ`.
<img width="467" height="858" alt="image" src="https://github.com/user-attachments/assets/4ac54ccc-91b3-4c35-a709-cacd4b343f35" />

---

#### Escenario 2: Agenda y Reserva de Turnos
Este flujo valida la transición secuencial de la reserva guardando tu sesión en Redis.
* [x] **Paso 2.1:** Presiona el botón `📅 Turnos`.
  * **Resultado esperado:** Mensaje del bot con **3 nuevos botones**: `➕ Reservar`, `👀 Ver próximo` y `❌ Cancelar`.
<img width="466" height="373" alt="image" src="https://github.com/user-attachments/assets/6279dfef-4d74-4296-a8db-85dd9ef96ea8" />

* [x] **Paso 2.2:** Presiona el botón `➕ Reservar`.
  * **Resultado esperado:** Mensaje descriptivo acompañado del botón de menú desplegable de lista **"Ver Servicios 💇‍♀️"**.
<img width="466" height="373" alt="image" src="https://github.com/user-attachments/assets/f8aaa9fa-9f1e-4c6b-aba3-ccf522bf8421" />

* [x] **Paso 2.3:** Presiona el botón de lista y selecciona un combo (ej. `Combo Estilo Completo` o `Corte Masculino`).
  * **Resultado esperado:** Confirmación del servicio y despliegue automático de **3 botones de fecha**: `Hoy`, `Mañana` y `Otro día`.

<img width="401" height="455" alt="image" src="https://github.com/user-attachments/assets/00fb03a8-9696-4b8b-bf07-230942823383" />

<img width="466" height="435" alt="image" src="https://github.com/user-attachments/assets/8b89b0d1-b540-4764-8c3e-1c56a5c0da89" />

* [x] **Paso 2.4:** Presiona el botón `Hoy` (o `Mañana`).
  * **Resultado esperado:** Despliegue de **3 botones de horario**: `10:00 hs`, `15:00 hs` y `18:00 hs`.

<img width="467" height="408" alt="image" src="https://github.com/user-attachments/assets/9de1b774-43d1-46e7-b74e-f9da20ce130b" />

* [x] **Paso 2.5:** Presiona el botón `10:00 hs`.
  * **Resultado esperado:** Mensaje de texto plano que confirma el horario seleccionado e instruye escribir **Nombre y Apellido** por teclado.
<img width="467" height="305" alt="image" src="https://github.com/user-attachments/assets/14cc2893-2e1b-435b-a2e8-c98f5cd9dcf1" />

* [x] **Paso 2.6:** Escribe tu nombre en el chat (ej. `Dario Gimenez`) y enviar.
  * **Resultado esperado:** Mensaje estructurado de éxito: **¡Turno Agendado con Éxito!** con el desglose de tu Nombre, Servicio, Día y Hora. La sesión se reinicia en Redis.
<img width="467" height="338" alt="image" src="https://github.com/user-attachments/assets/3c555e9c-52a5-4a68-834e-bbb1c0b196c4" />

---

#### Escenario 3: Catálogo y Venta de Productos (Figma "Catálogo")
Este flujo valida la venta de productos de reventa de peluquería de forma independiente a los servicios.
* [x] **Paso 3.1:** Escribe `Menú` para regresar al inicio.
<img width="467" height="300" alt="image" src="https://github.com/user-attachments/assets/5ac2963b-5df9-4103-a95d-35dd63545e7a" />

* [x] **Paso 3.2:** Presiona el botón `🛍️ Catálogo`.
  * **Resultado esperado:** Mensaje de bienvenida al catálogo con el botón de menú de lista **"Ver Productos 🛍️"**.
<img width="467" height="366" alt="image" src="https://github.com/user-attachments/assets/e837fef0-db2f-487b-b264-b8f7d58b0c9d" />

* [x] **Paso 3.3:** Presiona el botón de lista y selecciona un producto (ej. `Shampoo Premium 300ml`) .
<img width="418" height="761" alt="image" src="https://github.com/user-attachments/assets/8324ea4d-2405-4b0b-a2b5-05b06c0ced2b" />

  * **Resultado esperado:** Mensaje de validación de stock con **2 botones**: `🛒 Confirmar Pedido` y `🔄 Volver` .
<img width="466" height="417" alt="image" src="https://github.com/user-attachments/assets/adffefc6-d466-4a11-b248-4018c70f2a67" />

* [x] **Paso 3.4:** Presiona el botón `🛒 Confirmar Pedido`.
  * **Resultado esperado:** Mensaje de éxito informando que el pedido se registró y la reserva de stock está lista para retiro presencial. Sesión reiniciada.
<img width="466" height="270" alt="image" src="https://github.com/user-attachments/assets/fd740b7d-d533-460c-bb84-596ea81a01b5" />


---

#### ❓ Escenario 4: Preguntas Frecuentes (Figma "FAQ")
Este flujo valida la solicitud de texto para dudas del negocio.
* [x] **Paso 4.1:** Escribe `Menú` para regresar al inicio y presiona `❓ FAQ`.
  * **Resultado esperado:** Mensaje del bot solicitando que escribas tu consulta (Ej: horarios, dirección).
<img width="466" height="436" alt="image" src="https://github.com/user-attachments/assets/c08a8524-891e-4f49-a8cb-46835a6493e1" />

---

#### 🧠 Escenario 5: Fallback Híbrido (Mensajes Ambiguos / IA)
Este flujo valida que el bot no se rompa ante texto libre inesperado.
* [x] **Paso 5.1:** Escribe cualquier texto no parametrizado (ej: *"quiero hablar con un humano"* o *"precio de corte"*) cuando estés en el menú principal.
  * **Resultado esperado:** Mensaje de Fallback del bot: *"Por ahora soy un bot básico, pronto usaré IA para responder esto 🧠..."* guiando al usuario a volver a usar los botones interactivos.
<img width="466" height="658" alt="image" src="https://github.com/user-attachments/assets/c2d48c22-5837-48f2-b829-647194ef8f16" />
