# 📚 Libros + Habilidades Cotidianas para Subir de Nivel Rápido

> Cosas que el roadmap no cubre explícitamente pero que en el día a día de un Senior aparecen TODO el tiempo.
> No son temas de tecnología — son formas de pensar, técnicas universales y filosofía de software.

---

## 📖 1. Los Libros (ordenados por impacto)

### 🥇 Prioridad Altísima — Leé estos YA

| Libro | Por qué | Tapa el gap de... |
|:------|:--------|:------------------|
| **A Philosophy of Software Design, 2nd Ed.** — John Ousterhout | **El libro más corto y más impactante.** 180 páginas. Te enseña a diseñar software que NO apeste. El concepto de "complexity" (complejidad) como enemigo #1. Módulos profundos vs superficiales. La mejor explicación de por qué las clases deben ser profundas (mucho functionality, poca interface). | **Filosofía de diseño.** No es un tema técnico, es cómo PENSÁS el software. |
| **The Pragmatic Programmer, 20th Anniversary** — Hunt & Thomas | **La biblia del profesionalismo.** No es sobre Python ni sobre un stack. Es sobre cómo ser un programador que entrega, que escribe código mantenible, que se comunica, que automatiza, que no repite errores. Cada capítulo es una lección independiente. | **Mindset profesional.** Cómo pensás cuando codeás. Gestión de conocimiento, ingeniería del caos (mucho antes de que fuera moda), estimación, comunicación. |
| **Refactoring, 2nd Ed.** — Martin Fowler | **Catálogo de refactorings + cómo hacerlos seguros.** No es "limpia el código" genérico. Son técnicas con nombre: Extract Method, Rename Variable, Replace Conditional with Polymorphism, etc. Cada una con pasos, ejemplos, y cuándo usarla. | **Refactoring diario.** Cómo mejorar código existente sin romperlo. El roadmap cubre testing pero no cómo refactorizar código legacy. |
| **Working Effectively with Legacy Code** — Michael Feathers | **El libro que todo Senior necesita pero nadie lee hasta que ya rompió algo.** Cómo tomar un código sin tests, acoplado, mal escrito, y hacerle cambios seguros. La definición que se hizo famosa: "legacy code = code without tests". | **Legacy code.** En tu primer laburo, el 80% del código que vas a tocar ES legacy. Saber cómo meterle tests a algo no testeable, cómo romper dependencias, cómo hacer cambios sin miedo. |

### 🥈 Prioridad Alta

| Libro | Por qué | Tapa el gap de... |
|:------|:--------|:------------------|
| **Effective Python, 3rd Ed.** — Brett Slatkin | **125 specific ways to write better Python.** No es un manual. Son items independientes con "before" y "after". Cubre: comprehensions, generators, concurrency, metaclases (justo lo necesario), testing, producción. | **Python idiomático.** Conocé los patrones y anti-patrones de Python que no se enseñan en tutoriales. |
| **The Effective Engineer** — Edmond Lau | **Cómo maximizar tu impacto.** No es técnico. Es sobre qué trabajar, en qué enfocarte, cómo optimizar tu aprendizaje, cómo priorizar. Basado en entrevistas con engineering leaders de tech companies. | **Priorización y enfoque.** El roadmap cubre qué estudiar, pero no cómo decidir en QUÉ trabajar cuando tenés 10 cosas para hacer. |
| **Why Programs Fail, 2nd Ed.** — Andreas Zeller | **Debugging sistemático.** No es "poné prints". Es método científico aplicado a debugging: formular hipótesis, diseñar experimentos, aislar variables. Te cambia la forma de pensar cuando algo no funciona. | **Debugging metodológico.** Nadie enseña debugging. Los seniors saben porque rompieron mil cosas. Este libro acelera ese proceso. |

### 🥉 Prioridad Media (cuando tengas tiempo)

| Libro | Por qué |
|:------|:--------|
| **Design Patterns** — GoF | El clásico. Los 23 patrones. Algunos están desactualizados pero el fundamento sigue siendo útil. **Leelo después** de tener práctica, no antes. |
| **Clean Code** — Robert C. Martin | Bueno para nombrar variables, funciones chicas, comentarios que no ensucian. Algunas opiniones son discutibles pero el núcleo es valioso. |
| **The Senior Software Engineer** — David Copeland | **El rol no técnico del Senior.** Cómo liderar sin ser manager, cómo influir, cómo manejar la ambigüedad. |
| **Staff Engineer's Path** — Tanya Reilly | Para cuando ya seas Senior y quieras el próximo nivel. Liderazgo técnico, comunicación, estrategia. |
| **Software Design for Python Programmers** — Ronald Mak | Patrones y principios aplicados a Python concreto. Buen complemento a la teoría de POO del roadmap. |
| **A Field Guide to Software Engineering** — (2025) | Lo que no te enseñan en la facultad: cómo trabajar en equipo, cómo hacer release, cómo manejar incidentes. |

---

## 🧠 2. Habilidades Cotidianas que el Roadmap No Cubre

Estas son cosas que aparecen **todos los días** en el laburo y no son un "tema de estudio" — son técnicas que se aprenden con la práctica. Pero sabé que existen acelera el proceso.

