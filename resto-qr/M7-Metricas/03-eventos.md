---
concepto: eventos
modulo: M7
estado: ok
resumen: "9 eventos alcanzan para la North Star, los KR, los KPIs, el funnel y el loop. R1 y R2: percentil 95 semanal con hora del servidor. Ficha operativa de la North Star"
actualizado: 2026-12-14
---

# Evento por paso

> **Qué es:** Qué se registra y dónde se ve. Si no se registra, el paso no existe.
> **Módulo:** M7 · Métricas · ¿Funciona? ¿Dónde se pierde la gente?
> **Viene de:** [Funnel del producto](02-funnel.md)
> **Alimenta:** [Cuello de botella](04-cuello-de-botella.md) · [Loops / adquisición](05-loops-adquisicion.md)

## Desarrollo

### Los 9 eventos

| Evento | Qué guarda | Alimenta |
|---|---|---|
| `cuenta_creada` | local, fecha, `referido_por` (local que lo recomendó, si lo hay; lo carga Juan al instalar) | [Funnel](02-funnel.md) paso 3 (fin de la adquisición) · [loop de referidos](05-loops-adquisicion.md) |
| `qr_impreso` | local, fecha | Funnel paso 3 (local preparado) |
| `carta_confirmada` | local, puesto, hora | Funnel paso 4 · [KR 3](../M4-Estrategia/07-key-results.md) · [KPI 3](../M4-Estrategia/08-kpi-guardias.md) · KR 1 |
| `carta_abierta` | local, hora, origen (QR u otro), tiempo de carga (o "abandonada") | Funnel paso 5 · KPI 1 · guardia de carga (**R1**) · KR 3 (primer escaneo del día) |
| `plato_agotado` | local, puesto, plato, hora, respuesta (anticipado, no anticipado, sin dato) | **North Star** · funnel pasos 6 y 7 · KPI 2 · KR 1 |
| `plato_reactivado` | local, puesto, plato, hora | Exclusión de la North Star: un agotado reactivado dentro del minuto fue un toque por error |
| `no_hay_recuperado` | local, fecha del servicio, respuesta (cuántos, ninguno o salteada) | North Star (los recuperados cuentan como no anticipados) · KPI 2 |
| `resumen_visto` | local, semana, origen (botón del mail o panel), N y M del resumen | Funnel paso 7 ("Aha!") · [loop de referidos](05-loops-adquisicion.md) |
| `cambio_visto` | local, plato, hora del servidor al guardar, hora del servidor al recibirlo la carta abierta | **R2** |

- **Fuera del producto:** los pasos 1 y 2 del funnel (contacto y demo) y el pago del KR 2 van en la planilla de Juan, porque en el MVP la venta y el cobro los hace él.
- **Sin datos personales** ([R6](../M6-Definicion/06-requisitos-no-funcionales.md)): ningún evento guarda quién es el comensal ni qué persona del equipo marcó; solo el puesto.
- **Qué número sale de cada evento:**
  - **KR 1:** puestos con al menos un `carta_confirmada` o `plato_agotado` en la semana / puestos declarados.
  - **KR 3:** días en que el primer `carta_confirmada` es anterior al primer `carta_abierta` con origen QR / días con escaneos.
  - **KPI 1, 2 y 3:** con las fórmulas de [KPI / guardias](../M4-Estrategia/08-kpi-guardias.md).

### Ficha operativa de la North Star

| Campo | Valor |
|---|---|
| Nombre | % de agotados anticipados |
| Fórmula | `plato_agotado` "anticipado" con al menos un `carta_abierta` con origen QR posterior en el mismo día / (esos anticipados + no anticipados + recuperados con `no_hay_recuperado`) |
| Evento | `plato_agotado` |
| Ventana | Semanal, de lunes a domingo |
| Agregación | Sumada entre locales (total de anticipados / total de agotados), no promedio de porcentajes |
| Exclusiones | Anticipado "sin exposición": nadie abrió la carta desde el QR después de marcarlo ese día (el filtro es solo para los anticipados; los no anticipados y los recuperados cuentan siempre) · plato reactivado dentro del minuto (fue un error) · plato desmarcado al confirmar la carta (el comensal nunca lo vio) · respuestas "sin dato" (se cuentan aparte) |
| Recuperación | Los "no hay" sin marcar que se informan al día siguiente (`no_hay_recuperado`) se suman como no anticipados. Si la pregunta se salteó, ese día queda "sin dato" para el KPI 2 |
| Quién la mira | Juan, cada lunes, por local y en total. El dueño ve el total semanal de su local |
| Señal de alerta | Que las respuestas "sin dato" pasen de 1 de cada 5: la North Star deja de ser confiable |

