# 🔧 Refactoring Strategies — Cómo mejorar código sin romperlo

> El mundo real es código legacy. No proyectos verdes donde todo es perfecto. Un Senior sabe cómo mejorar código existente **sin romper lo que funciona** y **sin detener el negocio**.
>
> **Peso en entrevista:** 🟡 Medio-Alto. Te van a preguntar "¿cómo refactorizarías este código?" o "¿cómo mejorarías un sistema legacy?" Ahí evalúan si sabés hacer cambios seguros.

---

## 📖 Tabla de contenidos

| # | Sección | Qué te llevás |
| --- | --------- | --------------- |
| 1 | ¿Qué es refactoring? | La definición que importa |
| 2 | La regla de oro | El boy-scout rule y por qué aplica |
| 3 | Refactoring vs Rewrite | Cuándo cada uno y cómo decidir |
| 4 | Characterization Tests | Cómo testear código que no tiene tests |
| 5 | Strangler Fig Pattern | Cómo reemplazar un sistema pieza por pieza |
| 6 | Branch by Abstraction | Cómo cambiar interfaces sin romper callers |
| 7 | Expand-Contract | Cómo migrar APIs sin downtime |
| 8 | Parallel Run | Cómo correr新旧 versiones y comparar |
| 9 | Feature Flags | Cómo activar/desactivar código sin deploy |
| 10 | Refactoring Database | Migraciones seguras sin downtime |
| 11 | Cuando NO refactorizar | Las trampas que hay que evitar |
| 12 | En la entrevista | Cómo hablar de refactoring como Senior |

---

## 1. 🧩 ¿Qué es refactoring?

📖 **In English:** Refactoring is changing the internal structure of code WITHOUT changing its external behavior. If behavior changes, it's not refactoring — it's rewriting.

### 1.1 La definición de Martin Fowler

> **Refactoring:** "A disciplined technique for restructuring an existing body of code, altering its internal structure without changing its external behavior."

La palabra clave es **sin cambiar el comportamiento externo**. Si el refactoring cambia lo que el código hace, no es refactoring — es un cambio funcional. Y los cambios funcionales necesitan otro proceso (requisitos, tests, approval).

### 1.2 El ciclo de refactoring

```text
1. Identificá un problema de diseño (código duplicado, función muy larga,
   acoplamiento excesivo, nombres confusos)
2. Asegurate de tener tests que cubran esa sección
3. Hacé un cambio CHIQUITO
4. Ejecutá los tests → deben pasar
5. Si no pasan → revertí el cambio (no lo "arregles" — revertí)
6. Repetí hasta que el diseño mejore
7. Commit → el mensaje debe decir QUÉ cambió de estructura, no QUÉ hace
```

### 1.3 La diferencia entre refactoring y "arreglar mientras codeo"

```text
Refactoring:                          "Arreglar mientras":
- Cambio deliberado                   - Cambio accidental
- Tests primero                       - Tests después (o nunca)
- Un cambio por vez                   - Muchos cambios juntos
- Comportamiento idéntico             - Comportamiento puede cambiar
- Commit separado                     - Commit mezclado con features
```

---

## 2. 🌟 La regla de oro: Boy Scout Rule

📖 **In English:** "Leave the campground cleaner than you found it." Every time you touch a piece of code, improve it slightly.

### 2.1 La regla

> **"Dejá el código un poco mejor de lo que lo encontraste."**

No tenés que refactorizar todo. Nadie te pide que arregles el sistema entero. Pero cada vez que tocás un archivo:

- Renombra una variable confusa
- Extraé una función chica
- Agregá un type hint
- Mejorá un nombre de función

5 minutos. Eso es todo. En un mes, 20 archivos mejoraron sin que nadie lo note.

### 2.2 Por qué es Senior

Un Mid ve un código feo y:

1. Lo ignora (la deuda sigue creciendo)
2. Quiere refactorizar todo (rompe todo, tarda 2 semanas, el negocio se queja)

Un Senior ve un código feo y:

1. Lo mejora un poco ahora (5 minutos)
2. Documenta qué más habría que hacer (para el próximo)
3. Sigue adelante

---

## 3. ⚖️ Refactoring vs Rewrite

