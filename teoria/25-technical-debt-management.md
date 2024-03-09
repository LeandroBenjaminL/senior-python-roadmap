# 🏚️ Technical Debt Management — Cómo vivir con deuda (sin que te ejecuten)

> El código perfecto no existe. Siempre vas a tener deuda técnica. La diferencia entre un Mid y un Senior es que el Senior **sabe qué deuda tomar, cuándo pagarla, y cómo comunicarlo** sin sonar a que quiere refactorizar todo todo el tiempo.
>
> **Peso en entrevista:** 🟡 Medio. Te van a preguntar "¿cómo manejás deuda técnica?" o "¿cómo priorizás entre features nuevos y mejorar código existente?"

---

## 📖 Tabla de contenidos

| # | Sección | Qué te llevás |
| --- | --------- | --------------- |
| 1 | ¿Qué es deuda técnica? | La metáfora de Ward Cunningham, bien entendida |
| 2 | Tipos de deuda | No toda la deuda es igual |
| 3 | Cuándo tomar deuda | Decisiones deliberadas vs accidentales |
| 4 | Cómo medir deuda | Sin métricas, no podés gestionarla |
| 5 | Estrategias de pago | Cómo reducir deuda sin detener el negocio |
| 6 | Cómo comunicar deuda | Sin sonar a "quiero refactorizar todo" |
| 7 | Prevención | Cómo evitar deuda evitable |
| 8 | En la entrevista | Cómo hablar de deuda técnica como Senior |

---

## 1. 🧩 ¿Qué es deuda técnica?

📖 **In English:** Technical debt is the cost of choosing a quick, suboptimal solution now instead of a better, slower solution. Like financial debt, it's not always bad — if you manage it.

### 1.1 La metáfora original (Ward Cunningham)

> "Shipping first time code is like going into debt. A little debt speeds development so long as it is paid back promptly with a rewrite."

**La metáfora exacta:**

- **Deuda financiera:** pedís plata prestada para avanzar más rápido. Después la pagás con intereses.
- **Deuda técnica:** codeás rápido para entregar ahora. Después pagás con tiempo extra en cada cambio.

### 1.2 Lo que un Senior entiende

| Concepto financiero | Equivalente técnico |
| :-------------------- | :-------------------- |
| **Principal** | Lo que costaría hacerlo bien ahora |
| **Interés** | Tiempo extra en cada cambio/bug por la deuda |
| **Default** | Sistema tan degradado que hay que reescribirlo |
| **Deuda buena** | Tomada deliberadamente, con plan de pago |
| **Deuda mala** | Acumulada por descuido, sin conciencia |

### 1.3 La frase que cambios todo

> **No existe "código sin deuda". Existe "deuda que estás dispuesto a pagar" y "deuda que te va a ejecutar".**

Un Senior sabe la diferencia.

---

## 2. 📋 Tipos de deuda

📖 **In English:** Not all technical debt is the same. Reckless vs prudent, deliberate vs inadvertent. Each requires a different strategy.

### 2.1 La matriz de deuda técnica

| | Deliberada | Inadvertida |
| :-- | :----------- | :------------ |
| **Prudente** | **Deuda buena.** Sabés que estás tomando atajo, planificás pagarlo. | **Deuda inevitable.** "No sabíamos que esto iba a escalar así." |
| **Temeraria** | **Deuda peligrosa.** "No hay tiempo para tests." Sin plan de pago. | **Deuda mortal.** "No sabíamos que se podía hacer mejor." (ignorancia) |

### 2.2 Ejemplos de cada tipo

```text
PRUDENTE-DELIBERADA (Deuda buena):
  "Vamos a lanzar sin tests de integración para llegar al deadline.
   Agregamos los tests la semana que viene. Ticket creado."

TEMERARIA-DELIBERADA (Deuda peligrosa):
  "No hay tiempo para tests. La próxima iteración los hacemos."
  (no hay ticket, no hay plan, nadie se acuerda)

PRUDENTE-INADVERTIDA (Deuda inevitable):
  "El scraper funcionaba con 10 fuentes. Ahora tenemos 200 y se cae.
   No lo diseñamos para eso — necesitamos rediseñar."

TEMERARIA-INADVERTIDA (Deuda mortal):
  "Usé requests.get() sin timeout. No sabía que había que poner timeout."
  (falta de conocimiento, no de pragmatismo)
```

