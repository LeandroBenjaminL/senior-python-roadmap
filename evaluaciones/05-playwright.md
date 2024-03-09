# 📝 Evaluación 5 — Playwright Avanzado + Anti-detección

> **Temas:** Playwright, anti-detección, proxies, scraping inverso, CAPTCHAs
> **Semana:** 5
> **Tiempo:** 30 min
> **Puntaje total:** 100 pts
> **Reglas:** Sin AI, sin Google, sin apuntes

---

## Instrucciones

- **30 minutos** con timer
- Sin ayuda externa

---

## 1. Verdadero/Falso (16 pts — 4 pts c/u)

**1.1** Playwright puede interceptar requests de red con `page.route()` para bloquear imágenes y CSS, acelerando el scraping.
V / F — Justificación:

**1.2** TLS fingerprinting (JA3/JA4) permite a un servidor identificar el cliente HTTP basado en las características de su handshake TLS, incluso si el User-Agent es falso.
V / F — Justificación:

**1.3** `navigator.webdriver` siempre es `true` en navegadores controlados por Playwright, y no hay forma de ocultarlo.
V / F — Justificación:

**1.4** Un proxy residencial tiene más probabilidad de éxito que uno de datacenter para scrapear sitios con protección anti-bot.
V / F — Justificación:

---

## 2. Multiple Choice (20 pts — 5 pts c/u)

**2.1** ¿Cuál es la principal ventaja de hacer "scraping inverso" (replicar llamadas API desde F12) sobre usar Playwright?

- a) Es más lento pero más seguro
- b) Es más rápido (no necesita cargar el navegador) y consume menos recursos
- c) No requiere conocimiento de la estructura del sitio
- d) Funciona con cualquier sitio sin importar su stack

**2.2** ¿Cuándo NO podés hacer scraping inverso y necesitás Playwright?

- a) Cuando el sitio usa JavaScript para renderizar datos dinámicamente
- b) Cuando el sitio tiene muchos productos
- c) Cuando el sitio tiene un diseño responsive
- d) Siempre se puede hacer scraping inverso

**2.3** Para rotar proxies en un scraper con Playwright, ¿qué estrategia usás?

- a) Crear un nuevo browser_context por cada request con un proxy diferente
- b) Usar una sola instancia y cambiar el proxy en caliente
- c) Playwright no soporta proxies dinámicos
- d) Usar un proxy rotativo a nivel de sistema operativo

**2.4** ¿Qué es un CAPTCHA hCaptcha y cómo se maneja típicamente en scraping?

- a) No se puede resolver automáticamente, hay que evitar sitios con hCaptcha
- b) Se resuelve con servicios externos (2Captcha, Capsolver) que pagan humanos para resolverlos
- c) Playwright resuelve hCaptcha automáticamente
- d) hCaptcha solo aparece en móviles

---

## 3. Escribir código (35 pts)

**3.1 (15 pts)** Escribí un scraper con Playwright que:

- Abra una URL
- Intercepte y bloquee imágenes, CSS, y fuentes
- Espere a que un elemento `.product-price` esté visible
- Extraiga el texto del precio
- Cierre el navegador

**3.2 (10 pts)** Escribí una función que agregue anti-detección básica a un context de Playwright: ocultar `navigator.webdriver`, setear User-Agent realista, y setear viewport.

**3.3 (10 pts)** Explicá cómo harías para mantener una sesión persistente (cookies, localStorage) entre ejecuciones del scraper.

---

## 4. Pregunta conceptual (29 pts)

**"Explicá las 3 capas de bloqueo de un WAF (como Cloudflare) y cómo mitigar cada una: DNS → TLS → JS Challenge. ¿En qué capa opera cada técnica de anti-detección?"**

---

## 5. Clave de respuestas

### 1. V/F

