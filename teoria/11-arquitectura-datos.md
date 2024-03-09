# 🏛️ Arquitectura de Datos

> No es solo "guardar datos". Es diseñar cómo los datos fluyen, se transforman,
> se almacenan y se consumen. Un senior entiende ETL vs ELT, modelado dimensional,
> colas de mensajería, y cómo diseñar esquemas que escalen.
>
> **Peso en entrevista:** 🟡 Medio. No van a preguntar Kimball vs Inmon,
> pero SCD Type 2 y CDC son temas que sí salen en contexto de scraping.

---

## 📖 Tabla de contenidos

| # | Sección | Qué te llevás |
| --- | --------- | --------------- |
| 1 | ETL vs ELT | Cuándo transformar en origen vs en el motor |
| 2 | Modelado dimensional | Star schema, Snowflake schema |
| 3 | SCD (Slowly Changing Dimensions) | Type 0, 1, 2, 3 — cuándo cada uno |
| 4 | CDC (Change Data Capture) | Capturar cambios sin triggers |
| 5 | Colas de mensajería | Redis, RabbitMQ, Kafka — cuándo cada uno |
| 6 | Data Lake vs Data Warehouse | Cuándo usar cada uno |
| 7 | En la entrevista | Lo que suma puntos |

---

## 1. 🔄 ETL vs ELT

📖 **In English:** ETL transforms data before loading into the warehouse (traditional). ELT loads raw data first, then transforms (modern, cloud-native). ELT is more flexible for exploratory analysis.


### 1.1 El modelo clásico: ETL

```text
Extract ──→ Transform ──→ Load
(origen)    (Python)     (DB destino)
```

1. **Extract**: sacás datos de la fuente (scraping, API, archivo)
2. **Transform**: limpiás, normalizás, validás en Python
3. **Load**: cargás los datos ya limpios al destino

**Ventaja:** control total sobre la transformación en Python.
**Desventaja:** si tenés 10M filas, transformar en Python es lento y consume mucha memoria.

### 1.2 El modelo moderno: ELT

```text
Extract ──→ Load ──→ Transform
(origen)    (raw)    (SQL/dbt en el motor)
```

1. **Extract**: sacás datos crudos
2. **Load**: volcás TODO a una zona "landing" (raw) sin transformar
3. **Transform**: usás la potencia del motor de DB (SQL, dbt) para limpiar y modelar

**Ventaja:** el motor de DB es exponencialmente más rápido para transformar millones de filas que Python.
**Desventaja:** necesitás un motor potente (SQL Server, Snowflake, BigQuery).

### 1.3 ¿Cuándo usar cada uno?

| Situación | ETL | ELT |
| :---------- | :---: | :---: |
| Scraper → SQL Server con SCD2 | ✅ | ❌ |
| Scraper → landing zone raw → dbt transform | ❌ | ✅ |
| API con datos ya limpios | ✅ | ✅ |
| 10M+ registros por día | ❌ | ✅ |
| Necesitás validación compleja en Python | ✅ | ❌ |
| Equipo chico, sin DBA | ✅ | ❌ |

### 1.4 Patrón híbrido (el más común en scraping)

```
Scraper → validación Pydantic (ETL mínima) → landing zone cruda → dbt transform → modelo analítico
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
           Solo limpieza básica, no transformación pesada
```

**En la práctica:** el scraper valida con Pydantic (estructura, tipos, rangos). Vuelca datos semi-crudos a una tabla "staging". Después, un proceso nocturno (dbt, stored procedure, Argo) transforma los datos a modelo dimensional (SCD2, agregaciones).

---

```mermaid
graph LR
subgraph ETL
E1[(SQL Server
Tablas fuente)] --> T1[Transform
stored proc / dbt]
T1 --> L1[(Data Warehouse
modelo dimensional)]
end

subgraph ELT
L2[(Data Lake
raw data)] --> T2[Load en crudo]
T2 --> E2[Transform
bajo demanda]
end

subgraph Scraping
SCRAPER[Scraper] --> STAGING[(Staging
raw)]
STAGING --> CDC[CDC / MERGE SCD2]
CDC --> DW[(Data Warehouse
hechos + dimensiones)]
end

style SCRAPER fill:#4A90D9,color:#fff
style CDC fill:#E8A838,color:#fff
style DW fill:#50B86C,color:#fff
```

