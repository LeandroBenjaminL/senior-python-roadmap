# 🏗️ System Design & Distributed Systems

> No importa cuánto sepas de Python si no podés diseñar un sistema que escalé.
> Esta es LA skill que más pesa en entrevistas Senior.
>
> **Peso en entrevista:** 🔴🔴 Crítico. Toda entrevista Senior tiene AL MENOS una ronda de system design. Es la ronda que más gente elimina.

---

## 📖 Tabla de contenidos

| # | Sección | Qué te llevás |
| --- | --------- | --------------- |
| 1 | CAP Theorem & PACELC | Base de todo sistema distribuido |
| 2 | Consistency Models | Strong, eventual, causal — cuándo cada una |
| 3 | Replication | Leader-follower, multi-leader, quorum |
| 4 | Partitioning / Sharding | Hash, range, directory-based |
| 5 | Consensus Algorithms | Raft, Paxos — conceptual |
| 6 | Patrones de Arquitectura | Event-Driven, CQRS, Saga, Outbox |
| 7 | Patrones de Resiliencia | Circuit Breaker, Bulkhead, Backpressure |
| 8 | Rate Limiting | Token bucket, leaky bucket, sliding window |
| 9 | Caching | Cache-Aside, Write-Through, Write-Behind, CDN |
| 10 | Almacenamiento | Cuándo SQL, NoSQL, Redis, Kafka, S3 |
| 11 | Networking para Senior | DNS, Load Balancing, Reverse Proxy, gRPC |
| 12 | Framework de 7 pasos | Cómo resolver cualquier problema de system design |
| 13 | En la entrevista | Lo que suma puntos |

---

## 1. 🧩 CAP Theorem & PACELC

📖 **In English:** The CAP theorem states a distributed system can only guarantee two of three: Consistency (all nodes see the same data), Availability (every request gets a response), and Partition Tolerance (system works despite network failures).


### CAP Theorem

> **Un sistema distribuido puede garantizar solo 2 de 3: Consistency, Availability, Partition Tolerance.**

```
            Consistency
                ▲
               / \
              /   \
             /     \
            /       \
           /         \
          /           \
         /             \
        /               \
       /                 \
      /                   \
     /                     \
    ▲───────────────────────▶  Availability
     \
      \
       \
        \
         \
          ▶ Partition Tolerance
```

| Combinación | Sistema típico | Trade-off |
| :----------- | :--------------- | :---------- |
| **CP** (Consistency + Partition Tolerance) | Bancos, sistemas financieros, Zookeeper, etcd | Si hay partition, dejo de aceptar writes |
| **AP** (Availability + Partition Tolerance) | DNS, CDN, sistemas de cache, muchas NoSQL | Datos pueden estar desactualizados |
| **CA** (Consistency + Availability) | Sistemas monolíticos, single-node DB | No tolera particiones de red |

### ⚠️ Lo que un Senior SABE

**En la práctica, siempre tenés que elegir entre CP y AP.** Porque las particiones de red SIEMPRE pueden ocurrir. No podés elegir CA porque "no tolerar particiones" significa que si la red se corta, tu sistema muere. Eso no es aceptable en producción.

### PACELC (la versión real)

> **PACELC** extiende CAP: Si hay Partition (P), elegís entre Availability y Consistency (A/C). Si NO hay Partition (Else), elegís entre Latency y Consistency (L/C).

```
    ┌─ Partition? ──→ Sí ──→ ¿A o C?  (Availability vs Consistency)
    │
    └─ Partition? ──→ No ──→ ¿L o C?  (Latency vs Consistency)
```

**Ejemplo:** DynamoDB elige AP en partition, y en operación normal elige L (low latency) sobre C (eventual consistency).

### Pregunta de entrevista

> **"Diseñá un scraper distribuido que procese 10M URLs/día."**

Lo que un Senior dice: "Para el scraper, priorizo **AP** sobre **CP**. Prefiero tener datos del scraper disponibles aunque puedan estar 5 minutos desactualizados, a que el sistema deje de funcionar porque un nodo de DB se cayó. En operación normal, elijo **L** (baja latencia) sobre consistencia fuerte — el dato eventualmente va a ser consistente."

---

## 2. 🔄 Consistency Models

📖 **In English:** Consistency models define how and when data updates become visible. Strong consistency (linearizability) — reads see the latest write. Eventual consistency — reads may see stale data, but converge over time.


### Tipos de consistencia

