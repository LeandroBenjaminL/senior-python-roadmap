# 🔄 Event-Driven Architecture — Kafka, RabbitMQ, Event Sourcing, CQRS

> Esta es UNA de las preguntas más pesadas en system design para Senior. "Diseñá un data pipeline", "Diseñá un scraper distribuido", "Diseñá un sistema de notificaciones". Todas terminan en event-driven architecture. Si no sabés Kafka en profundidad, se nota.
>
> **Peso en entrevista:** 🔴🔴 Crítico. Toda arquitectura de datos escalable es event-driven. Es el gap #1 que veo en el repo actual.

---

## 📖 Tabla de contenidos

| # | Sección |
| --- | --------- |
| 1 | ¿Qué es Event-Driven Architecture? |
| 2 | Message Brokers: Kafka vs RabbitMQ vs Redis |
| 3 | Kafka en profundidad |
| 4 | RabbitMQ — Cuándo y cómo |
| 5 | Event Sourcing |
| 6 | CQRS — Command Query Responsibility Segregation |
| 7 | Exactly-Once Semantics |
| 8 | Partitioning Estrategias |
| 9 | Dead Letter Queues |
| 10 | Observabilidad en EDA |
| 11 | En la entrevista |

---

## 1. 🧩 ¿Qué es Event-Driven Architecture?

📖 **In English:** Event-Driven Architecture is a software architecture pattern where components communicate by producing and consuming events, rather than by direct synchronous calls.

### 1.1 La idea central

```text
Síncrono (request-response):           Asíncrono (event-driven):

Cliente ──request──▶ Servicio A        Fuente ──evento──▶ Broker ──▶ Consumidor 1
                     └──▶ Servicio B                              └──▶ Consumidor 2
                         └──▶ DB                                     └──▶ Archivo
```

En vez de que un servicio llame a otro directamente, **producen eventos** que otros servicios consumen.

### 1.2 Cuándo usarla

| ✅ Usá EDA | ❌ NO uses EDA |
| :----------- | :--------------- |
| Múltiples consumidores necesitan el mismo dato | Un solo consumidor, operación simple |
| Necesitás desacoplar productores de consumidores | Latencia extremadamente baja (microsegundos) |
| Los consumidores pueden fallar sin afectar al producer | Operaciones que requieren respuesta inmediata |
| Necesitás reprocesar datos históricos | Sistema pequeño (< 3 servicios) |
| Escalás productores y consumidores independientemente | Equipo chico sin experiencia operativa |

### 1.3 El trade-off fundamental

```text
Síncrono (REST/gRPC):
  ✅ Simple de entender y debuggear
  ✅ Transacciones ACID posibles
  ✅ Latencia baja (una llamada de red)
  ❌ Acoplamiento (si B falla, A falla)
  ❌ Escalabilidad limitada (A espera a B)
  ❌ Difícil de agregar nuevos consumidores

Event-Driven:
  ✅ Desacoplamiento total
  ✅ Escalabilidad independiente
  ✅ Nuevos consumidores se agregan sin tocar productores
  ✅ Reprocesamiento histórico
  ❌ Complejidad operativa (brokers, retry, DLQ)
  ❌ Consistencia eventual (no ACID)
  ❌ Debugging distribuido más difícil
```

---

## 2. 📊 Message Brokers: Kafka vs RabbitMQ vs Redis

📖 **In English:** The choice of message broker is the most consequential decision in EDA. Kafka for throughput and replay, RabbitMQ for routing, Redis for simplicity.

### 2.1 Comparativa

| Aspecto | Kafka | RabbitMQ | Redis Streams |
| :-------- | :------ | :--------- | :-------------- |
| **Modelo** | Log distribuido | Cola + Exchange | Stream |
| **Persistencia** | Disco (retención configurable) | Disco (ACK-based) | Disco/memoria |
| **Throughput** | Millones msg/s | Miles msg/s | Cientos miles/s |
| **Retención** | Configurable (días/meses) | Hasta ACK del consumidor | Configurable |
| **Reprocesar** | ✅ Repetir offset | ❌ No (se pierde después de ACK) | 🟡 Parcial |
| **Routing** | Topics + partitions | Exchanges (direct, topic, fanout) | Consume grupos |
| **Orden** | ✅ Por partition | ❌ No garantizado | ✅ Por stream |
| **Complejidad** | Alta | Media | Baja |
| **Cuándo** | Data pipelines, eventos históricos, alta throughput | Routing complejo, workers, colas de tareas | Caché + cola simple |

