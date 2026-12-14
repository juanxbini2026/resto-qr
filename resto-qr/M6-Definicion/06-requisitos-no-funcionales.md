---
concepto: nfr
modulo: M6
estado: ok
resumen: "7 requisitos medibles: carta en ≤ 3 s, cambio en ≤ 5 s, sacar un plato en ≤ 2 toques, reintento cada 10 s, baja de acceso en ≤ 1 min, sin datos del comensal, WCAG 2.1 AA"
actualizado: 2026-12-11
---

# Requisitos no funcionales

> **Qué es:** Rendimiento, seguridad, privacidad y límites, medibles.
> **Módulo:** M6 · Definición · ¿Qué se construye exactamente?
> **Viene de:** [User stories](04-user-stories.md) · [Criterios Gherkin](05-criterios-gherkin.md)
> **Alimenta:** [Preguntas abiertas](08-preguntas-abiertas.md)

## Desarrollo

| # | Tipo | Requisito medible | Por qué | Se ata a |
|---|---|---|---|---|
| R1 | Rendimiento | La carta del comensal abre en **3 segundos o menos** con 4G, en el 95% de los escaneos (en el piloto se mide sobre todas las aperturas desde el QR; el 4G se prueba antes del lanzamiento) | Si tarda, el comensal le pide la carta al mozo y el QR pierde | H4 · riesgo "que el comensal no escanee" |
| R2 | Tiempo real | Un cambio de disponibilidad (sacar o reactivar un plato) se ve en la carta en **5 segundos o menos**, en el 95% de los casos | Es la promesa del producto: lo que ves es lo que hay | H6 · pilar 2 |
| R3 | Uso en pleno servicio | Sacar un plato lleva **2 toques como máximo** desde la pantalla principal del panel, contando la pregunta del motivo | El cocinero no deja lo que está haciendo | H6, H7 · pilar 1 |
| R4 | Trabajo sin conexión | Sin conexión, el panel guarda el cambio, **reintenta cada 10 segundos** y avisa "revisá la conexión" si pasa **1 minuto** sin guardar | En las cocinas la señal es mala | Borde de la H6 |
| R5 | Seguridad | Cada puesto entra con su acceso propio; uno dado de baja **deja de funcionar en 1 minuto o menos**, aunque tenga la sesión abierta | El dueño controla quién toca la carta | H2 |
| R6 | Privacidad | El comensal **no se registra** y no se le pide ni se guarda ningún dato personal. Del equipo se guarda qué **puesto** marcó, no la persona; el dueño ve solo totales | El comensal no paga con sus datos y el equipo marca con sinceridad | H4, H7 · [boundaries](../M4-Estrategia/03-boundaries.md) |
| R7 | Accesibilidad | La carta cumple **WCAG 2.1 nivel AA**: contraste de 4,5:1 o más y texto ampliable al 200% sin que se rompa la página | El supuesto más riesgoso son los mayores de 50 | H4 · [supuesto del M3](../M3-Validacion/03-supuesto-riesgoso.md) |

**Fuera a propósito:** la disponibilidad del servicio ("99,5% del tiempo en horario de servicio"). Es real, pero no se puede medir con honestidad en un piloto de 2 a 4 locales sin monitoreo.

## Decisión

- **14 dic 2026 (M7):** cómo se verifica el R1: en el piloto, percentil 95 de todas las aperturas desde el QR, sin separar por red; la condición "con 4G" se prueba antes del lanzamiento simulando una conexión lenta.

- **11 dic 2026 (revisión del gate):** el R5 se parte en seguridad (R5) y privacidad (R6); accesibilidad pasa a R7. El R2 rige también para reactivar.

- **11 dic 2026:** Juan aprueba los 6 requisitos. La disponibilidad queda como pregunta abierta para la Fase 2.

## Evidencia

- [Criterios Gherkin](05-criterios-gherkin.md): R2, R3 y R4 bajan a números los bordes de la H6 y la H7.
- [Riesgos de entrada](../M1-Actores/04-riesgos.md) y [supuesto más riesgoso](../M3-Validacion/03-supuesto-riesgoso.md).

## Preguntas abiertas

- **Devolución de la PE6 (94%):** el método de medición de R1 y R2 quedó resuelto el 12 dic 2026 en [Eventos](../M7-Metricas/03-eventos.md).

- Disponibilidad del servicio: definir el umbral y cómo se monitorea antes de la Fase 2.