| Modelo | Qué garantiza | Ejemplo |
| :------- | :------------- | :-------- |
| **Strong Consistency** | Todos los nodos ven el mismo dato al mismo tiempo | SQL Server con SNAPSHOT isolation |
| **Eventual Consistency** | Si no hay writes nuevos, eventualmente todos ven el mismo dato | DNS, DynamoDB default |
| **Causal Consistency** | Las operaciones relacionadas causalmente se ven en orden | Una historia de Instagram (post → comentarios) |
| **Read-Your-Writes** | Después de escribir, tu próxima lectura ve tu write | Forzar consistencia para el usuario que escribió |
| **Monotonic Reads** | Si leés un valor, las lecturas siguientes no ven valores anteriores | Evitar "time travel" |

### Cuándo usar cada una en scraping

```python
class ScrapingConfig:
    """
    Para el scraper distribuido:
    - El scraper que inserta datos: Read-Your-Writes (forzar consistencia para el mismo scraper)
    - El dashboard que muestra datos: Eventual (no pasa nada si ves datos de hace 5 min)
    - El trigger que detecta cambios: Strong (no querés falsos positivos por stale reads)
    """
```

### Pregunta de entrevista

> **"¿Qué modelo de consistencia usarías para un sistema de scraping de precios?"**

Un Senior responde: "Depende del consumidor:

- **El scraper** que inserta necesita read-your-writes para no duplicar datos si hace read después de insert.
- **El dashboard** de usuarios puede ser eventual — no pasa nada si ves un precio de hace 5 minutos.
- **El sistema de alertas** de cambio de precio necesita strong consistency — no querés alertar dos veces por stale read."

---

## 3. 📡 Replication

📖 **In English:** Replication copies data across multiple nodes for fault tolerance and read scaling. Leader-based (one primary, multiple replicas), multi-leader (multiple primaries), leaderless (quorum-based writes like Cassandra).


### 3.1 Single-Leader (Primary-Replica)

```
Clients ──→ Leader (writes) ──→ Replica 1 (reads)
                               ──→ Replica 2 (reads)
                               ──→ Replica 3 (reads)
```

| Ventaja | Desventaja |
|:--------|:-----------|
| Simple, consistencia fuerte | Single point of failure para writes |
| Reads escalan horizontalmente | Si el leader cae, hay downtime hasta elegir nuevo leader |

**SQL Server:** Always On Availability Groups usa este modelo. Tenés un primary (writes) y hasta 8 secondaries (reads).

### 3.2 Multi-Leader

```
Clients ──→ Leader 1 ──→ Leader 2 ←── Clients
           ──→ Leader 3
```

| Ventaja | Desventaja |
|:--------|:-----------|
| Multi-datacenter, baja latencia global | Conflictos de writes (ej: mismo registro editado en 2 DCs) |
| Alta disponibilidad para writes | Resolución de conflictos es compleja (LWW, CRDTs) |

### 3.3 Leaderless (Quorum)

```
Clients ──→ Node A (write)
         ──→ Node B (write)
         ──→ Node C (write)
         → esperar W de N acks
```

**Configuración típica:** N=3, W=2 (write quorum), R=2 (read quorum).

`W + R > N` → strong consistency.
`W + R <= N` → eventual consistency.

### Pregunta de entrevista

> **"¿Cómo replicarías la base de datos de tu scraper para alta disponibilidad?"**

Un Senior dice: "Para el scraper de Worldsys, usaría **single-leader con réplicas de lectura**. Los scrapers escriben al leader, los dashboards leen de réplicas. Si el leader cae, un sistema de failover automático elige una réplica como nuevo leader (similar a Always On AG). No necesito multi-leader porque los scrapers no escriben desde múltiples datacenters (son centralizados)."

---

## 4. 🔪 Partitioning / Sharding

📖 **In English:** Partitioning splits data across nodes for horizontal scaling. Range partitioning (by key range), hash partitioning (by hash of key), and consistent hashing (minimal redistribution on node changes).


### 4.1 Estrategias de sharding

| Estrategia | Cómo funciona | Mejor para |
| :----------- | :------------- | :----------- |
| **Hash-based** | `shard = hash(key) % N` | Distribución uniforme, pero agregar shards requiere re-hash |
| **Range-based** | Shard 1: A-F, Shard 2: G-M, Shard 3: N-Z | Queries por rango son eficientes, pero puede haber hot spots |
| **Directory-based** | Tabla lookup: key → shard | Flexible, pero single point of failure |

### 4.2 Consistent Hashing

> **El problema:** con hash-based (`key % N`), si agregás o sacás un nodo, CASI TODAS las keys se reubican.

