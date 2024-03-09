# 🗂️ Data Modeling — Modelado de datos para Senior

> Un Senior no solo escribe queries — **diseña schemas que evolucionan, escalan, y modelan el negocio correctamente**. El modelado de datos es la skill que separa al que "sabe SQL" del que diseña sistemas de datos que duran años.
>
> **Peso en entrevista:** 🟡 Medio. No es la pregunta principal, pero cuando modelás mal en system design, se nota.

---

## 📖 Tabla de contenidos

| # | Sección | Qué te llevás |
| --- | --------- | --------------- |
| 1 | Fundamentos | Conceptual, lógico, físico |
| 2 | Normalización | Hasta dónde, cuándo desnormalizar |
| 3 | Modelado para scraping | Schemas que evolucionan con las fuentes |
| 4 | SCD — Slowly Changing Dimensions | Tipos y cuándo usar cada uno |
| 5 | Modelado temporal | Datos con vigencia, versionado de registros |
| 6 | IDs y claves | Naturales vs sucedáneas, compuestas, UUIDs |
| 7 | Relaciones | 1:1, 1:N, N:N — cuándo cada una |
| 8 | Particionado e indexación para data | Cómo diseñar para performance |
| 9 | Modelado para evolución | Schemas que cambian sin dolor |
| 10 | En la entrevista | Cómo diseñar schemas como Senior |

---

## 1. 🧱 Fundamentos — Los 3 niveles

📖 **In English:** Data modeling has three levels: conceptual (business entities), logical (entities + relationships), physical (actual tables, columns, indexes).

### 1.1 Conceptual

El modelo conceptual es el que entiende el negocio. No tiene SQL, no tiene tipos de datos.

```text
[Fuente] ──── tiene ────▶ [Scrape]
  │                        │
  ▼                        ▼
[tipo: boletín,           [fecha, estado, datos]
 noticias, ...]
```

### 1.2 Lógico

Agregá atributos, relaciones, cardinalidad. Todavía sin SQL.

```text
Fuente (id, nombre, url, tipo, frecuencia, activa, created_at)
  │ 1
  ├── Scrape (id, fuente_id, fecha_ejecucion, estado, registros_obtenidos, duracion, error_msg)
  │   N
  │
  └── ConfigParser (id, fuente_id, selector, campo, activo)
      N
```

### 1.3 Físico

```sql
CREATE TABLE Fuente (
    Id INT IDENTITY(1,1) PRIMARY KEY,
    Nombre NVARCHAR(200) NOT NULL,
    Url NVARCHAR(2000) NOT NULL,
    Tipo NVARCHAR(50) NOT NULL,
    Frecuencia INT NOT NULL, -- minutos entre scrapes
    Activa BIT NOT NULL DEFAULT 1,
    CreatedAt DATETIME2 NOT NULL DEFAULT GETUTCDATE()
);

CREATE TABLE Scrape (
    Id BIGINT IDENTITY(1,1) PRIMARY KEY,
    FuenteId INT NOT NULL REFERENCES Fuente(Id),
    FechaEjecucion DATETIME2 NOT NULL,
    Estado NVARCHAR(50) NOT NULL, -- success, failed, partial
    RegistrosObtenidos INT NOT NULL DEFAULT 0,
    Duracion INT, -- segundos
    ErrorMsg NVARCHAR(MAX),
    CreatedAt DATETIME2 NOT NULL DEFAULT GETUTCDATE()
);
```

---

## 2. 📐 Normalización — Hasta dónde y cuándo desnormalizar

📖 **In English:** Normalization eliminates redundancy. Denormalization optimizes for read performance. Senior engineers know when each applies.

### 2.1 Formas normales (lo que un Senior recuerda)

```text
1NF — Cada celda tiene un solo valor. Sin listas separadas por comas en una columna.
2NF — 1NF + cada columna no-key depende de TODA la primary key, no de parte.
3NF — 2NF + cada columna no-key depende DIRECTAMENTE de la primary key, no de otra columna.

En la práctica: llegá a 3NF salvo que tengas una razón MUY específica para no hacerlo.
```