### 2.2 Regla práctica

```text
¿Necesitás reprocesar eventos viejos?  → Kafka
¿Necesitás routing complejo?          → RabbitMQ
¿Necesitás caché + cola simple?       → Redis
¿No sabés cuál elegir?               → Kafka (el default para data)
```

### 2.3 En el contexto de scraping

```python
# Scraper produce eventos a Kafka
def scrape_and_publish(fuente_id: int):
    datos = scrape(fuente_id)
    
    # Publicar evento a Kafka
    producer.send(
        topic='scraping.resultados',
        key=str(fuente_id),  # mismo key = misma partition = orden garantizado por fuente
        value={
            'fuente_id': fuente_id,
            'datos': datos,
            'timestamp': datetime.now().isoformat(),
            'checksum': hashlib.md5(json.dumps(datos).encode()).hexdigest()
        }
    )

# Múltiples consumidores:
# - Consumer 1: insertar en SQL Server
# - Consumer 2: actualizar cache Redis
# - Consumer 3: detectar cambios estructurales
# - Consumer 4: archivar en S3
```

---

## 3. 📡 Kafka en profundidad

📖 **In English:** Kafka is a distributed commit log. Not a queue. Understanding the log model is essential to using Kafka correctly.

### 3.1 El modelo mental correcto

Kafka **NO es una cola de mensajes**. Es un **log distribuido**.

```text
Queue (RabbitMQ):                          Log (Kafka):
┌────┐ ┌────┐ ┌────┐                      ┌─────────────────────────┐
│ M1 │ │ M2 │ │ M3 │  → Consumidor        │ M1 │ M2 │ M3 │ M4 │ M5 │
└────┘ └────┘ └────┘  (M se borra          └─────────────────────────┘
                       después de leer)        ↑ Consumidor 1 (offset 3)
                                               ↑ Consumidor 2 (offset 5)
```

**Diferencias clave:**

- En una cola, el mensaje se borra después de ser consumido
- En Kafka, el mensaje **permanece** en el log (retención configurable)
- Varios consumidores pueden leer el mismo mensaje con distinto offset
- Un consumidor puede **rebobinar** y leer mensajes viejos

### 3.2 Componentes

```text
Producer ───▶ Topic ───▶ Partition 0 ───▶ Consumer Group
                 │         Partition 1 ───▶ Consumer Group
                 │         Partition 2 ───▶ Consumer Group
                 │
              Broker 1 ──▶ Partition 0 (leader)
              Broker 2 ──▶ Partition 1 (leader)
              Broker 3 ──▶ Partition 2 (leader)
```

| Componente | Qué es |
| :----------- | :------- |
| **Topic** | Categoría de eventos (ej: `scraping.resultados`) |
| **Partition** | Subdivisión de un topic. Cada partition es un log ordenado |
| **Broker** | Servidor Kafka. Un cluster tiene N brokers |
| **Producer** | Publica eventos a un topic |
| **Consumer** | Lee eventos de un topic |
| **Consumer Group** | Grupo de consumers que dividen las partitions |
| **Offset** | Posición en el log (cada consumer mantiene su offset) |
| **ZooKeeper / KRaft** | Coordinación del cluster (qué broker es leader de cada partition) |

### 3.3 Partitions — La clave de TODO en Kafka

```python
# Cómo se asigna un mensaje a una partition:

# 1. Si especificás partition directamente → esa partition
producer.send('topic', value=msg, partition=3)

# 2. Si especificás key → hash(key) % num_partitions
#    → mismo key = misma partition (garantiza orden)
producer.send('topic', key=str(fuente_id), value=msg)
#    Todas las URLs de la misma fuente van a la misma partition
#    → orden garantizado por fuente

# 3. Si no especificás key → round-robin
#    → distribución pareja, pero sin orden
producer.send('topic', value=msg)
```

**Regla de oro:** si necesitás orden, usá key. Si necesitás throughput parejo, no usés key (o usá una cardinalidad de keys mucho mayor que partitions).

