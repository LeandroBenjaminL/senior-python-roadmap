# ⚖️ Trade-off Analysis & Decision-Making Frameworks

> La habilidad #1 que separa un Senior de un Mid no es "saber más tecnología". Es **saber elegir** cuando no hay respuesta correcta. Esta teoría te da los frameworks para tomar decisiones técnicas, comunicarlas, y defenderlas en una entrevista.
>
> **Peso en entrevista:** 🔴🔴 Transversal. Toda pregunta técnica es, en el fondo, una pregunta de trade-offs. "¿Por qué SQL Server y no Postgres?" es un trade-off. "¿Por qué este diseño?" es un trade-off.

---

## 📖 Tabla de contenidos

| # | Sección | Qué te llevás |
| --- | --------- | --------------- |
| 1 | ¿Qué es un trade-off? | La definición que un Senior maneja |
| 2 | El framework de 6 preguntas | Cómo analizar cualquier decisión |
| 3 | Cost-Benefit Analysis | Cuantificar lo que ganás y perdés |
| 4 | First Principles Thinking | Cuándo ignorar la sabiduría convencional |
| 5 | Opportunity Cost | El costo invisible de cada decisión |
| 6 | Segundo Orden | Pensar en consecuencias de consecuencias |
| 7 | Inversión | El marco que usa Charlie Munger |
| 8 | Decision Matrix | Comparar opciones con criterios objetivos |
| 9 | Risk-First Decision-Making | Cuando el riesgo es el factor principal |
| 10 | Cuándo NO decidir | Postergación deliberada y default options |
| 11 | Cómo documentar trade-offs | ADR examples |
| 12 | En la entrevista | Cómo hablar de trade-offs como Senior |

---

## 1. 🧩 ¿Qué es un trade-off?

📖 **In English:** A trade-off is a situation where choosing one thing means giving up another. Senior engineers don't avoid trade-offs — they identify, analyze, and communicate them clearly.

### 1.1 La definición que un Senior maneja

**Trade-off:** cuando optimizás para una variable, necesariamente des-optimizás para otra.

En ingeniería, los trade-offs fundamentales son:

```
                       No existe "mejor". 
                       Existe "mejor para ESTE contexto".
```

Los pares de trade-offs clásicos:

| Optimizás esto | A costa de esto |
| ---------------- | ----------------- |
| Velocidad de desarrollo | Mantenibilidad a largo plazo |
| Performance | Legibilidad / simplicidad |
| Consistencia | Disponibilidad (CAP) |
| Escalabilidad | Costo operativo |
| Feature count | Quality / estabilidad |
| Baja latencia | Consistencia |
| Aislamiento (microservicios) | Complejidad operativa |
| Tiempo de desarrollo inicial | Deuda técnica futura |

### 1.2 Lo que un Senior entiende y un Mid no

```text
Mid: "Usamos PostgreSQL porque es mejor."
Senior: "Usamos PostgreSQL porque necesitamos consistencia fuerte,
        el equipo ya lo conoce (menor costo de onboarding),
        y el volumen de datos no justifica una solución NoSQL.
        Sacrificamos: escalabilidad horizontal automática.
        Si llegamos a 10M de filas, evaluamos sharding o migración a CockroachDB."
```

El Mid da una **respuesta**. El Senior da un **análisis**.

### 1.3 El error más común

Pensar que un trade-off es una debilidad. No lo es. **Mencionar trade-offs explícitamente es una señal de Seniority.** Cuando decís "elegí X porque necesito Y, y sacrifico Z porque en este contexto Z no es crítico", mostrás que entendés el problema de verdad.

---

## 2. 🏛️ El framework de 6 preguntas

📖 **In English:** Before any technical decision, ask 6 questions: problem, options, criteria, winner, trade-offs, revisit conditions.

Este es el framework base. Usalo para **cualquier** decisión técnica, desde qué columna indexar hasta qué arquitectura elegir.

### Las 6 preguntas

