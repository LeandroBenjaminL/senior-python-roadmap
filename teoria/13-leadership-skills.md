# 👑 Liderazgo Técnico & Soft Skills para Senior

> **50% de lo que diferencia a un Senior no es código.** Code review, mentoring, influencia sin autoridad, stakeholder management. Este pilar es el que más se ignora y el que más duele cuando falta.
>
> **Peso en entrevista:** 🔴 Crítico. Las preguntas de behavioral evalúan exactamente estas habilidades.

---

## 📖 Tabla de contenidos

| # | Sección | Qué te llevás |
|---|---------|---------------|
| 1 | Code Review como Senior | Qué mirar, cómo comunicar, qué ignorar |
| 2 | Mentoring & Onboarding | Cómo hacer crecer a otros |
| 3 | Influencia Sin Autoridad | Cómo convencer sin ser jefe |
| 4 | Stakeholder Management | Cómo comunicar con no-técnicos |
| 5 | Estimation & Planning | Cómo estimar con márgenes realistas |
| 6 | Gestión de Conflictos | Desacuerdos técnicos y personales |
| 7 | Toma de Decisiones Técnicas | Criterio, trade-offs, ADRs |
| 8 | Delegación | Cuándo y cómo delegar |
| 9 | Reuniones Efectivas | Standups, planning, retros que funcionan |
| 10 | En la entrevista | Lo que suma puntos |

---

## 1. 🔍 Code Review como Senior

📖 **In English:** Senior code reviews focus on architecture, security, test coverage, and maintainability — not just syntax. Ask questions instead of dictating solutions. Review for trade-offs, not perfection.


### 1.1 La diferencia

```text
Junior: "Hay un error de sintaxis en la línea 23."
Mid:    "Falta test para el caso borde de URL inválida."
Senior: "Este cambio asume que la API externa siempre responde 200.
        Si responde 429 (rate limited), el scraper crashea sin log.
        Además, si la tabla tiene 50M filas, esta query va a ser lenta.
        Propongo: 1) manejar 429 con retry+backoff, 2) agregar índice covering,
        3) loguear el error estructuradamente."
```

### 1.2 La checklist mental del Senior

```
Antes de aprobar un PR, preguntate:

🟢 Funcionalidad:
  □ ¿Resuelve el problema que dice resolver?
  □ ¿Hay edge cases no cubiertos? (URL vacía, HTML malformado, timeout)
  □ ¿Los tests cubren casos felices Y fallos?

🟡 Mantenibilidad:
  □ ¿Un nuevo dev va a entender esto en 3 meses?
  □ ¿Los nombres de variables/funciones son claros?
  □ ¿Hay código muerto, commented code, debugging leftovers?
  □ ¿La separación de responsabilidades es correcta?

🟠 Performance:
  □ ¿Hay N+1 queries? (clásico en scrapers: scrapear URL → por cada resultado, otra query)
  □ ¿Algo que debería ser async y no lo es?
  □ ¿Hay algo cacheable que no se está cacheando?
  □ ¿La query SQL usa índices? -> pedí el execution plan

🔴 Seguridad:
  □ ¿SQL injection posible? (nunca f-strings en SQL)
  □ ¿Secrets hardcodeados?
  □ ¿Input validation de todo lo que entra?
  □ ¿El container corre como root?

🔵 Operaciones:
  □ ¿Hay logging suficiente para debuggear en producción?
  □ ¿Las métricas están expuestas? (Prometheus)
  □ ¿El error se maneja gracefulmente o crashea todo?
  □ ¿Hay healthchecks?
```

### 1.3 Cómo dar feedback constructivo

| ❌ Mal | ✅ Bien |
|:-------|:--------|
| "Esto está mal." | "Este approach puede fallar si X. Qué te parece si hacemos Y porque Z?" |
| "Falta testing." | "Agregaría tests para estos 3 casos borde: URL inválida, timeout, rate limit." |
| "Esto es muy lento." | "Esta query puede ser lenta con 50M filas. Un índice en (source, status) la reduce de full scan a index seek." |
| (silencio — aprueba sin revisar) | Deja comments aunque apruebe: "LGTM, pero considerá X para el próximo PR." |

