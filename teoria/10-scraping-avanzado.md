# 🕷️ Web Scraping Avanzado

> Complementa `teoria/01-scraping.md`. Ahí tenés la base sólida (requests, BeautifulSoup,
> anti-detección básico). Acá cubrimos lo que separa un scraper casero de uno profesional:
> Playwright, evasión de WAFs, scraping inverso de SPAs, proxies, CAPTCHAs, y escalamiento.
>
> **Peso en entrevista:** 🔴 Alto — especialmente anti-detección y Playwright.

---

## 📖 Tabla de contenidos

| # | Sección | Qué te llevás |
|---|---------|---------------|
| 1 | Playwright profundo | Locators, waits, network intercept, stealth |
| 2 | Anti-detección avanzada | JS probes, TLS fingerprint, WAF layers |
| 3 | Scraping inverso (APIs) | F12 Network, replicar llamadas, tokens |
| 4 | Proxies | Residencial vs datacenter, rotación, pools |
| 5 | CAPTCHAs | Tipos, resolución, estrategias para evitarlos |
| 6 | Rate limiting | Jitter, backoff adaptativo, Semaphore |
| 7 | Sesiones y cookies | Persistencia, rotación, storage_state |
| 8 | Validación estructural | Hashing de DOM, diff semántico, alertas |
| 9 | Scrapers distribuidos | Colas, worker pools, métricas |
| 10 | En la entrevista | Lo que suma puntos |

---

## 1. 🎭 Playwright profundo

📖 **In English:** Playwright automates Chromium, Firefox, and WebKit. It handles JavaScript-rendered pages, clicks, form submissions, and screenshot capture. Use stealth patches to avoid detection.


### 1.1 ¿Cuándo usar Playwright?

Playwright ejecuta un navegador real (Chromium, Firefox, WebKit). Es caro en CPU/RAM pero necesario cuando:

- El sitio es una **SPA** (React, Vue, Angular) que carga datos dinámicamente
- Hay **CAPTCHAs** o desafíos JS (Cloudflare, DataDome)
- Necesitás **interactuar** (clicks, login, scroll infinito)
- El sitio detecta headers/interacción de scraper básico

Si el sitio devuelve HTML directamente con los datos, **httpx es más rápido y liviano**. No uses Playwright por default.

### 1.2 Locators (la forma correcta de esperar elementos)

```python
from playwright.async_api import async_playwright

async def scrape_table():
    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=True)
        page = await browser.new_page()
        await page.goto("https://ejemplo.com/productos")

        # ✅ FORMA CORRECTA: esperar un elemento específico
        await page.wait_for_selector("table#resultados", timeout=10000)

        # ✅ Alternativa: locator con wait automático
        rows = page.locator("table#resultados tbody tr")
        count = await rows.count()

        # ❌ FORMA INCORRECTA: time.sleep(5) — frágil, lento, impredecible
```

| Locator | Para qué | Espera automática |
|:--------|:---------|:-----------------:|
| `page.locator("css")` | Encontrar elementos en el DOM | ✅ |
| `page.get_by_text("texto")` | Buscar por texto visible | ✅ |
| `page.get_by_role("button")` | Buscar por rol ARIA | ✅ |
| `page.get_by_test_id("id")` | Buscar por data-testid | ✅ |

### 1.3 Network intercept (page.route)

Interceptar requests para bloquear recursos pesados o capturar respuestas:

```python
async def smart_scraper(url: str):
    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=True)
        page = await browser.new_page()

        # Bloquear imágenes, fuentes, CSS (ahorra ~50% del ancho de banda)
        async def block_heavy(route):
            if route.request.resource_type in ["image", "media", "font", "stylesheet"]:
                await route.abort()
            else:
                await route.continue_()

        await page.route("**/*", block_heavy)

        # Capturar respuestas de API (scraping inverso)
        api_responses = []
        async def capture_api(route):
            response = await route.fetch()
            if "api" in route.request.url:
                api_responses.append(await response.json())
            await route.fulfill(response=response)

        await page.route("**/*api**", capture_api)

        await page.goto(url, wait_until="networkidle")
        return api_responses
```

