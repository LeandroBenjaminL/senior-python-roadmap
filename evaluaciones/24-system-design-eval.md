# 🏗️ Evaluación: System Design — Scraper Distribuido

> **Tipo:** System Design
> **Duración estimada:** 45-60 minutos
> **Evalúa:** Capacidad de diseñar un sistema completo, justificar decisiones técnicas, identificar trade-offs
> **Modalidad:** Diseño abierto con criterios de evaluación explícitos

---

## 📋 Instrucciones

Diseñá un **scraper distribuido** que procese 500+ fuentes heterogéneas. No hay una respuesta única — se evalúa cómo pensás, qué trade-offs identificás, y cómo justificás cada decisión.

**Formato de respuesta recomendado:**

```
Requerimientos clarificados: ...
Vista general (texto o diagrama): ...
Componentes: ...
Flujo de datos: ...
Decisiones clave (con trade-offs): ...
Manejo de fallos: ...
Escalabilidad: ...
```

**Criterios de evaluación:**

| Criterio | Peso | Lo que buscamos |
| :--------- | :----: | :---------------- |
| Clarificación de req | 15% | No asumís — preguntás, definís alcance, identificás restricciones |
| Arquitectura general | 20% | Componentes claros, responsabilidades bien asignadas, flujo coherente |
| Decisiones técnicas | 25% | Cada decisión tiene justificación + trade-off explícito |
| Manejo de fallos | 20% | Considerás partial failure, retry, DLQ, idempotencia, circuit breaker |
| Escalabilidad | 10% | El diseño escala a más fuentes/volumen sin reescribir |
| Comunicación | 10% | Explicás claro, estructurás la respuesta, mostrás seguridad |

---

## 📝 El desafío

### Contexto

Tu empresa necesita scrapear **500 fuentes de datos** (sitios web, APIs REST, feeds RSS) y **unificarlos** en un solo repositorio de datos. Cada fuente tiene:

- Frecuencia de scrapeo: desde 30 min hasta 24 hs
- Formato de respuesta: HTML, JSON, XML, CSV, PDF
- Volumen: desde 10 registros/día hasta 500,000/día
- Confiabilidad: algunas fuentes son estables, otras cambian estructura semanalmente

### Requerimientos funcionales

1. Programar scrapeos respetando la frecuencia de cada fuente
2. Detectar cambios estructurales en las fuentes automáticamente
3. Almacenar datos históricos con SCD2
4. Exponer datos unificados vía API REST
5. Alertar cuando una fuente deje de funcionar

### Restricciones

- Stack: Python, SQL Server (obligatorio), cloud a elección
- Equipo: 4 personas
- Presupuesto cloud: ~$2,000/mes
- Las fuentes están en distintos países (latencia de red variable)
- Las fuentes pueden tener rate limiting

### Tu tarea

Diseñá el sistema completo. Incluí:

1. **Diagrama de arquitectura** (describilo en texto claro)
2. **Stack tecnológico** y por qué cada componente
3. **Flujo de datos** desde que se programa un scrape hasta que los datos están en la API
4. **Schema de la DB** (tablas principales, sin SQL completo)
5. **Manejo de errores** (timeout, rate limiting, cambios estructurales, fallo total de fuente)
6. **Estrategia de escalabilidad** de 500 a 5,000 fuentes

---

<details>
<summary>🔍 Resolución modelo (nivel Senior)</summary>

### 1. Requerimientos clarificados

**Antes de diseñar, pregunto:**

- "¿Los 500 sources están identificados o hay discovery?" → Identificados
- "¿El schema unificado es fijo o evoluciona?" → Evoluciona
- "¿Necesitamos datos en tiempo real o batch diario está bien?" → Batch con ventanas de 1h
- "¿Quién consume la API?" → Equipos internos de data science
- "¿Hay compliance o retención legal?" → 90 días mínimo

### 2. Arquitectura general

