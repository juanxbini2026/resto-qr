---
concepto: alcance
modulo: M6
estado: ok
resumen: "MVP: 8 funcionalidades en 4 bloques (preparar el local, la carta del comensal, el pase del equipo y el resumen del dueño)"
actualizado: 2026-12-14
---

# Alcance

> **Qué es:** Qué entra (los Must).
> **Módulo:** M6 · Definición · ¿Qué se construye exactamente?
> **Viene de:** [PRD: contexto](01-prd-contexto.md)
> **Alimenta:** [User stories](04-user-stories.md) · [Criterios Gherkin](05-criterios-gherkin.md)

## Desarrollo

**Entra el MVP de la Fase 1:** las 8 funcionalidades que hacen falta para que la carta diga la verdad en el piloto, para medir el OKR del primer trimestre y para probar el loop de referidos.

| Bloque | Funcionalidad | Usuario | Para qué |
|---|---|---|---|
| **Preparar el local** (una vez) | Cargar y editar platos y precios (foto opcional) | Dueño | Sin carta no hay nada que mostrar |
| | Usuarios por puesto | Dueño | Cada puesto que sabe qué hay tiene su acceso (KR 1) |
| | QR del local para imprimir (uno solo para todas las mesas) | Dueño | El comensal llega a la carta desde la mesa o el mostrador |
| **La carta del comensal** | Carta QR solo con lo disponible | Comensal | Ve solo lo que hay hoy (pilar 2) |
| **El pase del equipo** (cada día) | Confirmar la carta al llegar | Quien abre el servicio | El servicio arranca sin platos que no hay (KR 3) |
| | Activar o desactivar un plato | Quien sabe qué hay | El agotado desaparece de la carta en un toque |
| | Motivo al desactivar | Quien sabe qué hay | Registra si el agotado fue anticipado: mide la North Star desde el primer día |
| **El valor para el dueño** (cada semana) | Resumen del dueño | Dueño | Ve cuántos agotados avisó a tiempo su carta y puede invitar a otro local ([loop](../M7-Metricas/05-loops-adquisicion.md), KR 2) |

**Plataforma:** la carta del comensal es una página web (sin instalar nada). El panel del equipo es una app instalada en el celular o en la computadora del local.

## Decisión

- **12 dic 2026 (M7):** Juan suma el resumen del dueño al MVP, en un cuarto bloque, para que el loop de referidos funcione en el piloto.
- **9 dic 2026:** aprobado por Juan.

## Evidencia

- [Must](../M5-Priorizacion/03-must.md) y [Roadmap](../M5-Priorizacion/04-roadmap.md) de la PE5.

## Preguntas abiertas