### 2.2 Cuándo desnormalizar

| Situación | Desnormalizar |
| :---------- | :-------------- |
| **Read-heavy, write-rare** | Datos scrapeados que se leen mucho pero no se actualizan |
| **Reporting / analytics** | Tablas pre-agregadas para dashboards |
| **Latencia crítica** | JOINs evitables en hot path |
| **Cache natural** | Datos que cambian poco pero se leen mucho |

### 2.3 Ejemplo: scraping

```sql
-- Normalizado (3NF)
CREATE TABLE ScrapeDato (
    Id BIGINT IDENTITY(1,1) PRIMARY KEY,
    ScrapeId BIGINT NOT NULL REFERENCES Scrape(Id),
    FuenteId INT NOT NULL REFERENCES Fuente(Id), -- datos duplicados
    Campo NVARCHAR(100) NOT NULL,
    Valor NVARCHAR(MAX)
);

-- Desnormalizado (para reporting)
CREATE TABLE ScrapeResumen (
    Id BIGINT IDENTITY(1,1) PRIMARY KEY,
    FuenteId INT NOT NULL,
    FuenteNombre NVARCHAR(200) NOT NULL,  -- denormalizado
    FechaScrape DATETIME2 NOT NULL,
    CantidadRegistros INT NOT NULL,
    Duracion INT,
    Estado NVARCHAR(50) NOT NULL
);
```

---

## 3. 🕸️ Modelado para scraping

📖 **In English:** Scraping data is semi-structured, variable, and evolves over time. Your schema must handle this without constant ALTER TABLE.

### 3.1 El problema del scraping

Cada fuente scrapeada puede tener estructura distinta. Si creás una columna por campo, terminás con ALTER TABLE cada vez que una fuente cambia.

```text
Fuente A: { nombre, precio, stock }
Fuente B: { titulo, fecha, autor, contenido, url }
Fuente C: { numero_boletin, fecha_publicacion, pdf_url, paginas }
```

### 3.2 Soluciones

```text
Opción 1 — EAV (Entity-Attribute-Value)
  Tabla: ScrapeDato (ScrapeId, Campo, Valor)
  ✅ Flexible (cualquier estructura)
  ❌ Queries complejas, sin tipos, lento

Opción 2 — JSON column
  Tabla: ScrapeResultado (ScrapeId, Datos JSON)
  ✅ Flexible, tipos nativos en SQL Server (JSON functions)
  ❌ No podés indexar campos individuales fácilmente

Opción 3 — Schema por fuente + tabla común
  - ScrapeDatoComun (fecha, url, status)
  - ScrapeDato_FuenteA (campos específicos de fuente A)
  - ScrapeDato_FuenteB (campos específicos de fuente B)
  ✅ Tipado fuerte, performance
  ❌ Nuevas tablas por fuente, JOINs más complejos
```

### 3.3 Recomendación para el stack

```sql
-- Balance entre flexibilidad y performance

-- 1. Tabla común para metadatos del scrape
CREATE TABLE ScrapeResultado (
    Id BIGINT IDENTITY(1,1) PRIMARY KEY,
    ScrapeId BIGINT NOT NULL REFERENCES Scrape(Id),
    UrlScrapeada NVARCHAR(2000) NOT NULL,
    FechaObtencion DATETIME2 NOT NULL,
    Checksum_hash AS HASHBYTES('SHA2_256', UrlScrapeada) PERSISTED,
    Datos NVARCHAR(MAX) NULL, -- JSON con la estructura completa
    CreatedAt DATETIME2 NOT NULL DEFAULT GETUTCDATE()
);

-- 2. Tabla específica para datos estructurados que necesitás indexar
CREATE TABLE ScrapeDatoEstructurado (
    Id BIGINT IDENTITY(1,1) PRIMARY KEY,
    ScrapeResultadoId BIGINT NOT NULL,
    FuenteId INT NOT NULL,
    Campo NVARCHAR(100) NOT NULL,
    Valor NVARCHAR(4000),
    ValorFecha DATETIME2 NULL,  -- para fechas parseables
    ValorNumerico DECIMAL(18,4) NULL,  -- para números parseables
    CreatedAt DATETIME2 NOT NULL DEFAULT GETUTCDATE()
);
```