📖 **In English:** Most rewrites fail. Senior engineers know when to refactor and when to rewrite — and try very hard to avoid rewrites.

### 3.1 El mito de la "reenescritura desde cero"

> **"Este código es una porquería. Reescribámoslo desde cero."**

Esta frase es una **red flag** gigante. La investigación de la industria muestra que las reescrituras desde cero tienen una tasa de fracaso del 70-80%.

**Por qué fracasan:**

1. **El código viejo tiene bugs conocidos.** El nuevo tendrá bugs nuevos (y no sabés cuáles).
2. **El código viejo tiene features que nadie recuerda.** "Ah, pero también hacía X" aparece cuando ya es tarde.
3. **El negocio no espera.** Mientras reescribís, el negocio quiere features nuevos.
4. **Perdés conocimiento tácito.** Edge cases que nadie documentó.

### 3.2 Cuándo refactorizar vs reescribir

| Situación | Refactorizar | Reescribir |
| :---------- | :------------- | :----------- |
| Código feo pero funciona ✅ | ✅ | ❌ |
| Código sin tests | ✅ (agregá tests primero) | ❌ |
| Deuda técnica acumulada | ✅ | ❌ |
| Código sin entender (nadie sabe cómo funciona) | ❌ (entendelo primero) | ❌ |
| Stack tecnológico muerto (Python 2, .NET Framework) | ❌ | ✅ |
| Requisitos cambiaron radicalmente | ❌ | 🟡 Depende |
| Código sin features nuevas hace 2+ años | ❌ | 🟡 Depende |

### 3.3 La pregunta que tenés que hacerte

> **"¿Cuánto tiempo lleva tener el sistema funcionando con los bugs actuales, vs cuánto tiempo lleva construir algo que funcione igual pero sin bugs?"**

La respuesta casi siempre es: **refactorizar incrementalmente**. Porque el sistema actual **ya funciona**. El nuevo sistema arranca desde cero.

---

## 4. 🧪 Characterization Tests

📖 **In English:** Before refactoring untested code, write characterization tests. They capture CURRENT behavior — not correct behavior, just what the code actually does.

### 4.1 El problema

Vas a refactorizar código legacy. No hay tests. No podés refactorizar sin tests, porque no sabés si cambiás el comportamiento.

**Solución:** no escribas tests de lo que el código DEBERÍA hacer. Escribí tests de lo que el código ACTUALMENTE hace.

### 4.2 Cómo se hace

```python
# Código legacy sin tests
def calcular_precio(item):
    if item.tipo == "A":
        return item.base * 1.21
    elif item.tipo == "B":
        return item.base * 1.105
    else:
        return item.base * 1.21  # ¿bug o feature? Lo descubrís con characterization tests
```

```python
# Characterization test — capturá el comportamiento actual
def test_calcular_precio_behavior():
    # Corré el código con inputs representativos y capturá outputs
    actual = calcular_precio(Item(tipo="A", base=100))
    # Si da 121, ese es el comportamiento actual. Lo documentás.
    assert actual == 121  # Esto es lo que HACE, no lo que DEBE hacer
    # La decisión de si 121 es correcto la toma el negocio
```

### 4.3 El proceso

1. **Ejecutá** el código con inputs representativos
2. **Capturá** el output exacto
3. **Escribí** un test que afirme ese output exacto
4. **Marcá** como "characterization test" (no como test de comportamiento correcto)

Ahora tenés una red de seguridad. Podés refactorizar y saber si el comportamiento cambió.

---

## 5. 🏗️ Strangler Fig Pattern

📖 **In English:** Replace a system incrementally by building new functionality around it and gradually routing less traffic to the old system, until it can be removed.

### 5.1 La idea

Un estrangulador (strangler fig) es una planta que crece alrededor de un árbol, eventualmente reemplazándolo. En software, construís el nuevo sistema alrededor del viejo y gradualmente redirigís el tráfico.

```text
Fase 1:             Fase 2:             Fase 3:
┌─────────┐        ┌─────────┐         ┌─────────┐
│ Usuario │        │ Usuario │         │ Usuario │
└────┬────┘        └────┬────┘         └────┬────┘
     │                  │                   │
     ▼                  ▼                   ▼
┌─────────┐        ┌──────────┐        ┌──────────┐
│ Sistema  │──▶     │ Router   │──▶     │ Nuevo    │
│ Viejo    │        ├──────────┤        │ Sistema  │
└─────────┘        │  Viejo   │        └──────────┘
                   │  (20%)   │
                   │  Nuevo   │
                   │  (80%)   │
                   └──────────┘
```

