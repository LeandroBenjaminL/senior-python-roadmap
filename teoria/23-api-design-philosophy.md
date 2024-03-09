# 🏗️ API Design Philosophy — REST, GraphQL, gRPC y más

> En una entrevista Senior no te preguntan "¿cómo hacés un endpoint?" — te preguntan "¿cómo diseñás una API que evolucione sin romper clientes?" o "¿REST o GraphQL para este caso?". Acá no se trata de sintaxis, se trata de **contratos, versionado, evolvabilidad y trade-offs**.
>
> **Peso en entrevista:** 🟡 Medio-Alto. System design siempre incluye diseñar APIs. Las preguntas de diseño de APIs son comunes en rondas Senior.

---

## 📖 Tabla de contenidos

| # | Sección | Qué te llevás |
| --- | --------- | --------------- |
| 1 | Los principios universales | Lo que aplica a cualquier estilo de API |
| 2 | REST | Cuándo, cómo, y los errores más comunes |
| 3 | GraphQL | Cuándo aporta valor y cuándo es overkill |
| 4 | gRPC | Para comunicación interna de alto rendimiento |
| 5 | Webhooks | Para eventos asíncronos |
| 6 | Versionado | Sin romper clientes existentes |
| 7 | Paginación, filtros, ordenamiento | Patrones que toda API necesita |
| 8 | Error handling | Cómo decirle al cliente qué pasó |
| 9 | Rate limiting | Proteger tu API de abusos |
| 10 | Documentación | OpenAPI, contratos, SDKs |
| 11 | Seguridad en APIs | Auth, authorization, input validation |
| 12 | En la entrevista | Cómo diseñar APIs como Senior |

---

## 1. 🌐 Los principios universales

📖 **In English:** Before REST or GraphQL, there are universal API design principles. These apply regardless of protocol or style.

### 1.1 Los 4 principios

```text
1. Consistency — La API debe ser predecible. Si un recurso se llama
   /sources, todos los recursos siguen el mismo patrón (/sources/:id).

2. Evolvability — Los clientes no deberían romperse cuando la API
   cambia. Contratos, versionado, backward compatibility.

3. Discoverability — Un cliente debería poder entender la API sin
   documentation externa (o con la mínima posible).

4. Error Resilience — Los errores deben ser informativos, accionables,
   y no exponer información sensible.
```

### 1.2 El contrato

> **La API NO es el código. La API es el contrato entre el servidor y el cliente.**

El código puede cambiar. El contrato, una vez publicado, es sagrado. Romper el contrato = romper clientes.

```
Contrato de API:
  ✓ Paths y métodos
  ✓ Request/response schemas
  ✓ Códigos de error
  ✓ Headers requeridos
  ✓ Rate limits
  ✓ Formato de fechas, IDs, paginación
```

### 1.3 La decisión fundamental

Antes de elegir **cómo** exponer una API, definí **quién la consume**:

| Cliente | Prioridad | Estilo recomendado |
| :-------- | :---------- | :------------------- |
| Frontend (SPA, mobile) | Flexibilidad, evitar over-fetching | GraphQL o REST con sparse fieldsets |
| Otros servicios (B2B) | Estabilidad, contratos claros | REST con versionado explícito |
| Terceros/externos | Simplicidad, documentación | REST + OpenAPI |
| Microservicios internos | Performance, baja latencia | gRPC |
| Eventos asíncronos | Desacoplamiento | Webhooks + colas |

---

## 2. 🔄 REST — Representational State Transfer

📖 **In English:** REST is an architectural style, not a protocol. Resources, not actions. HTTP methods map to CRUD operations.

### 2.1 Lo que REST ES (y no es)

| REST es... | REST no es... |
| :----------- | :-------------- |
| Un estilo arquitectónico basado en recursos | Un protocolo |
| Usar HTTP como fue diseñado (GET, POST, PUT, DELETE) | Poner todo en POST |
| Recursos identificados por URLs | RPC con URLs (`/api/createUser`) |
| Stateless (cada request tiene todo lo que necesita) | Sesiones server-side |
| HATEOAS opcional (links que navegan el estado) | Swagger/OpenAPI |

### 2.2 Naming de recursos

```text
✅ Bueno:                              ❌ Malo:
GET  /sources                         GET  /getSources
GET  /sources/:id                     GET  /source?id=123
POST /sources                         POST /createSource
PUT  /sources/:id                     POST /updateSource
DELETE /sources/:id                   GET  /deleteSource?id=123
GET  /sources/:id/scrapes             GET  /getScrapesBySource
```

