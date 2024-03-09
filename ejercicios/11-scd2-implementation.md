# 🏋️ Ejercicio 11 — SCD Type 2: Histórico de Precios con MERGE + CDC

> **Nivel 2 | Semana 8**
> **Temas:** SCD Type 2, MERGE avanzado, CDC, Window Functions
> **Teoría relacionada:** `teoria/02-sql-server.md` (secciones 8-9, 14), `teoria/11-arquitectura-datos.md` (sección 3)

---

## 🎯 Objetivo


📖 **In English:** Implement SCD Type 2 in SQL Server with MERGE. Track historical price changes with valid_from, valid_to, and is_current columns.

Diseñar e implementar un modelo SCD Type 2 para histórico de precios scrapeados, con MERGE que cierra versiones anteriores y crea nuevas, consultas analíticas con Window Functions, y CDC para capturar cambios.

## 📝 Consigna

### 1. Crear la tabla SCD Type 2

```sql
CREATE TABLE dim_producto_scd2 (
    producto_id    VARCHAR(20) NOT NULL,
    nombre         VARCHAR(200),
    precio         DECIMAL(10, 2) NOT NULL,
    moneda         VARCHAR(3) DEFAULT 'ARS',
    fecha_desde    DATETIME2 NOT NULL,
    fecha_hasta    DATETIME2,
    activo         BIT DEFAULT 1,
    version        INT NOT NULL,
    hash_contenido VARCHAR(64),          -- hash SHA256 de los campos para detectar cambios

    CONSTRAINT pk_dim_producto PRIMARY KEY (producto_id, version)
);
```

### 2. MERGE SCD2 con OUTPUT

Escribí un MERGE que:

- Si el producto no existe → INSERT con versión 1, activo=1
- Si el producto existe y el precio cambió → UPDATE set activo=0, fecha_hasta=GETDATE() + INSERT nueva versión
- Si el producto existe y el precio no cambió → no hace nada
- OUTPUT: devolver qué acción se tomó y los IDs afectados

```sql
CREATE PROCEDURE usp_upsert_producto_scd2
    @producto_id VARCHAR(20),
    @nombre VARCHAR(200),
    @precio DECIMAL(10,2),
    @moneda VARCHAR(3) = 'ARS'
AS
BEGIN
    DECLARE @hash VARCHAR(64);
    SET @hash = CONVERT(VARCHAR(64), HASHBYTES('SHA2_256',
        CONCAT(@producto_id, @nombre, @precio, @moneda)), 2);

    -- MERGE con SCD2
    BEGIN TRANSACTION;

    -- Cerrar versión anterior si cambió
    UPDATE dim_producto_scd2
    SET activo = 0, fecha_hasta = GETDATE()
    WHERE producto_id = @producto_id
      AND activo = 1
      AND hash_contenido <> @hash;

    -- Insertar nueva versión (solo si cambió)
    IF NOT EXISTS (
        SELECT 1 FROM dim_producto_scd2
        WHERE producto_id = @producto_id AND activo = 1
    )
    BEGIN
        INSERT INTO dim_producto_scd2 (
            producto_id, nombre, precio, moneda,
            fecha_desde, activo, version, hash_contenido
        )
        VALUES (
            @producto_id, @nombre, @precio, @moneda,
            GETDATE(), 1,
            ISNULL((SELECT MAX(version) FROM dim_producto_scd2 WHERE producto_id = @producto_id), 0) + 1,
            @hash
        );

        PRINT 'INSERT: Nueva versión creada';
    END
    ELSE
    BEGIN
        PRINT 'NO_ACTION: Sin cambios';
    END

    COMMIT;
END;
```

### 3. Consultas analíticas con Window Functions

```sql
-- Precio actual de cada producto (versión activa)
SELECT producto_id, nombre, precio
FROM dim_producto_scd2
WHERE activo = 1;

-- Precio de un producto en una fecha específica
DECLARE @fecha DATE = '2026-04-01';

SELECT producto_id, precio, fecha_desde, fecha_hasta
FROM dim_producto_scd2
WHERE producto_id = 'P001'
  AND @fecha BETWEEN CAST(fecha_desde AS DATE) AND ISNULL(CAST(fecha_hasta AS DATE), '9999-12-31');

-- Cuántas veces cambió cada producto (versiones totales)
SELECT producto_id, COUNT(*) AS cambios, MAX(precio) - MIN(precio) AS variacion
FROM dim_producto_scd2
GROUP BY producto_id
HAVING COUNT(*) > 1
ORDER BY cambios DESC;

-- Precio mínimo y máximo histórico con LAG para calcular delta
SELECT producto_id, precio, fecha_desde,
       LAG(precio) OVER (PARTITION BY producto_id ORDER BY version) AS precio_anterior,
       precio - LAG(precio) OVER (PARTITION BY producto_id ORDER BY version) AS delta
FROM dim_producto_scd2
WHERE producto_id = 'P001'
ORDER BY version;
```

### 4. CDC (opcional, avanzado)

```sql
-- Habilitar CDC en dim_producto_scd2
EXEC sys.sp_cdc_enable_db;
EXEC sys.sp_cdc_enable_table
    @source_schema = 'dbo',
    @source_name   = 'dim_producto_scd2',
    @capture_instance = 'cdc_precios';

-- Leer cambios
DECLARE @from_lsn binary(10) = sys.fn_cdc_get_min_lsn('cdc_precios');
DECLARE @to_lsn binary(10) = sys.fn_cdc_get_max_lsn();

SELECT *
FROM cdc.fn_cdc_get_all_changes_cdc_precios(@from_lsn, @to_lsn, N'all update old');
```

### 5. Tests con Testcontainers

Verificá con Testcontainers (ejercicio 10) que:

- [ ] El primer INSERT de un producto crea versión 1, activo=1
- [ ] Si el precio cambia: versión anterior se cierra (fecha_hasta NOT NULL, activo=0), nueva versión se crea con activo=1 y version+1
- [ ] Si el precio no cambia: no se inserta nueva versión
- [ ] La consulta por fecha devuelve el precio correcto
- [ ] CDC captura los cambios (verificable con `sys.fn_cdc_get_all_changes_...`)

## ✅ Criterios de aceptación

- [ ] El stored procedure `usp_upsert_producto_scd2` maneja INSERT/UPDATE/NO_ACTION correctamente
- [ ] La consulta por fecha histórica devuelve el precio correcto para cualquier día
- [ ] `ROW_NUMBER() OVER (PARTITION BY producto_id ORDER BY version)` identifica la versión activa
- [ ] CDC captura los INSERT y UPDATE (verificable con las funciones de CDC)
- [ ] Los tests con Testcontainers validan todo automáticamente

## 💡 Ayuda

- `HASHBYTES('SHA2_256', CONCAT(...))` genera un hash único de los campos. Si el hash no cambia, no hay modificación real.
- `ISNULL(MAX(version), 0) + 1` calcula la nueva versión. O usá `ROW_NUMBER()` en el INSERT.
- Para CDC: necesitás SQL Server Developer o Enterprise Edition
- Probá con 3 casos: `('P001', 'Prod A', 100)`, después `('P001', 'Prod A', 150)` (cambia), después `('P001', 'Prod A', 150)` (no cambia)

---

> 💬 **Narrate in English:** Describe each step aloud while coding.
> *"First I set up the configuration, then I process the data..."*