### 2.3 Deuda técnica específica del stack de scraping

| Tipo | Ejemplo |
| :----- | :-------- |
| **Deuda de parser** | Selectores hardcodeados, sin validación, sin fallback |
| **Deuda de resiliencia** | Sin retry, sin backoff, sin manejo de timeouts |
| **Deuda de monitoreo** | Sin logging estructurado, sin métricas, sin alertas |
| **Deuda de testing** | Sin tests para edge cases (HTML que cambia, fuente caída) |
| **Deuda de deploy** | Deploy manual, sin CI/CD, sin rollback automático |
| **Deuda de escalabilidad** | Sin batch inserts, sin pool de conexiones, todo en un solo worker |

---

## 3. 🎯 Cuándo tomar deuda

📖 **In English:** The decision to take on technical debt is a business decision, not a technical one. Senior engineers make it explicit.

### 3.1 Preguntas para decidir si tomar deuda

```
□ ¿Esto nos ayuda a llegar a un deadline crítico? (product launch, demo, funding)
□ ¿Sabemos exactamente qué deuda estamos tomando? (no es vaga)
□ ¿Tenemos un plan concreto para pagarla? (ticket, sprint, fecha)
□ ¿El interés de esta deuda es manejable? (no bloquea cambios futuros)
□ ¿El equipo entiende por qué tomamos esta deuda? (no es "porque sí")

Si respondés SÍ a todas → tomá la deuda.
Si alguna es NO → reconsiderá.
```

### 3.2 El error más común

```text
"No tenemos tiempo para hacerlo bien, así que lo hacemos rápido."

Esto NO es una decisión de deuda técnica. Es una excusa para codear mal.
Una decisión de deuda técnica es:

"Sabemos que esta solución va a requerir refactoring en 3 meses
cuando agreguemos las fuentes nuevas. Creamos el ticket DEUDA-123,
lo priorizamos para el sprint 5. Hasta entonces, funciona."
```

### 3.3 Deuda que NUNCA debés tomar

| Tipo | Por qué |
| :----- | :-------- |
| Sin tests | El interés es altísimo (cada cambio puede romper algo) |
| Secrets hardcodeados | Riesgo de seguridad |
| Sin manejo de errores | Crashea en producción sin explicación |
| Sin logging | No podés debuggear |
| SQL injection posible | Riesgo de seguridad y datos |

---

## 4. 📏 Cómo medir deuda

📖 **In English:** You can't manage what you don't measure. Technical debt can be quantified — roughly, but usefully.

### 4.1 Métricas prácticas

| Métrica | Qué mide | Cómo obtenerla |
| :-------- | :--------- | :--------------- |
| **Tiempo de onboarding** | Si un nuevo dev tarda 2 semanas vs 2 meses | Preguntá al último que se sumó |
| **Tiempo de un cambio típico** | De "necesito X" a "X está en producción" | Medí desde que se crea el ticket hasta que se deploya |
| **Bug rate por módulo** | Qué módulos tienen más bugs | Bug tracker por módulo/archivo |
| **Ratio tests / código** | Cobertura de tests | Coverage tools |
| **Tiempo de CI/CD** | Cuánto tarda un deploy | Medir pipeline duration |
| **Deuda explícita** | Tickets de deuda abiertos | Contar tickets etiquetados como "debt" |

### 4.2 El indicador más simple

> **"Si tenés miedo de tocar un archivo, ese archivo tiene deuda técnica."**

Preguntale al equipo: "¿qué archivos te dan miedo modificar?" Esa es tu lista de prioridad de pago.

### 4.3 Deuda invisible (la peor)

La deuda que nadie registró. No hay ticket, no está cuantificada. Solo existe como:

- "este scraper a veces falla pero no sabemos por qué"
- "este módulo hay que tocarlo con cuidado"
- "lleva 3 horas deployar porque el pipeline está roto"

> **La deuda invisible es la más peligrosa porque nadie sabe que existe hasta que explota.**

---

## 5. 💳 Estrategias de pago

📖 **In English:** Paying technical debt is like paying financial debt — you need a strategy, not just occasional payments.

### 5.1 Las 4 estrategias

