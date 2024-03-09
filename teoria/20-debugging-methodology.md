# 🐛 Debugging Methodology — Cómo diagnosticar como Senior

> Saber escribir código te hace dev. Saber **encontrar bugs en código que no escribiste** te hace Senior. Esta teoría no es sobre herramientas (pdb, gdb, strace) — es sobre **cómo pensar** cuando algo falla y no sabés por qué.
>
> **Peso en entrevista:** 🔴🔴 Las preguntas de debugging son las que más filtran Seniors. "Se cayó en producción, ¿qué hacés?" es una pregunta que mata el 60% de los candidatos.

---

## 📖 Tabla de contenidos

| # | Sección | Qué te llevás |
| --- | --------- | --------------- |
| 1 | El mindset del debugger | El error más común que cometen los Mid |
| 2 | Metodología científica aplicada | Hipótesis → predicción → experimento |
| 3 | El árbol de decisión del debugging | Cómo navegar un sistema que no conocés |
| 4 | Reproducir el bug | Sin reproducción, no hay diagnóstico |
| 5 | Read the damn logs | Cómo leer logs como un forense |
| 6 | Binary Search sobre código | Encontrar la línea exacta sin leer todo |
| 7 | Rubber Duck Debugging | Cómo usarlo bien (no es solo hablar con un pato) |
| 8 | Debugging proactivo | Cómo prevenir bugs diseñando para debuggear |
| 9 | Debugging en producción | Sin hacer más daño |
| 10 | Debugging de sistemas distribuidos | El infierno del "anda en mi máquina" |
| 11 | Debugging de scraping | Casos específicos del stack |
| 12 | En la entrevista | Cómo resolver debugging en vivo |

---

## 1. 🧠 El mindset del debugger

📖 **In English:** The #1 debugging mistake is starting with "I know what's wrong" instead of "I don't know what's wrong yet."

### 1.1 El error más común

```text
Bugs: "El scraper no está insertando datos."

Developer Mid: "Ah, seguro es un problema de conexión a la DB."
              → Cambia la connection string → no funciona
              → "Debe ser el firewall"
              → Deshabilita firewall → no funciona
              → "Debe ser el driver ODBC"
              → Cambia driver → no funciona
              → 2 horas perdidas. Todavía no sabe qué pasa.

Developer Senior: "No sé qué está pasando. Voy a recopilar datos."
                → Revisa logs del scraper → "No hay error de conexión"
                → Revisa logs de la DB → "Las queries llegan pero no insertan"
                → Revisa la query → "El MERGE tiene un typo en ON"
                → 15 minutos. Bug encontrado.
```

**La diferencia:** el Mid asume, el Senior **investiga**. El Mid piensa "conozco este error", el Senior piensa "esto es un misterio que tengo que resolver".

### 1.2 Los 3 principios del debugging Senior

| Principio | En palabras simples |
| :---------- | :-------------------- |
| **1. No asumas nada** | Todo puede estar fallando. Tu primera hipótesis probablemente está mal. |
| **2. Una cosa a la vez** | Cambiá una variable por vez. Si cambiás 3 cosas y funciona, no sabés qué lo arregló. |
| **3. Los bugs no aparecen de la nada** | Algo cambió. Encontrá qué. Último deploy, cambio de config, nueva versión de dependencia. |

### 1.3 La primera pregunta

Antes de hacer CUALQUIER cosa, preguntate:

> **"¿Qué evidencia tengo de que éste es el problema?"**

Si la respuesta es "ninguna, es un presentimiento", **no accionés todavía**. Recopilá datos primero.

---

## 2. 🔬 Metodología científica aplicada

📖 **In English:** Debugging IS the scientific method. Form a hypothesis, predict an outcome, run an experiment, observe, and conclude.

### 2.1 El ciclo

