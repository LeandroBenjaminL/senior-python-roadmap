# 📝 Evaluación 5 — Liderazgo Técnico & Soft Skills

> **Temas:** Code Review, Mentoring, Stakeholder Management, Estimación, Influencia sin autoridad
> **Semana:** 17-18
> **Tiempo:** 30 min
> **Puntaje total:** 100 pts
> **Reglas:** Sin AI, sin apuntes

---

## Instrucciones

- **30 minutos** con timer
- Sin ayuda externa
- Respondé en documento aparte

---

## 1. Verdadero/Falso — Escenarios (16 pts — 4 pts c/u)

**1.1** En un code review, si encontrás código que funciona pero no es óptimo, es mejor aprobar el PR y mencionarlo como "nit" para no demorar al autor.
V / F — Justificación:

**1.2** Cuando un junior trae código que no cumple los estándares, la mejor estrategia es reescribirlo vos y mostrale cómo debería ser.
V / F — Justificación:

**1.3** "Influencia sin autoridad" significa convencer a otros equipos de hacer algo que necesitás, aunque no tengas poder formal sobre ellos.
V / F — Justificación:

**1.4** La técnica de estimación "Three-Point" (PERT) consiste en dar un solo número: el más probable.
V / F — Justificación:

---

## 2. Escenarios prácticos (40 pts — 10 pts c/u)

**2.1 — Code Review (10 pts)**

Un compañero abre un PR con este código:

```python
def get_prices():
    conn = pyodbc.connect("Server=prod;Database=prices;UID=sa;PWD=pass123")
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM productos")
    return cursor.fetchall()
```

Escribí 3 comentarios de code review que un Senior haría y un Junior NO. Numerálos por severidad (🔴 bloqueante, 🟡 recomendación, 💬 pregunta).

**2.2 — Estimación (10 pts)**

Tu manager te pide estimar un proyecto: migrar 10 scrapers de requests a httpx async. Deadline sugerido: 2 semanas. En tu experiencia, proyectos similares tardaron 3-4 semanas.

Usando la técnica de Three-Point (PERT), da tu estimación con márgenes. Explicá los supuestos y riesgos.

**2.3 — Decir "no" (10 pts)**

Un stakeholder te pide: "Necesito que el scraper procese 500 fuentes en tiempo real para el viernes." Sabés que es imposible: 500 fuentes requieren 2-3 semanas de integración, y "tiempo real" implica otra arquitectura.

Usando el framework Sí+No+Alternativa, respondé profesionalmente.

**2.4 — Conflicto técnico (10 pts)**

Otro Senior del equipo insiste en usar MongoDB para los resultados del scraper. Vos sabés que los datos son relacionales (productos con categorías, precios históricos, joins complejos) y SQL Server es más adecuado.

Usando el framework de resolución de conflictos técnicos, describí cómo abordarías la situación paso a paso.

---

## 3. Pregunta conceptual (20 pts)

**"Explicá cómo harías el onboarding de un desarrollador junior que se suma a tu equipo de scraping. Incluí: timeline, actividades de la primera semana, primer mes, segundo mes, y qué señales te indican que ya está listo para operar independientemente."**

---

## 4. Role-play (24 pts — 8 pts c/u)

Respondé textualmente lo que dirías en cada situación:

**4.1** Revisás un PR de un junior. Hay un error de concepto grave (usa multiprocessing para I/O-bound en vez de asyncio). ¿Qué le decís que lo guíe a descubrir la solución correcta? (No le des la respuesta — guialo con preguntas.)

**4.2** En una reunión, dos devs están discutiendo acaloradamente sobre tabs vs spaces. Están perdiendo 15 minutos de la daily. ¿Qué intervención hacés?

**4.3** Tu TL te pide una estimación para un feature con mucha ambigüedad ("hace falta un scraper de precios, no sabemos fuentes ni formato"). ¿Qué decís?

---

## 5. Clave de respuestas

### 1. V/F

**1.1** **Depende.** Como Senior, no todo es "bloqueante" ni "dejarlo pasar". La regla: si es mantenibilidad o performance marginal, puede ser nit para no demorar. Si es seguridad, error handling, o escalabilidad, es bloqueante. La evaluación es literalmente falsa porque dice "siempre es mejor aprobar" — un Senior sabe cuándo bloquear y cuándo no.

**1.2** **Falso.** Reescribir el código vos le roba la oportunidad de aprender al junior. Mejor: guiarlo con preguntas ("¿Qué pasa si esta API externa falla?"), pair programming donde él codea y vos guías, y code review detallado.

**1.3** **Verdadero.** Influencia sin autoridad es lograr que otros equipos colaboren sin tener poder jerárquico sobre ellos. Se logra con: confianza, datos, win-win, documentos bien escritos.