```text
1. REPARACIÓN CONTINUA (Boy Scout Rule)
   Cada vez que tocás un archivo, lo dejás un poco mejor.
   ✅ Bajo riesgo, mejora incremental
   ❌ No sirve para deuda grande

2. DEDICACIÓN PERIÓDICA (Sprint de deuda)
   Un sprint cada N sprints solo para pagar deuda.
   ✅ Enfocado, medible
   ❌ Difícil de vender al negocio

3. PAY-AS-YOU-GO (Regla del 20%)
   20% de cada sprint dedicado a deuda técnica.
   ✅ Balanceado, predecible
   ❌ Puede no ser suficiente para deuda grande

4. BIG BANG (Refactoring total)
   Parar todo y refactorizar.
   ❌ Altísimo riesgo, negocio no espera
   ✅ Solo cuando el sistema es insostenible
```

### 5.2 La que recomiendan los Seniors

> **Regla del 20% + Boy Scout Rule.**

```text
Cada sprint:
  - 20% del tiempo dedicado a reducir deuda (tickets explícitos)
  - Siempre que toqués un archivo, mejorá algo (5 min)

Esto mantiene la deuda bajo control sin detener features nuevos.
```

### 5.3 Priorización de deuda

```text
Prioridad 1 — Deuda que causa bugs en producción
  "El scraper crashea cuando la fuente responde 429"
  → Interés altísimo (incidentes, on-call wakes up)

Prioridad 2 — Deuda que ralentiza el desarrollo
  "Tarda 2 horas deployar porque el pipeline no tiene caché"
  → Interés alto (todo el equipo pierde tiempo)

Prioridad 3 — Deuda estética pero no bloqueante
  "Nombres de variables inconsistentes"
  → Interés bajo (molesta pero no bloquea)

Prioridad 4 — Deuda hipotética
  "Si escalamos 100x, esto no va a funcionar"
  → Interés bajo (si llega, se paga en ese momento)
```

---

## 6. 🗣️ Cómo comunicar deuda técnica

📖 **In English:** The hardest part of technical debt is not paying it — it's convincing non-technical stakeholders that it matters.

### 6.1 El error más común

```text
Dev: "Necesitamos refactorizar el scraper. El código es un desastre."
Stakeholder: "¿Pero funciona?"
Dev: "Sí, pero... es feo."
Stakeholder: "Entonces no lo toques."
```

**Problema:** el stakeholder no entiende "código feo" como un problema. Y tiene razón — no lo es, hasta que se convierte en bugs o lentitud.

### 6.2 La comunicación que funciona

```text
❌ "El código es un desastre. Hay que refactorizar."
   (suena a opinión subjetiva)

✅ "Actualmente, agregar una fuente nueva lleva 3 días en vez de 1.
    El 40% de ese tiempo es por código duplicado y falta de abstracción.
    Si invertimos 2 días en refactorizar, cada fuente nueva futura
    tardaría 1 día. El ROI es 3x en el próximo mes."
   (suena a dato objetivo)

✅ "Tuvimos 3 incidentes este mes por el scraper de boletines.
    La causa raíz: el parser no valida que el HTML tenga la estructura esperada.
    Invertir 1 día en validación post-parse reduce estos incidentes ~80%."
   (suena a reducción de riesgo)
```

### 6.3 El framework de comunicación

```
1. PROBLEMA → "Actualmente, [situación con métrica]"
2. CAUSA → "Porque [deuda técnica específica]"
3. COSTO → "Esto nos cuesta [tiempo/dinero/riesgo] por [período]"
4. SOLUCIÓN → "Si invertimos [recursos], el beneficio es [beneficio medible]"
5. TRADE-OFF → "Si no lo hacemos, [costo futuro]"
```

**Ejemplo:**
> "Actualmente, agregar una nueva fuente al scraper lleva 5 días (problema). Porque cada fuente requiere copiar y pegar el parser anterior y adaptarlo (causa). Esto nos cuesta ~$2,000 por fuente nueva en tiempo de desarrollo (costo). Si invertimos 3 días en abstraer el parser común, las fuentes nuevas tomarían 2 días (solución). Si no lo hacemos, las próximas 5 fuentes nos van a costar $10,000 en vez de $3,000 (trade-off)."

---

## 7. 🛡️ Prevención

📖 **In English:** The best way to pay technical debt is to not incur it in the first place. Prevention is about processes and habits.

