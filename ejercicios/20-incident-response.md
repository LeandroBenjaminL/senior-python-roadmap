# 🚨 Ejercicio 20 — Simulación de Incidente

> **Nivel 2-3 | Semana 20**
> **Temas:** Incident Response, Post-mortem, SLOs
> **Teoría relacionada:** `teoria/15-operations-security.md` (secciones 1-4)

---

## 🎯 Objetivo


📖 **In English:** Simulate a production incident response. Write the timeline, post-mortem analysis, and preventive actions. Practice communication.

Simular la respuesta a un incidente de producción: triage, mitigación, resolución, y post-mortem.

## 📝 Consigna

### Escenario

Son las 3:15 AM de un sábado. Te suena el celular: alerta de PagerDuty.

**Alerta:** `SCRAPE_SUCCESS_RATE < 80%` (SLO es 99%). El dashboard muestra que la tasa de éxito cayó de 99.2% a 65% en los últimos 30 minutos. 500K URLs están encoladas sin procesar.

El equipo de infra está de guardia pero no hay nadie más de tu equipo disponible.

### Paso 1: Triage (5 min — respondé en voz alta, grabate)

```text
Respondé:
1. ¿Qué tan grave es? (SEV?)
2. ¿Qué checkeás primero?
3. ¿A quién contactás?
4. ¿Primera hipótesis de causa?
```

### Paso 2: Investigación (15 min)

Revisaste los dashboards y logs. Encontraste:

- **Todos los scrapers** están fallando, no solo uno
- El último deploy fue hace 2 horas (viernes 1 AM): un cambio en el **coordinator** que distribuye URLs
- El coordinator muestra errores de conexión a **Kafka**
- Kafka responde OK al healthcheck
- Los logs del coordinator muestran: `TimeoutError: Kafka connection refused (localhost:9092)`

**¿Cuál es tu hipótesis?** ¿Qué más investigás?

### Paso 3: Mitigación (10 min)

**Respondé:**

1. ¿Cuál es la acción más rápida para restaurar el servicio?
2. ¿Cuánto tiempo estimás que tome?
3. ¿Comunicás algo a stakeholders? ¿Qué y cómo?

### Paso 4: Resolución (15 min)

Descubriste la causa raíz: el deploy del coordinator cambió la configuración de `KAFKA_BOOTSTRAP_SERVERS` de `kafka:9092` (DNS interno) a `localhost:9092`. El coordinator corre en un container diferente al de Kafka, así que `localhost` no funciona.

**Respondé:**

1. ¿Cuál es el fix?
2. ¿Qué checks agregás al CI/CD para que no vuelva a pasar?
3. ¿Qué monitoreo adicional agregás?

### Paso 5: Post-mortem (30 min)

Escribí el post-mortem completo usando este template:

```markdown
# Post-Mortem: Scraper Pipeline Caído

**Fecha:** 2026-07-08
**Duración:** X horas (03:15 - XX:XX UTC)
**SEV:** SEV?
**Impacto:** ?

## Timeline
| Hora | Evento |
|:-----|:-------|
| 03:15 | Alerta: SCRAPE_SUCCESS_RATE < 80% |
| 03:XX | ... |

## Causa Raíz (5 Whys)
1. ¿Por qué falló? → ...
2. ¿Por qué? → ...
3. ¿Por qué? → ...
4. ¿Por qué? → ...
5. ¿Por qué? → ...

## Acciones
| Acción | Dueño | Deadline |
|:-------|:------|:--------:|
| ... | ... | ... |

## Blameless
...
```

### Paso 6: SLO Review (opcional)

Dado el incidente:

- Tiempo de caída: desde el deploy (01:00) hasta la mitigación (estimá)
- SLO actual: 99.9% uptime
- Error budget restante: calculalo

**¿Violaron el SLO?** Si el error budget se agotó, ¿qué hacés?

## ✅ Criterios de aceptación

- [ ] Triage completo con SEV determination
- [ ] Hipótesis de causa documentada
- [ ] Mitigación ejecutada con tiempo estimado
- [ ] Causa raíz identificada (5 Whys)
- [ ] Fix implementado
- [ ] Post-mortem escrito (completo, blameless)
- [ ] Acciones preventivas definidas con dueños y deadlines
- [ ] SLO/Error budget evaluado

## 💡 Ayuda

**Los 5 Whys:**

```
1. El scraper falló → ¿Por qué? → Kafka connection refused
2. Kafka rebooteó? → No, el config cambió
3. ¿Por qué cambió? → Deploy del coordinator
4. ¿Por qué el deploy cambió el config? → KAFKA_BOOTSTRAP_SERVERS apuntaba a localhost
5. ¿Por qué apuntaba a localhost? → No había test de integración que validara la conexión a Kafka
```

**Acción preventiva:** Agregar healthcheck que valide que el coordinator se conecta a Kafka antes de arrancar.

---

> 💬 **Narrate in English:** Describe each step aloud while coding.
> *"First I set up the configuration, then I process the data..."*