### 5.2 Cómo aplicarlo

**Paso 1:** Identificá un punto de entrada (API, cola de mensajes, endpoint web).
**Paso 2:** Agregá un router que pueda enviar tráfico al sistema viejo o al nuevo.
**Paso 3:** Implementá una funcionalidad en el nuevo sistema.
**Paso 4:** Redirigí tráfico de esa funcionalidad al nuevo sistema.
**Paso 5:** Verificá que funcione.
**Paso 6:** Redirigí más tráfico.
**Paso 7:** Cuando el viejo sistema no recibe más tráfico, eliminalo.

### 5.3 En scraping

```python
# Scraper legacy monolítico → refactoring a scraper por fuente

# Router que decide qué scraper usar
def scrape_fuente(fuente_id: str, url: str) -> dict:
    if fuente_id in NUEVOS_SCRAPERS:
        return scrape_nuevo(fuente_id, url)    # nuevo scraper
    else:
        return scrape_legacy(fuente_id, url)   # scraper viejo
```

Vas migrando fuente por fuente. Cada vez que migrás una, probás que funciona. Nunca tenés un "big bang".

---

## 6. 🌿 Branch by Abstraction

📖 **In English:** When you need to replace a component, create an abstraction layer that both the old and new implementation satisfy, then swap.

### 6.1 El problema

Tenés código que usa `requests` directamente. Querés migrar a `httpx`. Pero `scraper.py` llama a `requests.get()` en 50 lugares. Cambiar todo de una vez es riesgoso.

### 6.2 Cómo se hace

```python
# Paso 1: Creá una abstracción (interfaz) que encapsule el HTTP client
class HttpClient(ABC):
    @abstractmethod
    def get(self, url: str, **kwargs) -> HttpResponse: ...

    @abstractmethod
    def post(self, url: str, data: dict, **kwargs) -> HttpResponse: ...

# Paso 2: Implementá la abstracción con la tecnología VIEJA
class RequestsClient(HttpClient):
    def get(self, url, **kwargs):
        resp = requests.get(url, **kwargs)
        return HttpResponse(resp.status_code, resp.text, resp.headers)

    def post(self, url, data, **kwargs):
        resp = requests.post(url, json=data, **kwargs)
        return HttpResponse(resp.status_code, resp.text, resp.headers)

# Paso 3: Cambiá todos los callers para que usen la abstracción
# (esto es mecánico pero seguro si tenés tests)

# Paso 4: Implementá la abstracción con la tecnología NUEVA
class HttpxClient(HttpClient):
    def get(self, url, **kwargs):
        resp = httpx.get(url, **kwargs)
        return HttpResponse(resp.status_code, resp.text, resp.headers)

# Paso 5: Cambiá la implementación en un solo lugar (la fábrica)
def create_http_client() -> HttpClient:
    return HttpxClient()  # antes era RequestsClient()
```

### 6.3 Por qué funciona

La abstracción (interfaz) te permite cambiar la implementación sin tocar los callers. El cambio se hace en **un solo lugar**: la fábrica o el punto de inyección.

---

## 7. 🔄 Expand-Contract

📖 **In English:** Change an API or interface without breaking clients by first expanding (adding new functionality), then migrating clients, then contracting (removing old functionality).

### 7.1 El patrón

```text
Fase 1 — EXPAND:
  Agregá el nuevo parámetro/endpoint/columna
  El viejo sigue funcionando
  Ambos coexisten

Fase 2 — MIGRATE:
  Todos los callers usan el nuevo
  El viejo ya no se usa

Fase 3 — CONTRACT:
  Eliminá el viejo
  Solo queda el nuevo
```

### 7.2 Ejemplo: migrar una función