```
┌─────────────────────────────────────────────────────────┐
│ 1. ¿Cuál es el problema que estamos resolviendo?        │
│    (sin esto, no hay decisión posible)                  │
├─────────────────────────────────────────────────────────┤
│ 2. ¿Cuáles son las opciones?                            │
│    (mínimo 2, máximo 4 — más opciones = parálisis)     │
├─────────────────────────────────────────────────────────┤
│ 3. ¿Qué criterios uso para evaluar?                     │
│    (performance, mantenibilidad, costo, tiempo, riesgo) │
├─────────────────────────────────────────────────────────┤
│ 4. ¿Qué opción gana en cada criterio?                   │
│    (no importa cuál gane más — importa el análisis)    │
├─────────────────────────────────────────────────────────┤
│ 5. ¿Qué trade-offs son claros?                          │
│    (documentá lo que ganás Y lo que sacrificás)         │
├─────────────────────────────────────────────────────────┤
│ 6. ¿Cuándo revisitamos esta decisión?                   │
│    (qué condiciones harían que la decisión cambie)      │
└─────────────────────────────────────────────────────────┘
```

### 2.1 Ejemplo completo

**Contexto:** Tenés que elegir entre Redis y Memcached para cachear resultados de scraping.

**P1 — Problema:** Cachear resultados de scraping para evitar requests duplicados. ~500 req/s, picos de 2000 req/s. Datos de tamaño mediano (10-50 KB por entrada). TTL de 5-30 minutos.

**P2 — Opciones:**

1. Redis (opción actual)
2. Memcached
3. Cache en aplicación (diccionario en memoria — descartado porque el scraper corre en múltiples workers)

**P3 — Criterios:**

- Performance (throughput, latencia)
- Features necesarias (TTL por key, invalidation por patrón, persistencia opcional)
- Costo operativo (setup, mantenimiento, expertise del equipo)
- Comunidad / ecosistema

**P4 — Evaluación:**

| Criterio | Redis | Memcached | Peso |
| :--------- | :------ | :----------- | :----: |
| Performance (reads) | ~100k ops/s (single-threaded) | ~200k ops/s (multi-threaded) | 🟡 Medio |
| Features | Rich (lists, sets, pub/sub, persistencia) | Simple (key-value, TTL, nada más) | 🔴 Alto |
| Costo operativo | Medio (config, backup, memory policies) | Bajo (mínima config) | 🟡 Medio |
| Comunidad | Enorme, cualquier problema resuelto | Declinando, pocos mantenedores | 🟢 Bajo |
| Persistencia opcional | RDB / AOF | No soportada | 🔴 Alto |

**P5 — Trade-offs documentados:**

- **Ganamos:** features (persistencia, tipos de datos, pub/sub) sobre Memcached
- **Sacrificamos:** ~50% raw throughput en lectura (100k vs 200k, pero el bottleneck del sistema es la API externa a ~50 req/s, no el cache)
- **Mitigación:** el bottleneck real es la fuente externa (~50 req/s). Redis maneja eso con los ojos cerrados. La diferencia de throughput es irrelevante.

**P6 — Cuándo revisitamos:**

- Si el throughput de scraping supera 100k req/s (unlikely dado el contexto)
- Si el costo de infraestructura Redis se vuelve problemático
- Si aparece un requerimiento que Memcached no pueda satisfacer de todas formas

> **Resultado:** Redis. La decisión es correcta, pero lo que muestra Seniority es **el análisis**, no la elección.

### 2.2 Versión exprés para entrevistas

En una entrevista no tenés tiempo para las 6 preguntas formales. Usá esta versión:

```text
"Para este problema, consideré [opción A] y [opción B].
[Opción A] es mejor en [criterio 1] porque [razón].
[Opción B] es mejor en [criterio 2] porque [razón].
Elegí [A] porque [criterio 1] es más importante que [criterio 2] en este contexto.
El trade-off es que sacrifico [ventaja de B], pero [mitigación]."
```

Esos 30 segundos de estructura diferencian a un candidato Senior de uno Mid.

---

## 3. 📊 Cost-Benefit Analysis (Análisis Costo-Beneficio)

📖 **In English:** Cost-benefit analysis quantifies the value of each option. Not everything needs to be in dollars — use cost in time, complexity, risk, and opportunity.

