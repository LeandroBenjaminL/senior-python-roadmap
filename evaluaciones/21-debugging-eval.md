# 🐛 Evaluación: Debugging en vivo

> **Tipo:** Debugging Simulado
> **Duración estimada:** 30-45 minutos
> **Evalúa:** Capacidad de diagnosticar bugs usando metodología, no intuición
> **Modalidad:** Te presentamos 3 escenarios de debugging. Para cada uno, describí tu proceso de diagnóstico.

---

## 📋 Instrucciones

Para cada escenario:

1. **Formulá una hipótesis** basada en la evidencia disponible
2. **Diseñá un experimento** para confirmarla o descartarla
3. **Describí el fix** si llegás a la causa raíz

**No importa si no llegás al bug exacto.** Lo que evalúa es el **proceso**: cómo pensás, qué preguntás, cómo descartás hipótesis.

**Criterios de evaluación:**

| Criterio | Peso | Lo que buscamos |
| :--------- | :----: | :---------------- |
| Proceso metódico | 30% | Hipótesis → experimento → conclusión (no random guessing) |
| Hipótesis relevantes | 25% | No perdés tiempo en hipótesis descabelladas |
| Uso de evidencia | 20% | Basás tus hipótesis en los logs/datos disponibles |
| Profundidad | 15% | Llegás a causa raíz, no al síntoma |
| Comunicación | 10% | Explicás claro tu proceso |

---

## 🔍 Escenario 1: El scraper que deja de insertar datos

### Contexto

Tenés un scraper de boletines oficiales que funciona hace 6 meses sin problemas. Hoy te llega una alerta: "No se insertaron datos en las últimas 2 horas".

Revisás los logs y encontrás esto:

```
[09:00:01] INFO - Scraper iniciado. 15 fuentes a procesar.
[09:00:02] INFO - Procesando fuente: Boletín Oficial Nacional
[09:00:05] INFO - HTTP 200 OK (2.3s) - https://boletin.ejemplo.gob.ar
[09:00:05] INFO - Parsing HTML...
[09:00:06] INFO - 250 registros encontrados
[09:00:06] INFO - Insertando en DB...
[09:00:07] INFO - 250 registros insertados ✅
[09:00:07] INFO - Procesando fuente: Boletín Provincia Buenos Aires
[09:00:10] INFO - HTTP 200 OK (3.1s) - https://ba.boletin.gob.ar
[09:00:10] INFO - Parsing HTML...
[09:00:12] INFO - 180 registros encontrados
[09:00:12] INFO - Insertando en DB...
[09:00:13] INFO - 180 registros insertados ✅
... (sigue normal hasta las 10:30)
[10:30:00] INFO - Procesando fuente: Boletín Córdoba
[10:30:03] WARN - Slow query (4.2s): SELECT COUNT(*) FROM ScrapedData WHERE source='Cordoba'
[10:30:03] INFO - HTTP 200 OK (2.8s) - https://cba.boletin.gob.ar
[10:30:03] INFO - Parsing HTML...
[10:30:05] INFO - 120 registros encontrados
[10:30:05] INFO - Insertando en DB...
[10:30:06] INFO - 120 registros insertados ✅
[10:35:00] INFO - Procesando fuente: Boletín Santa Fe
[10:35:02] WARN - Slow query (5.1s): SELECT COUNT(*) FROM ScrapedData WHERE source='SantaFe'
[10:35:02] INFO - HTTP 200 OK (3.0s) - https://sf.boletin.gob.ar
[10:35:02] INFO - Parsing HTML...
[10:35:04] INFO - 95 registros encontrados
[10:35:04] INFO - Insertando en DB...
[10:35:06] WARN - Slow query (6.3s): INSERT INTO ScrapedData...
[10:35:07] ERROR - Timeout expired. The timeout period elapsed prior to completion of the operation.
[10:35:07] ERROR - Error insertando registros: timeout
[10:35:07] INFO - Reintentando...
[10:35:10] ERROR - Timeout expired. The timeout period elapsed prior to completion of the operation.
[10:35:10] ERROR - Error insertando registros: timeout
[10:35:10] WARN - Máximos reintentos alcanzados. Abortando fuente.
[10:35:10] INFO - Continuando con siguiente fuente...
[10:35:10] INFO - Procesando fuente: Boletín Mendoza
[10:35:12] WARN - Slow query (7.0s): SELECT COUNT(*) FROM ScrapedData WHERE source='Mendoza'
[10:35:12] INFO - HTTP 200 OK (1.5s) - https://mza.boletin.gob.ar
[10:35:12] INFO - Parsing HTML...
[10:35:14] INFO - 80 registros encontrados
[10:35:14] INFO - Insertando en DB...
[10:35:15] WARN - Slow query (8.1s): INSERT INTO ScrapedData...
[10:35:16] ERROR - Timeout expired. The timeout period elapsed prior to completion of the operation.
[10:35:16] ERROR - Error insertando registros: timeout
[10:35:16] INFO - Reintentando...
[10:35:19] ERROR - Timeout expired.
```

