# 🗄️  SQL Server — Teoría Completa

> SQL Server desde cero hasta nivel entrevista.
> Asumiendo que venís de PostgreSQL (o de ningún lado), cada concepto con su
> explicación, su sintaxis, y ejemplos concretos de scraping.
>
> **Peso en la entrevista:** ~30% — te van a preguntar.

---

## 📖  Tabla de contenidos

| # | Sección | Qué te llevás |
| --- | --------- | --------------- |
| 1 | ¿Qué es SQL Server? | RDBMS, diferencias con PostgreSQL |
| 2 | SELECT básico | Estructura, FROM, WHERE, ORDER BY |
| 3 | JOINs | INNER, LEFT, RIGHT, cómo elegir |
| 4 | GROUP BY y agregaciones | COUNT, SUM, AVG, HAVING |
| 5 | Funciones de fecha | GETDATE, DATEADD, DATEDIFF, YEAR |
| 6 | Funciones de string | CONCAT, SUBSTRING, CHARINDEX, REPLACE |
| 7 | Subqueries y CTEs | WITH, subconsultas anidadas |
| 8 | Window Functions | ROW_NUMBER, RANK, LAG, LEAD |
| 9 | MERGE (upsert) | El patrón estrella para scraping |
| 10 | Índices | Clustered, non-clustered, covering, filtered |
| 11 | SARGability | Cómo escribir queries que usen índices |
| 12 | Execution Plan | Cómo leer lo que hace SQL Server |
| 13 | Schema para scraping | Tablas, índices, relaciones |
| 14 | SCD Type 2 | Histórico de cambios |
| 15 | Transacciones | BEGIN/COMMIT/ROLLBACK, TRY/CATCH |
| 16 | Python + SQL Server | pyodbc, connection strings |
| 17 | PostgreSQL vs SQL Server | Tabla de diferencias completa |
| 18 | Queries analíticas | Las 5 que tenés que saber |
| 19 | Preguntas trampa de SQL | Lo que siempre aparece |
| 20 | Cheatsheet SQL Server | Una página con lo esencial |

---

## 1. 🏛️  ¿Qué es SQL Server?

📖 **In English:** SQL Server is a relational database management system by Microsoft. It supports T-SQL, ACID transactions, and enterprise features like Always On Availability Groups and Change Data Capture.

SQL Server es un **RDBMS** (Relational Database Management System) de Microsoft.
Como PostgreSQL, pero con su propia sintaxis.

**Diferencias filosóficas:**

| Aspecto | PostgreSQL | SQL Server |
| :-------- | :----------- | :----------- |
| Creador | Open source | Microsoft (propietario) |
| Plataforma | Cualquier SO | Windows (+ Linux desde 2017) |
| Lenguaje | PL/pgSQL | T-SQL (Transact-SQL) |
| Auto-increment | `SERIAL` | `IDENTITY(1,1)` |
| Unicode | `VARCHAR` soporta UTF-8 | `NVARCHAR` para Unicode |

**Si sabés PostgreSQL, te adaptás rápido.** La lógica relacional (tablas,
JOINs, GROUP BY) es idéntica. Cambia la sintaxis de algunas operaciones.

---

## 2. 🔍  SELECT — lo básico

📖 **In English:** SELECT is the fundamental query command. It retrieves data from tables with optional filtering (WHERE), sorting (ORDER BY), and limiting (TOP or OFFSET-FETCH).

### 2.1  Estructura de un SELECT

```sql
SELECT   columnas            -- qué columnas querés
FROM     tabla               -- de qué tabla
WHERE    condicion           -- filtro de filas
GROUP BY columna             -- agrupar (opcional)
HAVING   condicion_grupo     -- filtro después de agrupar
ORDER BY columna             -- ordenar
OFFSET n ROWS                -- saltar N filas
FETCH NEXT m ROWS ONLY;      -- traer M filas
```

**Orden de ejecución (cómo piensa SQL Server la query):**

```
FROM     → elige la tabla
JOIN     → cruza tablas
WHERE    → filtra filas
GROUP BY → agrupa
HAVING   → filtra grupos
SELECT   → elige columnas
ORDER BY → ordena
OFFSET / FETCH → pagina
```

**Esto es importante** porque no podés referenciar un alias del SELECT en el
WHERE (el WHERE se ejecuta antes).

### 2.2  SELECT básico

```sql
-- Todas las columnas
SELECT * FROM Usuarios;

-- Columnas específicas
SELECT nombre, email FROM Usuarios;

-- Con alias en columna
SELECT nombre AS nombre_completo, email FROM Usuarios;

-- Con alias en tabla
SELECT u.nombre, u.email
FROM Usuarios AS u;

-- El AS es opcional:
SELECT u.nombre FROM Usuarios u;
```

### 2.3  WHERE — filtrar filas

```sql
SELECT * FROM Scrapeo
WHERE status = 'OK';

-- Operadores:
WHERE status != 'OK'
WHERE rows_extraidas > 0
WHERE rows_extraidas BETWEEN 10 AND 100
WHERE nombre LIKE '%Perez%'        -- contiene "Perez"
WHERE nombre LIKE 'Perez%'         -- empieza con "Perez"
WHERE fuente_id IN (1, 3, 5)       -- lista de valores
WHERE status IS NULL               -- comparar con NULL (no = NULL)
WHERE status IS NOT NULL

-- Combinar:
WHERE status = 'OK' AND rows_extraidas > 0
WHERE status = 'OK' OR status = 'NO_CHANGES'
```

**`NULL` es especial:** `NULL = NULL` es falso. `NULL IS NULL` es verdadero.
Siempre usá `IS NULL` / `IS NOT NULL`, nunca `= NULL`.

### 2.4  ORDER BY

```sql
SELECT * FROM Scrapeo
ORDER BY timestamp_ejecucion DESC;      -- descendente (más nuevo primero)

SELECT * FROM Scrapeo
ORDER BY timestamp_ejecucion ASC;       -- ascendente (default)

-- Múltiples columnas
SELECT * FROM Scrapeo
ORDER BY fuente_id ASC, timestamp_ejecucion DESC;
```

### 2.5  OFFSET / FETCH — paginación (el equivalente a LIMIT)

```sql
-- PostgreSQL:  SELECT * FROM Scrapeo LIMIT 10 OFFSET 20;
-- SQL Server:
SELECT *
FROM Scrapeo
ORDER BY id
OFFSET 20 ROWS                              -- saltá 20 filas
FETCH NEXT 10 ROWS ONLY;                    -- traé las próximas 10

-- También existe SELECT TOP (más simple pero no permite paginación):
SELECT TOP 10 * FROM Scrapeo ORDER BY id;    -- primeras 10 filas
```

| PostgreSQL | SQL Server |
|:-----------|:-----------|
| `LIMIT 10` | `SELECT TOP 10 ...` |
| `LIMIT 10 OFFSET 20` | `OFFSET 20 ROWS FETCH NEXT 10 ROWS ONLY` |

**`SELECT TOP`** es más simple pero no sirve para paginar porque no podés
saltar filas. Para paginación real, necesitás `OFFSET...FETCH`.

---

## 3. 🔗  JOINs — cruzar tablas

📖 **In English:** JOINs combine rows from multiple tables based on related columns. INNER JOIN returns matches only, LEFT JOIN keeps all left-side rows. CROSS JOIN produces a Cartesian product.

### 3.1  INNER JOIN — solo lo que está en ambas

```sql
SELECT u.nombre, s.status, s.rows_extraidas
FROM Usuarios u
INNER JOIN Scrapeo s ON u.id = s.usuario_id;
--          ^^^^^^
--          solo filas que tengan MATCH en ambas tablas
```

Si un usuario no tiene scrapeos, **no aparece** en el resultado.

### 3.2  LEFT JOIN — todo de la izquierda, lo que haya de la derecha

```sql
SELECT f.nombre, s.timestamp_ejecucion, s.status
FROM Fuente f
LEFT JOIN Scrapeo s ON f.id = s.fuente_id;
--      ^^^^
--      todas las fuentes, tengan o no scrapeos
```

**Útil para:** encontrar fuentes que nunca se scrapearon, o que no tienen
errores.

```sql
-- Fuentes sin ningún scrapeo
SELECT f.nombre
FROM Fuente f
LEFT JOIN Scrapeo s ON f.id = s.fuente_id
WHERE s.id IS NULL;
```

### 3.3  RIGHT JOIN — como LEFT pero al revés (casi no se usa)

```sql
SELECT f.nombre, s.timestamp_ejecucion
FROM Scrapeo s
RIGHT JOIN Fuente f ON f.id = s.fuente_id;
--          ^^^^^
--          es lo mismo que LEFT JOIN Fuente f ON ...
```

**Regla práctica:** usá siempre `LEFT JOIN`. No usés `RIGHT JOIN`. Es más
fácil de leer si la tabla "principal" está a la izquierda.

