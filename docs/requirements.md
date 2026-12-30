# Spec — Atención al cliente para taller mecánico (MVP)

> Documento de **requisitos** siguiendo Spec Driven Development.
> Este documento responde a **QUÉ** y **PARA QUIÉN**.
> NO incluye arquitectura, modelo de datos, ni elección tecnológica — eso corresponde al `design.md` posterior.

---

## 1. Contexto y problema

Los talleres mecánicos y concesionarios en España gestionan la comunicación con sus clientes principalmente por **teléfono y WhatsApp personal**. Esto genera:

- El recepcionista dedica gran parte del día a responder *"¿cómo va mi coche?"*, *"¿está listo?"*, *"¿cuánto va a costar?"*.
- Los presupuestos se envían por WhatsApp o se comunican por teléfono, sin trazabilidad clara de la aprobación.
- El cliente vive la reparación con incertidumbre, lo que daña la percepción del servicio aunque el trabajo técnico sea bueno.
- La información se dispersa entre el móvil personal del jefe de taller, libretas y el ERP.

**Problema central a resolver en el MVP:** la comunicación entre el taller y el cliente durante el tiempo que el coche está en el taller.

---

## 2. Usuarios

| Rol | Descripción | Dispositivo principal |
|---|---|---|
| **Cliente final** | Conductor que ha dejado su coche en el taller. No es técnico. No quiere instalar nada. | Móvil (navegador) |
| **Recepcionista / asesor** | Punto de contacto con el cliente. Crea órdenes, envía presupuestos, redacta mensajes. | PC del taller |
| **Mecánico** | Realiza el trabajo. Aporta diagnóstico y actualiza estado. Manos sucias, poco tiempo. | Tablet/móvil compartido |
| **Gerente** | Supervisa carga de trabajo, satisfacción y métricas. | PC |

---

## 3. Alcance del MVP

### 3.1 Está dentro

El MVP cubre **desde que el coche entra al taller hasta que el cliente lo recoge**.

1. **Registro de orden de reparación (OR)** por parte del recepcionista: cliente, vehículo (matrícula, marca, modelo), motivo de entrada.
2. **Envío al cliente de un enlace mágico** (URL única, sin registro, sin contraseña, sin app que descargar). El enlace se envía por WhatsApp o SMS y da acceso al portal del cliente para esa OR concreta.
3. **Portal del cliente** que muestra: estado actual del coche, historial de actualizaciones, presupuesto cuando esté disponible, botón de aprobar/rechazar, contacto con el taller.
4. **Diagnóstico y presupuesto:** el mecánico/recepcionista introduce el diagnóstico; un **borrador de presupuesto generado por IA** (líneas de mano de obra y recambios con precios estimados) se presenta al asesor para que **revise y edite antes de enviar**. La IA nunca envía sin validación humana.
5. **Aprobación digital del presupuesto** por el cliente desde el enlace mágico (un clic, con registro de fecha/hora).
6. **Bandeja de comunicación con asistente IA:** los mensajes que el cliente escribe en el portal llegan a una bandeja del taller. La IA propone una respuesta (responde dudas frecuentes: estado, horario, precio orientativo, cuándo estará listo) y **el recepcionista la valida o edita antes de enviar**.
7. **WhatsApp asistido:** la app redacta el mensaje al cliente y genera un enlace `wa.me` con el texto precargado para que el recepcionista lo envíe desde el WhatsApp del taller con un clic. **No se usa la API oficial de WhatsApp en el MVP.**
8. **Ciclo de vida del trabajo en 7 estados lineales:**
   `Recibido → En diagnóstico → Presupuesto enviado → Aprobado → En reparación → Listo para recoger → Entregado.`
   Cada cambio de estado es visible para el cliente y dispara un mensaje sugerido.
9. **Encuesta de satisfacción** simple (1-5 + comentario) tras la entrega.
10. **Panel del gerente** con las dos métricas clave (ver sección 6).

### 3.2 Está fuera (decidido explícitamente)

- Integración con DMS/ERP del taller (GestoCar, Audatex, Solera, etc.). Datos a mano.
- Facturación electrónica, Verifactu, IVA, tickets contables.
- Pagos online del presupuesto o señal de reserva.
- Gestión de stock de recambios.
- Planning avanzado de boxes y carga por mecánico.
- WhatsApp Business API oficial (queda para fase 2, una vez validado el modelo).
- Multi-taller / SaaS multi-tenant. El MVP es **una instancia para un único taller piloto**.
- Reservas de cita online por parte del cliente (el flujo arranca cuando el coche ya está en el taller).
- Recordatorios de ITV/revisión y campañas de fidelización.
- App móvil nativa (todo es web responsive).