**Solución:** Consistent Hashing. Cada nodo tiene un rango en un anillo. Cuando agregás un nodo, solo las keys de sus vecinos inmediatos se reubican.

```
         N1
    ┌────────┐
    │        │
 N5 │        │ N2
    │  Keys  │
    │        │
    └────────┘
         N3
    (anillo de hashes)
```

**Usado en:** DynamoDB, Cassandra, Discord, y sistemas de cache distribuido.

### 4.3 Sharding en scraping

```python
# Ejemplo conceptual: sharding por fuente
# Shard 1: scrapers.gov.ar, scrapers.boletin.com
# Shard 2: scrapers.mercadolibre.com, scrapers.camara.com
# Shard 3: scrapers.bolsar.com, scrapers.indec.gov

def get_shard(url: str) -> int:
    """Determinar shard según la fuente."""
    source = extract_domain(url)
    # Usar consistent hashing para minimizar rebalance
    return consistent_hash(source, NUM_SHARDS)
```

### Pregunta de entrevista

> **"¿Cómo shardearías 10M URLs/día entre múltiples scrapers?"**

Respuesta Senior: "Usaría **consistent hashing** por dominio. Cada scraper es dueño de un conjunto de dominios. Si agrego un scraper, solo los dominios de sus vecinos se reasignan. El coordinator mantiene el anillo y asigna URLs al scraper correspondiente. Ventaja: agregar capacidad no requiere reprocesar todo."

---

## 5. 🤝 Consensus Algorithms

📖 **In English:** Consensus algorithms ensure distributed nodes agree on a value despite failures. Paxos (theoretical foundation), Raft (practical, used in etcd/Consul), and Zab (used in ZooKeeper).


### 5.1 Raft (visual)

Raft divide el problema en 3 subproblemas:

1. **Leader Election** — los nodos votan por un líder
2. **Log Replication** — el líder replica logs a los followers
3. **Safety** — si un nodo tiene un log commitado, todos los futuros líderes lo tienen

```
Término 1       Término 2       Término 3
┌─────┐        ┌─────┐        ┌─────┐
│ L.* │ ──→    │ F  │        │ F  │   * L = Leader
├─────┤        ├─────┤        ├─────┤     F = Follower
│ F  │        │ F  │        │ F  │     C = Candidate
├─────┤        ├─────┤        ├─────┤
│ F  │        │ C* │ ──→    │ L* │
└─────┘        └─────┘        └─────┘
```

**Usado en:** etcd (K8s), Consul, ZooKeeper.

### 5.2 Paxos (conceptual)

Paxos es el abuelo de Raft. Más difícil de entender, pero el mismo concepto: **llegar a un acuerdo entre nodos aunque algunos fallen**.

### ¿Qué necesitás saber para la entrevista?

- Raft es el que importa hoy. Entendé el concepto de leader election y log replication.
- No necesitás implementarlo. Pero sí saber que **etcd (que usa K8s) corre Raft**.
- **ZooKeeper** (usado por Kafka) también es un sistema de consenso.

---

## 6. 🏛️ Patrones de Arquitectura

📖 **In English:** Architecture patterns: microservices (independent services), event-driven (async communication via events), CQRS (separate read/write models), and saga (distributed transaction coordination).


### 6.1 Event-Driven Architecture

```
Scraper → Kafka Topic "raw-scrapes" → Consumer Group (parse)
                                      → Consumer Group (validate)
                                      → Consumer Group (insert DB)
```

| Ventaja | Desventaja |
| :-------- | :----------- |
| Desacoplamiento total entre productores y consumidores | Complejidad operativa (Kafka, offsets) |
| Escalabilidad independiente | Debugging más difícil (follow the event) |
| Múltiples consumidores del mismo evento | Latencia adicional (evento → cola → consumer) |

**En scraping:** El scraper produce eventos crudos (raw HTML). Múltiples consumidores procesan:

- Parser (extrae datos)
- Validator (valida estructura)
- Archiver (guarda raw HTML en S3)
- Monitor (métricas de éxito/fallo)

### 6.2 CQRS (Command Query Responsibility Segregation)

> **Separar writes de reads en modelos diferentes.**

```
Write Path:                 Read Path:
┌──────────┐               ┌──────────┐
│ Scraper  │ ──→ DB Write  │ Dashboard│ ←── DB Read
│ (Command)│               │ (Query)  │
└──────────┘               └──────────┘
```

**En scraping:**

- **Command:** scraper escribe datos crudos (rápido, insert-only)
- **Query:** dashboard lee datos procesados (joins, agregaciones, lentos)
- La DB de writes puede estar optimizada para inserts (sin índices pesados)
- La DB de reads puede tener índices, vistas materializadas, datos desnormalizados

