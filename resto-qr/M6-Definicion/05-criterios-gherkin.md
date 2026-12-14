---
concepto: gherkin
modulo: M6
estado: ok
resumen: "32 escenarios para las 8 historias: camino feliz y casos borde (4 errores, 4 vacíos, 1 carga). Incluye la recuperación de la North Star, el día de servicio y el resumen del dueño"
actualizado: 2026-12-14
---

# Criterios Gherkin

> **Qué es:** Dado / Cuando / Entonces, con casos borde.
> **Módulo:** M6 · Definición · ¿Qué se construye exactamente?
> **Viene de:** [Alcance](02-alcance.md) · [Fuera de alcance](03-fuera-de-alcance.md)
> **Alimenta:** [Requisitos no funcionales](06-requisitos-no-funcionales.md) · [Blueprint](07-blueprint.md)

## Desarrollo

Cada [historia](04-user-stories.md) lleva su camino feliz y sus casos borde. Los marcados como error, vacío o carga aparecen en el [blueprint](07-blueprint.md) como estados del sistema.

### H1 · Cargar platos
- **Borde (vacío).** **Dado** que es la primera vez que entro al panel, **cuando** todavía no cargué ningún plato, **entonces** veo "Todavía no cargaste platos" **y** un botón "Cargar el primero".
- **Feliz.** **Dado** que soy el dueño y entré al panel, **cuando** cargo un plato con nombre, precio y categoría (la foto es opcional), **entonces** el plato queda en la carta como disponible **y** el comensal lo ve en su categoría.
- **Feliz (editar).** **Dado** que un plato ya está en la carta, **cuando** le cambio el precio, **entonces** el comensal ve el precio nuevo en 5 segundos o menos.
- **Borde (error).** **Dado** que estoy cargando un plato, **cuando** lo guardo sin nombre, sin precio o sin categoría, **entonces** no se guarda **y** veo marcado el campo que falta.

### H2 · Usuarios por puesto
- **Feliz.** **Dado** que soy el dueño, **cuando** creo el acceso "Cocina", **entonces** quien entra con ese acceso ve el panel de disponibilidad **y** no puede editar precios ni crear usuarios.
- **Borde (error).** **Dado** que di de baja el acceso de un puesto, **cuando** alguien intenta entrar con él, **entonces** no puede entrar **y** ve "Este acceso ya no está activo, pedile uno nuevo al encargado".
- **Borde.** **Dado** que un puesto tiene la sesión abierta, **cuando** el dueño da de baja su acceso, **entonces** la sesión se cierra en 1 minuto o menos **y** ve el mismo mensaje.

### H3 · QR del local
- **Feliz.** **Dado** que tengo la carta cargada, **cuando** indico cuántas copias necesito y pido el QR, **entonces** obtengo una hoja lista para imprimir **y** cada copia abre la carta del local.
- **Borde.** **Dado** que un QR se rompió, **cuando** lo reimprimo, **entonces** es el mismo QR **y** sigue funcionando: el QR no cambia aunque cambie la carta.

### H4 · Carta del comensal
- **Feliz.** **Dado** que estoy en la mesa, **cuando** escaneo el QR, **entonces** veo la carta en el navegador, sin instalar nada, **y** solo aparecen los platos disponibles, agrupados por categoría.
- **Borde (carga).** **Dado** que la carta tarda más de 1 segundo en abrir, **cuando** espero, **entonces** veo la estructura de la carta cargando, y no una pantalla en blanco.
- **Borde (error).** **Dado** que no tengo señal o el servidor no responde, **cuando** escaneo el QR, **entonces** veo "No pudimos cargar la carta" **y** un botón "Reintentar".
- **Borde (vacío).** **Dado** que una categoría tiene todos sus platos agotados, **cuando** abro la carta, **entonces** esa categoría no aparece. **Y** si no queda ningún plato disponible, veo "Por ahora no hay platos disponibles, consultá al mozo".
- **Borde.** **Dado** que tengo la carta abierta, **cuando** el local saca un plato, **entonces** el plato deja de verse en mi carta en 5 segundos o menos, sin que yo recargue la página.

