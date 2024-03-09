# 🥋 Ejercicio 4: SQL — Debugging y optimización

## Parte A: Encontrá el bug


📖 **In English:** Write analytical SQL queries using window functions: LAG, LEAD, ROW_NUMBER, and RANK to analyze scraped price data over time.

```sql
-- Query que tarda 45 segundos
SELECT p.nombre, p.documento, COUNT(*) as veces_aparece
FROM Personas p
WHERE YEAR(p.fecha_alta) = 2026
  AND p.nombre LIKE '%Lopez%'
GROUP BY p.nombre, p.documento
ORDER BY COUNT(*) DESC;
```

**¿Qué problemas tiene?** Escribilos, y después reescribí la query optimizada.

## Parte B: Diseñá el índice

```sql
-- Esta query se ejecuta cada 5 minutos
SELECT fuente_id, COUNT(*) as ejecuciones, AVG(duracion_seg) as duracion_prom
FROM Scrapeo
WHERE timestamp >= DATEADD(day, -1, GETDATE())
  AND status = 'ERROR'
GROUP BY fuente_id
ORDER BY ejecuciones DESC;
```

¿Qué índice(s) crearías para optimizarla?

## Parte C: SARGability

Decí cuáles de estos WHEREs usan índice y cuáles no:

```sql
-- A
WHERE YEAR(fecha) = 2026

-- B
WHERE fecha >= '2026-01-01' AND fecha < '2027-01-01'

-- C
WHERE UPPER(nombre) = 'LOPEZ'

-- D
WHERE nombre = 'Lopez'

-- E
WHERE CAST(documento AS VARCHAR) = '20123456'

-- F
WHERE documento = 20123456
```

## ✅ Checklist

- [ ] Query lenta: diagnosticada y reescrita
- [ ] Índice para Scrapeo: diseñado
- [ ] SARGability: cada caso justificado

---

> 💬 **Narrate in English:** Describe each step aloud while coding.
> *"First I set up the configuration, then I process the data..."*

