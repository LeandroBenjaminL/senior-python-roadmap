# 🔭 Observabilidad

> Monitoreo clásico te dice "esto está roto". Observabilidad te deja preguntarle al sistema
> **por qué** está roto, incluso para estados que no anticipaste.
>
> Acá cubrimos logging estructurado, métricas Prometheus, dashboards Grafana,
> logs centralizados con Loki, y alertas.
>
> **Peso en entrevista:** 🟡 Medio-alto. No te hacen 10 preguntas de observabilidad,
> pero si mencionás correlation IDs o métricas custom en la respuesta correcta, marcás diferencia.

---

## 📖 Tabla de contenidos

| # | Sección | Qué te llevás |
| --- | --------- | --------------- |
| 1 | Logging estructurado | structlog, niveles, JSON logs, correlation IDs |
| 2 | Métricas Prometheus | Counter, Histogram, Gauge; métricas para scrapers |
| 3 | Grafana | Dashboards para scraping, paneles clave |
| 4 | Loki | Recolección de logs, query por labels |
| 5 | Alertas | Reglas Prometheus, Alertmanager, umbrales |
| 6 | Health endpoints | /health, /ready, /metrics |
| 7 | OpenTelemetry (opcional) | Tracing distribuido, Jaeger |
| 8 | En la entrevista | Lo que suma puntos |

---

## 1. 📝 Logging estructurado

📖 **In English:** Structured logging outputs logs as JSON instead of plain text. Each log entry has fields: timestamp, level, message, module, and any custom context. This makes logs searchable and machine-parseable.


### 1.1 Niveles de log (recordatorio)

| Nivel | Para qué | Ejemplo |
| :------ | :--------- | :-------- |
| `DEBUG` | Detalles finos, solo development | Valores de variables, selectores que usa |
| `INFO` | Eventos normales de negocio | "Scraper empezó", "50 filas extraídas" |
| `WARNING` | Algo raro pasó, pero seguimos | "Estructura cambió, usando fallback", "429 recibido" |
| `ERROR` | Falló una operación, no podemos seguir | "Timeout en request", "DB connection lost" |
| `CRITICAL` | Se incendió todo, abortar | "No se pudo conectar a la DB después de 5 intentos" |

### 1.2 structlog — logs como JSON

```python
import structlog

# Configuración (una vez al inicio de la app)
structlog.configure(
    processors=[
        structlog.stdlib.filter_by_level,
        structlog.stdlib.add_log_level,
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.JSONRenderer()       # ← salida JSON
    ],
    wrapper_class=structlog.stdlib.BoundLogger,
    context_class=dict,
    logger_factory=structlog.PrintLoggerFactory(),
    cache_logger_on_first_use=True,
)

logger = structlog.get_logger()

# Uso: cada argumento keyword se convierte en campo JSON
logger.info("scrapeo.iniciado", fuente="boletin", url="https://boletinoficial.gob.ar", pagina=1)
logger.error("scrapeo.error", fuente="boletin", error="timeout", intento=3)

# Output:
# {"event": "scrapeo.iniciado", "level": "info", "timestamp": "2026-07-08T10:00:00",
#  "fuente": "boletin", "url": "https://boletinoficial.gob.ar", "pagina": 1}
```

**¿Por qué JSON?** Porque Loki, Datadog, Elasticsearch, y cualquier sistema de logs moderno parsea JSON automáticamente. Podés filtrar por `fuente="boletin"`, agrupar por `intento`, etc.

### 1.3 Correlation ID (trace ID)

Para rastrear una operación a través de múltiples servicios/scrapers/workers:

```python
import uuid
import structlog

class CorrelationIDMiddleware:
    """Agrega un correlation_id a cada request/operación."""
    def __init__(self):
        self._local = structlog.threadlocal.wrap_dict(dict)

    def __enter__(self):
        self.correlation_id = str(uuid.uuid4())[:8]
        self._local["correlation_id"] = self.correlation_id
        return self.correlation_id

    def __exit__(self, *args):
        self._local.clear()

# Uso: cada ejecución de scraper tiene su propio ID
with CorrelationIDMiddleware() as cid:
    logger.info("scrapeo.iniciado")   # → incluye "correlation_id": "a1b2c3d4"
    try:
        data = await fetch_url(url)    # si fetch_url también loguea, usa el mismo cid
        logger.info("scrapeo.exit", filas=len(data))
    except Exception as e:
        logger.error("scrapeo.error", error=str(e))
```

