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
| **Equipo del local**: quien abre el servicio (el primer puesto que entra al panel en el día) | Produce el valor | Confirmar la carta antes del primer comensal |

El dueño paga y configura (carga la carta, da de alta los puestos), pero no es quien usa el producto cada día.

**Visión.** Que comensal y local pidan y atiendan con confianza, hasta que el "no hay" sea cosa del pasado.

**North Star.** % de agotados anticipados: de los platos que se agotan en la semana, cuántos se enteró el comensal antes de pedirlos (sumado entre locales).

**OKR del primer trimestre.** Objetivo: que los primeros locales incorporen la rutina del pase, para que sus comensales pidan con confianza.
- **KR 1:** de 0 a 80% de los puestos declarados que marcan o confirman algo cada semana.
- **KR 2:** de 0 a 2 locales pagando después de una prueba gratis de 30 días.
- **KR 3:** de 0 a 80% de días con la carta confirmada antes del primer comensal, medido como el primer escaneo del QR del día.

**Cambios respecto de la estrategia entregada en el M4:** el KR 1 del one-pager entregado medía "70% de mesas que escanean"; pasó a medir puestos que *usan* el panel cada semana, porque el valor lo produce el equipo y escanear no prueba el hábito. El KR 3 ahora dice cómo se mide el "primer comensal" (el primer escaneo del día, como ya definía el input 2). **KR 2:** en el piloto, los cobros se registran a mano.

## Decisión

- **9 dic 2026:** el PRD tiene dos usuarios. El comensal recibe el valor y el equipo lo produce; las historias del MVP van a tener los dos roles. Se descartó escribirlo solo para el comensal (deja afuera a quien usa la app todos los días) o solo para el equipo (pierde de vista para qué marca).

## Evidencia

- Encuestas de la PE3: 13 comensales y 13 personas de 2 locales ([Problema raíz](../M2-Problema/03-problema-raiz.md)).
- [North Star](../M4-Estrategia/04-north-star.md) y [Key Results](../M4-Estrategia/07-key-results.md).

## Preguntas abiertas

- El JTBD del comensal todavía menciona el precio, que quedó fuera de la North Star. Decidir si se saca en la entrega final.