---

## 4. 🔄 SCD — Slowly Changing Dimensions

📖 **In English:** Slowly Changing Dimensions track how data changes over time. Type 1 overwrites, Type 2 creates history, Type 3 tracks limited history.

### 4.1 Los 3 tipos principales

| Tipo | Qué hace | Cuándo |
| :----- | :--------- | :------- |
| **SCD 1** | Sobreescribe el valor anterior | No necesitás histórico |
| **SCD 2** | Agrega una nueva fila con vigencia desde/hasta | Necesitás histórico completo |
| **SCD 3** | Agrega columna "anterior" | Solo necesitás el valor previo |

### 4.2 SCD 2 en scraping

Para scrapers que trackean cambios de precio, estado, o cualquier campo que cambie:

```sql
CREATE TABLE PrecioProducto (
    Id BIGINT IDENTITY(1,1) PRIMARY KEY,
    ProductoId INT NOT NULL,
    Precio DECIMAL(18,2) NOT NULL,
    FuenteId INT NOT NULL,
    VigenteDesde DATETIME2 NOT NULL,
    VigenteHasta DATETIME2 NULL,  -- NULL = registro actual
    Activo AS CASE WHEN VigenteHasta IS NULL THEN 1 ELSE 0 END,
    CreatedAt DATETIME2 NOT NULL DEFAULT GETUTCDATE()
);

-- Query para obtener precio actual de un producto
SELECT Precio FROM PrecioProducto
WHERE ProductoId = @ProductoId
  AND VigenteHasta IS NULL;

-- Query para obtener precio en una fecha específica
SELECT Precio FROM PrecioProducto
WHERE ProductoId = @ProductoId
  AND @Fecha BETWEEN VigenteDesde AND ISNULL(VigenteHasta, '9999-12-31');
```

### 4.3 El MERGE para SCD 2

```sql
MERGE PrecioProducto AS target
USING (SELECT @ProductoId AS ProductoId, @Precio AS Precio, @FuenteId AS FuenteId) AS source
ON target.ProductoId = source.ProductoId AND target.Activo = 1

WHEN MATCHED AND target.Precio != source.Precio THEN
    UPDATE SET VigenteHasta = GETUTCDATE()

WHEN NOT MATCHED THEN
    INSERT (ProductoId, Precio, FuenteId, VigenteDesde, VigenteHasta)
    VALUES (source.ProductoId, source.Precio, source.FuenteId, GETUTCDATE(), NULL)

WHEN MATCHED AND target.Precio = source.Precio THEN
    -- No hacer nada
    UPDATE SET VigenteHasta = VigenteHasta;
```

**Pero esperá — ese MERGE cierra el registro activo y no inserta el nuevo.** Necesitás dos pasos:

```sql
-- Paso 1: Cerrar el registro activo si el precio cambió
UPDATE PrecioProducto
SET VigenteHasta = GETUTCDATE()
WHERE ProductoId = @ProductoId
  AND Activo = 1
  AND Precio != @Precio;

-- Paso 2: Insertar el nuevo registro (solo si cambió)
IF @@ROWCOUNT > 0
    INSERT INTO PrecioProducto (ProductoId, Precio, FuenteId, VigenteDesde)
    VALUES (@ProductoId, @Precio, @FuenteId, GETUTCDATE());
```

---

## 5. ⏳ Modelado temporal

📖 **In English:** Temporal data tracks when facts are true. In scraping, temporal modeling handles data versioning, effective dating, and change tracking.

### 5.1 Tipos de tiempo

