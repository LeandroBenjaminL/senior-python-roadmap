# 🚨 Incident Response & Post-mortem

> En producción, todo falla. La diferencia entre un Mid y un Senior no es que al Senior no le fallen los sistemas — es que el Senior **sabe qué hacer cuando fallan**. En una entrevista Senior, te van a preguntar "se cayó en producción a las 3 AM, ¿qué hacés?".
>
> **Peso en entrevista:** 🟡 Medio-Alto. Toda entrevista Senior tiene al menos una pregunta de incident response. Y las behavioral suelen tener "contame de un incidente que manejaste".

---

## 📖 Tabla de contenidos

| # | Sección | Qué te llevás |
| --- | --------- | --------------- |
| 1 | ¿Qué es un incidente? | Definición y clasificación |
| 2 | El ciclo de Incident Response | Detect, Triage, Mitigate, Resolve, Learn |
| 3 | Severidad y prioridad | No todos los incidentes son iguales |
| 4 | Comunicación durante el incidente | Cómo informar sin entrar en pánico |
| 5 | Playbooks | El checklist que seguís cuando el cerebro no funciona |
| 6 | Post-mortem sin culpa | Cómo aprender sin buscar culpables |
| 7 | SLOs, SLIs, SLAs | Los contratos de confiabilidad |
| 8 | Prevención | Cómo evitar que el mismo incidente vuelva a pasar |
| 9 | Herramientas | Monitoreo, alertas, dashboards |
| 10 | En la entrevista | Cómo responder preguntas de incident response |

---

## 1. 🧩 ¿Qué es un incidente?

📖 **In English:** An incident is an unplanned event that disrupts normal service operation. Not every error is an incident — it's an incident when it affects users or the business.

### 1.1 Definición

> **Incidente:** Cualquier evento que causa una degradación o interrupción en el servicio que afecta a usuarios o procesos de negocio.

**No es incidente:**

- Un error en un scraper que corre en desarrollo
- Una query lenta que no afecta usuarios (todavía)
- Un bug conocido con workaround documentado

**Es incidente:**

- El scraper de producción no está insertando datos
- El dashboard de clientes muestra datos desactualizados
- El pipeline de datos está caído por más de 30 minutos
- El sitio web de la empresa responde 503

### 1.2 Clasificación por severidad

| Severidad | Definición | Ejemplo | SLA de respuesta |
| :--------- | :----------- | :-------- | :----------------- |
| **S1 — Crítico** | Servicio completamente caído. Impacto a todos los usuarios. | El scraper principal no corre, no se insertan datos de ninguna fuente | 15 min |
| **S2 — Alto** | Funcionalidad principal degradada. Impacto parcial. | Una fuente importante no se scrapea, las demás funcionan | 30 min |
| **S3 — Medio** | Funcionalidad no crítica afectada. Hay workaround. | El dashboard actualiza cada 6 horas en vez de cada hora | 4 horas |
| **S4 — Bajo** | Problema estético o funcionalidad menor. | Un reporte tiene un formato incorrecto | 1 semana |

---

## 2. 🔄 El ciclo de Incident Response

📖 **In English:** The incident response cycle has 5 phases: Detect → Triage → Mitigate → Resolve → Learn. Follow them in order.

### 2.1 Las fases

```text
Detect ──→ Triage ──→ Mitigate ──→ Resolve ──→ Learn
  │           │           │            │           │
  ▼           ▼           ▼            ▼           ▼
¿Qué       ¿Qué      ¿Cómo       ¿Cómo       ¿Cómo
pasó?      tan       detengo     arreglo     evito que
           grave     el daño?    la causa    vuelva?
           es?                   raíz?
```

### 2.2 Fase 1 — Detect

**Objetivo:** Saber que algo está pasando antes de que un usuario lo reporte.

| Método | Cómo | Tiempo de detección |
| :------- | :----- | :-------------------- |
| 🟢 **Alerta proactiva** | Métrica supera umbral → alerta → página al on-call | Segundos a minutos |
| 🟡 **Dashboard review** | Alguien mira el dashboard y nota anomalía | Minutos a horas |
| 🔴 **Usuario reporta** | "Oiga, su sistema no funciona" | Minutos a días |
| ⚫ **Stakeholder se queja** | "El gerente general no puede ver los datos" | Horas a días |