---

## 2. 📐 Modelado dimensional

📖 **In English:** Dimensional modeling organizes data into facts (measurable events) and dimensions (descriptive attributes). Star schema: central fact table connected to dimension tables. Snowflake schema normalizes dimensions.


### 2.1 Star Schema

La tabla de **hechos** (fact) contiene las métricas. Las tablas de **dimensiones** (dim) contienen los descriptores.

```sql
-- Tabla de hechos: una fila por evento/scrapeo
CREATE TABLE fact_precios (
    producto_id   VARCHAR(10),
    fecha_id      INT,              -- FK a dim_fecha
    precio        DECIMAL(10,2),
    fuente_id     INT,              -- FK a dim_fuente
    moneda_id     INT,              -- FK a dim_moneda
    fecha_extraccion DATETIME2
);

-- Tabla de dimensiones: descriptores del producto
CREATE TABLE dim_producto (
    producto_id   VARCHAR(10) PRIMARY KEY,
    nombre        VARCHAR(200),
    categoria     VARCHAR(100),
    marca         VARCHAR(100)
);

-- Tabla de dimensiones: fecha (para análisis temporal)
CREATE TABLE dim_fecha (
    fecha_id      INT PRIMARY KEY,
    fecha         DATE,
    dia           INT,
    mes           INT,
    anio          INT,
    trimestre     INT,
    dia_semana    VARCHAR(20)
);
```

**Ventaja:** queries simples con JOINs. Rápido para reportes. Entendible para cualquiera.

### 2.2 Snowflake Schema

Variante del star schema donde las dimensiones están normalizadas:

```
dim_producto
  └── dim_categoria
        └── dim_departamento

fact_precios ── dim_producto
            ├── dim_fecha
            └── dim_fuente
```

**Ventaja:** menos redundancia. **Desventaja:** más JOINs, queries más lentas.

### 2.3 ¿Cuál usar para scraping?

| Contexto | Recomendado |
| :--------- | :------------ |
| Reportes simples (últimos precios, promedios) | **Star schema** ⭐ |
| Data Warehouse corporativo con muchas dimensiones | Star con algunas snowflake |
| Análisis ad-hoc con BI tools (PowerBI, Tableau) | Star schema (más rápido) |

---

## 3. 🔄 SCD (Slowly Changing Dimensions)

📖 **In English:** Slowly Changing Dimensions track attribute changes over time. Type 0 (retain original), Type 1 (overwrite), Type 2 (add new row with versioning), Type 3 (add new attribute for previous value).


Las dimensiones cambian lentamente (nombre de producto, categoría, precio de referencia). Hay que decidir cómo manejar esos cambios históricamente.

### 3.1 SCD Type 0 — No cambiar

```sql
-- El registro original se mantiene para siempre.
-- Sin actualizaciones.
-- Útil para: fechas de creación, IDs asignados.
```

### 3.2 SCD Type 1 — Sobrescribir

```sql
-- UPDATE directo. Se pierde el historial.
UPDATE dim_producto
SET precio_referencia = 150.00
WHERE producto_id = 'P001';

-- Ya no sabés cuál era el precio anterior.
-- Útil para: correcciones de errores, datos que no necesitan historial.
```

### 3.3 SCD Type 2 — Insertar nueva versión ⭐

El estándar para scraping de precios:

```sql
CREATE TABLE dim_producto_scd2 (
    producto_id    VARCHAR(10),
    nombre         VARCHAR(200),
    precio         DECIMAL(10,2),
    fecha_desde    DATETIME2 NOT NULL,    -- cuándo empezó a ser válido
    fecha_hasta    DATETIME2,             -- cuándo dejó de ser válido (NULL = activo)
    activo         BIT DEFAULT 1,          -- 1 = versión actual
    version        INT DEFAULT 1,

    CONSTRAINT pk_dim_producto PRIMARY KEY (producto_id, version)
);

-- MERGE para crear nueva versión cuando cambia el precio
MERGE INTO dim_producto_scd2 AS target
USING (SELECT 'P001' AS producto_id, 150.00 AS precio) AS source
ON target.producto_id = source.producto_id AND target.activo = 1
WHEN MATCHED AND target.precio <> source.precio THEN
    UPDATE SET
        fecha_hasta = GETDATE(),
        activo = 0
OUTPUT
    inserted.producto_id, source.precio, GETDATE(), NULL, 1,
    (SELECT MAX(version) FROM dim_producto_scd2 WHERE producto_id = source.producto_id) + 1
INTO dim_producto_scd2 (producto_id, precio, fecha_desde, fecha_hasta, activo, version);
```

| producto_id | precio | fecha_desde | fecha_hasta | activo | version |
| :------------ | :------: | :------------ | :------------ | :------: | :-------: |
| P001 | 100.00 | 2026-01-01 | 2026-03-15 | 0 | 1 |
| P001 | 120.00 | 2026-03-15 | 2026-06-01 | 0 | 2 |
| P001 | 150.00 | 2026-06-01 | NULL | **1** | 3 |

**Ventaja:** tenés el historial COMPLETO de cambios. Podés consultar "¿cuál era el precio el 1 de abril?"

```sql
-- Precio de P001 en una fecha específica
SELECT precio
FROM dim_producto_scd2
WHERE producto_id = 'P001'
  AND '2026-04-01' BETWEEN fecha_desde AND ISNULL(fecha_hasta, '9999-12-31');
```

### 3.4 SCD Type 3 — Columnas de cambio previo

```sql
ALTER TABLE dim_producto ADD
    precio_actual DECIMAL(10,2),
    precio_anterior DECIMAL(10,2);
```

Solo guarda el cambio inmediatamente anterior. Útil cuando solo necesitás "valor anterior vs actual", no un historial completo.

### 3.5 Tabla de decisión para scraping

| Tipo de dato | SCD recomendado | Por qué |
| :------------- | :---------------- | :-------- |
| Precio de producto | **Type 2** ⭐ | Necesitás historial de cambios |
| Nombre de producto | Type 1 o 2 | Depende si necesitás histórico |
| Categoría | Type 2 | Cambios de categoría afectan análisis |
| URL scrapeada | Type 1 | Solo importa la última |
| Fecha de crawl | **Type 0** | Nunca cambiar, es el hecho mismo |

---

## 4. 📡 CDC (Change Data Capture)

📖 **In English:** Change Data Capture identifies and captures changes made to a database. SQL Server CDC reads the transaction log to detect inserts, updates, and deletes. Use it for incremental data synchronization.


### 4.1 ¿Qué es?

CDC lee el **transaction log** de SQL Server asincrónicamente y registra los cambios (INSERT, UPDATE, DELETE) en tablas de cambios. No requiere triggers.

### 4.2 ¿Por qué usarlo?

| Trigger | CDC |
| :-------- | :---- |
| Síncrono (bloquea la transacción original) | Asíncrono (no afecta al scraper) |
| Se ejecuta en la misma transacción | Lee del log después |
| Añade latencia a cada INSERT | Cero impacto en el INSERT |
| Difícil de escalar | Diseñado para captura de cambios masivos |

### 4.3 Setup básico

```sql
-- Habilitar CDC a nivel de base de datos
EXEC sys.sp_cdc_enable_db;

-- Habilitar CDC en una tabla específica
EXEC sys.sp_cdc_enable_table
    @source_schema = 'dbo',
    @source_name   = 'Productos',
    @role_name     = NULL,       -- NULL = acceso público a los cambios
    @capture_instance = 'dbo_Productos';

-- Leer los cambios desde el último LSN
DECLARE @from_lsn binary(10) = sys.fn_cdc_get_min_lsn('dbo_Productos');
DECLARE @to_lsn binary(10) = sys.fn_cdc_get_max_lsn();

SELECT *
FROM cdc.fn_cdc_get_all_changes_dbo_Productos(@from_lsn, @to_lsn, N'all update old');
```

### 4.4 Patrón: CDC + cola de eventos