**Regla de oro:** Criticá el código, no a la persona. "Este approach" no "vos hiciste mal".

### 1.4 Cuándo NO hacer code review

- **Hotfix en producción:** primero fix, después review. Documentá por qué fue urgente.
- **Cambios cosméticos:** reformatear, renombrar. No bloqueés por estos.
- **Principio de Pareto:** el 20% del código tiene el 80% de los bugs. Enfocate en paths críticos.

### Ejercicio mental

> Agarrá un PR real de un proyecto Python open source en GitHub. Revisalo con la checklist de arriba. Después compará tu review con los comments que recibió el PR real. ¿Qué se te escapó? ¿Qué viste que otros no vieron?

---

## 2. 🧑‍🏫 Mentoring & Onboarding

📖 **In English:** Mentoring multiplies your impact. Effective mentoring: give context, not answers. Pair program on their hardest tasks. Review their code with patience. Create a safe space for questions.


### 2.1 Mentoring 1:1

| Etapa | Lo que el Senior hace |
|:------|:---------------------|
| **Primera semana** | Setup de entorno, overview del sistema, tarea pequeña para ganar confianza |
| **Primer mes** | Pair programming semanal, code review detallado, tareas progresivas |
| **Segundo mes** | El junior lidera un feature con guidance remoto |
| **Tercer mes** | El junior opera independientemente, el senior revisa PRs |

**No le des la respuesta.** Hacé preguntas que lo guíen:

- "¿Qué pensás que puede estar pasando acá?"
- "¿Cuáles son las alternativas que consideraste?"
- "¿Cómo testearías esto?"

**Línea que no cruzar:** No escribas código por él. Es más rápido al principio, pero no aprende.

### 2.2 Onboarding plan template

```markdown
# Onboarding Plan — [Nombre]

## Día 1-2
- [ ] Setup de entorno (repo, Docker, DB local, K8s)
- [ ] Leer README + docs de arquitectura
- [ ] Correr el scraper localmente
- [ ] Pair debugging: rompé el scraper, fixealo

## Semana 1
- [ ] Resolver 1 bug real (guionado)
- [ ] Escribir 1 test de integración
- [ ] Presentarse al equipo en la daily

## Semana 2-3
- [ ] Liderar 1 feature pequeño (con review diario)
- [ ] Escribir 1 ADR sobre un cambio propuesto
- [ ] Dar code review a 3 PRs de otros

## Mes 2
- [ ] Liderar 1 feature mediano (independiente)
- [ ] Onboarding buddy para el próximo nuevo
```

---

## 3. 🎯 Influencia Sin Autoridad

📖 **In English:** Influence without authority means getting things done through persuasion, not hierarchy. Build trust, understand others' motivations, present data-driven arguments, and find win-win solutions.


> **No sos manager. No podés decir "hacé esto". Pero necesitás que otros equipos hagan cosas.**

### 3.1 Las 6 tácticas

| Táctica | Cómo funciona | Ejemplo |
|:--------|:--------------|:--------|
| **1. Construí confianza primero** | Antes de pedir, aportá valor: reviews útiles, bugs encontrados, docs | "Te revisé el PR y encontré un edge case. Aprovechando, necesito ayuda con..." |
| **2. Encontrá el win-win** | ¿Qué necesita el otro equipo? ¿Cómo los beneficia tu propuesta? | "Si movemos el scraper a Kafka, vos también podés consumir los eventos para tu dashboard." |
| **3. Datos sobre opinión** | "Creo que" → "los datos muestran que el 99.9% de los errores vienen de..." | Mostrá métricas, no suposiciones. |
| **4. Documentá** | Un documento bien escrito es más persuasivo que 10 reuniones | Escribí un RFC de una página. |
| **5. Construí alianzas** | Encontrá 1-2 personas que compartan tu visión antes de escalar | "Hablé con María del equipo de infra y está de acuerdo. Te parece si..." |
| **6. Elegí tus batallas** | No todo merece una guerra. Sabé cuándo ceder. | Si es estético o marginal, dejalo pasar. Guardá capital político para lo importante. |

