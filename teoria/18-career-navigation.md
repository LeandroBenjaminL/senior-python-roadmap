# 🚀 Career Navigation & Marca Personal

> Ser Senior también es saber mostrarlo. No alcanza con ser bueno — tenés que comunicar tu impacto, construir tu marca, y navegar tu carrera activamente.
>
> **Peso en entrevista:** 🟢 Bajo directo, pero determina si te llegan las oportunidades.

---

## 📖 Tabla de contenidos

| # | Sección | Qué te llevás |
|---|---------|---------------|
| 1 | Brag Document | Cómo documentar tu impacto |
| 2 | Promotion Packets | Cómo armar tu caso de promoción |
| 3 | LinkedIn & Marca Personal | Cómo posicionarte |
| 4 | Networking | Cómo construir tu red |
| 5 | Entrevistas | Cómo manejarte en el proceso |
| 6 | Negociación | Cómo negociar ofertas |
| 7 | Plan de carrera | Dónde querés estar en 1, 3, 5 años |

---

## 1. 📄 Brag Document

📖 **In English:** A brag document tracks your accomplishments, impact, and skills. Update it weekly. Use it for performance reviews, promotion packets, and resume updates. It prevents forgetting your own achievements.


### Qué es

Un documento vivo donde registrás tus logros, proyectos, impacto. Sirve para:

- Reviews de performance
- Promotion packets
- Actualizar LinkedIn/CV
- No olvidar lo que hiciste (el sesgo de recencia te hace acordar solo lo último)

### Template

```markdown
# My Brag Document — 2026

## Projects I Led

### [Project Name] — Scraper Platform Migration
- **Qué:** Migré el scraper de requests síncrono a httpx async + Kafka
- **Impacto:** 10x throughput (200K → 2M URLs/día)
- **Métricas:** 99.5% tasa de éxito, 0 incidentes en 3 meses
- **Mi rol:** Diseñé la arquitectura, implementé el core, code-reviewé PRs
- **Tecnologías:** Python, asyncio, httpx, Kafka, Docker, K8s

### [Project Name] — Testing Infrastructure
- **Qué:** Implementé tests de integración con Testcontainers + Hypothesis
- **Impacto:** +40% coverage, bugs en producción -60%
- **Mi rol:** Setup de infra de testing, escribí tests core, mentoreé al equipo

## Impact I Had

### Code Reviews
- 50+ PRs reviewed este trimestre
- ~20 bugs potenciales encontrados antes de llegar a producción
- 3 juniors que mejoraron su calidad de código significativamente

### Mentoring
- Onboarding de 2 juniors → independientes en 2 meses
- 4 sessions de pair programming sobre asyncio
- Creé guía de "Cómo hacer code review" para el equipo

### Documentation
- 3 ADRs escritos (arquitectura, testing, deployment)
- 1 RFC para migración a Kafka
- README + docs de onboarding

## Skills I Built
- **System Design:** Diseñé scraper distribuido con Kafka + workers
- **Leadership:** Organicé el refactor del scraper legacy, 5 personas
- **Testing:** Testcontainers, Hypothesis, property-based testing
- **Operations:** Prometheus + Grafana dashboards, alertas

## Goals for Next Quarter
- [ ] Aprender Kafka en profundidad (partitions, consumer groups, exactly-once)
- [ ] Dar una charla interna sobre system design para scrapers
- [ ] Mentor 1 junior adicional
- [ ] Obtener Prometheus Certified Associate (opcional)

## Feedback Received
- "Excelente trabajo en la migración del scraper" — TL
- "Tus code reviews son los más detallados del equipo" — Peer
- "Gracias por el onboarding, aprendí mucho en 2 semanas" — Junior
```

### Cuándo actualizarlo

| Frecuencia | Qué agregar |
|:-----------|:------------|
| **Semanal** | Logros pequeños, bugs interesantes, PRs importantes |
| **Mensual** | Proyectos completados, mentoring sessions, docs escritas |
| **Trimestral** | Revisión general, métricas de impacto, feedback recibido |

---

## 2. 📋 Promotion Packets

📖 **In English:** Promotion packets make the case for your promotion. Structure: summary, key contributions (with quantified impact), artifacts (PRs, ADRs), and peer feedback. Start preparing 6 months before your review cycle.


### La estructura que Google/Meta/Amazon esperan

