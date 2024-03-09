# 🏆 Examen de Construcción — Proyecto desde Cero

> **Tipo:** Examen final práctico
> **Tiempo:** Sin límite fijo (esperado: 8-16 horas distribuidas en varios días)
> **Reglas:** Sin AI, sin ChatGPT, sin Copilot. Podés usar: documentación oficial, libros, tus apuntes del roadmap. Pero el código lo escribís VOS.
> **Objetivo:** Demostrar que podés construir un proyecto completo desde `mkdir` hasta `docker compose up` aplicando TODO lo del roadmap.

---

## Instrucciones generales

1. **Leé TODO el examen antes de arrancar.** Enterate de qué se trata el proyecto completo.
2. **Trabajá en etapas.** Cada etapa tiene sus ayudas (si las necesitás).
3. **Sin AI.** El código lo escribís vos. Si necesitás ver syntax de algo, buscá en la documentación oficial.
4. **Commit cada etapa.** Así ves tu progreso y podés volver atrás si te equivocás.
5. **Al final:** `git push` y mandate el link. Si llegás hasta el final con todo funcionando, estás listo para cualquier SSR/Senior.

---

## 📋 El Proyecto: "JobTracker — Sistema de Seguimiento de Ofertas Laborales"

Un sistema que:

1. Recibe ofertas laborales desde una API externa simulada (Mock API)
2. Las almacena en PostgreSQL con SCD Type 2 (histórico de cambios de salario/publicación)
3. Expone una API REST para consultar, filtrar y alertar sobre ofertas
4. Tiene un CLI para consultas rápidas desde terminal
5. Tiene un Dashboard básico (Streamlit o HTML+JS)
6. Envía alertas cuando aparece una oferta que coincide con palabras clave
7. Corre todo en Docker
8. Tiene tests, logging estructurado, auth, y está listo para producción

### Stack requerido

| Componente | Tecnología | Por qué |
|:-----------|:-----------|:--------|
| Lenguaje | Python 3.12+ | Stack del roadmap |
| API | FastAPI | Como en ambos proyectos |
| Base de datos | PostgreSQL + SQLAlchemy 2.0 | Como en ambos proyectos |
| Cliente API externa | httpx async | Lo que falta en Crypto Tracker |
| Almacenamiento de CVs | Storage abstracto (Local + S3) | Como Datlas |
| Logging | structlog | Como Datlas |
| Auth | X-API-Key middleware | Como Datlas |
| Rate limiting | SlowAPI | Como Datlas |
| CLI | Click o Typer | Como Crypto Tracker |
| Dashboard | Streamlit | Como Crypto Tracker |
| Docker | Dockerfile + Compose | Como ambos |
| Tests | pytest + Testcontainers | **Nuevo: PostgreSQL real en container** |

---

## 🎯 Etapa 0: Mock API de Ofertas (5 min)

No pierdas tiempo buscando una API real. Hacé un script que sirva de mock:

```python
# mock_api.py — serví esto con uvicorn aparte
# GET /api/jobs → devuelve una lista de ofertas
# GET /api/jobs/{id} → devuelve una oferta
# POST /api/apply → simula postulación

# Cada oferta: id, title, company, location, salary_min, salary_max,
#              currency, description, keywords, published_at, source
```

**Ayuda 0:** No gastes más de 30 minutos en esto. Es un mock. Usá datos ficticios, 20 ofertas, guardalas en una lista en memoria.

---

## 🎯 Etapa 1: Arquitectura y Diseño (sin código)

**Antes de escribir UNA línea de código**, respondé por escrito:

1. **Arquitectura de capas:** ¿Cómo vas a organizar el código? Dibujá el árbol de directorios.
2. **Flujo de datos:** Una oferta llega desde la Mock API. ¿Qué camino recorre hasta que un usuario la ve en el dashboard?
3. **Modelo de datos:** Diseñá las tablas de PostgreSQL. Incluí SCD Type 2 para salarios.
4. **Endpoints:** Listá todos los endpoints de la API REST con método, path, y descripción.
5. **Patrones:** ¿Qué patrones de diseño vas a aplicar? (Repository, Strategy, Factory, Middleware)
6. **Trade-offs:** ¿Qué estás sacrificando con cada decisión?

**Ayuda 1:** No hace falta que sea perfecto. La idea es que TENgas un plan antes de codear. Después ajustás sobre la marcha.

---

## 🎯 Etapa 2: Core del Dominio

**Creá el core sin dependencias externas.** Python puro, ni FastAPI, ni SQLAlchemy, ni httpx.

```python
# core/models.py — Modelos de dominio (dataclasses)
# core/exceptions.py — Jerarquía de excepciones
# core/job_service.py — Lógica de negocio con Protocol para los adapters
# core/alert_service.py — Detección de ofertas que matchean keywords
# core/scraper.py — Extracción de ofertas desde la API externa
```

**Requisitos mínimos:**

- ✅ Models con `@dataclass` e inmutables
- ✅ `Protocol` para los adapters (JobSourceProtocol, JobRepositoryProtocol)
- ✅ Jerarquía de excepciones (JobTrackerError → 4+ subclases)
- ✅ Properties calculadas (salary_formatted, match_score, days_ago)
- ✅ Sin imports externos (excepto `datetime`, `typing`)

**Ayuda 2:** Fijate cómo está hecho `core/price_service.py` y `core/models.py` de Crypto Tracker. Misma estructura.

---

## 🎯 Etapa 3: Adaptadores

### 3a: API Client (httpx async)

```python
# adapters/job_source.py
# Implementa JobSourceProtocol
# Fetch de la Mock API con httpx async
# Retry con backoff exponencial
# Cache con TTL
# Rate limiter
```

**Requisitos:**

- ✅ httpx.AsyncClient (NO requests — esto es nuevo respecto a Crypto Tracker)
- ✅ Retry con backoff (3 intentos, 1s, 2s, 4s)
- ✅ TTLCache (OrderedDict o similar, TTL 60s)
- ✅ Timeout configurable
- ✅ Error mapping: HTTP errors → excepciones del dominio

**Ayuda 3:** Mirá `adapters/api_client.py` de Crypto Tracker pero cambialo a httpx async. La diferencia: `async with httpx.AsyncClient() as client: resp = await client.get(url)`.

### 3b: Database Repository

```python
# adapters/database.py
# SQLAlchemy 2.0 models
# Repository con CRUD
# SCD Type 2 para salary (valid_from, valid_to, is_current)
# Alembic migration
```

**Requisitos:**

- ✅ 3+ tablas SQLAlchemy (jobs, alerts, saved_searches)
- ✅ SCD Type 2 para salary_range
- ✅ Repository con interfaz igual al JSON fallback
- ✅ Alembic migration
- ✅ Pool de conexiones

**Ayuda 4:** Mirá `adapters/database.py` de Crypto Tracker. Para SCD2, necesitás: `salary_valid_from`, `salary_valid_to`, `salary_is_current`. Cuando el salario cambia, cerrás la versión anterior (seteás valid_to) y creás una nueva.

### 3c: JSON Fallback (opcional)

Un FavoritesManager-style: cuando no hay DB, guardar ofertas en JSON.

---

## 🎯 Etapa 4: API REST (FastAPI)

```python
# api/server.py — FastAPI app con:
# - Lifespan (migraciones + precarga)
# - Global exception handler
# - Middleware pipeline (RequestID + Auth + RateLimit)
# - CORS configurable
# - 10+ endpoints
```

**Endpoints requeridos:**

