# 🌐 Distributed Systems Deep — Saga, Consensus, Idempotency, Distributed Locking

> System design para Senior no es solo dibujar cajitas. Es **saber cómo mantener consistencia cuando todo puede fallar**. Las preguntas de "cómo hacés esto en un sistema distribuido" son las que diferencian a un candidato que sabe de memoria de uno que realmente entiende.
>
> **Peso en entrevista:** 🔴🔴 Crítico. Cada vez que diseñás un sistema distribuido, te van a preguntar: "¿cómo mantenés consistencia?" "¿cómo manejás fallos?" "¿cómo evitás duplicados?"

---

## 📖 Tabla de contenidos

| # | Sección |
| --- | --------- |
| 1 | El problema de los sistemas distribuidos |
| 2 | Saga Pattern — Transacciones distribuidas |
| 3 | 2PC (Two-Phase Commit) — Cuándo usarlo y por qué evitarlo |
| 4 | Idempotency — La clave del exactly-once práctico |
| 5 | Distributed Locking — Concurrency sin race conditions |
| 6 | Consensus Algorithms — Raft conceptual |
| 7 | Distributed Caching — Coherencia e invalidation |
| 8 | Failure Modes — Partial failure, cascading, thundering herd |
| 9 | En la entrevista |

---

## 1. 🧩 El problema de los sistemas distribuidos

📖 **In English:** Distributed systems are hard because partial failures are the norm, not the exception. A single request touches N services, any of which can fail independently.

### 1.1 Por qué es diferente

```text
Monolito:                              Sistema Distribuido:
- Una llamada a función                - N llamadas de red
- Transacción ACID                     - Consistencia eventual
- Stack trace completo                 - Error parcial
- Falla todo o nada                    - Algo falla, algo no
- Debugging directo                    - Tracing distribuido
```

### 1.2 Los 8 fallos de sistemas distribuidos (Fallacies of Distributed Computing)

```text
1. La red es confiable         ❌ La red falla (timeouts, partitions)
2. La latencia es cero         ❌ La red tiene latencia (2-500ms)
3. El ancho de banda es infinito ❌ El ancho de banda se agota
4. La red es segura            ❌ La red es insegura (mitm, spoofing)
5. La topología no cambia      ❌ Nodos se agregan/eliminan constantemente
6. Hay un solo administrador   ❌ Múltiples equipos/orgs gestionan partes
7. El costo de transporte es 0 ❌ Serialización, deserialización, network I/O
8. La red es homogénea         ❌ Múltiples protocolos, versiones, SOs
```

### 1.3 El mantra del Senior

> **"En sistemas distribuidos, asumí que todo va a fallar. Diseñá para eso."**

Cada vez que diseñés un componente, preguntate:

- ¿Qué pasa si este servicio no responde?
- ¿Qué pasa si responde después de 30 segundos?
- ¿Qué pasa si responde con datos corruptos?
- ¿Qué pasa si este mensaje llega 2 veces?
- ¿Qué pasa si este mensaje nunca llega?

---

## 2. 🔗 Saga Pattern — Transacciones distribuidas

📖 **In English:** A Saga is a sequence of local transactions where each step publishes an event that triggers the next step. If a step fails, compensating transactions undo the previous steps.

### 2.1 El problema

Tenés 3 servicios que necesitan actualizarse atómicamente:

```text
PedidoService ──▶ PagoService ──▶ EnvioService
    │                 │                │
  Crear pedido     Cobrar pago     Iniciar envio
```

En un monolito, esto sería una transacción ACID. En microservicios, no hay una transacción que abarque los 3.

**Solución:** Saga. Una secuencia de transacciones locales con compensaciones.

### 2.2 Choreography-based Saga (coreografiada)

Cada servicio produce un evento que el siguiente escucha:

```text
PedidoService                      PagoService                     EnvioService
    │                                 │                               │
    ├── evento: pedido_creado ───────▶│                               │
    │                                 ├── evento: pago_exitoso ─────▶│
    │                                 │                               ├── evento: envio_iniciado
    │                                 │                               │
    │ Si pago falla:                  │                               │
    │ ←── evento: pago_fallido ───────│                               │
    │ ├── compensación: cancelar      │                               │
    │ │   pedido                      │                               │
    │ │                               │                               │
    │ Si envio falla:                 │                               │
    │ ←── evento: envio_fallido ──────┼───────────────────────────────│
    │ ├── compensación: cancelar      │                               │
    │ │   pedido                      │                               │
    │ │                               │                               │
    │ ←── evento: reembolso ─────────│                               │
```

