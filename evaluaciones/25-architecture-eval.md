# 🏛️ Evaluación: Decisión Arquitectónica — Monolith vs Modular vs Microservices

> **Tipo:** Diseño Arquitectónico
> **Duración estimada:** 40-50 minutos
> **Evalúa:** Capacidad de elegir y defender una arquitectura evaluando trade-offs reales
> **Modalidad:** 2 escenarios de decisión arquitectónica con criterios explícitos

---

## 📋 Instrucciones

Para cada escenario, analizá las opciones, definí criterios, elegí una arquitectura y justificá con trade-offs explícitos. No hay respuesta correcta — hay **decisiones bien justificadas**.

**Criterios de evaluación:**

| Criterio | Peso | Lo que buscamos |
| :--------- | :----: | :---------------- |
| Análisis del contexto | 20% | Identificás restricciones, equipo, escala, timeline |
| Opciones consideradas | 15% | Evaluás al menos 2 opciones viables |
| Criterios de decisión | 20% | Definís cómo evaluás (no es "me gusta" o "es moderno") |
| Justificación | 25% | Explicás por qué una opción gana sobre las otras en ESTE contexto |
| Trade-offs + mitigación | 20% | Reconocés lo que sacrificás y proponés cómo mitigarlo |

---

## 📝 Escenario 1: El scraper crece

### Contexto

Arrancaron con un scraper monolito que corre en una VM. Procesa 50 fuentes, todo en una sola codebase: scheduler, descarga, parseo, inserción en DB, API REST.

Funciona bien. Pero ahora:

- Van a agregar **200 fuentes más**
- El equipo pasa de **2 a 8 personas**
- Necesitan **deployar cambios sin afectar el pipeline entero**
- Quieren que **data science** pueda consultar datos sin pasar por la API principal
- Una fuente lenta no debe retrasar a las otras

### Opciones

| Opción | Descripción |
| :------- | :------------ |
| **A — Monolito modular** | Un solo proceso pero con módulos bien separados (carpetas, interfaces, tests unitarios). Deploy monolítico. |
| **B — Modular con cola** | Monolito partido en 2-3 módulos (scheduler+descarga, parseo+DB, API) comunicados por cola interna (RabbitMQ/Redis). Mismo deploy o deploys separados. |
| **C — Microservicios** | Cada etapa es un servicio independiente (scheduler, downloader, parser, loader, API). Cada uno con su deploy, su DB si aplica, su equipo. |

### Tu tarea

Elegí una arquitectura para este momento del proyecto. Justificá con criterios explícitos.

*Pensá antes de leer la resolución.*

<details>
<summary>🔍 Resolución posible</summary>

### Análisis

**El contexto clave:** equipo de 2 → 8 personas, 50 → 250 fuentes, necesitan deploy independiente.

**Criterios:**

| Criterio | Peso | Descripción |
| :--------- | :----: | :------------ |
| Velocidad de desarrollo | 30% | 8 personas nuevas, necesitan ser productivas rápido |
| Aislamiento de cambios | 25% | Cambiar el parser no debe afectar la API |
| Complejidad operativa | 20% | 8 personas, algunas nuevas en el proyecto |
| Escalabilidad | 15% | 250 fuentes, más adelante 500+ |
| Tiempo de migración | 10% | No podemos parar el scraper 3 meses |

**Evaluación:**

| Opción | Velocidad | Aislamiento | Complejidad | Escalabilidad | Migración | Total |
| :------- | :---------: | :-----------: | :-----------: | :-------------: | :---------: | :-----: |
| A (monolito modular) | 8 | 3 | 9 | 3 | 10 | 6.6 |
| **B (modular + cola)** | **7** | **7** | **7** | **6** | **7** | **6.9** |
| C (microservicios) | 4 | 9 | 4 | 9 | 3 | 5.8 |

**Decisión: Opción B — Modular con cola.**

**Por qué:**

- Microservicios es **prematuro** para 250 fuentes. Agrega complejidad operativa (deploy, monitoreo, networking, service discovery) que el equipo no está listo para absorber mientras escala. Es la decisión correcta... en 6-12 meses.
- Monolito modular es la opción conservadora pero no resuelve el aislamiento de cambios. Con 8 personas tocando la misma codebase, los conflictos de merge y los deploys acoplados van a doler.
- **Modular con cola** es el punto óptimo: partís el sistema en 2-3 servicios grandes (downloader → cola → parser/loader → API), lo que da aislamiento sin la complejidad de microservicios. La cola (RabbitMQ o Redis) desacopla la velocidad de descarga del procesamiento.

**Trade-off:** Ganamos aislamiento y escalabilidad moderada. Sacrificamos simplicidad operativa (ahora hay que mantener una cola). Mitigamos con RabbitMQ que es más simple que Kafka para este volumen.

**Revisión:** Cuando el equipo supere 15 personas o las fuentes lleguen a 1,000+, evaluamos migrar a microservicios con Kafka. La cola actual hace de puente natural.
</details>