### 3.4 Consumer Groups

```text
Topic (3 partitions):
  P0 ───▶ Consumer A (parte del grupo "scraper-workers")
  P1 ───▶ Consumer B (parte del grupo "scraper-workers")
  P2 ───▶ Consumer C (parte del grupo "scraper-workers")
    ↑ Cada consumer se asigna a una partition distinta

Si agregás Consumer D:
  P0 ───▶ A, P1 ───▶ B, P2 ───▶ C  (D queda idle, sin partitions)

Si se cae Consumer B:
  P0 ───▶ A, P1 ───▶ A, P2 ───▶ C  (rebalance — A toma P1)

**Regla:** máximo N consumers por grupo para N partitions.
Más consumers que partitions = consumers idle.
```

### 3.5 Replicación

```text
Topic con replication-factor=3:
  Partition 0: Leader en Broker 1, Replica en Broker 2, Replica en Broker 3
  Partition 1: Leader en Broker 2, Replica en Broker 3, Replica en Broker 1
  Partition 2: Leader en Broker 3, Replica en Broker 1, Replica en Broker 2

Si Broker 1 cae:
  Partition 0 elige nuevo leader entre Broker 2 o 3
  Cluster sigue funcionando (perdió 1 de 3 brokers)
```

**acks (lo que el producer espera):**

```python
# acks=0 → "disparé y no espero confirmación"
#   ✅ Máximo throughput
#   ❌ Puedo perder mensajes si el broker cae
#   Útil para: logs no críticos, métricas

# acks=1 → "espero a que el leader confirme" (default)
#   ✅ Buen throughput
#   ✅ No pierdo mensaje si el leader está vivo
#   ❌ Puedo perder mensajes si el leader replica antes de replicar
#   Útil para: la mayoría de los casos

# acks=all → "espero a que leader + réplicas confirmen"
#   ❌ Menor throughput (espera replicación)
#   ✅ No pierdo mensajes ni si cae el leader
#   Útil para: datos críticos, facturación, transacciones
```

### 3.6 Retención y compactación

```sql
-- Config de retención (por topic):
-- Time-based: mantener 7 días
-- Size-based: mantener hasta 100 GB
-- Compactation: mantener solo el último valor por key

-- TTL-based (default)
log.retention.hours = 168  # 7 días

-- Size-based
log.retention.bytes = 107374182400  # 100 GB

-- Compactation
cleanup.policy = compact
# Ideal para tablas de estado (ej: última configuración conocida de cada fuente)
# Kafka guarda solo el último mensaje por key
```

### 3.7 Pregunta de entrevista clásica

> **"¿Cómo diseñarías un scraper distribuido con Kafka?"**

```text
1. Cada fuente produce eventos a un topic `scraping.urls` 
   con key = fuente_id (garantiza orden por fuente)
2. Workers en un consumer group consumen eventos
3. Cada worker toma una partition (y por ende una fuente)
4. Los resultados se publican en `scraping.resultados`
5. Diferentes consumer groups procesan resultados:
   - Grupo A: inserta en SQL Server
   - Grupo B: actualiza cache
   - Grupo C: detecta cambios estructurales
6. Si falla una fuente, solo esa partition se retrasa
7. Si un worker crashea, rebalance asigna su partition a otro worker

Trade-off: Kafka agrega complejidad operativa pero nos da
reprocesamiento (si un consumer falla, puede retomar desde donde quedó)
y desacoplamiento total entre scrapers y procesamiento.
```

---

## 4. 🐇 RabbitMQ — Cuándo y cómo

📖 **In English:** RabbitMQ is a message broker designed for complex routing. It's the right choice when you need flexible routing, not high throughput.

### 4.1 El modelo

```text
Producer ──▶ Exchange ──▶ Queue ──▶ Consumer
                 │           │
            (routing)     (binding)
```

**Exchanges (el corazón de RabbitMQ):**

| Tipo | Routing | Ejemplo |
| :----- | :-------- | :-------- |
| **Direct** | routing_key exacta | `error` → cola de errores |
| **Topic** | routing_key con wildcards | `scraping.*.error` → cola de errores de scraping |
| **Fanout** | broadcast a todas las colas bindeadas | Notificar a todos los servicios de un evento |
| **Headers** | por headers HTTP, no routing key | Routing avanzado por atributos |

