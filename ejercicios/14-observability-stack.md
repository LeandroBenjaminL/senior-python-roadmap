# 🏋️ Ejercicio 14 — Observabilidad: Métricas Prometheus + Logging + Dashboard

> **Nivel 3 | Semana 11**
> **Temas:** Prometheus, structlog, Grafana, Loki, health endpoints
> **Teoría relacionada:** `teoria/04-observabilidad.md`, `teoria/10-scraping-avanzado.md` (sección 9)

---

## 🎯 Objetivo


📖 **In English:** Set up Prometheus metrics in a scraper, create a Grafana dashboard, and configure structured logging with Loki.

Agregar métricas Prometheus, logging estructurado con correlation IDs, health endpoints, y un dashboard de Grafana al scraper. Todo dockerizado para correr local.

## 📝 Consigna

### 1. Logging estructurado con structlog

Agregá a tu scraper:

```python
import structlog
import uuid

structlog.configure(
    processors=[
        structlog.stdlib.filter_by_level,
        structlog.stdlib.add_log_level,
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.JSONRenderer(),
    ],
    wrapper_class=structlog.stdlib.BoundLogger,
    context_class=dict,
    logger_factory=structlog.PrintLoggerFactory(),
)

logger = structlog.get_logger()

class Scraper:
    def __init__(self, fuente: str):
        self.fuente = fuente
        self.correlation_id = str(uuid.uuid4())[:8]
        self.log = logger.bind(
            fuente=fuente,
            correlation_id=self.correlation_id
        )

    async def fetch(self, url: str) -> str:
        self.log.info("fetch.inicio", url=url)
        try:
            # ... scraping ...
            self.log.info("fetch.exito", url=url, status=200)
        except Exception as e:
            self.log.error("fetch.error", url=url, error=str(e))
            raise
```

**Output esperado:**

```json
{"event": "fetch.inicio", "level": "info", "timestamp": "2026-07-08T10:00:00", "fuente": "boletin", "correlation_id": "a1b2c3d4", "url": "https://..."}
```

### 2. Métricas Prometheus

Agregá al scraper:

```python
from prometheus_client import Counter, Histogram, Gauge, start_http_server
import time

# Definir métricas
scrapes_total = Counter(
    'scraper_requests_total',
    'Total de requests de scraping',
    ['fuente', 'status']
)

scrape_duration = Histogram(
    'scraper_request_duration_seconds',
    'Duración de cada request',
    ['fuente'],
    buckets=[0.1, 0.5, 1.0, 2.0, 5.0, 10.0, 30.0]
)

rows_extracted = Counter(
    'scraper_rows_total',
    'Total de filas extraídas',
    ['fuente']
)

last_success = Gauge(
    'scraper_last_success_timestamp_seconds',
    'Timestamp UNIX del último éxito',
    ['fuente']
)

# En el scraper:
async def fetch_con_metricas(self, url: str) -> str:
    start = time.time()
    try:
        html = await self._do_fetch(url)
        scrape_duration.labels(fuente=self.fuente).observe(time.time() - start)
        scrapes_total.labels(fuente=self.fuente, status="ok").inc()
        last_success.labels(fuente=self.fuente).set(time.time())
        return html
    except Exception:
        scrapes_total.labels(fuente=self.fuente, status="error").inc()
        raise
```

### 3. Health endpoints en FastAPI

```python
from fastapi import FastAPI
from prometheus_client import generate_latest, CONTENT_TYPE_LATEST
from fastapi.responses import Response
import time

app = FastAPI()
start_time = time.time()

@app.get("/health")
async def health():
    return {
        "status": "ok",
        "version": "2.1.0",
        "uptime_seconds": time.time() - start_time,
        "scrapers": {
            "boletin": {
                "status": "ok",
                "last_success": last_success.labels(fuente="boletin")._value.get(),
            }
        }
    }

@app.get("/ready")
async def ready():
    return {"status": "ready"}

@app.get("/metrics")
async def metrics():
    return Response(
        content=generate_latest(),
        media_type=CONTENT_TYPE_LATEST
    )
```

### 4. Docker Compose con Prometheus + Grafana

Agregá servicios al `docker-compose.yml`:

```yaml
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_AUTH_ANONYMOUS_ENABLED=true
    volumes:
      - ./grafana/dashboards:/etc/grafana/provisioning/dashboards
      - ./grafana/datasources:/etc/grafana/provisioning/datasources
```

### 5. Prometheus config

```yaml
# prometheus.yml
scrape_configs:
  - job_name: scraper
    scrape_interval: 15s
    static_configs:
      - targets: ["scraper-api:8000"]
```

### 6. Dashboard de Grafana (JSON)

Creá un dashboard JSON que muestre:

- **Requests por minuto** (gráfico de línea, coloreado por `fuente`)
- **Tasa de error** (stat, verde/rojo según umbral)
- **Duración P95** (gráfico, último 1h)
- **Filas extraídas** (bargauge por fuente)
- **Último éxito** (table, ordenado por timestamp)

```json
{
  "title": "Scraping - Monitoreo",
  "panels": [
    {
      "title": "Requests por minuto",
      "type": "timeseries",
      "targets": [{
        "expr": "rate(scraper_requests_total[5m])",
        "legendFormat": "{{fuente}} - {{status}}"
      }]
    },
    {
      "title": "Tasa de error",
      "type": "stat",
      "targets": [{
        "expr": "rate(scraper_requests_total{status='error'}[5m]) / rate(scraper_requests_total[5m]) * 100"
      }]
    }
  ]
}
```

### 7. Verificación

```bash
# 1. Levantar todo
docker compose up -d

# 2. Verificar metrics endpoint
curl localhost:8000/metrics | grep scraper

# 3. Verificar Prometheus
curl localhost:9090/api/v1/query?query=scraper_requests_total

# 4. Verificar Grafana
# Abrir http://localhost:3000 → Data Sources → Prometheus → http://prometheus:9090

# 5. Generar tráfico
python -c "
import httpx
for i in range(50):
    httpx.get('http://localhost:8000/health')
"

# 6. Ver métricas en Grafana
```

## ✅ Criterios de aceptación

- [ ] `curl localhost:8000/metrics` muestra `scraper_requests_total`, `scraper_duration_seconds`, `scraper_rows_total`, `scraper_last_success`
- [ ] Los logs del scraper son JSON con `correlation_id`, `fuente`, `event`, `duration_ms`
- [ ] Prometheus descubre el endpoint `/metrics` automáticamente
- [ ] Grafana tiene un dashboard con métricas de scraping
- [ ] `curl localhost:8000/health` devuelve estado con uptime y métricas de cada scraper
- [ ] Cada request tiene un `correlation_id` único que permite rastrearlo en los logs

## 💡 Ayuda

- `prometheus.yml` debe estar montado en `/etc/prometheus/prometheus.yml`
- Grafana provisioning: creá `datasources/prometheus.yaml` y `dashboards/scraping.json`
- Para ver los correlation IDs en acción: generá un error intencional y buscá el correlation_id en los logs
- `scraper-api:8000` funciona porque Docker Compose crea una red interna donde los servicios se ven por nombre
- En producción, cada scraper expone su propio `/metrics` y Prometheus scrapea a todos

---

> 💬 **Narrate in English:** Describe each step aloud while coding.
> *"First I set up the configuration, then I process the data..."*