**Reglas:**

- Plural para colecciones (`/sources`, no `/source`)
- Anidación para relaciones (`/sources/:id/scrapes`)
- NO verbs en URLs (los verbs son los métodos HTTP)
- NO underscores si podés usar kebab-case

### 2.3 El error más común: ignorar status codes

```python
# ❌ Un endpoint que siempre devuelve 200
@app.get("/api/scrape/{source_id}")
def scrape_source(source_id: int):
    try:
        result = scraper.run(source_id)
        return {"status": "ok", "data": result}
    except SourceNotFound:
        return {"status": "error", "message": "Source not found"}
    except RateLimited:
        return {"status": "error", "message": "Rate limited"}
    except Exception as e:
        return {"status": "error", "message": str(e)}

# ✅ Cada resultado tiene su status code
@app.get("/api/scrape/{source_id}")
def scrape_source(source_id: int):
    try:
        result = scraper.run(source_id)
        return JSONResponse(result, status_code=200)
    except SourceNotFound:
        return JSONResponse(
            {"error": "source_not_found", "message": f"Source {source_id} not found"},
            status_code=404
        )
    except RateLimited:
        return JSONResponse(
            {"error": "rate_limited", "retry_after": 60},
            status_code=429,
            headers={"Retry-After": "60"}
        )
    except Exception as e:
        logger.error("scrape_error", source_id=source_id, error=str(e))
        return JSONResponse(
            {"error": "internal_error", "message": "Unexpected error"},
            status_code=500
        )
```

### 2.4 Cuándo NO usar REST

| Situación | Por qué |
| :---------- | :-------- |
| Alta frecuencia de requests internos | gRPC es más eficiente (binary protocol, streaming) |
| Cliente necesita datos de múltiples recursos en una llamada | GraphQL evita N+1 requests |
| Operaciones no CRUD (ejecutar un workflow, trigger un proceso) | REST fuerza acciones a ser recursos, a veces es forzado |
| Streaming en tiempo real | WebSockets o SSE son mejores |

---

## 3. ⚡ GraphQL

📖 **In English:** GraphQL lets clients request exactly the data they need. It's not a replacement for REST — it's a tool for specific problems.

### 3.1 Cuándo usar GraphQL

| ✅ Usá GraphQL | ❌ NO uses GraphQL |
| :-------------- | :----------------- |
| Clientes con necesidades de datos muy distintas | API pública para terceros |
| Aplicaciones mobile (ancho de banda limitado) | Operaciones simples CRUD |
| Múltiples clientes que consumen subsets diferentes | Caché HTTP simple (REST es más fácil de cachear) |
| Producto que evoluciona rápido | Sistema con queries mayormente predecibles |

### 3.2 El trade-off

| Aspecto | REST | GraphQL |
| :-------- | :----- | :-------- |
| **Over-fetching** | Puede traer datos de más | Solo trae lo que pedís |
| **Under-fetching** | Puede requerir N requests | Un solo request trae todo |
| **Caché HTTP** | Natural (caché por URL) | Difícil (POST, queries dinámicas) |
| **Complejidad server** | Baja-media | Alta (resolvers, N+1 problem) |
| **Versionado** | URLs o headers | Sin versionado (evolución continua) |
| **Documentación** | OpenAPI (maduro) | GraphQL introspection (built-in) |
| **Performance** | Predecible | Puede ser impredecible (queries anidadas) |

### 3.3 N+1 problem en GraphQL

Es el problema clásico: un resolver que hace 1 query para la lista + N queries para cada ítem.

```graphql
query {
  sources {
    name
    lastScrape {     # ⚠️ 1 query por source
      status
      timestamp
    }
  }
}
```

**Solución:** DataLoader (batching + caching):

```python
# Sin DataLoader: N+1 queries
def resolve_last_scrape(source):
    return db.query(Scrape).filter(Scrape.source_id == source.id).first()
    # Si hay 10 sources, son 11 queries

# Con DataLoader: 2 queries total
def batch_load_scrapes(source_ids):
    scrapes = db.query(Scrape).filter(Scrape.source_id.in_(source_ids)).all()
    return {s.source_id: s for s in scrapes}

loader = DataLoader(batch_load_scrapes)
```

---

## 4. ⚙️ gRPC

📖 **In English:** gRPC uses HTTP/2, Protocol Buffers, and generates typed clients. It's designed for internal service-to-service communication.

### 4.1 Cuándo usarlo

