---
concepto: kpi
modulo: M4
estado: ok
resumen: "KPIs: agotados que algún comensal vio · agotados marcados en el servicio · locales activos cada semana. Guardias: carga en 3 s, 2 toques, quedan pocos"
actualizado: 2026-12-14
---

# KPI / guardias

> **Qué es:** La salud que no se puede romper mientras avanzamos.
> **Módulo:** M4 · Estrategia · ¿Adónde vamos y cómo medimos?
> **Viene de:** [Inputs](05-inputs.md)
> **Alimenta:** [Piezas candidatas](../M5-Priorizacion/01-piezas.md)

## Desarrollo

**KPIs operativos:** los números que se miran cada semana para entender por qué la [North Star](04-north-star.md) sube o baja. Cada uno sale de una etapa distinta de AARRR y de un actor distinto, y lleva a una acción si falla. No repiten los [KR](07-key-results.md): los KR son metas del trimestre; los KPIs, el control de todas las semanas.

| # | Etapa AARRR · actor | KPI | Fórmula (por semana, sumado entre locales) | Por qué mueve la North Star | Si cae |
|---|---|---|---|---|---|
| 1 | Activación · comensal | **% de agotados que algún comensal vio** | agotados con al menos una apertura de la carta desde el QR después de marcarlos, ese día / agotados marcados | Es la exposición: un agotado que nadie vio no puede ser anticipado | Problema de llegada a la carta: el QR no se ve en la mesa o el mozo no lo ofrece. Se mira por local |
| 2 | Activación · equipo | **% de agotados marcados durante el servicio** | agotados marcados en el servicio / (marcados en el servicio + recuperados al día siguiente con `no_hay_recuperado`). Los días con la pregunta salteada quedan "sin dato" y no entran | Un agotado que se marca tarde no avisó a nadie: es la palanca directa del numerador | Problema de rutina: el panel no está a mano en ese puesto o sacar un plato lleva demasiados toques. Se mira por puesto |
| 3 | Retención · dueño (local) | **% de locales activos esta semana** | locales con la carta confirmada al menos 4 días de la semana / locales con cuenta activa | Un local que deja de usarla deja de producir anticipados. Anticipa el KR 2 (pagar después de 30 días) y sigue después del pago | Problema de valor: entrevistar a los locales que se quedaron y a los que se fueron, y comparar |

- Los tres se calculan con eventos que el producto ya registra; no hace falta ver los pedidos. Qué evento alimenta cada uno va en [Eventos](../M7-Metricas/03-eventos.md).
- **No se pisan con los KR:** el KR 1 cuenta puestos y el KR 3 cuenta días con la carta confirmada antes del primer comensal; el KPI 3 cuenta locales, cada semana, también después de la prueba.
- **Segmentar antes de concluir:** el KPI 1 por local; el KPI 2 por puesto (cocina, barra, mostrador, salón); el KPI 3 por grupo de alta (la curva de retención tiene que aplanarse, no caer a cero).

**Guardias** (lo que no se puede romper mientras sube la North Star):
- La carta abre en 3 segundos o menos en el 95% de las aperturas desde el QR ([R1](../M6-Definicion/06-requisitos-no-funcionales.md)). Si tarda, el comensal le pide la carta al mozo.
- Sacar un plato lleva 2 toques como máximo ([R3](../M6-Definicion/06-requisitos-no-funcionales.md)). Si cuesta, el equipo deja de marcar.
- "Quedan pocos" en menos de 1 de cada 5 platos a la vez, desde la Fase 2. Si se usa de más, el comensal vuelve a preguntar por todo.
- Como regla (no como número): el registro del motivo es anónimo ([R6](../M6-Definicion/06-requisitos-no-funcionales.md)); si el equipo teme quedar mal, marca siempre que nadie lo había pedido.

## Decisión

- **14 dic 2026 (revisión del M7):** Juan aprueba ajustar los KPIs. La carga en 3 s pasa a guardia (era el R1 dicho de otra forma) y entra el % de agotados que algún comensal vio; el KPI 2 pasa a la etapa "Activación del equipo"; el KPI 3 pasa a ser semanal (locales con la carta confirmada al menos 4 días) y sigue después del pago.

- **12 dic 2026 (M7):** Juan aprueba los 3 KPIs operativos: carta en 3 s o menos (comensal), agotados marcados en el servicio (equipo) y locales activos en la semana 4 (dueño). Se descarta el "% de mesas que escanean": hay un solo QR por local y no se sabe cuántas mesas están ocupadas, así que sería una métrica de vanidad. "Quedan pocos" sigue como guardia y no como KPI.

## Evidencia

- Decisiones del 26 nov 2026 y devolución de la PE4, que pidió la ficha operativa y los KPIs.

## Preguntas abiertas

- Línea base de los tres KPIs: sale de las primeras 2 semanas del piloto.
- La ficha operativa de la North Star va en [Eventos](../M7-Metricas/03-eventos.md).
- **Viene de la devolución de la PE7:** separar visualmente los KPIs de valor, de operación y de negocio para que se lean rápido.