### 4.2 Kafka vs RabbitMQ para el perfil de scraping

```text
¿Scraper que envía datos a múltiples consumidores?
  → Kafka (cada consumer lee del mismo log)

¿Worker queue? (N workers, 1 procesa cada mensaje)
  → RabbitMQ (colas con prefetch)

¿Eventos que necesitás reprocesar?
  → Kafka (retención configurable)

¿Routing complejo? (ej: errores de scraper X a cola Y)
  → RabbitMQ (exchanges topic)

¿Alta throughput (> 100k msg/s)?
  → Kafka
```

**Regla práctica para el stack de scraping:**

```text
Datos scrapeados para múltiples consumidores → Kafka
Comandos/órdenes para workers              → RabbitMQ
Cache + cola simple                        → Redis
```

---

## 5. 📝 Event Sourcing

📖 **In English:** Event Sourcing stores the STATE as a sequence of EVENTS. Instead of "current price = $100", you store "price changed from $90 to $100 at 10:00".

### 5.1 El concepto

```text
Traditional (state):
  Producto: { id: 1, precio: 100, stock: 50 }
  → Se sobreescribe cada vez que cambia
  → Perdés el historial de cambios (salvo que tengas SCD2 aparte)

Event Sourcing:
  Evento 1: { type: 'producto_creado', id: 1, precio: 90, stock: 100 }
  Evento 2: { type: 'precio_actualizado', id: 1, precio_nuevo: 100, fecha: '2024-01-15' }
  Evento 3: { type: 'stock_actualizado', id: 1, delta: -50, fecha: '2024-01-20' }
  → El estado actual se calcula reproduciendo todos los eventos
  → Tenés el historial COMPLETO de cambios
```

### 5.2 Ventajas y desventajas

| Ventaja | Desventaja |
| :-------- | :----------- |
| **Auditoría completa:** cada cambio está registrado | **Complejidad:** necesitás event store + proyecciones |
| **Reprocesamiento:** podés reconstruir el estado en cualquier punto | **Volumen:** muchos eventos para el mismo dato |
| **Debugging:** podés ver exactamente qué pasó | **Evolución de schemas:** los eventos viejos tienen formato distinto |
| **CQRS natural:** comandos producen eventos, queries leen proyecciones | **Consistencia eventual:** la proyección no está al día instantáneamente |

### 5.3 Cuándo usarlo en scraping

```text
✅ Buen caso:
  - Trackear cambios de precio en productos (auditoría total)
  - Trackear cambios de configuración de fuentes
  - Sistema de facturación donde cada transacción importa

❌ Mal caso:
  - Scrapeo masivo de datos (millones de URLs/día)
  - El estado actual es todo lo que importa
  - Sistema simple sin necesidad de auditoría
```

---

## 6. ⚡ CQRS — Command Query Responsibility Segregation

📖 **In English:** CQRS separates reads and writes into different models. Commands change state, queries read state. They don't share the same model.

### 6.1 El concepto

```text
Monolito tradicional:                  CQRS:
┌──────────────────┐                  ┌──────────┐  ┌──────────┐
│   Un modelo      │                  │ Command  │  │  Query   │
│   para todo      │                  │  Side    │  │   Side   │
│                  │                  │ (write)  │  │  (read)  │
│  GET + POST +    │                  └────┬─────┘  └────┬─────┘
│  PUT en mismo    │                       │             │
│  modelo/DB       │                    Write DB     Read DB (denormalized)
└──────────────────┘                       │             │
                                           └──────┬──────┘
                                                  │
                                            Sincronización
                                            (eventual)
```

### 6.2 Cuándo usarlo

| ✅ Usá CQRS | ❌ NO uses CQRS |
| :----------- | :---------------- |
| Reads y writes tienen cargas muy distintas | Misma carga para reads y writes |
| Necesitás denormalizar para lecturas rápidas | Un modelo alcanza |
| Múltiples tipos de queries sobre los mismos datos | Solo queries simples |
| Event Sourcing + CQRS (matrimonio natural) | Equipo chico sin experiencia en EDA |

