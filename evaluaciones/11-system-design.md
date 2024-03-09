# 📝 Evaluación 4 — System Design & Distributed Systems

> **Temas:** CAP, sharding, caching, rate limiting, patrones de arquitectura, framework de 7 pasos
> **Semana:** 14-15
> **Tiempo:** 45 min
> **Puntaje total:** 100 pts
> **Reglas:** Sin AI, sin Google, sin apuntes

---

## Instrucciones

- **45 minutos** exactos con timer
- Sin ayuda externa
- Respondé en documento aparte

---

## 1. Verdadero/Falso (16 pts — 4 pts c/u)

**1.1** En CAP Theorem, siempre se eligen dos de tres: Consistency, Availability, y Partition Tolerance. La mayoría de los sistemas distribuidos eligen CP.
V / F — Justificación:

**1.2** Consistent Hashing es mejor que hash-based tradicional (key % N) porque cuando agregás o sacás un nodo, solo una fracción de las keys se reubica.
V / F — Justificación:

**1.3** En un sistema de caché con patrón Cache-Aside, si un dato no está en caché, la aplicación lo lee de la base de datos, lo escribe en caché, y lo devuelve.
V / F — Justificación:

**1.4** Un Event-Driven Architecture siempre tiene menor latencia que una arquitectura síncrona porque los eventos se procesan en paralelo.
V / F — Justificación:

---

## 2. Multiple Choice (20 pts — 5 pts c/u)

**2.1** ¿Cuál es la principal desventaja de CQRS (Command Query Responsibility Segregation)?

- a) Mayor latencia en las lecturas
- b) Mayor complejidad operativa (dos modelos de datos, dos esquemas de almacenamiento, consistencia eventual entre ambos)
- c) No soporta writes concurrentes
- d) Solo funciona con bases de datos NoSQL

**2.2** En el patrón Saga (coreografía), ¿cómo se maneja un fallo en el paso 3 de 5?

- a) Se reintenta el paso 3 hasta que funcione
- b) Cada paso previo ejecuta su compensating action para deshacer el cambio
- c) La saga completa se aborta y los datos quedan inconsistentes
- d) Se notifica al administrador para que intervenga manualmente

**2.3** El Outbox Pattern resuelve qué problema?

- a) Cómo cachear datos sin invalidación compleja
- b) Cómo garantizar que un evento se publique si y solo si la transacción de base de datos se completó
- c) Cómo distribuir mensajes a múltiples consumidores
- d) Cómo evitar que el event loop se bloquee

**2.4** En un sistema de rate limiting con Sliding Window Counter, ¿qué estructura de datos de Redis se usa típicamente?

- a) Strings con INCR + EXPIRE
- b) Sorted Sets con ZREMRANGEBYSCORE + ZCARD
- c) Lists con LPUSH + LTRIM
- d) Hashes con HINCRBY

---

## 3. Pregunta de diseño (45 min + 30 pts)

**Problema:** Diseñá un **URL shortener** (ej: bit.ly) que acorte 100M URLs por año.

Usá el framework de 7 pasos y asegurate de cubrir:

| Paso | Puntos |
|:-----|:------:|
| Requerimientos (funcionales + no funcionales) | 5 |
| Estimación de escala (QPS, storage, bandwidth) | 5 |
| Data model + API | 5 |
| High-level architecture (componentes, flujo) | 5 |
| Deep dive: cómo generás URLs cortas únicas (hash, base62, ID) | 5 |
| Deep dive: cómo manejás redirección (301 vs 302, CDN) | 5 |
| Trade-offs (alternativas, qué sacrificás) | 5 |

Escribí tu respuesta en texto plano o con diagramas ASCII. Máximo 500 palabras.

---

## 4. Pregunta conceptual (20 pts)

**"Comprar Event-Driven Architecture vs Request-Driven. Explicá cuándo usarías cada una en un sistema de scraping. Dá un ejemplo concreto de cada una y mencioná trade-offs (latencia, complejidad, escalabilidad, debugging)."**

---

## 5. Matching (14 pts — 2 pts c/u)

Uní cada patrón con su descripción:

| Patrón | Descripción |
|:-------|:------------|
| A. Circuit Breaker | 1. Aislar componentes para que un fallo en uno no afecte a los otros |
| B. Bulkhead | 2. El productor se frena si el consumidor no puede seguir el ritmo |
| C. Backpressure | 3. Después de N fallos, dejar de llamar al servicio y responder fallback |
| D. Cache Stampede | 4. Separar el modelo de lectura del modelo de escritura |
| E. CQRS | 5. Muchos requests intentan regenerar la misma clave de caché a la vez |
| F. Outbox | 6. Garantizar que un evento se publique solo si la DB tx fue exitosa |
| G. Thundering Herd | 7. Mismo concepto que Cache Stampede en sistemas distribuidos |