**1.1:** **Verdadero.** `page.route("**/*.{png,jpg,css,woff}", lambda route: route.abort())` bloquea recursos pesados. Reduce tiempo de carga y consumo de ancho de banda.
**1.2:** **Verdadero.** JA3/JA3S/JA4 fingerprint analiza el handshake TLS (cipher suites, extensiones, curvas elípticas). Es independiente del User-Agent y muy difícil de falsificar desde Python puro.
**1.3:** **Falso.** Se puede ocultar con `page.add_init_script("Object.defineProperty(navigator, 'webdriver', {get: () => undefined})")`. Playwright también tiene opciones de stealth.
**1.4:** **Verdadero.** Los proxies residenciales (IPs de ISPs reales) son mucho más difíciles de detectar como proxies que los de datacenter. Los datacenter IPs están en rangos conocidos y son fácilmente bloqueados.

### 2. Multiple Choice

**2.1:** **b.** Scraping inverso es más rápido porque no carga el navegador (no HTML, no CSS, no JS). Es una llamada HTTP directa a la API que el sitio usa internamente. Consume ~1/10 de los recursos.
**2.2:** **a.** Si los datos se renderizan con JavaScript (SPA), el HTML inicial no contiene los datos. Necesitás Playwright (o similar) para ejecutar JS y esperar a que los datos aparezcan.
**2.3:** **a.** En Playwright, los proxies se configuran por `browser.new_context(proxy={...})`. Para rotar, creás un context nuevo por request con proxy diferente. No se puede cambiar el proxy en un context existente.
**2.4:** **b.** hCaptcha (y reCAPTCHA) se resuelven con servicios externos (2Captcha, Capsolver) que tienen humanos resolviendo CAPTCHAs por centavos. Playwright NO los resuelve automáticamente.

### 3. Código

**3.1:**

```python
from playwright.async_api import async_playwright

async def scrape_price(url: str) -> str:
    async with async_playwright() as pw:
        browser = await pw.chromium.launch(headless=True)
        page = await browser.new_page()
        await page.route("**/*.{png,jpg,jpeg,gif,css,woff,woff2,svg}",
                         lambda route: route.abort())
        await page.goto(url)
        await page.wait_for_selector(".product-price", state="visible")
        price = await page.text_content(".product-price")
        await browser.close()
        return price
```

**3.2:**

```python
async def create_stealth_context(browser):
    context = await browser.new_context(
        viewport={"width": 1920, "height": 1080},
        user_agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36..."
    )
    await context.add_init_script("""
        Object.defineProperty(navigator, 'webdriver', {get: () => undefined});
        Object.defineProperty(navigator, 'plugins', {get: () => [1,2,3,4,5]});
    """)
    return context
```

**3.3:** Usar `browser_context.storage_state(path="session.json")` para guardar cookies y localStorage después de una sesión. En la próxima ejecución, usar `browser.new_context(storage_state="session.json")` para restaurar la sesión.

### 4. Conceptual

**Capa 1 — DNS:** Cloudflare resuelve el DNS y puede bloquear por geolocalización, reputación IP, o tipo de proxy. *Mitigación:* DNS over HTTPS, proxy residencial.

**Capa 2 — TLS:** JA3/JA3S fingerprint. Cloudflare detecta si el handshake TLS es de un browser real o de una librería Python/Go. *Mitigación:* Usar Playwright (usa Chromium real, handshake TLS real) o modificar la pila TLS en Go/C. httpx/requests tienen JA3 fingerprints reconocibles.

**Capa 3 — JS Challenge:** Cloudflare envía un desafío JS que debe ejecutarse correctamente. Si no hay entorno JS o está manipulado, bloquea. *Mitigación:* Playwright ejecuta JS real. Se puede resolver con `page.wait_for_selector` después del challenge.

**Advertencia de Senior:** No hay solución mágica. Cada capa requiere una estrategia diferente. La mayoría de los sitios comerciales usan solo Capa 2 (TLS) + Capa 3 (JS). Los sitios más protectores (bancos, gobierno) pueden tener las 3.

---

## 📊 Auto-evaluación

| Sección | Puntos | Tu puntaje |
|:--------|:------:|:----------:|
| 1. V/F | 16 | /16 |
| 2. Multiple Choice | 20 | /20 |
| 3. Código | 35 | /35 |
| 4. Conceptual | 29 | /29 |
| **Total** | **100** | **/100** |

---

---

## 🇬🇧 English Section

Answer in English: How does Playwright differ from httpx for web scraping? What stealth techniques can you apply to avoid bot detection? Explain how CDP (Chrome DevTools Protocol) works.
