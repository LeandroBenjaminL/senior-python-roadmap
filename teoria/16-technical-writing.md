# 📝 Technical Writing: ADRs, RFCs y Documentación

> Un Senior pasa mucho tiempo comunicando decisiones por escrito. ADRs, RFCs, design docs, post-mortems. La claridad de escritura es directamente proporcional a tu influencia técnica.
>
> **Peso en entrevista:** 🟢 Medio-Bajo. Pero en el día a día del Senior, es esencial.

---

## 📖 Tabla de contenidos

| # | Sección | Qué te llevás |
|---|---------|---------------|
| 1 | ADRs (Architecture Decision Records) | Documentar decisiones técnicas |
| 2 | RFCs (Request for Comments) | Propuestas de cambios grandes |
| 3 | Design Docs | Documentos de diseño de sistemas |
| 4 | Post-mortems | Documentación de incidentes |
| 5 | Documentación de APIs | OpenAPI, Swagger, README |
| 6 | Documentación de código | Comentarios que importan |
| 7 | Principios de escritura técnica | Claridad, concisión, estructura |

---

## 1. 📐 ADRs (Architecture Decision Records)

📖 **In English:** Architecture Decision Records document important technical decisions. Each ADR covers: context, options considered, decision, consequences, and when to revisit. ADRs preserve institutional knowledge.


### Por qué importan

```text
Sin ADR:
  "¿Por qué decidimos usar Kafka en vez de Redis?"
  "No me acuerdo, fue hace 6 meses."
  *tristeza*

Con ADR:
  "Mirá ADR-004. Usamos Kafka porque necesitábamos persistencia y
   replay de mensajes. Redis Queue no daba garantías de entrega.
   Si el volumen sube a 10M/día, revisitamos."
```

### Template

```markdown
# ADR-001: Título descriptivo de la decisión

## Contexto
Explicá el problema, las constraints, el contexto técnico y de negocio.
2-3 párrafos. Suficiente para que alguien nuevo entienda por qué
estábamos considerando este cambio.

Ej: "El scraper actual procesa URLs secuencialmente.
Necesitamos escalar a 2M URLs/día. El equipo tiene experiencia con
Python y SQL Server. Deadline: 6 semanas."

## Opciones Consideradas

### Opción A: asyncio.gather + Semaphore
- Simple, no requiere infraestructura adicional
- Sin persistencia: si el proceso muere, las URLs se pierden
- Sin backpressure: si la DB está lenta, el scraper igual produce

### Opción B: Kafka + asyncio
- Persistencia: URLs seguras aunque el proceso muera
- Backpressure natural: los consumers procesan a su ritmo
- Más infraestructura que mantener (Kafka cluster)
- Requiere DevOps setup

### Opción C: Celery + Redis
- Persistencia (Redis)
- Familiar para el equipo (usan Celery en otros servicios)
- Overkill para scraping (diseñado para task processing, no streaming)
- Latencia adicional vs Kafka

## Decisión
Elegimos Opción B: Kafka + asyncio.

**Criterios:**
1. Persistencia requerida (descarta A)
2. Queremos backpressure natural (Kafka gana)
3. El equipo está dispuesto a aprender Kafka
4. Proyección de crecimiento: si llegamos a 10M/día, Kafka escala mejor

## Consecuencias
+ URLs persistentes ante crashes
+ Escalabilidad horizontal (agregar consumers)
+ Backpressure automático
- Kafka cluster operational overhead
- Curva de aprendizaje del equipo
- Costo de infra ($200/mes para un cluster básico)

## Revisit
Revisitar si:
- El volumen supera 10M URLs/día
- El equipo reporta issues operativos recurrentes con Kafka
- Aparece una alternativa mejor (Redpanda, Pulsar)
```

### Ejercicio

Escribí un ADR para **tres decisiones** de tu proyecto actual:

1. Por qué usás pytest en vez de unittest
2. Por qué usás Docker Compose en vez de K8s para dev local
3. Por qué usás SQL Server en vez de PostgreSQL

---

## 2. 📨 RFCs (Request for Comments)

📖 **In English:** Request For Comments is a proposal process for significant changes. Include: summary, motivation, detailed design, alternatives, risks, and timeline. RFCs invite feedback before implementation begins.


### Para qué sirven

Un RFC es para cambios grandes que requieren consenso:

- Nueva arquitectura
- Cambio de base de datos
- Nueva feature transversal
- Cambio de proceso de equipo

### Template

```markdown
# RFC: [Título]

## Summary
Un párrafo. Qué proponés y por qué.

## Motivation
Por qué necesitamos esto. Datos concretos si es posible.
"Actualmente procesamos 200K URLs/día con 99% de éxito.
El negocio proyecta 2M URLs/día para el Q3. El sistema actual
no escala porque..."

## Detailed Design
- Arquitectura (diagrama ASCII o link a diagram)
- Componentes: cuáles, qué hace cada uno, cómo se comunican
- APIs: endpoints, contratos
- Data model: nuevas tablas, cambios a existentes
- Migration plan: cómo llegar del estado actual al nuevo

## Alternatives Considered
- Alternativa A: [breve descripción] → descartado por [razón]
- Alternativa B: [breve descripción] → descartado por [razón]
- Alternativa C (elegida): [por qué esta]

## Risks & Mitigations
| Riesgo | Probabilidad | Impacto | Mitigación |
|:-------|:-----------:|:-------:|:-----------|
| Dependencia externa no disponible | 30% | +2 semanas | Tener fallback |
| Performance no cumple SLO | 20% | +1 semana | Benchmark temprano |

## Timeline
- Semana 1: RFC review + alignment
- Semana 2-3: Implementation
- Semana 4: Testing + deploy a staging
- Semana 5: Deploy a producción

## Open Questions
- [ ] ¿Cómo manejamos el rollback?
- [ ] ¿Quién va a mantener esto?
```

---

## 3. 🏛️ Design Docs

📖 **In English:** Design docs describe system architecture before building. Include: goals, non-goals, architecture diagram, data model, API design, and scaling considerations. Review with peers before coding.


### Estructura de un buen design doc

```markdown
# Design Doc: [Nombre del Sistema]

## Goals
Qué queremos lograr (concreto, medible).
- Procesar 2M URLs/día
- 99.5% tasa de éxito
- < 5s p99 de latencia

## Non-Goals
Qué NO estamos resolviendo (tan importante como los goals).
- No estamos diseñando el dashboard
- No estamos mejorando el scraper de fuentes internas
- No estamos migrando la base de datos

## Architecture
[Diagrama ASCII o link]

## Detailed Design
- Component breakdown
- API contracts
- Data flow
- Error handling

## Testing Strategy
- Unit tests: parsers, validators
- Integration tests: Testcontainers + SQL Server
- E2E tests: scraper real contra staging environment

## Monitoring & Alerting
- Métricas: success_rate, duration, queue_depth
- Alertas: success_rate < 95%, queue_depth > 10K
- Dashboards: Grafana overview

## Rollout Plan
1. Canary: 1% de tráfico → 1 día
2. Gradual: 25% → 2 días, 50% → 2 días, 100% → 2 días
3. Rollback plan: feature flag OFF → vuelta al scraper legacy
```

---

## 4. 📋 Post-mortems

(Ya cubierto en profundidad en `teoria/15-operations-security.md` — sección 2)

Resumen: blameless, timeline, causa raíz, acciones con dueños y deadlines.

---

## 5. 🌐 Documentación de APIs

### Una API bien documentada

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from typing import Optional

app = FastAPI(
    title="Scraper API",
    description="API para disparar y monitorear scrapers distribuidos",
    version="2.0.0",
    contact={
        "name": "Equipo Scraper",
        "url": "https://teams/scraper",
    },
)

class ScrapeRequest(BaseModel):
    url: str
    """URL a scrapear. Debe ser un dominio permitido."""
    source: str
    """Identificador de la fuente (ej: 'mercadolibre', 'boletin')."""
    priority: Optional[int] = 0
    """Prioridad del scrapeo. 0 = normal, 1 = alta, 2 = urgente."""

class ScrapeResponse(BaseModel):
    job_id: str
    """ID único del job de scraping."""
    status: str
    """Estado inicial: 'pending' | 'running' | 'completed'."""
    estimated_seconds: int
    """Tiempo estimado de procesamiento."""