```
1. Observación  ──→  "El scraper no inserta datos"
                       ↓
2. Hipótesis    ──→  "La DB está caída"
                       ↓
3. Predicción   ──→  "Si intento conectarme con un cliente SQL, va a fallar"
                       ↓
4. Experimento  ──→  Conectarse con Azure Data Studio a la DB
                       ↓
5. Resultado    ──→  ✅ Se conecta bien
                       ↓
6. Conclusión   ──→  Hipótesis INCORRECTA. Nueva hipótesis.
```

### 2.2 El error más común en el ciclo

Saltar de observación a experimento sin hipótesis explícita.

```text
❌ Mal:
  "El scraper falla. Probemos cambiando la connection string."
  (no hay hipótesis, estás probando al azar)

✅ Bien:
  "El scraper falla. Mi hipótesis es que la DB cambió su endpoint.
   Predicción: si reviso la config, el endpoint es incorrecto.
   Experimento: leer la config del scraper."
```

### 2.3 El "debugging shotgun" (y por qué evitarlo)

El shotgun approach es cambiar muchas cosas a la vez esperando que algo funcione.

```text
❌ Shotgun:
  "Actualicemos la lib, cambiemos la config, borremos la cache,
   y reiniciemos el container." (todo a la vez)

✅ Targeted:
  "Hipótesis: la lib de scraping se actualizó y cambió la API.
   Predicción: el error menciona un método que no existe.
   Experimento: revisar el traceback."
```

---

## 3. 🌳 El árbol de decisión del debugging

📖 **In English:** When facing an unknown bug, follow a decision tree: where is the failure? Frontend? Backend? Network? Database? Narrow the scope systematically.

### 3.1 El árbol base

```
¿El sistema funciona?
├── Sí → ¿Hay un bug report? → Debuggeá el caso específico
└── No → ¿Qué está roto?
         ├── ¿El scraper no corre? → Revisá logs de inicio, errores de import
         ├── ¿El scraper corre pero no produce datos?
         │   ├── ¿Llega a la fuente externa? → Revisá HTTP status, timeouts
         │   ├── ¿La fuente responde pero no parsea? → Revisá estructura HTML
         │   └── ¿Parsea pero no inserta en DB?
         │       ├── ¿Error de conexión? → Revisá DB endpoint, credenciales
         │       ├── ¿Error de query? → Revisá sintaxis SQL, tipos de datos
         │       └── ¿Todo OK pero no hay datos? → Revisá lógica de INSERT/MERGE
         └── ¿El scraper corre pero da datos incorrectos?
             ├── ¿Error en parsing? → Revisá selectors, encoding
             └── ¿Error en transformación? → Revisá lógica de limpieza, tipos
```

### 3.2 Cómo navegarlo

La regla de oro: **dividí el sistema en capas y verificalas una por una.**

```
[Fuente externa] → [HTTP client] → [Parser] → [Transformer] → [DB]
      1                  2              3            4            5
```

Para cada capa, preguntate: "¿esta capa funciona correctamente?" y respondé con un experimento, no con una suposición.

### 3.3 Ejemplo guiado

```text
Bug: "El scraper de boletines oficiales no está insertando datos nuevos."

Paso 1 — ¿La fuente externa funciona?
  Experimento: curl -I https://fuente.com/boletin
  Resultado: HTTP 200 ✅

Paso 2 — ¿HTTP client funciona?
  Experimento: revisar logs del scraper → "HTTP 200 OK"
  Resultado: ✅

Paso 3 — ¿El parser funciona?
  Experimento: loguear el HTML recibido y ver si los selectors matchean
  Resultado: ❌ El HTML cambiô, el selector '.contenido' ya no existe
  → Bug encontrado en 10 minutos
```

---

## 4. 🔍 Reproducir el bug

📖 **In English:** You can't fix what you can't reproduce. The first goal is always: make it fail reliably.

### 4.1 Sin reproducción no hay diagnóstico

Si no podés reproducir el bug, no podés:

- Confirmar que lo entendés
- Probar que lo arreglaste
- Verificar que no vuelve a aparecer

### 4.2 Cómo reproducir