### H5 · Confirmar la carta al llegar
- **Feliz (ver).** **Dado** que soy el primer puesto que entra al panel en el día, **cuando** entro, **entonces** veo todos los platos con su estado del último servicio.
- **Feliz (confirmar).** **Dado** que estoy en la pantalla de confirmación, **cuando** desmarco los que hoy no hay y toco "Confirmar", **entonces** la carta queda publicada **y** se registra la hora de confirmación (KR 3). **Y** los platos desmarcados no cuentan como agotados para la North Star: el comensal nunca los vio.
- **Borde (recuperar la North Star).** **Dado** que estoy confirmando la carta, **cuando** el panel pregunta "¿Ayer hubo algún 'no hay' sin marcar?" y respondo cuántos, **entonces** se suman como agotados no anticipados del día anterior. Si respondo "ninguno", no se suma nada. **Y** si la salteo, se registra como salteada: ese día queda "sin dato" para medir si el equipo marca a tiempo.
- **Borde.** **Dado** que es el primer día del local, **cuando** entro a confirmar, **entonces** todos los platos aparecen como disponibles.
- **Borde.** **Dado** que nadie confirmó la carta todavía, **cuando** un comensal escanea el QR, **entonces** ve la carta con el estado del último servicio **y** ese día cuenta como "no confirmado a tiempo" para el KR 3.
- **Borde (qué es un día).** **Dado** que el local cierra a las 2 de la mañana, **cuando** alguien escanea a la 1:30, **entonces** cuenta para el día de servicio que empezó la tarde anterior (el día de servicio termina a las 6 de la mañana). **Y** un día sin escaneos no cuenta para el KR 3, ni a favor ni en contra.

### H6 · Sacar un plato
- **Feliz.** **Dado** que un plato está disponible, **cuando** lo toco en el panel, **entonces** queda como agotado **y** deja de verse en la carta del comensal en 5 segundos o menos.
- **Borde (error).** **Dado** que el panel no tiene conexión, **cuando** saco un plato, **entonces** veo "No se guardó: sin conexión" **y** el panel reintenta solo. Mientras no se guarde, el plato sigue en la carta.
- **Borde.** **Dado** que un plato está agotado, **cuando** lo vuelvo a tocar, **entonces** vuelve a la carta en 5 segundos o menos.

### H7 · Motivo al sacar un plato
- **Feliz.** **Dado** que saco un plato, **cuando** el panel pregunta "¿Alguien ya lo había pedido?" y respondo con un toque, **entonces** "No" lo registra como agotado anticipado **y** "Sí", como no anticipado. Los dos cuentan para la North Star.
- **Borde.** **Dado** que saco un plato en pleno servicio, **cuando** cierro la pregunta sin responder, **entonces** el plato se saca igual **y** el motivo queda "sin dato", sin contar para la North Star. Medir nunca frena la acción principal (pilar 1).
- **Borde (toque por error).** **Dado** que saqué un plato, **cuando** lo vuelvo a activar dentro del minuto, **entonces** no cuenta como agotado para la North Star.

**Para el blueprint:** 4 errores (H1, H2, H4, H6), 3 vacíos (H1 y los dos de la H4) y 1 carga (H4).