### 1.4 SPA — esperar a que cargue el contenido dinámico

Las SPAs no tienen los datos en el HTML inicial. Se cargan con JS después.

```python
async def scrape_spa(url: str):
    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=True)
        page = await browser.new_page()
        await page.goto(url)

        # Esperar a que DESAPAREZCA el loader/spinner
        await page.wait_for_selector(".spinner", state="hidden", timeout=15000)

        # O esperar a que APAREZCA un elemento específico
        await page.wait_for_selector("div.product-card", timeout=15000)

        # O esperar a que la red se aquiete
        await page.wait_for_load_state("networkidle")

        html = await page.content()
        return html
```

### 1.5 Playwright Stealth (anti-detección JS)

Playwright por defecto deja huellas: `navigator.webdriver` es `true`, faltan propiedades de Chrome real, etc.

```python
async def stealth_scraper(url: str):
    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=True)

        # Contexto con User-Agent realista
        context = await browser.new_context(
            user_agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36",
            viewport={"width": 1920, "height": 1080}
        )

        page = await context.new_page()

        # Inyectar script ANTES de cualquier JS de la página
        await page.add_init_script("""
            // Ocultar webdriver
            Object.defineProperty(navigator, 'webdriver', {
                get: () => undefined
            });

            // Simular plugins de Chrome real
            Object.defineProperty(navigator, 'plugins', {
                get: () => [1, 2, 3, 4, 5]
            });

            // Simular lenguajes
            Object.defineProperty(navigator, 'languages', {
                get: () => ['es-AR', 'es', 'en']
            });
        """)

        await page.goto(url)
        return await page.content()
```

**Nota importante:** `playwright-stealth` (el paquete PyPI) está desactualizado y no funciona con Playwright moderno. La alternativa real es `page.add_init_script()` como arriba, o usar `playwright-extra` (JS) que tiene stealth plugin mantenido.

---

## 2. 🛡️ Anti-detección avanzada

📖 **In English:** Advanced anti-detection: TLS fingerprint spoofing, WebDriver flag removal, navigator.webdriver override, geolocation spoofing, and behavioral patterns (mouse movements, scrolling).


### 2.1 Las 3 capas de un WAF moderno

```
Capa 3: JS Challenges
  └─ Cloudflare, DataDome, Akamai ejecutan JS en tu browser
  └─ Verifican navegador real: canvas fingerprint, WebGL, audio context
  └─ Solución: Playwright stealth + ejecutar JS real

Capa 2: TLS Fingerprint (JA3/JA3S)  ← la más difícil de evadir
  └─ El WAF analiza el saludo TLS: ciphers, extensiones, orden
  └─ Headless browsers tienen un fingerprint distinto
  └─ Solución: proxies que terminan TLS en su lado, o modificar la pila TLS

Capa 1: IP Reputation
  └─ IPs de datacenters (AWS, GCP, Hetzner) están marcadas
  └─ Solución: proxies residenciales o de ISP
```

### 2.2 JS Probes comunes

```javascript
// Lo que el WAF verifica en tu browser:
navigator.webdriver           // ¿Es undefined? (headless = true)
navigator.plugins.length      // ¿> 0? (headless = 0)
navigator.languages           // ¿Está definido?
navigator.hardwareConcurrency // ¿> 2? (headless = 2)
canvas.toDataURL()            // ¿El render de canvas es igual al de Chrome real?
WebGL.getParameter()          // ¿El render 3D coincide?
```

### 2.3 Estrategias por nivel de defensa

| Defensa del sitio | Estrategia |
|:------------------|:-----------|
| Sin WAF, sin JS | `httpx` con headers realistas ✅ |
| JS challenge simple (Cloudflare) | Playwright + add_init_script ✅ |
| JS challenge fuerte (DataDome) | Playwright + proxies residenciales + rotación de fingerprints 🟡 |
| TLS fingerprint | Proxy residencial que termina TLS en su lado ⭐ |
| CAPTCHA en cada request | Cambiar de estrategia: ¿hay API? ¿otra fuente de datos? |