**Objetivo Senior:** tener alertas proactivas para TODO. Que el primer aviso venga de tu monitoreo, no de un usuario.

### 2.3 Fase 2 — Triage

**Objetivo:** Determinar severidad, alcance, y si necesitás ayuda.

Preguntas del triage:

```
□ ¿Cuántos usuarios/equipos están afectados?
□ ¿Hay pérdida de datos?
□ ¿Es un problema conocido?
□ ¿Tiene workaround?
□ ¿Necesito escalar a otro equipo?
□ ¿Tengo el contexto para diagnosticar?

Si la respuesta a "¿puedo manejarlo solo?" es NO → escalá inmediatamente.
No esperes. Escalar temprano es mejor que escalar tarde.
```

### 2.4 Fase 3 — Mitigate

**Objetivo:** Detener o reducir el daño. NO arreglar la causa raíz todavía.

La mitigación NO es el fix permanente. Es el parche que devuelve el servicio mientras investigás.

| Estrategia | Cómo | Cuándo |
| :----------- | :----- | :------- |
| **Rollback** | Volver a la versión anterior | El incidente empezó después de un deploy |
| **Feature flag** | Desactivar la feature problemática | El incidente está en una feature específica |
| **Failover** | Redirigir tráfico a otro nodo/servicio | Hay redundancia disponible |
| **Rate limiting** | Reducir la carga | Es un problema de escalabilidad |
| **Restart** | "Lo apagás y lo prendés?" | Memory leak o estado corrupto |

### 2.5 Fase 4 — Resolve

**Objetivo:** Implementar el fix permanente (una vez que la mitigación está en marcha).

Acá aplicás debugging methodology, post-mortem findings, y fixes estructurales. No codees bajo presión — ya mitigaste. Ahora podés tomarte el tiempo para hacerlo bien.

### 2.6 Fase 5 — Learn

**Objetivo:** Que el mismo incidente no vuelva a pasar.

—> Post-mortem (sección 6).

---

## 3. 📊 Severidad y prioridad

📖 **In English:** Severity is the impact of the incident. Priority is the order in which you resolve it. Don't confuse them.

### 3.1 Matriz de prioridad

| Severidad | Urgencia alta | Urgencia baja |
|:----------|:--------------|:--------------|
| **Alta** | P0 — Atendé AHORA | P1 — Atendé HOY |
| **Baja** | P2 — Esta semana | P3 — Próximo sprint |

### 3.2 Cómo un Senior decide prioridad

> **"No todo lo que suena urgente es importante."**

Un Senior no deja que el pánico del momento decida prioridad. Usa la matriz:

```text
"El scraper de la fuente A está caído desde hace 2 horas. Es severidad S2 (afecta una fuente).
No hay urgencia alta porque los datos no son time-critical (se actualizan semanalmente).
Prioridad P2 — lo miramos en el próximo sprint.
Si la fuente fuera crítica (ej: datos para facturación), sería P0."
```

---

## 4. 💬 Comunicación durante el incidente

📖 **In English:** During an incident, communication is as important as technical work. Keep stakeholders informed without overwhelming them with technical details.

### 4.1 El template de comunicación

```text
ASUNTO: [INCIDENTE] S1 - Scraper producción caído

IMPACTO: El scraper principal no procesa URLs desde las 14:30 UTC.
         ~500 URLs/hora no procesadas. 3 fuentes afectadas.

CAUSA (TENTATIVA): Error de conexión a SQL Server después del último deploy.

MITIGACIÓN: Rollback al deploy anterior. Scraper funcionando nuevamente.
            Datos no procesados se encolarán automáticamente.

PRÓXIMOS PASOS: Investigar causa raíz del error de conexión.
                Post-mortem programado para mañana 10:00.

PRÓXIMA ACTUALIZACIÓN: En 30 minutos o si hay cambios significativos.
```

### 4.2 Reglas de comunicación