```text
Tiempo de transacción:           Tiempo de validez:
  Cuando el scraper corrió         Cuando el dato es verdad en el mundo real

ScrapeResultado:                    PrecioProducto:
  CreatedAt: 2024-07-15 10:00        VigenteDesde: 2024-07-10
  ↓                                 VigenteHasta: 2024-07-15
  El scraper corrió a las 10         El precio fue válido del 10 al 15
```

### 5.2 Tabla con bitemporada

Para sistemas que necesitan ambas dimensiones:

```sql
CREATE TABLE PrecioBitemporal (
    Id BIGINT IDENTITY(1,1) PRIMARY KEY,
    ProductoId INT NOT NULL,
    Precio DECIMAL(18,2) NOT NULL,
    -- Tiempo de validez (cuándo fue verdad en el mundo real)
    VigenteDesde DATE NOT NULL,
    VigenteHasta DATE NOT NULL DEFAULT '9999-12-31',
    -- Tiempo de transacción (cuándo lo supimos)
    RegistradoDesde DATETIME2 NOT NULL DEFAULT GETUTCDATE(),
    RegistradoHasta DATETIME2 NOT NULL DEFAULT '9999-12-31',
    Activo AS CASE WHEN VigenteHasta = '9999-12-31'
                    AND RegistradoHasta = '9999-12-31'
                   THEN 1 ELSE 0 END
);
```

---

## 6. 🔑 IDs y claves

📖 **In English:** Choosing the right key strategy is a foundational decision. Natural vs surrogate, integer vs UUID, single vs composite.

### 6.1 Naturales vs Sucedáneas

| Tipo | Ejemplo | Pros | Contras |
|:-----|:--------|:-----|:--------|
| **Natural** | CUIT, email, URL | Significativo, no requiere JOIN | Cambia, puede ser largo |
| **Sucedánea** | `INT IDENTITY(1,1)` | Estable, chica, rápida | No significativa, requiere JOIN |

### 6.2 Para scraping

```sql
-- Clave natural: la URL scrapeada + fecha
-- No podés usar URL como PK (muy larga, puede cambiar)
-- Usá sucedánea + unique constraint + hash

-- Clave sucedánea (recomendado)
CREATE TABLE ScrapeResultado (
    Id BIGINT IDENTITY(1,1) PRIMARY KEY,          -- sucedánea
    ScrapeId INT NOT NULL,
    Url NVARCHAR(2000) NOT NULL,
    ChecksumUrl AS HASHBYTES('SHA2_256', Url) PERSISTED,

    -- Unique constraint sobre natural
    CONSTRAINT UQ_ScrapeResultado_ScrapeUrl
        UNIQUE (ScrapeId, ChecksumUrl)
);
```

### 6.3 UUIDs vs Enteros

| Aspecto | INT IDENTITY | UUID (GUID) |
| :-------- | :------------- | :------------- |
| Tamaño | 4 bytes | 16 bytes |
| Performance (PK clustered) | Excelente | Malo (fragmentación) |
| Sequential | Sí | No (GUID) / Sí (UUID v7) |
| Exponer en URL | Sí (enumerable) | No (no enumerable) |
| Merge entre DBs | Conflictos | Único global |

**Recomendación:** INT para PK clustered, UUID para IDs expuestos externamente.

---

## 7. 🔗 Relaciones

📖 **In English:** Get relationships right at the start. Fixing them later requires data migration, which is expensive and risky.

### 7.1 Relaciones comunes en scraping

```text
Fuente 1 ────── N Scrape          → 1:N (una fuente, muchos scrapes)
Scrape 1 ────── N Resultado       → 1:N (un scrape, muchos resultados)
Fuente 1 ────── N Tag             → N:N (una fuente puede tener muchos tags)
         N ────── 1               → y un tag puede estar en muchas fuentes
```

### 7.2 N:N con tabla puente

```sql
CREATE TABLE FuenteTag (
    FuenteId INT NOT NULL REFERENCES Fuente(Id),
    TagId INT NOT NULL REFERENCES Tag(Id),
    CreatedAt DATETIME2 NOT NULL DEFAULT GETUTCDATE(),
    PRIMARY KEY (FuenteId, TagId)
);
```

