---
concepto: backlog
modulo: M5
estado: ok
resumen: "12 funcionalidades con puesto RICE y prioridad final separados; las 8 del MVP cumplen la Definition of Ready"
actualizado: 2026-12-14
---

# Backlog refinado

> **Qué es:** Historias que cumplen la Definition of Ready, divididas y ordenadas.
> **Módulo:** M5 · Priorización · ¿Qué va primero?
> **Viene de:** [Roadmap](04-roadmap.md)
> **Alimenta:** [PRD: contexto](../M6-Definicion/01-prd-contexto.md)

## Desarrollo

Dos columnas, como pidió la devolución de la PE5: el **puesto por RICE** ordena por valor ([RICE](02-moscow.md)); la **prioridad final** ordena por construcción y respeta las [dependencias](06-dependencias.md). Cada vez que no coinciden, se dice por qué.

| Prioridad final | # | Funcionalidad | Puesto RICE (score) | Fase | Por qué este lugar |
|---|---|---|---|---|---|
| 1 | 8 | Usuarios por puesto | 7.º (83,2) | MVP | **Habilitante**: sin usuarios nadie marca |
| 2 | 3 | Cargar platos y precios | 8.º (24) | MVP | **Habilitante**: sin platos no hay carta |
| 3 | 10 | QR del local | 9.º (16) | MVP | **Habilitante**: sin QR el comensal no llega |
| 4 | 2 | Activar o desactivar | 1.º (336) | MVP | Orden RICE |
| 5 | 1 | Carta QR solo con lo disponible | 2.º (312) | MVP | Orden RICE |
| 6 | 6 | Confirmar la carta al llegar | 4.º (208) | MVP | Orden RICE |
| 7 | 5 | Motivo al desactivar | 5.º (89,6) | MVP | Orden RICE: mide la North Star |
| 8 | 9 | Resumen del dueño | 10.º (5,3) | MVP | **Excepción por crecimiento** (límite declarado de RICE): dispara el referido ([loop](../M7-Metricas/05-loops-adquisicion.md)) |
| 9 | 4 | "Quedan pocos" | 3.º (224) | Fase 2 | **Excepción**: ningún KR la mide y depende del test de usabilidad |
| 10 | 7 | Vista de faltantes | 6.º (89,6) | Fase 2 | Orden RICE |
| 11 | 12 | Panel de sucursales | 11.º (3,25) | Fase 3 | Visión, no score |
| 12 | 11 | Alta y cobro por su cuenta | 12.º (2,17) | Fase 3 | Visión, no score |

**Reglas:**
- **Habilitantes:** lo que bloquea al resto va primero aunque su score sea bajo. RICE ordena por valor, pero no ve las dependencias.
- **Excepciones de fase:** el alcance del MVP lo decide la [regla del must](03-must.md) (habilitantes, lo que mide el OKR y lo que prueba el loop), no solo el score.

### Definition of Ready (las 8 historias del MVP)

| Criterio | Cumple | Dónde |
|---|---|---|
| Formato de historia | ✅ | [User stories](../M6-Definicion/04-user-stories.md) H1 a H8 |
| Criterios claros | ✅ | 32 escenarios en [Criterios Gherkin](../M6-Definicion/05-criterios-gherkin.md) |
| Dependencias resueltas o anotadas | ✅ | [Dependencias](06-dependencias.md) |
| Estimada | ✅ | [Estimación](07-estimacion.md) de Juan en semanas (PE5), más el resumen reestimado en 1,5 semanas |
| Medición definida | ✅ | Un evento por paso en [Eventos](../M7-Metricas/03-eventos.md) |
| Entra en un sprint | ✅ | Sprints de 2 semanas: la más grande es la H8, con 1,5 |

## Decisión

- **14 dic 2026:** Juan aprueba el backlog refinado: dos columnas (puesto RICE y prioridad final), alineado con el M6 ("quedan pocos" en la Fase 2, un solo QR por local) y con el resumen del dueño en el MVP. Las 8 historias del MVP cumplen la Definition of Ready con la estimación de la PE5.
- **6 dic 2026:** backlog priorizado (PE5).

## Evidencia

- PE5.

## Preguntas abiertas

- La devolución de la PE5 (dos columnas) queda resuelta; se muestra así en la entrega final.