---

## 📝 Escenario 2: El monolito legacy que nadie quiere tocar

### Contexto

Llegás a un equipo nuevo. El sistema de scraping tiene **5+ años**, un solo monolito Python 3.7, sin tests, sin documentación, con deuda técnica acumulada. El equipo anterior se fue. El sistema funciona pero:

- Cada cambio mínimo requiere 2 semanas de testing manual
- Cualquier bug tira abajo **todo** el pipeline
- La empresa quiere agregar una fuente nueva **por semana**
- El equipo actual tiene 6 personas y miedo de tocar el código

### Opciones

| Opción | Descripción |
| :------- | :------------ |
| **A — Rewrite total** | Reescribir desde cero con tecnología moderna. Congelar el legacy mientras tanto. |
| **B — Strangler Fig** | Ir aislando funcionalidades nuevas como servicios independientes. El legacy se queda hasta que todo esté migrado. |
| **C — Caracterización + refactor** | Escribir characterization tests sobre el código actual, refactorizar gradualmente sin cambiar comportamiento. |

### Tu tarea

Elegí una estrategia. Justificá riesgos, timeline y cómo manejás la presión del negocio de "1 fuente nueva por semana".

<details>
<summary>🔍 Resolución posible</summary>

### Análisis

**El problema real:** no es técnico (el código puede reescribirse). Es de **confianza y riesgo**. El equipo tiene miedo del código, no hay tests, y el negocio pide velocidad.

**Criterios:**

| Criterio | Peso | Por qué |
| :--------- | :----: | :-------- |
| Reducción de riesgo | 30% | No podemos permitirnos que el sistema caiga 2 semanas |
| Velocidad de features | 25% | 1 fuente/semana es un compromiso con el negocio |
| Confianza del equipo | 20% | Si el equipo tiene miedo, no importa la arquitectura |
| Calidad del código | 15% | Queremos salir de la deuda, pero no es lo urgente |
| Tiempo total | 10% | No hay un deadline, pero nadie quiere vivir 2 años con legacy |

**Evaluación:**

- **A (Rewrite):** Riesgo altísimo. Congelar features por 6-12 meses mientras se reescribe desde cero. El negocio no va a aceptar "no podemos agregar fuentes por un año". Además, rewrite sin tests reproduce los mismos errores en otro lenguaje.
- **B (Strangler Fig):** Permite agregar fuentes nuevas como servicios independientes (rápido, sin tocar el legacy) mientras se migran funcionalidades viejas de a una. Bajo riesgo, ritmo sostenido.
- **C (Caracterización + refactor):** Correcto técnicamente pero lento. El equipo va a tardar meses en sentirse seguro refactorizando. Mientras tanto, las fuentes nuevas se atrasan.

**Decisión: Opción B — Strangler Fig.**

**Estrategia concreta:**

1. **Mes 1:** Poner un reverse proxy (Nginx) adelante del monolito. Agregar health checks, logging, métricas. El equipo empieza a entender qué hace el sistema.
2. **Mes 2:** El nuevo endpoint de fuentes se implementa como servicio NUEVO (FastAPI, tests, CI/CD). El monolito no se toca. El proxy rutea las fuentes nuevas al nuevo servicio.
3. **Mes 3-6:** Cada funcionalidad legacy se wrappea con characterization tests y se migra de a una al nuevo sistema. Las fuentes viejas siguen en el monolito.
4. **Mes 6-12:** El monolito se achica hasta que solo queda un servicio pequeño que se puede apagar.

**Cómo manejar "1 fuente/semana":** Las fuentes nuevas van directo al nuevo sistema. No tocan el legacy. El equipo gana confianza con código moderno y testeable. El negocio no se frena.

**Trade-off:** Ganamos velocidad de features desde el día 1 y bajo riesgo. Sacrificamos tener un sistema "limpio" rápido — vamos a convivir con el legacy por 6-12 meses.

**Mitigación:** No tratar de migrar todo. Algunas funcionalidades del legacy pueden quedarse para siempre si funcionan bien y nadie las toca. "If it ain't broke, don't fix it."
</details>

---

## 📊 Rúbrica de autoevaluación

| Nivel | Escenario 1 | Escenario 2 |
| :------ | :------------ | :------------ |
| 🟢 **Senior** | Elige modular+cola, justifica trade-offs, identifica el timing correcto para microservicios | Elige Strangler Fig, entiende que el problema es confianza+riesgo, no tecnología |
| 🟡 **Mid** | Elige microservicios sin considerar costo operativo, o monolito sin considerar el equipo | Elige rewrite sin considerar el negocio, o caracterización sin considerar la velocidad necesaria |
| 🔴 **Junior** | Elige sin criterios, o elige "lo que usé antes" | Propone rewrite total, o "arreglar todo" sin plan |

---

*Complementa la teoría de Refactoring Strategies (21-refactoring-strategies.md), Technical Debt (25-technical-debt-management.md) y Trade-off Analysis (19-tradeoff-analysis.md).*
