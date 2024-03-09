# 🎤 Ejercicio 23 — Mock Interview: System Design

> **Nivel 3 | Semana 22**
> **Temas:** Mock Interview, System Design
> **Teoría relacionada:** `teoria/12-system-design.md`

---

## 🎯 Objetivo


📖 **In English:** Simulate a 45-min system design interview. Go through the 7-step framework, draw architecture, discuss trade-offs.

Simular una ronda de **System Design** de una entrevista Senior real. 45 minutos cronometrados, grabados, con auto-evaluación posterior.

## 📝 Consigna

### Setup

- **Timer:** 45 minutos exactos
- **Grabación:** Grabate en video (celular, laptop, lo que tengas)
- **Sin ayuda:** No pausas, no googlees, no revises teoría
- **Audiencia imaginaria:** Asumí que el entrevistador es un Senior Engineer de otra empresa

### Problema

> **"Diseñá un sistema de scraping web distribuido que procese 10M URLs por día de 500 fuentes diferentes. Los datos scrapeados deben estar disponibles para consulta vía API con latencia < 200ms."**

### Framework de 7 pasos (seguí los tiempos)

| Paso | Tiempo | Checklist |
|:-----|:------:|:----------|
| **1. Requerimientos** | 3 min | ☐ Preguntaste sobre volumen, fuentes, latencia, disponibilidad |
| **2. Estimar escala** | 2 min | ☐ QPS, storage/día, bandwidth, cache size |
| **3. Data model** | 3 min | ☐ Entidades, relaciones, índices, storage por tipo |
| **4. API** | 2 min | ☐ Endpoints, métodos, parámetros, status codes |
| **5. High-level architecture** | 10 min | ☐ Componentes, flujo, diagrama (ASCII), cómo se comunican |
| **6. Deep dive** | 20 min | ☐ 2-3 componentes en profundidad (sharding, rate limiting, error handling) |
| **7. Trade-offs** | 5 min | ☐ Alternativas, lo que ganaste, lo que sacrificaste, qué revisitarias |

### Después del mock

**Auto-evaluación (30 min):**

Volve a ver tu grabación y evaluá cada paso:

| Criterio | ✅ Lo hice | 🟡 A medias | ❌ No lo hice |
|:---------|:----------:|:-----------:|:------------:|
| Pregunté constraints antes de diseñar | ☐ | ☐ | ☐ |
| Estimé escala (QPS, storage) | ☐ | ☐ | ☐ |
| Diseñé data model | ☐ | ☐ | ☐ |
| Mencioné CAP theorem y consistency | ☐ | ☐ | ☐ |
| Consideré sharding / partitioning | ☐ | ☐ | ☐ |
| Consideré caching + invalidation | ☐ | ☐ | ☐ |
| Consideré failure modes | ☐ | ☐ | ☐ |
| Mencioné trade-offs al final | ☐ | ☐ | ☐ |
| Comunicación clara en voz alta | ☐ | ☐ | ☐ |
| Sin silencios largos (> 10s) | ☐ | ☐ | ☐ |

**Identificá tus gaps:**

- ¿Qué paso te llevó más tiempo?
- ¿Dónde trabaste / no supiste qué decir?
- ¿Qué concepto técnico te faltó?

**Plan de mejora:**

- [ ] Repetir este mismo mock en 1 semana
- [ ] Estudiar los conceptos débiles
- [ ] Hacer al menos 3 mocks más con otros problemas

### Más problemas para practicar

Después de este mock, repetí el proceso con:

1. **Diseñar un web crawler** — similar pero enfocado en descubrimiento de URLs
2. **Diseñar un rate limiter distribuido** — enfocado en consistencia y baja latencia
3. **Diseñar un data pipeline** — enfocado en ETL/ELT y orquestación
4. **Diseñar un URL shortener** — el clásico de system design
5. **Diseñar un sistema de logging distribuido** — similar a Loki

## ✅ Criterios de aceptación

- [ ] Mock grabado (45 min)
- [ ] Framework de 7 pasos seguido
- [ ] Auto-evaluación completada
- [ ] Gaps identificados
- [ ] Plan de mejora definido
- [ ] Al menos 3 mocks más programados

## 💡 Recursos

- [System Design Primer](https://github.com/donnemartin/system-design-primer)
- [Pramp](https://www.pramp.com) — mock interviews gratis con otras personas
- [Interviewing.io](https://interviewing.io) — mock interviews anónimas

---

> 💬 **Narrate in English:** Describe each step aloud while coding.
> *"First I set up the configuration, then I process the data..."*