```markdown
## Promotion Case: Software Engineer II → Senior

### Summary
[3-5 líneas: qué hiciste, por qué es nivel Senior, impacto cuantificado]

### Key Contributions

#### 1. [Contribution Title] — Technical Leadership
- **Qué hice:** [1-2 párrafos]
- **Por qué es nivel Senior:** [mencioná alcance, ambigüedad, trade-offs]
- **Impacto:** [métricas concretas]
- **Links:** [PRs, docs, ADRs relevantes]

#### 2. [Contribution Title] — Mentoring & Impact
- **Qué hice:** [1-2 párrafos]
- **Por qué es nivel Senior:** [multiplicás tu impacto a través de otros]
- **Impacto:** [métricas de crecimiento del equipo]

#### 3. [Contribution Title] — Operational Excellence
- **Qué hice:** [1-2 párrafos]
- **Por qué es nivel Senior:** [pensaste en operaciones, no solo código]
- **Impacto:** [reducción de incidents, mejora de SLOs]

### Artifacts
- ADR-001: Scraper Architecture Decision
- RFC-002: Kafka Migration Proposal
- Link a dashboard de Grafana con métricas
- Link a post-mortem de incidente manejado

### Peer Feedback
[3-5 quotes de peers, managers, reports]
```

### Lo que un Senior SABE

> **No esperes a que te digan "armá tu promotion packet".** Empezá hoy. Tu brag document es la base. Después solo tenés que formatearlo.

---

## 3. 💼 LinkedIn & Marca Personal

📖 **In English:** A strong LinkedIn profile has: a professional photo, a headline with your value proposition, quantified achievements in each role, and regular content sharing (learnings, projects, opinions).


### Lo que NO funciona

```text
❌ "Apasionado por la tecnología. Buscando nuevos desafíos."
❌ Lista interminable de tecnologías sin contexto
❌ Sin logros cuantificables
❌ Sin foto de perfil o foto genérica
```

### Lo que SÍ funciona

```text
✅ "Senior Python Engineer | System Design, Distributed Scraping, Kafka"
✅ Logros con números: "Migré scraper legacy de 200K a 2M URLs/día (+10x)"
✅ "Authored 3 ADRs on Kafka migration and scraper architecture"
✅ Foto profesional, banner personalizado
✅ Recomendaciones de colegas y managers
```

### Content strategy

| Tipo de post | Frecuencia | Ejemplo |
|:-------------|:----------:|:--------|
| **Aprendizaje** | 1/semana | "Aprendí que Kafka consumer groups no rebalancean bien cuando..." |
| **Logro** | 1/mes | "Completé la migración del scraper. 10x throughput. Esto fue lo que funcionó..." |
| **Tutorial** | 1/mes | "Cómo configurar Testcontainers para SQL Server en 5 minutos" |
| **Opinión** | 1/mes | "Por qué prefiero ADRs sobre documentación tradicional" |
| **Repost** | 1/semana | Compartí algo interesante con tu opinión |

---

## 4. 🤝 Networking

📖 **In English:** Build your network through meetups, conferences, LinkedIn, and open-source contributions. Give before you ask. Share knowledge freely. Nurture relationships consistently, not just when you need something.


### Dónde construir tu red

| Lugar | Tipo de conexiones | Frecuencia |
|:------|:-------------------|:----------:|
| **Meetups locales** | Devs de tu ciudad, empresas locales | 1/mes |
| **Conferencias** | Expertos, recruiters, empresas grandes | 1-2/año |
| **LinkedIn** | Reclutadores, peers, managers | Diario |
| **GitHub** | Contributors de proyectos open source | Semanal |
| **Slack/Discord communities** | Devs del mismo stack | Semanal |
| **Twitter** | Thought leaders, empresas tech | Diario |

### Cómo pedir recomendaciones

```text
❌ "Hola, te puedo pedir una recomendación en LinkedIn?"
  (genérico, suena a spam)

✅ "Hola [Nombre], trabajamos juntos en el proyecto [X] donde lideré la migración
   del scraper. Si te parece bien, me gustaría pedirte una recomendación en LinkedIn
   sobre mi rol en ese proyecto. Te mando un draft breve para que sea fácil.
   ¡Gracias!"
```

---

## 5. 🎯 Entrevistas

📖 **In English:** Navigate the interview process: prepare your pitch, research the company, practice with mocks, ask insightful questions, and follow up with thank-you notes. Each round has different evaluation criteria.


