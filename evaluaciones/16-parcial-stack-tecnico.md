# 📝 Parcial 1 — Stack Técnico (Semanas 1-12)

> **Temas:** Python async, FastAPI, SQL Server, Docker, K8s, Argo, Testing, Observabilidad
> **Tiempo:** 60 min
> **Puntaje total:** 100 pts
> **Reglas:** Sin AI, sin Google, sin apuntes

---

## Instrucciones

- **60 minutos** exactos con timer
- Sin ayuda externa
- Respondé en documento aparte

---

## 1. Multiple Choice (20 pts — 4 pts c/u)

**1.1** ¿Cuál es la forma correcta de conectar un scraper async a SQL Server sin bloquear el event loop?

- a) Usar `asyncpg` que es nativamente async
- b) Usar `pyodbc` con `asyncio.to_thread()` o un pool manejado en thread pool executor
- c) Usar `aiomysql` que es el driver async de SQL Server
- d) SQL Server no soporta async, hay que usar multiprocessing

**1.2** En Argo Workflows, ¿para qué sirve `withParam`?

- a) Para pasar parámetros de configuración al workflow
- b) Para generar dinámicamente contenedores basados en el output de un paso anterior
- c) Para definir variables de entorno en los contenedores
- d) Para limitar el paralelismo del workflow

**1.3** En Kubernetes, ¿cómo garantizás que un scraper se ejecute en un horario específico (ej: cada hora)?

- a) Deployment con replicas fijas
- b) CronJob con schedule en formato cron
- c) StatefulSet con política de reinicio
- d) DaemonSet que corre en todos los nodos

**1.4** ¿Qué mide el histograma de Prometheus `scrape_duration_seconds`?

- a) El tiempo total de ejecución del scraper
- b) La duración de cada operación de scraping individual, permitiendo calcular percentiles
- c) El tiempo que el scraper estuvo inactivo
- d) La latencia de la red entre el scraper y la base de datos

**1.5** Property-based testing con Hypothesis: ¿qué ventaja principal tiene sobre los tests tradicionales?

- a) Es más rápido de escribir
- b) Genera múltiples inputs aleatorios y encuentra casos borde que no imaginaste
- c) No necesita fixtures
- d) Solo funciona con tipos de datos simples

---

## 2. Verdadero/Falso (16 pts — 4 pts c/u)

**2.1** `await asyncio.gather(*tasks)` garantiza que si una tarea lanza una excepción, todas las demás se cancelan automáticamente.
V / F — Justificación:

**2.2** En SCD Type 2, una fila con `valid_to IS NULL` representa el registro actualmente vigente.
V / F — Justificación:

**2.3** En Docker, `CMD` se sobreescribe al ejecutar `docker run` con un comando, pero `ENTRYPOINT` no.
V / F — Justificación:

**2.4** Argo Workflows con `DAG template` permite ejecutar pasos en paralelo y definir dependencias entre ellos.
V / F — Justificación:

---

## 3. Escribir código (30 pts)

**3.1 (10 pts)** Escribí una función async que tome una lista de URLs, las procese concurrentemente con un máximo de 5 simultáneas, con retry 3 veces con backoff exponencial, y devuelva resultados o errores.

**3.2 (10 pts)** Escribí un MERGE que inserte o actualice precios en una tabla `productos_precios`, con OUTPUT para capturar las acciones.

**3.3 (10 pts)** Escribí un Deployment de K8s para un scraper con: 2 réplicas, livenessProbe HTTP, resource limits 256Mi/0.5 CPU, image `scraper:1.0`.

---

## 4. Arquitectura (20 pts)

**"Diseñá la arquitectura de un scraper distribuido que: recibe URLs por API, las procesa con workers async, extrae datos, los inserta en SQL Server, y expone métricas. Usá Docker para empaquetar, K8s para orquestar, y Argo Workflows para pipelines complejos."**

Incluí en tu respuesta:

- Diagrama de componentes (ASCII)
- Stack tecnológico de cada componente
- Flujo de datos (cómo viaja una URL desde que llega hasta que se almacena)
- Dónde usarías Argo Workflows específicamente

---

## 5. Caso práctico — Debugging (14 pts)

```python
# logs/error.log — Scraper de MercadoLibre
# 2026-07-08 10:00:01 - ERROR - HTTP 429: Too Many Requests
# 2026-07-08 10:00:02 - ERROR - HTTP 429: Too Many Requests
# ... (1000 líneas iguales)
# 2026-07-08 10:05:00 - CRITICAL - Scraper stopped: max retries exceeded
```

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
spec:
  replicas: 10
  template:
    spec:
      containers:
      - name: scraper-ml
        resources:
          limits:
            memory: "128Mi"
            cpu: "100m"