---

## 8. ⚡ Particionado e indexación para datos

📖 **In English:** As data grows, schema design must account for query patterns. Partitioning splits data physically, indexes make queries fast.

### 8.1 Particionado por fecha

Para tablas de scraping que crecen rápido:

```sql
-- SQL Server: partitioned table por mes
CREATE PARTITION FUNCTION PF_Mes (DATETIME2)
AS RANGE RIGHT FOR VALUES (
    '2025-01-01', '2025-02-01', '2025-03-01', ...
);

CREATE PARTITION SCHEME PS_Mes
AS PARTITION PF_Mes ALL TO ([PRIMARY]);

CREATE TABLE ScrapeResultado (
    Id BIGINT IDENTITY(1,1),
    FechaObtencion DATETIME2 NOT NULL,
    -- ... otras columnas ...
) ON PS_Mes(FechaObtencion);
```

### 8.2 Índices para scraping

```sql
-- El más importante: filtrar por fuente + fecha
CREATE INDEX IX_ScrapeResultado_Fuente_Fecha
    ON ScrapeResultado (FuenteId, FechaObtencion DESC)
    INCLUDE (UrlScrapeada, Estado);
-- INCLUDE: columnas adicionales en el índice (covering index)
-- No ralentizan la búsqueda, pero evitan key lookup

-- Para buscar duplicados
CREATE INDEX IX_ScrapeResultado_Checksum
    ON ScrapeResultado (ChecksumUrl)
    WHERE ChecksumUrl IS NOT NULL;  -- filtered index
```

### 8.3 Estrategia según tamaño

| Tamaño | Estrategia |
| :------- | :----------- |
| < 1M filas | Sin particionar, índices básicos |
| 1M - 100M filas | Índices covering, archivo mensual/viejo a otro tablespace |
| 100M+ filas | Particionado por fecha, índices alineados a partición |

---

## 9. 📈 Modelado para evolución

📖 **In English:** The only constant in data modeling is change. Design schemas that can evolve without breaking queries or requiring migrations.

### 9.1 Principios para schemas evolutivos

```text
1. Agregar columnas es barato. Eliminarlas o renombrarlas es caro.
   → Empezá con más columnas de las que creés necesitar.
   → Nunca eliminés una columna sin verificar que nadie la usa.

2. Los NULLs son más baratos que las migraciones.
   → Una columna nullable ahora puede llenarse después.
   → Una columna NOT NULL requiere backfill inmediato.

3. Los tipos de datos amplios son más flexibles.
   → NVARCHAR(MAX) en vez de NVARCHAR(100) si no estás seguro.
   → DECIMAL(18,4) en vez de DECIMAL(10,2).

4. JSON es tu amigo para datos variables.
   → Lo que hoy es fijo, mañana puede variar.
   → Lo que hoy no necesitás indexar, mañana quizás sí.
```

### 9.2 Ejemplo: schema que evoluciona

```sql
-- Versión 1: schema mínimo para scraper simple
CREATE TABLE ScrapeResultado (
    Id BIGINT IDENTITY(1,1) PRIMARY KEY,
    FuenteId INT NOT NULL,
    UrlScrapeada NVARCHAR(2000) NOT NULL,
    DatosJson NVARCHAR(MAX) NOT NULL,  -- TODO el resultado en JSON
    FechaObtencion DATETIME2 NOT NULL,
    CreatedAt DATETIME2 NOT NULL DEFAULT GETUTCDATE()
);

-- Versión 2: agregamos campos estructurados sin breaking change
ALTER TABLE ScrapeResultado ADD
    Estado NVARCHAR(50) NULL,     -- nullable → no requiere backfill
    HttpStatus INT NULL,          -- nullable
    Duracion INT NULL;            -- nullable
-- NOTA: no eliminamos DatosJson — los clientes viejos pueden seguirlo usando

-- Versión 3: agregamos índice para los campos nuevos
CREATE INDEX IX_ScrapeResultado_Fuente_Estado
    ON ScrapeResultado (FuenteId, Estado)
    INCLUDE (FechaObtencion);
```