1. **Encontrá el input exacto.** ¿Qué datos, qué URL, qué hora, qué usuario?
2. **Encontrá las condiciones exactas.** ¿Qué versión, qué config, qué estado del sistema?
3. **Aislá la variable.** ¿El bug pasa siempre o intermitentemente?
4. **Minimizá el caso.** El input más simple que reproduce el bug.

### 4.3 Bugs intermitentes (los peores)

```text
Bug: "A veces el scraper duplica filas, pero no siempre."

Estrategia:
1. Buscá el patrón: ¿pasa cuando la fuente responde lento? ¿cuando hay muchos workers?
2. Agregá logging específico para capturar el estado cuando ocurre
3. Si no podés reproducir, instrumentá y esperá
4. Hipótesis común: el MERGE no tiene criterio único correcto, o hay race condition entre workers
```

---

## 5. 📖 Read the Damn Logs (RTDL)

📖 **In English:** Most bugs are immediately visible in logs if you bother to read them carefully. Logs are not optional reading — they're the first place to look.

### 5.1 El mantra

> **Antes de cambiar cualquier código, leé los logs completos. No solo el último error. Los últimos 5 minutos. Buscá el contexto del error.**

### 5.2 Cómo leer logs como Senior

| Nivel | Qué buscar |
| :------ | :----------- |
| 🟢 Info | Flujo normal: "scraper started", "processing URL X", "inserted N rows" |
| 🟡 Warning | Anomalías no críticas: "slow query (2.3s)", "retry attempt 2/3" |
| 🔴 Error | Fallos: "connection refused", "timeout", "duplicate key" |
| 🔵 Trace | Stack trace completo con líneas de código |

### 5.3 Patrones que delatan bugs

| Patrón en logs | Posible causa |
| :--------------- | :-------------- |
| Error repetido exactamente cada N minutos | Timeout → retry → timeout loop |
| Error que aparece y desaparece sin patrón | Race condition, recurso compartido |
| Error solo en un worker | Config por worker, límite de memoria |
| Error después de un warning | Causa raíz está antes del error |
| Sin logging antes del error | El bug está en código sin logging |

### 5.4 Ejercicio mental

> Tenés estos logs. Encontrá el bug:
>
> ```
> [10:00:01] INFO  - Processing URL https://fuente.com/data
> [10:00:02] INFO  - HTTP 200 OK (1.2s)
> [10:00:03] WARN  - Slow query (3.1s): INSERT INTO ScrapedData...
> [10:00:04] ERROR - Duplicate key violation
> [10:00:04] INFO  - Retrying...
> [10:00:05] INFO  - HTTP 200 OK (1.1s)
> [10:00:06] WARN  - Slow query (3.0s): INSERT INTO ScrapedData...
> [10:00:07] ERROR - Duplicate key violation
> [10:00:08] INFO  - Retrying...
> ```
>
> **Diagnóstico:** El MERGE no está funcionando como UPSERT. El INSERT intenta insertar un registro que ya existe. El retry no cambia nada porque la data es la misma. **Causa raíz:** El `ON` del MERGE no matchea bien, o el criterio de unicidad está mal definido.

---

## 6. 🔎 Binary Search sobre código

📖 **In English:** When reading code to find a bug, don't read linearly. Use binary search: find the middle point, check if the bug is before or after, and halve the search space.

### 6.1 El método

Cuando un bug está en un código largo (500+ líneas) y no sabés dónde, no leas línea por línea.

```text
Código: 500 líneas de scraper que no inserta datos.

1. Mitad del código (línea 250):
   → Agregá un log: print("Llegué a línea 250")
   → Si el log aparece → bug está DESPUÉS de línea 250
   → Si el log no aparece → bug está ANTES de línea 250

2. Repetís en la mitad de la sección restante.
3. En 3-4 pasos (500 → 250 → 125 → 62 → 31) encontraste la zona.
```

### 6.2 No es solo para lineas

También aplica a:

| Búsqueda binaria sobre | Ejemplo |
| :----------------------- | :-------- |
| Commits de git | `git bisect` para encontrar qué commit introdujo el bug |
| Versiones de dependencias | Probar versión anterior para ver si era un cambio en la lib |
| Configuraciones | Desactivar features de a mitades |
| Datos de entrada | Probar subsets de datos para aislar el input problemático |

