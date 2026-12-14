---
concepto: nsm
modulo: M4
estado: ok
resumen: "% de agotados anticipados: agotados de los que el comensal se enteró antes de pedir, sumados entre locales, por semana"
actualizado: 2026-12-11
---

# North Star

> **Qué es:** El valor que recibe el usuario (valor realizado), no actividad ni ingresos.
> **Módulo:** M4 · Estrategia · ¿Adónde vamos y cómo medimos?
> **Viene de:** [Pilares](02-pilares.md) · [Boundaries](03-boundaries.md)
> **Alimenta:** [Inputs](05-inputs.md)

## Desarrollo

**North Star: % de agotados anticipados.** De todos los platos que se agotan en la semana, cuántos se enteró el comensal antes de pedirlos.

- **Solo cuenta lo que alguien pudo ver** (desde el 14 dic 2026): un agotado cuenta como anticipado si nadie lo había pedido **y** después de marcarlo hubo al menos una apertura de la carta desde el QR ese día (las pruebas del local no cuentan). Si nadie abrió la carta después, ese anticipado queda "sin exposición" y no entra al cálculo. **El filtro se aplica solo a los anticipados:** un no anticipado (un "no hay" que dijo el mozo) y un "no hay" recuperado al día siguiente cuentan siempre, aunque nadie haya mirado la carta, porque son una falla igual.
- **Fórmula:** anticipados con exposición / (anticipados con exposición + no anticipados + recuperados), por semana. Se suma entre locales (total de anticipados / total de agotados), para que un local con un solo agotado no mueva el promedio.
- **Cómo se mide:** Resto QR no ve los pedidos. Al desactivar un plato **sin** aviso previo, quien lo desactiva responde con un toque "¿Alguien ya lo había pedido?": no (anticipado) o sí (no anticipado). Hasta el 11 dic la pregunta era "¿Se agotó, o ya se rechazó un pedido?", y se cambió porque "se agotó" es verdad en los dos casos. Si el plato estaba en "Quedan pocos", cuenta como anticipado sin preguntar nada, porque el comensal estaba avisado.
- **Registro sin culpables:** guarda qué *puesto* marcó (el KR 1 lo necesita) pero no la persona, y el dueño ve solo totales semanales, para que se marque con sinceridad.
- **Juego:** de transacción (el valor está en cada pedido que no se rechaza).

**Por qué:** mide el momento exacto de la promesa. No es actividad (escaneos) ni negocio (ingresos), y un local cuyos comensales dejan de escuchar "no hay" tiene razones para seguir pagando: anticipa la retención.

**Límite declarado:** un "no hay" que nadie registra no se ve. Se recupera al confirmar la carta del día siguiente ("¿ayer hubo algún 'no hay' sin marcar?").

## Decisión

- **14 dic 2026 (revisión de la PE7):** Juan aprueba que la condición de exposición se aplique solo a los anticipados y con una apertura del mismo día. Los no anticipados y los recuperados cuentan siempre: si se filtraran, la North Star daría mejor de lo que es cada vez que el comensal pide sin mirar el QR.

- **14 dic 2026 (revisión del M7):** un agotado solo cuenta como anticipado si después de marcarlo algún comensal abrió la carta ese día; si no, queda "sin exposición" y sale del cálculo. Así la North Star no sube sola un día sin comensales, y la exposición (KPI 1) y la velocidad de la carta (guardia) tienen un camino real hacia ella. Se calcula con `carta_abierta`, sin evento nuevo.

- **11 dic 2026 (M6):** un plato desmarcado al confirmar la carta del día no cuenta como agotado (el comensal nunca lo vio). Mientras "Quedan pocos" no exista (Fase 2), ningún agotado cuenta como anticipado sin preguntar.

- **11 dic 2026 (M6):** la pregunta del motivo pasa a ser "¿Alguien ya lo había pedido?" Sí / No. El registro guarda el puesto, no la persona. La recuperación del día siguiente queda como escenario de la H5.

- **25 nov 2026:** la North Star se mide con el motivo al desactivar. Se descartaron las métricas automáticas.
- **26 nov 2026 (revisión 1):** definición final; incluye "quedan pocos" y se suma entre locales.

## Evidencia

- PE4 aprobada con 91%. La devolución pidió una ficha operativa de la North Star y líneas base.

## Preguntas abiertas

- Ficha operativa: resuelta el 12 dic 2026 en [Eventos](../M7-Metricas/03-eventos.md).
