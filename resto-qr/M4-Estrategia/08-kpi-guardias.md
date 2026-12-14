---
concepto: kpi
modulo: M4
estado: ok
resumen: "KPIs: carta en 3 s o menos (comensal) · agotados marcados en el servicio (equipo) · locales activos en la semana 4 (dueño). Guardia: \"quedan pocos\" en menos de 1 de cada 5 platos"
actualizado: 2026-12-12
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
| 1 | Activación · comensal | **% de escaneos en que la carta abre en 3 segundos o menos** | escaneos con carga ≤ 3 s / escaneos | Si la carta tarda, el comensal le pide la carta al mozo, no ve el agotado y lo pide igual | Problema técnico: aliviar las fotos y el peso de la carta. Es el [R1](../M6-Definicion/06-requisitos-no-funcionales.md) visto como tendencia |
| 2 | Uso (eficiencia) · equipo | **% de agotados marcados durante el servicio** | agotados marcados en el servicio / (marcados en el servicio + recuperados al día siguiente con `no_hay_recuperado`). Los días con la pregunta salteada quedan "sin dato" y no entran | Un agotado que se marca tarde no avisó a nadie: es la palanca directa del numerador | Problema de rutina: el panel no está a mano en ese puesto o sacar un plato lleva demasiados toques. Se mira por puesto |
| 3 | Retención · dueño (local) | **% de locales que siguen confirmando la carta en la semana 4** | locales de la cohorte con al menos un día con la carta confirmada en su semana 4 / locales de la cohorte | Un local que deja de usarla deja de producir anticipados. Anticipa el KR 2 (pagar después de 30 días) | Problema de valor: entrevistar a los locales que se quedaron y a los que se fueron, y comparar |

- Los tres se calculan con eventos que el producto ya registra; no hace falta ver los pedidos. Qué evento alimenta cada uno va en [Eventos](../M7-Metricas/03-eventos.md).
- **Segmentar antes de concluir:** el KPI 1 por local; el KPI 2 por puesto (cocina, barra, mostrador, salón); el KPI 3 por cohorte de alta.

**Guardias** (lo que no se puede romper mientras sube la North Star):
- "Quedan pocos" en menos de 1 de cada 5 platos a la vez. Si se usa de más, el comensal vuelve a preguntar por todo.
- El registro del motivo es anónimo: si el equipo teme quedar mal, marca siempre que nadie lo había pedido.

## Decisión

- **12 dic 2026 (M7):** Juan aprueba los 3 KPIs operativos: carta en 3 s o menos (comensal), agotados marcados en el servicio (equipo) y locales activos en la semana 4 (dueño). Se descarta el "% de mesas que escanean": hay un solo QR por local y no se sabe cuántas mesas están ocupadas, así que sería una métrica de vanidad. "Quedan pocos" sigue como guardia y no como KPI.

## Evidencia

- Decisiones del 26 nov 2026 y devolución de la PE4, que pidió la ficha operativa y los KPIs.

## Preguntas abiertas

- Línea base de los tres KPIs: sale de las primeras 2 semanas del piloto.
- La ficha operativa de la North Star va en [Eventos](../M7-Metricas/03-eventos.md).