```python
# Ejemplo: PedidoService
def crear_pedido(pedido):
    # 1. Guardar pedido en estado "PENDIENTE"
    db.insert_pedido(pedido, estado='PENDIENTE')

    # 2. Publicar evento
    event_bus.publish('pedido_creado', {'pedido_id': pedido.id})

def on_pago_fallido(event):
    # Compensación: cancelar pedido
    db.update_pedido(event.pedido_id, estado='CANCELADO')

def on_envio_fallido(event):
    # Compensación: cancelar pedido + solicitar reembolso
    db.update_pedido(event.pedido_id, estado='CANCELADO')
    event_bus.publish('reembolso_solicitado', {'pedido_id': event.pedido_id})
```

**Ventaja:** Simple, sin orquestador central.
**Desventaja:** Difícil de seguir el flujo (lógica dispersa).

### 2.3 Orchestration-based Saga (orquestada)

Un orquestador central coordina los pasos:

```text
Orquestador Saga
    │
    ├──▶ PedidoService: "creá pedido" ──▶ ✅
    ├──▶ PagoService: "cobrá pago" ────▶ ✅
    ├──▶ EnvioService: "iniciá envio" ──▶ ✅
    │
    │ Si falla Pago:
    ├──▶ PedidoService: "cancelá pedido" (compensación)
    │
    │ Si falla Envio:
    ├──▶ PagoService: "reembolsá" (compensación)
    └──▶ PedidoService: "cancelá pedido" (compensación)
```

```python
class ScrapingOrquestador:
    """Orquestador de Saga para el pipeline de scraping."""

    def ejecutar_pipeline(self, fuente_id):
        pasos = [
            Paso('scrapear', self._scrapear, compensacion=None),
            Paso('validar', self._validar, compensacion=None),
            Paso('transformar', self._transformar, compensacion=self._deshacer_transformacion),
            Paso('insertar_db', self._insertar_db, compensacion=self._limpiar_db),
            Paso('publicar_resultado', self._publicar, compensacion=None),
        ]

        ejecutados = []
        for paso in pasos:
            try:
                paso.ejecutar(fuente_id)
                ejecutados.append(paso)
            except Exception as e:
                logger.error("saga_failed", paso=paso.nombre, error=str(e))
                # Compensar en orden inverso
                for paso_ej in reversed(ejecutados):
                    if paso_ej.compensacion:
                        try:
                            paso_ej.compensar(fuente_id)
                        except Exception as comp_error:
                            logger.error("compensation_failed",
                                        paso=paso_ej.nombre,
                                        error=str(comp_error))
                raise
```

**Ventaja:** Flujo claro, lógica centralizada.
**Desventaja:** Punto central de fallo (el orquestador).

### 2.4 Saga para scraping (ejemplo concreto)

```text
Pipeline de scraping como Saga:

1. Obtener URLs de la fuente
2. Descargar HTML/JSON
3. Validar estructura (checksum contra última versión conocida)
4. Parsear datos
5. Validar datos (esquema, tipos, consistencia)
6. Insertar en DB (MERGE)
7. Publicar evento "nuevos_datos"

Compensaciones:
- Si falla en 2 (descarga): no hay compensación (no se hizo nada irreversible)
- Si falla en 3 (validación): marcar fuente como "estructura cambiada", alertar
- Si falla en 6 (insert): reintentar con backoff. Si no funciona, guardar en DLQ
- Si falla en 7 (publicar): el evento se pierde pero los datos están en DB
  → compensación eventual: un job que publique eventos pendientes
```

---

## 3. ⚠️ 2PC — Two-Phase Commit (y por qué evitarlo)

📖 **In English:** Two-Phase Commit coordinates transactions across multiple databases. It guarantees atomicity but at the cost of performance and availability.

### 3.1 Cómo funciona

```text
Fase 1 — Prepare:
  Coordinator ──▶ Service A: "¿podés commitear?"
  Coordinator ──▶ Service B: "¿podés commitear?"
  Service A ──▶ "Sí" (preparado)
  Service B ──▶ "Sí" (preparado)

Fase 2 — Commit:
  Coordinator ──▶ Service A: "comiteá"
  Coordinator ──▶ Service B: "comiteá"
  Service A ──▶ "OK"
  Service B ──▶ "OK"
```