### 3.4  FULL JOIN — todo de ambas (menos común)

```sql
SELECT *
FROM Fuente f
FULL JOIN Scrapeo s ON f.id = s.fuente_id;
-- todas las fuentes y todos los scrapeos, estén o no relacionados
```

### 3.5  CROSS JOIN — producto cartesiano (cuidado)

```sql
SELECT f.nombre, s.id
FROM Fuente f
CROSS JOIN Scrapeo s;
-- cada fuente con cada scrapeo = 10 fuentes × 1000 scrapeos = 10000 filas
```

---

## 4. 📊  GROUP BY — agrupar y agregar

📖 **In English:** GROUP BY aggregates rows with the same values into summary rows. Used with aggregate functions like COUNT, SUM, AVG, MIN, and MAX. Pair with HAVING for post-aggregation filters.

### 4.1  COUNT, SUM, AVG, MIN, MAX

```sql
-- Cuántos scrapeos por fuente
SELECT fuente_id, COUNT(*) AS total
FROM Scrapeo
GROUP BY fuente_id;

-- Promedio de filas extraídas por fuente
SELECT fuente_id,
       AVG(rows_extraidas) AS promedio,
       SUM(rows_extraidas) AS total_filas,
       MIN(rows_extraidas) AS minimo,
       MAX(rows_extraidas) AS maximo
FROM Scrapeo
GROUP BY fuente_id;
```

### 4.2  HAVING — filtrar después de agrupar

```sql
-- Fuentes con más de 100 scrapeos
SELECT fuente_id, COUNT(*) AS total
FROM Scrapeo
GROUP BY fuente_id
HAVING COUNT(*) > 100;

-- Fuentes con promedio de filas > 50
SELECT fuente_id, AVG(rows_extraidas) AS promedio
FROM Scrapeo
GROUP BY fuente_id
HAVING AVG(rows_extraidas) > 50;
```

**Diferencia clave:**

| Clausula | Filtra | Se ejecuta |
|:---------|:-------|:-----------|
| `WHERE` | Filas **antes** de agrupar | Antes de GROUP BY |
| `HAVING` | Grupos **después** de agrupar | Después de GROUP BY |

```sql
-- WHERE filta ANTES (solo scrapeos OK), HAVING filta DESPUÉS (más de 10)
SELECT fuente_id, COUNT(*) AS total
FROM Scrapeo
WHERE status = 'OK'                        -- solo scrapeos exitosos
GROUP BY fuente_id
HAVING COUNT(*) > 10;                      -- fuentes con más de 10 scrapeos OK
```

### 4.3  DISTINCT — valores únicos

```sql
-- Tipos de fuente disponibles
SELECT DISTINCT tipo FROM Fuente;

-- Pares únicos
SELECT DISTINCT fuente_id, status FROM Scrapeo;
```

---

## 5. 📅  Funciones de fecha

📖 **In English:** SQL Server provides functions for date manipulation: GETDATE(), DATEADD(), DATEDIFF(), YEAR(), MONTH(), and FORMAT(). Understanding date handling is critical for time-series data.

SQL Server tiene funciones específicas para manejar fechas.

### 5.1  Obtener fechas

```sql
SELECT GETDATE();               -- → 2026-07-06 14:30:22.123  (fecha + hora actual)
SELECT GETUTCDATE();            -- → 2026-07-06 17:30:22.123  (hora UTC)

-- Solo la fecha (sin hora):
SELECT CAST(GETDATE() AS DATE); -- → 2026-07-06

-- Solo la hora:
SELECT CAST(GETDATE() AS TIME); -- → 14:30:22.123
```

### 5.2  DATEADD — sumar tiempo

```sql
SELECT DATEADD(day, -7, GETDATE());      -- hace 7 días
SELECT DATEADD(day, 1, GETDATE());       -- mañana
SELECT DATEADD(month, -1, GETDATE());    -- hace 1 mes
SELECT DATEADD(year, -1, GETDATE());     -- hace 1 año
SELECT DATEADD(hour, -2, GETDATE());     -- hace 2 horas

-- scapecos de los últimos 7 días:
SELECT * FROM Scrapeo
WHERE timestamp_ejecucion >= DATEADD(day, -7, GETDATE());
```

### 5.3  DATEDIFF — diferencia entre fechas

```sql
SELECT DATEDIFF(day, '2026-01-01', GETDATE());       -- días desde año nuevo
SELECT DATEDIFF(hour, fecha_inicio, fecha_fin);      -- horas entre dos fechas
SELECT DATEDIFF(month, fecha_alta, GETDATE());       -- meses desde el alta
```

### 5.4  YEAR, MONTH, DAY — extraer partes

```sql
SELECT YEAR(GETDATE());     -- → 2026
SELECT MONTH(GETDATE());    -- → 7 (julio)
SELECT DAY(GETDATE());      -- → 6

-- Agrupar scrapeos por año-mes:
SELECT
    YEAR(timestamp_ejecucion) AS anio,
    MONTH(timestamp_ejecucion) AS mes,
    COUNT(*) AS total
FROM Scrapeo
GROUP BY YEAR(timestamp_ejecucion), MONTH(timestamp_ejecucion)
ORDER BY anio DESC, mes DESC;
```

### 5.5  ⚠️ SARGability con fechas (esto es para la entrevista)

```sql
-- MAL: YEAR() envuelve la columna → no usa índice
SELECT * FROM Scrapeo
WHERE YEAR(timestamp_ejecucion) = 2026;

-- BIEN: la columna está "limpia" → usa índice
SELECT * FROM Scrapeo
WHERE timestamp_ejecucion >= '2026-01-01'
  AND timestamp_ejecucion < '2027-01-01';
```

---

## 6. 📝  Funciones de string

📖 **In English:** String functions include CONCAT(), SUBSTRING(), CHARINDEX(), REPLACE(), and FORMAT(). Use them to clean and normalize scraped text data before storage.

### 6.1  CONCAT — unir strings

```sql
SELECT CONCAT(nombre, ' (', email, ')') AS datos FROM Usuarios;
-- → "Leandro (le@mail.com)"

-- Con + (también funciona, pero CONCAT maneja NULL mejor):
SELECT nombre + ' (' + email + ')' FROM Usuarios;
-- si email es NULL, el + devuelve NULL. CONCAT saltea NULLs.
```

### 6.2  SUBSTRING — extraer parte de un string

```sql
SELECT SUBSTRING(nombre_completo, 1, 10) AS inicio FROM Entidad;
--                         posición 1, 10 caracteres

-- Extraer CUIL de un campo tipo "CUIL 20-12345678-9":
-- (en SQL Server las posiciones arrancan en 1)
SELECT SUBSTRING(documento, 6, 13) AS cuil FROM Personas;
```

### 6.3  CHARINDEX — buscar posición de un texto

```sql
-- Encontrar la posición de un espacio:
SELECT CHARINDEX(' ', nombre_completo) AS pos_espacio FROM Entidad;

-- Separar nombre y apellido:
SELECT
    LEFT(nombre_completo, CHARINDEX(' ', nombre_completo) - 1) AS nombre,
    SUBSTRING(nombre_completo, CHARINDEX(' ', nombre_completo) + 1, 100) AS apellido
FROM Entidad;
```

### 6.4  REPLACE — reemplazar texto

```sql
SELECT REPLACE(documento, '-', '') AS doc_limpio FROM Entidad;
-- → "CUIL 20123456789" (sin guiones)

SELECT REPLACE(nombre_completo, '  ', ' ') AS nombre_limpio FROM Entidad;
-- → reemplaza dobles espacios por uno solo
```

### 6.5  LEN — longitud

```sql
SELECT LEN(nombre_completo) AS largo FROM Entidad;
-- cuenta caracteres (incluye espacios)
```

| PostgreSQL | SQL Server |
| :----------- | :----------- |
| `LENGTH(texto)` | `LEN(texto)` |
| `POSITION('x' IN texto)` | `CHARINDEX('x', texto)` |
| `SUBSTRING(texto, 1, 10)` | `SUBSTRING(texto, 1, 10)` |
| `CONCAT(a, b)` | `CONCAT(a, b)` |
| `texto \|\| ' ' \|\| texto2` | `texto + ' ' + texto2` o `CONCAT()` |

---

## 7. 🪆  Subqueries y CTEs

📖 **In English:** Subqueries are nested queries within a main query. CTEs (Common Table Expressions) with the WITH clause make complex queries more readable and support recursive queries.

### 7.1  Subquery en WHERE

```sql
-- Scrapeos de fuentes activas:
SELECT * FROM Scrapeo
WHERE fuente_id IN (
    SELECT id FROM Fuente WHERE activo = 1
);
```

### 7.2  Subquery en SELECT (subconsulta escalar)

```sql
SELECT
    f.nombre,
    (SELECT COUNT(*) FROM Scrapeo s WHERE s.fuente_id = f.id) AS total_scrapeos
FROM Fuente f;
```

