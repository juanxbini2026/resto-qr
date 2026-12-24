---
producto: Resto QR
una_linea: "Carta digital por QR que muestra solo lo que hay hoy, mantenida por quien sabe qué hay en el local"
cliente: ""
modo: nuevo
cursado_hasta: m5
modulo_actual: m8
actualizado: 2026-12-24
artifact_slug: "01005a2d-3d46-4c3c-8c94-24d78096bf3e"
artifact_url: "https://claude.ai/artifact/18AyQzL5qZaJnBBFTESgwF"
---

# Resto QR

Producto del curso de Product Manager de Coderhouse (octubre a diciembre de 2026). Es una carta digital por QR para restaurantes, bares y cafés con carta que cambia durante el servicio: el comensal ve solo lo que hay, y el equipo del local la mantiene al día con un toque.

Los módulos 1 a 5 se migraron el 7 dic 2026 desde las pre-entregas 1 a 5. Desde el módulo 6, el trabajo se hace acá con la skill `/producto`.

**Próximo paso:** subir la pre-entrega 8 (aprobada por Juan el 24 dic 2026, vence el 25) y armar la entrega final. En el M8 falta negociación y expectativas.

**Arrastres pendientes:**
- Test de usabilidad con 5 comensales y 3 encargados, con mayores de 50.
- Ajustar la pantalla C3 del prototipo: el plato agotado se oculta.

<!-- indice:inicio -->
**96 % definido** · mapa: https://claude.ai/artifact/18AyQzL5qZaJnBBFTESgwF

### M1 · Actores · 100 %
¿Quiénes están en juego? → entrega: Actores y riesgos

| Concepto | Estado | Resumen |
|---|---|---|
| [Producto en una línea](M1-Actores/01-producto-en-una-linea.md) | ✅ definido | Carta digital por QR que muestra solo lo que hay hoy, mantenida por quien sabe qué hay en el local |
| [Actores](M1-Actores/02-actores.md) | ✅ definido | Paga el dueño; usan el comensal y el equipo (quien sabe qué hay y quien toma el pedido); suman desarrollador y vendedor |
| [Poder × interés](M1-Actores/03-poder-interes.md) | ✅ definido | Dueño: mantener satisfecho. Equipo y comensal: mantener informados. Revisar: el equipo tiene más poder real del que marca la PE1 |
| [Riesgos de entrada](M1-Actores/04-riesgos.md) | ✅ definido | Tres riesgos: que el comensal no escanee, que el dueño no pague contra las cartas QR gratis y que el equipo no actualice |

### M2 · Problema · 100 %
¿Qué problema vale resolver? → entrega: Problema raíz

| Concepto | Estado | Resumen |
|---|---|---|
| [Pedido = solución](M2-Problema/01-pedido-solucion.md) | ✅ definido | "Necesitamos un QR para ver la carta en el celular" es una solución; el problema es pedir sin saber qué hay |
| [5 porqués](M2-Problema/02-5-porques.md) | ✅ definido | Del "queremos un QR" a la falta de un canal en tiempo real entre quien sabe qué hay y el comensal |
| [Problema raíz](M2-Problema/03-problema-raiz.md) | ✅ definido | No hay un canal en tiempo real entre quien sabe qué hay y lo que ve el comensal antes de pedir |
| [JTBD](M2-Problema/04-jtbd.md) | ✅ definido | "Cuando me siento a la mesa, quiero ver qué hay hoy, para elegir rápido sin que me rechacen el pedido" |
| [Criterio de éxito](M2-Problema/05-criterio-exito.md) | ✅ definido | Elige en menos de 2 minutos, le traen lo que pidió y no vuelve a preguntarle al mozo si hay |
| [Alternativas](M2-Problema/06-alternativas.md) | ✅ definido | Cartas QR genéricas, delivery con 30% de comisión y, sobre todo, la carta impresa y preguntarle al mozo |
| [Propuesta de valor](M2-Problema/07-propuesta-valor.md) | ✅ definido | Una carta que se actualiza en segundos cuando se agota un plato: menos "no hay" para el comensal y para el local |

### M3 · Validación · 92 %
¿Es real? ¿Lo resolvemos? → entrega: Veredicto

