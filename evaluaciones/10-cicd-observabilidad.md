# 📝 Evaluación 10 — CI/CD + Observabilidad

> **Temas:** GitHub Actions, Prometheus, Grafana, Loki, logging estructurado, alertas
> **Semana:** 10-11
> **Tiempo:** 30 min
> **Puntaje total:** 100 pts
> **Reglas:** Sin AI, sin Google, sin apuntes

---

## Instrucciones

- **30 minutos** con timer
- Sin ayuda externa

---

## 1. Verdadero/Falso (16 pts — 4 pts c/u)

**1.1** En GitHub Actions, los jobs dentro de un workflow se ejecutan en paralelo por defecto, a menos que se especifique `needs`.
V / F — Justificación:

**1.2** Prometheus es un sistema de logging centralizado que recolecta logs de múltiples servicios.
V / F — Justificación:

**1.3** Un histograma de Prometheus permite calcular percentiles (p50, p95, p99) de una métrica.
V / F — Justificación:

**1.4** El logging estructurado (JSON logs) es superior al texto plano porque puede ser parseado automáticamente por herramientas como Loki.
V / F — Justificación:

---

## 2. Multiple Choice (20 pts — 5 pts c/u)

**2.1** ¿Cuál es el orden correcto de etapas en un pipeline CI/CD para un scraper?

- a) Deploy → Build → Test → Lint
- b) Lint → Test → Build → Deploy
- c) Build → Deploy → Test → Lint
- d) Test → Build → Lint → Deploy

**2.2** En Prometheus, ¿cómo exponés métricas desde un scraper Python?

- a) Usando la librería `prometheus_client` y exponiendo un endpoint /metrics
- b) Prometheus lee automáticamente los logs del scraper
- c) Usando un exportador externo
- d) Escribiendo métricas en un archivo que Prometheus lee

**2.3** ¿Qué es un `Gauge` en Prometheus?

- a) Una métrica que solo aumenta (contador)
- b) Una métrica que puede subir y bajar (valor actual)
- c) Un tipo de alerta
- d) Un dashboard de Grafana

**2.4** ¿Para qué sirve `actions/cache` en GitHub Actions?

- a) Cachear las credenciales de acceso
- b) Cachear dependencias (pip, npm) entre ejecuciones para acelerar el build
- c) Cachear los resultados de los tests
- d) Cachear imágenes Docker en el runner

---

## 3. Código / Configuración (35 pts)

**3.1 (12 pts)** Escribí un GitHub Actions workflow que:

- Corre en push a main
- Lint con ruff
- Tests con pytest
- Build de Docker image con cache
- Push a Docker Hub

**3.2 (12 pts)** Escribí un scraper Python que exponga métricas Prometheus: `scrapes_total`, `scrapes_failed`, `scrape_duration_seconds` (histograma), y un health endpoint.

**3.3 (11 pts)** Escribí una regla de alerta de Prometheus que alerte si la tasa de éxito del scraper cae por debajo del 95% en los últimos 5 minutos.

---

## 4. Pregunta conceptual (29 pts)

**"Describí el stack de observabilidad de un scraper distribuido: logging, métricas, y dashboards. ¿Qué herramienta usás para cada uno? ¿Qué métricas son las más importantes? ¿Cuándo usás alertas vs dashboards?"**

---

## 5. Clave de respuestas

### 1. V/F

**1.1:** **Verdadero.** Jobs se ejecutan en paralelo por defecto. Usando `needs: [job1]` se vuelven secuenciales.
**1.2:** **Falso.** Prometheus es un sistema de **métricas** (no logs). Recolecta métricas via HTTP pull de targets. Loki es el sistema de logging del stack Grafana.
**1.3:** **Verdadero.** Los histogramas de Prometheus permiten calcular percentiles (p50, p95, p99) usando funciones como `histogram_quantile()`.
**1.4:** **Verdadero.** JSON logs son estructurados, parseables automáticamente por Loki, Elasticsearch, etc. Permiten filtrar por campo sin regex frágiles.

### 2. Multiple Choice

**2.1:** **b.** El orden lógico: Lint (rápido, errores tempranos) → Test (verificar funcionalidad) → Build (construir artefacto) → Deploy (entregar). Si lint falla, no perdés tiempo en test/build.
**2.2:** **a.** `prometheus_client` (prometheus/client_python) expone métricas via HTTP en /metrics. Prometheus scrapea ese endpoint periódicamente.
**2.3:** **b.** Gauge sube y baja, representa un valor actual (cantidad de URLs encoladas, conexiones activas, temperatura). Counter solo sube (requests totales, errores acumulados).
**2.4:** **b.** `actions/cache` cachea dependencias (pip, npm) entre ejecuciones. Reduce el tiempo de CI de minutos a segundos.

### 3. Código

**3.1 GitHub Actions:**

```yaml
name: CI
on:
  push:
    branches: [main]
jobs:
  lint-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
          cache: 'pip'
      - run: pip install -r requirements-dev.txt
      - run: ruff check src/
      - run: pytest --cov=src --cov-fail-under=80

  build-push:
    needs: [lint-test]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USER }}
          password: ${{ secrets.DOCKER_PASS }}
      - uses: docker/build-push-action@v6
        with:
          push: true
          tags: user/scraper:latest
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

**3.2 Métricas Prometheus:**

```python
from prometheus_client import Counter, Histogram, generate_latest, start_http_server
import time

scrapes_total = Counter('scrapes_total', 'Total scrape requests')
scrapes_failed = Counter('scrapes_failed', 'Failed scrape requests')
scrape_duration = Histogram('scrape_duration_seconds', 'Scrape duration',
                            buckets=[0.1, 0.5, 1.0, 2.0, 5.0, 10.0])

@app.get("/metrics")
async def metrics():
    return Response(generate_latest(), media_type="text/plain")

@app.get("/health")
async def health():
    return {"status": "ok"}
```

**3.3 Alerta Prometheus:**

```yaml
groups:
- name: scraper-alerts
  rules:
  - alert: ScrapeSuccessRateLow
    expr: rate(scrapes_total[5m]) > 0 AND rate(scrapes_failed[5m]) / rate(scrapes_total[5m]) > 0.05
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "Tasa de éxito del scraper por debajo de 95%"
```

### 4. Conceptual

**Stack de observabilidad (Grafana LGTM):**

- **Logs → Loki.** JSON logs estructurados con correlation ID. Filtrar por servicio, fuente, error.
- **Métricas → Prometheus.** Contadores (scrapes_total), histogramas (duración), gauges (cola actual).
- **Dashboards → Grafana.** Overview con tasa de éxito, latencia p99, cola de Kafka.
- **Alertas → Alertmanager.** Notificaciones a Slack/PagerDuty cuando éxito < 95% o cola > 10K.

**Métricas clave:** success_rate, duration_p99, queue_depth, error_rate por fuente.

**Alertas vs Dashboards:** Alertas para condiciones que requieren acción inmediata (scraper caído, cola creciendo). Dashboards para monitoreo general y tendencias. No todo necesita alerta — si nadie va a accionar, no alertes.

---

## 📊 Auto-evaluación

| Sección | Puntos | Tu puntaje |
|:--------|:------:|:----------:|
| 1. V/F | 16 | /16 |
| 2. Multiple Choice | 20 | /20 |
| 3. Código/Configuración | 35 | /35 |
| 4. Conceptual | 29 | /29 |
| **Total** | **100** | **/100** |

---

---

## 🇬🇧 English Section

Answer in English: What is the difference between Continuous Delivery and Continuous Deployment? Explain the pillars of observability. How do Prometheus and Loki complement each other?