```
GET    /health                    → Health check + DB connectivity
GET    /api/jobs                  → Listar ofertas (filtros: keyword, location, salary)
GET    /api/jobs/{id}             → Detalle de oferta
POST   /api/jobs/apply/{id}       → Postularse (guarda en DB)
GET    /api/search                → Buscar ofertas guardadas
POST   /api/alerts                → Crear alerta por keyword
GET    /api/alerts                → Alertas activas
GET    /api/alerts/triggered      → Alertas disparadas
POST   /api/cv/upload             → Subir CV (usa Storage abstracto)
GET    /api/cv/download/{id}      → Descargar CV
GET    /api/stats                 → Estadísticas (total ofertas, por fuente, trends)
```

**Requisitos:**

- ✅ Auth middleware (X-API-Key opt-in)
- ✅ Rate limiting (SlowAPI)
- ✅ RequestID middleware (structlog context)
- ✅ Logging estructurado (structlog JSON)
- ✅ Error mapping (excepciones del dominio → HTTP errors)
- ✅ Swagger docs (FastAPI automático)

**Ayuda 5:** Seguí la estructura de `api/server.py` de Crypto Tracker + `main.py` de Datlas. Combiná el error mapping de Crypto con el middleware pipeline de Datlas.

---

## 🎯 Etapa 5: CLI (Click)

```python
# cli/commands.py
# - jobs list [--keyword KEYWORD] [--location LOCATION]
# - jobs search <query>
# - alerts create <keyword>
# - alerts list
# - stats
```

**Requisitos:**

- ✅ Click commands con argumentos y opciones
- ✅ Misma lógica de negocio que la API
- ✅ Formateo de salida en tabla

**Ayuda 6:** Mirá `cli/commands.py` de Crypto Tracker. Click es straightforward.

---

## 🎯 Etapa 6: Dashboard (Streamlit)

```python
# dashboard/app.py — Streamlit dashboard
# - Tabla de ofertas con filtros
# - Detalle de oferta
# - Alertas configuráveis
# - Estadísticas (ofertas por día, por fuente)
```

**Requisitos:**

- ✅ Consume la API REST (no importa core directo)
- ✅ Filtros interactivos
- ✅ Visualización con plotly o pandas
- ✅ Theme (claro/oscuro)

---

## 🎯 Etapa 7: Storage Abstracto

```python
# adapters/storage.py
# StorageBackend (ABC)
# LocalStorage — guarda CVs en disco
# S3Storage — guarda CVs en S3
# get_storage() — factory
```

**Requisitos:**

- ✅ Misma interfaz que Datlas
- ✅ LocalStorage para dev
- ✅ S3Storage para prod (con boto3)
- ✅ Selección automática por env var

**Ayuda 7:** Copiá `services/storage.py` de Datlas. Es prácticamente lo mismo.

---

## 🎯 Etapa 8: Docker + CI/CD

```dockerfile
# Dockerfile — multi-stage con USER no-root
# docker-compose.yml — API + PostgreSQL + Mock API + Dashboard
```

**Requisitos:**

- ✅ Docker multi-stage (builder → runtime)
- ✅ USER no-root
- ✅ HEALTHCHECK
- ✅ docker-compose con depends_on + healthchecks
- ✅ GitHub Actions: lint → test → build

```yaml
# .github/workflows/test.yml
# - ruff + mypy
# - pytest con Testcontainers (PostgreSQL real)
# - Coverage > 80%
```

**Ayuda 8:** Docker multi-stage: Stage 1 (builder) instala pip, Stage 2 (runtime) copia solo lo necesario. USER nobody o un user dedicado. HEALTHCHECK con curl o python.

---

## 🎯 Etapa 9: Testing

```python
# tests/
# test_models.py        → Unit tests del core
# test_job_service.py   → Con mock source
# test_api_client.py    → Con mock HTTP
# test_db.py            → Con Testcontainers PostgreSQL
# test_api.py           → TestClient de FastAPI
# test_cli.py           → CliRunner de Click
# test_storage.py       → Local y S3 mockeado
```

**Requisitos:**