| Concepto | Estado | Resumen |
|---|---|---|
| [Outcome](M3-Validacion/01-outcome.md) | ✅ definido | Menos pedidos rechazados por falta de disponibilidad. Número: la North Star; línea base en las 2 primeras semanas del piloto; guardias: quedan pocos y R3 |
| [Hipótesis de valor](M3-Validacion/02-hipotesis.md) | ✅ definido | Si la carta QR muestra qué hay, el 70% de los comensales la escanea y pide sin preguntar si hay |
| [Supuesto más riesgoso](M3-Validacion/03-supuesto-riesgoso.md) | ✅ definido | Que los comensales mayores de 50 no escaneen el QR ni confíen en una carta digital |
| [Umbral (antes de mirar)](M3-Validacion/04-umbral.md) | ✅ definido | ≥ 70% escanea y entiende → seguir · < 50% → pivotar. Fijado antes de mirar los resultados |
| [Experimento o datos](M3-Validacion/05-experimento.md) | ⚠️ riesgo aceptado | Dos encuestas (13 comensales y 13 personas de 2 locales) y un prototipo de 8 pantallas; falta el test de usabilidad |
| [Veredicto](M3-Validacion/06-veredicto.md) | ✅ definido | Seguir: el problema es real (92% / 77%) y la adopción no es la traba; pagar depende de ver una demo |

### M4 · Estrategia · 100 %
¿Adónde vamos y cómo medimos? → entrega: La vara para medir

| Concepto | Estado | Resumen |
|---|---|---|
| [Visión](M4-Estrategia/01-vision.md) | ✅ definido | Que comensal y local pidan y atiendan con confianza, hasta que el "no hay" sea cosa del pasado |
| [Pilares](M4-Estrategia/02-pilares.md) | ✅ definido | 1 Hecho para cambiar en pleno turno · 2 Lo que ves es lo que hay · 3 La rutina del pase |
| [Boundaries](M4-Estrategia/03-boundaries.md) | ✅ definido | No es delivery, ni toma pedidos, ni es un sistema de gestión; no reemplaza la charla con el mozo |
| [North Star](M4-Estrategia/04-north-star.md) | ✅ definido | % de agotados anticipados: agotados de los que el comensal se enteró antes de pedir, sumados entre locales, por semana |
| [Inputs](M4-Estrategia/05-inputs.md) | ✅ definido | Puestos que saben qué hay con acceso activo · días con la carta confirmada antes del primer comensal |
| [Objetivo (O)](M4-Estrategia/06-objetivo.md) | ✅ definido | Que los primeros locales incorporen la rutina del pase, para que sus comensales pidan con confianza |
| [Key Results (KR)](M4-Estrategia/07-key-results.md) | ✅ definido | KR1 de 0 a 80% de puestos activos por semana · KR2 de 0 a 2 locales pagando · KR3 de 0 a 80% de días con la carta confirmada |
| [KPI / guardias](M4-Estrategia/08-kpi-guardias.md) | ✅ definido | KPIs: agotados que algún comensal vio · agotados marcados en el servicio · locales activos cada semana. Guardias: carga en 3 s, 2 toques, quedan pocos |

### M5 · Priorización · 100 %
¿Qué va primero? → entrega: Must y su orden

| Concepto | Estado | Resumen |
|---|---|---|
| [Piezas candidatas](M5-Priorizacion/01-piezas.md) | ✅ definido | 12 funcionalidades, cada una rastreada a una entrega anterior; beneficios y QR de cocina descartados |
| [MoSCoW / RICE](M5-Priorizacion/02-moscow.md) | ✅ definido | RICE con el alcance en días de servicio de un piloto de 4 locales (104) y el impacto atado a la North Star |
| [Must (≤ 60 %)](M5-Priorizacion/03-must.md) | ✅ definido | MVP: 8 de 12 funcionalidades, 6 de 12,25 semanas (49% del esfuerzo). El resumen del dueño entra el 12 dic por el loop |
| [Roadmap](M5-Priorizacion/04-roadmap.md) | ✅ definido | Now: la carta dice la verdad en el piloto · Next: el pase llega a todos · Later: de 2 a 10 o más locales |
| [Backlog refinado](M5-Priorizacion/05-backlog.md) | ✅ definido | 12 funcionalidades con puesto RICE y prioridad final separados; las 8 del MVP cumplen la Definition of Ready |
| [Dependencias](M5-Priorizacion/06-dependencias.md) | ✅ definido | Usuarios, platos y QR del local bloquean al MVP; el motivo bloquea al resumen; el resumen bloquea al panel de sucursales; el test bloquea la Fase 2 |
| [Estimación](M5-Priorizacion/07-estimacion.md) | ✅ definido | Semanas de Juan hasta que un encargado lo usa sin ayuda: 12,25 en total, 6 el MVP (49%, con el resumen del dueño) |

### M6 · Definición · 100 % · leer
¿Qué se construye exactamente? → entrega: La spec para construir