### 7.1 Prácticas que previenen deuda

| Práctica | Previene |
| :--------- | :--------- |
| **Code review obligatorio** | Deuda temeraria inadvertida |
| **Definition of Done con tests** | Deuda de testing |
| **ADR para decisiones significativas** | Deuda de "no sabemos por qué está esto acá" |
| **Tech design doc antes de features grandes** | Deuda arquitectónica |
| **Retrospectivas con item de deuda** | Deuda invisible |
| **Onboarding docs y runbooks** | Deuda de conocimiento |

### 7.2 La regla del "scout"

Ya la vimos en refactoring, pero merece repetirse:

> **"Dejá el código un poco mejor de lo que lo encontraste."**

Si cada vez que tocás un archivo mejorás algo (rename, extraer función, type hints), la deuda no se acumula. No resolvés la deuda grande, pero evitás que crezca.

### 7.3 Código legacy vs código nuevo

Para código legacy: **aceptá que tiene deuda y no intentés pagarla toda.** Priorizá.
Para código nuevo: **invertí en hacerlo bien desde el día 1.** La deuda que tomás al principio es la que más intereses genera.

---

## 8. 🎤 En la entrevista — Cómo hablar de deuda técnica como Senior

📖 **In English:** Interview questions about technical debt test your judgment, not your purism. They want to see you balance quality with delivery.

### 8.1 Qué evalúan realmente

| Señal | Lo que muestra |
| :------ | :--------------- |
| **No sos purista** | "Toda deuda no es mala. Hay deuda buena." |
| **Mencionás el negocio** | "Hay que balancear deuda con time-to-market." |
| **Tenés sistema de priorización** | "No toda la deuda se paga igual." |
| **Comunicás en lenguaje de negocio** | "Esto cuesta X, el beneficio es Y." |
| **No usás deuda como excusa** | "No digo 'no podemos' sino 'podemos pero con este costo'." |

### 8.2 Ejemplo completo

> **Entrevistador:** "El scraper tiene código legacy que nadie quiere tocar. ¿Qué hacés?"

```text
Senior:

"No intentaría refactorizar todo. Primero mediría el impacto real:

1. ¿Este código causa bugs en producción? → si sí, prioridad alta
2. ¿Ralentiza el desarrollo de features nuevos? → si sí, prioridad media
3. ¿Es feo pero funciona y nadie lo toca? → prioridad baja

Si la prioridad es baja, no lo toco. Dejarlo como está es la decisión correcta.
Si la prioridad es alta, aplicaría el Strangler Fig Pattern:
    - Escribo characterization tests primero
    - Reemplazo funcionalidad de a partes
    - Cada cambio es chico, testeable, reversible

Y mientras tanto, aplico Boy Scout Rule cada vez que toco ese archivo.
El objetivo no es tener código perfecto — es tener código que podamos cambiar
sin miedo y con costo predecible."
```

---

## 🔍 Resumen Ejecutivo

```text
┌──────────────────────────────────────────────────────────────┐
│          TECHNICAL DEBT MANAGEMENT EN 30 SEGUNDOS             │
├──────────────────────────────────────────────────────────────┤
│ 1. No toda la deuda es mala — la deliberada con plan, sí     │
│ 2. Medí: bug rate, tiempo de cambio, miedo a tocar archivos  │
│ 3. Pagá: 20% del tiempo + Boy Scout Rule                     │
│ 4. Comunicá en lenguaje de negocio: costo, beneficio, riesgo │
│ 5. Priorizá: bugs > lentitud > estética > hipotética         │
│ 6. Prevení: code review, ADRs, tech design docs              │
└──────────────────────────────────────────────────────────────┘
```

| Tipo de deuda | Acción |
| :-------------- | :------- |
| **Buena (prudente-deliberada)** | Tomala con plan de pago |
| **Peligrosa (temeraria-deliberada)** | Evitala o pagala rápido |
| **Inevitable (prudente-inadvertida)** | Aceptala, medí impacto, pagá gradual |
| **Mortal (temeraria-inadvertida)** | Prevení con code review y formación |

---

*Compañero de teoría de Refactoring (21-refactoring-strategies.md) y Leadership (13-leadership-skills.md). La deuda técnica es un problema técnico con solución de comunicación.*