```
Scraper INSERT a Productos (tabla operativa)
  └─ SQL Server escribe en el Transaction Log (normal)
     └─ CDC captura el cambio (asíncrono)
        └─ Worker lee cambios cada 30s
           └─ Publica evento a Kafka/Redis
              └─ Microservicios consumen el evento
```

```python
# Worker que lee CDC y publica a Redis
def poll_cdc():
    last_lsn = get_last_processed_lsn()

    while True:
        changes = read_cdc_changes(last_lsn)

        for change in changes:
            event = {
                "operation": change.__$operation,  # 1=DELETE, 2=INSERT, 3=UPDATE
                "producto_id": change.producto_id,
                "precio_nuevo": change.precio,
                "timestamp": datetime.now().isoformat(),
            }
            redis_client.publish("producto:changed", json.dumps(event))

        if changes:
            last_lsn = changes[-1].__$start_lsn
            save_last_processed_lsn(last_lsn)

        time.sleep(30)
```

---

## 5. 📨 Colas de mensajería

📖 **In English:** Message queues decouple producers from consumers. Kafka provides durable, ordered message streams with replay capability. Redis lists provide simple, fast queues for smaller workloads.


### 5.1 Redis (pub/sub + colas)

**Cuándo usarlo:** proyectos chicos, caché + cola simple, ya tenés Redis en el stack.

```python
import redis.asyncio as redis

# Cola simple (RPUSH / BLPOP)
await redis_client.rpush("scraper:queue", json.dumps({"url": "https://..."}))
task = await redis_client.blpop("scraper:queue", timeout=5)

# Pub/Sub
await redis_client.publish("producto:changed", json.dumps(event))
```

**Limitación:** Redis no garantiza entrega. Si un worker crashea después de BLPOP, el mensaje se pierde.

### 5.2 RabbitMQ (AMQP)

**Cuándo usarlo:** necesitás garantías de entrega, routing complejo, múltiples colas.

```python
import aio_pika

async def publish():
    connection = await aio_pika.connect_robust("amqp://guest:guest@localhost/")
    async with connection:
        channel = await connection.channel()
        await channel.default_exchange.publish(
            aio_pika.Message(body=json.dumps(event).encode()),
            routing_key="scraper_queue",
        )

async def consume():
    connection = await aio_pika.connect_robust("amqp://guest:guest@localhost/")
    async with connection:
        channel = await connection.channel()
        queue = await channel.declare_queue("scraper_queue", durable=True)
        async for message in queue:
            async with message.process():
                process_task(json.loads(message.body))
```

**Ventajas:** mensajes persistentes, ACK, dead letter queues, routing flexible.
**Desventaja:** más complejo que Redis.

### 5.3 Kafka (streaming)

**Cuándo usarlo:** alto throughput (miles de msgs/segundo), replay de eventos, múltiples consumidores.

```python
from aiokafka import AIOKafkaProducer, AIOKafkaConsumer

# Producer
producer = AIOKafkaProducer(bootstrap_servers="localhost:9092")
await producer.start()
await producer.send_and_wait("producto-precios", json.dumps(event).encode())
await producer.stop()

# Consumer
consumer = AIOKafkaConsumer("producto-precios", bootstrap_servers="localhost:9092")
await consumer.start()
async for msg in consumer:
    process_event(json.loads(msg.value))
await consumer.stop()
```

### 5.4 ¿Cuál elegir para scraping?

| Situación | Recomendado |
| :---------- | :------------ |
| Cola simple entre scraper y worker | **Redis** ⭐ |
| Necesitás garantía de entrega + routing | RabbitMQ |
| Alto throughput + replay de eventos | Kafka |
| Ya tenés Redis en el stack | Redis |

---

## 6. 🏗️ Data Lake vs Data Warehouse

📖 **In English:** Data Lake stores raw data in native format (S3, HDFS). Data Warehouse stores processed, structured data optimized for analytics (SQL Server, Snowflake). Lakehouse combines both approaches.


### 6.1 Data Lake

Almacena datos **crudos** en formato original (JSON, Parquet, Avro, HTML).

