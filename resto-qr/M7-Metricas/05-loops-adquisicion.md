---
concepto: loops
modulo: M7
estado: ok
resumen: "Canal: venta directa a través de Instagram (Juan escribe por mensaje directo). Riesgo: mensajes que no se leen (umbral: 1 de cada 5 responde). Tope: 6 h por local. Loop: referido desde el resumen semanal"
actualizado: 2026-12-14
---

# Loops / adquisición

> **Qué es:** Cómo el uso trae más uso. Canales para llegar.
> **Módulo:** M7 · Métricas · ¿Funciona? ¿Dónde se pierde la gente?
> **Viene de:** [Evento por paso](03-eventos.md)
> **Alimenta:** [Storytelling](../M8-Comunicacion/01-storytelling.md)

## Desarrollo

### Canal principal: venta directa a través de Instagram

- **Cómo funciona:** Instagram es el medio, no el que vende: la venta la hace Juan. Se buscan en Instagram los locales que muestran **señales de una carta que cambia**: "plato del día", "menú de la semana", "especiales de hoy", carta nueva de estación, "volvió el…" o "llegó el…". Juan les escribe por mensaje directo, coordina la demo por ese mismo chat y se la muestra con su propia carta. Son los pasos 1 y 2 del [funnel](02-funnel.md).
- **Por qué esa señal:** un local con platos que entran y salen tiene el riesgo de que se agoten y una carta impresa que queda vieja enseguida. Es el nicho del producto. Los locales no publican "se terminó el…" (queda mal), pero sí lo que cambia.
- **Por qué es el más eficiente hoy:**
  - El [objetivo](../M4-Estrategia/06-objetivo.md) pide 5 locales contactados, no miles.
  - El costo por cliente son horas de Juan, sin presupuesto de anuncios.
  - Filtra por calidad: llega solo a quien tiene el problema.
- **Por qué no los otros:**
  - **SEO:** tarda meses, y las búsquedas como "carta QR" las ganan los generadores gratis, que traen locales fuera del nicho.
  - **SEM:** cuesta plata por clics de esa misma gente.
  - El SEO de intención transaccional ("carta digital con stock en tiempo real") queda para la Fase 3, cuando el alta sea por cuenta propia ([roadmap](../M5-Priorizacion/04-roadmap.md)).

### Riesgo específico del canal: que los mensajes no se lean

Un mensaje directo a una cuenta que no te sigue cae en "solicitudes", y la mayoría nunca se abre. Si se mandan muchos, Instagram puede limitar la cuenta. Y el canal solo ve a los locales que publican.
- **Mitigación:** antes de escribir, seguir la cuenta e interactuar con una o dos publicaciones; mensajes personalizados (nombrando el plato del día que publicaron) y como máximo 10 por día; los locales cercanos se visitan en persona, lo que además cubre a los que no publican.
- **Cómo se mide (umbral fijado antes):** la tasa de respuesta de los primeros 20 mensajes. Si responden menos de 1 de cada 5, la visita en persona pasa a ser el canal principal.

### Segundo riesgo, del modelo de venta: depende de las horas de Juan

Cada local cuesta horas de contacto, demo e instalación. No escala y la zona se satura.
- **Tope:** 6 horas por local hasta el "Aha!" (1 de contacto, 1 de demo, 3 de instalación y 1 de seguimiento). Es el costo por cliente medido en horas.
- **Si se pasa el tope:** es la señal para adelantar el alta por cuenta propia de la Fase 3.

### Loop de referidos

**MVP: referido entre dueños, con un mes gratis, desde el resumen semanal.**

| Paso del loop | En Resto QR |
|---|---|
| Input | El dueño recibe su resumen de la semana: "esta semana tu carta avisó a tiempo 12 de 15 agotados: quien la abrió después ya no los vio". Es su "Aha!" hecho número |
| Acción | Debajo del resumen: "¿Conocés otro local con carta que cambia? Si se suma, tenés un mes gratis" |
| Output | El link abre un WhatsApp a Juan ("Me recomendó <local>"): un local nuevo llega recomendado por un par, sin que Juan lo busque. Entra al [funnel](02-funnel.md) directo en el paso 2 (la demo) |
| Reinversión | El local nuevo llega al "Aha!", recibe su resumen y el ciclo sigue |