### 7.3  CTE — Common Table Expression (WITH)

Una **CTE** es como una tabla temporal que solo existe durante la query.
Mucho más legible que subqueries anidadas.

```sql
WITH scrapeos_recientes AS (
    SELECT fuente_id, COUNT(*) AS total
    FROM Scrapeo
    WHERE timestamp_ejecucion >= DATEADD(day, -7, GETDATE())
    GROUP BY fuente_id
)
SELECT f.nombre, sr.total
FROM Fuente f
JOIN scrapeos_recientes sr ON f.id = sr.fuente_id
ORDER BY sr.total DESC;
```

**Ventajas de CTE vs subquery:**

| CTE | Subquery |
| :---- | :--------- |
| Se define aparte, más legible | Está embebida, cuesta leer |
| Podés referenciarla varias veces en la misma query | Tenés que repetirla |
| Se parece a cómo pensás el problema | Es más críptica |

```sql
-- Múltiples CTEs:
WITH
ultimos_scrapeos AS (
    SELECT fuente_id, MAX(timestamp_ejecucion) AS ultimo
    FROM Scrapeo
    GROUP BY fuente_id
),
fuentes_con_error AS (
    SELECT fuente_id, COUNT(*) AS errores
    FROM Scrapeo
    WHERE status = 'ERROR'
    GROUP BY fuente_id
)
SELECT f.nombre, us.ultimo, fe.errores
FROM Fuente f
JOIN ultimos_scrapeos us ON f.id = us.fuente_id
LEFT JOIN fuentes_con_error fe ON f.id = fe.fuente_id
WHERE f.activo = 1;
```

---

## 8. 🪟  Window Functions — lo que suma puntos en la entrevista

📖 **In English:** Window functions (ROW_NUMBER, RANK, LAG, LEAD) perform calculations across rows related to the current row. Essential for analytical queries and change detection in scraped data.

Las **window functions** hacen cálculos sobre un "grupo" de filas sin
colapsarlas como GROUP BY. Cada fila conserva su identidad.

### 8.1  ROW_NUMBER() — numerar filas

```sql
SELECT
    id, fuente_id, timestamp_ejecucion, status,
    ROW_NUMBER() OVER (
        PARTITION BY fuente_id          -- reiniciar por cada fuente
        ORDER BY timestamp_ejecucion DESC  -- ordenar de más nuevo a más viejo
    ) AS nro_ejecucion
FROM Scrapeo;
```

| id | fuente_id | timestamp | status | nro_ejecucion |
| :--- | :---------- | :---------- | :------- | :-------------- |
| 105 | 1 | 2026-07-06 | OK | 1 |
| 98 | 1 | 2026-07-05 | ERROR | 2 |
| 85 | 1 | 2026-07-04 | OK | 3 |
| 102 | 2 | 2026-07-06 | OK | 1 |
| 88 | 2 | 2026-07-05 | OK | 2 |

**Útil para:** obtener la última ejecución de cada fuente.

```sql
-- Último scrapeo de cada fuente:
WITH numbered AS (
    SELECT *,
        ROW_NUMBER() OVER (
            PARTITION BY fuente_id
            ORDER BY timestamp_ejecucion DESC
        ) AS rn
    FROM Scrapeo
)
SELECT id, fuente_id, timestamp_ejecucion, status
FROM numbered
WHERE rn = 1;              -- solo el #1 de cada fuente
```

**Esto reemplaza a `DISTINCT ON` de PostgreSQL.**

| PostgreSQL | SQL Server |
|:-----------|:-----------|
| `DISTINCT ON (fuente_id) ORDER BY timestamp DESC` | `ROW_NUMBER() OVER (PARTITION BY fuente_id ORDER BY timestamp DESC)` |

### 8.2  RANK() y DENSE_RANK() — rankings

```sql
SELECT
    fuente_id, rows_extraidas,
    RANK() OVER (ORDER BY rows_extraidas DESC) AS ranking,
    DENSE_RANK() OVER (ORDER BY rows_extraidas DESC) AS dense_ranking
FROM Scrapeo;
```

| fuente_id | rows_extraidas | RANK | DENSE_RANK |
| :---------- | :--------------- | :----- | :----------- |
| 3 | 150 | 1 | 1 |
| 1 | 150 | 1 | 1 |
| 2 | 100 | 3 | 2 |

**Diferencia:** `RANK()` saltea números si hay empates (1, 1, 3...).
`DENSE_RANK()` no (1, 1, 2...).

### 8.3  LAG() y LEAD() — fila anterior / siguiente

```sql
SELECT
    id, fuente_id, timestamp_ejecucion, rows_extraidas,
    LAG(rows_extraidas) OVER (
        PARTITION BY fuente_id
        ORDER BY timestamp_ejecucion
    ) AS filas_ejecucion_anterior,
    LEAD(rows_extraidas) OVER (
        PARTITION BY fuente_id
        ORDER BY timestamp_ejecucion
    ) AS filas_ejecucion_siguiente
FROM Scrapeo;
```

**Útil para:** comparar una ejecución con la anterior.

```sql
-- Diferencia de filas entre una ejecución y la anterior:
WITH comparacion AS (
    SELECT
        id, fuente_id, rows_extraidas,
        LAG(rows_extraidas) OVER (
            PARTITION BY fuente_id
            ORDER BY timestamp_ejecucion
        ) AS anterior
    FROM Scrapeo
)
SELECT *,
    rows_extraidas - ISNULL(anterior, 0) AS diferencia
FROM comparacion;
```

### 8.4  COUNT() con OVER — total sin perder detalle

```sql
SELECT
    fuente_id, status,
    COUNT(*) OVER (PARTITION BY fuente_id) AS total_x_fuente
FROM Scrapeo;

-- Así cada fila sabe cuántas filas tiene SU fuente
```

---

## 9. 📝  MERGE — el upsert (estrella para scraping)

📖 **In English:** MERGE (upsert) inserts new rows or updates existing ones atomically. The star operation for scraping: insert new data, update changed data, in a single transaction.

### 9.1  ¿Qué hace?

**MERGE** es como un "si existe, actualizalo; si no, crealo". Es el patrón
más importante para cargar datos de scraping.

```sql
MERGE INTO Entidad AS target                     -- tabla destino
USING (
    SELECT
        @tipo_doc AS tipo_doc,
        @nro_doc AS nro_doc,
        @nombre AS nombre_completo,
        @hash AS hash_contenido
) AS source                                       -- datos nuevos
    ON target.tipo_doc = source.tipo_doc          -- ¿cómo sé si ya existe?
   AND target.nro_doc = source.nro_doc
WHEN MATCHED AND target.hash_contenido != source.hash_contenido THEN
    -- existe y cambió → actualizar
    UPDATE SET
        nombre_completo = source.nombre_completo,
        hash_contenido = source.hash_contenido,
        fecha_actualizacion = GETDATE()
WHEN NOT MATCHED THEN
    -- no existe → insertar
    INSERT (tipo_doc, nro_doc, nombre_completo, hash_contenido)
    VALUES (source.tipo_doc, source.nro_doc, source.nombre_completo, source.hash_contenido);
-- Si existe y NO cambió → no hace nada (tercer caso implícito)
```

### 9.2  Explicación parte por parte

```
MERGE INTO Entidad AS target
```

"Voy a modificar la tabla Entidad. Le pongo el alias `target`."

```
USING (SELECT ...) AS source
```

"Acá van los datos NUEVOS que quiero insertar o actualizar."

```
ON target.tipo_doc = source.tipo_doc AND target.nro_doc = source.nro_doc
```

"¿Cómo sé si un registro ya existe? Si tiene el mismo tipo y número de
documento."

```
WHEN MATCHED AND target.hash <> source.hash THEN UPDATE ...
```

"Si existe **y los datos cambiaron** (hash distinto), actualizalo."

```
WHEN NOT MATCHED THEN INSERT ...
```

"Si no existe, crealo nuevo."

### 9.3  El caso de "no cambió" (implícito)

Si el registro existe y el hash es **igual**, MERGE **no hace nada**. No
actualiza, no inserta. Eso es lo que queremos — si los datos son los mismos,
no tiene sentido escribir de nuevo.

### 9.4  MERGE completo con más campos

```sql
CREATE PROCEDURE sp_upsert_entidad
    @tipo_doc NVARCHAR(20),
    @nro_doc NVARCHAR(50),
    @nombre NVARCHAR(500),
    @fuente_id INT,
    @scrapeo_id BIGINT
AS
BEGIN
    SET NOCOUNT ON;

    DECLARE @hash NVARCHAR(64);
    SET @hash = CONVERT(NVARCHAR(64), HASHBYTES('SHA2_256',
        CONCAT(@tipo_doc, @nro_doc, @nombre)
    ), 2);

    MERGE INTO Entidad AS target
    USING (SELECT @tipo_doc AS td, @nro_doc AS nd) AS source
        ON target.tipo_doc = source.td AND target.nro_doc = source.nd
    WHEN MATCHED AND target.hash_contenido != @hash THEN
        UPDATE SET
            nombre_completo = @nombre,
            hash_contenido = @hash,
            fecha_actualizacion = GETDATE(),
            scrapeo_id = @scrapeo_id
    WHEN NOT MATCHED THEN
        INSERT (fuente_id, scrapeo_id, tipo_doc, nro_doc, nombre_completo, hash_contenido)
        VALUES (@fuente_id, @scrapeo_id, @tipo_doc, @nro_doc, @nombre, @hash);
END;
```