1. **Actualizá aunque no haya novedades.** El silencio es peor que "todavía no sabemos, seguimos investigando".
2. **Usá lenguaje claro.** No digas "estamos experimentando una anomalía en el data pipeline". Decí "el scraper de producción está caído".
3. **No prometas lo que no podés cumplir.** "Lo arreglamos en 1 hora" → si no lo arreglás, perdiste credibilidad.
4. **Una sola voz.** Designá UNA persona para comunicar. No dejes que cada técnico hable por su cuenta.
5. **Comunicá cuando cambie el estado.** Mitigado ≠ Resuelto. Resuelto ≠ Post-mortem terminado.

---

## 5. 📋 Playbooks

📖 **In English:** A playbook is a step-by-step checklist for handling a known incident type. When you're stressed and pressured, a playbook saves you from having to think.

### 5.1 Playbook genérico

```markdown
# Playbook: Scraper no inserta datos

## Síntomas
- Las tablas de datos scrapeados no se actualizan
- Alertas de "no new data" en el dashboard
- Los usuarios reportan datos desactualizados

## Check rápido
1. [ ] Revisar si el scraper está corriendo (kubectl get pods / docker ps)
2. [ ] Revisar logs de los últimos 10 minutos
3. [ ] Revisar conectividad a DB
4. [ ] Revisar conectividad a fuentes externas
5. [ ] Revisar métricas de throughput

## Causas comunes y fixes
| Síntoma | Causa probable | Fix |
|:--------|:---------------|:----|
| Pod no está corriendo | OOM, crash loop | `kubectl describe pod`, revisar logs, aumentar resources |
| DB connection error | DB caída, cambio de credenciales | Verificar DB endpoint, test connection string |
| HTTP errors | Fuente caída, IP bloqueada | Verificar desde otro entorno, probar proxies |
| No errors pero no data | Parser roto, selector cambió | Revisar HTML crudo vs parser |

## Escalar
Si después de 30 minutos no hay avance:
- Contactar al equipo de infra (#infra-slack)
- Contactar al DBA (#dba-slack)
```

### 5.2 Playbook de rollback

```markdown
# Playbook: Rollback de emergencia

## Cuándo ejecutar
- Incidente S1 o S2 que empezó después del último deploy
- El incidente no tiene workaround rápido (feature flag, config change)

## Pasos
1. [ ] Identificar la versión previa estable
2. [ ] Comunicar: "Iniciando rollback a vX.Y.Z"
3. [ ] Ejecutar rollback (kubectl rollout undo / docker-compose down + up)
4. [ ] Verificar que el servicio responde (healthcheck, smoke test)
5. [ ] Comunicar: "Rollback completado. Servicio restaurado."
6. [ ] Pausar deploys hasta completar post-mortem

## No hacer
- NO intentar "arreglar" el código en producción
- NO hacer rollback parcial (solo un microservicio si hay 3)
- NO olvidar comunicar cuando el rollback termina
```

---

## 6. 📝 Post-mortem sin culpa

📖 **In English:** A post-mortem is NOT a blame exercise. It's a learning exercise. The question is not "who did this?" but "what can we learn?"

### 6.1 La filosofía

> **"Todo incidente es un problema del sistema, no de la persona."**

Si un dev cometió un error, preguntate: ¿cómo es posible que el sistema PERMITA ese error? La respuesta te lleva al fix sistémico: mejores tests, más validación, feature flags, deploy gradual.

### 6.2 Template de post-mortem

