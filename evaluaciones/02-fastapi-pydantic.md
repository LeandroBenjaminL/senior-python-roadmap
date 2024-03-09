# 📝 Evaluación 2 — FastAPI + Pydantic v2 + Async SQL

> **Temas:** FastAPI, Pydantic, dependencies, async SQL, validación, testing
> **Semana:** 2
> **Tiempo:** 30 min
> **Puntaje total:** 100 pts
> **Reglas:** Sin AI, sin Google, sin apuntes

---

## Instrucciones

- **30 minutos** con timer
- Sin ayuda externa

---

## 1. Verdadero/Falso (16 pts — 4 pts c/u)

**1.1** En FastAPI, una dependencia definida con `Depends()` se evalúa una sola vez por request, aunque la uses en múltiples endpoints.
V / F — Justificación:

**1.2** Pydantic v2 es significativamente más rápido que v1 porque su núcleo está escrito en Rust (pydantic-core).
V / F — Justificación:

**1.3** `BackgroundTasks` en FastAPI es adecuado para procesos que deben ejecutarse incluso si el worker se reinicia.
V / F — Justificación:

**1.4** `async def` en FastAPI automáticamente hace que el endpoint sea más rápido que usando `def`.
V / F — Justificación:

---

## 2. Multiple Choice (20 pts — 5 pts c/u)

**2.1** ¿Cuál es la forma correcta de conectar SQL Server desde un endpoint async de FastAPI?

- a) Usar `asyncpg` que es el driver async definitivo
- b) Usar `pyodbc` dentro de `asyncio.to_thread()` o un pool de conexiones manejado con threads
- c) FastAPI no soporta SQL Server, solo PostgreSQL
- d) Usar `aiomssql` que es el driver nativo async

**2.2** ¿Qué hace `field_validator` en Pydantic v2?

- a) Valida que un campo exista en el request
- b) Permite definir validación personalizada para un campo específico, después de la validación de tipo
- c) Define el tipo de dato del campo
- d) Convierte automáticamente strings a datetime

**2.3** En FastAPI, ¿cuándo NO usarías `Depends()` y pasarías un parámetro directamente?

- a) Cuando el parámetro viene de un query string
- b) Cuando necesitás lógica de validación compleja
- c) Cuando el parámetro se repite en múltiples endpoints
- d) Nunca, Depends() es siempre superior

**2.4** ¿Qué ventaja tiene usar `lifespan` en FastAPI (app startup/shutdown)?

- a) Permite ejecutar código al iniciar y cerrar la aplicación (ej: conectar/desconectar DB)
- b) Es más rápido que usar event loops tradicionales
- c) Reemplaza completamente a BackgroundTasks
- d) Solo sirve para logging

---

## 3. Código (40 pts)

**3.1 (15 pts)** Creá un modelo Pydantic v2 `ScrapeRequest` con:

- `url`: string, válida URL HTTP/HTTPS
- `source`: string, 3-50 caracteres
- `priority`: entero opcional, default 0, entre 0 y 10
- `tags`: lista de strings opcional, máximo 5
- `created_at`: datetime opcional, default ahora

Incluí validadores donde sea necesario.

**3.2 (15 pts)** Escribí un endpoint POST `/scrape/v2/trigger` que reciba un `ScrapeRequest`, lo valide, lo guarde en SQL Server usando pyodbc + `asyncio.to_thread()`, y devuelva un job_id.

**3.3 (10 pts)** Escribí un test con `TestClient` de FastAPI para el endpoint, mockeando la dependencia de DB.

---

## 4. Pregunta conceptual (24 pts)

**"Compará BackgroundTasks vs una cola externa (Celery, Redis Queue) para procesar scrapers después de recibir la request vía API. ¿Cuándo usarías cada uno? Mencioná trade-offs: persistencia, escalabilidad, latencia, monitoreo."**

---

## 5. Clave de respuestas

### 1. V/F