**Regla de oro:** si un sitio pone mucha resistencia, **no pelees contra el WAF**. Buscá otra fuente, otra API, o otro approach. El tiempo que gastás evadiendo Cloudflare podés usarlo scrapeando 3 sitios más fáciles.

---

## 3. 🔍 Scraping inverso (APIs)

📖 **In English:** Reverse engineering scrapers analyze network requests in the browser's DevTools Network tab. Instead of scraping HTML, call the underlying API directly. Faster and more reliable than DOM scraping.


### 3.1 El concepto

Muchas SPAs cargan datos desde **APIs internas**. En vez de renderizar toda la página con Playwright, podés llamar a esas APIs directamente. Es **órdenes de magnitud más rápido** (milisegundos vs segundos).

### 3.2 Cómo descubrir las APIs ocultas

```
1. Abrí F12 → Network → XHR/Fetch
2. Recargá la página
3. Buscá requests que devuelvan JSON (no HTML, no imágenes)
4. Identificá la URL de la API
5. Copiá los headers (especialmente Authorization, cookies)
6. Replicá con httpx
```

```python
import httpx

async def scrape_via_api():
    headers = {
        "User-Agent": "Mozilla/5.0 ...",
        "Accept": "application/json",
        "Authorization": "Bearer eyJ...",          # token de la SPA
        "X-Requested-With": "XMLHttpRequest",
        # Copiá estos headers de la pestaña Network
    }
    params = {
        "page": 1,
        "limit": 100,
        "sort": "price_asc",
    }

    async with httpx.AsyncClient(headers=headers) as client:
        resp = await client.get("https://api.ejemplo.com/v1/products", params=params)
        resp.raise_for_status()
        return resp.json()                           # ← datos limpios, sin HTML que parsear
```

### 3.3 Cómo se genera el token

A veces el token se genera con JS en el cliente:

```python
# En vez de Playwright para toda la página:
# 1. Playwright para sacar el token
# 2. httpx para todo lo demás

async def get_token_via_playwright():
    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=True)
        page = await browser.new_page()
        await page.goto("https://ejemplo.com")

        # Extraer token de localStorage o cookies
        token = await page.evaluate("localStorage.getItem('access_token')")
        # O de una variable global
        token = await page.evaluate("window.__INITIAL_STATE__.token")

        return token

async def scrape_con_token():
    token = await get_token_via_playwright()
    headers = {"Authorization": f"Bearer {token}"}

    # Ahora httpx puro para el resto
    async with httpx.AsyncClient(headers=headers) as client:
        data = await client.get("https://api.ejemplo.com/products")
        return data.json()
```

---

## 4. 🌐 Proxies

📖 **In English:** Proxy rotation distributes requests across multiple IPs. Use rotating proxies for high-volume scraping. Residential proxies are more trusted than datacenter proxies. Manage proxy pools with tools like Scrapy-rotating-proxies.


### 4.1 Tipos de proxies

| Tipo | Origen de IP | Velocidad | Precio | Probabilidad de bloqueo |
|:-----|:-------------|:---------:|:------:|:-----------------------:|
| **Datacenter** | AWS, GCP, DigitalOcean, Hetzner | 🚀 Alta | 💰 Bajo | 🔴 Alta (marcadas) |
| **Residencial** | ISP real (hogares) | 🐢 Media | 💰💰 Alto | 🟢 Baja |
| **ISP** | IP de ISP pero en datacenter | 🚀 Alta | 💰💰 Medio | 🟡 Media |
| **Mobile** | IP 3G/4G/5G | 🐢 Lenta | 💰💰💰 Muy alto | 🟢 Muy baja |

### 4.2 Rotación de proxies

```python
import random
from typing import Optional

class ProxyPool:
    def __init__(self, proxies: list[str]):
        self.proxies = proxies
        self._session_map: dict[str, str] = {}  # session_id → proxy

    def get_proxy(self, session_id: Optional[str] = None) -> str:
        """Si tiene session_id, devuelve el mismo proxy (sesión persistente)."""
        if session_id and session_id in self._session_map:
            return self._session_map[session_id]

        proxy = random.choice(self.proxies)
        if session_id:
            self._session_map[session_id] = proxy
        return proxy

    def rotate(self, session_id: str):
        """Forzar rotación de proxy para una sesión."""
        self._session_map.pop(session_id, None)
```

