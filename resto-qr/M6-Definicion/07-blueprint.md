---
concepto: blueprint
modulo: M6
estado: ok
resumen: "3 flujos: el comensal mira la carta, el pase del equipo y preparar el local; 4 errores, 2 vacíos y 1 carga"
actualizado: 2026-12-11
---

# Blueprint

> **Qué es:** El flujo con sus estados de carga, vacío y error.
> **Módulo:** M6 · Definición · ¿Qué se construye exactamente?
> **Viene de:** [User stories](04-user-stories.md) · [Criterios Gherkin](05-criterios-gherkin.md)
> **Alimenta:** [Preguntas abiertas](08-preguntas-abiertas.md)

## Desarrollo

Tres flujos, un diagrama por flujo, en un mismo tablero de FigJam. Cada caso borde de los [criterios Gherkin](05-criterios-gherkin.md) aparece como un camino.

### Flujo A · El comensal mira la carta (H4)
1. Entrada: se sienta y escanea el QR de la mesa.
2. **CARGA:** estructura de la carta cargando (R1: 3 segundos o menos).
3. ¿Cargó? No → **ERROR:** "No pudimos cargar la carta" + Reintentar → vuelve a la carga.
4. ¿Hay platos disponibles? No → **VACÍO:** "Por ahora no hay platos disponibles, consultá al mozo".
5. Ve solo los platos disponibles, por categoría; las categorías sin platos no aparecen.
6. Si un plato se agota mientras mira, desaparece de la carta (R2: 5 segundos o menos).
7. **ÉXITO:** le pide al mozo algo que hay.

### Flujo B · El pase del equipo (H2, H5, H6, H7)
1. Entrada: abre la app de su puesto.
2. ¿El acceso está activo? No → **ERROR:** "Este acceso ya no está activo, pedile uno nuevo al encargado".
3. ¿La carta ya se confirmó hoy? No → ve los platos con el estado del último servicio → desmarca lo que no hay → Confirmar → **ÉXITO:** carta publicada y hora registrada (KR 3).
4. Panel de disponibilidad → toca el plato que se agotó.
5. Pregunta del motivo → ¿Eligió? Sí → se registra el motivo · No → "sin dato", sigue igual (R3: 2 toques como máximo).
6. ¿Hay conexión? No → **ERROR:** "No se guardó: sin conexión", reintenta cada 10 segundos; si pasa 1 minuto, avisa "revisá la conexión" (R4).
7. **ÉXITO:** el plato sale de la carta → vuelve al panel.

### Flujo C · Preparar el local (H1, H2, H3; una sola vez)
1. Entrada: el dueño entra al panel.
2. **VACÍO:** "Todavía no cargaste platos" + "Cargar el primero".
3. Carga un plato → ¿Tiene nombre, precio y categoría? No → **ERROR:** se marca el campo que falta → vuelve a cargar.
4. Crea un acceso por puesto → carga las mesas → descarga la hoja de QR.
5. **ÉXITO:** los QR quedan en las mesas.

**Contra la consigna** (2 errores y 1 carga o vacío como mínimo): 4 errores, 2 vacíos y 1 carga. Las 7 historias tienen su camino en algún flujo.

## Decisión

- **11 dic 2026:** Juan aprueba los 3 flujos (A, B y C). Con A y B alcanzaba para la consigna; el C se suma para que la H1 y la H3 también estén dibujadas.

## Evidencia

- Tablero de FigJam con los 3 diagramas: https://www.figma.com/board/FIxtLOk5ENjWq9DvN8RtmK
- Capturas para el PDF: `entregas/pe6/img/blueprint-a.svg`, `-b.svg` y `-c.svg` (carpeta del curso, fuera de este repo).

## Preguntas abiertas