@app.post(
    "/api/v2/scrape",
    response_model=ScrapeResponse,
    summary="Disparar scraping de una URL",
    responses={
        200: {"description": "Job creado exitosamente"},
        400: {"description": "URL inválida o dominio no permitido"},
        429: {"description": "Rate limit excedido"},
    },
)
async def trigger_scrape(request: ScrapeRequest):
    """
    Dispara el scraping de una URL.

    La URL se encola en Kafka y un worker la procesa asíncronamente.
    El resultado se puede consultar via GET /api/v2/jobs/{job_id}.

    **Rate limits:**
    - 100 requests/min por usuario
    - 1000 requests/min por IP

    **Ejemplo:**
    ```json
    {
        "url": "https://www.mercadolibre.com.ar/producto-123",
        "source": "mercadolibre",
        "priority": 0
    }
    ```
    """
    ...
```

### Lo que Senior documenta

- **URL, método, headers, body** de cada endpoint
- **Status codes** (200, 400, 401, 429, 500) con significados
- **Rate limits** explícitos
- **Ejemplos** de request y response
- **Error codes** y qué significan

---

## 6. 💬 Documentación de código

### Comentarios que importan

```python
# ❌ MAL: dice lo obvio
# Incrementar el contador
counter += 1

# ❌ MAL: comentario que debería ser código
# Si la URL empieza con https
if url.startswith("https"):

# ✅ BIEN: explica POR QUÉ, no QUÉ
# Usamos retry con backoff exponencial porque la API externa
# rate-limea después de 10 requests/segundo. Sin esto, el scraper
# falla masivamente durante horario pico (9-12 AM).
@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=2, max=30))
async def fetch_url(url: str):
    ...

# ✅ BIEN: contexto que no está en el código
# Este índice covering evita un key lookup pesado.
# Ver execution plan: la query original hacia 50K logical reads,
# con el índice hace 200.
CREATE INDEX IX_productos_precio_covering
ON productos (fuente, updated_at)
INCLUDE (precio, nombre);
```

---

## 7. ✍️ Principios de escritura técnica

### 1. Conocé a tu audiencia

| Audiencia | Qué necesita |
|:----------|:-------------|
| **Otro dev** | Detalles técnicos, APIs, algoritmos |
| **Tech lead** | Arquitectura, trade-offs, decisiones |
| **Manager** | Timeline, riesgos, impacto |
| **Stakeholder** | Qué, cuándo, cuánto cuesta |

### 2. La pirámide invertida

```text
Lo más importante primero.
Si solo leen el primer párrafo, que se lleven lo esencial.
Después detalles.
Después referencias.

Ej: "Propongo migrar el scraper a Kafka por persistencia y escalabilidad.
  Si el proceso muere, no perdemos URLs. Costo estimado: $200/mes.
  Deadline: 3 semanas.
  Detalles técnicos: ver sección Architecture."
```

### 3. Usá listas, no párrafos

| ❌ Párrafo | ✅ Listas |
|:-----------|:----------|
| "El scraper tiene 3 componentes principales: el coordinator que distribuye URLs, el worker que scrapea, y el parser que extrae datos..." | **Componentes:**

- **Coordinator:** distribuye URLs vía Kafka
- **Worker:** scrapea URLs con httpx async
- **Parser:** extrae datos y valida estructura |

### 4. Diagramas ASCII cuando no hay imágenes

```text
                    ┌──────────┐
                    │  Kafka   │
                    └────┬─────┘
                         │
              ┌──────────┼──────────┐
              │          │          │
         ┌────▼───┐ ┌───▼────┐ ┌───▼────┐
         │Worker 1│ │Worker 2│ │Worker 3│
         └────────┘ └────────┘ └────────┘
```

### 5. Menos es más

Cada palabra extra es ruido. Escribí, después editá para sacar el 30% que sobra.

---

*Teoría complementaria al plan Senior. Escribí al menos 3 ADRs y 1 RFC antes de tu entrevista.*

---

## 📖 Technical English — Key Vocabulary

| English | Spanish | Context |
|---------|---------|---------|
| ADR | registro de decisión de arquitectura | Architecture Decision Record |
| RFC | solicitud de comentarios | Request For Comments proposal |
| proposal | propuesta | technical design proposal |
| trade-off | compensación | documenting trade-offs |
| decision log | registro de decisiones | keeping a decision history |
| rationale | fundamento / razón | reasoning behind a decision |
| consequence | consecuencia | documenting consequences of a decision |
| context | contexto | problem context and background |