### 6.3 Saga Pattern

> **Transacciones distribuidas sin 2PC.** Cada paso tiene un compensating action si falla.

```
Saga exitosa:             Saga con fallo:
Step 1: Scrapear URL      Step 1: Scrapear URL ✅
Step 2: Parsear HTML      Step 2: Parsear HTML ✅
Step 3: Validar datos     Step 3: Validar datos ❌
Step 4: Insertar DB       Step 4: → Compensate Step 2 (descartar parse)
                           Step 5: → Compensate Step 1 (marcar URL como fallida)
```

**Coreografía** (cada servicio sabe qué hacer):

```
Scraper → evento "url_scraped"
Parser → escucha "url_scraped", parsea, emite "data_parsed"
Validator → escucha "data_parsed", valida, emite "data_validated"
Inserter → escucha "data_validated", inserta, emite "data_inserted"
```

**Orquestación** (un coordinator maneja el flujo):

```
Orchestrator → Scraper → Parser → Validator → Inserter
Orchestrator → si falla Validator → compensa Parser → compensa Scraper
```

### 6.4 Outbox Pattern

> **Problema:** escribís en DB y después publicás un evento. ¿Qué pasa si la DB se actualiza pero el evento no se publica (o viceversa)?

**Solución Outbox:**

```
1. El service escribe en DB + outbox table en la MISMA transacción
2. Un proceso aparte (poller o CDC) lee la outbox table
3. Publica los eventos a Kafka/RabbitMQ
4. Marca el outbox record como "published"
```

```sql
BEGIN TRANSACTION;
    -- 1. Insertar datos
    INSERT INTO productos (id, nombre, precio) VALUES (?, ?, ?);

    -- 2. Insertar en outbox (misma transacción)
    INSERT INTO outbox (event_type, payload, created_at)
    VALUES ('producto_creado', '{"id": "P001", ...}', GETDATE());
COMMIT;

-- Background worker:
SELECT * FROM outbox WHERE published = 0;
-- Publicar a Kafka...
UPDATE outbox SET published = 1 WHERE id = ?;
```

---

## 7. 🛡️ Patrones de Resiliencia

📖 **In English:** Resilience patterns: circuit breaker (fail fast when dependency is down), bulkhead (isolate failures by resource pool), retry with backoff (transient failures), and timeout (bounded waiting).


### 7.1 Circuit Breaker

```
Estado normal:                    Estado abierto (fallando):
┌──────────┐     ┌──────────┐    ┌──────────┐     ┌──────────┐
│ Client   │ ──→ │ Service  │    │ Client   │ ─✗─→ │ Service  │
│          │ ←── │          │    │          │ ←── │ FALLBACK │
└──────────┘     └──────────┘    └──────────┘     └──────────┘
```

| Estado | Qué hace | Transición |
| :------- | :--------- | :----------- |
| **Closed** | Requests pasan normalmente | → Open si falla N veces |
| **Open** | Requests fallan rápido (sin llamar al service) | → Half-Open después de timeout |
| **Half-Open** | Un request de prueba pasa | → Closed si funciona, → Open si falla |

### 7.2 Bulkhead

> **Aislar componentes para que un fallo no se propague.**

```python
# Sin bulkhead: un scraper lento bloquea todos
async def scrape_all(urls):
    async with asyncio.Semaphore(10):  # Un semáforo global
        results = await asyncio.gather(*[scrape(url) for url in urls])

# Con bulkhead: cada fuente tiene su propio semáforo
class ScraperPool:
    def __init__(self):
        self.pools = defaultdict(lambda: asyncio.Semaphore(5))
        # Cada fuente: máx 5 conexiones concurrentes

    async def scrape(self, url):
        source = extract_domain(url)
        async with self.pools[source]:
            return await http_get(url)
```

### 7.3 Backpressure

> **Cuando el productor es más rápido que el consumidor, hay 3 opciones:**

1. **Buffer** — Queue o cola (Kafka, RabbitMQ). El productor sigue, el consumidor procesa a su ritmo.
2. **Drop** — Descartar requests si la cola está llena (usar bounded queue).
3. **Backpressure** — El consumidor le dice al productor "pará, que no doy abasto".

```python
# Backpressure con asyncio:
# El scraper no envía más requests hasta que el writer termine de procesar
class RateLimitedWriter:
    def __init__(self, max_queue=100):
        self.queue = asyncio.Queue(maxsize=max_queue)

    async def write(self, data):
        await self.queue.put(data)  # Si la cola está llena, esto BLOQUEA al scraper
        # Esto es backpressure: el scraper no puede producir más hasta que
        # el writer consuma

    async def consumer(self):
        while True:
            data = await self.queue.get()
            await db_insert(data)
```

