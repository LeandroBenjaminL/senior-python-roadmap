# 🔄 Ejercicio 17 — Diseñar un Data Pipeline (System Design)

> **Nivel 2-3 | Semanas 13-16**
> **Temas:** Event-Driven Architecture, Kafka, CQRS, ETL/ELT, Argo Workflows
> **Teoría relacionada:** `teoria/12-system-design.md` (secciones 6, 10)

---

## 🎯 Objetivo


📖 **In English:** Design a data pipeline processing scraped data through extraction, validation, transformation, and loading stages.

Diseñar un **data pipeline completo** para scraping: desde que se dispara un scraper hasta que los datos están disponibles en un dashboard. Aplicar patrones Event-Driven, CQRS, y Kafka.

## 📝 Consigna

### Contexto

Worldsys necesita un pipeline que:

1. Reciba URLs para scrapear (desde API, scheduler, o webhook)
2. Las procese con workers async
3. Extraiga datos estructurados
4. Valide los datos contra schemas
5. Almacene raw HTML + datos estructurados
6. Exponga los datos via API para dashboards
7. Monitoree todo (métricas, logs, alertas)

Volumen: 5M URLs/día, creciendo 20% mes a mes.

### Parte 1: Arquitectura (45 min)

Diseñá la arquitectura completa. Incluí:

1. **Componentes:** ¿Qué servicios usás? (scraper, parser, validator, API, scheduler, etc.)
2. **Comunicación:** ¿Síncrona (REST) o asíncrona (eventos)? ¿Por qué?
3. **Patterns:** Aplicá al menos 3 de: Event-Driven, CQRS, Saga, Outbox, Circuit Breaker
4. **Data Model:** ¿Cómo modelás los datos? (raw, parsed, validated)
5. **Storage:** ¿Dónde guardás cada tipo de dato? (SQL, S3, Redis, Kafka)
6. **Orquestación:** ¿Cómo orquestás el pipeline? (Argo Workflows, Airflow, o custom?)

### Parte 2: Preguntas de profundización

1. **Error handling:** Un scraper falla para 100K URLs. ¿Cómo manejás el retry? ¿Cuántos retries? ¿Qué pasa después de N retries fallidos?
2. **Schema evolution:** La estructura de datos de una fuente cambia. ¿Cómo lo detectás? ¿Cómo actualizás el schema sin romper el pipeline?
3. **Backpressure:** El parser es más lento que el scraper. ¿Cómo lo manejás?
4. **CQRS:** ¿Separarías la DB de writes (scraper inserts) de la DB de reads (dashboards)? ¿Por qué?
5. **Saga pattern:** Si un paso del pipeline falla después de que otro ya se completó, ¿cómo compensás?

### Parte 3: Implementación conceptual

Escribí el ADR (Architecture Decision Record) para **una** de estas decisiones:

- Opción A: Kafka vs RabbitMQ como message broker
- Opción B: SQL Server + read replicas vs CQRS con DB separada
- Opción C: Argo Workflows vs Airflow vs custom scheduler

Usá el template de ADR de `teoria/16-technical-writing.md`.

## ✅ Criterios de aceptación

- [ ] Diagrama de arquitectura completo (componentes + flujos)
- [ ] Patrones aplicados: Event-Driven + 2 más
- [ ] Decisiones de storage justificadas
- [ ] Estrategia de error handling + retry
- [ ] Schema evolution strategy
- [ ] ADR escrito para una decisión clave

## 💡 Ayuda

**Posible arquitectura de referencia:**

```
[API / Scheduler] → Kafka Topic "urls_to_scrape"
  → Scraper Workers (consumen URLs, producen raw HTML)
  → Kafka Topic "raw_scrapes"
  → Parser Workers (consumen raw HTML, producen datos estructurados)
  → Kafka Topic "parsed_data"
  → Validator Workers (validan contra schemas)
  → Kafka Topic "validated_data"
  → Inserter (escribe a SQL Server + S3)
  → Kafka Topic "data_inserted"
  → Materialized View / Cache
  → API / Dashboard
```

---

> 💬 **Narrate in English:** Describe each step aloud while coding.
> *"First I set up the configuration, then I process the data..."*