---

## 10. 📑  Índices

📖 **In English:** Indexes speed up data retrieval at the cost of slower writes. Clustered indexes sort data physically, non-clustered indexes are separate lookup structures. Choose indexes based on query patterns.

### 10.1  ¿Qué es un índice?

Un índice es como el índice de un libro. En vez de hojear página por página
buscando una palabra, vas directo al índice y sabés en qué página está.

**Sin índice:** SQL Server lee toda la tabla (scan) → lento.
**Con índice:** SQL Server busca en el índice (seek) → rápido.

### 10.2  Clustered Index

El **clustered index** define el orden físico de los datos en el disco. Cada
tabla puede tener **solo uno**.

```sql
CREATE TABLE Ejemplo (
    id INT IDENTITY(1,1) PRIMARY KEY,   -- la PK crea un clustered index automático
    nombre NVARCHAR(100)
);
```

- Los datos están físicamente ordenados por `id`
- Buscar por rango de `id` es muy rápido
- Insertar al final (IDs crecientes) es rápido
- Insertar en el medio (IDs aleatorios) puede ser lento (reorganiza)

### 10.3  Non-Clustered Index

Un índice separado que apunta a las filas. Podés tener **varios**.

```sql
CREATE INDEX IX_Scrapeo_fecha ON Scrapeo(timestamp_ejecucion DESC);

-- Índice compuesto (varias columnas):
CREATE INDEX IX_Scrapeo_fuente_fecha ON Scrapeo(fuente_id, timestamp_ejecucion DESC);
```

### 10.4  Covering Index (índice que cubre)

Un índice que **contiene todas las columnas** que necesita la query, así SQL
Server no tiene que ir a la tabla.

```sql
-- Sin covering:
SELECT nombre, documento FROM Entidad WHERE tipo_doc = 'DNI';
-- necesita: leer índice (tipo_doc) + ir a la tabla (nombre, documento)

-- Con covering:
CREATE INDEX IX_Entidad_cover ON Entidad(tipo_doc) INCLUDE (nombre, documento);
-- ahora tiene todo en el índice, no necesita ir a la tabla
```

### 10.5  Filtered Index

Índice que solo cubre un subconjunto de filas.

```sql
CREATE INDEX IX_Scrapeo_errores ON Scrapeo(timestamp_ejecucion)
WHERE status = 'ERROR';
```

El índice solo tiene las filas con error. Es más chico y más rápido que un
índice completo.

### 10.6  Cuándo crear cada tipo

| Tipo | Cuándo | Ejemplo |
| :----- | :------- | :-------- |
| **Clustered** | PK, búsqueda por rango | `id`, `timestamp` |
| **Non-clustered** | Columnas en WHERE | `fuente_id`, `status` |
| **Covering** | SELECT de columnas específicas | `INCLUDE (nombre)` |
| **Filtered** | Subconjunto frecuente | `WHERE status = 'ERROR'` |

```mermaid
graph TD
subgraph B-Tree Index
Root[Nodo Raíz<br/>Clave: 100] --> L1_1[Nodo Nivel 1<br/>Clave: 50]
Root --> L1_2[Nodo Nivel 1<br/>Clave: 150]
L1_1 --> L0_1[Hojas<br/>Clave: 10<br/>→ RID]
L1_1 --> L0_2[Hojas<br/>Clave: 50<br/>→ RID]
L1_2 --> L0_3[Hojas<br/>Clave: 120<br/>→ RID]
L1_2 --> L0_4[Hojas<br/>Clave: 200<br/>→ RID]
end
subgraph Tabla
R1[fila: id=10, nombre='...']
R2[fila: id=50, nombre='...']
R3[fila: id=120, nombre='...']
R4[fila: id=200, nombre='...']
end
L0_1 -.->|RID pointer| R1
L0_2 -.->|RID pointer| R2
L0_3 -.->|RID pointer| R3
L0_4 -.->|RID pointer| R4

style Root fill:#4A90D9,color:#fff
style L1_1 fill:#5BA0E9,color:#fff
style L1_2 fill:#5BA0E9,color:#fff
style L0_1 fill:#7B68EE,color:#fff
style L0_2 fill:#7B68EE,color:#fff
style L0_3 fill:#7B68EE,color:#fff
style L0_4 fill:#7B68EE,color:#fff
```

**Clustered vs Non-Clustered:**

- **Clustered**: las hojas SON los datos (orden físico)
- **Non-Clustered**: las hojas tienen punteros (RID) a los datos

---

## 11. ⚡  SARGability

📖 **In English:** SARGability determines whether a query can use an index. Wrapping columns in functions (YEAR, UPPER, CAST) makes the index useless. Keep columns bare for index usage.

### 11.1  ¿Qué es?

**SARGable** = **S**earch **ARG**ument **able** = "el argumento de búsqueda
puede usar un índice".

**Regla de oro:** si la columna está "envuelta" en una función, el índice no
se usa. Si la columna está "limpia", sí.

### 11.2  Ejemplos — cuáles usan índice y cuáles no

```sql
-- ❌  NO es SARGable (no usa índice):
WHERE YEAR(fecha) = 2026
WHERE UPPER(nombre) = 'LOPEZ'
WHERE CAST(documento AS VARCHAR) = '20123456'
WHERE LEFT(nombre, 5) = 'Leand'
WHERE DATEDIFF(day, fecha, GETDATE()) < 7

-- ✅  SÍ es SARGable (usa índice):
WHERE fecha >= '2026-01-01' AND fecha < '2027-01-01'
WHERE nombre = 'Lopez'                    -- asumiendo que ya está en mayúscula
WHERE documento = 20123456                -- mismo tipo que la columna
WHERE nombre LIKE 'Leand%'                -- LIKE con prefijo usa índice
WHERE fecha >= DATEADD(day, -7, GETDATE())
```

### 11.3  Tabla resumen

| WHERE | ¿SARGable? | Por qué |
| :------ | :----------- | :-------- |
| `YEAR(fecha) = 2026` | ❌ | `fecha` está adentro de `YEAR()` |
| `fecha >= '2026-01-01'` | ✅ | `fecha` está limpia |
| `UPPER(nombre) = 'LOPEZ'` | ❌ | `nombre` está adentro de `UPPER()` |
| `nombre = 'Lopez'` | ✅ | `nombre` está limpia (si ya está como 'Lopez') |
| `CAST(id AS VARCHAR) = '123'` | ❌ | `id` está adentro de `CAST()` |
| `id = 123` | ✅ | mismo tipo de dato |
| `LEFT(nombre, 1) = 'L'` | ❌ | `nombre` está adentro de `LEFT()` |
| `nombre LIKE 'L%'` | ✅ | LIKE con prefijo fijo |

---

## 12. 🔬  Execution Plan — qué mirar

📖 **In English:** The execution plan shows how SQL Server executes a query. Look for Scans (reading the whole table) and replace them with Seeks (index lookups) by adding appropriate indexes.

### 12.1  ¿Qué es el execution plan?

Es el plano que hace SQL Server para ejecutar tu query. Lo ves en SQL Server
Management Studio (SSMS) con Ctrl + L o "Include Actual Execution Plan".

### 12.2  Los 4 operadores que tenés que reconocer

| Operador | Icono (aprox.) | Significa | ¿Está bien? |
| :--------- | :--------------- | :---------- | :------------ |
| **Clustered Index Scan** | Una tabla con una flecha | Está leyendo TODA la tabla | ❌ **Mal** — sin filtro eficiente |
| **Index Seek** | Un índice con una lupa | Está buscando por el índice | ✅ **Bien** — usa el índice |
| **Key Lookup** | Una tabla con una llave | Encontró en índice pero necesita la fila completa | ⚠️ Puede ser caro si hay muchos |
| **Hash Match** | Dos inputs con un hash | JOIN sin índices | ❌ **Mal** — faltan índices en la join |

**Lo que importa:** buscá **Scans** → necesitás índices. Buscá **Seeks** →
está bien.

### 12.3  Cómo leerlo

```
SELECT * FROM Scrapeo WHERE fuente_id = 5
  → Clustered Index Scan (si no hay índice por fuente_id)
  → Index Seek (si hay CREATE INDEX ON Scrapeo(fuente_id))
```