Y los logs se repiten: todas las fuentes desde las 10:30 fallan con timeout en INSERT.

### Preguntas

1. **¿Cuál es tu hipótesis inicial?** (¿Qué creés que está pasando?)
2. **¿Qué experimento harías para confirmarla?** (¿Qué revisarías primero?)
3. **Si tu hipótesis es incorrecta, ¿cuál es tu segunda hipótesis?**
4. **¿Cuál es la causa raíz?** (asumiendo que la info disponible alcanza)

<details>
<summary>🔍 Resolución (no mirar hasta tener tu hipótesis)</summary>

### Análisis

**Clave en los logs:** Los SELECT COUNT(*) se van haciendo cada vez más lentos (4.2s → 5.1s → 7.0s → 8.1s). Esto indica que **la DB se está lentificando progresivamente**.

Los INSERT empiezan a fallar con timeout después de que los SELECT se vuelven lentos. Esto no es coincidencia — es una **cascada**.

### Causa raíz más probable

**Lock contention.** El SELECT COUNT(*) con full scan está lockeando recursos que el INSERT necesita. A medida que la DB acumula más datos (el scraper inserta ~1,000 registros por ciclo), el COUNT(*) se vuelve más lento, y los locks duran más, causando timeout en los INSERTs.

### Por qué no fallaba antes

Porque el scraper acumula datos nuevos cada día. A los 6 meses, la tabla tiene suficiente datos como para que un COUNT(*) sin índice sea lento.

### Fixes

1. **Agregar índice** en `ScrapedData.source` (y posiblemente covering index)
2. **Eliminar el SELECT COUNT(*)** si no es necesario, o reemplazarlo por una consulta más liviana
3. **Usar WITH (NOLOCK)** o READ UNCOMMITTED para el COUNT si no necesita precisión absoluta
4. **Batch inserts** en vez de inserts individuales para reducir tiempo de transacción

### Lección

El bug real no es "timeout en INSERT". El bug real es que el scraper ejecuta una query costosa (COUNT(*) full scan) dentro de la misma transacción/bloqueo que los INSERT. El timeout es el síntoma, no la causa.
</details>

---

## 🔍 Escenario 2: El parser que a veces falla

### Contexto

Un scraper de precios de productos funciona la mayoría del tiempo, pero **intermitentemente** falla. Aproximadamente 1 de cada 100 productos falla con este error:

```
Traceback (most recent call last):
  File "scraper.py", line 145, in parse_product
    price = float(price_text.replace('$', '').replace(',', ''))
ValueError: could not convert string to float: ''
```

El código relevante:

```python
def parse_product(html_soup):
    """Parsea un producto del HTML."""
    name = html_soup.find('h2', class_='product-name').text.strip()

    price_el = html_soup.find('span', class_='product-price')
    price_text = price_el.text.strip()
    price = float(price_text.replace('$', '').replace(',', ''))

    stock_el = html_soup.find('span', class_='product-stock')
    stock = stock_el.text.strip()

    return {
        'name': name,
        'price': price,
        'stock': stock,
        'scraped_at': datetime.now().isoformat()
    }
```

Revisás el HTML de uno de los productos que falla y ves:

```html
<h2 class="product-name">Monitor 27" 4K</h2>
<span class="product-price">$1,299.99</span>
<span class="product-stock">En stock</span>
```

Pero cuando simulás el scraper con ese HTML exacto, funciona perfecto.

### Preguntas

1. **¿Cuál es tu hipótesis inicial?** ¿Por qué falla 1 de cada 100 pero no podés reproducirlo con el HTML que falló?
2. **¿Qué experimento harías?** ¿Cómo capturarías el estado exacto cuando falla?
3. **¿Cuál es la causa raíz más probable?**
4. **¿Cómo harías el fix para que no vuelva a pasar?**

<details>
<summary>🔍 Resolución (no mirar hasta tener tu hipótesis)</summary>

### Análisis

**Pista clave:** no se puede reproducir con el HTML que "falló". Esto significa que el HTML que ves no es el mismo HTML que el scraper recibe cuando falla.

**Hipótesis más probable:** El elemento `.product-price` existe pero está vacío. O el selector encuentra un elemento diferente al esperado.

**¿Por qué pasaría?**

- A/B testing: la fuente sirve HTMLs diferentes a distintos usuarios
- El precio se carga via JS y a veces el scraper corre antes de que se renderice
- Hay un elemento oculto con clase similar que a veces aparece primero

### Experimento

Agregar logging del HTML crudo alrededor del punto de fallo:

```python
price_el = html_soup.find('span', class_='product-price')
if price_el is None:
    logger.error("price_element_not_found", html_snippet=str(html_soup)[:2000])
    raise ValueError("Price element not found")

price_text = price_el.text.strip()
if not price_text:
    logger.error("price_text_empty", html_snippet=str(html_soup)[:2000],
                 element_html=str(price_el))
    raise ValueError("Price text is empty")
```