---

## 8. ⏱️ Rate Limiting

📖 **In English:** Rate limiting controls request frequency. Algorithms: Token Bucket (bursty traffic), Leaky Bucket (smooth output), Fixed Window (simple, boundary issues), Sliding Window (precise, Redis-based).


### Algoritmos

| Algoritmo | Cómo funciona | Mejor para |
| :---------- | :------------- | :----------- |
| **Token Bucket** | Se agregan tokens a tasa constante. Cada request consume un token. Si no hay tokens, se rechaza. | Picos de tráfico (pueden acumular tokens) |
| **Leaky Bucket** | La cola se vacía a tasa constante. Si la cola se llena, se rechazan requests. | Tráfico suave y constante |
| **Sliding Window Log** | Se mantiene un log de timestamps de los últimos N segundos. | Preciso, pero costoso en memoria |
| **Sliding Window Counter** | Aproximación del sliding window con contadores por sub-ventana. | Buen balance precisión/memoria |

### Implementación con Redis

```python
import time
import redis

class SlidingWindowRateLimiter:
    def __init__(self, redis_client, max_requests=100, window_seconds=60):
        self.redis = redis_client
        self.max = max_requests
        self.window = window_seconds

    def allow(self, key: str) -> bool:
        now = time.time()
        window_start = now - self.window

        # Pipeline Redis para atomicidad
        with self.redis.pipeline() as pipe:
            pipe.zadd(f"ratelimit:{key}", {now: now})
            pipe.zremrangebyscore(f"ratelimit:{key}", 0, window_start)
            pipe.zcard(f"ratelimit:{key}")
            pipe.expire(f"ratelimit:{key}", self.window)
            _, _, count, _ = pipe.execute()

        return count <= self.max
```

### Pregunta de entrevista

> **"Diseñá un rate limiter para una API de scraping que acepte 100 req/min por usuario."**

Respuesta Senior: "Usaría **Sliding Window Counter con Redis**. Es preciso (evita burst en el borde de la ventana), eficiente en memoria (solo 2 contadores por ventana), y rápido (2 operaciones Redis por request). Para distribuir, usaría Redis Cluster. Alternativa: Token Bucket si quiero permitir bursts cortos."

---

## 9. 💾 Caching

📖 **In English:** Caching stores frequently accessed data in fast storage. Strategies: cache-aside (application manages cache), write-through (write to cache and DB), write-behind (async write to DB). Eviction: LRU, TTL-based.


### 9.1 Estrategias de caché

| Estrategia | Descripción | Cuándo usarla |
| :----------- | :------------ | :-------------- |
| **Cache-Aside** | App checkea caché primero. Si miss, lee de DB, escribe en caché. | Lecturas frecuentes, writes ocasionales |
| **Read-Through** | Similar a cache-aside, pero la caché maneja la DB automáticamente. | Cuando querés que la caché sea la interfaz única |
| **Write-Through** | App escribe en caché → caché escribe en DB. Siempre consistente. | Cuando NO querés datos stale (pero write es más lento) |
| **Write-Behind** | App escribe en caché, caché escribe en DB asíncronamente. | Writes rápidos, riesgo de pérdida de datos si falla caché |
| **Write-Around** | Escribe directo a DB, solo cachea en reads. | Cuando los writes son poco frecuentes |

### 9.2 Cache Invalidation

> **Los 2 harder problems in computer science: naming things, cache invalidation, and off-by-one errors.**

| Estrategia | Cómo funciona |
| :----------- | :------------- |
| **TTL** | El dato expira después de N segundos. Simple, pero datos pueden estar stale. |
| **Write Invalidation** | Cuando se escribe en DB, se invalida la clave en caché. |
| **Write Update** | Cuando se escribe en DB, se actualiza la caché. Más costoso. |

### 9.3 Cache en scraping

```python
# Caché de resultados de scraping para evitar rescrapear URLs recientes
class ScrapeCache:
    def __init__(self, redis_client, ttl_seconds=300):
        self.redis = redis_client
        self.ttl = ttl_seconds

    async def get_or_scrape(self, url: str, scraper) -> dict:
        cached = await self.redis.get(f"scrape:{url}")
        if cached:
            return json.loads(cached)

        result = await scraper.scrape(url)
        await self.redis.setex(f"scrape:{url}", self.ttl, json.dumps(result))
        return result
```

