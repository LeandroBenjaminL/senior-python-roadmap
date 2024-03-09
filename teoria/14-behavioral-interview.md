# 🎭 Behavioral Interview & STAR Stories

> En una entrevista Senior, **la ronda conductual pesa tanto como la técnica.** Acá evaluán tu judgment, liderazgo, manejo de conflictos, y capacidad de impacto.
>
> **Peso en entrevista:** 🔴🔴 Crítico. Una ronda behavioral puede matar una entrevista que técnica fue perfecta.

---

## 📖 Tabla de contenidos

| # | Sección | Qué te llevás |
|---|---------|---------------|
| 1 | Por qué la behavioral es clave para Senior | El cambio de señal que buscan |
| 2 | Método STAR extendido | Situation, Task, Action, Result + Learning + Alternatives |
| 3 | Las 10 historias que necesitás | Template completo para cada una |
| 4 | Cómo escribir una historia STAR | Paso a paso con ejemplos |
| 5 | Cómo practicar | Grabación, timer, feedback |
| 6 | Preguntas trampa y cómo manejarlas | Las que más eliminan candidatos |
| 7 | En la entrevista | Lo que suma puntos |

---

## 1. 🤔 Por qué la behavioral es clave para Senior

📖 **In English:** Behavioral interviews assess soft skills: leadership, conflict resolution, decision-making, and learning from failure. For Senior roles, behavioral rounds carry as much weight as technical rounds.


### Lo que evalúa realmente

Cuando un entrevistador Senior te pregunta "contame de un proyecto complejo", NO está evaluando si sabés tecnología. Está evaluando:

| Señal | Lo que busca |
|:------|:-------------|
| **Scope** | ¿Trabajaste en proyectos con impacto real? ¿Cuán grande era el alcance? |
| **Ownership** | ¿Fuiste protagonista o pasajero? "Nosotros" vs "Yo" |
| **Trade-off awareness** | ¿Sabés que toda decisión tiene costo? ¿Mencionás alternativas? |
| **Learning from failure** | ¿Podés admitir errores sin sonar incompetente? |
| **Influence** | ¿Cómo lograste que otros hicieran lo que necesitabas? |
| **Handling ambiguity** | ¿Podés operar cuando no hay specs claras? |

### La diferencia entre Mid y Senior

```text
Mid-Level responde:
  "Lideré un proyecto de scraping. Usamos asyncio. Funcionó bien."

Senior responde:
  "Lideré un proyecto de scraping para 50 fuentes heterogéneas.
   El desafío era que cada fuente tenía estructura distinta y algunas
   cambiaban el DOM semanalmente.
   Evalué 3 opciones: (1) parser único con lógica condicional,
   (2) parser por dominio con Factory, (3) Playwright genérico.
   Elegí la opción 2 porque balanceaba mantenibilidad y velocidad.
   Resultado: procesamos 2M URLs/día con 99.5% de tasa de éxito.
   Si volviera atrás, invertiría más en monitoreo de estructura
   desde el día 1 — nos comimos 2 incidentes por cambios de DOM
   que podríamos haber detectado antes."
```

**¿Ves la diferencia?** El Senior muestra: escala, alternativas consideradas, trade-offs, resultado cuantificable, y aprendizaje.

---

## 2. 📝 Método STAR extendido

📖 **In English:** STAR stands for Situation, Task, Action, Result. The Senior version adds Alternatives considered and Learning. Prepare 10 stories from your career using this extended framework.


### Estructura básica

```
S — Situation: Contexto (equipo, proyecto, tecnologías, constraints)
T — Task: Tu rol específico, el desafío, por qué era difícil
A — Action: QUÉ hiciste + ALTERNATIVAS que consideraste + POR QUÉ elegiste esa
R — Result: Resultado CUANTIFICABLE (números, % , tiempos)
```

### La versión Senior (STAR+AL)

```
S — Situation
T — Task
A — Action
    + Alternatives considered (mencioná 2-3 opciones que descartaste)
    + Why you chose that one (trade-offs, criterio)
R — Result
    + Metrics (números concretos)
    + Impact (cómo afectó al negocio/equipo)
+ Learning: qué harías diferente si volvieras
```

---

## 3. 📚 Las 10 historias que necesitás

📖 **In English:** Prepare 10 STAR stories covering: technical leadership, conflict resolution, production incidents, mentoring, saying no, learning from failure, cross-team projects, and process improvements.


### Historia #1: Proyecto complejo que lideraste

