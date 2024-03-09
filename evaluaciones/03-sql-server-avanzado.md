# 📝 Evaluación 2 — SQL Server Avanzado

> **Temas:** MERGE, Window Functions, Execution Plans, SCD2, CTEs, índices
> **Semana:** 3-4
> **Tiempo:** 35 min
> **Puntaje total:** 100 pts
> **Reglas:** Sin AI, sin Google, sin apuntes

---

## Instrucciones

- **35 minutos** exactos con timer
- **Sin ayuda externa**
- Respondé en documento aparte
- Corregí con la clave (sección 7)

---

## 1. Verdadero/Falso (20 pts — 4 pts c/u)

**1.1** Una CTE recursiva puede reemplazar un cursor en SQL Server para procesar jerarquías y es más performante.
V / F — Justificación:

**1.2** `NOLOCK` es equivalente a nivel de aislamiento READ UNCOMMITTED y es seguro para consultas de scraping que solo leen datos.
V / F — Justificación:

**1.3** Un `MERGE` con `OUTPUT` permite capturar las filas insertadas, actualizadas y eliminadas en una sola operación.
V / F — Justificación:

**1.4** En un execution plan, un "Index Scan" siempre es peor que un "Index Seek".
V / F — Justificación:

**1.5** SCD Type 2 mantiene histórico de cambios creando un nuevo registro por cada cambio, con fechas de vigencia.
V / F — Justificación:

---

## 2. Multiple Choice (20 pts — 5 pts c/u)

**2.1** ¿Qué ventaja tiene `MERGE` sobre un `INSERT` + `UPDATE` separados?

- a) MERGE es siempre más rápido que INSERT+UPDATE
- b) MERGE es atómico: no hay ventana entre el INSERT y el UPDATE donde otro proceso pueda interferir
- c) MERGE no necesita transacción explícita
- d) MERGE funciona sin conexión a la base de datos

**2.2** ¿Cuándo un `Index Scan` es mejor que un `Index Seek`?

- a) Cuando la tabla tiene menos de 1000 filas
- b) Cuando la query necesita más del 20-30% de las filas de la tabla (el scan evita RID lookups)
- c) Cuando el índice es clustered
- d) Nunca, el Seek es siempre superior

**2.3** ¿Qué hace `ROW_NUMBER() OVER (PARTITION BY fuente ORDER BY updated_at DESC)` en SQL?

- a) Asigna un número de fila único por cada fila de la tabla
- b) Numera las filas dentro de cada grupo (fuente), ordenadas por fecha descendente
- c) Ordena la tabla por fuente y updated_at
- d) Cuenta cuántas filas hay por fuente

**2.4** Para implementar SCD Type 2 en un scraper de precios, ¿qué campos son necesarios además de los datos del producto?

- a) valid_from, valid_to, is_current
- b) created_at, updated_at
- c) version_number, batch_id
- d) start_date, end_date, active_flag

---

## 3. Escribir SQL (30 pts)

Tenés esta tabla de staging de scrapers:

```sql
CREATE TABLE staging_precios (
    fuente VARCHAR(100),
    producto_id VARCHAR(50),
    titulo VARCHAR(200),
    precio DECIMAL(10,2),
    scraped_at DATETIME2 DEFAULT GETDATE()
);
```

**3.1 (15 pts)** Escribí un `MERGE` que inserte o actualice la tabla `productos` (id, titulo, precio, ultima_actualizacion) usando MERGE con OUTPUT para devolver las acciones realizadas. Usá `staging_precios` como origen.

**3.2 (10 pts)** Escribí una query que use `ROW_NUMBER()` para encontrar los 5 productos más caros de cada fuente.

**3.3 (5 pts)** Escribí una CTE recursiva que genere una jerarquía de categorías (id, nombre, padre_id) hasta 3 niveles de profundidad.

---

## 4. Análisis de Execution Plan (15 pts)

Esta query tiene un problema de performance:

```sql
SELECT p.id, p.titulo, p.precio, s.nombre as
FROM productos p
LEFT JOIN fuentes s ON UPPER(TRIM(p.fuente_id)) = s.id
WHERE p.ultima_actualizacion >= '2026-07-01'
  AND p.precio > 1000
ORDER BY p.precio DESC;
```

**Respondé:**

1. (5 pts) ¿Por qué `UPPER(TRIM(p.fuente_id))` mata la performance del JOIN?
2. (5 pts) ¿Qué índice(s) crearías para optimizar esta query?
3. (5 pts) Reescribí el WHERE sin funciones en la columna para que sea SARGable.

---

## 5. Pregunta conceptual (15 pts)

**"Diseñá una tabla SCD Type 2 para precios scrapeados diariamente. Explicá: estructura, cómo detectás si el precio cambió, cómo cerrás la versión anterior, cómo consultás el precio histórico de un producto en una fecha específica."**

Tu respuesta debe incluir SQL y explicación conceptual.

---

## 6. Clave de respuestas

### 1. Verdadero/Falso

**1.1** **Verdadero.** Las CTEs recursivas reemplazan cursores para datos jerárquicos (empleados, categorías). Son más performantes porque operan en set-based logic en vez de row-by-row.

**1.2** **Falso.** NOLOCK/READ UNCOMMITTED permite dirty reads, non-repeatable reads, y phantom reads. En un scraper de precios, podría leer datos que después se rollbackean. Un Senior sabe que NOLOCK no es "seguro" — es una decisión consciente con trade-offs.

