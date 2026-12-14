---
concepto: dependencias
modulo: M5
estado: ok
resumen: Usuarios, platos y QR del local bloquean al MVP; el motivo bloquea al resumen; el resumen bloquea al panel de sucursales; el test bloquea la Fase 2
actualizado: 2026-12-07
---

# Dependencias

> **Qué es:** De código, datos, terceros y cliente: qué bloquea qué.
> **Módulo:** M5 · Priorización · ¿Qué va primero?
> **Viene de:** [Roadmap](04-roadmap.md)
> **Alimenta:** [PRD: contexto](../M6-Definicion/01-prd-contexto.md)

## Desarrollo

| Funcionalidad | Bloquea a |
|---|---|
| 8 · Usuarios por puesto | 2, 4, 5, 6 y 7 (sin usuarios nadie marca) |
| 3 · Cargar platos | 1 y 2 (sin platos no hay carta) |
| 10 · QR del local | 1 (sin QR el comensal no llega a la carta) |
| 5 · Motivo al desactivar | 9 (sin motivo, el resumen no tiene número que mostrar) |
| 9 · Resumen del dueño | 12 (el panel de sucursales agrega los resúmenes) |

**Dependencia del cliente o de usuarios:** el test de usabilidad (comensales y encargados) es la condición para pasar a la Fase 2.

## Decisión

- **14 dic 2026:** se suma que el motivo (5) bloquea al resumen (9), que entró al MVP. La "hoja de QR de mesa" pasa a llamarse "QR del local", como en el M6.

## Evidencia

- PE5.

## Preguntas abiertas

- Dibujarlas: hoy están en texto; la devolución de la PE5 pide un elemento gráfico (flechas entre funcionalidades y fases). Sirve también para el blueprint de la PE6.