**S:** Empresa de scraping, equipo de 5 devs, stack Python+SQL Server+K8s.
**T:** Migrar scraper legacy (requests síncrono, 1 fuente) a scraper async multi-fuente.
**A:** Diseñé arquitectura con asyncio + httpx + Kafka. Evalué Celery (descartado: overkill para el volumen), asyncio.gather (descartado: sin persistencia). Elegí Kafka para persistencia y backpressure. Implementé Factory pattern para scrapers por fuente.
**R:** 10x throughput (de 200K a 2M URLs/día). 99.5% tasa de éxito. 0 incidentes en 3 meses.
**L:** Debería haber agregado monitoreo de estructura de DOM desde el día 1.

### Historia #2: Conflicto técnico

**S:** Discusión con otro senior sobre si usar asyncio o multiprocessing.
**T:** Él quería multiprocessing porque "es lo que conoce". Yo quería asyncio porque el bottleneck era I/O-bound.
**A:** Propuse benchmark: escribimos ambos prototypes y medimos. asyncio ganó 3:1 en throughput. Documenté el resultado en un ADR.
**R:** El equipo adoptó asyncio. El otro senior ahora es defensor del approach.
**L:** A veces un benchmark vale más que 10 reuniones.

### Historia #3: Algo se cayó en producción

**S:** 3 AM, scraper de producción caído. 10K URLs sin procesar acumulándose.
**T:** Restaurar servicio urgente y encontrar causa raíz.
**A:** 1) Mitigué: rollback del último deploy (5 min). 2) Diagnosticqué: el nuevo parser no manejaba un cambio de DOM. 3) Fix: agregué validación estructural con SHA256 del DOM + alerta si cambia.
**R:** Servicio restaurado en 15 min. 0 incidentes similares en 6 meses.
**L:** Agregué healthchecks y alertas de estructura de DOM. Ahora detectamos cambios antes de que rompan.

### Historia #4: Mentoreaste a un junior

**S:** Junior recién llegado, 0 experiencia en scraping.
**T:** Que pueda scrappear y parsear 5 fuentes independientemente en 2 meses.
**A:** Setup de entorno, pair programming semanal, code review detallado, tareas progresivas. No le daba la respuesta — lo guiaba con preguntas.
**R:** En 2 meses lideró el scraper de una fuente nueva. En 4 meses estaba code-reviewando PRs de otros.
**L:** Invertir tiempo al principio rinde frutos exponenciales después.

### Historia #5: Dijiste "no"

**S:** Stakeholder pidió scraper en tiempo real para 500 fuentes. Deadline: 1 semana.
**T:** Era técnicamente imposible en 1 semana. Necesitaba decir "no" sin quemar la relación.
**A:** "Sí, podemos tener algo para el viernes. No, no va a ser en tiempo real con 500 fuentes. Alternativa: 10 fuentes en tiempo real esta semana, o 500 fuentes con latencia de 1 hora la semana que viene."
**R:** Eligieron 500 fuentes con latencia de 1 hora. Feature entregado a tiempo. Stakeholder satisfecho.
**L:** Ofrecer alternativas concretas es mejor que decir "no" a secas.

### Historia #6: Error grande

**S:** Deployment sin rollback automático. Scraper nuevo deployado con bug.
**T:** El scraper insertó 500K registros duplicados en producción antes de que nadie se diera cuenta.
**A:** 1) Paré el scraper. 2) Limpié los duplicados con SQL. 3) Agregué unique constraint. 4) Implementé rollback automático en CI/CD.
**R:** 4 horas de downtime. Aprendizaje: toda tabla crítica necesita unique constraints y todo deploy necesita rollback automático.
**L:** Nunca deployar sin rollback plan. Ahora es requisito obligatorio.

### Historia #7: Decisión técnica difícil

**S:** Elegir entre SQL Server (actual) y PostgreSQL (querían migrar).
**T:** Evaluar si la migración valía la pena. $100K+ en esfuerzo.
**A:** Analicé: SQL Server → CDC, MERGE, Always On (lo que usaban). PostgreSQL → mejor async support, replicación nativa, menor costo de licencia. Decisión: quedarse con SQL Server porque CDC+Always On eran críticos y la migración no justificaba el costo.
**R:** Ahorramos $100K+ en migración. SQL Server sigue funcionando 2 años después.
**L:** La tecnología correcta es la que resuelve el problema, no la más moderna.

### Historia #8: Ambigüedad

**S:** "Necesitamos un scraper de precios." Sin specs de fuentes, frecuencia, formato.
**T:** Diseñar un sistema que funcione aunque no sepamos los detalles.
**A:** Construí un framework extensible: Factory de scrapers, schema validation configurable por fuente, y un sistema de alertas tempranas si una fuente cambia.
**R:** Cuando llegaron las specs reales, el framework las soportó con cambios mínimos.
**L:** Cuando hay ambigüedad, construí para el cambio, no para lo que creés que va a ser.