### 3.2 Cómo decir "no" profesionalmente

**Framework: Sí + No + Alternativa**

| Situación | Respuesta |
|:----------|:----------|
| Stakeholder pide feature imposible para el viernes | "**Sí**, podemos tener algo para el viernes. **No**, no va a incluir validación de datos. **Alternativa:** tenemos el 80% del feature para el viernes sin validación, o el 100% para el miércoles que viene. ¿Qué preferís?" |
| Otro equipo quiere cambiar la arquitectura sin consultar | "**Sí**, evaluemos el cambio. **No**, no me parece que lo hagamos sin un RFC y revisión de los equipos afectados. **Alternativa:** escribamos un RFC conjunto y decidamos en base a data." |

---

## 4. 📢 Stakeholder Management

📖 **In English:** Stakeholder management is communicating technical decisions to non-technical people. Translate tech into business impact. Set realistic expectations early. Over-communicate status and risks.


### 4.1 La regla de los 3 niveles

```text
Nivel 1 — Estado: "El scraper procesó 10M URLs. Tasa de éxito: 99.2%. 0.8% fallaron por timeouts."
Nivel 2 — Problemas: "Detectamos que 3 fuentes cambiaron su DOM. Impacto: ~0.3% de datos perdidos. Estimación de fix: 2 días."
Nivel 3 — Decisiones: "Propongo 2 opciones: (A) fix completo en 2 días, (B) parche temporal que cubre el 80% en 4 horas."
```

**Siempre llevá opciones, no solo problemas.** Un Senior no dice "se rompió". Dice "se rompió, tengo 2 opciones para arreglarlo".

### 4.2 Status updates

```markdown
## Weekly Update — Scraper Platform (Semana 27)

### ✅ Completado
- Migré 5 scrapers de requests a httpx async → 40% más rápido
- Agregué tests de integración con Testcontainers para SQL Server
- Dashboard de Grafana con métricas de tasa de éxito

### 🟡 En progreso
- Rate limiting por fuente (Redis Sliding Window) — 70%
- PR de refactor del coordinator — en review

### 🔴 Bloqueado
- Deploy a K8s Staging — esperando acceso al cluster (Ticket INFRA-452)
- Propuesta: acceso read-only al namespace staging para desbloquear

### 📊 Métricas de la semana
- URLs procesadas: 2.3M (+15% vs semana anterior)
- Tasa de éxito: 99.1% (+0.3%)
- Latencia p99: 2.3s (+0.1s — dentro del SLO)
```

### 4.3 Gestión de expectativas

| Regla | Por qué |
|:------|:--------|
| **Sobrestimá, entregá temprano** | Si creés que son 3 días, decí 5. Si entregás en 3, quedás como héroe. |
| **Comunicá temprano los riesgos** | No esperes al deadline para decir "no va a alcanzar". En el momento que identificás un riesgo, comunicálo. |
| **Documentá decisiones** | "El 15/06 acordamos postergar la validación de datos para cumplir con el deadline del 20/06." — te cubre cuando alguien pregunte "¿por qué no hay validación?" |

---

## 5. 📐 Estimation & Planning

📖 **In English:** Senior engineers estimate with ranges (best case / likely / worst case), not single numbers. Account for unknowns with a buffer. Base estimates on historical data, not optimism.


### 5.1 Por qué los seniors estiman diferente

```text
Mid-Level: "Son 2 semanas."
Senior: "Depende de los supuestos:
  - Si la API externa no cambia: 2 semanas (confianza: 50%)
  - Si la API cambia: 3-4 semanas (confianza: 30%)
  - Si encontramos problemas de performance: 4-6 semanas (confianza: 20%)
  Mi estimación: 3 semanas, ±1 semana de riesgo."
```