```
┌─────────────┐    ┌────────────────┐    ┌─────────────────┐
│  Scheduler   │───▶│  Topic: jobs   │───▶│  Worker Pool    │
│  (cronjob +  │    │  (Kafka)       │    │  (consumer      │
│   API)       │    │                │    │   group)         │
└─────────────┘    └────────────────┘    └─────────────────┘
                                                │
                                                ▼
                                        ┌────────────────┐
                                        │  Topic: raw    │
                                        │  data (Kafka)  │
                                        └────────────────┘
                                                │
                                    ┌───────────┼───────────┐
                                    ▼           ▼           ▼
                            ┌──────────┐ ┌──────────┐ ┌──────────┐
                            │Validador │ │Parser    │ │Detector  │
                            │(schema)  │ │(HTML→JSON)│ │cambios   │
                            └──────────┘ └──────────┘ └──────────┘
                                    │           │           │
                                    ▼           ▼           ▼
                            ┌──────────────────────────────────┐
                            │      Topic: processed (Kafka)    │
                            └──────────────────────────────────┘
                                    │
                                    ▼
                            ┌────────────────┐
                            │  Loader (SCD2) │───▶ SQL Server
                            └────────────────┘
                                    │
                                    ▼
                            ┌────────────────┐
                            │  API Layer     │───▶ Consumidores
                            │  (FastAPI)     │
                            └────────────────┘
```

### 3. Stack tecnológico

| Componente | Tecnología | Por qué |
| :----------- | :----------- | :-------- |
| **Message broker** | Kafka | Necesito retención, reprocesamiento, múltiples consumidores |
| **Scheduler** | APScheduler + cronjob | Simple, controlable, sin dependencias externas |
| **Workers** | Python + asyncio + httpx | I/O bound, async da mejor throughput |
| **Parser** | BeautifulSoup + lxml | HTML, XML. PDF con PyMuPDF |
| **Almacenamiento** | SQL Server | Obligatorio. Particionado por mes + índices |
| **Cache** | Redis | Rate limiting, idempotency keys, metadata de fuentes |
| **API** | FastAPI | Async, Pydantic validation, OpenAPI automático |
| **Monitoreo** | Prometheus + Grafana | Lag de Kafka, tasa de error, tiempos de respuesta |
| **Infraestructura** | K8s en cloud | Escalabilidad horizontal |

### 4. Flujo de datos

```
1. Scheduler publica → Kafka topic "scraping.jobs"
   { fuente_id: 42, url: "...", tipo: "html", frecuencia: "6h" }

2. Worker consume → descarga → publica → Kafka topic "scraping.raw"
   { fuente_id: 42, url: "...", raw: "<html>...", checksum: "abc", ts: "..." }

3. Validador consume → checkea schema → publica → Kafka topic "scraping.validated"
   { fuente_id: 42, datos_validados: {...}, estructura_cambio: false }

4. Parser consume → transforma → publica → Kafka topic "scraping.processed"
   { fuente_id: 42, registros: [{...}, {...}], checksum: "abc" }

5. Loader consume → MERGE SCD2 en SQL Server → actualiza cache

6. API REST lee de SQL Server (con cache Redis para consultas frecuentes)
```

### 5. Schema de la DB (tablas principales)

