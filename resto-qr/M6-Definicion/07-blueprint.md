---
concepto: blueprint
modulo: M6
estado: ok
resumen: "4 flujos (el comensal, el pase del equipo, preparar el local, el resumen del lunes) con 4 errores, 3 vacíos y 1 carga; dibujados en FigJam"
actualizado: 2026-12-14
---

# Blueprint

> **Qué es:** El flujo con sus estados de carga, vacío y error.
> **Módulo:** M6 · Definición · ¿Qué se construye exactamente?
> **Viene de:** [User stories](04-user-stories.md) · [Criterios Gherkin](05-criterios-gherkin.md)
> **Alimenta:** [Preguntas abiertas](08-preguntas-abiertas.md)

## Desarrollo

Cuatro flujos, un diagrama por flujo, en un mismo tablero de FigJam. Cada caso borde de los [criterios Gherkin](05-criterios-gherkin.md) aparece como un camino.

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
2. ¿El acceso está activo? No → **ERROR:** "Este acceso ya no está activo, pedile uno nuevo al encargado" (también si se da de baja con la sesión abierta).
3. ¿La carta ya se confirmó hoy? No → ve los platos con el estado del último servicio (el primer día, todos disponibles) → desmarca lo que no hay → "¿Ayer hubo algún 'no hay' sin marcar?" → Confirmar → **ÉXITO:** carta publicada y hora registrada (KR 3).
4. Panel de disponibilidad → ¿qué toca?
   - **Un plato disponible** → "¿Alguien ya lo había pedido?" → ¿Respondió? Sí → se registra · No → "sin dato", sigue igual (R3: 2 toques como máximo).
   - **Un plato agotado** → se reactiva (si fue dentro del minuto, no cuenta como agotado).
5. ¿Hay conexión? No → **ERROR:** "No se guardó: sin conexión", reintenta cada 10 segundos; si pasa 1 minuto, avisa "revisá la conexión" (R4).
6. **ÉXITO:** la carta cambia en 5 segundos o menos → vuelve al panel.

### Flujo C · Preparar el local (H1, H2, H3; una sola vez)
1. Entrada: el dueño entra al panel.
2. **VACÍO:** "Todavía no cargaste platos" + "Cargar el primero".
3. Carga un plato (foto opcional) → ¿Tiene nombre, precio y categoría? No → **ERROR:** se marca el campo que falta → vuelve a cargar.
4. Crea un acceso por puesto (cocina, barra, mostrador, salón) → imprime el QR del local, tantas copias como mesas.
5. **ÉXITO:** el QR queda en las mesas y en el mostrador.
6. Si un QR se rompe → lo reimprime: es el mismo y sigue funcionando.

### Flujo D · El resumen del lunes (H8; cada semana)
1. Entrada: termina la semana (domingo a la noche).
2. ¿Se marcó algún agotado? No → **VACÍO:** "Esta semana no se marcaron agotados" + cómo marcarlos, sin invitación → fin.
3. Calcula los anticipados sobre los agotados de la semana y la semana anterior para comparar.
4. ¿Más de 1 de cada 5 quedó "sin dato"? Sí → suma el aviso "El número puede estar incompleto".
5. ¿Es la primera semana del local? Sí → "Semana parcial: desde el <día>".
6. Manda el mail del lunes y deja el resumen en el panel (solo totales).
7. ¿Hubo al menos un anticipado? Sí → muestra "Invitar a otro local" → el dueño comparte el link (abre un WhatsApp a Juan: "Me recomendó <local>") → si Juan instala el local, carga `referido_por` al crear la cuenta y descuenta el mes gratis en el cobro.
8. **ÉXITO:** el dueño vio su número (y, si quiso, invitó a otro local).

**Contra la consigna** (2 errores y 1 carga o vacío como mínimo): 4 errores, 3 vacíos dibujados (carta sin platos, panel sin platos y semana sin agotados; la categoría vacía es una regla dentro del paso 5 del flujo A) y 1 carga. Las 8 historias tienen su camino en algún flujo.

## Decisión

- **14 dic 2026 (M7):** se suma el flujo D (resumen del lunes, H8) y se dibuja en el mismo tablero de FigJam. Juan confirma con una captura que quedó a la derecha del flujo C, sin encimarse.

- **11 dic 2026 (revisión de la entrega):** el flujo C pasa a un único QR por local; se redibuja.

- **11 dic 2026 (revisión del gate):** el flujo B suma la recuperación del "no hay" sin marcar, el primer día y la reactivación; el flujo C suma agregar una mesa. Los diagramas se redibujan en vertical para que se lean en A4.

- **11 dic 2026:** Juan aprueba los 3 flujos (A, B y C). Con A y B alcanzaba para la consigna; el C se suma para que la H1 y la H3 también estén dibujadas.

## Evidencia

- Tablero de FigJam con los 3 diagramas: https://www.figma.com/board/RI14VHO5VFmYya08qpkxxV (versión final, la que va en el PDF; los tableros FIxtLOk5… y KvAZcN3T… quedaron viejos)
- Capturas para el PDF: `entregas/pre-entrega-6/img/` (carpeta del curso, fuera de este repo).

## Preguntas abiertas

- **14 dic 2026:** en el tablero, el rombo "¿El otro local crea su cuenta?" del flujo D tiene que pasar a "¿Juan instala el local recomendado?". El conector de Figma está en el límite del plan; se cambia a mano o cuando se renueve.

