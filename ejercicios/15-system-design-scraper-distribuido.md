# 🏗️ Ejercicio 15 — Diseñar un Scraper Distribuido (System Design)

> **Nivel 2-3 | Semanas 13-16**
> **Temas:** System Design, CAP Theorem, Sharding, Kafka, Caching, Rate Limiting
> **Teoría relacionada:** `teoria/12-system-design.md`

---

## 🎯 Objetivo


📖 **In English:** Design a distributed web scraping system for 10M URLs/day. Apply the 7-step system design framework.

Diseñar un **scraper web distribuido** que procese 10M URLs/día, con alta disponibilidad, tolerancia a fallos, y capacidad de escalar horizontalmente. Vas a aplicar el framework de 7 pasos de system design.

## 📝 Consigna

### Parte 1: Framework de 7 pasos (45 min — simulá entrevista)

Resolvé este problema como si estuvieras en una entrevista Senior. Grabate o escribí tu respuesta.

**Problema:** Diseñá un sistema de scraping distribuido que reciba URLs, las scrapee, extraiga datos estructurados, y los almacene. Procesa 10M URLs/día de 500 fuentes diferentes.

**Pasá por cada etapa:**

```
Paso 1 — Requerimientos (2 min)
Paso 2 — Estimar escala (2 min)
Paso 3 — Data Model (3 min)
Paso 4 — API Design (2 min)
Paso 5 — High-Level Architecture (5 min)
Paso 6 — Deep Dive (7 min)
Paso 7 — Trade-offs (2 min)
```

### Parte 2: Preguntas de profundización

Respondé por escrito:

1. **CAP Theorem aplicado:** ¿Elegís CP o AP? ¿Por qué? ¿Qué modelo de consistencia usás para los resultados del scraper?
2. **Sharding:** ¿Cómo shardeás las URLs entre los workers? ¿Hash-based, range-based, o consistent hashing? ¿Por qué?
3. **Idempotency:** ¿Cómo garantizás que una URL no se procese dos veces? ¿Qué pasa si un worker muere después de scrapear pero antes de guardar?
4. **Caching:** ¿Qué cachearías? ¿Con qué TTL? ¿Cómo evitás cache stampede?
5. **Rate Limiting:** ¿Cómo rate-limit eas las requests a cada fuente? ¿Qué algoritmo usás?
6. **Backpressure:** ¿Qué pasa si los scrapers producen más rápido de lo que los parsers consumen?
7. **Failure Modes:** ¿Qué pasa si Kafka se cae? ¿Si SQL Server se cae? ¿Si un worker muere?

### Parte 3: Diagrama (ASCII o dibujo)

Dibujá la arquitectura completa con todos los componentes, flujos de datos, y cómo se comunican.

```mermaid
graph TD
subgraph Input
URLS[SQS / Kafka
Cola de URLs] --> DISPATCH[Dispatch Service
Consistent Hashing]
end

DISPATCH --> W1[Scraper Worker 1]
DISPATCH --> W2[Scraper Worker 2]
DISPATCH --> WN[Scraper Worker N]

subgraph Scraping
W1 -->|HTML| RAW[(Raw HTML
S3 / Blob Storage)]
W2 --> RAW
WN --> RAW
end

RAW --> PARSE[Parse Service
asyncio]

PARSE --> VALIDATE[Validate
Estructura + Datos]
VALIDATE -->|OK| STORE[(SQL Server
Datos extraídos)]
VALIDATE -->|FAIL| DLQ[(Dead Letter Queue
Revisión manual)]

subgraph Monitoring
PROM[Prometheus] --> GRA[Grafana]
W1 -->|/metrics| PROM
end

style URLS fill:#E8A838,color:#fff
style DISPATCH fill:#4A90D9,color:#fff
style W1 fill:#5BA0E9,color:#fff
style RAW fill:#7B68EE,color:#fff
style STORE fill:#50B86C,color:#fff
style DLQ fill:#E85A5A,color:#fff
```

## ✅ Criterios de aceptación

- [ ] Pasaste por los 7 pasos del framework
- [ ] Estimaste escala (QPS, storage, bandwidth)
- [ ] Decidiste CAP (CP o AP) con justificación
- [ ] Definiste estrategia de sharding
- [ ] Consideraste idempotency y failure modes
- [ ] Mencionaste al menos 3 trade-offs explícitos
- [ ] Dibujaste el diagrama de arquitectura
- [ ] Respondiste las 7 preguntas de profundización

## 💡 Ayuda

**Para estimar escala:**

- 10M URLs/día → ~115 QPS promedio (~230 en pico)
- 500KB por URL de HTML crudo → 5TB/día → comprimido ~1TB/día
- Metadata en DB: ~200 bytes por URL → 2GB/día

**Framework de 7 pasos detallado en:** `teoria/12-system-design.md` sección 12.

---

> 💬 **Narrate in English:** Describe each step aloud while coding.
> *"First I set up the configuration, then I process the data..."*