```markdown
# Post-mortem: INC-2026-07-15 — Scraper producción caído

## Resumen
El scrapter de producción dejó de insertar datos durante 45 minutos
debido a un cambio en la estructura HTML de una fuente externa.

## Línea de tiempo
- 14:30 — Última inserción exitosa en DB
- 14:35 — Alerta de "no new data" (SLA: 5 min sin inserts)
- 14:36 — On-call notificado
- 14:40 — Diagnóstico: parser rompe con AttributeError (selector no encontrado)
- 14:45 — Mitigación: scraper bypass para fuente afectada (feature flag)
- 14:50 — Resto de fuentes funcionando normalmente
- 15:00 — On-call confirma que el incidente está contenido
- 15:15 — Fix permanente: parser actualizado y test agregado

## Impacto
- ~200 URLs no procesadas (0.01% del total semanal)
- 1 fuente afectada de 12
- Ningún usuario reportó el problema (detectado por alerta)

## Causa raíz
La fuente externa cambió su estructura HTML (clase .result-item → .item-result)
sin previo aviso. El parser usaba un selector estático sin fallback.

## Lecciones aprendidas
1. Los selectores estáticos son frágiles — agregar validación post-parse
2. No había alerta de "parser devuelve 0 resultados" (solo de "no inserts")
3. Una fuente no debería poder tumbar todo el scraper

## Acciones
| Acción | Dueño | Tracking |
|:-------|:------|:---------|
| Agregar validación: si parser devuelve 0 → alerta | Dev A | Ticket-456 |
| Aislar scrapers por fuente (Strangler Fig) | Dev B | Ticket-457 |
| Agregar healthcheck de estructura HTML semanal | Dev A | Ticket-458 |

## ¿Qué salió bien?
- La alerta funcionó (detectó el problema en 5 minutos)
- El feature flag permitió mitigar sin deploy
- El equipo se comunicó claro durante el incidente

## ¿Qué salió mal?
- El selector no tenía fallback
- El parser devuelve error en vez de warning + None
- No había aislamiento entre fuentes

## ¿Cómo evitamos que vuelva a pasar?
- Validación post-parse: si 0 resultados, alertá y no crashees
- Monitoreo de estructura HTML (comparar contra snapshot)
- Aislamiento: una fuente rota no afecta a las otras
```

### 6.3 Los 5 porqués

La técnica de los 5 porqués para encontrar causa raíz:

```
1. ¿Por qué el scraper no insertaba datos?
   → Porque el parser lanzaba AttributeError.

2. ¿Por qué el parser lanzaba AttributeError?
   → Porque el selector '.result-item' no existía en el HTML.

3. ¿Por qué no existia el selector?
   → Porque la fuente externa cambió su HTML.

4. ¿Por qué el cambio de HTML no se detectó antes?
   → Porque no había monitoreo de estructura HTML.

5. ¿Por qué no había monitoreo de estructura HTML?
   → Porque nunca consideramos que la fuente pudiera cambiar tan drasticamente.

Causa raíz: Falta de validación post-parse + falta de monitoreo de estructura.
```

---

## 7. 📈 SLOs, SLIs, SLAs

📖 **In English:** Senior engineers speak the language of reliability: Service Level Indicators (what you measure), Service Level Objectives (what you promise), Service Level Agreements (what you contract).

### 7.1 Definiciones

| Término | Qué es | Ejemplo |
| :-------- | :------- | :-------- |
| **SLI** (Indicator) | Lo que medís | Porcentaje de scrapers exitosos en la última hora |
| **SLO** (Objective) | Lo que te proponés | 99.5% de scrapers exitosos por mes |
| **SLA** (Agreement) | Lo que contrataste | 99.0% de uptime mensual, o crédito al cliente |

### 7.2 Para tu stack de scraping

```text
SLIs:
  - Tasa de scrapers exitosos (HTTP 200 + parse OK) / total
  - Latencia promedio por fuente
  - Tiempo desde que se detecta un cambio de HTML hasta que se actualiza el parser
  - Porcentaje de datos duplicados
  - Edad de los datos (cuánto hace que se scrapeó por última vez)

SLOs:
  - Tasa de scrapers exitosos: > 99.5% mensual
  - Latencia por fuente P99: < 10 segundos
  - Tiempo de detección de cambios estructurales: < 60 minutos
  - Datos duplicados: < 0.1%
  - Edad máxima de datos: 24 horas

SLAs:
  - Uptime del sistema de scraping: 99.0% mensual
  - Time to acknowledge incidente S1: 15 minutos
  - Time to resolve incidente S1: 2 horas
```

### 7.3 Error budget

> **Error budget = 100% - SLO.** Es la cantidad de fallos que "están permitidos".

