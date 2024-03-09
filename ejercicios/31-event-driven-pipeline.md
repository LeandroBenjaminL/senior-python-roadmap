# 🔄 Ejercicio: Diseñar un Pipeline Event-Driven con Saga

> **Tipo:** System Design + EDA + Saga
> **Duración estimada:** 40-50 minutos
> **Objetivo:** Diseñar un pipeline de scraping event-driven con manejo de fallos vía Saga

---

## 📋 Consigna

Tenés que diseñar un **pipeline de scraping event-driven** que procese datos de 200 fuentes externas. Los datos pasan por varias etapas antes de estar disponibles para consulta.

### Requerimientos

1. **Scrapear** 200 fuentes (HTML, JSON, PDF)
2. **Validar** los datos contra un schema conocido
3. **Transformar** los datos a un formato unificado
4. **Almacenar** en SQL Server
5. **Publicar** los resultados para que otros servicios los consuman

### Restricciones

- Cada fuente se scrapea con frecuencia diferente (6h, 12h, 24h)
- Una fuente fallando NO debe afectar a las otras
- Los datos NO deben perderse (incluso si un servicio crashea)
- Si una etapa falla, las anteriores deben compensarse
- El sistema debe escalar a 500+ fuentes en 6 meses

### Tu tarea

Diseñá el pipeline completo:

1. **Diagrama de arquitectura** (describilo en texto)
2. **Topics de Kafka / exchanges de RabbitMQ** que usarías
3. **Estrategia de particionado** (cómo distribuir las 200 fuentes)
4. **Saga pattern** — diseñá la saga para el pipeline
5. **Idempotencia** — cómo garantizás que cada mensaje se procese una sola vez
6. **DLQ** — qué va a DLQ y qué se reintenta

---

## 🧠 Resolución de ejemplo

<details>
<summary>📋 Ver diseño de ejemplo</summary>

### 1. Arquitectura

```text
Scheduler ──▶ Topic: scraping.jobs ──▶ Worker Pool (consumer group)
                                           │
                                           ▼
                                    Topic: scraping.raw_data
                                           │
                    ┌──────────────────────┼──────────────────────┐
                    ▼                      ▼                      ▼
         Consumer: validador     Consumer: transformador   Consumer: detector cambios
                    │                      │                      │
                    ▼                      ▼                      ▼
         Topic: scraping.validated   Topic: scraping.transformed  Topic: scraping.alerts
                    │                      │
                    ▼                      ▼
         Consumer: store (DB)       Consumer: publisher (API)
```

### 2. Topics

| Topic | Partitions | Retención | Key |
| :------ | :----------- | :---------- | :---- |
| `scraping.jobs` | 20 | 7 días | `fuente_id` → mismo orden por fuente |
| `scraping.raw_data` | 20 | 7 días | `fuente_id` |
| `scraping.validated` | 10 | 30 días | `checksum` |
| `scraping.transformed` | 10 | 30 días | `checksum` |
| `scraping.alerts` | 5 | 90 días | `fuente_id` |
| `scraping.dlq` | 3 | 90 días | N/A |

### 3. Particionado

- 200 fuentes, 20 partitions → ~10 fuentes por partition
- Key = `fuente_id` (misma fuente = misma partition = orden garantizado)
- Si una fuente produce más que las otras, es una hot partition
  - Mitigación: monitorear consumer lag, aumentar partitions si es necesario

### 4. Saga

```text
Saga: procesar_fuente(fuente_id)

1. DOWNLOAD → descargar HTML/JSON
   Compensación: ninguna (aún no se hizo nada irreversible)
   
2. VALIDATE → validar estructura contra schema
   Compensación: marcar como "estructura inválida"
   Si falla: DLQ + alerta
   
3. TRANSFORM → transformar a formato unificado
   Compensación: deshacer transformación (no aplica, es pura transformación)
   
4. STORE → insertar en DB (MERGE)
   Compensación: eliminar de DB si es necesario (INSERT → DELETE)
   Si falla: retry 3 veces, luego DLQ
   
5. PUBLISH → publicar resultado a otros servicios
   Compensación: evento de "unpublish" (no siempre necesaria)
   Si falla: evento se pierde, pero datos están en DB
```

### 5. Idempotencia

- Cada mensaje lleva un `event_id` (UUID)
- El validador usa `checksum` del contenido como idempotency key
- El store usa MERGE (si ya existe por url + checksum, no inserta)
- El publisher usa idempotency key en el header HTTP
- Redis set con TTL de 24h para event_ids ya procesados

### 6. DLQ

**Errores → Retry (hasta 3, backoff exponencial):**

- Timeout de conexión a fuente externa
- Timeout de DB
- Rate limiting (HTTP 429)

**Errores → DLQ (inmediato):**

- Schema inválido (la fuente cambió su estructura)
- Dato corrupto (JSON mal formado)
- Violación de regla de negocio

**Monitoreo:** si DLQ > 10 eventos en 1 hora → alerta al equipo
</details>

---

*Este ejercicio complementa la teoría de Event-Driven Architecture y Distributed Systems Deep.*