```mermaid
graph LR
subgraph Query
Q["SELECT ... JOIN ... WHERE
fuente_id = 5 AND fecha >= '2026'"]
end
Q --> Parser
Parser --> Algebrizer
Algebrizer --> Optimizer
Optimizer -->|Scan ❌ caro| ScanOp[Clustered Index Scan]
Optimizer -->|Seek ✅ barato| SeekOp[Index Seek + Nested Loops]
ScanOp --> Result
SeekOp --> Result
```

---

## 13. 🏗️  Schema para datos de scraping

📖 **In English:** A good scraping schema separates raw HTML from extracted data, uses SCD Type 2 for historical tracking, and includes metadata columns like scraped_at, source, and content hash.

### 13.1  El diseño

Tres tablas que modelan el proceso de scraping de punta a punta:

```sql
-- 1. Fuente: cada sitio/web que scrapeamos
CREATE TABLE Fuente (
    id INT IDENTITY(1,1) PRIMARY KEY,
    nombre NVARCHAR(200) NOT NULL,          -- "Boletín Oficial"
    url_base NVARCHAR(500),                  -- "https://boletin.gob.ar"
    tipo NVARCHAR(50),                      -- 'boletin', 'lista', 'padron'
    periodicidad NVARCHAR(50),              -- 'diaria', 'semanal'
    activo BIT DEFAULT 1                    -- 0 = no se scrapea más
);

-- 2. Scrapeo: cada corrida de cada scraper
CREATE TABLE Scrapeo (
    id BIGINT IDENTITY(1,1) PRIMARY KEY,
    fuente_id INT NOT NULL REFERENCES Fuente(id),
    timestamp_ejecucion DATETIME2 DEFAULT GETDATE(),
    status NVARCHAR(20) NOT NULL,           -- 'OK', 'ERROR', 'NO_CHANGES'
    rows_extraidas INT DEFAULT 0,
    duracion_seg INT,
    mensaje_error NVARCHAR(MAX)
);

CREATE INDEX IX_Scrapeo_fecha ON Scrapeo(timestamp_ejecucion DESC);
CREATE INDEX IX_Scrapeo_fuente ON Scrapeo(fuente_id, timestamp_ejecucion DESC);

-- 3. Entidad: los datos extraídos
CREATE TABLE Entidad (
    id BIGINT IDENTITY(1,1) PRIMARY KEY,
    fuente_id INT NOT NULL REFERENCES Fuente(id),
    scrapeo_id BIGINT REFERENCES Scrapeo(id),
    tipo_doc NVARCHAR(20),                  -- 'DNI', 'CUIL', 'CUIT'
    nro_doc NVARCHAR(50),                   -- '20123456'
    nombre_completo NVARCHAR(500),
    hash_contenido NVARCHAR(64),            -- SHA256 para detectar cambios
    fecha_alta DATETIME2 DEFAULT GETDATE()
);

CREATE UNIQUE INDEX IX_Entidad_doc ON Entidad(tipo_doc, nro_doc);
CREATE INDEX IX_Entidad_hash ON Entidad(hash_contenido);
CREATE INDEX IX_Entidad_fuente ON Entidad(fuente_id);
```

### 13.2  Por qué este diseño

| Decisión | Por qué |
| :--------- | :-------- |
| `Fuente.id` como `INT` | No van a haber millones de fuentes |
| `Scrapeo.id` como `BIGINT` | Muchos scrapeos a lo largo del tiempo |
| `timestamp_ejecucion` como `DATETIME2` | Más preciso y rango más amplio que DATETIME |
| `IX_Entidad_doc` como `UNIQUE` | Evita duplicados por documento |
| `hash_contenido` como `NVARCHAR(64)` | SHA256 produce 64 caracteres hex |
| `Scrapeo.status` como `NVARCHAR(20)` | 'OK', 'ERROR', 'NO_CHANGES' — fijo y acotado |

---

## 14. 📜  SCD Type 2 — historial de cambios

📖 **In English:** SCD Type 2 preserves full history by creating new rows on each change. Track valid_from, valid_to, and is_current columns. It's the standard pattern for tracking price changes over time.

A veces no solo querés el dato actual, querés **todo el historial**: qué valor
tenía antes, cuándo cambió, etc.

### 14.1  La tabla histórica

```sql
CREATE TABLE EntidadHistorico (
    id BIGINT IDENTITY(1,1) PRIMARY KEY,
    entidad_id BIGINT NOT NULL,              -- ID de la entidad en la tabla principal
    nombre_completo NVARCHAR(500),
    tipo_doc NVARCHAR(20),
    nro_doc NVARCHAR(50),
    fecha_desde DATETIME2 NOT NULL,          -- desde cuándo es válido
    fecha_hasta DATETIME2,                   -- hasta cuándo (NULL = versión actual)
    scrapeo_id BIGINT REFERENCES Scrapeo(id),
    hash_contenido NVARCHAR(64)
);

CREATE INDEX IX_Historico_entidad ON EntidadHistorico(entidad_id, fecha_desde DESC);
```

### 14.2  Cómo se usa

```sql
-- Versión ACTUAL de una entidad:
SELECT * FROM EntidadHistorico
WHERE entidad_id = 123 AND fecha_hasta IS NULL;

-- Historial COMPLETO:
SELECT * FROM EntidadHistorico
WHERE entidad_id = 123
ORDER BY fecha_desde DESC;

-- Estado de la entidad en una fecha específica:
SELECT * FROM EntidadHistorico
WHERE entidad_id = 123
  AND fecha_desde <= '2026-06-01'
  AND (fecha_hasta >= '2026-06-01' OR fecha_hasta IS NULL);
```

### 14.3  Cómo se inserta

```sql
-- Cuando una entidad cambia:
-- 1. Cerrar la versión anterior
UPDATE EntidadHistorico
SET fecha_hasta = GETDATE()
WHERE entidad_id = 123 AND fecha_hasta IS NULL;

-- 2. Insertar la nueva versión
INSERT INTO EntidadHistorico (entidad_id, nombre_completo, tipo_doc, nro_doc,
                              fecha_desde, scrapeo_id, hash_contenido)
VALUES (123, 'NuevoNombre', 'DNI', '20123456',
        GETDATE(), @scrapeo_id, @nuevo_hash);
```

---

## 15. 🔐  Transacciones y manejo de errores

📖 **In English:** Transactions ensure atomicity: all operations succeed or none do. Use BEGIN TRAN, COMMIT, and ROLLBACK with TRY/CATCH. Set XACT_ABORT ON for automatic rollback on errors.

### 15.1  BEGIN / COMMIT / ROLLBACK

Una **transacción** es un grupo de operaciones que se ejecutan **todas o
ninguna**.

```sql
BEGIN TRANSACTION;

UPDATE Cuentas SET saldo = saldo - 100 WHERE id = 1;
UPDATE Cuentas SET saldo = saldo + 100 WHERE id = 2;

COMMIT;          -- si todo salió bien, guardá los cambios
-- ROLLBACK;     -- si algo salió mal, descartá todo
```

### 15.2  TRY / CATCH (el equivalente a try/except de Python)

```sql
BEGIN TRY
    BEGIN TRANSACTION;

        -- Tu lógica acá
        UPDATE Scrapeo SET status = 'OK' WHERE id = 100;
        INSERT INTO Entidad (...) VALUES (...);

    COMMIT;
END TRY
BEGIN CATCH
    ROLLBACK;

    -- Variables de error disponibles:
    DECLARE @ErrorMessage NVARCHAR(4000) = ERROR_MESSAGE();
    DECLARE @ErrorLine INT = ERROR_LINE();
    DECLARE @ErrorNumber INT = ERROR_NUMBER();

    -- Loguear el error
    INSERT INTO ErrorLog (mensaje, linea, numero)
    VALUES (@ErrorMessage, @ErrorLine, @ErrorNumber);
END CATCH;
```

### 15.3  @@ROWCOUNT — filas afectadas

```sql
UPDATE Scrapeo SET status = 'ERROR' WHERE id = 100;

IF @@ROWCOUNT = 0
    PRINT 'No se encontró el scrapeo';
ELSE
    PRINT 'Actualizado correctamente';
```

---

## 16. 🐍  Python + SQL Server

📖 **In English:** Connect Python to SQL Server via pyodbc with a connection string. Use parameterized queries to prevent SQL injection. For async, wrap calls in asyncio.to_thread().

### 16.1  pyodbc — la biblioteca

```python
import pyodbc

# Connection string
conn_str = (
    "Driver={ODBC Driver 18 for SQL Server};"
    "Server=localhost;"
    "Database=ComplianceOne;"
    "UID=user;"
    "PWD=pass;"
    "TrustServerCertificate=yes;"       # necesario si no tenés cert SSL
)

with pyodbc.connect(conn_str) as conn:
    cursor = conn.cursor()

    # SELECT
    cursor.execute("SELECT @@VERSION")
    row = cursor.fetchone()
    print(row[0])                       # primer columna

    # SELECT con parámetros
    cursor.execute(
        "SELECT nombre FROM Entidad WHERE tipo_doc = ? AND nro_doc = ?",
        "DNI", "20123456"
    )
    rows = cursor.fetchall()
    for r in rows:
        print(r.nombre)                 # acceso por nombre de columna

    # INSERT / UPDATE / DELETE (necesita commit)
    cursor.execute(
        "INSERT INTO Scrapeo (fuente_id, status) VALUES (?, ?)",
        1, "OK"
    )
    conn.commit()                       # ¡no olvidar!
```