**En producción:** cuando un scraper falla, buscás en Loki `{correlation_id="a1b2c3d4"}` y ves TODOS los logs de esa ejecución, desde el trigger hasta el error.

### 1.4 Logging con contexto enriquecido

```python
# structlog permite "bindear" contexto que se agrega automáticamente
log = logger.bind(fuente="boletin", modulo="parsing")
log.info("iniciando_parseo", tamano_html=102400)
# → {"event": "iniciando_parseo", "fuente": "boletin", "modulo": "parsing", "tamano_html": 102400}

log = log.unbind("modulo")
# → saca "modulo" del contexto
```

### 1.5 Estrategia de logging para scraping

| Evento | Nivel | Campos |
| :------- | :------ | :------- |
| Worker arranca | INFO | `worker_id`, `fuente` |
| Request HTTP enviado | DEBUG | `url`, `metodo`, `proxy` |
| Request exitoso | DEBUG | `url`, `status_code`, `duracion_ms` |
| Timeout / 429 / error | WARNING | `url`, `status_code`, `intento` |
| Datos parseados | INFO | `fuente`, `filas`, `campos` |
| Dato inválido (no pasa Pydantic) | WARNING | `fuente`, `campo`, `valor` |
| DB insert exitoso | DEBUG | `tabla`, `filas_afectadas` |
| DB insert falló | ERROR | `tabla`, `error`, `query` |
| Scraper terminó | INFO | `fuente`, `total_ok`, `total_error`, `duracion_total` |

---

## 2. 📊 Métricas Prometheus

📖 **In English:** Prometheus collects metrics via HTTP endpoints. Metric types: counter (increasing count), gauge (up/down value), histogram (distribution of values), summary (quantiles). Scrapers expose metrics at /metrics.


### 2.1 Conceptos base

Prometheus recolecta métricas haciendo HTTP a los endpoints `/metrics` de cada servicio.

```python
# Instalación: pip install prometheus-client
from prometheus_client import start_http_server, Counter, Histogram, Gauge

# start_http_server(8000)  # expone /metrics en el puerto 8000
```

### 2.2 Counter (solo incrementa)

```python
from prometheus_client import Counter

scrapes_total = Counter(
    'scraper_requests_total',
    'Total de requests de scraping',
    ['fuente', 'status']  # labels: fuente y ok/error
)

# Uso:
scrapes_total.labels(fuente="boletin", status="ok").inc()
scrapes_total.labels(fuente="precios", status="error").inc()
```

**Para qué:** contás ejecuciones, filas, errores. Nunca decrece (si se reinicia el proceso, arranca de nuevo).

### 2.3 Histogram (distribución de valores)

```python
scrape_duration = Histogram(
    'scraper_request_duration_seconds',
    'Duración de cada request de scraping',
    ['fuente'],
    buckets=[0.1, 0.5, 1.0, 2.0, 5.0, 10.0, 30.0, 60.0]
)

# Uso con context manager:
with scrape_duration.labels(fuente="boletin").time():
    resp = await client.get(url)
```

**Para qué:** duración de requests, cantidad de filas extraídas, tamaño de HTMLs.

### 2.4 Gauge (valor que sube y baja)

```python
queue_depth = Gauge(
    'scraper_queue_depth',
    'Cantidad actual de URLs en la cola de trabajo'
)

last_success = Gauge(
    'scraper_last_success_timestamp_seconds',
    'Timestamp UNIX de la última ejecución exitosa',
    ['fuente']
)
```

**Para qué:** profundidad de cola, conexiones activas, última vez que funcionó.

### 2.5 Métricas esenciales para scraping