### 2.1 Refactoring — Cómo mejorar código sin romperlo

| Técnica | Qué es | Cuándo usarla |
|:--------|:-------|:--------------|
| **Extract Method** | Agarrar un bloque de código y convertirlo en un método con nombre. | Cuando un método es muy largo o tiene un bloque que "hace una cosa" |
| **Rename Variable / Function** | Cambiar nombre a algo que no es claro. | Siempre. Los nombres son la documentación más importante |
| **Replace Conditional with Polymorphism** | Reemplazar if/elif/else por dispatch polimórfico. | Cuando tenés condicionales que preguntan por el tipo de algo |
| **Extract Class** | Dividir una clase que hace demasiado en dos clases cooperantes. | Cuando una clase tiene 5+ responsabilidades |
| **Introduce Parameter Object** | Agrupar parámetros que siempre viajan juntos en un objeto. | Cuando una función recibe 4+ parámetros relacionados |
| **Pull Up / Push Down Method** | Mover métodos entre clases padre/hija. | Cuando métodos similares aparecen en múltiples subclases |

**Regla de oro del refactoring:** No refactorices y agregues funcionalidad al mismo tiempo. Nunca. Primero refactorizás (sin cambiar comportamiento), después agregás la feature (sin refactorizar). Si hacés los dos juntos, no sabés qué rompió qué.

### 2.2 Debugging — Metodología científica

| Paso | Qué hacés |
|:-----|:----------|
| **1. Reproducí** | Si no podés reproducirlo, no podés fixearlo. Encontrá el input exacto que lo dispara. |
| **2. Hipótesis** | Formula UNA hipótesis sobre la causa. No 5. No "pueden ser varias cosas". |
| **3. Experimento** | Diseñá algo que pruebe ESA hipótesis. Un print, un test, un breakpoint. |
| **4. Conclusión** | Si la hipótesis era correcta: fix. Si no: volvé al paso 2 con una nueva hipótesis. |

**Anti-patrón:** Cambiar cosas al azar y esperar que funcionen. "Probemos a ver si era esto". No. Eso es gambling, no debugging.

**Técnicas:**

- **Binary search:** Si el bug está en un pipeline de 10 pasos, probá el paso 5. Si funciona, el bug está después. Si no, antes. Reducí a la mitad cada vez.
- **Rubber duck:** Explicale el problema a un patito de goma (o a un colega que no sabe del tema). En el 80% de los casos, encontrás la solución mientras lo explicás.
- **Diff debugging:** Si antes funcionaba y ahora no, ¿qué cambió? `git diff`, logs, configs.

### 2.3 Leer código ajeno — Cómo entender una codebase nueva

| Técnica | Cómo |
|:--------|:-----|
| **Entry point first** | Encontrá `main()` o el entrypoint. Seguí el flujo desde ahí. |
| **Test como documentación** | Si hay tests, leelos primero. Muestran cómo se USA el código. |
| **Top-down** | Empezá por las capas más altas (routers, controllers) y andá bajando. |
| **Bottom-up** | Empezá por los modelos/core y andá subiendo. |
| **No leas todo** | No necesitás entender el 100% para hacer un cambio. Entendé la zona que tocás. |

**Un Senior lee código 3x más de lo que escribe.** Aprendé a hacerlo rápido.

### 2.4 Deuda técnica — Cómo decidir qué refactorizar

| Tipo de deuda | Cuándo pagarla | Cuándo dejarla |
|:--------------|:---------------|:---------------|
| **Alta + tocar seguido** | Ahora. Te está frenando. | Nunca. Pagala YA. |
| **Alta + tocar rara vez** | Cuando toques esa zona. Bankeala hasta entonces. | Dejala, pero documentala. |
| **Baja + tocar seguido** | Podés pagarla si tenés tiempo. Prioridad media. | Dejala si hay cosas más urgentes. |
| **Baja + tocar rara vez** | Nunca. No vale la pena. | Olvidate que existe. |

**Regla de Scout:** Dejá el campamento más limpio de lo que lo encontraste. Cuando tocás UN archivo, dejalo un poquito mejor. No hace falta refactorizar todo el sistema.

### 2.5 API Design — Filosofía (más allá de FastAPI)

| Principio | Qué significa |
|:----------|:-------------|
| **Consistency** | Si ya tenés un endpoint que devuelve `{data: [...], total: N}`, TODOS los endpoints que devuelven listas usan el mismo formato. |
| **Predictability** | `POST /jobs` crea. `GET /jobs` lista. `DELETE /jobs/{id}` borra. No sorprendas. |
| **Error format** | Todos los errores tienen la misma estructura: `{detail, code, timestamp}`. |
| **Versioning** | URLs con `/v1/`. Así podés cambiar sin romper clientes viejos. |
| **Pagination** | Siempre paginada. `?page=2&per_page=20`. Incluí `total`, `page`, `per_page` en la respuesta. |
| **Idempotency** | `POST` repetido no debería duplicar. Usá idempotency keys. |

### 2.6 Error Handling — Estrategia