Si tu SLO es 99.9%, tenés 0.1% de error budget. En un mes (~43,000 minutos), son ~43 minutos de caída permitidos.

**Lo que esto permite:** si tenés error budget, podés deployar con riesgo asumido. Si lo gastaste, parás los deploys hasta el próximo mes.

```text
"Tenemos 43 minutos de error budget este mes.
Ya gastamos 20. Nos quedan 23.
Si este deploy es riesgoso, esperamos al mes que viene."
```

---

## 8. 🛡️ Prevención

📖 **In English:** The best incident is the one that never happens. Prevention is not about avoiding all changes — it's about making failures visible before they become incidents.

### 8.1 Estrategias de prevención

| Estrategia | Qué previene | Cómo |
| :----------- | :------------- | :----- |
| **Monitoreo proactivo** | Incidentes no detectados | Alertas en métricas clave (scraper success rate, query latency) |
| **Chaos engineering** | Fallos inesperados | Simulá una fuente caída, una DB lenta, un timeout |
| **Deploy progresivo** | Regresiones masivas | Canary, blue-green, feature flags |
| **Testing** | Bugs en producción | Unit, integration, smoke tests post-deploy |
| **Runbooks** | Error humano en incidente | Playbooks documentados y probados |
| **Post-mortem** | Repetición del mismo incidente | Acciones correctivas traqueadas |

### 8.2 Healthchecks para el stack de scraping

```python
# Cada scraper expone un healthcheck
@scraper_app.get("/health")
def health():
    return {
        "status": "ok" if all_ok else "degraded",
        "last_successful_run": last_run.isoformat(),
        "sources_ok": len(healthy_sources),
        "sources_failing": len(failing_sources),
        "success_rate_1h": calculate_success_rate("1h"),
        "error_budget_remaining": error_budget_remaining(),
        "db_connection": db_pool.status(),
    }
```

### 8.3 Alerts que valen la pena

| Métrica | Umbral | Acción |
| :-------- | :------- | :------- |
| Tasa de éxito del scraper | < 95% en 5 minutos | P0 — Alguien revisa ya |
| Sin datos nuevos en N minutos | > 30 minutos sin inserts | P1 — Revisar logs |
| Latencia P99 > 30s | > 30 segundos | P2 — Revisar performance |
| Cambio de estructura HTML | Selector devuelve 0 > threshold | P2 — Actualizar parser |
| DB connection pool > 80% | > 80% en uso | P2 — Escalar pool o revisar leaks |

---

## 9. 🛠️ Herramientas

📖 **In English:** Senior engineers don't need expensive tools to run incident response. They need process, communication, and a few solid utilities.

### 9.1 Stack recomendado para el perfil

| Herramienta | Para qué | Alternativa gratuita |
| :------------ | :--------- | :--------------------- |
| **PagerDuty / Opsgenie** | On-call scheduling, alertas, escalado | Grafana On-Call |
| **Grafana** | Dashboards + alertas | Grafana (tiene free tier) |
| **Prometheus** | Métricas, alerting rules | Prometheus (open source) |
| **Loki / ELK** | Logs centralizados | Loki + Grafana |
| **Slack / Teams** | Comunicación en incidente | Slack (free) |
| **Statuspage** | Comunicación externa | GitHub Pages manual |

### 9.2 Lo que un Senior arma en cualquier proyecto

```text
1. Healthcheck endpoint (/health) en cada servicio
2. Métricas exportadas (Prometheus): success rate, latency, error count
3. Dashboard en Grafana con las métricas clave
4. Alertas para los umbrales críticos (sin datos nuevos, tasa de error alta)
5. Logs estructurados (JSON) con correlation_id
6. Playbook documentado para incidentes comunes
7. Canal de Slack dedicado (#incidentes) para comunicación
```

---

## 10. 🎤 En la entrevista — Cómo responder preguntas de incident response

📖 **In English:** Incident response questions test your composure under pressure, not your technical knowledge. They want to see you stay calm and follow a process.

### 10.1 Qué evalúan realmente

