# 📐 Ejercicio 21 — Escribir ADRs

> **Nivel 2-3 | Semana 17**
> **Temas:** Technical Writing, ADRs, Toma de Decisiones
> **Teoría relacionada:** `teoria/16-technical-writing.md` (sección 1)

---

## 🎯 Objetivo


📖 **In English:** Write an ADR for choosing between Playwright and httpx. Include context, options, decision rationale, trade-offs, consequences.

Practicar escribir Architecture Decision Records (ADRs) de calidad Senior.

## 📝 Consigna

### Parte 1: Escribí 3 ADRs (45 min cada uno)

Elegí **tres decisiones técnicas** de tu proyecto actual o de un proyecto que conozcas bien. Si no tenés un proyecto real, usá el contexto del scraper.

#### ADR #1: Elección de tecnología

Tema: **Elegir httpx vs aiohttp vs requests** para el scraper distribuido.

Template (rellenar):

```markdown
# ADR-001: Elección de cliente HTTP para scraper distribuido

## Contexto
Necesitamos un cliente HTTP para un scraper que procesará 2M URLs/día.
Requisitos: async, retry automático, soporte de HTTP/2, timeout configurable.

## Opciones Consideradas
- requests: síncrono, no async. Familiar pero no escala para 2M URLs/día.
- aiohttp: async, maduro, pero API compleja y errores confusos.
- httpx: async, API similar a requests, HTTP/2 soportado.

## Decisión
Elegimos httpx porque:
1. API familiar (misma interface que requests)
2. Async nativo
3. HTTP/2 soportado
4. Mejor documentación que aiohttp

## Consecuencias
+ Curva de aprendizaje baja
+ Async out-of-the-box
- Menos maduro que aiohttp (pero suficiente para scraping)
```

#### ADR #2: Arquitectura

Tema: **Kafka vs Redis Queue vs asyncio.gather** como message broker del scraper.

Completá con: contexto del scraper (persistencia necesaria, volumen, backpressure), opciones (Kafka, Redis Queue, asyncio.gather), decisión con criterios, consecuencias.

#### ADR #3: Proceso

Tema: **Feature flags vs branching** para estrategia de releases.

Completá con: contexto (equipo de 5 devs, deploy a K8s, CI/CD con GitHub Actions), opciones (Git Flow, Trunk-based + feature flags, release branches), decisión, consecuencias.

### Parte 2: Review de ADRs (30 min)

Intercambiá tus ADRs con un colega (o revisalos vos mismo después de 1 semana). Evaluá:

| Criterio | ✅ Bueno | ❌ Malo |
|:---------|:---------|:--------|
| **Contexto** | Cualquier dev nuevo lo entiende | Asume conocimiento del lector |
| **Opciones** | 3+ opciones con pros/cons | Solo 1 opción o "la obvia" |
| **Decisión** | Criterios explícitos (trade-offs) | "Elegimos X porque sí" |
| **Consecuencias** | Positivas y negativas | Solo positivas |

**Re-escribí** los ADRs basado en tu review.

### Parte 3: Escribí un RFC (1 hora)

Escribí un RFC para un cambio **grande** en tu proyecto actual. Tema sugerido:

- "Migrar scrapers de SQL Server a PostgreSQL"
- "Implementar Kafka como message broker central"
- "Migrar deploys de Docker Compose a K8s"

Usá el template de `teoria/16-technical-writing.md` sección 2.

## ✅ Criterios de aceptación

- [ ] 3 ADRs escritos (tecnología, arquitectura, proceso)
- [ ] Cada ADR tiene 3+ opciones consideradas
- [ ] Cada ADR menciona trade-offs (consecuencias positivas y negativas)
- [ ] ADRs auto-revisados y corregidos
- [ ] 1 RFC escrito (completo, con riesgos, timeline, migration plan)

---

> 💬 **Narrate in English:** Describe each step aloud while coding.
> *"First I set up the configuration, then I process the data..."*