**1.1:** **Falso.** Una dependencia se evalúa por cada endpoint que la usa. Si 2 endpoints usan `Depends(get_db)`, get_db se ejecuta 2 veces en el mismo request. La excepción: caching con `@lru_cache` en la función de dependencia.
**1.2:** **Verdadero.** Pydantic v2 reescribió su núcleo en Rust (pydantic-core), haciéndolo 5-50x más rápido que v1 en validación y serialización.
**1.3:** **Falso.** BackgroundTasks se ejecuta en el mismo proceso. Si el worker se reinicia (deploy, crash), las tareas se pierden. Para persistencia se necesita una cola externa (Redis, Celery, Kafka).
**1.4:** **Falso.** `async def` no es automáticamente más rápido. Si el endpoint hace trabajo síncrono (leer DB con pyodbc sin to_thread), `def` (ejecutado en thread pool) puede ser mejor que bloquear el event loop con `async def`.

### 2. Multiple Choice

**2.1:** **b.** SQL Server no tiene driver async nativo. `pyodbc` + `asyncio.to_thread()` o pool de conexiones con thread pool executor.
**2.2:** **b.** `field_validator` permite validación personalizada post-typing. Se aplica después de que Pydantic validó el tipo.
**2.3:** **a.** Si el parámetro viene de query string, path, header, o body y no necesita lógica compartida, se pasa directamente. `Depends()` es para lógica reusable (auth, DB, config).
**2.4:** **a.** El `lifespan` permite ejecutar código async al startup (conectar DB, cargar config) y shutdown (cerrar conexiones, flush buffers).

### 3. Código

**3.1 Pydantic model:**

```python
from pydantic import BaseModel, Field, field_validator
from datetime import datetime
from typing import Optional

class ScrapeRequest(BaseModel):
    url: str = Field(..., description="URL a scrapear")
    source: str = Field(..., min_length=3, max_length=50)
    priority: int = Field(default=0, ge=0, le=10)
    tags: Optional[list[str]] = Field(default=None, max_length=5)
    created_at: Optional[datetime] = None

    @field_validator('url')
    @classmethod
    def validate_url(cls, v):
        if not v.startswith(('http://', 'https://')):
            raise ValueError('URL must start with http:// or https://')
        return v
```

**3.2 Endpoint:**

```python
@app.post("/scrape/v2/trigger")
async def trigger_scrape(req: ScrapeRequest, db=Depends(get_db)):
    job_id = str(uuid4())
    query = "INSERT INTO jobs (id, url, source, priority) VALUES (?, ?, ?, ?)"
    await asyncio.to_thread(
        db.execute, query, job_id, req.url, req.source, req.priority
    )
    return {"job_id": job_id, "status": "pending"}
```

**3.3 Test:**

```python
def test_trigger_scrape(client, mocker):
    mocker.patch('app.database.get_db', return_value=MagicMock())
    resp = client.post("/scrape/v2/trigger", json={
        "url": "https://example.com",
        "source": "test",
        "priority": 5
    })
    assert resp.status_code == 200
    assert "job_id" in resp.json()
```

### 4. Conceptual

**BackgroundTasks:** Simple, no requiere infraestructura extra. Ideal para tareas livianas y no críticas (enviar email de confirmación, loguear auditoría). Desventajas: no persiste, no escala, se pierde si el worker muere.

**Cola externa (Redis Queue / Celery / Kafka):** Persistente, escalable, monitoreable. Ideal para scrapers que no pueden perderse. Desventajas: más infraestructura, latencia adicional, más complejidad operativa.

**Trade-off:** Si el scraper es crítico (datos de producción) → cola externa. Si es una tarea secundaria → BackgroundTasks. Si el volumen crece, siempre se puede migrar de BackgroundTasks a cola externa.

---

## 📊 Auto-evaluación

| Sección | Puntos | Tu puntaje |
|:--------|:------:|:----------:|
| 1. V/F | 16 | /16 |
| 2. Multiple Choice | 20 | /20 |
| 3. Código | 40 | /40 |
| 4. Conceptual | 24 | /24 |
| **Total** | **100** | **/100** |

---

---

## 🇬🇧 English Section

Answer in English: How does FastAPI's dependency injection work? What is Pydantic v2 and how does it validate data? Explain the benefits of async endpoints for data APIs.
