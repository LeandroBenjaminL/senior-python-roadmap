# ⚡ Evaluación: Performance Debugging — Python + DB + K8s

> **Tipo:** Debugging de Performance
> **Duración estimada:** 40-50 minutos
> **Evalúa:** Capacidad de diagnosticar problemas de performance en todo el stack (app, DB, infraestructura)
> **Modalidad:** 3 escenarios de debugging con pistas limitadas

---

## 📋 Instrucciones

Para cada escenario:

1. **Identificá los síntomas** (qué es anormal y qué no)
2. **Formulá hipótesis** de la causa raíz
3. **Proponé qué medirías** para confirmar la hipótesis
4. **Propone la solución** con trade-offs

**Criterios de evaluación:**

| Criterio | Peso | Lo que buscamos |
| :--------- | :----: | :---------------- |
| Diagnóstico | 30% | No salta a soluciones — primero entiende qué está pasando |
| Hipótesis priorizadas | 25% | Ordena hipótesis por probabilidad, no por preferencia |
| Mediciones propuestas | 25% | Sabe QUÉ medir y CÓMO (no solo "mirá los logs") |
| Solución + trade-offs | 20% | Propone fix con impacto entendido |

---

## 📝 Escenario 1: El scraper se durmió

### Contexto

Tu scraper distribuido venía procesando ~50,000 URLs/día sin problemas. Desde hace 3 días, el throughput cayó a ~12,000 URLs/día. No hubo deploys. No hubo cambios en las fuentes. Los workers no crashean.

Datos disponibles:

```
# Métricas (Prometheus)
Throughput diario: 50,000 → 12,000
Workers activos: 20 (siempre)
CPU promedio: 15% (era 25%)
Memory promedio: 2.5 GB / 4 GB (era 3 GB)
Consumer lag (Kafka): 0 (siempre al día)

# Logs de un worker típico
2026-07-15 10:00:01 URL-001 descargada en 2.1s
2026-07-15 10:00:03 URL-002 descargada en 1.8s
2026-07-15 10:00:05 URL-003 descargada en 15.3s  ← más lento
2026-07-15 10:00:07 URL-004 descargada en 1.9s
2026-07-15 10:00:09 URL-005 descargada en 18.7s  ← más lento
...
(alternando: ~2s y ~16s)

# Logs de inserción DB
INSERT promedio: 45ms (era 10ms)
Timeouts de conexión: 2% (era 0%)
```

**Preguntas:**

1. ¿Cuál es el problema más probable vs otras hipótesis?
2. ¿Qué medirías para confirmar?
3. ¿Cómo lo solucionarías?

<details>
<summary>🔍 Resolución posible</summary>

### 1. Diagnóstico

**Patrón clave:** URLs que tardan ~2s (normal) intercaladas con URLs que tardan ~15s. El patrón no es aleatorio — es sistemático.

**Hipótesis priorizadas:**

| # | Hipótesis | Evidencia | Probabilidad |
| :-- | :---------- | :---------- | :------------: |
| 1 | **Rate limiting de fuentes** | Algunas URLs tardan más = esas fuentes tienen rate limiting | 🔴🔴🔴 MUY PROBABLE |
| 2 | **Contención de red (ancho de banda)** | Todas las URLs lentas al mismo tiempo | 🟡 POCO PROBABLE (el patrón es alternado) |
| 3 | **TCP connection pool exhaustion** | Timeouts y conexiones lentas | 🟡 POSIBLE |
| 4 | **Problema de DNS** | Todas las conexiones afectadas | 🟢 NO (solo algunas) |

**Confirmación:**

La alternancia de ~2s / ~15s sugiere **rate limiting por IP**. El scraper tiene una sola IP de salida. Cuando hace requests rápidas, empieza a recibir 429 o le meten delay. Cuando "descansa" (la request de ~2s), la siguiente rápida pasa porque el rate limit se reseteó.

**Para confirmar:**

- Agregar header `X-RateLimit-Remaining` / `Retry-After` al log
- Ver si todas las URLs "lentas" reciben HTTP 429 antes del delay
- Comparar IPs de salida — si hay una sola IP, confirmado

### 2. Solución

**Opción A — Rotar IPs (recomendada):**

- Pasar por un pool de proxies residenciales
- Distribuir requests entre 10-20 IPs
- Cada IP hace menos requests por minuto
- **Trade-off:** costo adicional (~$100-300/mes)

**Opción B — Respetar rate limits:**

- Leer `Retry-After` header y esperar
- Agregar jitter aleatorio entre requests
- **Trade-off:** más lento pero sin costo extra

**Opción C — Paralelizar más:**

- Si el rate limit es por IP, paralelizar no ayuda (la IP se satura más rápido)
- **No recomendado**