| ✅ Usá gRPC | ❌ NO uses gRPC |
| :----------- | :--------------- |
| Comunicación entre microservicios | APIs públicas para browsers |
| Streaming de datos (server-streaming, bidirectional) | Clientes que no controlás |
| Sistemas de alta performance (chat, logs, metrics) | Equipos sin experiencia en protobuf |
| Sistemas Polyglot (múltiples lenguajes) | Prototipos o sistemas chicos |

### 4.2 REST vs gRPC

```text
REST:
  GET /api/scrapes?source=123&page=1
  → JSON response (human-readable, verboso)
  → HTTP/1.1 (sin multiplexing nativo)
  → Tipado: optional (OpenAPI, tipos en runtime)

gRPC:
  rpc ListScrapes(ListScrapesRequest) returns (ListScrapesResponse) {}
  → Protobuf binary response (compacto, rápido)
  → HTTP/2 (multiplexing, streaming, header compression)
  → Tipado: fuerte (genera código cliente/servidor)
```

### 4.3 gRPC en el stack de scraping

Para comunicación interna entre servicios (no para exponer al frontend):

```protobuf
service ScraperService {
    rpc ScrapeSource (ScrapeRequest) returns (ScrapeResponse);
    rpc ListSources (ListSourcesRequest) returns (stream Source);
    rpc MonitorChanges (MonitorRequest) returns (stream ChangeEvent);
}
```

---

## 5. 🔔 Webhooks

📖 **In English:** Webhooks are callbacks — instead of the client polling, the server sends HTTP requests to the client when something happens.

### 5.1 Cuándo usarlos

```text
Polling (cliente pregunta):          Webhook (servidor avisa):
  GET /api/scrapes/status  cada 5s     Servidor → POST https://cliente/webhook
  "¿cambió algo?"                      "cambió esto"

Usos típicos:
- Notificar a otro servicio que un scrape terminó
- Trigger de workflows cuando hay datos nuevos
- Integración con sistemas externos (Slack, Teams, email)
```

### 5.2 Consideraciones

| Aspecto | Qué tenés que manejar |
| :-------- | :--------------------- |
| **Retry** | Si el cliente devuelve 500, reintentá con backoff |
| **Idempotency** | El mismo webhook puede llegar múltiples veces |
| **Security** | Verificá que el webhook viene de tu sistema (firma HMAC) |
| **Rate limiting** | No saturés al cliente con webhooks |
| **Dead letters** | Si el cliente nunca responde, ¿qué hacés con el evento? |

---

## 6. 📦 Versionado

📖 **In English:** APIs evolve. Clients don't. Versioning is how you manage this tension.

### 6.1 Estrategias

| Estrategia | Cómo | Pros | Contras |
| :----------- | :----- | :----- | :-------- |
| **URL versioning** | `/v1/sources`, `/v2/sources` | Fácil, obvio, cacheable | URLs feas, múltiples codebases |
| **Header versioning** | `Accept: application/vnd.api+json; version=2` | URLs limpias | Difícil de cachear, no obvio |
| **Query param** | `/sources?version=2` | Fácil | Cache breaking, URL pollution |
| **No versioning** | Evolución backward-compatible | Sin deuda de versionado | Difícil de mantener |

### 6.2 Lo que un Senior hace

> **Preferí no versionar. Si tenés que versionar, usá URL. Si versionás mucho, algo está mal en tu diseño.**

La mayoría de los cambios de API no requieren versionado. Son backward-compatible:

- Agregar un campo nuevo (los clients existentes lo ignoran)
- Agregar un endpoint nuevo (no rompe nada)
- Relaxear validación (ej: campo required → optional)

Solo versioná cuando el cambio NO es backward-compatible:

- Renombrar/eliminar un campo
- Cambiar el tipo de un campo
- Cambiar la semántica de un endpoint
- Eliminar un endpoint

---

## 7. 🔍 Paginación, filtros y ordenamiento

📖 **In English:** Collections need pagination, filtering, and sorting. The patterns are standard — use them.

### 7.1 Paginación

```text
# Cursor-based (recomendado para sistemas de scraping)
GET /sources?cursor=abc123&limit=20
Response:
{
  "data": [...],
  "next_cursor": "def456",
  "has_more": true
}

# Offset-based (simple, pero frágil con datos que cambian)
GET /sources?offset=0&limit=20
Response:
{
  "data": [...],
  "total": 1000,
  "offset": 0,
  "limit": 20
}
```

### 7.2 Filtros