### 3.2 Por qué evitarlo

```text
Problemas de 2PC:
1. Bloqueante: si el coordinator crashea después del Prepare,
   todos los participantes quedan bloqueados hasta que recupere.

2. Lento: requiere 2 rondas de ida y vuelta (4 mensajes de red).

3. No escala: el coordinator es cuello de botella y punto único de fallo.

4. No resuelve partitions: si la red se parte durante la Fase 2,
   algunos comitean y otros no.

5. No es tolerante a fallos real: es "consistente" pero frágil.
```

### 3.3 Cuándo usarlo (casi nunca)

```text
❌ Microservicios → Usá Saga
❌ Sistemas de alta disponibilidad → Usá Saga
❌ Sistemas que escalan horizontalmente → Usá Saga
✅ Sistemas legacy que ya lo usan y no se pueden cambiar
✅ Transacciones cortas en el mismo DBMS (ej:跨DB en SQL Server)
```

**Lo que un Senior dice en entrevista:**

> "2PC garantiza consistencia pero sacrifica disponibilidad y performance. En sistemas distribuidos modernos, preferimos Sagas con compensaciones. 2PC solo lo consideraría si el negocio requiere consistencia fuerte inmediata (ej: transacciones financieras) y aceptamos el trade-off en disponibilidad."

---

## 4. 🔄 Idempotency — La clave del exactly-once práctico

📖 **In English:** Idempotency means performing the same operation multiple times produces the same result as performing it once.

### 4.1 Qué es

```text
Operación idempotente:
  PUT /sources/123 (mismo body 2 veces)
  → 1ra vez: actualiza
  → 2da vez: no cambia nada (mismo estado)

Operación NO idempotente:
  POST /sources (crear nueva fuente)
  → 1ra vez: crea recurso con id 123
  → 2da vez: crea recurso con id 124 (duplicado)
```

### 4.2 Estrategias de idempotencia

#### Estrategia 1 — Idempotency Key (el estándar)

```python
# El cliente genera un ID único y lo envía en el header
# El servidor lo usa para detectar duplicados

def crear_pedido(request):
    idempotency_key = request.headers['Idempotency-Key']

    # Checkear si ya procesamos esta key
    existing = redis.get(f"idempotency:{idempotency_key}")
    if existing:
        return JSONResponse(json.loads(existing), status_code=200)

    # Procesar normalmente
    pedido = create_pedido(request.body)
    result = pedido.dict()

    # Guardar resultado asociado a la key (con TTL)
    redis.setex(f"idempotency:{idempotency_key}", 86400, json.dumps(result))
    return JSONResponse(result, status_code=201)
```

#### Estrategia 2 — Natural Key + UPSERT

```python
# En vez de evitar duplicados, hacé que insertar 2 veces sea seguro

def insertar_scrape(event):
    cursor.execute("""
        MERGE INTO ScrapedData AS target
        USING (SELECT ? AS url, ? AS data, ? AS checksum) AS source
        ON target.url = source.url AND target.checksum = source.checksum
        WHEN NOT MATCHED THEN
            INSERT (url, data, checksum, created_at)
            VALUES (source.url, source.data, source.checksum, GETUTCDATE())
        -- Si ya existe, no hace nada (idempotente)
    """, event['url'], event['data'], event['checksum'])
```

#### Estrategia 3 — Version-based

```python
def actualizar_fuente(fuente_id, data, version_esperada):
    # Solo actualiza si la versión coincide (optimistic locking)
    updated = cursor.execute("""
        UPDATE Fuentes
        SET config = ?, version = version + 1, updated_at = GETUTCDATE()
        WHERE id = ? AND version = ?
    """, data, fuente_id, version_esperada)

    if updated == 0:
        raise ConflictError("Fuente fue modificada por otro proceso")
```

### 4.3 Idempotencia en retries

```python
# Cliente: retry automático con idempotency key
def call_with_retry(url, data, max_retries=3):
    idempotency_key = str(uuid4())

    for attempt in range(max_retries):
        try:
            response = requests.post(
                url,
                json=data,
                headers={'Idempotency-Key': idempotency_key},
                timeout=30
            )
            return response
        except (requests.ConnectionError, requests.Timeout) as e:
            if attempt == max_retries - 1:
                raise
            time.sleep(2 ** attempt)  # backoff
            # El retry envía el MISMO idempotency_key
            # El servidor detecta duplicado y devuelve el resultado original
```

