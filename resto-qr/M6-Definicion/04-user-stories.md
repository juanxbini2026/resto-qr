---
concepto: stories
modulo: M6
estado: ok
resumen: "8 historias, una por funcionalidad del MVP: 4 del dueño (preparar el local y el resumen), 1 del comensal (la carta) y 3 del equipo (el pase)"
actualizado: 2026-12-14
---

# User stories

> **Qué es:** Como [rol], quiero [acción], para [beneficio]. INVEST.
> **Módulo:** M6 · Definición · ¿Qué se construye exactamente?
> **Viene de:** [Alcance](02-alcance.md) · [Fuera de alcance](03-fuera-de-alcance.md)
> **Alimenta:** [Requisitos no funcionales](06-requisitos-no-funcionales.md) · [Blueprint](07-blueprint.md)

## Desarrollo

Una historia por cada funcionalidad del MVP, en el orden del flujo y con los bloques del [alcance](02-alcance.md).

| # | Bloque | Historia | Se ata a |
|---|---|---|---|
| H1 | Preparar el local | **Como** dueño del local, **quiero** cargar y editar mis platos con su precio y su categoría, **para** que la carta digital muestre lo que de verdad vendo y al precio de hoy. | Sin carta no hay producto |
| H2 | Preparar el local | **Como** dueño, **quiero** darle un acceso propio a cada puesto que sabe qué hay (cocina, barra, mostrador o salón), **para** que cada uno marque lo suyo sin usar mi cuenta. | KR 1 |
| H3 | Preparar el local | **Como** dueño, **quiero** imprimir el QR del local, **para** ponerlo en las mesas y en el mostrador y que el comensal llegue a la carta sin pedírsela al mozo. | Entrada a la carta |
| H4 | La carta del comensal | **Como** comensal sentado a la mesa, **quiero** ver en el celular solo los platos que hay hoy, **para** elegir rápido sin que me rechacen el pedido. | JTBD · pilar 2 |
| H5 | El pase del equipo | **Como** quien abre el servicio (el primer puesto que entra al panel en el día), **quiero** confirmar la carta del día en una sola pantalla, **para** que el primer comensal no vea platos que hoy no hay. | KR 3 · input 2 |
| H6 | El pase del equipo | **Como** cocinero, **quiero** sacar un plato de la carta en un toque cuando se agota, **para** que el próximo comensal no lo pida. | Pilar 1 |
| H7 | El pase del equipo | **Como** cocinero que saca un plato, **quiero** responder con un toque si alguien ya lo había pedido, **para** que el local sepa cada semana cuántos agotados avisó a tiempo la carta. | North Star |
| H8 | El valor para el dueño | **Como** dueño del local, **quiero** ver cada semana cuántos agotados avisó a tiempo mi carta, **para** saber si Resto QR me sirve y poder recomendárselo a otro local. | North Star · KR 2 · [loop de referidos](../M7-Metricas/05-loops-adquisicion.md) |

**INVEST:**
- **Valiosa:** cada "para" se ata a una decisión anterior (columna "Se ata a").
- **Independiente:** no del todo, y se dice explícitamente. La H7 vive dentro del flujo de la H6; la H4 necesita la H1 y la H3; la H5 a la H7 necesitan la H2. Son las [dependencias del M5](../M5-Priorizacion/06-dependencias.md). No se fusionan, porque cada una se prueba por separado.
- **Negociable:** dicen qué y para qué, no cómo (no hay pantallas ni tecnología).
- **Estimable y Small:** las 8 suman las 6 semanas del MVP ([estimación](../M5-Priorizacion/07-estimacion.md)); ninguna pasa de un sprint de 2 semanas (la H8, la más grande, lleva 1,5).
- **Testeable:** los criterios están en [Criterios Gherkin](05-criterios-gherkin.md).

## Decisión

- **14 dic 2026 (revisión del M7):** la H7 y la H8 dicen "agotados avisados a tiempo" en vez de "'no hay' evitados": un anticipado no prueba que se evitó un rechazo.

- **14 dic 2026 (M7):** Juan aprueba la H8 (resumen del dueño), que entra al MVP porque dispara el loop de referidos. El reporte armado a mano que mencionaba la H7 ya no hace falta: el resumen se construye en el MVP. La H8 depende de la H7 (sin motivo no hay número).

- **11 dic 2026 (revisión de la entrega):** la H1 cubre alta y edición (como en la priorización), con la foto opcional. La H2 suma el puesto "Salón" para el mozo. La H3 pasa a un único QR por local: ningún indicador usa el conteo por mesa, y la idea original fue siempre un solo QR.

- **11 dic 2026 (revisión del gate):** la H5 la hace el primer puesto que entra al panel en el día (no hace falta un rol de encargado). La H7 cambia su pregunta a "¿Alguien ya lo había pedido?" y su "para" se cumple en el MVP: en el piloto, el dueño recibe el número cada semana en un reporte armado a mano, hasta el resumen de la Fase 2.

- **11 dic 2026:** Juan aprueba las 7 historias tal como se propusieron. Se mantienen separadas aunque tengan dependencias, que quedan anotadas.

## Evidencia

- [Alcance](02-alcance.md) (8 funcionalidades en 4 bloques) y [Piezas candidatas](../M5-Priorizacion/01-piezas.md).
- Roles del [contexto del PRD](01-prd-contexto.md).

## Preguntas abiertas

- ¿El cocinero de la H6 y la H7 es siempre la cocina, o en un café es quien atiende el mostrador? El rol es "quien sabe qué hay"; "cocinero" se usa como ejemplo concreto.