```text
# Por campo exacto
GET /scrapes?source_id=123&status=failed

# Por rango
GET /scrapes?created_at[gte]=2024-01-01

# Búsqueda
GET /sources?search=boletin

# Múltiples valores
GET /sources?status=pending,processing
```

### 7.3 Ordenamiento

```text
GET /scrapes?sort=-created_at     # descendente por created_at
GET /scrapes?sort=source_id       # ascendente por source_id
GET /scrapes?sort=-created_at,source_id  # múltiples criterios
```

---

## 8. ❌ Error handling

📖 **In English:** Errors are part of the API contract. They should be informative, actionable, and consistent.

### 8.1 Respuesta de error estándar

```json
{
    "error": {
        "code": "source_not_found",
        "message": "Source with ID 123 was not found.",
        "details": {
            "source_id": 123
        },
        "request_id": "req-abc-123",
        "docs_url": "https://docs.api.com/errors/source_not_found"
    }
}
```

### 8.2 Códigos HTTP correctos

| Código | Significado | Cuándo usarlo |
| :------- | :------------ | :-------------- |
| **200** | OK | Todo funcionó |
| **201** | Created | POST creó un recurso nuevo |
| **204** | No Content | DELETE exitoso, sin body |
| **400** | Bad Request | Input inválido (falta campo, formato incorrecto) |
| **401** | Unauthorized | No autenticado |
| **403** | Forbidden | Autenticado pero sin permiso |
| **404** | Not Found | Recurso no existe |
| **409** | Conflict | Conflicto (ej: recurso duplicado) |
| **422** | Unprocessable Entity | Datos válidos pero semánticamente incorrectos |
| **429** | Too Many Requests | Rate limit excedido |
| **500** | Internal Server Error | Error inesperado del servidor |
| **502** | Bad Gateway | Upstream service falló |
| **503** | Service Unavailable | Servicio temporalmente no disponible |

---

## 9. 🚦 Rate limiting

📖 **In English:** Rate limiting protects your API from abuse. It's not optional — every public API should have it.

### 9.1 Estrategias

| Estrategia | Cómo | Caso de uso |
| :----------- | :----- | :------------ |
| **Token Bucket** | Se acumulan tokens a tasa constante, se gastan por request | Tráfico con picos |
| **Leaky Bucket** | Cola de requests con tasa de salida fija | Tráfico estable |
| **Sliding Window** | Cuenta requests en ventana de tiempo móvil | Control preciso |
| **Fixed Window** | Cuenta requests en ventana fija (ej: 100 requests/hora) | Simple |

### 9.2 Headers de rate limiting

```http
HTTP/1.1 200 OK
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 87
X-RateLimit-Reset: 1625000000
Retry-After: 120
```

---

## 10. 📚 Documentación y contratos

📖 **In English:** API documentation should be generated from code, not maintained separately.

### 10.1 OpenAPI / Swagger

La documentación de la API debe ser generada del código, no escrita a mano:

```python
from fastapi import APIRouter, Query

router = APIRouter(prefix="/v1/sources", tags=["sources"])

@router.get("/{source_id}")
async def get_source(
    source_id: int = Path(..., description="Source ID from the database"),
    include_stats: bool = Query(False, description="Include scraping statistics")
) -> SourceResponse:
    """Get a scraping source by ID.

    Returns the source configuration, last scrape status, and optional statistics.
    """
    ...
```

FastAPI genera OpenAPI automáticamente. Siempre que puedas, preferí este approach.

---

## 11. 🔒 Seguridad en APIs

📖 **In English:** API security is layered: authentication (who you are), authorization (what you can do), validation (what you can send).

### 11.1 Autenticación

| Método | Cuándo | Cómo |
| :------- | :------- | :----- |
| **API Keys** | APIs internas o B2B | Header `X-API-Key` |
| **JWT** | APIs con frontend | `Authorization: Bearer <token>` |
| **OAuth 2.0** | APIs de terceros | Authorization code flow |
| **mTLS** | Comunicación entre servicios | Certificados mutuos |

### 11.2 Lo mínimo que toda API debe tener