### Historia #9: Cross-team project

**S:** Necesitaba que el equipo de infra nos dé acceso a K8s. Estaban sobrecargados.
**T:** Conseguir acceso sin quemar prioridades de infra.
**A:** Les presenté un RFC con: qué necesitábamos, por qué, qué riesgos mitigábamos, y un plan de implementación que minimizaba su trabajo. Ofrecí hacer yo el setup con su supervisión.
**R:** Acceso en 2 días (vs 2 semanas típicas). Relación con infra mejoró.
**L:** Hacé el trabajo fácil para el otro equipo. Se multiplica la buena voluntad.

### Historia #10: Mejora de proceso

**S:** El equipo no hacía code review. PRs mergeados sin revisión. Bugs en producción.
**T:** Implementar cultura de code review sin que se sienta como burocracia.
**A:** Propuse: (1) review obligatorio solo para paths críticos, (2) PRs < 200 líneas (fáciles de revisar), (3) template de PR con checklist, (4) celebrar reviews rápidos.
**R:** 90% de PRs con review en 3 meses. Bugs en producción -60%.
**L:** Para cambiar hábitos, hacé que sea fácil, no que sea obligatorio.

---

## 4. ✍️ Cómo escribir una historia STAR

📖 **In English:** Brainstorm 20 experiences, select the 10 most impactful, write them using STAR+AL format, reduce to 2-3 minutes spoken, and practice until they feel natural.


### Paso 1: Brainstorming

Hacé una lista de **20 experiencias** de tu carrera:

- Proyectos que lideraste
- Bugs complejos que resolviste
- Conflictos que manejaste
- Errores que cometiste
- Gente que ayudaste a crecer
- Decisiones difíciles que tomaste
- Procesos que mejoraste
- Cosas que construiste desde cero

### Paso 2: Seleccioná las 10 más potentes

Criterios:

- **Resultado cuantificable** (mejor "reduje latencia 40%" que "mejoré la performance")
- **Muestra ownership** (vos tomaste la iniciativa)
- **Muestra trade-offs** (consideraste alternativas, no fue la única opción)
- **Tiene aprendizaje** (qué harías diferente)

### Paso 3: Escribí STAR extendido

```markdown
## Historia: Migración a scraper async

### S — Situation
Empresa de scraping (Worldsys). Equipo de 5 devs. Stack: Python + SQL Server + K8s.
Scraper legacy: requests síncrono, 1 fuente, 200K URLs/día.

### T — Task
Migrar a scraper async multi-fuente. Target: 2M URLs/día. Deadline: 6 semanas.

### A — Action
Diseñé arquitectura con asyncio + httpx + Kafka.
Alternativas consideradas:
- Celery → descartado: overkill, innecesario para scraping I/O-bound
- asyncio.gather con Semaphore → descartado: sin persistencia, si el proceso muere se pierden URLs
- Kafka → elegido: persistencia, backpressure, consumer groups para escalar

Implementé Factory pattern para scrapers por fuente.
Cada scraper: http_get → validación estructural (SHA256) → Kafka → parser → SQL Server.

### R — Result
- 10x throughput: de 200K a 2M URLs/día
- 99.5% tasa de éxito
- 0 incidentes en 3 meses
- Sistema corriendo sin intervención manual

### L — Learning
Debería haber agregado monitoreo de estructura de DOM desde el día 1.
Dos veces el scraper siguió funcionando pero insertando datos vacíos porque el DOM cambió.
Agregué healthchecks + alertas de validación estructural después del primer incidente.
```

### Paso 4: Reducí a 2-3 minutos en voz alta

50 palabras por minuto → 100-150 palabras por historia. Cortá lo que sobre.

---

## 5. 🎤 Cómo practicar

📖 **In English:** Practice by recording yourself. Aim for 2-3 minutes per story. Evaluate: does it have numbers? Alternatives? Learning? Does it sound natural? Practice with a timer and get external feedback.


### Plan de práctica

| Semana | Actividad |
|:------:|:----------|
| 1-2 | Brainstorm: 20 experiencias |
| 3-4 | Seleccioná 10 + escribí S+T |
| 5-6 | Escribí A+R completos |
| 7-8 | Agregá "Alternativas" y "Learning" |
| 9-10 | Reducí cada historia a 2-3 min |
| 11-12 | **Grabate** historias 1-5 en video |
| 13-14 | **Grabate** historias 6-10 en video |
| 15-16 | Practicá con timer exacto |
| 17-18 | Pedí feedback externo (amigo, mock interview) |
| 19-20 | Refiná basado en feedback |
| 21-24 | Práctica diaria: 1 historia al azar |

