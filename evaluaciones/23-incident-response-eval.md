# 🚨 Evaluación: Incident Response Simulation

> **Tipo:** Simulación de Incidente
> **Duración estimada:** 30-45 minutos
> **Evalúa:** Capacidad de responder bajo presión, priorizar, comunicar, y aprender de incidentes
> **Modalidad:** Leé el escenario y respondé las preguntas en orden. Simulá que es un incidente real.

---

## 📋 Instrucciones

Vas a recibir información sobre un incidente en progreso. La información llega de a partes, como en un incidente real.

**Reglas:**

1. Respondé cada fase antes de pasar a la siguiente
2. No avances hasta haber respondido — en un incidente real no tenés información futura
3. Pensá en voz alta (escribí tu proceso, no solo tu conclusión)

**Criterios de evaluación:**

| Criterio | Peso | Lo que buscamos |
| :--------- | :----: | :---------------- |
| Priorización | 25% | Mitigás antes de diagnosticar |
| Comunicación | 25% | Comunicás claro y en el momento adecuado |
| Proceso metódico | 25% | Seguís un ciclo (detect → triage → mitigate → resolve → learn) |
| Post-mortem | 25% | Encontrás causa raíz y proponés acciones preventivas |

---

## 🚨 Fase 1: Detección

Son las **2:30 AM**. Te suena el teléfono. Es la alerta del scraper de producción.

**Alerta:**

```
🔥 CRITICAL: No se insertaron datos nuevos en los últimos 30 minutos
Servicio: Scraper-Produccion
Fuentes afectadas: TODAS
Última inserción: 2026-07-15 02:00:03 UTC
```

### Preguntas Fase 1

1. **¿Cuál es tu primera acción?** (¿Revisás algo? ¿Llamás a alguien? ¿Te volvés a dormir?)
2. **¿Qué información necesitás para determinar severidad?**
3. **¿Cómo comunicás que estás investigando?** (¿A quién, por qué medio, qué decís?)

*Respondé antes de avanzar a Fase 2.*

<details>
<summary>📋 Posible respuesta Fase 1</summary>

### Lo que un Senior haría

1. **Primera acción:** Confirmar que la alerta no es un falso positivo. Revisar el dashboard de Grafana: ¿las métricas muestran 0 inserts? Si es real → declarar incidente.

2. **Severidad:** Sin datos nuevos por 30 minutos, todas las fuentes afectadas → **S1 (Crítico)**. Si los datos son time-critical (clientes esperan datos frescos), es P0.

3. **Comunicación:** Si es S1, comunicar al equipo:
   - Slack: `#incidentes`: "🛑 INCIDENTE S1 — Scraper producción sin inserts desde las 02:00 UTC. Investigando. Próxima actualización en 15 min."
   - Si hay acuerdo de SLA que requiere llamada, llamar al backup on-call.

**Qué NO hacer:** Empezar a debuggear sin comunicar. Si descubrís algo y nadie sabe que estás trabajando, perdés tiempo valioso.
</details>

---

## 🚨 Fase 2: Triage

Te conectás a la VPN y revisás el sistema. Esto es lo que encontrás:

**Logs del scraper (últimos 30 min):**

```
[02:00:01] INFO - Scraper iniciado. 15 fuentes a procesar.
[02:00:02] INFO - Procesando fuente: Boletín Oficial Nacional
[02:00:03] INFO - HTTP 200 OK - https://boletin.ejemplo.gob.ar
[02:00:03] INFO - Parsing HTML...
[02:00:05] INFO - 250 registros encontrados
[02:00:05] INFO - Insertando en DB...
[02:00:05] ERROR - Connection refused: connect to prod-db:1433
[02:00:05] ERROR - Error insertando registros: connection refused
[02:00:05] INFO - Reintentando (1/3)...
[02:00:10] ERROR - Connection refused: connect to prod-db:1433
[02:00:10] INFO - Reintentando (2/3)...
[02:00:15] ERROR - Connection refused: connect to prod-db:1433
[02:00:15] INFO - Reintentando (3/3)...
[02:00:20] ERROR - Connection refused: connect to prod-db:1433
[02:00:20] WARN - Máximos reintentos alcanzados. Abortando fuente.
[02:00:20] INFO - Continuando con siguiente fuente...
```

Y el patrón se repite para las 15 fuentes: **Connection refused a la DB**.

Revisás la DB:

```bash
$ ping prod-db
Request timeout for icmp_seq 0
Request timeout for icmp_seq 1

$ kubectl get pods -n database
NAME                     READY   STATUS    RESTARTS
sql-server-pod-0         0/1     Pending   0

$ kubectl describe pod sql-server-pod-0
...
Events:
  - Warning: FailedScheduling  - 0/4 nodes are available: 4 Insufficient memory.
```

### Preguntas Fase 2

1. **¿Cuál es la causa inmediata?** (¿Qué está pasando ahora?)
2. **¿Cuál es la severidad actualizada?**
3. **¿Qué opciones de mitigación tenés?** (No arreglar la DB — mitigar)
4. **¿Comunicarías algo ahora? ¿A quién?**

*Respondé antes de avanzar a Fase 3.*

<details>
<summary>📋 Posible respuesta Fase 2</summary>

### Análisis

**Causa inmediata:** El pod de SQL Server no está corriendo porque no hay nodo con suficiente memoria disponible. El scraper no puede insertar datos — está atrapado en un loop de reintentos.

**Severidad:** Confirmado S1 + P0. Sin DB, el scraper no funciona. No hay workaround sin restaurar la DB.

**Opciones de mitigación (orden de prioridad):**

1. **Liberar memoria:** ¿Hay pods no esenciales que se puedan eliminar? (dev/staging pods, jobs completados)
2. **Aumentar recursos del cluster:** Si es cloud, agregar un nodo más grande o un nodo adicional
3. **Failover:** Si hay réplica en otra región o servidor, redirigir
4. **Scraper a file:** Como último recurso, configurar el scraper para que guarde los resultados en archivos locales (S3, disco) hasta que la DB vuelva

**Mitigación elegida:** Primero, ver si podemos liberar memoria eliminando pods no críticos. Si no alcanza, escalar el cluster (agregar nodo). El scraper no puede funcionar sin DB, así que o arreglamos la DB o detenemos el scraper hasta que vuelva.

**Comunicación:**

- "🛑 S1 — SQL Server caído por falta de memoria en el cluster. Scraper detenido. Evaluando opciones: 1) liberar memoria 2) escalar nodo. Próxima actualización en 10 min."

</details>

---

## 🚨 Fase 3: Mitigación

Lográs liberar memoria eliminando pods de staging y la DB vuelve a levantarse.

```bash
$ kubectl get pods -n database
NAME                     READY   STATUS    RESTARTS
sql-server-pod-0         1/1     Running   1
```

El scraper se reconnecta y empieza a procesar de nuevo. Pero hay **~45 minutos de datos perdidos** (las URLs que deberían haberse scrapeado entre las 02:00 y las 02:45).

### Preguntas Fase 3

1. **¿Cómo recuperás los datos perdidos?** (¿Se pueden recuperar automáticamente? ¿Hay que hacer algo manual?)
2. **¿El fix que hiciste (eliminar pods de staging) es el fix permanente?**
3. **¿Qué comunicación das ahora?** (Actualización del estado)

*Respondé antes de avanzar a Fase 4.*

<details>
<summary>📋 Posible respuesta Fase 3</summary>

### Recuperación

1. **Datos perdidos:** Las URLs que no se scrapearon no se perdieron — solo no se procesaron. El scraper puede reprocesarlas si el scheduler las vuelve a encolar. Si el scraper no tiene cola de reintentos, habría que trigger manual o esperar al próximo ciclo.
2. **Verificar si hay duplicados:** Cuando el scraper vuelva, puede intentar insertar datos que ya existen. Asegurarse de que el MERGE esté bien configurado.

**Fix permanente:** Eliminar pods de staging NO es el fix permanente. Es la mitigación. El fix permanente es:

- Agregar resource limits/requests a TODOS los pods para que no consuman más de lo debido
- Configurar pod priority classes para que los pods de producción tengan prioridad sobre staging
- Configurar cluster autoscaling para agregar nodos cuando sea necesario
- Alertar cuando la memoria del cluster supere el 80%

**Comunicación:**

- "✅ MITIGADO — DB restaurada. Scraper reprocesando. Causa raíz: cluster sin memoria por pods de staging sin limits. Fix permanente: agregar resource limits + priority classes + cluster autoscaling. Post-mortem mañana 10:00 AM."

</details>

---

## 🚨 Fase 4: Post-mortem

El incidente está resuelto. Ahora escribí el post-mortem.

### Datos para el post-mortem

- **Inicio:** 2026-07-15 02:00 UTC
- **Mitigación:** 02:45 UTC
- **Resolución completa:** 03:00 UTC
- **Duración total:** 60 minutos
- **Impacto:** 15 fuentes no procesadas, ~3,750 registros no insertados (recuperables en próximo ciclo)
- **Usuarios afectados:** Ninguno directo (sistema interno), pero dashboards con datos des冻 45 minutos
- **Causa inmediata:** Pod de SQL Server no scheduleable por falta de memoria
- **Causa raíz:** Pods de staging sin resource limits consumieron toda la memoria del cluster