| Señal | Lo que muestra |
| :------ | :--------------- |
| **Mantenés la calma** | No entrás en pánico. El incidente es un problema técnico, no una catástrofe. |
| **Priorizás mitigación sobre diagnóstico** | Primero detenés el daño, después investigás. |
| **Comunicás claro** | No usás jerga técnica con stakeholders. |
| **Tenés un proceso** | No improvisás. Seguís un ciclo: detect, triage, mitigate, resolve, learn. |
| **Aprendés del incidente** | Mencionás post-mortem, acciones preventivas, mejora continua. |

### 10.2 Estructura de respuesta

```text
"Si el scraper de producción deja de insertar datos:

1. **Detectar:** Lo primero es confirmar que es un incidente real.
   Reviso la alerta, verifico que no sea un falso positivo.
   Si es real, declaro el incidente y comunico.

2. **Triage:** Determino severidad.
   ¿Una fuente o todas? ¿Hay pérdida de datos? ¿Usuarios afectados?
   Si es S1, escalo inmediatamente.

3. **Mitigar:** No intento arreglar la causa raíz todavía.
   Primero detengo el daño — rollback si es un deploy reciente,
   feature flag si es una feature específica, failover si hay redundancia.

4. **Resolver:** Una vez mitigado, investigo la causa raíz.
   Reviso logs, métricas, cambios recientes.
   Aplico debugging methodology: hipótesis → experimento → conclusión.

5. **Aprender:** Post-mortem sin culpa.
   ¿Qué salió bien? ¿Qué salió mal? ¿Cómo evitamos que vuelva a pasar?
   Acciones correctivas con dueño y tracking.

Lo más importante: comunicación constante con stakeholders
sin entrar en detalles técnicos innecesarios."
```

### 10.3 Pregunta trampa común

> **"Son las 3 AM y te llama el monitoring porque el scraper está fallando. ¿Qué hacés?"**

Respuesta Mid:
> "Me conecto a la VPN, reviso los logs, y trato de arreglarlo."

Respuesta Senior:
> "Primero evalúo la severidad.
>
> - ¿Es S4 (un error menor en una fuente no crítica)? → Lo loggeo y lo veo mañana.
> - ¿Es S1 (scraper completamente caído, datos críticos no se están procesando)? → Me conecto.
>
> Si es S1: me conecto, confirmo el incidente, comunico al equipo.
> Aplico el playbook de 'scraper caído':
>
> - Reviso logs de los últimos 10 minutos
> - Verifico conectividad a DB y fuentes
> - Si es un deploy reciente, hago rollback
>
> La clave: no codeo fixes a las 3 AM.
> A las 3 AM solo mitigo (rollback, feature flag, restart).
> El fix permanente lo hago de día, con el equipo, y con tests."

```

---

## 🔍 Resumen Ejecutivo

```text
┌──────────────────────────────────────────────────────────────┐
│            INCIDENT RESPONSE EN 30 SEGUNDOS                   │
├──────────────────────────────────────────────────────────────┤
│ 1. Detect → Triage → Mitigate → Resolve → Learn              │
│ 2. Severidad: no todo es S1                                  │
│ 3. Mitigación ≠ Fix permanente                               │
│ 4. Comunicá claro y constante con stakeholders               │
│ 5. Post-mortem sin culpa → mejora sistémica                  │
│ 6. SLOs, SLIs, SLAs → el lenguaje de confiabilidad           │
│ 7. Prevención: monitoreo, playbooks, chaos engineering       │
└──────────────────────────────────────────────────────────────┘
```

| Fase | Objetivo | Una línea |
| :----- | :--------- | :---------- |
| **Detect** | Enterarte antes que el usuario | Alertas proactivas en métricas clave |
| **Triage** | Saber si es grave | Severidad, alcance, escalado |
| **Mitigate** | Detener el daño | Rollback, feature flag, failover |
| **Resolve** | Arreglar causa raíz | Debugging metódico |
| **Learn** | Que no vuelva a pasar | Post-mortem sin culpa + acciones |

---

*Compañero de teoría de Debugging Methodology (20-debugging-methodology.md) y Operations & Security (15-operations-security.md). El incident response completa el tridente operativo que un Senior necesita.*