### 6.3 CQRS + Event Sourcing + Kafka en scraping

```python
# Comando: el scraper produce datos
# → Kafka event: scraping.datos_procesados

# Command side: guarda el evento en el event store
# También: escribe en la tabla "operativa" (normalizada, para writes)

# Query side: lee de una tabla denormalizada
# → Precios actuales, últimos scrapes, resúmenes
# → Se actualiza consumiendo eventos de Kafka

# Esto permite:
# - Reads rápidos (tablas denormalizadas, sin JOINs)
# - Writes confiables (event store inmutable)
# - Reprocesamiento (reconstruir query side desde eventos)
```

---

## 7. 🔄 Exactly-Once Semantics

📖 **In English:** Exactly-once processing is the holy grail of distributed systems. At-least-once + deduplication is the practical approach.

### 7.1 Los 3 niveles de garantía

| Nivel | Qué significa | Cómo se logra |
| :------ | :-------------- | :-------------- |
| **At-most-once** | El mensaje se procesa 0 o 1 vez. Puede perderse. | No hay retry. El producer no espera ACK. |
| **At-least-once** | El mensaje se procesa 1+ veces. Nunca se pierde. | Retry + ACK. El consumidor debe ser idempotente. |
| **Exactly-once** | El mensaje se procesa EXACTAMENTE 1 vez. | Idempotencia + deduplicación + transacciones distribuidas. |

### 7.2 Exactly-once en la práctica

**La verdad:** el exactly-once perfecto no existe en sistemas distribuidos. Es un mito. Lo que existe es:

> **At-least-once + idempotencia del consumidor = exactly-once práctico.**

### 7.3 Cómo implementar idempotencia en el consumidor

```python
def process_event(event):
    """Procesa un evento de scraping de forma idempotente."""

    # Estrategia 1: deduplicación por ID de evento
    # Antes de procesar, checkeá si ya viste este evento
    already_processed = redis.sismember('processed_events', event['id'])
    if already_processed:
        logger.info(f"Evento {event['id']} ya procesado, skip")
        return

    # Estrategia 2: idempotencia en la DB (MERGE / UPSERT)
    # El MERGE hace que insertar el mismo registro dos veces sea seguro
    cursor.execute("""
        MERGE INTO ScrapedData AS target
        USING (SELECT ? AS url, ? AS datos) AS source
        ON target.url = source.url AND target.checksum = source.checksum
        WHEN MATCHED THEN
            UPDATE SET datos = source.datos, updated_at = GETUTCDATE()
        WHEN NOT MATCHED THEN
            INSERT (url, datos, checksum, created_at)
            VALUES (source.url, source.datos, source.checksum, GETUTCDATE());
    """, event['url'], event['datos'], event['checksum'])

    # Marcar como procesado (con TTL para no acumular)
    redis.sadd('processed_events', event['id'])
    redis.expire('processed_events', 86400)  # 24 horas
```

### 7.4 Kafka exactly-once

Kafka tiene exactly-once semantics desde la versión 0.11:

```python
# Producer: idempotent = true evita duplicados en el lado del producer
producer = KafkaProducer(
    bootstrap_servers='localhost:9092',
    enable_idempotence=True,  # Evita duplicados por retry
    acks='all',
    transactional_id='scraper-prod-1'  # Para transacciones
)

# Consumer: transactional consume + produce
# Usar en combinación con un idempotent consumer en el downstream
```

**La realidad:** la mayoría de los sistemas usan at-least-once + idempotencia. Kafka exactly-once tiene overhead y complejidad. No lo necesitás hasta que realmente lo necesitás.

---

## 8. 🎯 Estrategias de Partitioning

📖 **In English:** Partitioning strategy determines throughput, ordering, and consumer distribution. Get it wrong and you'll have hot partitions.

### 8.1 Estrategias

| Estrategia | Cómo | Cuándo |
| :----------- | :----- | :------- |
| **Round-robin** | Sin key, distribución pareja | Orden no importa, throughput parejo es clave |
| **Hash por key** | `hash(key) % N` | Necesitás orden por key (ej: por fuente) |
| **Por partition explícita** | El producer elige la partition | Control total sobre distribución |
| **Custom partitioner** | Lógica propia | Necesitás distribución no uniforme |