- **El resumen es parte del MVP** (desde el 12 dic 2026): se construye, no se manda a mano.
- **Por qué:** sale después del valor (no es un botón de "compartir" suelto), se apoya en la confianza entre dueños (barrio, proveedores, empleados) y ataca el segundo riesgo, el del modelo de venta: que todo dependa de las horas de Juan.
- **Cómo encaja en el MVP:** no hay alta ni cobro por cuenta propia (Fase 3). Juan instala el local recomendado, carga `referido_por` al crear la cuenta y descuenta el mes gratis en el cobro, que lleva en su planilla.
- **Cómo se mide:** `cuenta_creada` guarda `referido_por` ([eventos](03-eventos.md)). Métrica: locales nuevos por referido / locales activos, por mes.
- **Si no hay retención, se frena:** el loop solo arranca en locales que llegaron al "Aha!".

**Cambio respecto de la pre-entrega 6: el resumen del dueño entra al MVP.** En la PE6 quedó en la Fase 2 porque solo mostraba la North Star, que el motivo al desactivar ya registra (RICE 6,4). Al definir el plan de adquisición en el M7 cambió su función: es el **disparador del loop de referidos** (el dueño invita a otro local justo cuando ve el valor). **Por qué construido y no a mano:** el riesgo del modelo de venta es que todo dependa de las horas de Juan; un reporte a mano suma horas por local cada semana y deja el loop atado a que Juan se acuerde. **Por qué entra con un RICE bajo (5,3, recalculado):** RICE declaró desde la PE5 que no valora el crecimiento, y el loop es crecimiento. **Costo:** 1,5 semanas; el MVP pasa del 38% al 49% del esfuerzo, bajo el tope del 60%. El resto del PRD no cambia. Esta nota va en el PDF de la PE7 y en la nota de cambios de la entrega final (comparada contra el PDF entregado de la PE6).

**Fase posterior: el equipo que cambia de local.** En gastronomía el personal rota mucho: un cocinero o mozo que usó Resto QR lo pide en su próximo local. Es natural y no cuesta nada, pero en el MVP no se puede activar ni medir, porque no se guardan datos de las personas ([R6](../M6-Definicion/06-requisitos-no-funcionales.md)).

**Consideradas y no elegidas:** la carta del día como historia de Instagram (loop de contenido; pide una funcionalidad nueva) y la marca al pie de la carta del comensal (puede molestarle al dueño y convierte poco).

## Decisión

- **14 dic 2026:** Juan aclara que el canal es la venta directa hecha a través de Instagram: Instagram es el medio, la venta la hace él. Por eso el riesgo propio del canal es que los mensajes directos no se lean.

- **14 dic 2026 (revisión del M7):** Juan aprueba el riesgo propio del canal (mensajes de Instagram que no se leen, límites por mandar muchos, locales que no publican), con el umbral de 1 de cada 5 respuestas en los primeros 20 mensajes, y el tope de 6 horas por local hasta el "Aha!" como segundo riesgo, del modelo de venta.

- **12 dic 2026 (M7):** Juan aprueba la venta directa con prospección por Instagram como canal principal, con el riesgo de que dependa de sus horas. Corrige la señal de prospección: no "se terminó el…", que es muy poco probable en Instagram, sino las publicaciones de plato del día, especiales o carta de estación.

- **12 dic 2026 (M7):** Juan elige el referido con un mes gratis desde el resumen semanal para el MVP, y el loop del equipo que cambia de local para una fase posterior. Quedan afuera la historia de Instagram y la marca al pie de la carta. El mismo día, Juan suma el resumen del dueño al MVP como funcionalidad construida, porque el loop depende de él (antes estaba en la Fase 2).

## Evidencia

- [Objetivo](../M4-Estrategia/06-objetivo.md): embudo real de 2 locales encuestados; meta de 5 contactados y 2 en prueba.
- [Roadmap](../M5-Priorizacion/04-roadmap.md): el alta y el cobro por cuenta propia son de la Fase 3.

## Preguntas abiertas

- Loop del equipo: en qué fase entra y cómo se activa sin romper el R6 (por ejemplo, que la persona lo pida por su cuenta). Se ubica al revisar el roadmap.
- **Viene de la devolución de la PE7:** registrar los resultados por subcanal (mensajes de Instagram, visitas en persona y referidos) para decidir con datos dónde poner las horas.
