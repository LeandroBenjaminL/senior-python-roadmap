# 🏆 Ejercicio 24 — Mock Interview: Full Loop (Senior)

> **Nivel 3 | Semana 23**
> **Temas:** Mock Interview Completo, Algorithm + System Design + Behavioral
> **Teoría relacionada:** `teoria/12-system-design.md`, `teoria/14-behavioral-interview.md`, `teoria/17-algorithms-interview.md`

---

## 🎯 Objetivo


📖 **In English:** Simulate a complete Senior interview: algorithms + system design + behavioral. Record and evaluate your performance.

Simular un **proceso de entrevista Senior completo**: 45 min de algoritmos, 45 min de system design, 45 min de behavioral.

## 📝 Consigna

### Setup

- **Duración total:** ~2.5 horas (con pausas de 10 min entre rondas)
- **Grabación:** Grabá CADA ronda por separado
- **Sin ayuda:** Nada de googlear, revisar apuntes, ni pausar
- **Timer estricto:** No te pases del tiempo asignado

---

### Ronda 1: Algoritmos (45 min)

**Problema 1 (20 min):** LRU Cache

```python
# Implementá un LRU Cache con get() y put() en O(1)
class LRUCache:
    def __init__(self, capacity: int): ...
    def get(self, key: int) -> int: ...
    def put(self, key: int, value: int) -> None: ...
```

**Lo que evalúa un Senior:**

- ¿Usa OrderedDict, dict+list, o dict+doubly linked list?
- ¿Por qué eligió esa estructura?
- ¿Edge cases: capacity=0, get de key inexistente, actualizar key existente?
- ¿Time/space complexity?

**Problema 2 (25 min):** Number of Islands + follow-up

```python
# Dada una grid de '1's (tierra) y '0's (agua), contá el número de islas.
def num_islands(grid: list[list[str]]) -> int: ...

# Follow-up: ¿Y si la grid es tan grande que no entra en memoria?
```

**Lo que evalúa:**

- BFS vs DFS? ¿Por qué?
- ¿Modifica la grid original o usa visited set?
- Follow-up: procesamiento por chunks, external memory, map-reduce
- Edge cases: grid vacía, 1x1, toda agua, toda tierra

---

### Ronda 2: System Design (45 min)

**Problema:** Diseñá un **sistema de notificaciones** que pueda enviar:

- Emails, SMS, push notifications
- A 10M usuarios
- Con latencia < 1 min para notificaciones críticas
- Con tracking de entregas

**Framework de 7 pasos:**

| Paso | Tiempo | Lo que no te olvides |
|:-----|:------:|:---------------------|
| Requerimientos | 3 min | Preguntá: tipos de notif, volumen, latencia esperada, persistencia |
| Escala | 3 min | QPS, storage, bandwidth para cada tipo |
| Data model | 5 min | Users, notifications, templates, delivery status |
| API | 3 min | POST /notify, GET /status/{id}, Webhook para delivery |
| Architecture | 10 min | Componentes, colas, workers, template engine, provider abstraction |
| Deep dive | 15 min | Cómo garantizás delivery? Dead letter queue? Retry policy? Dedup? |
| Trade-offs | 5 min | Cola única vs cola por tipo? Provider failover? |

---

### Ronda 3: Behavioral (45 min)

**Preguntas (respondé cada una en 3-5 min):**

1. "Contame de un proyecto complejo que lideraste."
   - Tu turno: elegí tu mejor historia STAR

2. "¿Cómo manejaste un desacuerdo técnico con un colega?"
   - Tu turno: conflicto técnico

3. "Contame de un incidente de producción que resolviste."
   - Tu turno: incident response

4. "¿Cómo mentoreás a desarrolladores más juniors?"
   - Tu turno: mentoring

5. "¿Cuál fue tu error más grande y qué aprendiste?"
   - Tu turno: error + aprendizaje

6. "¿Dónde te ves en 3 años?"
   - Tu turno: plan de carrera

---

### Post-Mock: Evaluación (30 min)

Volve a ver las 3 grabaciones y evaluá:

#### Ronda 1: Algoritmos

| Criterio | ✅ | 🟡 | ❌ |
|:---------|:-:|:-:|:-:|
| Comunicación en voz alta | ☐ | ☐ | ☐ |
| Trade-offs mencionados | ☐ | ☐ | ☐ |
| Edge cases cubiertos | ☐ | ☐ | ☐ |
| Time/space complexity | ☐ | ☐ | ☐ |
| Follow-up resuelto | ☐ | ☐ | ☐ |

#### Ronda 2: System Design

| Criterio | ✅ | 🟡 | ❌ |
|:---------|:-:|:-:|:-:|
| Preguntó constraints | ☐ | ☐ | ☐ |
| Estimó escala | ☐ | ☐ | ☐ |
| Data model + API | ☐ | ☐ | ☐ |
| Arquitectura clara | ☐ | ☐ | ☐ |
| Deep dive en trade-offs | ☐ | ☐ | ☐ |
| Failure modes considerados | ☐ | ☐ | ☐ |

#### Ronda 3: Behavioral

| Criterio | ✅ | 🟡 | ❌ |
|:---------|:-:|:-:|:-:|
| Resultado cuantificable | ☐ | ☐ | ☐ |
| Alternativas mencionadas | ☐ | ☐ | ☐ |
| Aprendizaje incluido | ☐ | ☐ | ☐ |
| Duración 2-3 min | ☐ | ☐ | ☐ |
| Sonó natural (no leído) | ☐ | ☐ | ☐ |

### Plan de acción post-mock

Basado en tu evaluación, respondé:

```
Mis gaps principales:
1. ...
2. ...
3. ...

Voy a mejorar así:
1. ...
2. ...
3. ...

Próximo mock: [fecha]
```

## ✅ Criterios de aceptación

- [ ] Ronda 1: Algoritmos completa (45 min)
- [ ] Ronda 2: System Design completa (45 min)
- [ ] Ronda 3: Behavioral completa (45 min)
- [ ] Todo grabado
- [ ] Auto-evaluación de las 3 rondas
- [ ] Plan de mejora escrito
- [ ] Próximo mock programado

## 💡 Ayuda

**Si no tenés con quién hacer el mock:**

- Hacelo solo con timer y grabación
- Mejor que no hacerlo
- Ideal: intercambiá mocks con un amigo (vos le tomás a él y viceversa)

**Plataformas para mocks con otras personas:**

- [Pramp](https://www.pramp.com) — gratis
- [Interviewing.io](https://interviewing.io) — anónimo
- [Meetup groups](https://www.meetup.com) — grupos de mock interviews locales

---

> 💬 **Narrate in English:** Describe each step aloud while coding.
> *"First I set up the configuration, then I process the data..."*