### 9.4 Cache Stampede (Thundering Herd)

> **Problema:** una clave expira, N requests simultáneas intentan regenerarla, saturando la DB.

**Soluciones:**

1. **Mutex / Lock:** solo 1 request regenera, las otras esperan.
2. **Early Recompute:** regenerar antes de que expire (ej: a 80% de TTL).
3. **Stale-While-Revalidate:** servir dato stale mientras se regenera en background.

```python
async def get_cached_or_refresh(url: str):
    """Stale-while-revalidate: servir stale, refrescar en background."""
    data = await redis.get(f"scrape:{url}")
    if data:
        ttl = await redis.ttl(f"scrape:{url}")
        if ttl < 60:  # menos de 60s de vida → refrescar en background
            asyncio.create_task(refresh_cache(url))
        return json.loads(data)
    # Cache miss completo
    return await refresh_cache(url)
```

---

## 10. 🗄️ Almacenamiento: Cuándo usar qué

📖 **In English:** Choose storage based on data structure: relational (SQL, ACID), document (MongoDB, JSON-like), key-value (Redis, simple lookups), columnar (Parquet, analytics), graph (Neo4j, relationships).


### Tabla comparativa

| Sistema | Caso de uso | Consistencia | Escalabilidad | Lo que un Senior sabe |
| :-------- | :------------ | :------------- | :-------------- | :---------------------- |
| **SQL Server / PostgreSQL** | Datos relacionales, ACID, joins | Strong | Vertical + read replicas | Isolation levels, MVCC, query tuning, indexing |
| **Redis** | Caché, sesiones, rate limiting, colas simples | Eventual | Horizontal (Cluster) | Persistence RDB vs AOF, eviction policies |
| **Kafka** | Streaming, eventos, colas de alta throughput | Configurable | Horizontal (partitions) | Producer acks, consumer groups, offset management |
| **RabbitMQ** | Colas tradicionales, routing complejo | At-most-once, at-least-once | Horizontal (clusters) | Exchanges (direct, topic, fanout), dead letter queues |
| **MongoDB** | Documentos, datos semiestructurados | Eventual (configurable) | Horizontal (sharding) | Cuándo NO usarlo: relaciones, joins complejos, ACID |
| **S3 / MinIO** | Archivos grandes, raw HTML, backups | Strong (read-after-write) | Ilimitada | Lifecycle policies, presigned URLs, storage classes |
| **Elasticsearch** | Búsqueda full-text, logs, analytics | Eventual | Horizontal | Index mapping, sharding strategy, aggregations |

### Criterio de decisión para Senior

```python
def choose_storage(requirements: dict) -> str:
    """
    Framework mental para elegir storage:
    - ¿Necesitás ACID? → SQL
    - ¿Solo clave-valor? → Redis o DynamoDB
    - ¿Streaming de eventos? → Kafka
    - ¿Archivos grandes / binarios? → S3
    - ¿Búsqueda full-text? → Elasticsearch
    """
    if requirements.get("acid_transactions"):
        return "PostgreSQL o SQL Server"
    if requirements.get("event_stream"):
        return "Kafka"
    if requirements.get("key_value"):
        return "Redis"
    if requirements.get("full_text_search"):
        return "Elasticsearch"
    if requirements.get("large_files"):
        return "S3 / MinIO"
    return "PostgreSQL (default)"
```

---

## 11. 🌐 Networking para Senior

📖 **In English:** Networking fundamentals for system design: DNS resolution, TCP handshake, HTTP/1.1 vs HTTP/2 vs HTTP/3, TLS termination, load balancing algorithms (round-robin, least connections, IP hash).


### 11.1 DNS Resolution

```
Browser → Resolver → Root Server → TLD Server → Authoritative NS → IP
         (cache)      (.)          (.com)        (example.com)
```

**TTL (Time To Live):** Cuánto tiempo se cachea un registro DNS. TTL bajo = cambios rápidos pero más queries. TTL alto = menos carga pero cambios lentos.

### 11.2 Load Balancing

| Capa | Cómo funciona | Ejemplo |
| :----- | :------------- | :-------- |
| **L4 (Transport)** | Balancea por IP + puerto, no ve contenido | AWS NLB, HAProxy en TCP mode |
| **L7 (Application)** | Balancea por contenido (headers, cookies, path) | AWS ALB, Nginx, Envoy |

**Algoritmos:** Round-robin, Least connections, IP hash (sticky sessions), Weighted.

### 11.3 Reverse Proxy vs API Gateway