### 8.2 Hot partitions (el problema más común)

```text
Si usás key=str(fuente_id) y una fuente produce 10,000 eventos
mientras otras producen 100, tenés una HOT PARTITION.

Síntomas:
- Un consumer procesa 10,000 eventos, los otros 100
- Ese consumer se atrasa
- Los otros están idle

Soluciones:
1. Aumentar cardinalidad de keys:
   key = f"{fuente_id}-{counter % 10}"  # 10 sub-keys por fuente

2. Partition por rango de la key:
   fuente_1 → partition 1-5, fuente_2 → partition 6-10

3. Custom partitioner que balancee por carga estimada
```

### 8.3 Para el scraper distribuido

```python
# Estrategia recomendada para scraper:
# Key = hash(f"{fuente_id}:{url_id % 100}")
#   → mismo fuente = cercano en partition (probabilísticamente)
#   → distribución pareja (100 sub-keys por fuente)
#   → orden aproximado por fuente (no estricto)

def partition_key(fuente_id: int, url_id: int) -> str:
    """Genera key de partition para distribución pareja."""
    sub_key = url_id % 100  # 100 sub-keys por fuente
    return f"{fuente_id}:{sub_key}"
```

---

## 9. 💀 Dead Letter Queues (DLQ)

📖 **In English:** A Dead Letter Queue stores messages that couldn't be processed. It's not optional — every EDA system needs one.

### 9.1 Qué es

Cuando un consumidor no puede procesar un evento (error permanente, no transitorio), el evento va a la DLQ:

```text
Evento ──▶ Consumer ──▶ Error permanente (schema inválido, dato corrupto)
                      └──▶ DLQ (para inspección manual)
```

**Errores que van a DLQ:**

- Schema inválido (el evento tiene campos que no esperabas)
- Dato corrupto (JSON mal formado)
- Violación de regla de negocio (precio negativo)

**Errores que NO van a DLQ (se reintentan):**

- Timeout de DB
- Rate limiting de API externa
- Caída temporal de servicio

### 9.2 Cómo implementar DLQ en Kafka

```python
def process_with_dlq(event, max_retries=3):
    for attempt in range(max_retries):
        try:
            process_event(event)
            return  # Éxito
        except PermanentError as e:
            # Error permanente → DLQ inmediatamente
            send_to_dlq(event, reason=str(e))
            return
        except TransientError as e:
            # Error transitorio → retry con backoff
            if attempt == max_retries - 1:
                send_to_dlq(event, reason=f"Max retries: {e}")
                return
            time.sleep(2 ** attempt)  # backoff exponencial

def send_to_dlq(event, reason):
    dlq_producer.send(
        topic='scraping.dlq',
        value={
            'original_event': event,
            'reason': reason,
            'failed_at': datetime.now().isoformat(),
            'consumer': 'scraper-worker-1'
        }
    )
    logger.error("event_sent_to_dlq", event_id=event['id'], reason=reason)
```

### 9.3 Monitoreo de DLQ

```python
# Alarma: si la DLQ acumula más de N eventos en 1 hora
DLQ_COUNT = Gauge('dlq_count', 'Events in dead letter queue', ['topic'])
DLQ_COUNT.labels(topic='scraping.dlq').set(len(dlq_events))

# Alerta: DLQ > 0 por más de 1 hora → alguien debe revisar manualmente
```

---

## 10. 📈 Observabilidad en EDA

📖 **In English:** Event-driven systems are harder to debug. You NEED observability: tracing, monitoring, and logging from day one.

### 10.1 Correlation IDs

Cada evento debe llevar un ID que permita追踪arlo a través del sistema:

```python
event = {
    'id': str(uuid4()),           # ID único del evento
    'correlation_id': corr_id,    # ID que agrupa eventos relacionados
    'causation_id': parent_id,    # ID del evento que causó este
    'source': 'scraper-1',
    'type': 'scraping.completado',
    'timestamp': datetime.now().isoformat(),
    'data': {...}
}
```

### 10.2 Métricas clave en EDA