```python
# 1. Contadores base
scrapes_total = Counter('scraper_requests_total', 'Total', ['fuente', 'status'])
rows_total = Counter('scraper_rows_total', 'Filas extraídas', ['fuente'])
errors_total = Counter('scraper_errors_total', 'Errores', ['fuente', 'error_type'])

# 2. Histogramas
scrape_duration = Histogram('scraper_duration_seconds', 'Duración', ['fuente'], buckets=[...])
row_count = Histogram('scraper_row_count', 'Filas por ejecución', ['fuente'], buckets=[0, 10, 50, 100, 500, 1000])

# 3. Gauges
last_success = Gauge('scraper_last_success', 'Último éxito', ['fuente'])
queue_depth = Gauge('scraper_queue_depth', 'Cola de trabajo')

# 4. Info (metadata que nunca cambia)
scraper_info = Gauge('scraper_info', 'Metadatos del scraper', ['fuente', 'version', 'url'])
scraper_info.labels(fuente="boletin", version="2.1.0", url="https://boletinoficial.gob.ar").set(1)
```

### 2.6 Exponer métricas en FastAPI

```python
from prometheus_client import generate_latest, CONTENT_TYPE_LATEST
from fastapi import FastAPI
from fastapi.responses import Response

app = FastAPI()

@app.get("/metrics")
async def metrics():
    return Response(
        content=generate_latest(),
        media_type=CONTENT_TYPE_LATEST
    )
```

### 2.7 Prometheus + scrapers en K8s

```yaml
apiVersion: v1
kind: Service
metadata:
  name: scraper-metrics
  annotations:
    prometheus.io/scrape: "true"
    prometheus.io/port: "8000"
spec:
  selector:
    app: scraper
  ports:
    - port: 8000
      targetPort: 8000
      name: metrics
```

---

```mermaid
graph LR
subgraph App
APP[Scraper / API] -->|/metrics| PROM
APP -->|logs| LOKI
end
PROM[Prometheus] --> GRA[Grafana]
LOKI[Loki] --> GRA
PROM --> ALERT[Alertmanager]
ALERT --> SLACK[Slack/PagerDuty]
```

## 3. 📈 Grafana

📖 **In English:** Grafana visualizes metrics from Prometheus and logs from Loki. Build dashboards with panels showing request rates, error rates, latency percentiles (P50, P95, P99), and queue depths.


### 3.1 Paneles clave para scraping

| Panel | Qué muestra | Métrica |
| :------ | :------------ | :-------- |
| **Requests por minuto** | Volumen de scraping activo | `rate(scraper_requests_total[5m])` |
| **Tasa de error** | Qué % de requests fallan | `rate(scraper_requests_total{status="error"}[5m]) / rate(scraper_requests_total[5m]) * 100` |
| **Duración P95** | El 95% de los requests tardan menos de X | `histogram_quantile(0.95, rate(scraper_duration_seconds_bucket[5m]))` |
| **Profundidad de cola** | Cuánto trabajo pendiente hay | `scraper_queue_depth` |
| **Último éxito por fuente** | Cuándo fue la última vez que cada fuente funcionó | `scraper_last_success_timestamp_seconds` |
| **Filas extraídas por hora** | Volumen de datos | `rate(scraper_rows_total[1h])` |

### 3.2 Dashboard básico

```json
{
    "title": "Scraping - Panorama General",
    "panels": [
        {
            "title": "Tasa de error",
            "type": "stat",
            "targets": [{
                "expr": "rate(scraper_requests_total{status='error'}[5m]) / rate(scraper_requests_total[5m]) * 100",
                "legendFormat": "Error %"
            }],
            "thresholds": [
                {"value": 5, "color": "yellow"},
                {"value": 20, "color": "red"}
            ]
        },
        {
            "title": "Requests por fuente",
            "type": "bargauge",
            "targets": [{
                "expr": "rate(scraper_requests_total[5m])",
                "legendFormat": "{{fuente}}"
            }]
        }
    ]
}
```

### 3.3 Alertas en Grafana

Las alertas se configuran en Grafana (desde v8+) o en Prometheus Alertmanager. Una alerta típica:

```text
ALERT ScraperDown
  IF scraper_last_success_timestamp_seconds{fuente="boletin"} < time() - 86400
  FOR 5m
  LABELS { severity = "critical" }
  ANNOTATIONS {
    summary = "Scraper {{ $labels.fuente }} no reporta datos desde hace más de 24h",
  }
```

---

## 4. 🗄️ Loki — logs centralizados