### Cómo se miden R1 y R2

- **Ventana:** semanal (lunes a domingo), sumando todos los locales.
- **Percentil 95:** se ordenan los tiempos de la semana de menor a mayor y se toma el valor que deja abajo al 95%. Con 200 escaneos, es el número 190. Se calcula por separado para cada requisito: R1 se cumple si el percentil 95 de los tiempos de carga es de 3 s o menos; R2, si el percentil 95 de los tiempos de propagación es de 5 s o menos.
- **Semanas con pocos datos:** con menos de 100 mediciones en la semana, el percentil 95 es casi la medición más lenta y no dice nada. En ese caso se reportan la mediana, el máximo y la cantidad de mediciones, y el percentil 95 se calcula recién con 100 o más. Vale para R1 y R2.
- **R1 (carga ≤ 3 s):** lo mide el celular del comensal, desde que abre el link hasta que ve los platos. `carta_abierta` se registra **al abrir el link** y se completa con el tiempo de carga cuando aparecen los platos. Si nunca aparecen (el comensal se fue antes), queda como "abandonada": cuenta como más de 3 s para el R1 y no cuenta como exposición para la North Star, así el número no sale mejor de lo que es por perder a los que se van. Se mide sobre todas las aperturas con origen QR, sin separar por red (el navegador del iPhone no informa el tipo de conexión). El "con 4G" del requisito se verifica antes del lanzamiento, simulando una conexión 4G lenta en el navegador.
- **R2 (cambio ≤ 5 s):** la carta abierta recibe el cambio con la hora del servidor en que se guardó, y avisa al servidor cuando lo muestra. Las dos horas son del servidor, así que no importa si el reloj del celular está mal. Se guarda en `cambio_visto`.
- **Tráfico interno** (U3: limpiar el tráfico interno): el QR impreso lleva un enlace con una marca propia (`…/carta?origen=qr`). Solo cuenta como comensal la apertura con esa marca; el botón "Ver mi carta" del panel, un link copiado o una prueba en la instalación quedan como origen "otro" y no cuentan.

## Decisión

- **14 dic 2026 (revisión de la PE7):** se suma `resumen_visto`, que se registra cuando el dueño abre el resumen desde el botón del mail del lunes o desde el panel. Es el evento del "Aha!" (paso 7) y el del loop. La abertura del mail en sí no se mide (los clientes de correo la bloquean); por eso el mail lleva un botón. La fórmula de la North Star aplica la exposición solo a los anticipados.

- **14 dic 2026 (revisión del M7):** `carta_abierta` se registra al abrir el link; si la carta nunca carga queda "abandonada" (cuenta como más de 3 s y no como exposición). Con menos de 100 mediciones en la semana se reportan la mediana, el máximo y la cantidad, en vez del percentil 95.

- **14 dic 2026 (revisión del M7):** se suman `plato_reactivado` (para excluir los toques por error) y `no_hay_recuperado` (la respuesta del día siguiente no tiene plato ni puesto, y si se saltea queda "sin dato" en vez de dar 100% en el KPI 2). `plato_agotado` deja el campo "origen". Límite declarado: los recuperados no tienen puesto, así que el KPI 2 por puesto solo ve lo marcado en el servicio.

- **14 dic 2026 (revisión del M7):** Juan propone usar la marca del enlace del QR para saber que la apertura vino de un escaneo. `carta_abierta` cambia "interno sí/no" y "tipo de conexión" por "origen (QR u otro)". El requisito de carga se mide en el piloto sobre todas las aperturas desde el QR y el "con 4G" se prueba antes del lanzamiento.

- **14 dic 2026 (revisión del M7):** la ficha suma la condición de exposición: un anticipado cuenta solo si después hubo un escaneo no interno ese día.

- **12 dic 2026 (M7):** Juan aprueba los 6 eventos, la ficha operativa de la North Star y el método de R1 y R2 (percentil 95 semanal, horas del servidor, sin tráfico interno). Responde a las devoluciones de la PE4 (ficha) y de la PE6 (medición de R1 y R2).

## Evidencia

- Devolución de la PE4: pidió la ficha operativa de la North Star.
- Devolución de la PE6 (94%): pidió los eventos, la ventana y el cálculo del percentil 95 de R1 y R2.

## Preguntas abiertas

- **Viene de la devolución de la PE5:** línea base de la North Star. Sale de las primeras 2 semanas del piloto, antes de mirar los resultados del trimestre.
- **Viene de la devolución de la PE7:** en el piloto, la North Star y los 3 KPIs se reportan por local, por puesto y por semana, con las reglas de exclusión ya definidas (sin exposición, tráfico interno, semanas con pocos datos).