| Concepto | Estado | Resumen |
|---|---|---|
| [PRD: contexto](M6-Definicion/01-prd-contexto.md) | ✅ definido | Problema: el 92% de los comensales pidió algo que no había. Usuarios: el comensal recibe el valor y el equipo lo produce. Mide: % de agotados anticipados |
| [Alcance](M6-Definicion/02-alcance.md) | ✅ definido | MVP: 8 funcionalidades en 4 bloques (preparar el local, la carta del comensal, el pase del equipo y el resumen del dueño) |
| [Fuera de alcance](M6-Definicion/03-fuera-de-alcance.md) | ✅ definido | Fuera: Quedan pocos, vista de faltantes, alta por su cuenta, sucursales; y nunca pedidos, pagos, delivery ni gestión |
| [User stories](M6-Definicion/04-user-stories.md) | ✅ definido | 8 historias, una por funcionalidad del MVP: 4 del dueño (preparar el local y el resumen), 1 del comensal (la carta) y 3 del equipo (el pase) |
| [Criterios Gherkin](M6-Definicion/05-criterios-gherkin.md) | ✅ definido | 32 escenarios para las 8 historias: camino feliz y casos borde (4 errores, 4 vacíos, 1 carga). Incluye la recuperación de la North Star, el día de servicio y el resumen del dueño |
| [Requisitos no funcionales](M6-Definicion/06-requisitos-no-funcionales.md) | ✅ definido | 7 requisitos medibles: carta en ≤ 3 s, cambio en ≤ 5 s, sacar un plato en ≤ 2 toques, reintento cada 10 s, baja de acceso en ≤ 1 min, sin datos del comensal, WCAG 2.1 AA |
| [Blueprint](M6-Definicion/07-blueprint.md) | ✅ definido | 4 flujos (el comensal, el pase del equipo, preparar el local, el resumen del lunes) con 4 errores, 3 vacíos y 1 carga; dibujados en FigJam |
| [Preguntas abiertas](M6-Definicion/08-preguntas-abiertas.md) | ✅ definido | Pregunta de oro resuelta: el primer comensal es el primer escaneo del día. Quedan 7 preguntas, con supuestos y riesgos; ninguna bloquea construir el MVP |

### M7 · Métricas · 100 % · leer
¿Funciona? ¿Dónde se pierde la gente? → entrega: Qué evento mide cada paso

| Concepto | Estado | Resumen |
|---|---|---|
| [AARRR](M7-Metricas/01-aarrr.md) | ✅ definido | Adquisición: contacto a cuenta creada · Activación: hasta el primer resumen con un anticipado · Retención: locales activos cada semana · Revenue: paga tras 30 días · Referidos: un mes gratis desde el resumen semanal |
| [Funnel del producto](M7-Metricas/02-funnel.md) | ✅ definido | Funnel del local en 7 pasos: adquisición hasta la cuenta creada, alta asistida, y el "Aha!" del dueño en su primer resumen con un anticipado. Cuello esperado: marcar en pleno servicio |
| [Evento por paso](M7-Metricas/03-eventos.md) | ✅ definido | 9 eventos alcanzan para la North Star, los KR, los KPIs, el funnel y el loop. R1 y R2: percentil 95 semanal con hora del servidor. Ficha operativa de la North Star |
| [Cuello de botella](M7-Metricas/04-cuello-de-botella.md) | ✅ definido | Hipótesis: el cuello natural es preparar el local (valor), que absorbe el alta asistida; en el piloto se espera en el primer anticipado (interacción). Umbral: 3 de 4 locales en la primera semana completa |
| [Loops / adquisición](M7-Metricas/05-loops-adquisicion.md) | ✅ definido | Canal: venta directa a través de Instagram (Juan escribe por mensaje directo). Riesgo: mensajes que no se leen (umbral: 1 de cada 5 responde). Tope: 6 h por local. Loop: referido desde el resumen semanal |

### M8 · Comunicación · 75 % · leer · **acá estamos**
¿Cómo lo hacemos pasar? → entrega: La propuesta y el sí

| Concepto | Estado | Resumen |
|---|---|---|
| [Storytelling](M8-Comunicacion/01-storytelling.md) | ✅ definido | Idea central: la carta que muestra solo lo que hay ahora, para que el 'no hay' sea cosa del pasado |
| [Propuesta](M8-Comunicacion/02-propuesta.md) | ✅ definido | MVP de 8 funcionalidades en 6 semanas, piloto con hasta 4 locales, y mejoras y crecimiento después |
| [Pedido al cliente](M8-Comunicacion/03-pedido-al-cliente.md) | ✅ definido | 2 locales nuevos que prueben gratis 30 días |
| [Negociación y expectativas](M8-Comunicacion/04-negociacion.md) | ⬜ falta |  |
<!-- indice:fin -->