**Importante:** si un sitio requiere login, usá **siempre el mismo proxy** para toda la sesión. Si rotás proxy después del login, el sitio detecta inconsistencia geográfica y te banea.

### 4.3 httpx con proxy

```python
proxies = {
    "http://": "http://user:pass@proxy-pool.com:8080",
    "https://": "http://user:pass@proxy-pool.com:8080",
}

async with httpx.AsyncClient(proxies=proxies) as client:
    resp = await client.get("https://httpbin.org/ip")
    print(resp.json())  # IP del proxy
```

---

## 5. 🔒 CAPTCHAs

📖 **In English:** CAPTCHAs are the main anti-bot defense. Strategies: avoid triggering them (slow down, realistic headers), use CAPTCHA solving services (2Captcha, Anti-Captcha), or switch to API-based scraping.


### 5.1 Tipos

| Tipo | Cómo funciona | Dificultad |
|:-----|:--------------|:----------:|
| **reCAPTCHA v2** | "Seleccioná las fotos con..." | Media |
| **reCAPTCHA v3** | Score invisible (0.0 a 1.0) | Alta |
| **hCaptcha** | Similar a reCAPTCHA, alternativa | Media |
| **Geetest** | Deslizar puzzle | Media |
| **Custom** | Pregunta matemática, texto distorsionado | Baja |

### 5.2 Estrategias (en orden de preferencia)

| Estrategia | Cuándo | Costo |
|:-----------|:-------|:-----:|
| **Evitar el CAPTCHA**: cambiar de IP, User-Agent, comportamiento | Antes de que aparezca | $0 |
| **Servicio de resolución**: 2Captcha, Capsolver | Cuando ya apareció | ~$1-2/1000 resueltos |
| **ML/Automatización**: Selenium + solver ML | Custom CAPTCHAs simples | Alto desarrollo |

```python
# Ejemplo con 2Captcha
import asyncio

async def solve_recaptcha(site_key: str, url: str, api_key: str) -> str:
    """Resolver reCAPTCHA v2 vía 2Captcha."""
    async with httpx.AsyncClient() as client:
        # Enviar CAPTCHA a resolver
        resp = await client.post("https://2captcha.com/in.php", data={
            "key": api_key,
            "method": "userrecaptcha",
            "googlekey": site_key,
            "pageurl": url,
            "json": 1,
        })
        request_id = resp.json()["request"]

        # Esperar resultado (polls cada 5s)
        for _ in range(30):  # timeout 150s
            await asyncio.sleep(5)
            result = await client.get("https://2captcha.com/res.php", params={
                "key": api_key,
                "action": "get",
                "id": request_id,
                "json": 1,
            })
            if result.json()["status"] == 1:
                return result.json()["request"]

        raise TimeoutError("2Captcha no resolvió en 150s")
```

### 5.3 Cómo evitar que aparezcan (mejor que resolverlos)

- **Comportamiento humano**: random delays entre acciones, scroll, mouse movement
- **IP limpia**: proxies rotativos, evitar datacenter IPs
- **Headers realistas**: User-Agent, Accept-Language, Sec-CH-UA
- **Session persistente**: cookies y localStorage entre requests
- **Rate limiting**: no hagas 100 requests en 1 segundo

---

## 6. 🐢 Rate limiting

📖 **In English:** Rate limiting controls request frequency. Use Token Bucket or Sliding Window algorithms. Respect Retry-After headers. Randomize intervals between requests to appear more human-like.


### 6.1 El problema

Hacés requests muy rápido → el sitio te responde con 429 Too Many Requests o te banea la IP.

### 6.2 Jitter (variación aleatoria)

No duermas siempre el mismo tiempo. Los patrones regulares son detectables.

```python
import random
import asyncio

# ❌ MAL: delay fijo (patrón detectable)
await asyncio.sleep(2)

# ✅ BIEN: jitter con rango aleatorio
await asyncio.sleep(random.uniform(1.5, 3.0))
```

### 6.3 Backoff adaptativo