### 3.1 Tipos de costo en ingeniería

| Tipo de costo | Ejemplos | Fácil de medir |
| :-------------- | :--------- | :--------------: |
| 💰 **Costo financiero** | Servidores, licencias, servicios SaaS | ✅ Fácil |
| ⏱️ **Tiempo de desarrollo** | Horas-hombre, time-to-market | ✅ Fácil |
| 🧠 **Complejidad cognitiva** | Curva de aprendizaje, onboarding | ❌ Difícil |
| 🔧 **Costo operativo** | Mantenimiento, debugging, pager duty | 🟡 Medio |
| 🎯 **Costo de oportunidad** | Lo que NO podés hacer por hacer esto | ❌ Muy difícil |
| ⚠️ **Costo de riesgo** | Probabilidad de fallo × impacto | 🟡 Medio |

### 3.2 Cómo hacer un CBA rápido

**Paso 1:** Listá los costos y beneficios de cada opción.
**Paso 2:** Asigná un peso (1-10) a cada uno.
**Paso 3:** Sumá.

```
Opción A: Microservicios
  Beneficios:
    + Escalabilidad independiente (9)
    + Aislamiento de fallos (8)
    + Equipos pueden deployar independiente (7)
    + Tecnología heterogénea (3)
  Costos:
    - Complejidad operativa (9)
    - Debugging distribuido (8)
    - Overhead de red/comunicación (7)
    - Consistencia eventual (6)
  Score: (9+8+7+3) - (9+8+7+6) = 27 - 30 = -3 → DESFAVORABLE

Opción B: Monolito modular
  Beneficios:
    + Simplicidad operativa (9)
    + Debugging directo (8)
    + Transacciones ACID (8)
    + Performance (sin overhead de red) (7)
  Costos:
    - Escalabilidad vertical (8)
    - Acoplamiento (6)
    - Deploy afecta todo (5)
  Score: (9+8+8+7) - (8+6+5) = 32 - 19 = +13 → FAVORABLE
```

> ⚠️ **Advertencia:** Esta matemática es ilustrativa. Los números son subjetivos. El valor real está en **explicitar los criterios**, no en el resultado numérico.

### 3.3 En entrevista

No digas "hice un CBA". Decí:

> "Evalué ambas opciones contra estos criterios: performance, costo operativo, y tiempo de desarrollo. La opción A ganaba en performance pero tenía el doble de costo operativo. Como el equipo es chico y el sistema no es crítico en latencia, prioricé costo operativo sobre performance. El trade-off es que si escalamos 10x, vamos a necesitar migrar."

---

## 4. 🧠 First Principles Thinking

📖 **In English:** First principles thinking means breaking down a problem into its fundamental truths and building up from there, rather than reasoning by analogy.

### 4.1 Qué es

En vez de decir "todas las empresas usan Kubernetes, usemos Kubernetes", preguntate:

> **"¿Cuál es el problema que Kubernetes resuelve?"**
>
> - Orquestación de containers
> - Auto-scaling
> - Service discovery
> - Rollouts / rollbacks
> - ...

**Pregunta de Senior:** "¿Tenemos esos problemas?" Si tenés 3 microservicios y 2 developers, la respuesta es NO. Kubernetes te agrega complejidad sin resolver ningún problema que tengas.

### 4.2 Cómo aplicar first principles

```
Problema: "Necesitamos una cola de mensajes"

Por analogía: "Usemos Kafka, es lo que usa todo el mundo"
                          ↓
Por first principles:
  1. Necesito que un worker produzca mensajes
  2. Necesito que otro worker los consuma
  3. Si el consumidor falla, no quiero perder mensajes
  4. El throughput es ~100 msg/s
  5. El orden importa parcialmente (por fuente)
  6. No necesito replay histórico después de 24 horas

  → Para 100 msg/s con entrega garantizada, un Redis List + BRPOP
    es más simple, más barato, y más fácil de operar que Kafka.
  → Kafka solo si el throughput supera 10k msg/s o necesito
    retención larga o múltiples consumidores independientes.
```

