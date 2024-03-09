# 📝 Parcial 2 — Senior Skills (Semanas 13-24)

> **Temas:** System Design, Leadership, Operations/Security, Algorithms, Behavioral, Technical Writing
> **Tiempo:** 60 min
> **Puntaje total:** 100 pts
> **Reglas:** Sin AI, sin Google, sin apuntes

---

## Instrucciones

- **60 minutos** exactos con timer
- Sin ayuda externa
- Respondé en documento aparte

---

## 1. System Design (25 pts)

**Problema:** Diseñá un **sistema de scraping en tiempo real** para 100 fuentes de noticias. Cada fuente debe revisarse cada 5 minutos. Las noticias detectadas deben estar disponibles vía API en menos de 30 segundos desde su publicación.

**Respondé:**

1. (5 pts) Requerimientos funcionales y no funcionales
2. (5 pts) Estimación de escala (QPS, storage/día, bandwidth)
3. (5 pts) Arquitectura de alto nivel (componentes, flujo, comunicación)
4. (5 pts) Deep dive: ¿cómo detectás noticias NUEVAS (no re-scrapear todo cada 5 min)?
5. (5 pts) Trade-offs del diseño

---

## 2. Liderazgo (20 pts)

**2.1 (10 pts)** Un junior acaba de unirse a tu equipo. En su primer PR, implementó una feature pero:

- No usó type hints
- No escribió tests
- La lógica funciona pero es frágil (no maneja edge cases)

Escribí el mensaje que le enviarías en el PR. Debe ser constructivo, específico, y guiarlo a mejorar sin desmotivarlo.

**2.2 (5 pts)** Tu equipo tiene un problema: las dailies duran 45 minutos porque todos se desvían del tema. ¿Qué proponés?

**2.3 (5 pts)** Explicá cómo harías una estimación PERT (Three-Point) para migrar 10 scrapers de requests a httpx async. Incluí O, M, P, el cálculo, y los riesgos identificados.

---

## 3. Operations + Security (20 pts)

**3.1 (5 pts)** Definí 3 SLIs y 3 SLOs para un scraper distribuido.

**3.2 (5 pts)** Escribí un post-mortem breve para este incidente:

- Un scraper insertó 50K registros duplicados
- Causa: no había unique constraint en la tabla
- Tiempo: 2 horas hasta detectarlo
- Acciones: (completá)

**3.3 (5 pts)** Este código tiene una vulnerabilidad SSRF. Explicá por qué y corregilo:

```python
@app.post("/scrape")
async def scrape(url: str):
    async with httpx.AsyncClient() as client:
        resp = await client.get(url)
        return resp.json()
```

**3.4 (5 pts)** ¿Cómo manejás secrets en tu pipeline de CI/CD? Mencioná al menos 3 prácticas concretas.

---

## 4. Algoritmos (15 pts)

```python
# Implementá una función que encuentre el subarray contiguo
# con la suma más grande. (Kadane's Algorithm)
def max_subarray(nums: list[int]) -> int:
    # ...
```

**Requisitos:**

- (5 pts) Implementación correcta O(n)
- (5 pts) Explicación de por qué funciona (trade-off vs brute force O(n²))
- (5 pts) Edge cases mencionados y time/space complexity

---

## 5. Behavioral — Historia completa (10 pts)

**"Contame de un proyecto que lideraste desde cero. ¿Cómo empezó? ¿Qué desafíos tuviste? ¿Qué resultado obtuviste?"**

Escribí tu historia en formato STAR extendido (S+T+A+R+Alternativas+Learning). Máximo 200 palabras.

---

## 6. Technical Writing — ADR (10 pts)

Escribí un ADR para esta decisión:

**Decisión:** Usar **Kafka** en vez de **Redis Queue** como message broker del scraper.

Completá: contexto, opciones consideradas (mínimo 2), decisión con criterios, consecuencias (+, -).

---

## 7. Clave de respuestas

### 1. System Design

(Respuesta modelo - 30 segundos de lectura, el estudiante debe elaborar más)

**Arquitectura:**

- **Discovery Service:** cada 5 minutos checkea sitemaps/RSS de las 100 fuentes. Detecta URLs nuevas comparando con un hash set en Redis.
- **Scraper Workers:** consumen URLs nuevas de Kafka. Scrapean con httpx async. Producen raw HTML a Kafka.
- **Parser Workers:** parsean, extraen título, cuerpo, fecha, autor, etc. Detectan duplicados por URL.
- **API:** expone noticias desde una cache Redis (TTL corto) + SQL Server para histórico.

**Deep dive detección de noticias nuevas:**

- Guardar last-modified o ETag de cada fuente
- Si la fuente no da ETag: hacer HEAD request y comparar content-length
- Si cambió: hacer GET completo, parsear, comparar URLs contra un set en Redis (SADD + SISMEMBER)
- Ventaja: no rescrapear todo cada 5 min, solo detectar cambios

**Trade-offs:**

