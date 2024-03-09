# 🚀 Plan COMPLETO para ser Senior Engineer — Sin límites

> **Basado en:** Plan de 12 semanas existente + Investigación 2026 sobre Senior Engineer
> **Horizonte:** 24 semanas (~6 meses) a 10-12 h/semana
> **Target:** Senior Python / Datos / Infraestructura — y Senior Engineer en general
> **Última actualización:** 2026-07-08

---

## 📑 Tabla de contenidos

1. [El VERDADERO significado de "Senior"](#1-el-verdadero-significado-de-senior)
2. [Gap Analysis completo: qué falta vs tu plan actual](#2-gap-analysis-completo)
3. [Pilar I — System Design & Distributed Systems](#3-pilar-i-system-design--distributed-systems)
4. [Pilar II — Liderazgo Técnico & Soft Skills](#4-pilar-ii-liderazgo-técnico--soft-skills)
5. [Pilar III — Behavioral & Entrevista Senior](#5-pilar-iii-behavioral--entrevista-senior)
6. [Pilar IV — Algoritmos & Coding Interview](#6-pilar-iv-algoritmos--coding-interview)
7. [Pilar V — Operaciones & Seguridad (nivel Senior)](#7-pilar-v-operaciones--seguridad-nivel-senior)
8. [Pilar VI — Career Navigation & Marca Personal](#8-pilar-vi-career-navigation--marca-personal)
9. [Pilar VII — Technical Writing & Comunicación](#9-pilar-vii-technical-writing--comunicación)
10. [Pilar VIII — Metodología de Aprendizaje + Data Analysis](#10-pilar-viii-metodología-de-aprendizaje--data-analysis)
11. [Plan Integrado 24 Semanas](#11-plan-integrado-24-semanas)
12. [Recursos: Libros, Cursos, Plataformas](#12-recursos)
13. [Checklist Final: ¿Sos Senior?](#13-checklist-final)
14. [Tópicos del Mundo Data que Complementan tu Perfil](#14-tópicos-del-mundo-data-que-complementan-tu-perfil)
15. [Sistema de Evaluaciones (tipo facultad)](#15-sistema-de-evaluaciones-tipo-facultad)
16. [Lo que FALTA para estar 100%](#16-lo-que-falta-para-estar-100)

- API Design, DB Internals, Profiling, Debugging, Reading Code
- Feature Flags, Monitoring, Technical Debt, Take-Home Tests
- Negotiation, Agile, Release Mgmt, Data Structures, First Principles, Trade-offs

---

## 1. El VERDADERO significado de "Senior"

### El 80% de los devs se equivoca en qué significa ser Senior

Después de investigar decenas de fuentes (niveles de FAANG, entrevistas reales, Staff-plus engineers), esto es lo que realmente diferencia a un Senior:

### No es "saber más tecnología"

Podés saber Python, K8s, Argo, SQL Server, y aún así **no ser Senior**. El plan de 12 semanas que tenés cubre bien el stack, pero ser Senior es **otra cosa**.

### Los dos tracks que evalúan para Senior

```text
Track 1 — Technical Depth        Track 2 — Scope & Impact
┌──────────────────────┐        ┌──────────────────────────┐
│ System Design        │        │ Project Leadership       │
│ Debugging complejo   │        │ Cross-team Communication │
│ Code Review profundo │        │ Stakeholder Management   │
│ Performance tuning   │        │ Mentoring & Growth       │
│ Technical Writing    │        │ Prioritization           │
│ Trade-off Analysis   │        │ Decision-making          │
└──────────────────────┘        └──────────────────────────┘
       50% peso                            50% peso
```

**El error más común:** estudiar solo Track 1 y preguntarse por qué no te promocionan o no pasás la entrevista.

### Las 3 mentalidades que tenés que cambiar

| Mentalidad Mid-Level | Mentalidad Senior |
| :--------------------- | :------------------ |
| "Completé la tarea" → Output | "Resolví el problema correcto" → Outcome |
| "Necesito escribir más código" | "Necesito escribir menos código — o ninguno" |
| "Mi impacto es mi código" | "Mi impacto son los equipos a los que habilito" |
| "Me pidieron X, hago X" | "Entiendo por qué pidieron X, y si no es lo correcto, lo desafío" |
| "Tengo que saber todas las tecnologías" | "Tengo que saber qué tecnología NO usar" |
| "Construyo para ahora" | "Construyo para el próximo año — mantenibilidad, deuda técnica, escalabilidad" |

### El resumen más importante de esta sección

> **Senior no es un título que te dan por años de experiencia.**
> **Senior es una forma de pensar y actuar.**
> **La entrevista Senior evalúa tu JUDGMENT, no tu conocimiento.**

El plan de 12 semanas que ya tenés te da conocimiento técnico sólido. **Este plan te da el judgment que falta.**

---

## 2. Gap Analysis Completo

### Lo que el plan de 12 semanas YA cubre bien ✅

| Área | Estado | Notas |
| :----- | :------: | :------ |
| Python asyncio + concurrencia | ✅ Bueno | Expandir con event loop profundo |
| FastAPI + Pydantic v2 | ✅ Bueno | Agregar versionado, middleware complejo |
| SQL Server avanzado | ✅ Muy bueno | MERGE, Window Functions, execution plans, SCD2 |
| Docker + Docker Compose | ✅ Bueno | Multi-stage, healthchecks, seguridad |
| Playwright + scraping anti-detección | ✅ Bueno | Agregar TLS fingerprint y proxies |
| Kubernetes básico | ✅ Adecuado | Pods, Deployments, Services, CronJobs |
| Argo Workflows | ✅ Adecuado | DAGs, withParam, artifacts |
| Testing con Testcontainers | ✅ Bueno | Hypothesis, coverage |
| Patrones de diseño | ✅ Bueno | Repository, Factory, Strategy, Observer |
| CI/CD básico | ✅ Adecuado | GitHub Actions |
| Observabilidad | ✅ Adecuado | Prometheus, Grafana, Loki, structlog |

### Lo que FALTA completamente ❌ — y por eso no pasaste la entrevista Senior

| Área | Peso en entrevista Senior | ¿Por qué es crítico? |
| :----- | :-------------------------: | :-------------------- |
| **System Design** | 🔴🔴 CRÍTICO | Toda entrevista Senior tiene una ronda de system design. Te van a pedir diseñar un sistema distribuido de scraping o algo similar. |
| **Behavioral / Leadership Stories** | 🔴🔴 CRÍTICO | Las preguntas conductuales en Senior son MUCHO más profundas. "Contame de un proyecto complejo", "Cómo manejaste un conflicto técnico", "Cómo priorizaste". Sin historias preparadas, estás muerto. |
| **Algoritmos (LeetCode)** | 🔴 Medio-Alto | Muchas empresas Senior tienen ronda de coding con algoritmos. No es solo "resolver", es "resolver como Senior" (trade-offs, edge cases, optimization). |
| **Code Review skills** | 🔴 Medio-Alto | Te van a pedir que revises código en vivo o expliques cómo revisás PRs. No está cubierto en el plan actual. |
| **Estimation & Planning** | 🟡 Medio | Cómo estimás proyectos grandes, cómo dividís trabajo, cómo manejás riesgos. Clásica pregunta Senior. |
| **Incident Response** | 🟡 Medio | Te van a preguntar: "Se cayó el scraper en producción a las 3 AM. ¿Qué hacés?" |
| **Security Mindset** | 🟡 Medio | OWASP Top 10, secrets management, supply chain security. No está en el plan actual. |
| **Technical Writing** | 🟢 Bajo-Medio | ADRs, RFCs, design docs. En Senior se espera que escribas documentos técnicos claros. |
| **Mentoring & Onboarding** | 🟡 Medio | Te van a preguntar cómo mentoreás juniors o cómo onboardeás gente nueva. |
| **Stakeholder Management** | 🟡 Medio | Cómo comunicás con no-técnicos, cómo manejás expectativas, cómo decís "no". |
| **Cross-team Communication** | 🟡 Medio | Cómo coordinás con otros equipos, cómo hacés acuerdos técnicos entre equipos. |
| **Career / Promotion Readiness** | 🟢 Bajo | Cómo mostrás tu impacto, cómo armás un promotion packet, cómo negociás. |

### Mapa visual del gap

```text
Plan actual (12 semanas):  ████████████████████████████████████░░░░░░░░░░░░░░░░░░
                            Stack técnico profundo pero estrecho

Lo que pide una entrevista Senior:
                            ████████████████████████████████████████████████████
                            Stack técnico + System Design + Leadership + 
                            Behavioral + Algos + Operations + Communication

Tu gap:                    ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
                            System Design, Leadership, Behavioral, Algos, 
                            Operations, Communication, Security
```

---

## 3. Pilar I — System Design & Distributed Systems

> **Este es EL gap más grande.** Sin esto, no pasás una entrevista Senior.

### 3.1 Fundamentos de Distributed Systems

| Concepto | Por qué importa para Senior | Profundidad |
| :--------- | :--------------------------- | :-----------: |
| **CAP Theorem** | Base de TODO sistema distribuido. Elegí 2 de 3. Saber que en la práctica es PACELC. | 🔴 Alta |
| **Consistency Models** | Strong vs eventual vs causal consistency. Cuándo el sistema puede ser eventual y cuándo no. | 🔴 Alta |
| **Consensus Algorithms** | Raft, Paxos (conceptual). Cómo funciona etcd, ZooKeeper, Consul. | 🟡 Media |
| **Partitioning / Sharding** | Hash-based, range-based, directory-based. Cómo redistribuir datos cuando agregás shards. | 🔴 Alta |
| **Replication** | Leader-follower, multi-leader, quorum. Read-after-write consistency. | 🔴 Alta |
| **Failure Modes** | Partial failure, network partition, cascading failure, thundering herd. | 🔴 Alta |
| **Idempotency** | Cómo hacer que operaciones puedan repetirse sin efecto secundario. Clave para retry. | 🔴 Alta |

### 3.2 Patrones de Arquitectura para Senior

| Patrón | Cuándo usarlo | Pregunta típica de entrevista |
| :------- | :------------- | :----------------------------- |
| **Event-Driven Architecture** | Cuando necesitás desacoplar productores de consumidores. Scrapers → cola → workers. | "Diseñá un sistema de scraping que procese 10M URLs/día" |
| **CQRS** | Cuando reads y writes tienen diferentes cargas y necesidades de escalado. | "Cómo separarías la escritura de datos scrapeados de su consulta?" |
| **Saga Pattern** | Para transacciones distribuidas sin 2PC. Coreografía vs orquestación. | "Cómo asegurás consistencia entre múltiples microservicios?" |
| **Outbox Pattern** | Para garantizar que un evento se publique si y solo si la transacción de DB se completó. | "Cómo evitás perder mensajes cuando publicás eventos después de escribir en DB?" |
| **Circuit Breaker** | Para evitar cascading failures cuando un servicio externo falla. | "Diseñá un scraper resiliente que no mate el sistema cuando una fuente falla" |
| **Bulkhead** | Para aislar fallos por tenant/fuente. Un scraper que falla no afecta a los otros. | "Cómo evitás que 1 sitio lento degrade todos los scrapers?" |
| **Backpressure** | Cuando el productor es más rápido que el consumidor. Cómo manejarlo. | "Tu scraper produce 1000 msgs/s pero tu DB solo escribe 500/s. ¿Qué hacés?" |
| **Throttling / Rate Limiting** | Token bucket, leaky bucket, sliding window. | "Diseñá un rate limiter para tu API de scraping" |
| **Cache-Aside, Write-Through, Write-Behind** | Cuándo cachear, qué invalidar, cómo evitar cache stampede. | "Cómo cachearías resultados de scraping para evitar requests duplicados?" |

### 3.3 Almacenamiento: Cuándo usar qué

| Tecnología | Caso de uso | Lo que un Senior sabe |
| :----------- | :----------- | :--------------------- |
| **PostgreSQL vs SQL Server** | Datos relacionales, ACID | Diferencias de isolation levels, MVCC, replication, partitioning |
| **Redis** | Caché, rate limiting, colas simples, sesiones | Redis Cluster, Sentinel, persistence trade-offs (RDB vs AOF) |
| **Kafka** | Streaming de eventos, colas de alta throughput | Partitioning, consumer groups, offset management, exactly-once semantics |
| **RabbitMQ** | Colas de mensajería tradicionales, routing complejo | Exchanges (direct, topic, fanout), dead letter queues, publisher confirms |
| **MongoDB / Document DBs** | Datos semiestructurados, schemas flexibles | Cuándo NO usar MongoDB (relaciones, joins, ACID) |
| **S3 / MinIO / Object Storage** | Raw HTML, archivos grandes, backups | Lifecycle policies, storage classes, presigned URLs |

### 3.4 Networking para Senior (lo suficiente para entrevistas)

| Concepto | Por qué |
| :--------- | :-------- |
| **DNS Resolution** | Cómo funciona una consulta DNS, TTL, CDN routing |
| **Load Balancing** | Round-robin, least connections, IP hash. Layer 4 vs Layer 7. |
| **Reverse Proxy** | Nginx, Envoy. Para qué sirven (TLS termination, rate limiting, routing) |
| **HTTP/1.1 vs HTTP/2 vs HTTP/3** | Multiplexing, head-of-line blocking, QUIC |
| **WebSockets vs SSE vs Polling** | Cuándo cada uno para scraping o APIs |
| **gRPC** | Cuándo usarlo en vez de REST, streaming, protocol buffers |
| **TLS/SSL** | Handshake, certificate chains, mTLS, certificate pinning |

### 3.5 System Design — Cómo practicar

**Frameworks para resolver problemas de diseño:**

1. **Entender requerimientos** (functional + non-functional)
2. **Estimar escala** (QPS, storage, bandwidth)
3. **Diseñar data model** (entidades, relaciones)
4. **Diseñar API** (endpoints, contratos)
5. **Diseñar high-level architecture** (componentes, flujo de datos)
6. **Deep dive en componentes críticos** (DB, caché, colas)
7. **Mencionar trade-offs** (qué elegiste, qué sacrificaste)

**Problemas para practicar (ordenados de menor a mayor complejidad):**

- Diseñar un URL shortener
- Diseñar un sistema de rate limiting
- Diseñar un web crawler / scraper distribuido ← **ESTE es tu target**
- Diseñar un sistema de notificaciones
- Diseñar un chat en tiempo real
- Diseñar un sistema de logging distribuido (similar a Loki)
- Diseñar un data pipeline (similar a Argo + Kafka + DB)
- Diseñar un sistema de detección de fraudes
- Diseñar un sistema de recomendación

---

## 4. Pilar II — Liderazgo Técnico & Soft Skills

> **50% de lo que evalúan en Senior no es código.** Este pilar es el que más se ignora y el que más duele cuando falta.

### 4.1 Code Review — Cómo revisar como Senior

| Nivel | Qué mirás |
| :------ | :---------- |
| 🟢 Básico | Syntax errors, typos, naming |
| 🟡 Intermedio | Lógica, edge cases, tests, performance obvio |
| 🔴 **Senior** | **¿Qué pasa cuando este servicio externo falla? ¿Y cuando la tabla tiene 50M filas? ¿Este cambio hace más difícil el próximo feature? ¿Hay un principio de seguridad violado? ¿Esto escala?** |

**Guía práctica de Code Review para Senior:**

1. **Functional correctness** — ¿Resuelve el problema?
2. **Edge cases** — ¿Qué pasa si la API externa devuelve 429? ¿Si el HTML cambió? ¿Si la DB está caída?
3. **Error handling** — ¿Los errores se registran bien? ¿Hay fallo silencioso?
4. **Security** — ¿SQL injection? ¿Secrets hardcodeados? ¿Input validation?
5. **Performance** — ¿N+1 queries? ¿Algo que debería ser async? ¿Cacheable?
6. **Maintainability** — ¿El próximo dev que toque esto lo va a entender?
7. **Test coverage** — ¿Hay tests para los casos borde?
8. **Observability** — ¿Podemos debuggear esto en producción sin conectarnos al server?

**Ejercicio:** Agarrá 5 PRs reales de proyectos open source en Python, revisalos, y escribí tu review. Después comparala con la review real que recibió el PR.

### 4.2 Mentoring — Cómo hacer crecer a otros

| Escenario | Lo que un Senior hace |
| :---------- | :--------------------- |
| Junior estancado | No le das la respuesta. Le hacés preguntas que lo guíen a descubrirla. |
| Code review negativo | "Esto no está bien" → "Qué te parece si probamos este enfoque porque..." |
| Pair programming | Dejás que el junior maneje el teclado, explicás en voz alta tu razonamiento. |
| Onboarding | Creás documentación, asignás tareas graduales, checkeás semanal. |
| Delegación | No hacés todo vos. Dás tareas desafiantes pero alcanzables. |

**Ejercicio:** Prepará un plan de onboarding para un nuevo dev que se suma a tu proyecto. Qué le enseñarías el día 1, semana 1, mes 1.

### 4.3 Influencia Sin Autoridad — Cómo convencer sin ser jefe

Esta es UNA de las habilidades más valoradas en Senior. No tenés autoridad formal sobre otros equipos, pero necesitás que hagan cosas.

**Frameworks:**

1. **Build trust first** — Antes de pedir algo, aportá valor. Reviews útiles, bugs encontrados, docs.
2. **Find the win-win** — ¿Qué necesita el otro equipo? ¿Cómo los ayuda lo que estás pidiendo?
3. **Data over opinion** — "Creo que deberíamos" → "Analicé los datos y el 99.9% de los errores vienen de..."
4. **Write things down** — Un documento bien escrito es más persuasivo que 10 reuniones.
5. **Build allies** — Encontrá a 1-2 personas que compartan tu visión antes de escalar.
6. **Pick your battles** — No todo merece una batalla. Sabé cuándo ceder.

**Ejercicio:** Pensá en una decisión técnica que querés impulsar en tu proyecto actual. Escribí un documento de una página que la justifique (con datos, alternativas, trade-offs).

### 4.4 Stakeholder Management — Cómo comunicar con no-técnicos

| Qué NO hacer (Mid-Level) | Qué SÍ hacer (Senior) |
| :------------------------- | :--------------------- |
| "El scraper está fallando porque el event loop de asyncio..." | "El scraper está fallando porque el sitio cambió su estructura. Estimado: 2 días para arreglarlo. Alternativa: 1 día con un fix parcial que cubre el 80% de los datos." |
| "Necesito 3 meses para refactorizar" | "Propongo dedicar 2 semanas por trimestre a reducir deuda técnica. El beneficio estimado es 30% menos de bugs." |
| Decir "sí" a todo | Saber decir "no" con alternativas. "No podemos hacer eso para el viernes. Podemos tener el 50% para el viernes y el resto la semana que viene. ¿O preferís priorizar otra cosa?" |

### 4.5 Estimación y Planning — Cómo estimar como Senior

| Técnica | Cómo funciona |
| :-------- | :------------- |
| **Three-point estimation** | Optimista + Pesimista + Más probable → promedio ponderado (PERT) |
| **Relative estimation** | No estimás en horas/días, estimás en tamaño relativo (story points) |
| **Anchoring** | Primero el equipo estima individualmente (Planning Poker), después discuten |
| **Confidence intervals** | "50% chance de que termine en 2 semanas, 90% en 4 semanas" |
| **Risk buffer** | Agregar buffer explícito por riesgos identificados |

**Lo más importante:** Un Senior no da una fecha sin márgenes. "2 semanas" significa "si todo sale perfecto". Un Senior dice "entre 2 y 4 semanas" y explica los riesgos.

---

## 5. Pilar III — Behavioral & Entrevista Senior

> **Esto es LO QUE MÁS PESA en la entrevista Senior y es lo que suele estar menos preparado.**

### 5.1 El método STAR para Senior

**STAR = Situation, Task, Action, Result**

Pero para Senior necesitás **STAR extendido**:

| Elemento | Lo que un Senior agrega |
| :--------- | :----------------------- |
| **S** Situation | Contexto, tamaño del equipo/acreen, tecnologías, constraints |
| **T** Task | Tu rol específico, el desafío, por qué era difícil |
| **A** Action | **Las alternativas que consideraste y por qué elegiste esa** ← CLAVE SENIOR |
| **R** Result | Resultado CUANTIFICABLE (no "funcionó bien", sino "reducimos latencia 40%") |
| **+ Learning** | Qué aprenderías si volvieras a hacerlo |

### 5.2 Las 10 historias que TODO Senior necesita preparadas

Cada historia debe estar escrita en STAR y practicada en voz alta (grabate).

| # | Historia | Lo que evalúa |
| :-: | :--------- | :------------- |
| 1 | **Un proyecto complejo que lideraste** — alcance, equipo, desafíos técnicos, resultado | Project leadership, ownership |
| 2 | **Un conflicto técnico que resolviste** — vos querías X, otro quería Y, cómo lo resolvieron | Influencia, comunicación, trade-offs |
| 3 | **Un momento en que algo se cayó en producción** — qué hiciste, cómo lo solucionaste, cómo preveniste que vuelva a pasar | Incident response, ownership |
| 4 | **Un junior al que mentoreaste** — cómo lo ayudaste a crecer, qué resultado tuvo | Mentoring, multiplicador de impacto |
| 5 | **Un momento en que dijiste "no"** — a un stakeholder, a un feature, a una mala decisión técnica | Criteria, judgment |
| 6 | **Un error grande que cometiste** — qué pasó, cómo lo manejaste, qué aprendiste | Humility, learning from failure |
| 7 | **Una decisión técnica difícil** — evaluaste opciones, elegiste una, explicá trade-offs | Technical judgment |
| 8 | **Un proyecto con ambigüedad** — no había specs claras, cómo lo resolviste | Handling ambiguity, proactividad |
| 9 | **Un cross-team project** — coordinaste con otro equipo o departamento | Cross-team collaboration |
| 10 | **Un cambio que mejoró la forma de trabajar del equipo** — proceso, herramienta, práctica | Process improvement, initiative |

### 5.3 Preguntas típicas de Behavioral (entrevista Senior)

**Nivel 1 — Proyectos y Contribuciones:**

- "Contame de un proyecto del que estés orgulloso"
- "¿Cuál fue tu contribución más importante en tu último trabajo?"
- "Describí un proyecto que diseñaste e implementaste desde cero"

**Nivel 2 — Conflictos y Errores:**

- "Contame de un conflicto técnico con un compañero"
- "¿Cuál fue tu error más grande?"
- "¿Alguna vez estuviste en desacuerdo con una decisión de tu líder?"

**Nivel 3 — Liderazgo:**

- "¿Cómo mentoreás a desarrolladores más juniors?"
- "¿Cómo manejás la presión de un deadline irreal?"
- "¿Cómo hacés para mantener la calidad del código cuando el equipo crece rápido?"

**Nivel 4 — Ambición y Crecimiento:**

- "¿Dónde te ves en 3 años?"
- "¿Hay algo que harías diferente en tu carrera?"
- "¿Qué skills querés desarrollar?"

### 5.4 Cómo practicar Behavioral

1. **Escribí** cada historia en formato STAR extendido
2. **Grabate** respondiendo en voz alta (usá el celular)
3. **Escuchate** y corregí: muy larga? muy técnica? faltó resultado cuantificable?
4. **Practicá con timer** — cada respuesta 2-3 minutos
5. **Pedí feedback** a alguien de confianza

---

## 6. Pilar IV — Algoritmos & Coding Interview

> En muchas empresas, la ronda de coding para Senior no es "resolver o no resolver", sino "cómo lo resolvés".

### 6.1 Qué cambia para Senior

| Aspecto | Mid-Level | Senior |
| :-------- | :---------- | :------- |
| **Complejidad** | Medium | Medium-Hard |
| **Enfoque** | ¿Resolviste? | Trade-offs, edge cases, optimization, clean code |
| **Comunicación** | Opcional | **Obligatoria** — pensás en voz alta |
| **Testing** | No | "¿Cómo testearías esto?" |
| **Time/Space** | Mencionás si te preguntan | Lo analizás naturalmente |
| **Alternativas** | Una solución | "Podría hacer X (O(n)), Y (O(n log n)), o Z (O(n^2) pero más simple). Para este caso elijo Y porque..." |
| **Refactoring** | No | Te pueden pedir que refactorices para production-readiness |

### 6.2 Topics que NO podés evitar para Senior

| Categoría | Topics | Prioridad |
| :---------- | :------- | :---------: |
| **Arrays & Hashing** | Two Sum, sliding window, prefix sum, hash maps | 🔴 Alta |
| **Strings** | Anagrams, palindromes, string manipulation | 🔴 Alta |
| **Trees** | BST, tree traversal (BFS/DFS), invert tree, max depth | 🔴 Alta |
| **Graphs** | BFS, DFS, shortest path, topological sort | 🔴 Alta |
| **Dynamic Programming** | 0/1 Knapsack, coin change, longest common subsequence | 🟡 Media-Alta |
| **Binary Search** | Rotated array, search in matrix | 🟡 Media |
| **Recursion & Backtracking** | Permutations, subsets, combinations | 🟡 Media |
| **Heaps** | Top K, median from data stream, merge K sorted | 🟡 Media |
| **System Design coding** | Rate limiter, LRU cache, consistent hashing | 🔴 Alta — son problemas que mezclan coding + system design |

### 6.3 Plan de estudio para algoritmos

**Semana 1-2: Arrays, Strings, Hashing**

- Blind 75 problems (los primeros 15)
- Enfoque: sliding window, two pointers, hash maps

**Semana 3-4: Trees & Graphs**

- Blind 75 (siguientes 15)
- BFS, DFS, tree traversals

**Semana 5-6: Dynamic Programming & Recursion**

- Blind 75 (siguientes 15)
- Patrones: 0/1 Knapsack, Fibonacci, LCS, LIS

**Semana 7-8: Mixed + System Design Coding**

- LRU Cache, Rate Limiter, Design HashMap
- Repaso general

**Recursos:**

- [Blind 75 (NeetCode)](https://neetcode.io/practice) — el set mínimo que tenés que tener dominado
- [NeetCode 150](https://neetcode.io/practice) — después del Blind 75
- [LeetCode](https://leetcode.com) — los problemas clasificados por patrón
- [AlgoExpert](https://www.algoexpert.io) — si preferís video explicaciones

---

## 7. Pilar V — Operaciones & Seguridad (nivel Senior)

### 7.1 Incident Response

| Fase | Qué hacés |
| :----- | :---------- |
| **Detection** | Alertas (Prometheus), logs (Loki), dashboards (Grafana), monitoreo externo |
| **Triage** | ¿Qué tan grave? SEV1 (caída total), SEV2 (funcionalidad afectada), SEV3 (menor) |
| **Mitigation** | ¿Rollback? ¿Fix rápido? ¿Feature flag off? El objetivo es restaurar servicio, no encontrar la causa raíz |
| **Resolution** | Encontrar la causa raíz y fix permanente |
| **Post-mortem** | Documentación BLAMELESS (sin culpa). Timeline, impacto, causa raíz, acciones, seguimiento |

**Pregunta de entrevista típica:** "Son las 3 AM y el scraper está cayéndose. Todos los datos de producción están detenidos. ¿Qué hacés?"

**Lo que un Senior responde:**

1. Checkeo alerts y dashboards (Prometheus/Grafana)
2. Determino SEV — si es SEV1, pageo al equipo
3. Mitigo: rollback del último deploy o feature flag off
4. Investigo: logs, tracing, métricas
5. Fix permanente + post-mortem

### 7.2 SLOs, SLIs, SLAs

| Término | Qué es | Ejemplo |
| :-------- | :------- | :-------- |
| **SLI** (Service Level Indicator) | Qué medís | Latencia p99, tasa de error, uptime |
| **SLO** (Service Level Objective) | Qué prometés internamente | 99.9% de requests con latencia < 500ms |
| **SLA** (Service Level Agreement) | Qué prometés al cliente | 99.9% uptime mensual |

**Error Budget:** 100% - SLO = cuánto podés fallar sin violar el SLO.
Si tenés SLO 99.9%, tenés 0.1% de error budget. Podés usarlo para deploys arriesgados.

**Pregunta:** "Tu equipo tiene SLO 99.9%. Pero están fallando muchos deploys y ya consumieron el 80% del error budget del mes. ¿Qué hacés?"

### 7.3 Security — OWASP Top 10 para Senior

| # | Vulnerabilidad | Cómo aplica a scraping/APIs |
| :-: | :--------------- | :--------------------------- |
| 1 | Broken Access Control | Endpoints de scraper sin auth |
| 2 | Cryptographic Failures | Secrets en env vars sin encryptar |
| 3 | Injection | SQL injection en queries dinámicas |
| 4 | Insecure Design | Scraper que no valida estructura, mete basura en DB |
| 5 | Security Misconfiguration | Docker como root, K8s con permisos default |
| 6 | Vulnerable Components | Dependencies con CVEs conocidas |
| 7 | Auth Failures | JWT sin refresh, tokens sin expiración |
| 8 | Data Integrity Failures | No validar firmas, checksums |
| 9 | Logging Failures | No loguear intentos de scraping maliciosos |
| 10 | SSRF | Scraper que acepta URLs arbitrarias y las fetcha desde adentro de la red |

**Lo mínimo que un Senior sabe de seguridad:**

- Secrets management: no en código, no en env vars sin cifrar, usar vault o K8s secrets
- Input validation: todo lo que entra al sistema se valida, sanitiza, tipifica
- Principle of least privilege: containers no root, service accounts mínimo necesario
  - Dependency scanning: `pip audit`, `safety`, Dependabot
  - SQL injection prevention: siempre parametrized queries, nunca f-strings en SQL

  ### 🔍 Dependabot — Cómo funciona

   > **Dependabot** es un bot de GitHub que escanea automáticamente tus dependencias
   > y abre PRs cuando detecta una versión con vulnerabilidad conocida (CVE).

   **¿Qué hace exactamente?**
  - GitHub escanea tu `requirements.txt`, `pyproject.toml`, `package.json`, etc.
  - Lo compara contra la base de datos de CVEs (Common Vulnerabilities and Exposures)
  - Si encuentra una dependencia con CVE conocida, **abre un PR** que actualiza esa dependencia
  - El PR te muestra: qué CVE, qué versión actual, a qué versión actualiza, y si hay breaking changes

   **Ejemplo de PR de Dependabot:**

   ```text
   Bump requests from 2.31.0 to 2.32.0

   CVE-2024-12345 (CRITICAL): Request smuggling via missing timeout
   - Current version: 2.31.0
   - Fixed in: 2.32.0
   - Changelog: https://github.com/psf/requests/releases/tag/v2.32.0
   ```

   **¿Qué significa cada severity?**

   | Severidad | Significado | Acción |
   | :---------- | :------------ | :------- |
   | **CRITICAL** | Explotable remotamente, daño grave | **Actualizar HOY** |
   | **HIGH** | Explotable, daño significativo | Actualizar en el sprint actual |
   | **MODERATE** | Condiciones específicas para explotar | Actualizar pronto |
   | **LOW** | Impacto mínimo o difíciles condiciones | Actualizar cuando se pueda |

   **¿Cómo se configura?**

   En `.github/dependabot.yml`:

   ```yaml
   version: 2
   updates:
     - package-ecosystem: "pip"
       directory: "/"
       schedule:
         interval: "weekly"  # weekly | daily | monthly
       open-pull-requests-limit: 10
       labels:
         - "dependencies"
         - "security"
   ```

   **¿Siempre hay que aceptar los PRs de Dependabot?**

   **NO.** No todo PR de Dependabot hay que aceptarlo automáticamente:

   | Situación | Hacé |
   | :---------- | :----- |
   | CVE crítica en dependencia directa | ✅ Merge priority |
   | CVE alta en dependencia directa | ✅ Testeá y merge |
   | CVE en dependencia transitiva (sub-dependencia) | ⚠️ Evaluá si realmente te afecta |
   | Actualización de patch (2.31.0 → 2.31.1) | ✅ Seguro, merge |
   | Actualización de minor (2.31.0 → 2.32.0) | ⚠️ Revisá changelog, puede tener cambios |
   | Actualización de major (2.31.0 → 3.0.0) | ❌ Revisá breaking changes primero |

   **La regla de Senior:** Mantené las dependencias actualizadas. El mayor riesgo de seguridad
   no es un bug en tu código — son las dependencias con CVEs conocidas que no actualizaste.

---

## 8. Pilar VI — Career Navigation & Marca Personal

### 8.1 Cómo mostrás tu impacto como Senior

El problema más común: hacés un laburazo pero nadie lo sabe.

**Frameworks:**

1. **Write it down** — Documentá tus logros en un brag document
2. **Quantify everything** — No "mejoré el scraper" sino "reduje latencia 60% (de 5s a 2s) y ahorré $500/mes en infra"
3. **Show before/after** — Métricas antes de tu cambio vs después
4. **Share knowledge** — Writing docs, giving talks, mentoring count as impact
5. **Get visibility** — Presentá en demos, escribí RFCs, comentá en PRs de otros equipos

### 8.2 Brag Document — Template

```markdown
# My Brag Document — 2026

## Projects I Led
- **Proyecto X**: Migré scraper legacy a asyncio. Reduje tiempo de ejecución de 45min a 8min.
  Impacto: 5 equipos dejaron de esperar datos. Ahorro estimado: $X/mes en compute.

## Impact I Had
- Code reviews: 50+ PRs reviewed, ~20 bugs prevented
- Mentoring: 2 juniors que lideraron features después de 3 meses
- Documentation: Escribí 3 RFCs y 5 guías técnicas

## Skills I Built
- System Design: Diseñé y deployé scraper distribuido con Argo + K8s
- Leadership: Organicé la migración de 12 scrapers a una arquitectura unificada

## Goals for Next Quarter
- Aprender Kafka en profundidad
- Dar una charla interna sobre system design para scrapers
```

### 8.3 Networking y Marca Personal

| Actividad | Frecuencia | Impacto |
| :---------- | :----------: | :-------: |
| **LinkedIn** — posts semanales sobre lo que aprendés | 1/semana | Medio |
| **GitHub** — contribuir a proyectos open source | 1/mes | Alto |
| **Technical writing** — blog sobre tu experiencia | 1/mes | Alto |
| **Meetups / Conferencias** — networking + aprender | 1/mes | Medio |
| **Mock interviews** — dar y recibir | 2/mes | **Muy alto** |
| **LeetCode** — mantener el skill | 30min/día | Alto |

---

## 9. Pilar VII — Technical Writing & Comunicación

### 9.1 ADRs (Architecture Decision Records)

Un ADR documenta una decisión de arquitectura: contexto, opciones consideradas, decisión, consecuencias.

```markdown
# ADR-001: Usar colas de mensajes para scraping asíncrono

## Context
El scraper actual procesa URLs secuencialmente. Necesitamos escalar a 10k URLs/día.

## Opciones Consideradas
- **Opción A**: asyncio.gather con Semaphore → simple, no persistente si el proceso muere
- **Opción B**: Kafka → alta throughput, persistente, pero overkill para 10k/día
- **Opción C**: Redis Queue (RQ) → simple, persistente, justo para el volumen actual

## Decisión
Elegimos Redis Queue (Opción C). Es lo suficientemente robusto para 10k/día,
fácil de operar, y podemos migrar a Kafka si escalamos a 1M/día.

## Consecuencias
+ Fácil de implementar y mantener
+ Escalable horizontalmente (agregar workers)
- No tiene replay de mensajes como Kafka
- Si Redis se cae, perdemos la cola (aceptable para el caso de uso actual)
```

### 9.2 RFCs (Request for Comments)

Para cambios grandes que requieren consenso. Estructura:

1. **Summary** — un párrafo
2. **Motivation** — por qué necesitamos esto
3. **Detailed Design** — arquitectura, componentes, APIs, data model
4. **Alternatives** — qué otras opciones consideramos y por qué no las elegimos
5. **Migration Plan** — cómo llegamos de estado actual a estado deseado
6. **Risks & Mitigations** — qué puede salir mal

---

## 10. Pilar VIII — Metodología de Aprendizaje + Data Analysis

> Del roadmap de Data Analyst (`data-analyst/`): **cómo** aprendemos, no solo **qué** aprendemos.
> Esto es lo que separa a un autodidacta efectivo de uno que da vueltas.

---

### 10.1 Filosofía Central

#### Conceptos antes de herramientas

Primero entendés el **problema**, después evaluás **herramientas**, finalmente aprendés la **elegida**.

```
Problema → Criterios → Alternativas → Decisión → Práctica
```

No aprendés herramientas porque sí. Aprendés porque resuelven un problema concreto y las elegís con criterio.

#### Ciclo de aprendizaje (4 pasos)

```
1. LEER       → teoría (10-20%)
2. PRACTICAR  → ejercicios deliberados (50-60%)
3. PROYECTO   → aplicar en contexto real (20-30%)
4. REVISAR    → qué aprendí, qué me costó, qué sigue (10%)
```

El 80% del tiempo es PRACTICAR + PROYECTO. Si estás leyendo más del 20%, estás haciendo mal.

#### Cero IA para escribir código

- ❌ No pedirle a ChatGPT que escriba una query, un scraper o un test
- ✅ Sí preguntar conceptos, diferencias, criterios, o revisar código ya escrito
El objetivo es que **tu cabeza** aprenda los patrones, no que los delegues.

#### Regla del trabado

Si te trabás **20 minutos** en algo, saltá y volvé después. No rompas el flow. El cerebro sigue procesando en background.

---

### 10.2 Tablas de Comparación de Tecnologías

Cada tecnología deberías evaluarla con estos criterios antes de decidir:

| Criterio | Pregunta |
| :--------- | :--------- |
| **Demanda laboral** | ¿Piden esto en los puestos que quiero? |
| **Curva de aprendizaje** | ¿Cuánto cuesta llegar a productivo? |
| **Transferibilidad** | ¿Lo que aprendo acá me sirve para otras herramientas? |
| **Ecosistema** | ¿Tiene comunidad, docs, paquetes, soporte? |
| **Madurez** | ¿Es estable o está cambiando rápido? |
| **Costo** | ¿Es gratis? ¿Tiene free tier? |

**Ejemplo aplicado al stack Python:**

| Alternativa | Demanda | Curva | Transferible | Ecosistema | Madurez | Veredicto |
| :----------- | :-------: | :-----: | :-----------: | :---------: | :------: | :--------- |
| **FastAPI** ✅ | 🔥 Alta | Baja | ✅ A cualquier async | Excelente | Sólida | **Elegido** |
| Flask | Media | Baja | ✅ Similar | Excelente | Muy madura | Alternativa válida |
| Django | Alta | Alta | Parcial | Excelente | Muy madura | Overkill para APIs |

---

### 10.3 Ritmo Semanal Recomendado

| Día | Tiempo | Foco |
| :---- | :------: | :----- |
| Lun | 1.5-2h | Tema nuevo (leer + ejercicios guiados) |
| Mar | 1.5-2h | Práctica deliberada |
| Mié | 1.5-2h | Ejercicios + errores comunes |
| Jue | 1.5-2h | Proyecto / integración |
| Vie | 1-1.5h | Repaso + desafío o mock |
| Sáb | 1-2h | Proyecto grande o recuperación |
| Dom | OFF | Desconexión total |

**Reglas:** 50min foco / 10min pausa (Pomodoro). Una tecnología a la vez. Bitácora cada día.

---

### 10.4 Bitácora de Sesión

Al final de cada sesión, escribí:

```markdown
## Sesión YYYY-MM-DD
Tecnología: ___
Tema: ___
Tiempo: ___
Qué aprendí: ___
Qué me costó: ___
Qué sigue: ___
```

---

### 10.5 Tecnologías del Mundo Data que un Senior Python Debería Conocer

No vas a ser Data Analyst, pero estas herramientas aparecen en conversaciones con equipos de datos y stakeholders.

| Tecnología | Qué es | Por qué importa | Nivel |
| :----------- | :------- | :---------------- | :----: |
| **dbt** | Transformaciones SQL versionadas, tests, documentación | El equipo de datos lo usa. Entenderlo te permite hablar su idioma. | 🟡 Conceptual |
| **Great Expectations** | Data quality: validar datos en producción | Si tu pipeline scraping valida datos, esto es el estándar | 🟡 Conceptual |
| **DuckDB** | SQL analytics embebido (0 config) | Reemplaza Pandas para análisis rápidos | 🟢 Bajo |
| **Polars** | DataFrame en Rust, multiproceso | Cuando Pandas no da abasto con datasets grandes | 🟢 Bajo |
| **Modelado dimensional** | Star Schema, Snowflake, SCD | Diseñar esquemas para análisis (lo vimos en SQL) | 🟡 Repaso |

### 10.6 Métricas de Negocio (para hablar con stakeholders)

| Métrica | Qué es | Fórmula |
| :-------- | :------- | :-------- |
| **CAC** | Costo de Adquisición de Cliente | Gasto marketing / Clientes nuevos |
| **LTV** | Valor de por vida del cliente | Ticket promedio × Compras/año × Años retención |
| **Churn** | Tasa de abandono | Clientes que se fueron / Total clientes |
| **Retención** | % de clientes que siguen | 1 - Churn |
| **Cohorte** | Grupo por período de adquisición | Segmentar comportamiento por mes |
| **Funnel** | Embudo de conversión | Visitantes → Leads → Oportunidades → Clientes |

**Ejemplo Senior:** "Esta optimización reduce el churn 5%, lo que equivale a $X anuales en LTV retenido."

---

## 11. Plan Integrado 24 Semanas

### Estructura general

```text
Semanas 1-12: Plan actual (stack técnico) ← ya lo tenés
Semanas 13-24: System Design + Leadership + Behavioral + Algos
PARALELO: Behavioral stories desde la semana 1
PARALELO: Algoritmos 30 min/día desde la semana 1
```

### ⚡ Carga semanal total

| Actividad | Tiempo |
| :---------- | :------: |
| Plan técnico existente (semanas 1-12) | 8h/sem |
| System Design study (semanas 13-24) | 4h/sem |
| Algoritmos (LeetCode) | 3.5h/sem (30min/día) |
| Behavioral stories prep | 1h/sem |
| **Total** | **~12h/sem** |

### Semanas 1-12: Plan existente (sin cambios)

Seguí el `README.md` para el mapa de material y prioridades del stack.

### Semanas 13-16: System Design Foundations

**Semana 13: Distributed Systems Fundamentals**

| Día | Tema | Recurso |
| :---- | :----- | :-------- |
| Lun | CAP Theorem + PACELC | [CAP Theorem explained](https://www.youtube.com/watch?v=BHqjEjzAicA) |
| Mar | Consistency Models (strong, eventual, causal) | [Jepsen: Consistency Models](https://jepsen.io/consistency) |
| Mié | Consensus: Raft (visual), Paxos (conceptual) | [Raft Visualization](https://raft.github.io/) |
| Jue | Replication: leader-follower, multi-leader, quorum | [DDIA Chapter 5](https://dataintensive.net/) |
| Vie | Partitioning: hash, range, directory-based | [DDIA Chapter 6](https://dataintensive.net/) |
| Sáb | Ejercicio: diseñar un scraper distribuido (primera versión) | Práctica |
| Dom | **Repaso + auto-evaluación** | |

**Semana 14: Architectural Patterns**

| Día | Tema | Recurso |
| :---- | :----- | :-------- |
| Lun | Event-Driven Architecture + Message Queues | [Event-Driven Architecture](https://www.youtube.com/watch?v=STKCRSUshUY) |
| Mar | CQRS + Event Sourcing | [Martin Fowler: CQRS](https://martinfowler.com/bliki/CQRS.html) |
| Mié | Saga Pattern (choreography vs orchestration) | [Saga Pattern](https://microservices.io/patterns/data/saga.html) |
| Jue | Outbox Pattern + Idempotency | [Outbox Pattern](https://microservices.io/patterns/data/transactional-outbox.html) |
| Vie | Circuit Breaker + Bulkhead + Backpressure | [Resilience Patterns](https://docs.microsoft.com/en-us/azure/architecture/patterns/) |
| Sáb | Rate Limiting: token bucket, leaky bucket, sliding window | Implementá un rate limiter en Python |
| Dom | **Repaso + auto-evaluación** | |

**Semana 15: Storage & Networking for Senior**

| Día | Tema | Recurso |
| :---- | :----- | :-------- |
| Lun | SQL vs NoSQL: cuándo cada uno, trade-offs | [SQL vs NoSQL](https://www.youtube.com/watch?v=0buKQHok0oQ) |
| Mar | PostgreSQL advanced: MVCC, replication, partitioning | [PostgreSQL docs](https://www.postgresql.org/docs/current/) |
| Mié | Redis: Cluster, Sentinel, persistence, use cases | [Redis docs](https://redis.io/docs/) |
| Jue | Kafka: partitioning, consumer groups, exactly-once | [Kafka docs](https://kafka.apache.org/documentation/) |
| Vie | Load Balancing, Reverse Proxy, DNS, CDN | [System Design Interview](https://www.amazon.com/System-Design-Interview-Insiders-Guide/dp/1736049119) |
| Sáb | **Ejercicio:** Diseñar el scraper distribuido versión 2 con colas + caching | Práctica |
| Dom | **Repaso + auto-evaluación** | |

**Semana 16: System Design Practice**

| Día | Tema | Recurso |
| :---- | :----- | :-------- |
| Lun | Diseñar URL Shortener | [System Design Primer](https://github.com/donnemartin/system-design-primer) |
| Mar | Diseñar Web Crawler / Scraper Distribuido ← TU TARGET | [System Design Primer](https://github.com/donnemartin/system-design-primer) |
| Mié | Diseñar Rate Limiter | [System Design Primer](https://github.com/donnemartin/system-design-primer) |
| Jue | Diseñar un sistema de notificaciones | Practicá el framework de 7 pasos |
| Vie | Diseñar Logging Distribuido (similar a Loki) | Practicá el framework de 7 pasos |
| Sáb | **Mock interview:** grabate diseñando un sistema | 45 min, sin pausa, en voz alta |
| Dom | **Repaso de las 4 semanas + auto-evaluación** | |

### Semanas 17-20: Leadership & Behavioral

**Semana 17: Code Review + Technical Writing**

| Día | Tema | Recurso |
| :---- | :----- | :-------- |
| Lun | Code Review como Senior: qué mirar, cómo comunicar | [Senior Code Review Guide](https://novvista.com/senior-engineer-code-review-guide/) |
| Mar | Ejercicio: review 3 PRs reales de Python open source | Buscar PRs en GitHub |
| Mié | ADRs: Architecture Decision Records | [ADR docs](https://adr.github.io/) |
| Jue | Escribí un ADR para tu scraper (ej: "Por qué elegí asyncio sobre threading") | Práctica |
| Vie | RFCs: Request for Comments | [RFC template](https://github.com/rust-lang/rfcs) |
| Sáb | Escribí un RFC para un feature de tu scraper | Práctica |
| Dom | **Repaso + auto-evaluación** | |

**Semana 18: Mentoring + Stakeholder Management**

| Día | Tema | Recurso |
| :---- | :----- | :-------- |
| Lun | Mentoring frameworks: cómo guiar sin dar la respuesta | [Engineering Lead Playbook](https://github.com/khasky/engineering-lead-playbook) |
| Mar | Onboarding: cómo integrar un nuevo dev al equipo | Práctica: armá un plan de onboarding |
| Mié | Stakeholder Communication: reporting, status updates | Ejercicio: escribí un email a un stakeholder no técnico explicando un delay |
| Jue | Decir "no" profesionalmente: alternativas, trade-offs | Roleplay: stakeholder pide un feature imposible para el viernes |
| Vie | Estimation: three-point, confidence intervals, risk buffer | Ejercicio: estimá un proyecto de 3 meses con márgenes |
| Sáb | **Ejercicio integrador:** Simulación de planning con stakeholders | Práctica |
| Dom | **Repaso + auto-evaluación** | |

**Semana 19: Influencia Sin Autoridad + Cross-team**

| Día | Tema | Recurso |
| :---- | :----- | :-------- |
| Lun | Building trust, finding win-win, data over opinion | [Influence Without Authority](https://www.amazon.com/Influence-Without-Authority-Allan-Cohen/dp/1119347711) |
| Mar | Cross-team collaboration: alignment, dependencies, contracts | Ejercicio: escribí un API contract entre 2 equipos |
| Mié | Handling technical disagreements: cómo resolver sin escalar | Roleplay: conflicto técnico con otro senior |
| Jue | Running effective meetings: standups, planning, retros | [Meeting facilitation](https://www.atlassian.com/team-playbook) |
| Vie | Remote communication: async-first, written updates, Loom | Práctica: escribí un weekly update |
| Sáb | **Ejercicio:** Simulación de negociación entre equipos | Práctica |
| Dom | **Repaso + auto-evaluación** | |

**Semana 20: Operations + Security**

| Día | Tema | Recurso |
| :---- | :----- | :-------- |
| Lun | Incident Response: SEVs, triage, mitigation, post-mortem | [Incident Response Guide](https://www.pagerduty.com/resources/guides/incident-response/) |
| Mar | Escribí un post-mortem para un incidente real o ficticio | Práctica |
| Mié | SLOs, SLIs, SLAs, Error Budgets | [Google SRE Book](https://sre.google/sre-book/table-of-contents/) |
| Jue | OWASP Top 10: cómo aplica a tu scraper/API | [OWASP Top 10](https://owasp.org/www-project-top-ten/) |
| Vie | Security: secrets management, least privilege, supply chain | [Security Best Practices](https://cheatsheetseries.owasp.org/) |
| Sáb | **Ejercicio:** Security audit de tu proyecto scraper | Práctica |
| Dom | **Repaso de las 4 semanas + auto-evaluación** | |

### Semanas 21-24: Interview Prep + Ensamblaje Final

**Semana 21: Behavioral Stories — Writing**

| Día | Tema | Recurso |
| :---- | :----- | :-------- |
| Lun | Escribí historias STAR #1, #2, #3 | Template de sección 5.2 |
| Mar | Escribí historias STAR #4, #5, #6 | Ídem |
| Mié | Escribí historias STAR #7, #8, #9, #10 | Ídem |
| Jue | Refiná cada historia: resultado cuantificable, trade-offs, aprendizaje | Revisión |
| Vie | Practicá en voz alta historias #1-#5 (grabate) | Timer 2-3 min cada una |
| Sáb | Practicá en voz alta historias #6-#10 (grabate) | Timer 2-3 min cada una |
| Dom | Escuchate, corregí, re-escribí lo que no funciona | |

**Semana 22: Mock Interviews — System Design**

| Día | Tema | Recurso |
| :---- | :----- | :-------- |
| Lun | Mock: diseñar web crawler (con feedback grabado) | 45 min |
| Mar | Mock: diseñar rate limiter (con feedback grabado) | 45 min |
| Mié | Mock: diseñar data pipeline (con feedback grabado) | 45 min |
| Jue | Revisar grabaciones, identificar patrones de error | Análisis |
| Vie | Repetir mocks con correcciones | 45 min cada uno |
| Sáb | Mock con otra persona (intercambio) | pramp.com / interviewing.io |
| Dom | **Repaso de la semana** | |

**Semana 23: Mock Interviews — Full Loop**

| Día | Tema | Recurso |
| :---- | :----- | :-------- |
| Lun | **Mock full 1:** Algoritmo (30min) + System Design (45min) + Behavioral (30min) | Timer, grabación |
| Mar | Revisión del mock 1: qué mejorar | Análisis |
| Mié | **Mock full 2:** Algoritmo (30min) + System Design (45min) + Behavioral (30min) | Timer, grabación |
| Jue | Revisión del mock 2: qué mejorar | Análisis |
| Vie | **Mock full 3:** con otra persona | pramp.com |
| Sáb | Repaso general de conceptos débiles | |
| Dom | **Descanso — recargá energías** | |

**Semana 24: Final Prep + Mindset**

| Día | Tema |
| :---- | :----- |
| Lun | Repaso de System Design: frameworks, trade-offs, tus mocks |
| Mar | Repaso de Behavioral: tus 10 historias pulidas |
| Mié | Repaso técnico: conceptos débiles identificados en los mocks |
| Jue | **Mindset:** journaling de confianza, visualización positiva |
| Vie | Último mock completo (algoritmo + system design + behavioral) |
| Sáb | **CHECKLIST FINAL** — todo listo |
| Dom | A aplicar a todas las ofertas Senior que encuentres |

---

### 🏋️ Track Paralelo: Algoritmos (30 min/día, semanas 1-24)

Este track arranca desde la semana 1 y corre en **paralelo** a todo lo demás. Son 30 minutos por día, sin excusa.

| Semana | Categoría | Problemas Blind 75 |
| :------: | :---------- | :------------------- |
| 1 | Arrays & Hashing | Two Sum, Contains Duplicate, Valid Anagram, Group Anagrams |
| 2 | Two Pointers | Valid Palindrome, 3Sum, Container With Most Water |
| 3 | Sliding Window | Best Time to Buy/Sell Stock, Longest Substring Without Repeating |
| 4 | Stack | Valid Parentheses, Min Stack |
| 5 | Binary Search | Binary Search, Search Rotated Array, Find Min in Rotated |
| 6 | Linked List | Reverse Linked List, Merge Two Lists, Detect Cycle |
| 7 | Trees | Invert Tree, Max Depth, Diameter, Balanced Tree |
| 8 | Trees II | Same Tree, Subtree, Level Order, LCA |
| 9 | Graphs | Clone Graph, Course Schedule, Number of Islands |
| 10 | Graphs II | Pacific Atlantic, Word Ladder |
| 11 | Dynamic Programming | Climbing Stairs, Coin Change, Longest Increasing Subsequence |
| 12 | DP II | 0/1 Knapsack, Word Break, House Robber |
| 13 | Intervals | Merge Intervals, Insert Interval, Non-overlapping |
| 14 | Heaps | Top K Frequent, Kth Largest, Median from Data Stream |
| 15 | Recursion / Backtracking | Subsets, Permutations, Combination Sum |
| 16 | System Design Coding | LRU Cache, Design HashMap, Rate Limiter |
| 17-24 | **Repaso + Medium/Hard** | Rehacer problemas débiles + NeetCode 150 |

**Regla:** Si un problema te cuesta más de 30 min, mirá la solución, entendela, y reescribila de memoria al día siguiente.

---

### 🎯 Track Paralelo: Behavioral Stories (1 h/sem, semanas 1-24)

Este track también arranca desde la semana 1. Una hora por semana, siempre.

| Semana | Actividad |
| :------: | :---------- |
| 1-2 | Brainstorm: escribí una lista de 20 proyectos/logros/desafíos de tu carrera |
| 3-4 | Seleccioná los 10 más potentes. Escribí Situation + Task para cada uno. |
| 5-6 | Escribí Action + Result para cada uno. **Resultados cuantificables.** |
| 7-8 | Agregá "Alternativas consideradas" y "Qué aprendería diferente" |
| 9-10 | Reducí cada historia a 2-3 minutos. Editá lo que sobre. |
| 11-12 | Practicá en voz alta historias 1-5. Grabate. Escuchate. Corregí. |
| 13-14 | Practicá en voz alta historias 6-10. Grabate. Escuchate. Corregí. |
| 15-16 | Practicá con timer: 2 min exactos por historia |
| 17-18 | Pedí feedback: contale las historias a un amigo / mentor |
| 19-20 | Refiná basado en feedback externo |
| 21-24 | Práctica diaria: elegí 1 historia al azar cada día y respondela en voz alta |

---

## 12. Recursos

### 📚 Libros — Léelos (no opcional)

| Libro | Por qué | Prioridad |
| :------ | :-------- | :---------: |
| **Designing Data-Intensive Applications (DDIA)** — Martin Kleppmann | La BIBLIA de system design. Léelo completo. | 🔴 IMPOSTERGABLE |
| **System Design Interview** — Alex Xu (Vol 1 y 2) | Prep específica para entrevistas. | 🔴 IMPOSTERGABLE |
| **The Staff Engineer's Path** — Tanya Reilly | Senior+ leadership, influencia, comunicación. | 🔴 IMPOSTERGABLE |
| **The Pragmatic Programmer** — Hunt & Thomas | Mindset, craft, professionalidad. | 🔴 Alta |
| **Clean Code** — Robert C. Martin | Código mantenible, nombrado, funciones. | 🟡 Media (ya sabés mucho) |
| **Staff Engineer** — Will Larson | Para entender el nivel arriba de Senior. Inspirador. | 🟡 Media |
| **An Elegant Puzzle** — Will Larson | Systems de engineering management, pero útil para seniors. | 🟡 Media |
| **Influence Without Authority** — Cohen & Bradford | El clásico de influencia. | 🟢 Baja pero muy recomendada |
| **A Philosophy of Software Design** — John Ousterhout | Cómo diseñar software que no acumule complejidad. 180 páginas que cambian tu forma de pensar. | 🔴 Alta |
| **Refactoring (2nd Ed.)** — Martin Fowler | Catálogo de refactorings con técnicas seguras. Mejorar código sin romperlo. | 🔴 Alta |
| **Working Effectively with Legacy Code** — Michael Feathers | Cómo cambiar código sin tests. ESENCIAL para el primer laburo. | 🔴 Alta |
| **Effective Python (3rd Ed.)** — Brett Slatkin | 125 best practices de Python idiomático. Before/after de código real. | 🟡 Media |
| **The Effective Engineer** — Edmond Lau | Cómo maximizar tu impacto, priorizar, y aprender más rápido. | 🟡 Media |
| **Why Programs Fail** — Andreas Zeller | Debugging sistemático: método científico para encontrar bugs. | 🟡 Media |
| **The Senior Software Engineer** — David Copeland | El rol NO técnico del Senior: liderar sin autoridad, manejar ambigüedad. | 🟡 Media |

> 📖 Tené en cuenta que hay una carpeta dedicada: [`libros/`](libros/README.md) con el tracker de progreso, notas por libro, y el archivo [`libros-habilidades.md`](libros/libros-habilidades.md) con más detalle sobre cada libro y las habilidades cotidianas que el roadmap no cubre (refactoring, debugging metodológico, leer código ajeno, deuda técnica, filosofía de API design, estrategia de errores, logging, performance optimization, 12-factor app, toma de decisiones).

### 🎓 Cursos

| Curso | Por qué |
| :------ | :-------- |
| [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview) | El curso más famoso de system design para entrevistas |
| [Grokking Advanced System Design](https://www.designgurus.io/course/grokking-advanced-system-design) | System design avanzado |
| [MIT 6.824: Distributed Systems](https://pdos.csail.mit.edu/6.824/) | El curso de sistemas distribuidos de MIT (gratis) |
| [Google SRE Course](https://sre.google/books/) | Site Reliability Engineering (gratis) |

### 🌐 Plataformas de Práctica

| Plataforma | Para qué |
| :----------- | :--------- |
| [NeetCode.io](https://neetcode.io/practice) | Algoritmos clasificados por patrón (Blind 75 + 150) |
| [LeetCode](https://leetcode.com) | Algoritmos + System Design (premium) |
| [Pramp](https://www.pramp.com) | Mock interviews GRATIS con otras personas |
| [Interviewing.io](https://interviewing.io) | Mock interviews anónimas |
| [GreatFrontEnd](https://www.greatfrontend.com) | System Design + Coding (también tiene Frontend) |
| [DesignGurus](https://www.designgurus.io) | System Design courses + mock interviews |

---

## 13. Checklist Final — ¿Estás listo para Senior?

### Técnico

- [ ] Podés diseñar un **web crawler distribuido** que procese 10M URLs/día, explicando: CAP, sharding, caching, colas, idempotency, trade-offs
- [ ] Podés **estimar escala**: QPS, storage, bandwidth, costos
- [ ] Resolvés **LeetCode Medium** en 30 minutos (al menos el Blind 75)
- [ ] Explicás trade-offs de **almacenamiento** (SQL vs NoSQL, Redis vs Kafka)
- [ ] Tenés un **proyecto completo** deployado con el stack target (scraper + FastAPI + K8s + Argo + CI/CD + observabilidad)

### Leadership

- [ ] Explicás **cómo hacés code review** y QUÉ mirás que un junior no mira
- [ ] Explicás **cómo mentoreás** a un junior (con un ejemplo real)
- [ ] Explicás **cómo manejás un desacuerdo técnico** (con un ejemplo real)
- [ ] Explicás **cómo estimás proyectos grandes** (con márgenes, riesgos, alternativas)
- [ ] Explicás **cómo priorizás** cuando hay conflicto entre calidad, features, y deadlines

### Behavioral

- [ ] Tenés **10 historias STAR** preparadas, escritas, y practicadas
- [ ] Cada historia tiene **resultado cuantificable**
- [ ] Cada historia menciona **alternativas consideradas** y **por qué elegiste esa**
- [ ] Podés contar una historia de **fracaso** sin sonar incompetente
- [ ] Podés contar una historia de **conflicto** sin sonar conflictivo

### Mindset

- [ ] Pensás en **outcomes**, no en outputs
- [ ] Sabés **cuándo NO escribir código**
- [ ] **Desafiás requerimientos ambiguos** en vez de ejecutarlos ciegamente
- [ ] Te **comunicás con no-técnicos** sin jargon innecesario
- [ ] **Multiplicás tu impacto** a través de otros, no solo con tu código

### Operaciones

- [ ] Sabés **responder a un incidente**: triage, mitigation, post-mortem
- [ ] Entendés **SLOs, SLIs, error budgets**
- [ ] Conocés **OWASP Top 10** y cómo aplica a tu stack
- [ ] Escribís **ADRs y RFCs** claros

---

## 14. 📖 Tópicos del Mundo Data que Complementan tu Perfil

> En el roadmap de Data Analyst encontré conceptos que cualquier Senior Python debería conocer
> aunque no sea Data Analyst. No son obligatorios para una entrevista Senior, pero aparecen
> en charlas con equipos de datos, stakeholders, y en el día a día de productos data-driven.

---

### 15.1 Linux — Navegación, Automatización y Administración

> **Fuente:** `data-analyst/linux/` — 4 niveles de competencia

El 95% de los servidores cloud corren Linux. Como Senior Python, vas a ssh a servidores, revisar logs, correr scripts, y debuggear en producción. No es opcional.

**Nivel 1 — Supervivencia**

- [ ] Navegación: ls, cd, pwd, find, locate
- [ ] Archivos: cat, less, head, tail, touch, mkdir, cp, mv, rm
- [ ] Búsqueda: grep (flags: -r, -i, -n, -l), wc, sort, uniq
- [ ] Documentación: man
- [ ] Redirección: \>, \>>, \| (pipe), 2>&1
- [ ] Output: echo, printf
- [ ] **Pitfall:** `rm -rf` sin verificar — siempre ls antes de rm

**Nivel 2 — Productividad**

- [ ] sed: substitución (s/old/new/g), borrado de líneas
- [ ] awk: imprimir columnas ({print \$1}), filtros (\$3 > 100), sumas
- [ ] curl: GET, POST, headers (-H), output (-o)
- [ ] ssh: conexión remota, keys, config
- [ ] scp / rsync: copiar archivos
- [ ] tar, gzip, zip: compresión
- [ ] xargs: ejecutar comandos desde stdin
- [ ] **Pitfall:** grep sin -l muestra líneas enteras — usar -l para solo nombres

**Nivel 3 — Administración**

- [ ] Permisos: chmod (755/644), chown, umask
- [ ] Procesos: ps, top/htop, kill (SIGTERM, SIGKILL)
- [ ] Servicios: systemctl (start, stop, status, enable), journalctl
- [ ] Disco: df, du
- [ ] Variables de entorno: env, export, \$PATH, \~/.bashrc
- [ ] **Pitfall:** chmod 777 — permiso inseguro. Usar 755 para scripts, 644 para archivos.

**Nivel 4 — Automatización**

- [ ] Scripts bash: shebang (#\!/bin/bash), variables, if/for/while, funciones
- [ ] Cron: crontab -e (sintaxis: minuto hora día mes día_semana comando)
- [ ] systemd timers: alternativa moderna a cron
- [ ] **Pitfall:** cron sin PATH completo — exportar PATH en el script

---

### 15.2 Git/GitHub — Colaboración y Maestría

> **Fuente:** `data-analyst/git-github/` — 3 niveles + GitHub Actions

Git no se estudia, se practica todos los días. Estos son los niveles que separan a un usuario de un Senior.

**Nivel 1 — Individual**

- [ ] init, add, commit, status, log (oneline, graph, pretty)
- [ ] diff (antes de commit), .gitignore
- [ ] remote add, push, pull, fetch (vs pull: entender diferencia)
- [ ] **Regla:** mensajes de commit en formato convencional (feat:, fix:, docs:, test:)

**Nivel 2 — Colaboración**

- [ ] branch, checkout/switch, merge (fast-forward vs 3-way)
- [ ] Pull Requests, code review, merge
- [ ] Resolución de conflictos (terminal + VS Code)
- [ ] **Regla:** nunca commit a main. Siempre branch → PR → merge.

**Nivel 3 — Maestría**

- [ ] rebase interactivo (-i): squash, reword, drop, fixup
- [ ] cherry-pick: aplicar commit específico a otra rama
- [ ] stash / stash pop: guardar cambios temporales
- [ ] reflog: recuperar commits "perdidos"
- [ ] tag: versionado semántico
- [ ] reset vs revert: deshacer cambios (reset borra history, revert crea commit nuevo)
- [ ] pull --rebase vs pull (evitar merge commits innecesarios)

**GitHub Actions (CI/CD)**

- [ ] .github/workflows/: estructura (on, jobs, steps)
- [ ] Triggers: push, pull_request, schedule, workflow_dispatch
- [ ] Cache: actions/cache para pip/npm
- [ ] Matrix: probar en múltiples versiones de Python

---

### 15.3 Pandas + Polars + DuckDB — Manipulación de Datos en Profundidad

> **Fuente:** `data-analyst/pandas-polars/` — 3 fases, 50 checkpoints

Usás Pandas en Datlas. Pero hay un nivel de profundidad que separa al que "usa Pandas" del que "domina la manipulación de datos".

**Fase 1 — Pandas Base**

- [ ] Series vs DataFrame, leer CSV/JSON/Parquet, head/info/describe
- [ ] loc vs iloc (label vs position), filtros booleanos, múltiples condiciones (&, \|, ~)
- [ ] Limpieza: isna, dropna, fillna, duplicated, drop_duplicates, astype, rename
- [ ] **Pitfall:** chained indexing (df[df['a']>5]['b']) — usar df.loc en vez

**Fase 1c — Transformaciones**

- [ ] groupby + agg(funciones), groupby + transform
- [ ] merge (inner/left/right/outer, on/index), concat (axis=0/1)
- [ ] apply, map, vectorización (operaciones sin apply)
- [ ] pivot_table, melt, crosstab
- [ ] Time series: resample, shift, rolling
- [ ] **Pitfall:** apply con lambdas lentas → vectorizar siempre que se pueda

**Fase 2 — Polars (cuando Pandas no alcanza)**

- [ ] DataFrame perezoso (lazy) vs ansioso (eager)
- [ ] Expresiones: pl.col(), pl.lit()
- [ ] scan_parquet (lazy) vs read_parquet (eager)
- [ ] LazyFrame: optimización del plan de consulta
- [ ] **Cuándo:** datasets > 1M filas, producción, multithreading

**Fase 2b — DuckDB (SQL sobre DataFrames)**

- [ ] duckdb.sql("SELECT ... FROM df") directamente sobre Pandas/Polars
- [ ] Consultar Parquet directamente sin cargar a memoria
- [ ] **Cuándo:** queries ad-hoc SQL, exploración rápida, 0 config

**Formatos de datos**

- [ ] CSV: legible pero lento y sin schema. Legacy.
- [ ] Parquet: columnar, comprimido, con schema. 🔥 Estándar analítica.
- [ ] Avro: row-based, para streaming (Kafka).
- [ ] **Regla:** Parquet es tu formato de salida. CSV solo para stakeholders.

---

### 15.4 Visualización de Datos — Matplotlib + Seaborn + Plotly

> **Fuente:** `data-analyst/visualizacion/` — Librerías de visualización

**Matplotlib (base)**

- [ ] line, bar, scatter, hist — los 4 gráficos fundamentales
- [ ] subplots (plt.subplots), personalización (colores, etiquetas, leyendas, títulos)
- [ ] **Regla:** matplotlib es el "CSS de los gráficos" — conocelo para personalizar, pero usá Seaborn para el día a día.

**Seaborn (alto nivel)**

- [ ] boxplot, heatmap, pairplot, countplot
- [ ] Distribuciones: distplot/histplot, kdeplot
- [ ] Regresión: lmplot, regplot
- [ ] **Cuándo:** análisis exploratorio rápido, estadístico

**Plotly (interactivo)**

- [ ] Gráficos interactivos con zoom, hover, selección
- [ ] **Cuándo:** dashboards, presentaciones, exploración de datos

**Streamlit (dashboards)**

- [ ] Ya lo usás en Crypto Tracker. Refuerzo: componentes (st.dataframe, st.plotly_chart, st.sidebar)

---

### 15.5 Estadística Aplicada — Descriptiva + Inferencial + A/B Testing

> **Fuente:** `data-analyst/estadistica-negocio/` — Estadística + Métricas de negocio

**Estadística Descriptiva**

- [ ] Media, mediana, moda, varianza, desvío estándar
- [ ] Percentiles, cuartiles, rango intercuartil (IQR)
- [ ] Correlación (Pearson, Spearman), matriz de correlación
- [ ] Distribuciones: normal, uniforme, binomial, Poisson

**Estadística Inferencial**

- [ ] Teorema del Límite Central (por qué la media muestral es normal aunque la población no lo sea)
- [ ] Intervalos de confianza (fórmula, interpretación)
- [ ] Pruebas de hipótesis: p-value, t-test, chi-cuadrado
- [ ] A/B testing: diseño, potencia estadística, tamaño muestral

---

## 15. 📝 Sistema de Evaluaciones (tipo facultad)

> Para consolidar el conocimiento, cada bloque del plan tiene **evaluaciones sin ayuda**, como los parciales de la facultad.
> Hacelas con timer, sin AI, sin Google, sin apuntes. Corregilas vos mismo con la clave de respuestas.

### 📁 Las evaluaciones están en `evaluaciones/`

```
evaluaciones/
├── 00-python-fundamentos.md        Evaluación (30 min)
├── 01-python-async.md              Evaluación (30 min)
├── 02-fastapi-pydantic.md          Evaluación (30 min)
├── 03-sql-server-avanzado.md       Evaluación (35 min)
├── 04-docker.md                    Evaluación (30 min)
├── 05-playwright.md                Evaluación (30 min)
├── 06-kubernetes.md                Evaluación (30 min)
├── 07-testing.md                   Evaluación (35 min)
├── 08-arquitectura-datos.md        Evaluación (30 min)
├── 09-argo-workflows.md            Evaluación (30 min)
├── 10-cicd-observabilidad.md       Evaluación (30 min)
├── 11-system-design.md             Evaluación (45 min)
├── 12-leadership.md                Evaluación (30 min)
├── 13-operations-security.md       Evaluación (30 min)
├── 14-algorithms.md                Evaluación (45 min)
├── 15-behavioral.md                Evaluación (40 min)
├── 16-parcial-stack-tecnico.md     🧩 Parcial (60 min)
├── 17-parcial-senior-skills.md     🧩 Parcial (60 min)
└── 18-final-completo.md            🏆 Final (90 min)
```

### 📅 Cuándo tomar cada evaluación

| Semana | Evaluación | Temas | Tipo | Tiempo |
| :------: | :----------- | :------ | :----: | :------: |
| 1-2 | `00-python-fundamentos.md` | Estructuras, decoradores, context managers, type hints, OOP | 📝 | 30 min |
| 2-3 | `01-python-async.md` | asyncio, event loop, gather, semáforos, retry | 📝 | 30 min |
| 3 | `02-fastapi-pydantic.md` | FastAPI, Pydantic v2, Depends, async SQL, BackgroundTasks | 📝 | 30 min |
| 4 | `03-sql-server-avanzado.md` | MERGE, Window Functions, SCD2, Execution Plans | 📝 | 35 min |
| 5 | `04-docker.md` | Dockerfile multi-stage, Compose, volúmenes, healthchecks | 📝 | 30 min |
| 6 | `05-playwright.md` | Playwright, anti-detección, proxies, scraping inverso | 📝 | 30 min |
| 7 | `06-kubernetes.md` | Pods, Deployments, Services, ConfigMaps, Secrets, CronJobs | 📝 | 30 min |
| 8 | `07-testing.md` | pytest, fixtures, mocking, Testcontainers, Hypothesis | 📝 | 35 min |
| 9 | `08-arquitectura-datos.md` | ETL vs ELT, SCD, CDC, colas, patrones | 📝 | 30 min |
| 10 | `09-argo-workflows.md` | DAGs, withParam, Artifacts, Script Templates | 📝 | 30 min |
| 11 | `10-cicd-observabilidad.md` | GitHub Actions, Prometheus, Grafana, Loki, alertas | 📝 | 30 min |
| 12 | `16-parcial-stack-tecnico.md` | **TODO el stack (semanas 1-12)** | 🧩 **Parcial** | 60 min |
| 15-16 | `11-system-design.md` | CAP, sharding, patrones, framework 7 pasos | 📝 | 45 min |
| 18 | `12-leadership.md` | Code Review, mentoring, estimación, conflictos | 📝 | 30 min |
| 20 | `13-operations-security.md` | Incident Response, SLOs, OWASP, SSRF | 📝 | 30 min |
| 22 | `14-algorithms.md` | Blind 75, LRU Cache, Trees, Graphs | 📝 | 45 min |
| 22 | `15-behavioral.md` | STAR stories, autoevaluación grabada | 📝 | 40 min |
| 23 | `22-tradeoff-eval.md` | Decisiones técnicas con criterios explícitos | ⚖️ Juicio | 40 min |
| 23 | `25-architecture-eval.md` | Monolith vs modular vs microservices + legacy | ⚖️ Juicio | 45 min |
| 24 | `20-code-review-eval.md` | Encontrar issues en PR realista | ⚖️ Juicio | 45 min |
| 24 | `23-incident-response-eval.md` | Simulación de incidente progresivo | ⚖️ Juicio | 50 min |
| 24 | `17-parcial-senior-skills.md` | **System Design + Leadership + Ops + Algos (semanas 13-24)** | 🧩 **Parcial** | 60 min |
| 25+ | `24-system-design-eval.md` | Diseñar scraper distribuido completo | ⚖️ Juicio | 60 min |
| 25+ | `26-performance-eval.md` | Performance debugging Python+DB+K8s | ⚖️ Juicio | 45 min |
| 25+ | `27-security-eval.md` | Vulnerabilidades en arquitectura | ⚖️ Juicio | 40 min |
| 25+ | `28-testing-eval.md` | Estrategia de testing para scraper | ⚖️ Juicio | 40 min |
| 26 | `18-final-completo.md` | **TODO (examen final integral)** | 🏆 **Final** | 90 min |

### 📐 Reglas para las evaluaciones

1. **Timer estricto.** No te pases ni un minuto. Si no terminás, anotá hasta dónde llegaste.
2. **Sin ayuda.** No AI, no Google, no apuntes, no docs, no libros. Como en un examen real.
3. **Respondé en hoja aparte.** No escribas en el PDF de la evaluación.
4. **Corregí con la clave.** Al final de cada evaluación está la clave de respuestas. Sé honesto.
5. **Registrá tu puntaje.** Cada evaluación tiene una tabla de autoevaluación al final. Llenala.

### 📊 Interpretación de resultados

#### Evaluaciones de concepto (30-45 min)

| Puntaje | Significado |
| :-------: | :------------ |
| 80-100% | ✅ Dominás el tema — avanzá |
| 60-79% | 🟡 Conceptos claros pero falta práctica — repasá errores |
| 40-59% | 🔴 Debilidades importantes — estudiá de nuevo y repetí |
| < 40% | ❌ No estás listo — repetí la(s) semana(s) correspondiente(s) |

#### Parciales integradores (60 min)

| Puntaje | Significado |
| :-------: | :------------ |
| 80-100% | ✅ Podés integrar conceptos — avanzá al siguiente bloque |
| 60-79% | 🟡 Integración parcial — repasá antes de seguir |
| < 60% | 🔴 No integrás los conceptos — repetí el bloque completo |

#### Final completo (90 min)

| Puntaje | Significado |
| :-------: | :------------ |
| 85-100% | ✅ **Senior Ready** — aplicá a todas las ofertas |
| 70-84% | 🟡 Casi listo — repasá las áreas débiles |
| 50-69% | 🔜 1-2 meses más de estudio |
| < 50% | ❌ Volvé a estudiar los temas donde fallaste |

### 🔄 Regla de repetición

- Si **desaprobás** una evaluación de concepto ( < 40% ): **repetí la semana** de estudio y tomá la evaluación de nuevo.
- Si **desaprobás** un parcial ( < 60% ): **repetí el bloque** (semanas 1-12 o 13-24) y tomá el parcial de nuevo.
- Si **desaprobás** el final ( < 50% ): **repetí TODO** el plan de 24 semanas.
- No avances al bloque siguiente si no aprobaste el anterior. El conocimiento es acumulativo.

### 🎯 Objetivo final

> Llegar a la semana 24 y **aprobar el Final Completo con 85+**. Ese es tu ticket para aplicar a cualquier posición Senior con confianza.

    ---

    ## 16. Lo que FALTA para estar 100%

    > Todo lo que un Senior necesita y que no está cubierto en las secciones anteriores.
    > Este es el **último escalón**: lo que te separa de un Senior completo.
    > Cada subsección tiene contenido real, no solo una lista de temas.

    ---

    ### 16.1 API Design — REST, GraphQL, gRPC

    #### REST: Convenciones que un Senior respeta

    | Principio | Qué significa | Ejemplo mal | Ejemplo bien |
    |:----------|:--------------|:------------|:-------------|
    | **Nouns, not verbs** | URLs representan recursos, no acciones | `GET /api/getUser` | `GET /api/users/{id}` |
    | **HTTP methods** | Cada método tiene semántica propia | `POST /deleteUser` | `DELETE /api/users/{id}` |
    | **Plural nouns** | Colecciones son plurales | `GET /api/user` | `GET /api/users` |
    | **Status codes** | El código HTTP dice qué pasó | 200 siempre + error en body | 404, 400, 500 según corresponda |
    | **Versioning** | URLs con versión para backward compat | `GET /api/users` (sin versión) | `GET /api/v1/users` |

    **Formatos de error consistentes:**

    ```json
    {
      "error": {
        "code": "VALIDATION_ERROR",
        "message": "Invalid email format",
        "field": "email",
        "details": "must contain @"
      }
    }
    ```

    **Pagination:**

    ```json
    {
      "data": [...],
      "meta": {
        "page": 2,
        "per_page": 20,
        "total": 150,
        "total_pages": 8,
        "next": "/api/v1/users?page=3&per_page=20",
        "prev": "/api/v1/users?page=1&per_page=20"
      }
    }
    ```

    **GraphQL vs REST vs gRPC — cuándo cada uno:**

    | Criterio | REST | GraphQL | gRPC |
    |:---------|:-----|:--------|:-----|
    | **Uso típico** | APIs públicas, browser | Dashboards, apps flexibles | Microservicios internos |
    | **Over-fetching** | Sí (trae más de lo que necesitás) | No (el cliente elige campos) | No (definido en proto) |
    | **Under-fetching** | Sí (múltiples requests) | No (un query trae todo) | No (streaming) |
    | **Caching** | HTTP cache nativo | Manual o Apollo | No nativo |
    | **Tooling** | Excelente | Bueno | Bueno |
    | **Performance** | Bueno | Bueno (pero N+1 queries) | Excelente (Protobuf binario) |
    | **Curva de aprendizaje** | Baja | Media | Media-Alta |

    **Regla de Senior:** Empezá con REST. Si necesitás flexibilidad, agregá GraphQL. Si necesitás performance entre servicios, usá gRPC.

    ---

    ### 16.2 Database Internals — Cómo funcionan las DBs por dentro

    #### Indexes: B-Tree vs Hash vs GIN

    | Tipo | Mejor para | Operaciones | Limitaciones |
    |:-----|:-----------|:------------|:-------------|
    | **B-Tree** (default en PostgreSQL) | Range queries, equality, sorting | `=`, `<`, `>`, `BETWEEN`, `LIKE 'abc%'` | No eficiente para arrays, full-text |
    | **Hash** | Equality exacto | `=` muy rápido | No range, no sorting, no PostgreSQL por defecto |
    | **GIN** (PostgreSQL) | Arrays, JSON, full-text | `@>`, `@@`, `?` | Más lento de actualizar |
    | **GiST** (PostgreSQL) | Geospatial, similarity | `<@>`, `~` | Complejo, solo para casos especiales |

    #### Query Planning — Qué pasa cuando ejecutás un SELECT

    ```sql
    EXPLAIN ANALYZE SELECT * FROM productos WHERE precio > 1000 ORDER BY nombre;
    ```

    El query planner:
    1. **Parsea** la query (SQL → AST)
    2. **Rewrite** (CTE expansion, subquery unnesting)
    3. **Planifica** (elige algoritmos de join, índices, orden de tables)
    4. **Ejecuta** (recorre los datos)

    **Algoritmos de join que el planner puede elegir:**
    - **Nested Loop**: O(n*m). Para tablas chicas o joins con índice.
    - **Hash Join**: O(n+m). Para tablas grandes sin índice.
    - **Merge Join**: O(n log n + m log m). Para tablas ya ordenadas.

    #### MVCC (Multi-Version Concurrency Control)

    PostgreSQL usa MVCC: cada transacción ve una **snapshot** de la DB en el momento que empezó.
    - No bloquea reads mientras writes están en progreso
    - Los writes crean nuevas versiones de las filas
    - VACUUM limpia las versiones viejas

    **Lo que un Senior sabe:** `VACUUM ANALYZE` regularmente, entender que DELETE no libera espacio inmediatamente, y que las transacciones largas consumen espacio en disco.

    ---

    ### 16.3 Performance Profiling

    #### El proceso de optimización (nunca optimices sin medir)

    ```text
    1. MEDÍ antes de tocar (benchmark actual)
    2. ENCONTRÁ el bottleneck real (profiler, no adivinanza)
    3. OPTIMIZÁ UN cambio a la vez
    4. MEDÍ después (benchmark nuevo)
    5. Si no mejoró, REVERTÍ y probá otra cosa
    ```

    #### Herramientas

    | Herramienta | Para qué | Cuándo usarla |
    |:------------|:---------|:--------------|
    | `cProfile` | CPU profiling | "Mi función tarda 2 segundos, ¿por qué?" |
    | `memory_profiler` | Memory profiling | "Mi proceso usa 2GB de RAM" |
    | `py-spy` | Sampling profiler en producción | "El servicio está lento pero no sé dónde" |
    | `line_profiler` | Profiling línea por línea | "Sé que la función X es lenta, ¿qué línea?" |
    | `flamegraph` | Visualización de call stack | "Quiero ver el stack completo de CPU time" |
    | `time` (shell) | Medir tiempo total | Benchmark rápido |
    | `AB` / `wrk` / `locust` | Load testing | "¿Cuántas requests/segundo aguanta?" |

    #### Ejemplo con cProfile

    ```python
    import cProfile
    import pstats

    def my_slow_function():
        # ... código ...
        pass

    profiler = cProfile.Profile()
    profiler.enable()
    my_slow_function()
    profiler.disable()

    stats = pstats.Stats(profiler).sort_stats('cumulative')
    stats.print_stats(10)  # Top 10 por tiempo cumulativo
    ```

    **Output típico:**
    ```
    ncalls  tottime  cumtime  filename:lineno(function)
    1000    0.500    1.200    scraper.py:45(parse_page)
    5000    0.100    0.800    requests.py:123(get)
    1       0.050    2.050    main.py:10(run_pipeline)
    ```

    **Regla de Senior:** Si `tottime` es alto y `cumtime` es similar, el problema está EN esa función. Si `tottime` es bajo pero `cumtime` es alto, el problema está en lo que LLAMA esa función.

    ---

    ### 16.4 Debugging Methodology

    #### El método científico aplicado a debugging

    | Paso | Qué hacés | Ejemplo |
    |:-----|:----------|:--------|
    | **1. Reproducí** | Encontrá el input exacto que lo dispara | "Falla cuando el HTML tiene un `<meta>` sin cerrar" |
    | **2. Hipótesis** | Formula UNA causa | "El parser de BeautifulSoup falla con `<meta>` sin cerrar" |
    | **3. Experimento** | Diseñá algo que pruebe ESA hipótesis | "Creo un HTML con `<meta>` sin cerrar y lo parseo" |
    | **4. Conclusión** | Si confirma → fix. Si no → nueva hipótesis | "No es el parser, es el encoding. Nueva hipótesis..." |

    #### Técnicas prácticas

    | Técnica | Cuándo usarla | Cómo |
    |:--------|:-------------|:-----|
    | **Binary search** | Bug en pipeline de 10 pasos | Probá el paso 5. Si funciona, el bug está después. Si no, antes. Reducí a la mitad cada vez. |
    | **Rubber duck** | No sabés por dónde empezar | Explicale el problema a un patito de goma (o un colega). En el 80% de los casos, encontrás la solución mientras lo explicás. |
    | **Git bisect** | Antes funcionaba, ahora no | `git bisect start`, `git bisect good <commit_bueno>`, `git bisect bad <commit_malo>` → Git binary search entre commits |
    | **Diff debugging** | Algo cambió y no sabés qué | `git diff HEAD~1 HEAD` o `diff file_old.py file_new.py` |
    | **Print debugging estratégico** | No querés configurar un debugger | `print(f"[DEBUG] variable={x}, tipo={type(x).__name__}, len={len(x)}")` |

    **Anti-patrón:** Cambiar cosas al azar y esperar que funcionen. "Probemos a ver si era esto". No. Eso es gambling, no debugging.

    **Lo que dice el libro "Why Programs Fail" (Zeller):**
    > "La mayoría de los bugs no se encuentran probando hipótesis, se encuentran eliminando hipótesis."

    ---

    ### 16.5 Reading Code Efficiently

    #### Cómo entender una codebase nueva rápido

    | Estrategia | Cómo | Cuándo |
    |:-----------|:-----|:-------|
    | **Entry point first** | Encontrá `main()` o el entrypoint. Seguí el flujo desde ahí. | Cuando querés entender el flujo general. |
    | **Tests como documentación** | Leé los tests primero. Muestran cómo se USA el código. | Cuando querés entender la API pública. |
    | **Top-down** | Empezá por las capas más altas (routers, controllers) y andá bajando. | Cuando entendés el dominio pero no la implementación. |
    | **Bottom-up** | Empezá por los modelos/core y andá subiendo. | Cuando querés entender los datos y estructuras. |
    | **Git log** | `git log --oneline -- graph` para ver cómo evolucionó. | Cuando querés entender por qué se hizo algo así. |

    **La regla del 80/20:** No necesitás entender el 100% del código para hacer un cambio. Entendé la zona que tocás. El resto lo entendés cuando sea necesario.

    **Preguntas que un Senior se hace al leer código:**
    1. ¿Cuál es el entry point? ¿Cómo se inicia el sistema?
    2. ¿Qué dependencias externas tiene? (DB, APIs externas, files)
    3. ¿Cómo se manejan los errores? (¿try/except global? ¿logging?)
    4. ¿Hay tests? ¿Cuánta cobertura?
    5. ¿Qué convenciones sigue? (naming, estructura, patrones)
    6. ¿Qué haría yo diferente?

    ---

    ### 16.6 Feature Flags y Deployment Strategies

    #### Feature Flags (toggles)

    ```python
    # Feature flags permiten activar/desactivar features sin deploy
    if is_feature_enabled("nuevo_scraper"):
        result = await new_scraper(url)
    else:
        result = await old_scraper(url)
    ```

    **Cuándo usar feature flags:**
    - Features en desarrollo que querés desplegar sin activar
    - A/B testing entre dos versiones
    - Rollback instantáneo (apagás el flag en vez de hacer revert del deploy)
    - Canary releases (activo para 10% de usuarios, después 50%, después 100%)

    **Librerías:** LaunchDarkly (enterprise), Unleash (open source), `feature-flags` (Python simple).

    #### Deployment Strategies

    | Estrategia | Cómo funciona | Downtime | Rollback |
    |:-----------|:-------------|:---------|:---------|
    | **Recreate** | Parar versión vieja → arrancar nueva | Sí (segundos) | Simple: volver a arrancar la vieja |
    | **Rolling Update** | Reemplazar pods de a uno | No | Automático si falla |
    | **Blue-Green** | Dos ambientes: blue (actual) y green (nuevo). Swap de tráfico. | No | Instantáneo: volver a blue |
    | **Canary** | 5% → 20% → 50% → 100% del tráfico | No | Gradual: reducí el % |

    **Trunk-Based Development:** Una rama `main`. Features cortas (1-2 días). Feature flags para features incompletas. CI/CD en cada commit. Es el modelo que usan Google, Meta, Amazon.

    ---

    ### 16.7 Monitoring Philosophy

    #### Golden Signals (Google SRE)

    | Señal | Qué es | Métrica típica |
    |:------|:-------|:---------------|
    | **Latency** | Cuánto tarda una request | p50, p95, p99 de response time |
    | **Traffic** | Cuántas requests por segundo | RPS, QPS |
    | **Errors** | Cuántas fallan | Error rate (% de requests con status 5xx) |
    | **Saturation** | Cuán lleno está el sistema | CPU%, memory%, queue depth, disk usage |

    #### RED Method (para servicios)
    - **Rate**: requests por segundo
    - **Errors**: requests fallidas por segundo
    - **Duration**: distribución de tiempo de respuesta

    #### USE Method (para recursos)
    - **Utilization**: % de tiempo que el recurso está ocupado
    - **Saturation**: cuánto trabajo está en cola esperando
    - **Errors**: conteo de errores del recurso

    #### Alert Fatigue — Qué NO alertar

    | Alertá | NO alertá |
    |:-------|:----------|
    | Tasa de error > 5% por 5 min | Un request fallido aislado |
    | Latencia p99 > 2s por 10 min | Latencia alta por 1 segundo |
    | CPU > 90% por 30 min | CPU alto durante un deploy |
    | Disco > 85% lleno | Disco al 60% |

    **Regla de Senior:** Si no podés accionar sobre la alerta en menos de 5 minutos, no la alertes. Mandala a un dashboard.

    ---

    ### 16.8 Technical Debt Management

    #### Cuadrante de Deuda Técnica

    | Impacto | Frecuencia | Acción |
    |:--------|:-----------|:-------|
    | **Alto + Tocar seguido** | Ahora. Te está frenando. | **Pagá YA.** |
    | **Alto + Tocar rara vez** | Cuando toques esa zona. | **Documentá y postergá.** |
    | **Bajo + Tocar seguido** | Podés pagarla si tenés tiempo. | **Prioridad media.** |
    | **Bajo + Tocar rara vez** | Nunca. No vale la pena. | **Ignorá.** |

    #### Cómo cuantificar deuda técnica

    ```text
    Deuda = (horas para refactorizar) × (frecuencia de impacto) × (costo por hora)

    Ejemplo:
    - Refactorizar el scraper legacy: 40 horas
    - Se toca 3 veces por semana
    - Cada vez tarda 2 horas extra por la deuda
    - Costo semanal: 3 × 2 = 6 horas × $50/hora = $300/semana
    - Costo mensual: $1,200
    - ROI del refactor: 40 horas × $50 = $2,000 de inversión vs $1,200/mes ahorrado
    - Payback: 1.6 meses → VALE LA PENA
    ```

    **Regla de Scout:** Dejá el campamento más limpio de lo que lo encontraste. Cuando tocás UN archivo, dejalo un poquito mejor. No hace falta refactorizar todo el sistema.

    ---

    ### 16.9 Take-Home Test Strategy

    #### Cómo encarar una prueba técnica de 48-72 horas

    | Fase | Tiempo | Qué hacés |
    |:-----|:------:|:----------|
    | **Entender** | 30 min | Leé el problema completo. Identificá requisitos funcionales y no funcionales. Hacé preguntas por escrito. |
    | **Diseñar** | 1h | Arquitectura en papel. Qué módulos, qué interfaces, qué datos. Sin codear. |
    | **Implementar core** | 4-6h | El 80% del valor. Sin tests todavía. Código funcional. |
    | **Tests** | 2-3h | Tests unitarios + al menos 1 integración. Coverage mínimo 70%. |
    | **Documentación** | 1h | README con cómo correr, decisiones de diseño, trade-offs. |
    | **Refinar** | 1h | Type hints, linting, cleanup. Commits con mensajes claros. |

    **Lo que los evaluadores miran (en orden de importancia):**
    1. ¿El código FUNCIONA?
    2. ¿Los tests cubren casos normales Y borde?
    3. ¿El código es LEGIBLE? (nombres, estructura, comentarios donde importa)
    4. ¿Tomaste DECISIONES conscientes? (documentás por qué elegiste X y no Y)
    5. ¿Hay EDGE CASES manejados? (inputs vacíos, errores, límites)

    **Errores comunes:**
    - Over-engineering: meter patrones de diseño donde no hacen falta
    - No tests: el código sin tests parece amateur
    - README inexistente: cómo lo corre el evaluador?
    - Commits tipo "fixed stuff": usá mensajes convencionales
    - No manejar errores: el happy path no basta

    ---

    ### 16.10 Negotiation — Salario, Equidad, Beneficios

    #### Reglas de oro

    1. **Nunca des el primer número.** "¿Cuál es el rango para este rol?"
    2. **Tené BATNA** (Best Alternative). Si no te gusta la oferta, ¿tenés otra? ¿Podés quedarte donde estás?
    3. **Negociá el paquete completo.** Base + bonus + equity + beneficios + remote + flexibilidad.
    4. **Usá data.** levels.fyi, Glassdoor, Blind, comparaciones del mercado.
    5. **No mientas.** "Tengo otra oferta" si no es cierto te quema.

    #### Script de negociación

    > "Gracias por la oferta. Estoy muy entusiasmado con el rol y el equipo.
    > Basado en mi experiencia y el mercado actual, estaba esperando un rango de **[X a X+20K]**.
    > ¿Hay flexibilidad en el base? Alternativamente, ¿podemos ajustar el bono o el equity para cerrar la brecha?"

    **[Silencio. Dejá que hable primero.]**

    #### Cuándo aceptar, cuándo rechazar

    | Señal | Hacé |
    |:------|:-----|
    | Ofrecen el rango bajo del mercado pero buen equity | Negociá equity o aceptá si te interesa el proyecto |
    | Ofrecen buen sueldo pero sin remote | Negociá híbrido o remoto parcial |
    | Ofrecen por debajo de tu mínimo | Rechazá amablemente. "Agradezco la oferta pero no se ajusta a mis expectativas." |
    | Competing offers | Usalas como leverage. "Tengo otra oferta por X. ¿Podemos igualar?" |

    ---

    ### 16.11 Agile/Scrum — Lo que todo Senior necesita saber

    #### Ceremonias básicas

    | Ceremonia | Duración | Propósito | Tu rol como Senior |
    |:----------|:---------|:----------|:-------------------|
    | **Daily** | 15 min | Sincronizar el equipo | Decir qué hiciste, qué vas a hacer, blockers. No resolver problemas en la daily. |
    | **Planning** | 1-2h | Planificar el sprint | Estimar story points, identificar dependencias, levantar riesgos. |
    | **Retro** | 1h | Mejorar el proceso | Dar feedback constructivo, sugerir mejoras, no quejarse. |
    | **Demo/Review** | 1h | Mostrar lo hecho | Demo del feature. Explicar valor al negocio. |

    #### Story Points (estimación relativa)

    | Puntos | Tamaño | Ejemplo |
    |:------:|:-------|:--------|
    | 1 | 1-2 horas, trivial | Cambiar un texto, agregar un log |
    | 2 | 2-4 horas, simple | Agregar un campo a un modelo |
    | 3 | 4-8 horas, medio | Nuevo endpoint con validación |
    | 5 | 1-2 días, complejo | Feature con múltiples componentes |
    | 8 | 2-3 días, muy complejo | Feature con integración externa |
    | 13 | 1 semana, épico | Dividilo en stories más chicas |

    **Regla de Senior:** Si una story es > 8 puntos, dividila. Las stories grandes tienen más riesgo de no terminarse en el sprint.

    ---

    ### 16.12 Release Management

    #### Semantic Versioning (SemVer)

    `MAJOR.MINOR.PATCH` (ej: `2.4.1`)

    | Componente | Cuándo incrementarlo | Ejemplo |
    |:-----------|:---------------------|:--------|
    | **MAJOR** | Cambios incompatibles (breaking changes) | `1.9 → 2.0` |
    | **MINOR** | Nuevas features compatibles | `2.0 → 2.1` |
    | **PATCH** | Bug fixes compatibles | `2.1.0 → 2.1.1` |

    #### Changelog conventions

    ```markdown
    ## 2.4.1 (2026-07-08)
    ### Fixed
    - Rate limiter no respetaba ventana cuando el reloj cambiaba (#42)

    ## 2.4.0 (2026-07-01)
    ### Added
    - Soporte para Polars como backend alternativo de DataFrame

    ### Changed
    - Migrado de requests a httpx (mejor async support)

    ### Fixed
    - Memory leak en cache TTL (#38)
    ```

    #### Rollback strategies

    | Estrategia | Cuándo usarla | Cómo |
    |:-----------|:-------------|:-----|
    | **Git revert** | Bug en código, sin migración de DB | `git revert <commit>`, deploy |
    | **Database rollback** | Migration problemática | Revertir migration (`alembic downgrade`), luego git revert |
    | **Feature flag OFF** | Bug en feature nueva | Toggle flag, sin deploy |
    | **Blue-Green swap** | Problemas de performance | Swap de tráfico al ambiente blue |

    ---

    ### 16.13 Data Structures en la Práctica (no LeetCode)

    | Estructura | Caso de uso real | Implementación en Python |
    |:-----------|:-----------------|:------------------------|
    | **Bloom Filter** | "¿Esta URL ya fue scrapeada?" sin guardar todas | `bloom_filter` package. Falso positivo posible, falso negativo imposible. |
    | **LRU Cache** | Cache de resultados de API | `functools.lru_cache` o `collections.OrderedDict` |
    | **Consistent Hashing** | Distribuir URLs entre N workers | Anillo hash. Cada worker tiene un rango. |
    | **Skip List** | Búsqueda en sorted data sin balancear un árbol | `sortedcontainers.SortedList` |
    | **Priority Queue** | Cola de trabajo por prioridad (urgentes primero) | `heapq` module |
    | **Trie** | Autocomplete de búsqueda | Implementación manual o `pygtrie` |

    ---

    ### 16.14 First Principles Thinking

    Cuando enfrentás un problema complejo, no busqués la solución existente. Desarmalo hasta sus componentes básicos.

    #### Framework

    ```text
    1. Identificá el problema: "¿Qué queremos lograr realmente?"
    2. Desarmalo: "¿Cuáles son los componentes fundamentales?"
    3. Cuestioná assumptions: "¿Por qué asumimos que esto es así?"
    4. Reconstruí: "¿Cuál es la solución más simple desde cero?"
    5. Validá: "¿Esta solución resuelve el problema original?"
    ```

    #### Ejemplo: "Necesitamos un scraper más rápido"

    **Assumption:** Necesitamos optimizar el código del scraper.

    **First principles:** ¿Qué limita la velocidad?
    - ¿Es I/O-bound? (esperando respuestas HTTP) → usar async
    - ¿Es CPU-bound? (parseando HTML pesado) → usar multiprocessing
    - ¿Es rate-limited? (el servidor te bloquea) → usar proxies
    - ¿Es bottleneck de DB? (inserts lentos) → batch inserts, connection pool

    **Conclusión:** Antes de optimizar código, medí dónde está el bottleneck. La optimización prematura es el origen de todo mal (Knuth).

    ---

    ### 16.15 Trade-off Decision Framework

    Cada decisión técnica es un trade-off. El Senior los documenta.

    #### El framework de 6 preguntas

    1. **¿Cuál es el problema que estamos resolviendo?** (sin esto, no hay decisión)
    2. **¿Cuáles son las opciones?** (mínimo 2, máximo 4)
    3. **¿Qué criterios uso para evaluar?** (performance, mantenibilidad, costo, tiempo)
    4. **¿Qué opción gana en cada criterio?**
    5. **¿Hay trade-offs claros?** (documentá lo que ganás y lo que sacrificás)
    6. **¿Cuándo revisitamos esta decisión?** (qué condiciones nos harían cambiar)

    #### Ejemplo: Redis vs Memcached para cache

    | Criterio | Redis | Memcached |
    |:---------|:------|:----------|
    | Performance | Bueno (single-threaded) | Excelente (multi-threaded) |
    | Features | Rich (lists, sets, pub/sub, persistence) | Simple (solo key-value) |
    | Operación | Más complejo (config, backup) | Simple |
    | Comunidad | Enorme | Declinando |
    | **Veredicto** | ✅ Elegido para features de cache avanzado | Solo si necesitás raw performance puro |

    **Trade-off documentado:** Ganamos features (pub/sub, persistence) pero perdemos un poco de performance en raw throughput. Aceptable porque el bottleneck del sistema es la API externa, no el cache.

    ---

    ## Resumen: El cambio que necesitás

```text
De esto:                              A esto:
┌──────────────────────────┐         ┌──────────────────────────────────┐
│ "Sé Python, K8s, Argo"    │         │ "Diseño sistemas distribuidos,   │
│ "Estudié 12 semanas"      │   →    │  lidero decisiones técnicas,     │
│ "No pasé la entrevista"   │         │  mentoreo devs, comunico con     │
│                          │         │  stakeholders, y sí, también     │
│                          │         │  codeo en Python + K8s + Argo"   │
└──────────────────────────┘         └──────────────────────────────────┘
```

El stack técnico es **condición necesaria pero no suficiente**. Este plan te da **TODO** lo que necesitás para no tener gaps en ninguna entrevista Senior.

---

*Este documento es el plan principal. El README.md contiene el mapa de material del repo y prioridades del stack.*

*Creado: 2026-07-08. Es un documento vivo — actualizalo a medida que avances.*

---

## 📦 Contenido añadido recientemente

### Julio 2026 — Metodologías, Frameworks, Sistemas Distribuidos y EDA

**Nuevos archivos de teoría (10):**

- `19-tradeoff-analysis.md` — Trade-off Analysis & Decision-Making Frameworks
- `20-debugging-methodology.md` — Debugging Methodology (método científico, árbol de decisión)
- `21-refactoring-strategies.md` — Refactoring (Strangler Fig, Expand-Contract, Feature Flags)
- `22-incident-response-playbook.md` — Incident Response (ciclo, playbooks, post-mortem)
- `23-api-design-philosophy.md` — API Design (REST vs GraphQL vs gRPC, versionado)
- `24-cost-aware-architecture.md` — Cost-Aware Architecture (estimación cloud, FinOps)
- `25-technical-debt-management.md` — Technical Debt (tipos, priorización, comunicación)
- `26-data-modeling.md` — Data Modeling (normalización, SCD2, particionado)
- `27-event-driven-architecture.md` — Event-Driven Architecture (Kafka profundo, event sourcing, CQRS, exactly-once)
- `28-distributed-systems-deep.md` — Distributed Systems Deep (Saga, 2PC, idempotencia, Raft, failure modes)

**Teoría expandida:**

- `02-sql-server.md` — Nuevo §21: Performance Debugging con wait stats, deadlocks, lock contention
- `03-docker-k8s-argo.md` — Nuevo §20: Debugging de Containers y K8s en producción

**Nuevas evaluaciones de juicio (8):**

- `20-code-review-eval.md` — Encontrar bugs/seguridad/performance en un PR realista
- `21-debugging-eval.md` — 3 escenarios de debugging con resolución paso a paso
- `22-tradeoff-eval.md` — Decisiones técnicas con opciones, criterios y trade-offs
- `23-incident-response-eval.md` — Simulación de incidente con fases progresivas
- `24-system-design-eval.md` — Diseñar scraper distribuido con evaluación por grilla de criterios
- `25-architecture-eval.md` — Decisión arquitectónica: monolith vs modular vs microservices + legacy
- `26-performance-eval.md` — 3 escenarios de performance debugging (Python + DB + K8s)
- `27-security-eval.md` — Vulnerabilidades en diseño/arquitectura/operaciones
- `28-testing-eval.md` — Diseñar estrategia de testing completa para scraper real

**Nuevos ejercicios de análisis (6):**

- `26-code-review-pr.md` — Review de PR con 20+ issues para encontrar
- `27-adr-writing.md` — Escribir un Architecture Decision Record completo
- `28-debugging-mystery.md` — Caso forense de debugging con pistas progresivas
- `29-cost-estimation.md` — Estimar costo cloud de un scraper distribuido
- `30-refactoring-legacy.md` — Planificar refactoring de código legacy real
- `31-event-driven-pipeline.md` — Diseñar pipeline event-driven con Kafka + Saga + DLQ

**Nuevo simulacro completo:**

El simulacro completo de entrevista (4 rondas con rúbrica) está disponible en el repo privado del autor.