```python
# Fase 1: EXPAND — función vieja + nuevo parámetro opcional
def procesar_datos(datos: list, modo_legacy: bool = True) -> list:
    """Procesa datos.
    modo_legacy=True: comportamiento viejo (sincrónico)
    modo_legacy=False: comportamiento nuevo (async con batch)
    """
    ...

# Fase 2: MIGRATE — uno por uno, los callers pasan a modo_legacy=False
# scraper_a.py → modo_legacy=False ✅
# scraper_b.py → modo_legacy=False ✅
# scraper_c.py → modo_legacy=False ✅

# Fase 3: CONTRACT — eliminá el modo legacy
def procesar_datos(datos: list) -> list:
    """Procesa datos con batch processing async."""
    ...
```

### 7.3 Ejemplo en DB

```sql
-- Fase 1: EXPAND — agregá columna nueva (nullable, con default)
ALTER TABLE ScrapedData ADD processed_at_new DATETIME2 NULL;

-- Migración de datos (backfill) — podés hacerlo en batches
UPDATE ScrapedData SET processed_at_new = processed_at
WHERE processed_at_new IS NULL;

-- Fase 2: MIGRATE — todos los callers usan la nueva columna
-- ... (cambiás el código para que use processed_at_new en vez de processed_at)

-- Fase 3: CONTRACT — eliminá la columna vieja
ALTER TABLE ScrapedData DROP COLUMN processed_at;
```

---

## 8. 🏃 Parallel Run

📖 **In English:** Run old and new implementations simultaneously, compare results, and only switch when they match consistently.

### 8.1 El patrón

```python
def procesar_con_validacion(datos: dict) -> Resultado:
    resultado_viejo = procesar_viejo(datos)
    resultado_nuevo = procesar_nuevo(datos)

    if resultado_viejo != resultado_nuevo:
        # Logueá la diferencia para investigar
        logger.warning("parallel_run_mismatch",
                       input=datos,
                       old=resultado_viejo,
                       new=resultado_nuevo)
        # Devolvé el resultado viejo (seguro)
        return resultado_viejo

    return resultado_nuevo  # o resultado_viejo, da igual — son iguales
```

### 8.2 Cuándo usarlo

| Situación | Parallel Run |
| :---------- | :------------- |
| Refactoring de un algoritmo crítico | ✅ Siempre |
| Migración de un servicio externo | ✅ Recomendado |
| Cambio en lógica de precios/transformación | ✅ Obligatorio |
| Refactoring de UI | ❌ No aplica |
| Refactoring de DB (solo schema) | ❌ Usá Expand-Contract |

### 8.3 Monitoreo

```python
# Métricas para parallel run
PARALLEL_RUN_MISMATCH = Counter(
    'parallel_run_mismatch_total',
    'Mismatches between old and new implementation',
    ['component']
)

PARALLEL_RUN_SUCCESS = Counter(
    'parallel_run_success_total',
    'Matches between old and new implementation',
    ['component']
)

# Si PARALLEL_RUN_MISMATCH > 0, no podés cutover todavía
# Si PARALLEL_RUN_MISMATCH == 0 por N días, cutover es seguro
```

---

## 9. 🚩 Feature Flags

📖 **In English:** Feature flags let you turn functionality on/off without deploying. Essential for safe rollouts and refactoring.

### 9.1 El concepto

En vez de deployar para activar/desactivar código, usá flags que se evalúan en runtime.

```python
# Config en LaunchDarkly, Split, o un archivo JSON
feature_flags = {
    "nuevo_parser_scraper_a": False,
    "batch_inserts": True,
    "nuevo_algoritmo_merge": False,
}

def parsear_fuente_a(html: str) -> dict:
    if feature_flags["nuevo_parser_scraper_a"]:
        return parser_nuevo(html)
    return parser_viejo(html)
```

### 9.2 Feature flags para refactoring

| Uso | Cómo |
| :---- | :----- |
| **Canary** | Activá el flag para el 1% de los usuarios, monitoreá, subí gradualmente |
| **Kill switch** | Si el nuevo código falla, desactivás el flag al instante (sin deploy) |
| **A/B testing** | Comparás resultados del viejo vs nuevo |
| **Branch by abstraction** | El flag decide qué implementación usar |
| **Release toggling** | Codeás el feature pero lo activás cuando está listo |

### 9.3 Deuda técnica de feature flags

Cada flag que agregás es deuda técnica. Los flags deben:

- Tener un owner
- Tener una fecha de expiración
- Ser eliminados cuando ya no se necesitan

> **Un flag permanente es una configuración, no un feature flag. Si no pensás eliminar el flag, no es un feature flag.**

---

## 10. 🗄️ Database Refactoring

📖 **In English:** Database changes are the riskiest refactoring. They require Expand-Contract, zero-downtime migrations, and careful backfill strategies.

### 10.1 Principios para migraciones seguras

1. **Nunca eliminés una columna que todavía usan los callers en producción.**
2. **Agregá columnas como NULL al principio, backfill después.**
3. **Los cambios de schema deben ser reversibles.** Siempre tené un rollback script.
4. **No mezcle's cambios de schema con cambios de código en el mismo deploy.** Separalos.
5. **Las migraciones lentas (> 1 hora) necesitan planificación aparte** (batch processing, baja concurrencia).

### 10.2 Estrategias por tipo de cambio

| Cambio | Estrategia | Tiempo |
| :------- | :----------- | :------- |
| Agregar columna nullable | `ALTER TABLE ADD` | Segundos |
| Agregar columna con default | `ALTER TABLE ADD` + `WITH VALUES` (SQL Server) o backfill post-deploy | Puede ser larga |
| Agregar NOT NULL a columna existente | Validá que todos los registros tengan valor, después `ALTER TABLE ALTER COLUMN` | Segundos si no hay datos |
| Agregar índice | `CREATE INDEX` con `ONLINE=ON` (SQL Server) | Puede ser larga pero no bloquea |
| Renombrar columna | Creá la nueva, backfill, migrá callers, eliminá la vieja (Expand-Contract) | Días |
| Cambiar tipo de columna | Creá la nueva columna, backfill, migrá callers, eliminá la vieja | Días |

### 10.3 Backfill de datos

```python
def backfill_columna(session, batch_size=1000):
    """Backfill datos en batches para no lockear la tabla."""
    last_id = 0
    total = 0
    while True:
        registros = session.execute(
            text("""
                SELECT TOP (:batch_size) Id, viejo_valor
                FROM Tabla
                WHERE Id > :last_id AND nuevo_valor IS NULL
                ORDER BY Id
            """),
            {"batch_size": batch_size, "last_id": last_id}
        ).fetchall()

        if not registros:
            break

        for reg in registros:
            session.execute(
                text("UPDATE Tabla SET nuevo_valor = :valor WHERE Id = :id"),
                {"valor": transformar(reg.viejo_valor), "id": reg.Id}
            )
        session.commit()
        last_id = registros[-1].Id
        total += len(registros)
        logger.info("backfill_progress", table="Tabla", rows=total)

    logger.info("backfill_complete", table="Tabla", total=total)
```

---

## 11. ⛔ Cuando NO refactorizar

📖 **In English:** Not all code is worth refactoring. Senior engineers know when to leave bad code alone.

### 11.1 Las 4 reglas

```text
1. Código que va a ser reemplazado pronto
   No refactorices algo que va a desaparecer en 2 meses.
   Mejor invertí el tiempo en el reemplazo.

2. Código que nadie entiende y nadie toca
   Si un código feo pero funciona y NADIE lo va a tocar,
   refactorizarlo es riesgo sin beneficio.

3. Código sin tests y sin posibilidad de agregarlos
   Si no podés escribir characterization tests
   (ej: dependencias imposibles de mockear),
   el refactoring es demasiado riesgoso.

4. Código que es feo PERO la mejora no justifica el riesgo
   No todo código feo merece ser lindo.
   A veces "bueno suficiente" es suficiente.
```

### 11.2 La trampa del refactoring perpetuo

Algunos devs se obsesionan con el código "perfecto" y nunca terminan nada. Refactorean por refactorear. Esto es tan malo como tener código sin refactorear.

> **Refactoreá con propósito.** Si no hay un beneficio medible (menos bugs, más velocidad de desarrollo, menos tiempo de onboarding), reconsiderá si vale la pena.

---

## 12. 🎤 En la entrevista — Cómo hablar de refactoring como Senior

📖 **In English:** Interview questions about refactoring test your risk management, not your refactoring skills.

### 12.1 Qué evalúan realmente

Cuando preguntan "¿cómo refactorizarías este código?" están evaluando:

| Señal | Lo que muestra |
| :------ | :--------------- |
| **Preguntás por tests primero** | Sabés que sin tests, refactoring es peligroso |
| **Mencionás riesgo** | No asumís que todo cambio es seguro |
| **Proponés cambios chicos** | Sabés que los cambios grandes rompen cosas |
| **Mencionás feature flags o parallel run** | Tenés estrategias de mitigación |
| **Identificás cuándo NO refactorizar** | Tenés criterio, no solo entusiasmo |

### 12.2 Estructura de respuesta

```text
"Este código tiene [problema]. Para refactorizarlo:

1. Primero, escribiría characterization tests que capturen el
   comportamiento actual — sin tests, cualquier cambio es ciego.

2. Después, aplicaría [patrón concreto: Extract Method, Branch by Abstraction,
   Strangler Fig, etc.] para mejorar [aspecto específico].

3. Durante el cambio, usaría [estrategia de mitigación: parallel run,
   feature flags, canary release] para minimizar riesgo.

4. Monitorearía [métrica clave] para detectar regresiones.

5. Solo después de confirmar que el nuevo código funciona,
   eliminaría el código viejo.

El trade-off: este refactoring lleva [estimación] y durante ese tiempo
no estoy haciendo features nuevos. La justificación es que [beneficio].
```

### 12.3 Ejemplo completo

> **Entrevistador:** "Este scraper tiene un parser monolítico de 800 líneas. ¿Cómo lo refactorizarías?"

```text
Senior:

"Antes de empezar, quiero entender el riesgo. ¿Este código tiene tests?

Asumiendo que no: mi primer paso sería escribir characterization tests.
Correría el scraper con datos reales guardados (HTML de cada fuente),
capturaría los outputs actuales, y los pondría en tests.

Después, aplicaría el Strangler Fig Pattern. Identificaría cada fuente
como un parser independiente. Crearía una interfaz Parser con un método
`parse(html) -> dict`. Migraría fuente por fuente a un parser dedicado,
usando un router que decida qué parser usar según la fuente.

Cada migración de fuente sería un cambio chico, testeable, reversible.
Si una fuente nueva da problemas, solo afecta a esa fuente — no a las otras.

El beneficio: ahora cada fuente tiene su propio parser. Si una fuente
cambia su HTML, solo toco ese parser. El riesgo de cambio colateral
se reduce de 'puede romper cualquier cosa' a 'solo rompe esta fuente'."

¿Ves? El candidato no habló de sintaxis ni de patrones de diseño abstractos.
Habló de: tests primero, Strangler Fig, migración incremental, aislamiento de riesgo.
```

---

## 🔍 Resumen Ejecutivo

```text
┌──────────────────────────────────────────────────────────────┐
│           REFACTORING STRATEGIES EN 30 SEGUNDOS               │
├──────────────────────────────────────────────────────────────┤
│ 1. Tests primero → sin tests, no refactorices                │
│ 2. Cambios chicos → un refactoring por vez                   │
│ 3. Strangler Fig → reemplazá incrementalmente                │
│ 4. Expand-Contract → APIs y DBs sin downtime                 │
│ 5. Feature Flags → activación sin deploy                     │
│ 6. Parallel Run → compará resultados viejos vs nuevos        │
│ 7. Boy Scout Rule → mejora un poco cada vez                  │
│ 8. Sabé cuándo NO refactorizar → no todo lo merece          │
└──────────────────────────────────────────────────────────────┘
```

| Patrón | Para qué |
| :------- | :--------- |
| **Characterization Tests** | Testear código sin tests |
| **Strangler Fig** | Reemplazar un sistema entero incrementalmente |
| **Branch by Abstraction** | Cambiar una dependencia interna |
| **Expand-Contract** | Migrar APIs/DBs sin downtime |
| **Parallel Run** | Comparar comportamiento de新旧 implementaciones |
| **Feature Flags** | Activar/desactivar código sin deploy |
| **Boy Scout Rule** | Mejora incremental continua |

---

*Compañero de teoría de Debugging (20-debugging-methodology.md) y Technical Debt (25-technical-debt-management.md). Juntos forman el tridente de "cómo mejorar código legacy sin morir en el intento".*