**Los `?` son placeholders para parámetros.** Nunca concatenes strings en
SQL — es peligroso (SQL injection) y además `?` maneja tipos automáticamente.

### 16.2  MERGE desde Python

```python
def upsert_entidad(conn, tipo_doc: str, nro_doc: str, nombre: str, hash_: str):
    """Inserta o actualiza una entidad usando MERGE."""
    cursor = conn.cursor()
    cursor.execute("""
        MERGE INTO Entidad AS target
        USING (SELECT ? AS tipo_doc, ? AS nro_doc) AS source
            ON target.tipo_doc = source.tipo_doc
           AND target.nro_doc = source.nro_doc
        WHEN MATCHED AND target.hash_contenido != ? THEN
            UPDATE SET
                nombre_completo = ?,
                hash_contenido = ?,
                fecha_actualizacion = GETDATE()
        WHEN NOT MATCHED THEN
            INSERT (tipo_doc, nro_doc, nombre_completo, hash_contenido)
            VALUES (?, ?, ?, ?);
    """, tipo_doc, nro_doc, hash_, nombre, hash_, tipo_doc, nro_doc, nombre, hash_)
    conn.commit()
```

---

## 17. 📋  PostgreSQL vs SQL Server — tabla completa

📖 **In English:** Key differences: IDENTITY vs SERIAL, TOP vs LIMIT, MERGE vs ON CONFLICT. Know these when interviewing for SQL Server roles with a PostgreSQL background.

### 17.1  Sintaxis

| Operación | PostgreSQL | SQL Server |
| :---------- | :----------- | :----------- |
| Conectar en CLI | `psql -U user -d db` | `sqlcmd -S server -U user` |
| Auto-increment | `id SERIAL PRIMARY KEY` | `id INT IDENTITY(1,1) PRIMARY KEY` |
| Límite simple | `LIMIT 10` | `SELECT TOP 10 ...` |
| Paginación | `LIMIT 10 OFFSET 20` | `OFFSET 20 ROWS FETCH NEXT 10 ROWS ONLY` |
| Fecha/hora actual | `NOW()` | `GETDATE()` |
| Fecha UTC | `NOW() AT TIME ZONE 'UTC'` | `GETUTCDATE()` |
| Concatenar | `\|\|` o `CONCAT()` | `+` o `CONCAT()` |
| Upsert | `ON CONFLICT (col) DO UPDATE` | `MERGE` |
| Temp table | CTE `WITH` | `#temp` + CTE |
| String | `VARCHAR(n)` | `NVARCHAR(n)` (Unicode) |
| Bool | `BOOLEAN` | `BIT` (0/1) |
| Limpiar consola | `\! cls` | `CLS` |

### 17.2  Tipos de datos

| PostgreSQL | SQL Server |
| :----------- | :----------- |
| `SERIAL` | `INT IDENTITY(1,1)` |
| `BIGSERIAL` | `BIGINT IDENTITY(1,1)` |
| `TEXT` | `VARCHAR(MAX)` o `NVARCHAR(MAX)` |
| `JSONB` | `NVARCHAR(MAX)` con `CHECK (ISJSON(col)=1)` |
| `TIMESTAMPTZ` | `DATETIMEOFFSET` |
| `UUID` | `UNIQUEIDENTIFIER` |
| `BOOLEAN` | `BIT` |
| `BYTEA` | `VARBINARY(MAX)` |

### 17.3  Funciones

| PostgreSQL | SQL Server |
| :----------- | :----------- |
| `NOW()` | `GETDATE()` |
| `EXTRACT(YEAR FROM fecha)` | `YEAR(fecha)` |
| `DATE_TRUNC('month', fecha)` | `DATEFROMPARTS(YEAR(f), MONTH(f), 1)` |
| `COALESCE(a, b)` | `COALESCE(a, b)` o `ISNULL(a, b)` |
| `STRING_AGG(col, ',')` | `STRING_AGG(col, ',')` (SQL 2017+) |
| `ARRAY_AGG(col)` | `STRING_AGG(col, ',')` |
| `LENGTH(str)` | `LEN(str)` |
| `POSITION('x' IN str)` | `CHARINDEX('x', str)` |
| `GREATEST(a, b)` | `CASE WHEN a > b THEN a ELSE b END` |
| `DISTINCT ON (col)` | `ROW_NUMBER() OVER (PARTITION BY col ...)` |

### 17.4  Lo que te van a preguntar

1. **IDENTITY** — "cómo hago auto-increment en SQL Server?"
2. **MERGE** — "cómo hago upsert?" ⭐ **Sale seguro**
3. **#temp tables** — "cómo proceso datos temporales pesados?"
4. **OFFSET..FETCH** — "cómo pagino?"
5. **GETDATE()** — "timestamp actual?"
6. **NVARCHAR** — "por qué usan `N` antes de los strings?" (para Unicode: `N'José'`)
7. **ROW_NUMBER()** — "cómo obtengo el top N por grupo?"
8. **TRY/CATCH** — "cómo manejo errores?"

---

## 18. 📊  Queries analíticas — las que tenés que saber

📖 **In English:** Analytical queries use window functions, pivoting, and date arithmetic to extract business insights from scraped data. These showcase senior-level SQL skill.

### 18.1  Últimas 5 ejecuciones de cada fuente activa

```sql
WITH ranked AS (
    SELECT
        f.nombre AS fuente,
        s.timestamp_ejecucion,
        s.status,
        s.rows_extraidas,
        ROW_NUMBER() OVER (
            PARTITION BY s.fuente_id
            ORDER BY s.timestamp_ejecucion DESC
        ) AS rn
    FROM Scrapeo s
    JOIN Fuente f ON s.fuente_id = f.id
    WHERE f.activo = 1
)
SELECT fuente, timestamp_ejecucion, status, rows_extraidas
FROM ranked
WHERE rn <= 5
ORDER BY fuente, timestamp_ejecucion DESC;
```

### 18.2  Promedio de filas por fuente (últimos 7 días)

```sql
SELECT
    f.nombre,
    AVG(s.rows_extraidas) AS promedio_filas,
    COUNT(*) AS ejecuciones
FROM Scrapeo s
JOIN Fuente f ON s.fuente_id = f.id
WHERE s.timestamp_ejecucion >= DATEADD(day, -7, GETDATE())
  AND s.status = 'OK'
GROUP BY f.nombre
ORDER BY promedio_filas DESC;
```

### 18.3  Fuentes que fallaron más de 3 veces seguidas

```sql
WITH errores_consecutivos AS (
    SELECT
        fuente_id,
        timestamp_ejecucion,
        status,
        ROW_NUMBER() OVER (
            PARTITION BY fuente_id
            ORDER BY timestamp_ejecucion DESC
        ) AS rn,
        CASE WHEN status = 'ERROR' THEN 1 ELSE 0 END AS es_error
    FROM Scrapeo
)
SELECT fuente_id, COUNT(*) AS errores_consecutivos
FROM errores_consecutivos
WHERE rn <= 5 AND es_error = 1
GROUP BY fuente_id
HAVING COUNT(*) >= 3;
```

### 18.4  Porcentaje de éxito por fuente (este mes)

```sql
SELECT
    f.nombre,
    COUNT(*) AS total,
    SUM(CASE WHEN s.status = 'OK' THEN 1 ELSE 0 END) AS exitosos,
    SUM(CASE WHEN s.status = 'ERROR' THEN 1 ELSE 0 END) AS errores,
    ROUND(
        100.0 * SUM(CASE WHEN s.status = 'OK' THEN 1 ELSE 0 END) / COUNT(*),
        1
    ) AS pct_exito
FROM Scrapeo s
JOIN Fuente f ON s.fuente_id = f.id
WHERE MONTH(s.timestamp_ejecucion) = MONTH(GETDATE())
  AND YEAR(s.timestamp_ejecucion) = YEAR(GETDATE())
GROUP BY f.nombre
ORDER BY pct_exito;
```

### 18.5  Diferencia de filas entre última y anteúltima ejecución

