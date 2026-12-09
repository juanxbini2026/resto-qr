---
concepto: backlog
modulo: M5
estado: borrador
resumen: Backlog Alta / Media / Baja que corta el ranking de RICE; falta el refinamiento (Definition of Ready)
actualizado: 2026-12-07
---

# Backlog refinado

> **Qué es:** Historias que cumplen la Definition of Ready, divididas y ordenadas.
> **Módulo:** M5 · Priorización · ¿Qué va primero?
> **Viene de:** [Roadmap](04-roadmap.md)
> **Alimenta:** [PRD: contexto](../M6-Definicion/01-prd-contexto.md)

## Desarrollo

**Alta**
1. 2 · Activar o desactivar — 336
2. 1 · Carta QR solo con lo disponible — 312
3. 4 · "Quedan pocos" — 224
4. 6 · Confirmar la carta al llegar — 208
5. 8 · Usuarios por puesto — 83,2 · habilitante
6. 3 · Cargar platos y precios — 24 · habilitante
7. 10 · Hoja de QR de mesa — 16 · habilitante

**Media** (empate en 89,6: gana el de menor esfuerzo)
8. 5 · Motivo al desactivar
9. 7 · Vista de faltantes

**Baja**
10. 9 · Resumen del dueño — 6,4
11. 12 · Panel de sucursales — 3,25
12. 11 · Alta y cobro por su cuenta — 2,17

**Regla de corte:** donde el score da un salto (208 → 90 → 24).
**Regla de las habilitantes:** lo que bloquea al resto sube a Alta aunque su score sea bajo. RICE ordena por valor, pero no ve las dependencias.

## Decisión

- **6 dic 2026:** backlog priorizado.
- **Falta el refinamiento:** dividir en historias que cumplan la Definition of Ready. Se hace con las user stories de la PE6.

## Evidencia

- PE5.

## Preguntas abiertas

- **Score vs. prioridad final (devolución PE5):** mostrar en la tabla del backlog dos columnas, el puesto por RICE y la prioridad final, con la etiqueta "habilitante" en cada excepción al orden numérico.