---

## 10. 🎤 En la entrevista — Cómo diseñar schemas como Senior

📖 **In English:** When asked to design a data model, interviewers evaluate your understanding of the domain, not just SQL syntax.

### 10.1 Estructura de respuesta

```text
1. Entender los datos
   "Los datos principales son [X]. Las relaciones son [Y].
   El volumen esperado es [Z] registros/día."

2. Diseñar el modelo conceptual
   "Las entidades son: [Fuente, Scrape, Resultado]. Sus relaciones..."

3. Diseñar el modelo lógico
   "Fuente tiene: id, nombre, url, tipo, activa.
   Scrape tiene: id, fuente_id, fecha, estado, duracion.
   Resultado tiene: id, scrape_id, url, datos_json."

4. Mencionar trade-offs
   "Uso JSON para los datos variables porque cada fuente tiene
   estructura distinta. Sacrifico tipado fuerte pero gano flexibilidad."

5. Indexación y performance
   "Índice en (fuente_id, fecha) para los queries más comunes."
```

### 10.2 Ejemplo completo

> **Entrevistador:** "Diseñá el schema de datos para un scrader de múltiples fuentes."

```text
Senior:

"Primero entiendo los datos:
- Tenemos fuentes (configuración de cada origen)
- Scrapes (ejecuciones) con fecha, estado, duración
- Resultados (los datos scrapeados, estructura variable por fuente)

Para fuentes y scrapes, schema relacional clásico.
Para resultados, uso una columna JSON más campos indexados clave-valor.

Modelo:

Fuente (id, nombre, url, tipo, frecuencia, activa, created_at)
Scrape (id, fuente_id, fecha_ejecucion, estado, duracion, registros_count, error_msg)
ScrapeResultado (id, scrape_id, url, datos_json, checksum_url, created_at)

El trade-off principal: JSON en resultados me da flexibilidad total
(las fuentes tienen estructuras distintas) pero pierdo tipado fuerte.
Para los campos que necesito indexar (precio, fecha), agrego columnas
específicas con valores parseados desde el JSON.

Índices:
- Scrape por (fuente_id, fecha_ejecucion DESC) para ver el último estado
- ScrapeResultado por (checksum_url) para detectar duplicados

Particionado: ScrapeResultado por mes cuando supere 1M registros.

Si la fuente necesita historial de cambios (SCD 2), agrego una tabla
PrecioHistorico con vigencia desde/hasta para trackear cambios."
```

---

## 🔍 Resumen Ejecutivo

```text
┌──────────────────────────────────────────────────────────────┐
│            DATA MODELING EN 30 SEGUNDOS                       │
├──────────────────────────────────────────────────────────────┤
│ 1. Conceptual → Lógico → Físico: en ese orden                │
│ 2. Normalizá hasta 3NF, desnormalizá por performance         │
│ 3. JSON para datos variables, columnas para los indexables    │
│ 4. SCD 2 para históricos, MERGE para UPSERT                  │
│ 5. INT para PK, UUID para expuestos, hashes para URLs        │
│ 6. Particioná cuando tengas 1M+ registros                    │
│ 7. Diseñá para evolución: NULLs > migraciones                │
└──────────────────────────────────────────────────────────────┘
```

| Concepto | Una línea |
| :--------- | :---------- |
| **Normalización** | Eliminá redundancia hasta 3NF |
| **Desnormalización** | Duplicá datos cuando el read lo justifique |
| **SCD 2** | Track historial con vigencia desde/hasta |
| **Clave sucedánea** | INT IDENTITY, no el dato real |
| **EAV** | Flexible pero lento — preferí JSON |
| **Particionado** | Partí por fecha para tablas grandes |

---

*Compañero de teoría de Arquitectura de Datos (11-arquitectura-datos.md) y SQL Server (02-sql-server.md). Modelar bien es más importante que escribir queries rápidas.*