---

## 5. 🔒 Distributed Locking

📖 **In English:** Distributed locks coordinate access to shared resources across multiple processes. They're necessary but dangerous — get them wrong and you'll have race conditions OR a dead system.

### 5.1 El problema

Tenés N workers de scraping. Cada worker toma URLs de una cola. Querés que **solo un worker** procese una URL específica a la vez.

```python
# Sin lock: dos workers pueden procesar la misma URL
# Worker 1: SELECT * FROM ScrapedData WHERE url = 'X'  → no existe
# Worker 2: SELECT * FROM ScrapedData WHERE url = 'X'  → no existe
# Worker 1: INSERT ...  → ok
# Worker 2: INSERT ...  → DUPLICADO!
```

### 5.2 Cómo implementar un distributed lock con Redis

```python
import redis
import uuid

class RedisLock:
    def __init__(self, redis_client, lock_key, ttl=30):
        self.redis = redis_client
        self.lock_key = f"lock:{lock_key}"
        self.lock_value = str(uuid4())  # Identificador único de este lock
        self.ttl = ttl

    def acquire(self, blocking=True, timeout=10):
        """Adquiere el lock."""
        if blocking:
            # Espera hasta obtener el lock o timeout
            return self.redis.brpoplpush(
                self.lock_key, self.lock_value, timeout=timeout
            )
        else:
            # SET NX: solo si no existe
            return self.redis.set(
                self.lock_key, self.lock_value,
                nx=True, ex=self.ttl
            )

    def release(self):
        """Libera el lock (solo si somos nosotros quienes lo tenemos)."""
        # Usar Lua script para atomicidad: check and delete
        script = """
        if redis.call("get", KEYS[1]) == ARGV[1] then
            return redis.call("del", KEYS[1])
        else
            return 0
        end
        """
        self.redis.eval(script, 1, self.lock_key, self.lock_value)

    def __enter__(self):
        self.acquire(blocking=True)
        return self

    def __exit__(self, *args):
        self.release()


# Uso
def procesar_url(url):
    lock = RedisLock(redis_client, f"url:{hash(url)}", ttl=30)
    with lock:
        # Sólo un worker ejecuta esto a la vez
        data = scrape(url)
        insertar_db(data)
```

### 5.3 Distributed Lock en SQL Server

```sql
-- Usar SQL Server como lock manager (con sp_getapplock)
-- No recomendado para alta frecuencia, pero útil cuando ya tenés SQL Server

BEGIN TRANSACTION;

-- Adquirir lock (solo una sessión puede tenerlo)
EXEC sp_getapplock @Resource = 'procesar_url_123',
                    @LockMode = 'Exclusive',
                    @LockTimeout = 30000,  -- ms, 0 = no esperar
                    @MaxLockTime = 30000;   -- ms, auto-release

-- Procesar URL
-- ...

-- Liberar lock
EXEC sp_releaseapplock @Resource = 'procesar_url_123';
COMMIT;
```

### 5.4 Los peligros de distributed locks

```text
1. El lock expira pero el worker sigue procesando
   → Otro worker adquiere el lock y empieza a procesar el mismo recurso
   → Race condition

2. El worker crashea sin liberar el lock
   → El lock expira después del TTL
   → Mientras tanto, nadie puede procesar ese recurso

3. Relojes desincronizados (TTL depende del reloj)
   → En Redis, el TTL se cuenta desde el servidor, no es problema
   → En sistemas basados en tiempo local, sí

4. Split-brain con locks (dos workers creen tener el mismo lock)
   → Usar fencing tokens: incrementar un contador con cada lock adquirido
   → El worker con el token viejo no puede escribir
```

### 5.5 Fencing Tokens (the real deal)

```python
def adquirir_lock_con_token(lock_key):
    """Adquiere lock + fencing token."""
    token = redis.incr(f"lock_token:{lock_key}")  # Token incremental
    acquired = redis.set(f"lock:{lock_key}", token, nx=True, ex=30)
    if acquired:
        return token  # Worker guarda este token
    return None

def escribir_con_token(resource_id, data, token):
    """Escribe solo si el token es el más reciente."""
    # El storage checkea que el token sea >= el último visto
    cursor.execute("""
        UPDATE ScrapedData
        SET datos = ?, ultimo_token = ?, updated_at = GETUTCDATE()
        WHERE url = ? AND (ultimo_token IS NULL OR ? > ultimo_token)
    """, data, token, resource_id, token)
```

