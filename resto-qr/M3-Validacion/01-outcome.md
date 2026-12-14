---
concepto: outcome
modulo: M3
estado: ok
resumen: "Menos pedidos rechazados por falta de disponibilidad. Número: la North Star; línea base en las 2 primeras semanas del piloto; guardias: quedan pocos y R3"
actualizado: 2026-12-14
---

# Outcome

> **Qué es:** El cambio de comportamiento que buscamos, con un número. No es lo que construimos (output).
> **Módulo:** M3 · Validación · ¿Es real? ¿Lo resolvemos?
> **Viene de:** [Alternativas](../M2-Problema/06-alternativas.md) · [Propuesta de valor](../M2-Problema/07-propuesta-valor.md)
> **Alimenta:** [Hipótesis de valor](02-hipotesis.md) · [Supuesto más riesgoso](03-supuesto-riesgoso.md)

## Desarrollo

**Outcome de la PE3 (raíz del árbol de oportunidades):** reducir la tasa de pedidos rechazados por falta de disponibilidad.

- Es un outcome y no un output: describe un cambio (menos "no hay"), no algo que se construye.
- **El número** llegó en la PE4: la [North Star](../M4-Estrategia/04-north-star.md) mide los agotados anticipados.
- **Línea base:** se toma en las primeras 2 semanas del piloto, con el evento `plato_agotado` y la ficha operativa de la North Star ([Eventos](../M7-Metricas/03-eventos.md)). La meta "de X a Y" se fija recién con ese dato, para que sea honesta.
- **Las ramas del árbol** (oportunidades): el comensal (ver qué hay antes de pedir), el mozo (no tener que rechazar) y el dueño (actualizar sin reimprimir). Se eligió la del comensal.

**Guardias** (lo que no se puede romper mientras sube el outcome); viven en otros conceptos y acá se enlazan:
- "Quedan pocos" en menos de 1 de cada 5 platos a la vez ([KPI / guardias](../M4-Estrategia/08-kpi-guardias.md)). Rige desde la Fase 2, cuando exista "quedan pocos".
- Que marcar cueste poco: sacar un plato lleva 2 toques como máximo, contando la pregunta del motivo ([R3](../M6-Definicion/06-requisitos-no-funcionales.md)). Si suma trabajo al equipo, deja de marcar.

## Decisión

- **14 dic 2026:** Juan cierra el outcome. La línea base sale de las 2 primeras semanas del piloto con el método del M7; las guardias son las de KPI / guardias y el R3.
- **19 nov 2026:** outcome de la PE3.
- **7 dic 2026 (migración):** queda en borrador hasta tener el número de partida y las guardias acordadas.

## Evidencia

- PE3 aprobada con 92%.

## Preguntas abiertas

- Valor de la línea base y meta "de X a Y": después de las 2 primeras semanas del piloto.