**Decisión:** Opción B primero (0 costo, implementación rápida) + Opción A si el negocio requiere más velocidad.
</details>

---

## 📝 Escenario 2: La DB se ahoga

### Contexto

Cada noche, el scraper procesa los datos del día y hace un MERGE masivo en SQL Server (~500,000 registros). Hace 2 semanas que este proceso nocturno se volvió **3x más lento**. El scraper diurno funciona bien.

Datos disponibles:

```sql
-- Wait stats de SQL Server durante el batch nocturno
-- (ordenado por wait_time)
wait_type        wait_time_ms    wait_count    %_total
--------------   -------------   -----------   -------
LCK_M_U          1,250,000       12,000        45%     ← Lock en UPDATE
PAGEIOLATCH_SH   850,000         8,500         30%     ← Page reads lentas
WRITELOG         350,000         3,200         12%     ← Log writes
SOS_SCHEDULER_YIELD 120,000      5,000          4%     ← CPU pressure
OTROS            300,000         --             9%

-- Stats de tabla
SELECT 
    OBJECT_NAME = 'ScrapedData',
    index_name = 'IX_fuente_id_is_current',
    avg_fragmentation = 67.5,  -- 67.5%!
    page_count = 45,000,
    avg_page_space_used = 72
```

Además, hay un nuevo feature: desde hace 2 semanas, un proceso de data science hace consultas analíticas sobre la misma tabla mientras corre el batch.

**Preguntas:**

1. ¿Qué causa el slowdown? (múltiples factores)
2. ¿Qué fix aplicás primero? ¿Por qué ese orden?
3. ¿Cómo evitás que vuelva a pasar?

<details>
<summary>🔍 Resolución posible</summary>

### 1. Diagnóstico

**Problemas identificados (3, en orden de impacto):**

| # | Problema | Evidencia |
|:--|:---------|:----------|
| 1 | **Contención de locks** (LCK_M_U = 45%) | El batch UPDATE compite con las consultas analíticas de data science |
| 2 | **Fragmentación de índice** (67.5%) | PAGEIOLATCH_SH = 30% — el índice está fragmentado, las lecturas son lentas |
| 3 | **Log pressure** (WRITELOG = 12%) | El MERGE masivo genera mucho log — espera a que se escriba |

**Hipótesis:** Las consultas analíticas de data science empezaron hace 2 semanas y lockean la tabla para lecturas largas, bloqueando los UPDATE del MERGE nocturno. La fragmentación agrava todo.

### 2. Fix en orden

**Fix inmediato (hoy):**

1. **Snapshot isolation** o `READ COMMITTED SNAPSHOT` — las consultas leen sin bloquear los writes
2. **Reorganizar índice** con fragmentación > 67% — REBUILD, no REORGANIZE

```sql
ALTER DATABASE ScraperDB SET READ_COMMITTED_SNAPSHOT ON;
ALTER INDEX IX_fuente_id_is_current ON ScrapedData REBUILD;
```

**Fix mediano (esta semana):**

- Separar batch nocturno de consultas analíticas: data science usa una **réplica de solo lectura**
- O al menos programar las consultas analíticas **antes** o **después** del batch

**Fix largo:**

- Particionar `ScrapedData` por mes — el batch solo toca el partition activo, data science consulta partitions históricas
- Considerar CQRS: tabla operativa para writes + tabla analítica denormalizada para reads

### 3. Prevención

- **Monitoreo de wait stats** en alerta: si LCK_M_U supera 20%, notificar
- **Índices con fillfactor** adecuado para merges diarios (fillfactor = 80% para dejar espacio)
- **Documentar y comunicar** ventanas de mantenimiento a data science
- **Query store** habilitado para detectar regresiones

</details>

---

## 📝 Escenario 3: El scheduler se traba

### Contexto

Tu scraper corre en K8s. Cada worker es un pod que toma URLs de una cola RabbitMQ. Los workers están en un `Deployment` con 20 réplicas. Desde ayer, algunos pods están inactivos sin procesar URLs.

Datos disponibles:

```
# kubectl describe pod worker-5
Events:
  Type     Reason     Age    Message
  ----     ------     ----   -------
  Normal   Pulled     10m    Container image already present
  Normal   Created    10m    Created container
  Normal   Started    10m    Started container
  Warning  OOMKilling 5m     Memory cgroup out of memory

# kubectl top pod
NAME        CPU(cores)   MEMORY(bytes)
worker-1    230m         350Mi
worker-2    180m         300Mi
worker-3    50m          1800Mi       ← memory alta, CPU baja
worker-4    210m         280Mi
worker-5    10m          50Mi         ← OOM killed, reiniciando
worker-6    190m         310Mi

# Logs worker-3 (el de memory alta)
10:00:01 INFO  Starting URL: https://api.gobierno.gob.ar/datos
10:00:02 INFO  Response received (2.3 MB JSON)
10:00:03 INFO  Parsing JSON...
10:00:05 INFO  Inserting 12,500 records...
10:00:15 INFO  Insert complete
10:00:16 INFO  Starting URL: https://api.gobierno.gob.ar/datos
          ↑ MISMA URL que antes
10:00:17 INFO  Response received (2.3 MB JSON)
10:00:18 INFO  Parsing JSON...
...

# Config de recursos
resources:
  requests:
    memory: "256Mi"
    cpu: "100m"
  limits:
    memory: "512Mi"
    cpu: "500m"
```

**Preguntas:**

1. ¿Qué está pasando con worker-3 y worker-5?
2. ¿Por qué worker-3 está procesando la misma URL repetidamente?
3. ¿Cómo lo solucionás?

<details>
<summary>🔍 Resolución posible</summary>

### 1. Diagnóstico

**Worker-5 (OOMKilled):**

- `limits.memory: 512Mi` — procesar un JSON de 2.3 MB de un API gubernamental que devuelve 12,500 registros
- El parser + la estructura de datos en Python ocupan más de 512 MB
- El pod crashea, K8s lo reinicia, vuelve a tomar la misma URL de la cola, vuelve a crashear → ciclo infinito

**Worker-3 (memory alta, CPU baja):**

- Tiene 1.8 GB de RAM consumida pero solo 50m CPU = está **reteniendo memoria** pero no procesando activamente
- Está atorado en GC o swap
- Procesa la MISMA URL repetidamente — significa que la URL no se está marcando como procesada exitosamente

**Ambos workers procesan la misma URL:** la cola RabbitMQ entrega la URL, el worker la procesa pero **crasea/posterga** antes de hacer ACK → RabbitMQ re-encola → otro worker la toma → loop.

### 2. Hipótesis raíz

**La fuente `api.gobierno.gob.ar` devuelve 2.3 MB JSON que se parsea en 12,500 registros.**

- La memory limit de 512 MB es insuficiente para procesar esta fuente
- Cuando un worker toma esta URL, o crashea (OOM) o se queda pegado con GC si tiene más memoria
- La URL nunca se marca como procesada exitosamente → RabbitMQ la re-encola

### 3. Solución

**Inmediato:**

1. **Aumentar memory limits** para workers que procesan fuentes pesadas

   ```yaml
   resources:
     requests:
       memory: "512Mi"
       cpu: "100m"
     limits:
       memory: "1Gi"
       cpu: "500m"
   ```

2. **Streaming parsing** para JSON grandes — no cargar 2.3 MB en memoria, parsear por chunks usando `ijson` en vez de `json.loads()`

3. **ACK antes de procesar** — marcar en una cola separada que la URL está "en proceso" con TTL. Si el worker crashea, después de N minutos otro worker la retoma.

**Estructural:**

1. **Per-fuente resource profiles** — las fuentes grandes (API de gobierno) necesitan más memoria, las chicas (RSS) menos. Un worker con recursos fijos para todas no funciona.

2. **Separar colas por peso:** cola "heavy" para fuentes grandes, cola "light" para fuentes chicas. Workers con distintos resource profiles.

**Trade-off:** Separar colas agrega complejidad (dos tipos de workers) pero no desperdicia recursos (los workers heavy no están reservados para fuentes chicas). Alternativa más simple: darle a todos los workers 1 GB y listo — desperdicio aceptable para 20 pods.
</details>

---

## 📊 Rúbrica de autoevaluación

| Nivel | Escenario 1 | Escenario 2 | Escenario 3 |
| :------ | :------------ | :------------ | :------------ |
| 🟢 **Senior** | Identifica rate limiting por patrón de alternancia. Propone quick fix + structural fix con trade-offs. | Identifica lock contention + fragmentación. Ordena fixes por impacto. | Identifica OOM + re-encolado. Propone streaming + resource profiles. |
| 🟡 **Mid** | Hipótesis correcta pero sin evidencia de patrones. Propone solo un fix. | Encuentra fragmentación pero no lock contention. | Encuentra OOM pero no el ciclo de re-encolado. |
| 🔴 **Junior** | Propone "reiniciar" o "comprar más servidores". | Propone rebuild de índices sin entender el contexto de data science. | Propone aumentar memoria sin entender por qué la misma URL se repite. |

---

*Complementa la teoría de Debugging Methodology (20-debugging-methodology.md), SQL Server (02-sql-server.md), Docker/K8s (03-docker-k8s-argo.md) y Python Avanzado (09-python-avanzado.md).*