---

## 6. 🗳️ Consensus Algorithms — Raft Conceptual

📖 **In English:** Consensus algorithms let multiple nodes agree on a value despite failures. Raft is the understandable alternative to Paxos.

### 6.1 El problema

Tenés 3 servidores. Uno es el leader (el que escribe). Si el leader crashea, los otros necesitan **elegir un nuevo leader** y **estar de acuerdo en quién es**.

"Estar de acuerdo" suena trivial, pero **no lo es** cuando:

- Los mensajes pueden perderse
- Los mensajes pueden llegar fuera de orden
- Un nodo puede crashear y volver
- La red puede particionarse

### 6.2 Cómo funciona Raft (simplificado)

```text
Raft divide el problema en 3 sub-problemas:
1. Leader Election — elegir un leader
2. Log Replication — el leader replica datos a los followers
3. Safety — garantizar que todos los nodos tengan el mismo log
```

#### Leader Election

```text
Cada nodo tiene un timeout aleatorio (150-300ms).

Si un follower no recibe heartbeat del leader en ese tiempo:
  → Se declara CANDIDATE
  → Pide votos a los otros nodos
  → Si recibe mayoría (N/2 + 1), se convierte en LEADER

Si dos nodos se declaran candidate al mismo tiempo:
  → Nadie obtiene mayoría → nueva elección (con nuevos timeouts aleatorios)
  → Esto es raro porque los timeouts son aleatorios
```

#### Log Replication

```text
Leader recibe un comando:
  ──▶ Lo agrega a su log local
  ──▶ Envía AppendEntries a los followers
  ──▶ Los followers agregan el comando a su log (sin aplicar)
  ──▶ Cuando la mayoría confirma, el leader marca el comando como "committed"
  ──▶ Entonces lo aplica y notifica a los followers
```

#### Safety

```text
Raft garantiza que:
- A lo sumo un leader por término (election)
- Si un comando está committed en un nodo, está en TODOS los futuros leaders
- Los followers solo votan por candidates con logs al menos tan actualizados
```

### 6.3 Raft vs Paxos

```text
Paxos: el original. Matemáticamente correcto pero famosamente difícil de entender.
Raft: mismo resultado que Paxos pero diseñado para ser entendible.

Usan Raft: etcd, Consul, TiKV, MongoDB (algunas configs)
Usan Paxos: Chubby (Google), ZooKeeper (ZAB es similar pero no idéntico)

La pregunta de entrevista: "¿Cómo elegís un leader?"
  → "Raft. Timeout aleatorio, elección por mayoría, log replication."
  → No necesitás más que eso.
```

### 6.4 Para qué sirve en el stack de scraping

```text
- etcd o Consul: service discovery + configuración distribuida
  → "¿Dónde está el leader de los scrapers?"
  → "¿Cuál es la configuración actual de todas las fuentes?"

- Coordinación de workers: "Solo un worker ejecuta el job de limpieza"
  → Usando el lock distribuido + fencing token

- ConfigMap que cambia sin deploy
  → etcd watch: los workers se enteran al instante de cambios de config
```

---

## 7. ⚡ Distributed Caching — Coherencia e invalidación

📖 **In English:** Caching in distributed systems is harder because data changes in one place and must be invalidated everywhere.

### 7.1 Estrategias de caché distribuidas

| Estrategia | Cómo funciona | Cuándo |
| :----------- | :-------------- | :------- |
| **Cache-Aside** | App checkea caché primero. Si miss, lee DB, escribe caché. | Lecturas frecuentes, escrituras poco frecuentes |
| **Write-Through** | App escribe en caché y DB simultáneamente. | Escrituras frecuentes, consistencia inmediata |
| **Write-Behind** | App escribe en caché, async escribe en DB. | Alta velocidad de escritura, pérdida tolerable |
| **Read-Through** | Caché es el que lee de DB cuando hay miss. | Caché como fuente primaria de datos |

### 7.2 Invalidación de caché (el problema más difícil)