---

## 4. Recorrido principal (happy path)

```text
1. Coche llega al taller.
2. Recepcionista crea la OR en 60 segundos (matrícula + tel + motivo).
3. Sistema genera enlace mágico → recepcionista lo envía por WhatsApp con un clic.
4. Cliente abre el enlace en su móvil → ve "Recibido" + datos de su coche.
5. Mecánico diagnostica → marca "En diagnóstico" → escribe nota técnica.
6. IA genera borrador de presupuesto → asesor revisa y ajusta → envía.
7. Cliente recibe notificación, abre el enlace, ve el desglose → Aprueba.
8. Estado pasa a "En reparación". Cliente lo ve en tiempo real.
9. Mecánico marca "Listo para recoger". Mensaje sugerido al cliente.
10. Cliente recoge → estado "Entregado" → encuesta 1-5.
```

### Recorridos alternativos relevantes

- **Cliente rechaza el presupuesto** → estado vuelve a "En diagnóstico", se notifica al asesor.
- **Cliente pregunta por el chat** → IA propone respuesta → asesor valida → se envía.
- **Aparece un trabajo adicional durante la reparación** → se genera un presupuesto complementario que también requiere aprobación digital.

---

## 5. Requisitos no funcionales

- **Idioma:** español de España como único idioma del MVP.
- **Adopción del cliente:** acceder al portal no debe requerir registro, descarga, ni contraseña. El enlace mágico debe funcionar en cualquier móvil moderno.
- **Validación humana de la IA:** ninguna respuesta o presupuesto generado por IA se envía al cliente sin que un humano del taller lo apruebe explícitamente. Esto es un requisito de producto, no técnico.
- **Trazabilidad:** toda comunicación con el cliente y todo cambio de estado queda registrado con fecha/hora y autor.
- **RGPD:** datos personales mínimos (nombre, teléfono, matrícula). Política de retención y derecho de borrado contemplados desde el inicio.
- **Tiempo de carga del portal del cliente:** debe ser usable en conexión móvil 4G en menos de 3 segundos.

---

## 6. Métricas de éxito (cómo sabremos en 3 meses si funciona)

| Métrica | Cómo se mide | Objetivo orientativo |
|---|---|---|
| **Reducción de llamadas/WhatsApps entrantes preguntando estado** | Conteo manual semanal por el recepcionista antes vs. después | -40% en 3 meses |
| **Tiempo medio de aprobación de presupuesto** | Desde "Presupuesto enviado" hasta "Aprobado" en el sistema | < 4 horas en horario laboral |

Métricas secundarias observables: % de presupuestos aprobados sobre enviados, NPS post-entrega, % de clientes que abren el enlace mágico.

---

## 7. Suposiciones y riesgos

- **Suposición:** el taller piloto está dispuesto a cambiar su rutina y usar el sistema de forma consistente. Sin esto, ninguna métrica mejorará.
- **Suposición:** los clientes abrirán el enlace mágico recibido por WhatsApp. Si la tasa de apertura es baja, hay que revisar copy y momento de envío.
- **Riesgo:** la IA propone presupuestos imprecisos (precios o conceptos). Mitigación: el asesor siempre revisa y la IA aprende de las correcciones.
- **Riesgo:** el envío "asistido" por WhatsApp depende de la disciplina del recepcionista (tiene que dar al botón). Si falla, en fase 2 se pasa a la API oficial.
- **Riesgo:** RGPD y tratamiento de datos de matrícula/teléfono. Requiere texto legal y consentimiento desde el primer envío.

---

## 8. Criterios de aceptación del MVP

El MVP se considera entregado cuando, en el taller piloto:

1. Una OR puede crearse, llevarse por los 7 estados y entregarse al cliente sin salir del sistema.
2. El cliente accede al portal vía enlace mágico desde su móvil sin instalar nada.
3. Un presupuesto puede generarse con asistencia IA, editarse, enviarse y aprobarse digitalmente.
4. El recepcionista puede responder al cliente con apoyo de la IA y enviar mensajes vía WhatsApp asistido.
5. El gerente ve un panel con las dos métricas clave.
6. Existe consentimiento RGPD recogido en el primer acceso del cliente.

---

## 9. Próximos artefactos del SDD (después de aprobar este spec)

- `design.md` — arquitectura, modelo de datos, elección de stack, integración con IA, modelo de envío de enlaces mágicos.
- `tasks.md` — descomposición en tareas implementables y orden de ejecución.

> **Nada de código ni decisiones técnicas se toman hasta que este `requirements.md` esté aprobado.**