Respuestas: A-**, B-**, C-**, D-**, E-**, F-**, G-__

---

## 6. Clave de respuestas

### 1. V/F

**1.1** **Falso.** En la práctica, las particiones de red siempre pueden ocurrir, así que no podés elegir "CA" (no tolerar particiones no es opcional en un sistema distribuido). La elección real es entre CP y AP cuando hay partición. Y con PACELC, también elegís entre latencia y consistencia cuando NO hay partición.

**1.2** **Verdadero.** Consistent Hashing mapea nodos y keys en un anillo. Cuando agregás un nodo, solo las keys que hashean a su rango inmediato se reubican. En hash tradicional (key % N), agregar un nodo reubica ~1/N de todas las keys.

**1.3** **Verdadero.** Cache-Aside: la aplicación checkea caché. Si miss → lee de DB → escribe en caché → devuelve. La caché no sabe nada de la DB. La aplicación orquesta.

**1.4** **Falso.** Event-Driven architecture AGREGAR latencia porque el mensaje pasa por una cola/bróker. La ventaja no es latencia sino desacoplamiento, resiliencia, y escalabilidad. Sync (REST directo) es más rápido pero más acoplado.

### 2. Multiple Choice

**2.1: b.** CQRS agrega complejidad: dos modelos, posible consistencia eventual (si hay replicación lenta entre write y read models), más código, más monitoreo. No se justifica si no hay necesidad real de separar reads y writes.

**2.2: b.** En coreografía, cada servicio sabe qué compensating action ejecutar si falla. Así, si el paso 3 falla, los pasos previos ejecutan su compensación para volver al estado inicial.

**2.3: b.** Outbox pattern asegura que el evento se publique solo si la DB se actualizó — ambas operaciones están en la misma transacción DB. Resuelve el dual-write problem.

**2.4: b.** Sorted Sets en Redis con ZREMRANGEBYSCORE (limpiar ventana) + ZCARD (contar elementos) es la implementación típica de Sliding Window Counter.

### 3. Diseño - URL Shortener (respuesta modelo breve)

**Requerimientos:** Acortar URLs, redirigir a original, estadísticas básicas, 100M URLs/año.

**Escala:** ~3 QPS writes, ~300 QPS reads (asumiendo 100 reads por write). Storage: 100M * 500 bytes ≈ 50GB/año.

**Data model:** `links(id, short_key, original_url, created_at, expires_at)`. API: `POST /shorten {url} → {short_key}`, `GET /{short_key} → 301 redirect`.

**Architecture:** API Gateway → App Server → DB (PostgreSQL con índice en short_key). Cache Redis para reads populares.

**Generación de keys:** Base62 (a-z, A-Z, 0-9) con 7 chars = 62⁷ ≈ 3.5 billones de combinaciones. Usar ID autoincremental + base62 encode para evitar colisiones y permitir decode rápido.

**Redirección:** 301 (permanente) para URLs estables, 302 (temporal) si los destinos pueden cambiar. Usar CDN (CloudFront/Cloudflare) para cachear redirects en edge locations.

**Trade-offs:** Base62 con ID secuencial vs hash (MD5). ID es más simple y evita colisiones, pero revela el orden de creación. Hash no revela orden pero requiere manejo de colisiones (con salt + re-hash). Elegí ID + base62 por simplicidad, asumiendo que revelar el orden no es problema de seguridad.

### 4. Conceptual

**EDA:** Scraper produce eventos (raw HTML) → Kafka → Parser → Kafka → Inserter. Ventajas: desacoplamiento, cada servicio escala independientemente, múltiples consumidores (parse, archivar, monitorear). Desventajas: mayor latencia (cola), debugging más difícil (follow the event), más infra.

**Request-Driven (REST síncrono):** API recibe URL → scraper → parser → inserter → responde. Ventajas: simple, baja latencia, fácil debugging (ver el request completo). Desventajas: acoplado, si un componente falla todo falla, no escala independientemente.

**Cuándo:** EDA para sistemas grandes (>1M URLs/día), múltiples consumidores, necesidad de resiliencia. Request-driven para sistemas chicos, prototipos, equipos chicos.

### 5. Matching

A-3, B-1, C-2, D-5, E-4, F-6, G-7

---

## 📊 Auto-evaluación

| Sección | Puntos | Tu puntaje |
|:--------|:------:|:----------:|
| 1. V/F justificado | 16 | /16 |
| 2. Multiple Choice | 20 | /20 |
| 3. Diseño | 30 | /30 |
| 4. Conceptual | 20 | /20 |
| 5. Matching | 14 | /14 |
| **Total** | **100** | **/100** |

---

---

## 🇬🇧 English Section

Answer in English: Explain the CAP theorem and its trade-offs. What is consistent hashing and why is it useful for distributed caches? Compare cache-aside vs write-through caching strategies.