### 4.3 Framework de 3 pasos

1. **Identificá la verdad fundamental.** No asumas nada. "Kubernetes" no es una verdad fundamental. "Necesito que si un container crashea, otro lo reemplace" sí.
2. **Desarmá el problema en partes.** Separalo en componentes mínimos que no pueden reducirse más.
3. **Construí desde cero.** Con los componentes identificados, armá la solución mínima que resuelve el problema real.

### 4.4 Pregunta de entrevista

> **"¿Por qué elegiste SQL Server y no PostgreSQL?"**

Respuesta Mid: "Porque en el lab usamos SQL Server."

Respuesta Senior:
> "La verdad fundamental es: necesitamos un RDBMS con ACID, window functions, buen manejo de concurrencia, y que el equipo ya sepa usar. Evalué ambas opciones desde primeros principios:
>
> **SQL Server:** licencia paga, mejor en Always On Availability Groups, SCD2 con MERGE + OUTPUT es muy natural, el equipo ya tiene experiencia.
>
> **PostgreSQL:** open source, mejor extensibilidad (PostGIS, TimescaleDB), mejor en Linux, comunidad más activa en Python.
>
> Elegí SQL Server porque el factor decisivo fue la experiencia del equipo y que ya tenemos licencias. Si empezara de cero hoy, evaluaría PostgreSQL seriamente."

---

## 5. 💰 Opportunity Cost (Costo de Oportunidad)

📖 **In English:** Every choice means not choosing something else. Senior engineers are explicit about what they're NOT doing.

### 5.1 El concepto

> **"El costo de una decisión no es solo lo que pagás, sino lo que NO podés hacer porque elegiste esto."**

En ingeniería, el costo de oportunidad más grande suele ser **tiempo de desarrollo**. Cada hora que gastás en feature X, es una hora que NO gastás en feature Y, refactor, testing, o documentación.

### 5.2 Cómo explicitarlo

| Decisión | Costo explícito | Costo de oportunidad |
| :--------- | :---------------- | :--------------------- |
| Refactorizar el scraper | 2 semanas de desarrollo | No entregar 2 features medianos |
| Migrar a microservicios | 3 meses de ingeniería | No hacer nada más durante 3 meses |
| Escribir tests antes del código | +30% tiempo de desarrollo | Menos features en el corto plazo |
| Usar una lib nueva (ej: Playwright) | Curva de aprendizaje, bugs iniciales | No estabilizar la lib actual |

### 5.3 En entrevista

Cuando te pregunten "¿Cómo priorizás?", la respuesta Senior incluye opportunity cost:

> "Para priorizar, evalué el impacto de cada tarea versus su costo de oportunidad. La tarea A tenía alto impacto pero bloqueaba a 3 personas. La tarea B tenía impacto medio pero la podía hacer yo solo en 2 días. Elegí la B primero porque el costo de oportunidad de tener 3 personas bloqueadas era mayor que el beneficio marginal de A."

---

## 6. 🔄 Segundo Orden de Pensamiento (Second-Order Thinking)

📖 **In English:** First-order thinking asks "what happens next?" Second-order thinking asks "and then what?"

### 6.1 El concepto

| Orden | Pregunta |
| :------ | :--------- |
| 1er orden | "¿Qué pasa si hago esto?" |
| 2do orden | "¿Y después qué pasa como consecuencia de eso?" |
| 3er orden | "¿Y después?" |

### 6.2 Ejemplo en scraping

```text
Decisión: Agregar más workers al scraper para procesar más fuentes.

1er orden: Procesamos más fuentes. ✅ Bueno.

2do orden: Más workers → más carga en SQL Server → la DB se lentifica
           → timeout en inserts → errores → datos perdidos. ❌ Malo.

3er orden: Para solucionar la DB lenta, agregamos un pool de conexiones
           y batch inserts. Pero los batch inserts complican el error handling
           (si falla un batch de 50 inserts, ¿reintentás todo?).
```

El Senior anticipa el segundo orden ANTES de tomar la decisión. Por eso, cuando dice "agreguemos más workers", ya está diciendo "y también necesitamos ajustar el pool de conexiones de la DB."

