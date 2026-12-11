---
concepto: gherkin
modulo: M6
estado: ok
resumen: "16 escenarios para las 7 historias: camino feliz y casos borde (4 errores, 2 vacíos, 1 carga). Sin confirmar, el comensal ve el último estado"
actualizado: 2026-12-11
---

# Criterios Gherkin

> **Qué es:** Dado / Cuando / Entonces, con casos borde.
> **Módulo:** M6 · Definición · ¿Qué se construye exactamente?
> **Viene de:** [Alcance](02-alcance.md) · [Fuera de alcance](03-fuera-de-alcance.md)
> **Alimenta:** [Requisitos no funcionales](06-requisitos-no-funcionales.md) · [Blueprint](07-blueprint.md)

## Desarrollo

Cada [historia](04-user-stories.md) lleva su camino feliz y al menos un caso borde. Los bordes marcados como error, vacío o carga pasan al [blueprint](07-blueprint.md) como estados del sistema.

### H1 · Cargar platos
- **Feliz.** **Dado** que soy el dueño y entré al panel, **cuando** cargo un plato con nombre, precio y categoría, **entonces** el plato queda en la carta como disponible **y** el comensal lo ve en su categoría.
- **Borde.** **Dado** que estoy cargando un plato, **cuando** lo guardo sin precio, **entonces** no se guarda **y** veo marcado el campo que falta.

### H2 · Usuarios por puesto
- **Feliz.** **Dado** que soy el dueño, **cuando** creo el acceso "Cocina", **entonces** quien entra con ese acceso ve el panel de disponibilidad **y** no puede editar precios ni crear usuarios.
- **Borde (error).** **Dado** que di de baja el acceso de un puesto, **cuando** alguien intenta entrar con él, **entonces** no puede entrar **y** ve "Este acceso ya no está activo, pedile uno nuevo al encargado".

### H3 · Hoja de QR de mesa
- **Feliz.** **Dado** que cargué 12 mesas, **cuando** pido la hoja de QR, **entonces** obtengo una hoja lista para imprimir con un QR por mesa **y** cada QR abre la carta del local.
- **Borde.** **Dado** que ya imprimí los QR, **cuando** agrego la mesa 13, **entonces** puedo imprimir solo ese QR **y** los 12 anteriores siguen funcionando.

### H4 · Carta del comensal
- **Feliz.** **Dado** que estoy en la mesa, **cuando** escaneo el QR, **entonces** veo la carta en el navegador, sin instalar nada, **y** solo aparecen los platos disponibles, agrupados por categoría.
- **Borde (vacío).** **Dado** que una categoría tiene todos sus platos agotados, **cuando** abro la carta, **entonces** esa categoría no aparece. **Y** si no queda ningún plato disponible, veo "Por ahora no hay platos disponibles, consultá al mozo".
- **Borde (error).** **Dado** que no tengo señal o el servidor no responde, **cuando** escaneo el QR, **entonces** veo "No pudimos cargar la carta" **y** un botón "Reintentar".
- **Borde (carga).** **Dado** que la carta tarda en abrir, **cuando** espero, **entonces** veo la estructura de la carta cargando, y no una pantalla en blanco.

### H5 · Confirmar la carta al llegar
- **Feliz.** **Dado** que soy quien abre el servicio, **cuando** entro al panel, **entonces** veo todos los platos con su estado del último servicio, **y** al desmarcar los que hoy no hay y tocar "Confirmar", la carta queda publicada **y** se registra la hora de confirmación (KR 3).
- **Borde.** **Dado** que nadie confirmó la carta todavía, **cuando** un comensal escanea el QR, **entonces** ve la carta con el estado del último servicio **y** ese día cuenta como "no confirmado a tiempo" para el KR 3.

### H6 · Sacar un plato
- **Feliz.** **Dado** que un plato está disponible, **cuando** lo toco en el panel, **entonces** queda como agotado **y** deja de verse en la carta del comensal en 5 segundos o menos.
- **Borde (error).** **Dado** que el panel no tiene conexión, **cuando** saco un plato, **entonces** veo "No se guardó: sin conexión" **y** el panel reintenta solo. Mientras no se guarde, el plato sigue en la carta.
- **Borde.** **Dado** que un plato está agotado, **cuando** lo vuelvo a tocar, **entonces** vuelve a la carta.

### H7 · Motivo al sacar un plato
- **Feliz.** **Dado** que saco un plato, **cuando** el panel pregunta "¿Se agotó, o ya se rechazó un pedido?" y elijo una opción con un toque, **entonces** se registra el motivo **y** ese agotado cuenta para la North Star.
- **Borde.** **Dado** que saco un plato en pleno servicio, **cuando** cierro la pregunta sin elegir, **entonces** el plato se saca igual **y** el motivo queda "sin dato", sin contar para la North Star. Medir nunca frena la acción principal (pilar 1).

**Para el blueprint:** 4 errores (H2, H4, H6 y validación de H1), 2 vacíos (H4) y 1 carga (H4).

## Decisión

- **11 dic 2026:** Juan aprueba los criterios. Incluye la regla de la H5: si nadie confirmó la carta, el comensal ve el estado del último servicio (no una carta vacía, que rompería el servicio) y ese día cuenta como no confirmado para el KR 3.

## Evidencia

- [Pilares](../M4-Estrategia/02-pilares.md) (pilar 1: hecho para cambiar en pleno turno; pilar 2: lo que ves es lo que hay).
- [North Star](../M4-Estrategia/04-north-star.md): el motivo al desactivar es su medición.
- Prototipo de la PE3: el agotado se oculta (corrige la pantalla C3).

## Preguntas abiertas

- Los 5 segundos de la H6 se fijan como requisito no funcional medible.
- Si la H6 trabaja sin conexión, ¿cuánto reintenta antes de avisar que hace falta revisar la red? Se define en los requisitos no funcionales.