### Causa raíz más probable

El producto está agotado (sin stock), y cuando no hay stock, la fuente muestra "Consultar" en vez del precio, o directamente no muestra el span de precio. El scraper asume que el span siempre existe y siempre tiene texto.

### Fix

```python
def parse_product(html_soup):
    price_el = html_soup.find('span', class_='product-price')
    if price_el is None or not price_el.text.strip():
        logger.warning("price_not_available", product_name=name)
        price = None  # o 0.0, según la lógica de negocio
    else:
        price = float(price_el.text.strip().replace('$', '').replace(',', ''))
```

### Lección

Nunca asumas que un elemento HTML existe o tiene texto. Validá siempre, loggeá cuando no encontrás, y definí un comportamiento por defecto.
</details>

---

## 🔍 Escenario 3: El pipeline que de repente es 2x más lento

### Contexto

Tu pipeline de scraping normalmente procesa 50 fuentes en ~30 minutos. Desde ayer, está tardando 65-70 minutos. No hay errores, no hay cambios en el código, no hubo deploy.

Revisás métricas en Grafana y ves:

| Métrica | Antes (promedio) | Ahora (promedio) |
| :-------- | :----------------- | :----------------- |
| Tiempo total del scraper | 30 min | 67 min |
| Tiempo promedio por fuente | 36 seg | 80 seg |
| HTTP response time P50 | 1.2s | 1.1s |
| HTTP response time P99 | 4.5s | 4.8s |
| Tiempo de parsing | 0.3s | 0.3s |
| Tiempo de inserción en DB (por fuente) | 2.1s | 42s |
| DB CPU | 30% | 85% |
| DB IOPS | 500 | 2000 |
| DB wait stats: PAGEIOLATCH | 5% | 55% |

### Preguntas

1. **¿Cuál es tu hipótesis basada en las métricas?** (no adivinés — leé los datos)
2. **¿Qué revisarías para confirmar?**
3. **¿Cuál es la causa raíz más probable dado que no hubo deploy ni cambio de código?**
4. **¿Qué solución propondrías?**

<details>
<summary>🔍 Resolución (no mirar hasta tener tu hipótesis)</summary>

### Análisis

**Datos clave:**

- HTTP response time NO cambió (no es problema de la fuente)
- Parsing time NO cambió (no es problema del parser)
- **Tiempo de inserción en DB pasó de 2.1s a 42s** (20x más lento)
- DB CPU subió de 30% a 85%
- IOPS subió de 500 a 2000
- **PAGEIOLATCH saltó de 5% a 55%** → esto es clave

**PAGEIOLATCH** es un wait stat de SQL Server que indica que el servidor está esperando que el disco lea o escriba páginas. Cuando PAGEIOLATCH es alto, significa que hay **I/O bottleneck**.

### Causa raíz más probable

**Fragmentación de índices/falta de mantenimiento.** Después de 6 meses insertando datos diariamente sin mantenimiento de índices, los índices están fragmentados. El scraper inserta en una tabla con índices fragmentados → cada INSERT causa más I/O porque el índice está desorganizado.

**¿Por qué ahora y no antes?** Porque la fragmentación se acumula gradualmente. Llega un punto de inflexión donde el I/O se vuelve el bottleneck.

### Confirmación

```sql
-- Revisar fragmentación de índices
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
```

Si ves fragmentación > 30%, esa es la causa.

### Fix

```sql
-- Reorganizar (fragmentación 5-30%)
ALTER INDEX ALL ON ScrapedData REORGANIZE;

-- Reconstruir (fragmentación > 30%)
ALTER INDEX ALL ON ScrapedData REBUILD WITH (ONLINE = ON);

-- Prevención: job de mantenimiento semanal
-- (o aumentar el fill factor en índices de tablas con muchos inserts)
```

### Lección

El mantenimiento de DB no es opcional. Un Senior sabe que las tablas con inserts frecuentes necesitan:

- Reconstrucción periódica de índices
- Actualización de estadísticas
- Particionado
- Monitoreo de wait stats

</details>

---

## 📊 Rúbrica de autoevaluación

| Nivel | Enfoque | Resultado típico |
| :------ | :-------- | :----------------- |
| 🟢 **Senior** | Proceso metódico, usa TODA la evidencia disponible, profundiza hasta causa raíz, propone fixes estructurales | Encuentra la causa raíz en 2/3 escenarios |
| 🟡 **Mid** | Tiene proceso pero a veces salta a hipótesis sin evidencia suficiente | Encuentra bugs pero no siempre la causa raíz |
| 🔴 **Junior** | Prueba aleatoria ("probemos cambiando X"), no usa logs completos | Encuentra síntomas, no causas |

---

*Esta evaluación complementa la teoría de Debugging Methodology (20-debugging-methodology.md).*