| Métrica | Qué detecta |
| :-------- | :------------ |
| **Producer throughput** (msg/s) | ¿Los productores están funcionando? |
| **Consumer lag** (offset atraso) | ¿Los consumidores están al día? |
| **DLQ count** | ¿Hay eventos que no se pueden procesar? |
| **Retry count** | ¿Hay errores transitorios frecuentes? |
| **Processing time P50/P95/P99** | ¿Los consumidores son rápidos? |
| **Rebalance events** | ¿Los consumers se están rebalanceando mucho? (inestabilidad) |

### 10.3 Consumer Lag — LA métrica más importante

```bash
# Consumer lag = última posición producida - última posición consumida
# Si el lag crece → los consumidores no dan abasto

# Ver lag:
kafka-consumer-groups --bootstrap-server localhost:9092 \
  --group scraper-workers --describe

# En Python (con Prometheus):
CONSUMER_LAG = Gauge('consumer_lag', 'Consumer lag by partition',
                     ['group', 'topic', 'partition'])

# Si lag > threshold por N minutos → alerta → agregar más consumers
```

---

## 11. 🎤 En la entrevista — Cómo hablar de EDA como Senior

📖 **In English:** EDA interview questions test your understanding of trade-offs, not your knowledge of Kafka APIs.

### 11.1 Las preguntas más comunes

| Pregunta | Lo que evalúa |
| :--------- | :-------------- |
| "¿Diseñá un scraper distribuido" | Saber cuándo usar cola vs log, cómo particionar, cómo manejar fallos |
| "¿Cómo garantizás que un mensaje se procese exactamente una vez?" | Entender exactly-once vs at-least-once + idempotencia |
| "¿Kafka o RabbitMQ para este caso?" | Evaluar trade-offs de cada broker |
| "¿Cómo manejás un evento que no se puede procesar?" | DLQ, retry, backoff |
| "¿Cómo debuggeás un sistema event-driven?" | Correlation IDs, tracing, consumer lag metrics |

### 11.2 Estructura de respuesta para "diseñá un pipeline event-driven"

```text
1. **Entender req**
   "¿Cuántos eventos por segundo? ¿Orden necesario? ¿Reprocesamiento?"

2. **Elegir broker**
   "Kafka para alto throughput y reprocesamiento. RabbitMQ para routing complejo."

3. **Diseñar topics/partitions**
   "Un topic por tipo de evento. Partition por key (fuente_id) para orden."

4. **Consumer groups**
   "Un grupo por tipo de consumidor (DB, cache, alertas)."

5. **Manejo de errores**
   "Retry con backoff para errores transitorios. DLQ para errores permanentes."

6. **Exactly-once**
   "At-least-once + idempotencia en el consumidor. No necesito Kafka exactly-once."

7. **Monitoreo**
   "Consumer lag, DLQ count, processing time. Correlation IDs para tracing."

8. **Trade-offs**
   "Gano desacoplamiento y escalabilidad. Pierdo simplicidad operativa y consistencia inmediata."
```

---

## 🔍 Resumen Ejecutivo

```text
┌──────────────────────────────────────────────────────────────┐
│         EVENT-DRIVEN ARCHITECTURE EN 30 SEGUNDOS              │
├──────────────────────────────────────────────────────────────┤
│ Kafka = log distribuido (retención, reprocesamiento)          │
│ RabbitMQ = cola con routing (workers, comandos)              │
│ Partitions: key para orden, sin key para throughput parejo   │
│ Exactly-once = at-least-once + idempotencia                  │
│ DLQ: errores permanentes, retry: errores transitorios        │
│ Consumer lag = la métrica más importante                     │
│ Correlation IDs = cómo debuggear EDA                         │
└──────────────────────────────────────────────────────────────┘
```

| Concepto | Una línea |
| :--------- | :---------- |
| **Log vs Queue** | Log preserva eventos, queue los borra al consumir |
| **Partition** | Unidad de paralelismo y orden en Kafka |
| **Consumer Group** | Grupo que divide partitions |
| **Idempotencia** | Procesar el mismo mensaje 2 veces = mismo resultado |
| **DLQ** | Donde van los mensajes que no se pueden procesar |
| **Consumer Lag** | Cuánto se atrasa el consumidor vs el producer |

---

*Compañero directo de System Design (12-system-design.md) y Data Modeling (26-data-modeling.md). Sin EDA no hay arquitectura de datos escalable.*