📖 **In English:** Loki aggregates logs from all services, indexed by labels. Query with LogQL. Unlike Elasticsearch, Loki doesn't index log content — just metadata, making it cheaper and faster for Kubernetes.


### 4.1 ¿Qué es Loki?

Loki es un sistema de logs de Grafana. Similar a Elasticsearch pero más liviano, diseñado para trabajar con Prometheus.

**Flujo:**

```
Scraper (logs JSON a stdout)
  → Promtail (recolecta logs del container)
    → Loki (almacena e indexa)
      → Grafana (visualiza y alerta)
```

### 4.2 query básica de Loki (LogQL)

```logql
# Todos los logs del scraper "boletin" en las últimas 6h
{fuente="boletin"} |= `` |= `error`

# Logs con correlation_id específico
{correlation_id="a1b2c3d4"}

# Agrupar errores por fuente
sum by(fuente) (count_over_time({job="scrapers"} |= `error`[1h]))
```

### 4.3 Structured logging + Loki = debug rápido

**Sin structured logging:**

```
2026-07-08 10:00:00 ERROR - Algo salió mal
```

**Con structured logging + Loki:**

```json
{"event": "scrapeo.error", "fuente": "boletin", "error": "timeout", "url": "https://...", "correlation_id": "a1b2c3d4"}
```

En Loki, filtrás por `fuente="boletin"`, después por `correlation_id`, y ves exactamente qué pasó en esa ejecución. Sin grep, sin ssh al servidor.

### 4.4 Promtail config para scrapers

```yaml
# promtail.yaml
scrape_configs:
  - job_name: scrapers
    static_configs:
      - targets: []
        labels:
          job: scrapers
    pipeline_stages:
      - json:
          expressions:
            event: event
            level: level
            fuente: fuente
            correlation_id: correlation_id
      - labels:
          level:
          fuente:
          correlation_id:
```

---

## 5. ⚠️ Alertas

📖 **In English:** Alertmanager handles alerts from Prometheus. Route alerts by severity: warning → Slack, critical → PagerDuty. Define alert rules based on metric thresholds, rate of change, or absence of data.


### 5.1 Reglas Prometheus

```yaml
# alerts.yaml
groups:
  - name: scrapers
    rules:
      - alert: ScraperAltaTasaError
        expr: |
          rate(scraper_requests_total{status="error"}[5m])
          / rate(scraper_requests_total[5m])
          > 0.2
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Tasa de error > 20% en scraper {{ $labels.fuente }}"

      - alert: ScraperSinDatos
        expr: |
          time() - scraper_last_success_timestamp_seconds > 86400
        for: 10m
        labels:
          severity: critical
        annotations:
          summary: "Fuente {{ $labels.fuente }} sin datos en 24h"

      - alert: ScraperQueueGrowing
        expr: |
          scraper_queue_depth > 1000
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Cola de trabajo > 1000 tareas"
```

### 5.2 ¿Qué monitorear y alertar?

| Métrica | Umbral típico | Acción |
| :-------- | :-------------- | :------- |
| Tasa de error > 20% | 5 min sostenido | Revisar WAF, cambio estructural, IP baneada |
| Sin datos en 24h | 10 min | Scraper caído, CronJob no se ejecutó |
| Duración P95 > 30s | 5 min | Sitio lento, timeout, red |
| Cola > 1000 | 5 min | Workers insuficientes, escalar |
| 0 filas extraídas en ejecución exitosa | Inmediato | Posible cambio estructural silencioso |

---

## 6. 💚 Health endpoints

📖 **In English:** Health endpoints tell orchestration systems if your service is alive. /healthz (liveness — is the process running?), /readyz (readiness — can we serve traffic?), /startupz (has initialization completed?).


Cada scraper/API debería exponer:

### 6.1 /health

```python
@app.get("/health")
async def health():
    return {
        "status": "ok",
        "version": "2.1.0",
        "uptime_seconds": time.time() - start_time,
        "dependencies": {
            "sqlserver": await check_db(),
            "redis": await check_redis(),
        },
        "scrapers": {
            "boletin": {
                "status": "ok",
                "last_run": "2026-07-08T10:00:00",
                "last_run_ok": True,
            }
        }
    }
```

### 6.2 /ready

