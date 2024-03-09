# 🏋️ Ejercicio 06 — API FastAPI con Async SQL + Pydantic Validation

> **Nivel 1 | Semana 2**
> **Temas:** FastAPI Dependencies, Pydantic v2, async SQL con pyodbc, versionado de APIs
> **Teoría relacionada:** `teoria/05-fastapi-pandas.md`, `teoria/09-python-avanzado.md` (sección 3.6)

---

## 🎯 Objetivo


📖 **In English:** Build a FastAPI endpoint that accepts scraped data and stores it in SQL Server asynchronously. Include Pydantic models for request validation.

Crear una API FastAPI con endpoint para triggerear scrapers, validación estricta con Pydantic v2, y conexión asíncrona a SQL Server usando `asyncio.to_thread`.

## 📝 Consigna

### 1. Modelos Pydantic

```python
from pydantic import BaseModel, field_validator
from datetime import datetime

class ScrapeRequest(BaseModel):
    url: str
    fuente: str
    modo: str = "full"

    @field_validator("url")
    @classmethod
    def url_valida(cls, v: str) -> str:
        """Validar que la URL sea válida y tenga protocolo."""
        ...

    @field_validator("fuente")
    @classmethod
    def fuente_conocida(cls, v: str) -> str:
        """Solo aceptar fuentes de una lista predefinida."""
        ...

class ScrapeResponse(BaseModel):
    job_id: str
    url: str
    status: str
    created_at: datetime
```

### 2. Endpoints

| Método | Ruta | Función |
|:-------|:-----|:--------|
| POST | `/api/v1/scrape/trigger` | Recibe `ScrapeRequest`, valida, encola job, devuelve `ScrapeResponse` |
| GET | `/api/v1/scrape/{job_id}` | Devuelve estado del job |
| GET | `/api/v1/scrape/history` | Lista últimos 50 jobs con paginación |
| GET | `/health` | Health check con estado de DB |
| GET | `/metrics` | Métricas Prometheus |

### 3. Conexión a DB

Usar `asyncio.to_thread()` para ejecutar queries síncronas de pyodbc sin bloquear el event loop:

```python
class DatabaseService:
    def __init__(self, conn_str: str):
        self.conn_str = conn_str
        self._pool: queue.Queue = None

    async def execute(self, query: str, params: tuple = ()) -> list[tuple]:
        """Ejecutar query en thread pool para no bloquear el event loop."""
        return await asyncio.to_thread(self._execute_sync, query, params)

    def _execute_sync(self, query: str, params: tuple) -> list[tuple]:
        with pyodbc.connect(self.conn_str) as conn:
            cursor = conn.cursor()
            cursor.execute(query, params)
            if query.strip().upper().startswith("SELECT"):
                return cursor.fetchall()
            conn.commit()
            return []
```

### 4. Dependencias de FastAPI

```python
async def get_db() -> DatabaseService:
    """Inyectar DB service como dependencia de FastAPI."""
    ...

async def get_current_user(authorization: str = Header(...)) -> str:
    """Validar Bearer token. Devolver user_id."""
    ...
```

### 5. Tests esperados

```python
# test_06_api.py

def test_trigger_scrape_valido(client):
    """POST /api/v1/scrape/trigger con datos válidos → 200 + job_id."""
    ...

def test_trigger_scrape_url_invalida(client):
    """POST con URL mal formada → 422."""
    ...

def test_trigger_sin_auth(client):
    """POST sin token → 401."""
    ...

def test_get_job_status(client):
    """GET /api/v1/scrape/{job_id} → estado del job."""
    ...

def test_health_check_sql_down(mocker):
    """Mock DB caída → /health devuelve degraded."""
    ...
```

## ✅ Criterios de aceptación

- [ ] La API arranca con `uvicorn main:app --reload`
- [ ] POST `/api/v1/scrape/trigger` valida URL y fuente con Pydantic
- [ ] Las queries a DB se ejecutan con `asyncio.to_thread` sin bloquear
- [ ] Swagger en `/docs` muestra todos los endpoints con schemas
- [ ] Tests pasan con FastAPI TestClient + dependencias mockeadas

## 💡 Ayuda

```python
from fastapi import FastAPI, Depends, HTTPException, Header
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    # setup: crear pool de conexiones
    db = DatabaseService(CONN_STR)
    app.state.db = db
    yield
    # teardown: cerrar conexiones

app = FastAPI(lifespan=lifespan, title="Scraper API", version="v1")
```

---

> 💬 **Narrate in English:** Describe each step aloud while coding.
> *"First I set up the configuration, then I process the data..."*