```sql
-- Fuentes (configuración)
CREATE TABLE Fuentes (
    id INT PRIMARY KEY,
    nombre NVARCHAR(200),
    url_base NVARCHAR(500),
    tipo VARCHAR(20), -- html, json, xml, csv, pdf
    frecuencia_min INT, -- cada cuántos minutos
    config_json NVARCHAR(MAX), -- selectors, headers, etc
    activa BIT DEFAULT 1,
    ultimo_scrape DATETIME2,
    version_schema INT DEFAULT 1
);

-- Datos scrapeados (SCD2)
CREATE TABLE ScrapedData (
    id BIGINT IDENTITY PRIMARY KEY,
    fuente_id INT NOT NULL,
    url_origen NVARCHAR(500),
    datos_json NVARCHAR(MAX), -- datos específicos de la fuente
    checksum VARCHAR(64) NOT NULL,
    fecha_scrapeo DATETIME2 NOT NULL,
    -- Columnas comunes tipadas
    titulo NVARCHAR(500),
    fecha_publicacion DATETIME2,
    -- Metadata SCD2
    valid_from DATETIME2 NOT NULL,
    valid_to DATETIME2, -- NULL = versión actual
    is_current BIT DEFAULT 1,
    version INT DEFAULT 1,
    INDEX IX_fuente_id (fuente_id, is_current),
    INDEX IX_checksum (fuente_id, checksum)
);

-- Alertas
CREATE TABLE Alertas (
    id BIGINT IDENTITY PRIMARY KEY,
    fuente_id INT NOT NULL,
    tipo VARCHAR(50), -- timeout, schema_change, parse_error, http_error
    mensaje NVARCHAR(500),
    fecha DATETIME2 DEFAULT GETUTCDATE(),
    resuelta BIT DEFAULT 0
);

-- Log de cambios de schema
CREATE TABLE SchemaChanges (
    id BIGINT IDENTITY PRIMARY KEY,
    fuente_id INT NOT NULL,
    version_anterior INT,
    version_nueva INT,
    diff_json NVARCHAR(MAX),
    detectado_en DATETIME2 DEFAULT GETUTCDATE()
);
```

### 6. Manejo de errores

| Error | Estrategia |
| :------ | :----------- |
| **Timeout de red** | Retry 3 veces con backoff (2s, 4s, 8s). Si falla, DLQ + alerta |
| **Rate limiting (429)** | Leer header `Retry-After`, esperar ese tiempo, reintentar 1 vez |
| **Cambio estructural** | Detectar por checksum distinto con schema conocido. Alertar, pausar fuente, no procesar hasta revisión manual |
| **Fallo total de fuente** | Circuit breaker: si falla 5 veces seguidas, marcar como inactiva. Alerta al equipo. Reprogramar cuando se reactive |
| **Error en Kafka** | Producer con `acks=all` + `enable_idempotence=True`. Si falla, guardar en archivo local como último recurso |
| **DB caída** | Retry con backoff. Si no recupera en 5 min, pausar workers y alertar |
| **Procesamiento corrupto** | Validación de schema antes de insertar. Si no valida, DLQ + alerta |

### 7. Escalabilidad (500 → 5,000 fuentes)

```text
Escenario actual (500 fuentes):
  - 20 partitions en Kafka
  - 10 workers en el pool
  - ~25 fuentes/worker
  - 1 loader

Escenario futuro (5,000 fuentes):
  - 100 partitions en Kafka
  - 50 workers en el pool
  - ~100 fuentes/worker
  - 3 loaders particionados por rango de fuente_id
  - SQL Server particionado por mes
  - API con caching Redis + CDN para datos estáticos
```

**Cuello de botella identificado:** SQL Server. Con 5,000 fuentes × ~500 registros/día = ~2.5M registros/día. Solución: particionado por mes + índices cubrientes + purga de datos > 90 días a cold storage.

---

### 📊 Rúbrica de autoevaluación

| Nivel | Señales |
| :------ | :-------- |
| 🟢 **Senior** | Clarifica req antes de diseñar. Cada decisión tiene trade-off explícito. Considera fallos, scaling, costos. Estructura clara. |
| 🟡 **Mid** | Diseño funcional pero sin trade-offs explícitos. No considera fallos o scaling. Asume req en vez de clarificar. |
| 🔴 **Junior** | Salta a solución sin entender el problema. Stack elegido sin justificación. No considera errores. |

---

*Complementa la teoría de System Design (12-system-design.md), Event-Driven Architecture (27-event-driven-architecture.md) y Distributed Systems (28-distributed-systems-deep.md).*