Cuando recibís 429, aumentá el tiempo de espera exponencialmente:

```python
class AdaptiveRateLimiter:
    def __init__(self, min_delay: float = 1.0, max_delay: float = 60.0):
        self.min_delay = min_delay
        self.max_delay = max_delay
        self.current_delay = min_delay

    async def wait(self):
        await asyncio.sleep(self.current_delay)

    def success(self):
        """Request exitoso → reducir delay gradualmente."""
        self.current_delay = max(self.min_delay, self.current_delay * 0.9)

    def failure(self, status_code: int):
        """Request fallido → aumentar delay."""
        if status_code == 429:
            self.current_delay = min(self.max_delay, self.current_delay * 2)
        elif status_code >= 500:
            self.current_delay = min(self.max_delay, self.current_delay * 1.5)
```

### 6.4 Semaphore + rate limiter

```python
class ScraperWithRateLimit:
    def __init__(self, concurrency: int = 10):
        self.semaphore = asyncio.Semaphore(concurrency)
        self.rate_limiter = AdaptiveRateLimiter()

    async def fetch(self, url: str) -> httpx.Response:
        async with self.semaphore:
            await self.rate_limiter.wait()
            async with httpx.AsyncClient() as client:
                resp = await client.get(url)

                if resp.status_code == 429:
                    self.rate_limiter.failure(429)
                    return await self.fetch(url)  # retry con más delay
                else:
                    self.rate_limiter.success()
                    return resp
```

---

## 7. 🍪 Sesiones y cookies

📖 **In English:** Sessions persist cookies, headers, and connection pooling across requests. Use requests.Session() to maintain login state. Handle cookie expiration and rotation for authenticated scraping.


### 7.1 Persistencia de cookies en httpx

```python
# httpx mantiene cookies automáticamente si usás Client
async with httpx.AsyncClient() as client:
    await client.get("https://ejemplo.com/login")     # Cookie: session=abc
    data = await client.get("https://ejemplo.com/datos")  # envía Cookie automáticamente
```

### 7.2 Guardar/cargar cookies para reuso

```python
import pickle

async def save_cookies(client: httpx.AsyncClient, path: str):
    cookies = client.cookies.jar   # CookieJar
    with open(path, "wb") as f:
        pickle.dump(cookies, f)

async def load_cookies(client: httpx.AsyncClient, path: str):
    with open(path, "rb") as f:
        cookies = pickle.load(f)
    client.cookies.jar.update(cookies)
```

### 7.3 Playwright — storage_state

```python
# Guardar estado completo (cookies + localStorage + sessionStorage)
async with async_playwright() as p:
    browser = await p.chromium.launch()
    context = await browser.new_context()
    page = await context.new_page()
    await page.goto("https://ejemplo.com/login")
    # ... hacer login ...
    await context.storage_state(path="login_state.json")   # guardar

# Reusar después
async def scrape_with_saved_login():
    async with async_playwright() as p:
        browser = await p.chromium.launch()
        context = await browser.new_context(storage_state="login_state.json")
        page = await context.new_page()
        await page.goto("https://ejemplo.com/datos-protegidos")
        # Ya está logueado
```

---

## 8. ✅ Validación estructural

📖 **In English:** Validate DOM structure before extracting data. Compare SHA256 hashes of normalized HTML to detect structural changes. Alert when structure changes — your selectors may no longer work.


### 8.1 El problema

El sitio cambió su HTML (agregó una columna, cambió un selector). Tu scraper sigue extrayendo datos pero ahora extrae basura o campos nulos. **No te enterás hasta que alguien revisa los datos.**

### 8.2 Hash estructural

```python
import hashlib
import json

def structural_hash(soup, selectors: list[str]) -> str:
    """Calcular hash de la estructura del sitio usando selectores clave."""
    structure = {}
    for selector in selectors:
        elements = soup.select(selector)
        structure[selector] = {
            "count": len(elements),
            "tags": [el.name for el in elements[:5]],
            "classes": list(set(
                " ".join(el.get("class", [])) for el in elements if el.get("class")
            )),
        }

    raw = json.dumps(structure, sort_keys=True)
    return hashlib.sha256(raw.encode()).hexdigest()
```