```
/data-lake/
├── raw/
│   ├── boletin-oficial/2026/07/08/scrape_10:00:00.html
│   └── precios/2026/07/08/scrape_10:05:00.json
├── processed/
│   ├── boletin-oficial/parsed.parquet
│   └── precios/normalized.parquet
└── curated/
    ├── dim_producto/
    └── fact_precios/
```

**Herramientas:** S3/MinIO + Spark + Parquet.
**Cuándo usarlo:** cuando necesitás guardar TODO (incluyendo HTMLs originales) para reprocesar después.

### 6.2 Data Warehouse

Almacena datos **modelados** optimizados para consultas analíticas.

```sql
-- Tablas dimensionales + hechos, índices, particionamiento
CREATE TABLE dim_producto (...);
CREATE TABLE fact_precios (...);
CREATE INDEX idx_precios_fecha ON fact_precios(fecha_id);
```

**Herramientas:** SQL Server, Snowflake, BigQuery, Redshift.
**Cuándo usarlo:** cuando los datos ya están procesados y listos para consumir (reportes, dashboards).

### 6.3 Arquitectura combinada (la más común)

```
Scraper → HTML/JSON → Data Lake (S3/MinIO) → ETL/ELT → Data Warehouse (SQL Server) → Dashboards
          (raw, inmutable)                         (modelado, optimizado)
```

El Data Lake guarda los originales (por si necesitás reprocesar). El Data Warehouse tiene los datos listos para consumir.

---

## 7. 🎯 En la entrevista

📖 **In English:** For the interview: explain when to use ETL vs ELT, design a star schema for scraped data, and describe how CDC enables incremental data synchronization without full reloads.


| Decí esto... | Muestra que... |
| :------------- | :--------------- |
| _"Uso SCD Type 2 para precios — así puedo consultar el precio histórico en cualquier fecha."_ | Diseñaste esquemas analíticos |
| _"ELT: vuelco crudo a staging, después dbt transforma a modelo dimensional."_ | Entendés arquitectura moderna de datos |
| _"CDC en lugar de triggers para no bloquear los inserts del scraper."_ | Pensaste en performance |
| _"Redis para cola de trabajo simple, RabbitMQ si necesito garantías."_ | Elegís la herramienta según el problema |
| _"Data Lake para raw HTML, Data Warehouse para datos modelados."_ | Diferenciás almacenamiento crudo vs analítico |

### Preguntas frecuentes

| Pregunta | Respuesta senior |
| :--------- | :----------------- |
| ¿Cómo mantendrías histórico de precios scrapeados? | SCD Type 2: cada vez que el precio cambia, cierro la versión anterior con fecha_hasta y creo una nueva con activo=1. |
| ¿Cómo evitarías que los inserts del scraper bloqueen las consultas analíticas? | READ COMMITTED SNAPSHOT + CDC para captura asíncrona de cambios. Las lecturas no bloquean escrituras. |
| ¿Cómo escalarías la ingesta de 10 fuentes distintas? | Cola de trabajo (Redis/RabbitMQ) + workers asyncio + K8s HPA. Cada fuente produce a la cola, los workers consumen. |
| ¿ETL o ELT para scrapers? | Híbrido: validación Pydantic en el scraper (ETL liviana), vuelco a staging, transformación pesada con SQL/dbt en el motor (ELT). |

---

> **Resumen:** SCD Type 2 + CDC + cola de trabajo + Data Lake/ Warehouse = arquitectura de datos que escala. No necesitás implementar todo el día 1, pero saber qué opciones existen y cuándo usar cada una es lo que diferencia un desarrollador de datos de un arquitecto de datos.

---

## 📖 Technical English — Key Vocabulary

| English | Spanish | Context |
|---------|---------|---------|
| ETL | extraer, transformar, cargar | ETL pipeline (transform before load) |
| ELT | extraer, cargar, transformar | ELT pipeline (transform after load) |
| data warehouse | almacén de datos | data warehouse for analytics |
| data lake | lago de datos | data lake (raw storage) |
| CDC | captura de cambios | Change Data Capture |
| SCD | dimensión de cambio lento | Slowly Changing Dimension |
| dimensional model | modelo dimensional | star schema, fact & dimension tables |
| staging | área temporal | staging table for raw data |