```sql
WITH comparacion AS (
    SELECT
        s.fuente_id,
        s.timestamp_ejecucion,
        s.rows_extraidas,
        LAG(s.rows_extraidas) OVER (
            PARTITION BY s.fuente_id
            ORDER BY s.timestamp_ejecucion DESC
        ) AS filas_anteriores,
        ROW_NUMBER() OVER (
            PARTITION BY s.fuente_id
            ORDER BY s.timestamp_ejecucion DESC
        ) AS rn
    FROM Scrapeo s
    WHERE s.status = 'OK'
)
SELECT
    f.nombre AS fuente,
    c.rows_extraidas AS ultimas_filas,
    c.filas_anteriores AS anteriores,
    c.rows_extraidas - ISNULL(c.filas_anteriores, 0) AS diferencia
FROM comparacion c
JOIN Fuente f ON c.fuente_id = f.id
WHERE c.rn = 1
ORDER BY diferencia DESC;
```

---

## 19. 🪤  Preguntas trampa de SQL

📖 **In English:** Common SQL interview traps: implicit vs explicit JOINs, NULL handling in aggregates, HAVING vs WHERE, set-based thinking vs cursors, and DELETE vs TRUNCATE differences.

### 19.1  ¿WHERE filtra antes o después de GROUP BY?

**Antes.** `WHERE` filtra filas individuales **antes** de agrupar. `HAVING`
filtra grupos **después**.

### 19.2  ¿Qué pasa si JOIN dos tablas sin ON?

Hacés un `CROSS JOIN` — producto cartesiano. Cada fila de A con cada fila de B.
Si A tiene 100 filas y B tiene 1000, resultado = 100.000 filas. Casi nunca
querés eso.

### 19.3  ¿COUNT(*) vs COUNT(columna)?

- `COUNT(*)` cuenta **todas** las filas (incluye NULLs)
- `COUNT(columna)` cuenta filas donde `columna IS NOT NULL`

```sql
SELECT COUNT(*) FROM Scrapeo;         -- 1000 (todas)
SELECT COUNT(mensaje_error) FROM Scrapeo; -- 50 (solo las que tienen error)
```

### 19.4  ¿Cómo encontrás duplicados?

```sql
SELECT tipo_doc, nro_doc, COUNT(*)
FROM Entidad
GROUP BY tipo_doc, nro_doc
HAVING COUNT(*) > 1;
```

### 19.5  ¿Cuál es la diferencia entre DELETE y TRUNCATE?

| DELETE | TRUNCATE |
| :------- | :--------- |
| `DELETE FROM Tabla` | `TRUNCATE TABLE Tabla` |
| Borra fila por fila (lento) | Borra todo rápido (minimo logging) |
| Resetea IDENTITY? | No | Sí |
| Con WHERE? | Sí (`DELETE FROM Tabla WHERE id > 100`) | No |
| Transactional? | Sí (rollbackable) | Sí pero depende |

### 19.6  ¿Qué es un NULL y cómo se compara?

`NULL` no es un valor, es **ausencia de valor**. No podés usar `= NULL`.
Usá `IS NULL` o `IS NOT NULL`.

```sql
WHERE status = NULL    -- ❌ siempre falso
WHERE status IS NULL   -- ✅ correcto
```

### 19.7  ¿`IN` vs `EXISTS`?

```sql
-- IN (primero calcula toda la subquery):
SELECT * FROM Scrapeo WHERE fuente_id IN (SELECT id FROM Fuente WHERE activo = 1);

-- EXISTS (corta cuando encuentra el primero — más rápido si la lista es grande):
SELECT * FROM Scrapeo s WHERE EXISTS (
    SELECT 1 FROM Fuente f WHERE f.id = s.fuente_id AND f.activo = 1
);
```

`EXISTS` suele ser más rápido porque puede cortar al primer match.

---

## 20. ⚡  Cheatsheet SQL Server

```sql
-- ════════════════════════════════════════════════════════════════
-- 📝  SELECT
-- ════════════════════════════════════════════════════════════════
SELECT TOP 10 col1, col2                    -- primeras 10 filas
FROM Tabla
WHERE col = 'valor' AND col2 > 5            -- filtro
ORDER BY col DESC                           -- orden descendente
OFFSET 20 ROWS FETCH NEXT 10 ROWS ONLY;     -- paginación (página 3)

-- ════════════════════════════════════════════════════════════════
-- 🔗  JOINS
-- ════════════════════════════════════════════════════════════════
SELECT a.col, b.col
FROM TablaA a
INNER JOIN TablaB b ON a.id = b.id;         -- solo lo que está en ambas
LEFT JOIN TablaB b ON a.id = b.id;          -- todo de A, lo que haya de B

-- ════════════════════════════════════════════════════════════════
-- 📊  GROUP BY
-- ════════════════════════════════════════════════════════════════
SELECT col, COUNT(*), AVG(col2), SUM(col3)
FROM Tabla
WHERE condicion                              -- filtra ANTES
GROUP BY col
HAVING COUNT(*) > 5;                         -- filtra DESPUÉS

-- ════════════════════════════════════════════════════════════════
-- 📅  FECHAS
-- ════════════════════════════════════════════════════════════════
GETDATE()                                    -- ahora
DATEADD(day, -7, GETDATE())                  -- hace 7 días
DATEDIFF(day, fecha1, fecha2)                -- diferencia en días
YEAR(fecha), MONTH(fecha), DAY(fecha)        -- partes

-- ════════════════════════════════════════════════════════════════
-- 📝  STRINGS
-- ════════════════════════════════════════════════════════════════
CONCAT(a, ' ', b)                            -- unir (maneja NULL)
SUBSTRING(texto, 1, 10)                      -- extraer
CHARINDEX(' ', texto)                         -- buscar posición
LEN(texto)                                   -- longitud
REPLACE(texto, 'v iejo', 'nuevo')            -- reemplazar

-- ════════════════════════════════════════════════════════════════
-- 🪟  WINDOW FUNCTIONS
-- ════════════════════════════════════════════════════════════════
ROW_NUMBER() OVER (
    PARTITION BY col
    ORDER BY col DESC
) AS rn                                      -- numerar por grupo
LAG(col) OVER (PARTITION BY col ORDER BY col)  -- fila anterior

-- ════════════════════════════════════════════════════════════════
-- 📝  MERGE (upsert)
-- ════════════════════════════════════════════════════════════════
MERGE INTO Target AS t
USING (SELECT ? AS col1, ? AS col2) AS s
    ON t.col1 = s.col1
WHEN MATCHED AND t.hash != s.hash THEN
    UPDATE SET t.col = s.col
WHEN NOT MATCHED THEN
    INSERT (col1, col2) VALUES (s.col1, s.col2);

-- ════════════════════════════════════════════════════════════════
-- 🔐  TRANSACCIONES
-- ════════════════════════════════════════════════════════════════
BEGIN TRY
    BEGIN TRANSACTION;
        -- queries
    COMMIT;
END TRY
BEGIN CATCH
    ROLLBACK;
    SELECT ERROR_MESSAGE(), ERROR_LINE();
END CATCH;

-- ════════════════════════════════════════════════════════════════
-- 🏷️  POSTGRES → SQL SERVER
-- ════════════════════════════════════════════════════════════════
-- SERIAL         → INT IDENTITY(1,1)
-- LIMIT 10       → SELECT TOP 10
-- LIMIT OFFSET   → OFFSET...FETCH NEXT
-- NOW()          → GETDATE()
-- ON CONFLICT    → MERGE
-- DISTINCT ON    → ROW_NUMBER() OVER (PARTITION BY)
-- LENGTH(str)    → LEN(str)
-- ||             → + o CONCAT()
```

---

## 📖 Technical English — Key Vocabulary

