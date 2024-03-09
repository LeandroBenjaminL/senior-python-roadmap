# 📝 Evaluación 8 — Arquitectura de Datos + Patrones

> **Temas:** ETL vs ELT, SCD, CDC, colas, patrones (Repository, Factory, Strategy, Observer)
> **Semana:** 8
> **Tiempo:** 30 min
> **Puntaje total:** 100 pts
> **Reglas:** Sin AI, sin Google, sin apuntes

---

## Instrucciones

- **30 minutos** con timer
- Sin ayuda externa

---

## 1. Verdadero/Falso (16 pts — 4 pts c/u)

**1.1** En ETL (Extract, Transform, Load), la transformación ocurre ANTES de cargar los datos al destino. En ELT, ocurre DESPUÉS.
V / F — Justificación:

**1.2** SCD Type 1 sobreescribe el registro anterior sin mantener histórico. SCD Type 2 crea un nuevo registro por cada cambio.
V / F — Justificación:

**1.3** CDC (Change Data Capture) en SQL Server captura cambios a nivel de fila en tiempo real, sin depender de timestamps en las tablas.
V / F — Justificación:

**1.4** El patrón Factory en Python se usa para crear familias de objetos relacionados sin especificar la clase concreta.
V / F — Justificación:

---

## 2. Multiple Choice (20 pts — 5 pts c/u)

**2.1** ¿Cuándo preferirías ELT sobre ETL en un contexto de scraping?

- a) Cuando los datos scrapeados necesitan limpieza pesada antes de cargarse
- b) Cuando los datos crudos se necesitan rápidamente y la transformación puede esperar
- c) Siempre, ELT es superior
- d) Cuando la base de datos no soporta transformaciones complejas

**2.2** El patrón Repository es útil en un scraper porque:

- a) Abstrae la lógica de almacenamiento, permitiendo cambiar de SQL Server a PostgreSQL sin modificar los scrapers
- b) Crea scrapers para diferentes fuentes
- c) Maneja la concurrencia de requests HTTP
- d) Define el esquema de validación de datos

**2.3** ¿Qué ventaja tiene Kafka sobre Redis Queue para un pipeline de scraping de alto volumen?

- a) Kafka es más simple de configurar
- b) Kafka ofrece persistencia, replay de mensajes, y retención basada en tiempo/tamaño
- c) Kafka consume menos memoria
- d) Kafka es más rápido para colas pequeñas

**2.4** SCD Type 2 es apropiado para precios scrapeados porque:

- a) Solo importa el precio actual
- b) Permite consultar el precio HISTÓRICO de un producto en cualquier fecha
- c) Ocupa menos espacio que Type 1
- d) No necesita fechas de vigencia

---

## 3. Código / Diseño (35 pts)

**3.1 (15 pts)** Diseñá la estructura de tabla SCD Type 2 para precios de productos scrapeados. Incluí: columnas, índices, y el MERGE que cierra la versión anterior e inserta la nueva.

**3.2 (10 pts)** Escribí una implementación del patrón Repository que abstraiga el almacenamiento de resultados del scraper. Debe tener: `save_price(product)` y `get_price_history(product_id)`.

**3.3 (10 pts)** Describí cómo implementarías el patrón Observer para notificar cuando un precio cambia significativamente (>10%).

---

## 4. Pregunta conceptual (29 pts)

**"Compará ETL vs ELT para un pipeline de scraping. ¿En qué casos usarías uno u otro? ¿Dónde pondrías la transformación si tenés datos crudos (HTML) + datos parseados + datos validados?"**

---

## 5. Clave de respuestas

### 1. V/F

**1.1:** **Verdadero.** ETL transforma antes de cargar (los datos llegan "limpios" al destino). ELT carga crudo y transforma después en el destino (ej: con dbt, SQL views, o stored procedures).
**1.2:** **Verdadero.** SCD1 pisa el valor anterior (no hay histórico). SCD2 crea un nuevo registro por cambio con valid_from/valid_to.
**1.3:** **Verdadero.** CDC lee el transaction log de SQL Server y captura INSERTs, UPDATEs, DELETEs sin necesidad de modificar las tablas (sin triggers ni timestamp columns).
**1.4:** **Verdadero.** Factory es un patrón creacional que delega la instanciación de objetos a una fábrica. Útil en scraping para crear el scraper específico según el dominio.