### 8.3 Diff semántico

```python
class StructuralMonitor:
    def __init__(self, known_hashes: dict[str, str], threshold: float = 0.3):
        self.known_hashes = known_hashes     # fuente → hash conocido
        self.threshold = threshold

    def check(self, fuente: str, soup) -> bool:
        current_hash = structural_hash(soup, ["table", "div.contenido", "tr.fila"])
        known = self.known_hashes.get(fuente)

        if known is None:
            return True  # primera vez, registrar

        if current_hash != known:
            # Calcular cuánto cambió (simplificado)
            changes = sum(1 for a, b in zip(current_hash, known) if a != b) / len(current_hash)
            if changes > self.threshold:
                logger.warning(f"⚠️  Estructura de {fuente} cambió {changes:.1%}. Abortando.")
                alertar_slack(f"Estructura cambiada en {fuente}")
                return False

        return True
```

### 8.4 Validación con Pydantic v2

Después de parsear, **validá los datos antes de insertarlos**:

```python
from pydantic import BaseModel, field_validator
from datetime import datetime

class ProductoScraped(BaseModel):
    id: str
    nombre: str
    precio: float
    moneda: str = "ARS"
    fecha_extraccion: datetime = datetime.now()
    url_origen: str

    @field_validator("precio")
    @classmethod
    def precio_no_negativo(cls, v: float) -> float:
        if v < 0:
            raise ValueError(f"Precio negativo: {v}")
        return v

    @field_validator("nombre")
    @classmethod
    def nombre_no_vacio(cls, v: str) -> str:
        if not v or not v.strip():
            raise ValueError("Nombre vacío")
        return v.strip()
```

**Esto atrapa:** precios negativos, nombres vacíos, campos que el scraper extrajo como None porque el selector no encontró nada.

---

## 9. 🏗️ Scrapers distribuidos

📖 **In English:** Distributed scraping splits work across multiple machines. Use a message queue (Kafka, Redis) to distribute URLs. Workers scrape independently. A coordinator monitors progress and handles failures.


### 9.1 Arquitectura

```text
                     ┌──────────────┐
                     │   Descubridor │  (scheduler: descubre URLs)
                     └──────┬───────┘
                            │ URLs
                            ▼
               ┌─────────────────────┐
               │     Cola de trabajo  │  (Redis / RabbitMQ)
               └─────────────────────┘
                            │
          ┌─────────────────┼─────────────────┐
          ▼                 ▼                 ▼
     ┌─────────┐     ┌─────────┐     ┌─────────┐
     │ Worker 1 │     │ Worker 2 │     │ Worker N │  (scrapers Python)
     └────┬────┘     └────┬────┘     └────┬────┘
          │               │               │
          └───────────────┼───────────────┘
                          ▼
                    ┌──────────┐
                    │ DB / API │  (datos validados)
                    └──────────┘
```

### 9.2 Cola con Redis

```python
import asyncio
import json
import redis.asyncio as redis

class RedisQueue:
    def __init__(self, redis_url: str = "redis://localhost:6379"):
        self.client = None

    async def connect(self):
        self.client = await redis.from_url("redis://localhost:6379")

    async def push_url(self, url: str, fuente: str):
        await self.client.lpush("scraper:queue", json.dumps({
            "url": url, "fuente": fuente
        }))

    async def pop_url(self, timeout: int = 5) -> dict | None:
        result = await self.client.brpop("scraper:queue", timeout=timeout)
        if result:
            return json.loads(result[1])
        return None

    async def push_result(self, data: dict):
        await self.client.lpush("scraper:results", json.dumps(data))
```

### 9.3 Worker

```python
async def worker(name: str, queue: RedisQueue, db_pool):
    while True:
        task = await queue.pop_url()
        if task is None:
            await asyncio.sleep(1)
            continue

        try:
            html = await fetch_url(task["url"])
            datos = parse_html(html, task["fuente"])
            validated = ProductoScraped(**datos)
            await insert_to_db(db_pool, validated)
            logger.info(f"{name}: OK {task['url']}")
        except Exception as e:
            logger.error(f"{name}: ERROR {task['url']}: {e}")
            await queue.push_url(task["url"], task["fuente"])  # re-encolar
```