| English | Spanish | Context |
| --------- | --------- | --------- |
| query | consulta | SQL query to retrieve data |
| join | combinación / cruce | JOIN tables on a key |
| index | índice | index for fast data access |
| scan | recorrido completo | Clustered Index Scan — reading whole table |
| seek | búsqueda por índice | Index Seek — efficient lookup |
| execution plan | plan de ejecución | query execution plan in SSMS |
| transaction | transacción | ACID transaction |
| window function | función de ventana | ROW_NUMBER(), LAG(), RANK() |

    ---
    
    ## 21. 🐛 Performance Debugging en SQL Server
    
    📖 **In English:** When SQL Server is slow, don't guess. Read the wait stats. They tell you exactly where the bottleneck is.
    
    ### 21.1 Wait Stats — El primer lugar para mirar
    
    Cuando SQL Server está lento, no optimices nada sin medir primero. Ejecutá:
    
    ```sql
    -- ¿Qué está esperando SQL Server?
    SELECT TOP 10
        wait_type,
        wait_time_ms / 1000 AS wait_time_sec,
        waiting_tasks_count,
        wait_time_ms / NULLIF(waiting_tasks_count, 0) AS avg_wait_ms
    FROM sys.dm_os_wait_stats
    WHERE wait_type NOT IN (
        'BROKER_EVENTHANDLER', 'BROKER_RECEIVE_WAITFOR', 'BROKER_TASK_STOP',
        'BROKER_TO_FLUSH', 'BROKER_TRANSMITTER', 'CHECKPOINT_QUEUE',
        'CHKPT', 'CLR_AUTO_EVENT', 'CLR_MANUAL_EVENT', 'CLR_SEMAPHORE',
        'DBMIRROR_DBM_EVENT', 'DBMIRROR_EVENTS_QUEUE', 'DBMIRROR_WORKER_QUEUE',
        'DBMIRRORING_CMD', 'DIRTY_PAGE_POLL', 'DISPATCHER_QUEUE_SEMAPHORE',
        'EXECSYNC', 'FSAGENT', 'FT_IFTS_SCHEDULER_IDLE_WAIT', 'FT_IFTSHC_MUTEX',
        'HADR_CLUSAPI_CALL', 'HADR_FILESTREAM_IOMGR_IOCOMPLETION',
        'HADR_LOGCAPTURE_WAIT', 'HADR_NOTIFICATION_DEQUEUE',
        'HADR_TIMER_TASK', 'HADR_WORK_QUEUE', 'KSOURCE_WAKEUP',
        'LAZYWRITER_SLEEP', 'LOGMGR_QUEUE', 'MEMORY_ALLOCATION_EXT',
        'ONDEMAND_TASK_QUEUE', 'PREEMPTIVE_XE_CALLBACKEXECUTE',
        'PREEMPTIVE_XE_DISPATCHER', 'PREEMPTIVE_XE_TARGETINIT',
        'PREEMPTIVE_XE_TARGETSTART', 'PVS_PREEMPTIVE',
        'PWAIT_ALL_COMPONENTS_INITIALIZED', 'PWAIT_DIRECTLOGCONSUMER_GETNEXT',
        'QDS_PERSIST_TASK_MAIN_LOOP_SLEEP', 'QDS_ASYNC_QUEUE',
        'QDS_CLEANUP_STALE_QUERIES_TASK_MAIN_LOOP_SLEEP',
        'REQUEST_FOR_DEADLOCK_SEARCH', 'RESOURCE_QUEUE', 'SERVER_IDLE_CHECK',
        'SLEEP_BPOOL_FLUSH', 'SLEEP_DBSTARTUP', 'SLEEP_DCOMSTARTUP',
        'SLEEP_MASTERDBREADY', 'SLEEP_MASTERMDREADY',
        'SLEEP_MASTERUPGRADED', 'SLEEP_MSDBSTARTUP', 'SLEEP_SYSTEMTASK',
        'SLEEP_TASK', 'SLEEP_TEMPDBSTARTUP', 'SNI_HTTP_ACCEPT',
        'SP_SERVER_DIAGNOSTICS_SLEEP', 'SQLTRACE_BUFFER_FLUSH',
        'SQLTRACE_INCREMENTAL_FLUSH_SLEEP', 'SQLTRACE_WAIT_ENTRIES',
        'WAIT_FOR_RESULTS', 'WAITFOR', 'WAITFOR_TASKSHUTDOWN',
        'WAIT_XTP_RECOVERY', 'WAIT_XTP_HOST_WAIT', 'WAIT_XTP_OFFLINE_CKPT_NEW_LOG',
        'WAIT_XTP_CKPT_CLOSE', 'XE_DISPATCHER_JOIN', 'XE_DISPATCHER_WAIT',
        'XE_TIMER_EVENT'
    )
    ORDER BY wait_time_ms DESC;
    ```
    
    **Interpretación de wait stats:**
    
    | Wait type | Qué significa | Qué hacer |
    |:----------|:--------------|:----------|
    | **PAGEIOLATCH_** | El disco es lento. SQL Server espera que el disco lea/escriba páginas. | Revisar fragmentación de índices, cambiar a SSD, aumentar buffer pool (más memoria = menos lecturas de disco) |
    | **LCK_** | Lock contention. Una transacción espera que otra libere un lock. | Revisar transacciones largas, isolation level, queries que lockean muchas filas |
    | **WRITELOG** | Esperando que el log de transacciones se escriba al disco. | Log en disco lento, transacciones muy grandes, log file pequeño que crece constantemente |
    | **ASYNC_NETWORK_IO** | El cliente es lento consumiendo datos. | Revisar el cliente (la app), no SQL Server |
    | **SOS_SCHEDULER_YIELD** | CPU-bound. Una query consume mucho CPU. | Optimizar queries, agregar índices, revisar execution plans |
    | **RESOURCE_SEMAPHORE** | Falta de memoria para queries grandes (hash joins, sorts). | Aumentar memoria, optimizar memory grants |
    
    ### 21.2 Deadlocks
    
    Un deadlock ocurre cuando dos transacciones esperan recursos que la otra tiene lockeados:
    
    ```text
    T1: UPDATE TablaA → T2 tiene lock en TablaA
    T2: UPDATE TablaB → T1 tiene lock en TablaB
    → T1 espera a T2, T2 espera a T1 → DEADLOCK
    ```
    
    SQL Server elige una víctima y la mata con error 1205.
    
    #### Cómo capturar deadlocks
    
    ```sql
    -- Usar Extended Events (recomendado)
    CREATE EVENT SESSION [DeadlockCapture] ON SERVER
    ADD EVENT sqlserver.xml_deadlock_report
    ADD TARGET package0.event_file(SET filename = N'/var/log/deadlocks.xel');
    ALTER EVENT SESSION [DeadlockCapture] STATE = START;
    ```
    
    #### Cómo prevenir deadlocks
    
    1. **Accedé a los recursos en el mismo orden siempre.** Si todas las transacciones acceden primero a TablaA y después a TablaB, nunca hay deadlock.
    2. **Mantené las transacciones cortas.** Menos tiempo = menos chance de conflicto.
    3. **Usá isolation levels más bajos** (READ COMMITTED en vez de SERIALIZABLE).
    4. **Agregá índices** para que las updates lockeen menos filas.
    
    ### 21.3 Lock Contention
    
    **Síntoma:** queries lentas, waits `LCK_M_*` altos, usuarios reportan que "se traba".
    
    ```sql
    -- ¿Qué query está bloqueando?
    SELECT
        r.session_id AS blocked_spid,
        r.blocking_session_id AS blocking_spid,
        r.wait_type,
        r.wait_time,
        t.text AS sql_text
    FROM sys.dm_exec_requests r
    CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
    WHERE r.blocking_session_id > 0;
    ```
    
    **Soluciones:**
    
    | Estrategia | Descripción |
    |:-----------|:------------|
    | **READ COMMITTED SNAPSHOT** | Lecturas no lockean escrituras. Requiere configurar la DB. |
    | **Batch commits** | Commit cada N filas en vez de una transacción gigante. |
    | **Índices covering** | UPDATEs lockean menos filas porque encuentran rápido lo que necesitan. |
    | **NOWAIT / READPAST** | Saltar filas lockeadas (reportes que toleran datos ligeramente desactualizados). |
    
    ```sql
    -- Habilitar READ COMMITTED SNAPSHOT (una vez, requiere DB exclusiva)
    ALTER DATABASE ScrapingDB SET READ_COMMITTED_SNAPSHOT ON;
    ```
    
    ### 21.4 Fragmentación de índices
    
    Los índices se fragmentan con inserts/updates/deletes. Tablas con inserts frecuentes (como scrapers) necesitan mantenimiento.
    
    ```sql
    -- Revisar fragmentación
    SELECT
        OBJECT_NAME(ind.OBJECT_ID) AS TableName,
        ind.name AS IndexName,
        indexstats.avg_fragmentation_in_percent,
        indexstats.page_count
    FROM sys.dm_db_index_physical_stats(DB_ID(), NULL, NULL, NULL, NULL) indexstats
    INNER JOIN sys.indexes ind
        ON ind.object_id = indexstats.object_id
        AND ind.index_id = indexstats.index_id
    ORDER BY avg_fragmentation_in_percent DESC;
    
    -- Reorganizar (fragmentación 5-30%)
    ALTER INDEX ALL ON ScrapedData REORGANIZE;
    
    -- Reconstruir (fragmentación > 30%)
    ALTER INDEX ALL ON ScrapedData REBUILD WITH (ONLINE = ON);
    ```
    
    **Regla para scrapers:** si tu DB recibe inserts diarios, programá un job semanal de reconstrucción de índices.
    
    ### 21.5 El checklist de performance (cuando la DB está lenta)
    
    ```text
    1. Revisá wait stats (sys.dm_os_wait_stats) — ¿dónde espera la DB?
    2. Revisá queries lentas (sys.dm_exec_query_stats) — ¿qué está tardando?
    3. Revisá bloqueos (sys.dm_tran_locks) — ¿hay transacciones bloqueando?
    4. Revisá fragmentación (sys.dm_db_index_physical_stats) — ¿índices fragmentados?
    5. Revisá memoria (sys.dm_os_sys_memory) — ¿presión de memoria?
    6. Revisá I/O (sys.dm_io_virtual_file_stats) — ¿el disco es cuello de botella?
    ```
    
    **La regla de oro:** no optimices nada sin medir primero. El 90% de las veces, el bottleneck no está donde creés.