- ✅ Tests de unidad del core (sin HTTP ni DB)
- ✅ Testcontainers para PostgreSQL en tests de integración
- ✅ Hypothesis (property-based) para parseo de salarios
- ✅ TestClient para API
- ✅ CliRunner para CLI
- ✅ Coverage > 80%

**Ayuda 9:** Testcontainers:

```python
@pytest.fixture(scope="session")
def postgres():
    with PostgresContainer("postgres:16") as pg:
        yield pg.get_connection_url()
```

---

## 🎯 Etapa 10: Producción Readiness

Checklist final antes de decir "está listo":

- [ ] `docker compose up --build` levanta todo sin errores
- [ ] `/health` responde 200 con DB connected
- [ ] `GET /api/jobs` devuelve ofertas
- [ ] Auth funciona: sin key → 401, con key correcta → 200
- [ ] Rate limiting: 100 requests → 429 el 101
- [ ] Logs en JSON con request_id
- [ ] Tests pasan: `pytest --cov=src --cov-fail-under=80`
- [ ] `ruff check src/` sin errores
- [ ] `mypy src/` sin errores
- [ ] GitHub Actions pasa
- [ ] README.md con cómo levantar, arquitectura, y decisiones

---

## 📊 Sistema de Ayudas

Cada etapa tiene **3 niveles de ayuda**. Usalos SOLO si estás trabado más de 30 minutos:

| Nivel | Qué es | Cuándo usarlo |
|:-----:|:-------|:--------------|
| 🟢 Leve | Pista de 1 línea | Si sabés por dónde ir pero no recordás la syntax |
| 🟡 Media | Fragmento de código | Si no sabés cómo estructurar algo |
| 🔴 Fuerte | "Mirá el archivo X de crypto-tracker o datlas" | Si no sabés ni por dónde arrancar |

**Regla:** Si necesitás 🔴 en más de 3 etapas, no estás listo para el examen. Volvé a estudiar esas etapas del roadmap.

---

## 📝 Criterios de Evaluación

| Categoría | Peso | Aprueba si... |
|:----------|:----:|:--------------|
| **Arquitectura** | 20% | Capas claras, core sin dependencias, Protocol/ABC bien usado |
| **Funcionalidad** | 25% | Los endpoints funcionan, el dashboard muestra datos, el CLI responde |
| **Operaciones** | 20% | Docker multi-stage, USER no-root, healthchecks, auth, rate limiting, logs JSON |
| **Testing** | 20% | Testcontainers, Hypothesis, > 80% coverage |
| **Código** | 15% | Type hints, ruff clean, mypy clean, nombres claros |

| Puntaje | Resultado |
|:-------:|:----------|
| 85-100% | ✅ **Senior Ready** — podés construir proyectos profesionales sin ayuda |
| 70-84% | 🟡 SSR+ — falta pulir conceptos, pero estás cerca |
| 50-69% | 🔜 Seguí estudiando los gaps |
| < 50% | ❌ Repetí el roadmap antes de intentar de nuevo |

---

## 💡 Tips finales

1. **Arrancá por el core (Etapa 2).** Siempre. No toques FastAPI hasta que el core funcione.
2. **Commit cada etapa.** `git add . && git commit -m "etapa X: ..."`.
3. **Si te trabás 30 min → ayuda.** No te quedes 3 horas dando vueltas.
4. **No busques la perfección.** La primera versión no tiene que ser linda. Tiene que FUNCIONAR.
5. **El orden importa:** Core → Adapters → API → CLI → Dashboard → Docker → Tests.

---

*Este examen evalúa si podés construir un proyecto completo desde cero aplicando TODO lo que estudiamos en el roadmap. Si lo pasás, no tenés nada que envidiarle a un SSR con 3 años de experiencia.*

---

---

## 🇬🇧 English Section

Answer in English: Build a scraping system architecture from scratch. Explain each component's role, how they communicate, failure modes, and how you would scale it.
