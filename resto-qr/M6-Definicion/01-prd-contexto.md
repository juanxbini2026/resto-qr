---
concepto: contexto
modulo: M6
estado: ok
resumen: "Problema: el 92% de los comensales pidió algo que no había. Usuarios: el comensal recibe el valor y el equipo lo produce. Mide: % de agotados anticipados"
actualizado: 2026-12-11
---

# PRD: contexto

> **Qué es:** Problema con números, usuario, OKR y North Star.
> **Módulo:** M6 · Definición · ¿Qué se construye exactamente?
> **Viene de:** [Backlog refinado](../M5-Priorizacion/05-backlog.md) · [Dependencias](../M5-Priorizacion/06-dependencias.md) · [Estimación](../M5-Priorizacion/07-estimacion.md)
> **Alimenta:** [Alcance](02-alcance.md) · [Fuera de alcance](03-fuera-de-alcance.md)

## Desarrollo

**Problema (con números).** El comensal se entera de que un plato no hay recién cuando lo pide.
- Al 92% de los comensales encuestados le pasó (al 46%, varias veces). Muestra: 13 comensales.
- En los locales, el 77% lo marca como su mayor frustración y el 46% no comunica los faltantes: el cliente se entera al pedir. Muestra: 13 personas de 2 locales.
- Causa raíz: no hay un canal en tiempo real entre quien sabe qué hay y lo que ve el comensal antes de pedir.

**Usuarios: los dos, con roles distintos.**

| Usuario | Rol en el producto | Qué necesita |
|---|---|---|
| **Comensal** | Recibe el valor | Ver en el celular solo lo que hay hoy, para elegir sin que le rechacen el pedido |
| **Equipo del local**: quien sabe qué hay (cocina, barra, mostrador) | Produce el valor | Marcar un agotado en un toque, en pleno servicio, sin dejar lo que está haciendo |
| **Quien toma el pedido** (mozo) | Recibe el valor y puede producirlo | Recibe: se ahorra decir "no hay", porque consulta en su celular la misma carta QR que el comensal. Produce, si el local quiere: con un acceso de puesto "Salón" marca agotados como cualquier puesto; si no, solo toma pedidos |
| **Equipo del local**: quien abre el servicio (el primer puesto que entra al panel en el día) | Produce el valor | Confirmar la carta antes del primer comensal |

El dueño paga y configura (carga la carta, da de alta los puestos), pero no es quien usa el producto cada día.

**Visión** (la de la estrategia entregada). Para los comercios gastronómicos con carta de estación o cambios frecuentes, cansados de que el comensal pida lo que ya se agotó, Resto QR es un canal en tiempo real entre lo que hay y lo que ve el comensal, para que comensal y local pidan y atiendan con confianza, hasta que el "no hay" sea cosa del pasado. En 3 años: 10 locales de Bahía Blanca trabajan con Resto QR.

**North Star.** % de agotados anticipados: de los platos que se agotan en la semana, cuántos se enteró el comensal antes de pedirlos (sumado entre locales). Sus palancas (inputs) son el KR 1 (puestos que usan el panel) y el KR 3 (días con la carta confirmada a tiempo).

**OKR del primer trimestre.** Objetivo: que los primeros locales incorporen la rutina del pase, para que sus comensales pidan con confianza.
- **KR 1:** de 0 a 80% de los puestos declarados que marcan o confirman algo cada semana.
- **KR 2:** de 0 a 2 locales pagando después de una prueba gratis de 30 días.
- **KR 3:** de 0 a 80% de días con la carta confirmada antes del primer comensal, medido como el primer escaneo del QR del día.

**Qué se precisa respecto de la estrategia entregada:**
- El KR 3 se mide con el primer escaneo del QR del día ("regla del primer escaneo" en la priorización).
- North Star: con "Quedan pocos" fuera del MVP, ningún agotado cuenta como anticipado sin preguntar; y el registro guarda el *puesto* que marcó (antes, anónimo), porque el KR 1 lo necesita. Sigue sin guardar la persona.
- Un plato desmarcado al confirmar la carta no cuenta como agotado: el comensal nunca lo vio.
- **KR 2:** en el piloto, los cobros se registran a mano.

## Decisión

- **11 dic 2026 (revisión de la entrega):** el mozo entra como usuario: recibe el valor (no dice "no hay") y puede producirlo con un acceso "Salón". Se corrige la nota de cambios: el KR 1 de la estrategia entregada ya medía puestos que usan el panel (las "mesas que escanean" eran de un borrador). Visión completa.

- **9 dic 2026:** el PRD tiene dos usuarios. El comensal recibe el valor y el equipo lo produce; las historias del MVP van a tener los dos roles. Se descartó escribirlo solo para el comensal (deja afuera a quien usa la app todos los días) o solo para el equipo (pierde de vista para qué marca).

## Evidencia

- Encuestas de la PE3: 13 comensales y 13 personas de 2 locales ([Problema raíz](../M2-Problema/03-problema-raiz.md)).
- [North Star](../M4-Estrategia/04-north-star.md) y [Key Results](../M4-Estrategia/07-key-results.md).

## Preguntas abiertas

- El JTBD del comensal todavía menciona el precio, que quedó fuera de la North Star. Decidir si se saca en la entrega final.