| Situación | Qué hace un Junior | Qué hace un Senior |
|:----------|:-------------------|:-------------------|
| API externa falla | `except Exception: pass` | `except HTTPError: log + retry + fallback + alert` |
| Input inválido | Deja que crashee con 500 | Valida temprano, devuelve 422 con mensaje claro |
| DB connection fail | No maneja → 500 sin mensaje | Tiene retry, pool, fallback, log con request_id |
| Bug inesperado | `print("llegó acá")` | Agrega test que reproduce el bug, después fix |
| Timeout | No configura | Configura timeout, maneja con retry |

### 2.7 Logging — Filosofía

| Nivel | Qué loguear | Qué NO loguear |
|:------|:------------|:---------------|
| **ERROR** | Algo que requiere acción humana. DB caída, API externa rota. | Errores esperados (429, 404 si no es crítica). |
| **WARNING** | Algo que no rompe pero es anómalo. Retry exitoso, performance degradada. | Logs de "no encontré X" si es normal. |
| **INFO** | Eventos importantes del negocio. "Usuario se registró", "Pipeline completado". | Loops, cada request, cada query. |
| **DEBUG** | TODO cuando estás debuggeando. Pero no en producción. | En producción: no loguees DEBUG. |

**Correlation ID:** Cualquier request que recibe tu sistema debe tener un ID que se propague a todos los logs, llamadas externas, y responses. Así podés seguir el rastro.

### 2.8 Performance — Proceso de optimización

```text
1. MEDÍ antes de optimizar. Sin métricas, no sabés si mejoraste nada.
2. Encontrá el bottleneck real. El 90% del tiempo está en el 10% del código.
3. Optimizá UN cambio a la vez.
4. MEDÍ después. Si no mejoró, revertí.
```

**Anti-patrón:** Optimizar código que se ejecuta 1 vez por hora cuando hay un query que corre 10,000 veces por día y tarda 2 segundos. Atacá lo que más duele.

### 2.9 Gestión de Configuración (12-factor app)

```text
1. Código y configuración separados. Nunca credenciales en el repo.
2. Config via environment variables. No archivos de config en producción.
3. Jerarquía: defaults → .env → env vars del sistema → secrets vault.
4. Feature flags: poder activar/desactivar features sin deploy.
```

### 2.10 Toma de Decisiones Técnicas — Framework

Cuando tengas que decidir entre opción A y opción B:

```text
1. ¿Qué problema estamos resolviendo exactamente?
2. ¿Cuáles son las opciones? (mínimo 2, máximo 4)
3. ¿Qué criterios uso para evaluar? (performance, mantenibilidad, costo, tiempo)
4. ¿Qué opción gana en cada criterio?
5. ¿Hay trade-offs claros? Documentalos.
6. Decisión + ADR.
```

---

## ⏱️ 3. Cuándo Leer Cada Libro (integrado al plan)

| Semana | Libro | Por qué ahora |
|:------:|:------|:--------------|
| **1-2** | **The Pragmatic Programmer** | Establece la mentalidad profesional desde el día 1. |
| **3-6** | **A Philosophy of Software Design** | Cuando estás empezando a diseñar sistemas (FastAPI, SQL). |
| **7-10** | **Effective Python (3rd Ed.)** | Cuando ya escribiste suficiente Python para tener vicios que corregir. |
| **11-14** | **Refactoring** | Cuando ya tenés código que mejorar (tus ejercicios, tus proyectos). |
| **15-18** | **Working Effectively with Legacy Code** | Antes de tu primer laburo. Te prepara para el código que te vas a encontrar. |
| **19-22** | **The Effective Engineer** | Cuando estás por arrancar a laburar. Te enseña a priorizar. |
| **23-24** | **Staff Engineer's Path** | Cuando ya te sentís Senior y querés saber qué viene después. |

**Para leer en background (sin orden específico):**

- Why Programs Fail — cuando estés debuggeando algo complejo
- The Senior Software Engineer — antes de la primera entrevista Senior
- Clean Code — para consultar temas puntuales de naming y organización
- Software Design for Python Programmers — después de tener práctica con patrones

---

## 🎯 Resumen: Lo que estos libros te dan que el roadmap no

| Libro | Lo que te da |
|:------|:-------------|
| Pragmatic Programmer | Mindset: cómo pensás, cómo trabajás, cómo te comunicás |
| Philosophy of Software Design | Criterio: cómo diseñar software que no sea una mierda |
| Refactoring | Técnica: cómo mejorar código existente sin romperlo |
| Working Effectively with Legacy Code | Supervivencia: cómo cambiar código que no conocés y no tiene tests |
| Effective Python | Maestría: cómo escribir Python que no apeste |
| The Effective Engineer | Enfoque: en qué gastar tu tiempo limitado |
| Why Programs Fail | Método: cómo encontrar bugs sin volverte loco |

**No son reemplazo del roadmap.** Son **lo que está alrededor**. El roadmap te da los temas técnicos. Estos libros te dan la **forma de pensar** que convierte esos temas en decisiones concretas.

---

*Incluí estos libros como lectura paralela al plan de estudio. 15-30 minutos por día. En 6 meses, vas a tener otra cabeza.*