### 6.3 Git bisect (lo que un Senior sabe)

```bash
# Empezar bisect
git bisect start
git bisect bad          # versión actual está rota
git bisect good v1.0    # versión donde funcionaba

# Git te checkoutea el commit del medio. Probás.
# Decís si está bueno o malo:
git bisect good   # si funciona
git bisect bad    # si no funciona

# En ~log2(N) pasos, git te dice exactamente qué commit introdujo el bug.
```

> **Esto es O(log N) commits revisados vs O(N) revisando commits de a uno. Un Senior sabe esto y lo usa.**

---

## 7. 🦆 Rubber Duck Debugging (bien usado)

📖 **In English:** Rubber duck debugging means explaining the problem out loud to someone (or something) — and realizing the solution mid-explanation.

### 7.1 Por qué funciona

Cuando explicás un problema en voz alta, tu cerebro cambia de modo. En vez de pensar **en el problema**, pensás **en cómo comunicar el problema**. Ese cambio de perspectiva suele revelar lo que estás pasando por alto.

### 7.2 Cómo usarlo bien

No alcanza con hablarle a un pato de goma. La estructura importa:

```text
1. "El sistema hace [X]"
2. "Se supone que debería hacer [Y]"
3. "La diferencia entre X e Y es [Z]"
4. "Mi hipótesis es que el problema está en [componente]"
5. "Porque [evidencia]"
6. "Voy a probar [experimento] para confirmar"

→ En el paso 3 o 4, suele aparecer el bug.
```

### 7.3 En la práctica

Cuando estés atascado, abrí un editor vacío y **escribí** el problema como se lo explicarías a un colega. No hace falta que nadie lo lea — el acto de escribir fuerza la claridad.

---

## 8. 🛡️ Debugging proactivo

📖 **In English:** The best debugging is preventing bugs from being hard to find. Design your code for debuggability from day one.

### 8.1 Escribí código debuggeable

```python
# ❌ Difícil de debuggear
def scrape(url):
    data = requests.get(url)
    return parse(data)

# ✅ Fácil de debuggear
def scrape(url: str, request_id: str) -> list[dict]:
    logger.info("scraping_start", url=url, request_id=request_id)
    try:
        response = requests.get(url, timeout=30)
        response.raise_for_status()
    except requests.RequestException as e:
        logger.error("http_error", url=url, error=str(e), request_id=request_id)
        raise

    logger.info("http_success", url=url, status=response.status_code,
                size=len(response.content), request_id=request_id)
    data = parse(response.text)
    logger.info("parsed_entries", url=url, count=len(data), request_id=request_id)
    return data
```

La diferencia: cuando falla, sabés EXACTAMENTE en qué paso.

### 8.2 Logging que no falla cuando más lo necesitás

| Regla | Por qué |
| :------ | :-------- |
| Loggeá siempre entrada y salida de funciones críticas | Sabés por dónde pasó el flujo |
| Incluí un request_id o correlation_id | Podés seguir un request a través de todo el sistema |
| NO loggees datos sensibles (passwords, tokens) | Seguridad |
| Loggea el error COMPLETO, no solo el mensaje | El traceback tiene info que el mensaje no |
| Usá structured logging (JSON) | Podés buscar, filtrar, y analizar |

### 8.3 Agregá healthchecks y métricas

```python
# Saber que algo anda mal ANTES de que el usuario lo reporte
@scraper.healthcheck
def health():
    return {
        "last_run": last_run_time,
        "success_rate": recent_success_count / max(recent_total, 1),
        "avg_duration": avg_duration_seconds,
        "db_connected": db_pool.is_connected(),
    }
```

---

## 9. 🏢 Debugging en producción (sin hacer más daño)

📖 **In English:** Production debugging is different. You can't add print statements. You can't restart freely. You can't break things.

### 9.1 Las reglas de oro