### 6.3 Cómo practicarlo

Para cualquier decisión, hace el ejercicio:

1. **Decisión:** [X]
2. **Efecto inmediato:** [lo obvio, lo que todos ven]
3. **Efecto secundario:** [lo que pasa después]
4. **Efecto terciario:** [lo que pasa después de eso]
5. **Riesgo de cascada:** ¿puede esto desencadenar algo peor?

---

## 7. 🔄 Inversión (Inversion Thinking)

📖 **In English:** Instead of asking "how do I achieve X?", ask "what would guarantee failure?" Then avoid those things.

### 7.1 El concepto

La mayoría de la gente piensa en **cómo lograr el éxito**. El pensamiento inverso pregunta **cómo garantizar el fracaso** — y después evita eso.

> "Es increíble cómo la gente que evita la estupidez es más exitosa que la gente que busca la sabiduría." — Charlie Munger

### 7.2 Aplicación en ingeniería

| Pregunta normal | Pregunta inversa |
| :---------------- | :----------------- |
| "¿Cómo hago este scraper robusto?" | "¿Qué haría que este scraper sea frágil?" (no manejar errores, no loguear, no tener timeouts) |
| "¿Cómo diseño una API escalable?" | "¿Qué haría que esta API sea imposible de escalar?" (acoplar todo, meter lógica en el endpoint, no cachear) |
| "¿Cómo escribo tests útiles?" | "¿Qué haría que mis tests sean inútiles?" (testear solo el caso feliz, no testear errores, tests frágiles) |

### 7.3 Framework de 3 pasos

1. **Definí el objetivo.** "Tener un scraper que funcione 99.9% del tiempo."
2. **Preguntate: ¿Qué haría que esto FALLE?**
   - Timeouts no manejados
   - HTML que cambia sin aviso
   - Rate limiting sin backoff
   - Sin logging para debuggear
   - Sin alertas
3. **Evitá cada una de esas cosas.** Y tenés un scraper robusto.

### 7.4 En entrevista

Cuando te pregunten "¿cómo diseñarías un scraper robusto?", podés abrir con:

> "Primero, pensemos en todas las formas en que un scraper puede fallar: la fuente cambia el HTML, rate limiting, timeout, la DB está caída, el worker se queda sin memoria. Después, para cada modo de fallo, diseñamos la protección."

Eso es inversión en acción, y suena inmediatamente a Senior.

---

## 8. 📋 Decision Matrix (Matriz de Decisión)

📖 **In English:** A decision matrix evaluates options against weighted criteria. Use it when choices seem equally good and you need an objective comparison.

### 8.1 Cuándo usarla

Usá la matriz cuando:

- Tenés 3+ opciones viables
- Los criterios no son obvios
- Necesitás justificar la decisión ante otros
- Querés evitar sesgo de confirmación (elegir la opción que ya querías)

### 8.2 Cómo construirla

**Paso 1:** Definí criterios con **pesos** (suma = 100%)

| Criterio | Peso |
| :--------- | :----: |
| Performance requerida | 30% |
| Tiempo de implementación | 25% |
| Mantenibilidad a largo plazo | 20% |
| Costo operativo | 15% |
| Riesgo técnico | 10% |

**Paso 2:** Puntá cada opción (1-5)

**Paso 3:** Calculá peso × puntaje

| Criterio | Peso | Opción A | Opción B | Opción C |
| :--------- | :---: | :--------: | :--------: | :--------: |
| Performance | 30% | 5 (1.5) | 3 (0.9) | 4 (1.2) |
| Tiempo impl. | 25% | 2 (0.5) | 4 (1.0) | 3 (0.75) |
| Mantenibilidad | 20% | 4 (0.8) | 3 (0.6) | 5 (1.0) |
| Costo operativo | 15% | 3 (0.45) | 5 (0.75) | 2 (0.3) |
| Riesgo | 10% | 4 (0.4) | 3 (0.3) | 5 (0.5) |
| **Total** | **100%** | **3.65** | **3.55** | **3.75** |

