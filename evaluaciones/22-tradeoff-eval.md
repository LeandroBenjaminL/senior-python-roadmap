# ⚖️ Evaluación: Trade-off Decisions

> **Tipo:** Toma de Decisiones Técnicas
> **Duración estimada:** 30-45 minutos
> **Evalúa:** Capacidad de evaluar opciones, identificar trade-offs, y tomar decisiones justificadas
> **Modalidad:** Para cada escenario, elegí una opción y justificá usando el framework de 6 preguntas.

---

## 📋 Instrucciones

Para cada escenario:

1. **Identificá el problema** (sin esto, no hay decisión)
2. **Listá las opciones** (mínimo 2, todas las viables)
3. **Definí criterios de evaluación** (con pesos relativos)
4. **Elegí y justificá** con trade-offs explícitos
5. **Mencioná cuándo revisitarias** la decisión

**Formato de respuesta recomendado:**

```
Problema: ...
Opciones: A (desc), B (desc), C (desc)
Criterios: perf (30%), tiempo (25%), manto (20%), riesgo (15%), costo (10%)
Evaluación: A gana en X, B gana en Y → elijo A porque X > Y en este contexto
Trade-off: gano X, sacrifico Y, mitigo con Z
Revisión: si pasa W, reevalúo
```

**Criterios de evaluación:**

| Criterio | Peso | Lo que buscamos |
| :--------- | :----: | :---------------- |
| Identificación del problema | 15% | No elegís sin entender qué estás resolviendo |
| Opciones consideradas | 20% | No considerás solo 1 opción ni 10 opciones |
| Criterios explícitos | 20% | Definís cómo evaluás, no elegís por "me parece" |
| Justificación | 25% | Explicás POR QUÉ una opción es mejor QUE LA OTRA |
| Trade-offs | 20% | Reconocés lo que sacrificás y proponés mitigaciones |

---

## 📝 Escenario 1: La DB del scraper

### Contexto

Estás diseñando un sistema de scraping que procesa ~50 fuentes, ~10,000 registros/día, ~10 GB de datos/mes. El equipo es de 3 personas, todas con experiencia en PostgreSQL. La empresa actualmente tiene licencias de SQL Server pero nadie en el equipo lo conoce bien.

**Requerimientos:**

- Almacenar datos semi-estructurados (cada fuente tiene schema distinto)
- Consultas analíticas frecuentes (reportes semanales)
- SCD2 para trackear cambios de precios/estados
- Ejecución de MERGE/UPSERT diarios
- Presupuesto ajustado (empresa chica)

### Opciones

| Opción | Descripción |
| :------- | :------------ |
| **A — SQL Server** | Usar las licencias existentes. Migración del equipo a T-SQL. |
| **B — PostgreSQL** | Open source. Equipo ya lo conoce. Menos features empresariales. |
| **C — SQLite** | Sin servidor, archivo local. Simple pero sin concurrencia. |

### Tu decisión

Elegí una opción y justificá con el framework completo.

*Pensá antes de leer la resolución.*

<details>
<summary>🔍 Resolución posible</summary>

### Análisis

**Problema:** Necesito una DB que maneje datos semi-estructurados, permita consultas analíticas, SCD2/MERGE, y sea mantenible por un equipo de 3 personas.

**Opciones viables:** A (SQL Server), B (PostgreSQL). C (SQLite) se descarta por falta de concurrencia y features analíticos.

**Criterios:**

- Tiempo de aprendizaje del equipo (30%) — PostgreSQL gana
- Features necesarias (MERGE, SCD2, JSON) (25%) — Ambos
- Costo operativo (20%) — PostgreSQL gana
- Performance esperada (15%) — Similares para el volumen
- Licencias (10%) — SQL Server ya está pago

**Evaluación:**

- PostgreSQL gana en: tiempo de aprendizaje (equipo ya lo conoce), costo operativo (sin licencias)
- SQL Server gana en: features empresariales (Always On, CDC), licencias ya pagas
- Empate en: features para scraping (ambos tienen MERGE, JSON, window functions)

**Decisión:** **PostgreSQL.** El factor decisivo es que el equipo ya lo conoce, lo que reduce el tiempo de onboarding y el riesgo de errores operativos. El ahorro en licencias no es el factor principal (la licencia ya está paga), pero es un bonus.

**Trade-off:** Ganamos velocidad de desarrollo (equipo productivo desde el día 1) y menor riesgo operativo. Sacrificamos features de SQL Server como Always On Availability Groups y Change Data Capture.

**Mitigación:** Si en el futuro necesitamos alta disponibilidad, PostgreSQL tiene opciones (Patroni, repmgr, streaming replication). Si necesitamos CDC, Debezium lo cubre.

**Revisión:** Cuando el sistema escale a 100M+ registros o requiera alta disponibilidad con failover automático, reevaluamos SQL Server o soluciones cloud (RDS, Aurora).
</details>

---

## 📝 Escenario 2: Worker count

### Contexto

Un scraper procesa ~50,000 URLs/día. Cada URL tarda ~2 segundos en descargar y ~50ms en parsear. Tenés 4 CPUs disponibles. El scraper corre en una sola máquina.

Actualmente usás 4 workers paralelos. Cada worker hace:

1. GET a la URL (I/O bound, ~2s)
2. Parsear HTML (CPU-light, ~50ms)
3. INSERT en DB (I/O bound, ~10ms)

Te preguntás si deberías aumentar los workers para ser más rápido.

### Opciones

| Opción | Descripción |
| :------- | :------------ |
| **A — 4 workers** | Mantener los actuales. Una por core. |
| **B — 8 workers** | El doble de workers, mismo hardware. |
| **C — 100 workers** | Muchos workers asíncronos (cambiar a asyncio). |