```
┌───────────────────────────────────────────────┐
│ 1. No empeorés el problema.                   │
│    Si no sabés qué está pasando,              │
│    la acción más segura es NO ACCIONAR.       │
├───────────────────────────────────────────────┤
│ 2. Primero contené, después diagnosticá.      │
│    → ¿El bug está afectando usuarios?         │
│    → Detené la funcionalidad si es necesario  │
│    → Después investigá la causa raíz           │
├───────────────────────────────────────────────┤
│ 3. Cuando actúes, una cosa a la vez.          │
│    Cambiá 1 variable, esperá, medí.           │
│    Si cambiás 5 cosas y funciona,             │
│    no sabés qué lo arregló.                   │
├───────────────────────────────────────────────┤
│ 4. Documentá todo lo que hacés.               │
│    En un incidente real, el tiempo es crítico │
│    y la memoria es falible.                   │
└───────────────────────────────────────────────┘
```

### 9.2 Herramientas de debugging en producción

| Herramienta | Para qué | Como Senior la usás |
| :------------ | :--------- | :-------------------- |
| **Logs estructurados** (JSON + correlation_id) | Seguir un request a través del sistema | `grep request_id=abc logs/app.log \| jq` |
| **Métricas** (Prometheus + Grafana) | Ver tendencias, no instantes | "El error rate empezó a subir a las 14:30, que coincide con el deploy" |
| **Trazas** (distributed tracing) | Ver dónde se pierde el tiempo | "El 90% del tiempo de la request está en la llamada a la API externa" |
| **Feature flags** | Desactivar features sin deploy | "Desactivo el nuevo parser y el sistema vuelve a la normalidad → el bug está ahí" |
| **Debug endpoints** | Endpoints internos que exponen estado | `GET /debug/scraper/status` → último run, errores recientes |

### 9.3 Debugging remoto (sin acceso al server)

No siempre podés conectarte al servidor. Cuando no:

```text
1. Revisá logs actuales
2. Revisá métricas (Grafana) — ¿cambio repentino? ¿tendencia gradual?
3. Revisá errores recientes en tu sistema de alertas
4. Agregá logging adicional (con feature flag, no deploy nuevo)
5. Si podés, reproducí localmente con los mismos datos
```

---

## 10. 🌐 Debugging de sistemas distribuidos

📖 **In English:** Distributed systems debugging is the hardest. Failures become partial, log ordering is unreliable, and the same request may touch 10 services.

### 10.1 Lo que cambia

```text
Sistema monolítico:           Sistema distribuido:
  Una llamada → un log       Una llamada → 10 logs en 10 servicios
  Una transacción → ACID      Una operación → consistencia eventual
  Un error → stack trace      Un error → "algo falló en algún lado"
```

### 10.2 El framework para debugging distribuido

**Paso 1 — ¿Dónde está el error?**

- Usá correlation IDs para seguir el request
- Revisá el service mesh / API gateway (ahí se ve si una llamada falló)
- Si tenés tracing distribuido (Jaeger, Zipkin), seguí la traza

**Paso 2 — ¿Es un error o un síntoma?**

- "Timeout en servicio X" puede ser porque X está lento, o porque el caller no esperó suficiente, o porque la red está congestionada
- No confundas síntoma con causa

**Paso 3 — ¿Es nuevo o siempre estuvo?**

- Si el error es nuevo → algo cambió. Último deploy, cambio de config, nuevo pico de tráfico
- Si siempre estuvo → es un bug no detectado. Diseño incorrecto, no regresión

### 10.3 Las 4 causas más comunes

| Causa | Cómo detectarla |
| :------ | :---------------- |
| **Network partition** | Timeouts en múltiples servicios a la vez, no en uno solo |
| **Cascading failure** | Servicio A falla → B recibe más carga → B falla → C recibe toda la carga → cascada |
| **Resource exhaustion** | Slowdown gradual. Memory leak, connection pool agotado |
| **Race condition** | Error intermitente que no aparece con baja carga |

---

## 11. 🕷️ Debugging de scraping (casos específicos)

📖 **In English:** Scraping has unique debugging challenges: changing HTML, anti-bot measures, rate limiting, data quality issues.