```

**Problema:** El scraper de ML recibe 429 (rate limited) masivamente. 10 réplicas están saturando el servidor de ML.

**Respondé:**

1. (5 pts) ¿Cuál es la causa raíz?
2. (5 pts) ¿Cómo lo solucionás en el código del scraper?
3. (4 pts) ¿Cómo lo solucionás en la configuración de K8s?

---

## 6. Clave de respuestas

### 1. Multiple Choice

**1.1: b.** SQL Server no tiene driver async nativo como asyncpg (que es para PostgreSQL). pyodbc con `asyncio.to_thread()` o un thread pool executor es la práctica real.
**1.2: b.** `withParam` permite generar contenedores dinámicamente a partir del output JSON de un paso anterior. Es la feature más poderosa de Argo para fan-out.
**1.3: b.** CronJob ejecuta pods según un schedule en formato cron.
**1.4: b.** Los histogramas de Prometheus permiten calcular percentiles (p50, p95, p99) sobre la duración de operaciones individuales.
**1.5: b.** Hypothesis genera cientos de inputs aleatorios y encuentra casos borde que no se te ocurrirían al escribir tests manuales.

### 2. V/F

**2.1: Falso.** Las demás tareas NO se cancelan automáticamente. Siguen ejecutándose. Para cancelar hay que usar `return_exceptions=True` o manejar con `asyncio.wait()`.
**2.2: Verdadero.** En SCD2, `valid_to IS NULL` significa que el registro no tiene fecha de cierre, está vigente.
**2.3: Verdadero.** CMD se sobreescribe con `docker run <imagen> <nuevo_cmd>`. ENTRYPOINT se mantiene y recibe el argumento adicional.
**2.4: Verdadero.** DAG template define pasos con dependencias (dependencies:), permitiendo paralelismo donde no hay dependencias.

### 3. Código

**3.1:**

```python
async def scrape_urls(urls: list[str], max_concurrent: int = 5):
    sem = asyncio.Semaphore(max_concurrent)

    async def fetch(url):
        for attempt in range(3):
            try:
                async with sem:
                    async with httpx.AsyncClient(timeout=30) as c:
                        r = await c.get(url)
                        r.raise_for_status()
                        return r.json()
            except Exception as e:
                if attempt == 2:
                    return {"url": url, "error": str(e)}
                await asyncio.sleep(2 ** attempt)

    return await asyncio.gather(*[fetch(u) for u in urls], return_exceptions=True)
```

**3.2:** Ver evaluación 02 (clave de MERGE con OUTPUT).

**3.3:** Ver evaluación 03 (clave de Deployment).

### 4. Arquitectura

(Respuesta modelo breve)

**Componentes:**

1. **API FastAPI** — recibe URLs, expone métricas (/metrics), healthchecks
2. **Kafka** — cola de URLs entre API y workers
3. **Scraper Workers (Deployment K8s)** — consumen de Kafka, scrapean con httpx async, producen raw HTML a Kafka
4. **Parser Workers** — consumen raw HTML, parsean, validan, insertan en SQL Server
5. **SQL Server** — almacenamiento final con SCD2
6. **Prometheus + Grafana** — métricas de todos los componentes

**Donde entra Argo:** Para pipelines complejos que requieren múltiples pasos con dependencias, por ejemplo: "scrapear 500 fuentes → consolidar resultados → generar reporte → enviar por email". Argo orquesta el DAG. Para el scraping diario normal, los workers con Kafka son suficientes.

### 5. Debugging

1. **Causa raíz:** 10 réplicas del scraper compiten por el mismo rate limit de ML. ML probablemente acepta 50 req/min, y 10 réplicas lo exceden fácilmente.
2. **Solución código:** Agregar rate limiting en el scraper (Semaphore + backoff + detectar 429 y reducir concurrencia automáticamente).
3. **Solución K8s:** Reducir réplicas a 2-3 y usar HPA basado en métricas reales (no CPU, sino cola de Kafka). O usar un solo pod con más concurrencia interna.

---

## 📊 Auto-evaluación

| Sección | Puntos | Tu puntaje |
|:--------|:------:|:----------:|
| 1. Multiple Choice | 20 | /20 |
| 2. V/F justificado | 16 | /16 |
| 3. Escribir código | 30 | /30 |
| 4. Arquitectura | 20 | /20 |
| 5. Debugging | 14 | /14 |
| **Total** | **100** | **/100** |

| Puntaje | Resultado |
|:-------:|:----------|
| 80-100 | ✅ Stack sólido. Avanzá a Senior Skills. |
| 60-79 | 🟡 Repasá los errores antes de seguir. |
| < 60 | 🔴 Repetí semanas 1-12, enfoque en lo que falló. |

---

---

## 🇬🇧 English Section

Answer in English: Design a web scraper architecture for 100k URLs/day. Explain your choice of tools, data storage strategy, and how you would handle failures and retries.
