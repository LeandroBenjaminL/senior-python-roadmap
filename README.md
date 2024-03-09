# 🚀 Senior Python Roadmap

> **Un plan de estudio profundo para Desarrollador Python Senior**
> Scraping · SQL Server · Docker/K8s · System Design · Data Engineering · Distributed Systems

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python)](https://python.org)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Este repositorio es mi plan de estudio personal para alcanzar nivel **Senior en Python con foco en Web Scraping, SQL Server y Data Engineering**. Contiene teoría profunda, ejercicios prácticos, evaluaciones de juicio y simulacros de entrevista.

---

## 📖 Contenido

### 📘 Teoría — 28 archivos

La teoría cubre desde fundamentos hasta sistemas distribuidos. Cada archivo incluye vocabulario clave en inglés y ejemplos concretos.

| Archivo | Cubre |
| :-------- | :------ |
| **Python & Scraping** | |
| `01-scraping.md` | Scraping completo: requests, BeautifulSoup, validación estructural, anti-detección |
| `05-fastapi-pandas.md` | FastAPI, Pydantic, endpoints, pandas |
| `06-poo.md` | POO profundo: SOLID, patrones, ABC, Protocol |
| `09-python-avanzado.md` | asyncio profundo, descriptors, metaclases, GIL |
| `10-scraping-avanzado.md` | Playwright, anti-detección TLS, proxies, CAPTCHAs |
| **Bases de Datos** | |
| `02-sql-server.md` | SQL Server: window functions, MERGE, execution plans, SCD2, wait stats, deadlocks |
| `11-arquitectura-datos.md` | ETL vs ELT, SCD, CDC, colas, modelado dimensional |
| `26-data-modeling.md` | Normalización, modelado temporal, particionado, evolución de schemas |
| **Infraestructura** | |
| `03-docker-k8s-argo.md` | Docker, Kubernetes, Argo Workflows, debugging en producción |
| `04-observabilidad.md` | structlog, Prometheus, Grafana, Loki, alertas |
| `08-cicd.md` | GitHub Actions, Docker build cache, deploy K8s |
| **System Design** | |
| `12-system-design.md` | Framework de 7 pasos, escalabilidad, patrones de diseño |
| `23-api-design-philosophy.md` | REST vs GraphQL vs gRPC, versionado, rate limiting |
| `27-event-driven-architecture.md` | Kafka profundo, event sourcing, CQRS, exactly-once, DLQ |
| `28-distributed-systems-deep.md` | Saga pattern, idempotencia, distributed locking, Raft, failure modes |
| **Metodologías Senior** | |
| `19-tradeoff-analysis.md` | Decision-making frameworks, cost-benefit, first principles |
| `20-debugging-methodology.md` | Método científico, binary search, git bisect, debugging distribuido |
| `21-refactoring-strategies.md` | Strangler Fig, Branch by Abstraction, Expand-Contract, Feature Flags |
| `22-incident-response-playbook.md` | Ciclo completo, playbooks, post-mortem, SLOs/SLIs/SLAs |
| `24-cost-aware-architecture.md` | Costos cloud, estimación, FinOps |
| `25-technical-debt-management.md` | Tipos de deuda, estrategias de pago, comunicación |
| **Habilidades Blandas** | |
| `13-leadership-skills.md` | Liderazgo técnico, mentoring, code review, stakeholder management |
| `14-behavioral-interview.md` | STAR extendido, 10 historias, preguntas trampa |
| `15-operations-security.md` | OWASP, secrets management, incident response |
| `16-technical-writing.md` | ADRs, RFCs, documentación técnica |
| `17-algorithms-interview.md` | Blind 75, estrategia Senior, comunicación en voz alta |
| `18-career-navigation.md` | Brag doc, promoción, LinkedIn, negociación |
| `07-testing-avanzado.md` | pytest, Testcontainers, Hypothesis, test doubles |

### ✍️ Ejercicios — 31 ejercicios

Ejercicios prácticos que validan conceptos. Desde parseo HTML básico hasta diseño de sistemas distribuidos.

```
Scraping      → 01-scraper-boletin, 02-scraper-lista, 05-scraper-async, 08-playwright-scraper
SQL Server    → 03-sql-merges, 04-sql-queries, 11-scd2-implementation
Infra         → 07-docker-compose, 09-kubernetes-deploy, 12-argo-workflow, 13-cicd-pipeline
Testing       → 10-testcontainers-sql, 14-observability-stack
System Design → 15-scraper-distribuido, 16-rate-limiter, 17-data-pipeline, 31-event-driven-pipeline
Análisis      → 26-code-review-pr, 27-adr-writing, 28-debugging-mystery, 29-cost-estimation, 30-refactoring-legacy
Senior        → 18-code-review, 19-behavioral-stories, 20-incident-response, 22-algorithms, 23-system-design-mock, 24-full-mock, 25-brag-document
```

### ⚖️ Evaluaciones — 28 evaluaciones

Evaluaciones diseñadas para medir **juicio técnico**, no memoria:

- **Tradicionales (00-19):** Evaluaciones por bloque temático con timer
- **Juicio (20-28):** Escenarios reales que requieren análisis, no respuesta correcta
  - `20-code-review-eval.md` — Encontrar bugs/seguridad/performance en un PR realista
  - `21-debugging-eval.md` — Escenarios de debugging con resolución paso a paso
  - `22-tradeoff-eval.md` — Decisiones técnicas con criterios y trade-offs explícitos
  - `23-incident-response-eval.md` — Simulación de incidente con fases progresivas
  - `24-system-design-eval.md` — Diseñar scraper distribuido con grilla de criterios
  - `25-architecture-eval.md` — Decisión arquitectónica con opciones y mitigaciones
  - `26-performance-eval.md` — Performance debugging en Python + DB + K8s
  - `27-security-eval.md` — Vulnerabilidades en diseño, operaciones y dependencias
  - `28-testing-eval.md` — Diseñar estrategia de testing para un sistema real

### 📚 Libros

11 resúmenes de libros técnicos y de carrera en `libros/`.

---

## 🧠 Filosofía

Este plan no es una lista de tecnologías para aprender de memoria. Está organizado alrededor de **formas de pensar**:

| Skill | Por qué es crítico |
| :------ | :------------------- |
| **Trade-off Analysis** | Un Senior no busca la solución "correcta", busca la mejor para el contexto |
| **Debugging Methodology** | Saber diagnosticar es más importante que saber escribir código |
| **Incident Response** | Cómo actuar cuando todo se rompe — eso diferencia un Senior |
| **Refactoring Strategy** | Cómo mejorar código legacy sin romper todo |
| **System Design** | Cómo diseñar sistemas que escalan y no se caen |
| **Event-Driven Architecture** | El patrón arquitectónico más importante para data pipelines |
| **Distributed Systems** | Cómo mantener consistencia cuando todo puede fallar |

---

## 📊 Distribución del peso técnico

Basado en entrevistas reales para Python Senior:

```
System Design + Trade-offs     ████████████████████  30%
Behavioral / Leadership        ████████████████      25%
Coding (Python + SQL)          ████████████          20%
Debugging + Incident Resp.     ███████               12%
Docker + K8s + Argo            █████                 8%
Algoritmos                     ██                     5%
```

---

## 🚀 Cómo usar este repo

1. **Seguí la teoría** en orden o saltá a lo que necesités
2. **Hacé los ejercicios** sin ayuda, con timer
3. **Tomá las evaluaciones** en serio — sin AI, sin Google, sin apuntes
4. **Corregí con las rúbricas** incluidas en cada evaluación

Cada archivo es independiente. Podés empezar por donde te sea más útil.

---

## 🛠️ Stack objetivo

| Área | Tecnologías |
| :----- | :------------ |
| **Lenguaje** | Python 3.11+, asyncio, type hints |
| **Scraping** | Playwright, httpx, BeautifulSoup, lxml |
| **Backend** | FastAPI, Pydantic v2 |
| **Bases de datos** | SQL Server, PostgreSQL, Redis |
| **Infraestructura** | Docker, Kubernetes, Argo Workflows |
| **Streaming/EDA** | Kafka, RabbitMQ |
| **Observabilidad** | Prometheus, Grafana, Loki, OpenTelemetry |
| **Testing** | pytest, Testcontainers, Hypothesis |
| **CI/CD** | GitHub Actions |

---

## 📄 Licencia

MIT — usalo, estudialo, compartilo. Si te sirve, regalame una estrella ⭐