### 11.1 Problemas comunes y su diagnóstico

| Síntoma | Posibles causas | Qué revisar |
| :-------- | :---------------- | :------------ |
| Scraper no recibe datos | Fuente caída, bloqueo IP, CAPTCHA | HTTP status code, response cuerpo, headers |
| Scraper recibe HTML distinto | A/B testing, geo-location, session | User-Agent, cookies, headers, comparar HTML |
| Datos incompletos | Parser no actualizado, lazy loading | Ver HTML crudo vs renderizado, check selectors |
| Datos duplicados | MERGE mal config, race condition | Criterio ON del MERGE, unique constraints |
| Scraper lento | Sin conexiones reutilizadas, sin caché | Pool HTTP, caché DNS, compression |
| Scraper crashea intermitentemente | Memory leak, timeout sin manejar | Logs de OOM, traceback completo |

### 11.2 Cómo debuggear un parser

```python
# ❌ Así no
def parse(html: str) -> dict:
    return {
        "nombre": html.select(".name")[0].text,     # Crash si no hay match
        "precio": float(html.select(".price")[0].text.replace("$", "")),
    }

# ✅ Así sí
def parse(html: str) -> dict | None:
    nombre_el = html.select(".name")
    if not nombre_el:
        logger.warning("selector_not_found", selector=".name",
                       html_snippet=html[:500])  # guardá el HTML para analizar
        return None

    precio_el = html.select(".price")
    if not precio_el:
        logger.warning("selector_not_found", selector=".price",
                       html_snippet=html[:500])
        return None

    return {
        "nombre": nombre_el[0].text.strip(),
        "precio": parse_precio(precio_el[0].text),
    }

def parse_precio(text: str) -> float | None:
    """Intenta parsear un precio, devuelve None si falla."""
    try:
        return float(text.replace("$", "").replace(",", "").strip())
    except (ValueError, AttributeError) as e:
        logger.error("price_parse_error", text=text, error=str(e))
        return None
```

**El principio:** cada selector que puede fallar debe ser verificado individualmente, y el error debe loggearse con suficiente contexto para debuggear sin tener que scrapear de nuevo.

### 11.3 Debugging de anti-detección

| Síntoma | Causa probable | Fix |
| :-------- | :--------------- | :---- |
| HTTP 403 | IP bloqueada, User-Agent detectado | Proxies rotatorios, User-Agent real |
| HTTP 429 | Rate limiting | Backoff exponencial, jitter |
| HTML vacío o CAPTCHA | Detección de bot | Headers completos, cookies, delays |
| HTTP 200 pero sin datos | JS requerido, API call needed | Playwright, análisis de XHR |
| Redirect infinito | Session inválida | Cookies de sesión, login previo |

---

## 12. 🎤 En la entrevista — Cómo resolver debugging en vivo

📖 **In English:** Interview debugging tests your process, not your tools. Think aloud, form hypotheses, run experiments, and iterate.

### 12.1 Qué evalúan realmente

Cuando te dan un bug para resolver en vivo, NO están evaluando si lo resolvés. Están evaluando:

| Señal | Lo que muestra |
| :------ | :--------------- |
| **Pensás en voz alta** | No te quedás en silencio. El entrevistador necesita ver tu proceso. |
| **Formás hipótesis antes de accionar** | No probás al azar. Tenés un método. |
| **Leé los errores completos** | No mirás solo la última línea del traceback. Leés todo. |
| **Pedís información** | Sabés qué datos necesitás y preguntás por ellos. |
| **Ajustás según resultados** | Si una hipótesis falla, pasás a la siguiente sin frustración. |
| **Encontrás el bug** | Bonus. Pero el proceso vale más que el resultado. |

### 12.2 El framework para debugging en entrevista