### 2. Multiple Choice

**2.1:** **b.** ELT: cargar crudo rápido, transformar después. Ideal para scraping donde querés persistir el HTML rápido y después parsear/transformar.
**2.2:** **a.** Repository abstrae la capa de datos. Si cambiás de SQL Server a PostgreSQL, solo cambiás el Repository, no los scrapers.
**2.3:** **b.** Kafka persiste mensajes en disco, permite replay (reprocesar mensajes), y configura retención por tiempo o tamaño. Redis Queue es en memoria (con persistencia opcional pero no diseñada para alto volumen).
**2.4:** **b.** SCD2 mantiene histórico completo: podés consultar el precio de un producto en cualquier fecha del pasado. Esencial para análisis de tendencias.

### 3. Código/Diseño

**3.1 Tabla SCD2 + MERGE:**

```sql
CREATE TABLE precios_historico (
    id INT IDENTITY PRIMARY KEY,
    producto_id VARCHAR(50) NOT NULL,
    fuente VARCHAR(100),
    precio DECIMAL(10,2) NOT NULL,
    valid_from DATETIME2 NOT NULL,
    valid_to DATETIME2 NULL,
    is_current BIT DEFAULT 1,
    created_at DATETIME2 DEFAULT GETDATE()
);
CREATE INDEX IX_precios_activos ON precios_historico(producto_id, is_current);
CREATE INDEX IX_precios_fecha ON precios_historico(producto_id, valid_from, valid_to);

-- MERGE: cerrar versión anterior + insertar nueva en un solo paso
```

**3.2 Repository pattern:**

```python
from abc import ABC, abstractmethod

class PriceRepository(ABC):
    @abstractmethod
    def save_price(self, product_id: str, precio: float, fuente: str): ...
    @abstractmethod
    def get_price_history(self, product_id: str) -> list: ...

class SqlServerPriceRepository(PriceRepository):
    def save_price(self, product_id, precio, fuente):
        # Implementar con MERGE + SCD2
        ...
    def get_price_history(self, product_id):
        cursor.execute("SELECT * FROM precios_historico WHERE producto_id = ?", product_id)
        return cursor.fetchall()
```

**3.3 Observer:**

```python
class PriceAlertObserver:
    def on_price_change(self, product_id, precio_anterior, precio_nuevo):
        cambio = abs(precio_nuevo - precio_anterior) / precio_anterior
        if cambio > 0.10:
            notify(f"💰 {product_id}: {precio_anterior} → {precio_nuevo} ({cambio:.1%})")
```

### 4. Conceptual

**ETL:** Transformar antes de cargar. Ventajas: datos limpios desde el inicio, schema definido. Desventajas: más latencia hasta que los datos están disponibles, más carga en el scraper.

**ELT:** Cargar crudo, transformar después. Ventajas: datos disponibles rápido (raw), el destino (DB/data warehouse) hace la transformación (más escalable). Desventajas: datos sucios en DB, transformación puede ser lenta si la DB no está optimizada.

**Para scraping:** ELT suele ganar. El scraper produce raw HTML → se guarda rápido (S3 o staging). Después, un worker parsea y valida. La transformación final (joins, agregaciones) se hace en SQL. Esto desacopla la extracción de la transformación.

---

## 📊 Auto-evaluación

| Sección | Puntos | Tu puntaje |
|:--------|:------:|:----------:|
| 1. V/F | 16 | /16 |
| 2. Multiple Choice | 20 | /20 |
| 3. Código/Diseño | 35 | /35 |
| 4. Conceptual | 29 | /29 |
| **Total** | **100** | **/100** |

---

---

## 🇬🇧 English Section

Answer in English: Explain the difference between ETL and ELT. What is SCD Type 2 and when would you use it? How does Change Data Capture work in SQL Server?