### 5.2 Técnicas de estimación

| Técnica | Cómo funciona |
|:--------|:--------------|
| **Three-Point (PERT)** | `(Optimista + 4*MásProbable + Pesimista) / 6` |
| **Planning Poker** | Cada miembro estima en secreto, después discuten diferencias |
| **Anchoring** | Primero el equipo estima individualmente, después discuten |
| **Confidence Intervals** | "50% → 2 semanas, 90% → 4 semanas" |
| **Descomposición** | Dividí en tareas de ≤ 1 día. Si una tarea es > 3 días, dividila más. |

### 5.3 Risk register

```markdown
| Riesgo | Probabilidad | Impacto | Mitigación |
|:-------|:------------:|:-------:|:-----------|
| API externa cambia formato | 30% | +5 días | Monitoreo de estructura, tests de integración |
| Performance de query lenta | 20% | +3 días | Execution plan review antes de deploy |
| Miembro del equipo de vacaciones | 100% (lo sé) | -1 persona | Cross-training, documentación |
| Dependencia externa (otro equipo) | 40% | +2 días | RFC temprano, alignment meeting |
```

---

## 6. ⚡ Gestión de Conflictos

📖 **In English:** Technical conflict resolution: separate people from problems, focus on shared goals, explore multiple options before deciding, and document decisions with rationale for future reference.


### 6.1 Desacuerdos técnicos

**El framework para resolverlos:**

1. **Entendé la posición del otro.** "Decime más sobre por qué preferís esa solución. ¿Qué problema estás resolviendo?"
2. **Buscá datos, no opiniones.** "Probemos las dos opciones con un benchmark/ PoC."
3. **Identificá trade-offs explícitamente.** "Tu opción es más rápida pero menos mantenible. La mía es más mantenible pero más lenta. ¿Qué prioriza el negocio?"
4. **Acordá criterios de decisión.** "Si la prioridad es speed-to-market, vamos con la tuya. Si es mantenibilidad a largo plazo, con la mía."
5. **Documentá la decisión.** ADR con contexto, opciones consideradas, decisión, y trade-offs.

### 6.2 Conflictos personales

| No hagas | Hacé |
|:---------|:-----|
| Ignorar el conflicto (se pudre) | Abordalo temprano, en privado |
| Escalar antes de hablar directamente | Hablá 1:1 primero |
| Acusar ("vos hiciste X") | Hablá de tu experiencia ("cuando pasó X, me sentí Y") |
| Buscar ganar/perder | Buscar entender y resolver |

---

## 7. 🧠 Toma de Decisiones Técnicas

📖 **In English:** Document technical decisions with ADRs (Architecture Decision Records). Include context, options considered, trade-offs, and the decision rationale. This preserves knowledge and invites feedback.


### 7.1 Framework mental

```text
Antes de tomar una decisión técnica, respondé:

1. ¿QUÉ estamos decidiendo? (alcance, no te vayas por las ramas)
2. ¿POR QUÉ ahora? (urgencia, costo de no decidir)
3. ¿QUIÉN necesita opinar? (stakeholders, afectados)
4. ¿CUÁLES son las opciones? (mínimo 2, máximo 4)
5. ¿CUÁLES son los trade-offs de cada opción? (no hay opción perfecta)
6. ¿CÓMO medimos éxito? (métricas)
7. ¿CUÁNDO revisitamos? (qué nos haría cambiar de decisión)
```

### 7.2 Decisiones reversibles vs irreversibles

Jeff Bezos llama Type 1 y Type 2:

| Tipo | Característica | Ejemplo | Approach |
|:-----|:---------------|:--------|:---------|
| **Type 1 (irreversible)** | No podés volver atrás fácilmente | Cambiar de SQL Server a PostgreSQL | Múltiples reviews, RFC, PoC, stakeholders |
| **Type 2 (reversible)** | Podés volver atrás fácilmente | Elegir httpx sobre aiohttp | Decidí rápido, si no funciona, cambiá |