### 9.4 Métricas de scraper

```python
from prometheus_client import Counter, Histogram, Gauge

SCRAPES_TOTAL = Counter(
    'scraper_requests_total',
    'Total de requests de scraping',
    ['fuente', 'status']       # labels: fuente y "ok" / "error"
)

SCRAPE_DURATION = Histogram(
    'scraper_request_duration_seconds',
    'Duración de cada request',
    ['fuente'],
    buckets=[0.1, 0.5, 1.0, 2.0, 5.0, 10.0, 30.0]
)

QUEUE_DEPTH = Gauge(
    'scraper_queue_depth',
    'Cantidad de URLs encoladas'
)

# Uso en el scraper:
@SCRAPE_DURATION.labels(fuente="boletin").time()
async def fetch_con_metricas(url: str) -> str:
    try:
        resp = await client.get(url)
        SCRAPES_TOTAL.labels(fuente="boletin", status="ok").inc()
        return resp.text
    except Exception:
        SCRAPES_TOTAL.labels(fuente="boletin", status="error").inc()
        raise
```

---

## 10. 🎯 En la entrevista

📖 **In English:** For the interview: show deep understanding of Playwright's CDP protocol, TLS fingerprinting, proxy architecture, and when to reverse-engineer APIs vs DOM scraping.


| Decí esto... | Muestra que... |
|:-------------|:---------------|
| _"Primero reviso la pestaña Network antes de abrir un Playwright."_ | No usás la herramienta más cara por default |
| _"Las 3 capas de bloqueo: IP reputation → TLS fingerprint → JS challenges."_ | Entendés WAFs de verdad, no solo "rotar user-agent" |
| _"Si el sitio tiene Cloudflare, uso proxies residenciales en vez de pelear contra el JS challenge."_ | Sabés cuándo escalar y cuándo cambiar de estrategia |
| _"Guardo el hash estructural del DOM y si cambia más del 30%, disparo alerta."_ | Pensaste en monitoreo de cambios silenciosos |
| _"Con asyncio.Semaphore(10) limito concurrencia y con jitter evito patrones."_ | Aplicás rate limiting real, no solo time.sleep(1) |

### Preguntas frecuentes

| Pregunta | Respuesta senior |
|:---------|:-----------------|
| ¿Cómo evitás que Cloudflare te bloquee? | Capa 1: IPs limpias (residenciales). Capa 2: TLS fingerprint (proxy que termina TLS). Capa 3: Playwright con add_init_script para JS challenges. No siempre se puede. |
| ¿Playwright o httpx? | httpx si el sitio devuelve datos en el HTML o tiene API oculta. Playwright si es SPA o requiere interacción. httpx es 10x más rápido y liviano. |
| ¿Cómo manejás un sitio que cambia su DOM cada semana? | Validación estructural con Pydantic + hash del DOM + alerta temprana. No dejo que datos corruptos entren a la DB. |
| ¿Cómo escalás un scraper para 1000 URLs/minuto? | Redis queue + workers asyncio + K8s HPA. Cada worker consume de la cola y escala según profundidad. |

---

> **Resumen:** Playwright es poderoso pero caro. Usalo solo cuando hace falta. El scraping inverso (APIs ocultas) es la técnica más infravalorada — 10x más rápido que Playwright. Anti-detección real es entender las 3 capas del WAF, no solo rotar User-Agent. Y siempre, **SIEMPRE**, validá los datos antes de insertarlos.

---

## 📖 Technical English — Key Vocabulary

| English | Spanish | Context |
|---------|---------|---------|
| headless | sin interfaz gráfica | headless browser mode |
| stealth | sigilo | anti-detection stealth techniques |
| fingerprint | huella digital | TLS / browser fingerprint |
| CAPTCHA | captcha | CAPTCHA solving challenge |
| proxy | proxy | proxy rotation |
| CDP | protocolo de depuración | Chrome DevTools Protocol |
| intercept | interceptar | intercept network requests |
| emulate | emular | emulate device / viewport |