| Herramienta | Funcionalidad |
| :------------ | :-------------- |
| **Nginx / Caddy** | Reverse proxy, TLS termination, rate limiting, serve static files |
| **Envoy** | L7 proxy, service mesh, observabilidad avanzada |
| **Kong / Traefik** | API Gateway: routing, auth, rate limiting, logging |

### 11.4 gRPC vs REST vs GraphQL

| Aspecto | REST | gRPC | GraphQL |
| :-------- | :----- | :----- | :-------- |
| **Formato** | JSON | Protocol Buffers (binario) | JSON |
| **Streaming** | No nativo | Sí (bidireccional) | Sí (subscriptions) |
| **Performance** | Bueno | Excelente (2-10x más rápido) | Bueno |
| **Tooling** | Excelente (todo lo soporta) | Bueno pero menos ecosistema | Bueno |
| **Cuándo usarlo** | APIs públicas, browser | Microservicios internos, alta perf | Dashboards, datos flexibles |

---

## 12. 📝 Framework de 7 pasos

📖 **In English:** The 7-step system design framework: 1) Requirements, 2) Scale estimation, 3) Data model, 4) API design, 5) High-level architecture, 6) Deep dive on bottlenecks, 7) Trade-offs and alternatives.


> **Para resolver cualquier problema de system design en una entrevista.**

### Paso 1: Entender requerimientos (2-3 min)

**No empieces a diseñar sin entender el problema.**

Preguntá:

- **Funcionales:** ¿Qué hace el sistema? ¿Quiénes son los usuarios? ¿Cuáles son las features core?
- **No funcionales:** ¿Cuántos usuarios? ¿Latencia esperada? ¿Disponibilidad? ¿Durabilidad?

```
"Antes de diseñar, quiero entender:
1. ¿Este scraper procesa 1K URLs/día o 10M URLs/día?
2. ¿Los datos se necesitan en tiempo real o pueden tener latencia de horas?
3. ¿Cuál es el SLA de disponibilidad: 99.9% o 99.99%?"
```

### Paso 2: Estimar escala (2-3 min)

| Cálculo | Fórmula |
| :-------- | :-------- |
| **QPS (Queries Per Second)** | `QPS = total_daily / 86400` |
| **Storage** | `data_per_item * total_items * retention_days` |
| **Bandwidth** | `data_per_request * QPS` |
| **Cache** | `80% de reads son de 20% de datos (Pareto)` |

```
"Para 10M URLs/día:
- QPS = 10M / 86400 ≈ 115 URLs/s (pico: 2x = 230)
- Por URL: 500KB de HTML crudo → 500KB * 10M = 5TB/día = 1.8PB/año
- Después de comprimir (gzip 5:1) → ~360TB/año
- Metadata en DB: ~200 bytes por URL * 10M = 2GB/día
- Bandwidth: 500KB * 115/s = ~57MB/s"
```

### Paso 3: Diseñar Data Model (3-4 min)

```python
# Data model conceptual para scraper
class ScrapeJob:
    url: str
    source: str
    priority: int
    status: PENDING | RUNNING | COMPLETED | FAILED
    created_at: datetime
    retry_count: int

class ScrapeResult:
    job_id: str
    raw_html: bytes         # → S3 / MinIO
    parsed_data: dict       # → SQL
    http_status: int
    extracted_at: datetime
    error: str | None
```

### Paso 4: Diseñar API (2-3 min)

```
POST   /api/v1/scrape          # Disparar scraping de URLs
GET    /api/v1/jobs/{id}       # Status del job
GET    /api/v1/results?source=X # Resultados por fuente
POST   /api/v1/schedule        # Programar scraping recurrente
```

### Paso 5: High-Level Architecture (5-7 min)

```
                  ┌─────────────┐
                  │   Clients   │
                  └──────┬──────┘
                         │
                    ┌────▼────┐
                    │  API GW  │
                    │  (Nginx) │
                    └────┬────┘
                         │
              ┌──────────┼──────────┐
              │          │          │
         ┌────▼───┐ ┌───▼────┐ ┌───▼────┐
         │Scraper │ │Scraper │ │Scraper │
         │Worker 1│ │Worker 2│ │Worker N│
         └───┬────┘ └───┬────┘ └───┬────┘
             │          │          │
             └──────────┼──────────┘
                        │
                   ┌────▼────┐
                   │  Kafka  │
                   └────┬────┘
                        │
              ┌─────────┼─────────┐
              │         │         │
         ┌────▼───┐ ┌───▼────┐ ┌──▼──────┐
         │ Parser  │ │ S3     │ │Monitor  │
         │ Workers │ │(Raw    │ │(Metrics)│
         │         │ │ HTML)  │ │         │
         └────┬────┘ └────────┘ └─────────┘
              │
         ┌────▼────┐
         │   SQL   │
         │  Server │
         └─────────┘
```

