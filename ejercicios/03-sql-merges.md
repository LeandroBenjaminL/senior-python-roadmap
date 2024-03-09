# 🥋 Ejercicio 3: SQL — MERGE y modelo

## Parte A: MERGE upsert


📖 **In English:** Write MERGE statements with the OUTPUT clause to implement upsert patterns for scraped data. Track which rows were inserted, updated, or deleted in each operation.

Tenés la tabla `Entidad` con esta estructura:

```sql
Entidad (id, tipo_doc, nro_doc, nombre_completo, hash_contenido, fecha_alta, fecha_actualizacion)
```

Escribí un `MERGE` que:

- Busque por `tipo_doc + nro_doc`
- Si existe y el `hash_contenido` cambió → actualiza nombre y hash
- Si no existe → inserta
- Si existe pero el hash es igual → no hace nada

## Parte B: Query analítica

```sql
Scrapeo(id, fuente_id, timestamp, status, rows_extraidas, duracion_seg)
Fuente(id, nombre, url_base, tipo, activo)
```

Escribí queries para:

1. Últimas 5 ejecuciones de cada fuente activa, con nombre de fuente
2. Promedio de filas extraídas por fuente en los últimos 7 días
3. Fuentes que fallaron más de 3 veces seguidas
4. Ranking de fuentes por duración promedio (más lenta primero)
5. Porcentaje de éxito vs error por fuente este mes

## Parte C: Detectar cambios reales

Tenés este escenario:

- Scrapeás una fuente de personas y obtenés 150 registros
- En la DB ya hay 145 registros de la misma fuente
- Necesitás detectar cuáles son realmente nuevos y cuáles cambiaron

Explicá (sin código SQL) qué estrategia usarías.

## ✅ Checklist

- [ ] MERGE escrito de memoria
- [ ] 5 queries analíticas en papel
- [ ] Estrategia de detección de cambios explicada

---

> 💬 **Narrate in English:** Describe each step aloud while coding.
> *"First I set up the configuration, then I process the data..."*