```python
@app.get("/ready")
async def ready():
    """¿Está listo para recibir tráfico? Usado por K8s ReadinessProbe."""
    db_ok = await check_db()
    return {"status": "ready" if db_ok else "not ready"}
```

### 6.3 /metrics

Ya cubierto en sección 2.6.

---

## 7. 🔗 OpenTelemetry (opcional, nivel senior)

📖 **In English:** OpenTelemetry is the unified standard for observability: metrics, logs, and traces. It replaces vendor-specific agents with a single SDK. Export data to any backend: Prometheus, Jaeger, Datadog.


### 7.1 ¿Qué es?

OpenTelemetry es el estándar para tracing distribuido. Te permite seguir una request a través de múltiples servicios.

**Para scraping:** seguís un "job de scraping" desde que Argo lo dispara → pasa por FastAPI → scraper worker → DB → notificación. Cada servicio agrega un span.

```python
from opentelemetry import trace
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter

tracer = trace.get_tracer("scraper")

with tracer.start_as_current_span("scrapeo_completo") as span:
    span.set_attribute("fuente", "boletin")
    span.set_attribute("urls_procesadas", 50)

    with tracer.start_as_current_span("fetch") as fetch_span:
        data = await fetch_url(url)
        fetch_span.set_attribute("status", "ok")

    with tracer.start_as_current_span("parse") as parse_span:
        productos = parse_html(data)
        parse_span.set_attribute("productos", len(productos))
```

**Beneficio:** en Jaeger o Grafana Tempo ves un timeline de la ejecución completa y sabés exactamente dónde se perdió el tiempo o falló.

---

## 8. 🎯 En la entrevista

📖 **In English:** For the interview: explain the three pillars of observability (metrics, logs, traces), when to use each, and how Prometheus + Grafana + Loki forms a complete open-source stack.


| Decí esto... | Muestra que... |
| :------------- | :--------------- |
| _"Uso structlog con salida JSON desde el día 1 — después se centraliza en Loki sin cambiar código."_ | Pensaste en operabilidad desde el diseño |
| _"Cada scraper expone métricas Prometheus: ejecuciones, filas, errores, duración."_ | No solo hacés logging, medís |
| _"Si falla 3 veces seguidas, Prometheus alerta a Slack."_ | Tenés alertas configuradas, no te enterás cuando se rompe |
| _"Con el correlation ID rastreo una ejecución de scraper desde Argo hasta el INSERT en SQL Server."_ | Entendés tracing distribuido |
| _"La LivenessProbe pega al /health, y si la DB no responde, K8s reinicia."_ | Conectás observabilidad con infraestructura |

### Preguntas frecuentes

| Pregunta | Respuesta senior |
| :--------- | :----------------- |
| ¿Cómo sabés si un scraper falló sin revisar logs manualmente? | Métricas Prometheus + alertas. Si la tasa de error supera 20% o pasan 24h sin datos, salta notificación a Slack. |
| ¿Cómo debuggeás un scraper que falló hace 3 horas? | Loki + correlation ID. Buscás logs del scraper en esa ventana de tiempo, filtrás por error. |
| ¿Diferencia entre monitoreo y observabilidad? | Monitoreo: sabés que algo está roto. Observabilidad: podés preguntarle al sistema POR QUÉ está roto, sin tener que anticipar la pregunta. |

---

> **Resumen:** Logging estructurado (JSON) + métricas Prometheus + dashboards Grafana + logs centralizados (Loki). Ese es el stack mínimo. Si tenés eso, podés operar scrapers en producción sin entrar a un servidor con SSH. Si además tenés correlation IDs y tracing distribuido, estás en nivel senior+.

---

## 📖 Technical English — Key Vocabulary

| English | Spanish | Context |
| --------- | --------- | --------- |
| metric | métrica | Prometheus metric (counter, gauge, histogram) |
| log | registro | structured log entry |
| trace | trazabilidad | distributed trace (OpenTelemetry) |
| alert | alerta | Alertmanager alert notification |
| dashboard | tablero | Grafana visualization dashboard |
| health check | verificación de salud | /healthz, /readyz endpoints |
| SLI | indicador de nivel de servicio | Service Level Indicator |
| SLO | objetivo de nivel de servicio | Service Level Objective |
