---
concepto: funnel
modulo: M7
estado: ok
resumen: "Funnel del local en 7 pasos: adquisición hasta la cuenta creada, alta asistida, y el \"Aha!\" del dueño en su primer resumen con un anticipado. Cuello esperado: marcar en pleno servicio"
actualizado: 2026-12-14
---

# Funnel del producto

> **Qué es:** Los pasos propios, con conversión relativa entre cada uno.
> **Módulo:** M7 · Métricas · ¿Funciona? ¿Dónde se pierde la gente?
> **Viene de:** [AARRR](01-aarrr.md)
> **Alimenta:** [Evento por paso](03-eventos.md)

## Desarrollo

**De quién es el funnel: del local.** El local es quien paga y quien produce el valor. El comensal no se "adquiere": llega porque el local puso el QR. En el MVP la venta y la instalación las hace Juan (el alta por cuenta propia es de la Fase 3), y el [objetivo](../M4-Estrategia/06-objetivo.md) es contactar 5 locales para que 2 acepten la prueba gratis de 30 días.

| # | Etapa | Paso | Evento que lo marca | Costo para el local |
|---|---|---|---|---|
| 1 | **Adquisición** | Local del nicho contactado (carta que cambia durante el servicio) | Fila en la planilla de contactos (fuera del producto) | — |
| 2 | Adquisición | Vio la demo con su propia carta | Demo registrada en la planilla | 15 minutos |
| 3 | Adquisición → **activación** | **Alta asistida:** acepta la prueba gratis de 30 días y queda preparado en la instalación (cuenta, carta, accesos por puesto y QR; H1 a H3) | `cuenta_creada` (fin de la adquisición) + `qr_impreso` | La decisión y los datos de la carta |
| 4 | Activación | Primer servicio con la carta confirmada (H5) | `carta_confirmada` | 1 minuto |
| 5 | Activación | Primer comensal que abre la carta desde el QR | `carta_abierta` con origen QR | — |
| 6 | Activación | Primer agotado anticipado que vio un comensal: el valor real (H6, H7) | `plato_agotado` "anticipado" + `carta_abierta` desde el QR después | 2 toques |
| 7 | **"Aha!"** | **El dueño ve su primer resumen con al menos un anticipado** (H8) | `resumen_visto` de un resumen con N ≥ 1 (el dueño lo abre desde el botón del mail o desde el panel) | — |

**Después del "Aha!":** retención (el [KPI 3](../M4-Estrategia/08-kpi-guardias.md): sigue activo cada semana) y revenue (el [KR 2](../M4-Estrategia/07-key-results.md): paga después de los 30 días).

- **Dónde corta la adquisición:** en la cuenta creada, el primer evento del paso 3. Desde ahí todo pasa dentro del producto y lo registra el producto.
- **Por qué este "Aha!":** cargar la carta o recibir escaneos es actividad, no valor. El valor real es un agotado avisado a tiempo que algún comensal vio (paso 6, lo mismo que cuenta la [North Star](../M4-Estrategia/04-north-star.md)). Lo produce el equipo, pero quien decide pagar y recomendar es el dueño, y lo percibe el lunes en su resumen: por eso el "Aha!" es el paso 7, el mismo momento en que aparece la invitación del [loop](05-loops-adquisicion.md).
- **Alta asistida (agrupación):** en el piloto, aceptar la prueba y preparar el local pasan juntos en la instalación que hace Juan, así que el paso convertiría cerca del 100%. Por la regla de la teoría (un paso de más del 95% no merece reporte propio) se agrupan. En la Fase 3, con el alta por cuenta propia, se vuelven a separar, y preparar el local pasa a ser el cuello probable.
- **Cuello de botella esperado:** el paso 6 (que el equipo no marque en pleno servicio). Ver el [cuello de botella](04-cuello-de-botella.md).
- **Conversión relativa:** se calcula paso a paso (llegan al paso N / llegaron al paso N−1). Con 4 locales en el piloto, sirve para leer cada caso, no para hacer estadística.

## Decisión

- **14 dic 2026 (revisión de la PE7):** el paso 7 se mide con `resumen_visto`: el resumen generado no alcanza, el dueño tiene que abrirlo.

- **14 dic 2026 (revisión del M7):** Juan aprueba el funnel nuevo de 7 pasos. Aceptar la prueba y preparar el local se agrupan en el "alta asistida" (en el piloto convertiría cerca del 100%); el valor real es el paso 6 y el "Aha!" pasa a ser del dueño: su primer resumen con al menos un anticipado.

- **12 dic 2026 (M7):** Juan aprueba el funnel del local en 7 pasos. La adquisición termina en la cuenta creada y el "Aha!" es el primer agotado anticipado. Se descartó un funnel del comensal: no se lo adquiere, llega por el QR del local.

## Evidencia

- [Blueprint](../M6-Definicion/07-blueprint.md) (flujos B y C) y [user stories](../M6-Definicion/04-user-stories.md) H1 a H7.
- [Objetivo](../M4-Estrategia/06-objetivo.md): 5 locales contactados, 2 que aceptan la prueba.

## Preguntas abiertas

- ¿El "Aha!" elegido predice la retención? Se valida en el piloto: comparar los locales que siguen activos con los que no, y ver si recibieron un resumen con un anticipado en su primera semana completa.
- Umbral de conversión por paso: se fija antes de mirar los datos del piloto.
- **Viene de la devolución de la PE7:** el diagrama del funnel tiene que leerse de un vistazo, con adquisición, activación, valor y retención diferenciados por color o bloque. Se rehace así para la PE8 y la final.
- **Viene de la devolución de la PE7:** al cerrar el piloto, reemplazar los anchos ilustrativos por las conversiones observadas de cada paso y compararlas con los umbrales. La pregunta de si el "Aha!" predice la retención (arriba) también la marcó el corrector.