**1.3** **Verdadero.** `MERGE` con `OUTPUT $action, inserted.*, deleted.*` captura qué pasó con cada fila en una sola operación atómica.

**1.4** **Falso.** Un Index Scan puede ser mejor si la query necesita >20-30% de las filas (el Seek + RID Lookup sería más costoso). La decisión depende de la selectividad de la query.

**1.5** **Verdadero.** SCD2 (Slowly Changing Dimension Type 2) crea un nuevo registro por cada cambio con `valid_from`, `valid_to`, y un flag `is_current`. Permite consultas históricas point-in-time.

### 2. Multiple Choice

**2.1:** **b.** MERGE es atómico — no hay ventana entre el insert condicional y el update. En INSERT+UPDATE separados, otro proceso podría insertar la misma fila entre medio causando duplicados o violación de PK.

**2.2:** **b.** Cuando la query accede a >20-30% de las filas, un Scan que lee páginas secuencialmente es más eficiente que un Seek (búsqueda binaria en el B-tree) + RID Lookup por cada fila.

**2.3:** **b.** PARTITION BY fuente reinicia el contador por cada fuente. ORDER BY updated_at DESC asigna 1 a la más reciente de cada grupo.

**2.4:** **a.** `valid_from` (fecha inicio de vigencia), `valid_to` (fecha fin, NULL si es actual), `is_current` (flag para consultas rápidas). También puede incluir `version_number`.

### 3. SQL

**3.1 MERGE con OUTPUT:**

```sql
MERGE INTO productos AS target
USING staging_precios AS source
ON target.id = source.producto_id
WHEN MATCHED AND (target.precio != source.precio OR target.titulo != source.titulo) THEN
    UPDATE SET precio = source.precio, titulo = source.titulo,
               ultima_actualizacion = source.scraped_at
WHEN NOT MATCHED THEN
    INSERT (id, titulo, precio, ultima_actualizacion)
    VALUES (source.producto_id, source.titulo, source.precio, source.scraped_at)
OUTPUT $action, inserted.id, inserted.precio;
```

**3.2 ROW_NUMBER:**

```sql
WITH ranked AS (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY fuente ORDER BY precio DESC) AS rn
    FROM staging_precios
)
SELECT * FROM ranked WHERE rn <= 5;
```

**3.3 CTE recursiva:**

```sql
WITH jerarquia AS (
    SELECT id, nombre, padre_id, 1 AS nivel
    FROM categorias
    WHERE padre_id IS NULL
    UNION ALL
    SELECT c.id, c.nombre, c.padre_id, j.nivel + 1
    FROM categorias c
    INNER JOIN jerarquia j ON c.padre_id = j.id
    WHERE j.nivel < 3
)
SELECT * FROM jerarquia;
```

### 4. Execution Plan

1. `UPPER(TRIM(p.fuente_id))` hace que SQL Server no pueda usar el índice en el JOIN porque la columna está transformada. Aunque haya un índice en `fuente_id`, no se puede buscar por `UPPER(TRIM(fuente_id))`. Causa un Index Scan + Table Spool.

2. Índice covering: `CREATE INDEX IX_productos_fecha_precio ON productos (ultima_actualizacion, precio) INCLUDE (id, titulo, fuente_id)` — cubre el WHERE y evita key lookups.

3. `WHERE p.ultima_actualizacion >= '2026-07-01' AND p.precio > 1000` — las columnas están sin funciones, es SARGable.

### 5. Conceptual - SCD2

```sql
CREATE TABLE precios_historico (
    id INT IDENTITY PRIMARY KEY,
    producto_id VARCHAR(50),
    fuente VARCHAR(100),
    titulo VARCHAR(200),
    precio DECIMAL(10,2),
    valid_from DATETIME2 NOT NULL,
    valid_to DATETIME2,  -- NULL = vigente
    is_current BIT DEFAULT 1
);

-- Detectar cambio y cerrar versión anterior
MERGE precios_historico AS target
USING staging_precios AS source
ON target.producto_id = source.producto_id AND target.is_current = 1
WHEN MATCHED AND target.precio != source.precio THEN
    UPDATE SET valid_to = source.scraped_at, is_current = 0
OUTPUT source.producto_id, source.titulo, source.precio,
       source.scraped_at, NULL, 1 AS is_current
INTO precios_historico (producto_id, titulo, precio, valid_from, valid_to, is_current);

-- Consultar precio en fecha específica
SELECT producto_id, precio
FROM precios_historico
WHERE producto_id = 'P001'
  AND '2026-06-15' BETWEEN valid_from AND ISNULL(valid_to, '9999-12-31');
```

---

## 📊 Auto-evaluación

| Sección | Puntos | Tu puntaje |
|:--------|:------:|:----------:|
| 1. V/F justificado | 20 | /20 |
| 2. Multiple Choice | 20 | /20 |
| 3. Escribir SQL | 30 | /30 |
| 4. Execution Plan | 15 | /15 |
| 5. Conceptual | 15 | /15 |
| **Total** | **100** | **/100** |

---

---

## 🇬🇧 English Section

Answer in English: Explain the difference between clustered and non-clustered indexes. When would you use a covering index? What is SARGability and why does it matter for query performance?