### Escribí el post-mortem

Usá este template:

```markdown
# Post-mortem: INC-2026-07-15

## Resumen
[Una línea: qué pasó, impacto, duración]

## Línea de tiempo
[Minuto a minuto: detección → triage → mitigación → resolución]

## Impacto
[Qué y cuánto se afectó]

## Causa raíz
[Por qué pasó — 5 porqués]

## Lecciones aprendidas
[Qué aprendimos]

## Acciones
| Acción | Dueño | Priority |
|:-------|:------|:---------|
| [Acción 1] | [Quién] | P0/P1/P2 |
| [Acción 2] | [Quién] | P0/P1/P2 |

## ¿Qué salió bien?
[Cosas que funcionaron]

## ¿Qué salió mal?
[Cosas que no funcionaron]
```

<details>
<summary>📋 Posible respuesta Fase 4</summary>

```markdown
# Post-mortem: INC-2026-07-15

## Resumen
El scraper de producción estuvo caído 45 minutos porque el pod de SQL Server
no pudo schedule por falta de memoria en el cluster. La causa raíz fue que
pods de staging no tenían resource limits y consumieron toda la memoria disponible.

## Línea de tiempo
- 02:00 — Alerta de "no new data" se dispara
- 02:30 — On-call notificado (delay porque alerta tardó 30 min en escalar)
- 02:32 — Conexión a VPN, revisión de dashboards
- 02:35 — Diagnóstico: DB caída por falta de memoria
- 02:40 — Mitigación: eliminar pods de staging para liberar memoria
- 02:45 — DB vuelve a estar online, scraper reanuda
- 03:00 — Todas las fuentes procesadas, incidente cerrado

## Impacto
- 45 minutos sin procesar datos
- ~3,750 registros no insertados (recuperados en ciclo normal)
- Ningún usuario externo afectado (sistema interno)
- Dashboard de operaciones desactualizado 45 min

## Causa raíz (5 porqués)
1. ¿Por qué el scraper dejó de insertar? → DB caída
2. ¿Por qué la DB se cayó? → Pod no scheduleable
3. ¿Por qué no scheduleable? → Sin memoria en el cluster
4. ¿Por qué sin memoria? → Pods de staging consumieron toda la RAM
5. ¿Por qué los pods de staging no tenían limits? → Nunca se configuraron → **Causa raíz**

## Lecciones aprendidas
1. Los resource limits NO son opcionales — todos los pods deben tener requests y limits
2. Staging y producción en el mismo cluster es riesgoso sin isolation
3. La alerta tardó 30 min en escalar al on-call — revisar threshold
4. El scraper debería tener un modo "emergency file output" para cuando la DB está caída

## Acciones
| Acción | Dueño | Priority |
|:-------|:------|:---------|
| Agregar resource limits a TODOS los pods | Infra | P0 — Esta semana |
| Configurar priority classes (prod > staging) | Infra | P0 — Esta semana |
| Separar clusters de staging y producción | Infra | P1 — Próximo sprint |
| Reducir threshold de alerta "no new data" a 15 min | Dev | P1 — Esta semana |
| Agregar modo file output como fallback del scraper | Dev | P2 — Próximo sprint |

## ¿Qué salió bien?
- La alerta funcionó y llegó al on-call
- El equipo sabía cómo liberar memoria rápido
- No hubo pérdida permanente de datos

## ¿Qué salió mal?
- Staging y producción compartían cluster sin isolation
- No había resource limits en pods de staging
- La alerta tardó 30 min en llegar (threshold muy alto)
- El scraper no tenía fallback para cuando la DB está caída
```

</details>

---

## 📊 Rúbrica de autoevaluación

| Nivel | Señales |
| :------ | :-------- |
| 🟢 **Senior** | Mitiga antes de diagnosticar, comunica en cada fase, post-mortem sin culpa con acciones concretas, identifica causas sistémicas |
| 🟡 **Mid** | Prioriza bien pero comunicación tardía o incompleta, post-mortem encuentra causa inmediata pero no raíz |
| 🔴 **Junior** | Intenta arreglar antes de mitigar, no comunica, post-mortem superficial sin acciones |

---

*Esta evaluación complementa la teoría de Incident Response (22-incident-response-playbook.md) y Debugging Methodology (20-debugging-methodology.md).*