### Tu decisión

¿Cuántos workers usarías? ¿Por qué? ¿Qué medirías para decidir?

<details>
<summary>🔍 Resolución posible</summary>

### Análisis

**Problema:** Optimizar throughput del scraper sin degradar performance.

**Datos clave:**

- Cada URL: 2s I/O (HTTP) + 50ms CPU (parse) + 10ms I/O (DB)
- Con 4 workers: cada worker usa ~50ms CPU de cada 2s totales
- CPU util: 4 workers × 50ms / 2,000ms = ~10% de un core → **CPU idle ~90%**
- Cuello de botella actual: I/O (esperando HTTP response y DB), NO CPU

**Evaluación:**

- **Opción A (4):** Infrautiliza CPU. Puede ser más lento de lo necesario.
- **Opción B (8):** Mejor uso de CPU. Como el bottleneck es I/O, más workers = más requests concurrentes sin saturar CPU (cada worker usa CPU solo 50ms de cada 2s = 2.5% de un core. 8 workers = 20% de un core. Sobrado.)
- **Opción C (100):** Probablemente sature la DB (pool de conexiones), la red, o rate limiting de las fuentes externas. Además, threading en Python tiene GIL para CPU, pero como es I/O bound, el GIL no es problema — el problema es el contexto switching y recursos del sistema.

**Decisión:** **Opción B (8 workers).** El bottleneck es I/O, más workers = más concurrencia = más throughput. No satura CPU porque el CPU time por request es mínimo. 8 es un número conservador que no sobrecarga la DB ni las fuentes externas.

**¿Cómo validar?** Monitorear:

- CPU usage (esperado: < 50%)
- DB connection pool usage
- HTTP error rate (por rate limiting de fuentes)
- Throughput (URLs/minuto)

Si el throughput no mejora con 8, el bottleneck puede estar en otro lado (red, DB) y agregar más workers no ayuda.

**Trade-off:** Más workers = más carga en DB y fuentes externas. Riesgo de rate limiting o saturación de DB. Mitigo monitoreando tasas de error y retrocediendo si es necesario.

**Revisión:** Si agregamos más fuentes o el throughput baja, revisamos la arquitectura (workers distribuidos, colas de mensajes).
</details>

---

## 📝 Escenario 3: Formato de almacenamiento

### Contexto

Estás rediseñando el almacenamiento de datos scrapeados. Actualmente guardás cada campo en una columna separada (`Titulo`, `Precio`, `Fecha`, etc.). El problema: cada nueva fuente requiere ALTER TABLE para agregar columnas, y algunas fuentes tienen 50+ campos.

### Opciones

| Opción | Descripción |
| :------- | :------------ |
| **A — Tabla normalizada por fuente** | Una tabla por fuente, columnas tipadas. |
| **B — JSON en columna NVARCHAR** | Todo el dato en una columna JSON. Un schema table por fuente (vista). |
| **C — EAV (Entity-Attribute-Value)** | Tabla genérica: ScrapeId, Campo, Valor. |
| **D — Híbrido** | Columnas comunes tipadas + JSON para datos variables. |

### Tu decisión

Elegí la opción que mejor balancee flexibilidad, performance y mantenibilidad.

<details>
<summary>🔍 Resolución posible</summary>

### Análisis

**Problema:** Almacenar datos de estructura variable sin requerir ALTER TABLE constante.

**Evaluación por criterios:**

| Criterio | A (por fuente) | B (JSON) | C (EAV) | D (Híbrido) |
| :--------- | :--------------: | :--------: | :--------: | :------------: |
| Flexibilidad | ❌ Baja | ✅ Alta | ✅ Muy alta | ✅ Alta |
| Performance queries | ✅ Alta | 🟡 Media | ❌ Baja | ✅ Alta |
| Tipado fuerte | ✅ Sí | ❌ No | 🟡 Parcial | ✅ Sí |
| Mantenibilidad | ❌ Muchas tablas | ✅ Simple | ❌ Queries complejas | 🟡 Balanceada |
| Evolución | ❌ ALTER TABLE | ✅ Sin cambios | ✅ Sin cambios | ✅ Sin cambios |

**Decisión:** **Opción D — Híbrido.** Columnas comunes tipadas (url, fecha, fuente_id, estado, etc.) + columna JSON para los datos específicos de cada fuente.

**Justificación:**

- Las columnas comunes (fecha, url, estado, checksum) se usan en el 90% de las queries y necesitan estar tipadas e indexadas
- Los datos específicos van en JSON — flexibles, sin ALTER TABLE, y SQL Server soporta queries JSON para cuando necesites extraer campos

**Trade-off:** Ganamos flexibilidad (nuevas fuentes sin ALTER TABLE) y performance (índices en columnas comunes). Sacrificamos tipado fuerte en los datos variables. Mitigamos con validación en la capa de aplicación y vistas materializadas para los campos que necesiten ser consultados frecuentemente.

**Revisión:** Si las queries sobre JSON se vuelven muy frecuentes y lentas, evaluamos migrar los campos más consultados a columnas dedicadas.
</details>

---

## 📊 Rúbrica de autoevaluación

| Nivel | Señales |
| :------ | :-------- |
| 🟢 **Senior** | Justifica con criterios explícitos y pesos, menciona trade-offs, propone mitigaciones, identifica cuándo revisitear |
| 🟡 **Mid** | Elige bien pero justifica con "me parece" o "es mejor", no menciona trade-offs claramente |
| 🔴 **Junior** | Elige sin justificar, o elige la primera opción que se le ocurre sin considerar alternativas |

---

*Esta evaluación complementa la teoría de Trade-off Analysis (19-tradeoff-analysis.md).*