```python
# 1. Rate limiting
@app.middleware("http")
async def rate_limit(request: Request, call_next):
    client_ip = request.client.host
    key = f"ratelimit:{client_ip}"
    current = await redis.incr(key)
    if current == 1:
        await redis.expire(key, 60)
    if current > 100:
        return JSONResponse({"error": "rate_limited"}, status_code=429)

# 2. Input validation (Pydantic)
class CreateSourceRequest(BaseModel):
    name: str = Field(..., min_length=1, max_length=200)
    url: HttpUrl
    scraper_type: Literal["requests", "playwright"]

# 3. Auth check
def verify_api_key(request: Request):
    api_key = request.headers.get("X-API-Key")
    if not api_key or not is_valid_key(api_key):
        raise HTTPException(status_code=401)

# 4. Logging de requests
@app.middleware("http")
async def log_requests(request: Request, call_next):
    request_id = str(uuid4())
    logger.info("api_request", method=request.method, path=request.url.path,
                request_id=request_id)
    response = await call_next(request)
    logger.info("api_response", status=response.status_code, request_id=request_id)
    return response
```

---

## 12. 🎤 En la entrevista — Cómo diseñar APIs como Senior

📖 **In English:** API design questions test your ability to make trade-offs, think about clients, and design for evolution.

### 12.1 Estructura de respuesta para "diseñá una API"

```text
1. **Entendé los requerimientos**
   "¿Quién consume esta API? ¿Frontend, otros servicios, externos?
   ¿Qué operaciones necesita? ¿Sincrónico o asincrónico?
   ¿Qué volumen de requests esperamos?"

2. **Definí los recursos**
   "Los recursos principales son [X, Y, Z]. Las relaciones son [A tiene B].
   Los endpoints serían: GET/POST /recurso, GET/PUT/DELETE /recurso/:id"

3. **Elegí el estilo**
   "Para este caso, REST es mejor porque [razón].
   GraphQL sería overkill porque [razón]."

4. **Definí el contrato**
   "Request/response schemas, códigos de error, paginación, rate limiting."

5. **Mencioná trade-offs**
   "Elegí versionado por URL porque es más simple para los clientes,
   aunque las URLs quedan menos limpias.
   Para rate limiting uso sliding window porque necesito control preciso."

6. **Seguridad**
   "API Keys para autenticación, rate limiting, input validation con schemas."
```

### 12.2 Ejemplo completo

> **Entrevistador:** "Diseñá una API para un sistema de scraping"

```text
Senior:

"Primero, identifico los consumidores. Asumo que es una API interna
para que otros equipos configuren scrapers y consulten resultados.

Recursos principales:
- /sources — las fuentes a scrapear (CRUD)
- /scrapes — las ejecuciones de scraping (read-only, POST para trigger)
- /results — los datos scrapeados (read-only)

Para fuentes y scrapes uso REST con paginación cursor-based.
Para resultados, considero GraphQL porque los consumidores pueden
necesitar subsets muy distintos de datos.

Versionado: URL /v1/sources, /v2/sources. Solo versiono cuando
el cambio no es backward-compatible.

Rate limiting: sliding window, 100 requests/minuto por cliente.
Headers estándar (X-RateLimit-Limit, X-RateLimit-Remaining).

Error handling: códigos HTTP correctos (400, 404, 429, 500),
respuesta de error estandarizada con código de error interno.

Seguridad: API Keys para clientes internos.

El trade-off principal: REST es más simple y cacheable, pero si
los clientes necesitan joins complejos, van a hacer N+1 requests.
Ahí evaluaría si agregar un endpoint específico o migrar a GraphQL."
```

---

## 🔍 Resumen Ejecutivo

```text
┌──────────────────────────────────────────────────────────────┐
│                 API DESIGN EN 30 SEGUNDOS                     │
├──────────────────────────────────────────────────────────────┤
│ 1. REST para APIs públicas y CRUD                            │
│ 2. GraphQL para clientes con necesidades de datos variables  │
│ 3. gRPC para comunicación interna de alto rendimiento        │
│ 4. Versioná solo cuando el cambio no es backward-compatible  │
│ 5. Cursor-based pagination, filtros consistentes             │
│ 6. Status codes correctos, errores informativos              │
│ 7. Rate limiting + auth siempre                              │
└──────────────────────────────────────────────────────────────┘
```

| Estilo | Cuándo | Trade-off clave |
| :------- | :------- | :---------------- |
| **REST** | APIs públicas, operaciones CRUD | Simplicidad vs N+1 requests |
| **GraphQL** | Clientes con necesidades variables | Flexibilidad vs complejidad de cacheo |
| **gRPC** | Microservicios, alta performance | Eficiencia vs complejidad de setup |
| **Webhooks** | Eventos asíncronos, notificaciones | Desacoplamiento vs retry/seguridad |

---

*Esta teoría complementa System Design (12-system-design.md) y Operations & Security (15-operations-security.md). Una API bien diseñada muestra Seniority antes de escribir una línea de código.*