**Regla:** La mayoría de las decisiones técnicas son Type 2. No las sobre-analices. Decidí rápido, validá, ajustá.

---

## 8. 🤲 Delegación

📖 **In English:** Delegation is not dumping work. It's assigning ownership with clear expectations, providing resources, and trusting the person to deliver. Follow up without micromanaging.


### 8.1 Qué delegar y qué NO

| ✅ Delegá | ❌ No delegues |
|:----------|:---------------|
| Features medianos con specs claras | Decisiones de arquitectura críticas |
| Bugs con scope limitado | Crisis / incidentes SEV1 |
| Code review de PRs no críticos | Comunicación con stakeholders clave |
| Onboarding de nuevos miembros | Mentoring 1:1 del primer mes |
| Documentación de features existentes | Diseño de sistemas nuevos |

### 8.2 Cómo delegar efectivamente

1. **Definí el resultado esperado**, no el cómo
2. **Dá contexto**, no solo tareas ("necesitamos esto porque…")
3. **Acordá checkpoints** ("traeme un draft el miércoles, lo revisamos")
4. **Resistí la tentación de hacerlo vos** (aunque sea más rápido)

---

## 9. 📅 Reuniones Efectivas

📖 **In English:** Effective meetings have: a clear agenda, the right attendees, a timebox, and a decision or action item as the output. Cancel meetings that don't need to happen.


### 9.1 Tipos de reuniones

| Tipo | Formato | Quién | Frecuencia |
|:-----|:--------|:------|:-----------|
| **Daily** | 15 min, 3 preguntas: qué hice, qué voy a hacer, blockers | Equipo | Diaria |
| **Planning** | 1h, definir stories del sprint | Equipo + PO | Quincenal |
| **Retro** | 1h, qué funcionó, qué mejorar, acciones | Equipo | Quincenal |
| **1:1** | 30 min, no solo status: growth, concerns, feedback | Manager ↔ report | Semanal |
| **Design Review** | 45 min, RFC o ADR presentado para feedback | Equipo + invitados | Ad-hoc |

### 9.2 Reglas para no perder tiempo

- **Toda reunión necesita agenda.** Sin agenda, no vayas.
- **Toda reunión necesita un facilitador.** Alguien que mantenga el foco.
- **Si no tenés nada que aportar, no vayas.** "Optional" significa "no vayas si no es relevante".
- **Terminá 5 min antes.** Regala 5 minutos de vida a todos.

---

## 10. 🎯 En la entrevista

### Preguntas típicas de liderazgo

| Pregunta | Lo que evalúa |
|:---------|:--------------|
| "Contame cómo revisás código en tu equipo" | Si tenés un proceso definido o improvisás |
| "¿Cómo manejás que un junior te traiga código que no cumple los estándares?" | Mentoring + comunicación |
| "¿Cómo hacés cuando otro senior quiere una solución y vos otra?" | Manejo de conflictos + influencia |
| "¿Cómo estimás proyectos grandes?" | Planning + risk management |
| "¿Cómo hacés cuando un stakeholder pide algo imposible para ayer?" | Stakeholder management + decir "no" |
| "¿Cómo delegás trabajo?" | Delegación + confianza |
| "¿Cómo sabés si estás construyendo lo correcto?" | Toma de decisiones + criterio |

---

*Teoría complementaria al plan Senior. Practicá cada concepto con los ejercicios del plan.*

---

## 📖 Technical English — Key Vocabulary

| English | Spanish | Context |
|---------|---------|---------|
| mentoring | mentoría | mentoring junior developers |
| code review | revisión de código | code review best practices |
| stakeholder | interesado / parte interesada | stakeholder communication |
| influence | influencia | influence without authority |
| delegation | delegación | task delegation |
| feedback | retroalimentación | giving constructive feedback |
| ownership | responsabilidad / dueño | taking ownership of a project |
| trade-off | compensación | technical trade-off decision |