- Kafka agrega latencia (~100ms) vs cola en memoria, pero da persistencia y resiliencia
- Redis para detección de duplicados es rápido pero consume memoria
- 5 min de intervalo vs tiempo real: batch detection vs streaming

### 2. Liderazgo

**2.1 Mensaje modelo:**
"Buen trabajo en la feature — la lógica principal está bien. Para el próximo PR, agregaría:

1. **Type hints** — ayuda a quien lea el código a entender qué espera cada función
2. **Tests** — al menos los casos: feliz, URL vacía, timeout. Si querés, podemos pair programming para armarlos.
3. **Edge cases** — ¿qué pasa si la API devuelve 429? ¿si el HTML está vacío?

Cualquier duda, avisame y lo vemos juntos. 🚀"

**2.2:** Propongo implementar:

1. Timer visible en la daily (15 min máximo)
2. Formato: qué hice, qué voy a hacer, blockers (máximo 2 min por persona)
3. Temas largos → los move a "after-daily" con los interesados
4. Un facilitador rotativo que corte si se desvía el tema

**2.3:** Ver evaluación 05 (clave de estimación PERT)

### 3. Operations + Security

**3.1 SLIs:** scrape_success_rate (counter), scrape_latency_p99 (histogram), queue_depth (gauge)
**SLOs:** >99% éxito, p99 <5s, cola <10K mensajes

**3.2 Post-mortem modelo:**

```
# Post-mortem: Duplicados por falta de unique constraint
Impacto: 50K duplicados en productos_precios
Causa raíz: No había unique constraint en (fuente, producto_id)
Acciones:
1. [ ] Agregar unique constraint en (fuente, producto_id)  
2. [ ] Script de limpieza de duplicados existentes
3. [ ] Agregar test que valide que MERGE no duplica
```

**3.3:** SSRF: el scraper acepta cualquier URL sin validar. Un atacante puede pasarle `http://localhost:1433` (SQL Server). Fix: whitelist de dominios + validación de IP + timeout.

**3.4:** 1. Secrets en vault no en código/env files 2. Rotación periódica (90 días) 3. Acceso con mínimo privilegio 4. Auditoría de acceso 5. Dependabot para dependencias

### 4. Algoritmos

```python
def max_subarray(nums):
    if not nums:
        return 0
    max_current = max_global = nums[0]
    for i in range(1, len(nums)):
        max_current = max(nums[i], max_current + nums[i])
        max_global = max(max_global, max_current)
    return max_global
```

O(n) time, O(1) space. Edge cases: array vacío, todos negativos, un solo elemento.

### 5. Behavioral

Respuesta modelo (el estudiante debe personalizar):
**S:** Empresa de scraping, equipo de 3, stack Python+SQL Server.
**T:** Construir scraper para 50 fuentes desde cero. Sin código legacy. Deadline: 2 meses.
**A:** Diseñé arquitectura con Factory pattern, asyncio + httpx para concurrencia, Kafka para persistencia. Evalué Celery (descartado por overhead) y asyncio.gather (descartado por falta de persistencia).
**R:** Sistema funcionando en 6 semanas. Procesa 2M URLs/día. 0 incidentes en primer mes.
**L:** Subestimé el tiempo de integración de cada fuente. La próxima, arranco con 10 fuentes y agrego de a lotes.

### 6. ADR

```markdown
# ADR: Kafka como message broker del scraper

## Contexto
Necesitamos un message broker que distribuya URLs entre workers de scraping.
Volumen: 10M URLs/día. Requisitos: persistencia, backpressure, escalabilidad.

## Opciones
1. Redis Queue (RQ): simple, conocido, pero sin persistencia ante crashes
2. asyncio.Queue: en memoria, no persiste, muere si el proceso muere
3. Kafka (elegido): persistente, backpressure natural, replay de mensajes

## Decisión
Kafka porque: persistencia crítica para 10M URLs/día, backpressure natural
(consumers procesan a su ritmo), y capacidad de replay si un worker falla.

## Consecuencias
+ URLs persistentes ante crashes de workers
+ Escalabilidad horizontal (agregar partitions)
+ Replay para reprocesar fallos
- Overhead operativo (Kafka cluster, Zookeeper/KRaft)
- Curva de aprendizaje del equipo
```

---

## 📊 Auto-evaluación

| Sección | Puntos | Tu puntaje |
|:--------|:------:|:----------:|
| 1. System Design | 25 | /25 |
| 2. Liderazgo | 20 | /20 |
| 3. Operations + Security | 20 | /20 |
| 4. Algoritmos | 15 | /15 |
| 5. Behavioral | 10 | /10 |
| 6. ADR | 10 | /10 |
| **Total** | **100** | **/100** |

| Puntaje | Resultado |
|:-------:|:----------|
| 80-100 | ✅ Senior Ready |
| 60-79 | 🟡 Cerca — repasá las áreas débiles |
| < 60 | 🔴 Necesitás más estudio antes de entrevistar |

---

---

## 🇬🇧 English Section

Answer in English: Describe a technical decision you made with incomplete information. How did you evaluate options? What trade-offs did you consider, and what did you learn?
