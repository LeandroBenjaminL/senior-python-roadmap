# 📊 Ejercicio 25 — Armá tu Brag Document

> **Nivel 2-3 | Semana 21**
> **Temas:** Career Navigation, Marca Personal, Networking
> **Teoría relacionada:** `teoria/18-career-navigation.md`

---

## 🎯 Objetivo


📖 **In English:** Create a comprehensive brag document capturing your impact, projects, and achievements for promotions and interviews.

Crear un brag document completo que capture tu impacto, proyectos, y logros. Base para promotion packets, LinkedIn, CV, y entrevistas.

## 📝 Consigna

### Paso 1: Brainstorming (1 hora)

Agarrá un documento vacío y respondé estas preguntas:

**Proyectos:**

- ¿Qué proyectos lideraste en los últimos 2 años?
- ¿Cuál fue tu rol específico en cada uno?
- ¿Qué tecnologías usaste?
- ¿Cuál fue el resultado? (números, métricas)

**Impacto técnico:**

- ¿Qué bugs complejos resolviste?
- ¿Qué mejoras de performance implementaste?
- ¿Qué refactors importantes hiciste?
- ¿Qué documentación escribiste? (ADRs, RFCs, guías)

**Impacto en equipo:**

- ¿A cuántas personas mentoreaste?
- ¿Cuántos PRs revisaste?
- ¿Qué procesos mejoraste?
- ¿Qué charlas/presentaciones diste?

**Reconocimiento:**

- ¿Qué feedback positivo recibiste?
- ¿Alguna nominación o award?
- ¿Alguna vez te pidieron opinión sobre algo importante?

### Paso 2: Cuantificá todo (1 hora)

Para cada ítem del paso 1, agregá métricas. Si no tenés el número exacto, estimá conservadoramente.

| ❌ Sin métrica | ✅ Con métrica |
|:---------------|:---------------|
| "Migré el scraper" | "Migré el scraper de requests a httpx async. Throughput: 10x (200K → 2M URLs/día)" |
| "Mejoré la performance" | "Reduje latencia p99 de 5s a 1.5s (70% mejora)" |
| "Mentoreé juniors" | "Onboarding de 3 juniors → independientes en 6 semanas (vs 12 semanas promedio)" |
| "Escribí tests" | "Agregué tests de integración con Testcontainers. Coverage: 45% → 85%. Bugs en producción: -70%" |

### Paso 3: Escribí el brag document (2 horas)

Usá este template completo:

```markdown
# Brag Document — [Tu Nombre] — [Año]

## 📋 Summary
[3-5 líneas: tu rol, stack, tipo de impacto que tenés]
"Soy Senior Python Engineer especializado en scraping distribuido,
APIs, y data pipelines. Mi impacto principal es diseñar sistemas
que procesan millones de URLs/día con alta confiabilidad, y mentorear
equipos para que escalen su impacto."

## 🏗️ Projects I Led

### [Project Name 1]
- **Qué:** [1-2 líneas]
- **Stack:** [tecnologías]
- **Mi rol:** [qué hiciste específicamente]
- **Resultado:** [métricas cuantificables]
- **Links:** [PRs, docs, ADRs relevantes]

### [Project Name 2]
...

## 📈 Impact I Had

### Code Reviews
- [N] PRs reviewed en [período]
- [N] bugs potenciales encontrados
- Feedback de peers sobre calidad de reviews

### Mentoring
- [N] personas mentoreadas
- Timeline de independencia (ej: "junior X lideró su primer feature en 2 meses")
- Material de onboarding creado

### Technical Writing
- [N] ADRs escritos (temas)
- [N] RFCs escritos (temas)
- [N] guías/documentación creada

### Process Improvements
- [Qué cambiaste, por qué, resultado]

## 🛠️ Skills I Built

### Technical
- [Skill 1] — [nivel, evidencia]
- [Skill 2] — [nivel, evidencia]

### Leadership
- [Skill 1] — [nivel, evidencia]

## 🎯 Goals for Next Period

- [ ] Goal 1 (con métrica de éxito)
- [ ] Goal 2
- [ ] Goal 3

## 💬 Feedback Received

> "[Cita textual de feedback recibido]" — [Fuente]

> "[Otra cita]" — [Fuente]
```

### Paso 4: Convertilo a LinkedIn (30 min)

Basado en tu brag document, actualizá:

**Headline:**

```
❌ "Python Developer"
✅ "Senior Python Engineer | Scraping Distribuido, System Design, Kafka"
```

**About:**

```text
❌ "Apasionado por la tecnología. Buscando nuevos desafíos."
✅ Extracto de tu summary del brag document.
Ej: "Diseño y construyo sistemas de scraping distribuido que procesan
2M URLs/día con 99.5% de tasa de éxito. Me especializo en Python,
Kafka, FastAPI, y Kubernetes. También me apasiona mentorear equipos
y escribir documentación técnica clara."
```

**Experience:**
Cada entry debe tener:

- Logros con números (del brag document)
- Tecnologías usadas
- Links a proyectos, ADRs, o dashboards si aplica

### Paso 5: Habito semanal (ongoing)

Agregá al brag document CADA SEMANA:

```markdown
## Semana [N] — Logs

### Proyectos
- [ ] Avance en proyecto X: ...

### Aprendizajes
- [ ] Aprendí [concepto técnico]
- [ ] Descubrí [bug interesante / patrón]

### Impacto
- [ ] Reviews hechos: [N]
- [ ] Bugs encontrados: [N]
- [ ] Docs escritas: [N]
```

## ✅ Criterios de aceptación

- [ ] Brag document escrito (mínimo 10 proyectos/logros)
- [ ] Cada logro tiene métrica cuantificable
- [ ] LinkedIn headline actualizado
- [ ] LinkedIn about section actualizado
- [ ] Cada experiencia de LinkedIn tiene logros con números
- [ ] Hábito semanal configurado (recordatorio en calendario)

---

> 💬 **Narrate in English:** Describe each step aloud while coding.
> *"First I set up the configuration, then I process the data..."*