### H8 · Resumen del dueño
- **Feliz.** **Dado** que terminó la semana (de lunes a domingo), **cuando** llega el lunes, **entonces** recibo un mail con un botón "Ver mi resumen" y veo en el panel "Esta semana tu carta avisó a tiempo N de M agotados: quien la abrió después ya no los vio" **y** el porcentaje de la semana anterior para comparar.
- **Feliz (referido).** **Dado** que mi resumen tiene al menos un agotado anticipado, **cuando** toco "Invitar a otro local", **entonces** obtengo un link para compartir que abre un WhatsApp a Juan con el mensaje "Me recomendó <mi local>". **Y** si Juan instala ese local, al crear su cuenta carga quién lo recomendó (`referido_por`) **y** yo sumo un mes gratis, que Juan descuenta en el cobro. En el MVP no hay alta ni cobro por cuenta propia (Fase 3).
- **Borde (vacío).** **Dado** que en la semana no se marcó ningún agotado, **cuando** llega el lunes, **entonces** veo "Esta semana no se marcaron agotados" con un recordatorio de cómo marcarlos, **y** no aparece la invitación: sin valor no se pide la recomendación.
- **Borde.** **Dado** que más de 1 de cada 5 agotados quedó "sin dato", **cuando** veo el resumen, **entonces** aparece "El número puede estar incompleto: hubo agotados sin respuesta".
- **Borde.** **Dado** que el local empezó a usar Resto QR a mitad de semana, **cuando** llega su primer resumen, **entonces** dice "Semana parcial: desde el jueves".
- **Borde.** **Dado** que soy el dueño, **cuando** miro el resumen, **entonces** veo solo los totales del local, sin quién ni qué puesto marcó cada agotado ([R6](06-requisitos-no-funcionales.md)).

## Decisión

- **14 dic 2026 (revisión de la PE7):** el mail del resumen lleva el botón "Ver mi resumen"; abrirlo (o verlo en el panel) registra `resumen_visto`.

- **14 dic 2026 (revisión del M7):** en la H5, saltear la pregunta del día siguiente se registra como "salteada" (no como "ninguno").

- **14 dic 2026 (revisión del M7):** el texto del resumen pasa a "avisó a tiempo N de M agotados", que es lo que se mide.

- **14 dic 2026 (revisión del M7):** el referido se ajusta al MVP: el link avisa a Juan por WhatsApp, Juan instala el local y carga `referido_por`, y el mes gratis se descuenta en el cobro manual. Antes decía que el otro local "crea su cuenta", que es el alta por cuenta propia de la Fase 3.

- **14 dic 2026 (M7):** Juan aprueba los 6 escenarios de la H8: mail de los lunes más el panel, invitación solo si hubo al menos un anticipado, aviso de dato incompleto, semana parcial y solo totales.

- **11 dic 2026 (revisión de la entrega):** H1 suma editar el precio y la foto opcional; H3 pasa a un único QR (borde: reimprimir); la carga de la H4 tiene umbral (1 segundo); la H5 se parte en ver y confirmar, y lo desmarcado al confirmar no cuenta para la North Star.

- **11 dic 2026 (revisión del gate):** se suman el vacío de la H1 y la validación de los tres campos, la sesión abierta de la H2, la carta que se actualiza sola en la H4, la recuperación del "no hay" sin marcar, el primer día y el día de servicio (hasta las 6) en la H5, y el toque por error en la H7. La H7 pregunta "¿Alguien ya lo había pedido?".

- **11 dic 2026:** Juan aprueba los criterios. Incluye la regla de la H5: si nadie confirmó la carta, el comensal ve el estado del último servicio (no una carta vacía, que rompería el servicio) y ese día cuenta como no confirmado para el KR 3.

## Evidencia

- [Pilares](../M4-Estrategia/02-pilares.md) (pilar 1: hecho para cambiar en pleno turno; pilar 2: lo que ves es lo que hay).
- [North Star](../M4-Estrategia/04-north-star.md): el motivo al desactivar es su medición.
- Prototipo de la PE3: el agotado se oculta (corrige la pantalla C3).

## Preguntas abiertas

- **Devolución de la PE6 (94%):** uniformar todos los escenarios con la misma estructura visual y la misma capitalización (Dado que / Cuando / Entonces). Para la entrega final.

- Resueltas en los [requisitos no funcionales](06-requisitos-no-funcionales.md) (R2 y R4).
- Dos puestos tocan el mismo plato y uno estaba sin conexión: ¿cuál gana? Pasa a [preguntas abiertas](08-preguntas-abiertas.md).