### Checklist de auto-evaluación

Después de grabarte, evaluá cada historia:

- [ ] **Duración:** 2-3 minutos exactos?
- [ ] **Resultado cuantificable:** tiene números?
- [ ] **Alternativas:** menciona otras opciones consideradas?
- [ ] **Trade-offs:** explica por qué eligió esa?
- [ ] **Dueño:** usa "yo" más que "nosotros" en acciones clave?
- [ ] **Aprendizaje:** termina con qué haría diferente?
- [ ] **Natural:** suena a historia contada, no a speech leído?

---

## 6. 🪤 Preguntas trampa y cómo manejarlas

📖 **In English:** Common behavioral trap questions: 'Tell me about a mistake' (show learning, not blame), 'Why should we hire you?' (unique value proposition), 'Where do you see yourself?' (ambition aligned with role).


### "Contame un error que hayas cometido"

**Trampa:** Suena a que te van a juzgar por el error.
**Realidad:** Quieren ver si tenés autoconciencia y aprendés de errores.

**Respuesta Senior:**

- Elegí un error real (no uno inventado)
- Que no sea catastrófico (no "borré la DB de producción")
- Mostrá qué aprendiste y qué cambiaste
- "Deployé sin rollback plan. 500K duplicados. Agregué unique constraints + rollback automático. Aprendí que nunca deployo sin rollback."

### "¿Por qué deberíamos contratarte?"

**Trampa:** Parece fácil, es fácil caer en cliché.
**Realidad:** Quieren un pitch de 30 segundos que muestre por qué SOS uniquely qualified.

**Respuesta Senior:**
"No solo sé el stack que piden. Diseñé un scraper distribuido que procesa 2M URLs/día con 99.5% de éxito. Mentoreé juniors que ahora code-reviewan PRs. Tomé decisiones difíciles cuando había ambigüedad. Y sí, cometí errores y aprendí de ellos. Eso es lo que traigo."

### "¿Dónde te ves en 3 años?"

**Trampa:** Creen que vas a decir "Senior" y ya.
**Realidad:** Quieren ver si tenés ambición realista y alineada con el rol.

**Respuesta Senior:**
"En 3 años quiero ser referente técnico del equipo. No necesariamente manager — quiero profundizar en arquitectura de sistemas distribuidos y mentoring. Eventualmente Staff Engineer. Pero primero quiero demostrar que puedo ser Senior de verdad acá."

---

## 7. 🎯 En la entrevista

### Lo que suma puntos

| ✅ Hacé esto | ❌ No hagas esto |
|:------------|:-----------------|
| Prepará las 10 historias ANTES de la entrevista | Improvisar en el momento |
| Usá números concretos | Decir "mejoró mucho" |
| Mencioná alternativas que descartaste | Presentar tu solución como la única posible |
| Admití errores con aprendizaje | Fingir que nunca te equivocaste |
| Hablá con naturalidad, no de memoria | Sonar a robot recitando STAR |
| Adaptá la historia a la pregunta | Contar la misma historia siempre igual |

### Banco de preguntas behavioral

**Nivel 1 — Proyectos:**

- "Contame de un proyecto del que estés orgulloso"
- "¿Cuál fue tu contribución más importante?"
- "Describí un proyecto que diseñaste e implementaste desde cero"

**Nivel 2 — Conflictos:**

- "Contame de un desacuerdo técnico con un compañero"
- "¿Cuál fue tu error más grande?"
- "¿Alguna vez estuviste en desacuerdo con una decisión de tu líder?"

**Nivel 3 — Liderazgo:**

- "¿Cómo mentoreás a desarrolladores más juniors?"
- "¿Cómo manejás la presión de un deadline irreal?"
- "¿Cómo hacés para mantener la calidad cuando el equipo crece?"

**Nivel 4 — Crecimiento:**

- "¿Dónde te ves en 3 años?"
- "¿Hay algo que harías diferente en tu carrera?"
- "¿Qué skills querés desarrollar?"

---

*Teoría complementaria al plan Senior. Las historias no se aprenden leyendo — se practican grabándose y escuchándose.*

---

## 📖 Technical English — Key Vocabulary

| English | Spanish | Context |
|---------|---------|---------|
| behavioral | conductual | behavioral interview round |
| STAR | situación, tarea, acción, resultado | STAR method for stories |
| situational | situacional | situational interview question |
| leadership | liderazgo | leadership principles |
| impact | impacto | measurable impact of your work |
| ambiguity | ambigüedad | handling ambiguous requirements |
| conflict | conflicto | technical conflict resolution |
| failure | fracaso / error | learning from failure |
