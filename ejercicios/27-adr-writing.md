# 📝 Ejercicio: Escribir un Architecture Decision Record (ADR)

> **Tipo:** Documentación de Decisión Técnica
> **Duración estimada:** 25-35 minutos
> **Objetivo:** Documentar una decisión técnica con contexto, opciones consideradas, trade-offs, y justificación

---

## 📋 Consigna

Te dan el siguiente contexto. Tu tarea es escribir un ADR que documente la decisión. Usá el template de ADR de la teoría de Trade-off Analysis.

**Contexto:**

```
El scraper actual de boletines oficiales funciona como un script Python
monolítico que se ejecuta cada 6 horas vía CronJob de Kubernetes.
Procesa 15 fuentes secuencialmente.

Problemas actuales:
- Si una fuente falla, las siguientes se retrasan
- Agregar una nueva fuente requiere modificar el código principal
- No hay visibilidad de qué fuente está procesando ni cuánto tarda
- Escalar a más fuentes empeora el problema (más tiempo secuencial)

Se te pide rediseñar la arquitectura para:
1. Aislar fuentes (una fuente fallando no afecta a las otras)
2. Agregar nuevas fuentes sin modificar código existente
3. Tener visibilidad del progreso (métricas, logs)
4. Escalar a 50+ fuentes en el futuro
```

Decidiste usar una **arquitectura basada en workers por fuente**:

- Cada fuente tiene su propio worker independiente
- Los workers se ejecutan en paralelo
- Cada worker es un container independiente
- Un orquestador (K8s Job) lanza todos los workers simultáneamente
- Los workers reportan estado a una tabla centralizada

---

## 📝 Tu tarea

Escribí el ADR que justifica esta decisión. Incluí:

1. **Contexto** (el problema)
2. **Opciones consideradas** (mínimo 2-3)
3. **Decisión** (la elegida)
4. **Trade-offs** (qué ganás y qué sacrificás)
5. **Consecuencias** (qué implica para el equipo y la operación)
6. **Cuándo revisitamos** (qué condiciones harían cambiar la decisión)

---

## 🧠 Posible resolución

Cuando termines tu ADR, comparalo con este ejemplo.

<details>
<summary>📋 ADR de ejemplo</summary>

```markdown
# ADR-002: Workers independientes por fuente

## Contexto
El scraper actual procesa 15 fuentes secuencialmente en un solo script.
Esto causa:
- Una fuente lenta o fallida retrasa todas las demás
- Agregar fuentes requiere modificar el código existente
- Sin visibilidad de progreso por fuente
- No escala más allá de ~20 fuentes

Necesitamos una arquitectura que aísle fuentes, permita escalar a 50+,
y dé visibilidad del estado de cada fuente.

## Opciones consideradas

### Opción A — Workers independientes por fuente (elegida)
Cada fuente ejecuta su propio worker como un container independiente.
Un K8s Job lanza N workers en paralelo. Cada worker reporta estado
a una tabla compartida de estado.

### Opción B — Pool de workers con cola
Un pool de N workers genéricos consume URLs de una cola (Redis/Kafka).
Cada worker puede procesar cualquier fuente.

### Opción C — Monolito mejorado
El script actual con mejoras: procesamiento paralelo interno (asyncio),
mejor logging, y configuración externalizada.

## Decisión
Elegimos la Opción A: workers independientes por fuente.

## Trade-offs

**Ganamos:**
- Aislamiento total: una fuente fallando no afecta a las otras
- Escalabilidad horizontal: más fuentes = más workers en paralelo
- Despliegue independiente: cada worker puede tener su propia imagen
- Observabilidad: métricas por fuente (Prometheus + Grafana)
- Testing: cada worker se testea independientemente

**Sacrificamos:**
- Mayor uso de recursos (cada worker es un container completo)
- Mayor complejidad operativa (N workers = N containers que monitorear)
- Sin balanceo de carga dinámico (workers fijos por fuente)
- Más overhead de orquestación (lanzar N Jobs simultáneos)

**Mitigaciones:**
- Si el uso de recursos es problema: empaquetar workers ligeros (Python Alpine)
- Si el overhead operativo es problema: Helm chart que genere workers por configuración
- Monitoreo centralizado (Grafana dashboard único para todos los workers)

## Consecuencias
- Cada nueva fuente requiere: crear worker, agregar al Job, agregar dashboard
- El equipo necesita saber K8s Jobs + Helm + Docker
- Los logs se centralizan en Loki (cada worker loggea a stdout/stderr)
- Las métricas se exportan a Prometheus (cada worker expone /metrics en puerto diferente)

## Cuándo revisitamos
- Si superamos 100 fuentes y el overhead operativo es demasiado
- Si el aislamiento deja de ser importante (fuentes homogéneas)
- Si la complejidad supera el beneficio (equipo chico, pocas fuentes)
```

</details>

---

*Este ejercicio complementa la teoría de Trade-off Analysis y Technical Writing.*
