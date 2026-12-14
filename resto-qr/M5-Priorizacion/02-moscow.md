---
concepto: moscow
modulo: M5
estado: ok
resumen: RICE con el alcance en días de servicio de un piloto de 4 locales (104) y el impacto atado a la North Star
actualizado: 2026-12-07
---

# MoSCoW / RICE

> **Qué es:** Must, Should, Could, Won't. Cada pieza cuelga de un KR o no entra.
> **Módulo:** M5 · Priorización · ¿Qué va primero?
> **Viene de:** [Piezas candidatas](01-piezas.md)
> **Alimenta:** [Must (≤ 60 %)](03-must.md)

## Desarrollo

**Framework: RICE.** Score = (alcance × impacto × confianza) ÷ esfuerzo.

- **Alcance:** días de servicio por mes en que **se usa la funcionalidad**, en un piloto de 4 locales × 26 días = 104. Medirlo en personas hacía que lo del comensal aplastara a la rutina del equipo.
- **Impacto** (atado a la North Star): 3 = sin esto no existe la promesa · 2 = la empuja directo · 1 = ayuda o habilita · 0,5 = casi no la toca.
- **Confianza:** 100% = lo dicen las encuestas · 80% = decisión razonada, sin probar · 50% = idea sin evidencia.
- **Esfuerzo:** semanas de Juan hasta que un encargado lo usa sin ayuda.

| # | Funcionalidad | R | I | C | E | Score |
|---|---|---|---|---|---|---|
| 2 | Activar o desactivar | 56 | 3 | 100% | 0,5 | **336** |
| 1 | Carta QR solo con lo disponible | 104 | 3 | 100% | 1 | **312** |
| 4 | "Quedan pocos" | 56 | 2 | 50% | 0,25 | **224** |
| 6 | Confirmar la carta al llegar | 104 | 2 | 50% | 0,5 | **208** |
| 5 | Motivo al desactivar | 56 | 0,5 | 80% | 0,25 | **89,6** |
| 7 | Vista de faltantes | 56 | 2 | 80% | 1 | **89,6** |
| 8 | Usuarios por puesto | 104 | 1 | 80% | 1 | **83,2** |
| 3 | Cargar platos y precios | 30 | 1 | 80% | 1 | **24** |
| 10 | QR del local | 4 | 1 | 100% | 0,25 | **16** |
| 9 | Resumen del dueño | 16 | 1 | 50% | 1,5 | **5,3** |
| 12 | Panel de sucursales | 26 | 0,5 | 50% | 2 | **3,25** |
| 11 | Alta y cobro por su cuenta | 26 | 0,5 | 50% | 3 | **2,17** |

**Límite declarado:** como el alcance se mide en el piloto, RICE no valora el crecimiento. Las funcionalidades 11 y 12 van a la Fase 3 por la visión, no por el score.

## Decisión

- **14 dic 2026 (M7):** se recalcula el RICE del resumen del dueño con su función nueva (disparar el loop y mostrar el valor antes del pago): impacto de 0,5 a 1, confianza de 80% a 50% (el loop no está probado) y esfuerzo de 1 a 1,5. El score baja de 6,4 a 5,3 y sigue 10.º; entra al MVP por el límite declarado de RICE, no por el score.

- **6 dic 2026:** RICE con la unidad de alcance en días de servicio. Revisión 1: el alcance cuenta los días en que se usa la funcionalidad (no los de lo que habilita).

## Evidencia

- 56 días con cambios = 54% de 104 (encuesta a locales). 30 días de cambios de carta (1 a 5 veces por semana). Los alcances de 11 y 12 son supuestos.

## Preguntas abiertas

- **Convención de la confianza (devolución PE5):** usar una sola forma en toda la tabla. Propuesta: porcentaje (100% · 80% · 50%) y, si hace falta el número para la cuenta, aclararlo una vez en la escala (100% = 1).
- **Después del piloto:** recalcular RICE con lo observado (alcance real, confianza con evidencia) y ver si las habilitantes siguen en el mismo orden.
- **"Quedan pocos" (confianza 50%):** fijar antes del test de usabilidad qué resultado la adelanta, la mantiene o la replantea.