**1.4** **Falso.** Three-Point usa 3 estimaciones: optimista (O), más probable (M), pesimista (P). La fórmula PERT es `(O + 4M + P) / 6`. No es un solo número.

### 2. Escenarios

**2.1 Code Review:**

```markdown
🔴 **Bloqueante:** La conexión a DB tiene la password hardcodeada y usa 'sa' (admin).
   SQL injection potencial: usás f-string para queries? Usá parametrized queries.
   Además, la conexión se crea en cada llamada — sin pool.

🟡 **Recomendación:** SELECT * sin filtrar puede ser problemático con 50M de filas.
   Agregá WHERE para filtrar y LIMIT/TOP.

💬 **Pregunta:** ¿Cómo probamos esto? ¿Mockeamos la DB o hay testcontainers?
```

**2.2 Estimación PERT:**

```
Optimista: 2 semanas (si todo sale bien, APIs externas no cambian)
Más probable: 3.5 semanas (basado en experiencia similar)
Pesimista: 6 semanas (si hay cambios de DOM, APIs rotas, aprendizaje async)

PERT: (2 + 4*3.5 + 6) / 6 = (2 + 14 + 6) / 6 = 22/6 ≈ 3.7 semanas

Riesgos:
- APIs externas pueden rate-limitearnos (30% prob, +1 semana)
- Equipo no conoce httpx/async (20% prob, +1 semana)
- Cambios de DOM imprevistos (40% prob, +2 semanas)

Mi recomendación: estimar 4 semanas con revisión a las 2 semanas.
```

**2.3 Sí+No+Alternativa:**
"Sí, podemos mejorar la velocidad de procesamiento. No, 500 fuentes en tiempo real para el viernes no es posible técnicamente — requiere integrar cada fuente, manejar rate limits, y diseñar una cola de procesamiento. Alternativa: podemos tener 10 fuentes principales en tiempo real para el viernes, y las 490 restantes con latencia de 1 hora para la semana que viene. ¿Preferís velocidad con pocas fuentes o cobertura completa con latencia?"

**2.4 Resolución de conflicto:**

1. **Entender:** "Decime más por qué preferís MongoDB — ¿qué problema específico estás resolviendo?"
2. **Datos:** "Los datos tienen categorías con jerarquía, precios históricos con SCD2, y joins entre productos y fuentes. En MongoDB, los joins son más limitados y las transacciones multi-documento son costosas."
3. **Propuesta:** "Probemos ambas: un PoC chico con MongoDB y otro con SQL Server. Medimos: performance en queries de histórico, facilidad de joins, y tiempo de desarrollo."
4. **Criterio:** "Si la prioridad es velocidad de desarrollo, MongoDB gana. Si es consistencia de datos históricos y queries complejas, SQL Server gana. ¿Qué prioriza el negocio?"
5. **Documentar:** Pase lo que pase, escribimos un ADR con la decisión y trade-offs.

### 3. Onboarding plan

- **Semana 1:** Setup de entorno, leer docs existentes, correr scraper local, primer PR chico (bug guiado). Pair programming diario.
- **Semana 2-4:** Tareas progresivas: escribir un test, scrappear una fuente nueva con supervisión. Code review detallado.
- **Mes 2:** Liderar un feature pequeño independientemente. Reviews menos frecuentes.
- **Señal de independencia:** Abre PRs que son aprobados sin cambios significativos, contesta preguntas de otros en el equipo, identifica bugs por sí mismo.

### 4. Role-play

**4.1:** "Interesante approach con multiprocessing. ¿Cuál es el bottleneck de nuestro scraper? ¿Es CPU-bound o I/O-bound? Si es I/O-bound (esperar respuestas HTTP), ¿qué herramienta de Python está diseñada específicamente para eso? ¿Cómo afecta el GIL a tus procesos vs a las corrutinas?"

**4.2:** "Buenas, esto es un tema importante pero no urgente. Propongo: tabs o spaces es decisión del linter, no nuestra. Lo configuramos hoy en ruff y seguimos. ¿Podemos volver a la agenda de la daily?"

**4.3:** "Con el nivel actual de ambigüedad, no puedo dar una estimación precisa. Lo que propongo: 1 semana de análisis para definir fuentes, formato, y frecuencia. Después de esa semana, te doy una estimación con márgenes. ¿Te sirve?"

---

## 📊 Auto-evaluación

| Sección | Puntos | Tu puntaje |
|:--------|:------:|:----------:|
| 1. V/F justificado | 16 | /16 |
| 2. Escenarios prácticos | 40 | /40 |
| 3. Onboarding | 20 | /20 |
| 4. Role-play | 24 | /24 |
| **Total** | **100** | **/100** |

---

---

## 🇬🇧 English Section

Answer in English: What makes a code review effective for Senior engineers? How do you mentor a junior developer without giving them the answer? Explain influence without authority.