```python
# Problema: el scraper actualiza datos en DB pero el caché queda desactualizado

# Mala solución: TTL fijo
redis.setex(f"source:{id}", 300, json.dumps(data))
# → Los datos pueden estar desactualizados hasta 5 minutos

# Mejor solución: invalidación por evento
def actualizar_datos(source_id, nuevos_datos):
    # 1. Escribir en DB
    db_insert(source_id, nuevos_datos)

    # 2. Publicar evento de invalidación
    event_bus.publish('cache.invalidate', {'source_id': source_id})
    # Los cachés locales escuchan este evento e invalidan

# Mejor solución: cache con versión
def get_data(source_id):
    version = redis.get(f"source:version:{source_id}") or 0
    cached = redis.get(f"source:{source_id}:v{version}")
    if cached:
        return json.loads(cached)

    data = db_query(source_id)
    redis.setex(f"source:{source_id}:v{version}", 3600, json.dumps(data))
    return data
```

### 7.3 Cache stampede / Thundering herd

```text
Problema: el caché de un dato popular expira.
100 requests llegan simultáneamente.
Todas ven miss en caché.
Todas consultan la DB.
→ DB overloadeada.

Soluciones:
1. Mutex (lock distributed): solo 1 worker regenera el caché
2. Early recompute: refrescar el caché antes de que expire
   (probabilistic early expiration)
3. Stale-while-revalidate: servir dato viejo mientras se refresca
```

```python
def get_data_with_mutex(key, recompute_fn, ttl=300):
    data = redis.get(key)
    if data:
        return json.loads(data)

    # Mutex: solo un worker regenera
    lock_key = f"lock:recompute:{key}"
    if redis.set(lock_key, "1", nx=True, ex=10):
        try:
            data = recompute_fn()
            redis.setex(key, ttl, json.dumps(data))
            return data
        finally:
            redis.delete(lock_key)
    else:
        # Otro worker está regenerando. Esperar y reintentar.
        time.sleep(0.1)
        return get_data_with_mutex(key, recompute_fn, ttl)
```

---

## 8. 💥 Failure Modes que un Senior conoce

📖 **In English:** System design interviews test your knowledge of failure modes. Mentioning cascading failures, thundering herd, and partial failures shows real experience.

### 8.1 Partial Failure

```text
El caso más común: una llamada a servicio externo falla.

Mid: "El scraper falló porque la fuente no respondió."
Senior: "El scraper falló porque no manejamos el caso de timeout.
        La fuente respondió pero tardó 35 segundos, y nuestro timeout
        era de 30. También deberíamos considerar que si la fuente
        responde con datos parciales, el parser va a producir
        resultados incompletos sin error."

Fixes:
- Timeouts por llamada, no globales
- Circuit breaker para fuentes que fallan repetidamente
- Degradación graceful (servir datos viejos si los nuevos no llegan)
```

### 8.2 Cascading Failure

```text
Una falla pequeña que se propaga:

1. Una fuente empieza a responder lento
2. Los workers de esa fuente se acumulan (no liberan recursos)
3. Los workers de otras fuentes compiten por recursos con los acumulados
4. Todo el scraper se lentifica
5. La DB recibe más conexiones de las que puede manejar
6. Timeout en DB → todos los scrapers fallan
7. TODO CAÍDO por una fuente lenta

Fixes:
- Bulkhead: pools de recursos separados por fuente/grupo
- Circuit breaker: si una fuente falla N veces, no la toques por M minutos
- Timeouts: cada componente tiene su propio timeout
- Colas acotadas: las colas tienen tamaño máximo (rechazar en vez de acumular)
```

### 8.3 Thundering Herd

```text
Muchos procesos golpean el mismo recurso simultáneamente.

Ejemplo en scraping:
- El caché de configuración expira
- 50 workers necesitan la configuración al mismo tiempo
- Los 50 golpean la DB simultáneamente
- DB overloadeada

Fixes:
- Jitter: agregar random() a los tiempos de refresh
- Mutex: solo uno regenera el caché
- Early recompute: refrescar antes de que expire
```

### 8.4 Split-brain

```text
Dos nodos creen ser el leader simultáneamente.

Contexto: dos workers de scraping se asignan la misma URL
y ambos creen tener el lock.

Fixes:
- Fencing tokens (visto arriba)
- Quorum (mayoría de votos)
- Lease (el líder renueva su liderazgo periódicamente)
```

---

## 9. 🎤 En la entrevista — Cómo hablar de sistemas distribuidos como Senior

📖 **In English:** Distributed systems interview questions test your understanding of trade-offs and failure modes, not your knowledge of specific algorithms.

