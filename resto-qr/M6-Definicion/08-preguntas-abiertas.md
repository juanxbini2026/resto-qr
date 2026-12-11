---
concepto: abiertas
modulo: M6
estado: ok
resumen: "Pregunta de oro resuelta: el primer comensal es el primer escaneo del día. Quedan 7 preguntas, con supuestos y riesgos; ninguna bloquea construir el MVP"
actualizado: 2026-12-11
---

# Preguntas abiertas

> **Qué es:** Quién responde y si bloquean. Incluye la pregunta de oro: ¿falta algún dato?
> **Módulo:** M6 · Definición · ¿Qué se construye exactamente?
> **Viene de:** [Requisitos no funcionales](06-requisitos-no-funcionales.md) · [Blueprint](07-blueprint.md)
> **Alimenta:** [AARRR](../M7-Metricas/01-aarrr.md)

## Desarrollo

**Pregunta de oro: ¿hay algún punto donde el sistema necesite un dato que no tenemos?**
Sí, uno: el KR 3 pide la carta confirmada "antes del primer comensal", y Resto QR no ve la puerta ni los pedidos. **Resuelto:** el primer comensal es el **primer escaneo del QR del día**, un dato que el producto ya registra (H4). Así lo definía el [input 2](../M4-Estrategia/05-inputs.md); ahora se dice también en el KR.

**Supuestos (bloque de validación del PRD):**
- Los locales del piloto tienen señal en el salón para que el comensal abra la carta (R1).
- Quien sabe qué hay tiene un celular o la computadora del local a mano durante el servicio.
- El comensal sigue pidiendo a través del mozo: el QR solo informa.
- El equipo responde la pregunta del motivo con sinceridad (por eso el registro guarda el puesto y no la persona).

**Riesgos:**
- **Riesgo aceptado:** el test de usabilidad con mayores de 50 no se hizo. Si la carta no se entiende, la adopción del comensal cae (lo mide el R7 de accesibilidad y el test antes de la Fase 2).
- Si nadie marca (riesgo operativo del M1), la carta vuelve a mentir: lo vigilan el KR 1 y el KR 3.
- **KR 2:** ninguna historia lo cubre porque en el piloto el cobro es manual; se mide con los cobros registrados a mano.

**Preguntas que quedan:**

| # | Pregunta | Quién responde | ¿Bloquea? |
|---|---|---|---|
| 1 | ¿Cómo se registran los tiempos de carga (R1) y de propagación (R2) en el piloto? | Juan (desarrollo), en el M7 (eventos) | No bloquea construir; sí medir |
| 2 | ¿Qué disponibilidad del servicio se promete y cómo se monitorea? | Juan (desarrollo) | No: Fase 2 |
| 3 | ¿Los mayores de 50 escanean y entienden la carta? (test de usabilidad con 5 comensales y 3 encargados) | Juan, con usuarios | No el MVP; sí la Fase 2 |
| 4 | Si muchos motivos quedan "sin dato" (H7), ¿desde qué porcentaje la North Star deja de ser confiable? | Juan, con los datos de las primeras 2 semanas | No |
| 5 | Si dos puestos tocan el mismo plato y uno estaba sin conexión con el cambio en cola, ¿cuál gana? | Juan (desarrollo) | No: se define al construir la H6 |
| 6 | En un café sin cocina, ¿quién marca los agotados: el mostrador o el encargado? | Los locales del piloto | No |
| 7 | El JTBD del comensal menciona el precio, que quedó fuera de la North Star: ¿se saca? | Juan, para la entrega final | No |

## Decisión

- **11 dic 2026:** Juan elige medir el primer comensal como el primer escaneo del QR del día. Se descartaron una hora de apertura cargada por el dueño (se carga mal o no se actualiza) y no medir el KR 3 en el MVP (deja la H5 sin medición).

## Evidencia

- [Blueprint](07-blueprint.md) (flujo A: el escaneo es la entrada) y [criterios de la H5](05-criterios-gherkin.md).

## Preguntas abiertas

- Ver la tabla de arriba.