### Paso 6: Deep Dive (5-10 min)

**Elegí 1-2 componentes críticos y profundizá:**

```python
# Ejemplo: cómo maneja el coordinator la distribución de URLs
class ScrapeCoordinator:
    """
    1. El coordinator recibe 10M URLs
    2. Las shardea por dominio (consistent hashing)
    3. Las encola en particiones de Kafka por shard
    4. Cada worker consume su partición
    5. Si un worker falla, su partición se re-asigna a otro worker
    """
```

### Paso 7: Trade-offs (2-3 min)

**Siempre cerrá con trade-offs. Es lo que más valora un entrevistador Senior.**

```
"Para este diseño, los trade-offs principales son:

✅ Ventajas:
- Escalabilidad horizontal (agregar workers = más throughput)
- Tolerancia a fallos (Kafka retiene mensajes si un worker muere)
- Desacoplamiento (scraper y parser evolucionan independientemente)

❌ Desventajas:
- Complejidad operativa (Kafka, 3+ servicios)
- Latencia adicional por la cola (no es tiempo real)
- Costo de infraestructura (Kafka cluster, múltiples workers)

Alternativa considerada: usar asyncio.gather con semáforo.
Descartado porque: sin persistencia, si el proceso muere, perdemos URLs.
Para 10M URLs/día, necesitamos persistencia y KAFKA es la opción correcta."
```

```mermaid
graph TD
USER[Usuario] -->|HTTP| LB[Load Balancer
Nginx / ALB]
LB --> API[API Gateway
FastAPI]

subgraph Workers
API -->|scrape request| Q[(Kafka
/ Redis Queue)]
Q --> W1[Worker 1]
Q --> W2[Worker 2]
Q --> W3[Worker N]
end

W1 --> CACHE[(Redis
Cache)]
W2 --> CACHE
W3 --> CACHE

W1 --> DB[(SQL Server
Primary)]
W2 --> DB
W3 --> DB

DB --> REPLICA[(SQL Server
Read Replica)]
API -->|reads| REPLICA

subgraph Monitoring
PROM[Prometheus] --> GRA[Grafana]
W1 -->|/metrics| PROM
end

style API fill:#4A90D9,color:#fff
style Q fill:#E8A838,color:#fff
style W1 fill:#5BA0E9,color:#fff
style DB fill:#7B68EE,color:#fff
style CACHE fill:#E85A5A,color:#fff
```

---

## 13. 🎯 En la entrevista

### Lo que suma puntos

| ✅ Hacé esto | ❌ No hagas esto |
| :------------ | :----------------- |
| Preguntá antes de diseñar | Arrancar a dibujar sin entender el problema |
| Estimá escala (aunque sea rough) | Decir "no sé, vos decime" |
| Mencioná trade-offs explícitamente | Diseñar la solución "perfecta" sin mencionar desventajas |
| Hablá en voz alta tu razonamiento | Quedarte en silencio mientras pensás |
| Considerá failure modes | Asumir que todo funciona siempre |
| Simplificá cuando puedas | Agregar complejidad innecesaria |

### Banco de preguntas para practicar

1. Diseñá un **web crawler / scraper distribuido** ← TU TARGET
2. Diseñá un **URL shortener** (bit.ly)
3. Diseñá un **rate limiter**
4. Diseñá un **sistema de notificaciones**
5. Diseñá un **chat en tiempo real**
6. Diseñá un **sistema de logging distribuido** (similar a Loki)
7. Diseñá un **data pipeline** (similar a Argo + Kafka + DB)
8. Diseñá un **sistema de detección de fraudes**
9. Diseñá **Twitter / X** (el clásico)
10. Diseñá un **sistema de cache distribuido**

---

*Teoría complementaria al plan Senior. No reemplaza la práctica — cada concepto necesita un ejercicio.*

---

## 📖 Technical English — Key Vocabulary

| English | Spanish | Context |
|---------|---------|---------|
| scalability | escalabilidad | horizontal / vertical scaling |
| availability | disponibilidad | high availability design |
| consistency | consistencia | data consistency model |
| sharding | fragmentación | database sharding / partitioning |
| replication | replicación | data replication across nodes |
| caching | almacenamiento en caché | Redis / Memcached caching |
| load balancer | balanceador de carga | load balancing traffic |
| throughput | rendimiento | requests per second throughput |