```text
1. "Dame un momento para leer el error completo."
   → Leé el traceback COMPLETO en voz alta.
   → No te apresures.

2. "Mi hipótesis inicial es que [causa probable]."
   → Basada en [evidencia del error].
   → Si no tenés evidencia, decí: "No tengo una hipótesis clara aún.
      Voy a recopilar más datos."

3. "Para confirmar, me gustaría [experimento]."
   → "Revisar los logs justo antes del error."
   → "Verificar la entrada que causó el crash."
   → "Aislar esta función y probarla con ese input."

4. Según el resultado:
   → Si la hipótesis es correcta → "Confirmado. La solución es [X]."
   → Si es incorrecta → "Hipótesis descartada. Nueva hipótesis: [Y]."

5. "La causa raíz es [Z]. La solución es [W]."
   → Y mencioná cómo prevenir que vuelva a pasar.
```

### 12.3 Ejemplo completo

> **Entrevistador:** "Acá hay un scraper que de repente dejó de insertar datos. No hay error en los logs."

```text
Candidato Senior:

"Bien, déjame leer el código completo primero." (lee en voz alta)

"El scraper tiene 3 partes: HTTP request, parsing, e insert en DB.
Como no hay error en logs, puede ser que:
 1. El HTTP request no se está haciendo (pero no hay error de conexión)
 2. El parser devuelve 0 resultados (pero no loggea eso)
 3. El insert se hace pero con datos vacíos

Mi primera hipótesis: el parser no encuentra los selectors porque
el HTML cambió, pero no loggea ese caso (vemos que usa `[0]` sin verificar).

Para confirmar: agregaría un log inmediatamente después del parse
para ver cuántos resultados devuelve. Si devuelve 0, el bug está ahí.

... (simula el experimento)

Confirmado: el parser devuelve 0 resultados porque el selector
'.listado-item' ya no existe en el HTML nuevo.

La solución es:
1. Actualizar el selector al nuevo formato
2. Y más importante: agregar validación — si el parser devuelve 0,
   loguear un WARNING con el HTML snippet para que podamos debuggear
   la próxima vez sin tener que esperar a que alguien lo note."
```

### 12.4 Errores que matan tu candidatura

| Error | Por qué |
| :------ | :-------- |
| "No sé, nunca vi este error" | No mostrás proceso de investigación |
| Empezar a cambiar código inmediatamente | No diagnosticás, estás probando al azar |
| Ignorar el traceback completo | El error está en los detalles |
| Quedarte en silencio > 30 segundos | El entrevistador no sabe qué estás pensando |
| Decir "en mi máquina funciona" | No reconocés que el entorno importa |
| Frustrarte cuando una hipótesis falla | No mostrás resiliencia |

---

## 🔍 Resumen Ejecutivo

```text
┌──────────────────────────────────────────────────────────────┐
│               DEBUGGING METHODOLOGY EN 30 SEGUNDOS            │
├──────────────────────────────────────────────────────────────┤
│ 1. No asumas — investigá. "No sé qué pasa, voy a ver."       │
│ 2. Hipótesis → Predicción → Experimento → Conclusión         │
│ 3. Dividí el sistema en capas y verifica una por una         │
│ 4. Cambiá una variable por vez                               │
│ 5. Leé los logs COMPLETOS antes de cambiar código            │
│ 6. Si no podés reproducir, no podés arreglar                 │
│ 7. Binary search sobre código, commits, configs              │
│ 8. Escribí código debuggeable desde el día 1                 │
└──────────────────────────────────────────────────────────────┘
```

| Principio | Una línea |
| :---------- | :---------- |
| **Mindset** | No asumas nada — todo puede estar roto |
| **Método científico** | Hipótesis → predicción → experimento → conclusión |
| **Capas** | Dividí el sistema, verificá cada capa por separado |
| **Una variable** | Cambiá una cosa por vez |
| **Logs** | Leelos completos antes de tocar código |
| **Reproducción** | Sin reproducción no hay fix |
| **Binary search** | Buscá en O(log N), no en O(N) |
| **Proactivo** | Diseñá para debuggear desde el día 1 |

---

*Compañero directo de la teoría de Incident Response (22-incident-response.md) y Refactoring (21-refactoring-strategies.md). El debugging es la skill que une todas las demás.*