### Cómo manejarte en el proceso

| Fase | Qué hacer |
|:-----|:----------|
| **Reclutador inicial** | Prepará tu pitch de 30 segundos. Preguntá sobre el proceso, timeline, equipo |
| **Take-home** | Documentá decisiones, trade-offs, cómo testearías. No solo código |
| **Coding** | Comunicación en voz alta, edge cases, trade-offs (ver teoría 17) |
| **System Design** | Framework de 7 pasos (ver teoría 12) |
| **Behavioral** | 10 historias STAR preparadas (ver teoría 14) |
| **Hiring Manager** | Preguntá sobre equipo, desafíos, expectativas del rol |
| **Debrief / Expectativas** | Preguntá qué evaluaron, cuáles son los próximos pasos |
| **Negociación** | Nunca des el primer número. Preguntá "¿cuál es el rango para este rol?" |

### Preguntas para hacerle AL entrevistador

```markdown
Al hiring manager:
- "¿Cuál es el desafío técnico más grande que enfrenta el equipo hoy?"
- "¿Cómo describirías la cultura de ingeniería?"
- "¿Qué expectativas tenés para esta posición en los primeros 3 meses?"

Al technical interviewer:
- "¿Cómo manejan los incidentes? ¿Tienen on-call?"
- "¿Cuál es el stack y por qué eligieron esas tecnologías?"
- "¿Cómo hacen code review?"

Al reclutador:
- "¿Cuál es el proceso de entrevista y el timeline estimado?"
- "¿Cuál es el rango salarial para este rol?"
```

---

## 6. 💰 Negociación

📖 **In English:** Negotiate from a position of information: know your market value (levels.fyi), have alternatives (other offers or BATNA), negotiate the full package (base + bonus + equity), and never give the first number.


### Reglas de oro

1. **Nunca des el primer número.** "¿Cuál es el rango para este rol?"
2. **Tené BATNA (Best Alternative to Negotiated Agreement).** Si no te gusta la oferta, ¿tenés otra oferta? ¿Podés seguir en tu laburo actual?
3. **Negociá el paquete completo.** Sueldo base + bonus + equity + beneficios.
4. **Usá data.** levels.fyi, Glassdoor, Blind.
5. **No mientas.** No digas "tengo otra oferta" si no es cierto.

### Script de negociación

```text
"Gracias por la oferta. Estoy muy entusiasmado con el rol y el equipo.
Basado en mi experiencia (X años, Y logros) y el mercado (data de levels.fyi),
estaba esperando un rango de [Z - Z+20K].

¿Hay flexibilidad en el base? Alternativamente, ¿podemos ajustar el bono
o el equity para cerrar la brecha?"

[Silencio. Dejá que hable primero.]
```

---

## 7. 🗺️ Plan de carrera

📖 **In English:** Plan your career in 1/3/5 year horizons. 1 year: master your current role. 3 years: Staff Engineer or Tech Lead. 5 years: Principal Engineer or Architect. Revisit and adjust annually.


### Dónde querés estar

```text
1 año: Senior Engineer en el stack target. System Design sólido, liderando
        decisiones técnicas del equipo.

3 años: Staff Engineer o Tech Lead. Arquitectura de sistemas, mentoring de
         múltiples seniors, influencia cross-team.

5 años: Principal Engineer o Architect. Definición de estrategia técnica,
         sistemas a nivel empresa, liderazgo de comunidades técnicas internas.
```

### Hitos medibles

| Timeline | Hito |
|:---------|:-----|
| **3 meses** | Terminar el plan de 24 semanas |
| **6 meses** | Primera posición Senior (cambio de laburo o promoción) |
| **1 año** | Liderar un proyecto cross-team |
| **2 años** | Dar una charla técnica en una conferencia/meetup |
| **3 años** | Staff Engineer o Tech Lead |

---

*Teoría complementaria al plan Senior. Tu carrera no se construye sola — la navegás activamente.*

---

## 📖 Technical English — Key Vocabulary

| English | Spanish | Context |
|---------|---------|---------|
| promotion | ascenso | promotion to Senior Engineer |
| brag document | documento de logros | documenting your impact |
| networking | creación de redes | professional networking |
| negotiation | negociación | salary negotiation |
| personal brand | marca personal | building your technical brand |
| career path | trayectoria profesional | career growth planning |
| portfolio | portafolio | technical portfolio |
| interview | entrevista | interview preparation strategy |