**Resultado:** Opción C gana por margen mínimo. Pero **lo importante** no es quién gana, sino que la diferencia entre opciones es chica — lo que significa que cualquiera es aceptable, y podés elegir por otros factores (experiencia del equipo, preferencia personal, etc.).

### 8.3 En entrevista

Usá la matriz como estructura mental, no como tabla que mostrás. En la entrevista decís:

> "Evalué las opciones contra 5 criterios, pesando performance y tiempo de implementación como los más importantes. La opción C ganaba en mantenibilidad, que era mi segundo criterio más pesado. Aunque la opción A era mejor en performance, el equipo podía mantener C más fácilmente, lo que reduce el riesgo a largo plazo."

---

## 9. ⚠️ Risk-First Decision-Making

📖 **In English:** When the downside of a bad decision is catastrophic, optimize for minimizing risk first, not for maximizing reward.

### 9.1 Cuándo aplicar

Algunas decisiones tienen **asimetría de riesgo**: el beneficio de acertar es chico, pero el costo de equivocarse es enorme.

| Decisión | Si acierto | Si me equivoco | Enfoque |
| :--------- | :----------- | :--------------- | :-------- |
| Usar DB sin backups | Ahorro tiempo ahora | Pierdo todos los datos | **Risk-first** |
| Usar lib sin mantenimiento | Ahorro learning curve | Security vuln sin fix | **Risk-first** |
| Usar patrón nuevo (CQRS) | Más escalabilidad | Complejidad enorme | **Risk-first** |
| Usar async en vez de sync | Mejor performance | Race conditions difíciles | Ambos |

### 9.2 Framework

1. **Identificá el peor escenario.** Si esta decisión sale mal, ¿qué tan malo es?
2. **Evaluá la probabilidad.** ¿Qué chances hay de que salga mal?
3. **Calculá el riesgo:** Probabilidad × Impacto.
4. **Decidí:** Si el riesgo es alto, elegí la opción más segura (aunque sea menos óptima).

### 9.3 Ejemplo

```text
Decisión: Migrar el scraper a una arquitectura event-driven con Kafka.

Si acierto: El sistema escala mejor, está desacoplado, más fácil de mantener.
Si me equivoco: 3 meses perdidos, complejidad operativa que no manejamos,
                bugs difíciles de reproducir, el equipo frustrado.

Riesgo: Probabilidad media (50%) × Impacto alto (8/10) = 4.0/10

Decisión: No migrar ahora. En vez de eso, mejoramos el monolito:
          - Pool de conexiones
          - Batch inserts
          - Mejor logging
          Eso nos da 70% del beneficio con 10% del riesgo.
```

### 9.4 En entrevista

Cuando te pregunten "¿qué harías para mejorar este sistema?", no digas solo lo que agregarías. Decí:

> "Lo primero que haría es reducir el riesgo: agregar alertas, health checks, y mejorar el logging. Después, atacar performance con cambios de bajo riesgo como índices y batch inserts. Las optimizaciones más riesgosas (cambiar arquitectura) las dejaría para cuando las de bajo riesgo se agoten."

---

## 10. ⏸️ Cuándo NO decidir

📖 **In English:** Not making a decision IS a decision. Senior engineers know when to postpone, when to default, and when to act.

### 10.1 Postergación deliberada

A veces, la mejor decisión es **no decidir todavía**. Esto no es indecisión — es estrategia.

| Situación | Postergá si... | Decidí ya si... |
| :---------- | :--------------- | :----------------- |
| Nueva tecnología | El problema actual no la requiere | La tech actual es insostenible |
| Refactor mayor | El sistema funciona | Está afectando productividad |
| Cambio de arquitectura | El equipo no entiende el problema | El equipo ya siente el dolor |
| Agregar feature | Nadie lo pidió explícitamente | Un stakeholder importante lo pide |

### 10.2 Default options

Cuando no hay razón fuerte para cambiar, la opción por defecto suele ser la correcta. Esto no es conservadurismo — es reconocer que **todo cambio tiene riesgo y costo**.

```text
"Por defecto, nos quedamos con lo que funciona.
Solo cambiamos si el beneficio esperado supera claramente el riesgo y costo del cambio."
```