### 9.1 Las preguntas más comunes

| Pregunta | Lo que evalúa |
| :--------- | :-------------- |
| "¿Cómo diseñás un sistema que no pierda datos?" | Idempotencia + retry + DLQ |
| "¿Cómo manejás un fallo en el medio de una transacción distribuida?" | Saga pattern, compensaciones |
| "¿Cómo evitás que un worker duplique datos?" | Idempotency key + MERGE |
| "¿Qué hacés si una fuente se cae?" | Circuit breaker, bulkhead, timeout |
| "¿Cómo escalás un scraper de 10 a 1000 fuentes?" | Event-driven, partitions, consumer groups |

### 9.2 Estructura de respuesta para cualquier pregunta de sistemas distribuidos

```text
1. "El problema fundamental acá es [consistencia/fallo/escala]."

2. "Las opciones son: [Opción A] que prioriza X, [Opción B] que prioriza Y."

3. "En este contexto, elegiría [Opción A] porque [justificación con peso del criterio]."

4. "El trade-off principal es que ganamos [ventaja] pero sacrificamos [desventaja].
    Para mitigarlo, haríamos [mitigación]."

5. "Si las condiciones fueran diferentes (ej: escaláramos 10x), reevaluaría."
```

### 9.3 Ejemplo completo

> **Entrevistador:** "¿Cómo evitás que un scraper distribuido procese la misma URL dos veces?"

```text
Senior:

"El problema fundamental es garantizar idempotencia en un sistema distribuido.

Hay 3 estrategias:

1. **Idempotency Key + deduplicación:** cada URL tiene un hash único.
   Antes de procesar, checkeamos si ya existe en Redis/DLQ.
   Si ya existe, skip. Si no, procesamos y marcamos como procesado.

2. **MERGE en DB:** en vez de evitar duplicados, hacemos que
   insertar dos veces sea seguro. El MERGE checkea si el registro
   existe por URL+checksum, y si ya existe, no hace nada.

3. **Lock distribuido con fencing token:** solo un worker puede
   procesar una URL específica a la vez. El fencing token asegura
   que incluso si el lock expira, el worker con token viejo no pueda escribir.

En la práctica, uso una combinación de MERGE + idempotency key en Redis.
El MERGE es la red de seguridad (garantiza idempotencia en DB),
la key en Redis evita trabajo innecesario (no scrapear dos veces la misma URL).

El trade-off: la key en Redis tiene un TTL (no podemos mantenerla para siempre).
Para URLs que se repiten con semanas de diferencia, la key expiró y el MERGE
es nuestra única protección. Si el MERGE está bien configurado, es suficiente.

¿Cuándo NO es suficiente? Si el MERGE no tiene el criterio ON correcto
o si hay race condition entre el SELECT del MERGE y el INSERT.
Para esos casos extremos, agrego un unique constraint en la DB que
atrapa cualquier duplicado residual con ON CONFLICT DO NOTHING."
```

---

## 🔍 Resumen Ejecutivo

```text
┌──────────────────────────────────────────────────────────────┐
│     DISTRIBUTED SYSTEMS DEEP EN 30 SEGUNDOS                  │
├──────────────────────────────────────────────────────────────┤
│ Saga: transacciones distribuidas con compensaciones          │
│ 2PC: evitarlo (lento, bloqueante, frágil)                   │
│ Idempotencia: MERGE + idempotency key + versioning          │
│ Distributed Lock: Redis + fencing tokens                    │
│ Raft: leader election + log replication (etcd, Consul)      │
│ Caché: mutex para evitar thundering herd                    │
│ Failure Modes: partial failure, cascading, split-brain      │
└──────────────────────────────────────────────────────────────┘
```

| Concepto | Una línea |
| :--------- | :---------- |
| **Saga** | Secuencia de transacciones con compensaciones |
| **Idempotencia** | El mismo input produce el mismo output N veces |
| **Fencing Token** | Número incremental que evita writes de workers obsoletos |
| **Raft** | Algoritmo de consenso entendible (leader election + log replication) |
| **Bulkhead** | Aislar recursos para que un fallo no cascade |
| **Circuit Breaker** | Si algo falla repetidamente, dejá de llamarlo por un tiempo |

---

*Compañero directo de Event-Driven Architecture (27-event-driven-architecture.md) y System Design (12-system-design.md). Los 3 forman el núcleo de lo que preguntan en system design para Senior.*