### 10.3 En entrevista

> **"¿Por qué no usaste Kafka para la cola del scraper?"**

> "Lo consideré, pero evalué que el riesgo y costo operativo de Kafka no se justificaban para el throughput actual (< 100 msg/s). Elegí la opción por defecto (Redis List + BRPOP) que era más simple. La decisión de migrar a Kafka la postergué hasta que tengamos evidencia de que el bottleneck es la cola."

---

## 11. 📝 Cómo documentar trade-offs (ADRs)

📖 **In English:** Architecture Decision Records (ADRs) are the formal way to document trade-offs. Every significant decision should have an ADR.

### 11.1 Template mínimo

```markdown
# ADR-XXX: [Título de la decisión]

## Contexto
[Describí el problema, el contexto, y por qué necesitamos una decisión]

## Opciones consideradas
1. [Opción A] — [breve descripción]
2. [Opción B] — [breve descripción]

## Decisión
Elegimos [Opción A] porque [razón principal].

## Trade-offs
- **Ganamos:** [beneficio 1], [beneficio 2]
- **Sacrificamos:** [costo 1], [costo 2]
- **Mitigación:** [cómo compensamos lo sacrificado]

## Cuándo revisitamos
[Condiciones que harían cambiar esta decisión]

## Consecuencias
[Qué implica esta decisión para el equipo, la arquitectura, el roadmap]
```

### 11.2 Ejemplo concreto para el contexto del repo

```markdown
# ADR-001: Usar Redis como caché de scraping

## Contexto
El scraper procesa 500 req/s contra 50 fuentes externas.
Muchas requests son duplicadas (misma URL scrapeada dos veces en 5 minutos).
Necesitamos cachear resultados para reducir carga en fuentes externas y acelerar el scraper.

## Opciones consideradas
1. Redis — caché en memoria con persistencia opcional, tipos de datos ricos
2. Memcached — caché en memoria simple, multi-threaded
3. Cache en app — diccionario en memoria del worker

## Decisión
Elegimos Redis.

## Trade-offs
- **Ganamos:** persistencia (no perder cache si el worker reinicia),
  tipos de datos (TTL por key, invalidation por patrón),
  podemos usar el mismo Redis para rate limiting (Sliding Window)
- **Sacrificamos:** throughput máximo (Redis ~100k ops vs Memcached ~200k),
  pero nuestro bottleneck es la API externa (~50 req/s), no el cache
- **Mitigación:** si el throughput crece 100x, evaluamos Redis Cluster

## Cuándo revisitamos
- Cuando superemos 100k req/s
- Si Redis se convierte en bottleneck operativo

## Consecuencias
- El equipo necesita aprender Redis (1 día)
- Un single point of failure nuevo (mitigar con Redis Sentinel)
- Costo adicional de infraestructura (~$20/mes)
```

---

## 12. 🎤 En la entrevista — Cómo hablar de trade-offs como Senior

📖 **In English:** In interviews, how you talk about trade-offs matters more than the trade-off itself. Structure, clarity, and confidence are what they evaluate.

### 12.1 El checklist mental para cada respuesta técnica

Antes de responder cualquier pregunta técnica, hace este check rápido:

```
□ ¿Mencioné al menos 2 opciones que consideré?
□ ¿Explicité mi criterio de decisión?
□ ¿Nombro explícitamente un trade-off? ("ganamos X, sacrificamos Y")
□ ¿Evito lenguaje absoluto? ("depende del contexto", "en este caso")
□ ¿Ofrezco una mitigación? ("y para compensar, hacemos Z")
```

### 12.2 Lenguaje que suma

| ❌ No digas | ✅ Decí |
| :------------ | :-------- |
| "SQL Server es mejor" | "SQL Server es mejor **para este caso** porque necesitamos X. Si necesitáramos Y, PostgreSQL sería mejor." |
| "Siempre uso async" | "Async es mejor acá porque el bottleneck es I/O. Si fuera CPU-bound, usaría sync con multiprocessing." |
| "Microservicios es la solución" | "Microservicios resuelven X, pero agregan complejidad Y. Para este equipo chico, un monolito modular es mejor." |
| "Nunca usaría X" | "No usaría X en este contexto porque... pero si las condiciones fueran otras (Z), lo reconsideraría." |
| "Es la mejor práctica" | "Es una práctica recomendada, pero tiene trade-offs. En este caso, el beneficio supera el costo." |

### 12.3 Frases que señalan Seniority

| Frase | Qué muestra |
| :------ | :------------ |
| "Depende del contexto. En este caso..." | Entendés que no hay respuestas absolutas |
| "Consideré [X] y [Y]. Elegí [X] porque..." | Evaluaste opciones, no agarraste la primera |
| "El trade-off es que ganamos X pero sacrificamos Y" | Sabés que todo tiene costo |
| "Si el escenario fuera diferente (Z), elegiría otra cosa" | Podés adaptarte al contexto |
| "Para mitigar ese riesgo, haríamos..." | No ignorás los costos, los gestionás |

### 12.4 Ejemplo de respuesta Senior

> **Pregunta:** "¿Por qué elegiste usar subprocesos en vez de asyncio para este scraper?"

> **Respuesta Mid:** "Porque asyncio es más nuevo y no lo conozco bien."

> **Respuesta Senior:**
> "Evalué ambas opciones. Asyncio es excelente para I/O bound con muchas conexiones concurrentes. Workers con multiprocessing son mejores para CPU-bound y aislamiento.
>
> En este caso, elegí multiprocessing porque:
>
> 1. Cada worker necesita su propio contexto de scraping (sesiones HTTP, memoria)
> 2. La carga es CPU-light pero el aislamiento importa (que un worker no afecte a otros)
> 3. El debugging es más directo (cada proceso es independiente)
>
> El trade-off es que multiprocessing gasta más memoria que asyncio (cada proceso tiene su propio intérprete Python). Para mitigarlo, limité los workers a 4, que es el punto óptimo entre throughput y memoria.
>
> Si las fuentes fueran 100+ conexiones livianas sin estado compartido, asyncio sería mejor. En este contexto, multiprocessing es la decisión correcta."

---

## 🔍 Resumen Ejecutivo

```text
┌─────────────────────────────────────────────────────────────┐
│               TRADE-OFF ANALYSIS EN 30 SEGUNDOS              │
├─────────────────────────────────────────────────────────────┤
│ 1. Problem primero: "Necesito resolver X"                    │
│ 2. Opciones: "Consideré A y B"                              │
│ 3. Criterio: "A es mejor en Y, B es mejor en Z"             │
│ 4. Decisión: "Elegí A porque Y es más importante que Z"      │
│ 5. Trade-off: "Sacrifico Z, pero mitigamos con W"           │
│ 6. Revisión: "Si las condiciones cambian, reevaluamos"       │
└─────────────────────────────────────────────────────────────┘
```

| Framework | Cuándo usarlo | Una línea |
| :---------- | :-------------- | :---------- |
| **6 preguntas** | Cualquier decisión técnica | Definí problema, opciones, criterios, trade-offs, revisión |
| **Cost-Benefit** | Comparar opciones con impacto económico | Cuantificá beneficios y costos de cada opción |
| **First Principles** | Cuestionar sabiduría convencional | Desarmá el problema hasta lo irreducible y construí desde ahí |
| **Second Order** | Decisiones con efectos en cadena | Pensá "¿y después qué pasa?" 2-3 niveles |
| **Inversion** | Identificar riesgos ocultos | Preguntate "¿cómo garantizo el fracaso?" y evitalo |
| **Decision Matrix** | Opciones igualmente buenas | Pesá criterios, puntuá, calculá |
| **Risk-First** | Cuando el error es catastrófico | Optimizá por mínimo riesgo, no máximo beneficio |
| **Postergación** | Cuando no hay urgencia | No decidir también es decidir |

---

*Este archivo es compañero directo del resto de la teoría. Cada vez que estudies un tema técnico, preguntate: ¿cuál es el trade-off aquí? Esa pregunta ES el nivel Senior.*
